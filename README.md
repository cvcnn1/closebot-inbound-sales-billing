# Inbound AI Sales Agent: What It Handles, Where a Human Steps In, and How the Billing Actually Works (CloseBot Plans Compared)

An inbound AI sales agent takes the first reply, the pre-sales questions, the qualification questions and the handoff. It does not close deals. Where each vendor draws that line matters more than any demo, and so does the unit you pay in: per minute, per message, per project or per seat.

CloseBot is the text-channel option in this category. It answers SMS, email, web chat, Messenger, Instagram DMs and WhatsApp from inside your CRM, checks your calendar and books the appointment, and charges per message instead of per seat. On the current V2 product you bring your own OpenAI or Anthropic API key, so model spend lands on a separate bill from your subscription.

## The short version: which CloseBot plan most readers want

> If inbound reaches you as text in HubSpot or HighLevel, start on the **Free plan** (100 messages a month, free indefinitely, no card) and move to **Business** when volume passes that ceiling. Agencies building agents for clients want **Agency**: white-label client portal, re-billable message costs, unlimited team seats, 7-day trial.
>
> 👉 [Compare the current CloseBot plans and per-message rates](https://closebot.com/plans?fpr=li87)

## CloseBot's plans side by side

| Plan | Who it's built for | Message cost | Billing | Get started |
| --- | --- | --- | --- | --- |
| Free | Small businesses, low volume, one-person operations | 100 messages/month included; **$0.08 per message** above that | Monthly, no fee or commitment | [Start on the free plan](https://closebot.com/plans?fpr=li87) |
| Business | Businesses running their own agent at real volume | Message costs included up to your plan limit; overage draws from a wallet you top up | Monthly | [Check Business plan inclusions](https://closebot.com/plans?fpr=li87) |
| Agency | Agencies selling done-for-you agents to clients | **$0.012 per message**, re-billable at whatever markup you set | Monthly, 7-day trial | [Open the Agency plan signup](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Two things to know before you read a number into that table.

The plans page I checked lists what each tier includes and the per-message rates, but not a subscription figure for Business or Agency. I'm not going to invent one; budget from the message rates and confirm the plan fee at signup. The Agency rate also moved: the plans page currently shows $0.012 per message, while the April help doc still shows $0.006. Confirm which one applies to your account.

And the message rate is not your whole cost. CloseBot V2 requires your own AI provider keys, and Anthropic or OpenAI bills you directly for tokens. Knowledge library storage is charged on the text size of what you upload, roughly 1MB per 1,000 pages of text. One more quirk worth knowing: a message counts as one segment unless you build with the Agent Node, in which case you're billed token costs instead. A flow that leans hard on the Agent Node shifts spend from CloseBot's message fee onto your provider bill.

## What an inbound AI sales agent handles before a rep touches the lead

The work breaks into five steps, and every credible product in this category covers the same five.

**Engage immediately.** The agent replies the moment a lead arrives. On the phone side, Aircall describes its agent dialing a new HubSpot lead typically inside a minute, while the person is still on the page, with one retry if nobody picks up.

**Understand the need.** It reads what the buyer wrote or said, then decides which path applies: pricing question, technical question, ready to book, or wrong fit.

**Answer and recommend.** CloseBot pulls from your knowledge library and works through objections. Salesforce's Piper goes further on the web side, presenting slides and running live product demos during the conversation.

**Capture and qualify.** CloseBot checks calendar availability, offers slots conversationally, and writes fields back to your CRM. It can also tag contacts in HighLevel or add them to lists in HubSpot, send an email, or call an outside system through a custom tool.

**Hand off with context.** The rep should open a conversation that already has the answers, not a blank contact record. Aircall's version attaches the transcript and a summary, and assigns a callback task to the right person.

Piper's build splits this into four named subagents (Engage, Qualify, Nurture, Book meetings) and adds deterministic control through Agent Script for routing logic, qualification criteria and approval paths. That's a useful design idea regardless of which tool you pick: let the model reason where judgment helps, and hard-code the steps that must behave identically every time.

## Where the human gets called back in

This is the part comparison posts usually skip, and it's the part that decides whether your team trusts the thing after week two. Three models are in use.

**Approval before send.** Communication Square runs its inbound assistant inside Microsoft Teams, syncing new Microsoft co-sell referrals and inquiries every 30 minutes, drafting the first reply, then waiting. A person approves every first reply before it reaches the customer, using an adaptive card in a one-to-one chat. Every licence change gets the same treatment. The trade-off is latency and attention: somebody has to be on Teams. The payoff is that nothing unapproved goes out.

**Agent acts, team reviews after.** ElevenLabs built its own inbound SDR, "Jon," and reports that 78% of its qualification decisions require no human intervention. The remaining 22% are mostly false positives, cases where a lead should have been disqualified but wasn't. The team tuned the prompt to prefer that direction on purpose, and still reviews every AI decision before loosening further.

**Agent acts, humans close.** Mixdesk states the split plainly: AI handles first response, product questions, needs and recommendations, and lead details, while your team handles negotiation, complex deals, relationships and closing. Aircall's handoff is a live warm transfer with the transcript attached.

CloseBot's documented flow is the third model, with no approval gate in the middle. It replies, qualifies, books, cancels, reschedules, updates CRM fields and sends email on its own. If your buyers are enterprises that expect a human to sign off on every first touch, that autonomy is a mismatch. If your inbound is high-volume SMB chat at 11pm, it's the whole point.

## What each vendor charges per, and why that changes the comparison

Putting these on one page makes the structural difference obvious. These are list rates as published, and each vendor's customer results below are self-reported.

| Vendor | Billing unit | Published rate | Commitment |
| --- | --- | --- | --- |
| Aircall | Per minute | $250/mo for 1,000 minutes; $1,900/mo for 10,000 minutes; custom as low as $0.12/min | Monthly billing on an annual term |
| Communication Square | Project plus monthly operations | $14,900 pilot (4–6 weeks, shadow mode); $24,900–$49,900 production build (6–10 weeks); managed operations from $1,900/mo | Project fee plus monthly retainer |
| CloseBot | Per message | $0.08/message overage on Free; $0.012/message on Agency; included up to limit on Business | Monthly |
| Mixdesk | Free start, no per-seat fee | No public figure | Monthly |
| Salesforce Piper | Not published | Not published | Not published |

The arithmetic matters more than the headline rate. On CloseBot's Free plan, 500 messages in a month means 400 over the cap at $0.08, or **$32** in CloseBot fees, plus whatever your API key spend comes to. An agency running 5,000 messages pays $60 at $0.012 and can re-bill that to the client at a markup, with the client's wallet topping up through the agency's own Stripe account.

Aircall's 1,000-minute tier at $250 works out to $0.25 a minute before you use the overage rate, which is why the custom tier's $0.12 floor only shows up at volume. Note the commitment structure: monthly billing on an annual term is not the same as cancel-anytime monthly.

👉 [Check which CloseBot plan matches your monthly message volume](https://closebot.com/plans?fpr=li87)

## How long it takes to get live, and what usually goes wrong

Timelines in this market range from minutes to six weeks, and the gap tells you something about what you're buying.

Aircall ships templates with every account: add business details and qualifying questions, test, publish. Salesforce says Piper averages 45 days to production, which fits a system grounded in Customer 360 data and governed by permission sets. Communication Square quotes 4–6 weeks for a single-process pilot in shadow mode, 6–10 weeks for a production agent with integrations and approval paths.

CloseBot reviewers on G2 describe initial setup as taking minutes, with one noting that a single bot can serve multiple subaccounts without deploying separate instances. The same reviewer added the caveat worth repeating: it isn't something you switch on and expect perfect results from. The flow builder is where the work goes, and the debugging panel exists precisely because you're meant to test before deploying.

ElevenLabs published three lessons from running its own agent that apply to any platform here. It started with a low-latency model, found it unreliable at tool calling, and switched to a stronger one, which cut hallucinations like citing the wrong current year. Its prompt grew past 50 reviewed calls' worth of "if X then Y" edge cases, and bloat introduced new failures such as asking several questions at once. And when the agent runs a tool like a calendar lookup, users need a forced message telling them something is happening, or they sit in confusing silence.

## Who shouldn't buy CloseBot

If inbound means phone calls, CloseBot won't answer them. It's a text agent: SMS, email, web chat, Messenger, Instagram DM, WhatsApp, limited to the channels your CRM already supports. The documented workaround is to run a voice provider alongside it and save transcripts to contact fields so CloseBot can read them. That's a reasonable architecture, but it's two vendors and two bills.

If you need every outbound message approved by a named person before it sends, the Teams-approval model fits better. And if you need Piper-for-Sales-style participation in live Zoom meetings, that product isn't generally available yet; Salesforce has it planned for Q1 FY28.

## FAQ

**Is an inbound AI sales agent the same as an AI SDR?**
CloseBot argues the labels are interchangeable: AI SDR, AI BDR, AI setter and AI sales agent describe the same job, and the distinction that matters is chatbot versus agent, meaning scripted replies versus something that reasons and takes actions like booking a calendar. Communication Square draws the line differently, reserving "AI SDR" for tools that prospect and send outreach on their own, and calling its own product an inbound assistant because it only answers demand that already arrived. Both definitions are defensible. What you should check is whether the vendor's agent initiates contact or only responds to it, because that changes your compliance and brand risk.

**What happens when the AI qualifies someone wrong?**
Most systems skew toward letting a marginal lead through rather than losing it. ElevenLabs tuned its agent to prefer false positives over false negatives, on the logic that a wasted meeting beats a missed enterprise deal. Its false positives cluster around leads who can't confirm their expected volume or launch timing.

**Will it cover nights and weekends?**
That's the core promise. Aircall cites SJWD Water District handling 90% of after-hours calls automatically, and TripCity resolving 87% of calls without escalation. Those are vendor-published customer figures, described by Aircall itself as directional rather than commitments. CloseBot reviewers report 24/7/365 response as the main benefit.

**Can I test it without paying?**
CloseBot's Free plan stays free as long as you stay at or under 100 messages a month, with no card required. Agencies get a 7-day trial on the Agency plan. Aircall offers 100 free minutes.

**Does it work with my CRM?**
CloseBot has native HubSpot and HighLevel integrations, which is where most of its agency users live. Aircall pulls knowledge from Salesforce, Zendesk and HubSpot. If you're on something else, confirm the connection path before you buy rather than after.

## Picking one

Match the tool to the shape of your inbound, not to the demo.

If your leads arrive as chat and DMs inside HubSpot or HighLevel and you want costs that scale with volume rather than headcount, CloseBot's Free tier will tell you in a week whether the flow builder suits how your team thinks. Past 100 messages a month, Business removes the overage math. If you're an agency delivering agents to clients, Agency's re-billing and white-label portal are the reason to be there, and the 7-day trial covers a real build.

If inbound is phone calls, budget for a voice vendor alongside. If you need a person approving every first reply, look at the Teams-approval model. If you need an agent inside live sales meetings, wait for that capability to ship.

Two things to confirm before you enter a card: whether you're billed per message or per seat, and what the overage rate is once you pass your limit. CloseBot's overage sits at $0.08 a message on Free and draws from a wallet on Business, and your AI provider bills you separately for tokens on top of that.

👉 [Start on CloseBot's free plan and see the per-message rates for yourself](https://closebot.com/plans?fpr=li87)
