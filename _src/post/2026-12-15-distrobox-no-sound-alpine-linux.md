# [Linux] Fix distrobox no sound on Alpine Linux: pactl connection refused

```
Date-published: 2026-12-15 22:11
Date-updated: 2026-12-17
Tags: #Linux
Related: 2026-12-19-metrolist-crackling-pipewire-xruns-linux 2026-12-18-launch-claude-desktop-dmenu-distrobox-alpine-linux
```

---

> **TL;DR:** Inside my archbox distrobox on Alpine Linux, `pactl info` failed with `Connection refused`. Rootless podman's pause process kept a mount namespace from before `/run/user/1000` got its tmpfs, so the box saw an empty directory. `podman system migrate` resets it. If migrate then fails with `newuidmap: write to uid_map failed`, look for duplicate lines in `/etc/subuid` and `/etc/subgid`.

## 0x01. SYMPTOM

My laptop runs Alpine Linux, which ships musl instead of glibc. Most AppImages are built against glibc and won't start on Alpine as they are. Mine run inside `archbox`, an Arch Linux container I run with distrobox on rootless podman, and their windows still open in my dwm session like any other app.

Tonight a GUI AppImage refused to open inside archbox. Its log included `Invalid MIT-MAGIC-COOKIE-1 key` and `Missing X server or $DISPLAY`. Once I got it open, it had no sound. Two separate problems: the first took five minutes, the second took most of the evening.

## 0x02. X11: I RENAMED MY LAPTOP

I had recently renamed the host from `fz1` to `x13` in `/etc/hostname` and `/etc/hosts`. On Alpine my prompt now reads `x13 ~ $`. To capture the bug for this post, I took away the fix for a minute and ran `xdpyinfo`, a tiny X client, inside archbox:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">archbox</div><div class="fz-pane-body"><span class="p">fz1 ~ $</span> hostname
fz1
<span class="p">fz1 ~ $</span> xauth list
F01/unix:0  MIT-MAGIC-COOKIE-1  [redacted]
fz1/unix:0  MIT-MAGIC-COOKIE-1  [redacted]
x13/unix:0  MIT-MAGIC-COOKIE-1  [redacted]
<span class="p">fz1 ~ $</span> xdpyinfo >/dev/null
Invalid MIT-MAGIC-COOKIE-1 key
xdpyinfo:  unable to open display ":0".</div></div>

Every `startx` writes a fresh cookie to `~/.Xauthority`, filed under the current hostname. Entries from older sessions stay in the file, which is why it still holds entries for `fz1` and `F01`.

Podman sets a container's hostname once, when the container is created, so archbox is still `fz1`. An X client picks the entry for its own hostname. Archbox reads my shared home, takes `fz1/unix:0`, sends a cookie from a session that no longer exists, and the X server turns it away.

The fix is one line in `~/.xinitrc`, before `exec dwm`:

```
xhost +si:localuser:$USER
```

It lets processes running as my user connect to X. Other users and network clients still get refused. Rebuilding archbox would also fix it, but then I'd have to reinstall everything inside it.

## 0x03. AUDIO: WRONG TURNS FIRST

Desktop apps in archbox play sound through the PulseAudio API. On my setup that means `pipewire-pulse` on Alpine, and archbox connects to its socket at `/run/user/1000/pulse/native`. Inside archbox:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">archbox</div><div class="fz-pane-body"><span class="p">fz1 ~ $</span> ls $XDG_RUNTIME_DIR/pulse/native
ls: cannot access '/run/user/1000/pulse/native': Permission denied
<span class="p">fz1 ~ $</span> pactl info
XDG_RUNTIME_DIR (/run/user/1000) is not owned by us (uid 1000), but by uid 65534! (This could e.g. happen if you try to connect to a non-root PulseAudio as a root user, over the native protocol. Don't do that.)
Connection failure: Connection refused
pa_context_connect() failed: Connection refused</div></div>

On Alpine, `pipewire`, `wireplumber` and `pipewire-pulse` were all running, and `/run/user/1000` belonged to me. Inside archbox the same path belonged to uid 65534, `nobody`.

Before I found the real cause I went through three guesses:

| Guess | Why it was wrong |
|---|---|
| The box's UID mapping is broken | `uid_map` maps 1000 to 1000. The mapping is fine |
| The box is stale, restart it | I restarted archbox at 18:28. Nothing changed |
| Route audio over TCP instead | It would have hidden the problem without explaining it. I didn't apply it |

The output that ruled out the first guess also pointed at the real problem:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">archbox</div><div class="fz-pane-body"><span class="p">fz1 ~ $</span> id
uid=1000(fz1) gid=1000(fz1) groups=1000(fz1),65534(nobody)
<span class="p">fz1 ~ $</span> cat /proc/self/uid_map
         0          1       1000
      1000          0          1
      1001       1001      64536
<span class="p">fz1 ~ $</span> ls -ldn /run/user/1000
drwx------ 2 65534 65534 40 Dec 13 21:45 /run/user/1000</div></div>

The second line of `uid_map` passes my UID straight through. The directory is the odd one: empty (size 40, two links), and dated two days earlier.

## 0x04. ROOT CAUSE

Next question: is this even the same directory? Compare inode numbers from both sides.

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> stat -c %i /run/user/1000
1</div></div>

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">archbox</div><div class="fz-pane-body"><span class="p">fz1 ~ $</span> stat -c %i /run/user/1000
2234</div></div>

Inode 1 is the root of a filesystem. On Alpine, `/run/user/1000` is a tmpfs mounted on top of a plain directory, and `findmnt` confirmed it. Archbox sees inode 2234: the plain directory underneath the mount, owned by root. Host root isn't mapped inside a rootless container, so it shows up as 65534.

Why archbox sees the wrong layer:

1. The first time rootless podman runs, it starts a pause process. That process holds the user and mount namespaces every container joins, and it stays alive until something kills it. Restarting a container doesn't touch it.
2. My pause process got its mount namespace before the tmpfs was mounted on `/run/user/1000`.
3. On a systemd distro, `/` is a shared mount, so a new mount on the host also shows up in namespaces that already exist. Alpine runs OpenRC, mounts stay private, and the pause process kept its old view.

`podman unshare` runs a command inside that namespace, which makes it easy to check:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> podman unshare stat -c %i /run/user/1000
2234</div></div>

Same 2234. The host sees the tmpfs, podman's namespace sees the empty directory under it.

My guess for why sound used to work: on earlier boots, podman first ran after the tmpfs was already in place.

## 0x05. FIX

```
podman system migrate
distrobox enter archbox
```

`podman system migrate` stops every running container and the pause process ([man page](https://docs.podman.io/en/latest/markdown/podman-system-migrate.1.html)). The next podman command builds a fresh namespace, and this one sees the tmpfs. `pactl info` connected, and the sound came back.

Here is Metrolist, a free and open source YouTube Music client ([metrolist.cc](https://metrolist.cc)), running from archbox in my dwm session with sound:

<img src="../img/2026-12-15-distrobox/metrolist.webp" alt="Metrolist home screen running inside archbox on Alpine, with the dwm status bar on top showing the track that is playing" width="1280" height="720" loading="lazy" style="height:auto;border:1px solid #333">

The command exists for other jobs: applying changes to `/etc/subuid`, or moving containers to a new OCI runtime. Resetting the namespace is a side effect, and the side effect was what I needed. It also stops every other box. My `webbox` went down with archbox and I started it again.

### UPDATE (2026-12-16): migrate broke podman

A day later the sound was gone again, so I ran the same fix. This time podman itself fell over:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> podman system migrate
stopped f26ae77c0fd6409cbf6d53a0db0e0d4092e68c825bccc209da3766d4b421854e
WARN[0010] StopSignal SIGTERM failed to stop container webbox in 10 seconds, resorting to SIGKILL
stopped df9d7ccbc7042348234d78d9de36cab01c5ece5e84816bf4663a8d2bdb9f4e5f
<span class="p">x13 ~ $</span> distrobox enter archbox
ERRO[0000] running `/usr/bin/newuidmap 2555 0 1000 1 1 100000 65536 65537 100000 65536`: newuidmap: write to uid_map failed: Invalid argument
Error: fatal error, invalid internal status, unable to create a new pause process: cannot set up namespace using "/usr/bin/newuidmap": exit status 1. Try running "/usr/bin/podman system migrate" and if that doesn't work reboot to recover
Create it now, out of image registry.fedoraproject.org/fedora-toolbox:latest? [Y/n]:</div></div>

Answer `n` to that last question. Archbox still exists. Distrobox only asks because podman couldn't start, so it thinks the box is gone.

The `newuidmap` arguments come in groups of three: container ID, host ID, count. The first group maps root in the box to my user (1000 to 1000, count 1). The other two both map to host IDs 100000 and up, 65536 of them each. Two ranges over the same host IDs is an overlap, and the kernel refuses it with `Invalid argument`.

Podman builds those ranges from `/etc/subuid` and `/etc/subgid`, and each file should have one line for my user. Mine had two each:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> cat /etc/subuid /etc/subgid
fz1:100000:65536
fz1:100000:65536
fz1:100000:65536
fz1:100000:6553</div></div>

The last line is also one digit short: `6553`.

My shell history showed who did it. Me:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> grep -n -E 'subuid|subgid|usermod' ~/.ash_history ~/.*_history 2&gt;/dev/null
/home/fz1/.ash_history:3028:echo "$USER:100000:65536" | doas tee -a /etc/subuid /etc/subgid
<span class="c"># the rest of the matches are from this debugging session</span></div></div>

`tee -a` appends, so running a setup step like that on a system that already has the line gives you a second one. It stayed hidden because the old pause process had read the files before the extra lines landed. `podman system migrate` killed that process, and the new one read the broken files.

The fix is one line per file, then migrate again:

```
doas sh -c 'echo fz1:100000:65536 > /etc/subuid; echo fz1:100000:65536 > /etc/subgid'
grep -c . /etc/subuid /etc/subgid
podman system migrate
distrobox enter archbox
```

The `grep -c` should print 1 for each file. After that, archbox started and `pactl info` connected again.

## 0x06. WILL IT COME BACK

| Event | Run `podman system migrate` again? |
|---|---|
| `apk upgrade` | No |
| Hostname change | No. That only broke X11, already fixed |
| Reboot | Only if podman runs before the tmpfs lands on `/run/user/1000` |
| Log out of every session and log back in | Probably yes, see below |
| `migrate` fails with `newuidmap ... Invalid argument` | Fix `/etc/subuid` and `/etc/subgid` first, then run it |

The second time, on the 16th, I didn't reboot. I only left dwm and my shell, and the sound died anyway.

elogind runs on this laptop. According to the `pam_elogind` man page, it creates `/run/user/$UID` (or mounts it as a fresh tmpfs) when a user logs in for the first time, and removes it when that user's last session ends. If that is what happens here, a full logout gives the host a new tmpfs while podman keeps its old view, and the box loses sound again. I haven't confirmed that elogind is the one mounting it, though. My `/etc/pam.d` has no `pam_elogind` line, so this is still a guess I need to test.

If you get `Permission denied` on `/run/user/1000` inside a distrobox, compare the inode of that path from the host and from the box before you change anything. That one check would have saved me most of the first evening.

## 0x07. REFERENCES

- [podman-system-migrate(1)](https://docs.podman.io/en/latest/markdown/podman-system-migrate.1.html)
- [pam_elogind(8)](https://manpages.debian.org/unstable/libpam-elogind/pam_elogind.8.en.html)
- [Metrolist](https://metrolist.cc)

Keep Moving Forward.
