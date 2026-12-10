# #003 — Grok 4.6/4.7 audio retry results appended to the benchmark post

**Status:** completed
**Priority:** maj
**Created:** 2026-12-10
**Started:** 2026-12-10
**Completed:** 2026-12-10
**Target:** `_posts/2026-12-04-coding-agents-seven-tasks.md`

## Request

Owner, 2026-12-10: the Grok results belong at the end of the existing
seven-task post, not in a new standalone post. Append and remove the
standalone draft that had been published for ~40 minutes at
`/what-your-agent-benchmark-actually-measures/`.

## Sources

- `model-agent-comparison/report/GROK_MANUAL_CODEGEN.md` — comparison table,
  wall-clock, user-reported weekly quota deltas.
- `model-agent-comparison/manual-codegen-grok/verification/grok-4.7/` and
  `grok-4.6/` — diffs, independent check logs (`independent-backend-pytest.log`,
  `independent-frontend-vitest.log`), standard check logs (309 passed / 4 skipped
  backend pytest both models, ruff, vitest, eslint+tsc).
- Sandbox diagnosis: control runs of Grok CLI 2.0.15 with `--sandbox bench` and
  `--sandbox workspace` hang on a trivial shell command (killed at 90 s);
  `--sandbox disabled` completes the session in ~19 s. `grok update` reports
  2.0.15 as latest.

## Point edits applied

- Appended section "Grok 4.6 and 4.7" at the end of the seven-task post:
  invalidity of the automated series (sandbox, control case now gates the
  harness), manual audio retry results, both models failing the backend hidden
  check through the stale-audio classifier path, 4.7 passing the frontend check,
  4.6 changing strings instead of logic.
- Deleted `_posts/2026-12-10-what-your-agent-benchmark-actually-measures.md`
  per the owner's instruction; its unique methodological content (harness
  control case, tests measuring the solution's imagination) is compressed into
  the appended section's first paragraph. The "tests lie" argument did not
  survive the move; the results post keeps results.

## Verification

- `tools/freq_check.py` on the appended section: no non-domain words below
  zipf 3.5 except the command literal `printf`.
- Facts re-checked against the published post: Codex is the only earlier
  submission that fixed the classifier itself; Neon's test without the old
  file is the documented precedent for the Grok blind spot.
