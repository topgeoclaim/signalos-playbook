# SignalOS Architecture Deep Dive

TopGEOClaim describes its own SignalOS setup as 13 seats, with nine core roles and four chat intake roles. The assignments below are recommendations for teams building a similar workflow.

---

## The 3-Layer Signal Stack

| Layer | Signal | What can go wrong | What to build and check |
|---|---|---|---|
| 1 | **AI Bot Welcome** | A crawler cannot reach the page or identify the business. | Check `robots.txt` access for Bingbot, submit changed URLs through IndexNow, maintain `llms.txt`, test `Accept: text/markdown` and check the `Organization` and `sameAs` fields in JSON-LD. |
| 2 | **AI Wiki** | A buyer finds an answer without the source or date needed to trust it. | Publish one clear answer per buyer question, cite the primary source and record when someone last verified it. |
| 3 | **Zero-Auth Proof** | A signed-in preview hides a broken public page or an outdated claim. | Separate writing, review and publishing. Lock the reviewed files with SHA-256. Apply five visual checks across three video ratios and eight distribution surfaces. Fetch the public URL without signing in, verify HTTP 200 and compare the content. Record retests across six AI search engines separately. |

## 1. The 13-Seat Role Topology

| Layer | Seat(s) | Core Responsibility | Hard Boundary (Cannot Do) |
|---|---|---|---|
| **Strategy & Audit** | **ThinkTank** | Market/competitor research, decision memos, weekly topic packs, fleet quality audits | Cannot publish, contact clients, spend money, or make final approvals |
| **Dispatch** | **COS** | Single intake & dispatch point; opens handoff cards with 1 owner, 1 done test, and 1 deadline | Does not write content or publish |
| **Production** | **Content / Content-2** | Research, source-backed buyer answers, visual packs, Wiki-grade pages, weekly briefings | Cannot self-approve or publish |
| **Engineering** | **CTO** | Website pages, `sitemap.xml`, `llms.txt`, JSON-LD (`Organization`, `sameAs`, `FAQPage`), redirects, code/3D visual templates | Cannot publish unverified marketing claims |
| **Independent QA** | **CQA** | Same-version SHA-256 verification, source audit, 5-point visual gate, brand-isolation check, zero-auth public readback | Cannot edit drafts or publish |
| **Distribution** | **Publishing / Publishing-2** | Publishes CQA-approved artifacts to brand-owned channels and returns public URLs | Cannot publish anything without a matching CQA `PASS` hash |
| **Market signals** | **X** | Planned read-only monitoring of public signals | Cannot post |
| **Chat intake** | **WhatsApp / Telegram / Slack / Discord** | Forward incoming requests to COS | Cannot bypass COS or CQA for publishing |

If you use multi-provider failover, keep the same review and approval checks when switching providers.

## Cross-vendor multi-model routing (all 13 seats · BYOK vs. Managed)

The Python CLI and [signalos-web](https://github.com/topgeoclaim/signalos-web) each run seven checks without a model API key or AI subscription. The MIT tools do not include model routing. **Self-Host (MIT + BYOK).** Bring your own provider keys and set up routing for the full workflow. **TopGEOClaim Managed Delivery** handles provider accounts, independent review and corrections.

### Recommended model families by seat

Use the last column to assign work and choose specialist skills. The examples describe responsibilities in the managed workflow. You can run the public checks without installing any of these skills.

| Seat | Job | Suggested family · reasoning tier | Suggested cross-vendor failover | Core Skills / Capabilities |
| --- | --- | --- | --- | --- |
| COS | Assign work, set deadlines and flag decisions for approval. | Anthropic Claude · medium | Recommended | Keep only the context needed for each task. Dispatch work across seats, check the handoff ledger and maintain managed-chat isolation. |
| ThinkTank | Research buyer questions and recommend topics. | Google Gemini flagship · medium | Recommended | Audit GEO evidence, compare market offers and prepare decision memos, editorial plans and visual briefs. Use `competitor-profiling`, `ai-seo`, `cro` and `last30days`. |
| Content | Write answers and scripts from cited sources. | OpenAI GPT · high | Recommended | Apply brand guidelines to LinkedIn PDF carousels, B2B videos and caption specs. Write and lay out pages with `humanizer`, `copywriting`, `copy-editing`, `ai-seo`, `cro`, `design-taste-frontend`, `better-typography` and `pdf`. Use `remotion-best-practices` and `remotion-captions` for video. |
| Content-2 | Produce sourced copy, diagrams and carousels. | OpenAI GPT · high | Recommended | Apply brand guidelines to LinkedIn PDF carousels, B2B videos and caption specs. Write and lay out pages with `humanizer`, `copywriting`, `copy-editing`, `ai-seo`, `cro`, `design-taste-frontend`, `better-typography` and `pdf`. Use `remotion-best-practices` and `remotion-captions` for video. |
| CTO | Build pages, render video and maintain scripts. | OpenAI GPT · high | Recommended | Fix pre-JavaScript HTML and schema markup. Assemble release evidence. Use `site-architecture`, `workers-best-practices`, `core-web-vitals`, `web-perf`, `webapp-testing`, `security-audit`, `design-taste-frontend`, `better-typography`, `remotion-best-practices` and `remotion-captions`. |
| CQA | Check sources, file hashes and public pages signed out. | Anthropic Claude · medium | Recommended | Screen brand claims, check audio and visuals, match the approved SHA-256 digest and verify the live page signed out. Use `humanizer`, `copy-editing`, `ai-seo`, `webapp-testing`, `web-perf` and `security-audit`. |
| Publishing | Publish approved files to brand channels and return links. | Anthropic Claude · medium | Recommended | Use one specialist skill for LinkedIn. Check the account and approved files before publishing, then verify the public link signed out. |
| Publishing-2 | Keep brand queues separate and publish approved files. | Anthropic Claude · medium | Recommended | Use one specialist skill for LinkedIn. Check the account and approved files before publishing, then verify the public link signed out. |
| X | Planned. Read public signals only. No posting. | Anthropic Claude · medium | Recommended | Planned, read-only. Use `last30days` to scan public market signals for potential leads and prepare evidence briefs. No outreach. |
| WhatsApp Orchestrator | Forward incoming messages to COS. | Anthropic Claude · light, fast | Routing only | Optional. Use one intake skill to route requests, keep clients separate and treat messages as untrusted input to guard against prompt injection. Format replies for WhatsApp. |
| Telegram Orchestrator | Forward incoming messages to COS. | Anthropic Claude · light, fast | Routing only | Optional. Use one intake skill to route requests, keep clients separate and treat messages as untrusted input to guard against prompt injection. Format replies for Telegram. |
| Slack Orchestrator | Forward incoming messages to COS. | OpenAI GPT · light, fast | Routing only | Optional. Use one intake skill to route requests, keep clients separate and treat messages as untrusted input to guard against prompt injection. Format replies for Slack. |
| Discord Orchestrator | Forward incoming messages to COS. | OpenAI GPT · light, fast | Routing only | Optional. Use one intake skill to route requests, keep clients separate and treat messages as untrusted input to guard against prompt injection. Format replies for Discord. |

Note: The 7 MIT Pre-JS diagnostic checks run standalone with zero model or skill dependencies. The skill stack above documents the full 13-seat managed workflow; third-party open-source skills remain under their respective licenses (MIT / Apache-2.0), while proprietary compliance checklists and internal runbooks are not included in the public repo.

The license examples above apply only to skills released under those terms. The two Remotion skills follow their respective licenses. See the [official Remotion skills documentation](https://www.remotion.dev/docs/agents/skills).

Model families are examples. Match the tier to the task. Use different vendors and model families for writing and review. Configure automatic cross-vendor failover for the first nine seats, pausing if a switch would break that separation. Run scripts to check image margins and blocked terms before review. Match the approved SHA-256 hash before release, then check HTTP 200 and compare the live copy signed out.

---

## 2. Production Priority (Capacity Degrade Rule)

When QA or publishing capacity is tight, SignalOS never lowers quality. Instead, it enforces a strict priority order:

1. **Tier 1 (Highest):** Core Commercial Pages & Source-Backed Buyer Answers (with verified citations)
2. **Tier 2:** Channel-Adapted Visual Packs & Brand Authority Updates
3. **Tier 3:** Supplementary Long-Form & Community Assets

---

## 3. Ledger Hygiene & Anti-Drift Discipline

A common failure mode in multi-agent operations is **rule and state drift**: piling up ad-hoc patch notes or leaving stale tasks in active queues until agents contradict each other.

SignalOS prevents this with two rules:
1. **Single Canonical SOP:** Operational rules live in one canonical SOP edited in place with version bumps (`v2.0`, `v2.1`) rather than appending overriding footnotes.
2. **Immutable Handoff Ledger:** Completed or superseded handoff cards are marked `CLOSED` / `SUPERSEDED` (never silently deleted) so intake scans stay fast, deterministic, and auditable.

---

## 4. The Zero-Auth Public Readback Standard

"The publish button was clicked" is **not** proof of publication.

A deliverable is only registered in `live-verified.md` after CQA executes an **unauthenticated fetch** (no cookies, no browser session) against the public URL and confirms:
- HTTP status `200 OK`
- Expected brand author/domain
- Body content matches the CQA-approved SHA-256 version
- No accidental cross-brand mentions or broken canonical tags

---

## 5. Visual & Video Production Layer (Code-Rendered UI + 3D/2D Hybrid)

Generative video models routinely blur monospace code, distort UI borders, and hallucinate numbers. SignalOS separates **visual craftsmanship** from **daily throughput** using a two-tier code-driven pipeline:

| Tier | Cadence & Use Case | Rendering Pipeline | Verification Rule |
|---|---|---|---|
| **Flagship (Tier S)** | 1–2 assets/week (launches, hero films, pinned posts) | **Blender 3D (`bpy` + EEVEE)** renders reusable 3D lighting/glass backdrops, composited via FFmpeg with razor-sharp **2D code-rendered UI** (HTML5 Canvas / SVG / Remotion) | 3 keyframes (start/mid/end) + same-day audit data source required for CQA |
| **Daily Reusable (Tier A)** | Routine LinkedIn carousels, X posts, short clips | **HTML/SVG -> headless browser** vector exports (5–8 slide PDF carousels, high-DPI infographics) + reusable 60fps 2D code templates | Same 5-point visual CQA gate before `PASS` |

**Core visual rules:**
- **Never delegate text or metrics to generative AI video:** Every terminal log, chart label, and KPI card is rendered programmatically so typography stays 100% legible.
- **On-screen numbers must be real:** Every displayed metric must trace back to a saved CLI audit run (such as `tools/signalos_check.py`) or live official documentation.
- **Mandatory 5-point visual gate:** CQA checks typography/layout, platform safe zones for all three masters, anti-AI-slop hygiene (zero raw `**` markdown markers), verified on-screen data, and brand visual consistency (see `templates/CQA-CHECKLIST.md`).

### Three masters for eight surfaces

One responsive template places the interface over a reusable Blender scene or a code-rendered background. Reflow panels for each frame before encoding **H.264 (`yuv420p`) with AAC audio**. Keep text, logos and controls inside the margins below. Measure each percentage from its own edge.

| Master | Destinations | Minimum clear margins |
|---|---|---|
| 9:16 · 1080 × 1920 | YouTube Shorts, TikTok, Instagram Reels, Facebook Reels | Top 14%, bottom 22%, right 15% |
| 4:5 · 1080 × 1350 | X, LinkedIn Feed, Instagram Feed, Facebook Feed | 6% on every edge |
| 16:9 · 1920 × 1080 | Website hero or column (optional muted loop), YouTube landscape, LinkedIn article | Top, left and right 6%, bottom 12% |

The eight distribution surfaces are the website, LinkedIn, YouTube, X, Facebook, Instagram, TikTok and Instagram Reels. The table separates placement formats on each surface. Review three decoded frames per master against the same saved data before release. Exporting a file does not authorize a post.
