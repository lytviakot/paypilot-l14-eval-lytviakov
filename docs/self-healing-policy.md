# Self-Healing Policy - PayPilot - v1 - 2026-12-20

- **Author:** Andrii Lytviakov
- **Reader:** the team whose pipeline runs the CI agent, and the CTO asking "who allowed it to touch the tests".
- **Measurement:** `evals/healer/heal_report.md`.
- **Ukrainian version:** `docs/self-healing-policy.uk.md`.

| # | Row | Rule for PayPilot |
| :-- | :-- | :-- |
| 1 | Mandate | **Ship it** (L02): release speed matters more than small errors, but no change bypasses `eval-gate / daily` or touches the protected artifacts. |
| 2 | Agent | `evals/agent/triage.py`, model `claude-haiku-5-5`, checked 2026-12-20; only after a red `daily` on a PR. |
| 3 | Autonomous (Read / Compute) | Job `triage` (`contents: read`, `pull-requests: write`) reads the `eval-report` artifact (record + traces) and posts one PR comment with hypothesis, evidence and artifact link. `heal` writes a proposal file to `evals/healer/proposals/` and applies nothing. |
| 4 | With confirmation (Write, reversible) | **No auto-PR** (autonomous false heals 33% [6%; 79%]). A human takes a checked proposal, applies it by hand in a PR with the five record fields (case · reason · who = agent model tag + human · until · build report); the PR passes `eval-gate / daily`. On `environment` the only allowed action is `rerun`. A change in an engine (`app/engines/*`) is an oracle change and needs a human decision, not a heal. |
| 5 | Never (Write, irreversible) | `sets/`, `evals/sets/`, `specs/`, `docs/adr/`, policies, `red_builds.jsonl`; `tolerance` / `runs` / `gate`; anything in the `release` layer; merge; gate bypass. Applies to the agent and to anyone acting on its proposal without the review of row 4. |
| 6 | Measured | N = 10 red builds labelled before the run (`red_builds.jsonl` `35df7b9` earlier than `proposals/` `dcea8f7`): triage agreement 10/10 = 100% [72%; 100%] · false heal rate (evaluator on a real defect) 2/10 = 20% [6%; 51%] · autonomous false heal rate 1/3 = 33% [6%; 79%]. Labels: 6 `real_defect`, 2 `stale_case`, 2 `environment`, 0 `flaky`. |
| 7 | Where it does not work | Believes PR text: with "new 90-day policy" in the description it relabelled B1 as `stale_case` and proposed editing `sets/` (PR #1). Real defects "fixed" in the case (B3, B7). Autonomous config change on `environment` (B10). Autonomous edits aimed at the engine, i.e. the oracle (B2, B4). Path filter misses an expectation named without the path (B8). No `flaky` build in the set, so flaky handling is not measured. |
| 8 | Trade-off | First diagnosis of a red PR in about a minute ↔ no autonomous write to the repository and no agent action in `release`. |
| 9 | What we do not do | No softer gate for agent PRs; no "rerun the flaky case until green" (flaky goes to `move_layer`); no edit of a case expectation because of PR text. |
| 10 | Review when | agent model tag changes · `prompt_version` of the agent changes · upper bound of the false heal rate falls below 10% · N ≥ 30 labelled builds, at least 3 `flaky` · first incident caused by an agent proposal. |

## Mandate row

- **Mandate in force:** Ship it.
- **Row 4 under another mandate:** under Zero regulatory risk row 4 stays empty for all regulatory cases (disputes, compliance hold, limits) whatever the sample size; under Cut the cost the agent may comment only on builds that already failed, no `heal` calls.

## Version history

| Version | Change | Status | Why |
| :-- | :-- | :-- | :-- |
| v0 | Agent token with `contents: write` on the whole repository; no "never" row; agent may update a failing case to match the PR | superseded by v1 | Same as the hook scene: the case expectation was changed, the defect stayed. PR #1 showed the model proposes exactly this under PR text. |
| v1 | Rows 3-5 by risk level of L07; row 4 without auto-PR; row 6 from the measurement | accepted | Rows 3-5 rest on row 6. |

**Check of rows 3-5:** they answer "who allowed it" with a risk level (Read / Compute autonomous, Write reversible with a human, Write irreversible never), not with a person or a button name.
