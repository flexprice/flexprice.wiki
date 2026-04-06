This guide gets you from zero to metered billing with Flexprice in under five minutes. By the end, you'll have a billable metric defined, your first usage event ingested, and real-time metered data visible in the dashboard. No infrastructure to provision, just code.

## Prerequisites

- A Flexprice account ([sign up free](https://flexprice.io))
- Your API key (grab it from **Settings → API Keys** in the dashboard)
- A terminal with `curl`, or your preferred language runtime (Node.js, Python, or Go)

**Base URLs:** US region: `https://us.api.flexprice.io/v1` · India region: `https://api.cloud.flexprice.io/v1`. All examples below use the US endpoint.

## Step 1: Install the Flexprice SDK

Pick your language. The SDK wraps the REST API with typed clients and built-in error handling.

**Node.js / TypeScript:**

```bash
npm install @flexprice/sdk
```

```typescript
import { FlexPrice } from "@flexprice/sdk";

const flexPrice = new FlexPrice({
  serverURL: "https://us.api.flexprice.io/v1",
  apiKeyAuth: process.env.FLEXPRICE_API_KEY,
});
```

**Python:**

```bash
pip install flexprice
```

```python
from flexprice import Flexprice

flexprice = Flexprice(
    server_url="https://us.api.flexprice.io/v1",
    api_key_auth=os.environ["FLEXPRICE_API_KEY"],
)
```

**Go:**

```bash
go get github.com/flexprice/flexprice-go/v2
```

```go
import "github.com/flexprice/flexprice-go/v2"

client := flexprice.New(
    os.Getenv("FLEXPRICE_API_HOST"), // e.g. "https://us.api.flexprice.io/v1"
    flexprice.WithSecurity(os.Getenv("FLEXPRICE_API_KEY")),
)
```

If you'd rather hit the API directly, every example below has a `curl` equivalent.

## Step 2: Define Your Billable Metric

A billable metric tells Flexprice what to measure and how to aggregate it. You configure this once, and then every matching event is automatically metered against it.

In the Flexprice dashboard, go to **Product Catalog → Features → Add Feature** and set the type to **Metered**. Configure:

| Field | Value | Notes |
|---|---|---|
| Feature Name | API Requests | Human-readable label |
| Event Name | `api.request` | Immutable. Must match your event payloads exactly (case-sensitive) |
| Aggregation | `SUM` | Options: `COUNT`, `SUM`, `AVERAGE`, `MAX`, `COUNT_UNIQUE`, `LATEST`, `SUM_WITH_MULTIPLIER`, `WEIGHTED_SUM` |
| Aggregation Field | `tokens` | The property key in your event's `properties` object |
| Usage Reset | Periodic | Resets each billing cycle. Use "Cumulative" for running totals |

Flexprice supports eight aggregation types:

- **COUNT:** how many events occurred (no property needed)
- **SUM:** total of a numeric property (e.g., tokens consumed)
- **AVERAGE:** mean value across events
- **MAX:** peak value in the period, supports bucketing (useful for concurrent connections)
- **COUNT_UNIQUE:** distinct values of a property (e.g., unique users)
- **LATEST:** retrieves the most recent value transmitted for a property
- **SUM with Multiplier:** sum with a configurable rate multiplier applied
- **Weighted Sum:** time-weighted aggregation for capacity-based billing

You can also add **event filters** to scope the metric. For example, only count events where `properties.model = "gpt-4"` or `properties.region = "us-east-1"`. This lets you create separate billable metrics for different product dimensions from the same event stream.

Once saved, Flexprice assigns a **Feature ID**. You don't need this ID for event ingestion. The `event_name` string is the link between your events and the metric.

## Step 3: Send Your First Usage Event

Now emit an event from your application. This is the core integration point: a single HTTP POST per billable action.

**curl:**

```bash
curl -X POST https://us.api.flexprice.io/v1/events \
  -H "Content-Type: application/json" \
  -H "x-api-key: $FLEXPRICE_API_KEY" \
  -d '{
    "event_name": "api.request",
    "external_customer_id": "cust_8xk29f",
    "properties": {
      "tokens": 1500,
      "model": "gpt-4"
    }
  }'
```

**Node.js / TypeScript (SDK):**

```typescript
const result = await flexPrice.events.ingestEvent({
  eventName: "api.request",
  externalCustomerId: "cust_8xk29f",
  properties: { tokens: 1500, model: "gpt-4" },
  source: "api",
});
console.log("Event transmitted:", result);
```

**Python (SDK):**

```python
from flexprice import Flexprice

with Flexprice(
    server_url="https://us.api.flexprice.io/v1",
    api_key_auth=os.environ["FLEXPRICE_API_KEY"],
) as flexprice:
    flexprice.events.ingest_event(request={
        "event_name": "api.request",
        "external_customer_id": "cust_8xk29f",
        "properties": {"tokens": 1500, "model": "gpt-4"},
        "source": "api",
    })
```

**Go (SDK):**

```go
import (
    "github.com/flexprice/flexprice-go/v2"
    "github.com/flexprice/flexprice-go/v2/models/types"
)

req := types.DtoIngestEventRequest{
    EventName:          "api.request",
    ExternalCustomerID: "cust_8xk29f",
    Properties:         map[string]string{"tokens": "1500", "model": "gpt-4"},
    Source:             "api",
}

resp, err := client.Events.IngestEvent(ctx, req)
if err != nil {
    log.Fatalf("IngestEvent: %v", err)
}
fmt.Println("Event transmitted, status:", resp.RawResponse.StatusCode)
```

The API returns `202 Accepted`. The event is queued for async processing via Kafka and lands in ClickHouse within seconds.

For high-throughput workloads, batch events using the bulk endpoint:

```bash
curl -X POST https://us.api.flexprice.io/v1/events/bulk \
  -H "Content-Type: application/json" \
  -H "x-api-key: $FLEXPRICE_API_KEY" \
  -d '{
    "events": [
      {"event_name": "api.request", "external_customer_id": "cust_8xk29f", "properties": {"tokens": 500}},
      {"event_name": "api.request", "external_customer_id": "cust_8xk29f", "properties": {"tokens": 2200}},
      {"event_name": "api.request", "external_customer_id": "cust_3mz77a", "properties": {"tokens": 800}}
    ]
  }'
```

Up to 1,000 events per bulk request. Rate limits: 1,000 single events/min, 100 bulk requests/min.

> **Tip:** Include an `event_id` field as a unique identifier for each event. This provides traceability when debugging and helps correlate events across your systems.

## Step 4: View Metered Data in the Dashboard

Head to your Flexprice dashboard. Within seconds of ingestion, your events appear in:

- **Event Debugger** (under Usage Tracking): a raw event log showing every ingested event with full payloads. Use this to verify `event_name` matches your metric and `properties` contain the expected fields.
- **Usage Tracking:** view metered usage data over time, broken down by customer and feature.

You can also query usage programmatically:

```bash
curl -X POST https://us.api.flexprice.io/v1/events/analytics \
  -H "Content-Type: application/json" \
  -H "x-api-key: $FLEXPRICE_API_KEY" \
  -d '{
    "external_customer_id": "cust_8xk29f"
  }'
```

This returns the aggregated metric value with cost breakdown for the current billing period, including `total_cost`, per-feature usage items, and `currency`. This is exactly what will appear on the customer's invoice.

## Step 5: Set Up Alerts and Thresholds

Usage-based billing without guardrails leads to bill shock for your customers and for your cost of goods sold. Flexprice lets you configure wallet balance alerts with three severity tiers:

- **Info:** early informational notification at a defined balance threshold
- **Warning:** caution level before credits run critically low
- **Critical / In Alarm:** immediate action required, credits nearly exhausted

Configure alerts at the wallet level: **Billing → Customers → [Customer] → Wallet tab → three-dot menu (⋮) → Alert Settings**. Or set them via the API using the `alert_settings` object when creating a wallet.

Each severity tier has an independent balance threshold (an absolute amount in wallet currency, not a percentage). Alerts fire as webhooks (event type `feature.wallet_balance.alert`) when the wallet's alert state transitions (e.g., `ok → warning → in_alarm`), so you can pipe them into Slack, PagerDuty, or your own notification service.

For entitlement enforcement, Flexprice can **hard-cap** usage at a threshold, blocking API access when the customer's allocation is exhausted. Alternatively, it can **soft-cap** usage, allowing overage that gets billed at a defined rate.

## What Happens Under the Hood

Here's the event lifecycle in Flexprice's architecture:

```
Your App → POST /v1/events → API Service → Kafka → Worker Service → ClickHouse
                                                                         ↓
                                                                  Aggregated Metrics
                                                                         ↓
                                                                  Temporal Workflows
                                                                         ↓
                                                              Invoice Line Items → Customer Invoice
```

Your event goes through Kafka for reliable async processing, gets stored in ClickHouse for fast aggregation, and Temporal workflows orchestrate the billing cycle by pulling aggregated metrics, applying pricing rules, and generating invoices automatically.

The entire pipeline is designed for exactly-once billing semantics: events may be delivered more than once (at-least-once from Kafka), but aggregation and rating produce correct results through idempotent processing.

## Next Steps

You've got metering working. Here's where to go from here:

- **[API Reference](https://docs.flexprice.io):** full endpoint documentation
- **[Event Ingestion Docs](https://docs.flexprice.io):** advanced topics including validation, monitoring, and troubleshooting

See the full metering docs at [docs.flexprice.io](https://docs.flexprice.io).
