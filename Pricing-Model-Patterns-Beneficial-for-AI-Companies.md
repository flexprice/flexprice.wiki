<html>
<body>
<!--StartFragment--><html><head></head><body>
<p>AI companies face a billing challenge that traditional SaaS never had to solve. A single API call to an LLM can cost fractions of a cent or several dollars depending on the model, the token count, and the prompt complexity. Voice AI platforms bill by the minute. Image generation services charge per render. The old "pick a tier and pay monthly" approach simply does not map to how AI products are consumed.</p>
<p>This guide walks through the [most common pricing patterns] (https://flexprice.io/blog/credit-based-pricing-vs-usage-based-pricing)used in production today, explains when each one fits, and shows how to implement every pattern in Flexprice with working API calls sourced directly from the Flexprice documentation and API reference.</p>
<h2>1. Per-Token Billing (LLM APIs)</h2>
<p>Per-token billing is the standard for large language model providers. Every request generates a measurable number of input and output tokens, and the customer pays based on that volume. OpenAI, Anthropic, and Cohere all use variations of this model.</p>
<p>The core idea is straightforward: ingest a usage event for every API call, attach the token count as a property, and let a meter aggregate the total.</p>
<h3>Setting Up the Meter</h3>
<p>In Flexprice, a meter defines how raw events get aggregated into billable quantities. For token billing, you create a feature with an inline meter that sums the <code>total_tokens</code> property from each event:</p>
<pre><code class="language-bash">curl -X POST https://us.api.flexprice.io/v1/features \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "LLM Token Usage",
    "type": "metered",
    "lookup_key": "llm_tokens",
    "meter": {
      "name": "Token Counter",
      "event_name": "llm_api_call",
      "aggregation": {
        "type": "SUM",
        "field": "total_tokens"
      },
      "reset_usage": "BILLING_PERIOD"
    },
    "unit_singular": "token",
    "unit_plural": "tokens"
  }'
</code></pre>
<p>The <code>aggregation.type</code> of <code>SUM</code> tells Flexprice to add up the value of <code>total_tokens</code> across all events in the billing period. When the period resets, the counter goes back to zero.</p>
<h3>Ingesting Token Events</h3>
<p>Every time a customer makes an LLM call, your backend sends an event to Flexprice:</p>
<pre><code class="language-bash">curl -X POST https://us.api.flexprice.io/v1/events \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "event_name": "llm_api_call",
    "external_customer_id": "customer_456",
    "properties": {
      "total_tokens": "1500",
      "model": "gpt-4o"
    }
  }'
</code></pre>
<p>The API returns HTTP 202, meaning the event is accepted for asynchronous processing. This design keeps ingestion fast and decoupled from billing computation.</p>
<h3>Pricing with Tiers</h3>
<p>Most LLM providers use volume-based tiers so that high-usage customers get better rates. In Flexprice, you attach a tiered price to the plan:</p>
<pre><code class="language-bash">curl -X POST https://us.api.flexprice.io/v1/prices \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "USAGE",
    "billing_model": "TIERED",
    "billing_period": "MONTHLY",
    "billing_cadence": "RECURRING",
    "invoice_cadence": "ARREAR",
    "currency": "usd",
    "tier_mode": "VOLUME",
    "tiers": [
      {"up_to": 1000000, "unit_amount": "0.00003", "flat_amount": "0"},
      {"up_to": 10000000, "unit_amount": "0.000015", "flat_amount": "0"},
      {"up_to": null, "unit_amount": "0.000010", "flat_amount": "0"}
    ],
    "entity_id": "PLAN_ID",
    "entity_type": "PLAN",
    "meter_id": "METER_ID",
    "price_unit_type": "FIAT"
  }'
</code></pre>
<p>With <code>tier_mode</code> set to <code>VOLUME</code>, all units in a billing cycle fall into whichever tier the total quantity reaches. Tier boundaries in Flexprice are inclusive, so a quantity matching the <code>up_to</code> value belongs to that tier.</p>
<h2>2. Per-Minute Billing (Voice AI)</h2>
<p>Voice AI platforms like Vapi, Bland, and Retell charge by the minute. Each conversation has a measurable duration, and the billing unit is the number of minutes consumed.</p>
<p>The setup follows the same pattern as token billing, but the meter aggregates <code>duration_minutes</code> instead of tokens:</p>
<pre><code class="language-bash">curl -X POST https://us.api.flexprice.io/v1/features \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Voice Minutes",
    "type": "metered",
    "lookup_key": "voice_minutes",
    "meter": {
      "name": "Minute Counter",
      "event_name": "voice_call",
      "aggregation": {
        "type": "SUM",
        "field": "duration_minutes"
      },
      "reset_usage": "BILLING_PERIOD"
    },
    "unit_singular": "minute",
    "unit_plural": "minutes"
  }'
</code></pre>
<p>For voice AI, package-based pricing often works well. Instead of charging per individual minute, you sell blocks of minutes at a fixed rate:</p>
<pre><code class="language-bash">curl -X POST https://us.api.flexprice.io/v1/prices \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "USAGE",
    "billing_model": "PACKAGE",
    "billing_period": "MONTHLY",
    "billing_cadence": "RECURRING",
    "invoice_cadence": "ARREAR",
    "currency": "usd",
    "amount": "5.00",
    "transform_quantity": {
      "divide_by": 100,
      "round": "up"
    },
    "entity_id": "PLAN_ID",
    "entity_type": "PLAN",
    "meter_id": "METER_ID",
    "price_unit_type": "FIAT"
  }'
</code></pre>
<p>This charges $5.00 for every block of 100 minutes. If a customer uses 250 minutes, the <code>round: "up"</code> setting means they pay for 3 blocks ($15.00).</p>
<h2>3. Per-Request Billing (API Platforms)</h2>
<p>API platforms that serve embeddings, image generation, or search often charge per request regardless of payload size. The aggregation here is a simple <code>COUNT</code> of events:</p>
<pre><code class="language-bash">curl -X POST https://us.api.flexprice.io/v1/features \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "API Requests",
    "type": "metered",
    "lookup_key": "api_requests",
    "meter": {
      "name": "Request Counter",
      "event_name": "api_request",
      "aggregation": {
        "type": "COUNT"
      },
      "reset_usage": "BILLING_PERIOD"
    },
    "unit_singular": "request",
    "unit_plural": "requests"
  }'
</code></pre>
<p>With <code>COUNT</code>, Flexprice simply tallies the number of events. No <code>field</code> parameter is needed because you are counting occurrences, not summing a property value.</p>
<p>You can then attach a <code>FLAT_FEE</code> usage price for straightforward per-request pricing, or use <code>TIERED</code> with <code>SLAB</code> mode if you want different rates at different volume bands. In <code>SLAB</code> mode (as opposed to <code>VOLUME</code>), each tier prices only the units that fall within its range.</p>
<p>Flexprice also supports filters on meters, which means you can route different types of requests to different pricing tiers from a single event stream. For example, if your API serves both standard and premium endpoints, you can add a filter on the <code>endpoint_type</code> property so that each endpoint class gets metered and priced independently. This avoids the need to create separate event names for each billing dimension.</p>
<h2>4. Hybrid: Subscription + Usage Overages</h2>
<p>The hybrid model is the fastest-growing pricing pattern in AI. According to industry data, 46% of AI and SaaS companies now combine a fixed subscription fee with variable usage charges. Customers pay a predictable base price and then pay for consumption beyond their included allowance.</p>
<p>In Flexprice, you build this by creating a plan with two prices: one fixed and one usage-based.</p>
<p>First, create the plan:</p>
<pre><code class="language-bash">curl -X POST https://us.api.flexprice.io/v1/plans \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Pro Plan",
    "description": "Includes 500,000 tokens per month with overage billing",
    "lookup_key": "pro-plan"
  }'
</code></pre>
<p>Then attach a fixed monthly fee billed in advance:</p>
<pre><code class="language-bash">curl -X POST https://us.api.flexprice.io/v1/prices \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "FIXED",
    "billing_model": "FLAT_FEE",
    "billing_period": "MONTHLY",
    "billing_cadence": "RECURRING",
    "invoice_cadence": "ADVANCE",
    "currency": "usd",
    "amount": "99.00",
    "entity_id": "PLAN_ID",
    "entity_type": "PLAN",
    "price_unit_type": "FIAT"
  }'
</code></pre>
<p>And attach a usage-based overage price billed in arrears:</p>
<pre><code class="language-bash">curl -X POST https://us.api.flexprice.io/v1/prices \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "USAGE",
    "billing_model": "FLAT_FEE",
    "billing_period": "MONTHLY",
    "billing_cadence": "RECURRING",
    "invoice_cadence": "ARREAR",
    "currency": "usd",
    "amount": "0.00002",
    "entity_id": "PLAN_ID",
    "entity_type": "PLAN",
    "meter_id": "METER_ID",
    "price_unit_type": "FIAT"
  }'
</code></pre>
<p>The fixed fee gets invoiced when the billing period starts (<code>ADVANCE</code>), and the usage overage gets invoiced when the period ends (<code>ARREAR</code>). Flexprice handles both cadences on a single subscription.</p>
<h3>Creating the Subscription</h3>
<p>Once the plan and prices are configured, subscribe a customer:</p>
<pre><code class="language-bash">curl -X POST https://us.api.flexprice.io/v1/subscriptions \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "plan_id": "PLAN_ID",
    "customer_id": "CUSTOMER_ID",
    "billing_cadence": "RECURRING",
    "billing_period": "MONTHLY",
    "currency": "usd"
  }'
</code></pre>
<p>Flexprice supports subscription states including <code>active</code>, <code>paused</code>, <code>cancelled</code>, <code>trialing</code>, and <code>draft</code>. You can pause and resume subscriptions, handle mid-cycle plan changes with proration, and manage multiple active subscriptions per customer.</p>
<h2>5. Credit-Based Prepaid Model</h2>
<p>Some AI companies prefer to sell credits upfront. Customers purchase a credit balance, and each API call deducts from that balance. This model works well for platforms that want predictable revenue while still supporting variable consumption.</p>
<p>Flexprice handles this through its wallet system. Each customer gets one active wallet per currency, and you issue credit grants against it. The wallet maintains a 1:1 credit-to-currency ratio, so 100 credits equals $1.00 (or whatever currency the wallet uses). Credits are deducted automatically as usage events flow in and invoices are computed.</p>
<p>Key capabilities of the Flexprice wallet system include credit grants with configurable cadence (one-time or recurring), expiration policies on grants (never, duration-based, or billing-cycle-based), auto top-up when the balance falls below a threshold, and full transaction history for audit trails. When auto top-up triggers, credits can be added directly to the wallet balance or invoiced for payment first.</p>
<p>For enterprise deals, the credit model is especially powerful when combined with commitment-based billing. You can set a minimum committed spend, issue credits equal to that commitment, and configure overage factors for usage that exceeds the prepaid balance. Flexprice handles true-up fees at the end of the billing period automatically.</p>
<p>For a deep dive into this pattern, see the Credit-Based Billing wiki page.</p>
<h2>Which Model Fits Which Business?</h2>

Pattern | Best For | Revenue Profile | Implementation Complexity
-- | -- | -- | --
Per-Token | LLM APIs, text generation | Variable, scales with adoption | Medium (requires token tracking)
Per-Minute | Voice AI, telephony, transcription | Variable, predictable per-call cost | Low (simple duration tracking)
Per-Request | Embeddings, search, image APIs | Variable, high-volume | Low (count-based metering)
Hybrid | Mid-market SaaS, AI platforms | Predictable base + variable upside | Medium (two price types per plan)
Credit-Based | Enterprise AI, multi-model platforms | Predictable (prepaid), committed | Higher (wallet + grant management)


<p>The choice depends on how your customers consume your product, how predictable you want revenue to be, and how much flexibility your sales team needs during negotiations.</p>
<p>Flexprice supports all five patterns through the same set of primitives: events, meters, features, plans, prices, and subscriptions. You can start with one model and evolve to another without rebuilding your billing infrastructure.</p>
<p>For more on the architecture behind usage-based billing at scale, see the Usage-Based Billing Architecture Guide.</p>
<p>See our full suite of AI billing solutions to explore how Flexprice handles each of these patterns in production.</p></body></html><!--EndFragment-->
</body>
</html>