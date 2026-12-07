# EnsembleData alternatives: what the daily unit reset really costs, which credit-based API fits uneven volume, and what a migration changes (full plan tables)

EnsembleData's monthly price tells you very little on its own. The plan you need is set by your busiest day, because units reset at 00:00 UTC and never roll over, and the same plan charges 1 unit for a TikTok profile against 10 units for an Instagram profile with recent posts. Spend the full 1,500 units a day on the $100 Wood plan and Instagram profiles come out around $6.67 per 1,000; use that plan on a single day of the month and the same profiles cost $200 per 1,000.

That is why "is there a cheaper EnsembleData alternative" has no single answer. Below is the per-endpoint math, the limits that appear in EnsembleData's docs but not on its pricing page, and how a credit balance compares with a daily allowance. Social Fetch is the credit-based option I go through in most detail, since its packs start at $14 for 1,000 credits and never expire. EnsembleData figures were read from its public pricing page in November 2026; Social Fetch figures come from its public pricing page and its published price file. Prices change, so check before you commit.

> **Short version for uneven volume:** Social Fetch's Project pack is 5,000 credits for $29 ($5.80 per 1,000) and the Growth pack is 25,000 credits for $59 ($2.36 per 1,000). Both are one-time purchases and the credits don't expire. Signup gives you 100 credits with no card, plus 250 more if you save a card without being charged.
> 👉 [Check Social Fetch's per-endpoint credit costs before you buy a pack](https://socialfetch.dev/r/cash20)

## The EnsembleData plan table, and what each tier costs at full use

Units are a daily allowance, not a monthly pool. In a 30-day month, using every unit every day gives you the unit counts in the last column.

| Plan | Price per month | Units per day | Units per 30 days | Cost per 1,000 units at full use |
| --- | --- | --- | --- | --- |
| Free trial | $0 | 50 | 1,500 | — |
| Wood | $100 | 1,500 | 45,000 | $2.22 |
| Bronze | $200 | 5,000 | 150,000 | $1.33 |
| Silver | $400 | 11,000 | 330,000 | $1.21 |
| Gold | $800 | 25,000 | 750,000 | $1.07 |
| Platinum | $1,400 | 50,000 | 1,500,000 | $0.93 |
| Diamond | Custom quote | Custom | Custom | Not published |

The $2.22 per 1,000 units on Wood is the number most comparisons quote, and it is the best case: it assumes you burn the whole allowance every day of the month. Skip weekends and your real cost per unit rises by roughly the share of days you skipped.

## A unit is not a lookup: endpoints differ by 10x

EnsembleData prices each endpoint in its own currency, so the plan price only becomes a per-lookup price once you know which endpoint you're calling. From its published endpoint costs:

- TikTok user profile: 1 unit, which is about $2.22 per 1,000 profiles on Wood
- TikTok posts: 1 unit per 10 posts; 30 comments per 1 unit; a full post 2 units; 100 followers 2 units
- Instagram user info: 3 units, about $6.67 per 1,000 on Wood
- Instagram basic stats: 4 units, about $8.88 per 1,000
- Instagram detailed info including the 12 most recent posts: 10 units, about $22 per 1,000
- Instagram comments: 2 units per call (up to 50 comments with post details); YouTube comments 2 units
- YouTube channel videos, Shorts and streams: priced per 10 returned

Move up to Platinum and the same endpoints drop to about $0.93 (TikTok profile), $2.80 (Instagram user info) and $9.33 (Instagram detailed). The gap between a TikTok profile and an Instagram detailed profile stays roughly 10x on every tier.

The pattern matters more than any single number. If your workload is profile lookups on Instagram, you are buying the most expensive unit on the price list. If it is bulk TikTok post lists, you are buying close to the cheapest.

## The cost of an uneven month

This is where the daily reset stops being a footnote. A September 2026 test by the team at getanyapi sent 12 identical lookups (five TikTok profiles, five Instagram profiles, two TikTok post lists, on accounts like `khaby.lame`, `natgeo` and `nasa`) to three per-request APIs, and calculated the same 12 calls at 26 EnsembleData units. On Wood at full use that is about $0.058; on Platinum about $0.024.

Now the awkward part. Twenty thousand TikTok lookups spread across a month cost $6.00 at AnyAPI's published per-call rate of $0.30 per 1,000 TikTok profiles. On Wood the same 20,000 lookups cost $100, and no single day can exceed 1,500 units, so the work has to be spread whether you want it spread or not. Pulling 10,000 Instagram profiles in one day needs 30,000 units in that day, which means the $1,400 Platinum plan; the $800 Gold tier tops out at 25,000 units a day.

The reverse case is just as instructive: pay for Wood, use it on one day a month, and your effective rate is $200 per 1,000 Instagram profiles. You paid for 29 days of capacity you never touched.

## What Social Fetch charges, in full

Social Fetch sells credits from one workspace balance. There are two ways to buy them, and neither resets at midnight.

**Pay-as-you-go packs (one-time purchase, credits never expire):**

| Pack | Credits | Price | Per 1,000 credits | Buy |
| --- | --- | --- | --- | --- |
| Starter | 1,000 | $14 | $14.00 | [Start with the smallest pack](https://socialfetch.dev/r/cash20) |
| Project | 5,000 | $29 | $5.80 | [Buy the 5,000-credit pack](https://socialfetch.dev/r/cash20) |
| Growth | 25,000 | $59 | $2.36 | [Buy the 25,000-credit pack](https://socialfetch.dev/r/cash20) |
| Scale | 230,000 | $379 | $1.64 | [Buy the 230,000-credit pack](https://socialfetch.dev/r/cash20) |

**Monthly plans (optional subscription, included credits reset each billing period):**

| Plan | Credits per month | Monthly | Annual | Per 1,000 credits (monthly) | Buy |
| --- | --- | --- | --- | --- | --- |
| Starter | 18,000 | $29 | $310 | $1.61 | [Open the Starter monthly plan](https://socialfetch.dev/r/cash20) |
| Growth | 50,000 | $79 | $850 | $1.58 | [Open the Growth monthly plan](https://socialfetch.dev/r/cash20) |
| Scale | 150,000 | $225 | $2,430 | $1.50 | [Open the Scale monthly plan](https://socialfetch.dev/r/cash20) |

The Scale annual plan bills $2,430 for 1,800,000 credits a year, which the pricing page puts at $1.35 per 1,000. Seats come with the plan (1 on Starter, 5 on Growth, 25 on Scale) and Growth and Scale can add seats for $5 each per month. Annual plans carry unused credits into the next month, up to one month's allowance; monthly plans do not roll over. If rollover is the reason you are leaving a daily allowance, buy a pack, not a subscription.

Enterprise terms and invoicing start at 1M credits. There is no contractual SLA, and uptime is published separately.

## Turning credits into a per-lookup price

Social Fetch does not publish a single "per lookup" rate, because credit cost is per endpoint. Each response reports what the call charged in `meta.creditsCharged`, and each endpoint's cost is listed in its docs. That gives you a clean conversion:

- On the Growth pack, one credit costs $2.36 per 1,000. A 1-credit lookup is $2.36 per 1,000 lookups; a 3-credit lookup is $7.08 per 1,000.
- On the Scale pack, one credit costs $1.64 per 1,000, so a 1-credit lookup is $1.64 and a 3-credit lookup $4.92.

Set those against EnsembleData's $2.22 (TikTok profile) and $6.67 (Instagram user info) on Wood at full daily use, and the crossover depends entirely on what the endpoint you need costs in credits. Run two or three of your real calls through both, then buy the pack size that matches your monthly volume. 👉 [Open the pricing page and start with the free credits](https://socialfetch.dev/r/cash20)

What you get on the other side of the switch is coverage beyond the eight social networks EnsembleData serves: the published endpoint list spans social platforms with transcript endpoints for TikTok, Instagram, YouTube, Facebook and X, plus marketplaces, app stores, search and travel sites. If your pipeline mixes social data with, say, app store or listing data, one balance covers both.

Two honest caveats. Social Fetch charges for lookups that return `not_found`, `private` or `restricted`, since those are 200 responses rather than errors; only service failures are free, and an empty balance returns `402 insufficient_credits`. And there is no speed benchmark I can point to for it, so treat latency as something you measure yourself during a trial.

## Limits that aren't in the EnsembleData plan table

These are all in EnsembleData's documentation, and none of them appear next to the prices:

- **Empty results are charged.** Lookups that find nothing bill 1 unit: a missing TikTok user, a private Instagram account. Only failures caused by EnsembleData's own errors are free. Most comparison pages say "failed requests aren't charged" and stop there.
- **Hitting the daily cap returns status 495** until 00:00 UTC. Your retry logic has to handle a hard wall, not a rate-limit header.
- **TikTok followers stop at the 10,000 most recent**, and TikTok posts that TikTok restricts are skipped from user post lists. Follower-count work at scale needs a second source.
- **Instagram feed posts may not come back in chronological order** since October 2026, and the docs advise against relying on `oldest_timestamp`.
- **No ad library endpoints.** If competitive ad research is on your roadmap, nothing on the eight-platform list covers it.
- **The token goes in the query string** (`?token=`), which puts it in URLs, logs and shell history.
- **Instagram play counts are in-app only.** A Reel cross-posted to Facebook can show higher plays when logged in.

## Where staying on EnsembleData is the right call

Bulk feeds are genuinely cheap on EnsembleData: TikTok user posts cost 1 unit per 10 posts, and YouTube channel videos 1 unit per 10. At $2.22 per 1,000 units on Wood, 1,000 TikTok posts cost about $0.22. Nothing in a per-lookup model beats that for feed-style collection.

Two capabilities are also hard to replace. EnsembleData is the only service in this comparison that searches Twitch by keyword, and the only one that finds YouTube Shorts by the song they use. If either is in your product, the migration cost is not the code, it is the missing feature.

## The rest of the field, for reference

All prices below are from public pricing pages checked between September and November 2026, and none of these providers are linked here.

| Provider | Billing model | Verified price point | Fits when |
| --- | --- | --- | --- |
| AnyAPI | Per call | $0.30 per 1,000 TikTok profiles, $0.50 per 1,000 Instagram profiles | Volume arrives in spikes and you don't want unused capacity |
| ScrapeCreators | Prepaid credits, never expire | $47 for 25,000 credits | Raw objects across 20+ platforms, no rate limits |
| TikHub | Per request | $0.001 to $0.01 per request; tested profiles at about $1.00 per 1,000 | Chinese platforms: Douyin, Xiaohongshu, Weibo, Bilibili, Kuaishou |
| Data365 | Monthly credit plan | From €300 per month for one network and 500,000 credits; 1 credit per post | Scheduled whole-feed collection with date and language filters |
| SignalShelf | Prepaid credit packs | $0.95 per 1,000 credits (Starter) down to $0.50 (Scale) | Credit packs, header-based auth, wider non-social coverage |
| Tikultra | Per successful call, monthly quota | $1.22 per 1,000 entry, $0.67 at volume, $0.56 enterprise | Deep TikTok work: Shop, LIVE, publishing, DMs |
| HikerAPI | Prepaid balance, never expires | From $0.60 per 1,000 requests | Instagram depth: followers, stories, highlights, music |
| SocialCrawl | Per request, credits never expire | Most social reads 1 credit | One schema across 95 platforms and 801 endpoints |
| SociaVault | Prepaid packs, never expire | Packs from $29, 1 credit per request | Small one-off jobs, ad libraries, TikTok Shop |

## Which one to pick

**Stay on EnsembleData** if you pull the same profiles or post lists every day, your volume is steady, and you need Twitch keyword search or YouTube Shorts by song. The 10-posts-per-unit pricing is the reason to stay, and no credit pack I've seen undercuts it for that specific shape of work.

**Move to a credit balance** if any of these is true: your volume is uneven, you backfill thousands of profiles in a single afternoon, you need transcripts, or you want one balance across social and non-social sources. This is the case where paying $59 for 25,000 non-expiring credits beats $100 a month for a 1,500-a-day allowance you can't fully spend.

**Go elsewhere on purpose** for narrow jobs: TikHub for Chinese platforms, Data365 for scheduled feed collection, Tikultra for TikTok Shop and account actions, HikerAPI for Instagram stories and highlights.

## FAQ

**Do EnsembleData units roll over?**
No. Daily units reset every day at 00:00 UTC, so a plan is an allowance per day rather than a monthly pool.

**Does EnsembleData charge for failed or empty lookups?**
Requests that fail because of EnsembleData's own errors are free. A lookup that completes but finds nothing, such as a missing TikTok user or a private Instagram account, costs 1 unit.

**What plan do I need to pull 10,000 Instagram profiles in one day?**
At 3 units per user info call, that is 30,000 units in a single day, which requires Platinum at $1,400 for 50,000 units a day. Gold's 25,000 a day falls short.

**What breaks when I migrate?**
Four things: where the token lives (EnsembleData puts it in the query string), endpoint paths, response shape and cursor pagination, and any retry logic built around status 495. Budget a day for the mapping work and run both providers in parallel on a sample of accounts before you cut over.

**Is a credit pack actually cheaper than a daily plan?**
Only if you price your endpoints first. On the Growth pack a credit is $2.36 per 1,000, so a 3-credit call is $7.08 per 1,000 lookups, slightly above EnsembleData's $6.67 for Instagram user info on Wood at full daily use. A 1-credit call at $2.36 beats EnsembleData's $2.22 only marginally, and clearly wins the moment you can't use every unit every day. Pull the real per-endpoint costs, multiply, then decide.

Before you buy anything, confirm two things on the provider's own docs: the credit cost of each endpoint you actually call, and whether the endpoint you need exists at all, including transcript support for the platforms you care about. Those two answers decide the pack size, and the pack size decides whether the switch saves money. 👉 [Compare Social Fetch's packs against your own endpoint list](https://socialfetch.dev/r/cash20)
