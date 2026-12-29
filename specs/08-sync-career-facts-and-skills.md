# SPEC 08 — Sync career facts: MCP, OAuth 2.1 and Astro

> **Status:** Implemented
> **Depends on:** SPEC 05 (Implemented), SPEC 07 (Implemented)
> **Date:** 2026-12-28
> **Objective:** Bring the career facts and CVs approved in the branding repo to the site, so `MCP`, `OAuth 2.1` and `Astro` show in Stack, in the marquee and in the downloadable CVs.

## Why this spec exists

Step 12 of SPEC 07 was left pending until the branding repo implemented its decision 012. It did so on 2026-12-28 (branding commit `a2538e5`, SPEC 06 of that repo).

Step 12 assumed that copying the JSON files would also update the globe and the marquee. It does not. `src/lib/skills.ts` builds those labels from `habilidades_principales` in `site.json` plus a fixed list (`extra`), and `site.json` did not change.

State on 2026-12-28, checked with `diff` and `cmp`:

| File | Difference with the branding repo |
| ---- | --------------------------------- |
| `site.json` | None |
| `es.json`, `en.json` | Three skills missing here: `MCP` (Backend), `Astro` (Frontend), `OAuth 2.1` (Seguridad / Security) |
| `public/cv/*.pdf` (2) | Old versions here. The new ones add the three skills and fix the statements bullet |

## Scope

**In:**

- **Career facts:** copy `es.json` and `en.json` from the branding repo, unedited.
- **CVs:** copy the two PDFs from the branding repo. The file names do not change.
- **Marquee:** add `MCP`, `OAuth 2.1` and `Astro` to `extra` in `src/lib/skills.ts`.
- **`README.md`:** correct only what is false today (see "README corrections").
- **`CLAUDE.md`:** state that `MCP` may appear as a backend skill in Stack and the marquee (branding decision 012), and never in the globe.
- **SPEC 07:** record in its "Implementation notes" that step 12 closes with this spec, and that the globe does not change.

**Out of scope (for future specs):**

- The globe labels in the hero.
- The site copy (`copy.json`), including the Stack title.
- The claude.ai screenshot for `/apps`.
- `<company>-microservicios` on `/code`. It stays as `Soon`.
- A script that replaces the manual copy between the two repos.
- Any change in the branding repo, and LinkedIn.

## Data model

This feature introduces no new data structures. `habilidades` keeps its shape (`{ grupo, items }[]`), and each new skill goes at the end of an existing group:

| Skill | Group (ES / EN file) | Groups before → after |
| ----- | -------------------- | --------------------- |
| `MCP` | Backend | 11 → 11 |
| `Astro` | Frontend | 11 → 11 |
| `OAuth 2.1` | Seguridad / its English equivalent | 11 → 11 |

The only code change is the fixed list in `src/lib/skills.ts`:

```ts
const extra = ['Kafka', 'PostgreSQL', 'Docker', 'Python', 'Maven', 'MCP', 'OAuth 2.1', 'Astro'];
```

`marqueeLabels` already fails the build if a label is not in `habilidades`, so the JSON files must be copied first.

## README corrections

| Today | Correction |
| ----- | ---------- |
| "one page per language" | One home per language, plus `/code`, `/apps`, `/lab` and `/privacy` in both languages |
| "Beyond the CV (no links yet)" | The three tiles link to their pages |
| The project structure lists three JSON files and the home components only | Add `copy.json`, `code.json`, `apps.json`, `labs.json`, `privacy.json`, the page bodies, and the `project/` and `lab/` component folders |
| "All profile text lives in `src/content/` […] Please edit the text there, not here" | Only `site.json`, `es.json` and `en.json` come from the private repo. The other JSON files are owned and edited here |
| `sw.js` precaches `/`, `/es/` | Also `/lab/` and `/es/lab/` |
| "`apps.`, `free.` and `lab.jotaeme.dev` need their own manifest" | Categories are pages. Only a running project has its own subdomain, such as `lab-n8n.jotaeme.dev` |

The rest of the README keeps its text.

## Implementation plan

1. **Career facts.** Copy `es.json` and `en.json` from `../PersonalBranding/sitio/` to `src/content/`. Run `npm run build`. Stack shows the three skills in both languages.
2. **CVs.** Copy the two PDFs from `../PersonalBranding/sitio/cv/` to `public/cv/`. Open both from the site's download links.
3. **Marquee.** Add the three labels to `extra` in `src/lib/skills.ts`. Run `npm run build` and check the marquee in EN and ES.
4. **`README.md`.** Apply the table in "README corrections".
5. **Rules and record.** Update the AI rule in `CLAUDE.md`, and the note on step 12 in `specs/07-code-and-apps-pages.md`.

## Acceptance criteria

- [x] From the root of the branding repo, `for f in site es en; do diff sitio/$f.json ../jotaeme-dev/src/content/$f.json; done` prints nothing.
- [x] From the same folder, `diff -r sitio/cv ../jotaeme-dev/public/cv` prints nothing.
- [x] Stack shows `MCP` in Backend, `Astro` in Frontend and `OAuth 2.1` in the security group, at `/` and `/es/`.
- [x] The marquee shows 14 different labels, including `MCP`, `OAuth 2.1` and `Astro`, at `/` and `/es/`.
- [x] The globe shows the same six labels as before, and none is `MCP`.
- [x] The CV links at `/` and `/es/` download the new PDFs, and both contain `MCP`, `OAuth 2.1` and `Astro`.
- [x] Neither PDF contains a phone number.
- [x] `git diff main -- src/content` shows changes only in `es.json` and `en.json`, and only the three skills.
- [x] `README.md` does not contain "no links yet" or `free.`, and it names `copy.json`, `/code`, `/apps`, `/lab` and `/privacy`.
- [x] No added line names the MCP client or its host.
- [x] `CLAUDE.md` allows `MCP` as a backend skill in Stack and the marquee, and keeps the ban on AI in the headline, the hero, Stats and the About paragraph.
- [x] SPEC 07 no longer describes step 12 as pending.
- [x] The home has no horizontal overflow at 320, 820 and 1440 px, in both languages.
- [x] `npm run build` finishes without errors or warnings.

## Decisions

- **Yes:** a new spec instead of reopening SPEC 07. That spec is `Implemented`, and the marquee and README changes were not in its step 12.
- **Yes:** the three skills in the marquee (owner decision, 2026-12-28). It meets the intent of step 12, and the marquee has no space limit.
- **No:** changing the globe (owner decision, 2026-12-28). It has six positions, so a new label removes a main skill. The hero sells Java backend, and `MCP` there can read as AI, which the rules ban in the hero.
- **No:** adding the skills to `habilidades_principales` in `site.json`. That file belongs to the branding repo, and it also feeds the globe and `knowsAbout` in the JSON-LD.
- **Yes:** `MCP` counts as a backend integration skill, not an AI skill (branding decision 012). `CLAUDE.md` must say so, because its AI rule lists the only places where AI may appear.
- **Yes:** correct the README here (owner decision, 2026-12-28). The repo is public and recruiters can read it. **No:** rewriting it.
- **No:** bumping `CACHE` in `public/sw.js`. The precache list does not change, and pages and PDFs are network-first, so online visitors get the new version.
- **No:** the claude.ai screenshot and `<company>-microservicios` (owner decision, 2026-12-28). Both depend on work outside this repo and would hold back an update that is ready.

## Risks

| Risk | Mitigation |
| ---- | ---------- |
| The branding repo changes again before this spec is implemented | The `diff` criteria compare with its current state. If anything beyond the three skills shows up, stop and ask the owner. |
| With more labels and the same 40 s loop, the marquee moves faster | Check it by eye in step 3. If it is hard to read, tell the owner before changing the duration. |

## What is **not** in this spec

- Changes to the globe, the hero or `copy.json`.
- The claude.ai screenshot for `/apps`.
- `<company>-microservicios` on `/code`.
- A sync script between the two repos.
- LinkedIn and any other change in the branding repo.

Each one, if it lands, goes in its own spec.
