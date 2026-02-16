# Charlie Safety Stock Reference Theme

This is a reference Shopify theme implementation showing how to integrate Charlie's safety stock metafields.

## What this demonstrates

- Reading Charlie inventory metafields in Liquid
- Overriding native Shopify `variant.available` with sellable inventory
- Handling variant JSON for JavaScript variant pickers
- Conditional logic based on `safety_stock_enabled` shop metafield

## Key files

| File | Purpose |
|------|---------|
| `snippets/product-card.liquid` | Product availability on collection pages |
| `snippets/variant-main-picker.liquid` | Variant JSON override for pickers |
| `snippets/variant-swatches.liquid` | Swatch availability states |
| `blocks/buy-buttons.liquid` | Add to cart button state |
| `snippets/quick-add.liquid` | Quick add modal availability |
| `snippets/price.liquid` | Price display variant selection |
| `snippets/card-gallery.liquid` | Sold Out badge on cards |
| `blocks/product-inventory.liquid` | Inventory status display |

## Documentation

See the full integration guide: [Theme Integration](https://docs.usecharlie.ai/inventory/theme-integration)

## Note

This theme is based on Shopify's Horizon theme. Your theme structure may differ, but the patterns shown here apply to any Liquid theme.
