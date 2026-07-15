author: Varun Kumar
id: meta-capi-pipeline-with-cortex-code
summary: Build a server-side Meta Conversions API pipeline in Snowflake using Cortex Code's built-in Meta CAPI skill — no manual SQL required.
categories: snowflake-site:taxonomy/solution-center/data-engineering/quickstart
environments: web
status: Published
feedback link: https://github.com/Snowflake-Labs/sfguides/issues
tags: Meta, CAPI, Conversions API, Cortex Code, AdTech, Marketing, Server-Side Events

# Build a Meta Conversions API Pipeline with Cortex Code
<!-- ------------------------ -->
## Overview
Duration: 5

The Meta Conversions API (CAPI) enables server-side delivery of conversion events to Meta — resilient to ad blockers, cookie restrictions, and browser privacy changes. Snowflake is the ideal platform for CAPI because your conversion data already lives there.

**Cortex Code** includes a built-in Meta CAPI skill that handles the entire pipeline lifecycle through a conversational interface. Instead of manually writing DDL, UDTFs, network rules, and mapping views, you tell the skill what you want and it builds everything — with human-in-the-loop approval at each step.

### Prerequisites
- A Snowflake account with ACCOUNTADMIN role (or CREATE INTEGRATION privilege)
- [Cortex Code](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code) connected to your Snowflake account
- A [Meta Pixel ID](https://www.facebook.com/business/help/952192354843755) from Meta Events Manager
- A [Meta Access Token](https://developers.facebook.com/docs/marketing-api/conversions-api/get-started/#via-events-manager) (System User token with `ads_management` permission)
- At least one source table with conversion events (purchases, leads, sign-ups)

### What You'll Learn
- How to use the Meta CAPI skill in Cortex Code to set up pipeline infrastructure
- How to discover candidate tables for Meta signal delivery
- How to configure column mappings with automatic PII hashing
- How to deploy CDC streams and scheduled tasks
- How to monitor pipeline health and troubleshoot failures

### What You'll Build
- A complete Meta Conversions API pipeline running natively in Snowflake
- CDC streams that capture new events from source tables
- Mapping views that automatically SHA256-hash all PII
- Scheduled tasks that batch and deliver events to Meta's Graph API
- Health monitoring and retry workflows

<!-- ------------------------ -->
## Architecture
Duration: 3

The skill builds the following pipeline inside your Snowflake account:

```
Source Tables → CDC Stream → Mapping View → META_CAPI_EVENTS → Scheduled Task → UDTF → Meta Graph API
```

![Architecture Diagram](assets/meta-capi-architecture.png)

### Key Components

| Component | Snowflake Object | Purpose |
|-----------|-----------------|---------|
| Event Staging | `META_CAPI_EVENTS` table | Flexible VARIANT schema for all event types |
| Change Capture | CDC Stream (append-only) | Detects new rows in source tables |
| PII Protection | Mapping View | SHA256-hashes all PII before staging |
| Delivery | Python UDTF | Calls Meta Graph API via external access |
| Scheduling | Snowflake Task | Hourly batch processing |
| Security | Secret + Network Rule + Integration | Secure egress to graph.facebook.com |

### Design Principles

- **PII never leaves unhashed** — mapping views SHA256-hash all personally identifiable information before it reaches the staging table
- **Flexible schema** — VARIANT columns in META_CAPI_EVENTS mean new Meta fields never require DDL changes
- **Human-in-the-loop** — the skill never deploys without explicit approval at three mandatory gates
- **Idempotent delivery** — event_id enables Meta-side deduplication across pixel and server sources

<!-- ------------------------ -->
## Set Up Infrastructure
Duration: 10

Open Cortex Code and type:

```
set up Meta CAPI
```

The skill will ask you for three things:

1. **Pixel ID** — your Meta Pixel identifier
2. **Access Token** — your Meta API token (stored as a Snowflake SECRET, never in plaintext)
3. **Warehouse** — which warehouse to use for task execution

After you provide these, the skill creates all infrastructure in a single execution:

| Object Created | Type | Purpose |
|----------------|------|---------|
| `META_CAPI_DB.PIPELINE` | Schema | Container for all objects |
| `META_CAPI_EVENTS` | Table | Event staging (flexible VARIANT) |
| `META_CAPI_LOG` | Table | Batch processing audit trail |
| `META_CAPI_CONFIG` | Table | Configuration storage |
| `meta_capi_access_token` | Secret | Secure token storage |
| `meta_capi_network_rule` | Network Rule | Egress to graph.facebook.com |
| `meta_capi_integration` | External Access Integration | Binds network + secret |
| `send_to_meta_capi` | Python UDTF | Calls Meta's Graph API |
| `process_pending_capi_events` | Procedure | Batch processor |
| `meta_capi_task` | Task | Scheduled hourly processing |

The skill shows you each SQL statement before executing. You can review and approve, or ask for modifications.

<!-- ------------------------ -->
## Discover Candidate Tables
Duration: 5

Once infrastructure is deployed, ask the skill to find tables with event data suitable for Meta CAPI:

```
discover tables for Meta CAPI
```

The skill will:

1. Ask which database/schema to scan (or scan all accessible ones)
2. Run a discovery procedure that scores tables based on column patterns
3. Present candidates ranked as **EXCELLENT**, **GOOD**, or **MODERATE** matches

Good candidate tables typically have:
- A timestamp column (event_time, created_at, order_date)
- Customer identifiers (email, phone, user_id)
- Value fields (order_total, revenue, transaction_amount)
- An event type or name column

Select the table you want to connect.

<!-- ------------------------ -->
## Configure the Pipeline
Duration: 5

After you select a table, the skill auto-generates a column mapping and asks you two critical questions:

### Question 1: Event ID (Deduplication)

```
Which column should be used as event_id?

Meta uses this to deduplicate events across sources (pixel, server, app).
Candidate columns from your table: ORDER_ID, TRANSACTION_ID

Or choose "auto" to auto-generate unique IDs (no deduplication).
```

Choose a column that uniquely identifies each conversion event. If you're also sending events via the Meta Pixel, using the same ID ensures Meta deduplicates properly.

### Question 2: Custom Fields

```
Would you like to include any additional columns as custom_data fields?

They'll be available for custom audiences and optimization signals
in Meta Ads Manager.
```

Add any columns that could help Meta's ad optimization — product categories, LTV predictions, customer segments, etc.

<!-- ------------------------ -->
## Review and Deploy
Duration: 3

The skill presents the final configuration for your approval:

```
Final pipeline config:
- Source: ANALYTICS.ORDERS
- Event type: Purchase
- Event ID column: ORDER_ID
- PII fields (auto-hashed): email, phone, first_name, last_name, city, state, zip
- Standard fields: value (ORDER_TOTAL), currency (USD)
- Custom fields: PRODUCT_CATEGORY, CUSTOMER_SEGMENT
- Action source: website

Do you approve this config for deployment? (Yes/No/Edit)
```

When you approve, the skill deploys:
- A **CDC stream** on your source table (append-only)
- A **mapping view** that transforms and hashes columns
- A **load task** triggered when the stream has new data
- Task chaining so processed events are sent to Meta automatically

> aside positive
> The skill enforces three mandatory approval gates: table selection, configuration (event_id + custom fields), and final deployment approval. It never deploys without your explicit consent.

<!-- ------------------------ -->
## Test the Pipeline
Duration: 3

Ask the skill to run the pipeline manually:

```
run pipeline
```

Or:

```
send events to Meta
```

The skill calls `process_pending_capi_events` and reports results:

```
Batch processed:
- Batch ID: a1b2c3d4-...
- Events sent: 47
- Events failed: 0
- Meta response: {"events_received": 47, "fbtrace_id": "AbC123..."}
```

### Verify in Meta Events Manager

1. Open **Meta Events Manager** → Select your Pixel
2. Click the **Test Events** tab to see real-time arrivals
3. Check the **Overview** tab for event volume
4. Review **Event Match Quality (EMQ)** score — higher scores mean better attribution

<!-- ------------------------ -->
## Monitor Pipeline Health
Duration: 3

Check pipeline status at any time:

```
check CAPI status
```

The skill runs a health check and reports:

```
Pipeline Health:
- Pending events: 12
- Sent (last 24h): 1,847
- Failed (last 24h): 3
- Success rate: 99.8%
- Task state: STARTED
- Last batch: 2 minutes ago
```

### Tips for Improving Event Match Quality

- Send more PII fields (email + phone + name gives better match rates)
- Ensure PII is properly normalized before hashing (lowercase, trimmed, no spaces)
- Include `fbc` and `fbp` click/browser IDs when available from cookies
- Send events within 1 hour of occurrence for best attribution

<!-- ------------------------ -->
## Troubleshoot Failures
Duration: 3

If events are failing:

```
debug CAPI errors
```

The skill analyzes failed events, identifies error patterns, and suggests fixes:

| Error Code | Cause | Fix |
|------------|-------|-----|
| 190 | Invalid or expired access token | Regenerate in Meta Business Settings |
| 100 | Invalid parameter in payload | Check event format matches Meta's spec |
| 803 | Rate limited | Reduce batch frequency or batch size |
| 2201 | User data parameter invalid | Verify PII is properly SHA256 hashed |

After diagnosis, the skill offers to reset failed events for retry:

```
Found 3 failed events. Reset them for retry? (Yes/No)
```

<!-- ------------------------ -->
## Get Meta AI Recommendations
Duration: 5

Ask Meta's Signal Gateway what additional signals would improve your ad performance:

```
get signal recommendations
```

The skill calls Meta's API using your Pixel ID and presents recommendations:

```
Meta AI Recommendations for Pixel 123456789:

1. Online Purchase (Currently sending ✓)
   - Signal quality: GOOD
   - Suggestion: Add predicted_ltv to custom_data

2. Lead Generation (Not configured)
   - Potential table matches: MARKETING.LEAD_SUBMISSIONS
   - Expected impact: +15-20% lead ad optimization

3. Add to Cart (Not configured)
   - Potential table matches: WEB.PAGE_EVENTS (filtered)
   - Expected impact: +10% purchase optimization
```

Select a recommendation and the skill walks you through the same discovery → configure → approve → deploy flow for that event type.

<!-- ------------------------ -->
## Command Reference
Duration: 2

| Say this in Cortex Code | What happens |
|-------------------------|--------------|
| `set up Meta CAPI` | Creates all infrastructure |
| `discover tables` | Scans for source tables |
| `run pipeline` | Processes pending events |
| `check CAPI status` | Health check report |
| `debug CAPI errors` | Analyzes failures |
| `get signal recommendations` | Meta AI suggestions |
| `resend failed events` | Retries failed deliveries |

<!-- ------------------------ -->
## Conclusion and Resources
Duration: 2

Congratulations! You've built a production-grade Meta Conversions API pipeline using Cortex Code's Meta CAPI skill. The entire pipeline runs natively in Snowflake with no external dependencies.

### What You Learned
- How to deploy Meta CAPI infrastructure through a conversational interface
- How the skill discovers, maps, and deploys pipelines with human-in-the-loop approval
- How to monitor delivery health and troubleshoot failures
- How to use Meta's AI recommendations to improve signal quality

### What You Built
- Complete CAPI infrastructure (database, tables, network access, functions)
- CDC streams capturing events from source tables in real time
- Mapping views that automatically SHA256-hash PII
- Scheduled delivery to Meta's Graph API
- Health monitoring and retry workflows

### Next Steps
- Add more event types (Lead, AddToCart, ViewContent) using the discovery flow
- Set up Snowflake alerts for delivery failure rate thresholds
- Explore Meta's value optimization with `predicted_ltv` custom fields

### Resources
- [Meta Conversions API Documentation](https://developers.facebook.com/docs/marketing-api/conversions-api)
- [Meta Server Event Parameters Reference](https://developers.facebook.com/docs/marketing-api/conversions-api/parameters/server-event)
- [Snowflake External Access Integrations](https://docs.snowflake.com/en/developer-guide/external-network-access/external-network-access-overview)
- [Snowflake Streams and Tasks](https://docs.snowflake.com/en/user-guide/streams-intro)
- [Cortex Code Documentation](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code)
