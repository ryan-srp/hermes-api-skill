# Hermes API Skill for Claude Code

Amazon seller analytics powered by [Hermes API V2](https://hermes.yesy.dev/api-docs). Provides market assessment, product research, and competitor analysis directly within Claude Code.

## Features

| Capability | API Endpoint | Description |
|-----------|-------------|-------------|
| Category Search | `categories` | Browse and search Amazon category hierarchy |
| Market Analysis | `markets/search` | Market-level metrics: sales volume, concentration, brand count, margins |
| Product Search | `products/search` | Search products with rich filters (price, BSR, rating, sales, etc.) |
| Competitor Lookup | `products/competitor-lookup` | Find competitors by keyword, brand, ASIN, or seller |
| Realtime Product | `realtime/product` | Live product details: reviews, variants, BSR, images (12 marketplaces) |

## Installation

```bash
# Option 1: Add marketplace then install
/plugin marketplace add ryan-srp/hermes-api-skill
/plugin install hermes-api-skill@hermes-api-skill

# Option 2: Direct load (development/testing)
claude --plugin-dir ./hermes-api-skill
```

**Invoke with:** `/hermes-api-skill:hermes-analysis`

## Setup

### 1. Get an API Token

1. Visit [Hermes Developer Platform](https://hermes.yesy.dev/api-docs) and register
2. Navigate to API Keys page and create a new token
3. Copy the generated `hms_live_xxx` token

### 2. Configure the Token

```bash
# macOS/Linux — add to ~/.zshrc or ~/.bashrc
export HERMES_API_TOKEN="hms_live_your_token_here"

# Or use a .env file in your project
echo 'HERMES_API_TOKEN=hms_live_your_token_here' >> .env
```

### 3. Verify

In Claude Code, type: "Analyze the Throw Pillow Covers market" and confirm the API calls succeed.

## Usage Examples

### Market Assessment

> "Analyze the Home & Kitchen > Bedding > Pillow Covers market on Amazon US"

The skill will:
1. Locate the category via `categories` API
2. Pull market metrics (sales volume, concentration, margins) via `markets/search`
3. Retrieve top-selling products via `products/search`
4. Generate a comprehensive market health report

### Competitor Research

> "Find competitors of brand MIULEE in throw pillow covers"

### ASIN Deep Dive

> "Analyze ASIN B0CXXXXXX — reviews, variants, pricing, BSR"

## Supported Analysis Flows

- **Market Feasibility** — evaluate whether a category is worth entering
- **ASIN Deep Analysis** — detailed product-level insights
- **Competitor Research** — brand/seller/keyword competitive landscape
- **Pricing & Margin Analysis** — optimal price point identification
- **Sub-category Scanning** — find niche opportunities within a broad category

## Marketplaces

- **Full support (all endpoints):** US, UK
- **Realtime product only:** DE, FR, IT, ES, JP, CA, AU, IN, MX, BR

## License

MIT
