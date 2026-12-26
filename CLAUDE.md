# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static portfolio/documentation site ("Bridge to Purpose") hosted on **GitHub Pages**. There is no build system, no package manager, and no test framework — all pages are vanilla HTML, CSS, and JavaScript.

## Deployment

Pushes to `main` automatically trigger the GitHub Actions workflow (`.github/workflows/digi-mar-ai-workflow.yml`), which uploads the entire `docs/` directory to GitHub Pages. No manual deploy step is needed.

## Git: linear history (strict)

This repository **must** keep a linear commit history on `main`. No exceptions.

- **Never** create merge commits (`git merge` without `--ff-only`, GitHub “Create a merge commit”, or merging `main` into a feature branch).
- Integrate work with **rebase** (`git rebase` / `git pull --rebase`) or **squash** onto `main` only.
- Keep feature branches up to date with `git fetch origin && git rebase origin/main` — not merge.
- If history becomes non-linear, rewrite it to linear (rebase/cherry-pick) and force-push only when the user explicitly requests a force push.
- GitHub is configured with merge commits disabled; only squash and rebase merges are allowed. Do not re-enable merge commits.

## Repository Structure

All deliverables live under `docs/`:

**Public**

- `docs/index.html` — Portfolio landing page (hub linking to all projects)
- `docs/digital-marketing-ai/index.html` — 3-month freelancer roadmap for AI-assisted digital marketing
- `docs/quran-kit-app/index.html` — Quran Kit app documentation (recitations, translations, prayer times, Qibla and Halal E-codes on both apps; AI checking is Android-only)
- `docs/quran-kit-app/terms_and_conditions.html` — Legal terms for Quran Kit
- `docs/quran-kit-app/android/index.html` — Android / Google Play marketing page
- `docs/quran-kit-app/ios/index.html` — iOS App Store marketing page (app is live); screenshots in `ios/assets/screens/` are cropped from the App Store listing, except `home-*`, `prayer-times-*`, `location-*`, `settings-*`, `calculation-*`, `notifications-*` and `qibla-*.png` (1.3, from iPhone captures scaled to the same 780×1701 with rounded corners and a drawn Dynamic Island); `ios/islamic-swiftui-redesign.html` redesign gallery (keeps the July snapshots in `ios/assets/redesign/`)
- `docs/quran-education-app/` — Client-side redirects to the matching `quran-kit-app/` pages
- `docs/local-lead-gen-agency/index.html` — 14-module self-study course: building a local lead gen agency in India (GBP, Meta Ads, automation, sales scripts)
- `docs/spacebar/index.html` — SpaceBar macOS menu bar disk cleaner product page (hi-res panel/layout/browser/settings screenshots)
- `docs/spacebar/design-principles.html` — Design principles drawn from the SpaceBar panel redesign; linked from the SpaceBar page
- `docs/margin/index.html` — Margin (formerly Keeper) product page, live on the App Store for iPhone/iPad (https://apps.apple.com/in/app/margin-reclaim-your-space/id6803565585); Mac to follow. Describes 1.3.0, on the App Store since 11 December 2026 (one clear list, Shrink, Skip chips); `assets/screen-v13-*.jpg` are the 1.3 screenshots from the App Store listing (light and dark Home, Similar sets, Compare, Shrink), made from the release kit's `final/6.3in` PNGs; `margin-preview.mp4` is a 1.3 slideshow of the dark blurred screens (icon intro, Welcome, scan, Home, Similar sets, Compare, Shrink) with `screen-v13-preview-poster.jpg` as its poster
- `docs/margin/proposal.html` — Full Margin product proposal: clutter categories, scoring model, CSS device mockups of ten screens, pipeline, risks, roadmap
- `docs/margin/design-principles.html` — Twelve design principles from designing Margin; cross-linked with the proposal
- `docs/margin/privacy-policy.html` — Margin's App Store privacy policy: on-device only, no network access, no data collection, reversible deletions
- `docs/linklab/index.html` — LinkLab product page (1.3): link organiser for iPhone/iPad with colored labels, pins, link details, QR codes and optional iCloud sync; screenshots cropped from the App Store listing
- `docs/linklab/privacy-policy.html` — LinkLab's App Store privacy policy: no server or data collection, optional iCloud sync to the user's private CloudKit database, camera only for QR scanning, add-only Photos access

Letter Safari (05 on the hub) is an external link to https://iqbalmuddassir.github.io/letter-safari/. The game lives in its own repo, `iqbalmuddassir/letter-safari`, so it has no folder under `docs/`.

Gulpy's Sky Swing (06 on the hub) is an external link to https://iqbalmuddassir.github.io/gulpy-sky-swing/. The game lives in its own repo, `iqbalmuddassir/gulpy-sky-swing`, so it has no folder under `docs/`.

**Internal** (deployed, but hub cards use `card-private` and only show when the hub is opened with `?mode=private`)

- `docs/minimal-family-house/index.html` — Trapezoid-plot family house concept plans
- `docs/amanah-india/index.html` — Islamic e-commerce marketplace project summary
- `docs/grab-sem-portfolio/index.html` — Engineering leadership portfolio, written for the public but hidden for now (private card, `noindex`). Keep it free of internal Grab data: no business metrics, internal codenames, repo names, promotion-case material, incident or security details, or named colleagues.

## Architecture & Conventions

**Private hub mode** — On `docs/index.html`, projects with class `card-private` are hidden by default. Adding `?mode=private` to the hub URL adds `private-mode` on `<body>` and reveals them. Internal pages link back with `../index.html?mode=private`.

**Theming** — Pages implement a dark/light mode toggle via CSS custom properties (`--bg`, `--ink` / `--text`, etc.). Preference is persisted in `localStorage` (hub key: `hub-theme`). The hub also respects `prefers-color-scheme` as a default.

**Typography** — Hub and most studio pages use **Space Grotesk** (Google Fonts). Quran Kit uses **Outfit** + **Cormorant Garamond**. Font loading is via `<link>` in `<head>`.

**Styling approach** — Styles are written inline in `<style>` blocks within each HTML file (no external `.css` files). CSS variables drive the colour palette; `clamp()` is used for fluid typography and spacing. Prefer matching the existing studio visual language (split background, square theme toggle, Space Grotesk) when editing studio pages.

**JavaScript** — Kept minimal and inline in `<script>` blocks. Used for the theme toggle, private-mode reveal, and minor DOM interactions.

**No shared components** — Each page is fully self-contained. If you need to update a shared element (e.g., navigation, footer, theme toggle), you must edit every file individually.
