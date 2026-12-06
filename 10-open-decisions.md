# Open decisions

Confirmed on 4 December 2026:

| Decision | Outcome |
| --- | --- |
| D1. Money in v1 | No deposits, platform fees, or prepayment. The diner pays the restaurant at the table. |
| D2. Inventory | A reservation consumes party size against a cover cap for the seating window. v1 has no named tables. |
| D3. Who publishes | A Cibus operator publishes every listing. Restaurants submit for review. |
| D5. Pending requests | A `requested` reservation holds covers until confirm, decline, customer cancel, or expiry. |
| D7. Chrome extension | Out of v1. Manifest V3 stays a later client on the same server functions. |

The rows below are still open. They do not change the occupancy model. Schema work can start from the confirmed decisions; launch copy and SMS should wait on D4, D8, and D11.

## D4. How does a diner sign in?

**Blocks schema:** mild (auth configuration, not the reservation tables).

**Proposal:** Indian mobile OTP as the only login. Email is optional profile data.

**If you choose email magic link instead:** more familiar for a developer demo, and weaker for reaching a Kochi diner when a reservation changes.

## D6. Are phone-in parties entered on the same board?

**Blocks schema:** mild (`source` and `created_by` already exist in the proposal).

**Proposal:** Yes. Staff enter phone bookings into the same capacity. A board that ignores the phone is a board staff will not trust on Friday.

## D8. Which SMS provider, and is venue SMS required on day one?

**Blocks schema:** no. It blocks the public launch more than the first migration.

**Proposal:** Transactional SMS is a launch requirement. Provider choice waits on DLT registration and pricing. Instant-mode bookings SMS the diner and do not SMS the venue. Request-mode bookings SMS both.

## D9. New restaurants start in request mode

**Blocks schema:** no. This is operator policy.

**Proposal:** For the first 30 days, or until the first completed weekend service, the operator sets `request` even if the product allows `instant`.

## D10. Ownership transfer

**Blocks schema:** no.

**Proposal:** v1 ownership changes are done by an operator, not a self-serve button, to avoid locking a restaurant out of its listing.

## D11. What a deleted account leaves behind

**Blocks schema:** mild.

**Proposal:** Deletion immediately blanks the diner's name and phone on past reservations. Time, party size, and status stay so old services still explain capacity and no-show counts. The restaurant cannot contact that person from Cibus afterward. Counsel should confirm this before public launch.

## D12. English-only interface

**Blocks schema:** no.

**Proposal:** English UI for v1. Restaurants may type dish names in Malayalam or English. A Malayalam interface is a later release, not a content blocker.

## Decisions already taken in this blueprint

These are taken as product direction unless you overturn them. They are not questions.

- First release is Kochi restaurant discovery, profiles, menus, reservations, and restaurant management.
- Home chefs, delivery partners, pre-order, reviews, loyalty, ads, and AI recommenders are later products.
- One Next.js app, Supabase Auth, Postgres, Tailwind, TypeScript.
- Reservation writes are database functions with a lock, not client inserts.
- Veg, egg, and non-veg are mandatory on every item.
- Party size online is 1–12.
- Timezone is `Asia/Kolkata`. Currency is INR, stored as paise.
- A person can be a diner and a restaurant member. Privileges come from membership.
- Cibus operator is a real role in v1.
