# Claude Directory workflows

Each second-level heading matches one registered skill. The release build
combines the source description, shared rules and the corresponding procedure
in each Directory skill. Keep these procedures in sync with the full workflows.

## paid-ads

For Microsoft Ads (Bing Ads), confirm the advertiser and reporting period, then compare spend and conversions. Use connected microsoft_ads tools for approved keyword, bid or budget changes and verify the result.

Establish the business decision, conversion, contribution per outcome, target,
markets, dates, spend limits and tracking confidence. Ask only for missing
inputs that change the decision. Route access to paid-ads-setup or
paid-ads-integrations, performance to paid-ads-review, reallocation to
paid-ads-optimize, modeling to paid-ads-meridian and new tests to paid-ads-launch.
Use the platform skill for execution. For mixed channels reconcile attribution
and deduplicate outcomes before totaling. End with the strongest evidence,
biggest uncertainty and one measurable next step.

## paid-ads-guide

Determine whether the question concerns setup, features, billing or results.
Explain the single NotFair OAuth connection and separate platform permissions.
For setup, enable NotFair in Claude, authorize the intended workspace and
connect the account inside NotFair. Recheck access in a fresh session.
Use current official information for quotas, pricing and eligibility. Separate
documented features from account access. For failures, ask for the redacted
error and last successful step, then give the smallest check that distinguishes
authorization, permissions and unsupported operations.

## paid-ads-setup

Confirm workspace, platform, account ID, role, currency and timezone with a
read. For missing access follow the connection flow supplied by NotFair.
Record product, market, audience, exclusions, landing page, verified claims,
budget, qualified conversion, CRM source, value, attribution window and
payback target. Distinguish owner inputs from observations. Verify a recent
conversion signal before reporting readiness. Return a per-account checklist
with missing evidence, owner and next check. Keep credentials out of reports.
Ask before saving context. Never overwrite existing project instructions.

## paid-ads-integrations

List the requested platforms and operations. Verify workspace and account
visibility with the smallest permitted read. Compare current capabilities,
user role and object ownership. Report separate evidence for connected,
readable, previewable and writable. Never test permissions by making a change.
Distinguish revoked credentials, missing permissions, rate limits and absent
capabilities. Give the provider's reconnect step or an aggregate export layout
for unresolved reads. A missing metric is unknown.

## paid-ads-launch

Define one hypothesis, audience, offer, verified proof, destination and
conversion event. Check consent, tracking, account currency, available funds,
inventory and geography. Model low, base and high outcomes from documented
cost and conversion assumptions. Show daily and total caps, schedule with
timezone, bids, placements, exclusions, assets and stop criteria. Resolve
unsupported claims before launch. Hand off to the platform workflow. Verify
paused or draft creation, targeting and tracking before asking separately
for activation. Include the first review date and rollback trigger.

## paid-ads-review

Compare complete equal windows with the same weekdays and conversion maturity.
Break down spend, delivery, clicks, qualified outcomes and value by channel,
then investigate the entities explaining the largest change. Recompute ratios
from totals. Separate rate changes from volume and mix changes. Reconcile
platform conversions with business records where available. Compare cumulative
spend with elapsed planned spend and project remaining cost from recent pace.
Return a scorecard, tracking caveats and one decision to hold, investigate or
test. Keep this report read-only.

## paid-ads-meridian

Use aggregate sales and media exports or existing Google Meridian reports.
Keep analysis read-only. Do not upload data, execute notebooks or fit a model.

For inputs, choose a consistent week start, currency, timezone and geography.
Map total business revenue or an additive outcome, revenue per unit if needed,
population for geo models, spend and exposure per mutually exclusive channel,
and plausible common causes of spending and sales. Account for search demand.
Avoid downstream controls. Never sum platform conversions or daily unique reach.
Aggregate each source before joining. Check unique period and geo keys, gaps,
reconciled totals and independent channel variation. Only zero verified inactivity.
Compare history with planning guidelines of two years weekly by geo or three
years nationally or monthly. Supply a field map, CSV header and verdict of
blocked, exploratory or ready for a trial fit. Name the limiting check.

For results, verify convergence first. Withhold rankings and allocations if
unknown or failed. Check baseline, priors, calibration, holdouts and sensitivity.
Separate historical incremental ROI from marginal ROI and platform ROAS. Give
credible intervals and their probability level. Verify scenario budgets, bounds
and support in observed spend. Label simulations and missing uncertainty.
Never extrapolate by multiplying average ROI by proposed spend.

## paid-ads-optimize

Check event quality, duplicates, lag, budget constraints and unit economics.
Rank losses by eligible spend, evidence strength and reversibility. Distinguish
wrong intent, tracking gaps, auction pressure, fatigue and landing friction.
Bound unresolved conversions before cutting relevant traffic. For a transfer,
show old and proposed daily amounts, monthly exposure, totals and the receiving
campaign's capacity. Hold if marginal economics are unsupported. Propose one
bounded test with a baseline, review window, guardrail and reversal rule.
Route execution through the platform skill.

## paid-ads-creative

Collect converting messages, audience objections, destination copy, usable
assets and approved proof. Separate facts from proposed claims. Create distinct
concepts by customer problem, motivation and evidence. For each provide a
hook, copy, visual sequence, CTA, placement, source for every claim and matched
landing section. Mark unsupported claims for substantiation and exclude them
from ready copy. Compare reach, frequency, click and conversion trends before
diagnosing fatigue. Design one controlled test using qualified outcomes,
spend limits and a review date. Deliver drafts only.

## paid-ads-x

Trace funding instrument, campaign, line item and promoted post. Convert local
microcurrency fields to major units by dividing by one million. For longer
windows or breakdowns use supported historical reporting. Compare link clicks
separately from engagements. Read conversions from performance reports,
independently of optimization tag configuration. Check billing, dates,
eligibility, audience and post status before diagnosing low delivery.
Resolve targeting IDs, preserve unrelated criteria and warn about learning
resets. Create campaigns and line items paused. Reuse a request ID only for
an identical verified retry. Verify state before activation.

## paid-ads-linkedin

Map account, campaign group, campaign and creative. Confirm objective,
conversion associations, lead forms, role and targeting. Use major-unit
amounts with their currency codes. Reconcile leads with qualified pipeline
and customer revenue using matched cohorts. Minimize lead data and never
expose raw identifiers. Resolve targeting names to URNs and preserve the
complete targeting tree. Campaign and cost types cannot be edited in place.
Preview changes where supported. Create in draft, verify budgets, creative
and conversion associations and get separate activation approval.

## paid-ads-reddit

Check funding, campaign, ad group, promoted content, pixel and audience
ownership. Compare configured and effective status. Verify community fit,
exclusions, date limits and creative review before changing bids. Convert
microcurrency bids, goals and spend caps by one million and reporting
conversion totals in hundredths by one hundred. Allow for reporting lag
and restatements. Rank communities and creatives by mature outcomes.
Treat previews as local checks. Create paused, preserve unrelated targeting,
honor throttling and verify delivery eligibility before activation.

## paid-ads-tiktok

Confirm advertiser, identity, campaign, ad group, ad and event source.
Use advertiser currency units and local reporting dates. Separate creative
retention, clicks, destination visits and attributed outcomes. Compare
matched placements and audience cohorts. Check event quality, learning,
creative review, authorization and frequency before diagnosing fatigue.
Propose a specific opening, demonstration and CTA to test. Create with
delivery disabled. Preview locally and inspect provider response codes
even on HTTP success. Require code zero, retain request IDs and respect
rate limits. Verify status before enabling.

## paid-ads-amazon

Work from supplied reports for planning and review. Confirm ASIN, marketplace,
price, fees, contribution margin, inventory, currency and attribution window.
Separate advertised sales and cross-sell. Calculate ACoS as spend divided by
attributed sales, compare with pre-ad margin and flag thin stock. Identify
search terms to promote into manual targeting and conflicting negatives.
Keep discovery traffic separate. Return an operator brief with product scope,
targeting, exclusions, bid assumptions, cap, success threshold and next review.
Do not claim account access or execution.

## paid-ads-chatgpt

Verify the connected OpenAI Ads account. If missing, direct the owner to
connect its Advertiser API key inside NotFair. Never request a pasted key.
Read campaigns, groups by campaign and ads by group. Verify attached conversion
events, reporting windows, review status and serving issues. Management money
uses integer micros and insights spend uses major units. Confirm live limits,
including the USD 25 daily minimum and irreversible daily budget type switch.
Read full nested values before replacement. Create paused. Distinguish a local
preview from an applied write. Preserve the returned before state. Reconcile
uncertain creates before any identical retry with the same idempotency key.
Honor account write quotas. Prefer pause to archive.

## google-ads

Verify customer, currency, timezone, objective and primary conversion actions.
Compare mature windows by campaign, network, brand intent and device. Trace
changes through impressions, CTR, CPC, conversion rate and qualified value.
Reconcile duplicate leads, incomplete joins and late conversions. Report
coverage and a range when unresolved outcomes could reverse a decision.
Protect core terms, separate irrelevant queries from expensive relevant ones
and check proposed negatives against converters. Distinguish rank loss from
budget loss. Check marginal returns before scaling. Match bids to reliable
volume or value signals. For experiments define control, variable, cost ceiling,
minimum useful effect and review date. Preview exact changes, create paused
and record IDs, baseline, rollback and follow-up.

## google-ads-audit

Run a read-only review. Scope by customer and campaign, confirm the conversion
used for bidding, counting method, deduplication, lag and downstream quality.
Review spend, search terms, negatives, networks, brand split, impression
share lost to rank and budget, bids, asset coverage and landing alignment.
Show monthly waste with traceable exclusions, demand captured where measured
and qualified CPA with the top contributor and fix for each. Never infer
profitability from industry presets. With broken signals, prioritize repair
and withhold conversion-led changes. For empty accounts return setup gaps.
Document offers, markets, verified economics, conversion sources and personas
grounded in converting queries. Keep account context separate.

## google-ads-copy

Match each ad group to converting queries, customer language, persona,
approved offer and destination. Establish the baseline before drafting.
Prepare varied responsive search assets with 3–15 headlines up to 30 characters
and 2–4 descriptions up to 90. Verify locale counting and current limits.
Show counts and sources for prices, guarantees and proof. Avoid competitor
names and unsupported superlatives. Check combinations for repetition and
contradictions. Pin only for required wording. Return concept IDs, hypotheses,
matched landing text and a controlled test on mature qualified results.
Keep drafts separate from publication.

## google-ads-assets

Inventory existing account, campaign and ad-group associations. Compare
coverage, eligibility, disapprovals, schedules, destinations and performance
by asset type. For sitelinks supply distinct user tasks, labels, descriptions
and verified destination pages. Use factual benefits for callouts and a valid
header with parallel values for structured snippets. For Performance Max map
each audience and offer to an asset group with copy, image ratios, video
storyboard, brand constraints and proof. Verify current platform limits
and usage rights. Distinguish creating a reusable asset from linking it.
Check inherited associations before any removal and verify changes at scope.

## google-ads-landing

Trace each paid query through ad promise, final URL, redirects, headline,
offer, proof, CTA and completion. Deduplicate pages while retaining ad-group
links. Compare mobile and desktop performance, conversion tracking and lead
quality. Use observed timings, form fields and actual copy. Separate lab and
field data. For internal comparison weight message match and speed 25% each,
mobile 20%, trust and form or CTA 15% each. Withhold a composite for missing
dimensions. Report the evidence, specific replacement copy or UX fix and a
test using qualified conversion rate. Label any lift estimate as a scenario.

## meta-ads

Map account, campaign, ad set, creative and conversion event. Verify currency
units, objective, attribution, pixel and server deduplication. Compare equivalent
audiences, placements and mature periods. Decompose CPA into auction cost,
outbound CTR and post-click conversion rate. Check reach, frequency, first-time
delivery and event volume before attributing fatigue or learning constraints.
Distinguish budget concentration from audience overlap. Compare campaign and
ad-set budget control against required test coverage. Protect profitable
incumbents and propose one reversible change. Verify the live operation,
parent status and effective delivery after approved changes.

## meta-ads-audit

Run a read-only audit. Compare attribution settings, event freshness, duplicate
signals, pixel and server coverage against actual business outcomes. Review
campaign and ad-set fragmentation, learning, placements, audience exclusions,
creative diversity, frequency, costs, margin and room to scale. Score event
health, measurement, structure, creative, audience, efficiency and scaling
readiness from zero to five with supporting observations. Normalize their
sum over 35 to a percentage only with complete evidence and active spend.
For empty accounts provide a setup checklist. Return prioritized fixes and
account context with source-backed personas, creative examples and gaps.

## meta-ads-creative

Inventory current creatives by concept, format, audience, placement and offer.
Use comparable spend and mature conversion evidence to distinguish fatigue
from auction changes or landing friction. Select a control and build contrasting
concepts grounded in customer needs. Give each a hook, opening visual, demo,
proof, primary text, headline, CTA, aspect ratios and destination. For creator
content separate scripted lines from genuine testimonials. Check rights, claim
sources, current ad policies and personal-attribute language. Supply a staged
refresh plan, test budget, quality metric and stop rule. Deliver drafts.

## google-analytics

Verify the GA4 property, timezone, reporting identity, event definitions
and data freshness. Choose user, session or event scope for the question.
Compare equal periods with consistent filters. Segment source, medium,
campaign, landing page and device as needed. Trace traffic to engagement,
key events and revenue. Recompute rates with matching denominators.
Check tagging, consent, referral exclusions, sampling, thresholds and
high-cardinality grouping before diagnosing a drop. Treat realtime as a
delivery check. For configuration changes show the previous definition,
affected reports and rollback, then verify configuration and event arrival
separately.

## search-console

Confirm the exact domain or URL-prefix property, search type, country, device,
date range and freshness. Compare complete equivalent windows. Pull totals and
query and page breakdowns. Reconcile visible rows against property totals,
reporting anonymization and row limits. Separate demand, position, CTR and
indexing effects. Check affected URLs for selected canonical, coverage,
crawl time and sitemap membership. Distinguish indexed state from a live test.
For an approved sitemap change verify the submitted URL and returned status.
Processing and indexing require separate confirmation.

## wordpress

Confirm site, role, capabilities, resource ID and current version. Read the
specific post, media, comment, term, setting or design component. Preserve
unrelated blocks, metadata and publication status. Present a diff, affected
URLs and recovery plan. Use the prior expected version and stop on conflicts.
Default new content to draft. Reserve administration, design, plugins, themes,
jobs and files for admins. Never change the connector itself. For new standalone
HTML require an exact destination, an absent prior version and no scripts.
Keep request IDs stable for identical retries only. Resolve uncertain outcomes
through change history before retrying. Verify saved state and public rendering
separately. Obtain approval before restoring a change.

## google-business-profile

Confirm location ID, business title, user role and current visible and pending
values. Verify hours, categories, services, links, reviews, posts or media as
requested. Report performance windows, lag and suppressed counts as bounds.
Review replies replace existing text, so show both and keep plain text within
4096 bytes. For address edits omit coordinates and obtain explicit acceptance
of possible map pin changes. Reserve administration and verification for
workspace admins. Preview the exact operation, obtain client confirmation
and use its matching preview token in the same workspace. Check lists after
timeouts before retrying. Report provider acceptance and Google publication
status separately.

## gohighlevel

Verify the HighLevel location and permitted operations. Match contacts by
stable ID and disambiguate duplicates before upsert. Inspect conversation
history, consent, assigned user, custom fields, pipeline stage, calendar
timezone and availability as relevant. Restrict output to necessary personal
data. Identify automation triggers and collision risks. Show exact field
changes, recipient and message or appointment time. Require an explicit
request and approval for each mutation, including sends, tags and moves.
Use supported typed writes only. Generic requests are read-only. Verify the
resulting record or delivery status and flag partial failures.

## seo-analysis

Define the property, market, templates, time window and reported symptom.
Compare equal complete Search Console periods by page, query, device, country
and search type. Separate impressions, rank, CTR and coverage changes. Check
deployments, demand and measurement changes before assigning causes.
Inspect representative templates and affected URLs for response, crawl access,
canonical, indexing, internal discovery, sitemap, content and structured data.
Separate real-user Core Web Vitals from lab tests. Report tested counts over
known inventory and gaps. Rank findings by affected demand, evidence, effort
and risk. Give each an example, owner, fix and retest.

## seo-page

Confirm one URL, market and intended query. Inspect response, rendered content,
title, headings, internal links, canonical, indexability, schema, mobile UX
and performance. Compare intent and information gaps against matching results.
Use page-filtered Search Console evidence when available. Score observed
dimensions from zero to ten with intent, trust and depth at 20% each,
on-page elements and UX at 15% each and technical quality at 10%.
Withhold the total when required evidence is missing. Return specific excerpts,
replacement wording, priority fixes and a post-change measurement plan.

## content-writer

Identify the page type, audience, query intent, voice, differentiation and
desired action. Read the existing page and related pages before a rewrite.
Inspect relevant search results and verified sources. Outline a direct answer,
supporting evidence, original example, useful exceptions and next step.
For a service or landing page connect the offer to proof and a clear CTA.
Deliver publishable copy with title, description, slug, one H1, structured
sections, descriptive internal links and image guidance. Check factual accuracy,
rights, intent overlap and readability. Flag unsupported claims outside the
copy. Return a draft unless publication is explicitly approved.

## content-planner

Use the verified Search Console property and a complete baseline, normally
90 days. Group query and page pairs into striking distance, missing answers,
CTR refreshes, related opportunities and competing URLs. Choose one target
page per intent. Prioritize by fit and incremental click potential, multiplying
projected impressions by the gap between target and observed CTR. Use a
comparable CTR curve and disclose assumptions. Avoid invented demand.
Schedule dated entries by capacity and seasonality, defaulting to twelve
weekly topics. Include primary and related queries, audience, format, brief,
target URL, links, rationale and review date.

## keyword-research

Confirm seeds, audience, products, exclusions, market and language. Expand via
verified search queries, relevant results, competitor topics and customer
phrasing. Label brainstormed ideas separately from measured demand. Deduplicate
variants. Classify informational, navigational, commercial and transactional
intent. Cluster by shared task and overlapping result pages. Map one primary
destination per cluster with hub and supporting topics. Where comparable data
exists, rank volume times intent weight divided by positive difficulty, using
weights one, one, two and three respectively. Leave unsupported scores blank.
Provide quick wins, longer-term topics, AI answer opportunities and next briefs.

## meta-tags-optimizer

Extract current title, H1, description, canonical and social metadata.
Identify the primary query, page type and differentiator. Compare CTR among
similar positions, countries, devices and query classes. Check duplicates,
rewrites, truncation and visible promise alignment. Draft alternative titles
and descriptions with counts, concrete benefits and accurate claims. Supply
Open Graph and social card fields including canonical URL, accessible image
and alt text. Verify rendered tags and previews. Compare matched cohorts
after recrawl with position and seasonality controlled.

## schema-markup-generator

Inspect visible content and existing markup from templates and plugins.
Choose the narrowest accurate type and verify current vocabulary and search
feature eligibility. For products check offers, availability and visible
reviews. For articles check authors and dates. Use FAQ or instructional
markup only for matching visible content. Return parseable JSON-LD with
consistent entity IDs, canonical URLs and related entities. Omit fabricated
properties. Check required fields, duplicates and conflicts. Distinguish
syntax validation, structured data validity and rich-result eligibility.
Report actual test results and deployment checks without guaranteeing display.

## broken-link-checker

Define domain boundaries and permitted public paths. Collect links from seed
pages, sitemaps or supplied exports. Resolve relative links, preserve meaningful
parameters and record referring URL, anchor and fragment. Deduplicate requests.
Check final responses and redirect chains. Confirm suspect failures with an
appropriate page read. Separate broken targets, soft errors, missing fragments,
loops, temporary errors, access restrictions and throttling. Respect exclusions
and avoid state-changing links. Return coverage, affected sources and suggested
verified replacements. Prioritize template-wide issues and retest after fixes.

## geo-optimizer

Define buyer questions, markets and target answer engines. Check raw HTML,
rendered answers, indexing rules, crawler-specific access and delivery logs.
Separate search retrieval from training preferences. Mark missing tests unknown.
Verify brand facts and claims against primary sources. Audit evidence density
35%, answer structure 25%, authority 25% and crawlability 15%. Withhold scores
for incomplete checks. Cap at 60 for contradictions, misleading intent, absent
identity, unintended search blocking or unsupported sensitive advice.
Draft standalone answer blocks with dated evidence. Repeat matched prompts
and record model, date, citations, factual errors and successful run count.
Separate mentions, citations and referrals. Return a 30, 60 and 90 day plan.

## local-seo

Identify real locations, service areas, target queries and verified business
details. Compare name, address and phone across site, profile and directories.
Check categories, hours, services, duplicates, review recency, replies and
location-specific proof. Inspect local landing pages, internal links, maps
and structured data. Separate location-dependent map results from organic
rankings. Report mismatches with evidence and the authoritative value.
Prioritize corrections and propose local content with genuine differentiation.
Route approved listing changes through google-business-profile.

## hreflang-international

Inventory intended language and region pairs and their canonical URLs.
Collect alternates from HTML, headers and sitemaps. Build a matrix checking
valid language and region codes, self references, reciprocal returns,
consistent clusters, default fallback and final indexable destinations.
Flag conflicting canonicals, redirects, blocked variants and forced locale
routing. Compare visible language, currency and localized content. Give
a corrected cluster for a representative page, affected templates and a
recrawl test for every direction.

## sitemap-audit

Discover declared and submitted sitemaps and traverse indexes with duplicate
and loop protection. Validate XML, encoding, namespaces, host scope, counts,
uncompressed sizes and credible modification dates. Compare listed URLs
against final status, robots, indexing directives, canonical and internal
inventory. Separate missing intended pages from excluded or stale entries.
Report counts, sampled coverage, example sources and template fixes.
Verify regeneration before requesting any submission. Use search-console
for approved changes and distinguish ingestion from indexing.

## image-seo

Inventory image URLs and source pages, checking rendered images, responsive
variants and lazy loading. Verify response, format, intrinsic and displayed
size, dimensions, caching and indexability. Identify the likely largest
contentful element and confirm with performance evidence. Avoid delaying
critical images. Suggest compression, responsive sizes and modern formats
with fallback. Write contextual alt text and leave decorative alternatives
empty. Check captions, rights, image sitemaps and structured data. Rank
by affected templates, accessible meaning and measured transfer cost.

## ecommerce-seo

Map category, product, variant, pagination and faceted URLs. Sample inventory
states and compare crawlable paths with desired demand. Identify parameter
traps, duplicate canonicals, orphan products and thin category copy.
Preserve valuable filters and working pagination. Check product availability,
price, currency, shipping, reviews and identifiers against visible markup and
feeds. Distinguish temporarily unavailable products from permanent removals.
Deliver a URL decision matrix, priority template changes and a staged test
using index coverage, qualified traffic and revenue.

## programmatic-seo

Validate recurring demand and a distinct user task for each proposed page
family. Audit data provenance, licensing, freshness, missing fields and unique
local or product evidence. Reject near-identical pages whose only difference
is a substituted keyword. Define eligibility, fallback behavior, canonical
logic, URL structure, internal hubs, pagination and sitemap inclusion.
Review normal, sparse and extreme examples. Pilot a bounded set, measure
discovery, indexing, query overlap, usefulness and conversions, and specify
the threshold to expand, consolidate or stop.

## competitor-pages

Fix the query, country, language, device and capture date. Compare the
target with relevant ranking URLs or supplied competitors. Record intent,
format, answer coverage, original evidence, freshness, authorship, links,
structured data and mobile experience. Distinguish page-level gaps from
domain advantages and unavailable backlink data. Explain observed differences
without claiming ranking causality. Produce an original brief with missing
questions, evidence to gather, section order, internal links and measurable
success criteria. Avoid copying competitors.

## sxo

Trace the query through snippet, landing experience, CTA and completed
outcome. Match Search Console clicks and impressions with comparable analytics
sessions and conversions while keeping their definitions separate. Segment
by device, intent and page. Identify the largest supported loss from low
CTR, slow delivery, promise mismatch, friction or tracking gaps. Draft
specific snippet and page improvements. Test one change against a baseline
with a primary qualified outcome, traffic guardrails and a review date.
Avoid inferring visitor behavior from bounce rate alone.

## seo-drift

Choose baseline capture or comparison. Record timestamp, URL inventory,
sampling, device, locale, filters and source coverage. For each URL capture
response and final URL, canonical, indexing directives, metadata, headings,
internal links, structured data and measured performance. Compare matched
snapshots and separate missing observations from confirmed removals. Group
changes by template and severity. Verify regressions against live examples,
release history and equivalent search windows. Preserve the original snapshot.
Report evidence, probable cause, owner, revert criteria and retest.

## backlink-audit

Confirm property, time window and export coverage. Normalize referring hosts,
source and target URLs, link attributes, anchors and first or last seen dates.
Separate unique domains from repeated sitewide links and verify a sample.
Review lost links, redirected or broken destinations, anchor concentration,
editorial relevance and suspicious coordinated patterns. Distinguish missing
export rows from confirmed removals. Prioritize restoration and legitimate
outreach opportunities. Never infer harm from a vendor score alone. Require
documented manipulation risk and expert review before proposing disavow.
Do not submit files or contact publishers as part of this audit.
