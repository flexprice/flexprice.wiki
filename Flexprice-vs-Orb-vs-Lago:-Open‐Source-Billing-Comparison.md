# Flexprice vs Orb vs Lago: Open-Source Billing Comparison

Choosing a billing platform is one of the most consequential infrastructure decisions for a usage-based or AI-native company. The platform you pick dictates how fast you can iterate on pricing, how you handle enterprise contracts, and whether you retain full ownership of your billing data.  
This guide compares three platforms that appear most often in billing infrastructure evaluations: Flexprice, Orb, and Lago. The comparison focuses on deployment options, pricing model support, API design, community, performance, and the practical tradeoffs that determine which platform fits which team.

## 1\. Feature Comparison Matrix

| Capability | Flexprice | Orb | Lago |
| :---- | :---- | :---- | :---- |
| Usage-based billing | Yes (7+ aggregation types) | Yes (SQL-based metrics) | Yes |
| Tiered pricing | Volume and Slab modes | Tiered commitments | Graduated, volume, package |
| Credit/wallet system | Advanced (auto top-up, alerts, conversion rates, expiration) | Credit pooling, custom pricing | Basic (up to 5 wallets, single conversion rate) |
| Entitlements | Independent layer (metered, boolean, static) with per-customer overrides | Contract-based | Subscription-coupled |
| Enterprise contracts | Native ramped contracts, versioning, overage multipliers | Tiered commitments, extended payment terms | Not supported |
| Parent-child accounts | Yes (up to 100 children, credit pooling, consolidated billing) | Customer hierarchy with shared credits | Not supported |
| Plan cloning | Yes (copies prices, entitlements, credit grants) | No | No |
| Subscription pause/resume | Yes (immediate, scheduled, period\_end) | No | No |
| Proration | Full mid-cycle adjustment with line-item detail | Basic | Basic |
| Webhook delivery | Native (3 retries) \+ Svix (at-least-once, HMAC-SHA256) | Standard webhooks | Standard webhooks |
| CRM integrations | HubSpot, Salesforce, Zoho, Pipedrive (all tiers) | Salesforce (Advanced+ tiers only) | None documented |
| Payment gateways | Stripe, Razorpay, Moyasar, Nomod, Chargebee | Primarily Stripe | Primarily Stripe |
| Customer portal | Self-service branded portal (wallet, invoices, usage) | Dashboard views | Basic portal |
| AI-native features | MCP server, outcome-based billing | Revenue simulations | None |
| SDKs | JavaScript, Python, Go | Multiple languages | Go, JavaScript, Python, Ruby |

## 2\. Deployment: Self-Hosted vs Cloud-Only

This is often the deciding factor for teams with data sovereignty requirements or strict compliance mandates.  
Flexprice is [open source](https://flexprice.io/blog/open-source-alternatives-for-usage-based-billing) under AGPLv3, with 99% of the codebase available on [GitHub](https://github.com/flexprice/flexprice). The self-hosted version has full feature parity with the cloud offering. You run the same Docker images in both environments. The infrastructure stack is PostgreSQL 17, Kafka 7.7.1, ClickHouse 24.9, and Temporal 1.26.2. The repository includes a docker-compose.yml for local development and supports AWS ECS/EKS deployment with included GitHub Actions workflows. There is also a commercial Enterprise Edition covering roughly 1% of features for advanced enterprise needs.  
Lago is also open source under AGPLv3 with no feature gating between self-hosted and cloud versions. The self-hosted deployment is completely free with no usage limits, revenue caps, or per-event fees. Their stack uses Ruby on Rails for core API logic, Go for high-concurrency services, and Rust for CPU-bound workloads. Infrastructure relies on PostgreSQL, ClickHouse, Redis, and Redpanda. They use Porter for cloud abstraction. Lago provides the most permissive self-hosted model of the three.  
Orb is closed source and primarily cloud-only. They offer an "Orb Self-Hosted" option, but it is restricted to Enterprise customers and targeted at regulated industries that require on-premise deployments. For most teams evaluating Orb, you are committing to a SaaS-only relationship with no access to the underlying code.

| Deployment Option | Flexprice | Orb | Lago |
| :---- | :---- | :---- | :---- |
| Cloud SaaS | Yes | Yes | Yes |
| Self-hosted (free) | Yes | No (Enterprise only) | Yes |
| Open source | Yes (AGPLv3) | No | Yes (AGPLv3) |
| Source code access | Full | None | Full |
| Docker Compose quickstart | Yes | No | Yes |

## 3\. Pricing Model Support

All three platforms handle basic usage-based billing. The differences emerge in how they support advanced pricing models.  
Flexprice supports FLAT\_FEE, TIERED (with both VOLUME and SLAB modes), and PACKAGE billing models. Prices can be FIXED (charged regardless of usage) or USAGE (metered). It supports both ADVANCE and ARREAR invoice cadences on the same subscription, which is essential for hybrid models where the platform fee is billed upfront and usage overages are billed at period end. Metering supports seven aggregation functions: COUNT, SUM, AVERAGE, COUNT\_UNIQUE, LATEST, MAX, and WEIGHTED\_SUM. Flexprice also supports SUM\_WITH\_MULTIPLIER for rate-adjusted totals. The credit system includes wallets with auto top-up, multi-level alert thresholds (info, warning, critical), recurring grants with rollover logic, and configurable expiration policies.  
Orb uses a "Revenue Graph" data model that stores raw events as a persistent log rather than only aggregated totals. Metric definitions are SQL-based, which provides flexibility for complex calculations. Orb supports tiered commitments, volume discounts, and extended payment terms (net 30/60/90) for enterprise deals. Their credit system supports credit pooling across customer hierarchies. Revenue simulations let you test pricing changes against historical data before deploying them.  
Lago supports percentage-based, graduated, package, and volume pricing models. Their approach is more subscription-centric, with billing logic tightly coupled to the subscription lifecycle. The credit system supports up to 5 active wallets per customer, but lacks the alert thresholds, promotional rate separation, and invoice-backed flows that Flexprice provides. Lago does not support enterprise contract primitives like ramped pricing, overage multipliers, or commitment-based billing.

## 4\. API Design Philosophy

Flexprice follows a resource-oriented REST design with separate endpoints for each billing entity. Plans, prices, features, subscriptions, and invoices are managed independently, which means you can modify pricing without touching subscriptions and vice versa. Per-customer pricing overrides are handled through override\_line\_items on subscription creation, and plan cloning lets you create variants for experimentation without affecting existing customers. The API returns HTTP 202 for event ingestion, reflecting the asynchronous Kafka-backed processing pipeline. Authentication is via API key in the x-api-key header.  
Orb takes a developer-first API approach with SQL-based metric definitions. Their batch endpoint accepts up to 500 events per request by default, and teams ingesting more than 10,000 events per minute need to coordinate with Orb's support to increase throughput limits. The Revenue Graph model means queries can operate on raw event data rather than only pre-aggregated totals.  
Lago has a straightforward REST API built with Ruby on Rails in API-only mode. Their SDKs cover Go, JavaScript, Python, and Ruby. The API is clean and well-documented but offers fewer primitives for complex billing scenarios. Operations like entitlement checks and feature gating are managed through the subscription layer rather than an independent entitlement system.

## 5\. Community and Ecosystem

| Metric | Flexprice | Lago | Orb |
| :---- | :---- | :---- | :---- |
| GitHub stars | 3,500+ | 9,500+ | N/A (closed source) |
| Forks | 149+ | 574+ | N/A |
| Contributors | 61+ | Not specified | N/A |
| Open issues | 62 | 19 | N/A |
| License | AGPLv3 | AGPLv3 | Proprietary |
| Primary language | Go (95.4%) | Ruby | Proprietary |
| SDKs | JS, Python, Go | Go, JS, Python, Ruby | Multiple |

Lago has the larger open-source community by star count, which reflects its earlier entry into the open-source billing space. Flexprice has a more active development cadence with 4,434+ commits, 50 releases, and 127 open issues, indicating rapid feature development. Orb, being closed source, does not have community contribution metrics. Their community engagement happens through documentation and support channels rather than open-source collaboration.  
Flexprice also provides an MCP (Model Context Protocol) server for integration with AI development tools like Claude, Cursor, VS Code, and Gemini, reflecting its focus on AI-native companies.

## 6\. Performance Benchmarks

Event ingestion throughput is the most critical performance metric for usage-based billing platforms.  
Flexprice reports 60,000+ events per second out of the box, with no per-minute event limits or team coordination required. The architecture uses Kafka for event streaming, ClickHouse for analytics storage, and PostgreSQL for transactional data. Events are processed asynchronously (HTTP 202 response), meaning ingestion latency is bounded by the Kafka write speed. The system supports auto-batching, retries, and backoff natively.  
Orb claims, according to their own documentation, 250,000+ events per second under peak stress testing. However, their documentation notes that teams ingesting more than 10,000 events per minute need manual coordination with Orb's team to configure higher throughput limits. The default batch limit is 500 events per request.  
Lago reports a default ingestion capacity of 15,000 events per second, with scaling up to 1 million events per second when ClickHouse integration is configured. Their Redpanda-based streaming layer handles the event pipeline.

| Metric | Flexprice | Orb | Lago |
| :---- | :---- | :---- | :---- |
| Default throughput | 60K events/sec | 250K events/sec (peak) | 15K events/sec |
| Scaling coordination | None required | Required above 10K/min | None required |
| Event processing | Async (Kafka) | Revenue Graph | Async (Redpanda) |
| Batch limit | Not specified | 500 events/request | Not specified |

## 7\. When to Choose Each

Choose Flexprice when your team needs flexible usage-based billing combined with enterprise contract support, credit management, and entitlement gating in a single platform. Flexprice is the strongest fit for AI and agentic companies that need to iterate on pricing quickly (plan cloning, per-customer overrides), support global payment methods beyond Stripe, and retain the option to self-host with full source code access. If your business model involves credits, commitments, or parent-child billing hierarchies, Flexprice handles these natively rather than as add-ons.

Choose Orb when you use Stripe for payments and want deep Salesforce integration for your sales team. Orb's Revenue Graph model is well-suited for teams that need to run complex analytical queries against raw billing events. Be prepared for a cloud-only deployment unless you qualify for the Enterprise self-hosted option.

Choose Lago when open-source ownership and your billing model is primarily subscription-based with straightforward usage components. Lago's AGPLv3 license with no feature gating between self-hosted and cloud means you get every feature for free. The tradeoff is limited enterprise contract support, no parent-child account hierarchy, and a simpler credit system compared to Flexprice.

For a deeper look at Flexprice's deployment options, see [Self-Hosting Flexprice: Complete Deployment Guide](https://github.com/flexprice/flexprice/wiki/How-Self%E2%80%90Hosting-Works-On-Flexprice:-Complete-Deployment-Guide). For migration guidance from another billing platform, see [Migrating from Stripe Billing to Flexprice](https://github.com/flexprice/flexprice/wiki/How-to-Migrate-from-Stripe-Billing-to-Flexprice).  
See the full set of [billing platform comparisons](https://flexprice.io/compare) on the Flexprice website.  
