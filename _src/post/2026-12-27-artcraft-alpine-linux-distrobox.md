# [Linux] How I Installed ArtCraft on Alpine Linux with Distrobox

```
Date-published: 2026-12-27 19:26
Tags: #Linux
```

---

> **TL;DR:** I moved ArtCraft Launcher from Flatpak to my existing Arch Linux Distrobox on Alpine Linux. The launcher downloaded the apps but failed to install them with error 127 because of shell and Polkit issues inside the container. I installed the downloaded Arch packages with pacman instead.

## 0x01. WHY DISTROBOX?

ArtCraft caught my attention as a FOSS alternative to Adobe's creative suite and Figma. I wanted to try ArtCraft on my ThinkPad X13, mostly PhotoCraft for image editing and FigCraft for interface design.\
My daily driver is Alpine Linux with musl, OpenRC, BusyBox and dwm.

ArtCraft distributes its launcher in several Linux package formats. I initially downloaded the official Flatpak bundle and installed it with `flatpak install`. Along with the launcher came a set of system-wide Flatpak runtimes.

I already had an Arch Linux Distrobox container called `archbox`, running on rootless Podman. I use it for applications that need a glibc environment. Rather than maintain another set of runtimes for ArtCraft, I decided to reuse it.

I considered AppImage and the tarball as well. An Arch package made more sense for this setup because pacman tracks the installed files and can manage declared dependencies. With a standalone tarball I would have to manage those files myself, and an AppImage would mean managing another executable separately.

I also considered an AUR installation through yay, but dropped the idea before trying it. I didn't want to spend time compiling Rust crates when upstream already provided prebuilt packages. An AUR package that repackages a prebuilt binary would be a different option, but I didn't verify one.

First, I removed the system-wide ArtCraft Flatpak on the Alpine host:

```sh
flatpak uninstall --system ai.storyteller.artcraft-launcher
flatpak uninstall --system --unused
```

Both operations completed successfully. The second command removed six unused runtime refs, including the Freedesktop platform, graphics extensions, locale and additional codecs.

My Steam and Minecraft Bedrock Launcher Flatpaks were installed at user scope, so I left them alone. I didn't remove the ArtCraft remote itself or uninstall Flatpak.

I haven't benchmarked the disk footprint, startup time or memory usage of either installation. Reusing Archbox was a packaging decision for my existing setup, not proof that Distrobox is always lighter than Flatpak.

## 0x02. INSTALLING THE LAUNCHER

I downloaded the prebuilt Arch package for ArtCraft Launcher 0.21.3 from the [official Linux downloads page](https://getartcraft.com/linux).

I could have used the upstream package repository instead, but I didn't want to configure another repository and its signing key just for this suite. This means pacman will not automatically fetch new ArtCraft releases from that repository when I run `pacman -Syu`.

Enter Archbox from the Alpine host:

```sh
distrobox enter archbox
```

From the directory containing the downloaded package, I installed the launcher inside Archbox:

```sh
sudo pacman -U artcraft-launcher-0.21.3-linux-x86_64.pkg.tar.zst
```

Unlike building from Rust source, this installs the already compiled package. Pacman handles the package inside Archbox; apk on the Alpine host remains untouched.

Still inside Archbox, I exported the launcher binary so I could open it from dmenu:

```sh
distrobox-export --bin /usr/bin/artcraft-launcher --export-path ~/.local/bin
```

Distrobox creates a wrapper in my local bin directory that launches the executable inside the container. With that directory in my desktop session's PATH, I can run `artcraft-launcher` from dmenu.

The launcher opened normally. The problem started when I tried to install the apps themselves.

## 0x03. TROUBLESHOOTING ERROR 127

Both PhotoCraft and FigCraft failed with the same message:

```text
the system installer stopped with error 127 (usually refused permission or no polkit authentication agent)
```

<img src="../img/2026-12-27-artcraft-alpine-linux-distrobox/photocraft-install-error.webp" alt="ArtCraft Launcher reports installer error 127 while installing PhotoCraft 0.24.6" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

<img src="../img/2026-12-27-artcraft-alpine-linux-distrobox/figcraft-install-error.webp" alt="FigCraft 0.21.0 fails to install with the same error 127" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

I started by checking whether `pkexec` was available inside Archbox. Polkit is used by desktop applications to request authorization for privileged operations; `pkexec` runs a program as another user after authorization.

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (Archbox)</div><div class="fz-pane-body"><span class="p">fz1 ~ $</span> command -v pkexec
/usr/sbin/pkexec
<span class="p">fz1 ~ $</span> pkexec --disable-internal-agent /usr/bin/id
The value for the SHELL variable was not found in the /etc/shells file

This incident has been reported.
<span class="p">fz1 ~ $</span> echo $?
127
<span class="p">fz1 ~ $</span> sudo id
uid=0(root) gid=0(root) groups=0(root)</div>
</div>

The executable existed, but it rejected the shell environment before it could request authorization. The exit code matched the launcher's error. Meanwhile, sudo worked inside the container.

Next, I checked the launcher log. These were the relevant download and failure lines (excerpted; the local home path is shortened):

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (Archbox)</div><div class="fz-pane-body"><span class="p">fz1 ~ $</span> tail -n 60 ~/.local/share/artcraft-launcher/logs/artcraft-launcher.log
[2026-12-27T10:17:23Z INFO  artcraft_launcher_native::install] PhotoCraft: download ready (~/.cache/artcraft-launcher/downloads/photocraft-0.24.6-linux-x86_64.pkg.tar.zst), running installer...
[2026-12-27T10:17:23Z ERROR artcraft_launcher_native::install] PhotoCraft: installation failed: the system installer stopped with error 127 (usually refused permission or no polkit authentication agent)
[2026-12-27T10:18:19Z INFO  artcraft_launcher_native::install] FigCraft: download ready (~/.cache/artcraft-launcher/downloads/figcraft-0.21.0-linux-x86_64.pkg.tar.zst), running installer...
[2026-12-27T10:18:19Z ERROR artcraft_launcher_native::install] FigCraft: installation failed: the system installer stopped with error 127 (usually refused permission or no polkit authentication agent)</div>
</div>

The downloads had already completed. The failure happened during the system installation, not during the download.

I checked the shell variable against the allowed shells inside Archbox:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (Archbox)</div><div class="fz-pane-body"><span class="p">fz1 ~ $</span> echo "$SHELL"
/usr/sbin/sh
<span class="p">fz1 ~ $</span> cat /etc/shells
<span class="c"># Pathnames of valid login shells.</span>
<span class="c"># See shells(5) for details.</span>

/bin/sh
/bin/bash
/bin/rbash
/usr/bin/sh
/usr/bin/bash
/usr/bin/rbash
/usr/bin/systemd-home-fallback-shell
<span class="p">fz1 ~ $</span> SHELL=/bin/bash pkexec --disable-internal-agent /usr/bin/id
Error getting authority: Error initializing authority: Could not connect: No such file or directory</div>
</div>

My environment had `SHELL=/usr/sbin/sh`, which wasn't listed in the container's `/etc/shells`. Overriding it with `/bin/bash` got past the first error, but exposed another one: pkexec could not connect to the Polkit authority.

I found a similar error in [Distrobox issue #350](https://github.com/89luca89/distrobox/issues/350), where the maintainer discussed the need for a separate D-Bus setup for Polkit inside a container.

By then I had already installed PhotoCraft and FigCraft from the cache, as described in the next section. I still wanted the GUI installation to work, so I tried opening the launcher with the shell override:

```sh
SHELL=/bin/bash /usr/bin/artcraft-launcher
```

WordCraft still failed to install.

<img src="../img/2026-12-27-artcraft-alpine-linux-distrobox/wordcraft-install-error.webp" alt="WordCraft 0.22.0 installation still fails after launching ArtCraft with SHELL set to Bash" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

My exported launcher wrapper already looked like this:

```sh
#!/bin/sh
exec distrobox-enter --name archbox -- \
    env SHELL=/bin/bash /usr/bin/artcraft-launcher "$@"
```

The override was already being passed to the launcher inside Archbox. Retrying from the exported launcher didn't solve the remaining authorization problem either.

<img src="../img/2026-12-27-artcraft-alpine-linux-distrobox/launcher-retry-error.webp" alt="ArtCraft Launcher still reports error 127 when retrying WordCraft from the app catalog" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

At this point I knew that the GUI installer was failing, sudo was working, and the downloaded packages were still in the cache. I didn't need to solve the entire Polkit setup to install the apps.

## 0x04. INSTALLING FROM THE CACHE

I went back to the terminal inside Archbox and reused the packages downloaded by ArtCraft Launcher:

```sh
cd ~/.cache/artcraft-launcher/downloads
sudo pacman -U \
    photocraft-0.24.6-linux-x86_64.pkg.tar.zst \
    figcraft-0.21.0-linux-x86_64.pkg.tar.zst
```

Both installations worked.\
Pacman installed the prebuilt Arch packages directly through sudo.

After the shell override failed with WordCraft, I repeated the same cache-based installation for WordCraft 0.22.0.

The launcher had handled the download. I was using the cached package instead of its privileged installation step.

For subsequent releases, I can inspect the cache with:

```sh
ls -lh ~/.cache/artcraft-launcher/downloads/
```

Then install the specific upstream package with `sudo pacman -U` from inside Archbox, using its actual filename. The versions above are the ones from this troubleshooting session, not universal filenames for future releases.

## 0x05. THE RESULT

ArtCraft Launcher recognized all three apps after the manual installations. PhotoCraft 0.24.6 and FigCraft 0.21.0 now had Open buttons, and WordCraft 0.22.0 showed its installed version.

<img src="../img/2026-12-27-artcraft-alpine-linux-distrobox/launcher-installed-apps.webp" alt="ArtCraft Launcher recognizes the installed FigCraft, PhotoCraft and WordCraft packages" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

I opened FigCraft and created a rectangle in a new design file:

<img src="../img/2026-12-27-artcraft-alpine-linux-distrobox/figcraft-home.webp" alt="FigCraft home screen running on Alpine Linux with dwm through Archbox" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

<img src="../img/2026-12-27-artcraft-alpine-linux-distrobox/figcraft-canvas.webp" alt="FigCraft editor with a rectangle on a new design canvas" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

I also opened PhotoCraft and created a blank 1920 by 1080 canvas:

<img src="../img/2026-12-27-artcraft-alpine-linux-distrobox/photocraft-canvas.webp" alt="PhotoCraft editor with a blank 1920 by 1080 document running through Archbox" width="1920" height="1080" loading="lazy" style="height:auto;border:1px solid #333">

I verified WordCraft's installation in the launcher, but haven't tested its editor yet. I also haven't tested every feature or file format in either of the other apps.

This isn't a complete fix for Polkit, and the graphical installation button still doesn't work in my setup.\
For now, I can use the launcher to browse and download new releases, then install the cached packages through pacman when needed. I haven't tested an actual update yet.

If I decide that fully automatic updates are worth setting up a separate repository later, I can revisit that option. For now, the applications I wanted are installed in my existing Archbox without compiling them from source or changing my Alpine host's authentication setup.

## References

* [ArtCraft](https://getartcraft.com/)
* [ArtCraft Linux downloads](https://getartcraft.com/linux)
* [ArtCraft Launcher source](https://github.com/storytold/craft-launcher/blob/main/README.md)
* [Distrobox: Polkit issue #350](https://github.com/89luca89/distrobox/issues/350)
* [Distrobox export documentation](https://distrobox.it/usage/distrobox-export/)
* [pkexec manual](https://man.archlinux.org/man/pkexec.1)
* [Using Flatpak](https://docs.flatpak.org/en/latest/using-flatpak.html)

Keep Moving Forward.
