# Missions

Repo: **https://github.com/playable-app/playable** (since 2026-12-13; before: `Dror-bszi/playable-pyremote`).

One row per mission. Full status: `docs/missions/<mission-id>/STATUS.md` (this branch: `sync`).

| Mission | Title | Owner | State | Current step | Code branch | Last update |
|---|---|---|---|---|---|---|
| `latency-reduction` | Latency measurement and reduction | Ido | 🔄 in progress (cooler in: press 88 ms median / 105 ms p95, 26.7 FPS) | 9: mouth thresholds; 10: 240 fps video | `feature/latency-reduction` | 2026-12-13 |
| `therapist-ui` | Therapist & patient UI: sign-in, patients, sessions, summaries; new arch: therapist site in Supabase, patient dashboard on the Pi | Yonatan (+ Ido) | 🔄 in progress (cloud DB, therapist app **online**, Pi sync, ROM, questions, summary – merged into `main` `84e531c`) | email sender; pilot | `therapist-ui` | 2026-12-13 |
