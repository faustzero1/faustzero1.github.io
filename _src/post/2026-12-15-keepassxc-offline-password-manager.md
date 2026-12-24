# [Security] My offline password manager setup: KeePassXC + KeePassDX

```
Date-published: 2026-12-15 12:30
Tags: #Security
Related: 2026-12-19-empty-root-password-linux-hardening 2026-12-15-git-ssh-passphrase-ssh-agent-no-systemd
```

---

## 0x01. ONE FILE

All my passwords live in one encrypted `.kdbx` file. On my laptop (Alpine Linux, ThinkPad X13) I open it with KeePassXC. On my Android phone I open the same file with KeePassDX.

No account to create, no vault sitting on someone else's server, no subscription. $0.

## 0x02. WHY LOCAL

In February 2026, researchers from ETH Zurich tested cloud password managers under one assumption: the server is already controlled by an attacker. They found 12 attack scenarios in Bitwarden, 7 in LastPass and 6 in Dashlane ([source](https://www.paubox.com/blog/vulnerabilities-found-in-major-password-managers-expose-user-vaults)).

A local file removes that whole class of attack. There is no server to take over.

| | Google PM | Bitwarden | KeePassXC |
|---|---|---|---|
| Server | Google's | Bitwarden's | **none** |
| Account | Google account | required | **not needed** |
| Open source | no | yes | **yes** |
| Price | $0 | free, paid Premium | **$0** |
| Format | CSV export | CSV / JSON export | **KDBX, open format** |

Bitwarden is still a good choice if you need to share a vault with family or a team. For one person, a file is enough.

## 0x03. INSTALL

```
doas apk add keepassxc                    # Alpine
sudo apt install keepassxc                # Debian / Ubuntu
sudo pacman -S keepassxc                  # Arch
winget install KeePassXCTeam.KeePassXC    # Windows
brew install --cask keepassxc             # macOS
```

On Android: KeePassDX from F-Droid or the Play Store. My install is KeePassXC 2.8.0, about 9 MB.

<img src="../img/2026-12-15-keepassxc/term.webp" alt="Terminal on Alpine: keepassxc --version shows KeePassXC 2.8.0, apk info shows 9032 KiB installed" width="903" height="309" loading="lazy" style="height:auto;border:1px solid #333">

## 0x04. MY SETUP

1. `Database → New Database`. Save it in a folder that is easy to back up.
2. Keep the defaults: KDBX 4, AES-256, Argon2d. Mine runs 128 MiB of memory, 4 threads, and the 1-second benchmark. Unlocking takes me about a second, and every guess costs an attacker about that much too.
3. Master password: a passphrase of 5+ random words.

<img src="../img/2026-12-15-keepassxc/enc.webp" alt="KeePassXC encryption settings: KDBX 4, AES 256-bit, Argon2d, 17 transform rounds, 128 MiB memory, 4 threads" width="1035" height="510" loading="lazy" style="height:auto;border:1px solid #333">

<img src="../img/2026-12-15-keepassxc/cred.webp" alt="KeePassXC database credentials: password set, no key file, no challenge-response" width="875" height="368" loading="lazy" style="height:auto;border:1px solid #333">

Coming from Chrome or Bitwarden? Export a CSV, then `Database → Import`. Delete the CSV afterwards.

To be honest about the gap: I'm still on a master password only. A key file or a YubiKey is my next upgrade.

## 0x05. SYNC (OPTIONAL)

Laptop only? Skip this part.

I copy the `.kdbx` file to my phone by hand and open it in KeePassDX with the same master password. The rule that keeps it sane: edit on one device only. The phone is for reading and autofill.

If you edit on both by accident, use `Database → Merge from Database` instead of overwriting the file. Want it automatic: Syncthing over LAN, or the Remote Sync feature that is new in KeePassXC 2.8.

<img src="../img/2026-12-15-keepassxc/phone.webp" alt="KeePassDX on Android showing the vault groups, entry list cropped out" width="540" height="708" loading="lazy" style="height:auto;border:1px solid #333;width:min(100%,300px)">

## 0x06. OPSEC

- Forget the master password and the vault is gone for good. No server means no reset button.
- Back up the `.kdbx` file to two different places. The contents stay encrypted.
- Turn on auto-lock: `Settings → Security`, lock databases after inactivity.
- Don't screenshot your entries. KeePassDX blocks screenshots unless Screenshot mode is on.

## 0x07. MORE THAN PASSWORDS

Built in, no premium tier: TOTP codes inside entries, browser autofill through KeePassXC-Browser, passkeys, an SSH agent (plus key generation since 2.8), and Secret Service to replace gnome-keyring.

One caveat on TOTP: keeping 2FA codes in the same file as the passwords is convenient, but if the vault leaks, both go with it. For your most critical accounts, keep 2FA somewhere else.

Download: [keepassxc.org](https://keepassxc.org/download). Android: [keepassdx.com](https://www.keepassdx.com).

Keep Moving Forward.
