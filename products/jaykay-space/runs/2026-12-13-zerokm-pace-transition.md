<!-- studio {"id":"jaykay-space:run:2026-12-13-zerokm-pace-transition","scope":"jaykay-space","type":"run","status":"completed","links":[{"relation":"requires","target":"jaykay-space:rule:project-work"}]} -->
# ZeroKM jogging through pace changes · 13 December 2026

## Goal and acceptance criteria

Jing Kang approved a conditional extra camera frame for an established jog with continuing leg motion. In the [revision 22](2026-12-13-zerokm-pace.md) live test he jogged normally, slowed, then sped up. The guided stop cue was not an actual stop. The dot paused for 1.351 s. A rounded reconstruction only reproduces the gap under small variations. Keep this uncertainty explicit.

- J23.1 · Builder. Bound the extra time to one frame. Require fresh leg evidence, prevent self-renewal, preserve startup and speed confirmation, quiet and stale stops, counters, station modes and local numeric reporting.
- J23.2 · Orchestrator. Compare the guide and timing variants, earlier guides, recordings, pace changes and stationary controls against `2d08946`. Check that the extra time cannot generate speed increases, hold on arm movement or extend every stop.
- J23.3 · Reviewer. Independently verify the actual change, timing boundaries and regression tests.
- J23.4 · Orchestrator. Check build and local preview, deliver reviewed work to the verified private branch. No deployment.

User override for both existing agents is GPT-6.2 Sol high. Routing SHA-256 `737E1E9BD37C54C82639D5D708B4AE2DB0D83C0C4E44ED97AFC97D98B0AF9637`. Actual activation, usage and cost are unknown.

## Outcomes and decisions

- J23.1 · `/root/jog_state_builder` added one fixed, non-renewable frame interval of held speed during an established jog with recent opposing motion near the independence cutoff. Only fresh independent motion can resume the jog during that wait. The local report records actual use once.
- J23.2 · Across 600 rounding variants of the same five-second report, pauses fell from 265 to zero. In the near-threshold reconstruction all 512 timing variants remained continuous. Larger scale perturbations left 79 pauses in 300 simulations, down from 225. All 24 planted-leg controls with recorded arm movement stopped within 316 ms. Some simulated stops during the new wait took up to 105 ms longer. The 64 public runs retained their previous results. The home recording still has one 640 ms gap at 15 fps, with no qualifying motion before the timeout. See the [paired checks and limitations](https://github.com/JKay93/jaykay-space/blob/4000c3ffb89f3db73fbac41ba79b0af78686d70e/projects/zerokm/MOVEMENT-RUN.md#revision-23-waits-one-frame-during-a-pace-change).
- J23.3 · `/root/jog_state_qa` found that occlusion and changing delivery latency could extend the wait. Both were corrected. Final independent review passed `D287085F` and `64FACD9D`, including capture and animation timing, fresh renewal, vetoes, pace and raw metrics.
- J23.4 · Orchestrator accepted after the full check, build, three station regressions, local camera-off desktop and mobile checks, CPU engine probe and served file verification. Verified private [codex/zerokm-foundation at 4000c3f](https://github.com/JKay93/jaykay-space/commit/4000c3ffb89f3db73fbac41ba79b0af78686d70e) after push. No merge, deployment or private fixtures.

## Remaining checks

No open product decisions. A live normal–slower–faster jog can now check for a false pause. Give each pace about five seconds to assess speed separately. The initial ramp hid short slowdowns in both versions. The original home trace cannot establish the exact cause of the live pause. Physical calibration and station integration remain separate.
