<!-- studio {"id":"jaykay-space:run:2026-12-13-zerokm-pace-transition","scope":"jaykay-space","type":"run","status":"active","links":[{"relation":"requires","target":"jaykay-space:rule:project-work"}]} -->
# ZeroKM jogging through pace changes · 13 December 2026

## Goal and acceptance criteria

Jing Kang approved a conditional extra camera frame for an established jog with continuing leg motion. In the [revision 22](2026-12-13-zerokm-pace.md) live test he jogged normally, slowed, then sped up. The guided stop cue was not an actual stop. The dot paused for 1.351 s. A rounded reconstruction only reproduces the gap under small variations. Keep this uncertainty explicit.

- J23.1 · Builder. Bound the extra time to one frame. Require fresh leg evidence, prevent self-renewal, preserve startup and speed confirmation, quiet and stale stops, counters, station modes and local numeric reporting.
- J23.2 · Orchestrator. Compare the guide and timing variants, earlier guides, recordings, pace changes and stationary controls against `2d08946`. Check that the extra time cannot generate speed increases, hold on arm movement or extend every stop.
- J23.3 · Reviewer. Independently verify the actual change, timing boundaries and regression tests.
- J23.4 · Orchestrator. Check build and local preview, deliver reviewed work to the verified private branch. No deployment.

User override for both existing agents is GPT-6.2 Sol high. Routing SHA-256 `737E1E9BD37C54C82639D5D708B4AE2DB0D83C0C4E44ED97AFC97D98B0AF9637`. Actual activation, usage and cost are unknown.

## Checkpoint

- J23.1 · `/root/jog_state_builder` added an expiring one-frame allowance for fresh opposing leg motion. A late frame captured before the original deadline can arrive without consuming the next opportunity to confirm the jog.
- J23.2 · In 600 simulations using rounding uncertainty from one guide, the old display paused in 265 cases. The first corrected version stayed active in all 600. A separate timing sweep found 30 late-delivery failures among 512 cases. Using capture time to classify those frames removed all 30. A larger scale perturbation still left some gaps. Earlier stop guides were unchanged.
- J23.3 · `/root/jog_state_qa` found a remaining edge case when one knee was visible at the end of a wait. The builder has corrected the expiry check. Independent confirmation, reporting and final regressions are in progress.
- J23.4 · Final preview and delivery pending. No open product decisions.
