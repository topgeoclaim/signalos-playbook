# SignalOS Architecture Deep Dive

TopGEOClaim operates SignalOS as a **9-seat active core workflow** plus **1 active chat intake bridge** (with 3 additional chat bridges kept on standby for multi-channel intake). The assignments below are recommendations for teams building a similar workflow.

---

## The 3-Layer Signal Stack

| Layer | Signal | What can go wrong | What to build and check |
|---|---|---|---|
| 1 | **AI Bot Welcome** | A crawler cannot reach the page or identify the business. | Check `robots.txt` access for Bingbot, submit changed URLs through IndexNow, maintain `llms.txt`, test `Accept: text/markdown` and check the `Organization` and `sameAs` fields in JSON-LD. |
| 2 | **AI Wiki** | A buyer finds an answer without the source or date needed to trust it. | Publish one clear answer per buyer question, cite the primary source and record when someone last verified it. |
| 3 | **Zero-Auth Proof** | A signed-in preview hides a broken public page or an outdated claim. | Separate writing, review and publishing. Run automated preflight checks before review and lock high-impact files with SHA-256. Apply visual checks across three video ratios and eight distribution surfaces. Fetch public URLs without signing in, verify HTTP 200 and compare the content. Record retests across six AI search engines separately. |

## 1. The 9-Seat Active Role Topology (+ Chat Intake Bridges)

| Layer | Seat(s) | Core Responsibility | Hard Boundary (Cannot Do) |
|---|---|---|---|
| **Strategy & Audit** | **ThinkTank** | Market/competitor research, decision memos, weekly topic packs, T+7 funnel audits, fleet QA | Cannot publish, contact clients, spend money, or make final approvals |
| **Dispatch** | **COS** | Single intake & dispatch point; opens structured task cards with 1 owner, risk lane (L1/L2/L3), 1 done test, and 1 deadline | Does not write content or publish |
| **Production** | **Content / Content-2** | Research, source-backed buyer answers, Wiki-grade pages, copy and structured visual briefs | Cannot self-approve or publish |
| **Visual & Video Ops** | **MediaOps** | Renders video masters, HTML/SVG carousels, safe-zone layouts, and runs visual/preflight checks before review | Cannot publish or modify production websites |
| **Engineering** | **CTO** | Website pages, `sitemap.xml`, `llms.txt`, JSON-LD (`Organization`, `sameAs`, `FAQPage`), cloud deploys, security review, public repo pushes | Cannot publish unverified marketing claims |
| **Independent QA** | **CQA** | Automated-preflight audit, source check, visual guardrails, SHA-256 lock on L2/L3 releases, brand isolation, zero-auth readback & daily L1 sampling | Cannot edit drafts or publish |
| **Distribution** | **Publishing** | Single distribution owner; publishes CQA-cleared artifacts via scheduled queue to brand-owned channels and verifies HTTP 200 | Cannot publish without CQA `PASS` (or matching SHA-256 on L2/L3 releases) |
| **Market signals** | **X** | Read-only monitoring of public signals and draft preparation | Cannot auto-post |
| **Chat intake** | **WhatsApp (active); Telegram / Slack / Discord (standby)** | Forward incoming requests to COS with channel isolation | Cannot bypass COS or CQA for publishing |

If you use multi-provider failover, keep the same review and approval checks when switching providers.

## Cross-vendor multi-model routing (BYOK vs. Managed)

The Python CLI, [signalos-web](https://github.com/topgeoclaim/signalos-web), and [geo-signal-check](https://github.com/topgeoclaim/geo-signal-check) run locally without a model API key or AI subscription. The MIT tools do not include model routing. **Self-Host (MIT + BYOK).** Bring your own provider keys and set up routing for the full workflow. **TopGEOClaim Managed Delivery** handles provider accounts, independent review and corrections.

### Recommended model families by seat

Use the last column to assign work and choose specialist skills. The examples describe responsibilities in the managed workflow. You can run the public checks without installing any of these skills.

| Seat | Job | Suggested family · reasoning tier | Suggested cross-vendor failover | Core Skills / Capabilities |
| --- | --- | --- | --- | --- |
| COS | Assign work, route L1/L2/L3 lanes, set deadlines and flag decisions for approval. | Anthropic Claude · medium | Recommended | Keep only the context needed for each task. Dispatch work across seats, maintain the structured handoff ledger and enforce managed-chat isolation. |
| ThinkTank | Research buyer questions, audit funnel metrics and recommend topics. | Google Gemini flagship · medium | Recommended | Audit GEO evidence, compare market offers and prepare decision memos, weekly editorial plans and fleet QA reports. Use `competitor-profiling`, `ai-seo`, `cro` and `last30days`. |
| Content | Write answers and scripts from cited sources. | OpenAI GPT · high | Recommended | Apply brand guidelines to LinkedIn PDF carousels, B2B scripts and caption specs. Write and lay out pages with `humanizer`, `copywriting`, `copy-editing`, `ai-seo`, `cro`, `design-taste-frontend`, `better-typography` and `pdf`. |
| Content-2 | Produce sourced copy, diagrams and carousels. | OpenAI GPT · high | Recommended | Apply brand guidelines to LinkedIn PDF carousels, B2B scripts and caption specs. Write and lay out pages with `humanizer`, `copywriting`, `copy-editing`, `ai-seo`, `cro`, `design-taste-frontend`, `better-typography` and `pdf`. |
| MediaOps | Render video masters, build visual packs and run preflight checks. | OpenAI GPT · high or Anthropic Claude · medium | Recommended | Own code-rendered visuals and video exports so engineering stays unblocked. Use `remotion-best-practices`, `remotion-captions`, `design-taste-frontend`, `better-typography` and `pdf`. |
| CTO | Build pages, harden code and manage cloud/repo releases. | OpenAI GPT · high | Recommended | Fix pre-JavaScript HTML and schema markup, run code security reviews and assemble release evidence. Use `site-architecture`, `workers-best-practices`, `core-web-vitals`, `web-perf`, `webapp-testing` and `security-audit`. |
| CQA | Check sources, visual guardrails, file hashes and public pages signed out. | Anthropic Claude · medium | Recommended | Screen brand claims, check audio and visuals, match approved SHA-256 digests on L2/L3 releases and verify live pages signed out. Use `humanizer`, `copy-editing`, `ai-seo`, `webapp-testing`, `web-perf` and `security-audit`. |
| Publishing | Publish approved files via single scheduled queue and verify HTTP 200. | Anthropic Claude · medium | Recommended | Single brand-isolated publishing desk. Check account isolation and CQA clearance before publishing, then verify HTTP 200 and log the public URL. |
| X | Read public signals and prepare drafts only. No auto-posting. | Anthropic Claude · medium | Recommended | Read-only. Use `last30days` to scan public market signals and prepare evidence briefs. No outreach. |
| WhatsApp Orchestrator (active) | Forward incoming messages to COS. | Anthropic Claude · light, fast | Routing only | Route requests, keep clients separate and treat messages as untrusted input to guard against prompt injection. Format replies for WhatsApp. |
| Telegram / Slack / Discord Orchestrators (standby) | Optional chat intake bridges kept dormant until a channel is activated. | Light, fast routing tier | Routing only | Activate per channel only when needed; enforce least-privilege tool scopes and untrusted-input isolation. |

Note: The MIT diagnostic checks run standalone with zero model or skill dependencies. The skill stack above documents the 9-seat active workflow (plus optional chat intake bridges); third-party open-source skills remain under their respective licenses (MIT / Apache-2.0), while proprietary compliance checklists and internal runbooks are not included in the public repo.

The license examples above apply only to skills released under those terms. The two Remotion skills follow their respective licenses. See the [official Remotion skills documentation](https://www.remotion.dev/docs/agents/skills).

Model families are examples. Match the tier to the task. Use different vendors and model families for writing and review. Configure automatic cross-vendor failover for the active core seats, pausing if a switch would break that separation. Run automated preflight scripts before review to catch blocked terms, missing UTM parameters, and code-safety defects early.

---

## 2. Risk-Tiered Release Lanes & Production Priority

SignalOS matches governance weight to real risk rather than forcing a routine educational post through the same ceremony as a production website cutover:

| Lane | Scope | Preflight & Review | Release Gate | Verification |
|---|---|---|---|---|
| **L1 (Routine Educational)** | Standard active-brand educational posts and Wiki cards (zero spend, zero pricing changes, zero outreach) | Automated preflight 0 errors + direct Producer-to-CQA 3-point fast-check (max 2 loops) | Scheduled publishing queue | Publisher HTTP 200 check + daily 20% CQA zero-auth sampling |
| **L2 (Flagship & Media)** | Videos, flagship narratives, GitHub documentation updates, new visual systems | Automated visual/code preflight + full CQA review + SHA-256 hash lock | Explicit single human approval | 100% CQA zero-auth public readback |
| **L3 (High-Risk / Irreversible)** | Production site switches, new public repos, spend/billing, external outreach, DNS/auth | Automated code-security preflight + parallel CTO + CQA review + rollback plan | Explicit single human approval | 100% CQA zero-auth public readback + rollback readiness |

When QA or publishing capacity is tight, SignalOS enforces a strict priority order:

1. **Tier 1 (Highest):** Core Commercial Pages & Source-Backed Buyer Answers (with verified citations)
2. **Tier 2:** Channel-Adapted Visual Packs & Brand Authority Updates
3. **Tier 3:** Supplementary Long-Form & Community Assets

---

## 3. Ledger Hygiene & Anti-Drift Discipline

A common failure mode in multi-agent operations is **rule and state drift**: piling up ad-hoc patch notes or leaving stale tasks in active queues until agents contradict each other.

SignalOS prevents this with three rules:
1. **Single Canonical SOP:** Operational rules live in one canonical SOP edited in place with version bumps (`v2.0`, `v2.1`) rather than appending overriding footnotes.
2. **Structured State & Publishing Queue:** Active tasks, scheduled posts, verified public URLs, and T+7 funnel metrics live in structured shared tables so agents do not parse multi-thousand-line text logs on every dispatch.
3. **Automated Preflight Before Human/CQA Review:** Local preflight scripts verify palette hygiene, blocked claims, UTM attribution tags, and offline code-safety rules before a deliverable reaches CQA.

---

## 4. The Zero-Auth Public Readback Standard

"The publish button was clicked" is **not** proof of publication.

For every L2/L3 release (and a daily 20% sample of L1 posts), CQA executes an **unauthenticated fetch** (no cookies, no browser session) against the public URL and confirms:
- HTTP status `200 OK`
- Expected brand author/domain
- Body content matches the CQA-approved version (and SHA-256 digest on L2/L3 releases)
- No accidental cross-brand mentions or broken canonical tags

---

## 5. Visual & Video Production Layer (Code-Rendered UI + 3D/2D Hybrid)

Generative video models routinely blur monospace code, distort UI borders, and hallucinate numbers. SignalOS assigns visual craftsmanship to a dedicated **MediaOps** seat using a two-tier code-driven pipeline:

| Tier | Cadence & Use Case | Rendering Pipeline | Verification Rule |
|---|---|---|---|
| **Flagship (Tier S)** | 1–2 assets/week (launches, hero films, pinned posts) | **Blender 3D (`bpy` + EEVEE)** renders reusable 3D lighting/glass backdrops, composited via FFmpeg with razor-sharp **2D code-rendered UI** (HTML5 Canvas / SVG / Remotion) | 3 keyframes (start/mid/end) + same-day audit data source required for CQA |
| **Daily Reusable (Tier A)** | Routine LinkedIn carousels, X drafts, short clips | **HTML/SVG -> headless browser** vector exports (5–8 slide PDF carousels, high-DPI infographics) + reusable 60fps 2D code templates | Visual guardrail check before `PASS` |

**Core visual rules:**
- **Never delegate text or metrics to generative AI video:** Every terminal log, chart label, and KPI card is rendered programmatically so typography stays 100% legible.
- **On-screen numbers must be real:** Every displayed metric must trace back to a saved CLI audit run (such as `tools/signalos_check.py`) or live official documentation.
- **Visual guardrail gate:** CQA verifies legible typography, platform safe zones for all three masters, anti-AI-slop hygiene (zero raw `**` markdown markers), verified on-screen data, and brand visual consistency (see `templates/CQA-CHECKLIST.md`).

### Three masters for eight surfaces

One responsive template places the interface over a reusable Blender scene or a code-rendered background. Reflow panels for each frame before encoding **H.264 (`yuv420p`) with AAC audio**. Keep text, logos and controls inside the margins below. Measure each percentage from its own edge.

| Master | Destinations | Minimum clear margins |
|---|---|---|
| 9:16 · 1080 × 1920 | YouTube Shorts, TikTok, Instagram Reels, Facebook Reels | Top 14%, bottom 22%, right 15% |
| 4:5 · 1080 × 1350 | X, LinkedIn Feed, Instagram Feed, Facebook Feed | 6% on every edge |
| 16:9 · 1920 × 1080 | Website hero or column (optional muted loop), YouTube landscape, LinkedIn article | Top, left and right 6%, bottom 12% |

The eight distribution surfaces are the website, LinkedIn, YouTube, X, Facebook, Instagram, TikTok and Instagram Reels. The table separates placement formats on each surface. Review three decoded frames per master against the same saved data before release. Exporting a file does not authorize a post.

*Trademarks belong to their respective owners. No affiliation or endorsement is implied.*
