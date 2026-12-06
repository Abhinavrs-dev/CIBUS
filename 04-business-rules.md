# Business rules

These are the rules v1 enforces. Items marked **Proposal** are the working default and are repeated in `10-open-decisions.md` until confirmed.

Rules are written so they can be implemented as constraints, not as brochure copy.

## Geography and time

1. A v1 restaurant pin must fall inside the Kochi operating boundary Cibus configures. The practical check is the seeded area plus a pin in the Kochi metropolitan extent used for launch. Restaurants outside that boundary stay in draft.
2. All hours, closures, reservation times, and cutoffs are interpreted in `Asia/Kolkata`.
3. The customer may be physically elsewhere. The restaurant may not.

## Listing lifecycle

4. Listing states are `draft`, `pending_review`, `published`, `rejected`, `suspended`, `archived`.
5. Only a Cibus operator can move a listing to `published`. The restaurant submits `draft` → `pending_review`. Confirmed.
6. Publish requires: legal name and display name, area, pin, venue phone, at least one cuisine, price band, weekly hours covering the services they take reservations for, at least one active menu with at least one available item, reservation settings, and a capacity template.
7. FSSAI registration or licence number is collected before review. v1 checks that it is present and shaped like a registration number. Cibus does not claim government verification. Operators may reject a listing they do not believe.
8. `suspended` hides the restaurant from discovery and blocks new reservations. History remains.
9. `rejected` returns the listing to an editable state with the operator's reason visible to owner and manager.
10. Archived listings are hidden and cannot take reservations. They are retained.

## Identity

11. **Proposal.** Sign-in is phone OTP. The verified phone is the account key for customers and restaurant users.
12. A reservation stores the customer name and the verified phone at creation time, so a later profile edit does not rewrite history.
13. Venue phone is public. Customer phone is visible only to staff of that restaurant on that reservation, and to Cibus operators during support.
14. Email, if collected, is not the login and is not required to reserve.

## Menu and dietary marking

15. Every item has exactly one diet mark: `veg`, `egg`, or `non_veg`. Publishing a menu with an unmarked item is refused. This matches how diners in Kerala actually choose.
16. A pure-veg restaurant may only save `veg` items.
17. Prices are integers in paise. The UI shows rupees.
18. **Proposal.** The restaurant declares prices as tax-inclusive or tax-exclusive. The public menu prints that declaration. Default for new restaurants is tax-inclusive, which matches most printed dine-in menus.
19. A sold-out item remains visible and cannot be added to any future cart. There is no cart in v1. Sold out only affects display.
20. Editing a price does not rewrite prices on past reservations. Reservations do not snapshot the whole menu in v1 because the diner is not buying items. The reservation stores party size, time, and note only.

## Hours

21. Weekly hours are intervals per weekday. A restaurant may have multiple intervals in a day (lunch and dinner).
22. A dated closure overrides weekly hours for that date and blocks reservations that overlap the closure.
23. "Open now" is true when the current Kochi time falls inside an interval and no closure covers that instant.
24. Reservations are only offered inside bookable intervals. A restaurant may be open for walk-ins and closed for Cibus reservations; bookable intervals are their own setting and default to a copy of opening hours.

## Reservation inventory

25. Inventory is covers per time. The restaurant sets a maximum number of covers whose seating overlaps a moment in service, and a default seating duration (default 90 minutes). Named tables are a later inventory mode. Confirmed.
26. Slot start times are every 30 minutes inside bookable intervals.
27. A reservation for `party_size` starting at `T` with duration `D` occupies the restaurant from `T` inclusive to `T + D` exclusive.
28. The restaurant is over capacity if any moment during service has overlapping occupied covers above the configured maximum. Implementation uses 30-minute checkpoints across the occupied window. That is the invariant.
29. Party size online is 1 through 12. Larger parties see the venue phone and do not create a reservation. Large parties break a flat cover cap in ways staff should handle personally.
30. Advance window is chosen by the restaurant from 1 to 30 days. Default is 7 days.
31. Minimum notice is chosen by the restaurant. Default is 60 minutes before the slot start. Staff can still create a reservation inside notice by phone and enter it themselves; v1 does not include a staff-created reservation screen in the first slice unless operations need it. **Proposal:** staff-created reservations are in v1 service tools, because Friday night includes phone bookings that must occupy the same capacity.
32. Confirmation mode is per restaurant: `instant` or `request`.
33. In `instant` mode, a valid request becomes `confirmed` in the same transaction that checks capacity.
34. In `request` mode, the row is stored as `requested` and counts against capacity until it is declined, cancelled, or expires. Pending requests hold covers. Confirmed.
35. **Proposal.** A request that is still `requested` 2 hours before slot start expires and releases covers. The customer is notified by SMS. The restaurant can set this expiry between 1 and 6 hours.
36. Customer cancellation is allowed until the restaurant cutoff before slot start. Default cutoff is 2 hours. Cancellation releases covers.
37. After the cutoff, the customer can no longer cancel in the product. The restaurant may still cancel, which releases covers, or mark no-show, which does not.
38. `seated`, `completed`, and `no_show` do not release covers back onto that service.
39. `declined` and both cancellation states release covers.
40. One customer may hold at most 3 upcoming reservations in `requested` or `confirmed` across Cibus, and at most 1 upcoming reservation per restaurant. This limits speculative booking.
41. A customer cannot reserve a restaurant that is not `published`.
42. Notes are optional, maximum 300 characters, and are visible to restaurant staff. Notes are not a place to store card numbers; the UI says notes are for seating requests such as a birthday or a child seat.

## Status transitions

Allowed moves:

| From | To | Who |
| --- | --- | --- |
| requested | confirmed | Owner, manager, host, if capacity still holds |
| requested | declined | Owner, manager, host |
| requested | cancelled_by_customer | Customer, before cutoff |
| requested | expired | System |
| confirmed | cancelled_by_customer | Customer, before cutoff |
| confirmed | cancelled_by_restaurant | Owner, manager, host |
| confirmed | seated | Owner, manager, host, on the service day |
| seated | completed | Owner, manager, host |
| seated | no_show | Not allowed. Seated guests are not no-shows |
| confirmed | no_show | Owner, manager, host, only after slot start |
| confirmed | completed | Owner, manager, host, if they skip an explicit seated tap |

Terminal states are `declined`, `cancelled_by_customer`, `cancelled_by_restaurant`, `expired`, `completed`, `no_show`.

## Staff

43. Every restaurant has exactly one owner membership.
44. The owner invites managers and hosts by phone number. The invite lasts 7 days.
45. Accepting an invite requires the invited phone to sign in. An invite cannot be accepted by a different phone.
46. Removing a member revokes access immediately. Existing reservations stay.
47. The owner cannot leave the restaurant ownerless. Transfer creates the new owner and demotes or removes the old one in one step. **Proposal:** ownership transfer is an operator-assisted action in v1, to avoid accidental lockout while the team is learning the product. In-product transfer can follow.

## Notifications

48. SMS is sent to the customer on: confirmed, declined, cancelled by restaurant, expired.
49. SMS is sent to the restaurant venue phone on: new request (request mode only), customer cancellation of a confirmed reservation.
50. Instant-mode confirmation still messages the customer. It does not need to page the venue for every booking if the board is on screen. **Proposal:** instant bookings appear on the board and do not SMS the venue, to avoid alert fatigue. Request-mode bookings do SMS the venue.
51. Message content includes restaurant display name, date, time, party size, and a short status. It does not include the customer's note.

## Money

52. v1 moves no money. There is no deposit, no prepayment, and no platform fee collected inside the product. Confirmed.
53. Menu prices are not an offer Cibus settles. The diner pays the restaurant at the venue, under the restaurant's own bill.
54. Cibus does not calculate GST. The tax-inclusive flag is a display label supplied by the restaurant.

## Conduct and safety

55. Alcohol service is an optional public flag. v1 does not sell alcohol and does not age-gate browsing.
56. Restaurants may not publish a phone number or menu that belongs to another business. Operators reject impersonation.
57. Customer notes and restaurant descriptions are stored as text. They are not rendered as HTML.
58. A diner report path is not a v1 feature. Operators suspend from support contact (email or phone published by Cibus). A report button can be added in S6 if launch support needs it.

## Data retention

59. **Proposal.** Account deletion signs the person out permanently and blanks their name and phone on past reservations immediately. The restaurant keeps the non-identifying service facts (time, party size, status) so the night's book still adds up. A deleted diner cannot be contacted from Cibus about an old no-show.
60. Operator audit logs are kept for 1 year.

## What the product refuses to decide silently

Payment, deposits, self-serve publish, named tables, and the Chrome extension job are proposals or explicit later work. Do not implement a conflicting rule because it is common in other food apps.
