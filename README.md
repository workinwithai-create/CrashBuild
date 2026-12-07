# CrashBuild

Four-bar live crash-build fill desk for bedroom producers and AI-music finishers.

Sections dump into each other. Session players write four live kit bars of building intensity — snare rolls, open hats, densifying kicks, tom cascades — then a crash hands off to the next section.

Live chairs only: FluidR3 piano, upright, nylon, kit (kick/snare/hat/crash/toms), trumpet, violin. Samples pinned to PreEight commit `d58301e4a494555f411a2afbc448b724136eee76`.

Distinct from TagFour (last-line end tag), LiftTwo (pre-hook lift), PreEight (eight-bar pre-chorus), QuietFour (deliberate quiet), BassLock (bass lock), and the rest.

## Form

1–8 section pocket · 9–12 build / crash handoff

## Play

- A · Section loop
- B · Full form
- 8 · Build only

## Pricing

One-time **$24** on Gumroad (mirror Lemon Squeezy). This is a focused desk, not a recurring studio. Sell next to other WorkinWithAI desks. Do not subscribe; Forge Pass stays for the cloud tools.

Free for now (no license gate). README states free until a gate is added.

## Stack

Static HTML/CSS/JS. Deploy on Vercel team `release-forge`.

## Audio engine

Follows WorkinWithAI standing rules: AudioContext lookahead scheduler, live mutable state, OfflineAudioContext WAV with folded tail, exact grid length, 48 kHz 24-bit, peak ≤ -1 dBFS, MIDI export, pinned samples, envelopes, master compressor, tap-to-start, visibility stop.
