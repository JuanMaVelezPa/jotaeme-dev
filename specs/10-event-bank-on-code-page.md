# SPEC 10 — Event Bank on the Code page

> **Status:** Implemented
> **Depends on:** SPEC 07 (Implemented), SPEC 09 (Implemented); `event-bank` SPEC 01 (Implemented, in its own repo)
> **Date:** 2026-12-29
> **Objective:** Publish `event-bank` as the second card on `/code`, and replace its old name on the site, in this repo and in the downloadable CVs.

## Why this spec exists

The repo listed here as `<company>-microservicios` is now [`event-bank`](https://github.com/JuanMaVelezPa/event-bank). It was renamed, translated to English, fixed and documented on 2026-12-28, and it is public. The site still shows the old name in the Projects menu with a `Soon` tag.

`<company>` stands for the company behind the original technical test. `event-bank` removed that name from its files, and this spec does the same here.

Two facts shape the work:

- **There is no public demo.** The API has no authentication, so its README says not to publish it. `/code` says today that every project has a demo, and that stops being true.
- **The CVs use old names.** Both PDFs link to `<company>-microservicios` and to `spring-web`, which is now `branch-hub`. GitHub redirects the old links, so they still work. The PDFs are generated in the branding repo (`../PersonalBranding`).

## Scope

**In:**

- **Card:** `event-bank` becomes `active` in `code.json`, with summary, highlights, stack, links, note and two screenshots, in both languages.
- **Link kind:** a new `architecture` kind, with its label in both languages.
- **Site copy:** the `/code` intro and meta description, and the Code tile on the home page.
- **Old name in this repo:** `<company>-microservicios` in SPEC 05, 07 and 08.
- **CVs, in the branding repo:** the `event-bank` and `branch-hub` entries in both languages, the regenerated `.docx` and PDF files, and their copy to `public/cv/`.

**Out of scope (for future specs):**

- A public demo of `event-bank`, its subdomain and its authentication.
- Any change in the `event-bank` repo.
- The other files of the branding repo that use the old names (`branding/github.md`, `deuda-tecnica.md`, `cv/fuentes/`), and the README of the GitHub profile, which still links to both old names.
- Changes to the skills in `site.json`, `es.json` and `en.json`.
- Rewriting the git history of any repo.
- Changes to the card layout or to the `branch-hub` card.

## Data model

One new value in `Project.links` (`src/lib/content.ts`):

```ts
links?: { kind: 'live' | 'repo' | 'docs' | 'metrics' | 'architecture'; href: string }[];
```

Labels in `src/lib/i18n.ts`, under `project.links`: `architecture: 'Architecture'` (EN) and `architecture: 'Arquitectura'` (ES).

The `event-bank` entry replaces the old one in `src/content/code.json`:

```json
{
	"id": "event-bank",
	"order": 2,
	"status": "active",
	"stack": [
		"Java 25",
		"Spring Boot 4",
		"PostgreSQL",
		"Kafka",
		"Flyway",
		"Testcontainers",
		"ArchUnit",
		"Prometheus",
		"Grafana",
		"Docker Compose"
	],
	"links": [
		{ "kind": "repo", "href": "https://github.com/JuanMaVelezPa/event-bank" },
		{ "kind": "architecture", "href": "https://github.com/JuanMaVelezPa/event-bank/blob/main/docs/architecture.md" }
	],
	"images": [
		"code/event-bank/grafana.webp",
		"code/event-bank/swagger-account-service.webp"
	]
}
```

### Card text

| Field | English | Spanish |
| ----- | ------- | ------- |
| `title` | event-bank | event-bank |
| `summary` | Two event-driven banking microservices for customers, accounts, transactions, and statements: Spring Boot 4 on Java 25 and Kafka. | Dos microservicios bancarios orientados a eventos para clientes, cuentas, movimientos y extractos: Spring Boot 4 con Java 25 y Kafka. |
| `highlights` 1 | The services never call each other: the accounts service keeps its own copy of the customers, updated through Kafka. | Los servicios nunca se llaman entre sí: el de cuentas mantiene su propia copia de los clientes, actualizada por Kafka. |
| `highlights` 2 | No lost updates: each transaction locks its account row. A test sends 200 deposits, 20 at a time, and checks that every one counts. | Sin actualizaciones perdidas: cada movimiento bloquea la fila de su cuenta. Una prueba envía 200 depósitos, 20 a la vez, y verifica que todos cuenten. |
| `highlights` 3 | A transactional outbox: a customer change and its event are saved in the same database transaction. | Outbox transaccional: el cambio de un cliente y su evento se guardan en la misma transacción de base de datos. |
| `highlights` 4 | An idempotent consumer with 3 retries and a dead-letter topic, so a bad event does not block the rest. | Consumidor idempotente con 3 reintentos y dead-letter topic, para que un evento con error no bloquee a los demás. |
| `highlights` 5 | Tests on real PostgreSQL with Testcontainers, and an ArchUnit test that fails the build if the business code imports the API or the infrastructure. | Pruebas sobre PostgreSQL real con Testcontainers, y una prueba de ArchUnit que rompe el build si el código de negocio importa la API o la infraestructura. |
| `note` | No public demo: the API has no authentication. It runs on your machine with Docker Compose and includes sample data. | Sin demo pública: la API no tiene autenticación. Se ejecuta en tu equipo con Docker Compose e incluye datos de ejemplo. |
| `alts` 1 | Grafana dashboard with customer operations, outbox events, transactions, and rejections for insufficient funds. | Dashboard de Grafana con operaciones de clientes, eventos del outbox, movimientos y rechazos por fondos insuficientes. |
| `alts` 2 | Swagger UI of the accounts service, with the report and transaction endpoints. | Swagger UI del servicio de cuentas, con los endpoints de reportes y movimientos. |

### Site copy

| Place | English | Spanish |
| ----- | ------- | ------- |
| `i18n.ts`, `code.intro` | Backend projects built like production systems, with the code and the technical decisions on GitHub. | Proyectos backend hechos como en producción, con el código y las decisiones técnicas en GitHub. |
| `i18n.ts`, `code.meta.description` | Backend projects by Juan Manuel Vélez Parra with Java 25, Spring Boot 4, and Kafka: Branch Hub, with a public demo, and the Event Bank microservices. | Proyectos backend de Juan Manuel Vélez Parra con Java 25, Spring Boot 4 y Kafka: Branch Hub, con demo pública, y los microservicios de Event Bank. |
| `copy.json`, `code` tile | Backend projects with Java and Spring Boot: Branch Hub, with a public demo, and Event Bank, microservices with Kafka. | Proyectos backend con Java y Spring Boot: Branch Hub, con demo pública, y Event Bank, microservicios con Kafka. |

### Screenshots

Both come from `../event-bank/docs/images/` and become WebP files of 1440 × 688, quality 80, in `src/assets/images/code/event-bank/`. The same size keeps the two columns aligned. This was tried on 2026-12-29: the files weigh 43 KB and 31 KB, and the text is readable at full size.

| File | Source | Crop |
| ---- | ------ | ---- |
| `grafana.webp` | `grafana-dashboard.png` (2160 × 1032) | None |
| `swagger-account-service.webp` | `swagger-account-service.png` (1800 × 1844) | 1800 × 860 from `left: 0, top: 984`: reports and transactions |

### CV entries

Only the name, the link and the description of these two entries change, in `cv/vigente/*.md` of the branding repo.

| Entry | English | Spanish |
| ----- | ------- | ------- |
| `branch-hub`, link `https://github.com/JuanMaVelezPa/branch-hub` | The current `spring-web` description, unchanged. | The current `spring-web` description, unchanged. |
| `event-bank`, link `https://github.com/JuanMaVelezPa/event-bank` | two event-driven banking microservices with Spring Boot, REST, JPA/Hibernate, Kafka (transactional outbox and dead-letter topic), PostgreSQL, Flyway, Testcontainers, Maven, and Docker. | dos microservicios bancarios orientados a eventos con Spring Boot, REST, JPA/Hibernate, Kafka (transactional outbox y dead-letter topic), PostgreSQL, Flyway, Testcontainers, Maven y Docker. |

## Implementation plan

1. **Link kind.** Add `architecture` to the type in `content.ts` and to the labels in `i18n.ts`. Run `npm run build`. The site does not change.
2. **Screenshots.** Create the two WebP files with `sharp`, which Astro already installs. Do not add a dependency or a script to the repo.
3. **Card and copy.** Replace the old entry in `code.json`, and update `i18n.ts` and `copy.json`, in one step, so `/code` never promises a demo that does not exist. Run `npm run dev` and review `/code/` and `/es/code/`.
4. **Old name in the specs.** In SPEC 05, 07 and 08, replace the old repo name with `<company>-microservicios`. Change nothing else in them.
5. **CVs, in the branding repo.** Check that its working tree is clean, and create the branch `cv-event-bank-branch-hub` from the commit that holds its SPEC 06 (`a2538e5` or later). Edit the two `.md` files. Generate the `.docx` and HTML files with `scripts/build-cv.js`, with the `docx` package installed in a temporary folder. Print the PDFs with headless Google Chrome, delete the HTML files, and copy the PDFs to `sitio/cv/`. The owner reviews both PDFs before step 6.
6. **CVs, in this repo.** Copy the two PDFs from `../PersonalBranding/sitio/cv/` to `public/cv/`. The file names do not change.

Commits, pushes and pull requests in both repos wait for the owner's request.

## Acceptance criteria

**Card**

- [x] `/code/` and `/es/code/` show two cards, `branch-hub` first and `event-bank` second.
- [x] The `event-bank` card shows two buttons, "Source code" and "Architecture" ("Código fuente" and "Arquitectura" in ES). Both open in a new tab and return 200.
- [x] The card has no "Live demo" button, and its note says there is no public demo.
- [x] The two screenshots have the same height, `srcset`, and the `alt` text of this spec. A click opens the 1440 × 688 file.
- [x] The `branch-hub` card has not changed.

**Menu and copy**

- [x] In the Projects menu, `event-bank` links to `/code/` (`/es/code/` in ES) and has no `Soon` tag.
- [x] The intro and meta description of `/code`, and the Code tile on the home page, match the tables of this spec in both languages.

**Old name**

- [x] A case-insensitive search for the company name in the tracked text files of this repo, and in `dist/`, finds nothing.
- [x] `git diff` of SPEC 05, 07 and 08 shows only the name replacement.

**CVs**

- [x] `pdftotext` on both PDFs in `public/cv/` finds `event-bank` and `branch-hub`, and does not find `spring-web` or the company name.
- [x] The links of both entries inside the PDFs point to the new URLs.
- [x] Apart from those two entries, the text of each PDF is the same as before. Each PDF still has 2 pages, the brand fonts and no phone number.
- [x] `diff -r ../PersonalBranding/sitio/cv public/cv` prints nothing, and `cv/vigente/` holds the same PDFs.

**Whole site**

- [x] `npm run build` finishes without errors or warnings, and `package.json` has not changed.
- [x] `/code/` and `/es/code/` have no horizontal overflow at 320, 820 and 1440 px, and the browser console shows no errors.

## Decisions

**Taken by the owner on 2026-12-29**

- **Yes:** publish the card now, without a demo. **No:** keep it as `Soon` until a demo exists. The code, the tests and the documentation are ready to show.
- **Yes:** Grafana and one Swagger screenshot. **No:** the three images, which leave a gap in the two-column grid. **No:** Grafana alone, which does not show the API.
- **Yes:** an "Architecture" button to `docs/architecture.md`. It gives a technical reader something to open when there is no demo.
- **Yes:** replace the company name with `<company>` in the old specs, as `event-bank` did. **No:** leave them as a historical record.
- **Yes:** the CVs in this spec, with changes in two repos. The recommendation was a separate spec in the branding repo.

**Defaults set in this spec, to check in review**

- `branch-hub` stays first, because it has a live demo.
- `architecture` is a new kind, instead of reusing `docs`, whose label is "API docs".
- The card does not mention the technical test. The `event-bank` README already explains the origin.
- The `branch-hub` description in the CVs stays as it is. Only the name and the link are out of date.
- No change to `CACHE` in `public/sw.js`, for the same reason as in SPEC 09.

## Risks

| Risk | Mitigation |
| ---- | ---------- |
| The old commits of this public repo, and the old PDFs in them, still name the company | Accepted with the decision not to rewrite the history. |
| The CVs were printed on another machine, and Chrome on Linux may break lines or pages differently | Compare the old and new PDFs page by page. The owner approves them in step 5. |
| The longer `event-bank` entry pushes a CV to a third page | Shorten that description, and record the final text in this spec. |
| The architecture link breaks if the file moves in `event-bank` | It points to `main`. Update the link here if the file moves. |

## What is **not** in this spec

- A public demo of `event-bank` or its authentication.
- The GitHub profile README and the other branding files with the old names.
- New skills in Stack or the marquee.
- A rewritten git history.

Each one, if it lands, goes in its own spec.
