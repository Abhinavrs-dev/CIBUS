# Product vision

## What Cibus is

Cibus is a restaurant layer for Kochi. A diner uses it to decide where to eat, read a menu the restaurant still stands behind, and hold a table. A restaurant uses it to publish that menu and run the reservation book for the service.

The long-term platform also includes home chefs, delivery partners, pre-ordering, and restaurant operations beyond the front door. Those businesses have different trust, money, and logistics rules. They are part of the company vision and outside the first release.

The product is AI-assisted in the company sense: software should remove repeated judgement (is this listing complete, is this slot still free, which dishes are sold out). v1 does not ship a chatbot, a recommender, or menu generation. Putting a model in front of an empty directory would hide the real problem, which is supply quality.

## The job to be done

**Diner.** "I am in Kochi, I want to eat at a specific kind of place tonight, and I want to know the menu, the price band, whether they are open, and whether they will actually keep a table."

**Restaurant.** "People call and WhatsApp me for tables, the menu on other apps is stale, and I need one place my staff can run on a Friday night."

**Cibus operator.** "I will not publish a restaurant I cannot stand behind, and I need to suspend a listing the same day if it misleads diners."

Delivery marketplaces already cover "bring food to me." Cibus covers the visit: discovery, the pre-visit menu, and the table. Pre-order becomes relevant after restaurants trust Cibus with their service, because pre-order adds payment, prep commitment, and waste.

## Why Kochi first

v1 is a single-city product. Kochi is dense enough to fill a directory and small enough that a founder can visit restaurants, check menus, and learn no-show behaviour in person.

Areas are a first-class filter because "Kochi" is not one dining trip. A diner in Kakkanad and a diner in Fort Kochi are not interchangeable. The seeded areas are:

Fort Kochi, Mattancherry, Marine Drive, Ernakulam, MG Road, Panampilly Nagar, Kadavanthra, Kaloor, Palarivattom, Vyttila, Edappally, Kakkanad, Infopark, Thevara, Thripunithura, Aluva.

Expansion to another city is a new area catalogue and an operations decision. It is not a schema change.

## Positioning

Cibus is the system of record for a restaurant's public menu and its Cibus reservation book. It is not a delivery app, a review site, or a payment processor in v1.

Diners should trust three things on a published page:

1. The restaurant was reviewed by Cibus before it went live.
2. Hours, veg marking, and prices are maintained by the restaurant.
3. A confirmed reservation is a held party size inside a capacity rule the restaurant set.

## v1 success

v1 is successful when all of the following are true in production, with real Kochi restaurants:

- At least 25 published restaurants across at least 5 of the seeded areas.
- A diner can find a restaurant, read an active menu, and create a reservation without phoning the restaurant.
- A restaurant can run one dinner service from the reservation board: confirm or decline requests, see covers per slot, and close out the night as seated, completed, or no-show.
- Concurrent reservation attempts cannot exceed the covers the restaurant configured for that interval.
- Cibus can unpublish a listing without deleting its history.

A polished marketing site with an empty directory is not a launch.

## Principles

1. **Supply quality before demand features.** A smaller list of accurate restaurants beats a large list of stale ones.
2. **The restaurant owns the facts.** Menu, hours, capacity, and confirmation mode are restaurant data. Cibus owns publishing rights in v1.
3. **Reservations are inventory.** A slot is capacity, not a form submission. The database has to treat it that way.
4. **One city, one timezone, one currency.** Generalisation waits for a second city.
5. **Roles stay narrow.** Customers, restaurant staff, and Cibus operators do not share screens or privileges.
6. **Learn in the open.** The person building this is learning full-stack development. The architecture stays one Next.js app and one Postgres database so the system can be understood end to end.
