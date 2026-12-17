# Google Ads Audit Checklist: 5 Steps, in Order

By Sprites (sprites.ai), the AI ads agent

Interactive version: [sprites.ai/guides/google-ads-audit](https://www.sprites.ai/guides/google-ads-audit)

Audit conversions before you audit keywords. If the account cannot see a sale, every other opinion about bids and ads is a guess. The order is: conversions, search terms, structure, ads and landing pages, then the bid strategy.

Read-only access is enough. You need to be able to see conversion actions and search terms. A screenshot of the campaign table is not an audit.

## The audit, in order

| Step | Check | One-line rule |
|---|---|---|
| 1 | Conversions | Primary actions fire, and they are the actions you would pay for |
| 2 | Search terms | Sort by cost. Negate what spent and could not buy |
| 3 | Structure | One theme per ad group. Brand separated from prospecting |
| 4 | Ads and pages | The headline matches the query. The page matches the headline |
| 5 | Bids | Only after the four above. A smart strategy on bad conversions bids confidently wrong |

## Step 1: Conversions (start where the money is recorded)

Open the conversion actions list first.

- [ ] List every conversion action in the account.
- [ ] Mark which are primary and which are secondary.
- [ ] Check when each one last fired. Note any that are inactive or unverified.
- [ ] Confirm a purchase (or qualified lead) and a pageview are NOT both set to primary. Two primaries teach the bidder two different successes.
- [ ] Confirm the primary actions are the ones you would actually pay for.
- [ ] Compare reported conversions with the backend (orders, CRM records) for the same dates. If they disagree, stop and fix tracking before going further.
- [ ] Do not pause campaigns yet. Pausing campaigns before you understand them throws away the only evidence you have.

Notes column for this step:

| Conversion action | Primary? | Last fired | Matches backend? | Action |
|---|---|---|---|---|
| | | | | |

## Step 2: Search terms (the queries you actually bought)

Pull search terms for the last 30 days and sort by cost.

- [ ] Export the search terms report, last 30 days, sorted by cost descending.
- [ ] Mark every row that is not the offer.
- [ ] For each marked row, decide: exact negative, phrase negative, or a negative list for a whole theme.
- [ ] Add the negatives. This is the audit's first change. It does not need a new strategy.
- [ ] Note which match types created the bad rows, so you can fix the source and not only the symptom.
- [ ] Set a recurring review: search terms every week, because the waste arrives every week.

Working table:

| Search term | Cost | Conversions | Can it buy? | Negative type |
|---|---|---|---|---|
| | | | Y / N | exact / phrase / list |

First change to make: negatives on queries that spent and cannot buy, after you have confirmed conversions are real.

## Step 3: Structure

- [ ] Each ad group has one theme. If the keywords would need different ads, split the group.
- [ ] Brand traffic is separated from prospecting, so a good brand CPA does not hide a weak non-brand one.
- [ ] Campaigns that share a budget share a goal.
- [ ] Naming makes the theme obvious without opening the group.
- [ ] Ad groups that overlap on the same queries are merged or given negatives to separate them.

A clean structure makes the next audit easier: you can see which row is wasting money because each row means one thing. More: [sprites.ai/guides/google-ads-campaign-structure](https://www.sprites.ai/guides/google-ads-campaign-structure)

## Step 4: Ads and landing pages

- [ ] For the top queries by cost, read the ad headline. It should match the query.
- [ ] Open the landing page the click goes to. It should match the headline, with the same offer and the same words.
- [ ] Note any ad group where the destination does not match what the ad promises.
- [ ] Check Quality Score drivers only after the match is right: [sprites.ai/guides/google-ads-quality-score](https://www.sprites.ai/guides/google-ads-quality-score)

Working table:

| Top query | Ad headline | Landing page headline | Match? | Fix |
|---|---|---|---|---|
| | | | Y / N | |

## Step 5: Bid strategy

Only after steps 1 to 4.

- [ ] Conversions are trustworthy (step 1 passed).
- [ ] Wasted queries are negated (step 2 done).
- [ ] Structure lets the strategy learn on one theme at a time.
- [ ] If conversions are not trustworthy yet, leave the bid strategy alone. Changing it now only changes how confidently it bids on the wrong thing.

## What the audit should hand you

A short list, not a deck:

1. Negatives to add
2. Ad groups to merge
3. A landing page that does not match
4. A bid strategy to leave alone until conversions are trustworthy

A 40-page deck of observations is not an audit.

## Findings log

| # | Step | Finding | Spend touched | Fix | Owner | Date |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |

Write the spend each finding touches. A finding without a number gets deprioritized.

## How often

- Search terms: every week.
- The full pass, conversions through bids: once a month, or when CPA moves and stays moved.

## FAQ

**Can I audit an account I do not manage yet?** Yes. Read-only access is enough for the five steps, as long as you can see conversion actions and search terms.

**What is the first change?** Negatives on queries that spent and cannot buy, after you have confirmed conversions are real.

**Why conversions before keywords?** Bids, keywords and ads are all judged by conversions. If the signal is wrong, every conclusion built on it is wrong.

---

## About Sprites

Sprites is the AI ads agent for Google, Meta, LinkedIn, TikTok and Reddit Ads. It researches, builds and launches campaigns, then optimizes them daily, and you approve every change. Over 10,000 users and 1000+ marketing teams; customers include Snapchat, ElevenLabs and Gameloft.

- Interactive Google Ads audit guide: [sprites.ai/guides/google-ads-audit](https://www.sprites.ai/guides/google-ads-audit)
- Sprites: [sprites.ai](https://www.sprites.ai)
- All PPC audit checklists: [sprites.ai/ppc-audit](https://www.sprites.ai/ppc-audit)
- Campaign structure: [sprites.ai/guides/google-ads-campaign-structure](https://www.sprites.ai/guides/google-ads-campaign-structure)
- Quality Score: [sprites.ai/guides/google-ads-quality-score](https://www.sprites.ai/guides/google-ads-quality-score)
