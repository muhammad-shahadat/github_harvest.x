# Harvest.x Screenshot Guide

> Part of the project report in `docs/project-report/`. Screenshots are **Appendix K** of [PROJECT-REPORT.md](PROJECT-REPORT.md) and are referred to from Chapters 7, 8 and 10.

No new screenshot was taken for this report: the documentation task must not change the application, and the live site needs the owner's accounts. This guide therefore lists (1) the screenshots that already exist, (2) the screenshots that still have to be captured, and (3) how to capture them safely.

## 1. Existing screenshots (13 files found)

The owner uploaded 13 image files during the project (browser screenshots from 20 and 21 November 2026). The table says what each file shows and whether it can go into the report.

| No. | File (first 8 characters) | Date and size | What it shows | Use in report |
|---|---|---|---|---|
| E1 | `ba4739c9` | 20 Nov 2026, 1920 x 1080 | The public GitHub Pages address showing the **README** page instead of the application | Do **not** use as an application screenshot. It shows the early deployment problem (Pages was serving the README). Optional evidence for Chapter 8, "Bug fixes", if the owner wants it. |
| E2 | `3b76571f` | 20 Nov 2026 | Same README page, second capture | Same as E1. Not needed. |
| E3 | `fc97b263` | 20 Nov 2026 | GitHub repository settings, Pages: "Deploy from a branch", branch `main`, folder `/ (root)`, site is live | **Usable**: Chapter 6.10 / Figure 3.14 evidence of the deployment setting. Crop out the account name and other personal browser items if the university asks. |
| E4 | `d04c6552` | 20 Nov 2026 | README page again | Not needed. |
| E5 | `988b0fc4` | 20 Nov 2026 | README page again | Not needed. |
| E6 | `d9b221dd` | 20 Nov 2026 | Repository general settings page | Not needed. |
| E7 | `b4730de8` | 20 Nov 2026 | GitHub Pages settings page (smaller text) | Duplicate of E3. Use only one of them. |
| E8 | `0b407bde` | 20 Nov 2026 | Home page of the live site (Bangla heading "which crop are you looking for", search box, market-rates card). The market-rates card shows a **service wake-up error message** from the earlier Express and Render version | **Outdated**: shows the old backend error text. Capture a new home page (item S-01). |
| E9 | `0833b9f6` | 20 Nov 2026 | Supabase dashboard, **Database Tables** list in the Harvest.x project, with the first tables (for example `addresses`, `audit_logs`, `buyer_profiles`) | **Outdated** (early schema, 20 Nov; the schema now has 35 tables). Optional as evidence that the Supabase project exists. A new capture is requested in S-31. The page also shows the project URL in the address bar: hide or crop it. |
| E10 | `97a06455` | 20 Nov 2026 | Home page, same service-error text as E8 | **Outdated**. Not needed. |
| E11 | `d16411bb` | 20 Nov 2026 | Render dashboard, project "Harvest.x", "Production is empty" | Evidence that the Render service was removed (DECISIONS row 22). Optional for the architecture-change discussion in Chapter 10. Crop the account name. |
| E12 | `31da0537` | 20 Nov 2026 | Login page: Bangla heading, e-mail and password boxes, role buttons, and the **demo account box**. A **student e-mail address is typed in the e-mail field** and the demo box shows a demo password hint | **Do not use as it is.** It contains personal data and a password hint. Capture again with an empty form and with `VITE_HIDE_DEMO=true` (item S-02). |
| E13 | `a1c3b6f9` | 21 Nov 2026, 1366 x 768 | Home page with the **market-rates board** filled with prices (Bangla digits, vegetable prices by district), search box and crop chips | **Usable** for Chapter 10, "Implemented features", Figure K.1. Check that no personal item is visible in the browser bar. |

Summary: **two** existing files are directly usable (E3 and E13); E9 and E11 are optional evidence; the others are outdated, duplicate or contain personal data. All other required screenshots must be captured (section 2).

## 2. Required screenshots (to capture)

Capture each page at desktop width (about 1366 px) unless "phone" is written; items marked **P** must also be captured at phone width (390 px), because `CLAUDE.md` requires every new page to be checked at that width. Use **demo data** (`supabase/seed/demo_data.sql`) so that no real person appears. Replace the figure numbers if the final report numbering changes.

### 2.1 Public pages and authentication (Chapter 7, 10)

| ID | Page (route) | What must be visible | Caption (recommended) | Chapter |
|---|---|---|---|---|
| S-01 | Home `/` | Search box, crop chips, market-rates board, header with language switch | Figure K.1: Home page with crop search and market rates (Bangla). | 10.1 |
| S-02 | Login `/login` (empty form, demo box hidden) | E-mail and password, sign-up choice, Google button or the "not yet enabled" note | Figure K.2: Sign-in and sign-up page. | 7.8 |
| S-03 | Home in English | Language switch result | Figure K.3: The same page in English. | 7.2 |
| S-04 | District `/district/:id` **P** | Upazila list | Figure K.4: District page listing its upazilas. | 10.1 |
| S-05 | Upazila `/upazila/:id` **P** | Listings and retail-price sidebar | Figure K.5: Upazila page with listings and retail prices. | 10.1 |
| S-06 | Search `/search` | Result list, filters | Figure K.6: Crop search results. | 10.1 |
| S-07 | Listing details `/listings/:id` **P** | Photos, farmer name, price or "price negotiable", message button, no phone number | Figure K.7: Listing details (no private contact data). | 10.1 |

### 2.2 Farmer and buyer applications (Chapter 7, 10)

| ID | Page | What must be visible | Caption | Chapter |
|---|---|---|---|---|
| S-08 | Apply as farmer `/apply/farmer` | Form with card number and photo field (use a test value) | Figure K.8: Farmer application form. | 7.9 |
| S-09 | Apply as buyer `/apply/buyer` | Business details and document upload | Figure K.9: Buyer application form. | 7.9 |
| S-10 | Admin applications `/admin/applications` and detail | List, status, review buttons; the card number must show only the last four digits | Figure K.10: Administrator review of an application. | 10.1 |

### 2.3 Listings and chat

| ID | Page | What must be visible | Caption | Chapter |
|---|---|---|---|---|
| S-11 | Farmer listings `/farmer/listings` **P** | Listing cards with status | Figure K.11: Farmer's listing dashboard. | 10.1 |
| S-12 | New listing `/farmer/listings/new` | Form sections, photo upload with image check result | Figure K.12: Create-listing form with photo check. | 7.9 |
| S-13 | Admin listing review `/admin/listings/:id` | Photo flag state and approve button | Figure K.13: Administrator listing review. | 7.9 |
| S-14 | Chat `/messages/:id` **P** | A message where a phone number has been masked | Figure K.14: Chat with contact masking. | 7.9 |
| S-15 | Admin reports `/admin/reports` | Report list and resolve | Figure K.15: Administrator reports page. | 10.1 |

### 2.4 Cart, order and payment

| ID | Page | What must be visible | Caption | Chapter |
|---|---|---|---|---|
| S-16 | Cart `/cart` **P** | Lines from one or two farmers | Figure K.16: Buyer cart. | 7.9 |
| S-17 | My orders `/orders` and order detail `/orders/:id` | Status and timeline | Figure K.17: Buyer order with status history. | 7.9 |
| S-18 | Farmer orders `/farmer/orders` | Accept and reject buttons | Figure K.18: Farmer order list. | 7.9 |
| S-19 | Pay `/orders/:id/pay` | Amount split into product and delivery charge, method choice (mock) | Figure K.19: Mock payment page. | 7.9 |
| S-20 | Receipt `/orders/:id/receipt` | Receipt with amounts | Figure K.20: Payment receipt. | 7.9 |
| S-21 | Admin payments `/admin/payments/:id` | Totals, refund form | Figure K.21: Administrator payments and refund. | 7.9 |

### 2.5 Delivery, inspection and payout

| ID | Page | What must be visible | Caption | Chapter |
|---|---|---|---|---|
| S-22 | Staff deliveries `/staff/deliveries` | Delivery queue | Figure K.22: Delivery queue for staff. | 7.9 |
| S-23 | Staff order `/staff/orders/:id` | Charge, vehicle, pickup record, shipment buttons | Figure K.23: Staff delivery work page. | 7.9 |
| S-24 | Vehicles `/staff/vehicles` | Vehicle list | Figure K.24: HarvestX vehicles. | 7.9 |
| S-25 | Buyer order after delivery | Accept and report-problem buttons with the inspection time | Figure K.25: Buyer inspection step. | 7.9 |
| S-26 | Admin delivery `/admin/delivery` | Complaint resolution | Figure K.26: Complaint resolution. | 7.9 |
| S-27 | Farmer payouts `/farmer/payouts` **P** | Settlement breakdown, last four digits only | Figure K.27: Farmer settlement and payout history. | 7.9 |
| S-28 | Admin payouts `/admin/payouts/:id` | Status actions | Figure K.28: Administrator payout record. | 7.9 |
| S-29 | Admin income `/admin/income` | Commission, delivery income, owed, paid | Figure K.29: Income summary. | 10.1 |

### 2.6 Back end and evidence (Chapter 4, 8, 6.10)

| ID | What | Where | Caption | Chapter |
|---|---|---|---|---|
| S-30 | Terminal after the test run: "Tests: 334 passed, 334 total", "Test Suites: 12 passed" | Local terminal, command in TESTING-DOCUMENTATION.md section 4 | Figure K.30: Result of the automated database tests. Hide any database password in the command line. | 8.4 |
| S-31 | Supabase dashboard, Database, Tables (current list of 35 tables with RLS shown as enabled) | Supabase project dashboard | Figure K.31: Tables of the Supabase project. Hide the project URL if required. | 4.3 |
| S-32 | Supabase dashboard, Security advisor (only the expected "SECURITY DEFINER function is callable" notes) | Supabase dashboard | Figure K.32: Security advisor result. Show the date. | 8.11 |
| S-33 | Supabase dashboard, Storage: four buckets with public or private labels | Supabase dashboard | Figure K.33: Storage buckets. | 4.14 |
| S-34 | Supabase dashboard, Authentication providers: e-mail on, Google on or off | Supabase dashboard | Figure K.34: Authentication providers. No client secret must be visible. | 4.13 |
| S-35 | GitHub repository page: commit history and the Pages setting | GitHub | Figure K.35: Version control and deployment settings (E3 may be reused). | 6.8 |
| S-36 | Phone-width view of home, listing and order pages | Browser developer tools at 390 px | Figure K.36: Responsive layout at 390 px. | 7.14 |

## 3. Instructions for capturing missing evidence

1. **Prepare data.** Use the demo data script (`supabase/seed/demo_data.sql`) or the demo accounts of the live site. Remove them later only with the owner's approval (`demo_remove.sql`); do not remove them before the screenshots are taken. Set `VITE_HIDE_DEMO=true` (the live build already hides the demo box) when capturing the login page.
2. **Browser.** Use one browser, a clean window with no personal bookmarks or extensions in view, and a full-page or whole-window capture. For phone width use the browser developer tools device toolbar at 390 px.
3. **Language.** Take the main screenshots in Bangla (default language) and at least one pair in English (S-03) to show the language switch.
4. **Date and time.** Keep the system clock or the page date visible for evidence screenshots (S-30, S-32) and write the capture date in the caption.
5. **Order of capture for the money flow.** Place an order as a demo buyer, accept it as the demo farmer, set the delivery charge as staff, pay, mark ready, assign a vehicle, record the pickup, mark delivered, accept as buyer, verify payout details as admin, and record the payout. This one walk-through gives S-16 to S-29.
6. **File names.** Save as `K01-home.png`, `K02-login.png`, and so on, in a folder `docs/project-report/screenshots/` that the owner creates. This guide does not create that folder.
7. **Format.** PNG, at least 1200 px wide for desktop screenshots, no heavy compression. Insert with a numbered caption "Figure K.n: ..." and refer to it in the text.

## 4. What must be hidden or avoided

- Passwords, password hints, tokens, API keys, the Supabase secret or service-role key, database connection strings and any address that contains a token (CLAUDE.md security rules).
- E-mail addresses of real people and student IDs on screen (for example in the browser profile icon, a typed form field or the user menu). Use demo accounts.
- Full farmer-card numbers, payout numbers or document pictures. The application shows only the last four digits unless an admin reveals the number (an audited action); do not reveal it for a screenshot.
- The Supabase project URL and project id in the browser bar of dashboard screenshots, if the university's report will be public.
- Existing screenshot E12 (typed e-mail and password hint) must not be added to the report.

## 5. Not claimed

No screenshot proves a feature unless it is actually captured. Where a screenshot is missing, the report text describes the feature from the source code and tests and does not point to a figure. Phone-width checks (390 px) are **not** documented by any existing screenshot; `DECISIONS.md` row 29 says that 390 px and the admin pages were not checked visually on 21 November 2026. Item S-36 is needed to support the responsive-design section.
