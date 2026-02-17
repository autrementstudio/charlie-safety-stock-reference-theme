# Charlie Safety Stock Reference Theme

This is a reference Shopify theme implementation showing how to integrate Charlie's safety stock metafields.

## What this demonstrates

- Reading Charlie inventory metafields in Liquid
- Overriding native Shopify `variant.available` with sellable inventory
- Handling variant JSON for JavaScript variant pickers
- Conditional logic based on `safety_stock_enabled` shop metafield

## Key files

All 17 files that check `safety_stock_enabled`:

| File | Purpose |
|------|---------|
| `snippets/product-card.liquid` | Product availability on collection pages |
| `snippets/variant-main-picker.liquid` | Variant JSON override for pickers |
| `snippets/variant-swatches.liquid` | Swatch availability states |
| `snippets/price.liquid` | Price display variant selection |
| `snippets/sku.liquid` | SKU display variant selection |
| `snippets/quantity-selector.liquid` | Quantity selector availability |
| `snippets/quick-add.liquid` | Quick add modal availability |
| `snippets/card-gallery.liquid` | Sold Out badge on cards |
| `sections/section-rendering-product-card.liquid` | Product card API rendering |
| `sections/product-information.liquid` | Sticky add to cart availability |
| `sections/quick-order-list.liquid` | Quick order list availability |
| `blocks/buy-buttons.liquid` | Add to cart button state |
| `blocks/product-inventory.liquid` | Inventory status display |
| `blocks/sku.liquid` | SKU block variant selection |
| `blocks/price.liquid` | Price block variant selection |
| `blocks/_hotspot-product.liquid` | Hotspot product availability |
| `blocks/_product-card-gallery.liquid` | Product card gallery availability |

## Documentation

See the full integration guide: [Theme Integration](https://docs.usecharlie.ai/inventory/theme-integration)

## Note

This theme is based on Shopify's Horizon theme. Your theme structure may differ, but the patterns shown here apply to any Liquid theme.
