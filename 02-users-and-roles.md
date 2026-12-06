# Users and roles

## Actors

| Actor | In v1 | Relationship to Cibus |
| --- | --- | --- |
| Guest diner | Yes | Browses published restaurants and menus without an account |
| Customer | Yes | Authenticated diner who creates and manages reservations |
| Restaurant owner | Yes | Accountable for the listing, staff, and commercial settings |
| Restaurant manager | Yes | Runs menu, hours, and reservations for one restaurant |
| Restaurant host | Yes | Runs the reservation board during service |
| Cibus operator | Yes | Reviews listings, suspends restaurants, and handles support |
| Home chef | No | Future supply type with different licensing and trust rules |
| Delivery partner | No | Future logistics role, after pre-order exists |
| Promoted-listing advertiser | No | Future commercial role |

A person is one authenticated user. The same human can be a customer and a restaurant owner. Privileges come from membership rows, not from a single global role on the user.

Home chef and delivery partner stay in the vision so the model does not pretend they are restaurants. They do not get tables, screens, or signup in v1.

## Guest diner

A guest can:

- Search and filter published restaurants in Kochi.
- Open a restaurant profile, hours, and active menu.
- See public commercial facts: area, cuisines, price band, pure-veg flag, phone for the venue, map pin.

A guest cannot create a reservation. Holding a table requires an accountable phone number.

## Customer

A customer is a user with a verified phone number. Email is optional profile data.

A customer can:

- Do everything a guest can do.
- Create a reservation at a published restaurant inside that restaurant's rules.
- See and cancel their own reservations until the cancellation cutoff.
- Maintain their name and phone.

A customer cannot edit a menu, see another customer's phone number, or see a restaurant's remaining covers. Remaining capacity is enforced by the system and shown to the diner only as available or unavailable.

## Restaurant staff

Staff access is a membership on one restaurant. A user may hold memberships at more than one restaurant and switches the active restaurant explicitly. There is no implicit "current restaurant" stored only in the browser without a server check.

| Capability | Owner | Manager | Host |
| --- | --- | --- | --- |
| Edit profile, photos, cuisines, price band, pin | Yes | Yes | No |
| Edit hours and closures | Yes | Yes | No |
| Edit menus and item availability | Yes | Yes | No |
| Edit reservation settings and capacity | Yes | Yes | No |
| View and act on reservations | Yes | Yes | Yes |
| Invite, change, or remove staff | Yes | No | No |
| Transfer ownership | Yes | No | No |
| See the customer's phone on an active reservation | Yes | Yes | Yes |
| Submit the listing for review | Yes | Yes | No |
| Delete the restaurant | No | No | No |

Nobody at the restaurant can publish or suspend the public listing. That is a Cibus operator action in v1. Owners can archive their own wish to leave by contacting Cibus; self-serve deletion waits until billing and legal retention are defined.

The host role exists so the front desk does not need the owner's login during service. Shared passwords are an operational failure, not a feature.

## Cibus operator

Operators are staff of Cibus, stored as platform memberships, not as a flag inside restaurant data.

An operator can:

- See the review queue and the full listing, including draft menus.
- Publish, reject, or suspend a restaurant, with a reason.
- Look up a user or reservation for a support request.
- Revoke a staff invite that is being abused.

An operator does not get a back door that silently edits a restaurant's prices. Corrections go through the restaurant or through an audited operator edit that records who changed what. v1 can ship the audit row first and a dedicated "edit on behalf" screen only if onboarding requires it.

## Future actors, recorded so v1 does not absorb them

**Home chef.** Cooks from a home or cloud kitchen. Discovery, food safety, pickup, and how a "table" works are different. A later `listing_type` may distinguish `restaurant` and `home_kitchen`. v1 creates only `restaurant` listings.

**Delivery partner.** A person who fulfils a paid food order. They need identity checks, assignment, and live status. None of that is part of a reservation.

**Restaurant group admin.** A person who manages several outlets under one brand. v1 models outlets as separate restaurants. A group entity can be added when the second outlet of a brand actually joins.
