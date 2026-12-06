# Workflows

Times below are Asia/Kolkata. Screens are described as jobs, not as a visual design.

## Customer: decide and hold a table

### Browse without an account

1. The diner opens Cibus and lands on Kochi. The default result set is published restaurants only.
2. They filter by area, cuisine, price band, pure veg, or open now, or they search by name.
3. They open a restaurant. The page shows photos, area, price band, cuisines, hours, venue phone, tax declaration, and the active menu.
4. Sold-out items are visible and marked unavailable.
5. If the restaurant is suspended, this page is not publicly reachable.

### Reserve

1. The diner chooses date, a 30-minute start time, and party size.
2. The system offers only start times that sit inside bookable hours, respect notice and advance window, miss closures, and currently fit capacity. Pending requests count as used covers.
3. If party size is above 12, the page shows the venue phone and does not continue.
4. If the diner is signed out, they complete phone OTP and a name, then return to the same slot.
5. They may add a seating note.
6. They submit.
7. The server re-checks the rules inside the database transaction.
8. Instant mode: the reservation is `confirmed`. The diner sees the confirmation. SMS follows.
9. Request mode: the reservation is `requested`. The diner is told the restaurant must confirm and that the request expires if unanswered. The venue phone receives SMS.
10. If capacity was taken between the page render and the submit, the diner sees a refusal and an updated set of times. They are not put into a queue.

### Manage a reservation

1. "My reservations" lists upcoming and past rows for this account.
2. Before the cutoff, the diner can cancel a `requested` or `confirmed` reservation. Covers return. The venue is SMSed if the reservation had been confirmed.
3. After the cutoff, the screen tells them to call the venue. The venue phone is on the reservation.
4. When the restaurant marks seated, completed, no-show, or decline, the diner sees the new status. Decline, restaurant cancel, and expiry also SMS them.

## Restaurant: join Cibus

1. The owner signs in with phone OTP.
2. They create a draft: display name, legal name, area, address, pin, venue phone, cuisines, price band, pure-veg, alcohol flag, FSSAI number, tax-inclusive flag.
3. They add weekly hours and mark which intervals accept Cibus reservations.
4. They add at least one menu, with sections and items. Every item has a diet mark and a price.
5. They set capacity: max covers, seating duration, confirmation mode, advance window, notice, cancellation cutoff.
6. They submit for review. The listing becomes `pending_review` and is still invisible to diners.
7. An operator reviews. Publish makes the public page and the reservation function available. Reject returns a reason to the owner and manager.

A manager can perform steps 2–6. A host cannot.

## Restaurant: run a service

This is the Friday-night path. It has to work on a phone browser for the host.

1. The host signs in with their own phone, not the owner's.
2. They open today's board, grouped by start time.
3. Each card shows time, party size, name, phone, note, source (`online` or `staff`), and status.
4. For `requested` rows they confirm or decline. Confirm runs the same capacity function. If a conflicting confirm won, the host sees that the party no longer fits.
5. Phone bookings are entered by staff with name, phone, party size, and time, and they consume the same covers.
6. As guests arrive, the host marks `seated`, then `completed` at the end, or marks `no_show` after the start time if the party never arrived.
7. The host can cancel a confirmed party on behalf of the restaurant when the kitchen closes or the guest calls. That releases covers and SMSes the customer.
8. Sold-out dishes are toggled from the menu list without unpublishing the restaurant.

Owner and manager see the same board, plus settings.

## Restaurant: change the facts

1. Hours, closures, prices, and capacity edits save immediately for a published restaurant.
2. A closure that overlaps existing confirmed reservations does not silently cancel them. The console lists those reservations and asks the manager to cancel them, which sends SMS. Discovery stops offering new slots inside the closure as soon as it is saved.
3. Lowering `max_covers` below covers already confirmed for a future slot is allowed as a setting, and the console warns. Existing reservations stay. New ones must fit the new ceiling. The product does not auto-cancel diners because a manager moved a number.
4. Switching `instant` to `request` affects only new reservations.

## Cibus operator: review and support

### Review

1. The operator opens the queue of `pending_review` restaurants.
2. They check identity, pin, hours, menu completeness, and FSSAI presence, and they call the venue phone.
3. They publish or reject with a written reason.
4. The action is audited.

### Suspend

1. A bad menu, a closure the restaurant will not honour, or an impersonation report leads to `suspended`.
2. Discovery hides the listing at once.
3. New reservations fail.
4. Existing confirmed reservations remain visible to both sides with a clear suspended state.
5. Reinstate returns the listing to `published` after the facts are fixed, and is audited.

### Support lookup

1. The operator searches by reservation id, customer phone, or restaurant name.
2. The search is written to the audit log.
3. The operator tells the diner or restaurant what the status and events show. v1 does not include a customer-impersonation "login as user" button.

## System: expire unanswered requests

1. On a schedule of a few minutes, the job selects `requested` reservations whose expiry time has passed.
2. Each row moves to `expired` and releases covers.
3. The customer receives SMS.
4. The event log records actor `system`.

## Staff invite

1. The owner enters a manager or host phone and a role.
2. That phone receives an invite (SMS or a code the owner hands over; SMS is preferred so the phone is the same one that signs in).
3. The invitee signs in with that phone and accepts.
4. Membership appears. Access is limited to that restaurant and role.
5. The owner can revoke a pending invite or remove a member. Removal is effective on the next request.

## Workflows that do not exist in v1

- Paying Cibus or paying the restaurant inside the product.
- Building a cart or a pre-order.
- Assigning a delivery partner.
- Applying as a home chef.
- Leaving a public review.
- Chatting in app.
- Installing a browser extension to use the product.
