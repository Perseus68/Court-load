# Court Load

Volleyball athlete load, fatigue and recovery planner.

- **Team**: daily readiness per athlete (7-day vs 28-day load, video jump-height drop, soreness, sleep).
- **Video review**: upload or record a drill clip; MediaPipe pose tracking counts jumps and steps, estimates jump height from flight time, and flags fatigue when height drops. Optional Claude review of keyframes.
- **Matches & plan**: enter matches/tournament days; 14-day intensity plan counted back from match day, flags practices that are too intense; Claude writes a weekly plan.
- **Tendon warm-ups**: isometric hold routines for knees, Achilles and shoulders (pre-practice, post-practice, match-day primer, tendon builder) with a hold/rest timer and set counter. Today's suggestion follows the match plan, and each day in the 14-day strip names its routine.
- **Log a session**: minutes, RPE, jumps, soreness, sleep, heart rate.

Runs as a single page (`index.html`). `mp/` holds the MediaPipe tasks-vision 0.10.14 bundle, its WASM, and the pose_landmarker_lite model (base64 in `pose.b64.txt`).

**Claude buttons on the hosted page** need a one-time setup: a small Supabase server holds the Anthropic API key. Step-by-step guide: [docs/claude-setup.md](docs/claude-setup.md). Inside Claude's own viewer the buttons work without it.
