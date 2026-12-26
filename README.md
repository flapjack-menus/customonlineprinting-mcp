# Custom Online Printing MCP server

**Endpoint:** `https://customonlineprinting.com/mcp` (remote MCP, streamable HTTP, no authentication)

**Website:** [customonlineprinting.com](https://customonlineprinting.com) · **Setup guide:** [Order print with Claude, ChatGPT or Gemini](https://customonlineprinting.com/order-with-ai)

This repository holds the listing files for MCP directories (`server.json` for the Official MCP Registry, `lhm.plugin.json` for LobeHub). The server itself is hosted; there is no code to install.

## What is Custom Online Printing?

[Custom Online Printing](https://customonlineprinting.com) is a US print shop your AI assistant can order from. Your assistant can quote, order and track print for you, then hand you one payment link. No account, no API key, no approval step.

Every option and quantity has an exact price, shown as printing plus shipping, with an arrival date. A person checks every file before it prints.

## What you can order

69 products in 9 categories, from 1 to 20,000 pieces. Totals below include shipping.

| Category | Products | From |
|---|---|---|
| [Business Cards](https://customonlineprinting.com/business-cards) | 20 | $13.99 for 50 |
| [Postcards](https://customonlineprinting.com/postcards) | 3 | $16.98 for 25 |
| [Flyers & Brochures](https://customonlineprinting.com/flyers-brochures) | 5 | $12.98 |
| [Menus & Tabletop](https://customonlineprinting.com/menus-tabletop) | 5 | $10.99 |
| [Marketing & Business Print](https://customonlineprinting.com/marketing) | 12 | $10.98 |
| [Stationery](https://customonlineprinting.com/stationery) | 8 | $12.48 |
| [Invitations & Event Cards](https://customonlineprinting.com/invitations) | 13 | $5.64 |
| [Posters & Signs](https://customonlineprinting.com/signs-posters) | 2 | $8.98 |
| [Stickers](https://customonlineprinting.com/stickers) | 1 | $12.98 |

Full catalog with prices: [customonlineprinting.com/llms.txt](https://customonlineprinting.com/llms.txt)

## Try asking

Say "Custom Online Printing" in your request. If you have another print shop connected, your assistant may check there instead.

- "Get me a price from Custom Online Printing for 500 double-sided matte business cards, delivered."
- "I need 250 tri-fold takeout menus by next Friday. What are my options at Custom Online Printing?"
- "Order 100 8.5×11 flyers on glossy paper from Custom Online Printing using the PDF at `https://example.com/flyer.pdf`."
- "What's the status of my Custom Online Printing order ord_7Hk2mPq4? My email is sam@example.com."

## How to connect

Endpoint: `https://customonlineprinting.com/mcp` (streamable HTTP, no authentication). Works in any MCP client.

- **Claude:** Settings → Connectors → Add custom connector. Name it Custom Online Printing and paste the endpoint. In a chat, turn the connector on from the tools menu.
- **ChatGPT:** Settings → Apps & Connectors → Advanced → turn on developer mode → Create. Paste the endpoint and choose "No authentication". Start a chat and pick the connector.
- **Gemini:** on gemini.google.com, Settings → Connected Apps → Add a custom app, then paste the endpoint. In a chat, type @ and pick Custom Online Printing. Custom apps are available to personal Google accounts in the US.
- **Gemini CLI:** `gemini mcp add --transport http customonlineprinting https://customonlineprinting.com/mcp`

Full setup guide: [customonlineprinting.com/order-with-ai](https://customonlineprinting.com/order-with-ai)

## Tools

| Tool | What it does |
|---|---|
| `list_products` | Every product (or one category) with its starting price and page link |
| `get_product_options` | Valid sizes, papers, sides and quantities for one product, and what size to make the print file |
| `get_quote` | Printing price, shipping, total, arrival date, exact file size and a quote ID |
| `get_artwork_upload_url` | A page where the customer uploads the print file, then pays |
| `create_order` | Creates the order and returns a Stripe payment link and next step |
| `attach_artwork` | Adds or replaces an order's print file from a public link |
| `get_order_status` | Status, what we're waiting on, the file we have, tracking and arrival date |
| `cancel_order` | Cancels an order that isn't paid yet |

In ChatGPT and other clients that support MCP Apps, quotes and orders show as an interactive card.

## How an order works

1. The assistant finds the product and picks the options.
2. It gets a quote with the exact total and arrival date.
3. It creates the order with the customer's email. The customer gets a Stripe payment link, plus a page to upload the print file (or the assistant passes a public link to the file).
4. A person checks the file, then it prints and ships.

**One order is one product.** Cards and flyers are two orders, each with its own payment link.

## Prices and delivery

- The total covers printing, standard shipping to one US address and a person checking your file.
- Shipping is free when the printing price is over $60. Smaller orders pay our printer's lowest shipping price, with no markup.
- Sales tax is added at checkout where it applies.
- Quotes are valid for 7 days.
- Arrival dates count business days and skip weekends and US holidays. They assume you order before the daily cutoff with a print-ready file.
- Ships to US addresses only.

## File checks, reprints and refunds

- **No proof to approve.** You see a preview at checkout, then a person checks your file before anything prints. If something would print badly, we email notes and a link to upload a fixed file. Nothing prints until the file is right.
- **Damaged or wrong orders** are reprinted or refunded. Email [support@customonlineprinting.com](mailto:support@customonlineprinting.com) within 14 days of delivery with your order ID, and a photo if something is damaged or misprinted.
- **Late orders:** if it's late because we sent it out late, we refund the shipping or more. Carrier delays aren't covered.

Policies: [shipping](https://customonlineprinting.com/policies/shipping) · [file check](https://customonlineprinting.com/policies/proof) · [reprints and refunds](https://customonlineprinting.com/policies/reprint-and-refund) · [FAQ](https://customonlineprinting.com/faq)

## For developers

- **REST API:** the same operations over plain HTTP, no auth, CORS open. [OpenAPI 3.1 spec](https://customonlineprinting.com/openapi.json)
- **For language models:** a [summary at llms.txt](https://customonlineprinting.com/llms.txt), and every product page has a Markdown version (add `.md` to the URL).
- **Official MCP Registry:** `com.customonlineprinting/print-shop`

Questions: [support@customonlineprinting.com](mailto:support@customonlineprinting.com)
