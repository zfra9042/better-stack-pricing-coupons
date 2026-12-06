# Better Stack coupon code: is there a working code, how much does annual billing really save, and is the free plan enough? (Full price table plus the add-ons most buyers miss)

There is no working Better Stack coupon code. Better Stack doesn't publish promo codes on its own pages, and every "code" I could find traces back to either the free plan dressed up as a coupon or a discount claim with no terms, no code text and no expiry. What actually lowers the bill is the billing toggle: a Responder license is **$29 per license per month on annual billing and $34 month to month**.

Below is what the full price list looks like, which add-ons quietly multiply a bill, what a five-person team actually pays, and the four legitimate ways to spend less. None of them involve typing anything into a promo box.

> **Quick pick:** stay on the free tier (10 monitors, 10 heartbeats, one status page, 3-minute checks, no card) if you only need uptime checks and Slack or email alerts. The moment you need phone calls, SMS or an on-call rotation, buy Responder licenses on annual billing at $29 each. 👉 [See current Better Stack pricing](https://betterstack.com/pricing?ref=b-kaxc)

## The full price list, plan by plan

Better Stack doesn't sell "tiers" in the usual sense. There's a free plan, a per-person Responder license, and then a long list of metered or per-page add-ons. That structure is why coupon hunting is a dead end: there is no single "Pro plan" price for a 30% code to apply to.

| Plan or add-on | What you get | Billed yearly | Billed monthly | Open it |
| --- | --- | --- | --- | --- |
| Free | 10 monitors and 10 heartbeats, 1 status page, Slack and email alerts, 3-minute checks | $0 | $0 | [Start on the free plan](https://betterstack.com/pricing?ref=b-kaxc) |
| Responder license (per person) | On-call schedules, incident management, monitoring, status pages, unlimited phone and SMS alerts | $29/license/mo | $34/license/mo | [Check the Responder price](https://betterstack.com/pricing?ref=b-kaxc) |
| Extra 50 monitors | Uptime checks beyond the 10 included, sold in blocks of 50 | $21/mo | $25/mo | [See monitor add-on pricing](https://betterstack.com/pricing?ref=b-kaxc) |
| Extra 10 heartbeats | Cron and scheduled-job checks beyond the 10 included | $17/mo | $20/mo | [See heartbeat pricing](https://betterstack.com/pricing?ref=b-kaxc) |
| Extra public status page | Beyond the 1 included page | $12/mo | $15/mo | [See status page pricing](https://betterstack.com/pricing?ref=b-kaxc) |
| Extra 1,000 status subscribers | Beyond the 1,000 included | $40/mo | $40/mo | [See subscriber pricing](https://betterstack.com/pricing?ref=b-kaxc) |
| Slack or Teams incident workflows | Channel-per-incident and thread-based workflows, per responder | $9/license/mo | $9/license/mo | [See workflow pricing](https://betterstack.com/pricing?ref=b-kaxc) |

The free plan is more generous than most people expect, and the details matter:

- **10 monitors and 10 heartbeats**, checked every 3 minutes
- **1 status page** with 1,000 subscribers included
- **100,000 exceptions per month** for error tracking, 90-day retention
- **5,000 session replays per month**
- **3 GB of logs and 3 GB of traces**, each retained 3 days
- **30 GB of metrics**
- **3 GB of web events**, retained 3 days
- Slack and email alerts, unlimited team members on dashboards at no cost

What it doesn't include: phone and SMS alerts, 30-second check intervals, log retention past 3 days, and more than one status page.

## Log bundles, where the region changes the price

Logs, traces and metrics can be bought as fixed bundles instead of pure metered usage. Each bundle carries the same volume in all three products, with 30-day log retention.

| Bundle | Traces, logs, metrics each | EU yearly | EU monthly | US yearly | US monthly |
| --- | --- | --- | --- | --- | --- |
| Nano | 40 GB | $25 | $30 | $38 | $45 |
| Micro | 160 GB | $100 | $120 | $150 | $180 |
| Mega | 340 GB | $210 | $250 | $315 | $375 |
| Tera | 700 GB | $420 | $500 | $630 | $750 |

Singapore is priced higher again: the Nano bundle is $88 on annual billing and $105 monthly, and no larger bundles are listed for that region. Metered rates follow the same pattern. Log ingestion is **$0.10/GB in Europe, $0.15/GB in the US and $0.35/GB in Singapore**. Metrics retention runs $0.50, $0.75 and $1.75 per GB per month respectively.

Pick the region before you send data. Moving a log source between regions later is real work, and the price difference is not small at volume.

## Why every Better Stack coupon code you find falls apart

Better Stack publishes no promo code on its own pages, so any code in the wild came from somewhere else. Three patterns cover almost all of them.

**The "30% off store-wide" listing.** It usually appears on a coupon aggregator with a "verified 27 hours ago" badge and 800-plus uses. Open it and there's no code text, no eligible plan, no expiry and no terms. A percentage with nothing attached can't be applied to a pricing page built from per-license and per-GB line items.

**The "BETTERSTACK-FREE" code.** This one shows up on deal sites as a verified promo. The claim steps are: sign up with your email, create 10 monitors, receive notifications. That's the free plan. There is no checkout step where the string gets entered, because the free plan doesn't require payment details at all.

**The "6 months free Pro" listing.** At least one offer page still advertises this, then admits in its own body copy that Better Stack's pages don't confirm it and that the pricing page no longer has a plan called Pro. It doesn't. There's a free plan, Responder licenses and usage meters. Treat the six months as an unconfirmed third-party claim, not a discount you can plan around.

If a code appears in the future, it will be on the official pricing page or sent to existing accounts by email. Nothing else is verifiable.

## The four ways to actually pay less

**Annual billing.** The official wording is "Get ~2 months free." Run the numbers and it's a little less than that: 12 months at $34 is $408, 12 months at $29 is $348, a $60 gap worth about 1.8 months of the monthly price. Still the single biggest lever, and it's a toggle on the pricing page, not a code.

**The free plan.** For a marketing site, an API, a login flow and a handful of cron jobs, 10 monitors and 10 heartbeats cover it. Read the label though: Better Stack calls it "free for personal projects," and the public pages don't say whether a company can run production on it. Ask before you build a business dependency on it.

**Nonprofit pricing.** Registered 501(c)(3) organizations, or the international equivalent, can get **50% off the pay-as-you-go plan**. You email proof of status to hello@betterstack.com and the team reviews it, with eligibility granted at their discretion. That's an application, not a checkout code, and approval usually takes a few business days.

**The 60-day money-back guarantee.** The pricing page states a 60-day guarantee for most products, covering incident management, logs, metrics, traces, errors, RUM, session replay, error tracking, monitoring and status pages. That's a longer window than most SaaS refund policies, and it's the reason a paid plan is lower risk than it looks. 👉 [Review the plans and the guarantee](https://betterstack.com/pricing?ref=b-kaxc)

## What a real bill looks like

Take five responders on annual billing, 15 monitors, and 100 GB of logs a month in Europe. All figures below come from the published prices.

- Responders: 5 × $29 = **$145/month**
- Extra monitors: 5 over the included 10, but the smallest block is 50, so **$21/month** for the block
- Log ingestion: (100 GB − 3 GB included) × $0.10 = **$9.70/month**

Subtotal before retention: **$175.70/month**, or about $2,108 a year. Retention on those logs is billed separately at $0.05/GB per month in Europe, and the published page doesn't spell out how stored volume is counted, so budget for it as an unknown rather than zero.

Two things stand out in that math. First, the 50-monitor block means 20 monitors and 50 monitors cost exactly the same: one license plus one block, $50/month before usage. If you're near the boundary, there's no reason to hold back. Second, log volume, not seats, is what makes the bill unpredictable. A team that ships verbose application logs can spend more on ingestion than on all its responders combined. 👉 [Price your own responder and monitor mix](https://betterstack.com/pricing?ref=b-kaxc)

## Where the bill surprises people

**Status page extras are priced per page, and they stack.** One page is free. Removing the "Powered by Better Stack" footer is $208/month on annual billing ($250 monthly). Password protection is $42 ($50 monthly). IP allowlisting, single sign-on and sending email from your own domain are $208 each ($250 monthly), again per page. A white-labeled, password-protected customer page costs $250/month annually before you've added a single subscriber block. Keep the footer if the page is internal.

**Downgrading someone's role does not reduce your license count.** Admin, Team lead and Responder all consume a paid seat. Changing a person to Member or Billing admin is a permissions change only; the quantities live under Settings → Usage → Responders and have to be adjusted there. Teams discover this a month or two after an offboarding.

**Members can upgrade themselves by default.** Add a Member to an on-call schedule and Better Stack lets them take a paid Responder seat. If you don't want that, turn off "Can upgrade their seat to Responder" in the Member permissions.

**Pausing a metrics source doesn't stop the meter.** Existing metrics usage stays until retention clears the data. Deleting the source does reduce usage, because the data is no longer retained. Shortening retention, dropping unnecessary labels and scraping less often are the three levers that actually cut this line.

**Prices exclude tax.** Listed rates don't include taxes, duties or withholdings; those are the buyer's responsibility.

## FAQ

**Do I need a code to get the annual price?**
No. Switch the pricing page toggle from Monthly to Annually and the Responder rate drops from $34 to $29. There is no promo field in that flow.

**Is the free plan enough to run on?**
For personal projects, yes, and it's a working stack rather than a trial. The two limits that push teams to pay are alert channels (no phone or SMS without a Responder license) and 3-day retention on logs and traces, which means a Friday incident is gone by Tuesday.

**How does the refund work?**
The pricing page lists a 60-day money-back guarantee for most products. Keep the date of your first payment so you know where the window closes.

**Can I get a discount as a nonprofit?**
Yes, 50% off the pay-as-you-go plan for 501(c)(3) organizations and international equivalents. Email proof of status to hello@betterstack.com; approval is discretionary.

**Do team members who aren't on call cost anything?**
No. Only Admin, Team lead and Responder roles consume licenses. Everyone else gets dashboard and telemetry access free.

**Should I compare alternatives?**
Worth a quick look if error tracking is your main need rather than uptime and paging; Sentry's entry plan lists $26/month billed yearly with 50,000 errors, against Better Stack's 100,000 free exceptions but a broader product surface. If you only need a hosted status page, dedicated status page tools exist at lower entry prices. Neither case makes Better Stack expensive, it just makes it the wrong shape.

## How to decide

- **Basic uptime checks for a side project:** free plan. Don't buy anything.
- **You need a phone to ring at 3am:** one Responder license on annual billing, $29/month. Add the 50-monitor block at $21 if you're past 10 checks; 20 monitors and 50 cost the same.
- **Heavy logs or traces:** choose your region first, then compare metered ingestion against the Nano and Micro bundles. At 100 GB in Europe, metered beats Nano; at 40 GB, the bundle is simpler and cheaper than metered plus retention.
- **Customer-facing status page with your own branding:** budget the $208/month white-label line before you promise it to anyone.

Two things to confirm before you enter a card: whether the "personal projects" label on the free plan permits your commercial use, and whether the 60-day guarantee covers the specific products you're buying, since the pricing page says "most products" rather than all. Everything else on this page is published pricing. 👉 [Start with the free plan or switch to annual billing](https://betterstack.com/pricing?ref=b-kaxc)
