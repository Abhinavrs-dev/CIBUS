# Data model

Postgres is the system of record. Names below are the recommended tables. Types are the logical types to implement in a migration after the open decisions are confirmed.

Identifiers are UUIDs. Money is `integer` paise. Timestamps are `timestamptz`. Enums are Postgres enums or text with a check constraint; prefer enums for reservation status so illegal states are harder to insert.

## Entity overview

```text
auth.users
   └── profiles
   └── restaurant_members ── restaurants ── areas
   └── platform_operators              ├── restaurant_cuisines ── cuisines
                                       ├── restaurant_photos
                                       ├── opening_hours
                                       ├── closures
                                       ├── menus ── menu_sections ── menu_items
                                       ├── reservation_settings
                                       └── reservations ── reservation_events
staff_invites
sms_messages
operator_audit_log
```

## profiles

Extends Supabase `auth.users`.

| Column | Notes |
| --- | --- |
| id | PK, equals `auth.users.id` |
| full_name | Required before creating a reservation |
| phone_e164 | Verified phone, unique |
| created_at, updated_at | |

The customer "role" is implicit: any profile may reserve. There is no separate customers table.

## platform_operators

| Column | Notes |
| --- | --- |
| user_id | PK, FK profiles |
| created_at | |

A row means Cibus operator access. Seed the founder's user after first sign-in.

## areas

Seed data, not user generated.

| Column | Notes |
| --- | --- |
| id | |
| slug | `kakkanad`, `fort-kochi` |
| name | Display name |
| sort_order | |

## restaurants

| Column | Notes |
| --- | --- |
| id | |
| slug | Unique, public URL |
| display_name | |
| legal_name | |
| description | Plain text |
| area_id | FK |
| address_line | Public |
| lat, lng | Required before review |
| venue_phone_e164 | Public |
| price_band | `1`–`4` |
| pure_veg | Boolean |
| serves_alcohol | Boolean, default false |
| fssai_number | Required before review |
| prices_include_tax | Boolean, default true |
| status | `draft`, `pending_review`, `published`, `rejected`, `suspended`, `archived` |
| rejection_reason | Nullable |
| published_at | Nullable |
| created_at, updated_at | |

`listing_type` is reserved as a future column. v1 rows are restaurants. Do not add home-kitchen columns "just in case" beyond this note.

## restaurant_members

| Column | Notes |
| --- | --- |
| restaurant_id | FK |
| user_id | FK |
| role | `owner`, `manager`, `host` |
| created_at | |
| Primary key | `(restaurant_id, user_id)` |

Exactly one `owner` per restaurant. Enforce with a partial unique index on `(restaurant_id)` where `role = 'owner'`.

## staff_invites

| Column | Notes |
| --- | --- |
| id | |
| restaurant_id | |
| phone_e164 | |
| role | `manager` or `host` |
| invited_by | FK profiles |
| expires_at | |
| accepted_at | Nullable |
| revoked_at | Nullable |

## cuisines and restaurant_cuisines

`cuisines`: id, slug, name.

`restaurant_cuisines`: restaurant_id, cuisine_id. Composite primary key.

Seed examples: Kerala, Malabar, Syrian Christian, Coastal, South Indian, North Indian, Chinese, Arabian, Continental, Cafe, Bakery, Biryani, Seafood.

Operators can add cuisines. Restaurants cannot invent a cuisine row in v1; they pick from the list. This keeps filters usable.

## opening_hours

| Column | Notes |
| --- | --- |
| id | |
| restaurant_id | |
| weekday | `0`–`6`, Monday = 0 |
| opens_at, closes_at | Local time, stored as `time` |
| is_bookable | Boolean. When false, the interval is display-only (open, but no Cibus tables) |

Multiple rows per weekday are allowed for split services. Overnight hours (close after midnight) are represented as two rows if they occur. v1 UI can forbid overnight intervals if that is simpler; Kochi dine-in rarely needs them. If forbidden, say so in the editor.

## closures

| Column | Notes |
| --- | --- |
| id | |
| restaurant_id | |
| starts_on, ends_on | Inclusive dates in Kochi |
| reason | Optional, shown publicly if present ("Closed for Onam") |

## menus, menu_sections, menu_items

**menus:** id, restaurant_id, name, is_active, sort_order.

**menu_sections:** id, menu_id, name, sort_order.

**menu_items:** id, section_id, name, description, price_paise, diet (`veg`, `egg`, `non_veg`), is_available, sort_order.

Public pages read the active menu only. Restaurants may keep inactive menus as drafts for a service they are not currently selling.

Photos can attach to restaurants in v1. Item-level photos are optional and can wait; the table `menu_item_photos` is unnecessary until a partner asks. Restaurant-level gallery is enough to launch.

## restaurant_photos

| Column | Notes |
| --- | --- |
| id | |
| restaurant_id | |
| storage_path | |
| alt_text | |
| sort_order | |

## reservation_settings

One row per restaurant.

| Column | Notes |
| --- | --- |
| restaurant_id | PK |
| confirmation_mode | `instant` or `request` |
| max_covers | Occupancy ceiling for any moment |
| seating_duration_minutes | Default 90 |
| slot_minutes | Default 30, fixed in v1 even if stored |
| advance_days | 1–30, default 7 |
| min_notice_minutes | Default 60 |
| customer_cancel_cutoff_minutes | Default 120 |
| request_expiry_minutes | Default 120, request mode |
| inventory_mode | v1 always `covers` |

This row is also the lock target for reservation writes.

## reservations

| Column | Notes |
| --- | --- |
| id | |
| restaurant_id | |
| customer_id | FK profiles |
| status | See lifecycle |
| party_size | 1–12 |
| starts_at | Slot start, `timestamptz` |
| ends_at | `starts_at + seating duration` at time of booking |
| customer_name_snapshot | |
| customer_phone_snapshot | |
| note | Nullable, max 300 |
| created_by | FK profiles. Equals customer for self-serve; a staff user for phone bookings |
| source | `online` or `staff` |
| confirmed_at, cancelled_at, seated_at | Nullable |
| cancellation_reason | Nullable |
| created_at, updated_at | |

Indexes:

- `(restaurant_id, starts_at)` for the board.
- `(customer_id, starts_at)` for my reservations.
- Partial index of active statuses for the overlap query.

`ends_at` is stored so a later change to the restaurant's default duration does not rewrite existing occupancy.

## reservation_events

Append-only.

| Column | Notes |
| --- | --- |
| id | |
| reservation_id | |
| from_status | Nullable on create |
| to_status | |
| actor_id | Nullable for system expiry |
| actor_kind | `customer`, `staff`, `operator`, `system` |
| note | Optional |
| created_at | |

The board can be rebuilt from reservations plus this log. Support needs the log when a restaurant says they never declined a table.

## sms_messages

| Column | Notes |
| --- | --- |
| id | |
| reservation_id | Nullable |
| to_phone_e164 | |
| template | |
| provider_id | Nullable until accepted |
| status | `pending`, `sent`, `failed` |
| created_at, sent_at | |

## operator_audit_log

| Column | Notes |
| --- | --- |
| id | |
| operator_id | |
| action | `publish`, `reject`, `suspend`, `reinstate`, `lookup` |
| restaurant_id | Nullable |
| target_id | Text, reservation or user id when relevant |
| reason | |
| created_at | |

Lookups of customer phones are audited. A support tool that is not audited will be misused.

## Occupancy query

For a candidate interval `[start, end)` at a restaurant, occupied covers are:

```text
sum(party_size) of reservations
where restaurant_id = :id
  and status in ('requested','confirmed','seated','completed','no_show')
  and starts_at < :end
  and ends_at > :start
```

The candidate is allowed when, for every 30-minute checkpoint from `start` inclusive to `end` exclusive, `occupied + party_size <= max_covers`.

The checkpoint method matches how the restaurant thinks ("the 8:30 wave") and catches overlaps that a single sum over the whole duration would under-count if existing bookings only cover part of the window.

Example. Max covers 20. Duration 90 minutes.

- Existing confirmed: 12 covers at 19:00–20:30.
- Candidate: 10 covers at 20:00–21:30.
- At 20:00 the overlap is 22. Refuse.
- Candidate: 8 covers at 20:00–21:30.
- At 20:00 the overlap is 20. Allow.

`completed` and `no_show` stay in the sum so the historical service still explains why the slot was full. They only matter for the current evening; past nights do not overlap new starts.

## Row level security, summary

Detailed threats are in `09-security.md`. The policy intent:

| Table | Anon / customer | Restaurant member | Operator |
| --- | --- | --- | --- |
| restaurants | Published columns only | Own restaurant, all statuses | All |
| menus and items | Active menu of published restaurants | Own restaurant | All |
| reservations | Own rows, without other parties' data | Own restaurant | All |
| reservation_settings | None | Owner and manager write; host read | Read |
| profiles | Own row | Own row | Support fields |
| operator_audit_log | None | None | Insert and read |

Customers do not receive `max_covers` or other parties' rows. Availability is a function result: allowed or not, optionally with a list of start times that currently fit. Returning the numeric remaining cover count to the public client makes it easier to game large parties; v1 returns bookable start times only.

## Future tables that v1 will not create

Creating these now would imply a product that does not exist:

- orders, order_items, payments, refunds
- delivery_jobs, courier_profiles
- reviews
- home_kitchens
- floor_tables, table_joins
- recommendation_events
- extension_installs

When pre-order starts, it should reference `menu_items` and `restaurants` without overloading `reservations`. A reservation is not an order.
