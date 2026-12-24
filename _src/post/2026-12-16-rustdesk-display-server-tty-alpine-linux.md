# [Linux] Fix RustDesk "Unsupported display server tty" on Alpine Linux

```
Date-published: 2026-12-16 05:31
Tags: #Linux
Related: 2026-12-18-launch-claude-desktop-dmenu-distrobox-alpine-linux 2026-12-19-loginctl-reboot-without-sudo-doas
```

---

> **TL;DR:** RustDesk ships glibc builds and Alpine runs on musl, so I run the official .deb inside `webbox`, a Debian distrobox. It opened with the warning `Unsupported display server tty, x11 expected`. Starting X with `startx` from a TTY leaves the session labelled `tty`. One line in `~/.xinitrc` fixed it: `export XDG_SESSION_TYPE=x11`.

## 0x01. SYMPTOM

I wanted RustDesk on my laptop. It runs Alpine Linux with OpenRC, and I start dwm with a plain `startx` from a TTY.

RustDesk opened, but the left panel, right under my ID and one-time password, had a pink box:

<img src="../img/2026-12-16-rustdesk/before.webp" alt="RustDesk main window inside webbox on Alpine. ID and one-time password redacted. A pink box in the left panel reads: Unsupported display server tty, x11 expected" width="911" height="613" loading="lazy" style="height:auto;border:1px solid #333">

## 0x02. WHY NOT NATIVE

RustDesk's Linux builds (.deb, .rpm, AppImage) are linked against glibc. Alpine uses musl, so they don't start on the host as they are.

| Option | What it costs |
|---|---|
| Flatpak from Flathub | Brings its own runtime, so it runs on any distro. A big runtime for one app |
| .deb inside a distrobox | glibc lives in the box, not on my system |
| AppImage + `gcompat` | Still a glibc binary on musl. Flaky |
| Build it against musl | Flutter and vcpkg toolchains. Hours of building for one app |

I already run glibc apps in boxes on rootless podman. `webbox` is my Debian one, so RustDesk went there.

## 0x03. SETUP

Inside webbox, the official .deb from the 1.5.5 GitHub release:

```
wget https://github.com/rustdesk/rustdesk/releases/download/1.5.5/rustdesk-1.5.5-x86_64.deb
sudo apt install ./rustdesk-1.5.5-x86_64.deb
```

The box can already reach my X server thanks to the `xhost` line from [my last distrobox post](2026-12-15-distrobox-no-sound-alpine-linux.html), so the RustDesk window opened in dwm like any other app.

## 0x04. THE WARNING

First, what the host thinks this session is:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> echo $XDG_SESSION_TYPE
tty
<span class="p">x13 ~ $</span> loginctl show-session $XDG_SESSION_ID -p Type
Type=tty</div></div>

Then the same check from the box. My first attempt:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">webbox</div><div class="fz-pane-body"><span class="p">📦[fz1@webbox ~]$</span> distrobox enter rd -- sh -c 'echo $XDG_SESSION_TYPE; echo $DISPLAY'
env: ‘/usr/bin/distrobox’: No such file or directory</div></div>

I was already inside webbox. `distrobox` only exists on the host, and `rd` isn't even one of my boxes. Run the commands directly instead:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">webbox</div><div class="fz-pane-body"><span class="p">📦[fz1@webbox ~]$</span> echo $XDG_SESSION_TYPE; echo $DISPLAY; command -v loginctl || echo "no loginctl"
tty
:0
/usr/bin/loginctl</div></div>

`DISPLAY` is `:0`, so X works. Only the label is wrong.

## 0x05. ROOT CAUSE

| Step | Session type |
|---|---|
| I log in on a TTY. elogind registers the session, and `XDG_SESSION_TYPE` matches it | `tty` |
| `startx` starts X inside that same login session | still `tty` |
| distrobox carries my host environment into webbox | `tty` in the box too |

RustDesk reads that label, sees `tty`, and shows the warning. Log in through a display manager instead and the session starts out as `x11`. A DietPi user hit the same message after starting XFCE with `startx`, and logging in through LightDM gave them `x11` ([forum thread](https://dietpi.com/forum/t/rustdesk-unsupported-display-server-tty-x11-expected/25072)).

## 0x06. FIX

One export in `~/.xinitrc`. My whole desktop runs inside one D-Bus session, so the line goes inside that block, before `exec ssh-agent dwm`:

```
exec dbus-run-session sh -c '
	...
	# startx from a TTY makes elogind label the session "tty", not "x11".
	# RustDesk reads XDG_SESSION_TYPE and refuses to share the screen with
	# "Unsupported display server tty, x11 expected". Override the label here.
	export XDG_SESSION_TYPE=x11

	exec ssh-agent dwm
'
```

Exported there, the variable passes down to dwm and everything I open from it, distrobox shells included.

Exit dwm, `startx` again, check from the box:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">webbox</div><div class="fz-pane-body"><span class="p">📦[fz1@webbox ~]$</span> echo $XDG_SESSION_TYPE; echo $DISPLAY; command -v loginctl || echo "no loginctl"
x11
:0
/usr/bin/loginctl</div></div>

And RustDesk without the pink box:

<img src="../img/2026-12-16-rustdesk/after.webp" alt="The same RustDesk window after the fix. ID and one-time password redacted. The left panel no longer shows the warning" width="911" height="613" loading="lazy" style="height:auto;border:1px solid #333">

`loginctl` exists inside webbox too, and the export doesn't change what elogind has on record. The warning still went away, so on my setup the environment variable is what RustDesk goes by.

## 0x07. NOTE TO SELF

X was fine the whole time. `$DISPLAY` said `:0` from the first check. The warning was about a label, and the fix was one line. Next time an app complains about my session, check what it actually reads before installing a display manager.

Keep Moving Forward.
