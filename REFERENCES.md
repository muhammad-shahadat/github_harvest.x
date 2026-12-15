# Harvest.x References

> Part of the project report in `docs/project-report/`. The main report cites these entries by number, for example [3]. Style: IEEE.

## 1. Rules used for this list

1. Only technologies, services and tools that **Harvest.x actually uses** are listed. The use is shown in the column "Used in Harvest.x" of section 4 and in `client/package.json`, `supabase/tests/package.json` and the migrations.
2. Official documentation is preferred. No book, article or paper is listed, because none was shown to have been used.
3. No reference is invented. The owner can add university-required sources (for example a software engineering textbook) after reading them.
4. **Link status.** Four links were opened on 7 December 2026 while preparing this list and were confirmed to be the official pages (marked "opened" below). The other links are the official documentation addresses of the same projects, but they were **not re-opened** for this report. Each link should be opened once and its access date written in before submission (see REPORT-CHECKLIST.md).
5. The year of an online document is shown as "n.d." (no date) because documentation pages are updated continuously.

## 2. Technical references (IEEE)

### 2.1 Front end

[1] React, "React documentation." [Online]. Available: https://react.dev/ (used: React 19, `client/package.json`)

[2] VoidZero Inc. and Vite contributors, "Getting Started," *Vite*. [Online]. Available: https://vite.dev/guide/ (used: Vite 8 and `@vitejs/plugin-react`) **Link opened 7 Dec 2026.**

[3] React Router, "React Router Official Documentation." [Online]. Available: https://reactrouter.com/ (used: `react-router-dom` 7) **Link opened 7 Dec 2026.**

[4] i18next, "react-i18next documentation." [Online]. Available: https://react.i18next.com/ (this address redirects to the i18next site; used: `react-i18next` 18 and `i18next` 27, Bangla and English) **Link opened 7 Dec 2026.**

### 2.2 Supabase and database

[5] Supabase, "Supabase documentation." [Online]. Available: https://supabase.com/docs

[6] Supabase, "JavaScript client library reference (`supabase-js`)." [Online]. Available: https://supabase.com/docs/reference/javascript/introduction (used: `@supabase/supabase-js` 2, including `supabase.rpc`)

[7] Supabase, "Row Level Security," *Supabase Docs*. [Online]. Available: https://supabase.com/docs/guides/database/postgres/row-level-security (used: RLS enabled on every table with no policies) **Link opened 7 Dec 2026.**

[8] Supabase, "Auth." [Online]. Available: https://supabase.com/docs/guides/auth (used: e-mail with password, Google sign-in)

[9] Supabase, "Storage." [Online]. Available: https://supabase.com/docs/guides/storage (used: four buckets, signed URLs)

[10] Supabase, "Realtime." [Online]. Available: https://supabase.com/docs/guides/realtime (used: chat)

[11] Supabase, "Vault." [Online]. Available: https://supabase.com/docs/guides/database/vault (used: key for pgcrypto encryption)

[12] PostgREST, "PostgREST documentation." [Online]. Available: https://docs.postgrest.org/ (the layer through which Supabase exposes database functions as remote procedure calls)

[13] PostgreSQL Global Development Group, "PostgreSQL 16 Documentation." [Online]. Available: https://www.postgresql.org/docs/16/

[14] PostgreSQL Global Development Group, "PL/pgSQL: SQL Procedural Language," in *PostgreSQL 16 Documentation*. [Online]. Available: https://www.postgresql.org/docs/16/plpgsql.html

[15] PostgreSQL Global Development Group, "Explicit Locking," in *PostgreSQL 16 Documentation*. [Online]. Available: https://www.postgresql.org/docs/16/explicit-locking.html (used: `SELECT ... FOR UPDATE`)

[16] PostgreSQL Global Development Group, "pgcrypto: cryptographic functions," in *PostgreSQL 16 Documentation*. [Online]. Available: https://www.postgresql.org/docs/16/pgcrypto.html (used: AES-256 symmetric encryption and HMAC)

### 2.3 Identity, testing, deployment and documentation tools

[17] Google, "Google Identity." [Online]. Available: https://developers.google.com/identity (used: Google sign-in through Supabase Auth; the provider must be enabled by the owner)

[18] OpenJS Foundation, "Jest: Getting Started." [Online]. Available: https://jestjs.io/docs/getting-started (used: Jest 30 for the database tests)

[19] node-postgres, "node-postgres (`pg`) documentation." [Online]. Available: https://node-postgres.com/ (used: `pg` 8, the test driver)

[20] GitHub, "GitHub Pages documentation," *GitHub Docs*. [Online]. Available: https://docs.github.com/en/pages (used: hosting of the built site)

[21] Git, "Git documentation." [Online]. Available: https://git-scm.com/doc (used: version control)

[22] Mermaid, "Mermaid documentation." [Online]. Available: https://mermaid.js.org/ (used: diagram source in DIAGRAMS.md; checked with Mermaid 12)

### 2.4 AI tool

[23] Anthropic, "Claude Code documentation." [Online]. Available: https://docs.claude.com/en/docs/claude-code/overview (AI coding assistant used during development; see Chapter 9)

## 3. Project documents cited in the report

These are files of the Harvest.x repository, cited as project sources and not as external references.

| Key | Document | Content |
|---|---|---|
| [P1] | `FRS.md` | Functional requirements FR-1 to FR-42, clarifications C1 to C11, change log |
| [P2] | `DECISIONS.md` | Decision log, rows 1 to 50 (requirement changes and reasons) |
| [P3] | `CLAUDE.md` | Standing rules for the AI assistant: stack, database, security, tests, design, status |
| [P4] | `HANDOFF.md` | Hand-over notes: how the AI workflow was organised; status (partly out of date, see REPORT-CHECKLIST.md) |
| [P5] | `README.md` | Overview and run instructions |
| [P6] | `supabase/migrations/001` to `016` | SQL source of the database and API |
| [P7] | `client/src/api.js`, `client/src/App.jsx` | Route table and page routes |
| [P8] | `supabase/tests/` | Test source (12 suites, 334 tests) |
| [P9] | Capstone project proposal (uploaded file "HarvestX: Software Engineering Design Capstone Project Proposal") | Team, problem statement, objectives, modules, original technology plan |

## 4. Where each technology is used

| Technology | Version (from package files) | Used in Harvest.x | Reference |
|---|---|---|---|
| React | ^19.3.1 | Single-page user interface | [1] |
| Vite | ^8.3.8 | Build tool and development server | [2] |
| React Router (`react-router-dom`) | ^7.18.6 | Page routes | [3] |
| react-i18next and i18next | ^18.0.2 and ^27.2.1 | Bangla (default) and English text | [4] |
| Supabase platform | hosted service | Database host, Auth, Storage, Realtime, Vault | [5] to [11] |
| `@supabase/supabase-js` | ^2.119.2 | Browser client; `supabase.rpc` | [6] |
| PostgREST | part of Supabase | Exposes `public` functions as RPC | [12] |
| PostgreSQL | 16 locally for tests; the live version is managed by Supabase (not re-checked) | All data, rules and API functions | [13], [14], [15] |
| pgcrypto | PostgreSQL extension | Encryption of card and payout numbers | [16] |
| Google sign-in | via Supabase Auth | Login and staff promotion | [17] |
| Jest and `pg` | ^30.0.0 and ^8.13.0 | 334 database tests | [18], [19] |
| GitHub Pages | hosted service | Public live site | [20] |
| Git and GitHub | - | Version control | [21] |
| Mermaid | 12 (checker) | Diagram source | [22] |
| Claude Code | - | AI-assisted development | [23] |

## 5. Citation use in the main report

The main report uses the numbers above in square brackets. A reader can check what a number means in this file. Section 2 gives the full IEEE entry; the text in brackets after an address only states what the entry supports in Harvest.x.
