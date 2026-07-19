# Website Data Extraction API: Complete Guide to ScraperAPI — Which Plan Is Right for You, How Does the Credit System Actually Work, and Is It Worth the Price? (Includes Full Plan Comparison + Real Performance Benchmarks)

So you've decided you need a **website data extraction API** — something to handle proxy rotation, CAPTCHA bypassing, and JavaScript rendering so you don't have to build and babysit your own scraping infrastructure. You've landed on ScraperAPI as one of the front-runners, and now you're trying to figure out what it actually costs, which plan makes sense for your workload, and whether it's genuinely worth the money.

Fair enough. This guide is the one I wish existed when I first started digging into this space. We'll cover the real mechanics of how ScraperAPI's credit system works (it's more nuanced than the pricing page suggests), walk through every plan and what each one actually gets you, share real performance benchmarks, and help you figure out whether this is the right tool for your specific situation.

Let's get into it.

---

**What Is a Website Data Extraction API — And Why Do You Even Need One?**

Before we talk about ScraperAPI specifically, a quick level-set on what a website data extraction API actually does.

When you try to scrape data from a website at scale, you immediately run into three walls: **IP bans** (sites detect and block repeated requests from the same address), **CAPTCHA challenges** (anti-bot systems that require human-like responses), and **JavaScript rendering** (modern websites that don't send data in the initial HTML response — they load it dynamically via JS, meaning a basic HTTP request gets you an empty shell).

A website data extraction API handles all of this for you. You send a target URL; it routes the request through a pool of rotating proxy IPs, renders JavaScript if needed, solves CAPTCHAs, and returns the actual page HTML or structured JSON. You write the data extraction logic; the API handles the infrastructure chaos.

ScraperAPI is one of the most widely-used services in this category. Founded in 2018, it now processes over **36 billion API requests per month**, serves more than **10,000 companies** including Deloitte, Sony, and Alibaba, and operates a proxy pool of **40+ million IPs across 50+ countries**. In May 2026 it also acquired Traject Data — the company behind Rainforest API and SerpWow — extending its platform into structured SERP and ecommerce data products.

It's not the cheapest option, and it's not the highest-performing on every domain. But for a lot of developers building data pipelines at moderate scale, it hits a useful sweet spot between simplicity, reliability, and price.

👉 [Start your free 7-day trial with ScraperAPI — no credit card required](https://www.scraperapi.com/?fp_ref=coupons)

---

**The Credit System: The Part That Trips Everyone Up**

Here's the thing that almost every review of ScraperAPI gets wrong, or at least glosses over: **the headline credit number on any given plan is not the number of requests you'll actually get.**

ScraperAPI bills on "API credits," and every request costs some number of credits — but not all requests cost the same. The actual credit cost depends on two things: the domain you're scraping, and the feature parameters you enable.

**Domain-based multipliers (applied automatically):**

| Domain Type | Credits per Request | Examples |
|------------|--------------------|-----------------------------|
| Standard pages | 1 | Blogs, news, basic HTML |
| E-commerce | 5 | Amazon, eBay |
| Search engines | 25 | Google, Bing |
| Social media | 30 | LinkedIn |

**Parameter-based multipliers (opt-in):**

| Parameter | Extra Credits |
|-----------|--------------|
| `render=true` (JS rendering) | +10 |
| `premium=true` | +10 |
| `screenshot=true` | +10 |
| `ultra_premium=true` | +30 |
| `premium=true` + `render=true` | +25 total |
| `ultra_premium=true` + `render=true` | +75 total |
| Anti-bot bypass (Cloudflare, DataDome, PerimeterX) | +10 each |

That last combination is the kicker: `ultra_premium=true` + `render=true` costs **75 credits per request** — not 40 (which you'd expect from adding 30 + 10). The system is non-linear in a way that isn't obvious until you're watching your credit balance disappear mid-project.

Put it in concrete terms: the Hobby plan costs $49/month and comes with 100,000 credits. That sounds like 100,000 requests. But if you're scraping Amazon with JavaScript rendering enabled, each request costs 5 (Amazon domain) + 10 (render) = **15 credits**. Your 100,000-credit plan just became roughly **6,666 actual scrapes**.

The good news: ScraperAPI only charges for **successful requests** — 200 and 404 status codes. Failed scrapes don't burn your credits, so you're not paying for the API's own failures.

The equally important tool to know about: before you commit to any plan, use the **Domain Multiplier** in your dashboard or the `urlcost` API endpoint to check exactly what a request to your target URL will cost. Don't assume. Run the numbers first.

---

**ScraperAPI Plans: Full Breakdown (All Tiers)**

Here's the complete current plan lineup. I've included everything from the free tier all the way up to Enterprise — no omissions.

| Plan | Monthly Price | Annual Price (per mo) | API Credits/Month | Concurrent Threads | Geotargeting | PAYG Overage | Get Started |
|------|-------------|---------------------|------------------|--------------------|-------------|-------------|-------------|
| **Free** | $0 | — | 1,000 | 5 | None | No |  [Sign up free](https://www.scraperapi.com/?fp_ref=coupons) |
| **Hobby** | $49/mo | $44.10/mo | 100,000 | 20 | US & EU only | No |  [Get Hobby](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Startup** | $149/mo | $134.10/mo | 1,000,000 | 50 | US & EU only | No |  [Get Startup](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Business** | $299/mo | $269.10/mo | 3,000,000 | 100 | Global (50+ countries) | No |  [Get Business](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Scaling** ⭐ Most Popular | $475/mo | $427.50/mo | 5,000,000 | 200 | Global | Yes |  [Get Scaling](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Professional** | $975/mo | $877.50/mo | 10,500,000 | 300 | Global | Yes |  [Get Professional](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Advanced** | $1,975/mo | $1,777.50/mo | 21,500,000 | 500 | Global | Yes |  [Get Advanced](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 22,000,000+ | 500+ | Global + dedicated support | Yes |  [Contact Sales](https://www.scraperapi.com/?fp_ref=coupons) |

**A few details that aren't obvious from the table:**

- **Geotargeting is gated.** Hobby and Startup are locked to US & EU proxies only. If your website data extraction project needs country-level targeting beyond that, you need Business or above.
- **Pay-As-You-Go is a tier privilege.** On Hobby, Startup, and Business, if you run out of credits mid-cycle, your scraping stops. You either upgrade or wait for renewal. PAYG overflow only unlocks on Scaling ($475/mo) and above.
- **Credits do not roll over.** Whatever you don't use resets at billing renewal. Size your plan to your actual monthly consumption.
- **Unlimited analytics history** starts at the Business tier. Lower plans have a 30-day dashboard history cap.
- **Annual billing saves 10%** across every paid plan — no code needed, the discount is applied automatically at checkout.

In May 2026, ScraperAPI also introduced new **Growth plans** — the Professional ($975/mo, 10.5M credits, 300 threads) and Advanced ($1,975/mo, 21.5M credits, 500 threads) tiers — for teams that need high volume without going the custom Enterprise route. Both include PAYG overage and are available directly from the dashboard.

👉 [Compare all plans and start your free trial](https://www.scraperapi.com/?fp_ref=coupons)

---

**Which Plan Should You Actually Pick?**

This is usually more useful than the raw pricing table.

**Free tier (1,000 credits/mo, 5 threads):** Good for testing the API against your real targets before committing. Not enough for any kind of production workload, but don't skip this step — run your actual URLs through the domain cost estimator and see what your real credit consumption looks like.

**Hobby ($49/mo, 100K credits, 20 threads):** Right-sized for personal projects, side hustles, early prototypes, and low-frequency monitoring jobs. Scraping a handful of competitor product pages or tracking a few dozen SERP positions. Once you add rendering or start hitting Amazon regularly, the effective capacity shrinks fast — do the math for your specific use case.

**Startup ($149/mo, 1M credits, 50 threads):** The step up for small-team scraping operations, early-stage SaaS products, or agencies running jobs for a few clients. Still limited to US/EU proxies, which matters if your data needs have a geographic dimension.

**Business ($299/mo, 3M credits, 100 threads):** First tier with global geotargeting and unlimited analytics history. If you need country-level targeting anywhere outside the US and EU, this is where you need to be. Also the right tier if you're running production infrastructure that other parts of your business depend on.

**Scaling ($475/mo, 5M credits, 200 threads):** The "most popular" designation is probably accurate — this is where PAYG overage unlocks, meaning your scraping doesn't just stop if you exceed credits mid-month. For teams that have outgrown Business and can't afford to hit a wall mid-cycle.

**Professional and Advanced ($975–$1,975/mo):** High-volume, recurring jobs. Both include PAYG. At these price points, you're past the "which plan is right for me" conversation and into "how do we keep this running reliably at scale."

**Enterprise (custom):** Dedicated support team, custom credit volumes, Slack channel access, and negotiated pricing. If you're processing enterprise-level data volumes, reach out to sales directly.

---

**What ScraperAPI Is Actually Good At (And Where It Struggles)**

No website data extraction API performs consistently across all targets. Independent benchmarks from Scrapeway tell a fairly bimodal story for ScraperAPI.

**Strong performance:**
- **Amazon** (~98% success rate) — the structured data endpoints for Amazon are genuinely one of ScraperAPI's best features, returning comprehensive parsed JSON with 18+ fields per product
- **Zillow** (100% success rate) — real estate data extraction is a clear strength
- **Etsy** (~99% success rate)
- **Google SERP** — reliable, though at 25 credits per request it gets expensive at scale

**Weak or nonexistent performance:**
- **Instagram** — 0% success rate in independent testing
- **Twitter/X** — 0% success rate
- **Booking.com** — 0% success rate
- **LinkedIn** — technically 95% success, but at 30 credits per request, costs add up fast

There's also an important limitation: ScraperAPI explicitly **forbids scraping data behind login walls**. The `session_number` parameter handles IP persistence across a session, but it cannot fill forms, solve 2FA, or do anything that requires actual user authentication. If your website data extraction target requires a login, you need a different tool.

One more operational detail worth knowing: on difficult targets, ScraperAPI applies a **10-minute forced result cache**. If you're extracting time-sensitive data (live pricing, inventory levels), you may receive results that are up to 10 minutes stale. Factor that into your architecture.

---

**ScraperAPI's Structured Data Endpoints: When They're Worth It**

Beyond raw HTML scraping, ScraperAPI offers **18 structured data endpoints** across five platforms:

- **Amazon**: Product details by ASIN, search results, competitor offers — returns 18+ fields including price, reviews, BSR, seller info, images, and variants. Supports 21 regional marketplaces.
- **Google**: SERP (organic results, knowledge graph, videos, People Also Ask, pagination), Shopping, Maps, News, Jobs
- **Walmart**: Product, Search, Category, Reviews
- **eBay**: Product, Search
- **Redfin**: Search, Agent Details, Rental Properties, For Sale listings

These endpoints cost the same credits as regular scraping (5 for Amazon, 25 for Google SERP), but they return clean JSON instead of raw HTML — no parser to build, no selector to maintain when the site redesigns.

For small teams without dedicated developer capacity, the time savings justify the credit cost. For engineering teams scraping at high volume, it's worth doing the math: 5 credits per Amazon request vs. 1 credit for a raw request you parse yourself. The structured endpoints save development time; the raw approach saves credits. Your hourly developer cost vs. the credit cost difference determines which is cheaper for your situation.

---

**ScraperAPI vs. Competitors: Where Does It Actually Sit?**

There's no single "best" website data extraction API — it depends entirely on your target domains, required features, and budget. Here's an honest positioning:

- **vs. Bright Data**: Bright Data is the enterprise-grade option with the highest success rates across the broadest domain coverage (~98.87% in head-to-head benchmarks), but pricing starts higher and the model is less developer-friendly for getting started. ScraperAPI wins on ease of onboarding and self-serve access.

- **vs. Scrape.do**: Scrape.do is cheaper per request ($0.60/1K average vs. ScraperAPI's ~$4.25/1K average in the same benchmark) and showed better overall success rates in some third-party tests. Worth evaluating if budget is your primary constraint.

- **vs. ScrapingBee**: Similar developer experience and $49/mo entry point. ScrapingBee's pricing is more predictable for many workloads (JS rendering is default-on at 5 credits, not opt-in at 10), but you need to actively opt out of rendering to avoid spending credits unnecessarily.

- **vs. Oxylabs/Zyte**: Both are stronger on enterprise-grade infrastructure and broader domain coverage, but significantly more expensive and sales-led. ScraperAPI's self-serve model and transparent pricing are legitimate advantages for most mid-market teams.

The bottom line from independent multi-provider benchmarks: ScraperAPI's overall average success rate sits around 72–73% across all tested domains. That number is dragged down by the social media and travel verticals where it essentially doesn't work. On its supported targets (ecommerce, SERP, real estate), it performs reliably and the structured data endpoints are legitimately good.

---

**What Real Users Say**

The aggregate review picture is consistent:

- **Trustpilot**: 4.5/5 (42+ reviews)
- **G2**: 4.4/5
- **Capterra**: 4.6/5 (62 reviews), with Ease of Use at **4.9/5**

Common praise: documentation is clean, integration is simple (often just a proxy URL substitution in existing code), and the support team is responsive. The structured data endpoints for Amazon and SERP scraping get called out frequently as genuinely useful.

Common complaints: the credit multiplier system is less transparent than the headline numbers suggest, and costs can escalate quickly once you start mixing rendering and premium proxies on harder targets. A few users have also noted that credits disappear faster than expected, particularly when domain multipliers are applied automatically without prior awareness.

The key insight from the community: **run your specific targets through the domain cost estimator during the free trial before committing to any plan**. Your actual per-request cost may be 5x to 75x higher than the basic 1-credit rate, depending on what you're scraping.

---

**Free Trial and Getting Started**

ScraperAPI's onboarding is genuinely low-friction. You get:

- **1,000 free credits** just for signing up — no credit card required
- **7-day trial with 5,000 credits** to test the API against your real targets at slightly higher volume
- **7-day no-questions-asked refund** if you buy a plan and aren't satisfied

The trial is enough to meaningfully evaluate the service against your actual scraping targets. During the trial period:

1. Run requests against your real target URLs (not toy examples)
2. Use the Domain Multiplier in the dashboard to check credit costs per URL
3. Test with the parameters you'll actually need in production (`render=true`, `premium=true`, etc.)
4. Calculate your realistic monthly credit consumption and match it to a plan

Don't guess on plan sizing. The difference between "100,000 credits sounds like enough" and "I need 500,000 credits to get 100,000 actual scrapes" is where most first-time buyers get caught out.

👉 [Claim your free 7-day trial — 5,000 credits, no card needed](https://www.scraperapi.com/?fp_ref=coupons)

---

**Common Questions**

**Does every API request cost exactly 1 credit?**
No. The base rate is 1 credit for a standard unprotected page, but this is rarely what you'll actually pay at scale. Amazon costs 5 credits per request, Google SERP costs 25, LinkedIn costs 30. Adding JavaScript rendering adds 10 more. Combining ultra-premium proxies with rendering costs 75 credits per request. Use the domain cost estimator before running batch jobs.

**What happens when I run out of credits?**
On Hobby, Startup, and Business plans: your scraping stops. You can upgrade to the next tier or wait for renewal. On Scaling, Professional, Advanced, and Enterprise: a Pay-As-You-Go option activates, letting you continue scraping at a fixed per-credit rate. You can set a spending cap to prevent surprise bills.

**Can I cancel anytime?**
Yes — cancellation is available from the dashboard at any time. You won't be charged after cancelling.

**Is there a refund policy?**
Yes — 7-day no-questions-asked refund. Contact support if you need it.

**Does ScraperAPI work for scraping sites that require login?**
No. ScraperAPI explicitly prohibits scraping behind authentication walls. It supports session persistence (same IP across requests via `session_number`), but it cannot handle logins, form fills, or 2FA. For those use cases, you need a browser-based automation tool that operates within your own authenticated session.

**Is there a discount for annual billing?**
Yes — 10% off every paid plan when you choose annual billing. Applied automatically at checkout, no promo code needed.

---

**Bottom Line**

If you're building a developer-driven website data extraction pipeline targeting mainstream sources — ecommerce sites, search engines, real estate platforms — ScraperAPI is a genuinely solid starting point. The infrastructure is proven, the documentation is developer-friendly, and the structured data endpoints for Amazon and Google SERP are among the cleanest in the market.

The important thing to internalize before you spend any money: **the credit number on the pricing page is not the number of scrapes you'll get.** Understand the multiplier system, run your real targets through the cost estimator during the free trial, and size your plan to your actual consumption — not the headline number.

Start with the free trial. Test against your real targets. Do the math. Then decide.

👉 [Start your free ScraperAPI trial — 5,000 credits, no credit card required](https://www.scraperapi.com/?fp_ref=coupons)

---

I now have all the data I need to write the complete, publish-ready article. Let me compose it now.

---

# Website Data Extraction API: The Complete ScraperAPI Guide — How Does the Credit System Actually Work, Which Plan Is Right for You, and Is It Worth the Price? (Full Plan Comparison, Real Benchmarks & Honest Verdict)

So you need a **website data extraction API**. You've done some searching, ScraperAPI keeps coming up, and now you're trying to figure out what it actually costs, which plan makes sense, and whether it'll do what you need it to do — without burning through your budget in the first week.

Good instinct to dig deeper before clicking "Start Trial." The pricing page looks clean and simple, but there's a layer underneath it that most reviews skip past, and missing it is exactly how people end up staring at an empty credit balance after scraping maybe 6,000 pages on a "100,000-credit" plan.

This guide covers all of it: what ScraperAPI is, how the credit system actually works, every plan and what each one really gets you, where the service performs well and where it doesn't, what real users say, and how it stacks up against the competition. By the end, you'll know exactly whether this is the right tool for your workflow — and if it is, which plan to start with.

---

**What Is a Website Data Extraction API, and Why Does ScraperAPI Exist?**

When you try to scrape data from websites at any real scale, you immediately hit the same three walls. First, **IP bans** — sites detect repeated requests from the same address and block you. Second, **CAPTCHA challenges** — anti-bot systems that require human-like responses to proceed. Third, **JavaScript rendering** — modern sites that don't put their data in the initial HTML at all; they load it dynamically via JavaScript, so a basic HTTP request returns a shell with nothing in it.

You can build infrastructure to handle all of this yourself — proxy pools, headless browsers, retry logic, CAPTCHA solvers. Plenty of teams do. But it's a maintenance burden that keeps growing as anti-bot defenses evolve, and it's time you're not spending on the actual product.

A website data extraction API handles that infrastructure for you. You send a target URL; the API routes it through rotating proxies, renders JavaScript if needed, bypasses CAPTCHAs, and hands you back the HTML or parsed JSON. You focus on the data logic; the API handles the chaos.

ScraperAPI is one of the most widely-used services in this space. It was founded in 2018, now processes over **36 billion API requests per month**, and serves more than **10,000 companies** — including names like Deloitte, Sony, and Alibaba. The proxy pool covers **40+ million IPs across 50+ countries**. In April 2026, the company also acquired Traject Data (the team behind Rainforest API and SerpWow), extending the platform into structured SERP and ecommerce data products.

👉 [Explore ScraperAPI and start your free trial here](https://www.scraperapi.com/?fp_ref=coupons)

---

**The Credit System: This Is the Part Most Reviews Don't Explain**

Here's the thing that catches almost every new ScraperAPI user off guard: the credit number on any pricing plan is **not** the number of requests you'll actually get.

ScraperAPI bills on a credit system where every request consumes some number of credits — but the amount varies depending on two factors: the domain you're scraping, and the parameters you use. These multiply against each other in ways that aren't immediately obvious from the pricing page.

**Domain-based multipliers** — these are applied *automatically* based on where you're sending requests:

| Domain Type | Credits per Request | Examples |
|---|---|---|
| Standard pages | 1 | Blogs, news sites, plain HTML |
| E-commerce | 5 | Amazon, eBay |
| Search engines | 25 | Google, Bing (all subdomains) |
| Social media | 30 | LinkedIn |

**Feature parameter multipliers** — these stack on top of the domain cost:

| Parameter | Extra Credits Added |
|---|---|
| `render=true` (JavaScript rendering) | +10 |
| `premium=true` (premium proxies) | +10 |
| `screenshot=true` | +10 |
| Anti-bot bypass (Cloudflare, DataDome, PerimeterX, Human) | +10 each |
| `ultra_premium=true` | +30 |
| `premium=true` + `render=true` combined | **+25 total** (not +20) |
| `ultra_premium=true` + `render=true` combined | **+75 total** (not +40) |

That last combination matters more than it looks. You'd expect `ultra_premium` (+30) and `render` (+10) to combine for +40 extra credits. They don't — it's 75. This non-linear stacking is buried in the documentation and is the main reason users report credits disappearing much faster than expected.

**What this means in practice for a $49/month Hobby plan:**

On a standard blog page with no special parameters: 100,000 credits = ~100,000 requests ✓  
On Amazon with JS rendering: 5 (domain) + 10 (render) = 15 credits per request = **~6,666 requests**  
On Google SERP: 25 credits per request = **~4,000 requests**  
On LinkedIn: 30 credits per request = **~3,333 requests**  
On a Cloudflare-protected site with `ultra_premium=true` + `render=true`: 75 credits per request = **~1,333 requests**

The headline says 100,000 credits. The reality depends entirely on your specific targets and what features you need. Before you commit to any paid plan, use the **Domain Multiplier tool** in your ScraperAPI dashboard — or the `urlcost` API endpoint — to check the exact credit cost for your actual target URLs. That step alone prevents the most common budget surprise.

One genuinely fair counterpoint: ScraperAPI only charges for **successful requests** (200 and 404 status codes). If the request fails, you don't pay for it. You're paying for data that was actually delivered, not for the API's own infrastructure struggles.

---

**Every ScraperAPI Plan, Fully Compared**

Here's the complete current plan lineup — every tier from free to enterprise, with all the details that matter.

| Plan | Monthly Price | Annual (per mo) | Credits/Month | Concurrent Threads | Geotargeting | Pay-As-You-Go | Get Started |
|---|---|---|---|---|---|---|---|
| **Free** | $0 | — | 1,000 | 5 | None | No |  [Sign up free](https://www.scraperapi.com/?fp_ref=coupons) |
| **Hobby** | $49 | $44.10 | 100,000 | 20 | US & EU only | No |  [Get Hobby plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Startup** | $149 | $134.10 | 1,000,000 | 50 | US & EU only | No |  [Get Startup plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Business** | $299 | $269.10 | 3,000,000 | 100 | Global (50+ countries) | No |  [Get Business plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Scaling** ⭐ | $475 | $427.50 | 5,000,000 | 200 | Global | **Yes** |  [Get Scaling plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Professional** | $975 | $877.50 | 10,500,000 | 300 | Global | **Yes** |  [Get Professional plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Advanced** | $1,975 | $1,777.50 | 21,500,000 | 500 | Global | **Yes** |  [Get Advanced plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 22,000,000+ | 500+ | Global + dedicated support | **Yes** |  [Contact Sales](https://www.scraperapi.com/?fp_ref=coupons) |

**Things the table doesn't tell you that you need to know:**

**Geotargeting is locked by tier.** Hobby and Startup are strictly US & EU proxies. If your website data extraction project requires country-level targeting in Asia, Latin America, or anywhere outside the EU, you need Business ($299/mo) or above. This is a hard limit, not a configuration option.

**Pay-As-You-Go is gated.** On Hobby, Startup, and Business — if you exhaust your credits mid-month, your scraping stops. Full stop. Your options are to upgrade tiers or wait for renewal. PAYG overflow only unlocks at Scaling ($475/mo) and above, where a configurable spending cap lets you keep running at a fixed per-credit overage rate.

**Credits expire.** Whatever you don't use resets at billing renewal. No accumulation, no rollover. Size your plan to your actual monthly consumption rather than buying "extra just in case."

**Analytics history differs by tier.** Hobby and Startup cap out at 30 days of dashboard history. Business and above get unlimited analytics history — relevant if you're running production infrastructure and need to look back further for debugging or auditing.

**The Professional and Advanced tiers are new.** In May 2026, ScraperAPI launched these Growth plans specifically for teams needing high volume without going full Enterprise. Professional offers 10.5M credits and 300 threads; Advanced offers 21.5M credits and 500 threads. Both include PAYG overflow and are accessible directly from the dashboard.

---

**Which Plan Actually Fits Your Situation?**

The right plan depends more on what you're scraping than on the credit number.

**Start with the free tier.** Always. Not because 1,000 credits will cover a real workload — they won't — but because this is how you find out your actual credit consumption rate before you pay for anything. Run your real target URLs through the domain cost estimator. Document which sites need rendering, which need premium proxies. That gives you real numbers to size against.

**Hobby ($49/mo)** is right for personal projects, early-stage prototypes, and low-frequency monitoring jobs — competitor pricing checks on a handful of products, SERP tracking for a small keyword set, basic market research automation. If your targets are standard HTML pages without heavy bot protection, 100,000 credits genuinely covers meaningful ground. Add Amazon or SERP scraping into the mix and the effective capacity drops fast; run the math first.

**Startup ($149/mo)** for small team operations that have grown past casual scraping — an early SaaS product's data layer, a small agency running scraping jobs for a handful of clients. The jump to 1M credits and 50 concurrent threads is meaningful. Still US/EU proxy only — factor that in if your data needs have a geographic dimension.

**Business ($299/mo)** is the tier where global geotargeting unlocks. If you need country-level targeting outside the US and EU — or you need unlimited analytics history, or you're running infrastructure that production systems depend on — this is the minimum viable plan. 100 concurrent threads is also a meaningful step up for parallelized workloads.

**Scaling ($475/mo)** is where most teams with serious but non-enterprise volume end up. The PAYG overage feature is the key reason: your scraping doesn't die mid-month if you miscalculate volume for a particular project. The safety valve alone justifies the jump from Business for teams that operate continuously.

**Professional and Advanced ($975/$1,975/mo)** for high-volume, recurring pipeline work. Both include PAYG. At these price points the conversation shifts from plan selection to operational reliability and throughput optimization.

**Enterprise** for teams at the 22M+ credit/month tier, or anyone needing dedicated support, a Slack channel with the ScraperAPI team, custom SLAs, and negotiated pricing.

---

**Where ScraperAPI Performs Well — And Where It Doesn't**

No website data extraction API handles all domains equally, and ScraperAPI is no exception. Independent benchmarks (Scrapeway, April 2026) show a clear pattern.

**Strong territory:**

- **Amazon** (~98% success rate) — the structured data endpoints are particularly good here, returning clean JSON with 18+ fields per product and supporting 21 regional marketplaces
- **Zillow** (100% success rate) — real estate is a standout vertical
- **Etsy** (~99% success rate) — ecommerce generally performs well
- **Google SERP** — reliable, though the 25 credit/request cost makes it expensive at volume
- **Standard HTML pages** — fast, high success rate, cheap at 1 credit per request

**Problem areas:**

- **Instagram** — 0% success rate in independent testing
- **Twitter/X** — 0% success rate
- **Booking.com** — 0% success rate
- **Realtor.com** — ~12% success rate, essentially unreliable
- **LinkedIn** — works at ~95%, but 30 credits per request means it's expensive for regular use

The pattern: ScraperAPI is strong on ecommerce and real estate, solid on search engines, and essentially useless on social media and some travel verticals. Before you commit your website data extraction pipeline to ScraperAPI, test your specific targets during the trial period. Don't assume uniform performance across all sites.

**Two operational details worth building into your architecture:**

1. ScraperAPI **explicitly prohibits scraping behind login walls**. The `session_number` parameter maintains IP persistence across multiple requests, but the API cannot handle authentication flows, form fills, or 2FA. If your target requires login, this tool won't work for that use case.

2. On difficult, heavily-protected targets, ScraperAPI may return results from a **10-minute forced cache**. If you're extracting live pricing, real-time inventory, or any time-sensitive data, test whether this is happening on your specific targets — stale data can matter a lot depending on the application.

---

**The Structured Data Endpoints: Worth the Extra Credits?**

ScraperAPI offers 18 structured data endpoints across five platforms that return clean, pre-parsed JSON instead of raw HTML. No parser to build, no CSS selectors to maintain when the site redesigns.

The current coverage:
- **Amazon**: Product details (by ASIN), search results, competitor offers — 18+ fields per product, 21 regional marketplaces
- **Google**: SERP (organic results, featured snippets, People Also Ask, knowledge graph, videos, pagination), Shopping, Maps, News, Jobs
- **Walmart**: Product, Search, Category, Reviews
- **eBay**: Product, Search
- **Redfin**: Search, Agent Details, Rental Properties, For Sale listings

These endpoints are available on all plans including the free tier, and they cost the same credits as regular scraping for those domains (5 for Amazon, 25 for Google).

The honest calculation: if you have developer capacity and are scraping at high volume, building your own parser on raw HTML (1 credit per request) can save significant credits vs. using the structured endpoint (5 credits for Amazon). The tradeoff is maintenance time — your parser breaks when the site changes; the structured endpoint is maintained by ScraperAPI. For small teams or anyone without dedicated engineering resources, the structured endpoints justify their cost. For high-volume technical teams, run the credit math and decide.

---

**ScraperAPI vs. The Competition: An Honest Take**

Here's roughly how ScraperAPI sits relative to the alternatives that come up most often in this category:

**vs. Bright Data**: Bright Data is the enterprise standard — ~98.87% average success rate across all tested domains in independent benchmarks, flat pricing regardless of rendering complexity, and coverage of verticals where ScraperAPI fails entirely. Starting costs are higher and the model is more sales-led. Right choice for teams where success rate is the top priority and budget is secondary.

**vs. Scrape.do**: In head-to-head benchmarks, Scrape.do has shown stronger success rates (~98.61% average) at a lower average cost per 1K requests (~$0.60 vs. ScraperAPI's ~$4.25 blended across tested domains). Worth a side-by-side trial if you're budget-sensitive and your targets overlap with Scrape.do's supported domains.

**vs. ScrapingBee**: Similar developer experience, similar $49/mo entry point. Key difference: ScrapingBee enables JavaScript rendering by default at 5 credits per request — meaning you need to actively opt out on plain HTML pages, or you'll spend 5x the credits unnecessarily. ScraperAPI's rendering is opt-in (`render=true`). Depending on your ratio of JS-heavy vs. plain pages, one model is cheaper than the other.

**vs. Oxylabs**: Significantly more expensive, bandwidth-based pricing (harder to predict), and more enterprise-oriented. Higher success rates across the board, but the cost structure is harder to manage for self-serve teams.

The practical summary: ScraperAPI's strongest competitive advantages are its **self-serve onboarding** (no sales call to get started, immediate access), **developer-friendly documentation**, and **strong structured data endpoints for Amazon and Google**. Where it falls short is social media coverage, some travel platforms, and average cost efficiency when multipliers kick in on complex targets.

---

**What Real Users Actually Say**

The aggregate review picture across platforms:

- **Trustpilot**: 4.5/5 — "responded to 100% of negative reviews"
- **G2**: 4.4/5
- **Capterra**: 4.6/5 overall — **Ease of Use rated 4.9/5** by actual customers

The recurring positive themes: clean documentation, genuinely simple integration (often just dropping ScraperAPI in as a proxy URL in existing code), and a responsive support team. Users on Capterra specifically call out how easy it is to upgrade or downgrade plans.

The recurring complaints: credit multiplier confusion is the most common issue — users who read the headline credit number and didn't account for domain-based and parameter-based multipliers ended up with unexpected bills. A few users also note that performance can be inconsistent on targets outside ScraperAPI's core strengths.

The most useful takeaway from community discussions: **use the Domain Multiplier in the dashboard before running any batch job**. It removes the guesswork on credit consumption and prevents the most common budget surprises.

---

**Free Trial, Discounts, and Getting Started**

ScraperAPI's entry path is genuinely low-friction:

- **Permanent free tier**: 1,000 credits/month, 5 concurrent connections — no credit card needed, no expiry
- **7-day trial**: 5,000 credits to test the service against real production targets
- **Annual billing**: 10% off every paid plan, applied automatically at checkout — no code needed
- **7-day refund policy**: Full refund, no questions asked, within 7 days of purchasing a plan

The right sequence when evaluating for a real project: sign up free → hit your actual target URLs during the trial → use the Domain Multiplier to record exact credit costs per request type → calculate realistic monthly consumption → match that to a plan. That approach takes 30 minutes and eliminates the most common reason people overspend or underbuy on their first plan.

👉 [Start your free trial — 5,000 credits, no credit card required](https://www.scraperapi.com/?fp_ref=coupons)

---

**Frequently Asked Questions**

**Does one request always cost one credit?**
No — not in practice for most production workloads. The base rate is 1 credit for a standard HTML page with no special parameters. Amazon costs 5 credits per request. Google and Bing SERP cost 25 credits. LinkedIn costs 30. Add JavaScript rendering (+10), premium proxies (+10), or anti-bot bypass (+10 each), and costs stack from there. Use the domain cost estimator before running batch jobs.

**What happens if I run out of credits mid-month?**
On Hobby, Startup, and Business: your API calls stop returning data until the next billing cycle. You can upgrade to the next tier from the dashboard. On Scaling, Professional, Advanced, and Enterprise: a Pay-As-You-Go option activates automatically at a fixed per-credit rate, with a configurable spending cap.

**Can I scrape sites that require login?**
No. ScraperAPI does not support authentication flows. The `session_number` parameter maintains IP persistence across requests, but it cannot log in to sites, fill forms, or handle 2FA. For login-gated targets, you need a browser-based tool that operates within an authenticated session.

**Is there a discount on annual billing?**
Yes — 10% off all paid plans, applied automatically when you select annual billing. No promo code needed.

**Can I cancel anytime?**
Yes — from the dashboard or by contacting support. No charge after cancellation.

**Do unused credits roll over?**
No — credits reset at each billing renewal. Size your plan to your actual consumption.

---

**The Bottom Line**

ScraperAPI is a well-built website data extraction API that makes the most sense for developer teams building data pipelines against well-supported targets — ecommerce, search engines, real estate. The structured data endpoints for Amazon and Google are genuinely among the best in the market, the documentation is clean, and the self-serve onboarding is faster than most competitors.

The one thing to internalize before you spend money: **the credit number on the pricing page is not the number of scrapes you'll get.** The multiplier system means that real capacity can be anywhere from 1x to 75x lower than the headline figure, depending on your targets and feature usage. Run your actual URLs through the domain cost estimator during the free trial. Match the math to a plan. Then decide.

For most teams doing serious website data extraction work against mainstream targets, ScraperAPI is a reasonable default. For social media targets or sites requiring login, look elsewhere. For anyone who isn't sure — the free trial costs nothing and tells you everything you need to know.

👉 [Claim your free ScraperAPI trial — no credit card, no commitment](https://www.scraperapi.com/?fp_ref=coupons)
