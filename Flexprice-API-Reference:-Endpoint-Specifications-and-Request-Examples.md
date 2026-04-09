This guide covers the most important Flexprice API endpoints with working request examples. Every endpoint, field, and response code documented here is sourced from the Flexprice API reference and tested against the platform. For the complete endpoint index, see the [Flexprice documentation](https://docs.flexprice.io/docs/welcome-to-flexprice).

## 1\. Authentication

All Flexprice API requests require an API key passed via the x-api-key header. You generate API keys through the Flexprice Dashboard.  
```bash
curl \-X GET https://us.api.flexprice.io/v1/customers/CUSTOMER\_ID \\  
  \-H "x-api-key: YOUR\_API\_KEY"
```

Regional endpoints:

| Region | Base URL |
| :---- | :---- |
| United States | https://us.api.flexprice.io/v1 |
| India | https://api.cloud.flexprice.io/v1 |

For local development, the default API key is sk\_local\_flexprice\_test\_key and the API server runs on http://localhost:8080/v1.  
Standard response codes:

| Code | Meaning |
| :---- | :---- |
| 200 | Success |
| 201 | Resource created |
| 202 | Accepted for async processing (events) |
| 400 | Invalid request parameters |
| 401 | Missing or invalid API key |
| 404 | Resource not found |
| 409 | Conflict (duplicate resource) |
| 429 | Rate limit exceeded |
| 500 | Internal server error |

## 2\. Customers API

Customers are the foundation of the billing model. Every subscription, invoice, and wallet is tied to a customer record.

### Create a Customer
```bash
curl \-X POST https://us.api.flexprice.io/v1/customers \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "external\_id": "user\_12345",  
    "name": "Acme Corp",  
    "email": "billing@acme.com",  
    "address\_line1": "123 Main St",  
    "address\_city": "San Francisco",  
    "address\_state": "CA",  
    "address\_postal\_code": "94105",  
    "address\_country": "US",  
    "metadata": {  
      "tier": "premium",  
      "source": "api"  
    }  
  }'
```
The only required field is external\_id, which maps the Flexprice customer to your application's user identifier. The API returns HTTP 201 with the created customer object, including a Flexprice-generated id.  
Flexprice supports parent-child customer hierarchies for organizations with multiple teams or subsidiaries. Parent-child relationships can be established through the Flexprice Dashboard or API. Parent accounts can aggregate usage and receive consolidated invoices across up to 100 child customers.

### Update a Customer
```bash
curl \-X PUT https://us.api.flexprice.io/v1/customers \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "external\_customer\_id": "user\_12345",  
    "name": "Acme Corporation",  
    "email": "finance@acme.com",  
    "metadata": {  
      "tier": "enterprise"  
    }  
  }'
```
All fields on the update endpoint are optional. You can look up the customer by external\_customer\_id and update only the fields that have changed.

### Search Customers
```bash
curl \-X POST https://us.api.flexprice.io/v1/customers/search \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "email": "billing@acme.com",  
    "status": "published",  
    "limit": 10,  
    "offset": 0  
  }'
```
The search endpoint supports filtering by customer\_ids, email, external\_id, status, and date ranges. Results are paginated with limit and offset.

### Integration Mappings

Customers can be linked to external payment providers through the integration\_entity\_mapping field. This supports Stripe, Razorpay, and other providers, allowing Flexprice to handle billing logic while the payment provider processes charges. All four fields (entity\_id, entity\_type, provider\_entity\_id, provider\_type) are required:  
```bash
{  
  "integration\_entity\_mapping": \[  
    {  
      "entity\_id": "FLEXPRICE\_CUSTOMER\_ID",  
      "entity\_type": "customer",  
      "provider\_type": "stripe",  
      "provider\_entity\_id": "cus\_stripe\_abc123"  
    }  
  \]  
}
```
## 3\. Subscriptions API

Subscriptions connect customers to plans and define the billing relationship.

### Create a Subscription
```bash
curl \-X POST https://us.api.flexprice.io/v1/subscriptions \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "plan\_id": "PLAN\_ID",  
    "customer\_id": "CUSTOMER\_ID",  
    "billing\_cadence": "RECURRING",  
    "billing\_period": "MONTHLY",  
    "currency": "usd",  
    "start\_date": "2026-04-01T00:00:00Z"  
  }'
```
Required fields are plan\_id, billing\_cadence (RECURRING or ONETIME), billing\_period (DAILY, WEEKLY, MONTHLY, QUARTERLY, HALF\_YEARLY, or ANNUAL), and currency (3-letter ISO code, lowercase).  
The subscription creation endpoint also supports override\_line\_items for per-customer pricing, addons for attaching optional products, credit\_grants for issuing credits at subscription start, coupons for applying discounts, trial\_period configuration, and commitment\_amount for minimum spend agreements.

### Cancel a Subscription
```bash
curl \-X POST https://us.api.flexprice.io/v1/subscriptions/SUBSCRIPTION\_ID/cancel \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "cancellation\_type": "end\_of\_period",  
    "proration\_behavior": "create\_prorations",  
    "reason": "Customer requested downgrade"  
  }'
```
The cancellation\_type accepts immediate, end\_of\_period, or scheduled\_date. When set to immediate with proration\_behavior of create\_prorations, the response includes credit\_amount, charge\_amount, and proration\_days showing exactly how the mid-cycle adjustment was calculated. You can also control whether a final invoice is generated by setting cancel\_immediately\_inovice\_policy to generate\_invoice or skip. (Note: the field name uses inovice in the current API.)

### Pause and Resume a Subscription
```bash
curl \-X POST https://us.api.flexprice.io/v1/subscriptions/SUBSCRIPTION\_ID/pause \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "pause\_mode": "immediate",  
    "pause\_days": 30,  
    "reason": "Customer on vacation",  
    "dry\_run": false  
  }'
```
The pause\_mode accepts immediate, scheduled, or period\_end. For scheduled pauses, provide a pause\_start timestamp. You can set a pause\_end date or use pause\_days for a fixed duration. The dry\_run flag lets you validate the pause configuration without actually pausing the subscription.  
To resume:  
```bash
curl \-X POST https://us.api.flexprice.io/v1/subscriptions/SUBSCRIPTION\_ID/resume \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "resume\_mode": "immediate"  
  }'
```
The resume\_mode accepts immediate, scheduled, or auto.

### Change Plan
```bash
curl \-X POST https://us.api.flexprice.io/v1/subscriptions/SUBSCRIPTION\_ID/change-plan \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "target\_plan\_id": "NEW\_PLAN\_ID",  
    "change\_at": "immediate",  
    "billing\_cadence": "RECURRING",  
    "billing\_cycle": "anniversary",  
    "billing\_period": "MONTHLY",  
    "proration\_behavior": "create\_prorations"  
  }'
```
Required fields are target\_plan\_id, billing\_cadence, billing\_cycle, billing\_period, and proration\_behavior. The change\_at field accepts immediate or end\_of\_period.  
Use POST /subscriptions/{id}/preview-change with the same payload to see the cost impact before committing.

## 4\. Usage Events API

Events are the raw data that powers [usage-based billing](https://github.com/flexprice/flexprice/wiki/Usage%E2%80%90Based-Billing-Architecture-Guide). Flexprice processes events asynchronously through Kafka, so ingestion is fast and decoupled from billing computation.

### Ingest a Single Event
```bash
curl \-X POST https://us.api.flexprice.io/v1/events \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "event\_name": "api\_request",  
    "external\_customer\_id": "user\_12345",  
    "properties": {  
      "tokens": "1500",  
      "model": "gpt-4o",  
      "response\_status": "200"  
    }  
  }'
```
Required fields are event\_name and external\_customer\_id. The API returns HTTP 202 with an event\_id, confirming the event was accepted for processing. Optional fields include event\_id (for idempotency), timestamp (ISO 8601 format; defaults to current time), source, and customer\_id.

### Bulk Ingest Events
```bash
curl \-X POST https://us.api.flexprice.io/v1/events/bulk \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "events": \[  
      {  
        "event\_name": "api\_request",  
        "external\_customer\_id": "user\_12345",  
        "properties": {"tokens": "800"}  
      },  
      {  
        "event\_name": "api\_request",  
        "external\_customer\_id": "user\_67890",  
        "properties": {"tokens": "2300"}  
      }  
    \]  
  }'
```
The bulk endpoint accepts an events array containing event objects with the same structure as the single event endpoint. Use this for high-volume ingestion to reduce HTTP overhead.

### Query Events
```bash
curl \-X POST https://us.api.flexprice.io/v1/events/search \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "event\_name": "api\_request",  
    "external\_customer\_id": "user\_12345",  
    "limit": 50,  
    "offset": 0  
  }'
```
Supports filtering by event\_name, external\_customer\_id, and date ranges, with limit and offset for pagination.

## 5\. Invoices API

Invoices are generated automatically for subscriptions but can also be created manually for one-off charges.

### Create a One-Off Invoice
```bash
curl \-X POST https://us.api.flexprice.io/v1/invoices \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "customer\_id": "CUSTOMER\_ID",  
    "currency": "usd",  
    "amount\_due": "500.00",  
    "subtotal": "500.00",  
    "total": "500.00",  
    "description": "Professional services \- API integration",  
    "billing\_reason": "MANUAL",  
    "metadata": {  
      "project": "api\_integration"  
    }  
  }'
```
One-off invoices are created in DRAFT status. Required fields are customer\_id, currency, amount\_due, subtotal, and total.

### Finalize an Invoice
```bash
curl \-X POST https://us.api.flexprice.io/v1/invoices/INVOICE\_ID/finalize \\  
  \-H "x-api-key: YOUR\_API\_KEY"
```
Finalizing locks the invoice for payment. Once finalized, line items become immutable. The invoice can then be paid or voided.

### Recalculate a Draft Invoice
```bash
curl \-X POST https://us.api.flexprice.io/v1/invoices/INVOICE\_ID/recalculate \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "finalize": false  
  }'
```
This refreshes a draft subscription invoice by recalculating line items and reapplying credits, coupons, and taxes. Set finalize to true to immediately lock the invoice after recalculation.

### Void an Invoice
```bash
curl \-X POST https://us.api.flexprice.io/v1/invoices/INVOICE\_ID/void \\  
  \-H "x-api-key: YOUR\_API\_KEY"
```
Only unpaid invoices can be voided. Use this for order cancellations or duplicate invoices.

### Preview an Invoice
```bash
curl \-X POST https://us.api.flexprice.io/v1/invoices/preview \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "subscription\_id": "SUBSCRIPTION\_ID"  
  }'
```
The subscription\_id field is required. You can optionally pass period\_start, period\_end, and hide\_zero\_charges\_line\_items (defaults to false). Returns what the invoice would look like without creating or finalizing it. Useful for showing customers their upcoming charges.  
Invoice statuses flow through: DRAFT (editable, recalculable) to FINALIZED (locked for payment) to VOIDED (cancelled) or SKIPPED. Payment is tracked separately through its own status field, which includes INITIATED, PENDING, PROCESSING, SUCCEEDED, OVERPAID, FAILED, REFUNDED, and PARTIALLY\_REFUNDED.

### Attempt Payment from Wallet
```bash
curl \-X POST https://us.api.flexprice.io/v1/invoices/INVOICE\_ID/payment/attempt \\  
  \-H "x-api-key: YOUR\_API\_KEY"
```
This processes payment using the customer's prepaid wallet balance (credits). If the wallet has sufficient funds, the invoice is marked as paid and the credit balance is deducted.

## 6\. Wallets and Credits API

Flexprice wallets power [credit-based billing](https://github.com/flexprice/flexprice/wiki/Credit%E2%80%90Based-Billing:-Implementation-Guide). Each customer can have one active wallet per currency with a 1:1 credit-to-currency ratio.

### Get Customer Wallets
```bash
curl \-X GET "https://us.api.flexprice.io/v1/customers/wallets?id=CUSTOMER\_ID\&include\_real\_time\_balance=true" \\  
  \-H "x-api-key: YOUR\_API\_KEY"

The response includes balance, real\_time\_balance, credit\_balance, real\_time\_credit\_balance, wallet\_status (active, frozen, or closed), and alert\_state (ok, info, warning, in\_alarm).  
Add expand=credits\_available\_breakdown to get a split between free and purchased credits:  
{  
  "credits\_available\_breakdown": {  
    "free": "500.00",  
    "purchased": "2000.00"  }  
}
```
### Credit Grants

Credits are issued to wallets through credit grants, which can be configured at the plan or subscription level. Credit grants support:

* Cadence: ONETIME or RECURRING (with DAILY, WEEKLY, MONTHLY, QUARTERLY, HALF\_YEARLY, or ANNUAL periods)  
* Expiration: NEVER, DURATION (fixed time), or BILLING\_CYCLE (tied to billing period)  
* Priority: Numeric ordering that controls which grants are consumed first  
* Conversion rates: Configurable ratio between currency and credits

Auto top-up functionality allows wallets to replenish automatically when the balance falls below a configured threshold.  
Wallet types include PRE\_PAID (customer pays upfront, balance is deducted) and POST\_PAID (charges are accumulated and billed later). Wallet statuses cycle through active, frozen (temporarily suspended), and closed (permanently terminated).

### Coupons and Discounts

Flexprice supports coupons for applying discounts to subscriptions: 
```bash 
curl \-X POST https://us.api.flexprice.io/v1/coupons \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "name": "Launch Discount",  
    "type": "percentage",  
    "percentage\_off": "20",  
    "cadence": "repeated",  
    "duration\_in\_periods": 3,  
    "max\_redemptions": 100,  
    "metadata": {  
      "campaign": "q2\_launch"  
    }  
  }'
```
Coupons support fixed (amount off) or percentage discount types, with cadence options of once, repeated (for a set number of billing periods), or forever. You can set validity windows with redeem\_before and redeem\_after dates, and limit total redemptions with max\_redemptions.

## 7\. Webhooks

Flexprice sends real-time event notifications through two delivery methods.  
Native webhooks use simple HTTP POST delivery with up to 3 retry attempts using exponential backoff within a maximum 2-minute window.  
Svix webhooks provide robust delivery with automatic exponential backoff retries, delivery logs, and at-least-once delivery guarantees. Svix is configured by setting the FLEXPRICE\_SVIX\_API\_KEY environment variable.  
Supported event categories:

| Category | Events |
| :---- | :---- |
| Invoices | Creation, finalization, payment updates, voiding, overdue |
| Subscriptions | Creation, updates, pausing, cancellation, resumption |
| Features | Create, update, delete |
| Entitlements | Create, update, delete |
| Wallets | Creation, updates, termination, transactions |
| Payments | Creation, updates, success, failure, pending |
| Customers | Creation, updates, deletion |

All webhook payloads are cryptographically signed. Verify signatures using HMAC-SHA256 or Ed25519 before processing. Design your webhook handlers to be idempotent, since at-least-once delivery means you may receive the same event more than once.

## 8\. Rate Limits and Best Practices

Flexprice returns HTTP 429 when rate limits are exceeded. Follow these practices to stay within limits and build reliable integrations:  
Use bulk endpoints for high-volume operations. The POST /events/bulk endpoint is significantly more efficient than sending individual events when you have batches of usage data to ingest.  
Use idempotency keys. Many endpoints support an idempotency\_key parameter that prevents duplicate operations if a request is retried due to network issues.  
Handle 202 responses correctly. Event ingestion returns HTTP 202 (Accepted), not 200 (OK). This means the event was received and queued for processing, not that it has been fully processed. Do not depend on the event appearing in queries immediately after ingestion.  
Store monetary amounts in main currency units. Flexprice stores amounts in full currency units (e.g., 12.50 for $12.50 USD), not in cents. Make sure your integration matches this format.  
Use metadata for traceability. Every major entity (customers, plans, subscriptions, invoices) supports a metadata field for custom key-value pairs. Use this to store external references, experiment tags, or audit information.  
Leverage the search endpoints. Customers, subscriptions, invoices, and events all have dedicated search endpoints (POST /resource/search) that support filtering, pagination, and sorting. Use these instead of fetching individual records when you need to process data in bulk.  
SDKs for faster integration. Flexprice provides official SDKs for JavaScript (@flexprice/sdk on npm), Python (flexprice on PyPI), and Go (github.com/flexprice/go-sdk). These handle authentication, serialization, and error handling for you.  
See all [Flexprice features](https://flexprice.io/features) for the full platform capability set. For endpoint-specific field definitions and response schemas, consult the [Flexprice API documentation](https://docs.flexprice.io/api-reference/introduction).  
