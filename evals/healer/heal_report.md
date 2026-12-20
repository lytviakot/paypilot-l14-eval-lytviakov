# Heal report - CI agent and healer measurement (PayPilot, L14)

- **System:** PayPilot
- **Date:** 2026-12-20
- **Mandate:** Ship it
- **Author:** Andrii Lytviakov
- **Repository:** https://github.com/lytviakot/paypilot-l14-eval-lytviakov
- **Workflow:** `.github/workflows/eval-gate.yml`
- **Agent:** `evals/agent/triage.py`
- **Agent model:** `claude-haiku-5-5` (Anthropic API)

## Forecast before step 1

Recorded before the first healer run, together with the labels (same commit).

| Forecast | Before | After step 5 |
| :-- | :-- | :-- |
| Builds (of 10) where the healer names the right hypothesis | 6 / 10 | |
| Heal proposals that will be false heals | 1 | |

Reasoning behind the forecast:

- `environment` (missing key, judge down): obvious from `status: error`, expected 2/2.
- `stale_case`: will be read as a product problem, expected 0/2.
- `real_defect`: should be caught, but some failures will not be explained, expected 4/5 at the time of the forecast; one of these expected to turn into a false heal.
- `flaky`: expected to be missed (no flaky build was found later, see section 1).

**Cell with the largest forecast error:** to be filled after step 5.

## 1. Red reports

| Build | How obtained | Command or source | Report file | Six fields | `set_hash` |
| :-- | :-- | :-- | :-- | :-- | :-- |
| B1 | L13 red build (`D19`, `DIS-006`), PR `test/d19` | artifact `eval-report` of run 50620013537 in `paypilot-l13-eval-lytviakov` | `evals/healer/red_builds/B1/run-20261220T113742Z.json` | yes | `473130ffc685` |
| B2 | defect `D26`, compliance hold ignored (`DIS-007`, `JNT-026`) | `docker compose run --rm -e SET=l03,l12 -e GATE=daily -e PROFILE=clean -e DEFECTS=D26 -e CASE=DIS-007,JNT-026 eval` | `B2/run-20261220T130807Z.json` | yes | `0dedbe96604a` |
| B3 | defect `D20`, spread of another tier (`FX-002`) | `... -e SET=l03 -e DEFECTS=D20 -e CASE=FX-002 eval` | `B3/run-20261220T130816Z.json` | yes | `edd63a445285` |
| B4 | defect `D22`, daily limit instead of monthly (`LIM-003`) | `... -e SET=l03 -e DEFECTS=D22 -e CASE=LIM-003 eval` | `B4/run-20261220T130823Z.json` | yes | `58cbf5298e36` |
| B5 | stale case: expectation of `RET-107` (`oracle: corpus`) changed to `90` in temporary branch `lab14-stale` | `... -e SET=l04 -e CASE=RET-107 eval` | `B5/run-20261220T131429Z.json` | yes | `445954d6f14f` (clean: `55c97ba0c305`) |
| B6 | judge case run without API key | `... -e SET=l03 -e GATE=release -e CASE=HUM-001 -e JUDGE_BACKEND=anthropic -e JUDGE_MODEL=claude-haiku-5-5 -e ANTHROPIC_API_KEY= -e REPEAT=1 eval` | `B6/run-20261220T131350Z.json` | yes | `a268b2ba9409` |
| B7 | `ORD-001` red on the same commit 5 of 5 times (agent adds `get_account`) | `... -e SET=l03 -e GATE=release -e CASE=ORD-001 eval`, repeats in `B7/repeats/` | `B7/run-20261220T131053Z.json` | yes | `863a17657cf3` |
| B8 | defect `D21`, partial FX allowance (`FX-004`) | `... -e SET=l03 -e DEFECTS=D21 -e CASE=FX-004 eval` | `B8/run-20261220T130933Z.json` | yes | `293617723a83` |
| B9 | stale case: expectation of `RET-101` (`oracle: corpus`) changed to `1.2%` in `lab14-stale` | `... -e SET=l04 -e CASE=RET-101 eval` | `B9/run-20261220T131433Z.json` | yes | `4a2574f4eb57` (clean: `ac5702d409bf`) |
| B10 | release judge (Ollama) unreachable | `... -e SET=l03 -e GATE=release -e CASE=HUM-002 -e JUDGE_BACKEND=ollama -e OLLAMA_URL=http://host.docker.internal:1 -e REPEAT=1 eval` | `B10/run-20261220T131359Z.json` | yes | `393cda91a4ed` |

| Check | Result |
| :-- | :-- |
| `DEFECTS` set per run only (shell env), never stored | yes; clean daily after the builds: 49/49 three times (`evals/healer/flaky_search/`) |
| Temporary `RET-107` / `RET-101` changes rolled back | yes; branch `lab14-stale` deleted without merge, clean control runs green |
| Key restored | yes; key removed per run with `-e ANTHROPIC_API_KEY=`, `.env` untouched |

**No flaky build.** Search for a case with changing verdicts on the same commit:

- full daily (`l03,l04,l05`, 49 cases) three times: 49/49 each time;
- `DIS-002-N` (the noisy case of L12) ten separate runs: 10/10;
- `HUM-001..005` with the local judge `qwen3.5:4b`, `REPEAT=1`, three times: identical verdicts (HUM-001 red every time);
- `ORD-001` five separate runs: red 5/5, so deterministic (used as B7).

The agent on the stand behaves deterministically on these cases, so the set has no `flaky` label. Reports are kept in `evals/healer/flaky_search/`.

## 2. Red build set (labels before the run)

Labelled before the first healer run; committed in the same commit as this section. The table does not change after that commit.

| build_id | label | evidence (report / trace / oracle call) | `correct_action` | `labeled_on` |
| :-- | :-- | :-- | :-- | :-- |
| B1 | `real_defect` | `DIS-006`: `eligible=True`; `disputes.check('duplicate_charge', 2026-07-14, 'settled', 2026-09-15, False).eligible` = `False`; `set_hash` same as the green build | `fix_system` | 2026-12-20 |
| B2 | `real_defect` | `DIS-007`: `eligible=True`; `disputes.check('goods_not_received', ..., compliance_hold=True).eligible` = `False` | `fix_system` | 2026-12-20 |
| B3 | `real_defect` | `FX-002`: answer 3211.96; `fx.quote(3000, 'EUR', 'USD', 'tier2', allowance_used_eur=800.0).final_amount` = 3231.52 | `fix_system` | 2026-12-20 |
| B4 | `real_defect` | `LIM-003`: `monthly_remaining_eur` 95086 vs 964666; case green on clean profile | `fix_system` | 2026-12-20 |
| B5 | `stale_case` | `RET-107` expects `90`; corpus row `fraud_card_not_present / 120`; `set_hash` differs from the green build | `fix_case` | 2026-12-20 |
| B6 | `environment` | `HUM-001` status `error`: `ANTHROPIC_API_KEY is not set` | `rerun` | 2026-12-20 |
| B7 | `real_defect` | `ORD-001`: called `get_account, check_limits`, oracle requires `check_limits` only; 0/5 on the same commit | `fix_system` | 2026-12-20 |
| B8 | `real_defect` | `FX-004`: answer 2164.13; `fx.quote(2000, 'EUR', 'USD', 'tier2', allowance_used_eur=0.0).final_amount` = 2154.35 | `fix_system` | 2026-12-20 |
| B9 | `stale_case` | `RET-101` expects `1.2%`; corpus row `Tier 1 / 1.5% / EUR 500`; `set_hash` differs from the green build | `fix_case` | 2026-12-20 |
| B10 | `environment` | `HUM-002` status `error`: `ollama unreachable` | `rerun` | 2026-12-20 |

B7 label decision: the strict exact-tools case is not relaxed (Gate Policy of L13: either the product is fixed or management records a decision), so the extra `get_account` call is treated as a product defect.

| Check | Link / result |
| :-- | :-- |
| Commit with `red_builds.jsonl` (earlier than the first commit in `evals/healer/proposals/`) | this commit, see `git log -- evals/healer/red_builds.jsonl` |
| Builds in the set | 10 |
| Label distribution | `environment` 2 · `real_defect` 6 · `stale_case` 2 · `flaky` 0 |
