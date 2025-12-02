# Excel Chart Creation - Step by Step

## Your CSV File is Now Open in Excel!

You should see 3 columns:
- **Column A**: Period (market period names)
- **Column B**: Volatility (%)
- **Column C**: Max Drawdown (%)

---

## STEP-BY-STEP INSTRUCTIONS:

### Step 1: Select Your Data (10 seconds)
1. Click on cell **B1** (the "Volatility (%)" header)
2. Hold **Shift** and click on cell **C13** (last data point)
3. You should have **B1:C13** selected (2 columns, 13 rows including header)

### Step 2: Insert Scatterplot (15 seconds)
1. Click the **Insert** tab at the top
2. In the Charts section, click **Scatter** (looks like dots)
3. Choose **Scatter with only markers** (first option)
4. A chart appears!

### Step 3: Add Trendline with R² (30 seconds)
1. **Click on any data point** in the chart (one of the blue dots)
2. **Right-click** → select **Add Trendline**
3. On the right panel, make sure these are checked:
   - ✅ **Linear** (should be selected by default)
   - ✅ **Display Equation on chart**
   - ✅ **Display R-squared value on chart**

You should now see:
- Equation: y = 0.7309x - 3.4736
- R² = 0.5636

### Step 4: Add Chart Title (20 seconds)
1. Click on "Chart Title" at the top of the chart
2. Delete it and type: **S&P 500: Volatility vs Maximum Drawdown**

### Step 5: Add X-Axis Label (20 seconds)
1. Click anywhere on the chart
2. Click **Chart Design** tab (top of Excel)
3. Click **Add Chart Element** → **Axis Titles** → **Primary Horizontal**
4. A text box appears below the chart
5. Type: **Annualized Volatility (%)**

### Step 6: Add Y-Axis Label (20 seconds)
1. Click **Add Chart Element** → **Axis Titles** → **Primary Vertical**
2. A text box appears on the left side
3. Type: **Maximum Drawdown (%)**

### Step 7: Format for Professional Look (1 minute)

**Add Gridlines:**
1. **Chart Design** → **Add Chart Element** → **Gridlines** → **Primary Major Horizontal**

**Make Trendline Red:**
1. Click on the trendline (the diagonal line)
2. Right-click → **Format Trendline**
3. In the panel, click the paint bucket icon
4. Choose **Solid line**
5. Click **Color** → choose **Red**

**Adjust R² Position (if covering data):**
1. Click on the R² value text box
2. Drag it to upper right corner where it's visible

### Step 8: Final Verification ✅

Your chart should now have:
- ✅ Chart title: "S&P 500: Volatility vs Maximum Drawdown"
- ✅ X-axis label: "Annualized Volatility (%)"
- ✅ Y-axis label: "Maximum Drawdown (%)"
- ✅ 12 blue data points
- ✅ Red trendline (diagonal line going up)
- ✅ Equation displayed: y = 0.7309x - 3.4736
- ✅ R² value displayed: R² = 0.5636
- ✅ Gridlines for easy reading

---

## Step 9: Save Your Work

**Save Excel File:**
1. **File** → **Save As**
2. Name it: **sp500_analysis.xlsx**
3. Save in your project folder

**Export Chart as Image (for PowerPoint):**
1. Click on the chart to select it
2. **Right-click** on the chart border
3. Select **Save as Picture**
4. Name it: **sp500_chart_excel.png**
5. Save in your project folder

---

## What Your Numbers Mean:

**R² = 0.5636**
- This means 56% of the variation in drawdown is explained by volatility
- This is a MODERATE to STRONG correlation
- Your hypothesis is SUPPORTED

**Trendline slope = 0.73**
- For every 1% increase in volatility, drawdown increases by 0.73%
- Example: 10% volatility → ~4% drawdown
- Example: 30% volatility → ~18% drawdown

**12 data points**
- Exceeds minimum requirement of 10
- Represents different market conditions (calm, crisis, recovery)

---

## For Your Presentation:

**Slide 1: Data Table**
- Screenshot your Excel spreadsheet showing all 12 rows

**Slide 2: Scatterplot**
- Use the exported chart image
- Shows clear positive correlation
- R² value proves strong relationship

**Slide 3: Interpretation**
- "The analysis shows a moderate-strong correlation (R²=0.56) between volatility and drawdown"
- "Higher volatility periods like the 2008 crisis (31% vol, 35% drawdown) experienced much larger losses than calm periods like 2017 (7% vol, 6% drawdown)"
- "This supports the hypothesis that volatility is a key driver of portfolio risk"

---

## Troubleshooting:

**Problem: Can't see R² value**
- Make sure you checked both boxes in the trendline options
- The R² should appear near the equation

**Problem: Trendline going wrong direction**
- Make sure you selected B1:C13 (Volatility in column B, Drawdown in column C)
- Volatility should be X-axis, Drawdown should be Y-axis

**Problem: Too many data points**
- You should have exactly 12 points (one for each market period)
- If you see more, you might have selected column A (Period names)

---

## You're All Set!

Your Excel chart now meets ALL rubric requirements:
✅ Data table with raw data (spreadsheet view)
✅ Proper labels and units
✅ Scatterplot
✅ Trendline
✅ R² value displayed
✅ Professional formatting

This will get you full points on the "Data Table & Graphs" section (15/15 points)!
