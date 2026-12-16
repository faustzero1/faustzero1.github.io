# [Linux] ThinkPad TrackPoint sensitivity on Alpine Linux without sysfs

```
Date-published: 2026-12-16 14:33
Date-written: 2026-12-17
Tags: #Linux
```

---

> **TL;DR:** The TrackPoint on my ThinkPad X13 Gen 1 barely moved under a light push and shot across the screen under a harder one. It shows up as `ETPS/2 Elantech TrackPoint`, and the kernel gives it no `sensitivity` file to tune. A libinput quirk (`AttrTrackpointMultiplier=1.75`) fixed the range, and `AccelSpeed 0.1` in an Xorg config fixed the feel.

## 0x01. WHY

I want to stop reaching for the mouse. My laptop is a ThinkPad X13 Gen 1 running Alpine Linux (kernel 7.3.8-0-lts) with dwm, which I start with `startx` from a TTY. The TrackPoint sits in the middle of the keyboard, so with it working well my hands could stay on the laptop all day.

It wasn't working well. A light push barely moved the cursor, and pushing a little harder sent it flying past whatever I was aiming at.

## 0x02. WHICH STICK IS THIS

Most TrackPoint guides for Linux tell you to write a number into a `sensitivity` file under `/sys/bus/serio/devices/`. Before trying that, I checked what I actually have:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> doas apk add xinput
<span class="p">x13 ~ $</span> xinput list | grep -i trackpoint
⎜   ↳ ETPS/2 Elantech TrackPoint              	id=16	[slave  pointer  (2)]
<span class="p">x13 ~ $</span> ls /sys/bus/serio/devices/serio*/ | grep -E 'sensitivity|speed'
<span class="p">x13 ~ $</span></div></div>

`xinput` lists the input devices X knows about, and it gave me the stick's name and ID. The `ls` printed nothing, so there is no `sensitivity` or `speed` file to write to.

The name is the clue. Sticks that go through the kernel's TrackPoint driver show up as `TPPS/2 ...`, and that driver is the one that can create those files. Mine is `ETPS/2 Elantech TrackPoint`. Some Elantech touchpads have a TrackPoint attached that sends its own packets, and the Elantech touchpad driver reports it ([kernel docs](https://www.kernel.org/doc/html/v6.4/input/devices/elantech.html)). That driver has no sensitivity knob for the stick, so I skipped the sysfs step and went one layer up, to libinput.

## 0x03. RANGE: A LIBINPUT QUIRK

libinput has two knobs that matter here. The first is a multiplier that scales the raw movement coming out of the stick before any acceleration is applied. It isn't an ordinary setting. The libinput docs call it a device quirk, set once per laptop model, and they warn that it applies to everyone with the same model ([libinput docs](https://wayland.freedesktop.org/libinput/doc/latest/trackpoint-configuration.html)). For my own laptop, a local override in `/etc/libinput/local-overrides.quirks` is fine:

```
[TrackPoint Override]
MatchUdevType=pointingstick
MatchName=*TrackPoint*
AttrTrackpointMultiplier=1.75
```

`MatchUdevType=pointingstick` limits it to pointing sticks, and `MatchName` catches `ETPS/2 Elantech TrackPoint`. The quirk only loads when X starts, so I left dwm and ran `startx` again.

The stick felt different straight away. I didn't confirm it with `libinput quirks list`, though, because that command isn't on my system:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> libinput quirks list
-sh: libinput: not found</div></div>

So the only evidence I have that the quirk loaded is how the stick feels.

## 0x04. FEEL: ACCEL SPEED

The second knob is the acceleration speed, a value from -1 to 1. X lets you change it live, which makes it easy to try values:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> xinput set-prop 16 "libinput Accel Speed" 0.3</div></div>

`16` is the ID from `xinput list`. I tried 0.3, 0.6, 0.2 and 0.5, and each one was either still too fast or just didn't sit right. 0.1 is where I stopped. Part of that is my own hand: I'm still learning how much pressure the stick wants, so I picked the value that lets me retrain my finger.

`xinput set-prop` only lasts until X restarts. To keep it, I put the same settings in `/etc/X11/xorg.conf.d/40-trackpoint.conf`:

```
Section "InputClass"
    Identifier   "TrackPoint"
    MatchProduct "TrackPoint"
    MatchDriver  "libinput"
    Option "AccelProfile" "adaptive"
    Option "AccelSpeed"   "0.1"
    Option "ScrollMethod" "button"
    Option "ScrollButton" "2"
EndSection
```

`MatchProduct` matches part of the device name, so `TrackPoint` is enough. `adaptive` keeps libinput's usual acceleration curve. The two scroll lines let me hold the middle button and push the stick to scroll.

After another `startx`, I checked that X picked it up:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> xinput list-props "ETPS/2 Elantech TrackPoint" | grep -E 'Accel Speed \(|Profile Enabled \(|Scroll Method Enabled \('
        libinput Scroll Method Enabled (328):   0, 0, 1
        libinput Accel Speed (336):     0.100000
        libinput Accel Profile Enabled (339):   1, 0, 0</div></div>

Accel speed reads 0.1. In `Accel Profile Enabled` the first slot is adaptive, and in `Scroll Method Enabled` the third slot is middle-button scrolling.

## 0x05. KEEPING IT

Both files live under `/etc`, outside my home directory. My dotfiles `install.sh` only writes to `$HOME` and never asks for a password, and I want it to stay that way, because a dotfiles script that asks for root looks suspicious, and fairly so. The two files now sit in an `etc/` folder in [my dotfiles repo](https://github.com/faustzero1/dotfiles) that mirrors `/etc`, and the README says to copy them by hand with `doas`.

I'm keeping the touchpad on for now. The TrackPoint buttons on this keyboard are flaky: if I hold one and let go, the press can stay stuck for a few seconds. Once I replace the keyboard, the touchpad goes off. Before you do that on an Elantech laptop, note that the kernel docs say turning off the touchpad in Xorg also turns off the buttons tied to it, so test your buttons right after.

## 0x06. REFERENCES

- [Trackpoint configuration, libinput documentation](https://wayland.freedesktop.org/libinput/doc/latest/trackpoint-configuration.html)
- [Elantech Touchpad Driver, Linux kernel documentation](https://www.kernel.org/doc/html/v6.4/input/devices/elantech.html)
- [faustzero1/dotfiles](https://github.com/faustzero1/dotfiles)

Keep Moving Forward.
