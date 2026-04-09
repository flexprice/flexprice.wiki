## Why A/B Test Your Pricing

Most companies spend months debating pricing changes in conference rooms and then ship the new model to every customer at once. If the new pricing underperforms, revenue takes a hit before anyone can react. If it overperforms, there is no way to know whether the increase came from the pricing change or from organic growth.  
[Pricing experiments](https://flexprice.io/features/pricing-experiments) solve this by letting you test pricing variations on customer subsets with measurable outcomes. You assign a portion of new customers to a variant plan, track conversion, ARPU, and churn across both groups, and make decisions based on data instead of intuition.  
Flexprice enables pricing experiments through two core mechanisms that are already built into the platform: plan cloning and per-subscription line item overrides. There is no separate experimentation module to configure. You use the same plans, prices, and subscriptions API that powers your production billing.

## Setting Up an Experiment in Flexprice

A pricing experiment in Flexprice follows a simple structure:

1. Clone your existing plan to create one or more variant plans  
2. Assign new customers to either the control (original) plan or a variant plan  
3. Track billing metrics across both groups  
4. Decide which plan to keep based on the results

The key advantage of this approach is that every experiment runs on real billing infrastructure. Customers in the variant group receive actual invoices with the variant pricing. There is no simulation layer that might behave differently from production.

### Step 1: Clone the Base Plan

Flexprice's plan clone endpoint duplicates an existing plan along with all its active prices, published entitlements, and credit grants. This gives you an exact copy that you can modify without touching the original:  
```bash
curl \-X POST https://us.api.flexprice.io/v1/plans/PLAN\_ID/clone \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "name": "Pro Plan \- Variant B",  
    "lookup\_key": "pro-plan-variant-b",  
    "description": "Usage-based variant for pricing experiment Q2-2026",  
    "metadata": {  
      "experiment\_id": "exp\_q2\_2026\_usage\_vs\_seat",  
      "variant": "B",  
      "control\_plan\_id": "ORIGINAL\_PLAN\_ID"  
    }  
  }'
```
The clone copies all active prices, published entitlements, and published credit grants, so your variant starts as an identical billing configuration. You then modify the prices on the variant to reflect the change you want to test.

### Step 2: Modify the Variant Pricing

Update the prices on the cloned plan to reflect your experimental pricing. For example, if you are testing a lower per-unit rate with a higher base fee:  
```bash
curl \-X PUT https://us.api.flexprice.io/v1/prices/VARIANT\_PRICE\_ID \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "amount": "149.00",  
    "display\_name": "Monthly platform fee (Variant B)"  
  }'
```
You can also modify tiered pricing, change billing models (from FLAT\_FEE to TIERED or PACKAGE), or adjust the transform\_quantity settings on usage prices.

## Defining Cohorts and Control Groups

Your application code handles the assignment of customers to cohorts. When a new customer signs up, your backend decides whether they join the control group (original plan) or the experiment group (variant plan), and then creates the subscription accordingly.  
For the control group:  
```bash
curl \-X POST https://us.api.flexprice.io/v1/subscriptions \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "plan\_id": "ORIGINAL\_PLAN\_ID",  
    "customer\_id": "CUSTOMER\_ID",  
    "billing\_cadence": "RECURRING",  
    "billing\_period": "MONTHLY",  
    "currency": "usd",  
    "metadata": {  
      "experiment\_id": "exp\_q2\_2026\_usage\_vs\_seat",  
      "cohort": "control"  
    }  
  }'
```
For the variant group:  
```bash
curl \-X POST https://us.api.flexprice.io/v1/subscriptions \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "plan\_id": "VARIANT\_PLAN\_ID",  
    "customer\_id": "CUSTOMER\_ID",  
    "billing\_cadence": "RECURRING",  
    "billing\_period": "MONTHLY",  
    "currency": "usd",  
    "metadata": {  
      "experiment\_id": "exp\_q2\_2026\_usage\_vs\_seat",  
      "cohort": "variant\_b"  
    }  
  }'
```
The metadata field on subscriptions is the key to tracking experiments. By tagging every subscription with the experiment ID and cohort name, you can query invoices and subscription data later to compare performance across groups.

### Per-Customer Overrides Without a Separate Plan

For smaller experiments or individual customer negotiations, Flexprice supports override\_line\_items directly on subscription creation. This lets you customize pricing for a specific customer without cloning the entire plan:  
```bash
curl \-X POST https://us.api.flexprice.io/v1/subscriptions \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "plan\_id": "ORIGINAL\_PLAN\_ID",  
    "customer\_id": "CUSTOMER\_ID",  
    "billing\_cadence": "RECURRING",  
    "billing\_period": "MONTHLY",  
    "currency": "usd",  
    "override\_line\_items": \[  
      {  
        "price\_id": "PRICE\_ID\_TO\_OVERRIDE",  
        "amount": "79.00"  
      }  
    \],  
    "metadata": {  
      "experiment\_id": "exp\_q2\_2026\_discount",  
      "cohort": "variant\_c"  
    }  
  }'
```
The override\_line\_items array accepts customizations for amount, quantity, tiers, tier\_mode, billing\_model, and transform\_quantity. This means you can run a full pricing experiment at the individual subscription level without creating variant plans at all.

## Metrics to Track

Once both cohorts are active and generating invoices, track these metrics across the experiment:  
Conversion rate. What percentage of signups in each cohort convert to paid subscriptions? Flexprice subscriptions support a trialing state, so you can measure trial-to-paid conversion separately.  
Average Revenue Per User (ARPU). Query invoices by the experiment metadata to calculate the average invoice amount per customer in each cohort. Use POST /invoices/search with metadata filters to pull invoice data for each group.  
Churn rate. Track subscription cancellations using POST /subscriptions/{id}/cancel. The cancellation endpoint supports immediate, end\_of\_period, and scheduled\_date types, and includes a reason field, which lets you distinguish pricing-related churn from other causes. Cancelled subscriptions retain their metadata, so you can always trace them back to the experiment cohort.  
Usage depth. For usage-based experiments, compare how much each cohort consumes. Higher usage often correlates with better pricing alignment. Use POST /events/search filtered by external\_customer\_id to pull usage data per customer.

## Statistical Significance: When to Call It

A pricing experiment needs enough data to produce a reliable signal. The minimum sample size depends on the effect size you are trying to detect and the baseline conversion rate. As a general guideline, aim for at least 100 customers per cohort before drawing conclusions, and run the experiment for at least two full billing cycles.  
Flexprice does not include a built-in statistical significance calculator, but the data you need is fully accessible through the API. Export invoice amounts and subscription statuses for both cohorts, and run a standard two-sample t-test or chi-squared test on the results.  
Resist the temptation to end the experiment early based on preliminary results. Pricing behavior often shifts after the first invoice, as customers who initially accepted a higher price may churn in the second or third month.

## Real Example: Testing Per-Seat vs Per-Usage

Consider an AI platform currently charging $20 per seat per month. The hypothesis is that switching to usage-based pricing (per API request) would increase revenue from power users while keeping the entry price low for smaller teams.  
Control plan (per-seat): A FIXED price of $20.00 per seat billed monthly in advance. Customers set their seat count at signup.  
Variant plan (per-usage): A USAGE price with TIERED billing in VOLUME mode, billed in arrears:  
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
      {"up\_to": 1000, "unit\_amount": "0.05", "flat\_amount": "0"},  
      {"up\_to": 10000, "unit\_amount": "0.03", "flat\_amount": "0"},  
      {"up\_to": null, "unit\_amount": "0.01", "flat\_amount": "0"}  
    \],  
    "entity\_id": "VARIANT\_PLAN\_ID",  
    "entity\_type": "PLAN",  
    "meter\_id": "METER\_ID",  
    "price\_unit\_type": "FIAT"  
  }'
```
After two billing cycles, compare the invoice totals, churn rates, and usage patterns across both groups. If the usage-based cohort generates higher ARPU with comparable or lower churn, you have a data-backed case for migrating the entire customer base.  
When the experiment concludes and you have chosen a winner, migrate remaining customers to the winning plan. Flexprice supports mid-cycle plan changes with automatic proration through the plan change endpoint. The request requires target\_plan\_id, billing\_cadence, billing\_cycle, billing\_period, and proration\_behavior:  
```bash
curl \-X POST https://us.api.flexprice.io/v1/subscriptions/SUBSCRIPTION\_ID/change-plan \\  
  \-H "x-api-key: YOUR\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "target\_plan\_id": "WINNING\_PLAN\_ID",  
    "change\_at": "immediate",  
    "billing\_cadence": "RECURRING",  
    "billing\_cycle": "anniversary",  
    "billing\_period": "MONTHLY",  
    "proration\_behavior": "create\_prorations"  
  }'
```
This handles the transition through the billing system rather than manual reconciliation.  
For more on the pricing models you can experiment with, see [Pricing Model Patterns](https://github.com/flexprice/flexprice/wiki/Pricing-Model-Patterns-Beneficial-for-AI-Companies) for AI Companies. For API endpoint details referenced in this guide, see the [API Reference](https://docs.flexprice.io/api-reference/introduction).  
Try pricing experiments in Flexprice to start testing your pricing with real billing data.  
