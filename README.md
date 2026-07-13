# PowerBI-Automation

Design draft for automating **monthly and quarterly performance reporting** with
Power BI across an asset management business running **segregated mandates** and
**wholesale funds**.

## 👉 Start here

- **[Interactive design draft](docs/index.html)** — a browsable version of the design
  with a working dashboard mockup (filters, charts, tooltips, sample data).
  To view it online, enable **GitHub Pages**: repo *Settings → Pages → Deploy from a
  branch → select this branch, folder `/docs`*. The page will be served at
  `https://<user>.github.io/PowerBi-Automation/`.
- **[docs/DESIGN.md](docs/DESIGN.md)** — the full written design draft: architecture,
  data model, automation calendar, governance, roadmap, and open questions.

## What's in this repo

| Path | Contents |
|---|---|
| `docs/index.html` | Interactive design draft + dashboard mockup (GitHub Pages-ready, self-contained, sample data only) |
| `docs/DESIGN.md` | Written design document |
| `powerbi/measures.dax` | Starter DAX measure library (chain-linked TWR, excess return, rolling windows, tracking error, AUM/flows) |
| `powerbi/theme.json` | Power BI report theme matching the mockup's palette |
| `data/sample_returns.csv` | Illustrative sample data shaped like the proposed `FactReturns`/`FactAUMFlows` grain |

## The design in one paragraph

Source systems (portfolio accounting, performance system, benchmark feeds, registry,
CRM) land into staged ingestion (Dataflows Gen2 / Fabric Lakehouse) behind
**data-quality gates**; one **star-schema semantic model** with a shared DAX measure
library feeds interactive dashboards, RLS-sliced mandate pages, and **paginated PDF
factsheets**; **business-day-aware automation** (Power Automate) runs the monthly cycle
— ingest BD+1, validate BD+2, flash BD+3, snapshot & render BD+4, distribute BD+5 —
with a commentary write-back and approval workflow added each quarter. Everything is
versioned here as PBIP and promoted Dev → Test → Prod.

> All figures in the mockup and sample data are illustrative, not actual performance.
