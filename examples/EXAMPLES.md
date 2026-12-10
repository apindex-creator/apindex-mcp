# Apindex MCP server: usage examples

Endpoint: `https://getapindex.com/mcp` (remote, Streamable HTTP). See the [main README](../README.md) for client setup.

- Examples 1 and 2 use **free** tools (no token needed).
- Examples 3 and 4 use **paid** tools. They need your own Apify API token, sent as `Authorization: Bearer <YOUR_APIFY_TOKEN>`. The first 10 records of every run are free. Use `limit` to cap how many records a run fetches and bills.

Each example shows a prompt you can give your assistant and the tool call it maps to.

## 1. Free: preview job postings in Spain (no token)

**Prompt:** "Show me 5 free sample job postings from Spain."

```json
{
  "name": "apindex_get_sample",
  "arguments": {
    "sample": "jobs_spain",
    "limit": 5
  }
}
```

Other free samples: `jobs_uk`, `jobs_us`, `jobs_latam`, `calendar`. List them with `apindex_list_samples`.

## 2. Free: discover the datasets and their fields (no token)

**Prompt:** "Which Apindex datasets are there, and what filters does the Spain jobs dataset accept?"

```json
{ "name": "apindex_list_datasets", "arguments": {} }
```

```json
{
  "name": "apindex_describe_dataset",
  "arguments": { "dataset": "spain-jobs-api" }
}
```

## 3. Paid: data analyst jobs in Madrid (count first, then fetch)

**Prompt:** "How many open data analyst jobs are there in Madrid? Then show me 10 of them."

Step 1, count without downloading rows:

```json
{
  "name": "apindex_count_jobs",
  "arguments": {
    "dataset": "spain-jobs-api",
    "cities": ["Madrid"],
    "keywords": ["data analyst"]
  }
}
```

Step 2, fetch the rows:

```json
{
  "name": "apindex_search_jobs",
  "arguments": {
    "dataset": "spain-jobs-api",
    "cities": ["Madrid"],
    "keywords": ["data analyst"],
    "limit": 10,
    "page_size": 10
  }
}
```

For jobs across Spain and the EU, use `"dataset": "ofertas-empleo-espana-ue"`.

## 4. Paid: public tenders published this week in Spain, and upcoming economic releases

**Prompt:** "List public tenders published in the last 7 days in Spain that are still open."

```json
{
  "name": "apindex_search_tenders",
  "arguments": {
    "dataset": "spain-public-tenders-api",
    "published_last_days": 7,
    "only_open": true,
    "limit": 10
  }
}
```

**Prompt:** "What official economic data and central bank events are scheduled for the euro area and the US in the next 7 days? Show times in Madrid time."

```json
{
  "name": "apindex_search_calendar",
  "arguments": {
    "dataset": "official-economic-calendar-rates",
    "kind": "calendar",
    "countries": ["EA", "US"],
    "timezone": "Europe/Madrid",
    "limit": 20
  }
}
```

If a run does not finish within `wait_seconds`, the tool returns a run id. Check it with `apindex_get_run`, then page through the rows with `apindex_get_rows`.
