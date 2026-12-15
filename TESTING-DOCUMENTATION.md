# Harvest.x Testing Documentation

> Part of the project report in `docs/project-report/`. Main report: [PROJECT-REPORT.md](PROJECT-REPORT.md), Chapter 8.

## 1. Summary of evidence

| Item | Status | Evidence |
|---|---|---|
| Automated database tests (jest) | **Executed**: 334 tests in 12 suites, **334 passed, 0 failed** | Run for this report on Monday 7 December 2026 (16:43 UTC, 22:43 Asia/Dhaka) on a local PostgreSQL 16.15 with Node.js v22.23.5. Machine-readable result saved during the run; the full list of executed test titles is in section 9. Run time about 56 seconds. |
| Earlier runs | Reported in project files | `CLAUDE.md` and `DECISIONS.md` record 334 passing tests after migration 016 (2 December 2026); the count before migration 016 was 279 (from the Module 8 + 9 prompt). |
| Frontend (UI) automated tests | **None exist** | `client/package.json` has no test framework. |
| Manual UI checks | Partly evidenced | Browser screenshots from 20 and 21 November 2026 exist (see SCREENSHOT-GUIDE.md). `DECISIONS.md` row 29 records that after the UI pass of 21 November the pages were checked live on desktop and at 500 px, and that **390 px and the admin pages were not checked visually**. The project rule requires a 390 px check for every new page; no record of that check exists for later pages, so it is **not claimed as executed** here. `README.md` section 4 lists a manual browser flow (apply as farmer, admin review, create listing, mock image check), but no record of its execution was found. |
| Postman or other API tool | **Not used** | No collection exists and no evidence of use was found. |
| Load, performance, penetration or accessibility testing | **Not performed** | No evidence. No metric is given in this report. |
| Supabase security advisor | Run after migrations (reported) | `CLAUDE.md` rule, and the live-verification notes of 2 December 2026: only the expected "SECURITY DEFINER function is callable" notes remained. It could not be re-run for this report (tool permission error). |
| Code coverage | **Not measured** | No coverage tool configured. No percentage is given. |

## 2. Testing objectives

1. Show that every database function enforces the rules of the requirements it implements (validation, roles, ownership).
2. Show that money rules stay correct (integer poisha, refund limits, the identity *collected − refunded = owed to farmers + HarvestX income*).
3. Show that concurrent actions (double click, two tabs, two admins) cannot break stock, payments, refunds or payouts.
4. Show that private data is not exposed to visitors or other users.
5. Show that the migrations apply cleanly, in order, on an empty database.

## 3. Testing strategy

Because the backend is the database, the strategy tests **SQL functions through the same roles the browser uses**:

- `supabase/tests/globalSetup.js` rebuilds the test database before every run from `supabase_shim.sql` (a small imitation of the Supabase `auth`, `storage`, `vault` and `realtime` parts) and then applies **every migration file in numeric order**. A migration that does not apply cleanly makes the whole run fail. This is an automatic migration test.
- `helpers.js` provides `signUp` (fake Supabase login), `call(who, fn, arg)` (runs one function in a transaction with `SET LOCAL ROLE anon` or `authenticated` and the JWT claims of that user; `who = null` is a visitor), `codeOf(promise)` (reads the error code), `makeFarmer`, `rawAs` and `reset` (wipes data between tests).
- The database name must contain "test" because the tests wipe tables. The suite refuses to start otherwise. It must never point to Supabase.
- Each module has tests for edge cases, ownership (404), suspended and banned users, visitor access, **races** run with `Promise.all`, and database constraints.
- Tests are black-box with respect to function internals: they call the public API function and check the JSON result, the error code and the stored rows.

Limits of this strategy: the real Supabase Auth, PostgREST, Storage and Realtime services are **imitated** in the shim, and the React interface is not covered by automated tests.

## 4. Testing environment

| Item | Value |
|---|---|
| Database | PostgreSQL 16.15 (local) with `supabase_shim.sql` |
| Test runner | jest 30 with `--runInBand` (one suite at a time), driver `pg` 8 |
| Runtime | Node.js v22.23.5 |
| Command | `cd supabase/tests && TEST_DATABASE_URL=postgresql://.../harvestx_test npm test` |
| Time out | 20 seconds per test |

## 5. Executed tests per suite

| Suite file | Scope | Tests | Passed |
|---|---|---|---|
| `foundation.test.js` | Module 1 foundation (login link, roles, helpers, validation) | 18 | 18 |
| `applications.test.js` | Module 1 (FR-3, FR-4): applications, addresses, admin review, user actions | 26 | 26 |
| `public.test.js` | Modules 2/3 (FR-5 to FR-7): public browsing and search | 20 | 20 |
| `listings.test.js` | Module 3 (FR-8 to FR-12), FR-33/34: listings, photos, prices, admin review | 49 | 49 |
| `chat.test.js` | Module 4 (FR-13 to FR-15): chat, masking, block, report | 37 | 37 |
| `buyer_documents.test.js` | FR-4: buyer verification document | 11 | 11 |
| `admin_overview.test.js` | Admin dashboard numbers | 3 | 3 |
| `demo.test.js` | Demo data script | 5 | 5 |
| `orders.test.js` | Module 6 (FR-19 to FR-22): cart and orders | 49 | 49 |
| `payments.test.js` | Module 7 (FR-23 to FR-25): mock payment, refunds, commission | 61 | 61 |
| `delivery.test.js` | Module 8 (FR-26 to FR-30): delivery, pickup, shipment, inspection, complaints | 31 | 31 |
| `payouts.test.js` | Module 9 (FR-31, FR-32): payout details, payouts, income | 24 | 24 |
Total: **334 tests, 334 passed** (12 suites).

## 6. Test types (what the 334 tests are)

The categories below are the project's own; one test can belong to several.

| Type (report term) | Where it is covered | Evidence |
|---|---|---|
| Unit testing | Single functions called alone: validation helpers, input rules, masking, money calculation (commission, refund parts, delivery charge) | `foundation`, `chat`, `payments`, `payouts` suites |
| Integration testing | Multi-step flows across functions and tables: apply, approve, list, order, pay, pick up, deliver, accept, pay out | `orders`, `payments`, `delivery`, `payouts` suites |
| Functional testing | Requirement-by-requirement behaviour (FR-3 to FR-32, FR-33/34) | all module suites (section 8 maps FRs to suites) |
| Authentication testing | Fake sign-up creates `public.users`, role and status read from the database on each call, banned users blocked, suspended users cannot start new activity, staff promotion only through `staff_allowlist` with Google-confirmed e-mail, visitor access limited to browse functions | `foundation`, `applications`, `public` suites |
| Database testing | Constraints, partial unique indexes, append-only triggers, row locks, migration replay | `foundation`, `payments`, `orders`, `delivery`, `payouts` suites and `globalSetup.js` |
| Concurrency (race) testing | 18 tests whose titles start with `RACE` (6 payments at once, two refunds at once, double accept, accept against report, double payout, ...) | `orders`, `payments`, `delivery`, `payouts` suites |
| Security testing (database level) | Ownership returns *not found* (404), visitor cannot read private fields, other people's chat is invisible, private file access rules, audit rows written | the `chat`, `applications`, `buyer_documents`, `public` and money suites. Test titles containing "not found" or "404": 12; titles mentioning a visitor or anon: 18; titles mentioning suspended or banned users: 21 (keyword counts of the titles in section 9, approximate). |

## 7. Authentication, UI and security testing: what exists and what does not

**Authentication.** Tested at database level only (see above). The real Google and e-mail flows of Supabase Auth were exercised manually by the owner on the live site (see the sign-in fixes in section 10), but no written test record exists. A real Google login on the live site was an open verification item in `HANDOFF.md`.

**UI.** No automated UI test. Evidence is limited to the screenshots listed in `SCREENSHOT-GUIDE.md`, and to bug reports and fixes in the commit history (section 10).

**Security.** Database-level tests only. No penetration test, no external security audit, no dependency audit was performed or is claimed.

## 8. Test case documentation (representative, executed)

These cases were chosen from the executed tests. "Expected" is what the test asserts (taken from the test title); "Actual" is the result of the run on 7 December 2026 (all passed).

| ID | Requirement | Suite | Test (title) | Expected result | Actual |
|---|---|---|---|---|---|
| TC-01 | FR-23/24 (double payment) | payments | RACE: 6 clicks at once without a key: exactly one payment is paid, the others get ORDER_ALREADY_PAID | One payment row is paid; the others get the code `ORDER_ALREADY_PAID` | PASS |
| TC-02 | FR-24b (idempotency) | payments | RACE: 6 clicks at once with the same key: all get the same payment, one row | Same answer for all calls, one stored row | PASS |
| TC-03 | FR-25 (refund limit) | payments | RACE: two refunds of 60000 at once on a 90000 payment: only one goes through | Only one succeeds; total refunds never exceed the amount paid | PASS |
| TC-04 | FR-22/25 | payments | RACE: pay and admin cancel at the same moment never leave a paid cancelled order without a refund | No paid, cancelled order without a refund | PASS |
| TC-05 | FR-30 | delivery | RACE: accept and report at once: exactly one of them wins | Exactly one of accept or report succeeds | PASS |
| TC-06 | FR-30 / C4 | delivery | RACE: inspection time over, and many reads + a report at once: the order is accepted once, the report is refused | Accepted once; report refused after the deadline | PASS |
| TC-07 | FR-26 | delivery | RACE: the buyer pays while staff change the charge: the payment always matches the charge on the order | Paid amount equals the charge on the order | PASS |
| TC-08 | FR-32 | payouts | RACE: the admin presses "paid" 5 times at once: one wins, the farmer is paid once | One payout recorded as paid | PASS |
| TC-09 | FR-31/32 | payouts | income: commission + deduction + delivery kept; collected - refunded = owed + income; delivery profit uses the transport cost | The money identity holds | PASS |
| TC-10 | FR-25 | payments | the four totals: collected, refunded, platform income, owed to farmers | Totals are consistent | PASS |

More cases (all executed, all passed) are in section 9. Each line there is a test case: its title states the scenario and the expected behaviour.

## 9. All executed tests

This is the complete list of the 334 test titles as reported by jest on 7 December 2026. Every one passed. Where a group title exists, it is shown in bold.

### foundation.test.js (18 tests)

Module 1 foundation (login link, roles, helpers, validation).

**sign-in creates our profile (FR-1)**

- PASS: first Google login creates a general_user profile with name and e-mail in lowercase
- PASS: an e-mail in staff_allowlist becomes admin, but only for a CONFIRMED GOOGLE account
- PASS: an unconfirmed or non-Google account with a staff e-mail stays a normal user (no privilege theft)
- PASS: a user whose e-mail is added to the staff list LATER is promoted at the next me()
- PASS: a banned user is blocked with ACCOUNT_BANNED
- PASS: a signed token whose profile does not exist gets UNAUTHENTICATED
- PASS: a suspended user can still read me()
- PASS: deleting the Supabase Auth account removes our profile too

**the tables are closed to the API**

- PASS: a visitor and a logged-in user cannot read or write any table directly
- PASS: every table in public has row level security ON
- PASS: helper functions in "private" cannot be called by the API roles

**who may call which function**

- PASS: a visitor (anon) can call ONLY the public read functions
- PASS: every public function is SECURITY DEFINER with a fixed search_path (cannot be hijacked)

**my profile (FR-3f)**

- PASS: changes name, mobile (normalized) and language
- PASS: an empty mobile clears it
- PASS: rejects bad input with a clear code
- PASS: role and status cannot be set through the profile call
- PASS: a visitor cannot call it at all (permission denied before the function even runs)

### applications.test.js (26 tests)

Module 1 (FR-3, FR-4): applications, addresses, admin review, user actions.

**FR-3 farmer application**

- PASS: full flow: apply -> admin rejects -> farmer resubmits -> admin approves -> role becomes farmer
- PASS: a new photo on resubmit returns the old file path so the app can delete it
- PASS: missing photo, a path from another user, and a file that was never uploaded are rejected
- PASS: bad input: short name, bad card number, upazila from another district
- PASS: Bangla digits, spaces and lowercase in the card number are normalized (same card = same hash)
- PASS: a second application of the same kind is refused
- PASS: resubmit is only possible after rejected / correction_requested
- PASS: FR-3e: the card number is stored encrypted; only an admin can see it and every view is audited
- PASS: suspended user cannot START an application; a banned user is blocked

**FR-4 buyer application**

- PASS: apply -> reject with reason -> resubmit -> approve -> role buyer; then cannot apply as farmer
- PASS: invalid business type or mobile is rejected
- PASS: cannot have a pending farmer application AND a buyer application; a rejected one does not block
- PASS: admin list shows pending applications; filters by status

**who may use the admin functions**

- PASS: a normal user, an operator and a visitor cannot
- PASS: admin cannot suspend self or another admin; reason is required except for reinstate
- PASS: user search: text (with % and _ matched literally), role and status filters

**FR-3g addresses**

- PASS: first is default automatically; a new default replaces it; only one default exists
- PASS: deleting the default promotes another address; deleting the last leaves none
- PASS: wrong district/upazila pair, bad phone and the 10-address limit
- PASS: nobody can edit or delete someone else's address (404, same as missing)
- PASS: two defaults cannot exist even if code is wrong (database rule)

**Storage: private farmer-card bucket**

- PASS: a user can upload only into his own folder
- PASS: at most 6 files per user, and farmers/staff/suspended users cannot upload cards
- PASS: nobody can read a card photo; an admin can only right after the audited admin_card_image_path call
- PASS: the owner cannot delete the photo of a submitted application, but can delete an unused upload

**closed tables and function grants**

- PASS: the new tables and functions are not reachable by direct table access; private helpers are not callable

### public.test.js (20 tests)

Modules 2/3 (FR-5 to FR-7): public browsing and search.

**browse by place (FR-5)**

- PASS: 64 district cards with live counts; only live listings of non-banned farmers count
- PASS: district page lists its upazilas with counts; unknown district is 404; bad id is a validation error
- PASS: every district has upazilas for the dropdown (495 in total, none duplicated or blank)
- PASS: upazila info and the district / upazila lists for forms
- PASS: crops list has Bengali names and hides inactive crops
- PASS: a banned farmer's listings disappear; a suspended farmer's stay (FR-2)

**search and filters (FR-6)**

- PASS: finds by English name, Bengali name, alias and variety, ignoring case
- PASS: search text is literal: % and _ are not wildcards; SQL text is harmless
- PASS: filters by district, upazila, crop and price type
- PASS: sorting and paging; bad values are rejected
- PASS: listings without an asking price are included by default
- PASS: an empty search returns a clean empty page

**listing details (FR-7)**

- PASS: shows price, farmer and photos, marks the grade as farmer-provided, never leaks contact data
- PASS: the owner and an admin also see status and the photo check; other people get 404 for a draft
- PASS: stock status is derived: out of stock below the minimum, upcoming before the availability date
- PASS: an admin-rejected photo is hidden from the public but visible to the owner
- PASS: unknown or bad id

**retail prices (FR-33)**

- PASS: no data -> an empty list (the page says "No recent price information")
- PASS: shows crop, market, price, unit, date and source; only CURRENT observations; newest wins
- PASS: filters by district and crop; inactive markets are hidden; bad filters are rejected

### listings.test.js (49 tests)

Module 3 (FR-8 to FR-12), FR-33/34: listings, photos, prices, admin review.

**creating listings (FR-8, FR-9)**

- PASS: only an approved farmer can create; general user, buyer, admin cannot
- PASS: valid listing starts as draft; price is stored in poisha; maund = 40 kg
- PASS: packaging unit (sack) needs a stated weight; counted units need none
- PASS: price is optional ("Price negotiable"); bad prices and quantities are rejected
- PASS: minimum purchase above the stock is rejected
- PASS: district and upazila must match; unknown / inactive crop rejected
- PASS: a bad date, a too long description and a bad grade are rejected

**approval flow and visibility**

- PASS: draft and pending listings are invisible to others; owner and admin can see them
- PASS: submit needs at least one photo
- PASS: full path: draft -> pending -> admin approves -> live and visible; cannot submit twice
- PASS: reject needs a reason; the farmer sees the reason, fixes and resubmits
- PASS: only an admin can review; reviewing a non-pending listing gives 409
- PASS: two admins approving at the same moment: exactly one wins
- PASS: a banned farmer cannot be approved; a banned farmer's live listings disappear, a suspended farmer's stay

**editing, pausing, archiving**

- PASS: another farmer cannot see or change my listing (404, not 403)
- PASS: C5: changing quantity / minimum / date keeps the listing live
- PASS: C5: sending the SAME values again does not trigger a new review; a real change does
- PASS: C5: adding or deleting a photo of a live listing sends it back to review
- PASS: editing a draft stays a draft; changing the crop of a rejected listing keeps the reason
- PASS: pause hides it, resume shows it again, only valid transitions are allowed
- PASS: archive is final: no edit, no photo, no resume, hidden from browsing
- PASS: an empty edit is rejected; unknown listing id is 404; bad id is a validation error
- PASS: minimum above the stock is refused on edit; lowering the stock below the minimum is allowed (out of stock)
- PASS: suspended farmer: cannot create, submit, edit or resume, but can still pause and archive (FR-2)
- PASS: list my listings: only mine, filter by status, with photo counts

**photos and the AI-assisted check (FR-10, FR-11)**

- PASS: a file that was not uploaded, or belongs to someone else, is refused; a real upload is accepted
- PASS: at most 6 photos; a freed position is reused
- PASS: concurrent uploads never exceed 6
- PASS: camera metadata (GPS + time) is stored for the owner and hidden from the public; half a GPS pair is rejected
- PASS: AI mock: normal name = match, "mismatch" / "uncertain" / "fail" are flagged for admin review
- PASS: admin cannot approve a listing with a flagged photo; rejecting the photo returns the listing to the farmer
- PASS: admin approves a flagged photo -> listing can go live; public never sees the AI result
- PASS: changing the crop repeats the AI check on the existing photos

**Storage: public listing-images bucket**

- PASS: only an ACTIVE approved farmer can upload, only into his own folder
- PASS: a file used by a listing cannot be deleted by the owner; an unused one can

**admin: queue, take down, crops**

- PASS: take down needs a reason and a live/paused listing; farmer sees the reason
- PASS: queue: pending first, filter by status and text, farmers/buyers locked out
- PASS: crops: add (Bengali name), duplicate rejected, deactivate hides it from new listings, audited

**retail prices (FR-33, FR-34)**

- PASS: no data -> empty list; only admins can add prices
- PASS: an added price shows crop, market, price, unit, date and source; stored in poisha
- PASS: validation: future date, zero/odd price, missing source, bad unit, valid-until before the observation
- PASS: a second price for the same crop, market and day is refused (correct the first one instead)
- PASS: old observations are NOT shown as current; admin still sees them as "old"; newest current wins
- PASS: correct: changes the value, needs a reason, keeps before/after in the audit log
- PASS: expire: disappears from the board, cannot be expired or corrected twice, can be re-added
- PASS: markets: admin adds a market; duplicate in the same district is refused; inactive markets are not shown

**database rules hold even if a function had a bug**

- PASS: listing constraints
- PASS: listing_images: position 1..6 only and unique per listing
- PASS: every table in public has row level security on, and no policy exists on them

### chat.test.js (37 tests)

Module 4 (FR-13 to FR-15): chat, masking, block, report.

**hiding contact details (FR-14)**

- PASS: call me on 01712345678 please
- PASS: +880 1712-345678
- PASS: 01712 345 678
- PASS: ০১৭১২৩৪৫৬৭৮ এই নম্বরে ফোন দিন
- PASS: mail me: rahim.farmer+x@gmail.com thanks
- PASS: see https://facebook.com/rahim/page?id=5 now
- PASS: www.example.com/shop
- PASS: wa.me/8801712345678
- PASS: normal trade talk is left alone (short numbers, prices, weights, dates)
- PASS: a message is stored masked and the sender is told (wasMasked)

**starting a chat (FR-13)**

- PASS: only an approved buyer; farmer, general user, admin, visitor cannot
- PASS: starting twice gives the same chat; a second buyer gets another chat; the first message is optional
- PASS: only a LIVE listing of a farmer who is not banned (drafts, pending, paused, archived look like "not found")
- PASS: a suspended buyer cannot START a chat but can continue one that exists
- PASS: a banned user is blocked everywhere
- PASS: bad input is rejected

**sending and reading**

- PASS: both people see the same messages, "mine" is per person, the last message and unread counts update
- PASS: paging: latest page, "load earlier", and "only newer" for polling
- PASS: message length: empty, blank and over 2000 characters are rejected
- PASS: spam brake: the 31st message inside a minute is refused
- PASS: race: parallel sends are all stored, in order, with unique ids
- PASS: race: two parallel "start" calls make ONE chat

**who can see a chat (ownership = 404)**

- PASS: a stranger, another buyer, another farmer, even an admin get CONVERSATION_NOT_FOUND
- PASS: visitors cannot call any chat function
- PASS: tables are closed: direct reads through the API roles fail

**database rules**

- PASS: a chat must belong to the listing's real farmer, and a buyer cannot chat with himself
- PASS: only one chat per listing and buyer
- PASS: a report has exactly one target; reason and status are limited

**blocking (FR-15)**

- PASS: a blocked chat refuses new messages from BOTH sides; old messages stay; unblock restores it
- PASS: blocking twice is harmless; the flag must be a boolean
- PASS: chatting with a banned person is refused, history stays readable

**reports (FR-15) and admin review**

- PASS: report a listing, a message and a person; reporting twice does not duplicate
- PASS: rules: not your own listing/message, not a draft you cannot see, not a stranger's message
- PASS: a suspended user can still report (safety tool)
- PASS: only an admin reads and closes reports; closing is audited and cannot be done twice (race-safe)

**realtime push**

- PASS: a new message is broadcast on the private channel chat:<id>; a failing broadcast never breaks sending
- PASS: only the two people of a chat may listen to its channel

### buyer_documents.test.js (11 tests)

FR-4: buyer verification document.

**submitting with a document**

- PASS: a new buyer application needs a document and a type
- PASS: the file must exist and be in the caller's own folder
- PASS: suspended users cannot apply; a farmer application and a buyer one still exclude each other
- PASS: database rule: type and path come together

**resubmitting**

- PASS: keeping the document on file is allowed; replacing it returns the old path for cleanup
- PASS: a buyer without any document on file must add one when resubmitting
- PASS: only a rejected / correction-requested application can be resubmitted

**admin looks at the document**

- PASS: audited path call; only an admin; clear errors for "no application" and "no document"

**Storage rules for the private bucket**

- PASS: the owner cannot read back a submitted document; an admin can only after the audited call
- PASS: an unused upload can be listed and removed by its owner, nobody else
- PASS: upload: only an active general_user, only into his own folder, at most 6 files

### admin_overview.test.js (3 tests)

Admin dashboard numbers.

**admin_overview**

- PASS: only an admin may call it (visitor, farmer, plain user)
- PASS: counts pending work, live listings, users and the latest audit lines
- PASS: a price that is expired or old is not counted as current

### demo.test.js (5 tests)

Demo data script.

- PASS: running the seed twice gives the same result (no duplicates, no errors)
- PASS: visitors see 11 live listings with photos and today's market prices
- PASS: every demo role sees the right screen data
- PASS: the card number of a demo farmer is encrypted and the admin can reveal it (audited)
- PASS: demo_remove.sql deletes only demo data and keeps real users

### orders.test.js (49 tests)

Module 6 (FR-19 to FR-22): cart and orders.

**cart**

- PASS: add, add again (adds up), change, remove, total
- PASS: every buyer has his own cart
- PASS: quantity zero is rejected
- PASS: quantity negative is rejected
- PASS: quantity text is rejected
- PASS: quantity 4 decimals is rejected
- PASS: quantity huge is rejected
- PASS: quantity missing is rejected
- PASS: stock and minimum purchase are checked
- PASS: counted units must be whole numbers
- PASS: negotiable price, upcoming, paused, draft and banned-farmer listings cannot be added
- PASS: only approved buyers; farmer, general user, admin and visitor cannot
- PASS: suspended buyer: can look and remove, cannot add or change; banned buyer is blocked
- PASS: a line that became unavailable is shown with a problem code and blocks checkout
- PASS: at most 30 lines, even when 31 clicks arrive at the same moment

**placing orders**

- PASS: one order per farmer, snapshot, stock taken, cart emptied, history written
- PASS: the price is a snapshot: later listing changes do not change the order
- PASS: money is rounded to a whole poisha and always matches quantity x price
- PASS: the delivery address is copied (without a phone number) and survives address edits and deletion
- PASS: empty cart, missing address, somebody else's address
- PASS: all or nothing: one bad line stops every order and changes no stock
- PASS: farmer, general user, admin and visitor cannot place; suspended buyer cannot start a new order
- PASS: race: two buyers want the same last stock, only one gets it
- PASS: race: many buyers, stock never goes below zero and equals what is left after the orders
- PASS: double click: the same buyer placing twice makes one order

**buyer: my orders, cancel**

- PASS: list and detail show only my own orders; others get 404
- PASS: cancel while placed: stock comes back, history is written
- PASS: cancelling twice, or after the farmer accepted, is refused and returns stock only once
- PASS: only the buyer of the order can cancel it
- PASS: a suspended buyer can still cancel (that finishes old work); a banned buyer cannot
- PASS: badge: a status change is "unread" for the buyer until he opens the order

**farmer: received orders, accept, reject**

- PASS: a farmer sees only his own orders and a waiting-for-answer badge
- PASS: accept: status changes, stock stays taken
- PASS: reject needs a reason, gives stock back, and the buyer can read the reason
- PASS: other farmers, buyers and visitors cannot answer an order
- PASS: a suspended farmer can still answer existing orders; a banned one cannot
- PASS: race: the farmer accepts while the buyer cancels, exactly one wins and stock matches
- PASS: race: reject and cancel at the same moment return the stock only once

**admin**

- PASS: sees all orders with names, filters, counts and search by number or name
- PASS: paging with beforeId and limit
- PASS: detail shows who did what, and never a phone number or e-mail address
- PASS: buyers, farmers, general users, operators and visitors cannot use the admin functions
- PASS: admin cancel: needs a reason, returns stock, is written to the audit log; works on placed and accepted
- PASS: admin_complete_order is closed (Module 8): completing needs the delivery flow; a completed order cannot be cancelled
- PASS: race: two admins cancel the same order, stock returns once

**database rules**

- PASS: tables are closed to the API roles
- PASS: order history can never be changed or deleted
- PASS: constraints: money, reason, duplicates, quantity
- PASS: an order needs a real farmer and a real buyer profile

### payments.test.js (61 tests)

Module 7 (FR-23 to FR-25): mock payment, refunds, commission.

**pay_order**

- PASS: buyer pays an accepted order: paid, amounts and snapshot are right, audited, order shows the status
- PASS: only an ACCEPTED order can be paid (placed, rejected, cancelled cannot)
- PASS: only the buyer of the order: other buyer gets 404, farmer / admin / general user are forbidden, visitor is blocked
- PASS: input is validated
- PASS: card or phone numbers sent by mistake are ignored, never stored
- PASS: failed demo payment: status failed, order can be paid again, failed attempt is kept
- PASS: several failed attempts are fine, then one success
- PASS: a paid order cannot be paid twice
- PASS: same idempotency key = same answer, nothing new (double click)
- PASS: a failed answer is replayed for the same key; a new key is a new attempt
- PASS: RACE: 6 clicks at once without a key: exactly one payment is paid, the others get ORDER_ALREADY_PAID
- PASS: RACE: 6 clicks at once with the same key: all get the same payment, one row
- PASS: RACE: two tabs with different methods and keys: one wins
- PASS: RACE: pay and admin cancel at the same moment never leave a paid cancelled order without a refund
- PASS: a pending payment is reused, never doubled (FR-24c), and keeps its commission snapshot
- PASS: the commission snapshot: a new percentage only affects new payments
- PASS: commission is rounded to a whole poisha
- PASS: a suspended buyer can still pay an order that is already accepted; a banned buyer cannot
- PASS: the provider answer is only trusted when order reference, amount and currency match (FR-24a)
- PASS: the payment tables are closed: nobody can read or write them through the API roles

**database rules (constraints)**

- PASS: one live payment per order; failed ones do not count
- PASS: refunded can never be more than the amount; status and refunded amount must agree
- PASS: commission and farmer net must be consistent with the amount
- PASS: refund rows cannot be changed or deleted

**what each person sees on an order**

- PASS: farmer sees what he will receive after commission (estimate first, then the real snapshot); buyer never sees commission
- PASS: farmer does not see how the buyer paid; farmerMoney only on accepted / completed orders
- PASS: admin sees the full money split of a payment
- PASS: other people cannot see the payment of an order

**receipt**

- PASS: the buyer gets the receipt of a paid order; unpaid, other buyer, farmer, admin and visitor cannot
- PASS: after a refund the receipt shows the refund lines, without the admin reason

**admin refund**

- PASS: full refund (no amount): status refunded, refund row written, audited
- PASS: partial refunds keep status "paid" until everything is refunded; never more than was paid
- PASS: no amount after a partial refund refunds exactly what is left
- PASS: a reason is required; the amount must be a positive whole number of poisha
- PASS: only a PAID payment can be refunded (not pending, not failed); unknown payment is 404
- PASS: only an admin can refund
- PASS: RACE: two refunds of 60000 at once on a 90000 payment: only one goes through
- PASS: RACE: five full refunds at once: one refund row, never more than was paid
- PASS: RACE: many partial refunds at once never add up to more than the amount
- PASS: refund after "completed" is allowed (money back after a dispute)

**admin: complete and cancel orders that have payments**

- PASS: admin_complete_order is closed since Module 8: completing goes through the delivery flow (DECISIONS #45)
- PASS: a completed order cannot be paid again
- PASS: cancelling an UNPAID accepted order refunds nothing
- PASS: cancelling a PAID order refunds it in full in the same transaction: stock back, refund row, two audit rows
- PASS: cancelling a PARTLY refunded paid order refunds only what is left
- PASS: cancelling an order with a pending payment closes that payment as failed
- PASS: a cancelled order that was refunded cannot be paid
- PASS: RACE: two admins cancel a paid order at once: one refund, the second gets INVALID_ORDER_STATE
- PASS: RACE: a refund and a cancel at once: the buyer gets back exactly the amount, once

**admin: payments list, detail and totals**

- PASS: the four totals: collected, refunded, platform income, owed to farmers
- PASS: a full refund moves all the money out of income and farmer share
- PASS: totals use the snapshot of each payment, not today's commission
- PASS: list rows: names, order number, money; no phone number or e-mail; filter by status
- PASS: search: payment number, order number, bare number, buyer / farmer name, provider reference
- PASS: pages: limit + beforeId
- PASS: empty list: zero totals
- PASS: detail: refunds with reason and admin name; unknown id is 404
- PASS: buyers, farmers, general users, operators and visitors cannot use the admin payment functions

**admin: commission setting**

- PASS: default 5%, change is saved and audited, same value writes nothing
- PASS: 0% and 50% are allowed; more than 50%, negative, too many decimals, text, missing are not
- PASS: RACE: two admins change the commission at once: a valid value is kept and every change is audited

### delivery.test.js (31 tests)

Module 8 (FR-26 to FR-30): delivery, pickup, shipment, inspection, complaints.

**the whole flow**

- PASS: placed -> accepted -> charge -> paid -> ready -> vehicle -> pickup -> on the way -> delivered -> accepted -> payout pending

**settings and routes**

- PASS: only the admin changes delivery settings; values are checked and the change is audited
- PASS: a route with its own rate beats the default; a route marked "not supported" blocks new orders

**staff_set_delivery: charge and dates**

- PASS: admin and operator can; buyers, farmers, general users and visitors cannot
- PASS: checks: dates, order state, unknown order; charge 0 is allowed
- PASS: the charge can be corrected until the buyer starts paying; then it is locked
- PASS: the farmer never sees the delivery charge; the buyer does; the receipt has the charge line

**vehicles**

- PASS: staff manage the list; inactive vehicles cannot be assigned; plates are unique

**farmer: pickup details and "ready"**

- PASS: only the farmer of the order; the order must be paid; ready is stored

**staff: vehicle and pickup record**

- PASS: the order of steps is enforced
- PASS: pickup lines must be complete, unique and never more than ordered; grade is checked
- PASS: less than ordered: the buyer gets the missing product money back at once; the farmer is paid for what was taken
- PASS: full quantity: no refund at all
- PASS: after the pickup the admin cannot cancel the order any more (the goods are with us)

**on the way and delivered**

- PASS: transitions are enforced; delivered needs a recipient name or a photo and starts the inspection time
- PASS: the transport cost is only for staff and is part of the delivery profit

**buyer: accept or report a problem**

- PASS: only the buyer of the order, only after delivery; accepting twice is refused
- PASS: a problem report: checked input, once only, blocks acceptance, and the buyer can attach his own photo
- PASS: inspection time over: no complaint any more, and the order is accepted by itself (no scheduler: the next read does it)
- PASS: an open complaint is never auto-accepted

**admin: resolve a complaint**

- PASS: refund: partial product refund, then the order is closed and the payout counts the refund
- PASS: rejected: no refund, the order is closed and the farmer gets his full amount
- PASS: a complaint refund with no amount returns all the PRODUCT money (the delivery charge stays); nothing is left to pay the farmer: no payout row

**races**

- PASS: RACE: the buyer double-clicks accept: one wins, one payout
- PASS: RACE: accept and report at once: exactly one of them wins
- PASS: RACE: inspection time over, and many reads + a report at once: the order is accepted once, the report is refused
- PASS: RACE: the buyer pays while staff change the charge: the payment always matches the charge on the order
- PASS: RACE: two admins resolve the same complaint: one wins

**visitors and database rules**

- PASS: visitors cannot call any new delivery function
- PASS: the new tables are closed to the API roles, and the history tables are append-only
- PASS: the database refuses a delivered shipment without proof, and a second shipment for one order

### payouts.test.js (24 tests)

Module 9 (FR-31, FR-32): payout details, payouts, income.

**farmer payout details**

- PASS: bKash / Nagad need a mobile number, bank needs bank name and account number; only farmers can save
- PASS: the full number is stored encrypted and never returned; changing anything needs a new check, saving the same details does not
- PASS: the admin verifies and reveals; the reveal is audited; operators, buyers, farmers and visitors cannot

**payout creation and the farmer settlement**

- PASS: a payout is created (pending) when the order is accepted, with the farmer money rule
- PASS: the flat transport deduction is taken from the farmer, but never more than his share
- PASS: each farmer sees only his own settlement; only farmers can open it
- PASS: the farmer never sees the buyer, the delivery charge or the other farmers in his settlement

**admin_payout_action**

- PASS: only the admin; unknown payout is 404; the input is checked
- PASS: the normal path: pending -> processing -> paid, with the provider reference, history and audit rows
- PASS: pending can go straight to paid; paid is final except "reversed"; wrong steps are refused
- PASS: failed (reason needed) can be tried again; reversed (reason needed) makes a new pending payout
- PASS: processing and paid need VERIFIED payout details
- PASS: history is append-only

**refunds and payouts**

- PASS: a refund while the payout is pending changes the payout amount
- PASS: a delivery-money refund never reduces the farmer
- PASS: refunding the whole product while pending cancels the payout (nothing to pay)
- PASS: once the payout is processing or paid, a refund is refused (REFUND_AFTER_PAYOUT)

**races**

- PASS: RACE: the admin presses "paid" 5 times at once: one wins, the farmer is paid once
- PASS: RACE: "paid" and a refund at once: either the farmer is paid the right amount, or the refund goes first; never both wrong
- PASS: RACE: paid and processing at once: the farmer ends up paid or processing, never twice paid
- PASS: the database allows only one live payout per order

**admin payout list and income**

- PASS: list: counts, filter, search by order / farmer / reference, totals, pages; staff only the admin
- PASS: income: commission + deduction + delivery kept; collected - refunded = owed + income; delivery profit uses the transport cost
- PASS: the payout tables are closed to the API roles

## 10. Bug fixes and validation (from the commit history and decisions)

These fixes are recorded in the repository. They are listed as evidence of defects found during development, not as executed test results.

| Date | Commit or decision | Issue | Fix |
|---|---|---|---|
| 20 Nov 2026 | `06fa670`, DECISIONS #27 | Some upazila dropdowns were empty (54 of 64 districts had no upazilas) | Migration 010 added all 493 upazilas |
| 20 Nov 2026 | `874d6bd`, DECISIONS #28 | Admin entry was on the public login page | Separate `/admin/login`; admin button removed |
| 24 Nov 2026 | `1be44c6`, DECISIONS #30 | Sign-up and login appeared "not working" (Google provider not enabled, rejected addresses, no feedback) | Login reworked: Google button only when enabled, duplicate e-mail message, forgot/reset password, resend confirmation, banned notice, return to wanted page |
| 24 Nov 2026 | `800eac9` | Listing page hid the message button from visitors | Button shown to visitors too |
| 24 Nov 2026 | `78b0365` | Sign-up role radio buttons stretched full width | CSS fix |
| 2 Dec 2026 | DECISIONS #45 | Old tests used the retired `admin_complete_order` shortcut | Tests now use a helper; each change recorded |
| 2 Dec 2026 | live verification of 016 | Hash comparison of 16 older function bodies differed live vs local | Differences were only SQL comments (checked for 8 by stripping comments and whitespace); the 62 new functions matched exactly |

## 11. Known issues and limits

- No automated UI tests; no recorded 390 px phone check (a project rule) for every page.
- Automatic acceptance after the inspection period runs lazily (no scheduler), so the stored status can lag until someone opens a page (DECISIONS #48). The behaviour is tested, a real scheduler is not.
- The shim imitates Supabase; real Supabase behaviour (for example Realtime channel authorization, Storage signed URLs, Auth e-mail) was checked manually only, if at all.
- `README.md` still says "121 tests" in section 4 while the suite has 334 (documentation inconsistency, see REPORT-CHECKLIST.md).
- The old Supabase project that was paused is not part of the system.

## 12. Proposed tests (NOT executed)

The following tests are **proposals**. None of them has been written or run.

| ID | Proposed test | Purpose | Suggested tool |
|---|---|---|---|
| PT-01 | Browser test of sign-up, login, logout and password reset against a Supabase test project | Cover real Supabase Auth | Playwright |
| PT-02 | End-to-end order journey as buyer, farmer, operator and admin in the browser | Check that pages and database agree | Playwright |
| PT-03 | Phone-width (390 px) layout check of every page | Project design rule | Playwright screenshots |
| PT-04 | Bangla/English parity check of `bn.json` and `en.json` (same keys) and of error codes against `errors.*` | A new code must be in both files | Small node script or unit test |
| PT-05 | Realtime chat check with two browsers | Verify the private channel policy on real Supabase | Playwright |
| PT-06 | Storage policy check with real tokens (upload to another user's folder must fail) | Confirm real Storage behaviour | Script with supabase-js |
| PT-07 | Scheduled job test for automatic acceptance (`pg_cron`) once a scheduler is added | Verify deadline accuracy | SQL test |
| PT-08 | Load test of search and listing pages | Check free-tier limits | k6 |
| PT-09 | Accessibility check (labels, contrast, keyboard) | Quality | axe or Lighthouse |

## 13. Rules followed in this document

No test result, percentage, coverage figure or performance figure has been invented. The only executed results are the jest run described in section 1.
