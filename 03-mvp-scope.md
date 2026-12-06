# MVP scope

v1 is restaurant discovery, public profiles, menus, reservations, and the restaurant tools required to keep those four honest.

## In scope

### Discovery and profiles

- Public catalogue of published Kochi restaurants.
- Filters: area, cuisine, price band, pure veg, open now.
- Text search on restaurant name and cuisine.
- Restaurant profile: name, short description, area, pin, price band, cuisines, pure-veg flag, venue phone, hours, photos, active menu.
- "Open now" is computed from weekly hours and dated closures in `Asia/Kolkata`.

### Menus

- One or more menus per restaurant (for example Dinner, or a separate Bakery counter) with one marked active for the public page.
- Sections and items.
- Item fields: name, description, price in paise, vegetarian / egg / non-vegetarian mark, available or sold out.
- Sold-out items stay on the menu and display as unavailable.
- Prices are display information for the diner. v1 does not take payment.

### Reservations

- Authenticated customers request a party size at a date and time.
- Each restaurant chooses confirmation mode: instant confirm when capacity allows, or request mode where staff confirm or decline.
- Restaurant reservation board for the service day.
- Statuses: requested, confirmed, declined, cancelled by customer, cancelled by restaurant, seated, completed, no-show.
- Customer list of upcoming and past reservations, with cancel before the cutoff.
- Transactional SMS when a reservation is confirmed, declined, or cancelled. The provider is an open decision; the requirement is in v1 because email alone will not reach Kochi diners reliably.

### Restaurant management

- Onboarding form and draft listing.
- Profile, hours, closures, menu editor, reservation settings, cover capacity.
- Staff invites for owner, manager, and host.
- Service board a host can use on a phone browser during dinner.

### Cibus operations

- Queue of listings submitted for review.
- Publish, reject with a reason, suspend.
- Support lookup by restaurant name, customer phone, or reservation id.
- Audit log of operator actions.

### Account

- Phone one-time password for customers and restaurant users.
- One user record, with customer capability and optional restaurant memberships.
- Profile name.

## Release slices

Build in this order. Each slice is usable on its own by someone testing with seed data.

| Slice | Outcome |
| --- | --- |
| S1 Foundations | Auth, profiles, restaurant draft, operator role, empty states |
| S2 Catalogue | Published profile, hours, menu, public read path, Kochi filters |
| S3 Inventory | Capacity settings and reservation create/cancel with the overlap rule enforced |
| S4 Service | Restaurant board, confirm and decline, seated / completed / no-show, customer status view |
| S5 Operations | Review queue, suspend, SMS on status change, staff invites |
| S6 Launch hardening | Abuse limits, audit log, backup check, a scripted Friday-night rehearsal |

Public launch is S6, not S2. A directory without a true reservation invariant will train restaurants to ignore Cibus.

## Later, and why it waits

| Capability | Why it is not v1 |
| --- | --- |
| Food pre-order and takeaway | Needs payment, prep time, and a cancellation rule for food already started |
| Deposits and no-show fees | Needs a payment aggregator, refunds, and a dispute path |
| Card or UPI checkout | Same payment scope; menu prices stay informational until then |
| Delivery partners and live tracking | A logistics product with its own identity and assignment rules |
| Home chefs | Different licensing, address privacy, and discovery |
| Reviews and ratings | Moderation load, fake-review risk, and a trust problem Cibus cannot staff on day one |
| Table-level floor plans | Kochi partners can run v1 on covers per interval; named tables are a second inventory model |
| Waitlist and walk-in queue | Useful once the reservation board is already the system of record |
| Loyalty, offers, promoted placement | Commercial products after organic supply exists |
| AI search, chat, menu OCR, recommendations | Valuable once menus and outcomes exist to learn from |
| Chrome extension | No v1 user job requires a browser extension. See the decision note below |
| Malayalam UI | English interface first; dish names may be written in either language in free text |
| Multi-city | Operations and area data, after Kochi behaviour is understood |
| In-app diner–restaurant chat | Phone on the reservation is enough; chat is a moderation surface |
| WhatsApp ordering | Channel product after the reservation loop works |
| Restaurant analytics suite | A covers-by-slot view is in v1; cohort analytics wait |
| Brand groups and multi-outlet permissions | Separate restaurants until a real group joins |

## Chrome extension

Manifest V3 is part of the preferred stack and is not part of the v1 diner or restaurant product. Building an extension before the reservation loop works splits attention across two runtimes.

The plausible later jobs, in the order they would earn a build, are:

1. An operator tool that helps Cibus draft a listing from a restaurant's own site during onboarding, with the restaurant confirming every fact before review.
2. A restaurant tool that checks whether the public Cibus menu still matches the page the restaurant maintains elsewhere.

Scraping competitor marketplaces into Cibus is out of scope. Listings enter through the restaurant or through Cibus onboarding with the restaurant's confirmation.

## Explicit non-goals for the codebase while this blueprint stands

- No UI implementation in this planning pass.
- No payment keys, no order table, no courier table.
- No vector database and no model provider in the v1 architecture.
- No microservice split.

## Acceptance for the reservation loop

These are product acceptance checks, independent of a test framework:

- A published restaurant with an active menu and capacity can receive a reservation.
- Instant mode confirms only when every overlapping interval has enough remaining covers.
- Request mode stores `requested` and does not reduce published availability until confirmation. Staff see the hold as pending so they do not confirm more than capacity. The precise hold rule is in `04-business-rules.md`.
- Two customers confirming the last covers produce one success and one refusal.
- A customer cancel before cutoff returns the covers.
- A suspended restaurant disappears from discovery and refuses new reservations. Existing confirmed reservations remain visible to the customer and the restaurant, with a banner that the listing is suspended.
- A host can set seated, completed, and no-show. Those states do not return covers to the same service, because the table time has been used or held.
