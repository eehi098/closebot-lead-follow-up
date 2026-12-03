# AI Lead Follow Up for Home Services: How Fast Should the First Reply Be, What Should the Retry Sequence Look Like, and Which CloseBot Plan Do You Actually Need?

CloseBot's Free plan costs $0 and lets you build and test an agent with no commitment. Paid plans come with a 7-day trial, and there are no refunds once you're billed. The Business tier runs on a 500-message monthly ceiling that you can raise.

That's most of the cost answer. What actually decides whether AI lead follow up works for a home services business is narrower than the plan name: how many seconds pass before the first reply, and what happens on the second, third and fourth attempt. Both of those are configurable, and both are where most contractors lose the job before price ever comes up.

> **Quick verdict:** A single-location HVAC, plumbing, roofing or electrical shop that already runs HighLevel or HubSpot should start on the **$0 Free plan**, build one agent for one lead source, and move to a Business plan only when the message ceiling or the lack of a white-label portal becomes a real constraint. Agencies reselling follow-up as a service need the Agency tier for re-billing and white-labeling. 👉 [See CloseBot's current plans and the 7-day trial](https://closebot.com/plans?fpr=li87)

## CloseBot's plans, side by side

CloseBot sells four tiers. The documentation describes three base plan types (Free, Business, Agency); the plans page adds a custom Growth tier for operations that need SLAs, compliance review or quarterly audits. Prices below are the ones CloseBot publishes.

| Plan | Who it's for | Core configuration | Price and billing | Start here |
| --- | --- | --- | --- | --- |
| **Free** | One-person shops, low volume, low complexity, anyone testing the builder | Build a custom agent, no fee or commitment. You supply your own AI provider key | **$0** base; you pay OpenAI/Anthropic token costs separately | [Free plan](https://closebot.com/plans?fpr=li87) |
| **Business** | A single business running agents on its own leads | 500 messages/month included, raisable monthly for bulk pricing. Message costs sit inside the plan price. No white-label or re-billing view | Monthly plan fee on a message ceiling; 2× overage rate drawn from your wallet if you exceed it | [Business plans](https://closebot.com/plans?fpr=li87) |
| **Agency** | Agencies building done-for-you AI agent services to resell | White-label client portal, re-bill all costs, up to 100k AI replies, unlimited team seats and training uploads, 50+ extra templates, 24/7 human support | **$0.012 per message**, re-billable at whatever markup you set; client wallets top up through your Stripe account | [Agency plan](https://closebot.com/plans?fpr=li87) |
| **Growth** | Operations needing SLAs, compliance, quarterly audits, high volume | Custom | Custom quote | [Growth tier](https://closebot.com/plans?fpr=li87) |

Two things in that table matter more than the rest.

The Business plan is priced by message ceiling, not by seat count, so the number you land on depends on how many conversations you expect. The overage rate is **2× the per-message rate** and comes out of a prepaid wallet, which is a reasonable design until you forget to top it up during a heat wave.

The Agency plan charges **$0.012 per message** and lets you re-bill it. If you're the contractor buying from an agency, that markup is baked into whatever they quote you, and it's worth knowing the underlying number before you negotiate.

## What the bill actually looks like

The plan fee is the smallest line on the invoice for most accounts. Four other charges decide the real monthly cost.

| Cost | How CloseBot handles it |
| --- | --- |
| **AI provider tokens** | CloseBot V2 requires your own OpenAI or Anthropic API key. Token spend goes to the provider, not to CloseBot, and it is not covered by any plan |
| **Message segments** | 1 message = 1 segment. Agent Node conversations bill token costs instead, which means a single message can consume several segments |
| **Overage** | Past your ceiling, per-message billing kicks in at a 2× rate, drawn from your wallet |
| **Knowledge library storage** | Billed on the text content size of an upload. Video is billed on its transcript, roughly 1MB of text per 1,000 pages |

The Agent Node line is the one that surprises people. It's the feature that replaces a dozen rigid conversation nodes with one AI node that reasons through the exchange, and it's the feature reviewers single out as the reason they stay. It also moves you from flat segment pricing onto token pricing, where a long, branching conversation with a homeowner comparing three quotes costs meaningfully more than a five-message booking.

Budget for the token bill. A busy HVAC shop running a few hundred conversations a month will spend more with OpenAI than with CloseBot.

## What a working AI lead follow up sequence for home services looks like

The first reply is one step. The rest is a schedule that keeps firing when nobody picks up.

One vendor page cites Harvard Business Review for the claim that the odds of reaching a new lead drop by a factor of 100 when you wait 30 minutes instead of 5. The original study isn't linked anywhere in that page, so treat the multiplier as directional rather than exact. The direction is not in dispute: whoever answers first gets the job, and a homeowner with no heat is calling three companies in the same ten minutes.

Here is the sequence that a competent setup runs, assembled from what the current vendors actually describe.

| Stage | Timing | What fires |
| --- | --- | --- |
| First response | Under 60 seconds | Text to a web form, text-back on a missed call, AI voice answer after hours |
| Qualification | 1 to 5 minutes | Trade-specific questions, then a hot / warm / cold score |
| Booking | 5 to 15 minutes | Two or three calendar slots offered, appointment written to the CRM, confirmation text sent, reminders at 24 hours and 1 hour |
| Retry | 15 minutes, 2 hours, next morning | Call, then a personalized SMS with a booking link between each attempt |
| Nurture | Day 1 to 30 | Day 1 helpful content, Day 3 review links, Day 7 a priced offer, Day 14 a check-in, Day 30 into database reactivation |
| Post-job | 24 hours to 90 days | Review request, then a referral ask, then a maintenance reminder at 90 days |

The retry row is the part worth copying verbatim. Three attempts spread across roughly eighteen hours, with a text between each one, is enough persistence to catch someone who was on a roof when you called, and not so much that you look unhinged. The sequence has to stop the moment the lead books, replies, or opts out. Any system that can't be configured to stop is a liability, not an asset.

Most contractors buy stage one and stop. The bookings live in stages four and five.

## Qualifying questions by trade

Generic "how can we help you today?" openers waste the one minute when the lead is still engaged. These are the question sets that map to how the work actually gets triaged.

**HVAC**
- Is this an emergency, or are you planning ahead?
- What's the system doing right now (no cooling, short cycling, leaking, noise)?
- When were you hoping to have someone out?

**Roofing**
- What type of damage are you seeing?
- Is there an active leak inside the house?
- When was the roof last inspected?

**Plumbing**
- Is water actively leaking right now?
- How long has this been going on?
- Is it affecting more than one fixture?

Each set produces a score. Hot leads route to a human or straight to a calendar slot; cold leads drop into the 30-day nurture track instead of burning a dispatcher's morning.

## Emergency calls need their own path

A no-heat call in January and a remodel inquiry are not the same lead, and a single qualification flow that treats them identically will either page a technician at 11pm for a quote request or leave a burst pipe in a queue.

The workable rule is keyword-based escalation. Phrases like "no heat," "water leak," "gas smell" and "storm damage" trigger an immediate handoff to the on-call technician through SMS and a phone tree, and the caller stays on the line with the AI until a human picks up. Everything else goes through normal qualification and booking.

This matters most for HVAC, plumbing and emergency roofing, where the job value is high and the homeowner is not comparing three quotes over a week. It matters much less for cleaning, pest control on a maintenance plan, or kitchen remodeling, where an after-hours call can safely wait until 8am and a text-back is the right response.

## TCPA, CASL, and the opt-out switch

Automated calling and texting in the US falls under the TCPA; in Canada it's CASL. Both apply to a follow-up sequence that dials a lead three times in eighteen hours, and both carry real penalties when a sequence ignores an opt-out.

Three settings to confirm before you switch anything to fully automatic:

1. **Retry intervals are configurable.** You need to be able to widen or drop the 15-minute and 2-hour attempts without rebuilding the flow.
2. **Opt-out stops everything.** A STOP reply or a verbal "don't call me again" has to kill the call sequence, the SMS sequence and the email sequence, not just the channel it arrived on.
3. **Every attempt is logged with a timestamp.** This is your evidence if a complaint ever lands.

CloseBot's own plans page doesn't market compliance tooling; the Growth tier lists compliance and quarterly audits as the reason to talk to sales. If you're running high volume across state lines, that conversation is worth having before you scale the retry logic. 👉 [Compare CloseBot's plans before you switch on automated retries](https://closebot.com/plans?fpr=li87)

## When you shouldn't buy full automation

The strongest argument against full automation comes from a vendor that stopped selling it. SoloMatic, which published one of the more detailed home-services follow-up frameworks, now states plainly that it no longer sells a managed follow-up system. Its agents draft responses for each stage from saved business facts, and a human approves anything that goes out.

That's a useful signal for two kinds of contractor. If you're a two-truck operation where the owner still quotes every job, a system that drafts the follow-up and waits for a thumbs-up will get used. A system that fires on its own will get switched off the first time it promises a $79 tune-up to someone who wanted a full system replacement.

If your average job is under a few hundred dollars and your leads mostly need a reminder rather than a conversation, you may not need an agent at all. Automated confirmation and reminder texts handle the no-show problem, which is a different problem from the slow-response problem, and they cost a fraction of a conversational AI. A simple SMS exchange (homeowner says the AC stopped last night, the system offers a next-day window, the homeowner picks noon, a reminder goes out the following morning) solves most of what a one-truck shop actually loses.

Where a full agent earns its fee is above roughly five figures of monthly lead volume, multiple lead sources, and at least one person whose job is to close rather than to dispatch.

## CloseBot vs. done-for-you AI follow-up services

Most of what ranks for this search is a managed service: you pay a retainer, someone builds the sequences, and you never touch the builder. CloseBot is the other model. It's a platform you configure, and the plans page states that 1,000+ agencies use it as the underlying tool for their own client offerings.

| Provider | Model | What's verified |
| --- | --- | --- |
| **CloseBot** | Self-serve platform | Agent builder with a flow editor and an Agent Node, native HubSpot and HighLevel integrations, white-label and re-billing on the Agency tier, free plan, 7-day paid trial, no refunds |
| **LeadsKing** | Managed service | Calls new leads within 30 to 60 seconds, retries at 15 minutes, 2 hours and the following morning with SMS between attempts, TCPA and CASL compliance claimed, no public pricing |
| **SoloMatic** | Hybrid | Five-stage framework from 60-second first response to 90-day maintenance reminders; no longer sells a managed follow-up system, now drafts with human approval |
| **FicientAI** | Managed service | Voice AI callback inside 30 seconds, WhatsApp dispatch, quote chasing, claims a 40% no-show reduction and 14 to 20 day go-live, no public pricing |
| **Aktify** | Managed service | SMS-first follow-up, claims under 60 seconds average response, calendar booking with confirmation and reminder texts, no public pricing |
| **Surge** | Agency | Home-services-only marketing agency, 60-second SMS and email first touch, multi-touch sequences, revenue attribution from lead to booked job, no public pricing |

The distinction that matters for your budget: with a managed service you're paying for someone else's configuration labor every month, and you don't own the build. With a platform you pay for usage and own the flows, but the first three weeks are yours to spend in the builder. Reviewers on G2 say exactly that. The flow builder gives micro-level control and the debugging panel lets you test before deploying, and the same reviewers note it "isn't something you can just switch on and expect perfect results." Onboarding takes real effort even with solid documentation.

The other recurring complaint in third-party reviews is reporting. Attributing a booked job to the bot versus a human callback is hard, and one reviewer called the pricing "definitely on the expensive side." If clean attribution is a hard requirement, test that before you commit to any platform.

## FAQ

**Can it handle leads that come in at night and on weekends?**
Yes, and that's the main reason contractors buy. An agent answers after hours, qualifies, and either books into the next open slot or texts a confirmation for a morning callback. The G2 reviews that mention after-hours coverage treat it as the single biggest operational win.

**Will it work with Angi and HomeAdvisor leads?**
The mechanics are the same as any other source: a new lead triggers a first response within a minute. One vendor describes qualifying marketplace leads before you pay for them, which is a product claim rather than a platform policy, so check the actual terms on your marketplace account. CloseBot connects natively to HubSpot and HighLevel, so a marketplace lead routed into either CRM can trigger an agent.

**Can the AI tell an emergency from a tire-kicker?**
With keyword escalation configured, yes. Without it, no. This is a setup decision, not a model capability.

**How big does my company need to be?**
If you're generating leads you can't call back within five minutes during business hours, you're big enough for at least a first-response and booking agent. Below that, reminder texts may cover most of the loss.

**Do I have to rebuild everything if I change CRMs?**
Within CloseBot's native integrations, switching between HubSpot and HighLevel means re-pointing the connection rather than rebuilding the agent. Legacy or custom systems are where reviewers report the most implementation friction.

**What happens if I go over my message limit?**
On Business plans, overage bills at 2× the per-message rate and is drawn from your wallet. Raising the ceiling before a seasonal peak is cheaper than paying overage through it.

## How to choose

Match the tier to what you're actually doing, not to how big you hope to be next year.

- **One agent, one lead source, testing whether this works at all:** Free plan, $0, your own API key. Build the qualification flow for your main trade, run it for two weeks, and watch the booking rate.
- **One business, several lead sources, retries and nurture running continuously:** Business plan. The 500-message ceiling is the number to watch, and the overage rate is the reason to raise it before peak season rather than after.
- **Selling follow-up to contractors as a service:** Agency plan. White-label portal, re-billing at your markup, $0.012 per message underneath.
- **Multi-location, multi-trade, or regulated enough to need audits:** Growth tier, quoted. Ask specifically what the SLA covers.

Two things to confirm before you enter a card. First, whether the plan includes your message volume or bills it on top, and whether your AI provider token spend is separate (on CloseBot, it always is). Second, how opt-outs and data ownership are handled, because a follow-up system you can't switch off cleanly is worse than no follow-up system.

Start on the free tier, build one sequence, and only pay once you've seen it book something. 👉 [Start with CloseBot's free plan and 7-day paid trial](https://closebot.com/plans?fpr=li87)
