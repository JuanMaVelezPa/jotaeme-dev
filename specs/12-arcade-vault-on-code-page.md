# SPEC 12 — Arcade Vault on the Code page

> **Status:** Implemented
> **Depends on:** SPEC 10 (Implemented), SPEC 11 (Implemented); SPEC 08 of the branding repo (Implemented, in its own repo)
> **Date:** 2026-12-30
> **Objective:** Publish `arcade-vault` as the third card on `/code`, with the AI-assisted method behind it, and serve the updated CVs.

## Why this spec exists

[`arcade-vault`](https://github.com/JuanMaVelezPa/arcade-vault) is live at `https://arcade-vault.jotaeme.dev` and published `v1.1.0` on 2026-12-30. The GitHub profile and the CVs already describe it. This site does not mention it.

Three facts shape the work:

- **It is not a Java project.** `/code` and the Code tile say "backend projects". That stops being exact with a Next.js app on the page.
- **It is the best public proof of the method.** Its specs are in the repo, and its README says that it was built with Claude Code. Today the AI rules of this repo do not allow AI text on `/code`.
- **The CVs here are one version behind.** `public/cv/` holds the PDFs from before SPEC 08 of the branding repo. Their old Arcade Vault links redirect to the new ones.

## Scope

**In:**

- **Card:** a new `arcade-vault` entry in `code.json`, with summary, highlights, stack, links, note and four screenshots, in both languages.
- **Site copy:** the `/code` intro and meta description, and the Code tile on the home page.
- **AI rule:** one method highlight on this card, allowed by a new decision 013 in the branding repo (`../PersonalBranding`) and by the rules in both `CLAUDE.md` files.
- **CVs:** the two PDFs from `../PersonalBranding/sitio/cv/`.

**Out of scope (for future specs):**

- AI text on the `branch-hub` and `event-bank` cards, in the headline, the hero, Stats or the About paragraph.
- Next.js, React, TypeScript, Supabase, Vitest or Playwright as skills in Stack, the globe or the marquee.
- `site.json`, `es.json`, `en.json` and the text of the CVs.
- Changes to the card layout or styles, and new link kinds.
- Any change in the `arcade-vault` repo.

## Data model

This feature introduces no new data structures. It reuses `Project` from `src/lib/content.ts`.

### Entry in `src/content/code.json`

It goes last. The text fields are in the tables below.

```json
{
	"id": "arcade-vault",
	"order": 3,
	"status": "active",
	"stack": [
		"Next.js 16",
		"React 19",
		"TypeScript",
		"Supabase",
		"PostgreSQL",
		"Vitest",
		"Playwright",
		"GitHub Actions"
	],
	"links": [
		{ "kind": "live", "href": "https://arcade-vault.jotaeme.dev" },
		{ "kind": "repo", "href": "https://github.com/JuanMaVelezPa/arcade-vault" },
		{ "kind": "architecture", "href": "https://github.com/JuanMaVelezPa/arcade-vault#architecture" },
		{ "kind": "release", "href": "https://github.com/JuanMaVelezPa/arcade-vault/releases/latest" }
	],
	"images": [
		"code/arcade-vault/home.webp",
		"code/arcade-vault/games.webp",
		"code/arcade-vault/player.webp",
		"code/arcade-vault/game-detail.webp"
	]
}
```

### Card text

`title` is `arcade-vault` in both languages.

| Field | English | Spanish |
| ----- | ------- | ------- |
| `summary` | A full-stack online arcade with five retro games, player accounts and leaderboards: Next.js 16 and PostgreSQL on Supabase. | Arcade en línea full stack con cinco juegos retro, cuentas de jugador y tablas de puntajes: Next.js 16 y PostgreSQL en Supabase. |
| `highlights` 1 | Row level security on every table: a player can only save scores to their own account, and the database sets the player name, not the browser. | Seguridad por fila en todas las tablas: cada jugador solo puede guardar puntajes en su propia cuenta, y el nombre lo pone la base de datos, no el navegador. |
| `highlights` 2 | Every score is checked twice: first in the server action, then by the rules of the database. | Cada puntaje se revisa dos veces: primero en la server action y luego con las reglas de la base de datos. |
| `highlights` 3 | Five game engines in plain TypeScript behind one shared contract, so React does not depend on the rules of any game. | Cinco motores de juego en TypeScript puro detrás de un contrato común, así que React no depende de las reglas de ningún juego. |
| `highlights` 4 | Tested on every pull request with GitHub Actions: Vitest unit tests, and Playwright end-to-end tests on a database built from the migrations. CodeQL scans the code. | Probado en cada pull request con GitHub Actions: pruebas unitarias con Vitest y de punta a punta con Playwright sobre una base de datos creada desde las migraciones. CodeQL analiza el código. |
| `highlights` 5 | Built spec by spec with Claude Code: I direct the work, approve each spec and review every change. AI is my tool, and the decisions are mine. The specs are in the repo. | Hecho spec por spec con Claude Code: yo dirijo el trabajo, apruebo cada spec y reviso cada cambio. La IA es mi herramienta y las decisiones son mías. Los specs están en el repo. |
| `note` | You can play without an account. You only need one to save a score. | Puedes jugar sin cuenta. Solo la necesitas para guardar un puntaje. |
| `alts` 1 | Arcade Vault home page, with the title "The classic arcade is back" in pixel letters. | Portada de Arcade Vault, con el título «The classic arcade is back» en letras de píxeles. |
| `alts` 2 | Games page with a search box, categories and the cover of each game. | Página de juegos con buscador, categorías y la portada de cada juego. |
| `alts` 3 | A Tetris game in the neon skin, with score, level and lines. | Partida de Tetris con el estilo neón, con puntaje, nivel y líneas. |
| `alts` 4 | Tetris page with its description and the ten best scores. | Página de Tetris con su descripción y los diez mejores puntajes. |

### Site copy

| Where | English | Spanish |
| ----- | ------- | ------- |
| `src/lib/i18n.ts`, `code.intro` | Java backends and a full-stack web app, built like production systems. The code and the technical decisions are on GitHub. | Backends en Java y una app web full stack, hechos como en producción. El código y las decisiones técnicas están en GitHub. |
| `src/lib/i18n.ts`, `code.meta.description` | Projects by Juan Manuel Vélez Parra: Java 25 and Spring Boot 4 backends with Kafka, Branch Hub and Event Bank, and Arcade Vault, a full-stack web app. | Proyectos de Juan Manuel Vélez Parra: backends con Java 25, Spring Boot 4 y Kafka, Branch Hub y Event Bank, y Arcade Vault, una app web full stack. |
| `src/content/copy.json`, `ecosistema.tarjetas`, `code` | Java and Spring Boot backends: Branch Hub, with a public demo, and Event Bank, microservices with Kafka. Plus Arcade Vault, a full-stack web app. | Backends con Java y Spring Boot: Branch Hub, con demo pública, y Event Bank, microservicios con Kafka. Además, Arcade Vault, una app web full stack. |

### Screenshots

Four files from `docs/images/` of the `arcade-vault` repo, copied without changes to `src/assets/images/code/arcade-vault/`: `home.webp`, `games.webp`, `player.webp` and `game-detail.webp`. Each one is 1280 × 800. The players in them are sample data.

### AI rule

- **Branding repo, `decisiones.md`:** decision 013, "El método con IA en la tarjeta de Arcade Vault". It adjusts 010. It allows one highlight about the method on the `arcade-vault` card of `/code`, because the specs and the README in that repo are public proof. The limits of 010 stay: no AI in the headline, no "AI Engineer", no unbacked AI skills, and no ITC, clients or their systems next to AI.
- **Branding repo, `CLAUDE.md`:** the same permission under "Regla de IA", and "001 a 013" where it says "001 a 012".
- **Branding repo, `README.md`:** "001 a 013" where it says "001 a 012", and decision 013 in the list of topics.
- **This repo, `CLAUDE.md`:** the `arcade-vault` card joins the list of places where AI may appear.

## Implementation plan

1. **AI rule, in the branding repo.** Check that its working tree is clean, and create the branch `decision-013-metodo-ia` from `main`. Add decision 013 and its row in the table, mark 010 as adjusted by 012 and 013, and update `CLAUDE.md`. The owner reviews the text before step 2.
2. **AI rule, in this repo.** Update the rule in `CLAUDE.md`.
3. **Screenshots.** Copy the four files. The site does not change.
4. **Card.** Add the entry to `code.json`. Run `npm run dev` and review `/code/`, `/es/code/` and the Projects menu.
5. **Site copy.** Update `i18n.ts` and `copy.json`. Review the home page and `/code` in both languages.
6. **CVs.** Copy the two PDFs from `../PersonalBranding/sitio/cv/` to `public/cv/`. The file names do not change.

Commits, pushes and pull requests in both repos wait for the owner's request.

## Acceptance criteria

**Card**

- [x] `/code/` and `/es/code/` show three cards in this order: `branch-hub`, `event-bank`, `arcade-vault`.
- [x] The summary, highlights, stack, note and `alt` texts match this spec in both languages.
- [x] The card shows four buttons in this order: "Live demo", "Source code", "Architecture" and "Latest release" (in ES: "Demo en vivo", "Código fuente", "Arquitectura" and "Última versión").
- [x] The four links open in a new tab and end in a 200, and the `#architecture` heading exists in the README.
- [x] The Projects menu lists `arcade-vault` under Code, without a `Soon` tag, in both languages.
- [x] The four screenshots are identical to the files in the `arcade-vault` repo.
- [x] The `branch-hub` and `event-bank` entries have not changed.

**Site copy and AI rule**

- [x] The intro, the meta description and the Code tile match this spec in both languages, and each meta description has 160 characters or fewer.
- [x] In the page content of `/code/` and `/es/code/`, AI or Claude appears only in highlight 5 of `arcade-vault`. The shared Projects menu does not count: its Apps item names Claude on every page (SPEC 07).
- [x] Decision 013 exists in the branding repo, and both `CLAUDE.md` files allow the highlight.
- [x] The new text has no "Senior", "AI Engineer", ITC, client names or phone number.

**CVs**

- [x] `diff -r ../PersonalBranding/sitio/cv public/cv` prints nothing.
- [x] Both PDFs link to `https://arcade-vault.jotaeme.dev`.
- [x] `site.json`, `es.json` and `en.json` are identical to the ones in `../PersonalBranding/sitio/`.

**Whole site**

- [x] `npm run build` finishes without errors or warnings, and `package.json` has not changed.
- [x] `/`, `/es/`, `/code/` and `/es/code/` have no horizontal overflow at 320, 820 and 1440 px, and the browser console shows no errors.

## Decisions

**Taken by the owner on 2026-12-30**

- **Yes:** four screenshots from the project repo. They fill the 2 × 2 grid, and they show no real players. **No:** new screenshots of the live site, which could show them.
- **Yes:** engineering first in the highlights. The games go in the summary.
- **Yes:** say that the project was built with AI, and that the owner directs, approves and reviews the work. **No:** mention only the specs, as first recommended.

**Recommended in this spec at the owner's request, to check in review**

- **Yes:** Java first in the copy, and Arcade Vault last as a full-stack web app. The profile aims at Java backend roles, and recruiters search for those words. **No:** only remove "backend", which weakens the message. **No:** keep the copy, which would not be exact.

**Defaults set in this spec, to check in review**

- **Yes:** AI in one highlight, in last place, on one card. It reads as a method with proof, in line with decision 010. **No:** AI in the summary or in the stack, which would make it look like the identity of the project.
- **Yes:** change the rule before the text, with decision 013. The text would break the current rules of both repos.
- **Yes:** the "Architecture" button points to the README section. The repo has no `docs/architecture.md`.
- **Yes:** major versions only in the stack, as on the other cards.
- **No:** number of specs or release version in the text, because they change soon.
- **No:** change the "Beyond the CV" description, which says "backend code". It sums up the section, and the tile gives the detail.
- **No:** change `CACHE` in `public/sw.js`, for the same reason as in SPEC 09.

## Risks

| Risk | Mitigation |
| ---- | ---------- |
| A recruiter reads the AI line as "the AI did it" | The line says who directs, approves and reviews. The owner must be able to explain any part of the project in an interview. |
| A Next.js card blurs the Java profile | It goes third, and the copy names Java first. No new skills are added. |
| The README of `arcade-vault` renames its "Architecture" section | The link still opens the repo. Check it when the README changes. |
| The two repos are merged at different times | Merge the branding pull request first, so the rule exists before the text is public. |

## What is **not** in this spec

- AI text on other cards or in the main profile texts.
- New skills in Stack, the globe, the marquee or the CVs.
- LinkedIn content about Arcade Vault.

Each one, if it lands, goes in its own spec.
