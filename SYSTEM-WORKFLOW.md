# Harvest.x System Workflow Documentation

> Part of the project report in `docs/project-report/`. Main report: [PROJECT-REPORT.md](PROJECT-REPORT.md), Chapters 3 and 5. Related files: [DIAGRAMS.md](DIAGRAMS.md), [API-DOCUMENTATION.md](API-DOCUMENTATION.md), [DATABASE-DOCUMENTATION.md](DATABASE-DOCUMENTATION.md).

## 1. Scope and evidence

This document describes how the implemented Harvest.x system works from the point of view of a user and of the data. It is based on: the route table `client/src/api.js`, the React route list in `client/src/App.jsx`, the SQL migrations 001 to 016 (replayed on a local PostgreSQL for the database documentation), the decision log `DECISIONS.md` (rows 1 to 50), `FRS.md` and the passing test suite (334 tests, run on 7 December 2026).

| Marker | Meaning in this document |
|---|---|
| **Implemented** | The function or page exists in the repository and is covered by the description in `DECISIONS.md` or by tests. |
| **Partial** | Some of the requirement exists. The gap is stated. |
| **Planned / not built** | Described in `FRS.md` or the proposal but not built. |
| **Not verified live** | The step depends on a real Supabase service (e-mail, Google, Storage, Realtime) that could not be re-tested for this report. |

Function names such as `place_order` are the names of PostgreSQL functions in schema `public`. The text `POST /api/orders` in the route table is only a **label in the client route table**; there is no HTTP server of Harvest.x (see API-DOCUMENTATION.md, section 1).

## 2. Overall application workflow

### 2.1 Roles and what each does

| Role | Main activity in the system |
|---|---|
| Visitor (not signed in) | Browse districts, upazilas, listings and market prices; search. Cannot see phone numbers, e-mail or private fields. |
| General user | Signed in, not yet approved. Can apply as farmer or as buyer. |
| Farmer | Approved farmer. Creates listings with photos, replies in chat, accepts or rejects orders, marks an order ready for pickup, saves payout details, sees payouts. |
| Buyer | Approved business buyer. Starts chats, fills a cart, places orders, pays (mock), accepts a delivery or reports a problem. |
| Operator | Staff for delivery work (set delivery charge, assign vehicle, record pickup, update shipment). Cannot do money actions. |
| Admin | Reviews applications and listings, edits market prices and settings, handles reports, refunds, complaints and payouts, sees income. |

One account has one role. `role = farmer` or `buyer` means the account is **already approved**; a pending applicant stays `general_user` (DECISIONS rows 2 and 4). Admin and operator exist only for e-mails in `staff_allowlist` (row 5).

### 2.2 End-to-end flow (summary)

The main business flow is order to payout. Each stage is one or more SQL function calls; each call is one database transaction.

| # | Stage | Actor | Function(s) | Result stored | Status |
|---|---|---|---|---|---|
| 1 | Sign up and sign in | User | Supabase Auth, then `me` | `public.users` row linked to `auth.users` | Implemented |
| 2 | Apply as farmer or buyer | User | `submit_farmer_application`, `submit_buyer_application` | Application with encrypted card number and private document | Implemented |
| 3 | Review application | Admin | `admin_review_application` | Approve, reject or request correction; role changes on approval; audit row | Implemented |
| 4 | Create listing and photos | Farmer | `farmer_create_listing`, `farmer_add_listing_image`, `farmer_listing_action` | Listing `pending_review`; photo checked by the mock `private.image_check` | Implemented |
| 5 | Review listing | Admin | `admin_review_listing`, `admin_review_listing_image` | Listing goes live or is returned | Implemented |
| 6 | Discover and ask | Buyer | `browse_*`, `search_listings`, `get_listing`, `start_conversation`, `send_message` | Public pages; chat with contact masking | Implemented |
| 7 | Cart and order | Buyer | `cart_add`, `cart_set`, `place_order` | One order per farmer, stock subtracted at once (row 34, 35) | Implemented |
| 8 | Accept or reject | Farmer | `farmer_accept_order`, `farmer_reject_order` | Order `accepted`, or `rejected` with stock returned | Implemented |
| 9 | Delivery charge and schedule | Staff | `staff_set_delivery` | Charge saved on the order (snapshot) | Implemented |
| 10 | Payment | Buyer | `pay_order` | Mock payment `paid` for product plus delivery charge; commission snapshot | Implemented (mock) |
| 11 | Ready for pickup | Farmer | `farmer_save_pickup` | Pickup place, window, package count | Implemented |
| 12 | Vehicle and pickup | Staff | `staff_assign_vehicle`, `staff_record_pickup` | Vehicle assigned; actual weight, grade, photo; shortage refund if needed | Implemented |
| 13 | Shipment | Staff | `staff_update_shipment` | Append-only shipment history, proof for `delivered` | Implemented |
| 14 | Inspection | Buyer | `buyer_accept_delivery` or `buyer_report_problem` | Accepted, or complaint (24 h by default) | Implemented |
| 15 | Automatic acceptance | System | `private.settle_due`, `private.settle_order` (run inside read functions) | Delivery accepted after the inspection time | Implemented as **lazy** acceptance (row 48); no scheduler |
| 16 | Complaint resolution | Admin | `admin_resolve_complaint` | Refund (full or partial) or reject, with reason | Implemented |
| 17 | Payout | Admin | `admin_verify_payout_details`, `admin_payout_action` | Pending, processing, paid, failed, reversed | Implemented (manual payout, row 49) |
| 18 | Income view | Admin | `admin_income` | Totals of commission, delivery income, refunds, owed and paid | Implemented |

Planned or not built: Module 5 aggregation (FR-16 to FR-18), notifications and support requests (FR-37), business settings and reconciliation reports as a complete feature (FR-38 partly), real payment gateway, real payout API, scheduler for automatic acceptance and order expiry (see the register in REPORT-CHECKLIST.md).

**Figure W-1.** End-to-end order flow with actors (source code below is Mermaid).

```mermaid
flowchart LR
    A[Buyer fills cart] --> B[place_order<br/>stock subtracted]
    B --> C{Farmer}
    C -->|accept| D[Staff sets delivery charge]
    C -->|reject| X[Order rejected<br/>stock returned]
    D --> E[Buyer pays<br/>product + delivery charge]
    E --> F[Farmer marks ready]
    F --> G[Staff assigns vehicle]
    G --> H[Staff records pickup<br/>weight and grade]
    H --> I[Shipment updates<br/>until delivered]
    I --> J{Buyer inspection}
    J -->|accept or time ends| K[Order completed<br/>payout pending]
    J -->|report problem| L[Admin resolves<br/>refund or reject]
    L --> K
    K --> M[Admin records payout]
```

*Explanation.* The diagram shows the order of actions described in DECISIONS rows 34 to 49. The same flow with state names is in DIAGRAMS.md, Figure 3.8 and Figure 3.16.

## 3. Frontend-to-Supabase communication

### 3.1 Request lifecycle

Every data call from the React pages follows the same path. There is no custom server.

1. A page calls a helper such as `api.get('/api/orders')`.
2. `client/src/api.js` finds the matching entry in its route table (107 entries) and builds the argument object `p` from the URL parameters, query string and body.
3. It calls `supabase.rpc('<function_name>', { p })` through the Supabase JavaScript client. The browser sends the user's access token (JWT) when signed in, or the public key as a visitor.
4. PostgREST on Supabase runs the PostgreSQL function with the role `authenticated` or `anon`.
5. The function starts with `u := private.cur_user(...)`, which reads the user, role and status **from the database on every call**, then `private.need_role(...)` and, for new activity, `private.need_active(u)`.
6. Input is validated with the `private.j_*` helpers. The function reads and writes the closed tables (RLS on, no policies) and returns one `jsonb` value.
7. `api.js` returns the JSON to the page. On an error it throws an object that contains the error code, the HTTP-like status and the field details.

Files that go to Supabase Storage use a second step: the page uploads the file first with the Storage client, then calls a function that registers the path after checking that the file exists in the caller's own folder.

**Figure W-2.** Request lifecycle.

```mermaid
sequenceDiagram
    participant P as React page
    participant A as api.js route table
    participant S as supabase-js
    participant R as PostgREST (Supabase)
    participant F as SQL function (public.name)
    participant T as Closed tables
    P->>A: api.post('/api/orders', body)
    A->>S: rpc('place_order', { p })
    S->>R: HTTPS request with user JWT
    R->>F: run as role authenticated
    F->>F: cur_user, need_role, need_active, validate
    F->>T: read and write in one transaction
    T-->>F: rows
    F-->>R: jsonb result or error
    R-->>S: JSON
    S-->>A: data or error
    A-->>P: result or thrown error with code
```

### 3.2 Real-time and polling

Chat uses Supabase Realtime on a private channel `chat:<conversation id>` and also refreshes every 8 seconds by polling (CLAUDE.md, migration 012). The polling makes the page work even when Realtime is not available. *Not verified live in this report.*

### 3.3 Where each kind of data lives

| Data | Where | Reached through |
|---|---|---|
| Users, applications, listings, orders, payments, payouts | PostgreSQL tables, schema `public` | Functions only |
| Login identities | Supabase Auth (`auth.users`) | supabase-js auth methods |
| Farmer-card numbers and payout numbers | Encrypted columns (pgcrypto, key in Vault) | Functions; last four digits only |
| Listing photos | Public bucket `listing-images` | Storage client, public URL |
| Farmer cards, buyer documents, delivery proofs | Private buckets `farmer-cards`, `buyer-documents`, `delivery-proofs` | Short-lived signed URLs |
| Interface text | `client/src/locales/bn.json` and `en.json` | react-i18next |

## 4. Authentication workflow

### 4.1 Sign-up and sign-in

| Step | What happens | Evidence |
|---|---|---|
| E-mail sign-up | The user enters e-mail, password twice and a role choice. Supabase sends a confirmation e-mail ("Confirm email" stays on). A duplicate e-mail gets a clear message. | DECISIONS rows 26, 30, 33 |
| E-mail sign-in | `signInWithPassword`. The page then calls `me` to load the role and status. | DECISIONS row 26 |
| Google sign-in | The Google button is shown only when the Supabase Auth settings report the Google provider as enabled. Until the owner enables it, a short note is shown. | DECISIONS row 30; CLAUDE.md ("Needs: Google provider enabled") |
| Link to our users | The trigger `trg_auth_user_created` on `auth.users` creates a row in `public.users` (`auth_id` links them). The role and status live only in `public.users`. | Migration 004 (see DATABASE-DOCUMENTATION.md) |
| Staff promotion | `private.staff_role_for` gives admin or operator to a **Google-confirmed** e-mail that is in `staff_allowlist`; it is applied when the user row is created and again in `me` (for an e-mail added later). Staff cannot be created by e-mail and password. | DECISIONS rows 5, 25; row 31 records the open question for the first admin |
| Admin entrance | `/admin/login` signs out any account whose database role is not `admin`. | DECISIONS row 28 |
| Password help | Forgot password, reset page, change password, resend confirmation. | DECISIONS row 30 |
| Return to wanted page | After sign-in the user returns to the page that needed it. | DECISIONS row 30 |

*Not verified live:* the e-mail confirmation delivery (the free Supabase sender is used; a custom SMTP was deferred) and the Google provider (needs the owner's setup).

### 4.2 Authorization on every call

Role and status are read on each call, so a role change or ban works at once (CLAUDE.md, "API = SQL functions").

| Status of the account | Effect |
|---|---|
| Active | Normal. |
| Suspended | Can sign in and finish existing work; `need_active` blocks **starting** new commercial activity (DECISIONS row 3). |
| Banned | Blocked inside `cur_user`; old tokens stop working at once (row 3). |

For rows that belong to a user, the function checks ownership and returns **404** (`*_NOT_FOUND`), not 403, when the row belongs to somebody else (CLAUDE.md). See Figure 3.15 in DIAGRAMS.md.

## 5. Feature workflows

### 5.1 Farmer and buyer application (FR-3, FR-4)

1. A signed-in general user opens the application page and enters the details. A farmer enters a farmer-card number and a card photo; a buyer enters business details and one document photo (migration 013).
2. The files are uploaded to a private bucket in the user's own folder, then `submit_*_application` registers them. The card number is encrypted with pgcrypto (AES-256); only a keyed hash is stored for duplicate detection; only the last four digits are shown (row 23).
3. The admin lists applications (`admin_list_applications`) and opens one (`admin_get_application`). Full card number and photo are shown only after pressing a button; each view is written to the audit log (row 7).
4. The admin chooses approve, reject or request correction (`admin_review_application`). Approval changes the role. A rejected or correction-requested application can be edited and resubmitted (row 6).

Errors: invalid fields give the code `VALIDATION_ERROR` (status 400) with a list of fields and messages; a duplicate card number is refused; a second pending application of the other kind is refused (row 4).

### 5.2 Listing, photos and review (FR-8 to FR-12)

1. A verified farmer creates a listing (`farmer_create_listing`): crop, variety, location, quantity, unit, minimum purchase, availability date, optional asking price. Sack and crate units need a pack weight (row 14).
2. The farmer adds one to six photos. The browser compresses the picture (`imageTools.js`) and uploads it to `listing-images`; `farmer_add_listing_image` registers it and calls the **mock** image check `private.image_check(file_name)`, which returns match, mismatch, uncertain or failed from the file name (rows 17 and 24). The result is not proof of ownership, quantity or quality.
3. The farmer submits the listing; it becomes `pending_review`. Editing a live listing in sensitive fields sends it back to review (row 15).
4. The admin reviews photos and the listing. A listing with a flagged photo cannot be approved until the photo is approved or removed (row 16).
5. After approval the listing is public. The farmer can pause, resume, archive, and edit stock; an admin can take it down.

### 5.3 Discovery and search (FR-5 to FR-7, FR-33, FR-34)

Browsing is public (row 21). `browse_districts` lists the 64 districts; `browse_district` and `browse_upazila` show locations and live listings; `search_listings` matches crop names in English and Bangla, aliases, variety and village (row 20); `get_listing` shows one listing without the farmer's phone or e-mail; `retail_prices` returns market prices that are still valid (a price is shown for 7 days unless an admin changes it, row 18). Admins add, correct and expire prices with a reason, and each change is audited.

### 5.4 Chat, masking, block and report (FR-13 to FR-15)

1. An approved buyer starts a conversation from a **live** listing (`start_conversation`); there is one chat per listing and buyer (row 32).
2. Either participant sends messages (`send_message`). The function detects phone numbers and links and replaces them with a mask before storing the message (row 32). Nobody else, not even an admin, can read the chat; a reported message is copied into the report for the admin (row 32).
3. A participant can block the chat (`set_chat_block`) or report content (`report_content`). Blocking does not remove order or payment records.
4. Admins list and resolve reports (`admin_list_reports`, `admin_resolve_report`).

### 5.5 Cart and order (FR-19 to FR-22)

1. A buyer adds listing lines to a cart (`cart_add`, `cart_set`, `cart_remove`). A listing marked "price negotiable" cannot be added (row 36).
2. `place_order` creates **one order per farmer**, with one line per listing (rows 34 and 35). It locks the listing rows and subtracts stock with a conditional update; if stock is not enough, the whole call fails with a stock error and nothing is saved. Product names, units, prices and the pickup district are copied into the order as a snapshot.
3. The farmer accepts or rejects (`farmer_accept_order`, `farmer_reject_order`); reject returns the stock. A buyer may cancel only a `placed` order (`cancel_order`); an admin may cancel an accepted order (`admin_cancel_order`), which also refunds a paid order in the same transaction (row 40).
4. No counter-offers exist (row 36). Automatic expiry of unpaid accepted orders does not exist (row 41).

### 5.6 Mock payment, receipt and refund (FR-23 to FR-25)

1. After the staff set the delivery charge, the buyer calls `pay_order` and chooses bKash, Nagad or card (all are simulated by `private.mock_gateway`; no money moves and no card data is stored).
2. `pay_order` locks the order row first, then looks at the payment. A partial unique index allows only one live payment per order, and an idempotency key returns the same payment for a repeated click (row 38). The amount is product plus delivery charge; the commission (5 per cent placeholder, editable by the admin) is stored as a snapshot on the payment (row 37).
3. The buyer opens the receipt page `/orders/:id/receipt`.
4. An admin refunds with `admin_refund`: reason required, full or partial, never above the amount paid, race-safe, written to the append-only `refunds` table and the audit log. A refund has a product part (reduces the farmer's share) and a delivery part (reduces HarvestX income) (rows 39 and 44).

### 5.7 Delivery (FR-26 to FR-29)

1. Staff set the delivery charge from the route table or by override, and the schedule (`staff_set_delivery`). An unsupported route gives an error before the order is accepted (FR-26, row 43).
2. After payment the farmer enters pickup place, window, package count and note and presses ready (`farmer_save_pickup`).
3. Staff assign one of HarvestX's own vehicles (`staff_assign_vehicle`; vehicles are kept in `staff_save_vehicle`, row 50).
4. At pickup, staff record time, package count, **actual weight**, grade A, B or C, a note and a handover photo (`staff_record_pickup`). If the actual weight is below the order, the shortage is refunded automatically; if it is above, nothing extra is charged (row 46).
5. Staff update the shipment status (`staff_update_shipment`): scheduled, picked up, in transit, delivery attempted, delivered, delivery exception. History is append-only. `delivered` needs a recipient name or a photo.
6. Buyer and farmer see the timeline that concerns them (`get_order` and the farmer order pages).
7. Staff can record a transport cost per shipment so that the admin sees the delivery profit (`staff_set_transport_cost`).

### 5.8 Inspection and complaint (FR-30)

1. After delivery the buyer has an inspection period (default 24 hours, row 47 and 48). "Received" and "accepted" are separate records.
2. The buyer accepts (`buyer_accept_delivery`) or reports a problem (`buyer_report_problem`: missing quantity, wrong crop, damaged, spoiled, not as described, details of 5 to 1000 characters, optional photo). One complaint per order, only while the inspection time is open; later the answer is `INSPECTION_CLOSED` (row 47).
3. If the buyer does nothing, the delivery is accepted by `private.settle_due` or `private.settle_order`, which run inside the read functions (order lists and details, payout lists). This is **lazy** acceptance: the stored status can lag until somebody opens a page, but the accepted time is the deadline (row 48). Accept and report at the same moment: exactly one wins (a tested race).
4. A complaint freezes the payout. The admin resolves it with `admin_resolve_complaint`: full refund, partial refund or reject, with a required reason; the refund uses the same `private.do_refund` function (row 47).

### 5.9 Farmer payout (FR-31, FR-32)

1. The farmer saves payout details (bKash, Nagad or bank, account name, number). The number is encrypted like the card number; only the last four digits are shown (row 49). A change makes the details unverified again.
2. The admin verifies the details (`admin_verify_payout_details`). A payout cannot be recorded for unverified details. The admin can reveal the number with a button; each reveal is audited.
3. When the order is accepted and has no open complaint, a payout is created as `pending`. The amount is: product value picked up, minus product refunds, minus commission, minus the configurable transport deduction (default 0) (row 43).
4. The admin records the result with `admin_payout_action`: processing, paid (with the external reference such as a bKash transaction id), failed (can be retried) or reversed (admin with a reason). Only one live payout per order is possible (partial unique index and row lock). Every action is audited.
5. The farmer sees the settlement breakdown and the payout history (`list_my_payouts`).
6. The admin income page (`admin_income`) shows commission, delivery income, platform fee (zero), refunds, amount still owed to farmers and amount paid. A test checks that collected minus refunded equals owed plus paid plus HarvestX income.

## 6. Data flow and error handling

### 6.1 Data flow summary

See Figure 3.4 (context) and Figure 3.5 (level 1) in DIAGRAMS.md. In words: users send input through the React pages; the pages call functions; functions read and write the closed tables and Storage paths; money and status changes also write append-only history (`order_events`, `shipment_events`, `refunds`, `audit_logs`); results come back as JSON. Admin and money actions call `private.audit(...)` in the same transaction, so an action and its audit row are saved together or not at all.

### 6.2 Errors

| Layer | Behaviour |
|---|---|
| Database function | Raises through `private.fail('CODE', status, details)`. The client receives `message` = code, `hint` = HTTP-like status, `detail` = JSON list of fields. |
| Client | `api.js` throws an error object with those parts. The pages show the translated text found in `errors.CODE` of `bn.json` or `en.json`. A new code must be added to both files (CLAUDE.md). |
| Not found versus forbidden | Other people's rows give `*_NOT_FOUND` (404), so a user cannot learn that the row exists. |
| Concurrency | Row locks (`SELECT ... FOR UPDATE`) and conditional updates make double clicks and two-tab actions safe; for example, six simultaneous payments produce one paid payment and five `ORDER_ALREADY_PAID` answers (tested). |
| Network or service failure | The page shows its generic error text. There is no retry queue. Not verified live. |

### 6.3 Idempotency and transactions

Anything that touches more than one row (order, stock, payment, refund, payout) is **one function call and one transaction** (CLAUDE.md). The mock payment accepts an optional idempotency key; a repeated key returns the earlier payment. Lock order in the money code is order row, then payment row, then payout row (Module 8 + 9 prompt, recorded in AI-PROMPT-HISTORY.md).

## 7. Known gaps in the workflows

| Gap | Effect | Source |
|---|---|---|
| No scheduler | Automatic acceptance is lazy; unpaid accepted orders do not expire | DECISIONS rows 41 and 48 |
| Module 5 (aggregation) not built | No minimum-quantity threshold, no progress display | FRS.md; CLAUDE.md "Next" |
| No notifications | Users must open the site to see changes | CLAUDE.md "Not built" |
| Mock payment and mock image check | No real gateway; image check is by file name | DECISIONS rows 9, 10, 24 |
| Manual payout | Staff pay outside the system and record the result | DECISIONS row 49 |
| Real Google sign-in and e-mail delivery | Depends on owner settings | CLAUDE.md, DECISIONS rows 30 and 31 |
