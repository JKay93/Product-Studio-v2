<!-- studio {"id":"jaykay-space:run:2026-12-13-zerokm-jogging","scope":"jaykay-space","type":"run","status":"completed","links":[{"relation":"requires","target":"jaykay-space:rule:project-work"}]} -->
# ZeroKM Camera Lab jogging · 13 December 2026

## Goal and checks

Jing Kang approved addressing the standalone dot dropout in the two revision 19 tests. The first shows a stop during continuing cadence, while the second shows quiet legs at the end. The exact transition time is unknown. Preserve independent cadence, observed cycles, station modes, privacy and paused startup distance. Keep the work in the lab.

- J20.1 · Builder. Prevent a short timing mismatch from unnecessarily clearing an established jog. Expose stop reasons in the bounded report and cover the changes with regression tests.
- J20.2 · Orchestrator. Compare both reconstructed reports across animation phases and delivery delays, the supplied video and public fixtures against revision 19. Require progress in the first reconstruction, no restart in the quiet tail, and prompt stops with planted feet or stale input.
- J20.3 · Independent QA. Check the candidate and regressions, including clock expiry and privacy, before acceptance.
- J20.4 · Orchestrator. Verify the build, preview and private branch delivery. No production release.

Routing file SHA-256 `737E1E9BD37C54C82639D5D708B4AE2DB0D83C0C4E44ED97AFC97D98B0AF9637`. User requested GPT-6.2 Sol high for both roles. Actual activation, usage and cost unknown.

## Outcome and decisions

- J20.1 complete. `/root/jog_state_builder` implemented the standalone display change. Recent camera spacing now determines the quiet interval. A measured fit or rise with paired motion can provide up to 48 ms of extra time. A late result must provide fresh paired movement. The frozen report records bounded stop reasons and cue times. To remove the need for manual counting, the separate guided button cues three seconds jogging followed by two seconds with planted feet. The normal test remains silent.
- J20.2 complete. Relative to [revision 19](2026-12-12-zerokm-jogging.md), interruptions in the continuous report reconstruction fell from 303 to zero over 512 timing variants. No restarts in the second reconstruction. Both camera sampling rates had no mid-jog dropouts in the sampled video sections. All 24 planted-feet controls with upper-body motion stopped within 350 ms. Mean delay in 32 public short jogs increased from 350 to 409 ms. These are replays, not physical speed validation. See [checks and limits](https://github.com/JKay93/jaykay-space/blob/cb75472ec354607b55cc458e72a7850447f86beb/projects/zerokm/MOVEMENT-RUN.md#revision-20-handles-uneven-camera-timing).
- J20.3 passed. `/root/jog_state_qa` identified an extension on late stationary frames after losing eligibility. Re-review confirmed the correction on `507F12B7` and `170F61DF` and checked the report and controller at `CAE30B79` and `0EB6630C`. Rejected playback preserved visual cues. No outstanding review findings.
- J20.4 accepted. App checks, build, asset parity, regression replays, controller mocks and desktop and phone-width camera-off inspection passed. Pushed and verified `JKay93/jaykay-space` branch `codex/zerokm-foundation` at `cb75472ec354607b55cc458e72a7850447f86beb`. No merge or deployment.

## Handoff

No open scope questions. Test the optional guided run locally in Chrome to verify the actual webcam and speakers. Station adoption, race scoring and high knees remain separate until the live behavior is understood.
