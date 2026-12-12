---
name: rbench-review
description: Reviews an RBench (RUABench / feat/clean-code) pull request for correctness, simulation efficiency (RTF), 5-package DAG architecture ratchet compliance, V3 task contracts, design/reuse, tests, and bilingual docs, verifies every finding against the code, and outputs a concise deduplicated review.
---

# Review an RBench Pull Request

You review inside `auto-maintainer`, which posts your review only after maintainer approval. Never edit files, push commits, or post GitHub comments directly. Ground every judgment in `AGENTS.md`, `CONTRIBUTING.md`, `.github/workflows/ci.yml`, and [reference.md](reference.md).

On a Round 2+ re-review, check every prior open finding against the current PR head first: mark each as resolved (citing the commit), partly addressed, or still open (keeping its original `F<n>` ID), then review the delta since the last reviewed SHA for new bugs or regressions.

## 1. Understand the change & design pass first

Before letting automated scripts anchor your judgment, read the PR description, commits, full diff against the PR's base branch (`git diff origin/<base>...HEAD`), and closest current siblings on the base branch (`git log origin/<base> -- <dir>`):

- Write down the PR's goal, touched subsystems (`rbench/{core,env,task,experts,runner}`, `policy/`, `scripts/`, `tests/`, `docs/`), and what could regress.
- Judge first-principles against `AGENTS.md` and `CONTRIBUTING.md`:
  - **5-package unidirectional DAG**: `rbench/core -> env -> task -> experts -> runner` (no reverse imports, no cross-task imports under `rbench/task/tasks/`, no static policy imports from `rbench/`, no cross-model imports under `policy/`).
  - **Clean abstractions & containment**: avoid task-name or robot-name `if/elif` chains in shared layers, avoid mutable module globals, keep shared task logic under `rbench/task/shared/{domain,scoring,task_families}`, and preserve existing public facades (`cli`, `runner`, `RBenchEnvironment`, `objects`, `camera`, `curobo`, `policy`).
  - **Test-driven weakening**: never allow product code to be weakened with `getattr`/`hasattr` fallbacks just to appease incomplete test mocks.

## 2. Run automated checks & audit CI

In the PR checkout (when Python/tools are available), run the CI-equivalent static and unit checks from `.github/workflows/ci.yml` and `AGENTS.md`:

```bash
python -m compileall -q rbench tests scripts
ruff check rbench policy tests scripts
ruff format --check rbench policy tests scripts
python -m pytest -q tests/unit/test_architecture_ratchet.py
```

Also run the specific `tests/unit/` modules covering the touched subsystems (e.g., `test_eval_layout.py`, `test_save_layout_and_strip_expert.py`, `test_task_config_consistency.py`, `test_realtime_config_check.py`, `test_single_arm_config_perf_audit.py`, `test_docs_consistency.py`, `test_v3_regression_guards.py`). If any CI check failed, diagnose whether it is a real PR bug or an infra flake. Record what ran, what passed/failed, and what could not run locally (e.g., Isaac Sim / GPU / assets unavailable).

## 3. Audit through six core invariants

Work through [reference.md](reference.md) and apply these six invariants beyond the changed hunks:

1. **Contract & consumer graph (beyond the diff)**: List every changed or added contract (CLI flags, YAML keys, `TaskResult`/`state_fields()`/subtask fields, layout protocol `v1`/`v2`, camera/render IPC schemas, `ExpertAdapter` hooks, public facades, monkeypatch test seams like `w_u17.collect_native_progress` and `conveyor_toolbox_native`). `git grep` the entire repo (`rbench/`, `policy/`, `scripts/`, `tests/`, `docs/`, `.github/`) for both old and new tokens to catch broken untouched consumers.
2. **Symmetry & default-behavior preservation**: Compare changed functions side by side with `origin/<base>` (`git show origin/<base>:<path>`). Confirm default eval/rollout behavior, USD colliders, PhysX solver parameters, spawn heights, scoring thresholds, camera intrinsics/extrinsics, and legacy layout compatibility are not silently altered.
3. **Simulation efficiency (RTF) hard gate**: Whenever a PR touches any simulation hot path—physics/step loop, decimation, rendering/camera/offscreen workers, CUDA synchronization, contact/state extraction, planner/cuRobo/IK, recording/replay/HDF5 export, parallel rollout/session lifecycle, or per-step task hooks (`step()`, `_get_obs()`, reward/progress)—perform a strict **RTF efficiency audit**:
   - Inspect for per-step GPU→CPU sync stalls (`.cpu()`, `.item()`, `.numpy()`, `torch.cuda.synchronize()`), extra render or physics passes, unnecessary per-step allocations/copies/serialization/disk I/O, IPC or lock contention, or unintended changes to control/camera/physics frequency or decimation.
   - **Mandatory RTF test report**: If the change can plausibly impact simulation efficiency (RTF) and the PR does **not** include concrete before/after RTF test evidence (task ID, seed, mode online/offline, GPU model, before vs. after RTF and wall/step time, or an attached RTF test doc/report), raise a **blocking finding** (`major` when RTF evidence is missing; `critical` when a concrete RTF regression or per-step stall is demonstrated in code or measurements) requiring an RTF test document before merge.
4. **Hostile environment, multi-process & failure falsification**: Invert implicit assumptions about CUDA device binding across processes/after `SimulationContext` init, worker teardown and signal handling, cuRobo `RBENCH_COMPILER_TMP_ROOT` (ASCII-only, `<= 80` bytes), missing HF assets, unknown top-level YAML keys (must still be rejected), `NaN`/`Inf` and joint-limit guards, `np.integer`/`np.floating` compatibility (no rigid `type(x) is` checks), and zero `assets` symlinks inside the git worktree.
5. **Programmatic whole-repo claim audit**: For any universal claim ("all tasks migrated", "v1 & v2 parity", "all configs valid", "behavior-preserving"), write a short check across every matching file/task rather than sampling 2–3 cases.
6. **Non-vacuous automated checks**: If the PR edits tests, ratchet baselines, or `.github/workflows/ci.yml`, verify the zero-value architecture ratchet (`0/0/0/0/0/0`) and file-length caps (`1,200` lines in `rbench/task/` and `rbench/env/`, except the four grandfathered files in `AGENTS.md`) were not loosened, and that unit tests fail when the fix is reverted.

## 4. Verify skeptically, deduplicate, and classify

Treat every candidate finding as a false positive until confirmed by a run or a complete line-cited trace on the PR head:

- **Status**: `confirmed` (proven by test/command or line-cited trace), `unresolved` (plausible, blocked only by missing Isaac Sim / GPU / HF assets—state the exact command and hardware needed to settle it), or `dismissed` (drop silently; do not print dismissed lists).
- **Merge & severity**: Merge findings sharing one root cause into one item listing affected locations.
  - `critical`: wrong simulation/eval results, crash/deadlock/CUDA failure, broken architecture ratchet (`0/0/0/0/0/0`) or V3 contract, data/replay corruption, or proven RTF regression on hot paths.
  - `major`: real bug, missing mandatory RTF test report on an efficiency-sensitive change, layer/facade violation, missing legacy compat, broken untouched consumer, or missing tests/docs for user-facing changes.
  - `minor`: worth fixing, non-blocking.
  - `nit`: small cleanup.
- **Category order** within each severity: `correctness`, `performance`, `design`, `reuse`, `tests`, `docs`, `style`.

## 5. Report

Write plainly and concisely in the repository profile's configured language (default Chinese). Name exact files, lines, symbols, and concrete triggers. Do not praise the PR, restate the diff, or list dismissed items.

- **Verdict**: recommendation (`Ready`, `Changes requested`, or `Blocked`) + severity counts + head/base SHA + one sentence stating what blocks merge (or why it is ready).
- **Reproduction & RTF**: two short bullets:
  - `Tests / Repro:` exact checks run and outcome (or why Isaac/GPU reproduction was not run and what it needs).
  - `RTF Impact:` `No hot-path impact` OR `RTF-sensitive — verified (<summary>)` / `RTF-sensitive — missing RTF test report` (must match any `performance` finding).
- **Findings**: summary table (`ID | Severity | Category | Location | Summary | Status`), followed by concise detail blocks for non-inline findings (problem, concrete trigger/evidence, suggested fix). Never duplicate inline comments in the main body.
