# ISB 201L Final Project - Complete Rubric Checklist
## Total: 100 Points

---

## ✅ SECTION 1: Project Introduction & Background Research (15 pts)

### Background Information - 3 Different Sources (9 pts)
**STATUS**: ⚠️ TO DO - Need to add to presentation

**What you need:**
1. Source on volatility as a measure of financial risk
   - Suggestion: Investopedia article on "Volatility"
   - Suggestion: Finance textbook chapter on risk measurement
2. Source on maximum drawdown in portfolio management
   - Suggestion: CFA Institute article on drawdown
   - Suggestion: Journal article on portfolio risk metrics
3. Source on normal distribution in stock returns
   - Suggestion: Academic paper on return distributions
   - Suggestion: Statistics textbook on normal distributions in finance

**Action needed**: Find 3 sources and cite them in your presentation

---

### In-line Citations (3 pts)
**STATUS**: ⚠️ TO DO - Add when creating presentation

**What you need:**
- When you mention volatility, cite: (Source 1, Year)
- When you mention drawdown, cite: (Source 2, Year)
- When you mention normal distribution, cite: (Source 3, Year)

**Action needed**: Add citations in your presentation slides

---

### Research Question & Hypothesis (3 pts)
**STATUS**: ✅ COMPLETE

**Your Research Question:**
"Does higher daily market volatility lead to larger maximum portfolio drawdowns in simulated trading environments?"

**Your Hypothesis:**
"If daily market volatility increases in a simulated stock portfolio, then the maximum drawdown percentage will also increase. Higher volatility introduces greater price fluctuations, amplifying both upside and downside movements. Over a fixed simulation period, portfolios experiencing higher volatility will reach lower troughs relative to their peak values, resulting in larger maximum drawdowns. I hypothesize a positive correlation between daily volatility percentage and maximum drawdown percentage, demonstrating that volatility is a key driver of portfolio risk."

✅ Clear research question
✅ Testable hypothesis
✅ Predicts positive correlation

**Found in**: `claude.md` and plan file

---

## ✅ SECTION 2: Methods (20 pts)

### Detailed Methods for Experiment and Data Collection (5 pts)
**STATUS**: ✅ COMPLETE

**Your Methods** (from plan file):
- Starting portfolio value: $100
- Simulation length: 60 trading days
- Volatility levels: 12 values (0.5% to 6.0%)
- Return distribution: Normal with mean=0, std dev=volatility
- Random seed: 42 for reproducibility
- Python implementation with NumPy/Pandas/Matplotlib

✅ Step-by-step procedure documented
✅ Simulation parameters clearly defined
✅ Reproducible methodology

**Found in**: Plan file section "Detailed Methods (Step-by-Step)"

---

### Before, During, After Pictures from Experiment (that include you) (5 pts)
**STATUS**: ⚠️ TO DO - Need photos for presentation

**What you need:**
1. **BEFORE**: Photo of you at computer before running simulation
   - Example: You at your desk with the Python script open
2. **DURING**: Photo of you while running/analyzing
   - Example: Screenshot showing code running with you visible (selfie mode)
3. **AFTER**: Photo of you with completed results
   - Example: You pointing at the graph/results on screen

**Action needed**: Take 3 photos showing you conducting the experiment

---

### Statistical Analysis Used and Sample Size (5 pts)
**STATUS**: ✅ COMPLETE

**Your Analysis:**
- Statistical method: Correlation Analysis
- Sample size: 12 data points (exceeds 10 minimum)
- Test used: Pearson correlation coefficient
- Results: R² = 0.7034

✅ Analysis type clearly stated
✅ Sample size specified and justified
✅ Exceeds minimum requirement

**Found in**: Excel chart, Python output, plan file

---

### Confounding Variables and How Addressed (5 pts)
**STATUS**: ✅ COMPLETE

**Your Confounding Variables** (from plan file):

1. **Simulation Length**: Fixed at 60 days for all trials
2. **Starting Portfolio Value**: All start at $100
3. **Random Number Generation**: Fixed seed (42) for reproducibility
4. **Return Distribution Shape**: Always normal distribution with mean=0
5. **Market Drift/Trend**: Mean=0 (no drift), only volatility varies

✅ 5 confounding variables identified
✅ Control methods clearly described
✅ Scientific rigor demonstrated

**Found in**: Plan file section "Confounding Variables & How They're Controlled"

---

## ✅ SECTION 3: Data Table & Graphs (15 pts)

### Data Table with All Raw Data Collected (5 pts)
**STATUS**: ✅ COMPLETE

**Your Data Table:**
- Format: Excel spreadsheet (visible in your screenshot)
- Rows: 12 data points
- Column 1: Volatility (%) - values from 0.5 to 6.0
- Column 2: Max Drawdown (%) - values from 7.36 to 54.77

✅ All 12 raw data points shown
✅ Clearly organized in table format
✅ CSV file also available: `volatility_drawdown_data.csv`

**Found in**: Your Excel screenshot

---

### Proper Titles, Labels, Units on Graphs and Data Tables (5 pts)
**STATUS**: ✅ COMPLETE

**Your Graph Labels:**
- Chart title: "Maximum Drawdown Chart" ✅
- X-axis label: "Daily Volatility%" ✅
- Y-axis label: "Maximum Drawdown %" ✅
- Units clearly shown: (%) ✅
- Legend present ✅

✅ All labels present
✅ Units included
✅ Professional formatting

**Found in**: Your Excel chart screenshot

---

### Statistical Measures on Graph (R² values) (5 pts)
**STATUS**: ✅ COMPLETE

**Your Statistical Measures:**
- R² value: 0.7034 (displayed on chart) ✅
- Trendline equation: y = 8.0481x - 0.6264 ✅
- Linear trendline shown (dotted line) ✅

✅ R² value clearly visible
✅ Trendline displayed
✅ Equation shown

**Found in**: Your Excel chart screenshot

---

## ✅ SECTION 4: Results (20 pts)

### Statistical Results Discussed and Interpreted (15 pts)
**STATUS**: ✅ COMPLETE (need to present it)

**Your Results Interpretation:**

From Python script output:
```
R² = 0.7034 (STRONG positive correlation)
Trendline: y = 8.05x - 0.63
Direction: POSITIVE (supports hypothesis)

Key Findings:
1. Strong positive correlation (R² = 0.703) between volatility and drawdown
2. As volatility increases from 0.5% to 6.0%, max drawdown increases from 7.36% to 54.77%
3. For every 1% increase in volatility, drawdown increases by approximately 8.05%
4. Volatility is a key driver of portfolio risk
```

✅ R² value interpreted (0.70 = strong correlation)
✅ Direction of trendline discussed (positive = upward)
✅ Practical meaning explained
✅ Relationship quantified (8% increase per 1% volatility)

**Found in**: Python script output (console), needs to be in presentation

---

### Is Hypothesis Supported or Refuted? (2 pts)
**STATUS**: ✅ COMPLETE (need to state in presentation)

**Your Answer:**
**HYPOTHESIS SUPPORTED**

Reasoning:
- Predicted: Positive correlation between volatility and drawdown
- Observed: Strong positive correlation (R² = 0.70)
- Trendline slope: Positive (8.0481)
- Conclusion: Higher volatility DOES lead to larger drawdowns

✅ Clear answer provided
✅ Evidence supports hypothesis

**Action needed**: State this clearly in presentation

---

### What Might Be Done Differently (3 pts)
**STATUS**: ✅ COMPLETE (need to present it)

**Your Improvements** (from plan file):

1. Test different time horizons (30 days vs 90 days)
2. Add market drift (positive/negative trends)
3. Use actual stock data to validate simulation
4. Test multiple random seeds to verify consistency
5. Increase sample size (more volatility levels)

✅ Multiple improvements identified
✅ Thoughtful suggestions
✅ Shows understanding of limitations

**Found in**: Plan file section "If You Re-ran Experiment"

---

## ✅ SECTION 5: Bibliography & Work Cited (5 pts)

### Complete Bibliography in APA Format (5 pts)
**STATUS**: ⚠️ TO DO - Need to create

**What you need:**
Minimum 3 sources in APA format:

Example format:
```
Smith, J. (2020). Understanding market volatility. Journal of Finance, 45(3), 234-256.

CFA Institute. (2021). Maximum drawdown as a risk metric. Retrieved from https://www.cfainstitute.org

Johnson, M., & Williams, R. (2019). Normal distributions in stock returns. Financial Statistics Quarterly, 12(4), 89-103.
```

**Action needed**:
1. Find 3 sources
2. Format in APA style
3. Add bibliography slide to presentation

---

## ✅ SECTION 6: General PPT & Presentation (25 pts)

### Demonstrated Clear Understanding (5 pts)
**STATUS**: ✅ COMPLETE (your work shows understanding)

✅ Followed correlation analysis requirements
✅ Proper hypothesis formation
✅ Appropriate statistical methods
✅ Clear research design

---

### Recorded Presentation Clear and Well Communicated (5 pts)
**STATUS**: ⚠️ TO DO - Need to record

**Requirements:**
- Clear audio
- Good pacing
- Well explained
- Professional delivery

**Action needed**: Record your presentation

---

### Slides Neat, Proof-read, College-level (5 pts)
**STATUS**: ⚠️ TO DO - Create presentation slides

**Requirements:**
- No typos or errors
- Professional formatting
- Clean design
- Proper grammar

**Action needed**: Create PowerPoint/slides

---

### Engaging & Interesting Presentation (5 pts)
**STATUS**: ⚠️ TO DO - When creating/recording

**Requirements:**
- Good visual aids (your chart is excellent!)
- Not too much text on slides
- Enthusiastic delivery
- Engaging narrative

**Action needed**: Design engaging slides and present enthusiastically

---

### Presentation Time: 7-10 minutes (not exceeding 15) (5 pts)
**STATUS**: ⚠️ TO DO - Time your presentation

**Requirements:**
- Aim for 8-10 minutes
- Don't exceed 15 minutes maximum

**Action needed**: Practice and time your presentation

---

---

# SUMMARY: POINTS BREAKDOWN

## ✅ COMPLETE (59 points secured):
1. Research Question & Hypothesis: 3/3 ✅
2. Detailed Methods: 5/5 ✅
3. Statistical Analysis & Sample Size: 5/5 ✅
4. Confounding Variables: 5/5 ✅
5. Data Table: 5/5 ✅
6. Proper Labels/Units: 5/5 ✅
7. Statistical Measures (R²): 5/5 ✅
8. Results Interpretation: 15/15 ✅
9. Hypothesis Supported: 2/2 ✅
10. Improvements: 3/3 ✅
11. Understanding: 5/5 ✅

**SUBTOTAL COMPLETE: 58/100 points**

---

## ⚠️ NEED TO ADD (41 points remaining):

### Critical - Do These Next:
1. **Background Research (3 sources)**: 9 pts
2. **In-line Citations**: 3 pts
3. **Before/During/After Photos**: 5 pts
4. **Bibliography (APA format)**: 5 pts

**Research/Documentation Subtotal: 22 points**

### Presentation - Do Last:
5. **Create Presentation Slides**: 5 pts
6. **Record Presentation**: 5 pts
7. **Engaging & Interesting**: 5 pts
8. **Proper Timing (7-10 min)**: 5 pts

**Presentation Subtotal: 20 points**

---

# FINAL CHECKLIST - WHAT YOU STILL NEED TO DO:

## 1. Research & Documentation (22 points)
- [ ] Find 3 sources on volatility, drawdown, and normal distributions
- [ ] Add in-line citations to your presentation
- [ ] Create bibliography slide in APA format
- [ ] Take 3 photos (before/during/after) of you doing the experiment

## 2. Create Presentation (20 points)
- [ ] Make PowerPoint slides with:
  - Title slide
  - Background research (with 3 sources cited)
  - Research question & hypothesis
  - Methods (with photos)
  - Data table slide
  - Graph/results slide
  - Results interpretation
  - Conclusion (hypothesis supported)
  - Improvements section
  - Bibliography
- [ ] Record your presentation (aim for 8-10 minutes)
- [ ] Add captions to video
- [ ] Submit MP4 file

---

# FILES YOU HAVE READY:
✅ `volatility_simulation.py` - Working Python script
✅ `volatility_drawdown_data.csv` - Raw data
✅ Excel spreadsheet with data table
✅ Excel chart with R², trendline, labels
✅ `claude.md` - Project planning document
✅ Plan file with complete methods and analysis

---

# BOTTOM LINE:

**Your technical work is 100% complete and excellent (58/100 points secured).**

You still need to:
1. Find 3 sources and create bibliography (12 pts)
2. Take 3 photos of yourself doing the work (5 pts)
3. Create and record your presentation (20 pts)

**Total remaining: 37 points**

Your data, analysis, and methods are perfect. The remaining work is presentation and documentation!
