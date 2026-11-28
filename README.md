# AutoTrader Canada Scraper [Just 💰$0.36]

Extract structured data from [autotrader.ca](https://autotrader.ca) — car listings from autotrader.ca across Canada: make, model, year, price in CAD, mileage, dealer name and phone, city, province and photos. Search by make, model and location or paste search URLs. One structured row per listing, ready for a spreadsheet or CRM.

**[AutoTrader Canada Scraper [Just 💰$0.36] on Apify →](https://apify.com/blackfalcondata/autotrader-com-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by description format, and more.

**Detail enrichment** — Fetch full descriptions, structured metadata for each product.

**Incremental mode** — Only get new or changed products since your last run. Content hash per product — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run duplicate detection across runs. Build audit trails of how products evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per ${NOUN} to control output size and cost.

**Result cap** — Stop after N products (up to 1.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every product returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured products from autotrader.ca on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor products, track trends, and analyze market dynamics with structured, deduplicated data from autotrader.ca.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired ${NOUNS}. Perfect for price-tracking, churn analysis, and alerting pipelines.

**AI / LLM training data**
Structured JSON per product is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "honda civic",
  "location": "on/toronto",
  "maxResults": 100,
  "descriptionMaxLength": 0,
  "compact": false,
  "descriptionFormat": "all",
  "excludeEmptyFields": false,
  "incrementalMode": false,
  "skipReposts": false,
  "emitUnchanged": false,
  "emitExpired": false,
  "notifyOnlyChanges": false,
  "notificationLimit": 5
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Make, or make and model, e.g. "honda civic", "tesla model 3", "ford f-150", "bmw 3 series", "mercedes-benz c-class", "land rover range rover". Names are matched against the site's own make and model lists; an unknown make or model stops the run with the valid choices instead of searching something else. Required if no startUrls provided. |
| `location` | string | — | Province code and city, e.g. "on/toronto" or "bc/vancouver". Leave empty for all of Canada. |
| `maxResults` | integer | `100` | Maximum total results (0 = unlimited). |
| `startUrls` | array | `[]` | Paste autotrader.ca URLs: a search-results URL (https://www.autotrader.ca/cars/...) or the page of one listing (https://www.autotrader.ca/offers/...). Each URL becomes its own task; results are merged and deduped by listing ID. When provided, startUrls REPLACE the query/location and filter fields: a search URL keeps its own filters, a listing URL returns that one listing (a sold or removed listing is reported as gone, not as an error). Unsupported URLs are skipped; if none is supported the run stops with an input error. |
| `priceMin` | integer | — | Lowest asking price in Canadian dollars. Applies to the Search Term / Location search; leave empty for no minimum. |
| `priceMax` | integer | — | Highest asking price in Canadian dollars. Leave empty for no maximum. |
| `yearMin` | integer | — | Oldest model year to include (e.g. 2018). |
| `yearMax` | integer | — | Newest model year to include (e.g. 2023). |
| `mileageMin` | integer | — | Lowest odometer reading in kilometres. |
| `mileageMax` | integer | — | Highest odometer reading in kilometres. New cars have no odometer reading and are excluded by a mileage range. |
| `condition` | array | — | Which kinds of listing to include. Empty = the site default (new and used). |
| `fuelType` | array | — | Fuel or drivetrain types to include. Empty = all. |
| `transmission` | array | — | Gearbox types to include. Empty = both. |
| `bodyType` | array | — | Body styles to include. Empty = all. |
| `postalCode` | string | — | Canadian postal code (e.g. "M5V 2T6") to search around, together with Search Radius. Listings carry their distance from it (`distanceToSearchKm`). Alternative to the province/city Location field. |
| `radiusKm` | integer | — | Distance around the Postal Code (1-400 km). The site default is 100 km when a postal code is given without a radius. |
| `includeGallery` | boolean | `true` | Return every photo URL of each listing in `images`. Turn off to keep only the cover photo (smaller rows). No extra requests either way. |
| `includeDetails` | boolean | `false` | Read each listing's page for the equipment list (`features`, `featuresByCategory`), exterior and interior colour, drivetrain, cylinders, doors, seats, stock number, VIN (when the page shows it), dealer website and dealer rating. One extra page per listing. |
| `enrichVehicleHistory` | boolean | `false` | Add the listing's CARFAX vehicle history report link (`vehicleHistory`: report type, whether it is free to view, English and French URLs) and the VIN when the page shows it. Reads the listing's page. |
| `enrichEmails` | boolean | `false` | Visit each dealer's own website (homepage, then its contact page) and add the contact emails it publishes (`dealerEmail`, `dealerEmails`). Each dealer website is read once per run. Private sellers have no website and get an empty list. |
| `descriptionMaxLength` | integer | `0` | Truncate description to N chars. 0 = no truncation. |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `descriptionFormat` | enum | `"all"` | Pick a single description representation. `all` keeps every variant; `text` / `html` / `markdown` drop the others. |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `incrementalMode` | boolean | `false` | Compare against previous run state. stateKey is optional — defaults to a value derived from search inputs (queries, locations, startUrls, country) so different filter sets never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked search universe. Leave empty to auto-generate from search inputs. |
| `skipReposts` | boolean | `false` | When incremental, skip listings whose content matches an expired listing from a prior run (cross-run duplicate detection). |
| `emitUnchanged` | boolean | `false` | When incremental mode is on, also emit listings whose content has not changed since the last run. |
| `emitExpired` | boolean | `false` | When incremental mode is on, also emit listings that were seen before but are no longer found. |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED listings. Has no effect outside incremental mode. |
| `notificationLimit` | integer | `5` | Maximum number of listings included in each notification message (1–20). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results (including any contact details). Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every product returns the same 65-field schema. Missing values are `null` — never omitted.

- `id`
- `url`
- `title`
- `make`
- `model`
- `modelGroup`
- `variant`
- `trim`
- `year`
- `condition`
- `bodyType`
- `priceCad`
- `currency`
- `priceFormatted`
- `priceEvaluation`
- `mileageKm`
- `mileageRaw`
- `transmission`
- `fuel`
- `powertrain`
- `engine`
- `isDamaged`
- `dealerName`
- `dealerId`
- `sellerType`
- `dealerPhone`
- `dealerPhones`
- `dealerInfoUrl`
- `dealerLogo`
- `city`
- `province`
- `postalCode`
- `street`
- `countryCode`
- `distanceToSearchKm`
- `distanceMiles`
- `mileageMiles`
- `subtitle`
- `priceText`
- `location`
- `listingType`
- `description`
- `coverImage`
- `images`
- `imageCount`
- `hasVideo`
- `availableNow`
- `adTier`
- `searchResultType`
- `crossReferenceId`
- `enriched`
- `route`
- `sourceUrl`
- `searchPage`
- `position`
- `scrapedAt`
- `portalUrl`
- `engineDisplacementCc`
- `listingId`
- `searchQuery`
- `contentQuality`
- `detailFetched`
- `source`
- `contentHash`
- `changeType`

---

## Sample output

One object per product. Here is a real example from a production run:

```json
{
  "id": "8d0d4d89-8725-4d88-b0bd-5a071af8656f",
  "url": "https://www.autotrader.ca/offers/honda-civic-lx-fully-certified-with-warranty-gasoline-black-cat_ma31gr200622va2411mt7024tr11703-8d0d4d89-8725-4d88-b0bd-5a071af8656f",
  "title": "2017 Honda Civic Sedan 2.0",
  "make": "Honda",
  "model": "Civic",
  "modelGroup": "Civic",
  "variant": "Civic Sedan",
  "trim": "LX | FULLY CERTIFIED WITH WARRANTY",
  "year": 2017,
  "condition": "Used",
  "bodyType": "Car",
  "priceCad": 4990
}
```

*Truncated — full records contain 65 fields. See Output fields for the complete schema.*

**[Try AutoTrader Canada Scraper [Just 💰$0.36] now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/autotrader-com-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.000045 |
| Result | $0.00036 |

See the [actor on Apify](https://apify.com/blackfalcondata/autotrader-com-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape autotrader.ca?**
Use this actor on Apify to extract structured data from autotrader.ca. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get autotrader.ca data as JSON, CSV, or Excel?**
The actor writes each product to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape autotrader.ca?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check autotrader.ca's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for ${NOUNS} extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each product gets a content hash. On subsequent runs, only new or changed products are emitted — saving time, compute, and storage. Expired products can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [Bilbasen Scraper](https://apify.com/blackfalcondata/bilbasen-scraper?fpr=1h3gvi) — Denmark's largest car marketplace
- [LeBonCoin Car Scraper](https://apify.com/blackfalcondata/leboncoin-car-scraper?fpr=1h3gvi) — France's LeBonCoin car listings with make, model and vehicle specs
- [mobile.de Scraper](https://apify.com/blackfalcondata/mobile-de-scraper?fpr=1h3gvi) — Germany's largest car marketplace

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [AutoTrader Canada Scraper [Just 💰$0.36]](https://apify.com/blackfalcondata/autotrader-com-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 11*
