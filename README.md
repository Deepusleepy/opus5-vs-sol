# Opus 5 vs Sol

A firsthand comparison of Opus 5 and Sol on the same nine coding, planning, and review tasks.

**[Read the full report](https://deepusleepy.github.io/opus5-vs-sol/)**

Both models received identical prompts across Go, Rust, TypeScript, Node, React, planning, and code review. Five coding tasks were also rerun at high effort. Outputs were anonymized before cross-review.

## Summary of results

Both Sol-family judges independently scored the blind matchup **Opus 5, Sol 3**.

- Opus was usually more complete, more thoroughly tested, and safer on subtle failure paths.
- Sol was faster in 11 of 14 task-effort comparisons and wrote much less code.
- At high effort, 2 of 2 tracked implementation bugs were fixed, while none of the 5 tracked design flaws changed.
- All 24 code submissions passed their own tests. Real failures appeared only when judges checked against the spec or wrote adversarial probes.

This is a small firsthand evaluation, not a general model ranking.

## What is in this repo

- `index.html` is the public report hosted on GitHub Pages.
- `assets/` holds the share image for the report.
- `artifacts/tasks/` holds the nine task prompts.
- `artifacts/runs/` holds curated model-authored source, tests, manifests, summaries, plans, and reviews.
- `artifacts/review-*.md` and `artifacts/final-judge-*.md` hold the blind judge reports.
- `artifacts/*mapping.txt` holds the anonymous A/B mappings.
- `VERIFICATION.md` records recomputed totals and publication checks.
- `x-posts.md` holds draft social copy for sharing the evaluation.

Dependencies, build caches, Rust targets, large fixtures, duplicate blind trees, local runner config, and orchestration files are excluded.

## Caveats

- One run per model, task, and effort level.
- Systems-heavy task mix with little visual or product work.
- Two judge families, not four independent families.
- Tasks T1 through T8 produced the 32 blind judgments; T9 was graded separately against a seeded 17-defect answer key.

Full artifact notes and metric definitions are in [`artifacts/README.md`](artifacts/README.md).
