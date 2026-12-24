# [Linux] Launch Claude Desktop from dmenu via distrobox on Alpine Linux

```
Date-published: 2026-12-18 16:44
Tags: #Linux
Related: 2026-12-23-minecraft-bedrock-alpine-linux-flatpak 2026-12-16-rustdesk-display-server-tty-alpine-linux
```

---

> **TL;DR:** Claude Desktop lives in webbox, a Debian distrobox on my Alpine Linux laptop, so opening it meant a terminal, `distrobox enter webbox`, then `claude-desktop`. dmenu only lists programs in `$PATH`, and that binary was inside the container. `distrobox-export --bin` put a small launcher in `~/.local/bin`, and dmenu found it right away.

## 0x01. THE FRICTION

My laptop runs Alpine Linux, which ships musl instead of glibc, so the glibc apps I need live in distrobox containers on rootless podman. I wrote about one of them, archbox, in [my distrobox no sound post](2026-12-15-distrobox-no-sound-alpine-linux.html). This one is about webbox, a Debian 13 (trixie) box I first made to run Cisco Packet Tracer. Claude Desktop lives there now too. I downloaded the official Linux `.deb` from [claude.com/download](https://claude.com/download) and installed it with `apt` inside the box.

Everything else on my dwm desktop starts from dmenu: I type a few letters of the name and press Enter. Claude Desktop was the exception. I had to open `st`, run `distrobox enter webbox`, and only then run `claude-desktop`.

## 0x02. WHY DMENU COULDN'T SEE IT

`dmenu_run` doesn't search the whole system. It calls a small script, `dmenu_path`, which lists the executable files in every directory of `$PATH`, drops duplicates, and keeps that list in `~/.cache/dmenu_run`. What you see in dmenu is that list.

`claude-desktop` sits in `/usr/bin` inside webbox. The `/usr/bin` that dmenu reads on the host is Alpine's, so the name never made it into the list.

A while back I tried `distrobox-export --app`. That one creates a `.desktop` file, the launcher format that app menus in desktop environments read. `dmenu_run` doesn't read `.desktop` files at all, only executables in `$PATH`, so it didn't help.

## 0x03. THE FIX: distrobox-export --bin

`distrobox-export --bin` exports a single program instead of a menu entry. You run it inside the container, and it writes a small wrapper script on the host side that enters the container and starts the program for you. You also have to tell it where to put that script, which is what `--export-path` is for.

Inside webbox, on distrobox 1.8.2.5:

```
distrobox-export --bin /usr/bin/claude-desktop --export-path ~/.local/bin
```

- `--bin` takes the full path of the program inside the container.
- `--export-path ~/.local/bin` is where the wrapper goes. distrobox shares my home directory with the box, so `~/.local/bin` inside webbox is the same folder as `~/.local/bin` on Alpine.

That folder was already in my `$PATH`, set in `~/.profile`, which my login shell reads before I run `startx`. dwm inherits that `$PATH`, and so does every dmenu it starts.

I opened dmenu, typed `claude-`, and there it was:

<img src="../img/2026-12-18-dmenu-distrobox/dmenu-claude-desktop.webp" alt="dmenu bar on my dwm desktop with claude- typed in and claude-desktop highlighted in red" width="850" height="26" loading="lazy" style="height:auto;border:1px solid #333">

I didn't delete `~/.cache/dmenu_run` first. `dmenu_path` rebuilds the cached list when a directory in `$PATH` has changed since the cache was written, and adding the wrapper changed `~/.local/bin`. I also skipped a dwm keybinding for it. I already start everything from dmenu, so I don't need one.

## 0x04. REFERENCES

- [distrobox-export, distrobox documentation](https://github.com/89luca89/distrobox/blob/main/docs/usage/distrobox-export.md)
- [dmenu_path, dmenu source](https://git.suckless.org/dmenu/file/dmenu_path.html)
- [Download Claude](https://claude.com/download)

Keep Moving Forward.
