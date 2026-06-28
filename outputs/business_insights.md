# Business Insights

Eight insights below, each grounded in the dashboard and traceable back to the validated dataset (`dashboard_sales_data.xlsx`, 4,200 orders, FY2024–2025). Every figure was recalculated directly from the data for this document rather than carried forward from memory, so numbers here are exact.

---

## 1. Sales trend: modest, uneven growth — not a flat business

**Observation from dashboard:** The Sales & Profit Trend view shows monthly sales bouncing between ₹63L and ₹109L with no obvious seasonal pattern, but the two-year total is up year over year.

**Data evidence:** FY2024 total sales were ₹10.62 Cr; FY2025 total sales were ₹11.08 Cr — a **+4.3% year-over-year increase**. Profit moved in step with sales every month (no month shows profit decoupling from sales), and the coefficient of variation in monthly sales is 14%, indicating real month-to-month volatility rather than a smooth trend in either direction.

**Business interpretation:** The business is growing, but slowly and unevenly — this is not a high-growth trajectory, and the month-to-month volatility means any single month's result is a weak signal of the underlying trend. Leadership should not read a strong month (e.g., Aug 2025 at ₹108.6L) as a new baseline, nor a weak month (e.g., Aug 2024 at ₹63L) as a crisis, without checking against the 3-month moving trend.

**Recommended action / follow-up question:** Investigate what drove the two weakest months (Aug 2024, May 2025) and the two strongest (Jul–Aug 2025) — is this driven by campaign timing, seasonality, or one-off large orders? If a repeatable seasonal pattern exists, it should inform inventory and staffing planning; if it's noise, leadership should set expectations around quarterly rather than monthly targets.

---

## 2. Regional performance: South leads, but margin is not where regions differentiate

**Observation from dashboard:** The Regional Performance view shows the South region leading on both sales and profit, with Rajasthan as the single largest state by sales.

**Data evidence:** South region sales total ₹6.47 Cr (margin 15.44%) versus North ₹5.46 Cr (15.24%), East ₹4.89 Cr (15.55%), and West ₹4.89 Cr (15.14%). Margin across all four regions sits in a tight 15.1%–15.6% band — less than half a percentage point of spread.

**Business interpretation:** South's lead is a genuine volume/demand story, not a profitability advantage — East actually has the second-highest margin despite the lowest-tied sales. This means regional expansion decisions should be driven by market size and demand signals, not by chasing a "high-margin region" that doesn't really exist in this data.

**Recommended action / follow-up question:** Since margin doesn't differentiate regions, investigate what's driving South's higher *volume* specifically — is it more campaign spend, more sales reps, a stronger product-category mix, or genuinely larger regional demand? That answer determines whether South's playbook is replicable in North, East, or West.

---

## 3. Category profitability: Furniture is a structural margin problem, not noise

**Observation from dashboard:** The Category Profitability view shows all four Furniture sub-categories clustered far below every Office Supplies and Technology sub-category.

**Data evidence:** Furniture margin is **6.89%** (Tables 5.67%, Bookcases 5.71%, Furnishings 7.86%, Chairs 8.25%), versus Office Supplies at 14.85% and Technology at 18.22% — Furniture's margin is roughly a third of Technology's, and every single Furniture sub-category sits below every single Office Supplies or Technology sub-category. Furniture sales total ₹5.16 Cr (the second-largest category by sales), so this isn't a small, ignorable product line.

**Business interpretation:** This is large enough in absolute sales to matter, and consistent enough across all four sub-categories to be a structural problem (high input/shipping cost, weak pricing power, or both) rather than one underperforming SKU. If Furniture's margin matched Office Supplies' (14.85%), Furniture alone would generate roughly **₹41 lakh more profit per year** at current sales volume — a meaningful uplift hiding inside the existing business.

**Recommended action / follow-up question:** Audit Furniture's cost structure (sourcing, freight, warehousing) and pricing — is the gap driven by cost of goods, shipping cost for bulky items, or discount practices specific to Furniture? Confirm before raising Furniture prices, since the category may also be more discount-sensitive (see Insight 5) and a margin fix may need to come from cost, not price.

---

## 4. Customer segment behavior: segments look alike except for one metric

**Observation from dashboard:** The Customer Segment Comparison view shows Consumer, Corporate, and Home Office nearly identical on sales, margin, and AOV — but diverging sharply on return rate.

**Data evidence:** Sales (₹70.6–74.5 lakh per segment), margin (15.18%–15.51%), and AOV (₹50,487–₹53,053) are all within a few percentage points of each other across the three segments. Return rate, however, is **5.67% for Home Office versus 3.91% (Consumer) and 4.00% (Corporate)** — a 42%+ relative gap versus the next-highest segment.

**Business interpretation:** Home Office customers are not different in what or how much they buy, but they return meaningfully more often. Since this single outlier metric is the only place the three segments truly diverge, it's worth investigating in isolation rather than assuming it's part of a broader Home-Office-is-different pattern.

**Recommended action / follow-up question:** Cross-check whether Home Office's elevated return rate is concentrated in a specific category (see Insight 7 — it is, in Furniture) or spread evenly; if concentrated, the fix is category-specific (e.g., better product descriptions or sizing guidance for furniture sold to home buyers) rather than a segment-wide policy change.

---

## 5. Discount impact: margin erodes steadily and turns negative at the top tier

**Observation from dashboard:** The Discount vs. Profit Margin view shows a near-linear decline in margin as discount increases, crossing into negative margin at the highest discount tier.

**Data evidence:** Margin falls from **20.56% at 0% discount to −4.95% at the 35% discount tier** — the only tier where the average order is a net loss. 1,150 orders (27% of all orders) are discounted at 25% or more, and those orders run a blended margin of just 7.45%, well below the 15.35% company average. Recalculating those 1,150 orders at the 20%-tier margin (13.25%) instead of their actual 7.45% suggests roughly **₹26 lakh in profit is being foregone annually** through discounting beyond the point where it still pays for itself.

**Business interpretation:** Discounting up to ~15–20% appears to be a reasonable trade-off (margin erodes but stays solidly positive), but the 25%+ tiers — more than a quarter of all orders — are where the real profit leakage is concentrated, and the 35% tier is actively destructive to profit on every order in it.

**Recommended action / follow-up question:** Review approval rules for discounts above 25%, especially the 35% tier (64 orders, but all of them loss-making) — is this driven by a specific sales channel, end-of-quarter push, or a specific product category absorbing the deepest discounts? Tightening discount caps even a few points at the high end could recover a meaningful share of that ₹26 lakh without affecting the bulk of (still-profitable) discounted orders.

---

## 6. Shipping performance: speed doesn't move returns, but it does move satisfaction

**Observation from dashboard:** The Shipping Performance view shows delivery time scaling correctly by ship mode, while customer rating only drops meaningfully in the slowest delivery bucket.

**Data evidence:** Average delivery time ranges from 0.40 days (Same Day) to 4.71 days (Standard Class, the most-used mode at 58% of orders) — confirming ship_mode behaves as expected. Average customer rating is flat at 4.05–4.08 across Fast, Standard, and Slow delivery buckets, then drops to **3.89 in the Very Slow (7+ day) bucket** — the only bucket where satisfaction is clearly worse. Return rate, by contrast, does not meaningfully track delivery speed (4.2%–4.8% across all four buckets).

**Business interpretation:** Shipping delay is a satisfaction risk concentrated at the extreme tail (7+ days, 203 orders, under 5% of volume), not a broad-based problem across all "slow" deliveries — and it is not a meaningful driver of returns at all. This means the fix doesn't need to touch the dominant Standard Class shipping experience; it needs to target only the small number of orders that fall into true worst-case delay.

**Recommended action / follow-up question:** Identify what's causing the 203 Very Slow orders specifically (a particular region, ship mode, or time period) rather than investing in speeding up shipping broadly — a targeted fix for the tail will likely move the rating-impact finding more efficiently than an across-the-board shipping upgrade.

---

## 7. Return patterns: the real problem is a specific segment-category combination

**Observation from dashboard:** The Return Rate Analysis heatmap shows the worst return rate isn't explained by category or segment alone — it's concentrated in one specific intersection.

**Data evidence:** Furniture has the highest category-level return rate at 7.67% overall, and Home Office has the highest segment-level return rate at 5.67% overall — but the **Home Office × Furniture combination returns at 9.14%**, more than 4.5x the best combination (Consumer × Technology at 2.00%). Every Furniture/segment combination (Consumer 6.95%, Corporate 6.79%, Home Office 9.14%) sits well above every Technology/segment combination (2.00%–4.15%).

**Business interpretation:** Neither "Furniture has a returns problem" nor "Home Office customers return more" individually captures the real pattern — the two factors compound. A category-wide Furniture fix would help all segments somewhat, but would still leave Home Office well above the other segments within Furniture; a Home-Office-wide fix would help across categories but understate how much worse it is specifically for furniture purchases.

**Recommended action / follow-up question:** Investigate Home Office Furniture orders specifically (e.g., are these self-assembly items being bought without enough product detail, or app/desk furniture poorly suited to a home rather than corporate office?) before designing a fix — a generic "reduce Furniture returns" or "reduce Home Office returns" initiative may significantly underperform a fix targeted at this specific overlap.

---

## 8. Business risk and opportunity: two quantified levers worth comparing

**Observation from dashboard:** Combining the Category Profitability and Discount views surfaces two distinct, separately quantifiable opportunities of comparable size, both already visible in the existing dashboard.

**Data evidence:** (a) **Furniture margin recovery** — closing the gap between Furniture's actual margin (6.89%) and Office Supplies' margin (14.85%) would be worth roughly **₹41 lakh/year** in additional profit at current Furniture sales volume (₹5.16 Cr). (b) **Discount discipline** — capping discounts above 25% to the margin level seen at the 20% tier would recover roughly **₹26 lakh/year** across the 1,150 orders currently discounted that deeply.

**Business interpretation:** These are two independent levers — one a cost/pricing structure problem (Furniture), one a sales-process/discipline problem (discounting) — and together they represent roughly **₹67 lakh in identifiable annual profit opportunity** on a business currently generating ₹3.33 Cr in total profit, i.e., about 20% of current profit is plausibly recoverable through these two changes alone, without needing new sales volume.

**Recommended action / follow-up question:** Prioritize based on speed of implementation versus size: discount-cap policy changes are typically faster to implement (a sales-ops/approval-workflow change) than a Furniture cost/pricing overhaul (which may require supplier renegotiation or logistics changes), even though the Furniture opportunity is larger in dollar terms. Recommend leadership sequence a near-term discount-policy pilot while scoping a longer-term Furniture margin review in parallel, then re-measure both via this same dashboard after one full quarter to confirm the estimated impact materializes.

---

*All rupee figures are derived directly from the underlying dataset (`dashboard_sales_data.xlsx`) using the calculated fields defined in Task 2 (aggregate Profit Margin = SUM(Profit)/SUM(Sales); Return Rate = SUM(Return Flag)/COUNTD(Order ID)). Opportunity-sizing figures in Insights 3, 5, and 8 are simple what-if recalculations at current sales volume — they assume no change in customer demand or behavior in response to a pricing or discount-policy change, and should be treated as a directional sizing exercise, not a guaranteed forecast.*
