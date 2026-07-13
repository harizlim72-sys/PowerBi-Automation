# Power BI Performance Reporting Automation — Design Draft

**Scope:** automate monthly and quarterly investment-performance reporting for an asset
management business running **segregated mandates** and **wholesale funds**.

**Status:** draft v0.1 for discussion. An interactive version of this draft (with a
working dashboard mockup) lives at [`docs/index.html`](index.html) — enable GitHub Pages
on this repo (Settings → Pages → deploy from `docs/`) to browse it.

---

## 1. Objective

Replace the manual monthly/quarterly reporting cycle (system exports → Excel → copy-paste
into packs) with a governed, automated Power BI pipeline:

- **One semantic model** feeds every output: internal dashboards, investment-committee
  packs, client mandate reports, and wholesale fund factsheets.
- **Business-day-aware automation** drives ingestion, validation, refresh, rendering, and
  distribution (flash at BD+3, packs at BD+5, quarterly review packs in week 2–3).
- **Publication is gated** on data-quality checks — a late report beats a wrong one.
- **Everything is versioned** in this Git repository as Power BI Projects (PBIP) and
  promoted Dev → Test → Prod through deployment pipelines.

## 2. The two report books

| | Mandates (segregated) | Wholesale funds |
|---|---|---|
| Audience | Institutional clients, consultants, IC | Distributors, sophisticated investors, IC |
| Cadence | Monthly flash + quarterly review pack | Monthly factsheet + quarterly commentary |
| Key measures | TWR vs mandate benchmark, excess return, tracking error, guideline compliance | NAV/unit, distribution yield, fund vs benchmark, peer quartile, fund size & flows |
| Confidentiality | Strict — row-level security per client | Fund-level, shareable within licence limits |

Both books share the same model and measures; `DimPortfolio[PortfolioType]` distinguishes
them, so one report template serves both with different slicers/RLS.

## 3. Architecture

```
Sources ──► Ingestion & staging ──► Semantic model ──► Reports ──► Distribution
```

### 3.1 Sources

| Source | Content | Typical delivery |
|---|---|---|
| Portfolio accounting / custodian | Positions, transactions, AUM | SFTP file drops (daily/monthly) |
| Performance system | Official TWR returns, composites (GIPS) | Extract or API, monthly |
| Benchmark vendors | Index levels/returns | Vendor files or API |
| Registry / transfer agency | Wholesale fund units, subs/redemptions, distributions | File drop, monthly |
| CRM & static data | Mandate terms, benchmark assignments, fees, contacts | SharePoint list / SQL |

### 3.2 Ingestion & staging

- **Dataflows Gen2 / Data Factory pipelines** pull each source on schedule or on file
  arrival into a **Fabric Lakehouse** (or Azure SQL at smaller scale): Bronze (raw as
  landed) → Silver (typed, conformed, keys resolved).
- **Data-quality gates** run on every load and block downstream steps on failure:
  - NAV reconciliation: model AUM vs fund-accounting NAV within tolerance (e.g. 5 bps)
  - Flow bridge: opening AUM + net flow + performance = closing AUM, per portfolio
  - Benchmark completeness: a benchmark return exists for every portfolio-month
  - Return outliers flagged for human review; row-count and schema-drift checks

### 3.3 Semantic model (star schema)

**Facts** (thin, numeric grains):

- `FactReturns` — portfolio × share class × month: `GrossReturn`, `NetReturn` (official
  TWR from the performance system — never re-derived), `BenchmarkReturn` resolved at load.
- `FactAUMFlows` — portfolio × month: opening/closing AUM, subscriptions, redemptions,
  net flow, distributions paid.
- `FactHoldings` — portfolio × security × month-end: market value, weight, quantity.

**Dimensions:** `DimDate` (with `IsBusinessDay`, `BDOfMonth`, month/quarter-end flags),
`DimPortfolio` (type, strategy, asset class, currency, inception, benchmark link),
`DimClient` (incl. `RLSUserPrincipal`), `DimBenchmark` (incl. blended composite weights),
`DimShareClass`, `DimSecurity`.

**Measure library** (full starter set in [`powerbi/measures.dax`](../powerbi/measures.dax)):
chain-linked cumulative return, excess return, rolling 1/3/5-year (annualised),
since-inception p.a., tracking error, information ratio, AUM and flow measures.
Principle: *official returns are computed upstream; DAX chain-links, annualises and
compares.*

### 3.4 Reports

| Report | Type | Notes |
|---|---|---|
| Executive dashboard | Interactive | Firm AUM, flows, performance heat-map, breach counter |
| Mandate report pages | Interactive | One template; RLS + slicers slice it per mandate; drill-through from summary |
| Fund factsheets & mandate packs | **Paginated** (Report Builder) | Pixel-perfect multi-page PDF, parameterised per fund/mandate |
| Exceptions page | Interactive | Guideline breaches, underperformance flags, DQ gate status |

### 3.5 Distribution

- **Workspace app** for internal self-service (IC, PMs, sales — scoped by audience).
- **Power Automate + subscriptions** render and email packs on BD triggers, after
  PM sign-off (an approval step in the flow).
- **Teams/SharePoint embedding** for the quarterly IC pack.
- **Data alerts** notify owners in real time on breach or DQ failures.

## 4. Automation calendar

### Monthly (business-day triggers from `DimDate`)

| Day | Step |
|---|---|
| BD+1 | Sources land; pipelines load Bronze → Silver |
| BD+2 | DQ gates run; failures alert the data team and **halt the cycle** |
| BD+3 | Model refresh; internal **flash dashboard** live; PM sign-off task issued |
| BD+4 | Month locked as immutable snapshot; paginated PDFs rendered |
| BD+5 | Subscriptions distribute packs; workspace app updated; archive to SharePoint |

### Quarterly additions (Mar / Jun / Sep / Dec)

- Quarter-end measures (rolling 3Y/5Y, attribution summary, peer quartiles) activate
  automatically on quarter-end dates — no separate model.
- **Week 2:** PM commentary captured via Power Apps/Forms write-back (a governed
  SharePoint list is fine to start) and flows into the paginated pack — no copy-paste.
- **Week 2–3:** compliance approval workflow; on approval, quarterly review packs and the
  IC deck render and distribute.

### Refresh strategy

- Model refresh is triggered by **pipeline success signals**, not a blind clock.
- Incremental refresh on facts (partition by month); full refresh on BD+3.
- Once signed off, monthly snapshots are frozen; restatements create a new version with
  an audit note — never overwritten.

## 5. Security & governance

- **RLS roles:** internal-full, portfolio manager (own strategies), sales (wholesale
  funds only), client (own mandates via `DimClient[RLSUserPrincipal]`).
- Sensitivity labels on all datasets/reports; export disabled on client-facing apps.
- **Change control:** PBIP in this repo, changes via pull request, deployment pipelines
  Dev → Test → Prod with per-stage data-source parameter rules.
- Measure definitions agreed with performance & compliance and documented next to the code.
- Workspace activity logs reviewed for external-share events; subscription recipient
  lists owned by client service and reviewed quarterly.

## 6. Licensing

Paginated reports + deployment pipelines require **Premium/Fabric capacity or PPU**.
Pragmatic path: PPU for the reporting team in Phase 1 → F-capacity when factsheet
automation and broad internal viewing go live.

## 7. Roadmap

| Phase | Deliverable | Est. |
|---|---|---|
| 0 — Foundation | Source contracts confirmed; workspaces + this repo (PBIP); measure definitions agreed | 2–3 wks |
| 1 — Monthly flash | Pipelines + staging + DQ gates; model v1; exec dashboard + exceptions page; BD+3 flash live | 4–6 wks |
| 2 — Client-ready packs | Paginated mandate packs & factsheets; RLS; sign-off + BD-triggered distribution; quarterly commentary write-back | 6–8 wks |
| 3 — Depth & scale | Holdings/attribution detail, peer feeds, GIPS composite views, self-service layer, usage telemetry | ongoing |

**Success criteria:** flash at BD+3 and packs at BD+5 every cycle; zero manual
copy-paste in any recurring pack; every published number traceable to a source load and
a versioned measure; no client-reported data errors post-automation.

## 8. Repository layout (proposed)

```
docs/          this draft + interactive mockup (GitHub Pages)
powerbi/       PBIP projects, measures.dax, theme.json
pipelines/     dataflow / Data Factory definitions (exported JSON)
paginated/     .rdl paginated report definitions
data/          sample/reference data for development (never production data)
```

## 9. Open questions

1. Which portfolio accounting / performance systems are in use (drives connector choice
   and whether returns arrive pre-calculated)?
2. Are mandate benchmarks single-index or blended composites (affects `DimBenchmark`)?
3. Current licensing (Pro / PPU / capacity) and tenant policies on external sharing?
4. Do clients receive PDFs only, or should selected clients get direct (RLS-scoped)
   report access?
5. Peer-group / quartile data source for wholesale funds (e.g. Lipper/Morningstar feed)?
