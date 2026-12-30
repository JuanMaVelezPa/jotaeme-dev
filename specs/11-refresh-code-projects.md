# SPEC 11 — Refresh Branch Hub and Event Bank

> **Status:** Implemented
> **Depends on:** SPEC 09 (Implemented), SPEC 10 (Implemented)
> **Date:** 2026-12-30
> **Objective:** Bring the `branch-hub` and `event-bank` entries on `/code` and in the CVs up to date with their latest releases, `v1.4.0` and `v1.0.0`.

## Why this spec exists

Both projects changed after their cards were written. State on 2026-12-30:

| Project | What changed | On the site today |
| ------- | ------------ | ----------------- |
| `branch-hub` | Angular 21 → 22 (`v1.3.1`) | **Wrong:** the summary and the stack say Angular 21 |
| `branch-hub` | Single-use refresh tokens, logout that closes the session on the server, rate limits per IP (`v1.4.0`) | Missing |
| `branch-hub` | A "Try the demo" card on the login page (`v1.3.0`) | The login screenshot does not show it |
| `branch-hub` | GitHub Actions, CodeQL and releases (`v1.3.0`) | Missing |
| `event-bank` | GitHub Actions with a test on the running services, CodeQL and the first release (`v1.0.0`) | Missing |

The rest of both cards is still correct. The public demo already runs the new version of `branch-hub`: on 2026-12-30 its login page showed the demo card and sent the security headers of `v1.4.0`.

## Scope

**In:**

- **`branch-hub` card:** Angular 22, the security and test highlights, the stack, two new buttons, and the login screenshot with its `alt`.
- **`event-bank` card:** the test highlight, the stack and one new button.
- **Link kind:** a new `release` kind, with its label in both languages.
- **CVs, in the branding repo (`../PersonalBranding`):** CI in the two entries, in both languages, the regenerated `.docx` and PDF files, and their copy to `public/cv/`.

**Out of scope (for future specs):**

- The other screenshots: dashboard, branches and Grafana of `branch-hub`, and both of `event-bank`.
- The `/code` intro, the meta descriptions and the Code tile on the home page. They name no version and are still correct.
- Changes to the skills in `site.json`, `es.json` and `en.json`, or in the CVs.
- Changes to the card layout or styles.
- Any change in the `branch-hub` and `event-bank` repos.
- Reading versions or releases from GitHub automatically.

## Data model

One new value in `Project.links` (`src/lib/content.ts`):

```ts
links?: { kind: 'live' | 'repo' | 'docs' | 'metrics' | 'architecture' | 'release'; href: string }[];
```

Labels in `src/lib/i18n.ts`, under `project.links`: `release: 'Latest release'` (EN) and `release: 'Última versión'` (ES).

### Links and stack in `src/content/code.json`

New links, added at the end of each `links` list in this order:

| Project | `kind` | `href` |
| ------- | ------ | ------ |
| `branch-hub` | `architecture` | `https://github.com/JuanMaVelezPa/branch-hub/blob/main/docs/architecture.md` |
| `branch-hub` | `release` | `https://github.com/JuanMaVelezPa/branch-hub/releases/latest` |
| `event-bank` | `release` | `https://github.com/JuanMaVelezPa/event-bank/releases/latest` |

Stack:

- `branch-hub`: `Angular 21` becomes `Angular 22`, and `GitHub Actions` goes last.
- `event-bank`: `GitHub Actions` goes last.

### Card text

Only these fields change. Highlights 2 and 5 replace the current ones, so each card still has five.

| Field | English | Spanish |
| ----- | ------- | ------- |
| `branch-hub`, `summary` | A full-stack app to manage a company's branches, built like a production system: Spring Boot 4 on Java 25 and Angular 22. | App full stack para gestionar las sucursales de una empresa, hecha como un sistema de producción: Spring Boot 4 con Java 25 y Angular 22. |
| `branch-hub`, `highlights` 2 | Secure by default: a short-lived JWT kept only in memory, single-use refresh tokens in an HttpOnly cookie, sessions that logout closes on the server, rate limits per IP, and roles. | Seguridad por defecto: JWT de vida corta solo en memoria, refresh tokens de un solo uso en una cookie HttpOnly, sesiones que el logout cierra en el servidor, límites de peticiones por IP y roles. |
| `branch-hub`, `highlights` 5 | Tested on every pull request with GitHub Actions: unit tests, Testcontainers integration tests on PostgreSQL, Vitest for the SPA, and Playwright end-to-end tests on the running app. CodeQL scans the code. | Probada en cada pull request con GitHub Actions: pruebas unitarias, de integración con Testcontainers sobre PostgreSQL, Vitest en la SPA y Playwright de punta a punta sobre la app en ejecución. CodeQL analiza el código. |
| `branch-hub`, `alts` 1 | Branch Hub sign-in page, with a route-map drawing and a card with the public demo account. | Página de inicio de sesión de Branch Hub, con el dibujo de un mapa de rutas y una tarjeta con la cuenta pública de la demo. |
| `event-bank`, `highlights` 5 | Tested on every pull request with GitHub Actions: Testcontainers on real PostgreSQL, an ArchUnit test that keeps the business code free of the API and the infrastructure, and a Postman run against both services and Kafka. CodeQL scans the code. | Probado en cada pull request con GitHub Actions: Testcontainers sobre PostgreSQL real, una prueba de ArchUnit que mantiene el código de negocio libre de la API y la infraestructura, y una ejecución de Postman contra ambos servicios y Kafka. CodeQL analiza el código. |

### Screenshot

`src/assets/images/code/branch-hub/login.webp` is replaced, with the same name and size.

- Source: `https://code-branchhub.jotaeme.dev/`, without signing in, in English and with the light theme.
- Size: 1440 × 900 at 1x density, WebP, quality 80.
- Tool: headless Google Chrome. A trial on 2026-12-30 gave a correct image with the "Try the demo" card.

### CV entries

Only the end of each description changes, in `cv/vigente/*.md` of the branding repo.

| Entry | English | Spanish |
| ----- | ------- | ------- |
| `branch-hub` | Spring Boot (Gradle) and Angular app with Clean Architecture, JWT security, Kafka with transactional outbox, tests with JUnit, Mockito, and Testcontainers, monitoring with Prometheus and Grafana, and CI with GitHub Actions. | aplicación Spring Boot (Gradle) y Angular con Clean Architecture, seguridad JWT, Kafka con transactional outbox, pruebas con JUnit, Mockito y Testcontainers, monitoreo con Prometheus y Grafana, y CI con GitHub Actions. |
| `event-bank` | two event-driven banking microservices with Spring Boot, REST, JPA/Hibernate, Kafka (transactional outbox and dead-letter topic), PostgreSQL, Flyway, Testcontainers, Maven, Docker, and CI with GitHub Actions. | dos microservicios bancarios orientados a eventos con Spring Boot, REST, JPA/Hibernate, Kafka (transactional outbox y dead-letter topic), PostgreSQL, Flyway, Testcontainers, Maven, Docker y CI con GitHub Actions. |

## Implementation plan

1. **Link kind.** Add `release` to the type in `content.ts` and to the labels in `i18n.ts`. Run `npm run build`. The site does not change.
2. **Screenshot.** Capture the login page, convert it with the `sharp` that Astro already installs, and replace `login.webp`. In the same step, update `alts` 1 in both languages. The owner approves the image.
3. **Cards.** Update the summary, highlights, stack and links in `code.json`. Run `npm run dev` and review `/code/` and `/es/code/`.
4. **CVs, in the branding repo.** Check that its working tree is clean, and create the branch `cv-ci-github-actions` from `main` (`b514874` or later). Edit the two `.md` files. Generate the `.docx` and HTML files with `scripts/build-cv.js`, with the `docx` package installed in a temporary folder. Print the PDFs with headless Google Chrome, delete the HTML files, and copy the PDFs to `sitio/cv/`. The owner reviews both PDFs before step 5.
5. **CVs, in this repo.** Copy the two PDFs from `../PersonalBranding/sitio/cv/` to `public/cv/`. The file names do not change.

Commits, pushes and pull requests in both repos wait for the owner's request.

## Acceptance criteria

**Cards**

- [x] A search for `Angular 21` in `src/` and `dist/` finds nothing.
- [x] The summary, highlights, stack and `alt` texts of both cards match this spec in both languages, and each card has five highlights.
- [x] The `branch-hub` card shows six buttons in this order: "Live demo", "Source code", "API docs", "Grafana", "Architecture" and "Latest release" (in ES, the last two are "Arquitectura" and "Última versión").
- [x] The `event-bank` card shows three buttons: "Source code", "Architecture" and "Latest release".
- [x] The three new links open in a new tab and return 200.
- [x] The `event-bank` note still says that there is no public demo.

**Screenshot**

- [x] `login.webp` is 1440 × 900 and shows the "Try the demo" card.
- [x] The other five files in `src/assets/images/code/` have not changed.

**CVs**

- [x] `pdftotext` on both PDFs in `public/cv/` finds `GitHub Actions` in the two entries.
- [x] Apart from those two entries, the text of each PDF is the same as before. Each PDF still has 2 pages, the brand fonts and no phone number.
- [x] `diff -r ../PersonalBranding/sitio/cv public/cv` prints nothing, and `cv/vigente/` holds the same PDFs.

**Whole site**

- [x] `npm run build` finishes without errors or warnings, and `package.json` has not changed.
- [x] `/code/` and `/es/code/` have no horizontal overflow at 320, 820 and 1440 px, and the browser console shows no errors.

## Decisions

**Taken by the owner on 2026-12-30**

- **Yes:** CI goes inside the test highlight, plus `GitHub Actions` in the stack. **No:** a sixth highlight, which makes the cards longer. **No:** only the stack, which does not say what CI checks.
- **Yes:** rewrite the security highlight with the strongest points. Account lockout and the audit log leave the card, but they are still in the project. **No:** split it in two.
- **Yes:** replace only the login screenshot. It shows the email and password of the demo account, which are already public on that page.
- **Yes:** an "Architecture" button on `branch-hub`, like the one on `event-bank`.
- **Yes:** a button to the latest release on both cards.
- **Yes:** the CVs in this spec, with changes in two repos. The recommendation was to leave them, because their text is still correct.

**Defaults set in this spec, to check in review**

- "banch" in the request means `branch-hub`.
- The release button points to `/releases/latest` and shows no version number, so it does not go out of date with each release.
- The label is "Latest release" / "Última versión".
- The CVs name GitHub Actions, but not CodeQL or the Angular version.
- No change to `CACHE` in `public/sw.js`, for the same reason as in SPEC 09.

## Risks

| Risk | Mitigation |
| ---- | ---------- |
| The demo password changes, and the screenshot shows an old one | Capture the login page again when it changes. The demo page always shows the current one. |
| Six buttons take three or more rows on a phone | The row already wraps. The check at 320 px covers it. |
| The longer entries move lines between the CV pages | Compare the old and new PDFs page by page. The second page has free space, and the owner approves them in step 4. |
| The versions on the cards go out of date again | Only major versions appear on the cards. Check them when a project publishes a release. |

## What is **not** in this spec

- New screenshots other than the login page.
- New skills in Stack, the marquee or the CVs.
- A public demo of `event-bank`.
- Versions or releases read from GitHub automatically.

Each one, if it lands, goes in its own spec.
