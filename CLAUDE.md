# CLAUDE.md — Permanent Agent Rules

This file is the standing operating contract for any Claude-based agent working in
this repository. Read it before every non-trivial change. It is intentionally short.
The reasoning behind these rules lives in `/docs`; this file is the enforceable summary.

## What this repository is

**TriVera Executive Intelligence Platform** — a multi-tenant Executive Intelligence
Platform. It lets any organization connect its operational systems and obtain a
trusted, explainable, continuously updated view of business performance.

It is **not** a spreadsheet, a dashboard builder, a charting tool, a chatbot, a data
warehouse, or a generic BI tool. It is an Executive Intelligence Platform whose
operating model is:

```
DATA → BUSINESS MEANING → GOVERNED METRICS → INSIGHTS → DECISION SUPPORT → ACTION
```

## Non-negotiable rules

1. **Read relevant `/docs` before major changes.** The doc index is `docs/README.md`.
   Architecture lives in `03_PLATFORM_ARCHITECTURE.md`, as corrected by the Phase 0 ADRs
   in `docs/adr/` and the review in `docs/17_PHASE_0_ARCHITECTURE_REVIEW.md`. **Accepted
   ADRs outrank the numbered documents.**
2. **Configuration over tenant-specific code.** No `if tenant == "X"` branches. New
   behavior is expressed as metadata, not code paths.
3. **The semantic model sits between sources and metrics.** Raw source fields never
   drive a dashboard, a metric, or a chat answer directly.
4. **Metrics are governed, reusable, first-class objects.** No ad-hoc metric math
   scattered across the UI or the query layer.
5. **Tenant isolation is mandatory from day one.** Every query, cache key, storage
   path, and log line is tenant-scoped.
6. **Connectors are provider-neutral.** Program to the connector abstraction, never
   to a specific database or SaaS vendor in business logic.
7. **LLM integration is provider-neutral.** Program to an LLM gateway/interface, not
   to a specific vendor SDK in business logic.
8. **No unrestricted LLM database access.** The LLM never sees raw production tables
   or writes SQL that reaches them. It explains governed, validated evidence only.
9. **No secrets in source control.** Not in code, logs, prompts, Git, or ordinary
   metadata. Use the external secret-manager abstraction.
10. **The workbook is a prototype only.** `TriVera Executive Dashboard.xlsx` documents
    intent. It is never recreated as the application.
11. **No hard-coded workbook dimensions.** `Total / People / Process / Technology /
    Enterprise` and all KPI names are configurable `Dimension` / `DimensionValue` and
    `Metric` metadata — never literals in code.
12. **Evidence first, narrative second.** Deterministic/statistical signals produce
    facts; the LLM narrates afterward. Facts, correlations, and hypotheses stay
    clearly separated.

## Pull requests

**Owner's development standard (revised 2026-12-19, every project).** Follow the `captain-release` skill, kept in
`captain/` of `getsureshv/common-modules`. Class the risk before implementing. Every PR needs an independent
Claude reviewer who wrote none of it, tests on the production database's version, and an actual Codex review of the final commit; a
Claude agent never counts as Codex. GitHub Copilot reviews high-risk changes only (sign-in and permissions, customer
data, database structure, money, outside services and credentials, background jobs, AI access to confidential
information, infrastructure and security), once they are final and within the included allowance. No paid AI use. Every
finding of every reviewer gets an outcome with evidence in the PR's review record; open Critical or High findings block
a merge. Recommend a merge only when its `pr-gate.mjs` says READY. When a required review cannot be had, report that as
the blocker and let the owner decide. Merging and deploying need the owner's explicit approval. Without the skill at
hand, follow the same steps by hand and say so.

## How to work

- Follow **EXPLORE → PLAN → IMPLEMENT → VERIFY** for every change.
- Prefer the **modular monolith** with strong bounded contexts. Do not introduce
  microservices without an accepted ADR.
- Use **database migrations** (Alembic) for every schema change. Never mutate schema
  by hand.
- Run **lint, typecheck, and tests** before considering work complete. Do not report
  a task done while any of these fail.
- Record significant technical decisions as **ADRs** in `docs/adr/`. Dated external
  research goes in `docs/research/` and never overrides an accepted ADR.
- When in doubt about scope, prefer the smallest correct change and write down the
  open question rather than guessing at product behavior.

## Current phase

**Phase 0 — Architecture validation is complete** (2026-08-07). Its outputs are
`docs/adr/ADR-001` … `ADR-015`, `docs/17_PHASE_0_ARCHITECTURE_REVIEW.md`, and
`docs/18_FIRST_VERTICAL_SLICE.md`. Application code has **not** started.

Phase 1 is approved to begin only once the conditions in the review's *Readiness Verdict*
are met (product-owner questions Q1–Q4 answered; the eleven recommended changes reflected
in the docs). Until then, do not scaffold Next.js, FastAPI, Docker, the database, or
connectors.

Where a Phase 0 ADR corrects a numbered document, the ADR governs; affected documents
carry a `> **Phase 0 update**` callout pointing at it.
