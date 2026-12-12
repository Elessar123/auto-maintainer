# RBench PR Review Checklist

Checklist for Step 3 of [SKILL.md](SKILL.md), tailored to `Elessar123/RBench` (`feat/clean-code`), aligned with `AGENTS.md`, `CONTRIBUTING.md`, and `.github/workflows/ci.yml`. Always cross-reference against `origin/<base>` (`git show origin/<base>:<path>`) and cite exact `path:line` on the PR head.

## correctness

- [ ] **Logic & state boundaries**: off-by-one, inverted conditions, wrong defaults, mutated shared state, missing RNG stream seeding (keep randomness in task/env seeded streams).
- [ ] **Simulation physics & task semantics**: USD colliders, PhysX solver parameters, spawn heights, contact checks, grasp/release thresholds, `TaskResult`, `state_fields()`, and subtask scoring fields are preserved unless intentionally changed and justified.
- [ ] **Multi-process & CUDA lifecycle**: torch CUDA device re-binding after `SimulationContext` init in render/eval workers, clean subprocess shutdown (`SIGTERM`/timeout), no leaked GPU contexts, shared memory, sockets, or zombie workers.
- [ ] **Layout & replay compatibility**: legacy layout `v1` and portable `v2` protocol compatibility, deterministic layout reload (no unintended re-seeding on load), HDF5 recording/replay fidelity, and online/offline mode parity.
- [ ] **Input & numeric boundaries**: unknown top-level YAML keys are still rejected; physics, joint-limit, and `NaN`/`Inf` errors are preserved; numeric checks accept `np.integer` and `np.floating` (no rigid `type(x) is int/float`).
- [ ] **Caller & consumer sweep**: for every changed signature, CLI option, YAML field, layout key, or public facade (`cli`, `runner`, `RBenchEnvironment`, `objects`, `camera`, `curobo`, `policy`), `git grep` all callers across `rbench/`, `policy/`, `scripts/`, `tests/`, and `docs/`.
- [ ] **RPent & policy contracts**: RPent embodiment prompts stay independently maintained; `policy/{vla,wam,agent}/` only shares through `policy/common/` and never cross-imports concrete models.

## performance (RTF — mandatory gate)

Any PR touching simulation step loops, decimation, rendering/camera pipelines, contact/state extraction, planner/cuRobo/IK, recording/replay/HDF5 I/O, or parallel rollout/session orchestration must pass every item below:

- [ ] **Per-step GPU/CPU sync stalls**: no new `.cpu()`, `.item()`, `.tolist()`, `.numpy()`, or `torch.cuda.synchronize()` calls inside per-physics-step or per-control-step loops without batching/amortization.
- [ ] **Render & sensor overhead**: no redundant `render()`/`update()` calls, unnecessary camera resolution/frequency increases, duplicate texture/frame copies, or synchronous encoding/disk writes on the sim thread.
- [ ] **Decimation & frequency discipline**: `max_env_steps` remains in physics steps (not silently converted by control frequency); physics/control/camera frequencies and decimation ratios match config/layout.
- [ ] **Per-step Python & I/O overhead**: no heavy object creation, YAML/JSON parsing, deep copies, or blocking file/HDF5 flushes inside tight step loops; recording/replay hooks remain lightweight and zero-cost when disabled.
- [ ] **Parallelism & lock contention**: no new global locks, serialized IPC round-trips, or unbounded polling loops in multi-worker / multi-env runs.
- [ ] **Mandatory RTF test document**: if the PR can affect simulation efficiency (RTF), the PR description or an attached/committed RTF test report must provide comparable **before vs. after** measurements (task ID, seed, online/offline mode, GPU model, RTF, wall-clock/step time). Missing RTF evidence on an efficiency-sensitive change is a **blocking `major` finding** (or `critical` if a concrete regression is proven).

## design (architecture ratchet & clean-code rules)

- [ ] **Zero-value architecture ratchet (`0 / 0 / 0 / 0 / 0 / 0`)**: verify `tests/unit/test_architecture_ratchet.py` and `architecture_ratchet_baseline.json` stay strictly at zero for:
  1. top-level import cycles (`max_top_level_sccs == 0`);
  2. all-scope import cycles including deferred function imports (`all_scope_sccs == []`);
  3. layer inversions (`layer_inversion_edges == []`);
  4. cross-module private imports (`private_import_entries == []`);
  5. undeclared runtime `getattr` on task objects;
  6. rigid `type()` comparisons (`rigid_type_comparisons == 0`).
  Never loosen baselines or add allowlist entries.
- [ ] **Five-package unidirectional DAG**: `rbench/` top-level keeps only `configs/` and `core -> env -> task -> experts -> runner`; `rbench/env/` keeps its subpackage DAG (`camera`, `observation`, `planner`, `robot`, `scene`); `rbench/task/tasks/` modules never import each other; `rbench/` never statically imports `policy/`.
- [ ] **Evaluation layer boundaries**: runtime evaluation only imports `rbench.runner.evaluation.metrics` and `rbench.runner.evaluation.drain`; metrics do not depend on execution/report; report does not depend on runner scheduling.
- [ ] **File line caps**: files in `rbench/task/` and `rbench/env/` stay `<= 1,200` lines (except the four grandfathered caps in `AGENTS.md`: `state_extractors.py` 1864, `world.py` 1443, `mechanisms.py` 1352, `contacts.py` 1340).
- [ ] **Test seams & public facades**: monkeypatch seams (such as `w_u17.collect_native_progress` and `conveyor_toolbox_native`) remain effective after refactoring; public facades remain intact.
- [ ] **Clean repo & packaging**: no `assets` symlinks inside the git worktree; no HF assets bundled in `pyproject.toml`; no dead code or unrelated churn.

## reuse

- [ ] **Shared task & expert layers**: shared task helpers belong in `rbench/task/shared/{domain,scoring,task_families}`; single-arm shared expert logic reuses `SharedSingleArmExpertAdapter` rather than copy-pasting per task.
- [ ] **Existing utilities**: reuse existing `rbench/core/{schema,geom,layout,scoring}` and `rbench/runner/recording/` helpers; cite `origin/<base>:<path>:<line>` when flagging duplication.

## tests & CI

- [ ] **CI parity**: passes `compileall`, `ruff check`, `ruff format --check`, `test_architecture_ratchet.py`, and all relevant `tests/unit/` suites from `.github/workflows/ci.yml`.
- [ ] **Non-vacuous tests**: bug fixes include regression tests that fail without the change; tests exercise public contracts rather than over-mocking internal helpers.
- [ ] **E2E / hardware claims**: static `--check-config`, asset preview, task completion, and realtime RTF performance are reported separately (never conflate config check or preview with physical completion or RTF).
- [ ] **cuRobo temp path**: any cuRobo launch script sets `RBENCH_COMPILER_TMP_ROOT` to an ASCII-only absolute path `<= 80` bytes (e.g. `/tmp/rb_c`).

## docs

- [ ] **Docs-to-code parity**: CLI flags, config schemas, task catalogue entries, and workflow steps match the code and pass `tests/unit/test_docs_consistency.py`.
- [ ] **Bilingual parity**: when user-facing manuals change under `docs/source/` or `docs/source-zh/`, keep EN/ZH manuals consistent, concise, and copy-paste runnable.

## style

- [ ] **Lint & format**: clean under `ruff check rbench policy tests scripts` and `ruff format --check rbench policy tests scripts`.
- [ ] **PR metadata**: clear title/description, scope matches the PR goal, and any benchmark/RTF/e2e claims cite exact seed, config, and observed result.
