<!-- studio {"id":"jaykay-space:run:2026-12-12-zerokm-jogging","scope":"jaykay-space","type":"run","status":"completed","links":[{"relation":"requires","target":"jaykay-space:rule:project-work"}]} -->
# ZeroKM Camera Lab jogging · 12 December 2026

## Goal and boundaries

Jing Kang approved improving ordinary jogging in the standalone Camera Lab. Start the dot from a repeating leg rhythm, smooth virtual speed over several steps, tolerate a brief loss of one leg and stop when legs go quiet even if arms move. Keep cadence, observed cycles, station timing, camera privacy and the paused distance experiment intact. No race or deployment changes.

## Work and acceptance

- J1 · Builder · complete. Added an independent display estimate and focused timing, visibility, controller, report and serving tests. Starting at 0.7× and limiting one-knee support to 650 ms are implementation choices. The dot can move while the cadence estimate is unavailable.
- J2 · QA · passed after correction to J1. At 5 fps a processing delay could clear the display before the next result. The independent 105 ms delay replay now keeps the dot moving and clears stale input. Accepted display module SHA-256 `040D583C3C952030417F97EEE266CFF25E00424FB827161F8C38E65BBA3B3703`.
- J3 · Orchestrator · verified paired replays, two approximate report reconstructions, the local recording, edited stops, app checks, build parity and desktop and phone previews with the camera off. Across 32 public short-jog trials, 29 sustained motion for at least 300 ms versus 23 before. No display pace in 16 controls. All four edited tempo changes sped up, with worse overall coverage and intermittent pauses. See the [canonical replay notes](https://github.com/JKay93/jaykay-space/blob/d5005acb53c13670743fdd16c65c21c1ab3117da/projects/zerokm/MOVEMENT-RUN.md#revision-19-tests-a-separate-jogging-state).
- J4 · Orchestrator · accepted for the lab after J2 and J3. Pushed and verified `JKay93/jaykay-space` branch `codex/zerokm-foundation` at `d5005acb53c13670743fdd16c65c21c1ab3117da`. No merge or deployment.

Requested routing per user override was GPT-6.2 Sol high for both `/root/jog_state_builder` and `/root/jog_state_qa`. Routing file SHA-256 `737E1E9BD37C54C82639D5D708B4AE2DB0D83C0C4E44ED97AFC97D98B0AF9637`. Actual activation, usage and cost unknown.

## Handoff

No open implementation decisions. Live reliability remains unverified. Next check a natural jog followed by planted feet with continuing arm motion in the standalone lab. Wait for that evidence before considering the same behavior in station modes. High knees require a separate exercise check. Preserve the existing [foundation](2026-12-08-zerokm-foundation.md) and [stadium](2026-12-08-zerokm-stadium.md) decisions.
