# Changelog

## 0.3.1 — 2026-12-15
- Wander mode fixes from a simulated-GPS test: restarting Wander no longer marks the last stop as just finished, the nearby list hides the stop that's playing and redraws after Next, Next skips the stop being announced, stops start from the top, no distance cue under 150 ft, and the player says "finished" when a stop ends.

## 0.3.0 — 2026-12-15
- Wander (GPS) mode, from Walk NYC: whenever nothing is playing, it plays the nearest stop you haven't heard from any tour, after a cue like "About three hundred feet to the east. The Rookery." With nothing new in range it plays unheard Go deeper chapters nearby. New settings: Wander range, and Wander: include stops I've already heard.
- 392 recorded cue clips for Wander mode (uploaded to R2 on 2026-12-15).
- The GPS radius hint no longer mentions Midtown and FiDi.

## 0.2.0 — 2026-11-24
- First ship, from the Go deeper branch (`deeper/chapters`, which includes the first version below).
- Go deeper chapters under every stop: 457 chapters, about 15 hours, each on one of twelve topics.
- Recorded narration in the Kokoro af_heart voice for all 623 tracks (overviews, stops and chapters), uploaded to R2 separately.

## 0.1.0 — not shipped on its own
- First version, started from Walk NYC's code (walk-nyc `main` at 772269a plus the Go deeper app support from its `deeper/extended-layer` branch).
- 22 Chicago tours, 144 stops, about 6 hours of narration; every stop's position checked against OpenStreetMap.
- Chicago look: tour badges in CTA 'L' line colors, a Chicago flag light blue accent, and a new icon.
- Chicago pronunciation fixes for the phone voice and the recorded voice.
