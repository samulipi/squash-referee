# Squash Referee 🎾

A voice-controlled squash scorekeeping web app, designed for use on an iPhone court-side.

Say **“Point for Viivi”** and the app updates the score and replies, e.g. **“Viivi leads 6 4”**.

## Usage

Open `index.html` in Safari (or serve it, e.g. via GitHub Pages), enter the player names, and tap **Start match**. Allow microphone access when prompted.

### Voice commands

| Say | Action |
|---|---|
| “Point for Viivi” (or just the name) | Award a point and announce the score |
| “Undo” / “correction” | Revert the last point |
| “What's the score” | Announce the current score and games |
| “New game” | Reset points for the next game |
| “New match” | Reset points and games |

You can also tap a player's side of the screen to award a point, and use the on-screen Undo button.

## Rules

Point-a-rally (PAR) scoring to 11, win by 2. Game ball is announced automatically, and games won are tracked across the match.

## Notes for iPhone

- Voice recognition uses the Web Speech API (`webkitSpeechRecognition`), supported in iOS Safari 14.5+.
- iOS pauses recognition often; the app restarts it automatically while the mic is on.
- Recognition is paused while the app speaks, so it doesn't hear itself.
- Player names are matched fuzzily, so it still works when speech recognition slightly mangles a name.
- The app requests a screen wake lock so the display stays on during play.

No build step, no dependencies — a single `index.html`.
