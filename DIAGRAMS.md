# Harvest.x Diagrams

> Part of the project report in `docs/project-report/`. Main report: [PROJECT-REPORT.md](PROJECT-REPORT.md).

All diagrams are written in Mermaid so they can be edited as text and rendered by GitHub, VS Code (Markdown Preview Mermaid support) or [mermaid.live](https://mermaid.live). Each diagram was drawn from the source code, the migrations, `FRS.md` and `DECISIONS.md`. Names of tables, functions, roles, pages and statuses are the real ones. Where something is a simplification, the explanation says so.

| Figure | Title | Used in report |
|---|---|---|
| 3.1 | Overall system architecture | Section 3.1 |
| 3.2 | Use case diagram | Section 3.6 |
| 3.3 | Entity relationship diagram (grouped) | Sections 3.7 and 4.8 |
| 3.4 | DFD level 0 | Section 3.8 |
| 3.5 | DFD level 1 | Section 3.8 |
| 3.6 | Activity diagram: farmer verification | Section 3.9 |
| 3.7 | Activity diagram: listing review | Section 3.9 |
| 3.8 | Activity diagram: order to payout | Section 3.9 |
| 3.9 | Sequence diagram: sign-in and "who am I" | Section 3.10 |
| 3.10 | Sequence diagram: place an order | Section 3.10 |
| 3.11 | Sequence diagram: mock payment | Section 3.10 |
| 3.12 | Sequence diagram: chat message with masking | Section 3.10 |
| 3.13 | Component diagram (frontend) | Section 3.11 |
| 3.14 | Deployment diagram | Section 3.12 |
| 3.15 | Authentication and authorization flow | Section 3.16 |
| 3.16 | State diagrams: order, shipment, payout | Section 3.17 |
| 3.17 | Database access layers (security architecture) | Section 3.18 |

---

## Figure 3.1: Overall system architecture

The browser runs the React application, which is published as static files on GitHub Pages. The application has **no application server**. It calls Supabase directly: Auth for login, PostgREST for the SQL functions (`supabase.rpc`), Storage for files and Realtime for chat signals. The business rules are in PostgreSQL functions.

```mermaid
flowchart LR
    subgraph Browser["User's browser"]
        UI["React 19 + Vite app<br/>react-router, react-i18next (bn/en)"]
        API["api.js route table<br/>(107 entries)"]
        UI --> API
    end

    subgraph GH["GitHub"]
        REPO["Repository harvest.x"]
        PAGES["GitHub Pages<br/>static files"]
        REPO --> PAGES
    end

    subgraph SB["Supabase project (free tier)"]
        AUTH["Supabase Auth<br/>Google + e-mail/password"]
        REST["PostgREST<br/>rpc(function)"]
        STO["Storage<br/>4 buckets"]
        RT["Realtime<br/>private channel chat:id"]
        subgraph PG["PostgreSQL"]
            FN["113 public functions<br/>SECURITY DEFINER"]
            PRIV["100 private helpers"]
            TAB["35 closed tables<br/>RLS on, no policy"]
            FN --> PRIV
            FN --> TAB
        end
        REST --> FN
        AUTH -. "auth.users" .-> TAB
        STO -. "policies call private.can_*" .-> PRIV
        RT -. "policy chat_listen" .-> PRIV
    end

    PAGES -->|"loads the app"| UI
    API -->|"supabase.rpc"| REST
    UI -->|"supabase.auth"| AUTH
    UI -->|"upload, signed URL"| STO
    UI -->|"subscribe"| RT
```

---

## Figure 3.2: Use case diagram

Mermaid has no UML use-case notation, so actors and use cases are drawn as a flowchart. Use cases are taken from the pages in `client/src/App.jsx` and the requirements in `FRS.md`. Only implemented use cases are drawn; Module 5 (aggregation), Module 13 (demand board, price gap) and notifications are **not implemented** and are therefore not shown.

```mermaid
flowchart LR
    V(["Visitor"])
    G(["General user"])
    F(["Farmer"])
    B(["Approved buyer"])
    O(["Operator"])
    A(["Administrator"])

    subgraph PUB["Public"]
        U1["Browse districts, upazilas, listings"]
        U2["Search crops (Bangla/English)"]
        U3["View retail market prices"]
    end
    subgraph ACC["Account"]
        U4["Register, log in, reset password"]
        U5["Manage profile and addresses"]
        U6["Apply as farmer or buyer"]
    end
    subgraph FARM["Farmer"]
        U7["Create, edit, publish listings with photos"]
        U8["Chat with buyers"]
        U9["Accept or reject orders; set pickup details"]
        U10["Save payout details; view payouts"]
    end
    subgraph BUY["Buyer"]
        U11["Chat with farmers; report; block"]
        U12["Use cart and place orders"]
        U13["Pay (mock) and view receipt"]
        U14["Accept delivery or report a problem"]
    end
    subgraph STAFF["Staff"]
        U15["Set delivery charge and dates"]
        U16["Assign vehicle; record pickup and shipment"]
    end
    subgraph ADM["Administrator"]
        U17["Review applications, listings, photos"]
        U18["Suspend or ban users"]
        U19["Manage crops, markets, retail prices"]
        U20["Resolve reports and complaints"]
        U21["Refund; set commission and delivery settings"]
        U22["Record payouts; view income"]
    end

    V --> U1 & U2 & U3
    G --> U4 & U5 & U6
    F --> U7 & U8 & U9 & U10
    B --> U11 & U12 & U13 & U14
    O --> U15 & U16
    A --> U15 & U16 & U17 & U18 & U19 & U20 & U21 & U22
```

---

## Figure 3.3: Entity relationship diagram (grouped, key columns)

All 35 tables exist in the database. This figure shows the main business tables and their key columns, so that it stays readable. The complete list of relationships is Figure DB-1 in [DATABASE-DOCUMENTATION.md](DATABASE-DOCUMENTATION.md). Relationships were read from the foreign keys; the audit, verification, retail-price and staff tables are left out here.

```mermaid
erDiagram
    users ||--o| farmer_profiles : "user_id"
    users ||--o| buyer_profiles : "user_id"
    users ||--o{ addresses : "user_id"
    districts ||--o{ upazilas : "district_id"
    farmer_profiles ||--o{ listings : "farmer_id"
    crops ||--o{ listings : "crop_id"
    listings ||--o{ listing_images : "listing_id"
    buyer_profiles ||--o{ conversations : "buyer_id"
    farmer_profiles ||--o{ conversations : "farmer_id"
    listings ||--o{ conversations : "listing_id"
    conversations ||--o{ messages : "conversation_id"
    buyer_profiles ||--o{ cart_items : "buyer_id"
    listings ||--o{ cart_items : "listing_id"
    buyer_profiles ||--o{ orders : "buyer_id"
    farmer_profiles ||--o{ orders : "farmer_id"
    orders ||--|{ order_items : "order_id"
    orders ||--o{ order_events : "order_id"
    orders ||--o{ payments : "order_id"
    payments ||--o{ refunds : "payment_id"
    orders ||--o{ shipments : "order_id"
    vehicles ||--o{ shipments : "vehicle_id"
    shipments ||--o{ shipment_events : "shipment_id"
    order_items ||--o{ pickup_items : "order_item_id"
    orders ||--o{ settlements : "order_id"
    orders ||--o{ complaints : "order_id"
    orders ||--o{ payouts : "order_id"
    payouts ||--o{ payout_events : "payout_id"
    farmer_profiles ||--o{ payout_details : "farmer_id"

    users {
        bigint id PK
        text email
        user_role role
        account_status status
        uuid auth_id
    }
    farmer_profiles {
        bigint user_id PK
        text farmer_card_last4
        verification_status verification_status
    }
    buyer_profiles {
        bigint user_id PK
        text business_name
        verification_status verification_status
        text document_path
    }
    listings {
        bigint id PK
        bigint farmer_id FK
        bigint crop_id FK
        listing_unit unit
        numeric quantity_available
        bigint asking_price_poisha
        listing_status status
    }
    orders {
        bigint id PK
        bigint buyer_id FK
        bigint farmer_id FK
        order_status status
        bigint subtotal_poisha
        bigint delivery_charge_poisha
    }
    order_items {
        bigint id PK
        bigint order_id FK
        numeric quantity
        bigint unit_price_poisha
    }
    payments {
        bigint id PK
        bigint order_id FK
        payment_status status
        bigint amount_poisha
        int commission_bps
        bigint refunded_poisha
    }
    shipments {
        bigint id PK
        bigint order_id FK
        shipment_status status
        timestamptz inspection_deadline
    }
    settlements {
        bigint order_id PK
        bigint actual_value_poisha
        bigint deduction_poisha
    }
    payouts {
        bigint id PK
        bigint order_id FK
        payout_status status
        bigint amount_poisha
    }
```

*Note.* The diagram shows `users` to `farmer_profiles` and `buyer_profiles` as one-to-zero-or-one, because those profile tables use `user_id` as their key. Data types are shown in simplified form.

---

## Figure 3.4: Data flow diagram, level 0 (context)

At level 0 the whole system is one process, with the external entities that exchange data with it. The payment gateway and the AI image check are **mock** functions inside the database, so they are not external entities today.

```mermaid
flowchart LR
    Visitor["Visitor"] -->|"search, browse"| SYS(("Harvest.x"))
    SYS -->|"listings, prices"| Visitor
    Farmer["Farmer"] -->|"application, listings, photos, pickup details, payout details"| SYS
    SYS -->|"status, orders, settlements, payouts"| Farmer
    Buyer["Buyer"] -->|"application, cart, payment, acceptance, complaint"| SYS
    SYS -->|"orders, receipts, delivery timeline"| Buyer
    Staff["Operator / Admin"] -->|"reviews, delivery records, refunds, payout records, settings"| SYS
    SYS -->|"queues, reports, income"| Staff
    Google["Google Sign-In"] <-->|"identity"| SYS
```

---

## Figure 3.5: Data flow diagram, level 1

Level 1 splits the system into the processes that exist as groups of database functions. Data stores are the real tables.

```mermaid
flowchart TB
    Visitor["Visitor"]
    Farmer["Farmer"]
    Buyer["Buyer"]
    Staff["Admin / Operator"]

    P1(["1 Accounts and verification"])
    P2(["2 Discovery and listings"])
    P3(["3 Chat and reports"])
    P4(["4 Cart and orders"])
    P5(["5 Mock payment and refunds"])
    P6(["6 Delivery and complaints"])
    P7(["7 Payout and income"])

    D1[("users, farmer_profiles, buyer_profiles, addresses")]
    D2[("crops, listings, listing_images, retail_prices, districts, upazilas")]
    D3[("conversations, messages, user_blocks, reports")]
    D4[("cart_items, orders, order_items, order_events")]
    D5[("payments, refunds, platform_settings")]
    D6[("shipments, shipment_events, pickup_items, vehicles, delivery_routes, complaints")]
    D7[("settlements, payouts, payout_details, payout_events")]
    D8[("audit_logs, verification_events")]

    Farmer & Buyer --> P1 --> D1
    Staff -->|"approve or reject"| P1
    P1 --> D8
    Visitor --> P2
    Farmer --> P2
    Staff -->|"review"| P2
    P2 <--> D2
    Buyer & Farmer --> P3 <--> D3
    Buyer --> P4 <--> D4
    P4 -->|"reserve stock"| D2
    Buyer --> P5 <--> D5
    P5 --> D8
    Staff --> P6
    Farmer --> P6
    Buyer --> P6
    P6 <--> D6
    P6 --> D4
    Farmer --> P7
    Staff --> P7
    P7 <--> D7
    P7 --> D8
    D5 --> P7
    D6 --> P7
```

---

## Figure 3.6: Activity diagram, farmer verification

Based on FR-3, DECISIONS #2 and #6. A user stays a `general_user` until approved, so a role of `farmer` always means "approved".

```mermaid
flowchart TD
    A([Start]) --> B["General user opens /apply/farmer"]
    B --> C["Fills details and uploads farmer-card photo<br/>(private bucket farmer-cards)"]
    C --> D["submit_farmer_application<br/>card number encrypted, hash checked for duplicates"]
    D --> E["Status: pending"]
    E --> F{"Admin reviews<br/>admin_review_application"}
    F -->|"approve"| G["Role becomes farmer<br/>audit log written"]
    F -->|"request correction"| H["Status: correction_requested"]
    F -->|"reject"| I["Status: rejected"]
    H --> J["Farmer edits and resubmits<br/>resubmit_farmer_application"]
    I --> J
    J --> E
    G --> K([End])
```

---

## Figure 3.7: Activity diagram, listing review

Based on FR-8, FR-11, FR-12, DECISIONS #15 and #16.

```mermaid
flowchart TD
    A([Start]) --> B["Farmer creates draft listing"]
    B --> C["Adds 1 to 6 photos<br/>mock AI check: match / mismatch / uncertain / failed"]
    C --> D["Farmer submits for review"]
    D --> E["Status: pending_review"]
    E --> F{"Any photo flagged<br/>or admin_rejected?"}
    F -->|"yes"| G["Admin must resolve the photo first"]
    G --> H{"Admin photo decision"}
    H -->|"approve photo"| E
    H -->|"reject photo"| I["Listing returned to farmer with reason"]
    F -->|"no"| J{"Admin listing decision"}
    J -->|"approve"| K["Status: live (visible to everyone)"]
    J -->|"reject"| I
    I --> B
    K --> L{"Farmer edits?"}
    L -->|"crop, location, unit, price, description"| E
    L -->|"quantity, minimum, date only"| K
```

---

## Figure 3.8: Activity diagram, order to payout

The main business workflow (Modules 6 to 9, DECISIONS #34 to #50). Swimlanes are shown as sub-graphs.

```mermaid
flowchart TD
    subgraph BUYER["Buyer"]
        b1["Adds listings to cart"] --> b2["place_order<br/>one order per farmer, stock reserved"]
        b5["pay_order (mock)<br/>product + delivery charge, one payment"]
        b9{"Inspection period<br/>(24 h default)"}
        b10["buyer_accept_delivery"]
        b11["buyer_report_problem"]
    end
    subgraph FARMER["Farmer"]
        f1{"Accept order?"}
        f2["farmer_save_pickup<br/>marks ready for pickup"]
    end
    subgraph STAFF["Staff (admin or operator)"]
        s1["staff_set_delivery<br/>confirm charge and dates"]
        s2["staff_assign_vehicle"]
        s3["staff_record_pickup<br/>weight, grade, photo; shortage refunded"]
        s4["staff_update_shipment<br/>in transit, delivered with proof"]
    end
    subgraph ADMIN["Administrator"]
        a1["admin_resolve_complaint<br/>refund or reject, reason required"]
        a2["admin_payout_action<br/>processing, paid, failed, reversed"]
    end

    b2 --> f1
    f1 -->|"reject: stock returned"| X1([Order rejected])
    f1 -->|"accept"| s1 --> b5 --> f2 --> s2 --> s3 --> s4 --> b9
    b9 -->|"accepts"| b10 --> P["Settlement and payout become payable"]
    b9 -->|"does nothing, time ends<br/>lazy automatic acceptance"| P
    b9 -->|"reports a problem"| b11 --> a1 -->|"closes complaint and accepts order"| P
    P --> a2 --> Z([Order completed and farmer paid])
```

---

## Figure 3.9: Sequence diagram, sign-in and "who am I"

The role is read from the database (`me`), never from the login token. Based on `AuthContext.jsx`.

```mermaid
sequenceDiagram
    actor U as User
    participant App as React app (AuthContext)
    participant Auth as Supabase Auth
    participant DB as PostgreSQL (rpc me)

    U->>App: Google button or e-mail + password
    App->>Auth: signInWithOAuth / signInWithPassword
    Auth-->>App: session (JWT) stored by supabase-js
    App->>DB: rpc('me')
    Note over DB: private.cur_user links auth_id to public.users,<br/>blocks banned accounts, promotes staff_allowlist e-mails
    DB-->>App: role, status, profile
    alt account banned
        App->>Auth: signOut
        App-->>U: login page with ACCOUNT_BANNED message
    else active or suspended
        App-->>U: pages shown for the role
    end
```

---

## Figure 3.10: Sequence diagram, place an order

`place_order` is one database function, therefore one transaction. Based on Module 6 and DECISIONS #34 and #35.

```mermaid
sequenceDiagram
    actor B as Buyer
    participant App as React app
    participant DB as place_order (PostgreSQL)

    B->>App: Press "place order" in /cart
    App->>DB: rpc('place_order', { addressId, note })
    Note over DB: cur_user, need_role(buyer), need_active
    DB->>DB: lock cart and listings
    DB->>DB: validate stock, minimum purchase, route supported
    DB->>DB: conditional UPDATE of stock (no overselling)
    DB->>DB: insert orders (one per farmer), order_items snapshot, order_events
    DB-->>App: orders created
    alt validation fails
        DB-->>App: error code (CART_HAS_PROBLEMS, NOT_ENOUGH_STOCK, ...)
        App-->>B: translated message
    end
    App-->>B: Redirect to /orders
```

---

## Figure 3.11: Sequence diagram, mock payment

Based on `pay_order` and DECISIONS #37 and #38. The "gateway" is the SQL function `private.mock_gateway`; no card or wallet number is sent.

```mermaid
sequenceDiagram
    actor B as Buyer
    participant App as PayOrder page
    participant DB as pay_order (PostgreSQL)
    participant GW as private.mock_gateway

    B->>App: Choose bKash / Nagad / card and confirm
    App->>DB: rpc('pay_order', { orderId, method, idempotencyKey })
    DB->>DB: lock the order row first
    DB->>DB: check delivery charge confirmed, order accepted
    alt same idempotency key already used
        DB-->>App: first answer again (replayed: true)
    else live payment already exists
        DB-->>App: ORDER_ALREADY_PAID
    else new attempt
        DB->>GW: reference, amount, currency BDT
        GW-->>DB: result
        DB->>DB: gateway_matches (order ref, amount, BDT)
        DB->>DB: store payment with commission snapshot
        DB-->>App: paid or failed (reason)
    end
```

---

## Figure 3.12: Sequence diagram, chat message with masking

Based on `012_chat.sql`, `Chat.jsx` and DECISIONS #32.

```mermaid
sequenceDiagram
    actor S as Sender
    participant App as Chat page
    participant DB as send_message
    participant RT as Realtime chat:id
    actor R as Other person

    S->>App: Type message
    App->>DB: rpc('send_message', { conversationId, body })
    DB->>DB: check participant, not blocked, 30 per minute limit
    DB->>DB: replace phone, e-mail, links with [phone hidden] etc.
    DB->>DB: store message with was_masked flag
    DB-->>App: message and wasMasked
    DB-->>RT: look-now signal
    RT-->>R: page loads newer messages
    Note over R,App: The page also polls every 8 seconds
```

---

## Figure 3.13: Component diagram (frontend)

Based on `client/src`. Pages call `api()`; only `api.js` and `AuthContext.jsx` talk to Supabase (plus `Chat.jsx` for Realtime).

```mermaid
flowchart TB
    subgraph APP["client/src"]
        MAIN["main.jsx, App.jsx<br/>routes and Protected wrapper"]
        AUTHC["AuthContext.jsx<br/>session, role, login functions"]
        I18N["i18n.js + locales/bn.json, en.json"]
        FMT["format.js<br/>BDT, Bangla digits, Dhaka dates"]
        IMG["imageTools.js<br/>compress, GPS"]
        COMP["components/<br/>shared UI pieces"]
        subgraph PAGES["pages/ (43 pages)"]
            PUBP["Public: Home, Search, DistrictPage,<br/>UpazilaPage, ListingDetail"]
            USERP["Account: Login, Profile, ApplyFarmer, ApplyBuyer"]
            TRADE["Trade: Cart, MyOrders, OrderDetail, PayOrder,<br/>Receipt, Messages, Chat"]
            FARMP["Farmer: FarmerListings, ListingForm,<br/>FarmerOrders, FarmerPayouts"]
            STAFFP["Staff: StaffDeliveries, StaffOrder, StaffVehicles"]
            ADMP["Admin: 18 pages (applications, listings, orders,<br/>payments, payouts, income, delivery, ...)"]
        end
        APIJS["api.js<br/>route table, uploads, error conversion"]
        SBJS["supabase.js<br/>single client"]
    end
    EXT["Supabase<br/>Auth, PostgREST, Storage, Realtime"]

    MAIN --> PAGES
    MAIN --> AUTHC
    PAGES --> I18N
    PAGES --> FMT
    PAGES --> COMP
    FARMP --> IMG
    PAGES --> APIJS
    AUTHC --> APIJS
    AUTHC --> SBJS
    APIJS --> SBJS
    TRADE -. "Realtime (Chat.jsx)" .-> SBJS
    SBJS --> EXT
```

---

## Figure 3.14: Deployment diagram

Based on `scripts/publish-pages.sh`, `.github/workflows/` and the GitHub Pages settings screenshot taken on 20 November 2026 (source "Deploy from a branch", branch `main`, folder `/ (root)`). The built site is copied to the repository root and committed.

```mermaid
flowchart LR
    DEV["Developer machine<br/>VS Code + Claude Code"]
    subgraph GITHUB["GitHub (muhammad-shahadat/harvest.x)"]
        MAIN["branch main<br/>source + built site (index.html, 404.html, assets/)"]
        PAGES["GitHub Pages<br/>https://muhammad-shahadat.github.io/harvest.x/"]
        WF["Workflows in .github/workflows<br/>(static.yml, jekyll-gh-pages.yml)"]
    end
    subgraph SUPA["Supabase project harvest.x (free tier, region not recorded in repository)"]
        S_AUTH["Auth"]
        S_DB["PostgreSQL + PostgREST"]
        S_STO["Storage"]
        S_RT["Realtime"]
    end
    BROWSER["User's browser"]
    TESTDB["Local PostgreSQL 16<br/>+ supabase_shim.sql (tests only)"]

    DEV -->|"bash scripts/publish-pages.sh<br/>git push"| MAIN
    DEV -->|"apply_migration after local tests pass"| S_DB
    DEV -->|"npm test (jest)"| TESTDB
    MAIN --> PAGES
    MAIN -.-> WF
    PAGES -->|"static files"| BROWSER
    BROWSER -->|"HTTPS"| S_AUTH & S_DB & S_STO & S_RT
```

*Note.* An earlier version used Render (Express server) and Neon; both were removed (DECISIONS #12 and #22). The workflow files exist in the repository, but which of them actually produced each deployment was not verified in this report.

---

## Figure 3.15: Authentication and authorization flow

Authentication is done by Supabase Auth. Authorization is done inside every database function by reading the role and status from `public.users` on every call.

```mermaid
flowchart TD
    A["Request: supabase.rpc(fn, { p })"] --> B{"Function open to anon?<br/>(9 browse functions)"}
    B -->|"yes"| C["private.cur_user(false)<br/>optional login"]
    B -->|"no"| D{"Valid JWT?"}
    D -->|"no"| E["42501 permission denied<br/>app signs out, login page"]
    D -->|"yes"| F["private.cur_user(true)<br/>load public.users row by auth_id"]
    F --> G{"status = banned?"}
    G -->|"yes"| H["ACCOUNT_BANNED"]
    G -->|"no"| I["private.need_role(...)"]
    I -->|"role not allowed"| J["error (403/404 style)"]
    I -->|"allowed"| K{"Starts new activity?"}
    K -->|"yes"| L["private.need_active<br/>suspended users refused"]
    K -->|"no (finishing old work)"| M["ownership check on the id"]
    L --> M
    M -->|"not owner"| N["*_NOT_FOUND (404)"]
    M -->|"owner or staff"| O["run business logic in one transaction<br/>private.audit for admin/money actions"]
    C --> O
```

---

## Figure 3.16: State diagrams

Statuses are the values of the enumerated types `order_status`, `shipment_status` and `payout_status`. The arrows are the transitions described in DECISIONS #34, #36, #45 to #49 and in the migrations; this is a summary, not the full function logic.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> placed
    placed --> accepted: farmer accepts
    placed --> rejected: farmer rejects (stock returned)
    placed --> cancelled: buyer or admin cancels
    accepted --> cancelled: admin cancels (refund if paid)
    accepted --> completed: buyer accepts, time ends, or complaint closed
    rejected --> [*]
    cancelled --> [*]
    completed --> [*]
```

```mermaid
stateDiagram-v2
    direction LR
    [*] --> scheduled
    scheduled --> picked_up: staff records pickup
    picked_up --> in_transit
    picked_up --> delivered: with recipient name or photo
    in_transit --> delivered: with proof
    in_transit --> delivery_attempted
    delivery_attempted --> in_transit
    in_transit --> delivery_exception
    delivered --> [*]
```

```mermaid
stateDiagram-v2
    direction LR
    [*] --> pending: order accepted by buyer, no open complaint
    pending --> processing: admin, details verified
    pending --> paid: admin, details verified
    processing --> paid
    processing --> failed
    failed --> processing: retry
    paid --> reversed: admin with reason
    reversed --> [*]: new pending payout created
    paid --> [*]
```

*Note.* The exact allowed transitions of the shipment and payout flows are enforced by the functions `staff_update_shipment` and `admin_payout_action`. The diagrams above summarize the behaviour described in the project documents and were not generated from the code.

---

## Figure 3.17: Database access layers (security architecture)

```mermaid
flowchart TB
    CLIENT["Browser with publishable key<br/>(roles anon / authenticated)"]
    GRANT{"EXECUTE granted?<br/>private.grant_api"}
    FUNC["public.fn(p jsonb)<br/>SECURITY DEFINER, search_path empty"]
    HELP["private helpers<br/>cur_user, need_role, need_active, j_*, audit"]
    TABLES[("35 tables<br/>RLS on, no policies")]
    VAULT["Supabase Vault<br/>encryption key"]
    LOGS[("audit_logs, event tables<br/>append-only triggers")]

    CLIENT -->|"direct table access"| DENIED["Denied: RLS with no policy"]
    CLIENT --> GRANT
    GRANT -->|"not granted"| DENIED2["Denied"]
    GRANT -->|"granted"| FUNC
    FUNC --> HELP
    FUNC --> TABLES
    FUNC --> LOGS
    HELP -.-> VAULT
```
