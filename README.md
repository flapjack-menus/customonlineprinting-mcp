# Custom Online Printing MCP server

**Endpoint:** `https://customonlineprinting.com/mcp` (remote MCP, streamable HTTP, no authentication)

Custom Online Printing is a US print shop your AI assistant can order from: business cards, postcards,
flyers and brochures, menus, stationery, invitations, posters, signs and stickers. Every option and
quantity has an exact price, shown as printing plus shipping, with an arrival date. A person checks every
file before it prints.

This repository holds the listing files for MCP directories. The server itself is hosted; there is no code
to install.

## Add it to your assistant

- **Claude:** Settings → Connectors → Add custom connector → `https://customonlineprinting.com/mcp`
- **ChatGPT:** Settings → Apps & Connectors → Advanced → developer mode → Create → `https://customonlineprinting.com/mcp`
- **Gemini CLI:** `gemini mcp add --transport http customonlineprinting https://customonlineprinting.com/mcp`

Full setup guide: https://customonlineprinting.com/order-with-ai

## Tools

| Tool | What it does |
|---|---|
| `list_products` | Products we sell, with starting prices and page links |
| `get_product_options` | Valid options and quantities for one product |
| `get_quote` | Exact price for a configuration: printing, shipping, total and arrival date |
| `get_artwork_upload_url` | A page where the customer uploads the print file |
| `create_order` | Creates the order and returns a Stripe payment link |
| `attach_artwork` | Adds or replaces the print file from a public link |
| `get_order_status` | Status and tracking, with the customer's email |
| `cancel_order` | Cancels an unpaid order |

No account or API key is needed. Orders ship to US addresses only. Shipping is free when the printing price
is over $60; smaller orders pay our printer's lowest shipping price, with no markup.

## Listings

- Official MCP Registry: `com.customonlineprinting/print-shop` (see `server.json`)
- LobeHub: `lhm.plugin.json`

Questions: support@customonlineprinting.com
