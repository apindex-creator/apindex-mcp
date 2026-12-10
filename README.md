# Apindex MCP Server

**Endpoint (remote, Streamable HTTP):** `https://getapindex.com/mcp`
**Website:** https://getapindex.com/

Apindex is a remote [Model Context Protocol](https://modelcontextprotocol.io/) server for structured public data:

- **Job postings** taken directly from employer career pages (Spain, EU and other regions), not from LinkedIn or Indeed.
- **Public tenders and contract awards** from official procurement portals.
- **Official economic calendar, central bank rates, indicators, yield curves and FX reference rates.**

Nothing to install: point your MCP client at the URL above.

## Add it to your client

### Cursor, VS Code and other clients that read `mcp.json`

Free tools only:

```json
{
  "mcpServers": {
    "apindex": {
      "url": "https://getapindex.com/mcp"
    }
  }
}
```

Free and full (paid) data, with your own Apify API token:

```json
{
  "mcpServers": {
    "apindex": {
      "url": "https://getapindex.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http apindex https://getapindex.com/mcp
```

With your Apify token:

```bash
claude mcp add --transport http apindex https://getapindex.com/mcp --header "Authorization: Bearer <YOUR_APIFY_TOKEN>"
```

### Claude.ai / ChatGPT

Add `https://getapindex.com/mcp` as a custom connector under Settings → Connectors.

### Quick check

```bash
curl -X POST https://getapindex.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## Tools

### FREE PREVIEW (no token needed)

| Tool | What it does |
| --- | --- |
| `apindex_list_datasets` | Lists the Apindex datasets with price per record, record-count summary and data cut-off. Start here. |
| `apindex_describe_dataset` | Input filters, typed output fields, pricing, freshness rules and copy-paste examples for one dataset. |
| `apindex_sample_rows` | Rows from the free public samples (job postings and official economic calendar), paginated. |
| `apindex_list_samples` | Lists the free public samples with row counts, data date and download/REST URLs. |
| `apindex_get_sample` | Rows from one free public sample (max 50 rows per call), with an optional text filter. |

### FULL DATA (paid, with your own Apify token)

| Tool | What it does |
| --- | --- |
| `apindex_count_jobs` | Counts matching job postings without downloading rows. |
| `apindex_search_jobs` | Fetches job postings from employer career pages with your filters. |
| `apindex_count_tenders` | Counts matching public tenders and contract awards. |
| `apindex_search_tenders` | Fetches public tenders and contract awards from official procurement portals. |
| `apindex_count_calendar` | Counts matching official economic calendar events, rates and indicators. |
| `apindex_search_calendar` | Fetches official economic calendar events, central bank rates, yield curves and FX reference rates. |
| `apindex_get_run` | Checks a run started by a search/count tool that did not finish in time. |
| `apindex_get_rows` | Pages through the rows a finished run already fetched. |

Paid records are billed to your own Apify account. The first 10 records of every run are free. Without an Apify token, paid tools return an `access_required` message with the links to buy access.

## Examples

See [examples/EXAMPLES.md](examples/EXAMPLES.md): free previews, job postings in Madrid, public tenders published this week, and upcoming official economic releases.

## Main datasets on Apify

- Job postings: [Spain / EU and all sources](https://apify.com/apindex/ofertas-empleo-espana-ue) · [Global ATS jobs](https://apify.com/apindex/global-ats-jobs-api) · [USA](https://apify.com/apindex/usa-jobs-api) · [UK](https://apify.com/apindex/uk-jobs-api) · [Spain](https://apify.com/apindex/spain-jobs-api) · [LatAm](https://apify.com/apindex/latam-jobs-api) · [Greenhouse](https://apify.com/apindex/greenhouse-jobs-api) · [Lever](https://apify.com/apindex/lever-jobs-api) · [Ashby](https://apify.com/apindex/ashby-jobs-api) · [JazzHR](https://apify.com/apindex/jazzhr-jobs-api) · [ATS job board scraper](https://apify.com/apindex/ats-job-board-scraper)
- Public tenders and contract awards: [all sources](https://apify.com/apindex/public-tenders-contracts-api) · [EU TED](https://apify.com/apindex/eu-ted-tenders-api) · [EU TED live search](https://apify.com/apindex/ted-tenders-search) · [Spain](https://apify.com/apindex/spain-public-tenders-api) · [Catalonia (PSCP)](https://apify.com/apindex/catalonia-public-tenders-api) · [UK Find a Tender](https://apify.com/apindex/uk-find-a-tender-api) · [US federal awards](https://apify.com/apindex/us-federal-contract-awards-api) · [Australia AusTender](https://apify.com/apindex/australia-austender-contracts-api) · [Latin America (Brazil + Colombia)](https://apify.com/apindex/latin-america-public-tenders-api) · [Brazil PNCP](https://apify.com/apindex/brazil-pncp-licitacoes-api) · [Colombia SECOP II](https://apify.com/apindex/colombia-secop-contracts-api)
- [Official economic calendar and rates](https://apify.com/apindex/official-economic-calendar-rates)
- Company records: [LEI company search (GLEIF)](https://apify.com/apindex/lei-company-search) · [France company registry (BODACC + SIREN)](https://apify.com/apindex/france-company-registry-api) · [Norway company registry (Enhetsregisteret)](https://apify.com/apindex/norway-company-registry-api)
- All Apindex actors: https://apify.com/apindex

## Other ways to get the data

- Apify: https://apify.com/apindex
- Gumroad (downloadable files): https://apindex.gumroad.com
- Official MCP Registry: `com.getapindex/apindex`
- Glama connector: https://glama.ai/mcp/connectors/com.getapindex/apindex

## License

This README and the documentation in this repository are released under the [MIT License](LICENSE).
