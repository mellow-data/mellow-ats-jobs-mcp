<p align="center">
  <img src="assets/logo.png" alt="Mellow Data logo" width="84" height="84">
</p>

<h1 align="center">Mellow Multi-ATS Tech Jobs MCP</h1>

<p align="center">
  Daily-refreshed open engineering, AI, and SaaS job postings synced directly from public Greenhouse, Lever, Ashby, and SmartRecruiters boards with parsed USD salary bands and 50+ skill tags. Available over REST and Streamable HTTP MCP.
</p>

<p align="center">
  <a href="https://mellowdata.net/ats-jobs">Product Page</a> &middot;
  <a href="https://jobs.mellowdata.net/openapi.json">OpenAPI 3.1</a> &middot;
  <a href="https://jobs.mellowdata.net/.well-known/mcp/server-card.json">MCP Server Card</a> &middot;
  <a href="https://jobs.mellowdata.net/llms.txt">llms.txt</a>
</p>

---

## What Is Indexed

Query `GET https://jobs.mellowdata.net/v1/health` at any time for live counts.

- `18,800+` active open tech roles across `166` public Greenhouse, Lever, Ashby, and SmartRecruiters company boards.
- `11,800+` roles with parsed USD salary min/max bands and `3,600+` remote-eligible listings.
- Normalized department, seniority, work mode, country hint, and `50+` technical skill tags refreshed daily.

---

## Remote MCP Setup

The server runs over Streamable HTTP (`POST` JSON-RPC 2.0) at:

```text
https://jobs.mellowdata.net/mcp
```

MCP discovery (`initialize`, `notifications/initialized`, `tools/list`) is public. Invoking tools (`tools/call`) requires an API key passed in `X-API-Key` or `Authorization: Bearer <key>`.

### Claude Desktop & Cursor

```json
{
  "mcpServers": {
    "mellow-ats-jobs": {
      "type": "http",
      "url": "https://jobs.mellowdata.net/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

### VS Code

```json
{
  "servers": {
    "mellow-ats-jobs": {
      "type": "http",
      "url": "https://jobs.mellowdata.net/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

---

## REST Quickstart

Check live role counts (public, no key required):

```bash
curl -s "https://jobs.mellowdata.net/v1/health"
```

Filter remote Rust roles with posted USD salary bands:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" \
  "https://jobs.mellowdata.net/v1/jobs?skill=rust&remote_only=true&min_salary_usd=150000&limit=10"
```

List indexed company boards:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" \
  "https://jobs.mellowdata.net/v1/companies?limit=25"
```

---

## Direct Access & Related Servers

- Product Page & Direct Checkout ($29/mo Pro, $49/mo Growth, $39 CSV Snapshot): [mellowdata.net/ats-jobs](https://mellowdata.net/ats-jobs)
- Sample Dataset & Automation Templates: [mellow-data/multi-ats-tech-jobs-dataset-sample](https://github.com/mellow-data/multi-ats-tech-jobs-dataset-sample)
- Marketplaces: [API.market](https://api.market/store/mellow-data/mellow-ats-jobs) | [RapidAPI](https://rapidapi.com/ealncat/api/multi-ats-tech-jobs-api) | [Apify Store](https://apify.com/mellowbot/multi-ats-tech-jobs-api)
- All Mellow Data APIs: [mellowdata.net](https://mellowdata.net)
- Support: `hello@mellowdata.net`

## License

MIT. See [LICENSE](LICENSE).
