<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/signalos-wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/signalos-wordmark-light.svg">
    <img alt="SignalOS — QA-Gated Multi-Agent GEO Engine by TopGEOClaim" src="assets/signalos-wordmark-light.svg" width="460">
  </picture>
</p>

# SignalOS Playbook

**SignalOS: Your Multi-Agent Operating Team for Visibility & Growth**  
SignalOS is the multi-agent operating team behind the TopGEOClaim app.

**Service as a Software · Sell Work, Not Software**
Trace a public answer back to the source your reviewer approved. Run the checks yourself or use TopGEOClaim Managed Delivery.

> **Stop publishing AI slop. Engineer machine-verified trust.**

**SignalOS is the open-source AI GEO Information Engineering OS.** It turns verified business facts into pages that crawlers can reach, buyers can check and reviewers can test without signing in.

The CLI checks public website signals. Engine retests are a separate step. A passing check cannot predict indexing, ranking or citation.

**SignalOS is the open standard ($0, MIT). [TopGEOClaim](https://topgeoclaim.com/) is the engineering team that builds and runs it for your brand every month.**

[Watch the SignalOS workflow demo (MP4, 18.4 seconds)](assets/signalos-v2-1080x1350.mp4)

This illustration replays one saved run from 12 Dec 2026 at 21:02 SGT. The counters animate between recorded check results. The 106 sitemap entries belong to that snapshot. The animation does not show live events.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Self-Host: Free](https://img.shields.io/badge/Self--Host-Free%20%28MIT%29-success.svg)](#self-host-free-vs-managed-by-topgeoclaim)
[![Architecture: TopGEOClaim 9-seat active setup](https://img.shields.io/badge/Architecture-TopGEOClaim%209--seat%20active%20setup-brightgreen.svg)](ARCHITECTURE.md)
[![Managed Service: TopGEOClaim](https://img.shields.io/badge/Managed%20by-TopGEOClaim-4051A9.svg)](https://topgeoclaim.com/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-blueviolet.svg)](CONTRIBUTING.md)

## Companion MIT Tools

| Repository | Role in the SignalOS Stack |
|---|---|
| [`signalos-web`](https://github.com/topgeoclaim/signalos-web) | Self-hosted web readiness checker for AI search and GEO (7 checks, JSON export). |
| [`geo-signal-check`](https://github.com/topgeoclaim/geo-signal-check) | Read-only checker for public GEO readability signals on any website. |
| [`outreach-draft-kit`](https://github.com/topgeoclaim/outreach-draft-kit) | Offline, drafts-only outreach email kit. Human confirms every draft; no automated sending. |

## The 3-Layer Signal Stack

| Layer | Signal | What can go wrong | What to build and check |
|---|---|---|---|
| 1 | **AI Bot Welcome** | A crawler cannot reach the page or identify the business. | Check `robots.txt` access for Bingbot, submit changed URLs through IndexNow, maintain `llms.txt`, test `Accept: text/markdown` and check the `Organization` and `sameAs` fields in JSON-LD. |
| 2 | **AI Wiki** | A buyer finds an answer without the source or date needed to trust it. | Publish one clear answer per buyer question, cite the primary source and record when someone last verified it. |
| 3 | **Zero-Auth Proof** | A signed-in preview hides a broken public page or an outdated claim. | Separate writing, review and publishing. Run automated preflight checks before review, and lock high-impact files with SHA-256. Apply visual checks across three video ratios and eight distribution surfaces. Fetch public URLs without signing in, verify HTTP 200 and compare the content. Record retests across six AI search engines separately. |

---

## Try It in 5 Seconds (Zero-Dependency CLI)

Audit any public website's AI search readiness and zero-auth readback signals with pure Python 3 (zero `pip install` required):

```bash
git clone https://github.com/topgeoclaim/signalos-playbook.git
cd signalos-playbook
python tools/signalos_check.py https://topgeoclaim.com
```

Add `--json` for CI / CQA automation pipelines. Real output on `topgeoclaim.com`:

```text
====================================================================
 SignalOS Zero-Auth Readback & AI Readiness Audit
====================================================================
 Target     : https://topgeoclaim.com
 Title      : Managed SEO & GEO · TopGEOClaim
 Score      : 100 / 100
 SHA-256    : 609f82dcfb3407fb (1080 words)
--------------------------------------------------------------------
 [PASS] Zero-Auth HTTP 200                 (+20/20)  HTTP 200 -> https://topgeoclaim.com
 [PASS] Canonical Tag                      (+10/10)  https://topgeoclaim.com/
 [PASS] AI Crawlers Allowed (robots.txt)   (+20/20)  All major AI bots allowed
 [PASS] llms.txt Present                   (+15/15)  Found (21801 chars)
 [PASS] sitemap.xml Present                (+15/15)  Found /sitemap.xml (106 <loc> entries)
 [PASS] JSON-LD Structured Data            (+10/10)  Organization, Service
 [PASS] Entity sameAs Links                (+10/10)  2 authority link(s)
--------------------------------------------------------------------
 Entity sameAs links:
   - https://github.com/topgeoclaim
   - https://www.linkedin.com/company/topgeoclaim/
====================================================================
 Status: Strong technical AI search readiness.
```

---

## Why SignalOS?

**A release can pass review and still show the wrong text.** Keep the approved file, check its hash before publishing and compare the public page with it while signed out.

![Typical scope of monitoring, unchecked posting and SignalOS. MIT tools check raw HTML and expose the weights. A team produces visuals, reviews changes and verifies the public result.](./assets/signalos-vs-alternatives.svg)

*Typical category scope; products vary. A cross means the step is not part of that category's default scope, not that a product fails.*

Monitoring tools typically flag gaps. Many auto-posters can publish without a second reader. A dash below has the same meaning as a cross.

| What gets checked or delivered? | Monitoring-only GEO tools | Unchecked AI auto-posters | SignalOS · MIT + workflow |
| --- | :---: | :---: | --- |
| Raw HTML before JavaScript | — | — | ✓ **MIT tools.** Web and the zero-dependency Python CLI run seven checks and export JSON. |
| 3-Layer Signal Stack | — | — | ✓ **MIT guide.** AI Bot Welcome checks access. AI Wiki adds a source and date. Zero-Auth Proof checks the live result. |
| Accurate labels on visuals | — | — | ✓ **Team.** Render 2D text in code, optionally over 3D scenes. Check every number against its source. |
| Independent review | — | — | ✓ **Team.** Separate writing, [QA](https://github.com/topgeoclaim/signalos-playbook/blob/main/templates/CQA-CHECKLIST.md) and publishing. Run automated preflight checks and lock high-impact files with SHA-256. |
| Signed-out verification | — | — | ✓ **Team.** Open the public URL without cookies and compare the visible copy with the approved version. |
| Sensitive decisions | — | — | ✓ **Both.** Four [MIT industry checklists](https://github.com/topgeoclaim/signalos-playbook/blob/main/packs/README.md) flag issues. People approve sensitive actions. |
| Transparent scoring | — | — | ✓ **MIT code.** Both projects publish their scoring rules under MIT. Inspect every point in the [Web weights](https://github.com/topgeoclaim/signalos-web#scores). |

One local Web audit of the TopGEOClaim homepage took **under 5 seconds** on 13 Dec 2026, excluding setup and browser time. Other pages can take longer.

![Run the audit, apply the three-layer method, render visuals, review the exact files and publish across channels. Check the result signed out and send any discrepancy back for another audit.](./assets/signalos-stack-flow.svg)

The [review checklist](templates/CQA-CHECKLIST.md) tells the reviewer what to compare. The [operating template](templates/SOP-TEMPLATE.md) marks decisions for human approval. Your team or a managed operator runs the workflow.

---

## System Architecture (TopGEOClaim’s 9-Seat Active Setup)

```mermaid
flowchart LR
    A["Human Brief / Schedule / Inbound Signals"] --> B["COS (Dispatcher)<br/>Opens handoff card, assigns L1/L2/L3 lane"]
    B --> C1["Content Desk (x2)<br/>Sourced buyer answers & Wiki packs"]
    B --> C2["MediaOps Desk<br/>Video rendering, visuals & preflight checks"]
    B --> C3["CTO Desk<br/>Site code, schema, cloud deploys & security"]
    C1 --> P["Automated Preflight Gate<br/>Palette, blocked terms, UTM & code safety"]
    C2 --> P
    C3 --> P
    P --> D["CQA (Independent Gate)<br/>L1 fast-check or L2/L3 full hash-locked review"]
    D -->|Direct revision diff| C1
    D -->|PASS / Human approval for L2-L3| E["Publishing Desk<br/>Single scheduled queue & brand isolation"]
    E --> F["Zero-Auth Verification<br/>HTTP 200 check + CQA readback ledger"]
    C3 --> F
    F --> G["ThinkTank (Strategy & Audit)<br/>Market research, T+7 funnel review & weekly briefs"]
    G --> B
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for the full 9-seat active topology (plus optional chat intake bridges), risk-tiered release lanes, visual production pipeline, and zero-auth readback design.

---

## Core Design Principles

| Pillar | What It Prevents | How SignalOS Enforces It |
|---|---|---|
| **Automated Preflight + Independent CQA Gate** | Hallucinations, unverified claims, avoidable rework loops | Automated local preflight catches formatting, blocked phrases, UTM gaps, and code-safety issues before review. A separate CQA reviewer then verifies sources and visual guardrails, locking high-impact releases with SHA-256 before issuing `PASS`. |
| **Risk-Tiered Release Lanes (L1 / L2 / L3)** | Governance bottlenecks slowing routine educational posts | Routine brand educational posts (L1: zero spend, zero pricing, zero outreach) move through automated preflight and CQA fast-check into a scheduled publishing queue. Flagship videos, production deploys, public repos, spend, and outreach (L2/L3) require full hash-lock, human approval, and 100% zero-auth readback. |
| **Code-Rendered Visuals & Dedicated MediaOps** | Garbled AI text, blurry UI overlays, engineering bottlenecks | Monospace terminal logs, charts, and vector carousels are rendered in code (HTML/SVG/Canvas/Remotion) by a dedicated MediaOps seat, separating video rendering from site engineering. |
| **Zero-Auth Public Readback** | "Published" lies, draft-only URLs, broken links | High-impact releases are verified by CQA without cookies or login sessions (HTTP 200 + body match) and logged to `live-verified.md`. Routine L1 posts verify HTTP 200 on publish and undergo daily 20% zero-auth sampling. |
| **Strict Brand Isolation** | Cross-brand contamination, personal account leaks | Each brand has isolated context files, prohibited terms, and dedicated brand channels. Personal accounts are hard-blocked. |
| **Anti-Patch SOP Discipline** | Contradictory rules piling up over time | Rules live in a single canonical SOP edited in place with version bumps (`v2.0`, `v2.1`) rather than appending overriding footnotes. |
| **Human-in-the-Loop Red Lines** | Unauthorized spend, cold outreach, account risk | Payments, cold external messages, first-time OAuth/2FA logins, production site switches, new public repos, and asset deletions stop automatically for explicit human approval. |

---

## Self-Host Free vs Managed by TopGEOClaim

SignalOS is open-core under the MIT License. You can deploy the entire methodology yourself for free, or hire our team for monthly managed SEO & GEO delivery.

| Capability | Self-Host Free (MIT · $0) | Managed by [TopGEOClaim](https://topgeoclaim.com/) |
|---|---|---|
| **Best For** | Developers, technical founders & in-house SEO/AI teams | B2B businesses that want source-backed monthly answers without running the workflow in-house |
| **Pricing & Scope** | Free (bring your own models & runtime) | From S$1,500 a month for two platforms. Minimum three months. Excludes GST. |
| **Architecture, SOP & CQA Rubric** | Included (`templates/`) | Operated by our team using the SignalOS workflow |
| **Zero-Auth Readback CLI** | Included (`tools/signalos_check.py`) | Public URL delivery verification included in monthly delivery records |
| **Monthly Deliverables** | DIY | 3 source-backed answers (350–600 words each), 3 visual packs (up to 4 slides each), and 1 batch revision |
| **Delivery Record & AI Wiki** | DIY | Monthly delivery report plus a private Client AI Wiki of approved answers and sources |
| **Additional Scope** | DIY | Extra platforms, website updates, crawl rechecks & separate AI answer tests quoted separately |
| **Your Role** | Full setup, prompting, QA & publishing | Verify business facts and approve monthly answers and visuals; we handle publishing |

> Want our team to handle monthly SEO & GEO delivery for your brand?  
> **[View Monthly Pricing](https://topgeoclaim.com/pricing/#monthly-pricing)** · **[Contact TopGEOClaim](https://topgeoclaim.com/contact/)** · or email `support@topgeoclaim.com`.

---

## What Is Included in This Open-Source Repo

```text
signalos-playbook/
├── README.md                        # Overview, CLI quickstart, self-host vs managed
├── ARCHITECTURE.md                  # Deep dive: 9-seat active topology, lanes & visual pipeline
├── CONTRIBUTING.md                  # How to contribute rubrics, scripts & vertical playbooks
├── LICENSE                          # MIT License
├── packs/                           # Vertical CQA guardrail addenda
│   ├── README.md                    # Pack index & applicability notes
│   ├── legal.md
│   ├── clinics.md
│   ├── accounting-tax.md
│   └── recruitment-hr.md
├── tools/
│   └── signalos_check.py            # Zero-dependency public readback & AI readiness CLI
├── assets/
│   ├── signalos-mark.svg            # Square geometric signal mark
│   ├── signalos-wordmark-light.svg  # Light-mode README wordmark
│   └── signalos-wordmark-dark.svg   # Dark-mode README wordmark
└── templates/
    ├── SOP-TEMPLATE.md              # Fork-ready Multi-Agent GEO SOP (v2.0 structure)
    └── CQA-CHECKLIST.md             # Independent acceptance, visual gate & readback rubric
```

---

## Quick Start (Self-Host SignalOS for Your Team)

1. **Run the baseline check** on your domain: `python tools/signalos_check.py https://yourdomain.com`.
2. **Fork this repo** and copy `templates/SOP-TEMPLATE.md` into your workspace.
3. **Define your Active Brands** and hard red lines (prohibited claims, pricing rules, personal account blocks).
4. **Wire at least 4 distinct roles** in your agent runtime (OpenBot, LangGraph, CrewAI, or custom):
   - **Dispatcher (COS)** — owns task cards, risk lanes (L1/L2/L3), and completion criteria.
   - **Producer (Content / MediaOps / CTO)** — drafts assets, renders visuals, or builds technical PRs; runs automated preflight; cannot publish.
   - **Independent QA (CQA)** — verifies facts, visual guardrails, hashes on L2/L3 releases, and runs `signalos_check.py` for zero-auth readback.
   - **Publisher** — publishes only CQA-cleared artifacts through a single brand-isolated queue.
5. **Run a 14-day baseline** across major AI search engines before changing your SOP.

---

## Roadmap & Where You Can Contribute

We are actively looking for contributors in the GEO, SEO, and Multi-Agent Systems community:

- [x] **Automated Zero-Auth Readback CLI** (`tools/signalos_check.py` — v1 live! PRs welcome for multi-URL batch mode & CSV/HTML export)
- [x] **Code-Rendered Visual & Visual CQA Standard** (HTML/SVG vector carousels, Blender 3D + 2D UI hybrid pipeline in `ARCHITECTURE.md` & `templates/CQA-CHECKLIST.md`)
- [x] **Companion MIT Utilities** ([`signalos-web`](https://github.com/topgeoclaim/signalos-web), [`geo-signal-check`](https://github.com/topgeoclaim/geo-signal-check), [`outreach-draft-kit`](https://github.com/topgeoclaim/outreach-draft-kit))
- [ ] **20-Question AI Visibility Retest Harness** (structured JSON/CSV rubric for weekly multi-LLM citation tracking)
- [x] **Vertical Compliance Packs** ([CQA guardrails](packs/README.md) for Legal, Medical/Clinics, Accounting/Tax, and Recruitment/HR)
- [ ] **Framework Adapters** (reference configs for OpenBot, CrewAI, LangGraph, and AutoGen)

Check [CONTRIBUTING.md](CONTRIBUTING.md) or open an issue to jump in!

---

## License & Attribution

Released under the [MIT License](LICENSE).  
Architecture developed and battle-tested in production by **[TopGEOClaim](https://topgeoclaim.com/)** (Singapore) for QA-gated GEO & Managed Content Operations.

*Trademarks belong to their respective owners. No affiliation or endorsement is implied.*
