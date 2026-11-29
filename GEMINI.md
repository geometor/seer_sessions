# GEOMETOR • `seer_sessions` (`geometor/seer_sessions`)

Empirical archive, benchmark retrospective, and static web navigator spanning **14 benchmark suites, 475 session batches, 2,939 unique ARC-AGI puzzles, and 8,514 reasoning trials**.

## Key Paths

- **`docsrc/`**: Retrospective treatises, benchmark matrices (ARCv1, ARCv2, ConceptARC, Mini-ARC), and puzzle atlas compiled via `photon-platform/publish`.
- **`src/geometor/seer_sessions/`**: Corpus loaders, data models, and static site builders.
- **`sessions*/`, `reports/`, `tasks/`**: Raw empirical session batches and generated benchmark reports.

## Guardrails & Verification

- Treat raw `sessions*/` logs as read-only historical benchmark records; derive summaries into `reports/` or `docsrc/`.
- Verify documentation updates with `publish build`.
