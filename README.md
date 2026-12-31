# kpradar/automation-templates

Drop-in n8n workflows and Clay HTTP API configs for pulling L2-verified B2B buyer-intent and competitor churn threads (`<5 replies`) from Reddit, Hacker News, Bluesky, and GitHub via [KPRadar](https://kpradar.com).

## Templates

| File | Target | Transport | Auth |
| :--- | :--- | :--- | :--- |
| `n8n_template_1_competitor_churn_slack.json` | n8n | `POST https://mcp.kpradar.com/mcp` (Streamable HTTP) | Optional (free 6 req/hr sandbox works without a key) |
| `n8n_template_2_rss_to_crm_webhook.json` | n8n | `GET https://kpradar.com/feeds/crm-churn.xml` (24h delayed RSS) | None |
| `clay_enrichment_recipe.json` | Clay HTTP API | `POST https://mcp.kpradar.com/mcp` (JSON-RPC 2.0) | Optional |

## Smoke Test (cURL)

Verify the endpoint before importing:

```bash
curl -sS https://mcp.kpradar.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"analyze_competitor_pain_points","arguments":{"competitor":"hubspot","limit":3}}}'
```

## Import into n8n

1. Open n8n and create a blank workflow.
2. Menu (`...`) -> **Import from File** -> select either `n8n_template_*.json`.
3. Replace the placeholder webhook URL in the final HTTP Request node.
4. *(Optional)* To switch Template 1 from sandbox samples to live real-time threads, grab a free Bearer key at `https://kpradar.com/app#mcp` and add header `Authorization: Bearer <KEY>` in `Fetch KPRadar Churn Signals`.

## Configure in Clay

1. Add an **HTTP API** enrichment column (`POST` -> `https://mcp.kpradar.com/mcp`).
2. Copy `headers` and `body` from `clay_enrichment_recipe.json` and bind `{{Company_Competitor_Name}}` to your competitor column.
3. Parse `result.content[0].text` and extract `evidence_threads` (authenticated) or `sample_signals` (sandbox).

## Links

- MCP Docs: https://kpradar.com/mcp-docs.html
- GitHub Action: https://github.com/kpradar/competitor-churn-action
- Public CRM Churn RSS: https://kpradar.com/feeds/crm-churn.xml
