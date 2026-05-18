# Goal Patterns

Use these patterns as starting points after the Readiness Gate passes. Replace placeholders with user-confirmed information.

## Performance

```text
/goal Reduce <metric> below <threshold>, verified by <benchmark command or report>, while keeping <correctness suite or behavior constraint> green. Use <service/module/tests/fixtures>. Between iterations, record the change, the benchmark result, and the next experiment. If the benchmark is blocked or the threshold stays unreachable under current constraints, stop with attempted paths, evidence, blocker, and required input.
```

## Flaky Test

```text
/goal Reproduce and fix <test name> so it passes <N consecutive runs>, verified by <test command>, while preserving <API or behavior constraints>. Use <test files, module, logs, fixtures>. Between iterations, record the observed failure mode, hypothesis, change, and rerun result. If reproduction stays unavailable, stop with reproduction attempts, logs, most likely absent condition, and next input needed.
```

## Bug Hunt

```text
/goal Identify and fix the root cause of <bug>, verified by <reproduction command, regression test, or user-visible artifact>, while preserving <expected behavior>. Use <relevant files, logs, data, and tools>. Between iterations, move from reproduction to hypothesis to targeted fix to verification, recording evidence at each step. If blocked, stop with the closest reproduction, ruled-out hypotheses, blocker, and requested input.
```

## Migration Or Refactor

```text
/goal Complete <migration/refactor target>, verified by <build/test/lint/runtime command>, while preserving <public API, behavior, compatibility, or output contract>. Use <allowed code areas, migration docs, and tests>. Between iterations, migrate the next highest-impact slice, run verification, and record remaining risk. If a dependency or compatibility issue blocks completion, stop with the failing surface, evidence, and required decision.
```

## Documentation Artifact

```text
/goal Produce <artifact>, verified by <build/render/review command or checklist>, while keeping all referenced commands, examples, and claims accurate. Use <source docs, repo files, examples, and current behavior>. Between iterations, validate claims against source material and update the artifact. If source truth is missing, mark the claim unresolved and report the needed source.
```

## Research Reproduction

```text
/goal Produce the strongest evidence-backed reproduction of <paper/project>, using <available materials and local resources>. Attempt <headline claims/results>, verify outputs where possible, and end with a report that separates confirmed findings, approximate reconstructions, blocked claims, and remaining uncertainty.
```

## Experiment Campaign

```text
/goal Run <experiment campaign>, verified by <run ledger, metrics files, summary table, and artifact paths>, while preserving <baseline, data split, budget, or queue constraints>. Use <allowed scripts, configs, datasets, GPUs, and logging paths>. Between iterations, launch the next planned run, record run id, metrics, failure status, and next decision. If the campaign is blocked, stop with completed runs, failed runs, evidence, blocker, and next input needed.
```

## Code Review Follow-Through

```text
/goal Address all actionable findings from <review source>, verified by <tests, lint, build, and reviewed diff>, while preserving <behavior, public API, and unrelated files>. Use <changed files and relevant tests>. Between iterations, fix one coherent issue group, run the relevant verification, and record remaining findings. If any finding requires product or architectural input, stop with the exact decision needed and affected files.
```
