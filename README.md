# Workout Timer

A free, ad-free interval timer for Tabata and HIIT workouts. It runs in any browser, with nothing to install.

- **Live site (GitHub Pages):** https://alagappan-arun.github.io/workout-timer/
- **Claude version:** https://claude.ai/artifact/HVpZfnmxjowrkperPtKWpb

## Features

- **Eight settings:** initial countdown, warmup, exercise, rest, sets per cycle, recovery between cycles, cycles and cooldown.
- **Presets:** save, load, reorder and delete them. They're stored in your browser (`localStorage`).
- **Full-screen colors:** each phase has its own color (red for work, green for rest, blue for recovery, and so on), with large numbers you can read from across the room.
- **Different sounds for each change:**
  - Before work: high beeps going up for 3-2-1, then a long beep and the word "Go".
  - Before rest: low tones going down for 3-2-1, then the word "Rest".
- **Keeps the screen on:** it uses the Screen Wake Lock API. If the browser refuses, it loops a tiny silent video instead.
- **Controls:** pause by tapping the screen or pressing Space, plus Back, Skip and End workout.
- **Works offline once loaded:** the whole app is one `index.html` file with no build step and no dependencies apart from a Google Font.

Recovery replaces the rest after the last set of each cycle. Nothing follows the final exercise except the cooldown.

## Use it on iPhone

1. Open the live site in Safari.
2. Tap Share, then **Add to Home Screen**.
3. Turn the silent switch off so you can hear the beeps and voice.

The screen stays on while the timer runs. If you lock the phone or switch apps, the timer catches up when you return, but you'll miss the cues in between.

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

## Deploy

In the repository, go to **Settings → Pages → Deploy from a branch → `main` / root → Save**.
