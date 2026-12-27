# [Linux] A Lightweight WhatsApp Web Alternative on Alpine Linux: ZapFast

```
Date-published: 2026-12-27 16:54
Tags: #Linux
Related: 2026-12-27-oo7-gnome-keyring-alpine-linux-pam
```

---

> **TL;DR:** I wanted a lighter alternative to WhatsApp Web that would let me check my messages without sitting through its loading screen. I installed ZapFast, an unofficial native WhatsApp client, in Archbox on Alpine Linux. With oo7 handling the keyring on the host, it opens my existing chats from dmenu after login.

## 0x01. WHY WHATSAPP WEB FRUSTRATED ME

WhatsApp Web feels unnecessarily bloated on my ThinkPad X13.\
Every time I opened it, I had to sit through the same "Loading your chats" screen. Meanwhile, Telegram Desktop could get me straight into my conversations.

Sometimes I just wanted to read one message. I didn't want to keep a browser tab open and wait for it to load my chats again.

## 0x02. WHY I CHOSE ZAPFAST

I started looking for a lightweight WhatsApp client for Linux. I looked at WhoDat first, but ended up choosing ZapFast. I never installed WhoDat, so I can't compare their performance.

ZapFast is a native Rust application with an egui interface. It connects to WhatsApp as a linked device instead of loading WhatsApp Web in a browser window. That's the kind of client I was looking for.

## 0x03. RUNNING ZAPFAST ON ALPINE LINUX

I run Alpine Linux with dwm on a ThinkPad X13.\
Alpine uses musl libc, while the released Linux builds of ZapFast target glibc. The official installer doesn't support apk natively.

I considered trying gcompat or compiling ZapFast against musl. I didn't test either. I already had an Arch Linux container called `archbox` for glibc applications, so I used it rather than adding another layer.

ZapFast still runs as a native GUI application on my desktop. The executable runs inside the Arch container, not directly against the host's musl libc.

Enter the existing Arch Distrobox container from the Alpine host:

```sh
distrobox enter archbox
```

Inside Archbox, I used the installation command from the official ZapFast project:

```sh
curl -fsSL https://zapfast.rocks/install | sh
```

The installer configures the project's signed package repository and installs ZapFast using the distribution's package manager. That means I can update it through pacman along with my other Archbox packages.

I kept the package-manager installation instead of using an AppImage. The latter needs a new download for updates and doesn't solve the question of native musl compatibility.

Start the application from inside Archbox:

```sh
zapfast
```

The window opened on my dwm desktop, but I couldn't link my phone yet.

## 0x04. THE KEYRING PROBLEM

The first error was:

```text
org.freedesktop.DBus.Error.ServiceUnknown:
The name org.freedesktop.secrets was not provided by any .service files
```

<img src="../img/2026-12-27-lightweight-whatsapp-zapfast-alpine-linux-distrobox/secret-service-missing.webp" alt="ZapFast startup fails because org.freedesktop.secrets is unavailable on the session bus" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

ZapFast encrypts its local archive and saves the archive key in the operating system's keyring. On Linux, it accesses the keyring through D-Bus Secret Service.

I first installed GNOME Keyring on my Alpine host. The password prompts kept coming back, even after I closed ZapFast and tried `pkill gnome-keyring`. They kept stealing focus in dwm, so I removed the package.

Even uninstalling it left its daemon running in my desktop session. ZapFast now failed to save its archive key:

<img src="../img/2026-12-27-lightweight-whatsapp-zapfast-alpine-linux-distrobox/secret-service-api-error.webp" alt="ZapFast cannot save the archive key because the Secret Service API returns no result" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

After switching to oo7, I ran into another issue: installing just `oo7-server` and `oo7-pam` on Alpine v3.25 didn't install the helper needed to pass my TTY login password to the daemon on a cold boot.

The remaining error looked alarming:

```text
The archive is encrypted but its OS keyring key is missing.
Restore the original keyring; the archive has not been changed.
```

<img src="../img/2026-12-27-lightweight-whatsapp-zapfast-alpine-linux-distrobox/archive-key-missing.webp" alt="ZapFast reports a missing archive key after reboot while the keyring is locked" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

I did not reset the archive. The keyring was locked. Logging in again on TTY2 unlocked oo7 while dwm was still running on TTY1, and my chats came back. The same problem returned after a reboot.

The missing helper belonged to the parent oo7 package in Alpine v3.25's `0.7.3-r0` build. I installed the parent package on the host:

```sh
doas apk add oo7
```

That installed the missing PAM login helper. I rebooted and started dwm normally, with the oo7 daemon already configured in my X session.

For the commands, package ownership checks and the PAM troubleshooting, see my [oo7 on Alpine Linux post](2026-12-27-oo7-gnome-keyring-alpine-linux-pam.html).

## 0x05. MY CURRENT SETUP

I don't want to enter Archbox every time I need to check a message.

Inside Archbox, I exported the installed binary to my local bin directory:

```sh
distrobox-export --bin /usr/bin/zapfast --export-path ~/.local/bin
```

Distrobox creates a wrapper on the host that enters the container and launches the application. As long as `~/.local/bin` is in my desktop session's PATH, dmenu can find it just like my other commands.

Now I can type `zapfast` in dmenu and open it directly.

After the final reboot, I logged into my TTY, ran `startx`, and opened ZapFast.\
My existing chats appeared without asking me for another password.

<img src="../img/2026-12-27-lightweight-whatsapp-zapfast-alpine-linux-distrobox/zapfast-success-redacted.webp" alt="ZapFast running on Alpine Linux with dwm after the fix; chat content and identities redacted" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

The chat list and conversation contents are redacted in this screenshot.

I haven't measured startup time or RAM usage against WhatsApp Web, tested a native musl build, or compared it with WhoDat on this laptop. For now, this is the installation I actually use.

ZapFast is unofficial and the login screen warns that using it may be against WhatsApp's terms of service. I also use Distrobox for compatibility, not as a security sandbox. The app still has access to the host resources shared with the container, including my desktop session bus.

## References

* [ZapFast](https://zapfast.rocks/)
* [ZapFast downloads and Linux installation options](https://zapfast.rocks/download/)
* [ZapFast settings and files](https://zapfast.rocks/settings-and-files/)
* [Distrobox](https://distrobox.it/)

Keep Moving Forward.
