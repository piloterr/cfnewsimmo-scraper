<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=cfnewsimmo-scraper"><img src="images/banner.png" alt="CFNEWS Immo Scraper API by Piloterr – scrape CFNEWS Immo data as JSON" width="100%"></a>
</p>

# CFNEWS Immo Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=cfnewsimmo-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr CFNEWS Immo Scraper API** lets you extract public data from CFNEWS Immo as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **CFNEWS Immo Article API** — Get the headline, author, dates, image and public summary of a CFNEWS Immo article from its URL, to monitor French commercial real estate deals.
- **CFNEWS Immo Search API** — List article titles and links from CFNEWS Immo, a French commercial real estate news site, from its front page or a section URL, with a word filter.

Use it for media monitoring, news aggregation, sentiment analysis, market intelligence or grounding LLM answers with fresh articles.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [CFNEWS Immo Article API](#cfnews-immo-article-api) | `/v2/cfnewsimmo/article` | 100 | Get the headline, author, dates, image and public summary of a CFNEWS Immo article from its URL, to monitor French commercial real estate deals. |
| [CFNEWS Immo Search API](#cfnews-immo-search-api) | `/v2/cfnewsimmo/search` | 100 | List article titles and links from CFNEWS Immo, a French commercial real estate news site, from its front page or a section URL, with a word filter. |

## Table of contents

- [How it works](#how-it-works)
- [CFNEWS Immo Article API](#cfnews-immo-article-api)
- [CFNEWS Immo Search API](#cfnews-immo-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=cfnewsimmo-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## CFNEWS Immo Article API

Get the headline, author, dates, image and public summary of a CFNEWS Immo article from its URL, to monitor French commercial real estate deals.

`GET | POST https://api.piloterr.com/v2/cfnewsimmo/article` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | URL of an article on cfnewsimmo.net, such as a url value returned by CFNEWS Immo Search. A path starting with a slash is also accepted. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/cfnewsimmo/article",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.cfnewsimmo.net/L-actualite/Transactions/Xavier-Niel-boucle-l-acquisition-du-29-FSH-510896",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type CfnewsImmoArticle = {
  url?: string;
  title?: string;
  authors?: string[];
  section?: string;
  image_url?: string;
  paragraphs?: string[];
  updated_at?: string;
  description?: string;
  published_at?: string;
};

const params = new URLSearchParams({
  "query": "https://www.cfnewsimmo.net/L-actualite/Transactions/Xavier-Niel-boucle-l-acquisition-du-29-FSH-510896",
});

const response = await fetch(`https://api.piloterr.com/v2/cfnewsimmo/article?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as CfnewsImmoArticle;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/cfnewsimmo/article
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.cfnewsimmo.net/L-actualite/Transactions/Xavier-Niel-boucle-l-acquisition-du-29-FSH-510896"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "url": "https://www.cfnewsimmo.net/L-actualite/Transactions/Xavier-Niel-boucle-l-acquisition-du-29-FSH-510896",
  "title": "Xavier Niel boucle l’acquisition du 29 FSH",
  "authors": [
    "example"
  ],
  "section": "Transactions",
  "image_url": "https://www.cfnewsimmo.net/var/cfnews/storage/images/4/0/7/8/19138704-1-fre-FR/29%20Faubourg%20Saint%20Honoré.jpg",
  "paragraphs": [
    "L'ACTUALITÉ FINANCIÈRE ET DATA DE L'IMMOBILIER PROFESSIONNEL",
    "Le 29 Faubourg Saint Honoré à Paris. © CBRE"
  ],
  "updated_at": "2026-12-24T12:03:40+01:00",
  "description": "Hier, le milliardaire français a réitéré cet ensemble de 4 546 mètres carrés pour 190 M€, un montant identique à son offre de départ avan…",
  "published_at": "2026-12-24T11:47:08+01:00"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `url` | string | URL of the article. |
| `title` | string | Headline of the article. |
| `authors` | string[] | Names of the journalists credited on the article. |
| `section` | string | Section of the site, in French. |
| `image_url` | string | URL of the main image. |
| `paragraphs` | string[] | Text lines of the public page, including the opening lead and subscription notices. Not the full article. |
| `updated_at` | string | Date and time of the last update, ISO 8601 with offset. |
| `description` | string | Public summary published with the article. |
| `published_at` | string | Publication date and time, ISO 8601 with offset. |

## CFNEWS Immo Search API

List article titles and links from CFNEWS Immo, a French commercial real estate news site, from its front page or a section URL, with a word filter.

`GET | POST https://api.piloterr.com/v2/cfnewsimmo/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | — | Empty for the front page, a cfnewsimmo.net URL to list that page, or words that a front page headline must all contain. |
| `page` | number | — | Page of the collected list, 20 links per page, starting at 1. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/cfnewsimmo/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.cfnewsimmo.net/L-actualite/LBO",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type CfnewsImmoSearch = {
  results?: {
    url?: string;
    title?: string;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "https://www.cfnewsimmo.net/L-actualite/LBO",
});

const response = await fetch(`https://api.piloterr.com/v2/cfnewsimmo/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as CfnewsImmoSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/cfnewsimmo/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.cfnewsimmo.net/L-actualite/LBO"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://www.cfnewsimmo.net/L-actualite/LBO/Build-up/Studea-nouveau-desinvestissement-de-Nexity-510885",
      "title": "Studéa, nouveau désinvestissement de Nexity"
    },
    {
      "url": "https://www.cfnewsimmo.net/L-actualite/LBO/LBO-Primaire/Kaliz-gere-son-LBO-majoritaire-510724",
      "title": "Kaliz gère son LBO majoritaire"
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 20,
    "total_pages": 2,
    "total_results": 40
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Links listed on the page: title and url. |
| `results[].url` | string |  |
| `results[].title` | string |  |
| `pagination` | object | page, per_page (links returned), total_results and total_pages of the collected list, and next, which is null. |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Article | Search |
|---|---|---|
| cURL (Bash) | [`article`](examples/curl/article.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`article`](examples/php/article.php) | [`search`](examples/php/search.php) |
| C# | [`article`](examples/csharp/Article.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`article`](examples/go/article.go) | [`search`](examples/go/search.go) |
| Java | [`article`](examples/java/ArticleExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`article`](examples/ruby/article.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`article`](examples/nodejs/article.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Media monitoring** — Track mentions of your brand, competitors or topics as soon as stories are published.
- **News aggregation** — Build feeds and digests from front pages, sections and keyword searches.
- **NLP & sentiment analysis** — Run classification, entity extraction or sentiment models on clean article text.
- **Market intelligence** — Follow sector news for research, alerts and reports.
- **LLM grounding** — Feed AI agents and RAG pipelines with fresh, structured articles.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — CFNEWS Immo plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=cfnewsimmo-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape CFNEWS Immo?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice. Article text is usually protected by copyright: monitoring headlines and links is common, but republishing full articles generally requires the publisher's permission.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/cfnewsimmo/article` **100**, `/v2/cfnewsimmo/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=cfnewsimmo-scraper) for plans.

### What data does the CFNEWS Immo API return?

Each endpoint returns structured JSON: **CFNEWS Immo Article** — `url`, `title`, `authors`, `section`, `image_url`, `paragraphs`; **CFNEWS Immo Search** — `results[]`, `results[].url`, `results[].title`, `pagination`, `pagination.next`, `pagination.page`.

### How do I paginate CFNEWS Immo results?

Use the `page` parameter and keep requesting while the response indicates more results.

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

- [20 Minutes Scraper API](https://github.com/piloterr/20minutes-scraper)
- [ABC News Australia Scraper API](https://github.com/piloterr/abcnetau-scraper)
- [Actu-Environnement Scraper API](https://github.com/piloterr/actuenvironnement-scraper)
- [Al Jazeera Scraper API](https://github.com/piloterr/aljazeera-scraper)
- [Al-Monitor Scraper API](https://github.com/piloterr/almonitor-scraper)
- [Ars Technica Scraper API](https://github.com/piloterr/arstechnica-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=cfnewsimmo-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=cfnewsimmo-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=cfnewsimmo-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=cfnewsimmo-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>CFNEWS Immo is a trademark of its respective owner. This repository is not affiliated with or endorsed by CFNEWS Immo. Examples are released under the MIT license.</sub>
