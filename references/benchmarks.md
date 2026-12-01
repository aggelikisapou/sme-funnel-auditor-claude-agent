# Benchmarks and Formulas Reference

Reference file for the `sme-funnel-auditor` skill. Load it before computing anything. All thresholds are **working heuristics for small Greek e-commerce SMEs**, not official industry statistics. The business owner should recalibrate them with their own history after a few audit cycles. Never present them as market facts.

## 1. The marketing funnel and the customer journey

The funnel has three stages, followed by two post-purchase stops. Each stage has its own KPIs.

| Journey stop | Funnel stage | Goal | Stage KPIs |
|---|---|---|---|
| 1 | Awareness | Customers get to know us | Impressions, reach, CPM |
| 2 | Consideration | Customers compare us | Clicks, CTR, engagement |
| 3 | Decision | Customers buy | Conversion Rate, CAC, ROI |
| 4 | Use and service (retention) | Customers are satisfied and buy again | Repeat purchase rate, review score |
| 5 | Recommendation (advocacy) | Customers recommend us | Referral orders, reviews, shares |

Stops 4 and 5 are not part of the paid funnel itself. They are the post-purchase follow-up: a satisfied customer buys again and recommends the brand.

## 2. KPI formulas (use exactly these)

| KPI | Formula | Required inputs | Unit |
|---|---|---|---|
| CTR | clicks / impressions x 100 | clicks, impressions | % |
| Conversion Rate | orders / clicks x 100 | orders, clicks | % |
| CAC (cost per new customer) | ad spend / new customers | ad spend, new customers | EUR |
| ROI (revenue basis) | (revenue - ad spend) / ad spend x 100 | revenue, ad spend | % |
| ROAS (supporting) | revenue / ad spend | revenue, ad spend | ratio |
| AOV (supporting) | revenue / orders | revenue, orders | EUR |
| Revenue per click (supporting) | revenue / clicks | revenue, clicks | EUR |
| CPM (supporting) | ad spend / impressions x 1000 | ad spend, impressions | EUR |
| Gross-profit ROI (only if gross margin is given) | (revenue x gross margin - ad spend) / ad spend x 100 | revenue, ad spend, gross margin % | % |

Rules:
- Compute with full precision and round only the displayed result: percentages and EUR amounts to 2 decimals, ratios to 2 decimals.
- Show every calculation with the numbers substituted, for example `400 / 80,000 x 100 = 0.50%`.
- Do not average percentages across campaigns. To combine campaigns, add the raw counts and spend first, then recompute. Do not combine CTR or Conversion Rate across channels at all, because their audiences differ. Combined ROI, CAC, spend and revenue are allowed.
- Orders are not new customers. If new customers are not given, CAC is `[MISSING]`. Never substitute orders for new customers.
- ROI on a revenue basis ignores product cost, shipping and fees. It is a screening metric. It is not profit.

## 3. Status rules (profitability)

Apply to ROI. If a gross margin was supplied, apply to gross-profit ROI instead and say so.

| Status | Rule | Meaning |
|---|---|---|
| `UNPROFITABLE - PAUSE` | ROI < 0% | Revenue does not even cover ad spend. No margin can fix this. Pause and fix before spending more. |
| `MARGINAL` | 0% <= ROI < 100% | Revenue covers ad spend, but may not cover product cost and fulfilment. Fix or test before scaling. |
| `PROFITABLE` | ROI >= 100% | Revenue is at least twice the spend. This leaves room for product cost, shipping and fees if gross margin is about 50% or higher. Still verify the real margin. |
| `MISSING DATA` | ROI cannot be computed | A required field is missing. Do not assign a profitability status. |

Why 100%: break-even ROAS equals 1 / gross margin. At a 50% gross margin, break-even ROAS is 2.00, which is ROI 100%. The line is a rule of thumb that assumes a typical margin. The human control gate must replace it with the real margin.

Margin check table (conditional, for illustration only; the real margin comes from the owner):

| Gross margin | Break-even ROAS (1 / margin) |
|---|---|
| 40% | 2.50 |
| 50% | 2.00 |
| 60% | 1.67 |
| 70% | 1.43 |

## 4. Stage health thresholds

| Metric | Weak | Acceptable | Strong |
|---|---|---|---|
| CTR (paid social or display) | < 1.00% | 1.00% to 2.00% | > 2.00% |
| CTR (search ads) | < 2.00% | 2.00% to 4.00% | > 4.00% |
| Conversion Rate (clicks to orders) | < 1.00% | 1.00% to 3.00% | > 3.00% |

Use the thresholds that match the channel. If the channel is unknown, use the paid social row and say so.

## 5. Bottleneck diagnostic rules

Check the rules in the order D1, D2a, D2, D3, D4 and stop at the first that matches. Name the stage where the funnel narrows. Boundary values (for example exactly 1.00%) belong to the "Acceptable" band.

| Rule | Condition | Narrowing point | Likely causes (state as hypotheses, not facts) |
|---|---|---|---|
| D1 | CTR weak | Awareness to Consideration | Message, hook or creative does not stop the scroll; wrong audience or context; weak call to action. Many people see the ad but few click. |
| D2a | CTR above 3.00% and Conversion Rate below 0.50% | Consideration to Decision | Curiosity clicks or accidental clicks; the promise in the ad does not match the landing page; conversion tracking failure. Check message-to-page match first, then tracking. |
| D2 | CTR acceptable or strong, Conversion Rate weak (and D2a did not match) | Consideration to Decision | Landing page, price, trust signals (reviews), shipping cost surprise, or checkout friction. People click but do not buy. |
| D3 | CTR and Conversion Rate both acceptable or strong, ROI below 100% | Economics, not the funnel | AOV too low, cost per click too high, price too low for the ad cost. |
| D4 | CTR and Conversion Rate both acceptable or strong, ROI at or above 100% | No leak in stages 1 to 3 | Move attention to stops 4 and 5 and to the scaling guardrail. |

If CTR or Conversion Rate is `[MISSING]`, diagnose only with the metrics that exist. Write "Diagnosis incomplete" and name the missing field.

## 6. Vanity metrics versus actionable metrics

| Class | Examples | How the audit treats them |
|---|---|---|
| Vanity metrics | Likes, followers gained, video views, comments, shares, saves, reach alone | List them, then dismiss them. They never influence the status or the budget advice. Many likes do not mean sales. |
| Diagnostic metrics | Impressions, clicks, CTR, engagement rate | Use them only to locate the funnel leak (Section 5). Clicks are not success. |
| Outcome metrics | Orders, new customers, revenue, Conversion Rate, CAC, ROI | These decide the status and the budget advice. |

## 7. Scaling guardrail (use when status is PROFITABLE)

Average ROI hides what the last euro earned. When spend and revenue are given per period (for example per week) and spend changed between periods, compute marginal ROAS:

`marginal ROAS = (revenue change) / (spend change)`

- Marginal ROAS below 1.00 means the extra spend returned less revenue than it cost. This is below break-even at any gross margin. Advise holding or reducing spend at the margin.
- Marginal ROAS between 1.00 and break-even ROAS means the extra spend may lose money after product cost. The real margin must decide.
- If periods are not given, state that diminishing returns cannot be tested and ask for a per-period breakdown.

Also compute the lowest gross margin at which the campaign still breaks even: `1 / ROAS x 100`. Present it as a conditional statement for the owner to check.

## 8. Multi-channel attribution caution

Each ad platform reports sales it claims for itself. Search ads often capture demand that social video created. A channel with a weak last-click ROI may still feed a strong one. Before moving budget between channels, the human manager should compare platform-reported orders with the shop's own order total.

## 9. Post-purchase actions (stops 4 and 5)

Choose one concrete action. It must name the timing, the channel, and one measure.

| Situation | Example action | Measure to track |
|---|---|---|
| New customers acquired, no repeat data | Thank-you and care email 3 to 5 days after delivery, with a review request | Review count, review score |
| Product is consumable or giftable | Refill or second-purchase email 2 to 4 weeks after delivery | Repeat purchase rate at 60 days |
| Satisfied customers exist | Referral code for the customer and the friend (amount set by the owner after the margin check) | Referral orders |

Marketing messages by email go only to people who agreed to receive them, with an unsubscribe link in each message.

## 10. Data rules

- Use only the data the user provides. Missing field means `[MISSING]`.
- Use only aggregated campaign metrics. Do not ask for names, emails, addresses or any personal customer data.
- Ad copy may use only product facts the user gave. Any other claim appears as a bracketed placeholder, for example `[delivery date]`.
