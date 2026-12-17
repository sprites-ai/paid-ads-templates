# Meta Ads Audit Checklist (2026)

By Sprites (sprites.ai), the AI ads agent

Interactive version: [sprites.ai/ppc-audit/meta-ads](https://www.sprites.ai/ppc-audit/meta-ads)

A Meta ads audit runs in one order: measurement, then structure and budgets, then Advantage+ settings, audiences and placements, then creative. Each layer decides whether you can trust the next. A CPA built on double-counted purchases is fiction, and a creative test inside an ad set that never leaves learning proves nothing.

Many accounts that "stopped working" have a counting problem or too many ad sets splitting too little budget. New creative fixes neither.

## How to use this checklist

- Pull 90 days, not 30. The default attribution setting is 7-day click or 1-day view, so the last week is still filling in. Mark the last 7 days as partial.
- Budget two to three hours for an account with under 20 ad sets.
- Write every finding with the spend it touches. "Your pixel double-counts" lands differently as "$X of last month's spend was optimized on inflated numbers".
- Fix phases 1 to 3 before you trust anything after them.
- Platform rules below are as Meta describes them in its help and developer docs, Dec 2026. Labels move; confirm in Ads Manager.

## The seven phases, in order

| Phase | Step | Who does it |
|---|---|---|
| 1 | Measurement: pixel and CAPI dedup, event match quality, optimization event | You, with a developer |
| 2 | Attribution vs backend: Ads Manager against store or CRM, same days | You |
| 3 | Structure: ad sets per campaign, Learning limited share, overlap | Audit |
| 4 | Budgets: budget per ad set against target CPA, pacing | Audit |
| 5 | Audiences and placements: Advantage+ audience, exclusions, placement breakdown | Audit |
| 6 | Creative: spend concentration, frequency, CTR decay, the three rankings | Audit |
| 7 | Ranked plan: each fix with spend at risk, owner and date | You |

## Phase 1: Measurement (Events Manager)

Open Events Manager, pick the dataset, read the Overview for each event the campaigns optimize toward.

- [ ] Each optimized event arrives. Note whether it comes from the browser, the server, or both.
- [ ] If both, browser and server copies carry the same event name AND the same `event_id`, so Meta deduplicates them. A server Purchase without the ID is counted as a second purchase.
- [ ] Event match quality is 6.0 or higher on Purchase and Lead (Meta's developer docs score it 1 to 10 and recommend 6.0+). A Purchase at 4 is usually missing email or phone in the server payload.
- [ ] Purchase carries value and currency.
- [ ] Content IDs match the catalog (ecommerce).
- [ ] InitiateCheckout, AddToCart and ViewContent fire where they should. Write down any event that is "not sent".
- [ ] The optimization event is the one the client pays for. Add to cart on a sales goal, or form submit when only booked calls have value, will hit target and still lose money.

## Phase 2: Attribution against backend

- [ ] Take the last 7 complete days. Count purchases or leads in Ads Manager and orders or CRM records in the backend.
- [ ] They will never match exactly. If Meta claims more than the backend took, something counts twice. Go back to phase 1.
- [ ] Confirm the attribution setting matches the window in the client report.
- [ ] Record the gap as a percentage and apply it as a caveat to every CPA you quote.

Example (illustrative): Ads Manager 61 purchases, store 39 orders, same 7 days. Every CPA in the account is flattered until Purchase is deduplicated. Tell the client before the next report shows the drop, or the fix looks like a failure.

## Phase 3: Structure and learning phase

Meta's Help Center says an ad set generally leaves learning after about 50 optimization events following its last significant edit, and shows "Learning limited" in the Delivery column when it is unlikely to get there in a week.

- [ ] Sort ad sets by spend. Count how many carry Learning limited.
- [ ] If most spend sits in Learning limited ad sets, the account is fragmented. No bid or creative change fixes that. Consolidate.
- [ ] Open Activity history. List budget, pause and audience edits by date. An ad set edited every second day never stabilizes.
- [ ] Check overlap: the same broad audience in several ad sets splits the same people.
- [ ] Special ad category declared where required (credit, jobs, housing).
- [ ] Naming carries goal, audience, offer and date.

| Check | Good | Red flag |
|---|---|---|
| Learning limited share | Small share of spend | Most ad sets, most spend |
| Events per ad set (7 days) | About 50 | Single digits |
| Overlap | One job per ad set | Same audience in 5 ad sets |
| Edit frequency | A few a week | Budget edits daily |

## Phase 4: Budgets

The rule of thumb: an ad set needs roughly **target CPA x 50 / 7** per day to have a chance of leaving learning.

- [ ] For each ad set, compute that floor and compare with its daily budget.
- [ ] Daily budget is at least the floor, or the ad set is merged.
- [ ] No budget is under 1 target CPA per day.
- [ ] Ad sets in one campaign share a goal and one budget, rather than ten budgets of $25.
- [ ] Pacing against the monthly plan is on track.

Example (illustrative): at a $60 target CPA the floor is about $430 a day per ad set. Eleven ad sets sharing $310 a day cannot all learn. Three can get closer.

## Phase 5: Advantage+, audiences and placements

Meta renamed Advantage+ shopping campaigns to Advantage+ sales campaigns, and similar automation now sits under almost every objective. None of it is wrong by default. Write down which levers are on before you read a single number.

| Setting | What it does | Audit question |
|---|---|---|
| Advantage+ campaign budget | Moves budget between ad sets | Are the ad sets alike enough to share? |
| Advantage+ audience | Your targeting becomes a suggestion | Is new vs returning reported? |
| Advantage+ placements | Every placement eligible | Which placements take the spend? |
| Advantage+ creative | Meta adjusts crops, text, music | Has the brand signed off? |
| Audience segments | Defines existing customers | Is the customer list current? |
| Attribution setting | 7-day click or 1-day view default | Same window as the client report? |

- [ ] Every Advantage+ lever recorded as on or off, on purpose.
- [ ] Judge ad sets under an Advantage+ campaign budget at campaign level, not one by one.
- [ ] Customer list and exclusions reviewed this quarter. A 2023 list makes "new customer" numbers wrong.
- [ ] Placement breakdown reviewed. No placement wastes 10%+ of spend without results (a rule of thumb, not Meta's).
- [ ] Turn a setting off only when its breakdown shows spend going somewhere that does not convert. One setting at a time.

## Phase 6: Creative

- [ ] Sort ads by 30-day spend. If two ads take most of the budget (rule of thumb: top 2 ads under 60%), the account has two ads, not fourteen.
- [ ] Read frequency, CTR and cost per result week over week on the top ads. Fatigue shows as a sequence: frequency climbs, CTR follows it down, cost per result rises last.
- [ ] If CPM rises while CTR holds, the audience is saturating. That is a targeting fix, not a creative one.
- [ ] Check the three ad relevance diagnostics: Quality ranking, Engagement rate ranking, Conversion rate ranking (Above average, Average, Below average).
- [ ] Below average on conversion rate with average quality points at the landing page or the offer, not the ad.
- [ ] No Below average rankings on top spenders.
- [ ] Check ad rejections and limited delivery.

## Phase 7: The ranked plan

Give every campaign a verdict and the spend behind it: **Keep, Fix, Rebuild or Cut.** The total at the top is the money you looked at.

| Finding | 30d spend | Fix |
|---|---|---|
| Purchase counted twice (no event_id) | $31,500 | Dedupe pixel and CAPI |
| 6 of 11 ad sets Learning limited | $9,200 | Consolidate to 3 |
| Retargeting frequency 7.8 in 7 days | $3,100 | Shrink window, refresh |
| 2 of 14 ads take 81% of spend | $25,500 | Brief 4 new concepts |

Illustrative example account, not real results.

- [ ] Each finding has spend at risk, an owner and a date.
- [ ] Rank on corrected numbers, not as-reported.
- [ ] One change per week per campaign, so you know what caused what.

## Mistakes that send you after the wrong fix

| Mistake | Do instead |
|---|---|
| Judge CPA before tracking | Ads Manager vs backend, 7 days |
| Audit only the last 7 days | 90 days, last 7 marked partial |
| Rank ad sets under campaign budget | Judge at campaign level |
| Blame creative for high CPM | Flat CTR means audience saturation: widen or refresh the audience |
| Cut ads after 2 days | Wait for 1 to 2x target CPA spent |
| Restructure and refresh at once | One change per week per campaign |

## Cadence

Full audit when you take over an account and once a quarter after that. Tracking, frequency and creative decay need a weekly look in between, because a broken event or a tired top ad costs money every day.

## One-page tick list

- [ ] 1 Browser and server events dedupe
- [ ] 2 Event match quality 6.0+
- [ ] 3 Ads Manager does not exceed backend
- [ ] 4 Optimization event is the paid-for event
- [ ] 5 Learning limited is a minority of spend
- [ ] 6 Budget per ad set >= target CPA x 50 / 7
- [ ] 7 Advantage+ levers recorded
- [ ] 8 Exclusions and customer list current
- [ ] 9 Placement spend reviewed
- [ ] 10 Top 2 ads under 60% of spend
- [ ] 11 No 3-week decline in frequency, CTR, cost per result on top ads
- [ ] 12 Rankings and rejections clean on top spenders

---

## About Sprites

Sprites is the AI ads agent for Google, Meta, LinkedIn, TikTok and Reddit Ads. It researches, builds and launches campaigns, then optimizes them daily, and you approve every change. Over 10,000 users and 1000+ marketing teams; customers include Snapchat, ElevenLabs and Gameloft.

- Interactive Meta ads audit checklist: [sprites.ai/ppc-audit/meta-ads](https://www.sprites.ai/ppc-audit/meta-ads)
- Sprites: [sprites.ai](https://www.sprites.ai)
- More audit checklists: [sprites.ai/ppc-audit](https://www.sprites.ai/ppc-audit)
- Facebook ad fatigue: [sprites.ai/guides/facebook-ad-fatigue](https://www.sprites.ai/guides/facebook-ad-fatigue)
- The learning phase: [sprites.ai/guides/facebook-ads-learning-phase](https://www.sprites.ai/guides/facebook-ads-learning-phase)
