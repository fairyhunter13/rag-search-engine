---
type: Decision
title: The bundle follows upstream OKF v0.3
description: This bundle is written to OKF v0.3 with the upstream okf-generate skill and gated by upstream validate.py --strict.
generated: { by: omp/claude-opus-5-5, at: "2026-12-11T06:10:02Z" }
sources:
  - id: okf-spec
    resource: https://github.com/open-knowledge-format/open-knowledge-format/blob/dfef2d1572aba0f9a1b7d305f6cf02836b62cce1/SPEC.md
    title: Open Knowledge Format v0.3
---

# Decision

On 2026-12-11 this bundle moved from the fairyhunter13/okf checker (`okfrules` v0.6.1) and its house rules to upstream OKF v0.3.[^okf-spec] The gate is upstream `validate.py --strict`, run by `.githooks/pre-push` and by CI where the repo has CI. Path fields name repo files with a path relative to the concept file, which v0.3 treats as external to the bundle. Concepts that described the old checker are deleted, and log.md records them.

[^okf-spec]: Open Knowledge Format v0.3
