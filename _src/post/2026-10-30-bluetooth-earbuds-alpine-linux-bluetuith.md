# [Linux] How I connected my Bluetooth earbuds on Alpine Linux + dwm with bluetuith

```
Date-published: 2026-10-30
Tags: #Linux
Related: 2026-12-19-metrolist-crackling-pipewire-xruns-linux 2026-12-15-distrobox-no-sound-alpine-linux
```

---

> **TL;DR:** My new earbuds paired with my Alpine laptop, but every connect failed with `br-connection-unknown`. The bluetoothd log said `a2dp-sink profile connect failed: Protocol not available`, which means BlueZ had no audio endpoint to hand the earbuds to. A reboot fixed it. I also swapped `bluetoothctl` for `bluetuith`, a keyboard TUI that doesn't flood the terminal.

## 0x01. NEW EARBUDS

I lost the earbuds that came bundled with my phone, an iQOO Buds 1i. My IEM couldn't stand in for them: the left driver plays quieter than the right, and the cable has no mic.

So I bought a SoundPEATS Q3 Pro for around Rp180k on Shopee.

| Spec | SoundPEATS Q3 Pro |
|---|---|
| Bluetooth | 6.0, multipoint (two devices at once) |
| ANC | 38 dB |
| Water resistance | IP55 |
| Battery | Up to 42 h with the case |

The first problem showed up before Linux was involved. The case LED was green, but my phone couldn't find the earbuds:

<img src="../img/2026-10-30-bluetooth/case-closed.webp" alt="SoundPEATS Q3 Pro charging case, closed, with its green LED on" width="600" height="800" loading="lazy" style="height:auto;max-width:min(100%,420px);border:1px solid #333">

I opened the case to check:

<img src="../img/2026-10-30-bluetooth/case-open.webp" alt="SoundPEATS Q3 Pro case open with both earbuds seated and the green LED on" width="600" height="800" loading="lazy" style="height:auto;max-width:min(100%,420px);border:1px solid #333">

Each earbud still had a clear film wrapped around it, printed "Remove me". With the film on, the earbuds get no power from the case.

<img src="../img/2026-10-30-bluetooth/film.webp" alt="One earbud lifted out of the case, still wrapped in a clear film printed Remove me" width="600" height="800" loading="lazy" style="height:auto;max-width:min(100%,420px);border:1px solid #333">

Once I peeled both films off, they showed up. The phone was the easy part.

## 0x02. SYMPTOM

My laptop is a ThinkPad X13 running Alpine Linux with OpenRC, PipeWire, WirePlumber and dwm. There's no desktop environment, so nothing sets up Bluetooth for me.

Pairing worked. Connecting didn't:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body">error: cannot connect to device: br-connection-unknown</div></div>

I started with `bluetoothctl`. While `scan on` runs, it prints every device update into the terminal, and the earbuds got lost in the noise. They showed up in one scan, then disappeared after `scan off` and `scan on` again.

## 0x03. THE LOG

`br-connection-unknown` doesn't tell you much, so I read the bluetoothd log:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> doas tail -n 30 /var/log/messages | grep -i blue
<span class="c">(trimmed to time and message, device address redacted)</span>
01:20:51 bluetoothd[14402]: src/service.c:btd_service_connect() a2dp-sink profile connect failed for [redacted]: Protocol not available
01:20:56 bluetoothd[14402]: src/service.c:btd_service_connect() a2dp-sink profile connect failed for [redacted]: Protocol not available
01:21:00 bluetoothd[14402]: src/service.c:btd_service_connect() a2dp-sink profile connect failed for [redacted]: Protocol not available
01:21:00 bluetoothd[14402]: src/service.c:btd_service_connect() a2dp-sink profile connect failed for [redacted]: Protocol not available</div></div>

A2DP is the Bluetooth profile for stereo audio. For BlueZ to use it, a program on the audio side has to register as the endpoint. On my setup that's WirePlumber, through PipeWire's Bluetooth plugin, which Alpine ships as `pipewire-spa-bluez`. `Protocol not available` means nothing had registered.

Both pieces were there, though. I had installed the plugin before that night, and WirePlumber was running:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> apk info -e pipewire-spa-bluez wireplumber
pipewire-spa-bluez
wireplumber
<span class="p">x13 ~ $</span> pgrep -a wireplumber
3388 /usr/bin/wireplumber</div></div>

## 0x04. WRONG TURN: ControllerMode = bredr

Earbuds like these speak both Bluetooth LE and Classic (BR/EDR), and stereo audio runs over Classic. I guessed BlueZ was trying LE, so I added this to `/etc/bluetooth/main.conf` and restarted the service:

```
[General]
ControllerMode = bredr
JustWorksRepairing = always
```

The log disagreed:

| Time | Event |
|---|---|
| 01:20:51 to 01:21:00 | Connect fails four times, `Protocol not available` |
| 01:22:19 | Edit `/etc/bluetooth/main.conf` |
| 01:23:26 | `doas rc-service bluetooth restart`, a new bluetoothd starts |
| 01:24:05 to 01:26:39 | Connect fails again, same error |

The new config was active and nothing changed. The log had already said the problem was on the audio side, and `ControllerMode` only controls the radio side.

## 0x05. FIX: REBOOT

```
doas reboot
```

After the reboot I connected with bluetuith, and it worked. Multipoint works too: the earbuds stay connected to my laptop and my phone at the same time.

I haven't pinned everything down yet:

| Question | Status |
|---|---|
| Why no A2DP endpoint was registered while the plugin was installed and WirePlumber was running | Not tracked down |
| Whether `ControllerMode = bredr` is needed at all | Still in my config, not tested without it |

One lead, from the process IDs that night:

| Process | PID |
|---|---|
| `wireplumber` | 3388 |
| `bluetoothd`, before the restart | 14402 |
| `bluetoothd`, after the restart | 17160 |

PIDs count up, so WirePlumber was already running before either bluetoothd started, and neither bluetoothd got an endpoint from it. The reboot started everything fresh. My guess is that the running WirePlumber never registered with a bluetoothd that came up after it. I haven't tested that. Next time, I'll restart only PipeWire and WirePlumber and see whether connect works without a full reboot.

`bredr` turns Bluetooth LE off on the controller. If I ever pair an LE-only device, that line is the first thing I'll remove.

## 0x06. BLUETUITH OVER BLUETOOTHCTL

[bluetuith](https://github.com/darkhz/bluetuith) is a TUI Bluetooth manager written in Go, and it's in Alpine's community repo:

```
doas apk add bluetuith
```

| | bluetoothctl | bluetuith |
|---|---|---|
| Scan | Every update prints into the terminal | No scan spam on the screen |
| Connect | Type commands with the MAC address | Pick the device from a list with the keyboard |

## 0x07. NOTE TO SELF

The log named the broken side in one line, and I went and edited the BlueZ config anyway. Next time Bluetooth audio fails, read the bluetoothd log first, and check the audio side (PipeWire and WirePlumber) before touching `main.conf`.

Keep Moving Forward.
