[Gsc Data Analyzer](https://apify.com/alizarin_refrigerator-owner/gsc-data-analyzer?fpr=data)

# Google Search Console Data Analyzer with AI Insights

Analyze GSC data to identify keyword opportunities, CTR optimization, page performance issues, and get AI-powered recommendations for improving search visibility.

**BYOK (Bring Your Own Key)** -- you provide your own API credentials.

---

## Before You Start

This actor requires your own API credentials to fetch real data.

**Where to get your key:** Your Anthropic API key for enhanced AI analysis. Without key, uses rule-based recommendations.

You can test with **Demo Mode** first (free, no key needed) to see the output format before committing.

---

## Quick Start

### Test with Demo Mode (free, no API key needed)

```
{
  "demoMode": true,
  "siteUrl": "https://example.com"
}
```

### Run with real data

```
{
  "demoMode": false,
  "siteUrl": "https://example.com",
  "dateRange": "last28days",
  "analysisType": "comprehensive",
  "minImpressions": 100,
  "minClicks": 0,
  "targetPosition": 3,
  "includeAIInsights": true,
  "anthropicApiKey": "YOUR_API_KEY_HERE"
}
```

---

## Input Parameters

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `demoMode` | boolean | `true` | No | Run with sample GSC data to test the actor (free, no API calls) |
| `gscData` | string | - | No | Paste your Google Search Console data as JSON. Can be exported from GSC or provided via API. |
| `siteUrl` | string | - | No | Your website URL for context in AI recommendations |
| `dateRange` | string | `"last28days"` | No | Date range for analysis |
| `analysisType` | string | `"comprehensive"` | No | Focus of the analysis |
| `minImpressions` | integer | `100` | No | Filter queries with at least this many impressions |
| `minClicks` | integer | `0` | No | Filter queries with at least this many clicks |
| `targetPosition` | number | `3` | No | Target average position for optimization recommendations |
| `includeAIInsights` | boolean | `true` | No | Generate AI-powered analysis and recommendations |
| `anthropicApiKey` | string | - | Yes* | Your Anthropic API key for enhanced AI analysis. Without key, uses rule-based recommendations. |
| `webhookUrl` | string | - | No | URL to receive results when analysis completes (Zapier, Make, n8n) |

*Required when Demo Mode is off.

---

## Pricing

This actor uses **pay-per-event** billing:

| Event | Description | Price |
| --- | --- | --- |
| GSC Analysis | Complete Search Console analysis including keyword performance, CTR optimization opportunities, and page-level insights | $0.08 |
| Keyword Opportunity | Identify individual keyword opportunities with position, impressions, and optimization recommendations | $0.01 |

**Demo mode is free** -- no charges for sample data.

---

## Troubleshooting

### "API key is required"

You have Demo Mode turned **off** but didn't provide an API key. Either:

- Turn Demo Mode **on** to test with sample data
- Add your API key in the input

### "API error 403" or "Unauthorized"

Your API key is invalid, expired, or doesn't have access to this specific API endpoint. Double-check your key and account permissions.

### "API error 429" or "Rate limit"

Too many requests. Wait a minute and try again, or reduce the number of items per run.

### No results or empty dataset

Check the run log for error messages. Common causes:

- Invalid input format (check the examples above)
- API key without proper permissions
- The target data doesn't exist or is too small to track

### How do I test without an API key?

Enable **Demo Mode** in the input. This returns realistic sample data so you can verify the output format works for your workflow.

---

**Built by John Rippy | [Actor Arsenal](https://actorarsenal.com)**