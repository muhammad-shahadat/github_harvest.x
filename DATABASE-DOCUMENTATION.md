# Harvest.x Database Documentation

> Part of the project report in `docs/project-report/`. Main report: [PROJECT-REPORT.md](PROJECT-REPORT.md).

## 1. Evidence and limitations

| Item | Statement |
|---|---|
| Source of this document | The 16 migration files in `supabase/migrations/` (001 to 016) were replayed on a local PostgreSQL 16 database together with `supabase/tests/supabase_shim.sql` (a small imitation of the Supabase `auth`, `storage`, `vault` and `realtime` parts). Tables, columns, constraints, indexes, triggers, enumerated types, grants and policies below were **read from that database with SQL queries**, not written from memory. |
| Live Supabase project | The live project (`harvest.x`) was checked on 2 December 2026 while the migrations were applied (function-body hash comparison for migration 016, security advisor, and a rolled-back smoke test). During the preparation of this report the Supabase tools returned a permission error, so the live schema could **not be re-read again**. Anything that depends on the live project after 2 December 2026 is **unverified**. |
| Data | The local database is empty except for seed data. Row counts of the live project are not part of this document. |
| Not in this document | Row Level Security *policies on `public` tables* (there are none by design, see section 5), Edge Functions (none exist in the repository), secrets and keys. |

## 2. Overview

| Measure | Value | How it was obtained |
|---|---|---|
| Tables in schema `public` | 35 | `information_schema.tables` after replaying 001 to 016 |
| Tables with Row Level Security enabled | 35 of 35 | `pg_class.relrowsecurity` |
| Policies on `public` tables | 0 | `pg_policies` |
| Foreign keys | 83 | `pg_constraint` |
| CHECK constraints | 96 | `pg_constraint` |
| Indexes (excluding primary keys) | 64 | `pg_indexes` |
| Triggers | 20 (`set_updated_at` and append-only) | `pg_trigger` |
| Enumerated types | 19 | `pg_type` |
| Functions in `public` | 113 (111 callable API functions, 2 trigger functions) | `pg_proc` |
| Functions in `private` | 100 (helpers, never exposed) | `pg_proc` |
| Storage buckets | 4 | `supabase_shim.sql` and migrations |

The schema is built by numbered migrations. A migration that was applied is never edited; changes go into a new file.

| No. | File | Content |
|---|---|---|
| 001 | `001_users_locations_audit.sql` | users, locations, audit log |
| 002 | `002_seed_locations.sql` | 64 districts and first upazilas |
| 003 | `003_crops_listings_prices.sql` | crops, listings, retail prices |
| 004 | `004_supabase_foundation.sql` | Supabase auth link, `private` helpers, closed tables, storage |
| 005 | `005_public_reads.sql` | public browse functions |
| 006 | `006_applications_addresses_admin.sql` | farmer/buyer applications, addresses, admin functions |
| 007 | `007_farmer_listings.sql` | farmer listing functions |
| 008 | `008_admin_catalog.sql` | admin crop, market and price functions |
| 009 | `009_grant_api_search_path.sql` | fix for the grant helper |
| 010 | `010_seed_all_upazilas.sql` | all 493 upazilas |
| 011 | `011_admin_overview.sql` | admin dashboard numbers |
| 012 | `012_chat.sql` | chat, block, report |
| 013 | `013_buyer_documents.sql` | buyer verification document |
| 014 | `014_orders.sql` | cart, orders |
| 015 | `015_payments.sql` | mock payment, refunds, settings |
| 016 | `016_delivery_payouts.sql` | delivery, complaints, payouts, income |

## 3. Enumerated types

| Type | Values |
|---|---|
| `user_role` | general_user, farmer, buyer, admin, operator |
| `account_status` | active, suspended, banned |
| `verification_status` | pending, approved, rejected, correction_requested |
| `business_type` | wholesaler, retailer, restaurant, hotel, other |
| `profile_kind` | farmer, buyer |
| `verification_action` | submitted, resubmitted, approved, rejected, correction_requested |
| `listing_status` | draft, pending_review, live, paused, rejected, archived |
| `listing_unit` | kg, maund, sack, crate, piece, dozen, bundle |
| `image_check_result` | match, mismatch, uncertain, failed |
| `image_state` | ok, flagged, admin_approved, admin_rejected |
| `image_source` | upload, camera |
| `price_kind` | retail, farm_gate |
| `price_unit` | kg, dozen, piece |
| `order_status` | placed, accepted, rejected, cancelled, completed |
| `payment_method` | bkash, nagad, card |
| `payment_status` | pending, paid, failed, refunded |
| `shipment_status` | scheduled, picked_up, in_transit, delivery_attempted, delivered, delivery_exception |
| `payout_status` | pending, processing, paid, failed, reversed |
| `payout_method` | bkash, nagad, bank |

## 4. Entity relationship diagram

Figure DB-1 shows every table that has a foreign key and the table it points to (75 distinct parent-child pairs read from the 83 foreign keys). Cardinality is drawn as one parent to many children because the foreign keys are not unique columns in most cases. A fuller, grouped diagram is in [DIAGRAMS.md](DIAGRAMS.md).

**Figure DB-1: Entity relationships generated from the foreign keys** (`auth` in the figure stands for Supabase Auth's `auth.users`, which `public.users.auth_id` references)

```mermaid
erDiagram
    auth ||--o{ users : "auth_id"
    users ||--o{ staff_allowlist : "added_by"
    districts ||--o{ upazilas : "district_id"
    districts ||--o{ farmer_profiles : "district_id"
    users ||--o{ farmer_profiles : "reviewed_by"
    upazilas ||--o{ farmer_profiles : "upazila_id"
    districts ||--o{ buyer_profiles : "district_id"
    users ||--o{ buyer_profiles : "reviewed_by"
    upazilas ||--o{ buyer_profiles : "upazila_id"
    districts ||--o{ addresses : "district_id"
    upazilas ||--o{ addresses : "upazila_id"
    users ||--o{ addresses : "user_id"
    users ||--o{ audit_logs : "actor_id"
    users ||--o{ verification_events : "actor_id"
    districts ||--o{ markets : "district_id"
    users ||--o{ retail_prices : "created_by"
    crops ||--o{ retail_prices : "crop_id"
    markets ||--o{ retail_prices : "market_id"
    crops ||--o{ listings : "crop_id"
    districts ||--o{ listings : "district_id"
    farmer_profiles ||--o{ listings : "farmer_id"
    users ||--o{ listings : "reviewed_by"
    upazilas ||--o{ listings : "upazila_id"
    listings ||--o{ listing_images : "listing_id"
    users ||--o{ listing_images : "reviewed_by"
    buyer_profiles ||--o{ conversations : "buyer_id"
    farmer_profiles ||--o{ conversations : "farmer_id"
    listings ||--o{ conversations : "listing_id"
    conversations ||--o{ messages : "conversation_id"
    users ||--o{ messages : "sender_id"
    users ||--o{ user_blocks : "blocked_id"
    listings ||--o{ reports : "listing_id"
    messages ||--o{ reports : "message_id"
    users ||--o{ reports : "reporter_id"
    buyer_profiles ||--o{ cart_items : "buyer_id"
    listings ||--o{ cart_items : "listing_id"
    buyer_profiles ||--o{ orders : "buyer_id"
    users ||--o{ orders : "delivery_charge_set_by"
    districts ||--o{ orders : "delivery_district_id"
    upazilas ||--o{ orders : "delivery_upazila_id"
    farmer_profiles ||--o{ orders : "farmer_id"
    crops ||--o{ order_items : "crop_id"
    listings ||--o{ order_items : "listing_id"
    orders ||--o{ order_items : "order_id"
    districts ||--o{ order_items : "pickup_district_id"
    users ||--o{ order_events : "actor_id"
    orders ||--o{ order_events : "order_id"
    buyer_profiles ||--o{ payments : "buyer_id"
    orders ||--o{ payments : "order_id"
    users ||--o{ refunds : "actor_id"
    orders ||--o{ refunds : "order_id"
    payments ||--o{ refunds : "payment_id"
    users ||--o{ platform_settings : "updated_by"
    districts ||--o{ delivery_routes : "delivery_district_id"
    users ||--o{ delivery_routes : "updated_by"
    users ||--o{ shipments : "created_by"
    orders ||--o{ shipments : "order_id"
    vehicles ||--o{ shipments : "vehicle_id"
    users ||--o{ shipment_events : "actor_id"
    orders ||--o{ shipment_events : "order_id"
    shipments ||--o{ shipment_events : "shipment_id"
    orders ||--o{ pickup_items : "order_id"
    order_items ||--o{ pickup_items : "order_item_id"
    farmer_profiles ||--o{ settlements : "farmer_id"
    orders ||--o{ settlements : "order_id"
    buyer_profiles ||--o{ complaints : "buyer_id"
    orders ||--o{ complaints : "order_id"
    users ||--o{ complaints : "resolved_by"
    farmer_profiles ||--o{ payout_details : "farmer_id"
    users ||--o{ payout_details : "verified_by"
    farmer_profiles ||--o{ payouts : "farmer_id"
    orders ||--o{ payouts : "order_id"
    users ||--o{ payouts : "recorded_by"
    users ||--o{ payout_events : "actor_id"
    payouts ||--o{ payout_events : "payout_id"
```

## 5. Table structures

Each table below lists its columns, primary key, foreign keys, unique constraints, CHECK constraints and indexes. Long definitions are shortened with an ellipsis. "Default" shows the first 40 characters.

### users

Application accounts. Links to Supabase Auth through auth_id; holds role and account status.

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `email` | text | no |  |
| `full_name` | text | no |  |
| `avatar_url` | text | yes |  |
| `mobile` | text | yes |  |
| `preferred_language` | text | no | 'bn'::text |
| `role` | user_role | no | 'general_user'::user_role |
| `status` | account_status | no | 'active'::account_status |
| `status_reason` | text | yes |  |
| `last_login_at` | timestamptz | yes |  |
| `created_at` | timestamptz | no | now() |
| `updated_at` | timestamptz | no | now() |
| `auth_id` | uuid | no |  |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `users_auth_id_fkey`: FOREIGN KEY (auth_id) REFERENCES auth.users(id) ON DELETE CASCADE

**Unique:** UNIQUE (auth_id); UNIQUE (email)

**CHECK constraints (3):**

- `users_email_lowercase`: CHECK ((email = lower(email)))
- `users_language_valid`: CHECK ((preferred_language = ANY (ARRAY['bn'::text, 'en'::text])))
- `users_mobile_format`: CHECK (((mobile IS NULL) OR (mobile ~ '^01[3-9][0-9]{8}$'::text)))

**Indexes (2):** `users_auth_id_key` (unique), `users_email_key` (unique)

### staff_allowlist

E-mail addresses allowed to become admin or operator (promotion only for Google-confirmed e-mail).

| Column | Type | Null | Default |
|---|---|---|---|
| `email` | text | no |  |
| `role` | user_role | no |  |
| `added_by` | bigint | yes |  |
| `created_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (email)

**Foreign keys:**

- `staff_allowlist_added_by_fkey`: FOREIGN KEY (added_by) REFERENCES users(id)

**CHECK constraints (2):**

- `staff_email_lowercase`: CHECK ((email = lower(email)))
- `staff_role_valid`: CHECK ((role = ANY (ARRAY['admin'::user_role, 'operator'::user_role])))

### districts

The 64 districts of Bangladesh.

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | smallint | no |  |
| `name_en` | text | no |  |
| `name_bn` | text | no |  |

**Primary key:** PRIMARY KEY (id)

**Unique:** UNIQUE (name_bn); UNIQUE (name_en)

**Indexes (2):** `districts_name_bn_key` (unique), `districts_name_en_key` (unique)

### upazilas

Upazilas (493 rows) belonging to a district.

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | integer | no |  |
| `district_id` | smallint | no |  |
| `name_en` | text | no |  |
| `name_bn` | text | no |  |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `upazilas_district_id_fkey`: FOREIGN KEY (district_id) REFERENCES districts(id)

**Unique:** UNIQUE (district_id, name_en); UNIQUE (id, district_id)

**Indexes (3):** `idx_upazilas_district`, `upazilas_district_id_name_en_key` (unique), `upazilas_id_district_id_key` (unique)

### farmer_profiles

Farmer application and verification data, including the encrypted farmer-card number.

| Column | Type | Null | Default |
|---|---|---|---|
| `user_id` | bigint | no |  |
| `full_name` | text | no |  |
| `farmer_card_number_enc` | text | no |  |
| `farmer_card_last4` | text | no |  |
| `farmer_card_hash` | text | no |  |
| `farmer_card_image_id` | text | no |  |
| `district_id` | smallint | no |  |
| `upazila_id` | integer | no |  |
| `village` | text | yes |  |
| `verification_status` | verification_status | no | 'pending'::verification_status |
| `review_reason` | text | yes |  |
| `reviewed_by` | bigint | yes |  |
| `reviewed_at` | timestamptz | yes |  |
| `submitted_at` | timestamptz | no | now() |
| `created_at` | timestamptz | no | now() |
| `updated_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (user_id)

**Foreign keys:**

- `farmer_profiles_district_id_fkey`: FOREIGN KEY (district_id) REFERENCES districts(id)
- `farmer_profiles_reviewed_by_fkey`: FOREIGN KEY (reviewed_by) REFERENCES users(id)
- `farmer_profiles_upazila_id_district_id_fkey`: FOREIGN KEY (upazila_id, district_id) REFERENCES upazilas(id, district_id)
- `farmer_profiles_user_id_fkey`: FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE

**Unique:** UNIQUE (farmer_card_hash)

**CHECK constraints (1):**

- `farmer_reason_required`: CHECK (((verification_status <> ALL (ARRAY['rejected'::verification_status, 'correction_requested'::verification_status])) OR (review_reason IS NOT NULL)))

**Indexes (2):** `farmer_profiles_farmer_card_hash_key` (unique), `idx_farmer_profiles_status`

### buyer_profiles

Buyer business application and verification data, including the document path.

| Column | Type | Null | Default |
|---|---|---|---|
| `user_id` | bigint | no |  |
| `business_name` | text | no |  |
| `business_type` | business_type | no |  |
| `contact_person` | text | no |  |
| `mobile` | text | no |  |
| `address_line` | text | no |  |
| `district_id` | smallint | no |  |
| `upazila_id` | integer | no |  |
| `verification_status` | verification_status | no | 'pending'::verification_status |
| `review_reason` | text | yes |  |
| `reviewed_by` | bigint | yes |  |
| `reviewed_at` | timestamptz | yes |  |
| `submitted_at` | timestamptz | no | now() |
| `created_at` | timestamptz | no | now() |
| `updated_at` | timestamptz | no | now() |
| `document_type` | text | yes |  |
| `document_path` | text | yes |  |

**Primary key:** PRIMARY KEY (user_id)

**Foreign keys:**

- `buyer_profiles_district_id_fkey`: FOREIGN KEY (district_id) REFERENCES districts(id)
- `buyer_profiles_reviewed_by_fkey`: FOREIGN KEY (reviewed_by) REFERENCES users(id)
- `buyer_profiles_upazila_id_district_id_fkey`: FOREIGN KEY (upazila_id, district_id) REFERENCES upazilas(id, district_id)
- `buyer_profiles_user_id_fkey`: FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE

**CHECK constraints (4):**

- `buyer_document_pair`: CHECK (((document_type IS NULL) = (document_path IS NULL)))
- `buyer_document_type`: CHECK ((document_type = ANY (ARRAY['trade_license'::text, 'national_id'::text, 'shop_photo'::text, 'other'::text])))
- `buyer_mobile_format`: CHECK ((mobile ~ '^01[3-9][0-9]{8}$'::text))
- `buyer_reason_required`: CHECK (((verification_status <> ALL (ARRAY['rejected'::verification_status, 'correction_requested'::verification_status])) OR (review_reason IS NOT NULL)))

**Indexes (1):** `idx_buyer_profiles_status`

### addresses

Pickup and delivery addresses saved by a user.

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `user_id` | bigint | no |  |
| `label` | text | no |  |
| `address_line` | text | no |  |
| `district_id` | smallint | no |  |
| `upazila_id` | integer | no |  |
| `contact_phone` | text | yes |  |
| `is_default` | boolean | no | false |
| `created_at` | timestamptz | no | now() |
| `updated_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `addresses_district_id_fkey`: FOREIGN KEY (district_id) REFERENCES districts(id)
- `addresses_upazila_id_district_id_fkey`: FOREIGN KEY (upazila_id, district_id) REFERENCES upazilas(id, district_id)
- `addresses_user_id_fkey`: FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE

**CHECK constraints (1):**

- `address_phone_format`: CHECK (((contact_phone IS NULL) OR (contact_phone ~ '^01[3-9][0-9]{8}$'::text)))

**Indexes (2):** `idx_addresses_user`, `uq_addresses_one_default` (unique) (partial)

### audit_logs

Append-only audit history of important admin and money actions.

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `actor_id` | bigint | yes |  |
| `action` | text | no |  |
| `entity_type` | text | no |  |
| `entity_id` | text | no |  |
| `reason` | text | yes |  |
| `metadata` | jsonb | yes |  |
| `created_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `audit_logs_actor_id_fkey`: FOREIGN KEY (actor_id) REFERENCES users(id)

**Indexes (2):** `idx_audit_actor`, `idx_audit_entity`

### verification_events

Append-only history of verification steps (submitted, approved, rejected, ...).

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `user_id` | bigint | no |  |
| `kind` | profile_kind | no |  |
| `action` | verification_action | no |  |
| `reason` | text | yes |  |
| `actor_id` | bigint | yes |  |
| `snapshot` | jsonb | yes |  |
| `created_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `verification_events_actor_id_fkey`: FOREIGN KEY (actor_id) REFERENCES users(id)
- `verification_events_user_id_fkey`: FOREIGN KEY (user_id) REFERENCES users(id)

**Indexes (1):** `idx_verification_events_user`

### crops

Crop catalog with Bangla and English names.

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | integer | no |  |
| `name_en` | text | no |  |
| `name_bn` | text | no |  |
| `category` | text | no |  |
| `aliases` | ARRAY | no | '{}'::text[] |
| `is_active` | boolean | no | true |
| `created_at` | timestamptz | no | now() |
| `updated_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**CHECK constraints (2):**

- `crops_category_valid`: CHECK ((category = ANY (ARRAY['vegetable'::text, 'fruit'::text, 'grain'::text, 'pulse'::text, 'spice'::text, 'oilseed'::text, 'other'::text])))
- `crops_names_not_blank`: CHECK (((length(btrim(name_en)) > 0) AND (length(btrim(name_bn)) > 0)))

**Indexes (2):** `uq_crops_name_bn` (unique), `uq_crops_name_en` (unique)

### markets

Retail markets in a district (used for retail prices).

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | integer | no |  |
| `district_id` | smallint | no |  |
| `name_en` | text | no |  |
| `name_bn` | text | no |  |
| `is_active` | boolean | no | true |
| `created_at` | timestamptz | no | now() |
| `updated_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `markets_district_id_fkey`: FOREIGN KEY (district_id) REFERENCES districts(id)

**Unique:** UNIQUE (district_id, name_en)

**CHECK constraints (1):**

- `markets_names_not_blank`: CHECK (((length(btrim(name_en)) > 0) AND (length(btrim(name_bn)) > 0)))

**Indexes (1):** `markets_district_id_name_en_key` (unique)

### retail_prices

Retail price observations per crop, market and day (FR-33, FR-34).

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `crop_id` | integer | no |  |
| `market_id` | integer | no |  |
| `kind` | price_kind | no | 'retail'::price_kind |
| `price_poisha` | bigint | no |  |
| `unit` | price_unit | no | 'kg'::price_unit |
| `observed_on` | date | no |  |
| `valid_until` | date | no |  |
| `source` | text | no |  |
| `created_by` | bigint | no |  |
| `expired_at` | timestamptz | yes |  |
| `expired_by` | bigint | yes |  |
| `expire_reason` | text | yes |  |
| `created_at` | timestamptz | no | now() |
| `updated_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `retail_prices_created_by_fkey`: FOREIGN KEY (created_by) REFERENCES users(id)
- `retail_prices_crop_id_fkey`: FOREIGN KEY (crop_id) REFERENCES crops(id)
- `retail_prices_expired_by_fkey`: FOREIGN KEY (expired_by) REFERENCES users(id)
- `retail_prices_market_id_fkey`: FOREIGN KEY (market_id) REFERENCES markets(id)

**CHECK constraints (4):**

- `price_expire_pair`: CHECK (((expired_at IS NULL) = (expired_by IS NULL)))
- `price_range`: CHECK (((price_poisha > 0) AND (price_poisha <= 100000000)))
- `price_source_set`: CHECK ((length(btrim(source)) >= 2))
- `price_validity`: CHECK ((valid_until >= observed_on))

**Indexes (2):** `idx_retail_prices_lookup`, `uq_retail_active_day` (unique) (partial)

### listings

Farmer crop listings with unit, quantity, optional asking price and review status.

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `farmer_id` | bigint | no |  |
| `crop_id` | integer | no |  |
| `variety` | text | yes |  |
| `description` | text | yes |  |
| `district_id` | smallint | no |  |
| `upazila_id` | integer | no |  |
| `village` | text | yes |  |
| `unit` | listing_unit | no |  |
| `unit_weight_kg` | numeric | yes |  |
| `quantity_available` | numeric | no |  |
| `min_purchase_qty` | numeric | no |  |
| `available_from` | date | no |  |
| `asking_price_poisha` | bigint | yes |  |
| `farmer_grade` | character(1) | yes |  |
| `status` | listing_status | no | 'draft'::listing_status |
| `review_reason` | text | yes |  |
| `reviewed_by` | bigint | yes |  |
| `reviewed_at` | timestamptz | yes |  |
| `submitted_at` | timestamptz | yes |  |
| `created_at` | timestamptz | no | now() |
| `updated_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `listings_crop_id_fkey`: FOREIGN KEY (crop_id) REFERENCES crops(id)
- `listings_district_id_fkey`: FOREIGN KEY (district_id) REFERENCES districts(id)
- `listings_farmer_id_fkey`: FOREIGN KEY (farmer_id) REFERENCES farmer_profiles(user_id)
- `listings_reviewed_by_fkey`: FOREIGN KEY (reviewed_by) REFERENCES users(id)
- `listings_upazila_id_district_id_fkey`: FOREIGN KEY (upazila_id, district_id) REFERENCES upazilas(id, district_id)

**Unique:** UNIQUE (id, farmer_id)

**CHECK constraints (8):**

- `listing_grade_valid`: CHECK (((farmer_grade IS NULL) OR (farmer_grade = ANY (ARRAY['A'::bpchar, 'B'::bpchar, 'C'::bpchar]))))
- `listing_min_qty_range`: CHECK (((min_purchase_qty > (0)::numeric) AND (min_purchase_qty <= (10000000)::numeric)))
- `listing_price_range`: CHECK (((asking_price_poisha IS NULL) OR ((asking_price_poisha > 0) AND (asking_price_poisha <= 100000000))))
- `listing_quantity_range`: CHECK (((quantity_available >= (0)::numeric) AND (quantity_available <= (10000000)::numeric)))
- `listing_reason_required`: CHECK (((status <> 'rejected'::listing_status) OR (review_reason IS NOT NULL)))
- `listing_submitted_set`: CHECK (((status = 'draft'::listing_status) OR (submitted_at IS NOT NULL)))
- `listing_text_lengths`: CHECK (((length(COALESCE(variety, ''::text)) <= 80) AND (length(COALESCE(description, ''::text)) <= 2000) AND (length(COALESCE(village, ''::text)) <= 100)))
- `listing_unit_weight`: CHECK ((((unit = ANY (ARRAY['piece'::listing_unit, 'dozen'::listing_unit, 'bundle'::listing_unit])) = (unit_weight_kg IS NULL)) AND ((unit_weight_kg IS NULL) OR (unit_we…

**Indexes (5):** `idx_listings_farmer`, `idx_listings_live_crop` (partial), `idx_listings_live_place` (partial), `idx_listings_status`, `listings_id_farmer_uq` (unique)

### listing_images

Photos of a listing with the mock AI image-check result and review state.

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `listing_id` | bigint | no |  |
| `position` | smallint | no |  |
| `storage_id` | text | no |  |
| `url` | text | no |  |
| `byte_size` | integer | no |  |
| `original_name` | text | yes |  |
| `source` | image_source | no | 'upload'::image_source |
| `gps_lat` | numeric | yes |  |
| `gps_lng` | numeric | yes |  |
| `captured_at` | timestamptz | yes |  |
| `check_result` | image_check_result | yes |  |
| `check_confidence` | numeric | yes |  |
| `check_provider` | text | yes |  |
| `checked_at` | timestamptz | yes |  |
| `state` | image_state | no | 'flagged'::image_state |
| `review_reason` | text | yes |  |
| `reviewed_by` | bigint | yes |  |
| `reviewed_at` | timestamptz | yes |  |
| `created_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `listing_images_listing_id_fkey`: FOREIGN KEY (listing_id) REFERENCES listings(id) ON DELETE CASCADE
- `listing_images_reviewed_by_fkey`: FOREIGN KEY (reviewed_by) REFERENCES users(id)

**Unique:** UNIQUE (listing_id, "position")

**CHECK constraints (6):**

- `image_confidence`: CHECK (((check_confidence IS NULL) OR ((check_confidence >= (0)::numeric) AND (check_confidence <= (1)::numeric))))
- `image_gps_pair`: CHECK (((gps_lat IS NULL) = (gps_lng IS NULL)))
- `image_gps_range`: CHECK (((gps_lat IS NULL) OR (((gps_lat >= ('-90'::integer)::numeric) AND (gps_lat <= (90)::numeric)) AND ((gps_lng >= ('-180'::integer)::numeric) AND (gps_lng <= (180):…
- `image_name_length`: CHECK (((original_name IS NULL) OR (length(original_name) <= 200)))
- `image_position_range`: CHECK ((("position" >= 1) AND ("position" <= 6)))
- `image_size_positive`: CHECK ((byte_size > 0))

**Indexes (2):** `idx_listing_images_state` (partial), `listing_images_listing_id_position_key` (unique)

### conversations

One chat per listing and buyer (FR-13).

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `listing_id` | bigint | no |  |
| `buyer_id` | bigint | no |  |
| `farmer_id` | bigint | no |  |
| `buyer_last_read_id` | bigint | no | 0 |
| `farmer_last_read_id` | bigint | no | 0 |
| `last_message_at` | timestamptz | yes |  |
| `created_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `conversations_buyer_id_fkey`: FOREIGN KEY (buyer_id) REFERENCES buyer_profiles(user_id)
- `conversations_farmer_id_fkey`: FOREIGN KEY (farmer_id) REFERENCES farmer_profiles(user_id)
- `conversations_listing_id_farmer_id_fkey`: FOREIGN KEY (listing_id, farmer_id) REFERENCES listings(id, farmer_id)

**Unique:** UNIQUE (listing_id, buyer_id)

**CHECK constraints (1):**

- `conversation_two_people`: CHECK ((buyer_id <> farmer_id))

**Indexes (3):** `conversation_one_per_listing_buyer` (unique), `idx_conversations_buyer`, `idx_conversations_farmer`

### messages

Chat messages, stored after phone/e-mail/link masking (FR-14).

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `conversation_id` | bigint | no |  |
| `sender_id` | bigint | no |  |
| `body` | text | no |  |
| `was_masked` | boolean | no | false |
| `created_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `messages_conversation_id_fkey`: FOREIGN KEY (conversation_id) REFERENCES conversations(id) ON DELETE CASCADE
- `messages_sender_id_fkey`: FOREIGN KEY (sender_id) REFERENCES users(id)

**CHECK constraints (1):**

- `message_body_length`: CHECK (((char_length(body) >= 1) AND (char_length(body) <= 2000)))

**Indexes (2):** `idx_messages_conversation`, `idx_messages_sender_time`

### user_blocks

Blocks between two chat participants (FR-15).

| Column | Type | Null | Default |
|---|---|---|---|
| `blocker_id` | bigint | no |  |
| `blocked_id` | bigint | no |  |
| `created_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (blocker_id, blocked_id)

**Foreign keys:**

- `user_blocks_blocked_id_fkey`: FOREIGN KEY (blocked_id) REFERENCES users(id)
- `user_blocks_blocker_id_fkey`: FOREIGN KEY (blocker_id) REFERENCES users(id)

**CHECK constraints (1):**

- `block_not_self`: CHECK ((blocker_id <> blocked_id))

### reports

Reports of a listing, message or person (FR-15).

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `reporter_id` | bigint | no |  |
| `kind` | text | no |  |
| `listing_id` | bigint | yes |  |
| `message_id` | bigint | yes |  |
| `user_id` | bigint | yes |  |
| `reason` | text | no |  |
| `details` | text | yes |  |
| `status` | text | no | 'open'::text |
| `admin_note` | text | yes |  |
| `resolved_by` | bigint | yes |  |
| `resolved_at` | timestamptz | yes |  |
| `created_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `reports_listing_id_fkey`: FOREIGN KEY (listing_id) REFERENCES listings(id)
- `reports_message_id_fkey`: FOREIGN KEY (message_id) REFERENCES messages(id)
- `reports_reporter_id_fkey`: FOREIGN KEY (reporter_id) REFERENCES users(id)
- `reports_resolved_by_fkey`: FOREIGN KEY (resolved_by) REFERENCES users(id)
- `reports_user_id_fkey`: FOREIGN KEY (user_id) REFERENCES users(id)

**CHECK constraints (6):**

- `report_details_length`: CHECK (((details IS NULL) OR (char_length(details) <= 500)))
- `report_kind`: CHECK ((kind = ANY (ARRAY['listing'::text, 'message'::text, 'user'::text])))
- `report_one_target`: CHECK ((((kind = 'listing'::text) AND (listing_id IS NOT NULL) AND (message_id IS NULL) AND (user_id IS NULL)) OR ((kind = 'message'::text) AND (message_id IS NOT NULL) …
- `report_reason`: CHECK ((reason = ANY (ARRAY['misleading'::text, 'abusive'::text, 'suspicious'::text, 'spam'::text, 'other'::text])))
- `report_resolved_set`: CHECK (((status = 'open'::text) = (resolved_at IS NULL)))
- `report_status`: CHECK ((status = ANY (ARRAY['open'::text, 'resolved'::text, 'dismissed'::text])))

**Indexes (4):** `idx_reports_status`, `uq_report_open_listing` (unique) (partial), `uq_report_open_message` (unique) (partial), `uq_report_open_user` (unique) (partial)

### cart_items

A buyer's cart lines (the cart is stored in the database).

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `buyer_id` | bigint | no |  |
| `listing_id` | bigint | no |  |
| `quantity` | numeric | no |  |
| `created_at` | timestamptz | no | now() |
| `updated_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `cart_items_buyer_id_fkey`: FOREIGN KEY (buyer_id) REFERENCES buyer_profiles(user_id) ON DELETE CASCADE
- `cart_items_listing_id_fkey`: FOREIGN KEY (listing_id) REFERENCES listings(id)

**Unique:** UNIQUE (buyer_id, listing_id)

**CHECK constraints (1):**

- `cart_quantity_range`: CHECK (((quantity > (0)::numeric) AND (quantity <= (10000000)::numeric)))

**Indexes (1):** `cart_one_line_per_listing` (unique)

### orders

One order per farmer, with delivery, status and snapshot fields.

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `buyer_id` | bigint | no |  |
| `farmer_id` | bigint | no |  |
| `status` | order_status | no | 'placed'::order_status |
| `status_reason` | text | yes |  |
| `subtotal_poisha` | bigint | no |  |
| `delivery_label` | text | no |  |
| `delivery_line` | text | no |  |
| `delivery_district_id` | smallint | no |  |
| `delivery_upazila_id` | integer | no |  |
| `buyer_note` | text | yes |  |
| `buyer_seen_status` | order_status | no | 'placed'::order_status |
| `created_at` | timestamptz | no | now() |
| `updated_at` | timestamptz | no | now() |
| `delivery_charge_poisha` | bigint | yes |  |
| `delivery_charge_set_by` | bigint | yes |  |
| `delivery_charge_set_at` | timestamptz | yes |  |
| `buyer_accepted_at` | timestamptz | yes |  |
| `accepted_via` | text | yes |  |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `orders_buyer_id_fkey`: FOREIGN KEY (buyer_id) REFERENCES buyer_profiles(user_id)
- `orders_delivery_charge_set_by_fkey`: FOREIGN KEY (delivery_charge_set_by) REFERENCES users(id)
- `orders_delivery_district_id_fkey`: FOREIGN KEY (delivery_district_id) REFERENCES districts(id)
- `orders_delivery_upazila_id_delivery_district_id_fkey`: FOREIGN KEY (delivery_upazila_id, delivery_district_id) REFERENCES upazilas(id, district_id)
- `orders_farmer_id_fkey`: FOREIGN KEY (farmer_id) REFERENCES farmer_profiles(user_id)

**CHECK constraints (7):**

- `order_accept_pair`: CHECK (((buyer_accepted_at IS NULL) = (accepted_via IS NULL)))
- `order_accept_via`: CHECK (((accepted_via IS NULL) OR (accepted_via = ANY (ARRAY['buyer'::text, 'auto'::text, 'resolution'::text]))))
- `order_charge_range`: CHECK (((delivery_charge_poisha IS NULL) OR ((delivery_charge_poisha >= 0) AND (delivery_charge_poisha <= '9000000000000000'::bigint))))
- `order_reason_required`: CHECK (((status <> 'rejected'::order_status) OR (status_reason IS NOT NULL)))
- `order_subtotal_range`: CHECK (((subtotal_poisha > 0) AND (subtotal_poisha <= '9000000000000000'::bigint)))
- `order_text_lengths`: CHECK (((length(COALESCE(status_reason, ''::text)) <= 500) AND (length(COALESCE(buyer_note, ''::text)) <= 500)))
- `order_two_people`: CHECK ((buyer_id <> farmer_id))

**Indexes (3):** `idx_orders_buyer`, `idx_orders_farmer`, `idx_orders_status`

### order_items

Order lines with copied crop, unit, price and quantity (snapshot).

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `order_id` | bigint | no |  |
| `listing_id` | bigint | no |  |
| `crop_id` | integer | no |  |
| `crop_name_en` | text | no |  |
| `crop_name_bn` | text | no |  |
| `variety` | text | yes |  |
| `unit` | listing_unit | no |  |
| `unit_weight_kg` | numeric | yes |  |
| `pickup_district_id` | smallint | no |  |
| `quantity` | numeric | no |  |
| `unit_price_poisha` | bigint | no |  |
| `line_total_poisha` | bigint | no |  |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `order_items_crop_id_fkey`: FOREIGN KEY (crop_id) REFERENCES crops(id)
- `order_items_listing_id_fkey`: FOREIGN KEY (listing_id) REFERENCES listings(id)
- `order_items_order_id_fkey`: FOREIGN KEY (order_id) REFERENCES orders(id)
- `order_items_pickup_district_id_fkey`: FOREIGN KEY (pickup_district_id) REFERENCES districts(id)

**Unique:** UNIQUE (order_id, listing_id)

**CHECK constraints (3):**

- `order_item_price`: CHECK (((unit_price_poisha > 0) AND (unit_price_poisha <= 100000000)))
- `order_item_quantity`: CHECK (((quantity > (0)::numeric) AND (quantity <= (10000000)::numeric)))
- `order_item_total`: CHECK (((line_total_poisha)::numeric = round((quantity * (unit_price_poisha)::numeric))))

**Indexes (3):** `idx_order_items_listing`, `idx_order_items_order`, `order_item_unique_listing` (unique)

### order_events

Append-only timestamped order history.

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `order_id` | bigint | no |  |
| `actor_id` | bigint | no |  |
| `actor_role` | user_role | no |  |
| `from_status` | order_status | yes |  |
| `to_status` | order_status | no |  |
| `reason` | text | yes |  |
| `created_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `order_events_actor_id_fkey`: FOREIGN KEY (actor_id) REFERENCES users(id)
- `order_events_order_id_fkey`: FOREIGN KEY (order_id) REFERENCES orders(id)

**Indexes (1):** `idx_order_events_order`

### payments

Mock payments with product, delivery and commission snapshot and refund totals.

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `order_id` | bigint | no |  |
| `buyer_id` | bigint | no |  |
| `method` | payment_method | no |  |
| `status` | payment_status | no | 'pending'::payment_status |
| `product_poisha` | bigint | no |  |
| `platform_fee_poisha` | bigint | no | 0 |
| `amount_poisha` | bigint | no |  |
| `commission_bps` | integer | no |  |
| `commission_poisha` | bigint | no |  |
| `farmer_net_poisha` | bigint | no |  |
| `refunded_poisha` | bigint | no | 0 |
| `reference` | text | yes |  |
| `idempotency_key` | text | yes |  |
| `failed_reason` | text | yes |  |
| `paid_at` | timestamptz | yes |  |
| `created_at` | timestamptz | no | now() |
| `updated_at` | timestamptz | no | now() |
| `delivery_charge_poisha` | bigint | no | 0 |
| `refunded_product_poisha` | bigint | no | 0 |
| `refunded_delivery_poisha` | bigint | no | 0 |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `payments_buyer_id_fkey`: FOREIGN KEY (buyer_id) REFERENCES buyer_profiles(user_id)
- `payments_order_id_fkey`: FOREIGN KEY (order_id) REFERENCES orders(id)

**Unique:** UNIQUE (reference)

**CHECK constraints (12):**

- `pay_amount_sum`: CHECK ((amount_poisha = ((product_poisha + platform_fee_poisha) + delivery_charge_poisha)))
- `pay_commission_math`: CHECK (((commission_poisha)::numeric = round((((product_poisha)::numeric * (commission_bps)::numeric) / (10000)::numeric))))
- `pay_commission_range`: CHECK (((commission_bps >= 0) AND (commission_bps <= 5000)))
- `pay_delivery_range`: CHECK (((delivery_charge_poisha >= 0) AND (delivery_charge_poisha <= '9000000000000000'::bigint)))
- `pay_fee_range`: CHECK (((platform_fee_poisha >= 0) AND (platform_fee_poisha <= '9000000000000000'::bigint)))
- `pay_key_length`: CHECK (((idempotency_key IS NULL) OR ((length(idempotency_key) >= 8) AND (length(idempotency_key) <= 64))))
- `pay_net_math`: CHECK ((farmer_net_poisha = (product_poisha - commission_poisha)))
- `pay_paid_at_matches`: CHECK (((status = ANY (ARRAY['paid'::payment_status, 'refunded'::payment_status])) = (paid_at IS NOT NULL)))
- `pay_product_range`: CHECK (((product_poisha > 0) AND (product_poisha <= '9000000000000000'::bigint)))
- `pay_refund_parts`: CHECK (((refunded_poisha = (refunded_product_poisha + refunded_delivery_poisha)) AND (refunded_product_poisha <= product_poisha) AND (refunded_delivery_poisha <= (delive…
- `pay_refund_range`: CHECK (((refunded_poisha >= 0) AND (refunded_poisha <= amount_poisha)))
- `pay_status_matches_refund`: CHECK ((((status = 'refunded'::payment_status) AND (refunded_poisha = amount_poisha)) OR ((status = 'paid'::payment_status) AND (refunded_poisha < amount_poisha)) OR ((s…

**Indexes (6):** `idx_payments_buyer`, `idx_payments_order`, `idx_payments_status`, `pay_reference_unique` (unique), `uq_payment_idempotency` (unique) (partial), `uq_payment_one_live_per_order` (unique) (partial)

### refunds

Append-only refund records (product and delivery parts).

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `payment_id` | bigint | no |  |
| `order_id` | bigint | no |  |
| `amount_poisha` | bigint | no |  |
| `reason` | text | no |  |
| `kind` | text | no |  |
| `reference` | text | no |  |
| `outcome` | text | no | 'succeeded'::text |
| `actor_id` | bigint | no |  |
| `created_at` | timestamptz | no | now() |
| `product_part_poisha` | bigint | no | 0 |
| `delivery_part_poisha` | bigint | no | 0 |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `refunds_actor_id_fkey`: FOREIGN KEY (actor_id) REFERENCES users(id)
- `refunds_order_id_fkey`: FOREIGN KEY (order_id) REFERENCES orders(id)
- `refunds_payment_id_fkey`: FOREIGN KEY (payment_id) REFERENCES payments(id)

**Unique:** UNIQUE (reference)

**CHECK constraints (5):**

- `refund_amount_range`: CHECK (((amount_poisha > 0) AND (amount_poisha <= '9000000000000000'::bigint)))
- `refund_kind`: CHECK ((kind = ANY (ARRAY['manual'::text, 'order_cancelled'::text, 'adjustment'::text, 'complaint'::text])))
- `refund_outcome`: CHECK ((outcome = 'succeeded'::text))
- `refund_parts`: CHECK ((((product_part_poisha = 0) AND (delivery_part_poisha = 0)) OR ((product_part_poisha + delivery_part_poisha) = amount_poisha)))
- `refund_reason_length`: CHECK (((length(reason) >= 3) AND (length(reason) <= 500)))

**Indexes (2):** `idx_refunds_payment`, `refund_reference_unique` (unique)

### platform_settings

Single-row admin settings (commission, delivery and inspection settings).

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | smallint | no | 1 |
| `commission_bps` | integer | no | 500 |
| `updated_by` | bigint | yes |  |
| `updated_at` | timestamptz | no | now() |
| `default_rate_poisha_per_kg` | bigint | no | 300 |
| `inspection_hours` | integer | no | 24 |
| `transport_deduction_poisha` | bigint | no | 0 |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `platform_settings_updated_by_fkey`: FOREIGN KEY (updated_by) REFERENCES users(id)

**CHECK constraints (5):**

- `platform_settings_commission_range`: CHECK (((commission_bps >= 0) AND (commission_bps <= 5000)))
- `platform_settings_one_row`: CHECK ((id = 1))
- `ps_deduction`: CHECK (((transport_deduction_poisha >= 0) AND (transport_deduction_poisha <= 100000000)))
- `ps_inspection`: CHECK (((inspection_hours >= 1) AND (inspection_hours <= 720)))
- `ps_rate_range`: CHECK (((default_rate_poisha_per_kg >= 0) AND (default_rate_poisha_per_kg <= 10000000)))

### delivery_routes

District-to-district route rates (BDT per kg) and open/closed state (FR-26).

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `pickup_district_id` | smallint | no |  |
| `delivery_district_id` | smallint | no |  |
| `rate_poisha_per_kg` | bigint | yes |  |
| `supported` | boolean | no | true |
| `updated_by` | bigint | yes |  |
| `updated_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `delivery_routes_delivery_district_id_fkey`: FOREIGN KEY (delivery_district_id) REFERENCES districts(id)
- `delivery_routes_pickup_district_id_fkey`: FOREIGN KEY (pickup_district_id) REFERENCES districts(id)
- `delivery_routes_updated_by_fkey`: FOREIGN KEY (updated_by) REFERENCES users(id)

**Unique:** UNIQUE (pickup_district_id, delivery_district_id)

**CHECK constraints (1):**

- `route_rate_range`: CHECK (((rate_poisha_per_kg IS NULL) OR ((rate_poisha_per_kg >= 0) AND (rate_poisha_per_kg <= 10000000))))

**Indexes (1):** `route_unique` (unique)

### vehicles

HarvestX vehicles that staff assign to orders (FR-27).

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `name` | text | no |  |
| `vehicle_type` | text | no |  |
| `plate` | text | no |  |
| `active` | boolean | no | true |
| `created_at` | timestamptz | no | now() |
| `updated_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Unique:** UNIQUE (plate)

**CHECK constraints (1):**

- `vehicle_text`: CHECK ((((length(name) >= 2) AND (length(name) <= 80)) AND ((length(vehicle_type) >= 2) AND (length(vehicle_type) <= 40)) AND ((length(plate) >= 2) AND (length(plate) <=…

**Indexes (1):** `vehicle_plate_unique` (unique)

### shipments

One shipment per order: schedule, pickup details, vehicle, status and proof.

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `order_id` | bigint | no |  |
| `status` | shipment_status | no | 'scheduled'::shipment_status |
| `pickup_date` | date | no |  |
| `delivery_date` | date | no |  |
| `vehicle_id` | bigint | yes |  |
| `pickup_location` | text | yes |  |
| `pickup_window` | text | yes |  |
| `package_count` | integer | yes |  |
| `packaging_note` | text | yes |  |
| `ready_at` | timestamptz | yes |  |
| `picked_up_at` | timestamptz | yes |  |
| `picked_package_count` | integer | yes |  |
| `grade` | text | yes |  |
| `pickup_note` | text | yes |  |
| `pickup_proof_path` | text | yes |  |
| `delivered_at` | timestamptz | yes |  |
| `recipient_name` | text | yes |  |
| `delivery_proof_path` | text | yes |  |
| `delivery_note` | text | yes |  |
| `inspection_deadline` | timestamptz | yes |  |
| `transport_cost_poisha` | bigint | yes |  |
| `created_by` | bigint | no |  |
| `created_at` | timestamptz | no | now() |
| `updated_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `shipments_created_by_fkey`: FOREIGN KEY (created_by) REFERENCES users(id)
- `shipments_order_id_fkey`: FOREIGN KEY (order_id) REFERENCES orders(id)
- `shipments_vehicle_id_fkey`: FOREIGN KEY (vehicle_id) REFERENCES vehicles(id)

**Unique:** UNIQUE (order_id)

**CHECK constraints (8):**

- `shipment_cost`: CHECK (((transport_cost_poisha IS NULL) OR ((transport_cost_poisha >= 0) AND (transport_cost_poisha <= '9000000000000000'::bigint))))
- `shipment_dates`: CHECK ((delivery_date >= pickup_date))
- `shipment_delivered`: CHECK ((((status = 'delivered'::shipment_status) = (delivered_at IS NOT NULL)) AND ((delivered_at IS NULL) = (inspection_deadline IS NULL))))
- `shipment_grade`: CHECK (((grade IS NULL) OR (grade = ANY (ARRAY['A'::text, 'B'::text, 'C'::text]))))
- `shipment_packages`: CHECK ((((package_count IS NULL) OR ((package_count >= 1) AND (package_count <= 1000))) AND ((picked_package_count IS NULL) OR ((picked_package_count >= 1) AND (picked_p…
- `shipment_pickup_pair`: CHECK (((status = 'scheduled'::shipment_status) = (picked_up_at IS NULL)))
- `shipment_proof`: CHECK (((status <> 'delivered'::shipment_status) OR (recipient_name IS NOT NULL) OR (delivery_proof_path IS NOT NULL)))
- `shipment_texts`: CHECK (((length(COALESCE(pickup_location, ''::text)) <= 300) AND (length(COALESCE(pickup_window, ''::text)) <= 100) AND (length(COALESCE(packaging_note, ''::text)) <= 30…

**Indexes (3):** `idx_shipments_due` (partial), `idx_shipments_status`, `shipment_order_unique` (unique)

### shipment_events

Append-only shipment status history (FR-29).

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `shipment_id` | bigint | no |  |
| `order_id` | bigint | no |  |
| `actor_id` | bigint | no |  |
| `actor_role` | user_role | no |  |
| `from_status` | shipment_status | yes |  |
| `to_status` | shipment_status | no |  |
| `note` | text | yes |  |
| `created_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `shipment_events_actor_id_fkey`: FOREIGN KEY (actor_id) REFERENCES users(id)
- `shipment_events_order_id_fkey`: FOREIGN KEY (order_id) REFERENCES orders(id)
- `shipment_events_shipment_id_fkey`: FOREIGN KEY (shipment_id) REFERENCES shipments(id)

**Indexes (1):** `idx_shipment_events_order`

### pickup_items

Real quantity found at pickup, one row per order line (FR-28).

| Column | Type | Null | Default |
|---|---|---|---|
| `order_item_id` | bigint | no |  |
| `order_id` | bigint | no |  |
| `ordered_quantity` | numeric | no |  |
| `actual_quantity` | numeric | no |  |

**Primary key:** PRIMARY KEY (order_item_id)

**Foreign keys:**

- `pickup_items_order_id_fkey`: FOREIGN KEY (order_id) REFERENCES orders(id)
- `pickup_items_order_item_id_fkey`: FOREIGN KEY (order_item_id) REFERENCES order_items(id)

**CHECK constraints (1):**

- `pickup_actual_range`: CHECK (((actual_quantity >= (0)::numeric) AND (actual_quantity <= ordered_quantity)))

**Indexes (1):** `idx_pickup_items_order`

### settlements

The farmer's money facts of one order, written when the pickup is recorded.

| Column | Type | Null | Default |
|---|---|---|---|
| `order_id` | bigint | no |  |
| `farmer_id` | bigint | no |  |
| `ordered_value_poisha` | bigint | no |  |
| `actual_value_poisha` | bigint | no |  |
| `deduction_poisha` | bigint | no | 0 |
| `created_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (order_id)

**Foreign keys:**

- `settlements_farmer_id_fkey`: FOREIGN KEY (farmer_id) REFERENCES farmer_profiles(user_id)
- `settlements_order_id_fkey`: FOREIGN KEY (order_id) REFERENCES orders(id)

**CHECK constraints (1):**

- `settlement_values`: CHECK (((actual_value_poisha >= 0) AND (actual_value_poisha <= ordered_value_poisha) AND (deduction_poisha >= 0)))

### complaints

Buyer complaint during the inspection period (FR-30).

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `order_id` | bigint | no |  |
| `buyer_id` | bigint | no |  |
| `kind` | text | no |  |
| `details` | text | no |  |
| `photo_path` | text | yes |  |
| `status` | text | no | 'open'::text |
| `resolution` | text | yes |  |
| `refund_poisha` | bigint | yes |  |
| `resolution_reason` | text | yes |  |
| `resolved_by` | bigint | yes |  |
| `resolved_at` | timestamptz | yes |  |
| `created_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `complaints_buyer_id_fkey`: FOREIGN KEY (buyer_id) REFERENCES buyer_profiles(user_id)
- `complaints_order_id_fkey`: FOREIGN KEY (order_id) REFERENCES orders(id)
- `complaints_resolved_by_fkey`: FOREIGN KEY (resolved_by) REFERENCES users(id)

**Unique:** UNIQUE (order_id)

**CHECK constraints (4):**

- `complaint_closed`: CHECK ((((status = 'open'::text) = (resolution IS NULL)) AND ((resolution IS NULL) OR (resolution = ANY (ARRAY['refund'::text, 'rejected'::text]))) AND ((resolution IS N…
- `complaint_details`: CHECK (((length(details) >= 5) AND (length(details) <= 1000)))
- `complaint_kind`: CHECK ((kind = ANY (ARRAY['missing_quantity'::text, 'wrong_crop'::text, 'damaged'::text, 'spoiled'::text, 'not_as_described'::text])))
- `complaint_status`: CHECK ((status = ANY (ARRAY['open'::text, 'resolved'::text])))

**Indexes (1):** `complaint_order_unique` (unique)

### payout_details

Farmer payout account (encrypted number, verification state) (FR-31).

| Column | Type | Null | Default |
|---|---|---|---|
| `farmer_id` | bigint | no |  |
| `method` | payout_method | no |  |
| `account_name` | text | no |  |
| `account_number_enc` | text | no |  |
| `account_last4` | text | no |  |
| `bank_name` | text | yes |  |
| `branch_name` | text | yes |  |
| `verified` | boolean | no | false |
| `verified_by` | bigint | yes |  |
| `verified_at` | timestamptz | yes |  |
| `updated_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (farmer_id)

**Foreign keys:**

- `payout_details_farmer_id_fkey`: FOREIGN KEY (farmer_id) REFERENCES farmer_profiles(user_id)
- `payout_details_verified_by_fkey`: FOREIGN KEY (verified_by) REFERENCES users(id)

**CHECK constraints (3):**

- `pd_bank`: CHECK (((method = 'bank'::payout_method) = (bank_name IS NOT NULL)))
- `pd_texts`: CHECK ((((length(account_name) >= 2) AND (length(account_name) <= 100)) AND (length(COALESCE(bank_name, ''::text)) <= 100) AND (length(COALESCE(branch_name, ''::text)) <…
- `pd_verified`: CHECK ((verified = ((verified_by IS NOT NULL) AND (verified_at IS NOT NULL))))

### payouts

One payout per order with a status flow (FR-32).

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `order_id` | bigint | no |  |
| `farmer_id` | bigint | no |  |
| `amount_poisha` | bigint | no |  |
| `status` | payout_status | no | 'pending'::payout_status |
| `reference` | text | yes |  |
| `recorded_by` | bigint | yes |  |
| `paid_at` | timestamptz | yes |  |
| `created_at` | timestamptz | no | now() |
| `updated_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `payouts_farmer_id_fkey`: FOREIGN KEY (farmer_id) REFERENCES farmer_profiles(user_id)
- `payouts_order_id_fkey`: FOREIGN KEY (order_id) REFERENCES orders(id)
- `payouts_recorded_by_fkey`: FOREIGN KEY (recorded_by) REFERENCES users(id)

**CHECK constraints (3):**

- `payout_amount`: CHECK (((amount_poisha > 0) AND (amount_poisha <= '9000000000000000'::bigint)))
- `payout_paid`: CHECK (((status <> 'paid'::payout_status) OR ((reference IS NOT NULL) AND (paid_at IS NOT NULL) AND (recorded_by IS NOT NULL))))
- `payout_reference`: CHECK (((reference IS NULL) OR ((length(reference) >= 3) AND (length(reference) <= 60))))

**Indexes (3):** `idx_payouts_farmer`, `idx_payouts_status`, `uq_payout_one_live_per_order` (unique) (partial)

### payout_events

Append-only payout history.

| Column | Type | Null | Default |
|---|---|---|---|
| `id` | bigint | no |  |
| `payout_id` | bigint | no |  |
| `actor_id` | bigint | yes |  |
| `from_status` | payout_status | yes |  |
| `to_status` | payout_status | no |  |
| `reference` | text | yes |  |
| `reason` | text | yes |  |
| `created_at` | timestamptz | no | now() |

**Primary key:** PRIMARY KEY (id)

**Foreign keys:**

- `payout_events_actor_id_fkey`: FOREIGN KEY (actor_id) REFERENCES users(id)
- `payout_events_payout_id_fkey`: FOREIGN KEY (payout_id) REFERENCES payouts(id)

**Indexes (1):** `idx_payout_events_payout`


## 6. Row Level Security and policies

**Design.** Every table in `public` has `ENABLE ROW LEVEL SECURITY` and **no policy**. With RLS on and no policy, the roles used by the browser (`anon` and `authenticated`) can neither read nor write a table directly. All data access goes through `SECURITY DEFINER` functions that check the login, the role and ownership (DECISIONS #13 and #22). This was verified: 35 of 35 tables have RLS on and `pg_policies` has no row for schema `public`.

**Policies that do exist** (on Supabase-owned tables, read from the local database):

| Schema | Table | Policy | Command | Purpose |
|---|---|---|---|---|
| realtime | messages | chat_listen | SELECT | Allows a chat participant to listen on the private channel `chat:<id>` |
| storage | objects | farmer_cards_upload | INSERT | Upload into the caller's own folder of `farmer-cards` |
| storage | objects | farmer_cards_owner_unused_read | SELECT | Read of a not-yet-registered upload by its owner |
| storage | objects | farmer_cards_owner_delete | DELETE | Delete of an unused upload by its owner |
| storage | objects | farmer_cards_admin_read | SELECT | Admin read after an audited call |
| storage | objects | buyer_docs_upload / buyer_docs_owner_unused_read / buyer_docs_owner_delete / buyer_docs_admin_read | INSERT, SELECT, DELETE, SELECT | Same four rules for `buyer-documents` |
| storage | objects | delivery_proofs_upload / delivery_proofs_read | INSERT, SELECT | Upload of proof photos and controlled read for `delivery-proofs` |
| storage | objects | listing_images_upload / listing_images_owner_unused_read / listing_images_owner_delete | INSERT, SELECT, DELETE | Farmer uploads for the public `listing-images` bucket |

The storage policies call small helper functions in schema `private` (named `can_*`). Their exact bodies are in the migrations 004, 013 and 016.

## 7. Triggers

| Trigger | Table(s) | Purpose |
|---|---|---|
| `trg_*_updated` (14 tables: addresses, buyer_profiles, cart_items, crops, farmer_profiles, listings, markets, orders, payments, payouts, retail_prices, shipments, users, vehicles) | same | `set_updated_at()` keeps `updated_at` correct |
| `trg_audit_append_only` | audit_logs | `forbid_change()` blocks UPDATE and DELETE |
| `trg_verif_events_append_only` | verification_events | same |
| `trg_order_events_append_only` | order_events | same |
| `trg_refunds_append_only` | refunds | same |
| `trg_shipment_events_append_only` | shipment_events | same |
| `trg_payout_events_append_only` | payout_events | same |

## 8. Functions and the API surface

There are 113 functions in schema `public`. 111 of them are `SECURITY DEFINER` API functions with the shape `public.name(p jsonb) RETURNS jsonb` (a few take no argument). Two are trigger functions (`set_updated_at`, `forbid_change`). Only **9** are executable by the visitor role `anon` (public browse functions); the remaining API functions need a signed-in user. The role, account status and ownership are checked inside each function. Function names grouped by prefix (function bodies are in the migrations):

**user/shared** (41): `browse_district` (anon), `browse_districts` (anon), `browse_upazila` (anon), `cancel_order`, `create_address`, `delete_address`, `forbid_change`, `get_buyer_application`, `get_cart`, `get_conversation`, `get_farmer_application`, `get_listing` (anon), `get_order`, `get_proof_path`, `get_receipt`, `list_addresses`, `list_conversations`, `list_crops` (anon), `list_districts` (anon), `list_farmer_orders`, `list_my_orders`, `list_my_payouts`, `list_upazilas` (anon), `me`, `orders_unread`, `pay_order`, `place_order`, `report_content`, `resubmit_buyer_application`, `resubmit_farmer_application`, `retail_prices` (anon), `search_listings` (anon), `send_message`, `set_chat_block`, `set_updated_at`, `start_conversation`, `submit_buyer_application`, `submit_farmer_application`, `unread_count`, `update_address`, `update_me`

**farmer** (11): `farmer_accept_order`, `farmer_add_listing_image`, `farmer_create_listing`, `farmer_delete_listing_image`, `farmer_get_payout_details`, `farmer_list_listings`, `farmer_listing_action`, `farmer_reject_order`, `farmer_save_payout_details`, `farmer_save_pickup`, `farmer_update_listing`

**buyer** (2): `buyer_accept_delivery`, `buyer_report_problem`

**cart** (3): `cart_add`, `cart_remove`, `cart_set`

**staff** (9): `staff_assign_vehicle`, `staff_get_order`, `staff_list_deliveries`, `staff_list_vehicles`, `staff_record_pickup`, `staff_save_vehicle`, `staff_set_delivery`, `staff_set_transport_cost`, `staff_update_shipment`

**admin** (47): `admin_buyer_document_path`, `admin_cancel_order`, `admin_card_image_path`, `admin_complete_order`, `admin_correct_retail_price`, `admin_create_crop`, `admin_create_market`, `admin_create_retail_price`, `admin_expire_retail_price`, `admin_flagged_images`, `admin_get_application`, `admin_get_listing`, `admin_get_order`, `admin_get_payment`, `admin_get_payout`, `admin_get_payout_details`, `admin_get_settings`, `admin_income`, `admin_list_applications`, `admin_list_crops`, `admin_list_listings`, `admin_list_markets`, `admin_list_orders`, `admin_list_payments`, `admin_list_payouts`, `admin_list_reports`, `admin_list_retail_prices`, `admin_list_routes`, `admin_list_users`, `admin_overview`, `admin_payout_action`, `admin_refund`, `admin_resolve_complaint`, `admin_resolve_report`, `admin_reveal_card_number`, `admin_reveal_payout_number`, `admin_review_application`, `admin_review_listing`, `admin_review_listing_image`, `admin_save_route`, `admin_set_commission`, `admin_set_delivery_settings`, `admin_takedown_listing`, `admin_update_crop`, `admin_update_market`, `admin_user_action`, `admin_verify_payout_details`


### 8.1 Private helper functions

Schema `private` holds 100 helper functions that are not exposed through the API. Examples with a known purpose from the code: `cur_user` (login check), `need_role`, `need_active`, `need_staff`, `j_text`, `j_int`, `j_dec`, `j_enum`, `j_date` (input validation), `fail` and `invalid` (errors), `audit` (audit log), `grant_api` (grants), `card_encrypt` and `card_decrypt` (encryption), `image_check` (mock AI), `mock_gateway` (mock payment), `do_refund`, `commission_now`, `settle_due` and `settle_order` (lazy automatic acceptance). Full list:

`add_event`, `address_json`, `assert_can_apply`, `assert_crop_usable`, `audit`, `buyer_fields`, `buyer_snapshot`, `can_delete_buyer_doc`, `can_delete_card`, `can_delete_listing_image`, `can_listen_chat`, `can_upload_buyer_doc`, `can_upload_card`, `can_upload_listing_image`, `can_upload_proof`, `can_view_buyer_doc`, `can_view_card`, `can_view_proof`, `card_decrypt`, `card_encrypt`, `card_hash`, `card_key`, `cart_issue`, `cart_view`, `chat_broadcast`, `check_buyer_doc`, `check_card_path`, `commission_now`, `complaint_json`, `complete_order`, `conv_of`, `conv_view`, `crop_json`, `cur_user`, `deduction_of`, `delivery_stage`, `do_refund`, `fail`, `farmer_owed`, `farmer_share`, `gateway_matches`, `grant_api`, `handle_new_auth_user`, `image_check`, `invalid`, `is_blocked_between`, `j_aliases`, `j_bool`, `j_date`, `j_dec`, `j_enum`, `j_grade`, `j_int`, `j_mobile`, `j_poisha`, `j_qty`, `j_text`, `latest_payment`, `like_pattern`, `line_total`, `listing_card`, `listing_db_error`, `listing_view`, `lock_own_listing`, `make_payout`, `market_json`, `mask_contact`, `mock_gateway`, `need_active`, `need_admin`, `need_role`, `need_staff`, `normalize_card`, `normalize_mobile`, `order_card`, `order_detail`, `order_event`, `order_no`, `order_qty`, `own_application`, `pay_no`, `payment_card`, `payment_view`, `payout_card`, `payout_details_json`, `price_json`, `proof_ok`, `release_stock`, `route_rate`, `settings_json`, `settle_due`, `settle_order`, `shipment_json`, `staff_role_for`, `suggest_charge`, `sync_payout`, `to_english_digits`, `today_bd`, `unit_weight`, `user_json`

## 9. Authentication data

- Supabase Auth keeps the credentials in `auth.users` (not part of this schema documentation).
- `public.users.auth_id` links an application account to `auth.users`. The role (`user_role`) and the status (`account_status`) live in `public.users` and are read from the database on every call.
- Admin and operator accounts exist only for e-mail addresses in `public.staff_allowlist`, promoted at login for a Google-confirmed e-mail.

## 10. Storage buckets

| Bucket | Public | Used for |
|---|---|---|
| `listing-images` | yes | Crop photos shown on listings |
| `farmer-cards` | no | Farmer-card photo (admin view only through an audited function, 60-second signed link) |
| `buyer-documents` | no | Buyer verification document (same rules) |
| `delivery-proofs` | no | Pickup, delivery and complaint photos (signed link after a database permission check) |

## 11. Edge Functions and RPC

- **Edge Functions:** none exist in the repository. The project rule is to use them only if something truly cannot be done in SQL.
- **RPC:** the browser calls the functions above through `supabase.rpc(name, { p })`. See [API-DOCUMENTATION.md](API-DOCUMENTATION.md).

## 12. Money and data rules

- Money is stored as integer poisha (1 BDT = 100 poisha), never as a decimal number.
- Quantity is `numeric(12,3)` in kilograms.
- Timestamps are `timestamptz` (UTC); the interface shows Asia/Dhaka time.
- Rules are put in the database as constraints where possible (CHECK, UNIQUE, partial unique index, composite foreign keys). Example: a partial unique index allows only one live payment per order (DECISIONS #38).

## 13. Database design decisions

The decisions behind the structure are recorded in `DECISIONS.md`. The ones that shaped the schema: #13 and #22 (closed tables and function API), #14 (units and pack weight), #16 (photo states), #18 (retail price validity), #23 and #49 (encrypted sensitive numbers), #34 and #35 (stock at order placement, one order per farmer with line items), #37 to #39 and #43 to #44 (money model and refunds), #46 (pickup quantities), #47 (complaints). See Chapter 4 of [PROJECT-REPORT.md](PROJECT-REPORT.md).

## 14. Items that could not be verified

| Item | Reason |
|---|---|
| Current live schema | Supabase access failed with a permission error during this task (see section 1). The last verification was on 2 December 2026. |
| Exact function bodies | Not reproduced here; they are in the migration files (6,034 lines of SQL in total). |
| Row counts and live data | Not read. |
| Supabase Auth settings (providers, e-mail confirmation, SMTP) | Configured in the Supabase dashboard, not in the repository. Custom SMTP is not set up (open item). |
