> **This repository is no longer maintained.** It has been archived and receives no updates or security fixes.
> Retired as part of Shopify's open source cleanup: https://cyber-code-red-oss-burndown.quick.shopify.io/

# Build for Market-Driven Shipping — App-owned rates

The hands-on exercise for the DotDev 2026 session **Build for Market-Driven Shipping**.

You'll play **Crateline**, a fictional 3PL, and build an app-owned shipping profile that prices a merchant's entire catalog — seeing how market-driven shipping lets app rates coexist with the merchant's and cover every item at once with `coversAllItems`.

For developers building fulfillment, delivery, or shipping-rate apps. No prior code needed — everything runs in the browser.

## Before the session

Have these ready ahead of time:

- A fresh development store with the **market-driven shipping** developer preview enabled.
- The [**Shopify GraphiQL app**](https://shopify-graphiql-app.shopifycloud.com/) installed on that store. Select access for all scopes to keep things simple. For reference, the exercise only needs: `read_shipping` and `write_shipping` (read and create/update the delivery profile), `write_fulfillments` (create the warehouses), `read_locations` (the setup query's `locations` field), and `read_products` (look up product and variant IDs).
- API version set to **2026-07** in GraphiQL.

## Get started

- **[The exercise →](./exercise.md)** — prerequisites and the step-by-step run-sheet.
- **[Reset & undo →](./reset.md)** — undo any step, or wipe your store back to a clean slate.
- **[Further reading →](./resources.md)** — docs, the Contextual Product Feed, and the Markets API.
