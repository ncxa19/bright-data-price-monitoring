# Best Proxies for Price Monitoring: Bright Data's Real Cost per 1,000 SKUs, the $499 Minimum Deposit, and When Datacenter IPs Are Enough

Large retailer catalogues and sites that actively fight scrapers are where Bright Data earns its price. Residential traffic lists at **$7.00/GB below 500 GB a month and $5.00/GB from 500 GB up**, against a **$499 minimum deposit**, with KYC before the residential network opens (checked December 7, 2026). If you're watching forty competitor SKUs on Shopify stores, that deposit buys bandwidth you'll never spend; a per-request scraping API or a cheap datacenter pool will cost you under $50 a month for the same job.

Below is the Bright Data price sheet I could verify line by line, two cost examples built from real page weights, the contract terms that quietly change the arithmetic, and where Oxylabs, Decodo, SOAX, Evomi, DataImpulse and Zyte fit.

> **Short version for most readers:** Bright Data for Amazon-, Walmart- and Target-scale catalogues and stubborn domains. Verified entry: $7.00/GB list under 500 GB/month, $5.00/GB above, $499 minimum deposit, KYC required. Under roughly 500 SKUs, price Bright Data's per-request products first, or a cheaper residential pool.
> 👉 [Check Bright Data's current residential pricing](https://get.brightdata.com/1i6720kvc3fm)

## Bright Data's plans and per-request products

Residential isn't sold as tidy monthly bundles. You open an account, top up against a minimum deposit, and the per-GB rate drops as monthly volume rises. The scraper products bill per request or per record instead, which matters a lot for small crawls.

| Product | Price (list, checked Dec 7, 2026) | Billing | Best for | Buy |
| --- | --- | --- | --- | --- |
| Residential proxies, pay as you go | $7.00/GB below 500 GB/month; $5.00/GB from 500 GB | Monthly, $499 minimum deposit, traffic expires after 30 days | Large retail catalogues, hard targets | [Residential plans](https://get.brightdata.com/1i6720kvc3fm) |
| Web Unlocker | $1.50 per 1,000 requests | Pay as you go | JS-heavy product pages you don't want to unblock yourself | [Web Unlocker pricing](https://get.brightdata.com/1i6720kvc3fm) |
| Scraper API (Amazon, Walmart) | $1.50 per 1,000 records; 5,000 free records/month | Pay per delivered record | Teams that want parsed price, seller and availability fields without maintaining parsers | [Scraper API details](https://get.brightdata.com/1i6720kvc3fm) |

Two caveats on that table. Autumn 2026 checks of the same page recorded an $8.00/GB list rate, so the number has moved recently; confirm it on the page before you build a budget. The page has also carried a 50%-off banner for the first months through that period, and the discount has historically applied for three months rather than permanently. Treat any promotional rate as a first-quarter price, not a run rate.

Its pricing page lists 400M+ IPs across 195 countries with country, state, city and ZIP targeting at no extra cost, and the Amazon and Walmart scrapers return structured fields (price, seller, availability, SKU) rather than raw HTML.

## The terms that decide whether Bright Data is worth it

**KYC is a real gate, not a checkbox.** Bright Data restricts residential network access to verified companies after human review, and the review can include a video call. Budget a day or two, and have your business details ready. Providers that vet customers are also vetting the pool your traffic shares, which is worth something when a retailer is deciding whether to serve you a real price.

**The $499 deposit is the number that surprises people.** At the $7.00/GB tier it covers about 71 GB. If your monthly crawl needs 15 GB, you've committed $499 to buy $105 of traffic.

**Traffic expires after 30 days.** Unused balance doesn't roll into next month, so a small, steady crawl pays the deposit rate on every gigabyte it actually uses. This is the single biggest reason a 200-SKU competitor check shouldn't start here.

**Targeting is free at Bright Data; that's not universal.** DataImpulse bills state-, city- and ASN-targeted traffic at double rate, and Evomi treats ZIP, ASN and ISP targeting as "expert filters" with cumulative multipliers up to 15×. If your price checks depend on delivery ZIPs, the headline per-GB rate is not your rate at the competitors.

👉 [See what the $499 deposit actually covers](https://get.brightdata.com/1i6720kvc3fm)

## What a price-monitoring proxy has to do

Three things, and only three that matter for buying decisions.

**Geographic accuracy.** Retailers localise prices by IP and by the delivery address you set inside the session. A crawl running from one office IP sees one version of the catalogue, and often the wrong one. A German price pulled through a US exit contaminates your time series permanently.

**Freshness.** Stale data is worse than no data, because it looks like a signal. Match check frequency to how often a SKU actually moves, not to what sounds thorough.

**Scale at a predictable cost.** Thousands to millions of page loads a day, repeated indefinitely, on a bill you can forecast.

The proxy type follows from those. Residential IPs are the default for large retailers because those sites filter datacenter ranges and localise aggressively. Datacenter IPs cost a fraction per GB and deserve a test before you assume you need residential: in Proxyway's November 2026 US Amazon test, one provider's shared datacenter pool scored 91.06% success against 90.78% for its residential pool. Scraping APIs bill per request and absorb the unblocking, which makes them cheaper than raw bandwidth when pages are heavy or protected.

Mobile proxies are rarely necessary. Proxyway's 2026 research found mobile beat residential by at most 5% on real targets and performed identically at worst, while Oxylabs lists mobile traffic at $7.50 down to $3.50 per GB.

## Two workloads, priced

Page weight drives everything here. With images, fonts and video blocked at request level, a retail product page lands around 450 KB. Skip the blocking and you can multiply that several times over.

**1,000 SKUs, checked once a day.** That's 30,000 page loads a month, or about 13.5 GB at 450 KB a page. Add 30% for retries and you're near 17.5 GB. On Bright Data's $7.00/GB tier that's $94.50 to $122 of traffic inside a $499 deposit that expires in 30 days, so the effective cost of the gigabyte you actually use lands around $28 to $36. The same 30,000 requests through Web Unlocker come to $45. Through Zyte API, published rates of $0.13 to $1.27 per 1,000 responses put it between $3.90 and $38.10 depending on page complexity.

**10,000 SKUs, checked four times a day.** That's 1.2M requests, 540 GB at 450 KB, or 702–756 GB with retries. At the $5.00/GB tier, residential costs **$2,700 to $3,780 a month**. Web Unlocker prices the same 1.2M requests at $1,800 before retries. If those pages are light JSON endpoints at 100 KB rather than rendered HTML, residential drops to 120 GB, or about $600, and per-GB billing wins outright.

That's the decision rule the per-GB tables in most buying guides skip: **measure your average page size and test whether the target needs browser rendering.** Heavy rendered pages favour per-request billing. Light endpoints favour bandwidth. Splitting the two, residential for the hard 20–30% of domains and datacenter for the rest, usually beats either extreme.

👉 [Price your own SKU list against the per-request products](https://get.brightdata.com/1i6720kvc3fm)

## Where Bright Data stops making sense

It's the right buy for teams tracking thousands of SKUs across Amazon, Walmart, Target, Best Buy or eBay, especially where the alternative is building and maintaining unblocking yourself. The ready-made Amazon and Walmart scrapers remove a chunk of engineering, and the IP pool handles the domains that block everything else.

It's the wrong buy for a seller checking a few dozen competitor pages, or for a catalogue where most domains are Shopify stores that accept datacenter traffic at a polite rate. The $499 deposit plus 30-day expiry turns a $30 problem into a $499 commitment.

KYC cuts both ways. If you're a registered business with a legitimate monitoring use case, it's a short form and a wait. If you're an individual researcher or a very early-stage project, it may be a hard stop, and a cheaper provider with lighter onboarding will get you running sooner.

## How the alternatives compare

Information only, checked against published pricing pages in November and December 2026. Rates shift; confirm before committing.

| Provider | Published entry price | Worth knowing |
| --- | --- | --- |
| Oxylabs | Starter from $15/month; residential around $6/GB on that plan, falling toward $2.50/GB at $2,500+/month | Free US ZIP targeting on any plan; Amazon non-JS scraping $0.50 down to $0.25 per 1,000 results, the lower rate at Enterprise volumes; reviews of the same page quote $5–$8/GB, so verify at checkout |
| Decodo | $11.25/month for 3 GB (~$3.75/GB) | 3-day trial with 100 MB; residential and cheap datacenter in one account, which suits the split approach above |
| SOAX | $5/GB for tier-1 countries, $2/GB for tier 3 on Sandbox | No free trial; ZIP-level targeting only from the $1,500 Scale tier up; plan credit expires after 60 days |
| Evomi | 100 GB for $49/month (~$0.49/GB) | ZIP, ASN and ISP targeting billed as "expert filters" with multipliers up to 15×, even though its pricing page calls targeting free; traffic doesn't roll over |
| DataImpulse | $1/GB | Traffic never expires; state, city and ASN targeting billed at double rate |
| Zyte API | $0.13–$1.27 per 1,000 HTTP responses pay as you go | From $0.06 per 1,000 at a $500 monthly commitment; $5 free credit for 30 days |

The pattern worth noticing: the cheapest headline per-GB rates come with targeting multipliers or expiring balances, and the cheapest per-request rates assume simple pages. Both push your real cost up from the advertised number.

## Getting prices you can trust

**Hold one sticky session per product run** so the IP, cookies and delivery ZIP stay together. Rotating mid-check produces prices from three different cities in one row of data.

**Set the delivery ZIP or store inside the site**, the way a shopper would, and keep those cookies for the run. Amazon, Walmart and Target tie some offers to a delivery address.

**Confirm the product before the price.** Match ASIN, SKU or GTIN, then seller, condition and pack size. A marketplace listing at 40% below everyone else is usually a different seller or a used unit.

**Record item price, shipping and tax as separate fields.** Amazon shows an estimated tax at checkout, and the rate depends on where the order ships from and to.

**Tier your frequency by observed volatility.** Scrape a sample of the catalogue frequently for two weeks, see how often values actually change, then set cadence per tier. Hourly checks on furniture that reprices weekly buy you 168 identical rows per SKU.

**Spot-check against a browser.** Twenty random prices a week, opened manually, is the cheapest quality control you can run. A 200 response proves nothing on its own; the number has to match what a shopper sees.

**Watch for poisoned data.** Some sites serve deliberately wrong prices to traffic they identify as bots instead of blocking it, and your logs look perfectly healthy. A study of 640,600+ free proxies (NDSS MADWeb 2024) found 16,923 of them manipulated content in transit. That's the argument for paid, vetted IPs and for alerting on price shifts that are too uniform to be real.

## FAQ

**Is price monitoring legal?** Monitoring publicly visible prices is generally permissible; scraping behind logins, paywalls or personal accounts carries considerably more risk. Honour robots.txt where it applies, keep request rates civil, read the target's terms, and get legal advice for your jurisdiction. Never mix reviewer usernames or seller contact details into a price dataset.

**How often should I check?** As often as prices actually move. Measure change frequency on a sample first, then set hourly checks for volatile marketplace SKUs and daily or weekly for the long tail.

**Residential or datacenter?** Test datacenter on each domain first. Many mid-size stores and Shopify shops serve server IPs fine. Move a domain to residential when you see block pages or CAPTCHAs, and fix your request rate before blaming the IP type.

**Do I need mobile proxies?** Almost never for price checks. The success-rate gain over residential is small and the per-GB cost is higher.

**Why does KYC keep coming up?** Residential networks route through consumer devices, so providers verify who's buying. Bright Data requires human-reviewed KYC for residential access; Oxylabs runs a form with risk-based ID escalation; Decodo screens every registration.

## Which one to buy

Tracking thousands of SKUs on major marketplaces, or hitting domains that block everything: Bright Data residential, and start at the 500 GB tier if your volume supports it, because the $7.00 rate nearly doubles your cost per gigabyte. Teams that want parsed fields without maintaining parsers should price the Amazon and Walmart scraper products against raw bandwidth first.

Under about 500 SKUs, or a catalogue dominated by lightly protected stores: skip the deposit. A per-request API or a $11–$50 residential plan from a cheaper provider will do the job, and you can revisit Bright Data when the catalogue grows into it.

Before you pay, confirm three things on the page: today's list rate per GB, whether a promotional rate is live and how long it lasts, and that your business can clear KYC. Those three decide more of your monthly bill than any feature comparison.

👉 [Start with Bright Data's current pricing and promo](https://get.brightdata.com/1i6720kvc3fm)
