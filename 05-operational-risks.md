# Operational risks

Software will not save a Kochi launch that gets supply, trust, or service wrong. These are the risks that should change how v1 is operated. Each risk names the mitigation that belongs in the launch, not a future platform.

## Empty or untrustworthy supply

**Risk.** Diners open Cibus, see few restaurants, and do not return. A wide scrape of stale menus would be worse: one wrong price teaches the market to ignore the product.

**Mitigation.** Launch with a hand-built set of about 25 restaurants the founder has checked. Publish is operator-gated. Prefer a short accurate list in Fort Kochi, Panampilly Nagar, Kakkanad, Edappally, and Marine Drive over a thin citywide grid.

## Restaurants stop updating the menu

**Risk.** Sold-out dishes and last month's prices stay online. Discovery becomes a liability.

**Mitigation.** Sold-out is a single tap, not an edit form. The reservation board shows the date of the last menu change. Operators sample-check published menus each week during the first two months. A listing with a known false menu is suspended the same day.

## Walk-in culture

**Risk.** Many Kochi restaurants do not reserve, or they reserve only for large parties and weekends. A reservation product aimed at every outlet will look unused and staff will stop opening the board.

**Mitigation.** Onboard restaurants that already take phone or WhatsApp reservations. Record, in the operator notes, whether the partner currently keeps a book. Do not treat "listed" as success. Success is a Friday service that was run on the board.

## No-shows

**Risk.** Without a deposit, confirmed reservations will no-show, and restaurants will abandon the tool after one wasted weekend.

**Mitigation.** v1 records no-show as a first-class state so the rate is visible per restaurant. Customer caps (one upcoming booking per restaurant, three overall) reduce speculative holds. The 2-hour cancellation cutoff is the restaurant's lever. Deposits stay out of v1 until a specific restaurant's no-show rate justifies the payment and dispute burden. If a partner's no-show rate is unacceptable, they switch to request mode or pause reservations without leaving the directory.

## Double entry during service

**Risk.** Staff confirm a Cibus booking and also seat walk-ins into the same covers, or they keep taking WhatsApp bookings that never enter Cibus. The board then lies.

**Mitigation.** Staff-created reservations share the same capacity. Onboarding includes a single rule the partner agrees to: Cibus covers mean covers they will not promise on the phone. The host role exists so the person at the door is in the system. The first two weekends, Cibus checks in with each new partner after service.

## Request-mode latency

**Risk.** Diners request a table and the restaurant never opens the board. The request expires and the diner loses trust.

**Mitigation.** Request mode sends an SMS to the venue phone. Expiry is explicit and messaged. Partners who miss requests are moved, with their agreement, to instant mode with a lower cover cap, or taken off reservations while remaining listed.

## Impersonation and fake listings

**Risk.** Someone publishes a competitor's menu or a restaurant that does not exist, and collects customer phone numbers from reservations.

**Mitigation.** Operator review before publish. Venue phone is called during review. Customer phone numbers are shown only after a listing is published and only to members of that restaurant. New restaurants start in request mode until the first successful service, unless the operator already knows them. **Proposal:** first 30 days of a new listing are request mode by operator policy even if the setting can later be instant.

## OTP and SMS cost and abuse

**Risk.** Phone OTP and transactional SMS cost money and attract toll fraud. A script can also hold inventory with many numbers.

**Mitigation.** Rate-limit OTP per phone and per IP. Reservation caps per account. India-only numbers for v1 (`+91`). Do not send marketing SMS. Keep templates short. Review the SMS bill weekly during launch.

## Festival and monsoon operations

**Risk.** Onam, Christmas, New Year, and heavy monsoon days change hours. A restaurant that is dark will still take reservations if closures are not entered, and diners will travel across Kochi for nothing.

**Mitigation.** Closures are a first-class screen, not a support request. Before known festival weekends, operators prompt every published restaurant to confirm hours. "Open now" must follow closures so discovery does not feature a closed kitchen.

## Founder bottleneck

**Risk.** Every publish, menu dispute, and no-show complaint lands on one person who is also learning the stack.

**Mitigation.** v1 operations are a queue with reasons, not an inbox of ad-hoc database edits. Target a review decision within two business days. Cap onboarding at the number of restaurants the founder can visit or call. Delay diner marketing until the catalogue and the board have survived one real weekend.

## Shared owner passwords

**Risk.** The owner shares one login with the host. When the host leaves, they keep access to customer phone numbers.

**Mitigation.** Host accounts are the supported path. Review invites during onboarding. Removing a member is immediate. Customer phone numbers are not exported in a bulk download in v1.

## Competitor habit

**Risk.** Diners and restaurants already have a reflex for national marketplaces. Cibus will be compared on breadth and offers, where it will lose.

**Mitigation.** Sell a different job in every conversation: the menu is maintained here, and the table is actually in a book the restaurant uses. Do not buy breadth with unpaid scraping.

## AI expectations

**Risk.** "AI-powered" is read as a guarantee of recommendations or automatic menus. Early nonsense recommendations would damage a trust product.

**Mitigation.** Public language for v1 describes accurate listings and reservations. Model features start only when they have real menus and real outcomes to work from, and only behind a human confirm when they write restaurant-facing facts.

## Legal and consumer exposure

**Risk.** A diner treats a Cibus confirmation as a guaranteed table and the restaurant has closed. A menu price differs from the bill. Customer phone numbers leak.

**Mitigation.** Confirmation copy states the restaurant holds the party size at that time and that the bill is settled at the venue. Tax display is the restaurant's declaration. Phone numbers follow the access rules in `09-security.md`. Terms need a counsel pass before public launch; the product rules above are the brief for that pass, not a substitute for it.

## Chrome extension scope creep

**Risk.** A second client (Manifest V3) doubles review surface and permissions risk before the web reservation loop is real.

**Mitigation.** The extension stays unbuilt until a written job from `10-open-decisions.md` is accepted. It does not ship in the Kochi diner launch.

## Data loss on the only database

**Risk.** A bad migration or a leaked service key damages the only system of record during launch.

**Mitigation.** Supabase backups enabled before the first real restaurant. Migrations are forward-only and reviewed. Service-role keys stay on the server. A Friday rehearsal is run against a staging project, not against production.
