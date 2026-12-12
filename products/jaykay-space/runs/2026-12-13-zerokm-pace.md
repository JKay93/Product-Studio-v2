<!-- studio {"id":"jaykay-space:run:2026-12-13-zerokm-pace","scope":"jaykay-space","type":"run","status":"completed","links":[{"relation":"requires","target":"jaykay-space:rule:project-work"}]} -->
# ZeroKM jogging pace · 13 December 2026

## Goal and acceptance criteria

Jing Kang approved separating evidence of jogging from evidence of speed after the [revision 21](2026-12-13-zerokm-startup.md) guided run. Keep standalone Camera Lab startup. Prevent weak or old evidence from accelerating the dot while preserving sustained jogging, responsiveness to real pace changes and timely stops. Keep raw cadence and cycles separate, local processing, paused catch-up, stations and stadium unchanged.

- J22.1 · Builder. Update standalone display speed and focused tests, including weak evidence and speed changes. Keep the report clear about the source of pace.
- J22.2 · Orchestrator. Replay the existing reports, controlled cases and recordings against `f351c66`. Check movement intervals, late acceleration, responsiveness and raw metrics. No new capture requested.
- J22.3 · Independent reviewer. Check the candidate against the criteria and regressions.
- J22.4 · Orchestrator. Check the build and preview, then deliver accepted files to the verified private branch. No deployment.

The user requested GPT-6.2 Sol high for both existing agents. Routing SHA-256 `737E1E9BD37C54C82639D5D708B4AE2DB0D83C0C4E44ED97AFC97D98B0AF9637`. Actual activation, usage and cost are unknown.

## Outcomes and decisions

- J22.1 · `/root/jog_state_builder` completed the standalone display and report. Repeated turn timing and a later confirming pose can raise speed. Weak support holds it. Raw cadence, observed cycles and movement transitions remain separate. The report records starts, holds and fresh timing.
- J22.2 · In paired reconstruction of the latest guide, increases after the second cue fell from nine to zero. The brief jog stayed at 0.70×. In 24 planted-leg trials with recorded upper-body motion, 16 accelerated before and none did after. All stopped within 316 ms. All 64 public replays preserved movement timing and the four edited fast sections sped up. In the supplied video there were no new interruptions, with a 640 ms pause in both versions in one 15 fps sampling. See [replay results and limits](https://github.com/JKay93/jaykay-space/blob/2d08946b0539f81530cfc94329975cc64d9d5f3b/projects/zerokm/MOVEMENT-RUN.md#revision-22-separates-jogging-from-speed-changes). No private recordings, poses or report traces added to Git.
- J22.3 · Independent reviewer `/root/jog_state_qa` identified missed slowdowns and acceleration from a brief disturbance. The corrected version passed focused tests at 5, 9.2 and 15 fps. Final QA passed detector `00E503D2`, tracker `86C0C17C` and both handoff regressions in `4FCFEE2C`.
- J22.4 · Orchestrator accepted after the full check, build, station and mini-circuit replays, desktop and phone layout checks, local CPU probe with camera off and served file verification. Verified private [codex/zerokm-foundation at 2d08946](https://github.com/JKay93/jaykay-space/commit/2d08946b0539f81530cfc94329975cc64d9d5f3b) after push. No merge or deployment.

## Remaining checks

No open scope decisions. A sustained normal, faster, then slower jog is the most informative next live check. Very brief or weak input can hold the starting speed. Some synthetic disturbances still caused a single capped adjustment. The lab tops out at 15 fps and one diagnostic 30 fps pattern missed a slowdown. The pre-existing interruption and physical cadence calibration remain separate.
