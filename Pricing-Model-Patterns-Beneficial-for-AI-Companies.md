AI companies face a billing challenge that traditional SaaS never had to solve. A single API call to an LLM can cost fractions of a cent or several dollars depending on the model, the token count, and the prompt complexity. Voice AI platforms bill by the minute. Image generation services charge per render. The old "pick a tier and pay monthly" approach simply does not map to how AI products are consumed.  
This guide walks through the most common [AI billing patterns](https://flexprice.io/blog/credit-based-pricing-vs-usage-based-pricing) used in production today, explains when each one fits, and shows how to implement every pattern in Flexprice with working API calls sourced directly from the Flexprice documentation and API reference.

## 1\. Per-Token Billing (LLM APIs)

Per-token billing is the standard for large language model providers. Every request generates a measurable number of input and output tokens, and the customer pays based on that volume. OpenAI, Anthropic, and Cohere all use variations of this model.  
The core idea is straightforward: ingest a usage event for every API call, attach the token count as a property, and let a meter aggregate the total.

### Setting Up the Meter

In Flexprice, a meter defines how raw events get aggregated into billable quantities. For token billing, you create a feature with an inline meter that sums the total\_tokens property from each event:  
```bash
curl \-X POST https://us.api.flexprice.io/v1/features \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "name": "LLM Token Usage",  
    "type": "metered",  
    "lookup\_key": "llm\_tokens",  
    "meter": {  
      "name": "Token Counter",  
      "event\_name": "llm\_api\_call",  
      "aggregation": {  
        "type": "SUM",  
        "field": "total\_tokens"  
      },  
      "reset\_usage": "BILLING\_PERIOD"  
    },  
    "unit\_singular": "token",  
    "unit\_plural": "tokens"  
  }'
```

The aggregation.type of SUM tells Flexprice to add up the value of total\_tokens across all events in the billing period. When the period resets, the counter goes back to zero.

### Ingesting Token Events

Every time a customer makes an LLM call, your backend sends an event to Flexprice:

```bash
curl \-X POST https://us.api.flexprice.io/v1/events \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "event\_name": "llm\_api\_call",  
    "external\_customer\_id": "customer\_456",  
    "properties": {  
      "total\_tokens": "1500",  
      "model": "gpt-4o"  
    }  
  }'
```
The API returns HTTP 202, meaning the event is accepted for asynchronous processing. This design keeps ingestion fast and decoupled from billing computation.

### Pricing with Tiers

Most LLM providers use volume-based tiers so that high-usage customers get better rates. In Flexprice, you attach a tiered price to the plan:  
```bash
curl \-X POST https://us.api.flexprice.io/v1/prices \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "type": "USAGE",  
    "billing\_model": "TIERED",  
    "billing\_period": "MONTHLY",  
    "billing\_cadence": "RECURRING",  
    "invoice\_cadence": "ARREAR",  
    "currency": "usd",  
    "tier\_mode": "VOLUME",  
    "tiers": \[  
      {"up\_to": 1000000, "unit\_amount": "0.00003", "flat\_amount": "0"},  
      {"up\_to": 10000000, "unit\_amount": "0.000015", "flat\_amount": "0"},  
      {"up\_to": null, "unit\_amount": "0.000010", "flat\_amount": "0"}  
    \],  
    "entity\_id": "PLAN\_ID",  
    "entity\_type": "PLAN",  
    "meter\_id": "METER\_ID",  
    "price\_unit\_type": "FIAT"  
  }'
```
With tier\_mode set to VOLUME, all units in a billing cycle fall into whichever tier the total quantity reaches. Tier boundaries in Flexprice are inclusive, so a quantity matching the up\_to value belongs to that tier.

## 2\. Per-Minute Billing (Voice AI)

Voice AI platforms like Vapi, Bland, and Retell charge by the minute. Each conversation has a measurable duration, and the billing unit is the number of minutes consumed.  
The setup follows the same pattern as token billing, but the meter aggregates duration\_minutes instead of tokens: 
```bash 
curl \-X POST https://us.api.flexprice.io/v1/features \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "name": "Voice Minutes",  
    "type": "metered",  
    "lookup\_key": "voice\_minutes",  
    "meter": {  
      "name": "Minute Counter",  
      "event\_name": "voice\_call",  
      "aggregation": {  
        "type": "SUM",  
        "field": "duration\_minutes"  
      },  
      "reset\_usage": "BILLING\_PERIOD"  
    },  
    "unit\_singular": "minute",  
    "unit\_plural": "minutes"  
  }'
```
For voice AI, package-based pricing often works well. Instead of charging per individual minute, you sell blocks of minutes at a fixed rate:  
```bash
curl \-X POST https://us.api.flexprice.io/v1/prices \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "type": "USAGE",  
    "billing\_model": "PACKAGE",  
    "billing\_period": "MONTHLY",  
    "billing\_cadence": "RECURRING",  
    "invoice\_cadence": "ARREAR",  
    "currency": "usd",  
    "amount": "5.00",  
    "transform\_quantity": {  
      "divide\_by": 100,  
      "round": "up"  
    },  
    "entity\_id": "PLAN\_ID",  
    "entity\_type": "PLAN",  
    "meter\_id": "METER\_ID",  
    "price\_unit\_type": "FIAT"  
  }'
  ```

This charges $5.00 for every block of 100 minutes. If a customer uses 250 minutes, the round: "up" setting means they pay for 3 blocks ($15.00).

## 3\. Per-Request Billing (API Platforms)

API platforms that serve embeddings, image generation, or search often charge per request regardless of payload size. The aggregation here is a simple COUNT of events:  
```bash
curl \-X POST https://us.api.flexprice.io/v1/features \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "name": "API Requests",  
    "type": "metered",  
    "lookup\_key": "api\_requests",  
    "meter": {  
      "name": "Request Counter",  
      "event\_name": "api\_request",  
      "aggregation": {  
        "type": "COUNT"  
      },  
      "reset\_usage": "BILLING\_PERIOD"  
    },  
    "unit\_singular": "request",  
    "unit\_plural": "requests"  
  }'
```
With COUNT, Flexprice simply tallies the number of events. No field parameter is needed because you are counting occurrences, not summing a property value.  
You can then attach a FLAT\_FEE usage price for straightforward per-request pricing, or use TIERED with SLAB mode if you want different rates at different volume bands. In SLAB mode (as opposed to VOLUME), each tier prices only the units that fall within its range.  
Flexprice also supports filters on meters, which means you can route different types of requests to different pricing tiers from a single event stream. For example, if your API serves both standard and premium endpoints, you can add a filter on the endpoint\_type property so that each endpoint class gets metered and priced independently. This avoids the need to create separate event names for each billing dimension.

## 4\. Hybrid: Subscription \+ Usage Overages

The hybrid model is the fastest-growing pricing pattern in AI. According to industry data, 46% of AI and SaaS companies now combine a fixed subscription fee with variable usage charges. Customers pay a predictable base price and then pay for consumption beyond their included allowance.  
In Flexprice, you build this by creating a plan with two prices: one fixed and one usage-based.  
First, create the plan:  
```bash
curl \-X POST https://us.api.flexprice.io/v1/plans \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "name": "Pro Plan",  
    "description": "Includes 500,000 tokens per month with overage billing",  
    "lookup\_key": "pro-plan"  
  }'
```
Then attach a fixed monthly fee billed in advance:  
```bash
curl \-X POST https://us.api.flexprice.io/v1/prices \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "type": "FIXED",  
    "billing\_model": "FLAT\_FEE",  
    "billing\_period": "MONTHLY",  
    "billing\_cadence": "RECURRING",  
    "invoice\_cadence": "ADVANCE",  
    "currency": "usd",  
    "amount": "99.00",  
    "entity\_id": "PLAN\_ID",  
    "entity\_type": "PLAN",  
    "price\_unit\_type": "FIAT"  
  }'
```
And attach a usage-based overage price billed in arrears:  
```bash
curl \-X POST https://us.api.flexprice.io/v1/prices \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "type": "USAGE",  
    "billing\_model": "FLAT\_FEE",  
    "billing\_period": "MONTHLY",  
    "billing\_cadence": "RECURRING",  
    "invoice\_cadence": "ARREAR",  
    "currency": "usd",  
    "amount": "0.00002",  
    "entity\_id": "PLAN\_ID",  
    "entity\_type": "PLAN",  
    "meter\_id": "METER\_ID",  
    "price\_unit\_type": "FIAT"  
  }'
```
The fixed fee gets invoiced when the billing period starts (ADVANCE), and the usage overage gets invoiced when the period ends (ARREAR). Flexprice handles both cadences on a single subscription.

### Creating the Subscription

Once the plan and prices are configured, subscribe a customer:  
```bash
curl \-X POST https://us.api.flexprice.io/v1/subscriptions \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "plan\_id": "PLAN\_ID",  
    "customer\_id": "CUSTOMER\_ID",  
    "billing\_cadence": "RECURRING",  
    "billing\_period": "MONTHLY",  
    "currency": "usd"  
  }'
```
Flexprice supports subscription states including active, paused, cancelled, trialing, and draft. You can pause and resume subscriptions, handle mid-cycle plan changes with proration, and manage multiple active subscriptions per customer.

## 5\. Credit-Based Prepaid Model

Some AI companies prefer to sell credits upfront. Customers purchase a credit balance, and each API call deducts from that balance. This model works well for platforms that want predictable revenue while still supporting variable consumption.  
Flexprice handles this through its wallet system. Each customer gets one active wallet per currency, and you issue credit grants against it. The wallet maintains a 1:1 credit-to-currency ratio, so 100 credits equals $1.00 (or whatever currency the wallet uses). Credits are deducted automatically as usage events flow in and invoices are computed.  
Key capabilities of the Flexprice wallet system include credit grants with configurable cadence (one-time or recurring), expiration policies on grants (never, duration-based, or billing-cycle-based), auto top-up when the balance falls below a threshold, and full transaction history for audit trails. When auto top-up triggers, credits can be added directly to the wallet balance or invoiced for payment first.  
For enterprise deals, the credit model is especially powerful when combined with commitment-based billing. You can set a minimum committed spend, issue credits equal to that commitment, and configure overage factors for usage that exceeds the prepaid balance. Flexprice handles true-up fees at the end of the billing period automatically.  
For a deep dive into this pattern, see the [Credit-Based Billing](https://github.com/flexprice/flexprice/wiki/Credit%E2%80%90Based-Billing:-Implementation-Guide) wiki page.

## Which Model Fits Which Business?

| Pattern | Best For | Revenue Profile | Implementation Complexity |
| :---- | :---- | :---- | :---- |
| Per-Token | LLM APIs, text generation | Variable, scales with adoption | Medium (requires token tracking) |
| Per-Minute | Voice AI, telephony, transcription | Variable, predictable per-call cost | Low (simple duration tracking) |
| Per-Request | Embeddings, search, image APIs | Variable, high-volume | Low (count-based metering) |
| Hybrid | Mid-market SaaS, AI platforms | Predictable base \+ variable upside | Medium (two price types per plan) |
| Credit-Based | Enterprise AI, multi-model platforms | Predictable (prepaid), committed | Higher (wallet \+ grant management) |

The choice depends on how your customers consume your product, how predictable you want revenue to be, and how much flexibility your sales team needs during negotiations.  
Flexprice supports all five patterns through the same set of primitives: events, meters, features, plans, prices, and subscriptions. You can start with one model and evolve to another without rebuilding your billing infrastructure.  
For more on the architecture behind usage-based billing at scale, see the [Usage-Based Billing Architecture Guide](https://github.com/flexprice/flexprice/wiki/Usage%E2%80%90Based-Billing-Architecture-Guide).  
See our full suite of [AI billing solutions](https://flexprice.io/solutions/voice-ai) to explore how Flexprice handles each of these patterns in production.  