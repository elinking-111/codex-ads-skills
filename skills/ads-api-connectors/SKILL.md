---
name: ads-api-connectors
description: Planning, auditing, and debugging paid ads API connectors and data pipelines for Google Ads, Meta Marketing API, TikTok Ads, LinkedIn Ads, Microsoft Ads, Apple Ads, GA4, MMPs, and CRM/offline conversion uploads. Use when the user mentions API access, OAuth, developer token, MCC, account sync, ETL, connector, reporting pipeline, field mapping, pagination, rate limits, incremental sync, backfill, or automated ads dashboards.
---

# Ads API Connectors

Design reliable read-first ads data pipelines. Treat write operations such as pausing campaigns, changing bids, uploading audiences, or editing budgets as high-risk and require explicit user confirmation.

## Workflow

1. Define connector purpose:
   - Reporting only.
   - Monitoring and anomaly detection.
   - Offline conversion upload.
   - Audience sync.
   - Controlled account actions.
2. Resolve account model:
   - Google MCC/customer ids, Meta business/ad account ids, TikTok advertiser ids, LinkedIn ad accounts, Microsoft manager accounts, Apple Ads orgs.
3. Confirm auth:
   - OAuth app, scopes, refresh token, developer token, app review, system user, token expiration, least-privilege access.
4. Design schema:
   - Stable ids, names, status, date, currency, spend, impressions, clicks, conversions, values, campaign/ad group/ad/keyword/creative dimensions.
5. Build sync plan:
   - Incremental daily sync, rolling backfill for conversion lag, idempotent upserts, retry and rate-limit handling.
6. Validate:
   - Reconcile API totals to platform UI for the same date range, timezone, attribution settings, and currency.
7. Document failure modes:
   - Auth expiration, partial pages, incompatible fields, delayed conversions, removed entities, renamed entities, sampling, privacy thresholding.

## Platform Notes

- Google Ads: use GAQL compatibility carefully; cost is micros; MCC login customer id often matters.
- Meta: account timezone and attribution settings can change apparent results; CAPI diagnostics are separate from Ads Insights.
- TikTok: advertiser id, reporting dimensions, Events API status, and Spark Ads permissions need separate checks.
- LinkedIn: limited reporting granularity and long B2B lag; align with CRM stages when possible.
- Microsoft: imported Google structures need validation; UET and Microsoft-specific placements matter.
- Apple Ads: org/campaign ids, CPP assignment, MMP post-install events, and AdAttributionKit/SKAN limitations matter.

## Output

Provide:

```markdown
## Connector Plan
| Platform | Auth Needed | Accounts | Data Grain | Sync Cadence | Risks |

## Field Map
| Canonical Field | Platform Field | Notes |

## Validation Plan
...

## Runbook
...
```
