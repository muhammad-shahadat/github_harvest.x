# Harvest.x API and Supabase Operations Documentation

> Part of the project report in `docs/project-report/`. Main report: [PROJECT-REPORT.md](PROJECT-REPORT.md). Database details: [DATABASE-DOCUMENTATION.md](DATABASE-DOCUMENTATION.md).

## 1. Important note: there is no custom REST API

Harvest.x has **no Express/Node server and no REST endpoints**. An Express server existed in the first version and was removed on 20 November 2026 (DECISIONS #22). Today the browser talks to Supabase directly:

| Mechanism | Supabase service | Used for |
|---|---|---|
| `supabase.rpc(name, { p })` | PostgREST calling a SQL function | All business operations (107 route keys, see section 4) |
| `supabase.auth.*` | Supabase Auth | Google sign-in, e-mail/password sign-up and login, password reset |
| `supabase.storage.from(bucket)` | Supabase Storage | Photo and document upload, signed links |
| `supabase.channel('chat:<id>')` | Supabase Realtime | "Look now" signal for new chat messages |

The paths such as `GET /api/orders/12` that appear in the page code are **not HTTP endpoints**. `client/src/api.js` keeps this old call style so the pages stay simple, and turns each path into one `supabase.rpc` call through a route table (107 entries). This document lists the real operations.

## 2. Supabase client configuration

- File: `client/src/supabase.js`. One client is created with `createClient(url, publishableKey, { auth: { persistSession: true, autoRefreshToken: true, detectSessionInUrl: true } })`.
- The URL and the **publishable** key come from `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`. The publishable key is designed to be public. The secret / service-role key and the database password are never used in the client or stored in the repository. No key value is reproduced in this report.
- `client/.env.example` documents the variables. `VITE_HIDE_DEMO=true` hides the demo-account box; `VITE_GOOGLE_LOGIN` can force the Google button on or off.
- `fetchGoogleEnabled()` reads the public Supabase Auth settings so the Google button is shown only if the provider is on.
- Security rests in the database, not the key: tables are closed (RLS on, no policy) and only the granted functions can be called.

## 3. Authentication operations

All are in `client/src/AuthContext.jsx` and use Supabase Auth.

| Operation | Supabase call | Notes |
|---|---|---|
| Google sign-in | `auth.signInWithOAuth({ provider: 'google' })` | Redirects back to the same page. The Google button appears only if the provider is enabled. |
| E-mail + password login | `auth.signInWithPassword` | The role still comes from the database. |
| Sign-up | `auth.signUp` with `full_name` and an optional `intent` (farmer or buyer) | With "Confirm email" on there is no session until the link is opened. The code detects an e-mail that already has an account (empty identities list) and tells the person. |
| Resend confirmation | `auth.resend({ type: 'signup' })` | |
| Forgot password | `auth.resetPasswordForEmail` | The e-mail link signs the person in and fires `PASSWORD_RECOVERY`; the app opens `/reset-password`. |
| Change password | `auth.updateUser({ password })` | Used by `/reset-password` and the profile page. |
| Sign out | `auth.signOut` | Also called automatically when the database refuses the session (banned, deleted). |
| Who am I | `rpc('me')` | Returns role, status and profile. **The role is never read from the token.** |
| Admin sign-in | Same login on `/admin/login`, then a check | Signs out any account whose database role is not `admin`. |

After sign-in the function `private.cur_user` links the Supabase user (`auth_id`) to `public.users`. Admin and operator roles are given only to Google-confirmed e-mails in `staff_allowlist`.

## 4. Database operations (RPC)

Each row is one entry of the route table in `client/src/api.js`. "UI route key" is the old-style path used by the pages. All functions take **one** JSON argument `p` and return JSON. "Who may call" is derived from the route prefix and from the grants (only nine functions are open to visitors). The precise role check is inside each function (`need_role`, `need_active`, ownership checks).

### Account and locations

| UI route key | Supabase function | Who may call |
|---|---|---|
| `GET /api/auth/me` | `me` | Signed-in user; role checked inside the function |
| `PATCH /api/me` | `update_me` | Signed-in user; role checked inside the function |
| `GET /api/districts` | `list_districts` | Visitor (anon) allowed |
| `GET /api/districts/{id}/upazilas` | `list_upazilas` | Visitor (anon) allowed |
| `GET /api/crops` | `list_crops` | Visitor (anon) allowed |
| `GET /api/addresses` | `list_addresses` | Signed-in user; role checked inside the function |
| `POST /api/addresses` | `create_address` | Signed-in user; role checked inside the function |
| `PUT /api/addresses/{id}` | `update_address` | Signed-in user; role checked inside the function |
| `DELETE /api/addresses/{id}` | `delete_address` | Signed-in user; role checked inside the function |

### Public browsing and search

| UI route key | Supabase function | Who may call |
|---|---|---|
| `GET /api/browse/districts` | `browse_districts` | Visitor (anon) allowed |
| `GET /api/browse/districts/{id}` | `browse_district` | Visitor (anon) allowed |
| `GET /api/browse/upazilas/{id}` | `browse_upazila` | Visitor (anon) allowed |
| `GET /api/listings` | `search_listings` | Visitor (anon) allowed |
| `GET /api/listings/{id}` | `get_listing` | Visitor (anon) allowed |
| `GET /api/retail-prices` | `retail_prices` | Visitor (anon) allowed |

### Applications and verification

| UI route key | Supabase function | Who may call |
|---|---|---|
| `GET /api/farmer/application` | `get_farmer_application` | Signed-in user (a general user applies; resubmission by the applicant) |
| `POST /api/farmer/application` | `submit_farmer_application (+private upload)` | Signed-in user (a general user applies; resubmission by the applicant) |
| `PUT /api/farmer/application` | `resubmit_farmer_application (+private upload)` | Signed-in user (a general user applies; resubmission by the applicant) |
| `GET /api/buyer/application` | `get_buyer_application` | Signed-in user (a general user applies; resubmission by the applicant) |
| `POST /api/buyer/application` | `submit_buyer_application (+private upload)` | Signed-in user (a general user applies; resubmission by the applicant) |
| `PUT /api/buyer/application` | `resubmit_buyer_application (+private upload)` | Signed-in user (a general user applies; resubmission by the applicant) |
| `GET /api/admin/overview` | `admin_overview` | Admin |
| `GET /api/admin/applications/{kind}` | `admin_list_applications` | Admin |
| `GET /api/admin/applications/{kind}/{id}` | `admin_get_application` | Admin |
| `POST /api/admin/applications/{kind}/{id}/review` | `admin_review_application` | Admin |
| `GET /api/admin/farmers/{id}/card-number` | `admin_reveal_card_number` | Admin |
| `GET /api/admin/users` | `admin_list_users` | Admin |
| `POST /api/admin/users/{id}/{action}` | `admin_user_action` | Admin |

### Farmer listings and review

| UI route key | Supabase function | Who may call |
|---|---|---|
| `GET /api/farmer/listings` | `farmer_list_listings` | Farmer |
| `POST /api/farmer/listings` | `farmer_create_listing` | Farmer |
| `PATCH /api/farmer/listings/{id}` | `farmer_update_listing` | Farmer |
| `POST /api/farmer/listings/{id}/{action}` | `farmer_listing_action` | Farmer |
| `POST /api/farmer/listings/{id}/images` | `farmer_add_listing_image (+public upload)` | Farmer |
| `DELETE /api/farmer/listings/{id}/images/{id}` | `farmer_delete_listing_image (+file delete)` | Farmer |
| `GET /api/admin/listings` | `admin_list_listings` | Admin |
| `GET /api/admin/listings/{id}` | `admin_get_listing` | Admin |
| `POST /api/admin/listings/{id}/review` | `admin_review_listing` | Admin |
| `POST /api/admin/listings/{id}/takedown` | `admin_takedown_listing` | Admin |
| `GET /api/admin/flagged-images` | `admin_flagged_images` | Admin |
| `POST /api/admin/listing-images/{id}/review` | `admin_review_listing_image` | Admin |

### Chat and reports

| UI route key | Supabase function | Who may call |
|---|---|---|
| `POST /api/conversations` | `start_conversation` | Signed-in user; role checked inside the function |
| `GET /api/conversations` | `list_conversations` | Signed-in user; role checked inside the function |
| `GET /api/conversations/unread` | `unread_count` | Signed-in user; role checked inside the function |
| `GET /api/conversations/{id}` | `get_conversation` | Signed-in user; role checked inside the function |
| `POST /api/conversations/{id}/messages` | `send_message` | Signed-in user; role checked inside the function |
| `POST /api/conversations/{id}/block` | `set_chat_block` | Signed-in user; role checked inside the function |
| `POST /api/reports` | `report_content` | Signed-in user; role checked inside the function |
| `GET /api/admin/reports` | `admin_list_reports` | Admin |
| `POST /api/admin/reports/{id}/resolve` | `admin_resolve_report` | Admin |

### Cart, orders and refunds/payments

| UI route key | Supabase function | Who may call |
|---|---|---|
| `GET /api/cart` | `get_cart` | Signed-in user; role checked inside the function |
| `POST /api/cart` | `cart_add` | Signed-in user; role checked inside the function |
| `PUT /api/cart/{id}` | `cart_set` | Signed-in user; role checked inside the function |
| `DELETE /api/cart/{id}` | `cart_remove` | Signed-in user; role checked inside the function |
| `POST /api/orders` | `place_order` | Signed-in user; role checked inside the function |
| `GET /api/orders/unread` | `orders_unread` | Signed-in user; role checked inside the function |
| `GET /api/orders` | `list_my_orders` | Signed-in user; role checked inside the function |
| `GET /api/orders/{id}` | `get_order` | Signed-in user; role checked inside the function |
| `POST /api/orders/{id}/cancel` | `cancel_order` | Signed-in user; role checked inside the function |
| `GET /api/farmer/orders` | `list_farmer_orders` | Farmer |
| `POST /api/farmer/orders/{id}/accept` | `farmer_accept_order` | Farmer |
| `POST /api/farmer/orders/{id}/reject` | `farmer_reject_order` | Farmer |
| `GET /api/admin/orders` | `admin_list_orders` | Admin |
| `GET /api/admin/orders/{id}` | `admin_get_order` | Admin |
| `POST /api/admin/orders/{id}/cancel` | `admin_cancel_order` | Admin |
| `POST /api/admin/orders/{id}/complete` | `admin_complete_order` | Admin |
| `POST /api/orders/{id}/pay` | `pay_order` | Signed-in user; role checked inside the function |
| `GET /api/orders/{id}/receipt` | `get_receipt` | Signed-in user; role checked inside the function |
| `GET /api/admin/payments` | `admin_list_payments` | Admin |
| `GET /api/admin/payments/{id}` | `admin_get_payment` | Admin |
| `POST /api/admin/payments/{id}/refund` | `admin_refund` | Admin |
| `GET /api/admin/settings` | `admin_get_settings` | Admin |
| `PUT /api/admin/settings/commission` | `admin_set_commission` | Admin |
| `POST /api/farmer/orders/{id}/pickup` | `farmer_save_pickup` | Farmer |
| `POST /api/orders/{id}/accept-delivery` | `buyer_accept_delivery` | Signed-in user; role checked inside the function |
| `POST /api/orders/{id}/report-problem` | `buyer_report_problem (+proof upload)` | Signed-in user; role checked inside the function |
| `PUT /api/admin/settings/delivery` | `admin_set_delivery_settings` | Admin |
| `GET /api/farmer/payout-details` | `farmer_get_payout_details` | Farmer |
| `PUT /api/farmer/payout-details` | `farmer_save_payout_details` | Farmer |
| `GET /api/farmer/payouts` | `list_my_payouts` | Farmer |
| `GET /api/admin/farmers/{id}/payout-number` | `admin_reveal_payout_number` | Admin |
| `GET /api/admin/payouts` | `admin_list_payouts` | Admin |
| `GET /api/admin/payouts/{id}` | `admin_get_payout` | Admin |
| `POST /api/admin/payouts/{id}/action` | `admin_payout_action` | Admin |

### Delivery and complaints

| UI route key | Supabase function | Who may call |
|---|---|---|
| `GET /api/staff/deliveries` | `staff_list_deliveries` | Admin or operator |
| `GET /api/staff/orders/{id}` | `staff_get_order` | Admin or operator |
| `POST /api/staff/orders/{id}/delivery` | `staff_set_delivery` | Admin or operator |
| `POST /api/staff/orders/{id}/vehicle` | `staff_assign_vehicle` | Admin or operator |
| `POST /api/staff/orders/{id}/pickup` | `staff_record_pickup (+proof upload)` | Admin or operator |
| `POST /api/staff/orders/{id}/shipment` | `staff_update_shipment (+proof upload)` | Admin or operator |
| `POST /api/staff/orders/{id}/transport-cost` | `staff_set_transport_cost` | Admin or operator |
| `GET /api/staff/vehicles` | `staff_list_vehicles` | Admin or operator |
| `POST /api/staff/vehicles` | `staff_save_vehicle` | Admin or operator |
| `POST /api/admin/complaints/{id}/resolve` | `admin_resolve_complaint` | Admin |
| `GET /api/admin/routes` | `admin_list_routes` | Admin |
| `POST /api/admin/routes` | `admin_save_route` | Admin |

### Payout and income

| UI route key | Supabase function | Who may call |
|---|---|---|
| `POST /api/admin/farmers/{id}/verify-payout-details` | `admin_verify_payout_details` | Admin |
| `GET /api/admin/income` | `admin_income` | Admin |

### Catalog and retail prices (admin)

| UI route key | Supabase function | Who may call |
|---|---|---|
| `GET /api/admin/crops` | `admin_list_crops` | Admin |
| `POST /api/admin/crops` | `admin_create_crop` | Admin |
| `PATCH /api/admin/crops/{id}` | `admin_update_crop` | Admin |
| `GET /api/admin/markets` | `admin_list_markets` | Admin |
| `POST /api/admin/markets` | `admin_create_market` | Admin |
| `PATCH /api/admin/markets/{id}` | `admin_update_market` | Admin |
| `GET /api/admin/retail-prices` | `admin_list_retail_prices` | Admin |
| `POST /api/admin/retail-prices` | `admin_create_retail_price` | Admin |
| `PATCH /api/admin/retail-prices/{id}` | `admin_correct_retail_price` | Admin |
| `POST /api/admin/retail-prices/{id}/expire` | `admin_expire_retail_price` | Admin |

### 4.1 Example operations in detail

| Operation | Function | Input (JSON fields `p`) | Output | Main tables | Errors raised (examples) |
|---|---|---|---|---|---|
| Add to cart | `cart_add` | `listingId`, quantity | cart state | cart_items, listings | `NOT_ENOUGH_STOCK`, `PRICE_NEGOTIABLE`, `QUANTITY_BELOW_MINIMUM`, `CART_FULL` |
| Place order | `place_order` | `addressId`, `note` | created orders (one per farmer) | orders, order_items, order_events, listings | `CART_EMPTY`, `CART_HAS_PROBLEMS`, `ADDRESS_NOT_FOUND`, `NOT_ENOUGH_STOCK`, `ROUTE_NOT_SUPPORTED` |
| Pay (mock) | `pay_order` | `orderId`, `method`, `idempotencyKey`, `simulateFailure` | payment result, `replayed` flag | payments, orders | `ORDER_ALREADY_PAID`, `DELIVERY_CHARGE_REQUIRED`, `PAYMENT_VERIFICATION_FAILED` |
| Refund | `admin_refund` | `paymentId`, `reason`, `amountPoisha`, `target` | refund record | refunds, payments, audit_logs | `REFUND_EXCEEDS_PAID`, `INVALID_PAYMENT_STATE`, `REFUND_AFTER_PAYOUT` |
| Record pickup | `staff_record_pickup` | `orderId`, `packageCount`, `grade`, `note`, `proofPath`, per-item quantities | pickup record, shortage refund if any | pickup_items, settlements, shipments, shipment_events | `NOT_READY_FOR_PICKUP`, `VEHICLE_REQUIRED`, `FILE_NOT_FOUND` |
| Report a problem | `buyer_report_problem` | `orderId`, `kind`, `details`, `photoPath` | complaint | complaints, orders | `INSPECTION_CLOSED`, `COMPLAINT_EXISTS`, `FILE_NOT_FOUND` |
| Record payout step | `admin_payout_action` | `payoutId`, `action`, `reference`, `reason` | updated payout | payouts, payout_events, audit_logs | `PAYOUT_DETAILS_NOT_VERIFIED`, `INVALID_PAYOUT_STATE`, `NOTHING_TO_PAY` |
| Send chat message | `send_message` | `conversationId`, `body` | message, `wasMasked` flag | messages, conversations | `CHAT_BLOCKED`, `CHAT_UNAVAILABLE`, `TOO_MANY_MESSAGES` |
| Create listing | `farmer_create_listing` | `cropId`, `variety`, `description`, `districtId`, `upazilaId`, `village`, `unit`, `packWeightKg`, `quantityAvailable`, `minPurchaseQty`, `availableFrom`, `askingPriceBdt`, `farmerGrade` | listing (draft) | listings | validation errors (see 6) |

The field lists were read from the `private.j_*` validation calls in the migrations. Output shapes are JSON objects built inside the functions; they are not reproduced field by field here.

## 5. Storage operations

All uploads use `upload(bucket, file)` in `api.js`. It accepts only JPG, PNG or WebP, uses a path of the form `<user id>/<random id>.<ext>` (so each person writes only in their own folder), and never overwrites (`upsert: false`). The principle is **upload first, then register the path with a function that checks the file exists in the caller's own folder**; if the function refuses, the new file is deleted again.

| Flow | Bucket | Steps |
|---|---|---|
| Farmer application card photo | `farmer-cards` (private) | upload, then `submit_farmer_application` or `resubmit_farmer_application`; an old replaced photo is removed |
| Buyer verification document | `buyer-documents` (private) | upload, then `submit_buyer_application` or `resubmit_buyer_application` |
| Listing photo | `listing-images` (public) | compress in the browser (`imageTools.js`, about 1600 px), upload, then `farmer_add_listing_image` (runs the mock AI check and the photo limit) |
| Pickup, delivery and complaint proof | `delivery-proofs` (private) | upload, then `staff_record_pickup`, `staff_update_shipment` or `buyer_report_problem` |
| Admin viewing a private file | private buckets | `admin_card_image_path` or `admin_buyer_document_path` writes an audit row, then the app creates a **60-second signed URL**. Proof photos: `get_proof_path` checks permission first. |

## 6. Realtime (chat)

`client/src/pages/Chat.jsx` subscribes to the private channel `chat:<conversation id>` with `supabase.channel(..., { config: { private: true } })`. The channel is authorized by the policy `chat_listen` on `realtime.messages` (helper `private.can_listen_chat`). The signal only tells the page to look again. The page also polls for newer messages **every 8 seconds**, so chat works when websockets are blocked.

## 7. Error handling

The SQL functions raise errors through `private.fail(CODE, status, details)`. Supabase returns them in the error object and `client/src/api.js` converts them:

| Condition | Supabase error | Converted to |
|---|---|---|
| Application error (the normal case) | PostgreSQL `P0001`: `message` = code, `hint` = HTTP-like status, `detail` = JSON field list | `ApiError(status, code, message, details)` |
| Permission denied (not signed in or session ended) | PostgreSQL `42501` | `ApiError(401, 'UNAUTHENTICATED')`; if a session exists the event `hx-unauthorized` signs the user out |
| Network failure | no error code, message contains fetch/network | `ApiError(0, 'NETWORK_ERROR')` |
| Anything else | other | `ApiError(status or 500, 'UNKNOWN')` |
| Storage upload refused | storage error | `INVALID_IMAGE` (400) or `IMAGE_TOO_LARGE` (413) |

Error codes are English constants (for example `LISTING_NOT_FOUND`). `client/src/i18n.js` translates `errors.<CODE>` into Bangla or English from `client/src/locales/bn.json` and `en.json`. A new code must be added to both files (project rule). Other people's rows return a `*_NOT_FOUND` (404) rather than 403.

## 8. Data validation

- **Server side (authoritative):** helper functions `private.j_text`, `j_int`, `j_dec`, `j_enum`, `j_date` and others check every field of `p` (type, length, range, allowed values) and raise `VALIDATION_ERROR` with a list of fields. Tables add CHECK, UNIQUE, partial unique and composite foreign-key constraints (96 CHECK constraints).
- **Client side (convenience):** `client/src/format.js` converts amounts with `bdtToPoisha` (Bangla digits accepted, whole poisha only) and `formatBdt`; `imageTools.js` compresses images; forms use the browser's own input types.
- Money is whole poisha; quantity is `numeric(12,3)` kg.

## 9. Request and response handling

1. A page calls `api('/api/...', { method, body | form })`.
2. `api()` splits the query string into an object, finds the first matching entry in the route table and runs its handler. An unknown path gives `ApiError(404, 'NOT_FOUND')`.
3. The handler calls `rpc(name, p)` (and first uploads files if needed).
4. `rpc()` returns `res.data` (JSON) or throws the converted `ApiError`.
5. Pages show errors with `errorMessage(err)` in the current language.

Dates are stored in UTC and shown in Asia/Dhaka by `formatDate`.

## 10. Edge Functions

None. The repository contains no Edge Function. The project rule is to use them only if something cannot be done in SQL.

## 11. What was not verified

- Live responses of the deployed project were not called during this report because the Supabase tools gave a permission error. The operations above are documented from the source code and the migrations.
- Output JSON shapes are not listed field by field.
- No Postman collection exists and none was used.
