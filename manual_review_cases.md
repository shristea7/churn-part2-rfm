# Manual Review Cases — Ambiguous Retention Decisions

**Capstone: D2C Customer Churn Intelligence**
**Snapshot Date:** 2025-09-30

These 10 customers present genuinely non-obvious retention decisions. Each case includes the actual dataset values and a reasoned recommendation.

---

## Case 1: CUST00826 — High-Value At-Risk, Still Web-Active

| Signal | Value |
|--------|-------|
| Segment | At-Risk |
| Recency | 158 days |
| Frequency | 10 orders |
| Monetary | ₹8,171 |
| Ticket count | 2 |
| Avg sentiment | +0.20 (positive) |
| Return rate | 0% |
| Sessions (30d) | 9 |
| Abandoned carts | 2 |
| Churn label | 1 (churned) |

**Why it's ambiguous:** 158 days inactive suggests churn risk, but this customer has 9 sessions in the last 30 days and 2 abandoned carts — they are still browsing. They haven't churned mentally, just haven't converted.

**Decision:** Target with an abandoned cart recovery campaign — no discount needed yet. The web activity suggests purchase intent. If no conversion in 14 days, escalate to a cashback offer. Priority: High.

---

## Case 2: CUST00835 — High Frequency, Deeply Negative Sentiment

| Signal | Value |
|--------|-------|
| Segment | At-Risk |
| Recency | 157 days |
| Frequency | 9 orders |
| Monetary | ₹6,888 |
| Ticket count | 1 |
| Avg sentiment | -1.00 (most negative possible) |
| Return rate | 11.1% |
| Sessions (30d) | 8 |
| Abandoned carts | 3 |
| Churn label | 1 (churned) |

**Why it's ambiguous:** Very high historical value but sentiment score of -1.0 — the most negative possible. Still browsing (8 sessions, 3 abandoned carts) but deeply dissatisfied.

**Decision:** Do NOT send a generic discount. This customer needs a personal outreach — a support call or email acknowledging their bad experience. Understand the root issue before spending retention budget. A discount to a -1.0 sentiment customer without fixing the problem will not work. Risk: medium spend, low probability of success.

---

## Case 3: CUST00042 — At-Risk Label but Not Churned

| Signal | Value |
|--------|-------|
| Segment | At-Risk |
| Recency | 87 days |
| Frequency | 9 orders |
| Monetary | ₹7,524 |
| Ticket count | 6 |
| Avg sentiment | -0.46 |
| Return rate | 22.2% |
| Sessions (30d) | 3 |
| Abandoned carts | 0 |
| Churn label | 0 (retained) |

**Why it's ambiguous:** 6 support tickets, negative sentiment, 22% return rate — all red flags. Yet this customer did NOT churn in the 60-day window. They are dissatisfied but still buying.

**Decision:** This customer is a retention risk that the model may not flag because they kept purchasing. Proactively assign to customer success team to resolve the recurring support issues. If complaints are not fixed, they will churn in the next cycle. Medium urgency but high importance.

---

## Case 4: CUST00075 — Champion with Negative Sentiment

| Signal | Value |
|--------|-------|
| Segment | Champions |
| Recency | 3 days |
| Frequency | 9 orders |
| Monetary | ₹6,792 |
| Ticket count | 4 |
| Avg sentiment | -0.35 |
| Return rate | 0% |
| Sessions (30d) | 10 |
| Churn label | 0 (retained) |

**Why it's ambiguous:** RFM puts this customer in Champions — ordered 3 days ago, high spend. But 4 support tickets and negative sentiment suggests growing frustration. The system would say "do nothing" for Champions.

**Decision:** Do not ignore. Proactively reach out with a satisfaction survey. Acknowledge their ticket history. A Champion with rising complaints is a future At-Risk customer — intervention now is cheaper than winning them back later.

---

## Case 5: CUST00002 — New Customer, Very High Abandoned Carts

| Signal | Value |
|--------|-------|
| Segment | New Customers |
| Recency | 40 days |
| Frequency | 1 order |
| Monetary | ₹581 |
| Ticket count | 1 |
| Sessions (30d) | 8 |
| Abandoned carts | 3 |
| Avg discount | 23% |
| Churn label | 0 (retained) |

**Why it's ambiguous:** Only 1 order but 3 abandoned carts and 8 sessions — very high intent, not converting. Standard segmentation treats this as a low-value new customer.

**Decision:** This is a high-potential customer stuck at the conversion barrier. Send an abandoned cart sequence with product reviews and a free shipping offer. Do not give a cash discount yet — they may convert organically. Monitor for next 30 days.

---

## Case 6: CUST00064 — New Customer, Ultra High Discount Usage

| Signal | Value |
|--------|-------|
| Segment | New Customers |
| Recency | 2 days |
| Frequency | 1 order |
| Monetary | ₹655 |
| Sessions (30d) | 8 |
| Abandoned carts | 3 |
| Avg discount | 43% |
| Churn label | 0 (retained) |

**Why it's ambiguous:** Purchased 2 days ago (very recent) but used a 43% discount on their only order. Are they a genuine new customer or a deal hunter who will disappear after the discount expires?

**Decision:** Enroll in onboarding email sequence immediately — product education, loyalty program, no further discounts. Test whether they engage without a discount offer. If they abandon next cart without a discount, they are likely deal hunters. Tag for monitoring.

---

## Case 7: CUST00005 — Loyal Segment but Deeply Negative Sentiment

| Signal | Value |
|--------|-------|
| Segment | Loyal Customers |
| Recency | 38 days |
| Frequency | 4 orders |
| Monetary | ₹2,551 |
| Ticket count | 1 |
| Avg sentiment | -1.00 |
| Return rate | 0% |
| Sessions (30d) | 18 |
| Abandoned carts | 1 |
| Churn label | 0 (retained) |

**Why it's ambiguous:** Loyal segment, 18 sessions in 30 days — very engaged. But sentiment score of -1.0 on their one ticket suggests a serious unresolved issue. High activity could be complaint-driven rather than purchase-driven.

**Decision:** Check the ticket content before any campaign. If the issue is unresolved, escalate to support team first. Do not send a loyalty reward campaign to a customer who has an open grievance — it will feel tone-deaf and may trigger a negative review.

---

## Case 8: CUST00033 — Loyal but 50% Return Rate

| Signal | Value |
|--------|-------|
| Segment | Loyal Customers |
| Recency | 12 days |
| Frequency | 4 orders |
| Monetary | ₹2,128 |
| Ticket count | 2 |
| Avg sentiment | -0.94 |
| Return rate | 50% |
| Sessions (30d) | 7 |
| Churn label | 0 (retained) |

**Why it's ambiguous:** Recent, moderately frequent, but 50% of orders are returned and sentiment is deeply negative. The monetary value is inflated by gross amounts — net revenue from this customer may be very low.

**Decision:** Calculate net revenue (gross minus returns) before spending retention budget. A customer with 50% return rate is expensive to service. Investigate return reasons — if product-fit issue, consider recommending different SKUs rather than offering a discount. Do not prioritize in budget allocation until return rate is understood.

---

## Case 9: CUST00324 — Dormant but Previously High Value, Zero Sessions

| Signal | Value |
|--------|-------|
| Segment | At-Risk |
| Recency | 274 days |
| Frequency | 4 orders |
| Monetary | ₹6,040 |
| Ticket count | 2 |
| Avg sentiment | -0.94 |
| Return rate | 25% |
| Sessions (30d) | 0 |
| Churn label | 1 (churned) |

**Why it's ambiguous:** 274 days inactive, zero web sessions, negative sentiment — by all signals, this customer is gone. But historical spend of ₹6,040 across 4 orders makes them worth one win-back attempt.

**Decision:** One final win-back email with a compelling offer (sample kit or significant cashback). No second attempt if no response. The zero sessions signal makes this low probability — allocate minimal budget (one email, no paid media).

---

## Case 10: CUST01404 — Long Inactive but Still Browsing

| Signal | Value |
|--------|-------|
| Segment | At-Risk |
| Recency | 202 days |
| Frequency | 9 orders |
| Monetary | ₹6,789 |
| Ticket count | 2 |
| Avg sentiment | -0.54 |
| Return rate | 11.1% |
| Sessions (30d) | 12 |
| Churn label | 1 (churned) |

**Why it's ambiguous:** 202 days since last purchase — very long gap. But 12 sessions in the last 30 days suggests they are still browsing. High historical value (9 orders, ₹6,789). Churned label says they didn't buy in the 60-day window despite browsing.

**Decision:** This customer needs a conversion trigger, not a loyalty reward. They know the brand — price or product selection may be the barrier. Test a personalized "back in stock" or "new in your category" email. If that doesn't work, try a limited-time free shipping offer. High priority given browsing behavior and historical value.

---

## Summary Table

| Customer ID | Segment | Key Tension | Decision |
|-------------|---------|-------------|----------|
| CUST00826 | At-Risk | High value, still browsing, not converting | Abandoned cart recovery |
| CUST00835 | At-Risk | High value, extreme negative sentiment | Personal outreach first, no discount |
| CUST00042 | At-Risk | High complaints but didn't churn | Fix support issues proactively |
| CUST00075 | Champions | High RFM but rising complaints | Satisfaction survey + flag for monitoring |
| CUST00002 | New | High intent, not converting | Abandoned cart sequence, no discount |
| CUST00064 | New | Very recent but heavy discount user | Onboarding without discounts, monitor |
| CUST00005 | Loyal | High engagement, extreme negative sentiment | Resolve ticket first, then campaign |
| CUST00033 | Loyal | 50% return rate inflates monetary | Calculate net revenue before budgeting |
| CUST00324 | At-Risk | Very long inactive, zero sessions | One-shot win-back email only |
| CUST01404 | At-Risk | Long inactive but still browsing | Conversion trigger campaign |
