# [Linux] Reboot Without sudo or doas Using loginctl on a Minimal Linux Setup

```
Date-published: 2026-12-19 21:30
Tags: #Linux
Related: 2026-12-16-rustdesk-display-server-tty-alpine-linux 2026-12-15-git-ssh-passphrase-ssh-agent-no-systemd
```

---

> **TL;DR:** A bare window manager like dwm has no power button, and the usual advice is a sudo or doas rule that lets you run `reboot` without a password. If your distro runs elogind, you don't need it: `loginctl reboot` and `loginctl poweroff` work as a normal user, because elogind and polkit let the person sitting at the machine shut it down.

## 0x01. NO POWER BUTTON

My laptop runs Alpine Linux with dwm, st and dmenu. There's no desktop environment, so there's no menu with a Restart button in the corner. Rebooting meant `doas reboot` in a terminal.

The fix you find in most dotfiles is a rule in `/etc/doas.conf` (or sudoers) like `permit nopass youruser cmd reboot`, so the command runs as root without asking for a password. My `doas.conf` has one line, `permit persist :wheel`, and it turns out it doesn't need a second one.

## 0x02. WHY loginctl NEEDS NO ROOT

elogind is the piece that keeps track of who is logged in. It's logind cut out of systemd so that distros without systemd (Alpine with OpenRC, in my case) can still have it. When I log in on the TTY and run `startx`, elogind registers that as a session:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> echo $XDG_SESSION_ID
c1</div></div>

If that prints nothing, you have no elogind session and the rest of this post won't work for you.

The other piece is polkit, which decides who may ask elogind to do things like reboot. On Alpine it comes as `polkit-elogind`:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> apk info -e polkit
polkit-elogind</div></div>

The default rule is simple: a user in an active local session, meaning the person actually sitting at the machine, may reboot or power it off. So `loginctl reboot` asks elogind to do it, polkit says yes, and nothing ever runs as my user with root rights.

## 0x03. THE COMMANDS

```
loginctl reboot
loginctl poweroff
```

- `loginctl reboot` restarts the machine.
- `loginctl poweroff` shuts it down.

I run them from dmenu. `dmenu_run` passes whatever you type to the shell, so typing `loginctl reboot` and pressing Enter is enough. I didn't bind them to keys in dwm, since dmenu already gets me there in a few letters.

Both worked on my machine as a normal user, no password prompt.

## 0x04. OTHER DISTROS

This isn't an Alpine trick. It depends on the login manager your distro uses:

| Distro setup | Command |
|---|---|
| elogind (Alpine, Artix, Void or Gentoo with elogind installed) | `loginctl reboot` |
| systemd (Arch, Debian, Fedora) | `systemctl reboot` |
| Neither | Back to a sudo or doas rule |

I only tested the Alpine row. The rest follows from how elogind and systemd-logind work, so check `echo $XDG_SESSION_ID` on your own machine first.

## References

- [loginctl(1) man page](https://man7.org/linux/man-pages/man1/loginctl.1.html)
- [elogind on GitHub](https://github.com/elogind/elogind)

Keep Moving Forward.
