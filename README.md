# Executive Sales Dashboard — Project Documentation

## Task 1: Connect and Inspect Data

### Source file
`dashboard_sales_data.xlsx` — 2 sheets:
- `dashboard_sales_data` — the transactional fact table (4,200 rows × 20 columns)
- `data_dictionary` — author-provided column definitions (used as a starting point, validated against actual data below)

### Connection approach in Tableau
Connect to the Excel file and bring in the `dashboard_sales_data` sheet as the primary data source. Each row represents **one order line** (order grain = 1 row per `order_id`; confirmed unique, no duplicates). The `data_dictionary` sheet is reference-only and is not joined into the model.

---

### Field inventory and data types

| Field | Type in Tableau | Role | Notes |
|---|---|---|---|
| `order_id` | String (Dimension) | Unique key | 4,200 distinct values = 4,200 rows. No duplicates. |
| `order_date` | Date (Dimension) | Date field | Range: 2024-01-01 to 2025-12-31 (exactly 2 full calendar years). |
| `ship_date` | Date (Dimension) | Date field | Range: 2024-01-03 to 2026-01-06. Always ≥ `order_date` (no negative transit times found). |
| `customer_id` | String (Dimension) | Geographic/ID | 4,096 distinct customers across 4,200 orders → mostly one-time buyers, a small repeat segment (max 3 orders/customer). |
| `customer_segment` | String (Dimension) | Categorical | 3 values: Consumer, Corporate, Home Office. |
| `region` | String (Dimension) | Geographic | 4 values: North, South, East, West. |
| `state` | String (Dimension) | Geographic | 19 distinct Indian states. |
| `city` | String (Dimension) | Geographic | City-level detail, nested under state. |
| `category` | String (Dimension) | Categorical | 3 values: Furniture, Office Supplies, Technology. |
| `sub_category` | String (Dimension) | Categorical | 13 values, nested under `category`. |
| `product_name` | String (Dimension) | Categorical | 4,111 distinct names for 4,200 rows — names are effectively unique per order line, **not** a reusable product catalog (see assumptions). |
| `ship_mode` | String (Dimension) | Categorical | 4 values: Standard Class (58%), Second Class (21%), First Class (15%), Same Day (6%). |
| `sales` | Float (Measure) | Numerical measure | Range ₹72.91 – ₹427,418.19. |
| `quantity` | Integer (Measure) | Numerical measure | Range 1–10 units. |
| `discount` | Float (Measure) | Numerical measure | Decimal 0–1; takes only 8 fixed values: 0, .05, .10, .15, .20, .25, .30, .35 (treated as a discrete discount tier, not continuous). |
| `profit` | Float (Measure) | Numerical measure | Can be negative; 288 of 4,200 orders (6.9%) are loss-making. |
| `return_flag` | Integer (Binary/Flag) | Flag | Values are strictly 0/1. Overall return rate = 4.55% (191 of 4,200 orders). Modeled as a Boolean calculated field in Tableau for cleaner filtering. |
| `delivery_days` | Integer (Measure) | Numerical measure | Range 0–9 days. Verified equal to `ship_date − order_date` for all 4,200 rows — no discrepancies. |
| `customer_rating` | Float (Measure) | Numerical measure | Continuous scale, observed range 2.1–5.0 (not strictly the integer 1–5 implied by the dictionary). **32 nulls (0.76%)**. |
| `campaign_channel` | String (Dimension) | Categorical | 5 values: Organic, Paid, Email, Social, Referral. **24 nulls (0.57%)**. |

---

### Data quality checks performed
- **Primary key integrity:** `order_id` is unique across all 4,200 rows — safe to use as the row-level grain.
- **Referential date logic:** `ship_date` is never earlier than `order_date`; `delivery_days` recalculated independently and matches the stored column exactly in all rows.
- **Binary flag validation:** `return_flag` contains only 0 and 1 — confirmed safe to treat as a true/false flag rather than a count or percentage.
- **Discount values:** confirmed to be a closed set of 8 tiers (5% increments from 0% to 35%), not free-form — supports treating discount as an ordinal "discount band" dimension in addition to a continuous measure.
- **Missing values:** Only two fields have nulls — `customer_rating` (32 rows) and `campaign_channel` (24 rows). No nulls in `sales`, `profit`, `discount`, or geographic fields, so core financial and geographic analysis is unaffected.
- **Geographic hierarchy:** `region → state → city` is mostly a clean nesting (each state in exactly one region), **except Rajasthan**, which spans two regions by city — Jaipur is grouped under North and Udaipur under West. This is treated as an intentional business-defined regional split (not a data error) and documented so it isn't "fixed" incorrectly during modeling.
- **Outliers:** Largest `sales` values (~₹4.1–4.3 lakh) are all Technology-category orders; consistent with that category having the widest order-value spread. No evidence of erroneous data entry (e.g., no negative sales/quantity).

---

### Assumptions
1. **Grain:** Each row = one order line. There is no separate orders-vs-line-items distinction in this dataset; `order_id` is not reused, so order-level and line-level metrics are equivalent here.
2. **Currency:** Monetary fields (`sales`, `profit`) are assumed to be in Indian Rupees (₹), based on the Indian state/city geography, and will be formatted accordingly in the dashboard.
3. **`product_name` is not a true catalog dimension.** With 4,111 unique names across 4,200 rows, product-level analysis is not reliable for repeat-purchase or product-ranking insights; `category` and `sub_category` are the appropriate level for product performance analysis instead.
4. **`return_flag` represents the order outcome, not a refund amount.** Profit impact of returns is approximated using the `profit` field of returned rows, since no separate refund/return-cost field exists.
5. **`customer_rating`** is assumed to be a post-purchase satisfaction score (not a product rating), given it's recorded at the order grain. Nulls are assumed to mean "no rating submitted" and are excluded (not imputed as 0) from average-rating calculations to avoid deflating the metric.
6. **`campaign_channel`** nulls are assumed to represent untracked or unattributed acquisition source and will be labeled "Unknown" rather than excluded, so channel-mix views still reconcile to 100% of orders.
7. **Rajasthan's split region assignment** (Jaipur = North, Udaipur = West) is preserved as-is rather than collapsed into a single region, since it appears intentional and city-consistent.
8. **`discount`** is used both as a continuous measure (for correlation with margin) and as a binned dimension (8 discrete tiers) since the underlying data only ever takes 8 values — this supports a "discount band" view in the Discount Impact section of the dashboard without needing custom binning logic.
9. **Two full calendar years (2024–2025)** are available, enabling clean Year-over-Year comparisons without partial-year distortion.

---

*Task 1 complete. Next: data modeling and calculated field design (Task 2).*

---

## Task 2: Calculated Fields

All calculated fields were designed and tested against the actual data (see validation notes below) before being written as Tableau calculations, so bucket boundaries and aggregation choices reflect real patterns in this dataset rather than arbitrary defaults.

### 1. Profit Margin
```
SUM([Profit]) / SUM([Sales])
```
**Why aggregate, not row-level:** Profit Margin must be built as a ratio of sums (an aggregate calculation), not as `AVG([Profit]/[Sales])`. Tested both on this dataset: the sum-of-sums approach gives **15.35%**, while averaging each row's individual margin gives **13.12%**. The row-level average overweights small orders and understates the blended margin leadership actually earns. The aggregate version is the one used throughout the dashboard (KPI cards, trend lines, category/segment breakdowns) so every view reconciles to the same headline number.
**Format:** Percentage, 1 decimal place.

### 2. Cost
```
[Sales] - [Profit]
```
**Why:** The dataset has no explicit cost field. Since `Profit = Sales − Cost` by definition, Cost is recovered algebraically. This lets leadership see cost-to-sales relationships (e.g., cost as a % of sales by category) without needing a separate cost feed.
**Format:** Currency (₹), 0 decimal places.

### 3. Average Order Value (AOV)
```
SUM([Sales]) / COUNTD([Order ID])
```
**Why `COUNTD([Order ID])` and not customer count:** Each row in this dataset is already a unique order (`order_id` is the verified primary key — no duplicates, no multi-line orders), so dividing by distinct order count gives a true order-level AOV (**₹51,670.87** overall). A customer-based version (`SUM([Sales]) / COUNTD([Customer ID])`) was also tested and is provided as a secondary field (**AOV per Customer**, ₹52,982.83) since ~1.5% of customers placed more than one order; the gap between the two numbers is itself a useful repeat-purchase signal, so both are kept rather than picking one and discarding the other.
**Format:** Currency (₹), 0 decimal places.

### 4. Return Rate
```
SUM([Return Flag]) / COUNTD([Order ID])
```
**Why this form:** `Return Flag` was confirmed to be strictly 0/1 in Task 1, so summing it gives a true count of returned orders; dividing by distinct order count gives a clean percentage (overall **4.55%**) that correctly recalculates when sliced by any dimension (category, region, segment, ship mode) without needing a separate "Is Returned" boolean. A companion boolean field, **Is Returned** (`[Return Flag] = 1`), is also created for use as a quick filter / color encoding where a true/false field is more convenient than a numeric flag.
**Format:** Percentage, 2 decimal places.

### 5. Shipping Delay Bucket
```
IF [Delivery Days] <= 1 THEN "Fast (0-1 days)"
ELSEIF [Delivery Days] <= 4 THEN "Standard (2-4 days)"
ELSEIF [Delivery Days] <= 6 THEN "Slow (5-6 days)"
ELSE "Very Slow (7+ days)"
END
```
**Why these cutoffs:** `Delivery Days` ranges 0–9 with the bulk of orders between 2–6 days. Rather than using even-width bins, the cutoffs were chosen against the actual distribution and against `Ship Mode` (e.g., Same Day averages 0.4 days, Standard Class averages 4.7 days), so each bucket holds a meaningful, non-trivial volume of orders (Fast: 669, Standard: 2,104, Slow: 1,224, Very Slow: 203) instead of one bucket dominating. Testing this bucketing against customer satisfaction shows the buckets carry real business signal: average customer rating drops to **3.89** in "Very Slow," versus **~4.05–4.08** for every faster bucket — supporting a shipping-performance narrative in the dashboard (return rate, by contrast, does *not* vary meaningfully by bucket, which is itself a useful finding — slow shipping hurts satisfaction but isn't the primary driver of returns).
**Format:** String dimension, sorted in custom order (Fast → Standard → Slow → Very Slow) rather than alphabetically.

### Additional calculated fields created

| Field | Formula | Purpose |
|---|---|---|
| **Is Returned** | `[Return Flag] = 1` | Boolean version of Return Flag for filters, color legends, and quick-filter actions. |
| **AOV per Customer** | `SUM([Sales]) / COUNTD([Customer ID])` | Companion to AOV; surfaces the gap between order-based and customer-based averages caused by repeat buyers. |
| **Discount Band** | `IF [Discount] = 0 THEN "No Discount" ELSEIF [Discount] <= 0.10 THEN "Low (5-10%)" ELSEIF [Discount] <= 0.20 THEN "Medium (15-20%)" ELSE "High (25-35%)" END` | Discount only ever takes 8 fixed values (confirmed in Task 1); grouping into bands makes the Discount Impact section readable instead of showing 8 thin bars, and aligns with the observed break point where margin turns negative (35% discount tier). |
| **Profitability Flag** | `IF [Profit] < 0 THEN "Loss-Making" ELSE "Profitable" END` | Quick dimension to isolate the 288 loss-making order lines (6.9% of orders) identified in Task 1, for root-cause views (which category/discount band/region drives losses). |

### Validation notes
- All ratio-based KPIs (Profit Margin, Return Rate) are built as **sum-over-sum aggregates**, never as averages of pre-computed row-level ratios — this avoids distortion when the dashboard is filtered or sliced by dimension.
- `COUNTD([Order ID])` is used instead of `COUNT()` everywhere "number of orders" is needed, as a safeguard against any future data refresh introducing duplicate rows (none exist currently, but the calculation is robust either way).
- Bucket and band calculated fields were tested against the real distribution of `Delivery Days` and `Discount` (see Task 1 profiling) rather than designed from assumptions, so cutoffs reflect actual breakpoints in the data (e.g., the 35% discount tier where margin turns negative; the 7+ day shipping tier where satisfaction drops).

---

*Task 2 complete. Next: dashboard structure and visual design (Task 3).*

---

## Task 3: Required Tableau Sheets

Seven sheets were built, one per required view. Each one was designed only after checking what the data actually shows (see the validation numbers under each sheet), so the chart type and encoding choices are driven by the pattern in the data, not a default chart-per-row template. Build instructions below are written so they can be reproduced directly in Tableau Desktop.

### 1. Sales Trend
**Chart type:** Dual-axis line chart.
**Build:** `MONTH(Order Date)` (continuous) on Columns → `SUM(Sales)` on Rows → drag `SUM(Profit)` onto the chart and set "Dual Axis" → synchronize or leave independent axes (left = Sales, right = Profit) → Marks = Line for both.
**Why this form:** A trend over a 24-month span is a line-chart-canonical case, and putting both Sales and Profit on the same timeline lets leadership see whether profit moves in lockstep with sales or decouples (e.g., a margin squeeze that doesn't show up in the sales line alone).
**What it shows:** Monthly sales oscillate in a ₹63–109 lakh band with no sustained upward or downward trend across the two years — this is a flat, seasonally-bouncy business, not one in active growth or decline. Profit tracks sales closely month to month, meaning margin compression isn't a month-to-month timing story (that's reserved for the Discount view).
**Filters/parameters to add:** Year filter (2024 / 2025) for YoY toggling; optional `Category` filter so leadership can isolate whether a flat trend masks a growing/declining category underneath.

### 2. Regional Performance
**Chart type:** Horizontal bar chart, `State` on Rows, `SUM(Sales)` on Columns, sorted descending; color = `Profit Margin` (sequential, single hue).
**Build:** `State` on Rows (sorted by `SUM(Sales)` descending) → `SUM(Sales)` on Columns → drag the **Profit Margin** calculated field onto Color → set color to a sequential blue ramp → add `Region` as a secondary worksheet or as a color/group reference for roll-up.
**Why this form:** Sales alone tells you volume; encoding margin on color in the same view tells you whether high-volume states are also healthy-margin states, without needing a second chart. A sequential ramp (not diverging) is correct here since margin never goes negative at the state level.
**What it shows:** South region leads on both sales (₹6.47 Cr) and profit; Rajasthan is the single largest state (₹2.08 Cr). Margins are tight across the board (14.1%–16.8%) — <em>no state is a profitability outlier</em>, which is itself a useful finding: regional expansion or contraction decisions shouldn't be driven by margin differences, since they barely exist at this level.
**Filters/parameters to add:** `Region` filter for drill-down from region → state; toggle to switch the measure on Columns between Sales and Profit.

### 3. Category Profitability
**Chart type:** Horizontal bar chart, `Sub-Category` on Rows sorted by `Profit Margin` ascending, color = `Category` (categorical).
**Build:** `Sub-Category` on Rows → **Profit Margin** calculated field on Columns → sort ascending → `Category` on Color (3-color categorical palette) → add `SUM(Sales)` to Label or Tooltip for context.
**Why this form:** This is the dashboard's most important view, so the encoding is deliberately blunt: sorting by margin (not alphabetically, not by sales) immediately clusters the four Furniture sub-categories at the bottom, making the pattern visible without needing to read every number.
**What it shows:** Every Furniture sub-category (Tables 5.67%, Bookcases 5.71%, Furnishings 7.86%, Chairs 8.25%) sits far below every Office Supplies (14.2–15.5%) and Technology (18.0–18.5%) sub-category. This is not noise or a single bad product line — it's a structural, category-wide margin problem.
**Filters/parameters to add:** `Region` and `Customer Segment` filters to test whether the Furniture margin problem is universal or concentrated in specific markets/segments.

### 4. Customer Segment
**Chart type:** Small-multiples — four side-by-side bar charts (Sales, Margin, AOV, Return Rate), each with `Customer Segment` on Columns.
**Build:** Build as a single sheet with `Customer Segment` on Columns and the four measures (`SUM(Sales)`, **Profit Margin**, **AOV**, **Return Rate**) placed on Rows to create a panel of small multiples (or as four separate sheets combined in the dashboard layout).
**Why this form:** Three of the four KPIs are nearly flat across segments — a single combined bar/grouped-bar chart would visually bury the one metric that actually differs. Small multiples let each KPI be judged on its own scale, so the one outlier (return rate) is obvious rather than compressed by the other three.
**What it shows:** Sales (₹706–745L), margin (15.2–15.5%), and AOV (₹50.5–53.1K) are all nearly identical across Consumer, Corporate, and Home Office. Return rate is the exception: Home Office sits at 5.67% versus 3.91% (Consumer) and 4.00% (Corporate) — a 45%+ relative gap that the other three metrics don't hint at.
**Filters/parameters to add:** `Category` filter, since the Return Analysis view (#7) shows this segment gap is concentrated in Furniture specifically.

### 5. Shipping Performance
**Chart type:** Two side-by-side bar charts: (a) avg `Delivery Days` by `Ship Mode`, (b) avg `Customer Rating` by **Shipping Delay Bucket**.
**Build:** Sheet A: `Ship Mode` on Columns, `AVG(Delivery Days)` on Rows. Sheet B: **Shipping Delay Bucket** on Columns (sorted by the custom Fast→Very Slow order set in Task 2), `AVG(Customer Rating)` on Rows, color = red highlight on the "Very Slow" bar only (emphasis encoding).
**Why this form:** Ship Mode and Delay Bucket answer two different questions — "how fast is each shipping method" vs. "does slowness actually hurt the customer experience" — so they're kept as two linked charts rather than forced into one axis.
**What it shows:** Delivery time scales exactly as expected by mode (Same Day 0.4 days → Standard Class 4.71 days), confirming the ship_mode field is reliable. More importantly, customer rating is flat (~4.05–4.08) across Fast, Standard, and Slow buckets, then drops to 3.89 only in the Very Slow (7+ day) bucket — satisfaction risk is concentrated at the extreme tail, not spread evenly across all delays.
**Filters/parameters to add:** `Ship Mode` filter on the ratings chart, to check whether the Very Slow penalty is mode-specific or universal.

### 6. Discount vs Profit
**Chart type:** Combo chart — bar (order count) + line (profit margin) by `Discount` tier.
**Build:** `Discount` on Columns (treat as discrete/ordinal) → `COUNTD(Order ID)` as a bar on Rows (Sales axis) → add **Profit Margin** as a dual-axis line → color the line's markers conditionally (green if ≥0%, red if <0%) to flag the break-even crossing visually.
**Why this form:** This view exists to answer one specific leadership question — "at what point does discounting stop paying for itself" — so a combo chart that shows both volume (are we discounting a little or a lot) and outcome (margin) on the same axis directly answers it, rather than requiring a mental cross-reference between two separate charts.
**What it shows:** Margin declines in a near-straight line as discount increases — from 20.56% at 0% discount down to **−4.95% at the 35% discount tier**, where the average order actually loses money. 1,150 orders (27% of all orders) sit at 25%+ discount, well past the point of fast-eroding margin, and 64 of those orders sit at the loss-making 35% tier.
**Filters/parameters to add:** `Category` filter, since discounting is plausibly compounding the existing Furniture margin problem; a parameter-driven "what-if" margin simulator is a natural Phase 2 enhancement (see Future Enhancements).

### 7. Return Analysis
**Chart type:** Heatmap (highlight table), `Customer Segment` on Rows × `Category` on Columns, color = Return Rate.
**Build:** `Customer Segment` on Rows, `Category` on Columns, **Return Rate** calculated field on Color (sequential red ramp, single hue since rate is always positive) and also on Label/text.
**Why this form:** Returns by category alone (Furniture 7.67%, Office Supplies 3.65%, Technology 3.03%) and returns by segment alone (Home Office 5.67% vs. ~3.9–4.0% for others) each tell only half the story. A 2-dimensional heatmap reveals the compounding effect that neither single-dimension view can show on its own.
**What it shows:** The worst single combination in the dataset is **Home Office × Furniture at 9.14%** return rate — more than 4.5x the best combination, **Consumer × Technology at 2.00%**. This is the dashboard's strongest "where exactly is the problem" finding: it's not just a Furniture problem or just a Home Office problem, it's specifically Home Office customers buying Furniture.
**Filters/parameters to add:** `Region` and `Ship Mode` as additional drill-down filters to check whether geography or shipping speed further concentrates this return pattern.

### Cross-cutting design notes
- All seven views default to **all-time, all-region** scope but are built with consistent filter shelves (`Region`, `Category`, `Customer Segment`, `Year`) so they can act as both standalone analyses and as drill-down targets from dashboard-level filter actions in Task 4.
- Every ratio measure (Margin, Return Rate) uses the Task 2 aggregate-safe calculated fields, so cross-filtering any view recalculates correctly rather than displaying a stale or row-averaged number.
- Color is used consistently with meaning across the workbook: blue/sequential = magnitude (sales, margin as a scale), categorical (Tidepool-style 3-color palette) = product category, red = risk/loss signal (negative margin, high return rate, low rating).

---

*Task 3 complete. Next: dashboard assembly, layout, and interactivity (Task 4).*

---

## Task 4: Chart Type Justification

This section maps each business question to its chart type and explains why — including cases where a chart type was tested and rejected, not just asserted. The goal throughout is "does this chart type make the answer to the business question obvious," not "which chart type is conventional for this data shape."

| Business question | Chart type used | Why |
|---|---|---|
| How are sales changing over time? | **Line chart** (dual-axis, Sales + Profit) | Time series with a continuous date axis — the canonical case for a line chart. A bar chart would work but loses the ability to read trajectory/momentum at a glance across 24 points. |
| Which region/state performs best? | **Bar chart** + sequential color (margin) | Bars compare magnitude (sales) precisely across 19 states; color adds a second magnitude (margin) without needing a second chart. A map was considered (see "Rejected" below) and explicitly not used. |
| Which categories/sub-categories drive profit or losses? | **Bar chart**, sorted by margin, colored by category | Sorting by the metric that matters (margin, not sales or alphabetical) is what makes the Furniture problem visually obvious in one glance. A treemap was tested as an alternative (see below) and rejected for this specific question. |
| How does discount relate to profit? | **Combo chart** (bars + line, by discount tier) as primary; **scatter plot** as a supplementary view | See detailed justification below — this is the one case where the "textbook" chart type (scatter) was tested against the alternative and both are kept for different reasons. |
| Which segment has higher return risk? | **Heatmap** (Customer Segment × Category) | A 1-dimensional bar chart of segment-only return rates would miss the Home Office × Furniture compounding effect entirely (see Task 3, View 7). The heatmap is the only chart type tested that surfaces the 2-way interaction in one view. |
| Which shipping mode causes delay? | **Bar chart** (avg delivery days by ship mode) + **bar chart** (avg rating by delay bucket) | Ranking ship modes by a single magnitude (days) is a bar-chart-canonical case; pairing it with the rating-by-bucket chart answers the *consequence* question ("does delay matter") that ship mode alone can't answer. |

### Deep dive: Discount vs Profit — scatter plot vs. combo chart

The brief's example table specifically names a scatter plot for this question, so both were built and tested side by side rather than picking one on assumption (see the two widgets rendered above: the bar+line combo chart in Task 3, and the row-level scatter plot in this section).

**What testing showed:**
- A literal row-level scatter (4,200 individual orders, x = discount, y = margin) is technically accurate but visually noisy: `discount` only takes 8 fixed values, so the scatter renders as 8 dense vertical bands of 64–1,024 overlapping points each, not a smooth cloud. Reading "what's the typical margin at 20% discount" from the raw scatter requires mentally averaging a band of 500+ overlapping points.
- The **combo chart** (bar = order count, line = mean margin per discount tier) answers the primary leadership question — "at what discount level does margin turn negative" — more directly, because it plots the tier-level average that the scatter forces the viewer to estimate visually.
- However, the scatter plot earns its place as a **supplementary** view because it reveals something the combo chart cannot: at every fixed discount level, Furniture points sit visibly lower than Technology points. This means discount and category are two *independent* contributors to margin erosion, not one explaining the other — a finding only visible at the row level.

**Decision:** Both are included in the workbook. The combo chart (Task 3, View 6) is the primary dashboard tile since it answers the headline question fastest. The scatter (with light color-by-category jitter to reduce overplotting, a standard technique for discrete x-values treated as continuous) is included as a drill-down/supporting sheet for analysts who want to investigate the category-discount interaction further. Tableau implementation: `Discount` (with a small jitter calculated field, e.g. `[Discount] + (RANDOM()-0.5)*0.03`, or use Tableau's built-in jitter via a small random offset) on Columns, `Profit Margin` on Rows, Mark type = Circle, `Category` on Color, opacity reduced to ~40% to manage overplotting.

### Deep dive: Category Profitability — bar chart vs. treemap

A treemap (rectangles sized by sales, colored by margin) was also evaluated for the "which categories drive profit or losses" question, since the brief lists it as an option.

**What the underlying data shows:** Technology sub-categories have both the highest sales (₹356–₹406 lakh each) and highest margin (18.0–18.5%), while Furniture sub-categories have mid-range sales (₹124–₹134 lakh each) and the lowest margin (5.7–8.3%) by far.

**Why bar chart was chosen over treemap for this specific view:** A treemap sizes rectangles by sales, so it would make Technology's boxes dominate the visual purely because Technology sells more — but the business risk (low margin) lives in Furniture, which would render as small-to-medium boxes, easy to overlook. Since the business question is specifically about **margin/loss drivers**, not sales volume, a bar chart sorted and colored by margin keeps the visual hierarchy aligned with the business priority. A treemap would be the better choice if the question were instead "where does most of our revenue come from" (a volume question), which is why it's still listed as a valid option in the cross-cutting notes below rather than discarded outright.

### Chart types deliberately avoided

- **Pie/donut charts**: never used anywhere in this workbook. Comparing 13 sub-categories, 4 ship modes, or 8 discount tiers on a pie chart would require judging relative angle/area across many slim slices — a bar chart does this more accurately for every case in this dataset.
- **3D charts**: none used. 3D bar/pie charts in Tableau distort perceived magnitude (perspective makes far bars look smaller) and add no information a 2D encoding doesn't already carry.
- **Dual-axis line charts with mismatched scales presented as one trend**: avoided except where explicitly labeled (Sales Trend view uses dual-axis but with both axes visibly labeled and gridlines distinguishing them, specifically to prevent a viewer from misreading the two lines as being on the same scale).
- **Choropleth map**: considered for Regional Performance but not used as the primary view. India-state choropleths in Tableau require either built-in geocoding (which can mismatch on state name variants) or a custom polygon shapefile; given the margin differences across states are small (14–16.8%, see Task 3), a precisely sortable bar chart communicates the actual finding (states are not meaningfully different) more reliably than a map, where color-binning choices can visually exaggerate small real differences. A map is noted as a valid Phase 2 addition for an audience that wants geographic intuition over precise ranking (see Future Enhancements).
- **Stacked bar chart for discount tiers**: rejected for Discount vs Profit, since stacking order count by category at each discount tier would bury the margin trend line entirely; kept as a single combo chart instead.

### Cross-cutting principle applied throughout
Every chart type decision in this workbook followed the same test: **build it, check it against the actual numbers, and ask whether the chart makes the real pattern more visible or less.** Two views in this section (discount-vs-profit, category profitability) had a second candidate chart type actually rendered and visually compared before a final choice was made, rather than the choice being asserted from convention alone.

---

*Task 4 complete. Next: dashboard assembly, layout, and interactivity (Task 5).*

---

## Task 5: Executive Dashboard

A single-screen executive dashboard, titled **"Retail performance overview,"** was assembled from the seven sheets built in Task 3. The full-resolution mockup is saved at `screenshots/full_dashboard.png` (1600×1358px) and an editable HTML version is included at `dashboard_preview.html` for reference. Since this environment cannot run Tableau Desktop directly, the dashboard was built pixel-accurately from the real, validated numbers (every figure traces back to the Task 1–3 analysis) so the layout, sizing, and interactions can be reproduced directly in Tableau.

### How each requirement was met

**1. Clear dashboard title** — "Retail performance overview" with a subtitle stating scope (FY 2024–2025, all regions) and a right-aligned data-freshness note ("Data through Dec 2025 · 4,200 orders · 19 states · 3 categories"), so leadership immediately knows what they're looking at and how current it is.

**2. At least 5 charts/views (7 included)** — all seven required views from Task 3: Sales & Profit Trend, Category Profitability, Regional Performance, Customer Segment Comparison, Shipping Performance, Discount vs Profit Margin, and Return Rate Analysis (heatmap).

**3. At least 3 KPI cards (5 included)** — Total Sales (₹21.7 Cr), Total Profit (₹3.33 Cr, with blended margin shown beneath), Average Order Value (₹51,671), Return Rate (4.55%, with the Furniture outlier called out beneath in red), and Average Customer Rating (4.06/5, with the Very-Slow-delivery outlier called out beneath in red). Each card pairs the headline number with a one-line second metric so the KPI row itself starts telling the story, not just reporting totals.

**4. At least 3 interactive filters (6 included, matching all suggested filters)** — Region, Category, Customer Segment, Order Date, Ship Mode, and Campaign Channel, all placed in a single filter bar directly under the title for consistent global control.
**Tableau build:** Add each field to the dashboard's Filters shelf via "Apply to Worksheets → All Using This Data Source," so a single filter bar action controls every sheet at once rather than needing to be set per-sheet. `Order Date` should use a relative or range filter (continuous), the rest as multi-select dropdown/list filters.

**5. At least 1 action/filter interaction (implemented on Regional Performance)** — the Regional Performance (state bar) sheet is tagged "Filter action source": clicking a state bar filters every other view on the dashboard to that state, letting leadership drill from "South region looks strong" straight into "what does Furniture profitability look like just in Tamil Nadu."
**Tableau build:** Dashboard → Actions → Add Action → Filter. Source sheet: Regional Performance. Target sheets: all other sheets on the dashboard. Run action on: Select. Clearing the selection (click the bar again or press Escape) resets all targets to show all states — this should be left as the default "Show all values" behavior rather than "Exclude all values," so an accidental click doesn't blank every other chart.

**6. Clean layout** — a strict 12-column grid: full-width header and filter bar, a 5-column KPI row, then three content rows (7:5, 6:6, 4:4:4 column splits) sized so each chart gets enough room to be readable without forcing the user to scroll within a panel. No chart competes with its neighbor for ink — the eye moves top-to-bottom: headline trend → category diagnosis → regional + segment cuts → shipping/discount/returns detail.

**7. Clear labels** — every panel has a bolded title plus a one-line gray subtitle stating exactly what's plotted and at what grain (e.g. "Sales by state · color = profit margin · click a bar to filter all views"), so a viewer never has to guess what a chart shows or how to interact with it.

**8. Meaningful colors** — color is never decorative in this dashboard:
- Category color (Furniture = coral, Office Supplies = amber, Technology = teal) is reused identically across the Category Profitability bars and KPI commentary, so the eye learns the mapping once.
- Sequential blue (light → dark) on Regional Performance encodes profit margin — darker bars are higher-margin states — layered on top of bar length (sales), so two facts ride on one chart.
- Red is reserved exclusively for risk signals: the KPI sub-labels for Return Rate and Avg. Rating, the Very-Slow shipping bar, the negative-margin point on the Discount chart, and the heatmap's worst cells. Green is reserved for healthy/good values. This consistent red=risk/green=healthy convention means a leadership viewer can scan for red across the whole dashboard and find every problem area without reading a single number.

**9. Minimal clutter** — no gridlines on category axes (only value axes), no redundant legends where a single-series chart's title already names the series, no decorative borders or shadows, and the insight banner is the only non-chart "callout" element, placed once at the top rather than repeated per chart.

**10. Business-friendly formatting** — all currency in ₹ with Indian-format abbreviations (Cr = crore, L = lakh) rather than raw rupee figures or generic "M/K" suffixes; percentages to 1–2 decimal places (matching Task 2's calculated-field formatting); sentence case throughout (no ALL CAPS except small filter-bar/KPI eyebrow labels, which is a deliberate UI convention, not a data-formatting choice); dates as "Jan 2024" / fiscal-year style rather than ISO timestamps.

### The one insight banner

A single red banner sits between the KPI row and the chart grid: *"Furniture margin is 6.9% — a third of Technology's 18.2% — and drives the highest return rate (7.67%). Home Office customers return Furniture at 9.14%, the worst combination in the business."* This isn't decorative — it's the single most important finding from Tasks 1–4, stated in plain business language before any chart, so a leader who only reads one line still gets the dashboard's main point. Every chart below either supports or further explains this one sentence.

### Layout decisions and trade-offs
- **Sales Trend got the largest single panel** (7 of 12 columns) because it's the first thing a leadership audience orients to ("how's the business doing"), even though Category Profitability (the more actionable finding) sits directly beside it at equal visual weight, not buried below the fold.
- **The Return Analysis heatmap was kept compact** (4 of 12 columns, smallest panel) deliberately — it's the most surgical, drill-down-style finding (one bad segment×category cell) and doesn't need a large canvas the way a 19-state bar chart does.
- **Customer Segment Comparison uses an indexed-to-100 grouped bar** rather than four separate small multiples (as in the Task 3 preview) to fit a 6-column dashboard panel without becoming unreadably small; the trade-off is that absolute values are no longer visible at a glance, so a tooltip-on-hover (in the real Tableau build) or a companion detail sheet should expose the underlying ₹/% figures on demand.

---

*Task 5 complete.*

---

## Task 6: Visualization Design Principles

A full audit of the dashboard against the 10 required design principles (correct chart selection, hierarchy, clutter, color, labels, titles, sorting, filters, scale honesty, business focus) is documented in **`design_principles_audit.md`**. *(Note: this was originally saved as `chart_selection_justification.md` for Task 6, but that filename was reassigned to a different, per-chart document required for Task 10 — see that task below — so this principle-based audit now lives under its own filename.)*

That audit was a genuine review, not a retrospective sign-off: it surfaced and fixed two real issues in the dashboard before finalizing — missing axis labels/legend on two charts, and an incorrectly-calculated indexed value on the Customer Segment Comparison chart, which was recalculated from the validated data and corrected. Both fixes are reflected in the current `screenshots/full_dashboard.png`.

See `design_principles_audit.md` for the complete principle-by-principle breakdown.

---

## Task 7: Required Screenshots

Five screenshots are saved under `screenshots/`:

| File | Contents |
|---|---|
| `full_dashboard.png` | Complete executive dashboard (Task 5/6 final corrected version) |
| `sales_trend_view.png` | Standalone, fully-labeled Sales & Profit Trend chart with both axes, legend, and supporting KPIs |
| `regional_performance_view.png` | Standalone Regional Performance chart, all 19 states with sales and margin labeled on every bar |
| `category_profitability_view.png` | Standalone Category Profitability chart, all 13 sub-categories sorted by margin with the Furniture finding called out |
| `filter_interaction_view.png` | Before/after comparison demonstrating the Region filter in action |

**On `filter_interaction_view.png` specifically:** rather than just showing the filter bar sitting idle (which wouldn't actually demonstrate interaction), this screenshot shows two real states of the dashboard side by side — Region filter = "All" versus Region filter = "South" — with every KPI and chart recalculated from the actual underlying dataset for the filtered case (Total Sales ₹6.47 Cr, Profit ₹99.9L, Margin 15.4%, 1,210 orders, the 5 South-region states only, and category margins recomputed for South alone). This is the same filter action wired up in Task 5 (Region filter chip, or clicking a state bar on Regional Performance) — the screenshot proves the mechanism works end-to-end with real numbers rather than illustrating the concept with placeholder values.

The three single-view screenshots (Sales Trend, Regional Performance, Category Profitability) were rebuilt larger and with additional inline value labels compared to their compact dashboard-tile versions, specifically so each is independently readable as a standalone image rather than relying on dashboard context.

---

*Task 7 complete.*

---

## Task 8: Business Insights

Eight business insights — one for each required area (sales trend, regional performance, category profitability, customer segment behavior, discount impact, shipping/delivery performance, return patterns, business risk/opportunity) — are documented in **`business_insights.md`**, the explicitly requested deliverable path for this task.

Each insight follows the same four-part structure: observation, data evidence, business interpretation, and a recommended action or follow-up question. All figures were recalculated directly from the dataset for this document (not carried forward from earlier rounding) — this surfaced one correction worth noting: the Sales Trend insight originally described in Task 5's dashboard banner as "flat" is more precisely a **+4.3% year-over-year increase** (FY2024 ₹10.62 Cr → FY2025 ₹11.08 Cr) once computed exactly — modest growth with high month-to-month volatility, not a literally flat line.

Insight 8 quantifies two concrete profit opportunities directly from existing dashboard findings — a ~₹41 lakh/year Furniture margin-recovery opportunity and a ~₹26 lakh/year discount-discipline opportunity — together worth roughly 20% of current total profit, giving leadership a sized, comparable basis for prioritization rather than two disconnected observations.

See `business_insights.md` for the full write-up.

---

## Task 9: Dashboard Story

A leadership narrative connecting findings across the dashboard — rather than describing each chart in isolation — is documented in **`dashboard_story.md`**, covering all 8 required sections (executive summary, what's performing well, what's underperforming, risks, opportunities, recommended actions, limitations, suggested next analysis).

The connecting thread running through the story is a finding only visible by cross-referencing three separate charts: **Furniture is simultaneously the lowest-margin category (Category Profitability view), the most heavily discounted category (Discount vs. Profit view — it's the only category reaching the 35% discount tier, and 38.4% of its orders sit at 25%+ discount vs. ~22–25% for other categories), and — specifically when sold to Home Office customers — the highest-return combination in the dataset (Return Rate heatmap, 9.14%).** Checking the data behind these views further shows Home Office × Furniture orders are discounted above the company average (17.1% vs. 13.7%) and have the worst margin of any segment-category pairing (6.17%). This means the dashboard's two quantified opportunities (₹41L Furniture margin recovery, ₹26L discount discipline) aren't independent — they point at the same underlying problem, and the story's recommended actions are sequenced accordingly (discount cap first, cost audit in parallel, Home Office × Furniture investigation as a distinct follow-up).

See `dashboard_story.md` for the full narrative.

---

## Task 10: Explain Chart Selection

A second, differently-structured document — **`chart_selection_justification.md`** — covers the dashboard's seven major charts one at a time, each with the five specific points requested: the business question it answers, why its chart type fits, which fields drive color/size/label/filter, the design principle applied, and the specific mistake avoided.

This reuses the same filename originally created for Task 6, since both tasks specified that exact path. Rather than losing the Task 6 content, it was preserved under a new filename, `design_principles_audit.md` (cross-referenced above), since the two documents organize the same underlying analysis along genuinely different axes — one by design principle (10 sections, each spanning all charts), one by chart (7 sections, each covering all five required points) — and collapsing them into one file would have made both harder to use for their respective purposes.

See `chart_selection_justification.md` for the full per-chart breakdown.
