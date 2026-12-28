# SPEC 09 — Upgrade Astro and serve responsive screenshots

> **Status:** Implemented
> **Depends on:** SPEC 07 (Implemented)
> **Date:** 2026-12-28
> **Objective:** Move the site to the latest Astro 7.x and serve the `/code` and `/apps` screenshots in several sizes with `astro:assets`.

## Why this spec exists

The site runs Astro 7.4.2; the latest version is 7.5.3. The installed Vite (8.3.5) has a critical advisory that affects the development server ([GHSA-p4f5-76q4-ffq7](https://github.com/advisories/GHSA-p4f5-76q4-ffq7)), and the upgrade brings a fixed version (8.4.6).

The new features of Astro 7.5 (server islands prefix, collection metadata) do not apply to this site. `astro:assets` is not new, but the site does not use it: every visitor downloads the five screenshots at full size (14 to 42 KB each), although they show at 470 px wide or less on desktop.

Both parts were tried in a throwaway copy on 2026-12-28. The build passed, and the numbers in this spec come from that trial.

## Scope

**In:**

- **Astro:** upgrade to the latest 7.x (7.5.3 or newer).
- **Audit:** run `npm audit fix` without `--force`, and record what is left.
- **Screenshots:** move the five WebP files from `public/images/` to `src/assets/images/`, and render them with `<Image />` in WebP, with `srcset` and `sizes`.
- **Data:** `images` in `code.json` and `apps.json` becomes a list of paths.
- **Gallery component:** the gallery markup, today written twice in `ProjectCard.astro`, moves to `src/components/project/Gallery.astro`.
- **Docs:** `CLAUDE.md` and `README.md` describe the new screenshot folder and component.

**Out of scope (for future specs):**

- Content Security Policy (`security.csp`).
- Astro Fonts API. `fonts.css` and the manual preloads stay.
- Experimental Astro flags.
- AVIF.
- Redirects from the old `/images/...` URLs.
- New or replaced screenshots, and any visual change to the cards.
- `og.png`, icons and favicons. They stay in `public/`.

## Data model

`images` in `Project` (`src/lib/content.ts`) loses the hand-written sizes. Astro reads width and height from the file.

```ts
// before
images?: { src: string; width: number; height: number }[];
// after: paths relative to src/assets/images/
images?: string[];
```

```json
"images": [
	"code/branch-hub/login.webp",
	"code/branch-hub/dashboard.webp",
	"code/branch-hub/branches.webp",
	"code/branch-hub/grafana.webp"
]
```

`apps.json` holds `"apps/workshop-mcp/cuadre.webp"`. `alts` does not change and still matches `images` by position.

`Gallery.astro` receives:

```ts
interface Props {
	images: string[];
	alts?: string[];
	label: string;
}
```

It finds the files with an eager `import.meta.glob<ImageMetadata>` over `/src/assets/images/**/*.webp`. A path with no file throws an error that names the path, so the build fails.

### Image sizes

`widths`: 320, 480, 640, 960 and the original width (1440, or 1200 for `cuadre`).

| Gallery | `sizes` |
| ------- | ------- |
| One screenshot | `(min-width: 1024px) 470px, (min-width: 481px) calc(100vw - 116px), calc(100vw - 76px)` |
| Two columns | `(min-width: 1024px) 228px, (min-width: 481px) calc(50vw - 65px), calc(50vw - 45px)` |

The values come from the current CSS: page and card padding, borders, the column gap and the 1240 px maximum width.

## Implementation plan

1. **Baseline.** On the untouched branch, run `npm ci` and `npm run build`, and copy `dist/` to a temporary folder outside the repo.
2. **Upgrade.** Read the Astro changelog from 7.4.2 to the version to install. Run `npm install astro@^7`, then `npm audit fix` without `--force`. If Astro 8 is already the latest, stay on 7.x and tell the owner. Run `npm run build` and compare `dist/` with the baseline.
3. **Gallery component.** Create `Gallery.astro` with the current markup and the `.gallery` styles, and use it in the two places of `ProjectCard.astro`. The data and the look do not change yet.
4. **Responsive screenshots.** Check the current `astro:assets` docs. In one step, so the site never breaks: move the files with `git mv`, change the type and the two JSON files, and switch `Gallery.astro` to `<Image />`. The link around each screenshot points to the original file (`ImageMetadata.src`).
5. **Docs.** Update the structure in `CLAUDE.md` (`public/images/` → `src/assets/images/`, keeping the fictional-data rule, plus `Gallery`) and in `README.md`.
6. **Final check.** Run `npm run build` and `npm run preview`, and review every page in both languages.

## Acceptance criteria

**Upgrade**

- [x] `npm ls astro` shows the latest 7.x, 7.5.3 or newer, and `package.json` has the matching `^7` range.
- [x] `npm audit` reports nothing critical, and nothing outside the `astro` → `svgo` → `css-select` / `css-what` / `domutils` chain.
- [x] `package.json` has no `overrides`, and `astro` is still its only dependency.
- [x] After step 2, the HTML differs from the baseline only in the `generator` tag and in Astro's internal `astro-*` classes. Any other difference is explained in this spec.

**Screenshots**

- [x] `public/images/` does not exist, and `src/assets/images/` holds the five files, byte for byte the same as before.
- [x] `grep -rn '/images/' dist --include='*.html'` prints nothing.
- [x] The five screenshots on `/code`, `/apps`, `/es/code` and `/es/apps` have `srcset`, `sizes`, `width`, `height`, `loading="lazy"` and their current `alt` text.
- [x] At a 390 px viewport and 2x density, no screenshot downloads its largest version.
- [x] A click on a screenshot opens the original file in a new tab, at 1440 px wide (1200 px for `cuadre`).
- [x] A wrong path in `code.json` makes `npm run build` fail with a message that names the path.
- [x] The gallery markup exists only in `Gallery.astro`.

**Whole site**

- [x] `npm run build` finishes without errors or warnings.
- [x] Every page in both languages looks the same as before at 320, 820 and 1440 px, with no horizontal overflow. The gallery border still takes the category color on hover and focus.
- [x] The browser console shows no errors, and the site still opens offline after one visit.
- [x] `CLAUDE.md` and `README.md` name `src/assets/images/`, and `CLAUDE.md` keeps the rule on fictional data.
- [x] The Cloudflare Pages preview build passes.

## Decisions

- **Yes:** one spec for both changes (owner decision, 2026-12-28). The recommendation was two. The upgrade goes first and is checked on its own, so a failure can be traced to one part.
- **Yes:** the latest 7.x at implementation time (owner decision). **No:** pinning 7.5.3, or moving to a new major version without asking.
- **Yes:** responsive screenshots as the feature to adopt (owner decision). **No:** CSP, which needs hashes for the inline scripts and has the highest risk of breaking something. **No:** the Fonts API, which changes the font URLs that `sw.js` precaches.
- **Yes:** WebP only (owner decision). Most of the saving comes from the smaller size. AVIF saves a few KB more per screenshot, but doubles the generated files.
- **Yes:** the click opens the original (owner decision). On a phone it is the only way to read the detail.
- **No:** redirects from `/images/...` (owner decision). Those URLs stop working.
- **Yes:** paths only in the JSON (owner decision). The sizes can no longer disagree with the file.
- **Yes:** document the remaining advisories and wait (owner decision). **No:** `overrides`, which would force versions that `svgo` does not declare as compatible. **No:** `npm audit fix --force`, which would install Astro 5.
- **Yes:** a `Gallery.astro` component. The markup is duplicated today and is about to grow.
- **No:** bumping `CACHE` in `public/sw.js`. The precache list does not change, and the new files have a hash in their name.

## Risks

| Risk | Mitigation |
| ---- | ---------- |
| Five npm advisories remain (2 high, 3 moderate) in `svgo` and its dependencies, with no compatible fix on 2026-12-28 | They are build-time dependencies, and the published site is static. Run `npm audit` again on the next Astro upgrade. |
| A version newer than 7.5.3 behaves differently from the trial | Step 2 compares the HTML with the baseline before anything else changes. |
| `sizes` repeats values from the CSS and can become wrong if the card layout changes | Leave a comment in `Gallery.astro` that names the CSS values it depends on. A wrong value only affects which file is downloaded, not the layout. |
| Someone shared a direct link to an old `/images/...` URL | Accepted by the owner. |

## What is **not** in this spec

- CSP, the Fonts API and experimental flags.
- AVIF and redirects from old image URLs.
- New screenshots or changes to the look of the cards.

Each one, if it lands, goes in its own spec.
