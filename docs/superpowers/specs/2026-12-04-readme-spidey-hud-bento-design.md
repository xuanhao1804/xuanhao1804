# GitHub Profile README Redesign — Spidey-Tech HUD + Bento Grid

Date: 2026-12-04
Status: Approved and implemented by GitHub Issue [#4](https://github.com/xuanhao1804/xuanhao1804/issues/4)
Target Repository: `xuanhao1804/xuanhao1804`

## 1. Intent & Why

Redesign the root profile [README.md](../../../README.md) so it creates immediate engineering credibility with **recruiters and tech leads** (primary audience) while still speaking authentically to **fellow developers and portfolio visitors** from `harrylee.dev` (secondary audience), and expressing Harry's **Spider-Man** affinity as intentional visual craft rather than generic decoration.

The current README reads as AI-generated template output for five concrete reasons observed in the repository and rendered screenshots:
1. **Redundant intro & generic phrasing:** `readme-typing-svg` repeats the `# 👋 Hi, I'm Harry` heading immediately below it and uses boilerplate phrasing (`"products that solve real-world problems"`).
2. **Emoji-bullet list & missing proof:** `About Me` uses 5 emoji-prefixed bullets (`🚀`, `💼`, `🤖`, `🌱`, `❤️`) that repeat the header instead of surfacing Harry's actual shipped work from `harrylee.dev` (`BigtreeLand`, `Simicart` at BSS Group, `Therafyx` Voiceflow AI integration, `AkaAT` at FPT Software, and technical essays).
3. **Broken `Currently Learning` block:** Wrapping items in a ````text` fenced code block causes HTML comments (`<!-- 🏗 System Design -->`, `<!-- 📦 Software Architecture -->`) to render literally as raw markup.
4. **Disconnected visual theme:** `github-readme-leetcode-card.romitsagu.com` is pinned to `?theme=dark` even when GitHub is viewed in Light Mode, and `spiderman.gif` (`480×480`, 77 frames swinging across `x=10..470, y=0..431` with a stray bottom line at `y=470..480`) floats disconnectedly at the right edge.
5. **Cliché sign-off:** Centered Spider-Man quote (`"With great code comes great responsibility."`) feels generic rather than memorable.

## 2. Goals, Non-Goals, and Anti-Goals

### Goals
- **5-second recruiter scan:** Clearly communicate role (`Software Engineer`), location (`Hanoi, Vietnam`), core stack (`TypeScript`, `React`, `React Native`, `Node.js`, `Shopify`), and concrete shipped experience.
- **Cohesive Spidey-Tech HUD identity:** Pair GitHub-native Light/Dark readability with subtle Spider-Man HUD geometry (thin corner brackets, minimal red/blue telemetry accents, subtle web-grid accents) and the full-arc swinging `spiderman.gif`.
- **Zero double borders:** Use GitHub's native HTML `<table>` borders as the Bento grid container while keeping embedded custom SVGs transparent and free of outer card frames.
- **Light & Dark mode parity:** Use `<picture>` with `(prefers-color-scheme: dark)` media queries across custom SVGs and the LeetCode stats card.
- **Zero third-party hero/stack icon dependency:** Host custom HUD, Focus, Stack, and Divider SVGs directly in `assets/` inside the repository.

### Non-Goals
- Adding build tooling, GitHub Actions workflows, Node/Python dependencies, or automated profile scrapers (per [PROJECT.md](../../context/PROJECT.md), the repository remains static content with no configured toolchain).
- Adding vanity metric walls (visitor counters, GitHub trophy rows, or animated contribution snakes).
- Adding separate LinkedIn/email/X links (confirmed: `harrylee.dev` serves as the primary contact and recruiter funnel).
- Inventing unverified stats, metrics, or claims.

### Anti-Goals
- **Box-inside-a-box double borders:** Drawing rounded outer card borders inside SVGs placed within GitHub `<table>` cells.
- **Comic-fanpage noise:** Loud neon gradients, full-bleed comic panels, or heavy red backgrounds that hurt recruiter readability.
- **Unclickable image links:** Putting navigation URLs solely inside `<img>`-embedded SVGs where GitHub disables hyperlinks.
- **Emoji bullet lists or generic AI slogans.**

## 3. Constraints

- **GitHub Flavored Markdown Sanitizer:**
  - Strips `<script>`, `<iframe>`, external `<link>` stylesheets, and inline `<svg>` inside `README.md`.
  - Strips `border="0"` and inline CSS on `<table>`, forcing a visible `1px` rectangular border and native cell padding around every `<td>`.
  - Renders repo-local `.svg` files safely through `<img src="...">` and `<picture><source ...><img ...></picture>`, including internal `<style>` and CSS `@keyframes` / SMIL animations.
  - External `@import` fonts inside `<img>`-loaded SVGs do not fetch over network on GitHub; SVGs MUST use safe system/monospace font stacks (`ui-monospace, 'Cascading Code', 'JetBrains Mono', Menlo, Consolas, monospace` and `-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif`).
  - Links inside `<img>`-embedded SVGs are non-interactive; all clickable destinations (`harrylee.dev`, `harrylee.dev/blog`, `leetcode.com/u/xuanhao1804/`) MUST be real Markdown/HTML links outside the SVGs.
- **Theme Switching Behavior:**
  - GitHub deprecated `#gh-light-mode-only` / `#gh-dark-mode-only` URL fragments in favor of `<picture><source media="(prefers-color-scheme: dark)" srcset="...">`. Note: `<picture>` follows OS color-scheme preference.
- **GIF Inside SVG Restriction:**
  - `<img>`-embedded SVGs cannot reliably load external `./spiderman.gif`, and base64-inlining a ~744 KB GIF into Light and Dark SVGs duplicates ~2 MB of payload. Therefore `spiderman.gif` remains an `<img>` placed inside its own Bento `<td>` cell.
- **GitHub Profile Width:**
  - GitHub profile README container renders around `~896px` wide on desktop. Table cell widths and embedded SVG/card widths must fit comfortably within `~840–880px` without horizontal overflow.
- **Repository Continuity Rules:**
  - Follow [AGENTS.md](../../../AGENTS.md): open one GitHub Issue once design is approved, update `docs/context/` files, commit referencing the Issue, push, comment, and close.

## 4. Approaches Considered

1. **Approach 1 — Spidey-Tech HUD + Bento Grid (Selected):**
   Custom transparent Light/Dark HUD SVGs (`assets/`) inside GitHub's native `<table>` Bento grid + artifact-trimmed `spiderman.gif` + `harrylee.dev` CV-backed experience & grouped stack + theme-matched LeetCode stats.
   - *Trade-off:* Strongest balance of senior engineering credibility and memorable Spider-Man identity without double-border clutter or third-party banner dependencies; text inside SVGs requires editing `.svg` files when updated, while experience and navigation remain plain HTML/Markdown.
2. **Approach 2 — Native GitHub Editorial + Spidey Accent (Rejected):**
   Mostly plain Markdown with minimal SVG accents.
   - *Trade-off:* Maximum maintainability, but visually too understated to give the immediate standout impression requested.
3. **Approach 3 — The Daily Commit / Daily Bugle Zine (Rejected):**
   Newspaper masthead and multi-column print layout.
   - *Trade-off:* Highly distinctive, but risks feeling overly novelty-heavy for conservative hiring managers and visually dense on narrow viewports or Dark Mode.

## 5. Architecture & Layout Specification

### 5.1 Repository File Changes
- `README.md` — Restructured 3-row Bento layout using `<picture>`, GitHub-native `<table>` grids, and concise HTML/Markdown.
- `spiderman.gif` — All 77 frames preserved with only the stray bottom cyan line (`y=470..480`) and empty `10px` side margins trimmed cleanly (`460×436`, transparent background and frame timings intact), keeping the full swing arc readable.
- `assets/hero-light.svg` & `assets/hero-dark.svg` — Transparent-background Hero HUD panel (`viewBox="0 0 600 205"`).
- `assets/focus-light.svg` & `assets/focus-dark.svg` — Transparent-background Terminal/HUD card for current learning & focus (`viewBox="0 0 400 245"`).
- `assets/stack-light.svg` & `assets/stack-dark.svg` — Transparent-background Core Tech Stack Bento card (`viewBox="0 0 420 264"`), replacing `skillicons.dev` so `React Native` and `Shopify` appear cleanly alongside core web/backend tools with uniform HUD styling.
- `assets/footer-light.svg` & `assets/footer-dark.svg` — Minimalist Spider-HUD hairline web divider (`viewBox="0 0 860 28"`, using `gradientUnits="userSpaceOnUse"` on horizontal gradients so zero-height SVG lines render properly).

### 5.2 Visual Design System (GitHub Primer + Transparent HUD Overlays)
- **Container Integration (Builder Call — Resolved):** Because GitHub renders `<table>` cells with its own `1px` border (`#d0d7de` light / `#30363d` dark) and subtle table padding, every SVG placed inside a `<td>` uses `background: transparent` (`fill="none"` outer canvas) and internal HUD accents (corner brackets, divider lines, pill tags) instead of an outer rounded card border.
- **Light Mode Palette (inside SVGs):** Primary text `#1f2328`, secondary text `#59636e`, muted label `#6e7781`, subtle chip/pill fill `#f6f8fa`, chip stroke `#d0d7de`, primary Spidey Red `#cf222e`, secondary Spidey Blue `#0969da`, subtle web-line stroke `#0969da` / `#6e7781` at `0.08–0.14` opacity.
- **Dark Mode Palette (inside SVGs):** Primary text `#e6edf3`, secondary text `#9198a1`, muted label `#7d8590`, subtle chip/pill fill `#161b22`, chip stroke `#30363d`, primary Spidey Red `#f85149`, secondary Spidey Blue `#58a6ff`, subtle web-line stroke `#58a6ff` / `#8b949e` at `0.10–0.16` opacity.
- **Motion Restraint:** Subtle CSS `@keyframes` pulse on a single HUD live indicator dot (`2.6s` ease-in-out) inside `hero-*.svg` and `focus-*.svg`. No distracting marquee or flashing effects.

### 5.3 Section-by-Section Structure & Builder Calls

1. **Row 1 — Hero HUD + Swinging Spider-Man (`<table>` 2 columns, `width="100%"`):**
   - **Left Cell (`width="70%"`, `valign="middle"`):** `<picture>` rendering `assets/hero-light.svg` / `assets/hero-dark.svg`:
     - Top HUD telemetry row: `SYS://XUANHAO1804 · HANOI, VN` + pulsing red indicator dot (`WEB-NET ONLINE`).
     - Identity & Role *(Builder Call — confirmed role)*: **`Harry (Nguyễn Xuân Hào)`** / **`Software Engineer`**.
     - Crisp 2-line positioning summary *(derived from `harrylee.dev` CV)*:
       `Building production web, mobile & commerce apps with React, React Native, Node.js & TypeScript.`
       `Exploring practical AI workflows, cloud architecture & clean engineering systems.`
     - Subtle HUD focus tags: `WEB` · `MOBILE` · `COMMERCE` · `AI WORKFLOWS`
   - **Right Cell (`width="30%"`, `align="center"`, `valign="middle"`):**
     Artifact-trimmed `./spiderman.gif` rendered at `width="100%"` (`alt="Swinging Spider-Man animation"`), giving the full 77-frame swing arc generous breathing room inside GitHub's native cell frame on desktop while scaling cleanly on narrow viewports.
   - **Action Strip directly beneath Row 1 (`<p>` HTML links outside SVG so every link is clickable):**
     `Portfolio:` [**harrylee.dev**](https://www.harrylee.dev) · `Writing:` [**harrylee.dev/blog**](https://www.harrylee.dev/blog) · `DSA:` [**LeetCode (`xuanhao1804`)**](https://leetcode.com/u/xuanhao1804/)
     *(Confirmed: `harrylee.dev` serves as the sole recruiter & dev entry point without adding unverified LinkedIn/email links.)*

2. **Row 2 — Experience & Current Focus (`<table>` 2 columns, `width="100%"`):**
   - **Left Cell (`width="54%"`, `valign="top"`) — `Selected Work` (Clean HTML inside `<td>`, zero emoji bullets):**
     *(Builder Call — reverse-chronological CV highlights verified from `harrylee.dev`)*:
     - **BigtreeLand (Tree Bii)** *(2026)* — Full-Stack Developer: CMS data-entry platform & mobile exam-prep app (`React`, `React Native`, `Node.js`).
     - **BSS Group · Simicart** *(2025 – 2026)* — Full-Stack Developer: Shopify mobile app builder across React/Node.js CMS & `React Native` apps (`Shopify`, `Liquid`, `REST APIs`).
     - **Therafyx** *(2025 · Freelance)* — Voiceflow AI chatbot integration with custom data storage & guided support flows.
     - **FPT Software · AkaAT** *(2024 · Intern)* — Test-management platform across frontend, backend, UX & reliability (`React`, `Node.js`).
     - **Writing** — Essays on software engineering & working alongside AI at [harrylee.dev/blog](https://www.harrylee.dev/blog).
   - **Right Cell (`width="46%"`, `valign="top"`) — `Currently Exploring` (`<picture>` `assets/focus-light.svg` / `assets/focus-dark.svg`):**
     *(Builder Call — resolves broken code block & hidden comments)*:
     Displays a clean HUD telemetry log (`focus.log`) covering 3 grounded tracks (combining `README.md` active + previously commented architecture lines cleanly):
     - `01 · AWS` — Cloud infrastructure, deployment & scalable services
     - `02 · AI Engineering` — LLM workflows, tool-calling & agentic integrations
     - `03 · System Design` — Data modeling, reliability & architecture tradeoffs

3. **Row 3 — Core Tech Stack & LeetCode (`<table>` 2 columns, `width="100%"`):**
   - **Left Cell (`width="48%"`, `valign="middle"`) — `Core Stack` (`<picture>` `assets/stack-light.svg` / `assets/stack-dark.svg`):**
     *(Builder Call — replaces `skillicons.dev` 16-icon wall with custom transparent Light/Dark HUD SVG pills grounded in `harrylee.dev` CV + `README.md`)*:
     - **Web & Mobile:** `TypeScript`, `JavaScript`, `React`, `React Native`, `Next.js`, `Shopify / Liquid`
     - **Backend & Data:** `Node.js`, `NestJS`, `Prisma`, `MySQL`, `MongoDB`, `Java / Spring`
     - **Tools & AI:** `REST APIs`, `Git`, `Postman`, `Voiceflow`
   - **Right Cell (`width="52%"`, `align="center"`, `valign="middle"`) — `LeetCode Stats`:**
     Linked `<picture>` wrapped in `<a href="https://leetcode.com/u/xuanhao1804/">`:
     - Dark source `(prefers-color-scheme: dark)`: `https://leetcard.jacoblin.cool/xuanhao1804?theme=dark&border=0&animation=false`
     - Light default `<img>`: `https://leetcard.jacoblin.cool/xuanhao1804?theme=light&border=0&animation=false`
     *(Switched from `github-readme-leetcode-card.romitsagu.com` after visual inspection showed it ignored `hide_border=true`, forced a bright `#e4e2e2` stroke on dark cards, and overlapped title/rank at `410px`; `leetcard.jacoblin.cool` honors `border=0` cleanly inside the `<td>` cell.)*

4. **Row 4 — Minimal Footer:**
   - `<picture>` rendering `assets/footer-light.svg` / `assets/footer-dark.svg` (subtle Spider-HUD hairline divider with central mini web/node mark).
   - Single compact centered HTML footer line: `Hanoi, Vietnam · `[`harrylee.dev`](https://www.harrylee.dev)` · `[`Blog`](https://www.harrylee.dev/blog), replacing the cliché quote.

## 6. Verification Plan (Post-Implementation)

- **GIF Inspection:** Verify trimmed `spiderman.gif` preserves all 77 frames, animation timing, transparent background, and removes the `y=470..480` artifact line without clipping the swing arc.
- **Asset & SVG Rendering:** Open/render each Light & Dark `.svg` in a real browser (at ~`900px` desktop and narrow widths) to verify font alignment, contrast, no overlapping text, no clipped `viewBox`, and crisp rendering inside bordered cells.
- **Markdown & Link Integrity:** Verify every relative path (`./spiderman.gif`, `./assets/*.svg`), `alt` attribute, `<picture>` fallback, external URL (`harrylee.dev`, `harrylee.dev/blog`, `leetcode.com/u/xuanhao1804/`), and absence of stray HTML comments.
- **Git & Continuity Verification:** Run `git diff --check` and `git status --short --branch`, update `docs/context/` files, reference the new GitHub Issue in commits, push, comment, and close Issue per [AGENTS.md](../../../AGENTS.md).
