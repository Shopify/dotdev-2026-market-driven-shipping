# Further reading

Reference material beyond the [exercise](./exercise.md).

### Main documentation links

* [Feature preview](https://shopify.dev/docs/apps/build/orders-fulfillment/market-driven-shipping/feature-preview)  
* [Upgrade guide](https://shopify.dev/docs/apps/build/orders-fulfillment/market-driven-shipping/upgrade-your-app)  
* [Developer community post](https://community.shopify.dev/t/market-driven-shipping-is-now-in-feature-preview-action-may-be-required-for-your-app/35720)

### Contextual Product Feed deliveryOptionEstimates

* [Contextual Product Feed documentation](https://shopify.dev/docs/apps/build/sales-channels/contextual-product-feeds#delivery-option-estimates)  
* Sample query (requires a sales channel app installed and selected in GraphiQL)

```
query @inContext(country: US, language: EN) {
  product(id: "gid://shopify/Product/PROD1") {
    variants(first: 5) {
      edges {
        node {
          id
          title
          deliveryOptionEstimates {
            estimatesDigest
            regionalEstimates {
              subdivisionCodes
              estimates {
                title
                description
                deliveryMethodType
                freeMinimumOrderAmount {
                  amount
                  currencyCode
                }
                ... on DeliveryStaticOptionEstimate {
                  configuredDeliveryDaysRange {
                    min
                    max
                  }
                  priceRange {
                    min {
                      amount
                      currencyCode
                    }
                    max {
                      amount
                      currencyCode
                    }
                  }
                }
                ... on DeliveryDynamicOptionEstimate {
                  carrierServiceName
                  activeServiceNames
                }
              }
            }
          }
        }
      }
    }
  }
}

```

### Markets API for shipping configuration

* [Market object](https://shopify.dev/docs/api/admin-graphql/latest/objects/Market#field-Market.fields.delivery): see delivery  
* [Market create](https://shopify.dev/docs/api/admin-graphql/latest/mutations/marketCreate): see [MarketCreateInput](https://shopify.dev/docs/api/admin-graphql/latest/input-objects/MarketCreateInput), delivery  
* [Market update](https://shopify.dev/docs/api/admin-graphql/latest/mutations/marketUpdate) see [MarketUpdateInput](https://shopify.dev/docs/api/admin-graphql/latest/input-objects/MarketUpdateInput), delivery
