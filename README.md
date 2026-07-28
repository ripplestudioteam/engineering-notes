# engineering-notes

A small collection of technical notes about the engineering decisions behind
Ripple Studio's other demonstration repositories.

> **This is a demonstration build.** It was written to illustrate an
> engineering approach and to reflect honestly on tradeoffs made in a set of
> public, synthetic-data projects. It is **not client work** and does not
> represent any real client engagement. Contact: `ripple.studio.team@gmail.com`.

## What's here

Notes are written for a technical reader deciding whether the underlying
engineering is sound — not marketing copy, and not a changelog. Each one
traces its claims to specific files in the source repositories rather than
describing them in the abstract.

See [`notes/`](notes/) for the full list.

## The source repositories

These notes discuss decisions made in:

- [`bookings-api`](https://github.com/ripplestudioteam/bookings-api) — a
  small FastAPI booking service, notable for a precisely provable core
  invariant (no two bookings for the same room may overlap) and an honest
  accounting of what that proof does and doesn't cover.
- [`gcp-infrastructure`](https://github.com/ripplestudioteam/gcp-infrastructure) —
  the Terraform that runs `bookings-api` on Cloud Run and Cloud SQL, built
  around least-privilege identities, no public database access, and a clear
  line between what Terraform owns and what a human has to approve.
- [`rag-evaluation-pipeline`](https://github.com/ripplestudioteam/rag-evaluation-pipeline) —
  a retrieval-augmented generation pipeline whose point is not the chatbot
  but the evaluation harness around it: retrieval metrics, an LLM judge with
  a published rubric, and a documented, honest account of what those numbers
  can and can't tell you.

All three are demonstration builds on public or synthetic data. None of them
represent a real client engagement.
