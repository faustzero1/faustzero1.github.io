# [Linux] GNOME Keyring Alternative on Alpine Linux: oo7 + PAM Auto-Unlock

```
Date-published: 2026-12-27 16:53
Tags: #Linux
Related: 2026-12-27-lightweight-whatsapp-zapfast-alpine-linux-distrobox
```

---

> **TL;DR:** I replaced GNOME Keyring with oo7 on Alpine Linux v3.25 to avoid repeated password prompts in dwm. Installing the parent package with `doas apk add oo7` fixed a missing PAM login helper in version 0.7.3-r0. The keyring now unlocks with my normal TTY login.

I wanted to run [ZapFast](2026-12-27-lightweight-whatsapp-zapfast-alpine-linux-distrobox.html), an unofficial native WhatsApp client, on my ThinkPad X13. The app runs in my Arch Linux Distrobox container, but it needs a keyring on the desktop.

This is the error I got when I first opened it:

```text
org.freedesktop.DBus.Error.ServiceUnknown:
The name org.freedesktop.secrets was not provided by any .service files
```

<img src="../img/2026-12-27-lightweight-whatsapp-zapfast-alpine-linux-distrobox/secret-service-missing.webp" alt="ZapFast startup fails because org.freedesktop.secrets is unavailable on the session bus" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

I run Alpine Linux with dwm and start X manually from a TTY. I don't use a display manager. I've omitted transient identifiers and irrelevant lines from the terminal excerpts below.

## 0x01. WHY I REPLACED GNOME KEYRING

I tried GNOME Keyring first. It opened a password prompt on ZapFast startup. I dismissed it, but it kept coming back, even after I closed ZapFast.

I tried killing the keyring:

```sh
pkill gnome-keyring
```

The popup kept appearing and stealing focus in dwm. I couldn't even switch to or interact with Firefox normally. All I wanted was to unlock the keyring with the password I was already entering at the TTY.

I'd had enough of the popup spam. Time for exterminatus:

```sh
doas apk del gnome-keyring
```

## 0x02. WHAT IS OO7?

The Secret Service is a D-Bus interface that desktop apps use to store and retrieve credentials. ZapFast uses it to keep the encryption key for its local chat archive.

oo7 is a Rust implementation of the Secret Service with its own daemon. It can replace GNOME Keyring, or a KDE keyring backend that exposes the same interface, for apps that use Secret Service. On Alpine Linux I can run it directly on the host without installing a desktop environment.

I wanted a keyring that fits my minimal dwm setup. I haven't measured oo7's memory usage against GNOME Keyring or KWallet.

PAM (Pluggable Authentication Modules) lets oo7 reuse the password from a normal login to unlock the encrypted keyring. The login program needs PAM support, and the keyring password must match the login password for this to work.

## 0x03. INSTALLING OO7 ON ALPINE LINUX

My first attempt was to install the server and PAM module separately.

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (Alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> doas apk add oo7-server oo7-pam
(1/6) Installing oo7-server (0.7.3-r0)
(2/6) Installing oo7-cli (0.7.3-r0)
(3/6) Installing oo7-portal (0.7.3-r0)
(4/6) Installing oo7-portal-openrc (0.7.3-r0)
(5/6) Installing oo7-server-openrc (0.7.3-r0)
(6/6) Installing oo7-pam (0.7.3-r0)</div>
</div>

That package selection is incomplete on Alpine Linux v3.25, as I found out later.

I initially ran `doas apk add linux-pam util-linux-login` but got an apk conflict between `util-linux-login` and the already installed `shadow-login`. I checked my existing login program instead:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (Alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> ldd /bin/login | grep pam
libpam.so.0 =&gt; /usr/lib/libpam.so.0
libpam_misc.so.0 =&gt; /usr/lib/libpam_misc.so.0</div>
</div>

The linked libraries confirmed that my existing login program already supports PAM. There was no reason to replace `shadow-login`.

Alpine keeps these vendor PAM configurations under `/usr/lib/pam.d/`. On my system, `/etc/pam.d/login` didn't exist.

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (Alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> grep -n pam_oo7 /usr/lib/pam.d/login \
    /usr/lib/pam.d/base-auth \
    /usr/lib/pam.d/base-session \
    /etc/pam.d/base-auth \
    /etc/pam.d/base-session 2&gt;/dev/null
/usr/lib/pam.d/base-auth:8:-auth optional pam_oo7.so
/usr/lib/pam.d/base-session:15:-session optional pam_oo7.so auto_start</div>
</div>

These are the matching lines from my PAM stack. Later I also checked the full session configuration and confirmed that the runtime-directory providers, including `pam_elogind.so`, were listed before `pam_oo7.so`.

I left the PAM files as they were.

I tried to start oo7 inside the current X session. It failed:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (Alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> /usr/libexec/oo7-daemon &amp;
Error: Zbus(NameTaken)</div>
</div>

The daemon reported that an instance was already running. ZapFast had also changed its error to:

```text
Could not save the archive key in the OS keyring:
Couldn't access platform storage: SS error: result not returned from SS API
```

<img src="../img/2026-12-27-lightweight-whatsapp-zapfast-alpine-linux-distrobox/secret-service-api-error.webp" alt="ZapFast cannot save the archive key because the Secret Service API returns no result" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

A D-Bus `ReadAlias` call for the default collection returned the object path `/`, and a subsequent attempt to read its `Locked` property failed because the login collection did not exist.

I had removed GNOME Keyring, so I wanted to know who actually owned the Secret Service name on D-Bus.

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (Alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> pid=$(dbus-send --session --print-reply \
    --dest=org.freedesktop.DBus \
    /org/freedesktop/DBus \
    org.freedesktop.DBus.GetConnectionUnixProcessID \
    string:org.freedesktop.secrets | awk '/uint32/ {print $2}')
<span class="p">x13 ~ $</span> readlink "/proc/$pid/exe"
/usr/bin/gnome-keyring-daemon (deleted)</div>
</div>

There it was.\
Uninstalling the package had removed the executable from disk, but the process was still alive and owned the D-Bus name.

I had even tried `oo7-daemon --replace --login` before finding this, and it still returned `NameTaken`.

After identifying the stale daemon, I switched to oo7 without restarting dwm. I don't remember the exact command I used to terminate the process. If you encounter the same problem, verify the PID first and terminate only the confirmed stale daemon with `kill -TERM "$pid"`. Don't delete your keyring files.

I initialized oo7 using the same password as my Linux login, through the daemon's `--login` option. Once oo7 took over, ZapFast could open my chats. Getting it to unlock automatically on the next login was a separate problem.

## 0x04. GETTING PAM AUTO-UNLOCK TO WORK

My `~/.xinitrc` already starts the entire desktop inside one D-Bus session with `dbus-run-session`. I added the daemon at the beginning of that session, before my other desktop programs.

The relevant lines look like this:

```sh
exec dbus-run-session sh -c '
    /usr/libexec/oo7-daemon &
    # Keep the rest of my existing startup commands here.
    exec ssh-agent dwm
'
```

This is an excerpt, not a replacement for the rest of my existing `.xinitrc`. The daemon and dwm inherit the same session bus.

I logged out, logged into my TTY and started X again, but ZapFast complained that the archive was encrypted and its key was missing. I checked the default collection's lock state using D-Bus:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (Alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> dbus-send --session --print-reply \
    --dest=org.freedesktop.secrets \
    /org/freedesktop/secrets/aliases/default \
    org.freedesktop.DBus.Properties.Get \
    string:org.freedesktop.Secret.Collection \
    string:Locked
   variant       boolean true</div>
</div>

The collection was locked. A login on TTY2 using my same user account and password unlocked it immediately. When I switched back to dwm on TTY1, I got `boolean false` and my chats came back.

That workaround told me something useful: the password and PAM module worked when the daemon was already running. The problem was the first login, before the daemon existed.

## 0x05. THE MISSING LOGIN HELPER

In oo7 v0.7.3, the PAM module can start a temporary helper called `oo7-daemon-login` when the main daemon is not running. The helper holds the login secret in memory and waits for the daemon to retrieve it. Its timeout is 120 seconds.

I initially suspected that I was taking too long to run `startx`. After a reboot, I started X within that window and the keyring was still locked. ZapFast showed the same archive-key error again.

<img src="../img/2026-12-27-lightweight-whatsapp-zapfast-alpine-linux-distrobox/archive-key-missing.webp" alt="ZapFast reports a missing archive key after reboot while the keyring is locked" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

Then I checked whether the helper actually existed:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (Alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> ls -l /usr/libexec/oo7-daemon*
-rwxr-xr-x    1 root     root       3987856 Nov 27 17:10 /usr/libexec/oo7-daemon
<span class="p">x13 ~ $</span> ldd /usr/libexec/oo7-daemon-login
/lib/ld-musl-x86_64.so.1: cannot load /usr/libexec/oo7-daemon-login: No such file or directory</div>
</div>

The main daemon was there, but the helper was missing.

I checked the Alpine package contents and compared the stable build with the Edge revision. In v3.25, the parent package `oo7-0.7.3-r0` owns the login helper. In Edge revision `0.7.3-r2`, the helper is included in `oo7-pam` instead.

I had installed only the two subpackages, so the helper never reached my system. This was a packaging issue on v3.25, not a missing PAM configuration.

That explains why a second TTY login could unlock an already running daemon, while the initial login couldn't hand the password over to it.

The fix on v3.25 is to install the parent package:

```sh
doas apk add oo7
```

I didn't need to upgrade to Edge, change the PAM stack or store a password in my startup script.

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (Alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> apk info -W /usr/libexec/oo7-daemon-login
/usr/libexec/oo7-daemon-login is owned by oo7-0.7.3-r0</div>
</div>

I rebooted, logged in once, ran `startx` and opened ZapFast.\
This time it went straight to my existing chats.

I ran the same D-Bus lock-state check again:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (Alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> dbus-send --session --print-reply \
    --dest=org.freedesktop.secrets \
    /org/freedesktop/secrets/aliases/default \
    org.freedesktop.DBus.Properties.Get \
    string:org.freedesktop.Secret.Collection \
    string:Locked
   variant       boolean false</div>
</div>

I didn't need a second TTY login or an additional password prompt. The existing encrypted archive was readable again.

<img src="../img/2026-12-27-lightweight-whatsapp-zapfast-alpine-linux-distrobox/zapfast-success-redacted.webp" alt="ZapFast running on Alpine Linux with dwm after the fix; chat content and identities redacted" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

The chat list and conversation contents are redacted in this screenshot.

If you run Alpine Linux v3.25 with the same package revision and use another desktop app that needs Secret Service, check for the login helper before changing anything in PAM. On a fresh setup, start with the parent `oo7` package rather than just its server and PAM subpackages.

## References

* [oo7 PAM module](https://docs.rs/crate/oo7-pam/latest)
* [PAM socket and login helper source](https://docs.rs/crate/oo7-pam/latest/source/src/socket.rs)
* [oo7 login helper source (120-second timeout)](https://docs.rs/crate/oo7-daemon/latest/source/src/login.rs)
* [Alpine v3.25 oo7 package contents](https://pkgs.alpinelinux.org/contents?arch=x86_64&branch=v3.25&name=oo7&repo=community)
* [Alpine Edge oo7-pam package contents](https://pkgs.alpinelinux.org/contents?arch=x86_64&branch=edge&name=oo7-pam&repo=community)
* [Alpine stable build log (0.7.3-r0)](https://build.alpinelinux.org/buildlogs/build-3-25-x86_64/community/oo7/oo7-0.7.3-r0.log)
* [Alpine Edge build log (0.7.3-r2)](https://build.alpinelinux.org/buildlogs/build-edge-x86_64/community/oo7/oo7-0.7.3-r2.log)

Keep Moving Forward.
