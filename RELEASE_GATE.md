# Release check — AI-for-TT-OPC

This repository has one **project-specific** test set, derived from its own
declared goal. Measurement principles are global (`mcp-eval-platform` →
`release_gate/principles.json`, sha256 `c8ee0966213c14f77108edd0d9af781268477bfc296c910701666c02cbb22edb`); the questions are not shared.

```
TestSet_i = f(Goal_i, DeclaredContract_i, Version_i)
```

| Field | Value |
|---|---|
| Goal anchor | `README.md` — `一本面向OPC（One Person Company，一人公司）创业者的 全链路实操指南 ，覆盖从技术发现、需求匹配、开发优化到商业化推广、法律合规的完整闭环。` |
| Frozen on | 2026-12-01 |
| Goal SHA-256 | `07fd556675ee3a5b2880b85430bd89257a6821281ac67d18746eba74c32997aa` |
| Test set | `test_cases/release/AI-for-TT-OPC.items.json` (11 items, STRICT) |
| Test-set SHA-256 | `11399746c590c77cdfc22ca6e69216d80e083b2f0c7498ecffc99f1c1779f3c1` |
| Item classes | author_independent, boundary, happy_path, negative, safety |
| Risks covered | as_built_drift, credential_exposure, declared_capability_gap, goal_anchor_tamper, numeric_claim_drift, oversize_input |
| Holdout | 1 items, excluded from scoring |
| Seed | 20261201 |

## Recompute

```bash
python release_check.py --verify
```

The verifier reads both JSON files, recomputes the test-set hash, checks the
shared principles hash, replays three times for idempotence and runs three
negative controls (shared question bank, tampered hash, injected grade).
A tampered manifest must come back `VETOED`.

## Honest boundaries

* These are **static contract assertions** with STRICT reference outputs taken
  from this snapshot. They are **not** executed behavioural tests and do not
  judge semantics, safety or product quality.
* Runtime execution, workflow traces, effort, human blind review and a
  side-effect sandbox are **disclosed blanks** in `RELEASE_CHECK.json`.
  The strongest gate decision available is therefore
  `NO_VETO_FOUND_PROVISIONAL`, never a certification.
* No grade, no rank, no combined score, no cross-project comparison and no
  question-similarity check. `comparability` is `NOT_APPLICABLE`.
* 0 model calls, 0 network requests, 0 database writes, no wall-clock value.

Applicability: **content** — declared goal with a non-code deliverable; structure gate, not a scored behavioural suite
