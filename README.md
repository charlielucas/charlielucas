# Charlie Lucas

Machine learning engineer building reliable systems around data and model
outputs.

I came to machine learning through physics, scientific research, and data and
operations work. In my current role, I am the sole technical owner of a
production catalog-classification and enrichment pipeline and its staged SQL
Server-to-Databricks migration. I contribute to the broader shared platform in
selected reliability areas.

Recent production scope includes hybrid scikit-learn and LLM classification for
18,000+ parts, controlled corrections and backfills across 45K+ catalog records,
analytics over a roughly 2.3M-row dataset, and health diagnostics across roughly
300 scheduled jobs.

My migration work emphasizes measurable parity and reversible change. Automated
read-path coverage and a separate reconciliation validator protect the legacy
contract; one validation pass caught a 34% row-loss regression before release.
The production backend cutover remains staged behind further implementation and
a development rehearsal.

## Selected projects

- [SKU Sleuth](https://github.com/charlielucas/sku-sleuth): an interactive batch-classification control room with abstention-first decoding, evaluation, fail-closed quality gates, schema-drift evidence, lineage, artifact integrity, and post-load reconciliation.
- [Weekmark Household Lab](https://github.com/charlielucas/household-finance-lab): a full-stack decision-support dashboard with a 13-week cash runway, bounded scenario API, exception signals, deterministic synthetic data, accessibility work, and documented model guardrails. [Live demo](https://weekmark-household-lab.charlielucas95.chatgpt.site)
- [Orbital Mechanics Simulation](https://github.com/charlielucas/orbital-mechanics-simulation): a NumPy and RK4 astrodynamics implementation with quantitative two-body and J2 validation, reproducible plots, and machine-readable evidence.

## How I work

- Make failure modes and acceptance thresholds explicit.
- Keep model output reviewable, traceable, and safe to correct.
- Separate measurement from policy and preserve the evidence behind decisions.
- Stage high-risk changes with validation, snapshots, rollback, and verification.

All public projects use synthetic or illustrative data. They include no employer
code or private datasets.
