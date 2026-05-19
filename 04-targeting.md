# Meta Ads targeting + budget pacing

## Campaign structure
```
Campaign:   Notary By The Bay — Local Awareness & Leads
└─ Ad Set:  Bay County — General Public (broad)
   ├─ Ad A: Kitchen-table image + Variant A copy + Headline 1
   └─ Ad B: Front-door image + Variant A copy + Headline 1
```

**One ad set, two ads.** Both ads same copy, different image. This is a clean image A/B test. Don't change copy and image simultaneously — you won't learn which moved the needle.

---

## Campaign settings

| Setting | Value |
|---|---|
| Objective | **Engagement** → Messages (if CTA is Send Message)<br>**Leads** → Instant Form (if you want to capture leads on Meta)<br>**Traffic** → Website (if CTA is Book/Call on her site) |
| Buying type | Auction |
| Special ad category | **None** — notary services are not housing/employment/credit/social-issue ads |
| Budget | $3.30/day at ad-set level (= ~$100/mo) |
| Schedule | Run continuously, no end date — pause manually after Phase 1 review |
| Optimization | Conversations (for Messages) or Link clicks (for Traffic) |
| Bid strategy | Highest volume (default) |

---

## Targeting

### Location
- **Bay County, Florida** — drop a pin on Panama City, set radius to **15 miles**
- Setting: "People living in this location" (not "recently in" — tourists ≠ customers)

### Age
- **30–65+** (life-event notarizations skew older; under-30 rarely needs POA/divorce work)

### Gender
- All

### Detailed targeting
**Include any of these interests/behaviors:**
- Power of attorney
- Estate planning
- Engaged (1 year)
- Newlyweds (within 1 year)
- Recently moved
- Homeowners
- Parents (all)
- Family caregivers (behaviors)

**Do NOT include:**
- "Divorce" or "divorced" — flagged as sensitive personal attribute
- Anything political or religious

### Detailed targeting expansion
**Turn OFF.** At $3.30/day, you want Meta tight to your defined audience. Expansion bleeds budget to lookalikes you can't evaluate.

### Languages
- English

---

## Audience size sanity check
After entering targeting, Ads Manager will show an estimated audience size. **Target: 25k–80k people.**

- < 25k = too narrow, will fatigue fast at this budget
- 25k–80k = healthy for $3.30/day, ~3–6 week run before fatigue
- &gt; 80k = too broad, you'll waste impressions on people unlikely to need a notary soon

If estimate is &gt; 80k, narrow age to 35–65 or remove "Parents (all)."

---

## Budget pacing across the month

| Week | Spend | Action |
|---|---|---|
| 1 | $23 | Launch both ads. Don't touch anything for 7 days — let Meta learn. |
| 2 | $23 | Review CTR, CPM, message-rate. **Kill loser, keep winner.** |
| 3 | $23 | Run winner only. Add retargeting ad set if &gt;500 link clicks accumulated. |
| 4 | $23 | Decision week: scale, iterate, or pivot. |

**Don't restart, edit, or tweak the ad set in week 1.** Every change resets Meta's learning phase and wastes 30–40% of the spend.

---

## Retargeting ad set (add in Week 3 if eligible)
Only launch if the page has 500+ link clicks or 1,000+ engagement events.

**Audience:**
- Custom audience: Website visitors, last 30 days (requires Meta Pixel)
- OR: People who engaged with your FB Page or IG account in last 30 days

**Copy variant for retargeting:**
> Still need a notary? I haven't gone anywhere — book a time and I'll come to you. Bay County, 7 days a week.

Budget: take $1/day from the prospecting ad set, leave $2.30/day on prospecting.

---

## What to monitor in Ads Manager

| Metric | Healthy range | Warning sign |
|---|---|---|
| **CPM** | $5–15 | &gt; $20 = audience too narrow or creative weak |
| **CTR (link)** | &gt; 1.0% | &lt; 0.6% = creative isn't landing |
| **Cost per messaging conversation** | $5–15 | &gt; $25 = funnel broken somewhere |
| **Frequency** | &lt; 3 (in 7 days) | &gt; 4 = audience fatigue, refresh creative |

Check these every **Monday morning**. Don't check more often — daily fluctuations are noise, and over-tweaking kills the algorithm's learning.

---

## How to actually launch (the click-by-click)
1. Go to https://business.facebook.com → Ads Manager
2. Make sure the right ad account is selected (top-left)
3. **+ Create** → Choose objective (see table above)
4. Name campaign: `NBTB-Bay-County-Prospecting-2026-05`
5. **Continue** → Ad Set level → set name, audience, budget, schedule, placements
6. **Continue** → Ad level → create Ad A
7. **+ Create new ad** at the ad set → create Ad B
8. **Review and Publish**

First-time approval can take 24 hours. Don't launch on a Friday afternoon.
