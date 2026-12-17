# Ad Campaign Planner: Paid Media Plan Template

By Sprites (sprites.ai), the AI ads agent

Interactive version: [sprites.ai/media-buyer/media-plan-template](https://www.sprites.ai/media-buyer/media-plan-template)

A media plan answers five things per channel: who you are buying, how much you spend and when, what result you expect at what cost, what you test, and what makes you move money. Build it from the client's own cost per result, not industry averages. This is the one-page version a client signs and a buyer can run from.

A spreadsheet version of the main table is in `ad-campaign-planner.csv` (same folder). Its example rows are the fictional Lumen Fitness plan, illustrative only: overwrite them.

All example numbers below use a fictional business ("Lumen Fitness") and are illustrative only.

## How to fill it in, in order

Most bad plans start at step 4, splitting money across channels before anyone knows what a result is worth.

1. **Economics.** Set the target cost per result from margin or customer value.
2. **History.** Pull 90 days of cost per result by campaign (CPA, ROAS, lost impression share to budget, frequency).
3. **Headroom.** Find lines limited by budget: Search campaigns losing impression share to budget at a good CPA, Meta ad sets already at target.
4. **Split.** Fund proven lines first, then learning floors, then tests.
5. **Flight.** Weight spend by week or month.
6. **Rules.** Write one move-money rule per line, with a window.
7. **Load.** Set budgets and monthly caps.
8. **Pace.** Check spend against the flight weekly.

New client with no history? Run the first 30 days as a paid test: two or three channels, even budgets above their learning floors, and a plan revision at day 30. Say so in the plan.

## 1. Goal and budget

| Field | Your answer | Example |
|---|---|---|
| Business objective (one) | | Trial sign-ups |
| Period | | Q1 (13 weeks) |
| Total budget | | $90,000 |
| Blended target cost per result | | $45 |
| Source of the target | | Customer value x close rate |
| Source of truth for results | | CRM-matched trial starts |

Target CPA is what the client can pay and still make money: average order value x margin for ecommerce, or customer value x close rate for lead gen. If last quarter ran at $52 and the economics say $45, the plan says $45 and month one is about closing the gap.

## 2. Budget by channel and line

One row per channel line. If a field is blank the plan is not finished; the blank ones are where the arguments happen in month two.

| Line | Objective | Audience | Budget | % of total | Daily avg | Primary KPI + target | Guardrail | Bid strategy | Creative | Test | Move money if | Measurement |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Google Search | | | | | | | | | | | | |
| Performance Max | | | | | | | | | | | | |
| Meta prospecting | | | | | | | | | | | | |
| Meta retargeting | | | | | | | | | | | | |
| LinkedIn / TikTok / Reddit | | | | | | | | | | | | |
| Test budget | | | | | | | | | | | | |
| **Total** | | | | 100% | | | | | | | | |

Example (illustrative, Lumen Fitness):

| Line | Q1 budget | Target CPA | Move money if |
|---|---|---|---|
| Google Search | $33,000 | $32 | Lost IS (budget) > 20% |
| Performance Max | $9,000 | $40 | CPA > $50 for 2 weeks |
| Meta prospecting | $30,000 | $45 | CPA > $55 for 7 days |
| Meta retargeting | $9,000 | $30 | Frequency > 6 in 7 days |
| Test budget | $9,000 | n/a | Test beats control |

### Splitting rules

- Fund lines with proven cost per result first. Search losing impression share to budget at a good CPA gets money first.
- Check learning floors. Meta says an ad set leaves learning after about 50 optimization events following its last significant edit. Rule of thumb: daily budget >= target CPA x 50 / 7. At a $45 target that is about $320 a day (illustrative). If the budget cannot fund the floor, run fewer ad sets, not smaller ones.
- Hold 10 to 20% for tests. A plan with no test line repeats last quarter.
- Retargeting is capped by audience size, not ambition. When frequency passes 5 or 6 in a week, extra money buys repeats.
- Never split evenly across channels. That is a political answer, not a plan.

## 3. KPI and guardrail by objective

Give every primary KPI a guardrail, because platforms optimize what you feed them. Cheap leads with a falling lead-to-customer rate are not a win.

| Objective | Primary KPI | Guardrail | Target from |
|---|---|---|---|
| Ecommerce sales | ROAS or cost per purchase | New-customer share | AOV x margin |
| Lead gen | Cost per qualified lead | Lead-to-customer rate | Customer value x close rate |
| B2B pipeline | Cost per opportunity | Opportunity-to-won | ACV x win rate |
| App installs | Cost per install | Day-7 retention | LTV by cohort |
| Awareness | CPM, reach | Frequency cap | Reach goal / budget |

Your KPIs:

| Line | Primary KPI | Target | Guardrail | Guardrail threshold |
|---|---|---|---|---|
| | | | | |

## 4. Flighting by week

Flighting is the shape of spend over time: always on, bursts, or weighted. Write the weights into the plan so pacing compares spend to the plan, not to an even split.

| Week | Weight % | Search | PMax | Meta prosp. | Meta retarg. | Tests | Total planned | Total actual |
|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | |
| 2 | | | | | | | | |
| 3 | | | | | | | | |
| 4 | | | | | | | | |
| 5-8 | | | | | | | | |
| 9-13 | | | | | | | | |

Platform mechanics to know before you shape it: Google says a campaign can spend up to two times its average daily budget on a given day and caps the month at 30.4 times the daily budget. Cut a daily budget mid-month and the month cap moves with it.

Weekly pacing read: planned to date vs actual to date per line. A line that is under because a bid change put it into learning is late, not saved.

## 5. Test plan

One hypothesis per line. Change one big thing a week.

| Line | Hypothesis | Control | Variant | Metric | Window | Decision rule |
|---|---|---|---|---|---|---|
| | | | | | | |

Example: Landing page B vs A on Search, metric trial start rate, 2 weeks, promote B only if it beats control CPA.

For Google Smart Bidding, judge over two conversion cycles or two weeks, whichever is longer (Google's guidance).

## 6. Social advertising plan

Paid social plans fail on creative, not budget. Name the new ads per month per line and the refresh trigger. The counts below are starting points for a mid-size budget, not platform rules; scale with spend.

| Platform | Objective | Audience | New ads a month | Refresh when | KPI |
|---|---|---|---|---|---|
| Meta prospecting | Sales or leads | Broad + Advantage+ audience | 8-12, 3 angles | CTR -20% vs first week | Cost per result |
| Meta retargeting | Sales or leads | Visitors 30d, engagers | 3-4 | Frequency > 5 in 7 days | Cost per result |
| TikTok | Conversions | Broad, 18-44 | 10-15 native videos | CTR down 3 days running | CPA |
| LinkedIn | Lead gen | Job title + company size | 4-6 | CTR -25% vs month one | Cost per qualified lead |
| Reddit | Traffic or leads | Communities + keywords | 4-6 | CTR flat 2 weeks | CPC, then CPL |

## 7. Naming convention

Names are what make reporting work. Use the same order at every level:

`[client]_[channel]_[objective]_[audience]_[offer]_[YYYYMM]`

| Level | Pattern | Example |
|---|---|---|
| Campaign | client_channel_objective_quarter | lumen_meta_trials_2027q1 |
| Ad set / ad group | audience_placement_geo | broad25-54_auto_3metro |
| Ad | angle_format_version | hookA_video15_v2 |
| UTM campaign | same as campaign name | lumen_meta_trials_2027q1 |

Keep UTMs identical to campaign names so analytics and ad platforms join without a lookup table.

## 8. Rules and reallocation

Write them now, while everyone is calm. A plan without reallocation rules turns every mid-month call into a negotiation. Each rule has a metric, a threshold, and a window: "If CPA is over $55 for 7 days" does not start fights; "if CPA is high" does.

| Line | Metric | Threshold | Window | Action |
|---|---|---|---|---|
| | | | | |

## Common mistakes

- Too many lines for the money: eight Meta ad sets on a small budget means none leave learning.
- Targets from benchmarks instead of the client's economics.
- Rules with no window.
- Changing everything at once.

## FAQ

**How often should I revise the plan?** Check spend against the flight weekly, apply move-money rules as they trigger, and revise the plan monthly or when the business changes.

**Media plan vs media buying plan?** Often the same thing. When they differ, the plan is strategy (channels, audiences, budget, KPIs) and the buying plan is execution detail. This template covers both.

---

## About Sprites

Sprites is the AI ads agent for Google, Meta, LinkedIn, TikTok and Reddit Ads. It researches, builds and launches campaigns, then optimizes them daily, and you approve every change. Over 10,000 users and 1000+ marketing teams; customers include Snapchat, ElevenLabs and Gameloft.

- Interactive media plan template: [sprites.ai/media-buyer/media-plan-template](https://www.sprites.ai/media-buyer/media-plan-template)
- Sprites: [sprites.ai](https://www.sprites.ai)
- Campaign budget allocator: [sprites.ai/tools/campaign-budget-allocator](https://www.sprites.ai/tools/campaign-budget-allocator)
- Ad naming generator: [sprites.ai/tools/ad-naming-generator](https://www.sprites.ai/tools/ad-naming-generator)
- UTM builder: [sprites.ai/tools/utm-builder](https://www.sprites.ai/tools/utm-builder)
