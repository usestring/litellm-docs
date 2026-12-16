---
title: "String Search API with LiteLLM: Python and Gateway"
sidebar_label: "String Search"
description: "Add String web search to LiteLLM: call search() in the Python SDK or /v1/search on the AI Gateway, with Google, Brave, or DuckDuckGo results and per-page billing."
---
# String Search

<SinceVersion v="1.115.0" />

[String](https://usestring.ai) is a web search and page fetching API. Its search is exposed through `search()` in the Python SDK and the `/v1/search` endpoint on the AI Gateway.

**Get API Key:** [https://portal.usestring.ai](https://portal.usestring.ai)

LiteLLM sends `POST https://request.usestring.ai/v1/search`. Set `STRING_API_KEY` or pass `api_key`. The key goes in the `Authorization: Bearer` header. See the [String search API reference](https://usestring.ai/docs/api-reference/search).

The default host is `https://request.usestring.ai`. Set `api_base` on the SDK call or the proxy search tool, or set `STRING_API_BASE`, to use a different host. `/v1/search` is appended once, so a base that already ends in `/v1` or `/v1/search` reaches the same route. The key in `STRING_API_KEY` is only sent to the default host or the `STRING_API_BASE` host, so a call that sets `api_base` to any other host must pass `api_key` too.

## LiteLLM Python SDK

```python showLineNumbers title="String Search"
import os
from litellm import search

os.environ["STRING_API_KEY"] = "..."

response = search(
    query="latest AI developments",
    search_provider="usestring",
    max_results=5
)
```

## LiteLLM AI Gateway

### 1. Setup config.yaml

```yaml showLineNumbers title="config.yaml"
model_list:
  - model_name: {{openai_large}}
    litellm_params:
      model: {{openai_large}}
      api_key: os.environ/OPENAI_API_KEY

search_tools:
  - search_tool_name: string-search
    litellm_params:
      search_provider: usestring
      api_key: os.environ/STRING_API_KEY
```

### 2. Start the proxy

```bash
litellm --config /path/to/config.yaml

# RUNNING on http://0.0.0.0:4000
```

### 3. Test the search endpoint

```bash showLineNumbers title="Test Request"
curl http://0.0.0.0:4000/v1/search/string-search \
  -H "Authorization: Bearer $LITELLM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "latest AI developments",
    "max_results": 5
  }'
```

## Parameters

| LiteLLM parameter | String request |
| --- | --- |
| `query` | `query`. A list of queries is joined with spaces |
| `max_results` | `searchCount`, from 1 to 300. More than one results page costs more, see [Cost](#cost) |
| `search_domain_filter` | `site:` operators added to `query`. A domain written with a leading `-` is excluded with `-site:` |
| `country` | `country`, the two-letter country code the search is made from |
| `max_tokens_per_page` | Not sent. String returns a short snippet for each result, not the page text |

Every other parameter goes to String as written, for example `engine`, `language`, `dateRange`, `sortBy`, `page`, `safeSearch`, `verbatim`, `location`, `searchType`, and `aiOverview`. A native `searchCount` is sent in place of `max_results`. String answers a field it does not know with a 400. The [String search API reference](https://usestring.ai/docs/api-reference/search) describes every field.

`engine` picks the results. It is `google` when omitted, and `brave` and `duckduckgo` are the other search engines. `google_ai_mode` returns Google's AI Mode answer in `aiMode` with an empty `results` list, and it rejects `searchCount`, so leave `max_results` unset with it. Most other fields, `dateRange` and `aiOverview` among them, only apply to `google`.

```python showLineNumbers title="String Search with String parameters"
import os
from litellm import search

os.environ["STRING_API_KEY"] = "..."

response = search(
    query="asyncio task groups",
    search_provider="usestring",
    max_results=20,
    search_domain_filter=["docs.python.org"],
    language="en",
    dateRange="year",
)
```

That call sends `searchCount` 20 and the query `(asyncio task groups) (site:docs.python.org)`, and String searches Google, its default engine.

## Response

Each String result becomes a LiteLLM result with `title`, `url`, `snippet`, and `date`. `date` comes from String's `timestamp` and is null when String has none. The other result fields, such as `position`, `rank`, `displayUrl`, and `source`, stay on the result, and the other response fields, such as `zeroResults`, `relatedSearches`, `peopleAlsoAsk`, and `paging`, stay on the response.

A Google result's `url` can be a String link that redirects to the page and works for 6 hours after the search. Opening it is free. Other Google results, and all Brave and DuckDuckGo results, carry the page's own URL. When Google linked a result through a redirect whose destination is not known, String returns the result without a URL, and `url` is an empty string.

```json title="String search response"
{
  "object": "search",
  "zeroResults": false,
  "relatedSearches": ["python asyncio example"],
  "paging": {"pages": 2, "complete": true, "stoppedBy": "search_count"},
  "results": [
    {
      "title": "A conceptual overview of asyncio",
      "url": "https://request.usestring.ai/v1/search/link/...",
      "snippet": "This guide seeks to help you build a sturdy mental model of how asyncio fundamentally works.",
      "date": null,
      "last_updated": null,
      "position": 1,
      "rank": 1,
      "displayUrl": "https://docs.python.org › howto › a-conceptual-overview...",
      "source": "Python documentation"
    }
  ]
}
```

### Domain filters in web search interception

[Web search interception](/docs/integrations/websearch_interception) keeps or drops each result by the domain in its `url`. When a Google result's `url` is a String link, that domain is String's, so an `allowed_domains` filter removes the result and a `blocked_domains` filter keeps it. Set `engine: brave` or `engine: duckduckgo` on a search tool that serves web searches with domain filters.

```yaml showLineNumbers title="config.yaml"
search_tools:
  - search_tool_name: string-search
    litellm_params:
      search_provider: usestring
      api_key: os.environ/STRING_API_KEY
      engine: brave
```

## Cost

LiteLLM prices String searches from the `usestring/search` entry in the [model cost map](/docs/proxy/model_cost_map). It holds the pay-as-you-go Starter rate in [String's pricing](https://usestring.ai/docs/get-started/pricing), $1.20 per 1,000 searches, so one search is $0.0012. Higher plans have lower rates.

String bills each Google results page that answers as one search. Without `max_results` the response is one page of about eight to ten results, billed as one search. With `max_results`, String fetches pages until it has that many results and reports the number of pages in the response's `paging.pages`, and LiteLLM prices the call as that many searches. Since a page holds eight to ten results, `max_results=10` can take two pages. `aiOverview: true` adds one search to the count.

To bill your own rate, set `input_cost_per_query` on the search tool as described in [Custom Per-Query Pricing](/docs/search#custom-per-query-pricing). LiteLLM multiplies that rate by the same number of searches. The same pricing applies to the SDK, every `/search` route on the proxy, and the web searches the proxy runs for [web search interception](/docs/integrations/websearch_interception).
