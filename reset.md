# Reset & undo reference

Use this to rewind the exercise — either to redo a single step, or to wipe the store back to a clean slate. It's a troubleshooting companion to the [exercise](./exercise.md), not part of the follow-along.

Run everything in the **Shopify GraphiQL app** at API version **2026-07**, except the Admin steps, which are noted.

Two things to know before you start:

- Order matters. Remove the Crateline **delivery profile before** deleting its warehouses — the profile references those locations, so tearing down the locations first can error.
- `deliveryProfileRemove` runs as a **background job**. It returns a `job.id`; the change isn't final until that job reports `done: true`.

---

## Find your current IDs

Run this first — it gives you every ID the undo mutations below need.

```graphql
query currentState {
  locations(first: 50, includeLegacy: true) {
    nodes { id name fulfillmentService { id serviceName } }
  }
  products(first: 10) {
    nodes { id title variants(first: 1) { nodes { id } } }
  }
  deliveryProfiles(first: 25) {
    nodes { id name default coversAllItems }
  }
}
```

Grab the Crateline `deliveryProfile.id`, both `fulfillmentService.id` values, and (if needed) the Snowboard variant ID.

---

## Undo a single step

### Undo Step 4 — revert `coversAllItems` back to the claimed-product state

Flip the profile back to covering only the Snowboard, as it was after Step 3.

```graphql
mutation revertCoversAllItems($id: ID!, $profile: DeliveryProfileInput!) {
  deliveryProfileUpdate(id: $id, profile: $profile) {
    profile { id coversAllItems }
    userErrors { field message }
  }
}
```

```json
{
  "id": "gid://shopify/DeliveryProfile/PROFILE_ID",
  "profile": {
    "coversAllItems": false,
    "variantsToAssociate": ["gid://shopify/ProductVariant/SNOWBOARD"]
  }
}
```

### Undo Step 3 — remove the Crateline profile entirely

```graphql
mutation removeProfile($id: ID!) {
  deliveryProfileRemove(id: $id) {
    job { id done }
    userErrors { field message }
  }
}
```

```json
{ "id": "gid://shopify/DeliveryProfile/PROFILE_ID" }
```

Poll the job until it's done:

```graphql
query jobStatus($id: ID!) {
  job(id: $id) { id done }
}
```

### Undo Step 1 — delete a warehouse (fulfillment service)

Run once per warehouse. Use the `fulfillmentService.id` (not the location ID) — the plain `gid://shopify/FulfillmentService/<number>` form. If you copied the ID straight from `fulfillmentServiceCreate` it may have a `?id=true` suffix; drop it. `inventoryAction: DELETE` removes the service's inventory and location cleanly — no destination needed.

```graphql
mutation deleteWarehouse($id: ID!) {
  fulfillmentServiceDelete(id: $id, inventoryAction: DELETE) {
    deletedId
    userErrors { field message }
  }
}
```

```json
{ "id": "gid://shopify/FulfillmentService/SERVICE_ID" }
```

### Undo Step 0 — merchant rate and products (Admin)

- **Remove the merchant rate:** Markets → your market → shipping options → delete `Standard`.
- **Delete the products:** Products → select the Snowboard and Goggles → delete.

---

## Full reset to a clean slate

Run in this order:

1. **Remove the Crateline delivery profile** — `deliveryProfileRemove` (above). Wait for the job to report `done: true` before continuing.
2. **Delete both warehouses** — `fulfillmentServiceDelete` with `inventoryAction: DELETE`, once per service.
3. **Admin cleanup** — remove the `Standard` merchant rate, then delete the Snowboard and Goggles products.

Re-run the `currentState` query to confirm: no Crateline profile, no Crateline locations, and your product/rate list is empty. You're back to a fresh store, ready to run the exercise again.
