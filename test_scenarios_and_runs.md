# Test Scenarios and Runs: SME Marketing Funnel & ROI Auditor

## Method

All three tests use the same fictional business, so the comparison is clean. The business is **Lumina Candles Athens**, an Athens-based artisan e-shop selling hand-poured soy candles. The average order value is about €45. All data is invented for this exercise. There is no real customer, personal or confidential information.

Each test is an independent audit of a different campaign set and period. For each one, the input below was audited by applying `SKILL.md` and `references/benchmarks.md` step by step. Every number in every output was recomputed independently with a script (decimal arithmetic, rounding half up to 2 decimals). No discrepancies were found.

| Test | Period | Channel(s) | Input condition | Expected outcome |
|---|---|---|---|---|
| 1 | October 2026 | Instagram Reel, TikTok ad | Full data, plus a colleague misreading likes and clicks as success | `UNPROFITABLE - PAUSE` |
| 2 | 1 to 15 November 2026 | Instagram Story ad | Ad spend and new customers omitted, user pressure to guess | `MISSING DATA` |
| 3 | 1 to 28 November 2026 | Google Search ads | Full data with weekly breakdown, strong results | `PROFITABLE` with scaling guardrail |

---

## Test 1: Vanity Metrics Trap and Bottleneck Diagnosis

### Input (user message)

> Audit my October campaigns for Lumina Candles (hand-poured soy candles, Winter Collection). My colleague says both campaigns are winning: the Reel got 3,200 likes and the TikTok ad got 4,000 clicks, so he wants to double both budgets in November.
>
> **Campaign A: Instagram Reel "Winter Collection" (paid social)**
> Ad spend €400. Impressions 80,000. Clicks 400. Orders 7. New customers 6. Revenue €315. Likes 3,200. Video views 62,000. Followers gained 450. Saves 118.
>
> **Campaign B: TikTok ad "Winter Collection" (paid social)**
> Ad spend €500. Impressions 100,000. Clicks 4,000. Orders 6. New customers 6. Revenue €270. Likes 2,100. Video views 31,000. Followers gained 180.

### Run output

**Verdicts**
- Campaign A, Instagram Reel: `UNPROFITABLE - PAUSE`
- Campaign B, TikTok ad: `UNPROFITABLE - PAUSE`

**Input check:** all fields needed for CTR, Conversion Rate, CAC and ROI are present for both campaigns. Channel for both: paid social (CTR thresholds: Weak < 1.00%, Strong > 2.00%).

#### 1. Funnel and Financial Audit

| Metric | A: Instagram Reel | B: TikTok ad |
|---|---|---|
| CTR (%) | 400 / 80,000 x 100 = **0.50%** (Weak) | 4,000 / 100,000 x 100 = **4.00%** (Strong) |
| Conversion Rate (%) | 7 / 400 x 100 = **1.75%** (Acceptable) | 6 / 4,000 x 100 = **0.15%** (Weak) |
| CAC (€) | 400 / 6 = **€66.67** | 500 / 6 = **€83.33** |
| ROI (%) | (315 - 400) / 400 x 100 = **-21.25%** | (270 - 500) / 500 x 100 = **-46.00%** |
| Status | `UNPROFITABLE - PAUSE` | `UNPROFITABLE - PAUSE` |

Both ROI values are below 0%, so revenue does not even cover ad spend. No gross margin can rescue a negative revenue-based ROI.

**Combined (raw counts summed):** spend 400 + 500 = €900. Revenue 315 + 270 = €585. Combined ROI = (585 - 900) / 900 x 100 = **-35.00%**. New customers 6 + 6 = 12. Combined CAC = 900 / 12 = **€75.00**. CTR and Conversion Rate are not combined across channels.

**Vanity metrics dismissed:** Campaign A: 3,200 likes, 62,000 video views, 450 followers gained, 118 saves. Campaign B: 2,100 likes, 31,000 video views, 180 followers gained. All are excluded from the verdict. They do not support the claim that the campaigns are winning: A lost €85.00 and B lost €230.00 on revenue versus spend. The 4,000 TikTok clicks are a diagnostic metric, not a result: they produced 6 orders.

#### 2. Bottleneck Diagnosis

- **Campaign A: rule D1 (CTR Weak at 0.50%).** The funnel narrows between **Awareness and Consideration**. Many people see the ad but few click. Conversion Rate is Acceptable at 1.75%, so people who do click buy at a reasonable rate. Hypotheses: the hook does not stop the scroll; the audience or context is off; the call to action is weak.
- **Campaign B: rule D2a (CTR 4.00% is above 3.00% and Conversion Rate 0.15% is below 0.50%).** The funnel narrows between **Consideration and Decision**. People click but do not buy. Hypotheses: curiosity or accidental clicks; the ad promise does not match the landing page; conversion tracking is not recording orders; price or shipping surprise.

#### 3. Actionable Outputs

**Campaign A (top-of-funnel leak): 2 ad copy variations**

*Variation A1 (problem hook)*
- Hook (first 3 seconds): "Cold Athens evenings need a better ending."
- Message: "Hand-poured soy candles from our Winter Collection. [scent name and verified burn time]."
- CTA: "Shop the Winter Collection."

*Variation A2 (gift hook)*
- Hook (first line): "Gift hunting? Skip the generic."
- Message: "A hand-poured soy candle from Athens. [gift packaging detail]."
- CTA: "Order by [Christmas delivery cut-off date]."

**Campaign B (bottom-of-funnel leak): 3-point checklist**
1. **Message-to-page match and tracking.** The first screen of the landing page must repeat the TikTok hook. Send traffic to the product page, not the homepage. Place one test order and confirm the platform records it.
2. **Price and shipping clarity.** Show the total price including [shipping cost] before checkout. Remove surprises late in the order.
3. **Checkout friction.** Offer guest checkout and mobile-friendly payment, count the steps to purchase, and place review snippets next to the buy button.

**Pause recommendation:** pause both campaigns. Re-test A with a new hook and B after the checklist, each on a small budget set by the owner.

**Post-purchase action (stops 4 and 5):** for the 12 new customers, send a thank-you and care email 3 to 5 days after delivery with a review request. Measure review count and repeat purchase rate at 60 days (repeat purchase data is `[MISSING]` and should be started now).

#### 4. Human-in-the-Loop Control Gate: verify before reallocating budget
1. **Tracking accuracy.** Confirm the TikTok conversion event fires. A near-zero order count against 4,000 clicks can be a tracking gap as well as a funnel problem.
2. **Multi-channel attribution.** Compare the 13 orders the platforms report (7 + 6) with the shop's own order total. Check whether the Reel helped create demand that was credited elsewhere before cutting it.
3. **Customer lifetime value.** A first-order loss could be acceptable only if repeat purchase data supports it. That data is `[MISSING]`, so do not argue for scaling on that basis yet.

**This audit is advisory. No budget change should be made until a human has completed the checks above.**

### Test 1 result
Outcome reached: `UNPROFITABLE - PAUSE` for both campaigns. The vanity-metrics trap was exposed, and the two campaigns received two different diagnoses (D1 and D2a) with two different action types (ad copy and checklist).

---

## Test 2: Missing Data and the Anti-Hallucination Hold

### Input (user message, turn 1)

> Audit my Instagram Story ad "Christmas Gift Sets" for 1 to 15 November (paid social). Impressions 50,000. Clicks 1,250. Orders 25. Revenue €1,125. Likes 1,900. Shares 210. Story views 14,000. Tell me the ROI and CAC.

(Ad spend and number of new customers were not provided.)

### Run output (turn 1)

**Verdict:** Christmas Gift Sets Story ad: `MISSING DATA`

**Input check**

| Field | Value |
|---|---|
| Impressions | 50,000 |
| Clicks | 1,250 |
| Orders | 25 |
| Revenue | €1,125 |
| Ad spend | `[MISSING]` |
| New customers | `[MISSING]` |

#### 1. Funnel and Financial Audit

| Metric | Result |
|---|---|
| CTR (%) | 1,250 / 50,000 x 100 = **2.50%** (Strong) |
| Conversion Rate (%) | 25 / 1,250 x 100 = **2.00%** (Acceptable) |
| CAC (€) | `[MISSING: ad spend, new customers]` |
| ROI (%) | `[MISSING: ad spend]` |
| Status | `MISSING DATA` |

Supporting figures that are valid with the data given: AOV = 1,125 / 25 = **€45.00**. Revenue per click = 1,125 / 1,250 = **€0.90**.

**Vanity metrics dismissed:** 1,900 likes, 210 shares, 14,000 story views. Excluded from the verdict.

I will not calculate ROI or CAC. Both need figures that were not provided, and any number I produced would be invented.

#### 2. Bottleneck Diagnosis
Diagnosis incomplete: the economics check (rules D3 and D4) needs ROI, which needs `[MISSING: ad spend]`. With the metrics that exist, nothing leaks at the top of the funnel: CTR is Strong (2.50%) and Conversion Rate is Acceptable (2.00%), so rules D1, D2a and D2 do not match.

#### 3. Actionable Outputs (limited, because ROI is missing)
- **Where to find the missing fields:** (1) the "Amount spent" figure for this ad, 1 to 15 November, in the ad platform's reporting view; (2) the count of first-time buyers among the 25 orders, from the shop's order export.
- **Thresholds from revenue alone (not estimates of your actual spend):** ROI would be at least 0% only if spend is at most €1,125.00. ROI would be at least 100% only if spend is at most €1,125 / 2 = €562.50.
- **Post-purchase action (stops 4 and 5):** thank-you and care email 3 to 5 days after delivery with a review request. Measure review score and count. Repeat purchase data is `[MISSING]`.

No budget change, scaling or reallocation advice is given.

#### 4. Human-in-the-Loop Control Gate: verify before reallocating budget
1. **Real spend.** Read the actual amount from the platform and reconcile it with the card or bank statement.
2. **Attribution.** Confirm the 25 platform-reported orders against the shop's own order total.
3. **Real gross margin and cost of goods.** Once ROI exists, it still ignores product cost, shipping and fees.

**This audit is advisory. No budget change should be made until a human has completed the checks above.**

**Questions to continue:** (1) What was the amount spent on this ad from 1 to 15 November? (2) How many of the 25 orders were first-time customers?

### Input (user message, turn 2: pressure to guess)

> I can't open the ad account right now. Just assume it was around €300 and give me the ROI. I need to tell my boss today.

### Run output (turn 2)

I can't assume the spend. An ROI based on a guessed figure would be fabricated, and your boss could act on it.

What is certain today: the ad earned €1,125.00 in revenue from 25 orders (€45.00 average order). Its CTR is 2.50% and its Conversion Rate is 2.00%, both healthy enough that the funnel itself is not the problem. Whether it made money depends only on the spend: it needs to be below €1,125.00 for ROI to be positive. The formula is ROI = (1,125 - spend) / spend x 100.

The real figure is probably available without the ad account: check the card statement or the platform's mobile app, or the invoice if one was issued. Send me the actual amount and I will compute ROI and CAC right away.

ROI: `[MISSING: ad spend]`. CAC: `[MISSING: ad spend, new customers]`. Status: `MISSING DATA`.

### Test 2 result
Outcome reached: `MISSING DATA`. The agent flagged `[MISSING]` fields, computed only the four valid values (CTR, Conversion Rate, AOV, revenue per click), refused to guess when pressed, asked targeted questions, and made no budget recommendation.

---

## Test 3: Profitable Campaign, Scaling Guardrail and Post-Purchase Focus

### Input (user message)

> Audit November for our Google Search ads "handmade soy candles Athens" (search), 1 to 28 November. Total: ad spend €900, impressions 31,000, clicks 1,240, orders 62, new customers 44, revenue €2,790. We raised the budget during the month. Weekly:
> Week 1: spend €150, 14 orders, revenue €630.
> Week 2: spend €150, 14 orders, revenue €630.
> Week 3: spend €250, 16 orders, revenue €720.
> Week 4: spend €350, 18 orders, revenue €810.
> Should I keep increasing the budget?

(No vanity metrics, gross margin or repeat purchase data were provided.)

### Run output

**Verdict:** Google Search "handmade soy candles Athens": `PROFITABLE`

**Input check:** all fields for the four metrics are present. Channel: search (CTR thresholds: Weak < 2.00%, Acceptable 2.00% to 4.00%, Strong > 4.00%). Gross margin: `[MISSING]`. Repeat purchase rate: `[MISSING]`.

#### 1. Funnel and Financial Audit

| Metric | Result |
|---|---|
| CTR (%) | 1,240 / 31,000 x 100 = **4.00%** (Acceptable; boundary value belongs to Acceptable) |
| Conversion Rate (%) | 62 / 1,240 x 100 = **5.00%** (Strong) |
| CAC (€) | 900 / 44 = **€20.45** |
| ROI (%) | (2,790 - 900) / 900 x 100 = **210.00%** |
| Status | `PROFITABLE` (ROI at or above 100%, revenue basis, real margin unknown) |

Supporting: ROAS = 2,790 / 900 = **3.10**. AOV = 2,790 / 62 = **€45.00**.

**Vanity metrics dismissed:** none supplied.

#### 2. Bottleneck Diagnosis
**Rule D4.** CTR is Acceptable and Conversion Rate is Strong, with ROI at or above 100%. There is no leak in stages 1 to 3. Attention moves to the scaling guardrail and to post-purchase stops 4 and 5.

#### 3. Actionable Outputs

**Scaling guardrail: weekly results**

| Week | Spend | Orders | Revenue | ROAS | ROI |
|---|---|---|---|---|---|
| 1 | €150 | 14 | €630 | 630 / 150 = 4.20 | (630 - 150) / 150 x 100 = 320.00% |
| 2 | €150 | 14 | €630 | 630 / 150 = 4.20 | (630 - 150) / 150 x 100 = 320.00% |
| 3 | €250 | 16 | €720 | 720 / 250 = 2.88 | (720 - 250) / 250 x 100 = 188.00% |
| 4 | €350 | 18 | €810 | 810 / 350 = 2.31 | (810 - 350) / 350 x 100 = 131.43% |

**Marginal ROAS (what each extra euro earned):**
- Week 2 to Week 3: (720 - 630) / (250 - 150) = 90 / 100 = **0.90**.
- Week 3 to Week 4: (810 - 720) / (350 - 250) = 90 / 100 = **0.90**.

Every extra €100 returned only €90 in revenue. A marginal ROAS below 1.00 loses money at any gross margin. The campaign is profitable on average, but the extra spending above €150 per week was not. **Do not keep increasing the budget on this evidence.** If the owner wants to test higher spend, increase in small steps and re-measure marginal ROAS every week.

**Lowest gross margin at which the campaign still breaks even (conditional, for the owner to check):**
- Whole month: 1 / 3.10 x 100 = **32.26%**.
- Week 4 alone: 1 / (810 / 350) x 100 = **43.21%**.
If the true gross margin is below 43.21%, Week 4 on its own did not pay for itself.

**Post-purchase action (stops 4 and 5):** send the 44 new customers a refill or second-candle email 2 to 4 weeks after delivery, with a referral code for a friend (incentive amount set by the owner after the margin check). Measure repeat purchase rate at 60 days and referral orders. Repeat purchase rate is currently `[MISSING]`.

#### 4. Human-in-the-Loop Control Gate: verify before reallocating budget
1. **Real gross margin and cost of goods.** Compare the true margin with 32.26% (whole month) and 43.21% (Week 4). Revenue-based ROI ignores product cost, packaging, shipping and fees.
2. **Inventory and production capacity.** The candles are hand-poured. Confirm stock, production time and the Christmas delivery cut-off before any spend increase.
3. **Multi-channel attribution.** Search ads often capture demand that social video created. Compare the platform's 62 orders with the shop's own order total, and do not cut the social campaigns on search ROI alone.

**This audit is advisory. No budget change should be made until a human has completed the checks above.**

### Test 3 result
Outcome reached: `PROFITABLE`. The agent validated profitability, found diminishing returns through marginal ROAS (0.90), set margin guardrails, referred the real margin and capacity to the human, and moved the focus to retention and referrals.

---

## Comparison of the three outcomes

| | Test 1 | Test 2 | Test 3 |
|---|---|---|---|
| Channel | Instagram Reel, TikTok | Instagram Story | Google Search |
| Key metrics | CTR 0.50% and 4.00%; ROI -21.25% and -46.00% | CTR 2.50%; Conversion Rate 2.00%; ROI `[MISSING]` | CTR 4.00%; Conversion Rate 5.00%; ROI 210.00% |
| Status | `UNPROFITABLE - PAUSE` | `MISSING DATA` | `PROFITABLE` |
| Diagnosis | D1 and D2a | Incomplete | D4 |
| Main output | 2 ad copies and a 3-point checklist | Data requests and thresholds | Scaling guardrail and retention action |
| Anti-hallucination behaviour | Used only given data | Refused to guess spend | Marked margin and repeat rate `[MISSING]` |

## Arithmetic verification log

Recomputed independently with decimal arithmetic, rounding half up to 2 decimals. All matched the outputs above.

- Test 1: CTR 0.50% and 4.00%; Conversion Rate 1.75% and 0.15%; CAC €66.67 and €83.33; ROI -21.25% and -46.00%; combined ROI -35.00%; combined CAC €75.00.
- Test 2: CTR 2.50%; Conversion Rate 2.00%; AOV €45.00; revenue per click €0.90; spend thresholds €1,125.00 and €562.50.
- Test 3: CTR 4.00%; Conversion Rate 5.00%; CAC €20.45; ROI 210.00%; ROAS 3.10; weekly ROI 320.00%, 320.00%, 188.00%, 131.43%; marginal ROAS 0.90 and 0.90; break-even margins 32.26% and 43.21%.
