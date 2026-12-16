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

<!--AUTO-->
## All results
- Served **200+ users of two companies** from **one login** by building Pulse
- Kept **Sundrop** data **15 minutes fresh** by pulling **Oracle ERP** sales, inventory and orders into **PostgreSQL**
- Gave **Del Monte** the same boards by reading its **Azure SQL ERP read-only** into a **separate schema**
- Onboarded **Sales, Procurement and Manufacturing** with **only their vertical's reports** via scripted accounts
- Tracked adoption **team by team** by mapping each account to **team and rank from Active Directory**
- Measured real usage (**45 event types**, engaged time) by building **server-stamped telemetry** into Pulse
- Stopped **42 of 253 bad refreshes** reaching users by putting a **reconciliation gate** on every data load
- Caught **silent failures** (stale refresh, drift, unmapped SKUs) by building a **7-probe alerter** with de-dup
- Mapped **1,000+ SKUs** into one **7-level hierarchy** by rebuilding the item-code join and auto-mapping
- Matched the ERP report on **10,989 of 10,989 transactions** by rebuilding its SQL from Oracle tables
- Exposed a **~20-pt fill-rate overstatement** (gross 75-84% vs net 99%) by fixing the cancelled-qty denominator
- Sent manufacturing heads **weekly per-person usage** by automating an HTML mail from telemetry
- Built **pivot_table_pro**, an in-house **React chart plugin for Superset** (drill/collapse, derived metrics, distinct-count subtotals) used by **10 charts**
- Let every user **save a default filter view per report** (desktop and phone) by storing **Superset permalinks** per user
- Surfaced **₹3 Cr of vending (VIB) sales** hidden in HFS/MT by making a **67-area business map** the authority for region and channel
- Replaced a manual ERP export with a **daily 05:00 IST stock mail** carrying all **33 ERP columns**, rebuilt from Oracle tables
- Mapped **2,743 Del Monte codes** into a **5-level hierarchy** across sales and fill rate with **monthly value unchanged**
- Counted **distinct distributors billed** per territory x category (Aug-26: **1,338 real vs 1,513 summed**) by adding non-additive subtotals to the pivot plugin; extended it to a **GT potential-SKU growth tracker** (5 price-point packs x 5 regions x ~40 areas, LM vs L3M DBs billed and units per DB, e.g. R20 IPC in **395 of 1,377** ACT II DBs in Nov) where every number drills to its distributor list, all **reconciled with 0 mismatches**, plus **outlet productivity** from Bizom secondary orders (**3.79 lakh mapped outlets**; e.g. RTE R10 in **24%** of outlets, R20 IPC in 5%); added **secondary vs primary** per DB from **4.3M Bizom order lines** with sub-stockist orders rolled to parent DBs (**95-97%** of secondary matched), showing R20 IPC outlets ordering **143%** of Nov primary (DB stock draining) and RTE R10 only **27%** visible in Bizom; then automated it as a **weekly Monday Pulse mail** (5 packs x ~48 areas x ~1,380 DBs, MTD + LM + L3M, primary + secondary, rolling windows and data-till dates), rebuilt from source with **exact DB-level parity** to the hand-built file (1,377 / 1,279 DB universes, units and values matched for every DB) in a ~30 s build
- Auto-filled pack price for new SKUs by reading the **ERP grade as MRP**, flagging each fill for review
- Put **3 Bizom field reports (1.86M order lines, 1.06M calls)** on Pulse's Download page with a **daily 06:30 pull**
- Presented the analytics roadmap to leadership with a **Pulse leadership deck**
- Put the ERP's **OTIF (67 columns)** and **PCR batch-cost (35 columns)** reports on Pulse's Download page with a **nightly load**, after fixing an Oracle org-context bug that silently returned **0 rows**
- Retired a **laptop-bound Power BI + Oracle refresh** by moving every data pull to a **Linux server** (single source of truth from **31 Aug 2026**)
<!--/AUTO-->

## Engineering choices
- **Never ship an empty load.** Every loader refuses to replace data with an empty or shrunken pull and keeps the last good copy.
- **One SKU model everywhere.** Every report joins on the same 7-level hierarchy; a self-updating check scans every report table (1,230 SKUs) and auto-maps new codes for review.
- **Parity before publish.** Each new board is checked line by line against the team's own Excel before it goes live.
- **Rollback-first deploys.** Tagged images with a one-command rollback.
