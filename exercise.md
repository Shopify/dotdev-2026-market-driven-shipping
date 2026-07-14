# Build for Market-Driven Shipping — App-owned rates, hands-on

In this exercise you'll act as **Crateline**, a fictional fulfillment app (a 3PL). Crateline fulfills orders from its own warehouses and wants to price shipping across the merchant's whole catalog without taking over the merchant's own shipping setup.

You'll discover two things market-driven shipping changes for apps:

1. An app's rates now **coexist** with the merchant's — claiming a product no longer removes it from the merchant's configuration, and merchants can't overwrite app rates (only enable or disable them).  
2. An app profile can cover the **entire catalog** in one shot with `coversAllItems`, instead of enumerating products forever.

By the end you'll have an app-owned shipping profile whose rates appear in the merchant's Markets view, sitting right alongside the merchant's own shipping, covering every product with nothing displaced.

## Before you start

You'll set the merchant side up in **Admin**, and run the app side from the **Shopify GraphiQL app**. You need:

- A fresh development store with the **market-driven shipping** developer preview enabled.  
- The [**Shopify GraphiQL app**](https://shopify-graphiql-app.shopifycloud.com/) installed on that store. Select access for all scopes to keep things simple. For reference, the exercise only needs: `read_shipping` and `write_shipping` (read and create/update the delivery profile), `write_fulfillments` (create the warehouses), `read_locations` (the setup query's `locations` field), and `read_products` (look up product and variant IDs).  
- API version set to **2026-07** in GraphiQL.

Follow along live — we'll build the store together, then run each query and read the result before moving on.

Stuck, or need to start over? See [reset.md](./reset.md) to undo any step or wipe the store back to a clean slate.

---

## Step 0 — Set up the merchant's store

This is the merchant's starting point. We'll create it together.

1. **Create two products** — a `Snowboard` and a pair of `Goggles`. Any product with at least one variant works.  
2. **Add a merchant shipping rate.** Go to the store's Markets, pick a market (e.g. United States), and add a shipping option — `Standard`, flat `$5`, applied to **all products**.

---

## Step 1 — Create Crateline's two warehouses

Crateline fulfills from two locations. Registering a fulfillment service automatically creates a location for it. Run this twice, once per warehouse.

```
mutation createWarehouse($name: String!) {
  fulfillmentServiceCreate(
    name: $name
    requiresShippingMethod: true
    trackingSupport: false
    inventoryManagement: false
  ) {
    fulfillmentService { id serviceName location { id name } }
    userErrors { field message }
  }
}
```

Run with:

```json
{ "name": "Crateline East" }
```

then again with:

```json
{ "name": "Crateline West" }
```

Keep the two `location.id` values — you'll need them below.

---

## Step 2 — Grab the IDs you need

```
query setup {
  locations(first: 50, includeLegacy: true) {
    nodes { id name fulfillmentService { serviceName } }
  }
  products(first: 10) {
    nodes { id title variants(first: 1) { nodes { id } } }
  }
  deliveryProfiles(first: 25) {
    nodes { id name default coversAllItems }
  }
}
```

Grab the variant ID for the **Snowboard**, and confirm you have your two Crateline location IDs.

Note: on a market-driven store the merchant's shipping lives in Markets, not in `deliveryProfiles` — so don't expect to see the `Standard` rate here. `deliveryProfiles` is now the app-owned surface.

---

## Step 3 — Claim one product, watch it coexist

Create a Crateline app profile that prices the **Snowboard only**, from your two warehouses.

```
mutation createAppProfile($profile: DeliveryProfileInput!) {
  deliveryProfileCreate(profile: $profile) {
    profile { id name coversAllItems }
    userErrors { field message }
  }
}
```

Variables — swap in the Snowboard's variant ID and your two location IDs, and match your shop currency:

```json
{
  "profile": {
    "name": "Crateline Managed Rates",
    "variantsToAssociate": ["gid://shopify/ProductVariant/SNOWBOARD"],
    "locationGroupsToCreate": [
      {
        "locationsToAdd": [
          "gid://shopify/Location/LOC1",
          "gid://shopify/Location/LOC2"
        ],
        "zonesToCreate": [
          {
            "name": "United States",
            "countries": [{ "code": "US", "includeAllProvinces": true }],
            "methodDefinitionsToCreate": [
              {
                "name": "Crateline Standard",
                "rateDefinition": { "price": { "amount": 7.99, "currencyCode": "USD" } }
              }
            ]
          }
        ]
      }
    ]
  }
}
```

Keep the returned `profile.id`.

Now go to **Admin → Markets → your US market** and look at the shipping options:

- The **Snowboard** now shows **two** options — `Standard $5` (merchant-owned) and `Crateline Standard $7.99` (app-owned).  
- The **Goggles** still show only `Standard $5`.

This is the change. In today's model, the moment your app claimed the Snowboard it would have been pulled out of the merchant's configuration — you'd be fighting the merchant for ownership. Under market-driven shipping the same product carries rates from both of you. Nothing was taken from the merchant.

Notice what the merchant *can* do with `Crateline Standard`: they can turn it off, and that's it. They can't edit the price, the name, or the conditions the way they can with their own `Standard` rate. Ownership is explicit now — the app owns its rates, the merchant owns theirs. The merchant stays in control (they can always disable an app rate they don't want), but neither side can silently overwrite the other's configuration. That's a big deal: today, an app writing into the merchant's profiles and a merchant editing in Admin can clobber each other's changes. That whole class of conflict goes away.

---

## Step 4 — Cover the whole catalog with coversAllItems

Claiming products one by one doesn't scale. The Goggles aren't covered, and every new product the merchant adds would need to be enumerated too. Instead, flip the profile to cover everything.

```
mutation coverAll($id: ID!, $profile: DeliveryProfileInput!) {
  deliveryProfileUpdate(id: $id, profile: $profile) {
    profile { id name coversAllItems }
    userErrors { field message }
  }
}
```

Variables — use the `profile.id` from step 3:

```json
{
  "id": "gid://shopify/DeliveryProfile/PROFILE_ID",
  "profile": { "coversAllItems": true }
}
```

`coversAllItems: true` applies to every shippable item, overriding the specific variant you attached earlier. No product list to maintain.

Back in **Admin → Markets → US**:

- The **Goggles** now show `Crateline Standard $7.99` too — you never had to name them.  
- Both products still show `Standard $5`. The merchant's setup is completely intact.

---

## Step 5 — What you built

Your Crateline rates now span the merchant's entire catalog and sit alongside every one of the merchant's own shipping options. Nothing was displaced, and any product the merchant adds later is automatically covered.

Before market-driven shipping, doing this meant either enumerating every variant forever (and ripping them out of the merchant's config) or writing directly into the merchant's own profiles (invasive, extra scopes, and it breaks under the new model). Now it's one app-owned profile with `coversAllItems: true` — clean, complete, and forward-compatible.
