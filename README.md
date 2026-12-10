# Pulse – one analytics platform for two companies

> Case study. Pulse is in production at Sundrop Brands; the code and data belong to the company, so this repo covers the problem, the design and the results.

**Role:** designed, built and run end to end (data pipelines, backend, front end, deployment, support) · **Stack:** Next.js, PostgreSQL, Apache Superset, Docker, Redis, nginx, Python, Oracle ERP, Azure SQL

## The problem
Sales, supply chain, procurement and manufacturing ran on hand-exported Excel files from two ERPs, with no shared numbers. Reports arrived late, often disagreed, and nobody could tell which one was right.

## What I built
```mermaid
flowchart LR
  subgraph Sources
    O[(Oracle ERP<br/>Sundrop)]
    A[(Azure SQL ERP<br/>Del Monte)]
    F[Field-force app API<br/>Blinkit Ads API<br/>OneDrive drops]
  end
  O -->|every 15 min| L[Python loaders<br/>+ load guards]
  A -->|read-only| L
  F --> L
  L --> G{Reconciliation gate}
  G -->|pass| P[(PostgreSQL<br/>7-level SKU model)]
  G -->|fail: keep last good data| X[Alerter<br/>7 probes, de-dup]
  P --> S[Apache Superset<br/>dashboards + custom React plugin]
  S --> W[Pulse web app · Next.js<br/>one login, role-based access]
  W --> U[200+ users<br/>Sales · Supply chain · Procurement · Manufacturing]
  W --> T[(Telemetry<br/>45 event types)]
  W --> AI[Ask Pulse<br/>LLM agent]
```

## Results
- Served **200+ users of two companies** from **one login**, each vertical seeing **only its own reports**
- Kept Sundrop data **15 minutes fresh** by pulling Oracle ERP sales, inventory and orders into PostgreSQL
- Gave Del Monte the same boards by reading its **Azure SQL ERP read-only** into a separate schema
- Stopped **42 of 253 bad refreshes** reaching users with a reconciliation gate on every load
- Caught silent failures (stale refresh, drift, unmapped SKUs) with a **7-probe alerter**
- Mapped **1,000+ SKUs** into one **7-level hierarchy**, and **2,743 Del Monte codes** into a 5-level one with monthly value unchanged
- Matched the ERP's own inventory report on **10,989 of 10,989 transactions**
- Exposed a **~20-point fill-rate overstatement** (gross 75–84% vs net 99%) by fixing the cancelled-quantity denominator
- Built **pivot_table_pro**, an in-house **React chart plugin for Superset** (drill/collapse, derived metrics, distinct-count subtotals) used by **10 charts**
- Measured real adoption with **server-stamped telemetry (45 event types)**, mapped to team and rank from Active Directory

## Engineering choices
- **Never ship an empty load.** Every loader refuses to replace data with an empty or shrunken pull and keeps the last good copy.
- **One SKU model everywhere.** Every report joins on the same 7-level hierarchy; a self-updating check scans every report table (1,230 SKUs) and auto-maps new codes for review.
- **Parity before publish.** Each new board is checked line by line against the team's own Excel before it goes live.
- **Rollback-first deploys.** Tagged images with a one-command rollback.
