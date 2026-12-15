# Profile Design System

This repository implements a calm, minimalist soft-lavender profile design with native Light and Dark mode support via GitHub's `<picture>` (`prefers-color-scheme`) media queries.

## Color Tokens

| Token | Light Mode | Dark Mode | Usage |
| :--- | :--- | :--- | :--- |
| **Background** | `#FAF8FF` | `#0E0C16` | Page & stats card canvas |
| **Frosted Surface** | `#FFFFFF` → `#F6F2FF` | `#1C172B` → `#141020` | Card fills with subtle gradient depth |
| **Soft Lavender** | `#E6E0FA` | `#261F3E` | Hairline borders, icon badges, secondary fills |
| **Primary Lavender** | `#B9A7F5` | `#B9A7F5` | Ambient orbs, avatar ring, dark-mode accents |
| **Accent Violet** | `#7C5CFC` | `#9D84FF` | Primary CTA fill, arrows, light-mode titles |
| **Primary Ink** | `#2D2250` | `#F4F1FF` | Headlines and card titles |
| **Muted Ink** | `#615585` | `#AEA4CF` | Taglines, subtitles, one-line descriptions |
| **Pill Tint** | `#EFEAFD` / `#6948EB` | `#272040` / `#C9BAFA` | Category badges inside cards |

## Typography & Geometry

- **Font Stack:** `'SF Pro Display', -apple-system, BlinkMacSystemFont, 'Inter', 'Helvetica Neue', sans-serif`
- **Weights & Tracking:** Semibold (`600`) with tight tracking (`-1.2px` hero, `-0.4px` cards) for headlines; Regular (`400`) for calm body copy.
- **Radius Tokens:** `26px` hero banner, `22px` project cards, `18px–19px` pill buttons and skill chips.
- **Shadow Breathing Room:** Every shadowed SVG uses pure-vector layered soft shadow rectangles (`fill-opacity`) with outer transparent padding inside its `viewBox` so soft shadows render cleanly without WebKit filter artifacts or edge clipping.

## File Structure

- `README.md` — Main profile layout with `<picture>` dark/light switching and accessible `alt` text on every image.
- `assets/avatar-{light,dark}.png` — Circular portrait cropped from `profile.jpg` with a supersampled lavender halo and soft shadow (PNG avoids GitHub CSP restrictions on nested base64 images inside SVGs).
- `assets/hero-{light,dark}.svg` — Frosted-glass hero card with floating lavender blur orbs and fade-in copy.
- `assets/btn-{email,linkedin,instagram}-{light,dark}.svg` — Pill action buttons.
- `assets/divider-{work,skills,activity,contributions}-{light,dark}.svg` — Gradient hairline dividers and centered section headers.
- `assets/card-*-{light,dark}.svg` — 2-column Selected Work cards (`540×166` viewBox).
- `assets/skill-*-{light,dark}.svg` — Minimal lavender skill pills with official brand logos organized by category.
- `assets/footer-{light,dark}.svg` — Minimal closing colophon.
- `.github/workflows/snake.yml` — Generates `snake-light.svg` and `snake-dark.svg` on the `output` branch in matching lavender dot/snake palettes.
- `.github/workflows/tulkun.yml` — Generates `tulkun/tulkun.gif`, `tulkun/tulkun.webp`, and `tulkun/share-card.webp` on the `tulkun` branch via `git-tulkun` from annual GitHub contributions and language colors.

## How to Edit Cards & Links

### Update a Project Card Title, Tag, or Description
1. Open both `assets/card-<slug>-light.svg` and `assets/card-<slug>-dark.svg`.
2. Edit the text inside:
   - Category pill `<text>` (adjust the preceding `<rect width="...">` if the tag text grows significantly).
   - Card title `<text ... font-size="20.5">`.
   - One-line description `<text ... font-size="14.5">` (keep under ~55 characters so it fits on one clean line).
3. Update the matching `alt="..."` text and `<a href="https://github.com/mahimmuradimath7-debug/<RepoName>">` target in `README.md`.

### Add a New Project Row
1. Copy any `assets/card-*-light.svg` and `assets/card-*-dark.svg` pair, update the unique `id="..."` prefixes (`cBg-`, `cSh-`, `cOrb-`, `cClip-`) and text content.
2. Add a new `<tr>` with two `<td width="50%">` cells inside the Selected Work `<table>` in `README.md`.

### Update the Portrait Photo
1. Replace `profile.jpg` in the repository root.
2. Re-crop a `420×420` centered circular portrait with a soft lavender ring into `assets/avatar-light.png` and `assets/avatar-dark.png`.

### Stats Fallback Note
If `github-readme-stats.vercel.app` experiences public Vercel rate limits (`503`), swap the domain in `README.md` to `github-stats-extended.vercel.app` while keeping the exact same lavender query parameters.
