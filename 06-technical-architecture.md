# Technical architecture

## Shape

v1 is one Next.js application and one Supabase project.

```text
Browser (diner, restaurant staff, operator)
        |
        |  HTTPS
        v
Next.js (App Router, TypeScript)
        |
        |  server-only Supabase client (service role where required)
        |  user-scoped Supabase client (anon key + user JWT) for reads RLS already allows
        v
Supabase
   Auth (phone OTP)
   Postgres (system of record)
   Storage (restaurant photos, menu images)
   No edge function in v1 unless SMS delivery needs a scheduled expiry job
```

The browser never receives the service-role key. Privileged writes go through server actions or route handlers that check the signed-in user and then run a constrained database function.

A Chrome extension is a separate client that does not exist in v1. If it is built later, it talks to the same HTTP surface as the website and adds no second database.

## Why this shape

The team is learning full-stack development and shipping one city. A separate API service, a separate worker fleet, and a monorepo of packages would add failure modes without adding a Kochi capability. Server actions keep mutations next to the screens that trigger them. Postgres remains the place where capacity is true or false.

Scheduled work in v1 is small: expire stale requests, and send SMS. That can be a Supabase scheduled function or a secured cron hitting a Next.js route. One of those is enough. Pick when SMS is implemented. Do not add a queue product for it.

## Stack

| Concern | Choice | Role in v1 |
| --- | --- | --- |
| App framework | Next.js (App Router) | UI, server mutations, cron endpoint |
| UI | React, TypeScript, Tailwind CSS | Server and client components |
| Data and auth | Supabase | Auth, Postgres, Storage, row level security |
| Database | PostgreSQL | System of record |
| Validation | Zod (or equivalent schema library) | Parse every mutation input on the server |
| SMS | Provider adapter behind one module | Transactional reservation messages |
| Extension | Manifest V3, later package | Not in the v1 runtime |

Language is TypeScript in strict mode. Prices and counts are integers. Time is stored in `timestamptz` and rendered in `Asia/Kolkata`.

## Application boundaries

Route groups keep three surfaces in one app:

| Surface | Who | Examples |
| --- | --- | --- |
| Public site | Guests and customers | Catalogue, restaurant page, sign-in, my reservations |
| Restaurant console | Owner, manager, host | Menu, hours, capacity, service board, staff |
| Operator console | Cibus operator | Review queue, suspend, support lookup |

Shared UI components are fine. Shared permission checks are not optional. A component's location is not an access-control mechanism. Every mutation authorises on the server against membership or operator role.

Recommended top-level layout when implementation starts:

```text
app/
  (public)/          discovery, restaurant page, reserve
  (account)/         sign-in, my reservations
  (restaurant)/      console
  (operator)/        review and support
  api/cron/          scheduled expiry, if hosted on Next.js
lib/
  auth/
  reservations/      capacity checks call into Postgres
  sms/               provider adapter
supabase/
  migrations/
docs/
```

This layout is guidance for the first implementation pass, not code in the current change.

## Where the capacity invariant lives

The overlap rule from `04-business-rules.md` is enforced inside Postgres in a single transaction, using a row lock on the restaurant's reservation settings (or a dedicated lock row) so two confirms cannot both pass the read.

The application may pre-check availability to show a clear message. The pre-check is not the invariant. The insert or confirm function is the invariant.

Sketch of the write path:

1. Server action validates party size, slot alignment, notice, and advance window.
2. It calls a Postgres function `create_reservation` or `confirm_reservation` as the signed-in user.
3. The function locks the restaurant capacity row, sums overlapping covers in non-released states, and inserts or updates only if the party fits.
4. On success, the server enqueues or sends the SMS. SMS failure does not roll back a confirmed table. The send is recorded and retried. A diner would rather have a table and a late SMS than neither.

Released states (`declined`, `cancelled_by_customer`, `cancelled_by_restaurant`, `expired`) do not count as occupied. `requested` counts as occupied in request mode. `confirmed`, `seated`, `completed`, and `no_show` count as occupied.

## Read path

Public catalogue reads use the anon key and RLS policies that expose only `published` restaurants, their public hours, and active menus. Draft menus are invisible to the anon key.

The restaurant console reads through the user JWT. RLS returns rows only for restaurants where `restaurant_members` contains that user.

Operator reads of drafts go through the user JWT of an operator, with policies that recognise platform membership. Avoid using the service role for ordinary operator screens. Reserve the service role for migrations, SMS retry jobs, and expiry jobs that act as the system.

## Auth

Supabase Auth phone OTP. The app stores a `profiles` row keyed by `auth.users.id` with display name and phone.

Restaurant permissions are `restaurant_members` rows. Platform permissions are `platform_operators` rows. Neither is a custom claim that the client can set.

v1 phone numbers are Indian mobile numbers. International auth is unnecessary for the Kochi launch and increases OTP abuse.

## Files

Restaurant and menu photos live in Supabase Storage.

| Bucket | Access | Contents |
| --- | --- | --- |
| `restaurant-public` | Public read, staff write via policy | Profile and menu photos |
| `restaurant-private` | Staff and operators | Onboarding documents if FSSAI images are stored |

v1 can store the FSSAI number as text and skip document upload until operators ask for a file. Prefer fewer private files.

Images are constrained by type and size in the upload path (JPEG, PNG, WebP; a few MB). The database stores the storage path, alt text, and sort order.

## SMS module

One internal interface:

```text
sendReservationSms({ to, template, variables })
```

Templates are code, not free-form strings assembled in the UI. Providers sit behind the interface so MSG91, Gupshup, or another Indian provider can be chosen without touching reservation logic. The provider is an open decision because it depends on cost and DLT registration, which is an India telecom requirement for commercial SMS.

## What "AI-powered" means in the architecture

v1 has no model endpoint. The extension points are ordinary:

- Search is Postgres full text on name, cuisine, and area.
- Ranking is a simple published-at / area match, written in one function so a later ranker can replace it.
- Menu import, if it ever exists, writes drafts a human publishes. It never writes straight to a published menu.

Adding a model later is a server-side provider call from `lib/`, with restaurant-confirmed output. It is not a new system of record.

## Environments

| Environment | Data |
| --- | --- |
| Local | Supabase local or a personal dev project, fake restaurants |
| Staging | Separate Supabase project, SMS in test mode, rehearsal data |
| Production | Kochi restaurants and real phone numbers |

Keys differ per environment. Production service-role keys are only on the production host.

## Observability

v1 needs enough to run a weekend, not a full vendor stack:

- Structured server logs for reservation create, confirm, decline, and SMS result, with reservation id and restaurant id. No customer phone in the log line.
- Supabase database health and backups enabled.
- An operator-visible count of `requested` reservations older than 30 minutes, so a silent restaurant is visible.

Error tracking (for example Sentry) is worth adding before public launch and is not a domain dependency.

## Testing bar before real restaurants

- Unit tests for slot overlap, party-size bounds, and status transitions.
- One integration test that runs two concurrent creates against the last covers and expects one failure.
- A staging rehearsal: publish a restaurant, book as a customer, confirm as a host, cancel, and expire a request.

## ADR-style choices

**One app, one database.** The product's hard problem is a correct reservation book and a trustworthy menu. Network boundaries do not make that easier.

**Covers, not tables, in the first schema.** Named tables can be added as a second inventory mode later. Mixing both in v1 guarantees bugs in the only invariant that matters. The schema leaves room for a future `inventory_mode` on settings. v1 writes only `covers`.

**RLS on by default.** A missed `where restaurant_id = ...` in a student-built query must still return nothing. Policies are part of the feature.

**Server-owned writes for reservations.** Clients do not insert reservation rows directly. They call a function. Direct inserts make the capacity lock optional, and optional locks fail on the busiest night.

**Extension out of process.** Manifest V3 will not share the Next.js bundle. Keeping it out of v1 avoids host permissions, content scripts, and a second auth flow during launch.
