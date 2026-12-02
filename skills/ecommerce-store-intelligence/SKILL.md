---
name: ecommerce-store-intelligence
description: "Extract normalized product catalogs, SKU variant inventory, calculated discounts, verified reviews, and 30+ installed storefront apps across Shopify, WooCommerce, Magento, BigCommerce, Squarespace, Shopware, VTEX, and MercadoLibre via Apify or MCP."
---

# E-Commerce Store & Catalog Intelligence Skill

Use this skill to extract normalized product catalogs, SKU variant inventory, customer reviews, storefront tech stacks, store leads, and Meta Ad Library ads via Apify or MCP.

## Option 1: MCP Servers (Storefront Hub & Standalone Verticals)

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

Standalone single-purpose packages: `ad-library-mcp`, `shopify-reviews-mcp`, `store-leads-mcp`.

Prerequisites: `APIFY_TOKEN` from Apify Console (https://apify.com?fpr=jvon).

## Option 2: Direct Apify CLI Execution

```bash
apify actors call jvon/ecommerce-universal-scraper --input '{"storeUrls":["https://allbirds.com"],"maxProductsPerStore":25,"outputFormat":"markdown_summary"}' --json
```

## Supported Fleet Actors

| Actor Slug | Capability | Execution Mode |
| :--- | :--- | :--- |
| `jvon/bigcommerce-scraper` | BigCommerce Product Scraper: Catalogs, Variants & Inventory | Standby MCP + Batch |
| `jvon/ecommerce-universal-scraper` | Universal E-Commerce Product Scraper: Any Online Store | Standby MCP + Batch |
| `jvon/facebook-ads-scraper` | Meta & Facebook Ad Library Scraper: Copy, EU Reach & Scores | Standby MCP + Batch |
| `jvon/magento-scraper` | Magento & Adobe Commerce Scraper: Catalogs, SKUs & Stock | Standby MCP + Batch |
| `jvon/mercadolibre-scraper` | MercadoLibre Scraper: Products, Prices, Discounts & Sellers | Standby MCP + Batch |
| `jvon/shopify-reviews-scraper` | Shopify Reviews: Judge.me, Loox, Yotpo, Okendo & Stamped.io | Standby MCP + Batch |
| `jvon/shopify-scraper` | Shopify Scraper & Store Intelligence: Products, Variants, Inventory & Apps | Standby MCP + Batch |
| `jvon/shopware-scraper` | Shopware 6 & 5 Scraper: European Catalogs, SKUs & Pricing | Standby MCP + Batch |
| `jvon/squarespace-scraper` | Squarespace Product Scraper: Catalogs, Variants & Stock | Standby MCP + Batch |
| `jvon/store-leads-enricher` | E-Commerce Store Leads & Tech Enricher: Emails, Apps & Pixels | Standby MCP + Batch |
| `jvon/vtex-scraper` | VTEX Enterprise Scraper: Catalogs, SKUs & Multi-Seller Pricing | Standby MCP + Batch |
| `jvon/woocommerce-scraper` | WooCommerce Product Scraper: Catalogs, Variants & Plugins | Standby MCP + Batch |
