# [Linux] How to Install Minecraft Bedrock on Alpine Linux (Flatpak)

```
Date-published: 2026-12-23 21:30
Tags: #Linux
Related: 2026-12-18-launch-claude-desktop-dmenu-distrobox-alpine-linux 2026-12-16-rustdesk-display-server-tty-alpine-linux
```

---

> **TL;DR:** Minecraft Bedrock has no official Linux version, and Alpine Linux uses musl instead of glibc. An unofficial launcher on Flathub runs the Android version from your own Google Play account, and Flatpak brings the glibc it needs. You have to own Minecraft on Google Play.

I bought Minecraft on Google Play a while ago, during a sale.\
Tonight I wanted to play it on my laptop, a ThinkPad X13 running Alpine Linux and dwm.

This is my world running on it. The game comes from Google Play through my own account, so it's the original paid version and not a pirated copy.

<img src="../img/2026-12-23-minecraft-alpine-linux/in-world.webp" alt="Minecraft Bedrock running on Alpine Linux with dwm, a pig on a grass hill and a 60 FPS counter in the corner" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

## 0x01. WHAT YOU NEED

- Minecraft bought on Google Play. A copy from the Microsoft Store, Xbox or another store doesn't count here.
- Alpine Linux on x86_64 with a working desktop.
- The `community` repository enabled in `/etc/apk/repositories`, because that's where Alpine keeps the `flatpak` package.

The launcher is called Minecraft Bedrock Launcher, or `mcpelauncher`. It's a community project and has nothing to do with Mojang or Microsoft.\
A new Minecraft update can stop working until the launcher catches up, and the project itself advises against buying Minecraft only for this.

If you own Java Edition, you don't need any of this. The Alpine wiki has a page for [Prism Launcher](https://wiki.alpinelinux.org/wiki/Prism_Launcher).

## 0x02. WHY FLATPAK WORKS ON MUSL

The launcher isn't an emulator. It loads the Android version of the game directly and translates what the game asks from Android into something Linux understands. If you know Wine, it's the same kind of idea.

The catch is that the launcher is built for glibc, the C library most distributions use. Alpine Linux uses musl.

My first idea was distrobox, because [that's where my other glibc apps live](2026-12-18-launch-claude-desktop-dmenu-distrobox-alpine-linux.html).\
Flatpak turned out to be simpler for this one. A Flatpak app runs on top of a runtime that already includes glibc, so it doesn't matter which C library the host uses.

## 0x03. INSTALL FLATPAK AND THE LAUNCHER

I didn't have Flatpak on this laptop before tonight, so I started there:

```
doas apk add flatpak
```

Next, add Flathub, the repository that hosts the launcher:

```
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

Then install the launcher:

```
flatpak install --user flathub io.mrarm.mcpelauncher
```

`--user` installs it in my home directory, so these two commands don't need `doas`. The launcher is a 133 MiB download, and Flatpak also pulls in the runtime if you don't have it yet.

Now start it:

```
flatpak run io.mrarm.mcpelauncher
```

## 0x04. SIGN IN, WITH TWO DIFFERENT PASSWORDS

<img src="../img/2026-12-23-minecraft-alpine-linux/google-sign-in.webp" alt="Minecraft Bedrock Launcher sign in screen with a Sign in with Google button and a security notice about the access token" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

Click Sign in with Google and use the account that bought Minecraft. This is your normal Google password.

After that, the launcher asks for a second password. This one confused me at first, because I thought it wanted my Google password again.\
It doesn't. The second password encrypts the Google Play access token that the launcher keeps on your disk.

You can leave it blank. The launcher then generates a password and saves it in its own config, and it warns you that any program on your disk can reach the token.\
I'd set one. Make up a new password for it and don't reuse your Google password. I let [KeePassXC](2026-12-15-keepassxc-offline-password-manager.html) generate mine.

The launcher asks for that second password every time it starts:

<img src="../img/2026-12-23-minecraft-alpine-linux/unlock-credentials.webp" alt="Unlock Credentials screen in the launcher saying this is not your Google Account Password, with an empty password field" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

## 0x05. DOWNLOAD AND PLAY

Look at the version under the green button before you click it. The first time, the button downloads the game and then starts it.

<img src="../img/2026-12-23-minecraft-alpine-linux/launcher-play.webp" alt="Launcher v1.8.8 home screen with a Play button for Minecraft 1.26.70.3 and a warning that compatibility for 1.26.71.1 is unknown" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

I'm on launcher v1.8.8, which supports Minecraft 1.26.70.3.\
Google Play already had 1.26.71.1, and the red box says the launcher doesn't know yet if that one works. I stayed on 1.26.70.3.

If your button shows a version the launcher doesn't support, click the pencil next to the profile name and pick another one under Version.

<img src="../img/2026-12-23-minecraft-alpine-linux/main-menu.webp" alt="Minecraft Bedrock v26.70 main menu on Alpine Linux with Play, Settings, Realms and Marketplace buttons" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

The game calls itself v26.70 in the menu. It's the same version.

I haven't signed in to a Microsoft account in the game, so I only played in a local world and can't tell you how multiplayer behaves. The Flathub page says joining friends through Xbox Live usually times out or crashes the game.

## 0x06. OPEN IT FROM DMENU

I start everything from dmenu, and I don't want to type `flatpak run io.mrarm.mcpelauncher` every time.\
dmenu only lists programs it finds in `$PATH`, so I made a small script called `minecraft`:

```
printf '#!/bin/sh\nexec flatpak run io.mrarm.mcpelauncher "$@"\n' | doas tee /usr/local/bin/minecraft >/dev/null
doas chmod 755 /usr/local/bin/minecraft
```

The first line writes the script, and the second one makes it executable. Now I type `min` and press Enter:

<img src="../img/2026-12-23-minecraft-alpine-linux/dmenu-minecraft.webp" alt="dmenu bar with min typed in and minecraft highlighted in red" width="1280" height="24" loading="lazy" style="height:auto;border:1px solid #333">

## References

- [Minecraft Bedrock Launcher on Flathub](https://flathub.org/apps/io.mrarm.mcpelauncher)
- [mcpelauncher documentation](https://minecraft-linux.github.io/)
- [mcpelauncher releases](https://github.com/minecraft-linux/mcpelauncher-manifest/releases)
- [Flatpak on the Alpine Linux wiki](https://wiki.alpinelinux.org/wiki/Flatpak)

Keep Moving Forward.
