# Chart Selection Justification

For each of the seven major charts on the executive dashboard (`screenshots/full_dashboard.png`), this document explains: the business question it answers, why its chart type fits that question, which fields drive color/size/label/filter, the design principle applied, and the specific mistake avoided in building it. (A companion document, `design_principles_audit.md`, covers the same dashboard from the other direction — organized by the 10 design principles rather than by chart — and is where the Task 6 deliverable now lives, since this filename was reassigned to this per-chart structure for Task 10.)

---

## 1. Sales & Profit Trend

**What question does it answer?**
"Is the business growing, and does profit move with sales or decouple from it?"

**Why is the chart type appropriate?**
A dual-axis line chart, with `Order Date` (monthly) on the x-axis and `Sales` / `Profit` as two lines. Time series data with 24 sequential monthly points is the canonical case for a line chart — it's the only chart type that lets a viewer read trajectory and momentum (is this month higher or lower than last month, and is that part of a run) at a glance, which a bar chart compresses into a less immediate visual judgment.

**What field is used for color, size, label, or filter?**
- **Color:** `Sales` = blue (solid line), `Profit` = green (dashed line) — the dash pattern is a second visual cue beyond color alone, so the two series remain distinguishable even if viewed in grayscale or by a colorblind viewer.
- **Label:** x-axis labeled by month (`YY-MM`); both y-axes labeled in ₹ lakh.
- **Filter:** `Order Date` (global filter bar), plus implicitly responds to `Region`, `Category`, `Customer Segment` filters since this is a `SUM(Sales)` / `SUM(Profit)` aggregate that recalculates under any global filter.

**What design principle was applied?**
Avoidance of misleading scales: both y-axes are explicitly labeled and color-matched to their series, specifically so a dual-axis chart — a format that can mislead if axes are unlabeled or unmatched in color — doesn't let a viewer misread the two lines as sharing one scale.

**What mistake was avoided?**
Truncating or auto-scaling the y-axis to dramatize month-to-month swings. The axis range (₹55L–₹115L for Sales) was set to comfortably bound the real data range, not tightened around the data to visually exaggerate the (real, but modest) month-to-month volatility.

---

## 2. Category Profitability

**What question does it answer?**
"Which product categories and sub-categories drive profit, and which drag it down?"

**Why is the chart type appropriate?**
A horizontal bar chart, one bar per sub-category, sorted by margin ascending. Bars are the right choice because the question is fundamentally a precise-ranking question across 13 discrete sub-categories — and sorting by the metric that matters (margin) rather than alphabetically or by sales is what makes the Furniture cluster visible in one glance instead of requiring the viewer to scan 13 unordered values.

**What field is used for color, size, label, or filter?**
- **Color:** `Category` (the parent dimension) — Furniture = coral, Office Supplies = amber, Technology = teal — so the four Furniture bars visually cluster together even though they're really being sorted by a different field (margin).
- **Size:** bar length = `Profit Margin` (the calculated field `SUM(Profit)/SUM(Sales)`).
- **Label:** each bar carries its exact margin percentage as a text label, plus total `Sales` for that sub-category as a secondary label, so the chart answers both "how profitable" and "how big" without needing a second chart.
- **Filter:** responds to `Region`, `Customer Segment`, `Order Date` from the global filter bar.

**What design principle was applied?**
Appropriate sorting: this is the single highest-leverage design choice on the whole dashboard. Sorting by margin (not sales, not alphabetically) is what turns 13 bars into an instantly-readable finding rather than a lookup table.

**What mistake was avoided?**
Using a treemap instead of a bar chart for this specific question. A treemap sizes rectangles by `Sales`, which would make Technology's boxes dominate the visual simply because it sells more — but the business question here is about margin risk, not sales volume, and Furniture (the actual risk) has only mid-range sales. A treemap would have buried the real finding under a volume-driven visual hierarchy that doesn't match the business priority.

---

## 3. Regional Performance

**What question does it answer?**
"Which states or regions generate the most sales, and are high-sales regions also high-margin regions?"

**Why is the chart type appropriate?**
A horizontal bar chart (one bar per state, sorted by sales descending) with margin layered on as color. Ranking 19 states by a precise magnitude is a bar-chart-canonical case; layering a second variable (margin) onto color lets the chart answer a two-part question without needing two separate charts or forcing the viewer to cross-reference a table.

**What field is used for color, size, label, or filter?**
- **Color:** `Profit Margin`, sequential blue ramp (4 steps, light to dark) — darker = higher margin.
- **Size:** bar length = `Sales`.
- **Label:** each bar labeled with its exact sales figure (e.g., "208.4L").
- **Filter:** `Region` (also wired as the dashboard's one filter action — clicking a bar filters every other sheet).

**What design principle was applied?**
Useful filters / action interaction: this chart was deliberately chosen as the dashboard's filter-action source (not, say, the Sales Trend chart) because state-level drill-down is the most natural "I want to see everything else for just this state" interaction a leadership viewer would want.

**What mistake was avoided?**
Using a choropleth map instead of a bar chart. State-level margins only range 14.1%–16.8% — a genuinely narrow, not-very-meaningful spread. A map's color-binning algorithm could visually exaggerate that narrow range into what looks like a dramatic regional divide that doesn't actually exist in the data; the bar chart's explicit value labels keep the real (small) spread honest instead.

---

## 4. Customer Segment Comparison

**What question does it answer?**
"Do Consumer, Corporate, and Home Office customers behave differently, and if so, on which specific metric?"

**Why is the chart type appropriate?**
A grouped bar chart with four metric groups (Sales, Margin, AOV, Return Rate) on one indexed axis (segment average = 100), three bars per group (one per segment). This format was chosen specifically because three of the four metrics are nearly identical across segments and only one diverges — a grouped bar lets all four metrics share one chart and one axis, so the one real outlier (Return Rate) is visible by comparison to the other three rather than requiring four separate charts that a viewer would have to mentally compare.

**What field is used for color, size, label, or filter?**
- **Color:** `Customer Segment` — Consumer = blue, Corporate = green, Home Office = amber — identical to the color used for segment anywhere else it appears on the dashboard.
- **Size:** bar height = each metric's value indexed to the 3-segment average (=100).
- **Label:** x-axis groups labeled by metric name with "(idx)" to flag the indexing; a legend identifies which color is which segment.
- **Filter:** `Customer Segment` (global filter bar).

**What design principle was applied?**
Avoidance of misleading scales, applied through disclosure rather than avoidance of indexing itself: indexing to 100 is what makes one shared axis possible across four metrics with very different natural units (₹, %, count), but an unlabeled indexed axis is a classic way charts mislead. The axis and subtitle explicitly state "indexed to segment average = 100" so the convention is disclosed, not hidden.

**What mistake was avoided?**
Plotting the four metrics on their raw, un-indexed scales in one chart. Sales (in lakhs), Margin (%), AOV (in ₹ thousands), and Return Rate (%) have wildly different natural ranges — doing this without indexing would have required either four separate y-axes (cluttered) or one axis that flattens three of the four metrics into invisible bars (misleading by omission).

---

## 5. Shipping Performance

**What question does it answer?**
"Does shipping speed affect customer satisfaction or returns, and if so, at what point does it become a problem?"

**Why is the chart type appropriate?**
A bar chart of average `Customer Rating` by **Shipping Delay Bucket** (a calculated field grouping `Delivery Days` into Fast/Standard/Slow/Very Slow). Bars were chosen over a line chart deliberately: a line would visually imply a continuous trend connecting the four buckets, but the real finding is a threshold effect (rating is flat across three buckets, then drops sharply in the fourth) — a line risks smoothing that threshold into what looks like a gradual decline, which isn't what the data shows.

**What field is used for color, size, label, or filter?**
- **Color:** conditional — green for Fast/Standard/Slow (rating ≥4.05), red for Very Slow (the one bucket where rating drops) — color here encodes the *finding* (which bucket is a problem), not just the category.
- **Size:** bar height = `AVG(Customer Rating)`.
- **Label:** each bar labeled with its exact rating; x-axis labeled with both the bucket name and its day-range (e.g., "Very Slow / 7+d") so the bucket boundaries set in Task 2 are visible on the chart itself, not just in documentation.
- **Filter:** `Ship Mode` (global filter bar).

**What design principle was applied?**
Focus on business interpretation: the red/green coloring is doing interpretive work, not decoration — it pre-answers "which of these four bars should I worry about" before the viewer reads a single number.

**What mistake was avoided?**
Truncating the y-axis tightly around the data (e.g., 3.85–4.10) to make a small absolute difference look dramatic. The axis was set to a wider, still-honest range (3.5–4.2) that shows the Very Slow drop as real and worth noting without inflating its visual size beyond what a 0.17-point rating difference actually represents.

---

## 6. Discount vs. Profit Margin

**What question does it answer?**
"At what discount level does margin stop being worth it, and how many orders are affected?"

**Why is the chart type appropriate?**
A combo chart — bars for `COUNTD(Order ID)` (volume) and a line for `Profit Margin` (the calculated field), both by `Discount` tier. This combo format directly answers a two-part business question (how much discounting is happening, and what is it costing) on one chart; a row-level scatter plot was also built and tested (see `README.md`, Task 4) but kept only as a supplementary drill-down view, since the combo chart's tier-level averages answer the primary leadership question faster than a scatter's overlapping point cloud.

**What field is used for color, size, label, or filter?**
- **Color:** bars = light blue (volume, left axis); line = red, with individual point markers colored green (margin ≥0%) or red (margin <0%) — color marks the break-even crossing directly on the chart.
- **Size:** bar height = order count per discount tier; line position = margin % per tier.
- **Label:** both axes explicitly labeled and color-matched (blue "Orders" left, red "Margin %" right) with a legend; x-axis labeled by discount tier (0%–35%).
- **Filter:** `Discount` is the chart's own dimension, not filtered externally; the chart responds to `Category`, `Region`, `Customer Segment` from the global bar.

**What design principle was applied?**
Proper labels, applied as a corrective: this chart's axis and legend labels were specifically reviewed and fixed during the Task 6 audit after an initial version was found to have unlabeled dual axes — a concrete instance of catching and fixing a labeling gap rather than assuming the first build was sufficient.

**What mistake was avoided?**
Letting the dual-axis bar+line format imply the bars and line are measuring the same thing. The explicit color-coded axis labels ("Orders" in blue, "Margin %" in red) prevent a viewer from misreading the chart as showing two series on one shared scale, which is a common dual-axis pitfall.

---

## 7. Return Rate Analysis

**What question does it answer?**
"Which combination of customer segment and product category has the highest return risk?"

**Why is the chart type appropriate?**
A heatmap (highlight table), `Customer Segment` × `Category`, color-coded by `Return Rate`. This is a genuinely two-dimensional question — neither a category-only bar chart nor a segment-only bar chart can show whether the two factors compound, since the worst real combination (Home Office × Furniture, 9.14%) is worse than what either single-dimension view would predict by itself. A heatmap is the only chart type tested that surfaces this interaction directly.

**What field is used for color, size, label, or filter?**
- **Color:** `Return Rate` (the calculated field `SUM(Return Flag)/COUNTD(Order ID)`), sequential red ramp (5 steps) — darker red = higher return rate.
- **Label:** every cell displays its exact percentage value; color is never the only encoding of the number.
- **Filter:** responds to `Region`, `Ship Mode`, `Order Date` from the global filter bar.

**What design principle was applied?**
Minimal clutter combined with focus on business interpretation: this chart was deliberately given the smallest panel on the dashboard (4 of 12 grid columns) because it's a surgical, already-narrow finding (one bad cell) rather than a chart that needs a large canvas — giving it outsized visual space would overstate its scope relative to what it actually shows.

**What mistake was avoided?**
Relying on color alone without a backing numeric label. A heatmap that only shows color intensity (no percentage text in each cell) forces the viewer to mentally calibrate against the legend for every cell — every cell here carries its own exact value so the color is a visual accelerant, not the only source of the information.
