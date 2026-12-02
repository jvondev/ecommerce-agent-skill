---
name: ecommerce-store-intelligence
license: MIT
description: "Extract normalized e-commerce product catalogs, SKU variant inventory, calculated discounts, verified Shopify reviews, Meta Ad Library ads, and MX-verified store leads across Shopify, WooCommerce, Magento, BigCommerce, Squarespace, Shopware, VTEX, and MercadoLibre via Apify or MCP."
---

# E-Commerce Store & Catalog Intelligence Skill

Use this skill to extract normalized product catalogs, SKU variant inventory, customer reviews, storefront tech stacks, store leads, and Meta Ad Library ads via Apify or MCP.

## Option 1: Local Stdio MCP Servers

```json
{
  "mcpServers": {
    "ecom-mcp": {
      "command": "npx",
      "args": ["-y", "ecom-mcp"],
      "env": { "APIFY_TOKEN": "<YOUR_APIFY_TOKEN>" }
    }
  }
}
```

Single-actor standalone MCP packages: `ad-library-mcp`, `shopify-reviews-mcp`, `store-leads-mcp`, `shopify-scraper-mcp`, `woocommerce-scraper-mcp`, `magento-scraper-mcp`, `bigcommerce-scraper-mcp`, `squarespace-scraper-mcp`, `shopware-scraper-mcp`, `vtex-scraper-mcp`, `mercadolibre-scraper-mcp`, `ecommerce-scraper-mcp`.

## Option 2: Remote Streamable HTTP MCP (No Local Node Needed)

Every fleet actor exposes a Standby MCP endpoint at:

- URL: `https://jvon--<actor-name>.apify.actor/mcp`
- Header: `Authorization: Bearer <YOUR_APIFY_TOKEN>`

Prerequisites: `APIFY_TOKEN` from Apify Console (https://apify.com?fpr=jvon).

## Option 3: Direct Apify CLI Execution

```bash
apify actors call jvon/ecommerce-universal-scraper --input '{"storeUrls":["https://allbirds.com"],"maxProductsPerStore":25,"outputFormat":"json"}' --output-dataset --json -s
```

## Supported Fleet Actors (All-Inclusive PPE, $0 Add-Ons)

All actors bill one flat per-result event with proxy routing and compute included (`$0` start fee).

| Actor Slug | Capability | Free Tier Rate | Execution Mode |
| :--- | :--- | :---: | :--- |
| `jvon/bigcommerce-scraper` | BigCommerce Product Scraper: Catalogs, Variants & Inventory | $1.00 / 1k products | Standby MCP + Batch |
| `jvon/ecommerce-universal-scraper` | Universal E-Commerce Product Scraper: Any Online Store | $1.00 / 1k products | Standby MCP + Batch |
| `jvon/facebook-ads-scraper` | Meta & Facebook Ad Library Scraper: Copy, EU Reach & Scores | $1.20 / 1k ads | Standby MCP + Batch |
| `jvon/magento-scraper` | Magento & Adobe Commerce Scraper: Catalogs, SKUs & Stock | $1.00 / 1k products | Standby MCP + Batch |
| `jvon/mercadolibre-scraper` | MercadoLibre Scraper: Products, Prices, Discounts & Sellers | $1.80 / 1k listings | Standby MCP + Batch |
| `jvon/shopify-reviews-scraper` | Shopify Reviews: Judge.me, Loox, Yotpo, Okendo & Stamped.io | $1.00 / 1k reviews | Standby MCP + Batch |
| `jvon/shopify-scraper` | Shopify Scraper & Store Intelligence: Products, Variants, Inventory & Apps | $1.00 / 1k products | Standby MCP + Batch |
| `jvon/shopware-scraper` | Shopware 6 & 5 Scraper: European Catalogs, SKUs & Pricing | $1.00 / 1k products | Standby MCP + Batch |
| `jvon/squarespace-scraper` | Squarespace Product Scraper: Catalogs, Variants & Stock | $1.00 / 1k products | Standby MCP + Batch |
| `jvon/store-leads-enricher` | E-Commerce Store Leads & Tech Enricher: Emails, Apps & Pixels | $3.00 / 1k leads | Standby MCP + Batch |
| `jvon/vtex-scraper` | VTEX Enterprise Scraper: Catalogs, SKUs & Multi-Seller Pricing | $1.00 / 1k products | Standby MCP + Batch |
| `jvon/woocommerce-scraper` | WooCommerce Product Scraper: Catalogs, Variants & Plugins | $1.00 / 1k products | Standby MCP + Batch |
