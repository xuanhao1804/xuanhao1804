# GitHub Profile README Redesign — Open Spidey-Minimalist Profile

Date: 2026-12-04 (Pivot finalized 2026-12-05)
Status: Approved and implemented via GitHub Issue [#4](https://github.com/xuanhao1804/xuanhao1804/issues/4)
Target Repository: `xuanhao1804/xuanhao1804`

## 1. Pivot Note (2026-12-05)

After inspecting the initial `<table>` Bento HUD + career-history version (`146eb5e`), the user rejected boxed `<table>` grids and employer/career history inside the GitHub profile README (`harrylee.dev` already covers career history) and directed a return to a **simple, open, airy intro layout** like the original README — keeping it cleaner, noticeably sharper, and free of AI-template tropes.

This document records the finalized open design that superseded the `<table>` Bento layout on Issue [#4](https://github.com/xuanhao1804/xuanhao1804/issues/4).

## 2. Intent & Why

Keep the simple, open flow of the original profile while eliminating the exact signals that read as AI-generated:
1. **Eliminated redundant typing banner & cliché intro:** Removed `readme-typing-svg`, emoji-heavy title/location lines, and boilerplate copy (`"products that solve real-world problems"`).
2. **Replaced emoji-bullet `About Me` salad:** Consolidated into a crisp 1-line intro + 3 concise non-emoji bullets (`Focus`, `Writing`, `Portfolio`), keeping the profile scannable alongside `spiderman.gif` without dumping CV/employer history.
3. **Fixed broken `Currently Learning` code block:** Replaced the ````text` block that exposed literal `<!-- ... -->` comments with native GitHub `<kbd>` pills (`AWS` · `AI Engineering` · `System Design`).
4. **Fixed Light/Dark consistency & `spiderman.gif` artifact:**
   - Trimmed the stray bottom cyan artifact (`y=470..480`) and empty `10px` side margins from `spiderman.gif` (`460×436`, preserving all 77 swing frames) and added `<br clear="right" />` so the floating GIF never collides with sections below.
   - Wrapped `skillicons.dev` (`theme=light` / `theme=dark`) and `leetcard.jacoblin.cool` (`theme=light` / `theme=dark`, `animation=false`) in `<picture>` elements using `(prefers-color-scheme: dark)`.
5. **Replaced generic Spider-Man quote:** Added minimal Light/Dark Spider-HUD hairline divider SVGs (`assets/divider-light.svg`, `assets/divider-dark.svg`) and kept a natural sign-off (`Thanks for swinging by — find more at harrylee.dev`).

## 3. Architecture & Asset Inventory

- `README.md` — Open single-column GitHub Flavored Markdown + semantic HTML alignment (`<img align="right">`, `<br clear="right" />`, `<picture>`, `<kbd>`).
- `spiderman.gif` — Trimmed 77-frame transparent pixel Spider-Man animation (`460×436`, `width="255"`).
- `assets/divider-light.svg` & `assets/divider-dark.svg` — Minimalist Spider-HUD gradient hairline dividers (`viewBox="0 0 860 28"`, `gradientUnits="userSpaceOnUse"`).

## 4. Verification Summary

- Verified all 77 frames of `spiderman.gif` (`max_y=431`, stray artifact removed).
- Rendered Light and Dark desktop previews (`1024×1080`) in headless Chrome with live `skillicons.dev` and `leetcard.jacoblin.cool` assets, verifying bold typography, `<kbd>` pills, `<picture>` Light/Dark parity, divider gradients, and centered footer alignment.
- Validated XML integrity for `assets/divider-{light,dark}.svg`, relative paths, non-empty `alt` text, and `git diff --check`.
