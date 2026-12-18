# SignalOS Playbook changelog

## 2026-12-18

- Updated the README banner and its text alternative.

## 2026-12-14

- Added [skills and capabilities by seat](ARCHITECTURE.md#recommended-model-families-by-seat) so teams can assign work and run the seven checks without installing the listed skills.
- Removed two unused diagrams from the organization profile. The current desktop and mobile diagrams stay in place.

## 2026-12-13

- Documented 13 seats in the [managed workflow](ARCHITECTURE.md#recommended-model-families-by-seat). Nine cover operations. The other four describe optional intake through WhatsApp, Telegram, Slack and Discord.
- Added a cross-vendor model family table with suggested reasoning levels for each seat. It recommends separate providers for writing and review.
- Released [SignalOS Web](https://github.com/topgeoclaim/signalos-web) with the same seven Pre-JS checks as the CLI and a downloadable JSON report.

## 2026-12-12

- Added the [Python checker](tools/signalos_check.py) for seven checks before JavaScript runs. It follows redirects and looks for sitemaps listed in `robots.txt`.
- Added a [five-point visual review](templates/CQA-CHECKLIST.md) and [industry checklists](packs/README.md) for teams reviewing content before publication.
