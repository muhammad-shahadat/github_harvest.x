# Harvest.x AI Prompt History

> Part of the project report in `docs/project-report/`. Main report: [PROJECT-REPORT.md](PROJECT-REPORT.md), Chapter 9.

## 1. Purpose and honesty statement

This document records how generative AI was used to build Harvest.x and which prompts could be recovered. It follows one strict rule: **a prompt is called ORIGINAL only if its exact text exists in a file or in a conversation record that was available when this report was written.** Everything else is labelled RECONSTRUCTED or UNAVAILABLE. No prompt text has been invented and presented as the original.

### 1.1 Labels

| Label | Meaning |
|---|---|
| **ORIGINAL** | The exact wording is available (in the repository, in an uploaded file, or in the conversation record used for this report). It is quoted without change. |
| **RECONSTRUCTED** | The exact wording is not available. The entry describes what the prompt asked for, rebuilt from evidence (commit messages, `DECISIONS.md`, `HANDOFF.md`, the code that resulted). The reconstructed text is a **summary of intent, not a quotation**. |
| **UNAVAILABLE** | A prompt (or a whole conversation) is known or likely to have existed, but nothing about its wording could be recovered. Only the purpose is stated. |

### 1.2 Limits of the available history

1. **No chat export exists in the repository.** The repository contains no saved prompts or transcripts. The files `CLAUDE.md`, `HANDOFF.md`, `DECISIONS.md` and `FRS.md` record the *results* of AI-assisted work and some standing instructions, not the conversations.
2. **Two kinds of AI sessions were used, and only a small part of either is accessible.** According to `HANDOFF.md`, the owner used (a) a separate AI chat that acts as "senior software architect and mentor" and writes specification files and prompts, and (b) Claude Code in VS Code, into which those prompts were pasted. The transcripts of both were **not available** for this report. The current session (Claude with the project attached) was resumed from a summary, so only a part of its earlier messages is quoted word for word.
3. **Dates.** A date is given only when a file, a commit or an upload time shows it. Otherwise the entry says "date not recorded".
4. **Language.** The owner usually writes in "Banglish" (Bangla in Latin letters). Those messages are quoted unchanged, because translating them would change the original wording.
5. The exact number of prompts used over the whole project is **not known** and no figure is claimed.

## 2. How AI was used in the project (workflow)

The workflow is documented by the owner in `HANDOFF.md` (section 0 and section 6) and by the commit history.

| Step | Who | What happens | Evidence |
|---|---|---|---|
| 1 | Owner | Writes the project proposal and the requirement list (team of four students; modules are split between the members). | Project proposal (uploaded file), `FRS.md` |
| 2 | Architect AI chat | Reads `HANDOFF.md` and `FRS.md`, explains in simple Banglish, and writes one specification file per module and a ready prompt for Claude Code. It does **not** write application code. | `HANDOFF.md` sections 0 and 6 |
| 3 | Owner | Pastes the prompt into Claude Code in VS Code. | `HANDOFF.md` section 0 |
| 4 | Claude Code | Reads `CLAUDE.md`, `FRS.md` and the spec; writes the SQL migration, the React pages, the translations and the tests; runs the local tests; reports. | `CLAUDE.md` ("Working style"), commit messages |
| 5 | Owner | Approves before the migration is applied to the live Supabase project (a plan-and-wait step is written into the Module 8 + 9 prompt) and tests the module by hand. | Module 8 + 9 prompt; `HANDOFF.md` ("ask me which module I finished testing") |
| 6 | Claude Code | Applies the migration with the Supabase connector after approval, runs the security advisor, publishes the site, updates `CLAUDE.md`, `README.md` and `DECISIONS.md`. | `CLAUDE.md`, `DECISIONS.md` rows 43-50 |

`CLAUDE.md` is itself a standing instruction file for the AI tool. It fixes the stack, the database rules, the security rules, the design rules and the working style, so that every prompt starts from the same rules.

## 3. Prompt registry

IDs are for this report only. The order is by project phase.

| ID | Phase | Date | Label | Short description | Source |
|---|---|---|---|---|---|
| P-01 | Planning | not recorded | UNAVAILABLE | Conversation(s) in which the idea, scope and module split were discussed with an AI. | none |
| P-02 | Requirements | not recorded | UNAVAILABLE | Prompt(s) that turned the proposal into `FRS.md` (42 requirements, 13 modules, clarifications C1-C11, change log). Result exists, wording does not. | `FRS.md` (result only) |
| P-03 | Requirements | before 19 Nov 2026 | ORIGINAL (document, not a prompt) | The team's project proposal. It is the input document of the requirement work. Whether and how it was pasted into an AI chat is **not recorded**. | uploaded proposal file |
| P-04 | Process | not recorded | ORIGINAL | The message the owner pastes into a new architect chat. | `HANDOFF.md` section 0 |
| P-05 | Process | not recorded | ORIGINAL | The definition of what the architect chat must produce for every module (the shape of the module prompts). | `HANDOFF.md` section 6 |
| P-06 | Process | 19 Nov 2026 onward | ORIGINAL (standing instructions) | `CLAUDE.md`: the rules every Claude Code run must follow. Quoted in the repository; it was updated as modules were completed (status section). | `CLAUDE.md` |
| P-07 | Design / database | not recorded | UNAVAILABLE | Prompts for the first database design and the first stack (Express, PostgreSQL on Neon, later Supabase Postgres). Result: migrations 001-003, `DECISIONS.md` rows 12-13. | migrations, `DECISIONS.md` |
| P-08 | Implementation | 19-20 Nov 2026 | RECONSTRUCTED | Module 1 (FR-1 to FR-4) and Modules 2 + 3 (FR-5 to FR-12, FR-33/34). See 5.1. | commits `00ba502`, `d96385a` |
| P-09 | Implementation | 20 Nov 2026 | RECONSTRUCTED | Redesign of the website (river teal and jute gold design system, landing, home). See 5.2. | commit `3c0120e` |
| P-10 | Implementation / deployment | 20 Nov 2026 | RECONSTRUCTED | Publish on GitHub Pages (workflow, then branch deploy from the repository root). See 5.3. | commits `3464d4c`, `3473c38`, `237686f`, `2f3d546` |
| P-11 | Architecture change | 20 Nov 2026 | RECONSTRUCTED | Move to a Supabase-only backend (phases 1-3, migrations 004-009, client talks to Supabase directly, Express and Render removed). `DECISIONS.md` rows 22-25. See 5.4. | commits `811a20c`, `e514b4d`, `12f456f`, `80ae608`, `4e959e6` |
| P-12 | Implementation | 20 Nov 2026 | RECONSTRUCTED | E-mail and password login, demo data script, admin dashboard, upazila seed (493), dedicated `/admin/login`. See 5.5. | commits `c64de49`, `63fd66c`, `06fa670`, `874d6bd`, `528afc4` |
| P-13 | UI | 21 Nov 2026 | RECONSTRUCTED | One shared UI pass over all pages, phone layout, empty and loading states. See 5.6. | commits `77dde61` to `f4c1c73` |
| P-14 | Implementation | 24 Nov 2026 | RECONSTRUCTED | Sign-in management (Google shown only when enabled, duplicate e-mail check, password reset, banned notice). See 5.7. | commits `1be44c6`, `ed9fa06` |
| P-15 | Implementation | 24 Nov 2026 | RECONSTRUCTED | Module 4 chat (migration 012, 37 new tests), chat UI, admin reports. See 5.8. | commits `c5a4c33`, `cd93e75`, `800eac9` |
| P-16 | Implementation | 24 Nov 2026 | RECONSTRUCTED | Buyer verification document and sign-up role choice (migration 013, 11 new tests). See 5.9. | commits `e89a445`, `78b0365` |
| P-17 | Implementation | 2 Dec 2026 | RECONSTRUCTED | Module 6 orders (migration 014) and its frontend. See 5.10. | commits `18abea9`, `f9f6cd0` |
| P-18 | Implementation | 2 Dec 2026 | RECONSTRUCTED | Module 7 mock payment, receipt, commission and refunds (migration 015). See 5.11. | commit `09fe64f` |
| P-19 | Implementation | 2 Dec 2026 | **ORIGINAL** | Modules 8 + 9 prompt (delivery with own vehicles, pickup record, complaints, farmer payouts, income). Quoted in full in section 7. | uploaded prompt file |
| P-20 | Deployment | 2 Dec 2026 | ORIGINAL (approval) | The owner's one-word approval ("ok") to apply migration 016 and continue with the live steps. | conversation record |
| P-21 | Support / clarification | date not recorded | ORIGINAL | Owner messages in Banglish about connecting GitHub and Supabase, re-running a step, deferring search improvement and custom SMTP, and asking what Module 5 contains. Quoted in section 6. | conversation record |
| P-22 | Documentation | date not recorded | ORIGINAL (Banglish) | Request to split the project into two parts and produce two downloadable English documents with the prompts used. Quoted in section 6. | conversation record |
| P-23 | Documentation | 7 Dec 2026 | **ORIGINAL** | The "MASTER TASK" prompt that requested this complete academic report. First line quoted in section 8; the whole text is the uploaded file. | uploaded prompt file |
| P-24 | Implementation (Module 4, chat) | 24 Nov 2026 | **ORIGINAL (fragment)** | The owner's request for chat, as quoted in `DECISIONS.md` row 32. Only this quoted sentence is available, not the whole prompt. Quoted in section 6.1. | `DECISIONS.md` row 32 |
| P-25 | Implementation (buyer and seller verification) | 24 Nov 2026 | **ORIGINAL (fragment)** | The owner's request for document upload at sign-up, as quoted in `DECISIONS.md` row 33. Quoted in section 6.1. | `DECISIONS.md` row 33 |

Count of the registry: ORIGINAL (verbatim wording available) = P-04, P-05, P-06, P-19, P-20, P-21 (four messages), P-22, P-23, plus the two quoted fragments P-24 and P-25 (P-03 is a document, not a prompt); RECONSTRUCTED = P-08 to P-18 (11 entries); UNAVAILABLE = P-01, P-02, P-07.

## 4. Prompt standard used in the original prompts

The only complete module prompt that survives (P-19) shows the owner's prompt pattern. It is recorded here because it explains why the AI output was controlled and checkable.

| Element | How it appears in P-19 |
|---|---|
| Scope in one line, with the FR ids and the decision rows | First line: "Module 8 + 9 together ... (FRS FR-26 to FR-32, DECISIONS #37-42, CLAUDE.md rules apply). Migration 016. Do NOT edit 014 or 015." |
| Context and business rules | "CONTEXT" block: own vehicles, no outside courier, mock payment, manual payout, who may do which action |
| Numbered requirements | "NEW ORDER FLOW", "MODULE 8", "MODULE 9", "INCOME VIEW" |
| Technical rules repeated every time | "RULES (same as always)": raw SQL, `SECURITY DEFINER`, `SET search_path = ''`, RLS without policies, grants, 404 for foreign rows, new error codes in both language files |
| Concurrency requirements | "Lock order: order row first, then payment row, then payout row ... tested with Promise.all" |
| Test requirement and regression guard | "all 279 old tests must still pass (explain any old test you must change)" |
| Order of work | "local tests -> apply migration with the one-line summary first -> security advisor -> rolled-back live smoke test -> publish -> report in Banglish" |
| Scope control | "DO NOT BUILD: real payment gateway, ... multi-order trucks (Module 5 ...)" |
| Human gate | "FIRST: give me a SHORT plan ... and WAIT for my OK before writing code." |

## 5. Reconstructed prompt entries

For each entry the **text below is a reconstruction of intent**, not a quotation. It follows the module prompt shape fixed in `HANDOFF.md` section 6 (goal and FR ids, SQL schema, endpoints, pages, edge cases, acceptance checklist, one prompt for Claude Code).

Common fields for all entries below:

- **Reconstructed prompt shape:** "Read CLAUDE.md, FRS.md and the module spec. Create the migration, the frontend pages, the translations (bn and en) and the tests. Run the tests and report."
- **Actual AI contribution (evidenced):** the files and commits named in each entry.
- **Human review (evidenced only where stated):** owner tests the module by hand and approves migrations before they go live (`HANDOFF.md`); the owner's decisions are recorded in `DECISIONS.md`.

### 5.1 P-08, Modules 1, 2, 3

- **Phase / module:** Implementation, Module 1 (FR-1 to FR-4), Modules 2 + 3 (FR-5 to FR-12, FR-33/34).
- **Objective:** accounts and roles, farmer application and review, discovery by district and upazila, listings with photos and admin review, market prices.
- **Expected output:** first migrations, an Express API at that time, React pages.
- **Actual output (evidence):** commits `00ba502` (19 Nov) and `d96385a` (20 Nov, "discovery, crop listings, photos, admin review, retail prices"); `DECISIONS.md` rows 1-11 and 14-20.
- **Notes:** the backend was later replaced (P-11).

### 5.2 P-09, website redesign

- **Objective:** a coherent look for the product.
- **Actual output:** commit `3c0120e` "Redesign the website: river teal + jute gold design system, landing, home with market-rate board". The design rules are now fixed in `CLAUDE.md` ("Design").

### 5.3 P-10, publishing on GitHub Pages

- **Objective:** free live demo.
- **Actual output:** commits `af3e44e` (Netlify/Render config), `3464d4c` (GitHub Actions workflow), `3473c38` ("Publish built site from repo root for GitHub Pages branch deploy"), `237686f` and `2f3d546` (workflow files created through the GitHub interface). Final method: `scripts/publish-pages.sh`.

### 5.4 P-11, Supabase-only backend

- **Objective:** remove the paid or sleeping server, keep the stack free.
- **Actual output:** commits `811a20c`, `e514b4d`, `12f456f`, `80ae608`, `4e959e6`; migrations 004-009; `DECISIONS.md` rows 22-25 ("Supabase-only backend ... closed tables with SECURITY DEFINER functions"). This is the largest architecture change in the project.
- **Human decision:** `DECISIONS.md` records it as a decision; the reason given is "free deployment" in the decision text.

### 5.5 P-12, manual login, demo data, admin pages

- **Actual output:** commits `c64de49`, `63fd66c`, `06fa670` (493 upazilas, `/admin` dashboard), `874d6bd` and `528afc4` (dedicated `/admin/login`). Rows 26-28.

### 5.6 P-13, UI pass

- **Actual output:** commits `77dde61`, `6db18ca`, `273f7ae`, `3d1d006`, `f4c1c73` (21 Nov). Row 29.

### 5.7 P-14, sign-in management

- **Actual output:** commit `1be44c6` and `ed9fa06` (24 Nov). Row 30 (also recorded as an open question in row 31 about how the first admin signs in).

### 5.8 P-15, Module 4 chat

- **Actual output:** migration 012, "37 new tests" (commit message `c5a4c33`), chat UI `cd93e75`, listing page fix `800eac9`. Row 32.

### 5.9 P-16, buyer verification document

- **Actual output:** migration 013 and "11 new tests" (commit `e89a445`), CSS fix `78b0365`. Row 33.

### 5.10 P-17, Module 6 orders

- **Actual output:** migration 014 (commit `18abea9`), frontend (`f9f6cd0`). Rows 34-36.

### 5.11 P-18, Module 7 payment

- **Actual output:** migration 015 (commit `09fe64f`). Rows 37-42. The payment is a mock by design.

## 6. Other original owner messages (conversation record)

These are quoted exactly as available. Their dates are not recorded in the retained context.

| ID | Original text (unchanged) | What it caused |
|---|---|---|
| P-20 | `ok` | Approval to apply migration 016 on the live Supabase project and complete the live steps (reported in `CLAUDE.md`: "migration 016 live since 2026-12-02"). |
| P-21a | `ami supabase add korsi ekhon ki korboo ? tomare ki prompt dile bujbe j ami supabase add korsi.` | The assistant explained how to start the Supabase work. |
| P-21b | `r a ami to github + supabase add korsi. kn2 tumi bolla hoy nai. er karon ki?` | A question asking why something had not been done even though GitHub and Supabase were connected. |
| P-21c | `abar chalao` | Re-run of the previous step. |
| P-21d | `search improvement ekhoni korar drkernai. custom smtp o baad rakho. r module 5 ey ki ki ase? jodi eigula thakey taile korar drker nai. r jodi onno kisu thakey taile seigula agey bolo. module 5 to already agei hour kotha.` | Search improvement and custom SMTP were **deferred**; Module 5 (aggregation) was put on hold until its design is approved. |
| P-22 | `amra j ei project ey ekhon pojonto kaj korsi setare dui vagh korboo. 2nd part ey rakhba hosse ekhon j add to cart, order, payment , delivery er kaj gula j korla ei koyakta diye ekta downloadable document banai diba sir nibe . sathe use kora prompt gulai diba sob english diye. r shuru theke jotogula kaj kora hoise tar jonne ekta smae way tey docs file diba jekhane used kora prompt gulao thakbe. mane ei duita docs file sir re dite hobe. ekhon ei duita file banaiya dao.` | Two reports were created in Claude Docs (Part 1: work from the beginning; Part 2: cart, order, payment, delivery), each with the prompts used. In Part 2, the Module 8 + 9 prompt is verbatim; the other prompts there are labelled "reconstructed". |

### 6.1 Owner requests quoted in `DECISIONS.md` (ORIGINAL fragments)

The decision log quotes two owner requests word for word. They are fragments, not complete prompts; the rest of each prompt is not available.

| ID | Quoted text (unchanged) | Where | Result |
|---|---|---|---|
| P-24 | "user, seller, plus need contact to each other like message them perfectly" | `DECISIONS.md` row 32 (24 Nov 2026) | Module 4 chat: migration 012, 37 tests, masking, block, report |
| P-25 | "seller plus others need document upload when signup and until admin verify they could not add product" | `DECISIONS.md` row 33 (24 Nov 2026) | Buyer verification document, migration 013, 11 tests |

Other rows record an owner request in the assistant's own words (no quotation marks), so they are **RECONSTRUCTED paraphrases** and not original wording: row 28 (the admin entry must not be on the public login page) and row 29 (every page should look finished, not only the home page).

## 7. P-19, Modules 8 + 9 prompt (ORIGINAL, verbatim)

- **ID:** P-19
- **Phase:** Implementation and live deployment
- **Date:** 2 December 2026 (date of the uploaded file and of commits `afe0918` and `a42929c`)
- **Module:** 8 (FR-26 to FR-30) and 9 (FR-31, FR-32)
- **Objective:** manual delivery with HarvestX's own vehicles, delivery income, inspection and complaints, and farmer payout.
- **Expected output (from the prompt):** migration 016 with new tables and functions, new pages for buyer, farmer, admin and operator, route-table entries, Bangla and English text, tests, and updated `CLAUDE.md`, `README.md`, `demo_remove.sql` and `DECISIONS.md`.
- **Actual AI contribution (evidenced):** commit `afe0918` ("Modules 8 + 9: delivery with own vehicles, pickup record, complaints, farmer payouts, income (migration 016, not applied live yet)") and `a42929c` ("Publish site with Modules 8 + 9; migration 016 is live"); `DECISIONS.md` rows 43-50; 334 tests in total after the work (`CLAUDE.md`). The prompt required the assistant to give a short plan first and wait for approval; the approval is P-20.
- **Human review (evidenced):** the plan-then-wait step; the one-line migration summary before applying; the owner's approval; the live verification described in `CLAUDE.md` (hash comparison of function bodies, security advisor, rolled-back live smoke test).
- **Prompt text (unchanged):**

> Module 8 + 9 together: manual delivery with HarvestX's OWN transport, delivery income, and farmer payout
> (FRS FR-26 to FR-32, DECISIONS #37-42, CLAUDE.md rules apply). Migration 016. Do NOT edit 014 or 015.
>
> CONTEXT
> - We deliver ourselves with our own vehicles/drivers. There is no outside courier and no real gateway.
> - HarvestX income = commission (already built) + delivery charge (NEW) (+ platform fee, stays 0).
> - Payment is MOCK (Module 7). Farmer payout is MANUAL: staff pay outside the system (bKash/Nagad/bank)
>   and RECORD it in the system (FRS section 2: "staff pay outside the system and record the transaction").
> - Roles: admin and operator can both do delivery work; only admin does money actions (payout, refund).
>
> NEW ORDER FLOW
> placed -> farmer accepts -> staff sets delivery charge + schedule -> buyer pays (product + delivery charge)
> -> farmer marks ready for pickup -> staff assigns our vehicle/driver -> pickup (actual weight, grade A/B/C)
> -> in transit -> delivered -> buyer has an inspection period (default 24h) to accept or report a problem
> -> accepted (or auto-accepted) -> payout becomes payable -> admin records the payout -> done.
>
> MODULE 8 (delivery)
> 1. Delivery charge (FR-26, C10): table of routes with BDT per kg (route = pickup district -> delivery district;
>    unsupported route = clear error BEFORE the order is placed/accepted). Staff can override per order before payment.
>    Charge is saved on the order (snapshot) and `pay_order` must now charge product + delivery charge, with
>    `platform_fee_poisha` still 0. A buyer cannot pay until the delivery charge is set (`DELIVERY_CHARGE_REQUIRED`).
>    Check the existing payment constraints: `amount = product + platform_fee` must still hold; add the delivery
>    charge in a clear way (new column + updated CHECK) and keep old paid rows valid. The commission is on the
>    PRODUCT value only; the delivery charge is 100% HarvestX income (C3).
> 2. Our transport: a small table of vehicles/drivers (name, vehicle type, number plate, active). No login for drivers.
>    Staff assign one to a paid order (FR-27). Keep it simple.
> 3. Farmer: pickup location (district/village text), pickup window, package count, packaging note,
>    "ready for pickup" button (FR-27).
> 4. Pickup record (FR-28): time, package count, ACTUAL weight (kg), grade A/B/C, a note, and a handover photo
>    (private bucket, same rules as other private files: signed URL, short life). Staff record it.
> 5. Shipment status (FR-29): Scheduled, Picked Up, In Transit, Delivery Attempted, Delivered, Delivery Exception,
>    with a timestamped history (append-only, like order_events). Buyer and farmer see the timeline that concerns them.
>    Delivered needs a recipient name or a photo as proof.
> 6. Inspection (FR-30, C4): buyer accepts or reports (missing quantity / wrong crop / damage / spoilage / mismatch)
>    with text + optional photo within the inspection period. "Received" and "accepted" are SEPARATE records.
>    If the buyer does nothing, auto-accept after the period (propose how: pg_cron if it is available on the free
>    tier, otherwise a function that is evaluated safely when the order/payout is read; tell me which and why).
>    A complaint freezes the payout and goes to an admin resolution (full / partial refund through the EXISTING
>    `private.do_refund`, or reject the complaint) with a required reason, audited.
> 7. Quantity difference (FR-28): if actual weight < ordered, the buyer gets an automatic partial refund for the
>    shortage (reuse `do_refund`, refund kind 'adjustment'). If actual weight > ordered, we do NOT charge extra
>    (we cap at the ordered quantity). Write this as a DECISIONS row.
> 8. Update the Module 7 rules: `admin_complete_order` is replaced by this flow (keep it working for old orders
>    or retire it with a DECISIONS row; do not break the 279 existing tests without explaining each change).
>
> MODULE 9 (farmer payout)
> 1. Farmer payout details (FR-31): method (bKash/Nagad/bank), account name, account number (+ bank/branch for bank).
>    The number is sensitive: encrypt it like the farmer card number (pgcrypto + Vault key), show only the last 4 digits,
>    admin reveal is a button and is audited. Admin marks the details "verified"; a payout cannot be recorded
>    for unverified details. If the farmer changes the details, they become unverified again.
> 2. Net payable per order (FR-31, C3): actual picked-up value (price x ACTUAL weight, after any grade rule we set)
>    minus commission %, minus the configurable "transport fee deduction" (default 0), minus refunds/adjustments.
>    Use the commission snapshot already stored in the payment. All integer poisha, one function = one transaction.
> 3. Payout record (FR-32): one payout per order, status pending -> processing -> paid | failed | reversed, with the
>    external reference (e.g. bKash TrxID), who recorded it and when. A payout is created as `pending` only when the order
>    is accepted by the buyer (or auto-accepted) and has no open complaint. A second payout for the same order must be
>    impossible (partial unique index + row lock). Failed can be retried; paid can be reversed only by admin with a reason.
>    Everything audited with `private.audit`.
> 4. Farmer pages: settlement breakdown per order (product value, commission, deductions, refunds, net) and payout history.
> 5. Admin pages: payout queue with filter/search/status, a page to record a payout, and the income view below.
>
> INCOME VIEW (admin, extend /admin/payments or add /admin/income)
> Show: product commission, delivery charge income, platform fee (0), total income, refunds, amount still owed to
> farmers (not yet paid out), and amount already paid out. Optional and simple: staff may enter a "transport cost"
> (fuel/driver) per shipment so the admin can see delivery PROFIT = delivery charge - transport cost. Put the
> identity in a test: collected - refunded = owed to farmers + paid to farmers + HarvestX income.
>
> RULES (same as always)
> - Raw SQL only; `public.fn(p jsonb)` SECURITY DEFINER functions with `SET search_path = ''`; RLS on every new table, no
>   policies; grants via `private.grant_api`; ownership = 404; suspended/banned rules; new error codes in BOTH bn + en locale files.
> - Lock order: order row first, then payment row, then payout row. Money races must be tested with Promise.all
>   (double payout, payout vs refund, pay vs charge change, complaint vs auto-accept, double accept).
> - Tests for every edge case; all 279 old tests must still pass (explain any old test you must change).
> - Frontend: buyer, farmer, admin and operator pages, route-table entries in api.js, bn + en texts, Bangla digits,
>   checked at 390px. Reuse the existing classes.
> - Update CLAUDE.md status, README, demo_remove.sql (new tables, append-only triggers), DECISIONS rows (FR id | change | why).
> - Order of work: local tests -> apply migration with the one-line DROP/DELETE/UPDATE summary first -> security advisor ->
>   rolled-back live smoke test -> publish -> report in Banglish.
>
> DO NOT BUILD: real payment gateway, real bKash payout API, driver app/GPS tracking, SMS/e-mail notifications,
> route optimisation, multi-order trucks (Module 5 / aggregation is separate).
>
> FIRST: give me a SHORT plan (tables, the new order flow, how the delivery charge changes `pay_order`, how auto-accept
> will run, and the list of assumptions) and WAIT for my OK before writing code.

## 8. P-23, the master report prompt (ORIGINAL)

The prompt that requested this report is the uploaded file `36508adc-attachment.txt`. It is long (about 875 lines); its first line is quoted here, and the rest is summarised so that this document does not repeat it.

> # MASTER TASK: Generate a Complete Academic Software Engineering Project Report for Harvest.x

Summary of what it requires: investigate the project; audit what exists; plan the report; generate ten documents (main report with twelve chapters, diagrams, AI prompt history, database, API, workflow, testing, references, checklist, screenshot guide); run quality assurance; give a final summary. Its main rules are: never invent features, tests or results; label prompts ORIGINAL, RECONSTRUCTED or UNAVAILABLE; separate implemented, partial and planned work; do not modify application code; use placeholders for missing personal information.

## 9. Standing instructions given to the AI (ORIGINAL, in the repository)

### 9.1 `HANDOFF.md`, section 0 (P-04)

> ## 0. Message the user pastes into the new chat
>
> > Read HANDOFF.md and FRS.md. You are my senior software architect and mentor. Continue from "Current status". Explain in simple Banglish and explain WHY. Do not write application code yourself: write MD spec files, SQL schema as text, and prompts that I paste into Claude Code in VS Code. Start by asking me which module I finished testing, then write the MD file for the next module.
>
> ---

### 9.2 `HANDOFF.md`, section 6 (P-05)

> ## 6. What the AI chat should produce for each next module
>
> One MD file per module (`docs/MODULE-N.md`) containing:
> 1. Goal and the FR ids (copy exact FR text from FRS.md; note Full/Thin).
> 2. **SQL schema as text** for a new numbered migration (use constraints: CHECK, UNIQUE, partial unique index, composite FK; money in integer poisha; enums).
> 3. API endpoint list (method, path, who may call, what it does, errors).
> 4. Pages/components list (frontend) with Bangla/English text keys to add.
> 5. **Edge cases**, split into "can break the demo" and "can lose marks", each with the expected behaviour.
> 6. Acceptance checklist (things the user can click through to prove it works) and tests to write.
> 7. One ready prompt for Claude Code that says: read CLAUDE.md, FRS.md, this file; create the migration, backend, frontend, translations, tests; run them; report.
>
> Keep each MD file focused. The user cannot absorb long documents; put a 5-line "in simple words" summary at the top.

### 9.3 `CLAUDE.md` (P-06)

The file `CLAUDE.md` in the repository root is the standing instruction file. Its headings are: stack, commands, database rules, API = SQL functions, tests, roles, security, working style, design, status. It is not copied here in full; it is part of the repository and is referenced in Appendix files list of the main report. Examples of rules that shaped the AI output: "Raw SQL / PL/pgSQL only. NO Prisma, NO ORM"; "Every new table: ENABLE ROW LEVEL SECURITY and NO policies"; "Never edit a migration that was already applied"; "If a requirement looks wrong or impossible, STOP and add a line to DECISIONS.md instead of silently changing behaviour".

## 10. AI contribution and human responsibility

| Area | AI contribution (evidenced) | Human contribution (evidenced) |
|---|---|---|
| Requirements | An AI helped to produce `FRS.md` (wording of prompts not available). | The team wrote the proposal and decided scope; the owner approved clarifications C1-C11 (row 11). |
| Design decisions | Options and recommendations were written by the architect chat (per `HANDOFF.md`); the decisions are recorded in `DECISIONS.md`. | The owner decided: Supabase-only (row 22), manual payout, own vehicles (rows 43-50), deferral of search, SMTP and Module 5. |
| Code | SQL migrations, React pages, translations, tests (commits and the repository). | The owner ran the application, tested modules by hand and reported problems (for example row 31 and the 24 Nov fixes). |
| Testing | Test code written by the AI; the whole suite re-run for this report: 334 passed. | Manual testing of screens (screenshots 20-21 Nov). |
| Deployment | Scripts and migrations applied with the Supabase connector after approval. | Approvals, Supabase and GitHub settings (Google provider must be enabled by the owner). |
| Documentation | This report set, `README.md`, `DECISIONS.md`, `CLAUDE.md`. | Review and submission. |

The Bangla interface text was written by the AI; `README.md` tells the owner to read it once before showing it to the teacher (a review that is not recorded as done). AI limitations observed in the project records (not in any benchmark): `HANDOFF.md` section 5 and the older `README.md` text became out of date after later modules (for example "121 tests" in `README.md` while the suite has 334); the stack table in `FRS.md` section 2 was superseded by `DECISIONS.md` row 22. These show that generated documentation needed human review and updating.

## 11. What should be added before submission

The owner can improve this document by adding, if they still exist: exported chats of the architect AI, the module specification files that were pasted into Claude Code, and the first prompts of Modules 1 to 7. Each should be added as ORIGINAL with its date. Until then the labels above stay as they are.
