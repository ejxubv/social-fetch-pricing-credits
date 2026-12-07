# Is Social Fetch Worth It? What $29 a Month Buys Now, Why Credits Aren't Requests, and Who Should Skip It (Full Plan Table)

Social Fetch is worth paying for when you need public social data from two or more platforms inside code, and it's a bad buy if you need one platform, anything behind a login, or a dashboard you can click through. Entry costs **$14** for a one-time pack of 1,000 credits; the plan most developers settle on is **Starter at $29 a month for 18,000 credits**. Both figures come from the vendor's pricing page as it reads today, and neither matches the numbers in the reviews published when the product launched.

Here's the current price sheet in full, the billing mechanics that decide whether your bill lands at $29 or $225, and the cases where an official API or a cheaper scraper is the better call.

> **Quick pick.** Testing or a one-off backfill: the $14 Starter pack, 1,000 credits, no expiry. Steady small-volume monitoring: Starter at $29/mo, 18,000 credits a month. Several platforms in production, or a second person on the account: Growth at $79/mo, 50,000 credits and 5 seats. New accounts get 100 free credits with no card, and 250 more if you save a card without being charged.
>
> 👉 [See the current Social Fetch plan pricing](https://socialfetch.dev/r/cash20)

## Every plan on the Social Fetch pricing page right now

Two different things are for sale, and they behave differently. Subscriptions come with credits that reset each billing period. One-time credit packs never expire. All paid tiers unlock the same platform APIs, so plans differ on volume, seats and effective rate, not on which endpoints you can reach.

| Plan | Credits | Price | Effective rate | Seats | Get it |
| --- | --- | --- | --- | --- | --- |
| Free (signup credits) | 100, plus 250 if you save a card | $0 | — | — | [Start with free credits](https://socialfetch.dev/r/cash20) |
| Starter | 18,000 / month | $29/mo or $310/yr | $1.61 per 1k | 1 | [See Starter](https://socialfetch.dev/r/cash20) |
| Growth | 50,000 / month | $79/mo or $850/yr | $1.58 per 1k | 5, extra seats $5/mo each | [See Growth](https://socialfetch.dev/r/cash20) |
| Scale | 150,000 / month | $225/mo or $2,430/yr | $1.50 per 1k monthly, $1.35 per 1k annual | 25, extra seats $5/mo each | [See Scale](https://socialfetch.dev/r/cash20) |
| Enterprise | 1M+ credits, custom terms | Quote | — | Custom | [See Enterprise terms](https://socialfetch.dev/r/cash20) |

Annual billing saves $38 on Starter, $98 on Growth and $270 on Scale against twelve monthly payments. One rollover rule splits the two billing cycles: monthly plan credits do not carry over, while annual plans carry unused credits into the next month, capped at one month's allowance.

If your usage is lumpy rather than steady, the packs are the other way to buy the same credits:

| Credit pack | Credits | Price | Per 1,000 credits | Get it |
| --- | --- | --- | --- | --- |
| Starter | 1,000 | $14 one-time | $14.00 | [See the $14 pack](https://socialfetch.dev/r/cash20) |
| Project | 5,000 | $29 one-time | $5.80 | [See the $29 pack](https://socialfetch.dev/r/cash20) |
| Growth | 25,000 | $59 one-time | $2.36 | [See the $59 pack](https://socialfetch.dev/r/cash20) |
| Scale | 230,000 | $379 one-time | $1.64 | [See the $379 pack](https://socialfetch.dev/r/cash20) |

Pack credits never expire, which makes them the sensible purchase for a research sprint, a one-time backfill, or a side project that runs hot for two weeks and then goes quiet for three months.

## The prices in the reviews you've already read are gone

An April 2026 review lists Starter at $25 for 10,000 credits, Growth at $99 for 50,000, Scale at $379 for 230,000 and a custom Business tier, and describes the whole model as pay-as-you-go with no subscription. That was accurate when it was written. Today $29 buys 18,000 credits a month, the $25 tier doesn't exist, and the monthly plan is the headline purchase rather than an optional extra. A directory page refreshed in November still shows Starter at 10,000 credits, now short by 8,000, and lists a $59 pay-as-you-go pack without saying it holds 25,000 credits.

The $14 starting price on Capterra is real, just mislabelled. It's the 1,000-credit Starter pack, a single purchase, not a subscription floor.

This matters for budgeting more than it looks. Build a spend model on the spring numbers and you'll be off by a wide margin in either direction, which is a strange thing to discover after you've wired the API into a pipeline.

## A credit is not a request, and that's what decides your bill

Social Fetch bills in credits, and each endpoint carries its own credit cost. Those costs are published on the docs page for the endpoint, listed in the `/llms-endpoints.txt` file the vendor maintains for coding agents, and returned with every response as `meta.creditsCharged`. So "$1.61 per 1,000" is a price per credit, not per call. A profile lookup and a transcript pull are not priced the same, and a search endpoint may cost more than a single-object fetch.

Two details in the pricing page change how you should size a plan:

- **Failed lookups still cost credits.** A handle that resolves to `not_found`, `private` or `restricted` returns HTTP 200, not an error, and gets charged. Check a list of 5,000 scraped handles and find that a third are dead or private, and you paid for all of them.
- **Auto-refill spends without asking.** Once a payment method is attached, the account buys a prepaid refill pack when the balance runs low. An empty balance returns `402 insufficient_credits` on metered routes, while `GET /v1/whoami` and `GET /v1/balance` are free.

The step that prevents a surprise: before choosing between 18,000, 50,000 and 150,000 credits, open the docs for the two or three endpoints you'll call most, read their credit cost, and multiply by your monthly volume. That number is your real baseline.

👉 [Check the current plan sizes and credit allowances](https://socialfetch.dev/r/cash20)

## What you get for the money

One API key, one JSON shape, and public data from 20+ platforms in the official wording, with TikTok, Instagram, YouTube, X, LinkedIn, Reddit, Facebook and Threads named explicitly. Profiles, posts, comments, video metadata, transcripts, engagement metrics, hashtag search and keyword search all come back through the same schema.

Transcripts cover YouTube, TikTok and Reels, and a July 2026 hands-on review timed a YouTube transcript at under two seconds with timecodes attached. For a content pipeline that has to mix a TikTok caption with a YouTube transcript and an Instagram comment count in one table, the normalization is the product. Writing three scrapers and a schema mapper is the alternative, and it's the part that breaks at 11pm when a selector moves.

Integration options are REST, an official TypeScript SDK, a hosted MCP server for agent workflows, and connectors for n8n and Make. A review from October 2026 counts 237 endpoints across six major platforms; other sources quote 13+, 20+ or 80+ depending on whether they're counting networks, endpoint variants or marketing copy, so treat the platform count as approximate and check your specific target platform in the docs before you commit.

## Where Social Fetch is weak

**Public data only.** No private accounts, no logged-in feeds, no Stories, no protected content. If your use case depends on any of those, this product can't serve it at any price.

**Rate limit claims conflict.** The vendor advertises no rate limits and no concurrency caps, and a November directory entry repeats that scheduled jobs run without throttling. A July 2026 test of 47 calls over three days reported hitting what looked like a throttling threshold around call 12 of an Instagram profile batch, with an error response that gave no retry-after guidance. The same review flags per-endpoint rate limits as vague or missing in the documentation. One test by one reviewer isn't proof of a systemic limit, but if you're planning a 500-request backfill, build in backoff and don't assume the no-limits line.

**No contractual SLA.** The pricing page says so directly; uptime is published on a reliability page instead. The 99.8% figure that reviews quote is a marketing number, not a commitment with credits attached.

**Small, young vendor.** Social Fetch launched in April 2026, is a UK company, and is built by a single maker who previously shipped Voice Gecko. Keeping parsers alive across 20+ platforms is exactly the kind of work that needs bodies on call. Any production pipeline worth building on it should keep a fallback provider within reach.

**No interface.** There's no dashboard to click through. Everything runs through API calls, the SDK, or the MCP server.

**Terms-of-service risk sits partly with you.** A UK/EU data processing addendum is published and there's a security page, but no third-party audits are listed. That's thin for enterprise procurement, and scraping public data under platform terms is a risk the buyer shares.

👉 [Compare the plans yourself before committing to a volume tier](https://socialfetch.dev/r/cash20)

## How it compares on price

Competitor figures below are from a July 2026 comparison and one October 2026 review. They're on different billing models, so read them as orientation, not as a like-for-like quote against Social Fetch's per-credit rate.

| Tool | Entry price | Platforms | Notable difference |
| --- | --- | --- | --- |
| Social Fetch | $14 one-time / $29 per month | 20+ | Unified JSON, transcripts, MCP server |
| Apify | $49/mo | 50+ | Actor-based configuration, YouTube transcripts only |
| PhantomBuster | $58/mo | 10+ | No-code GUI, no transcript support |
| Bright Data | $500/mo | Enterprise | Proxy network, heavy setup |
| TikHub | $0.50–$1.00 per 1k requests advertised | Not specified | Undercuts Social Fetch per request |

Apify wins on platform breadth and customization, at the cost of configuring each actor separately and a per-actor output format you'll normalize yourself. PhantomBuster is the pick for marketers who won't write code. Bright Data is enterprise proxy infrastructure with enterprise overhead. TikHub's advertised per-request rate is roughly a third of Social Fetch's Scale rate, so if you're moving millions of requests a month and don't need the unified schema, the math favors the cheaper option and you should check it.

The alternative nobody lists is the platform's own API. If you only need Reddit or YouTube, the official APIs are free or near-free at moderate volume, and a $29 subscription buys you nothing you can't get there.

## Which plan fits your workload

- **Prototyping or a single backfill:** the $14 pack, 1,000 credits. It's the cheapest paid tier and the credits don't rot while you build.
- **Comparing the two $29 options:** the Project pack gives 5,000 credits that never expire; the Starter plan gives 18,000 credits that reset monthly. If you'll burn 5,000 credits inside a month, take the subscription. If your usage is spread across a year, take the pack. Same price, 3.6x the credits, opposite expiry behavior.
- **Continuous monitoring at small volume:** Starter at $29/mo. Watch the reset rule if your traffic is spiky; unused monthly credits vanish.
- **Anyone who needs a second seat:** Starter includes one seat only. Growth at $79/mo brings 5 seats and 50,000 credits, and extra seats cost $5 each on Growth and Scale.
- **Production pipelines across several platforms:** Growth, or Scale at $225/mo if you're pushing past 50,000 credits. Annual Scale drops the effective rate to $1.35 per 1,000, which is the cheapest per-credit price on the sheet.
- **High-volume, price-sensitive scraping:** check TikHub's numbers first, then come back and compare against credits actually consumed per call rather than per request.

## Two things to confirm before you pay

First, the free credits. The pricing page currently offers 100 on signup with no card and 250 more if you save a card, but signup promotions move, and at least one November directory claims the free tier was removed entirely. Confirm what you're getting at the checkout screen rather than trusting a review.

Second, the credit cost of your specific endpoints. A plan sized on an assumed 1:1 credit-to-request ratio will be wrong, sometimes badly, and the only reliable source is the endpoint's own docs page or the `meta.creditsCharged` field in a live response.

Only need one platform with a solid official API? Skip Social Fetch and use the official API. Need private or logged-in data, or a point-and-click dashboard? Skip it too. Need public data from two or more platforms inside code, with one schema and someone else maintaining the parsers? Start with the $14 pack, measure what your endpoints actually cost, then move to Starter or Growth once you know your monthly credit burn.

👉 [See the current Social Fetch pricing and start with the free credits](https://socialfetch.dev/r/cash20)
