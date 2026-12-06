# Security and privacy

v1 holds restaurant commercial data and diner phone numbers. The harm to design against is a diner's phone number leaking to other diners or to a fake restaurant, a restaurant's draft menu leaking, and a capacity check that can be bypassed from the browser.

This document is the security requirement for implementation. It is not a penetration test.

## Assets

| Asset | Sensitivity | Notes |
| --- | --- | --- |
| Customer phone number | High | Identity and contactability |
| Reservation note | Medium | May mention a celebration or accessibility need |
| Exact reservation history | Medium | Pattern of where someone eats |
| Draft menus and FSSAI number | Medium | Not public until the restaurant is |
| Staff membership | Medium | Grants access to customer phones |
| Operator actions | High | Can unpublish a business |
| Service-role key | Critical | Bypasses RLS |
| SMS provider credentials | Critical | Cost and message integrity |

Menu prices on a published restaurant are public on purpose.

## Identity

- Phone OTP via Supabase Auth. Session is the Supabase JWT.
- v1 accepts `+91` mobile numbers only.
- OTP requests are rate-limited per phone and per client IP.
- A user cannot set their own phone to an arbitrary value without completing OTP on the new number.
- Restaurant role and operator role are rows in Postgres, not user-editable metadata.

## Authorisation

Row level security is enabled on every application table. There is no "we'll add policies later" table in production.

Server actions that mutate reservations, memberships, or listing status:

1. Require a signed-in user.
2. Resolve membership or operator status on the server.
3. Call a Postgres function that checks the same condition again.

The second check matters because a bug in a server action must not be the only line of defence.

Clients do not use the service role. The anon key is the public key and is assumed to be visible. Security depends on RLS and on reserved writes for reservations.

### Customer

- Read published catalogue data.
- Read and cancel own reservations before cutoff.
- Insert reservations only through `create_reservation`, which applies caps, notice, party size, and capacity.

### Restaurant staff

- Read and write only restaurants where a `restaurant_members` row exists.
- Hosts cannot change menus, capacity, or membership.
- Staff read customer phone numbers only on reservations for their restaurant.
- Staff cannot query a citywide list of diners.

### Operator

- Read listings in any status.
- Change listing status through audited actions.
- Support search is audited.
- Operators do not share the service-role key as a daily login.

## Reservation integrity

- Create, confirm, cancel, and expire take a row lock on `reservation_settings` for that restaurant and run in one transaction.
- Status changes follow the transition table in `04-business-rules.md`. The database rejects other transitions.
- `party_size`, `starts_at`, and `ends_at` do not change after insert in v1. A change of plan is a cancel plus a new reservation, so occupancy stays explainable.
- Staff-created reservations require a staff role and still pass the capacity function.
- Online creation requires `source = online` and `created_by = auth.uid()`.

## Abuse limits

| Action | Limit intent |
| --- | --- |
| OTP send | Tight per phone and IP per hour |
| Reservation create | Per-user upcoming caps in the business rules, plus a short-window rate limit |
| Staff invite | Small daily cap per restaurant |
| Public search | Ordinary rate limit so the catalogue cannot be trivially mirrored in one scripted burst |
| Note length | 300 characters, plain text |

Limits are product rules, enforced on the server.

## Input and content

- Render restaurant text and diner notes as text, never as HTML.
- Validate enums, UUIDs, party size, and prices on the server with a schema.
- Image uploads: allowlist JPEG, PNG, WebP; size cap; storage path chosen by the server, not by the client filename.
- Public image URLs are for restaurant media. Private onboarding files, if added, use signed URLs with a short expiry.

## Privacy (DPDP-oriented)

India's Digital Personal Data Protection Act applies to this product once it is live. The engineering obligations for v1:

- Collect name and phone because a reservation cannot be honoured without them. Do not collect contacts, precise diner location, or a date of birth.
- Show a short notice at sign-up: who Cibus is, that the phone is shared with the chosen restaurant to hold the table, and that SMS will be sent about that reservation.
- Customer phone snapshots are readable by that restaurant's current staff and by operators. They are not on the public page and not in SMS to the restaurant beyond what the business rule already sends (the venue is told that a request exists; the customer phone lives on the board, which is authenticated).
- Account deletion removes profile identity immediately and blanks the customer name and phone on existing reservations. Time, party size, and status remain so the restaurant's book stays coherent.
- Logs omit phone numbers and OTP codes.
- Production data is not copied into a developer laptop database. Staging uses fictional people.
- Marketing messages are a separate consent. v1 sends only transactional SMS.

A counsel review of the notice and retention period is a launch task. The implementation follows this document until that review changes a number.

## Secrets and environments

- Service role, SMS keys, and database passwords live in host environment variables.
- `.env` files are not committed.
- Preview deployments use the staging Supabase project, not production.
- A leaked anon key is rotated if it was bundled with something it should not have been; the design assumes the anon key is public.
- A leaked service-role key is a production incident: rotate, review `operator_audit_log` and recent reservations, and restore from backup if writes were malicious.

## Browser client

- Authenticated console pages are not cached as public HTML.
- Cookies and Supabase session settings stay on the defaults Supabase recommends for SSR, with HTTPS.
- No customer phone is placed in a URL, query string, or analytics event.

## Chrome extension, when it exists

Not in v1. Requirements if the open decision later approves one:

- Manifest V3, minimum host permissions, no broad `<all_urls>` access.
- It authenticates as the user and calls the same server functions.
- It does not embed the service-role key.
- It does not read competitor websites into Cibus automatically.

## Operational security

- Backups on before the first real diner.
- Migrations reviewed as SQL in the repository.
- Dependency updates before launch and on a calm cadence after.
- The founder has a second operator account stored safely, so one lost phone does not lock Cibus out of the review queue.
- Security contact is the founder's published email until a dedicated address exists.

## Threats v1 explicitly accepts

- A published venue phone is public, as it is on the restaurant's own board.
- A restaurant host can copy a guest's phone number during service. That is required to run the table. Revocation stops further access; it cannot unsend a number already seen. This is why hosts are individual accounts and bulk export does not exist.
- SMS delivery can fail. The reservation still stands; the board is the source of truth.
- OTP SMS can be delayed by the telecom provider. There is no password fallback in v1 that would weaken this.

## Launch checks

Before the first real restaurant is published:

- RLS tests: a second restaurant's host cannot read the first restaurant's reservations.
- Anon client cannot read `draft` menus or `reservation_settings`.
- Direct insert into `reservations` as the anon or authenticated role is denied.
- Concurrent double-book test passes.
- Service-role key is absent from the client bundle.
- Account deletion blanks a test reservation's phone snapshot according to the retention rule.
- SMS templates contain no note field and no other customer's data.
