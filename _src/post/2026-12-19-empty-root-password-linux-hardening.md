# [OPSEC] Linux Hardening: Find and Fix an Empty Root Password

```
Date-published: 2026-12-19 22:50
Tags: #OPSEC
Related: 2026-12-15-keepassxc-offline-password-manager 2026-12-19-loginctl-reboot-without-sudo-doas
```

---

> **TL;DR:** On my Linux laptop, `su` dropped me into a root shell without asking for a password. The root entry in `/etc/shadow` had an empty password field, so anyone at my keyboard could become root. I locked the root account with `passwd -l root`, and now every admin task goes through doas with my own password.

## 0x01. su LET ME IN WITHOUT A PASSWORD

My laptop is a ThinkPad X13 running Alpine Linux. Tonight I opened st, typed `su` and pressed Enter, expecting a password prompt. There wasn't one:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> su
<span class="p">x13 /home/fz1 $</span> whoami
root</div></div>

Everything below was tested on Alpine, but the check and the fix work on any Linux distro. Section 0x05 covers the differences.

## 0x02. TWO ACCOUNTS, TWO PASSWORDS

My first thought was that this couldn't be right, because I type a password every time I log in. But that's the password for `fz1`, my user. `root` is a separate account with its own password, stored in `/etc/shadow`.

Each line in that file is one account, with fields separated by colons. The first field is the username and the second is the password hash. Reading the file needs root, so I used doas:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> doas grep '^root:' /etc/shadow
doas (fz1@x13) password:
root:::0:::::</div></div>

The second field is empty, between `root:` and the next colon. The shadow(5) man page says what that means: the account can log in without a password. So `su` had nothing to check and let me straight in.

On Alpine, `su` isn't always the busybox one. Mine is a real setuid binary from the shadow-login package:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> ls -l $(which su)
-rwsr-xr-x    1 root     root         40696 Nov 25 13:37 /bin/su
<span class="p">x13 ~ $</span> apk info --who-owns /bin/su
/bin/su is owned by shadow-login-4.20.4-r1</div></div>

As far as I remember, I set a root password when I ran `setup-alpine`, and logging in as root on a TTY used to work with it. At some point after that, the field got emptied. I don't know what did it, and I didn't dig into it for this post.

I also checked my doas config, in case a rule there was letting me through. The only active line is:

```
permit persist :wheel
```

That rule lets members of the `wheel` group run commands as root after typing their own password, and `persist` skips the prompt for a while after a successful one. It asks for a password, so doas wasn't the cause. It's also what makes the fix below safe.

## 0x03. WHY THIS IS AN OPSEC PROBLEM

For a laptop, the main threat here is someone with physical access. Picture the machine unlocked on a café table while I order, or anyone at home sitting down at it for a minute. With an empty root password they don't need an exploit and they don't need my password. They type `su`, they're root, and they can read every file on the disk or leave something behind.

I don't run sshd, so this was only reachable from the keyboard. On a laptop, that's still enough.

## 0x04. LOCK root, KEEP doas

There were two ways to fix it:

- **Give root a password** with `doas passwd root`. `su` and TTY root login work again, but that's one more password to protect, on a username every attacker already knows.
- **Lock root** with `doas passwd -l root`. Nobody can log in as root with a password at all. Admin work goes through doas with my own password, and doas logs each use to syslog unless a rule says `nolog`.

I picked locking. doas had just worked for the `grep` above, so I knew I wouldn't lock myself out.

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> doas passwd -l root
passwd: password changed.
<span class="p">x13 ~ $</span> su
Password:
su: Authentication failure</div></div>

`passwd -l` doesn't ask for a new password, which confused me for a second. It puts a `!` in front of the stored password, and no password can ever match that. The shadow file shows it now:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> doas grep '^root:' /etc/shadow
doas (fz1@x13) password:
root:!:::::::</div></div>

So `su` failing is the fix working, not a new bug. Logging in as root on a TTY fails now too, which is what I want.

When I need a root shell, I have two commands:

- `doas -s` starts a root shell but keeps my working directory.
- `doas su -` starts a full login shell as root, in `/root` with root's own profile.

The second one works even with root locked. doas asks for my password and runs `su` as root, and `su` doesn't ask root for a password:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> doas su -
doas (fz1@x13) password:
-sh: can't access tty; job control turned off
<span class="p">x13:~#</span> whoami
root</div></div>

The `can't access tty` line threw me the first time, and I thought I wasn't in. That warning comes from the shell, and the root shell works fine. I didn't look into why job control is off there.

## 0x05. OTHER DISTROS

The check is the same everywhere: look at the second field of root's line in `/etc/shadow`. If it's empty, anyone can become root without a password.

Most distros use sudo instead of doas. These are the same steps with sudo:

| Task | doas | sudo |
|---|---|---|
| Check root's password field | `doas grep '^root:' /etc/shadow` | `sudo grep '^root:' /etc/shadow` |
| Lock root | `doas passwd -l root` | `sudo passwd -l root` |
| Root shell | `doas -s` | `sudo -s` |
| Root login shell | `doas su -` | `sudo -i` |

I only tested the doas column.

Two things to know before you lock root on another distro:

- Make sure your own user can already get root through sudo or doas. If it can't, locking root locks you out of admin work, and you'd need a live USB to fix it.
- On distros where `su` goes through PAM, an empty password is only accepted if the `pam_unix` line has the `nullok` option. I didn't test how that behaves on any distro but Alpine, so check your own `/etc/pam.d/` files rather than trusting my guess.

One more limit, from the passwd(1) man page: `passwd -l` only locks the password. It doesn't stop other ways in, like an SSH key in `/root/.ssh/authorized_keys`. If you run sshd, check that file and set `PermitRootLogin no` too.

## 0x06. REFERENCES

- [shadow(5) man page](https://man7.org/linux/man-pages/man5/shadow.5.html)
- [passwd(1) man page](https://man7.org/linux/man-pages/man1/passwd.1.html)
- [doas.conf(5) man page](https://man.openbsd.org/doas.conf.5)
- [pam_unix(8) man page](https://man7.org/linux/man-pages/man8/pam_unix.8.html)

Keep Moving Forward.
