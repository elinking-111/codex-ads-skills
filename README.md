# Codex Ads Skills

A public, shareable pack of Codex skills for paid advertising strategy, auditing, creative review, reporting, tracking QA, data connectors, policy compliance, shopping feeds, mobile user acquisition, and local services advertising.

This repository is organized for installation into Codex via `~/.codex/skills` or the built-in skill installer.

## What's Included

### Core Ads Strategy and Audit

- `ads` - Multi-platform paid advertising entrypoint and orchestration skill.
- `ads-plan` - Paid media strategy, platform selection, campaign architecture, budget plan, and phased roadmap.
- `ads-audit` - Multi-platform account audit with health scoring and prioritized findings.
- `ads-budget` - Budget allocation, bidding strategy, scaling readiness, and kill/scale decisions.
- `ads-math` - PPC financial modeling for CPA, ROAS, CPL, break-even, LTV:CAC, MER, and forecasts.
- `ads-report` - Client-ready weekly, monthly, audit, executive, and QBR paid ads reporting.

### Platform-Specific Ads Skills

- `ads-google` - Google Ads deep analysis across Search, PMax, Display, YouTube, and Demand Gen.
- `google-ads` - Google Ads campaign copy and structure generation.
- `google-ads-report` - Google Ads performance reporting and metric review.
- `ads-meta` - Meta Ads analysis for Facebook, Instagram, Pixel/CAPI, Advantage+, audience, and creative health.
- `facebook-ads` - Facebook and Instagram campaign creation, audiences, ad copy, and budget planning.
- `ads-tiktok` - TikTok Ads analysis for creative, tracking, bidding, Smart+, Spark Ads, and TikTok Shop.
- `ads-linkedin` - LinkedIn Ads analysis for B2B, ABM, Lead Gen Forms, and professional targeting.
- `linkedin-ads` - LinkedIn campaign creation, sponsored content, lead gen, and B2B audience planning.
- `ads-microsoft` - Microsoft/Bing Ads analysis for Search, PMax, Audience Network, and Copilot Ads.
- `ads-apple` - Apple Ads / Apple Search Ads analysis for iOS app advertisers.
- `ads-youtube` - YouTube Ads analysis across skippable, non-skippable, bumper, Shorts, Demand Gen, and CTV.

### Creative, Copy, and Testing

- `ads-dna` - Brand DNA extraction for paid ads: visual identity, tone, colors, typography, and style.
- `ads-create` - Campaign concepts, messaging pillars, ad copy direction, and creative briefs.
- `ads-creative` - Cross-platform creative quality audit, creative taxonomy, winner/loser map, fatigue detection, and next-test brief queue.
- `ads-generate` - AI image generation workflow for paid ad creatives.
- `ads-photoshoot` - Product photography enhancement for ad creative production.
- `paid-ad-copy-writer` - Paid ad copywriting for affiliate and performance campaigns.
- `video-ad-analysis` - Video ad creative breakdown and performance insight extraction.
- `ads-test` - Paid ads A/B test design, sample sizing, test duration, and experiment planning.
- `ab-test-generator` - Variant generation for headlines, CTAs, landing pages, and ad copy.

### Tracking, Data, Compliance, and Commerce

- `ads-tracking` - Tracking, attribution, pixel, server-side, UTM, offline conversion, and Consent Mode QA.
- `ads-api-connectors` - Ads API connector planning, creative-level schema, debugging, OAuth, sync, pagination, backfill, and dashboards.
- `ads-policy-compliance` - Paid ads policy, claims, regulated category, landing page, and pre-launch compliance review.
- `ads-feed-shopping` - Shopping feed, product catalog, Merchant Center, PMax feed, and dynamic product ad diagnostics.
- `ads-landing` - Landing page message match, mobile UX, speed, trust, forms, and conversion potential review.
- `ads-competitor` - Competitor ad intelligence, inspiration libraries, reusable creative patterns, and white-space maps across major paid channels.

## Creative Intelligence Loop

The pack now treats creative performance as a first-class operating loop:

1. Normalize creative-level data with `ads-api-connectors`.
2. Analyze winner/loser clusters, fatigue, hooks, angles, offers, proof types, and CTAs with `ads-creative`.
3. Turn competitor ads into an inspiration library with `ads-competitor`.
4. Publish a client-ready creative board and next-test queue with `ads-report`.
5. Generate or brief new tests only after the winning angle, audience, offer, and compliance constraints are clear.

### Agency Delivery, App UA, and Local Services

- `ads-client-onboarding` - Client intake, access, kickoff, tracking handoff, approval workflow, and reporting cadence.
- `ads-mobile-ua` - Mobile app UA strategy across app campaigns, SKAN/AdAttributionKit, MMPs, CPI, retention, and ROAS.
- `ads-local-services` - Local service ads strategy for Google LSA, Maps, call ads, appointments, locations, and lead quality.

## Installation

### Option 1: Install this pack with the Codex skill installer

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo elinking-111/codex-ads-skills \
  --path skills/ads \
  --path skills/ads-google \
  --path skills/ads-meta \
  --path skills/ads-tiktok \
  --path skills/ads-linkedin \
  --path skills/ads-microsoft \
  --path skills/ads-apple \
  --path skills/ads-youtube \
  --path skills/ads-audit \
  --path skills/ads-budget \
  --path skills/ads-competitor \
  --path skills/ads-creative \
  --path skills/ads-landing \
  --path skills/ads-math \
  --path skills/ads-test \
  --path skills/ads-dna \
  --path skills/ads-create \
  --path skills/ads-generate \
  --path skills/ads-photoshoot \
  --path skills/ads-report \
  --path skills/ads-tracking \
  --path skills/ads-api-connectors \
  --path skills/ads-policy-compliance \
  --path skills/ads-feed-shopping \
  --path skills/ads-client-onboarding \
  --path skills/ads-mobile-ua \
  --path skills/ads-local-services \
  --path skills/google-ads \
  --path skills/google-ads-report \
  --path skills/facebook-ads \
  --path skills/linkedin-ads \
  --path skills/paid-ad-copy-writer \
  --path skills/video-ad-analysis \
  --path skills/ab-test-generator
```

Restart Codex after installation.

### Option 2: Manual install

```bash
git clone https://github.com/elinking-111/codex-ads-skills.git
mkdir -p ~/.codex/skills
cp -R codex-ads-skills/skills/* ~/.codex/skills/
```

Restart Codex after copying the skills.

## Notes

- These skills are instruction packs. Some workflows may require platform exports, screenshots, API credentials, or third-party tools configured separately.
- API connector skills help plan and debug integrations, but they do not include private credentials.
- Always review advertising platform policies before launching or scaling campaigns.

## Attribution

This pack includes core paid-advertising skill patterns inspired by and/or adapted from the public Claude Ads project by AgriciDaniel:

- https://github.com/AgriciDaniel/claude-ads

Additional agency-delivery, reporting, tracking, compliance, shopping feed, mobile UA, API connector, and local services workflows are included in this pack.

## License

MIT. See `LICENSE`.
