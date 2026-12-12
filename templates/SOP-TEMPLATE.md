# Multi-Agent GEO & Content SOP Template (v2.1)

> **Rule of Maintenance (No Patch Stacking):** Never append "Section 17 overrides Section 4" at the bottom of this file. Always edit the relevant section in place and bump the version number (`v2.1`, `v2.2`, etc.).

## 1. Mission & Active Brands
- **Objective:** Build verifiable search (Google/Bing) and AI citation visibility for active brands.
- **Active Brands:** `[Brand A]`, `[Brand B]`, `[Brand C]` (freeze all non-active brands; never mix brand assets or links).

## 2. Hard Red Lines & Human Approval Queue
- **Always stop and log to `human-actions.md`:** Spending money, cold outreach to prospects, first-time account sign-in / 2FA / SMS verification, deleting external assets, or claiming unverified legal/pricing facts.
- **Brand Isolation:** Never post from personal founder accounts; never mention Brand A on Brand B's public channels.

## 3. Content & Visual Production Pipeline (Two-Tier Speed + Craft)
1. **Weekly Intelligence Briefing:** LinkedIn Native Article + Owned Website Column (canonical authority).
2. **Daily LinkedIn PDF Carousel (Tier A):** 5–8 vector slides rendered via HTML/SVG -> headless browser, zero AI filler, actionable checklist on final slide.
3. **Short-Form & Flagship Video (Tier S / Tier A):**
   - **Tier S Flagship (1–2/week):** Blender 3D (`bpy`/EEVEE) reusable backdrop composited with razor-sharp 2D code-rendered UI (HTML5 Canvas / SVG / Remotion) via FFmpeg.
   - **Tier A Daily (30–60s):** Reusable 60fps 2D code templates answering one sharp buyer question with cited facts.
   - **Hard Visual Rule:** Never render monospace code, terminal logs, or metric cards with generative AI video; every on-screen number must trace to a saved audit run or live official page.

**Video export and review**

One responsive template places the interface over a reusable Blender scene or a code-rendered background. Reflow panels for each frame before encoding **H.264 (`yuv420p`) with AAC audio**. Keep text, logos and controls inside the margins below. Measure each percentage from its own edge.

| Master | Destinations | Minimum clear margins |
|---|---|---|
| 9:16 · 1080 × 1920 | YouTube Shorts, TikTok, Instagram Reels, Facebook Reels | Top 14%, bottom 22%, right 15% |
| 4:5 · 1080 × 1350 | X, LinkedIn Feed, Instagram Feed, Facebook Feed | 6% on every edge |
| 16:9 · 1920 × 1080 | Website hero or column (optional muted loop), YouTube landscape, LinkedIn article | Top, left and right 6%, bottom 12% |

The eight distribution surfaces are the website, LinkedIn, YouTube, X, Facebook, Instagram, TikTok and Instagram Reels. The table separates placement formats on each surface. Review three decoded frames per master against the same saved data before release. Exporting a file does not authorize a post.

- **Capacity Priority Rule:** Quality over volume. If capacity is tight: `Weekly Briefing / Core Pages > Daily Carousel > Short Video`.

## 4. Independent CQA Gate (Fact + 5-Point Visual Check)
- Every draft must be reviewed by CQA against the original scope and exact file SHA-256 hash.
- Every graphic card, PDF carousel, and video must pass the **5-point visual gate** in `templates/CQA-CHECKLIST.md` (text/layout legibility, 4:5 & 9:16 platform safe zones, anti-AI-slop hygiene with zero raw `**` markdown in social posts, verified on-screen numbers, and brand consistency with 3 keyframes attached for video).
- Minimum review rigor enforced; rubber-stamping is rejected.
- No publishing without a matching `CQA PASS` verdict.
- After publishing, CQA performs a **zero-auth public readback** before logging the URL to `live-verified.md`.

## 5. Channel & Technical Hygiene
- Maintain clean `sitemap.xml`, `robots.txt`, `llms.txt`, and `Organization` JSON-LD with verified `sameAs` links (LinkedIn, Crunchbase, Google Business Profile, Clutch, GitHub).
- Keep Google Search Console and Bing Webmaster Tools synced for every active domain.

## 6. Measurement Loop
- **Weekly:** Check actual indexed pages in Google Search Console and Bing Webmaster Tools.
- **Weekly / Bi-Weekly:** Retest 20 buyer-intent prompts per brand across 6 AI engines and log citation/mention deltas.
- **Weekly Visual Teardown:** Review 3 high-performing public industry posts/videos each week (read-only, no outreach) to sharpen hooks and reusable visual templates.
- **Rule Freeze:** Let each SOP version run for at least 14 days on live data before making structural changes.
