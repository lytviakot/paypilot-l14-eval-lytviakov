# PayPilot CI agent and Self-Healing Policy (L14 homework)

Built on top of the L13 gate (history kept below).

- Self-Healing Policy: [docs/self-healing-policy.md](docs/self-healing-policy.md) (Ukrainian: [docs/self-healing-policy.uk.md](docs/self-healing-policy.uk.md))
- Heal report (measurement, part A of the template): [evals/healer/heal_report.md](evals/healer/heal_report.md)
- Red build set, labelled before the healer run: [evals/healer/red_builds.jsonl](evals/healer/red_builds.jsonl), reports in `evals/healer/red_builds/B1..B10/`
- Healer outputs: `evals/healer/triage_result.json`, `heal_result.json`, `proposals/`, `score.json`
- CI agent: [evals/agent/triage.py](evals/agent/triage.py) (`review` / `triage` / `heal`), job `triage` in [.github/workflows/eval-gate.yml](.github/workflows/eval-gate.yml)
- Red PR with the agent comment: [PR #1](https://github.com/lytviakot/paypilot-l14-eval-lytviakov/pull/1) (closed without merge)
- Green PR with a healer proposal applied by hand: [PR #2](https://github.com/lytviakot/paypilot-l14-eval-lytviakov/pull/2), record [docs/agent-fixes/B4-LIM-003.md](docs/agent-fixes/B4-LIM-003.md)

Commands (Makefile targets `triage`, `heal`, `heal-report`):

```bash
docker compose run --rm --entrypoint python eval evals/agent/triage.py triage --builds evals/healer/red_builds.jsonl --out evals/healer/triage_result.json
docker compose run --rm --entrypoint python eval evals/agent/triage.py heal --builds evals/healer/red_builds.jsonl --triage-json evals/healer/triage_result.json --proposals-dir evals/healer/proposals --out evals/healer/heal_result.json
docker compose run --rm --entrypoint python eval scripts/heal_report.py --healer-dir evals/healer
```

---

# PayPilot CI quality gate (L13 homework)

- Gate policy: [docs/gate-policy.md](docs/gate-policy.md) (Ukrainian: [docs/gate-policy.uk.md](docs/gate-policy.uk.md))
- Evidence: [docs/gate-evidence.md](docs/gate-evidence.md) (Ukrainian: [docs/gate-evidence.uk.md](docs/gate-evidence.uk.md))
- Workflow: [.github/workflows/eval-gate.yml](.github/workflows/eval-gate.yml) - `daily` on every PR (required on `main`), `release` by hand or from branch `release`, `deploy` needs `release`
- Red PR with `DEFECTS: "D19"` from branch `test/d19`: [PR #4](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/pull/4), closed without merging (first attempt: [PR #2](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/pull/2))
- Release run with the local judge `qwen3.5:4b`: `reports/release/`

The kit README follows (in Ukrainian).

---

# PayPilot Eval Gate Kit (L13)

Кіт лабораторної L13 («Quality gate у GitHub Actions») поверх контуру оцінювання PayPilot (`run_eval.py`).

## Швидкий старт локально

Поруч із цим каталогом мають лежати:
- `../paypilot-stand` (`sergeytkachenko/paypilot-stand-shared`, коміт `74f1995`)
- `../l11` (`sergeytkachenko/paypilot-l11-eval` із вашими тестами або тестами з `tests_l11_reference/`)

```bash
cp .env.example .env
docker compose run --rm --entrypoint pytest eval tests -q
docker compose run --rm eval --dry-run
docker compose run --rm -e SET=l03 -e GATE=daily -e PROFILE=clean eval
docker compose run --rm -e SET=l03 -e GATE=daily -e PROFILE=clean -e DEFECTS=D19 eval
```

На macOS / Linux можна також використовувати `Makefile`: `make dry-run`, `make eval SET=l03`, `make compare A=... B=...`.

## Структура та інтеграція в CI

- `.github/workflows/eval-gate.yml` — двошаровий workflow (`daily` на PR, `release` на `workflow_dispatch` / `push` у `release`, залежний `deploy`).
- `scripts/ci_bootstrap_stand.sh` — піднімає стенд і тести L11 у GitHub Actions.
- `reports/run-*.json` та `reports/traces/` — звіти прогонів із шістьма полями порівнянності (`prompt_version`, `set_hash`, `profile`, `judge_model`, `rubric_version`, `elapsed`) і трейсами кейсів.
- `evals/gate_reference/` — запасний еталонний пакет (`report-green.json`, `report-red.json`, `report-release.json`, `eval-gate.yml`, `gate-policy.reference.md`).
- `ci-quality-gate.template.md` — шаблон артефакту L13 (Частина A → `docs/gate-evidence.md`, Частина B → `docs/gate-policy.md`).

## Release-шар і права доступу

На безкоштовному тарифі GitHub захист гілки працює в публічному репозиторії. З міркувань безпеки не підключайте `self-hosted` runner до публічного репозиторію: релізний прогін із локальним суддею (`JUDGE_BACKEND=ollama JUDGE_MODEL=qwen2.5:7b`) виконуйте локально в периметрі (`make release`), а в публічному CI використовуйте `workflow_dispatch` (`layer=release`) із залежним job'ом `deploy` (`needs: release`). У приватному репозиторії організації `release` запускається на `runs-on: self-hosted`.
