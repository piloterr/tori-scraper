<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=tori-scraper"><img src="images/banner.png" alt="Tori Scraper API by Piloterr – scrape Tori data as JSON" width="100%"></a>
</p>

# Tori Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=tori-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Tori Scraper API** lets you extract public data from Tori as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Tori Ad API** — Read one Tori classified ad from its URL: title, price in euros, postcode and area, first photo, seller text and date of the last edit.
- **Tori Search API** — Search for-sale ads on Tori, the Finnish marketplace, by keyword or results URL: title, price, town, photo and date, returned as JSON.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Tori Ad API](#tori-ad-api) | `/v2/tori/ad` | 100 | Read one Tori classified ad from its URL |
| [Tori Search API](#tori-search-api) | `/v2/tori/search` | 200 | Search for-sale ads on Tori, the Finnish marketplace, by keyword or results URL |

## Table of contents

- [How it works](#how-it-works)
- [Tori Ad API](#tori-ad-api)
- [Tori Search API](#tori-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=tori-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Tori Ad API

Read one Tori classified ad from its URL: title, price in euros, postcode and area, first photo, seller text and date of the last edit.

`GET | POST https://api.piloterr.com/v2/tori/ad` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full URL of a Tori for-sale ad. |
| `return_page_source` | boolean | — | Return the page HTML instead of the parsed ad. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/tori/ad",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.tori.fi/recommerce/forsale/item/48259086",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ToriAd = {
  url?: string;
  date?: string;
  image?: string;
  price?: number;
  title?: string;
  currency?: string;
  location?: string;
  description?: string;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.tori.fi/recommerce/forsale/item/48259086",
});

const response = await fetch(`https://api.piloterr.com/v2/tori/ad?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ToriAd;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/tori/ad
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.tori.fi/recommerce/forsale/item/48259086"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "url": "https://www.tori.fi/recommerce/forsale/item/48259086",
  "date": "2026-11-16",
  "image": "https://img.tori.net/dynamic/default/item/48259086/c60af1ff-d672-43d6-b0c7-38d91040671c",
  "price": 1200,
  "title": "Crescent Elly sähköavusteinen polkupyörä",
  "currency": "EUR",
  "location": "20760 Kaarina, Piispanristi, Varsinais-Suomi",
  "description": "Crescent Elly\nSähköavusteinen hybridi polkupyörä\n8-vaihdetta\nHydrauliset jarrut\nPisrosuojarenkaat 28”\nRunkokoko 51cm\nAjettu 4800km\nNyt kä…",
  "price_display": "1 200 €"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `url` | string | URL of the ad that was read. |
| `date` | string | Date of the last edit of the ad, as year-month-day. |
| `image` | string | URL of the first photo. |
| `price` | integer | Asking price as a number. |
| `title` | string | Title of the ad. |
| `currency` | string | Currency code, EUR. |
| `location` | string | Postcode and area of the item. |
| `description` | string | Text written by the seller. |
| `price_display` | string | Price formatted with its currency sign. |

## Tori Search API

Search for-sale ads on Tori, the Finnish marketplace, by keyword or results URL: title, price, town, photo and date, returned as JSON.

`GET | POST https://api.piloterr.com/v2/tori/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword, or the full URL of a Tori for-sale results page. |
| `page` | number | — | Page number, starting at 1. |
| `return_page_source` | boolean | — | Return the page HTML in `result` instead of the parsed ads. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/tori/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "polkupy\u00f6r\u00e4",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ToriSearch = {
  results?: {
    url?: string;
    date?: string;
    image?: string;
    price?: number;
    title?: string;
    currency?: string;
    location?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "polkupy\u00f6r\u00e4",
});

const response = await fetch(`https://api.piloterr.com/v2/tori/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ToriSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/tori/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "polkupyörä"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://www.tori.fi/recommerce/forsale/item/50312593",
      "date": "2026-12-28",
      "image": "https://img.tori.net/dynamic/default/item/50312593/b3c847bd-51b6-45fb-9c03-1223f72a0a74",
      "price": 489,
      "title": "Helkama Jopo 1-v polkupyörä",
      "currency": "EUR",
      "location": "Vammala Keskus, Sastamala",
      "price_display": "489 €"
    },
    {
      "url": "https://www.tori.fi/recommerce/forsale/item/51395560",
      "date": "2026-12-28",
      "image": "https://img.tori.net/dynamic/default/item/51395560/cc78e54d-7d6b-4699-98cf-b0251741c6c3",
      "price": 121,
      "title": "Raleigh Easy polkupyörä matalalla rungolla",
      "currency": "EUR",
      "location": "Espoon Keskus, Espoo",
      "price_display": "121 €"
    }
  ],
  "pagination": {
    "next": "https://www.tori.fi/recommerce/forsale/search?q=polkupy%C3%B6r%C3%A4&page=2",
    "page": 1,
    "per_page": 53,
    "total_pages": 50,
    "total_results": 28646
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Ads of the page: title, url, price, price_display, currency, location, image and date. A value an ad does not show is left out. |
| `results[].url` | string |  |
| `results[].date` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].title` | string |  |
| `results[].currency` | string |  |
| `results[].location` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages and next, the URL of the following page or null. |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Ad | Search |
|---|---|---|
| cURL (Bash) | [`ad`](examples/curl/ad.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`ad`](examples/php/ad.php) | [`search`](examples/php/search.php) |
| C# | [`ad`](examples/csharp/Ad.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`ad`](examples/go/ad.go) | [`search`](examples/go/search.go) |
| Java | [`ad`](examples/java/AdExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`ad`](examples/ruby/ad.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`ad`](examples/nodejs/ad.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Tori plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=tori-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Tori?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/tori/ad` **100**, `/v2/tori/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=tori-scraper) for plans.

### What data does the Tori API return?

Each endpoint returns structured JSON: **Tori Ad** — `url`, `date`, `image`, `price`, `title`, `currency`; **Tori Search** — `results[]`, `results[].url`, `results[].date`, `results[].image`, `results[].price`, `results[].title`.

### How do I paginate Tori results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=tori-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=tori-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=tori-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=tori-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Tori is a trademark of its respective owner. This repository is not affiliated with or endorsed by Tori. Examples are released under the MIT license.</sub>
