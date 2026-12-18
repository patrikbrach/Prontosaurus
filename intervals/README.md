# Intervals

A minimalist interval timer web app for the phone, built like *Breathe*.

- **Work** rounds are always 1:00.
- **Rest** is adjustable (default 0:20, 5 s steps, 0:05–5:00).
- **Rounds** is adjustable (default 10, 1–99). One round = 1:00 work + rest.
- A 5-second *Get ready* countdown runs before round 1.

## Cues

- Three short beeps on the last 3 seconds of every phase.
- High tone when work starts, low tone when rest starts, three-note chime when done.
- Screen colour changes (orange = work, green = rest) with a flash on each switch; Android also vibrates.

Beeps are scheduled on the audio clock up front, and time is measured against the wall clock,
so the timer stays correct even if the screen locks (beeps resume when you unlock).
On iPhone (iOS 17+) the beeps play even with the silent switch on. Trade-off: iOS pauses music from
other apps while a workout runs; it is released when you pause, end or finish.

## Install

Open the GitHub Pages URL in Safari → Share → *Add to Home Screen*. Works offline after first load.
Settings and the sound toggle are remembered between visits.

Single dependency-free `index.html`. Live at https://patrikbrach.github.io/Prontosaurus/intervals/ (whole repo deployed by `.github/workflows/static.yml`).
