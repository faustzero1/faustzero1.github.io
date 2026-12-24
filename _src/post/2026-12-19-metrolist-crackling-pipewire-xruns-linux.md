# [Linux] Fix Metrolist Crackling on Linux: Find PipeWire Xruns With pw-top

```
Date-published: 2026-12-19 22:30
Tags: #Linux
Related: 2026-12-15-distrobox-no-sound-alpine-linux 2026-10-30-bluetooth-earbuds-alpine-linux-bluetuith
```

---

> **TL;DR:** Metrolist 14.1.0 crackled on some songs and played others cleanly. `pw-top` showed that the crackling track was a 44.1 kHz stream with a climbing ERR (xrun) counter, while the clean ones were 48 kHz, so the bug only hit streams PipeWire had to resample. A control test with `pw-play` cleared my setup, and Metrolist 14.2.0 fixed it.

## 0x01. ONLY SOME SONGS CRACKLED

My laptop runs Alpine Linux, so glibc apps like the Metrolist AppImage run inside archbox, an Arch Linux distrobox. Getting sound out of that box at all was its own story, in [my distrobox no sound post](2026-12-15-distrobox-no-sound-alpine-linux.html). Sound kept working after that fix, but this evening Metrolist started crackling.

It didn't crackle on every song. Three Days Grace's "In Waves" crackled the whole way through, while "Alienation" and "Never Ordinary" played clean. CPU usage was low and I had plenty of free RAM. YouTube Music in Firefox, running natively on Alpine, sounded fine. I was on Metrolist 14.1.0, listening through Bluetooth TWS earbuds.

## 0x02. READING pw-top

Crackling on an idle machine usually means xruns. An xrun (buffer underrun) happens when PipeWire asks a program for its next chunk of audio and the program doesn't hand it over in time. The output gets a tiny gap, and you hear the gap as a click. A program can miss a deadline of a few milliseconds while the CPU sits at 5%, so a low load number proves nothing here.

`pw-top` shows every node in the PipeWire graph, live. I ran it on the Alpine host, where the PipeWire server runs, while "In Waves" played:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> pw-top
S   ID  QUANT   RATE    WAIT    BUSY   W/Q   B/Q  ERR FORMAT           NAME
R  120    256  48000 176.6us  15.3us  0.03  0.00    0    S16LE 2 48000 bluez_output.[redacted].1
R  126      0      0  46.6us  23.5us  0.01  0.00  721    S16LE 2 44100  + metrolist-audio</div></div>

The columns that matter here:

- `QUANT` is how many samples PipeWire processes per cycle. 256 samples at 48000 Hz is about 5 ms.
- `RATE` is the sample rate the graph runs at. The `bluez_output` row is the driver, the device that sets the clock. Rows marked `+` follow the driver, which is why Metrolist shows 0 in both columns.
- `ERR` counts xruns for that node. Metrolist's went from 721 to 1018 while I watched, and it kept climbing every second.
- `FORMAT` is what the node actually sends. Metrolist was sending 44100 Hz audio into a 48000 Hz graph.

Then I played a few songs and wrote down Metrolist's row for each one:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="c"># In Waves (crackles)</span>
R  114      0      0  34.3us  62.0us  0.00  0.00   47    S16LE 2 44100  + metrolist-audio
<span class="c"># Alienation (clean)</span>
R  123      0      0  30.6us  13.8us  0.00  0.00    1    S16LE 2 48000  + metrolist-audio
<span class="c"># Wake Up (ERR stays at 1)</span>
R  111      0      0  30.0us  18.4us  0.00  0.00    1    S16LE 2 48000  + metrolist-audio</div></div>

The crackling track was 44.1 kHz and the clean ones were 48 kHz. When the rates differ, PipeWire has to convert the stream to the graph's rate (resampling), so the crackle only showed up on streams that needed converting.

Audio quality in Metrolist was already set to High. I also deleted my downloaded copy of "In Waves" and streamed it fresh, and it still came in at 44100. My guess is that YouTube serves some tracks as AAC (44.1 kHz) and others as Opus (48 kHz), but I didn't check which codec each track used.

## 0x03. WHAT DIDN'T FIX IT

Before the real answer I tried the usual knobs. None of them fixed it, but each one ruled something out:

| What I tried | Result | What it ruled out |
|---|---|---|
| Start Metrolist with `PULSE_LATENCY_MSEC=100` | Still crackled | Nothing at the time. Later it turned out Metrolist isn't a PulseAudio client, so it ignores this variable (see 0x04) |
| `pw-metadata -n settings 0 clock.force-quantum 1024` | Still crackled, ERR kept climbing | A graph buffer that's too small |
| Laptop speaker instead of the earbuds | Still crackled | Bluetooth |
| `PIPEWIRE_LATENCY=2048/48000` when starting Metrolist | Still crackled | A buffer that's too small on Metrolist's side |

`force-quantum` changes the buffer for the whole graph at runtime, and it took effect right away:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> pw-metadata -n settings 0 clock.force-quantum 1024
Found "settings" metadata 31
set property: id:0 key:clock.force-quantum value:1024 type:(null)</div></div>

Setting it back to `0` returns control to PipeWire.

I also tried letting PipeWire follow the stream's rate. This file allows the graph to run at either rate:

```
# ~/.config/pipewire/pipewire.conf.d/10-rates.conf
context.properties = {
    default.clock.allowed-rates = [ 44100 48000 ]
}
```

PipeWire read it after a restart:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> pw-metadata -n settings | grep allowed-rates
update: id:0 key:'clock.allowed-rates' value:'[ 44100, 48000 ]' type:''</div></div>

The graph still stayed at 48000. After a reboot, playing "In Waves" through the laptop speaker:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body">S   ID  QUANT   RATE    WAIT    BUSY   W/Q   B/Q  ERR FORMAT           NAME
R   55   1024  48000 118.3us  33.1us  0.01  0.00    0    S32LE 2 48000 alsa_output.pci-0000_06_00.6.analog-stereo
R   63      0      0  38.8us  61.2us  0.00  0.00  131    S16LE 2 44100  + metrolist-audio</div></div>

PipeWire only switches the graph's rate when the device is idle as a new stream starts. My guess is that Metrolist keeps one stream open between songs, so that moment never comes. I didn't confirm it.

One command did change something:

```
pw-metadata -n settings 0 clock.force-rate 44100
```

It forces the whole graph to 44.1 kHz. There were a few seconds of heavy crackling while the rate switched, then "In Waves" played clean, apart from one short burst later on. The 48 kHz songs started crackling instead. The problem moved with the rate, which confirmed the pattern. It's no fix, though, because I'd have to switch the rate by hand for every song. `clock.force-rate 0` sets it back.

## 0x04. A CONTROL TEST WITH pw-play

That left two suspects: my distrobox setup, or Metrolist itself.

First I checked how Metrolist talks to PipeWire. Inside archbox, this lists the audio libraries loaded into its processes:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">archbox</div><div class="fz-pane-body"><span class="p">fz1 ~ $</span> for p in $(pgrep -if metrolist); do grep -oE '[^ ]*(libasound|libpulse|libpipewire|SDL|openal|portaudio)[^ ]*' /proc/$p/maps; done | sort -u
/usr/lib/libpipewire-0.3.so.0.1608.0
/usr/lib/pipewire-0.3/libpipewire-module-adapter.so
/usr/lib/pipewire-0.3/libpipewire-module-client-device.so
/usr/lib/pipewire-0.3/libpipewire-module-client-node.so
/usr/lib/pipewire-0.3/libpipewire-module-metadata.so
/usr/lib/pipewire-0.3/libpipewire-module-protocol-native.so
/usr/lib/pipewire-0.3/libpipewire-module-rt.so
/usr/lib/pipewire-0.3/libpipewire-module-session-manager.so</div></div>

There's `libpipewire`, and no `libpulse`. Metrolist is a native PipeWire client, which explains why `PULSE_LATENCY_MSEC` did nothing. In my no sound post I wrote that desktop apps in archbox play sound through the PulseAudio API. That's true for some apps, but not for this one.

As far as I understand PipeWire, a native client does its own format conversion inside its own process. So the 44.1 to 48 kHz resampling was happening inside Metrolist, inside the container. Firefox runs on the host and goes through `pipewire-pulse`. In `pw-top`, Firefox sent 44100 Hz for both "In Waves" and "Alienation", and it never crackled.

To test the container, I needed a different native PipeWire client doing the same job in the same box. `pw-play` ships with PipeWire, and Python can write a test WAV without extra packages. Inside archbox, this makes a 30-second 440 Hz tone at 44.1 kHz:

```
python3 - <<'EOF'
import wave, struct, math
r = 44100
w = wave.open('/tmp/t44.wav', 'wb')
w.setnchannels(2); w.setsampwidth(2); w.setframerate(r)
w.writeframes(b''.join(struct.pack('<hh', s, s) for s in (int(8000*math.sin(2*math.pi*440*i/r)) for i in range(r*30))))
w.close()
EOF
```

The `allowed-rates` file was still in place at that point, so the graph could have switched to 44.1 kHz and skipped the resampling. I locked it at 48 kHz first. `pw-metadata` talks to the same PipeWire server from inside the box, so I ran it there:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">archbox</div><div class="fz-pane-body"><span class="p">fz1 ~ $</span> pw-metadata -n settings 0 clock.force-rate 48000
Found "settings" metadata 31
set property: id:0 key:clock.force-rate value:48000 type:(null)</div></div>

Then I played the tone with `pw-play /tmp/t44.wav` and watched its row in `pw-top`:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body">R   63   4410  44100  63.1us 102.6us  0.00  0.00    0    S16LE 2 44100  = pw-play</div></div>

Clean, zero xruns. That wasn't a fair fight yet. By default `pw-play` asks for a 100 ms buffer (4410 samples at 44.1 kHz), while Metrolist asks for nothing and gets the graph's default. So I ran it again with the same 1024 that Metrolist had failed with:

```
pw-play --latency=1024 /tmp/t44.wav
```

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body">R   63   1024  44100  49.8us 100.3us  0.00  0.00    0    S16LE 2 44100  = pw-play</div></div>

Still clean, still zero. Same container, same PipeWire client library, same 44.1 to 48 kHz resampling, and no crackle. My setup was fine, so the bug had to be in Metrolist.

## 0x05. UPSTREAM ALREADY FIXED IT

I searched the Metrolist issue tracker for "crackling" and "pipewire". Issue [#5819](https://github.com/MetrolistGroup/Metrolist/issues/5819), "Playback stuttering (crackling?) with specific songs", describes the same thing: Linux, version 14.1.0, only certain songs. [#5755](https://github.com/MetrolistGroup/Metrolist/issues/5755), "Chopped audio", was marked as a duplicate. #5819 was closed by a commit tied to PR [#5796](https://github.com/MetrolistGroup/Metrolist/pull/5796), titled "fix(desktop): fill PipeWire buffers with whole periods".

Here's how I read that title next to my `pw-top` numbers. When PipeWire resamples, the number of input samples it needs per cycle isn't a round number. With a quantum of 1024 at 48 kHz, a 44.1 kHz stream has to supply 1024 × 44100 / 48000 = 940.8 samples per cycle, so some cycles need 940 and some need 941. A program that doesn't fill each request exactly falls short on some cycles, and those are the xruns. I haven't read the PR's code, so treat this as my guess.

I downloaded the 14.2.0 AppImage from the [releases page](https://github.com/MetrolistGroup/Metrolist/releases) and kept the same archbox. Every song plays clean now, "In Waves" included.

Cleanup was short. I deleted `10-rates.conf`, since the fix lives in the app. The `force-quantum` and `force-rate` settings from `pw-metadata` don't survive a PipeWire restart, and setting them to `0` clears them right away.

Last thing: I wanted to start the new version from dmenu, the same way I did for Claude Desktop in [my dmenu and distrobox post](2026-12-18-launch-claude-desktop-dmenu-distrobox-alpine-linux.html). Inside archbox:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">archbox</div><div class="fz-pane-body"><span class="p">fz1 ~ $</span> distrobox-export --bin App/metrolist-desktop-linux-x64-14.2.0.AppImage --export-path ~/.local/bin</div></div>

That writes a small launcher into `~/.local/bin`, which is already in my `$PATH`, so dmenu picks it up. The launcher points at that exact file, so when the next version comes out I'll export it again.

## 0x06. REFERENCES

- [Metrolist issue #5819: Playback stuttering (crackling?) with specific songs](https://github.com/MetrolistGroup/Metrolist/issues/5819)
- [Metrolist issue #5755: Chopped audio](https://github.com/MetrolistGroup/Metrolist/issues/5755)
- [Metrolist PR #5796: fix(desktop): fill PipeWire buffers with whole periods](https://github.com/MetrolistGroup/Metrolist/pull/5796)
- [Metrolist releases](https://github.com/MetrolistGroup/Metrolist/releases)

Keep Moving Forward.
