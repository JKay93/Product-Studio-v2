<!-- studio {"id":"jaykay-space:run:2026-12-13-zerokm-startup","scope":"jaykay-space","type":"run","status":"completed","links":[{"relation":"requires","target":"jaykay-space:rule:project-work"}]} -->
# ZeroKM jogging startup · 13 December 2026

## Goal and acceptance criteria

Jing Kang approved improving standalone Camera Lab startup after the [revision 20](2026-12-13-zerokm-jogging.md) guided trial. Require an earlier sustained start on the reconstructed leg motion. Keep the established pace and stopping logic, raw cadence, observed cycles, station modes, cue timing, paused catch-up and privacy unchanged.

- J21.1 · Builder. Combine complementary knee and ankle evidence before the first pace and add regression tests. Preserve rejection of quiet legs, shared motion and a single moving limb.
- J21.2 · Orchestrator. Compare with `cb75472` using the report reconstructions, local video, public jogs and controls. Check for premature starts, gaps or extra movement after stops.
- J21.3 · Independent QA. Review the implemented detector and focused tests, including stop and visibility controls.
- J21.4 · Orchestrator. Check the build and preview and deliver accepted work to the private branch. No deployment.

User override for both agents is GPT-6.2 Sol high. Role-routing SHA-256 `737E1E9BD37C54C82639D5D708B4AE2DB0D83C0C4E44ED97AFC97D98B0AF9637`. Activation, usage and cost unknown.


## Outcomes and decisions

- J21.1 · Builder `/root/jog_state_builder` completed the standalone startup change. Three alternating turns supported by knees and ankles can start the dot at 0.70×. The established pace and stop rules take over. No new cycle counts, cadence estimates or distance credits. Full `npm run check` passed.
- J21.2 · Paired reconstruction of the guided report moved at 1,114 ms versus 2,181 ms with one stop at 3,633 ms in each replay. All 512 timing variations of that input kept one continuous interval. The supplied video retained zero gaps after acquisition across three sampled jogging sections at 9.2 and 15 fps. Planted legs with continuing arm motion stopped within 350 ms in 24 controls. See [replay notes and limits](https://github.com/JKay93/jaykay-space/blob/f351c6624e1167a0d77dbcb05c7a6b9e4a9668b3/projects/zerokm/MOVEMENT-RUN.md#revision-21-combines-knee-and-ankle-motion-at-startup). No private video, poses or report traces added to the repository.
- J21.3 · Independent QA `/root/jog_state_qa` found early false starts on shared bounces. The final version requires opposing motion within at least one joint pair. The three flagged examples produced no pace. Independent review passed on detector hashes beginning `283C33FD` and `998E264F`, including movement and capture tests, stale and visibility resets, quiet stops, handoff and raw cadence parity.
- J21.4 · Orchestrator accepted the scoped change after build, station regressions and local Camera Lab preview checks. Verified private branch [codex/zerokm-foundation at f351c66](https://github.com/JKay93/jaykay-space/commit/f351c6624e1167a0d77dbcb05c7a6b9e4a9668b3) after push. No merge or deployment.

## Remaining checks

A live guided run can confirm the startup improvement. The reconstruction uses rounded leg changes and cannot reproduce exact capture conditions. Very small lifts can still lose pace after an early start and some offset bounces can activate the existing single-pair logic. No open scope decisions. Keep high knees and race integration separate.
