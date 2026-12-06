# Cibus planning documents

These documents are the product and technical blueprint for the first release. They are the source of truth until an open decision in `10-open-decisions.md` is resolved and the affected document is updated.

No application code belongs in this folder. Frontend and database implementation start only after the open decisions that change the schema are confirmed.

## How to read them

| Document | What it decides |
| --- | --- |
| [01-product-vision.md](01-product-vision.md) | Why Cibus exists, who it serves in Kochi, and what "done" means for v1 |
| [02-users-and-roles.md](02-users-and-roles.md) | Every actor, what they can do, and which roles exist in v1 |
| [03-mvp-scope.md](03-mvp-scope.md) | In-scope v1 features, explicit later features, and release slices |
| [04-business-rules.md](04-business-rules.md) | Rules the software must enforce |
| [05-operational-risks.md](05-operational-risks.md) | Ways the Kochi launch fails even if the software works |
| [06-technical-architecture.md](06-technical-architecture.md) | System shape, stack boundaries, and where logic lives |
| [07-data-model.md](07-data-model.md) | Entities, relationships, and the capacity invariant |
| [08-workflows.md](08-workflows.md) | Customer, restaurant, and Cibus operations flows |
| [09-security.md](09-security.md) | Access control, privacy, and abuse constraints |
| [10-open-decisions.md](10-open-decisions.md) | Ambiguous rules recorded as proposals, not as facts |

## Status of this blueprint

D1, D2, D3, D5, and D7 were confirmed on 4 December 2026. Remaining open items are sign-in method, staff-entered phone bookings, SMS provider, the first-30-days request-mode policy, ownership transfer, account-deletion residue, and UI language. See `10-open-decisions.md`.

Geography for v1 is Kochi, Kerala. Timezone for all restaurant operations is `Asia/Kolkata`. Currency is INR.
