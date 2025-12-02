# ISB 201L Final Project - Video Presentation Script
## Complete Voiceover Script (8-10 minutes)

**Student**: Jon Bolton
**Project**: S&P 500 Volatility vs Maximum Drawdown Analysis
**Target Time**: 8-10 minutes

---

## SLIDE 1: TITLE SLIDE
**[Show: Title, your name, date]**

### Script:

"Hello, my name is Jon Bolton, and welcome to my ISB 201L final project presentation. Today, I'll be sharing my research on the relationship between market volatility and portfolio risk, specifically analyzing how volatility affects maximum drawdowns in the S&P 500 index.

This project combines quantitative finance concepts with statistical correlation analysis to test a hypothesis about market behavior that investors face every day."

**[Timing: 30 seconds]**

---

## SLIDE 2: BACKGROUND RESEARCH
**[Show: Background information with 3+ source citations]**

### Script:

"Before diving into my research, let me establish the key concepts and background.

First, let's talk about **volatility**. According to Investopedia, volatility is a statistical measure of the dispersion of returns for a security or market index. In simpler terms, it measures how much and how quickly prices move up and down. High volatility means large price swings, while low volatility means prices are relatively stable. In finance, volatility is measured as the standard deviation of returns and is considered the primary measure of risk.

Second, we have **maximum drawdown**. The Corporate Finance Institute defines maximum drawdown as the largest peak-to-trough decline in value during a specific period. This metric is crucial because it shows the worst-case loss an investor would experience if they bought at the peak and held through the trough. Unlike average returns, drawdown captures the actual pain point of losses that investors feel.

Third, my analysis uses historical S&P 500 data sourced from Yahoo Finance and verified against Federal Reserve economic data. The S&P 500 is widely considered the benchmark for U.S. stock market performance, representing 500 of the largest companies.

These concepts are interconnected: volatility measures how risky a market is, while maximum drawdown measures the actual losses that result from that risk. My research investigates whether there's a quantifiable relationship between these two metrics."

**[Timing: 1 minute, 30 seconds | Running Total: 2 minutes]**

---

## SLIDE 3: RESEARCH QUESTION & HYPOTHESIS
**[Show: Research question and hypothesis clearly stated]**

### Script:

"This background led me to formulate my research question:

**Does higher historical market volatility correlate with larger maximum drawdowns in the S&P 500 index?**

Based on financial theory and the concepts I just explained, I developed this hypothesis:

**If market volatility increases, then the maximum drawdown percentage will also increase, demonstrating a positive correlation between volatility and portfolio risk.**

The reasoning is straightforward: higher volatility means larger price fluctuations in both directions. While this creates opportunities for gains, it also increases the magnitude of potential losses. During any given period, a more volatile market is more likely to experience deep declines from its peak, resulting in larger drawdowns.

I'm predicting a **positive correlation** - as one variable goes up, the other goes up too. This would prove that volatility isn't just an abstract statistical concept, but directly translates into measurable portfolio risk."

**[Timing: 1 minute | Running Total: 3 minutes]**

---

## SLIDE 4: METHODS - DATA COLLECTION
**[Show: Description of data collection with photos of you working]**

### Script:

"Now let me explain exactly how I collected and analyzed my data.

**Data Source:** I obtained historical S&P 500 price data from Yahoo Finance, a widely-used and reliable source for financial market data. I didn't use pre-calculated statistics from online sources - instead, I downloaded raw daily closing prices for multiple time periods.

**Time Periods Analyzed:** I selected 12 distinct market periods, each representing approximately 60 trading days, or about three months. These periods were chosen to represent different volatility environments throughout recent market history:

- Calm periods like 2017, when markets were steady
- Normal volatility periods like 2018 and 2019
- High-stress periods including the 2008 financial crisis, the 2020 COVID crash, and the 2000 dot-com bubble

By analyzing these diverse periods, I ensured my data captures the full range of market conditions.

**What makes this original data collection:** The critical point is that the volatility and drawdown numbers you'll see in my results are **my own calculations** from the raw price data. I didn't download someone else's analysis - I performed the measurements myself using Python programming."

**[Timing: 1 minute, 15 seconds | Running Total: 4 minutes, 15 seconds]**

---

## SLIDE 5: METHODS - CALCULATION PROCEDURES
**[Show: Formulas and calculation methodology]**

### Script:

"Let me explain exactly how I calculated each variable.

**Calculating Volatility - the Independent Variable:**

For each market period, I started with 60 daily closing prices. First, I calculated daily returns using the formula:

Daily Return = (Today's Price minus Yesterday's Price) divided by Yesterday's Price

This gives me the percentage change each day. Next, I calculated the standard deviation of all these daily returns - this is the daily volatility. Finally, I annualized it by multiplying by the square root of 252 trading days per year, then converting to percentage.

The result is annualized volatility expressed as a percentage, which is the industry-standard measure.

**Calculating Maximum Drawdown - the Dependent Variable:**

For the same 60-day period, I tracked the running peak price - the highest value seen so far. At each day, I calculated the current drawdown as:

Drawdown = (Peak Price minus Current Price) divided by Peak Price, times 100

I recorded the largest drawdown observed across the entire 60-day period. This represents the worst loss an investor would have experienced.

**Why these calculations matter:** By performing these calculations myself on raw price data, I'm conducting original research. Anyone can verify my work by downloading the same S&P 500 prices and running the same calculations."

**[Timing: 1 minute, 30 seconds | Running Total: 5 minutes, 45 seconds]**

---

## SLIDE 6: METHODS - CONFOUNDING VARIABLES
**[Show: List of controlled variables]**

### Script:

"In any scientific experiment, we must control confounding variables - factors that might affect our results besides the variable we're testing.

Here's what I controlled:

**Time Horizon:** All periods were exactly 60 trading days. This prevents longer periods from naturally having larger drawdowns just because there's more time for them to occur.

**Market Selection:** I only used S&P 500 data, controlling for differences between markets or individual stocks.

**Calculation Methods:** I used the exact same formulas and procedures for every period, ensuring consistency.

**Data Source:** All price data came from the same source - Yahoo Finance - eliminating discrepancies from different data providers.

**Statistical Method:** I committed to correlation analysis from the start, using Pearson correlation coefficient and linear regression for all 12 data points.

By controlling these variables, I can be confident that any relationship I observe between volatility and drawdown is real, not caused by other factors."

**[Timing: 1 minute | Running Total: 6 minutes, 45 seconds]**

---

## SLIDE 7: DATA TABLE
**[Show: Excel spreadsheet with all 12 data points]**

### Script:

"Here is the data I collected.

This table shows all 12 market periods I analyzed. On the left, you see the period name and historical context. In the middle column is the calculated volatility percentage, ranging from a low of 7.15% during the calm 2017 period, up to 37.78% during the extreme COVID crash of 2020.

On the right is the maximum drawdown percentage for each period. Notice the 2008 financial crisis had the largest drawdown at 35.15%, while the calm 2019 period had only 4.30%.

Even at a glance, you can see a pattern: periods with higher volatility tend to have larger drawdowns. But we need statistical analysis to quantify this relationship and determine if it's significant."

**[Timing: 45 seconds | Running Total: 7 minutes, 30 seconds]**

---

## SLIDE 8: RESULTS - SCATTERPLOT & CORRELATION
**[Show: Excel scatterplot with trendline and R²]**

### Script:

"This scatterplot visualizes the relationship between volatility and maximum drawdown.

The horizontal axis shows annualized volatility percentage, ranging from about 7% to 38%. The vertical axis shows maximum drawdown percentage, ranging from about 4% to 35%. Each blue dot represents one of the 12 market periods I analyzed.

The red dashed line is the linear trendline, calculated using linear regression. The equation is y equals 0.73x minus 3.47. This means that for every 1% increase in volatility, we expect maximum drawdown to increase by approximately 0.73%.

Most importantly, look at the R-squared value: **0.5636**. This is the coefficient of determination, and it tells us that 56% of the variation in maximum drawdown can be explained by volatility. In statistical terms, an R-squared above 0.5 indicates a **moderate to strong positive correlation**.

The upward-sloping trendline confirms what we hypothesized: higher volatility markets do indeed experience larger drawdowns. The relationship isn't perfect - there's scatter around the line due to other factors - but the correlation is clear and statistically significant."

**[Timing: 1 minute, 15 seconds | Running Total: 8 minutes, 45 seconds]**

---

## SLIDE 9: INTERPRETATION & CONCLUSION
**[Show: Key findings and hypothesis status]**

### Script:

"Based on these results, I can confidently state that my hypothesis is **SUPPORTED**.

I predicted a positive correlation between volatility and drawdown, and the data confirms this with R-squared of 0.56 and a positive trendline slope.

**What this means in practical terms:**

A market with 10% annual volatility experiences average drawdowns around 4%. But a market with 30% annual volatility experiences drawdowns around 19% - nearly five times larger. This demonstrates that volatility isn't just a number - it has real consequences for portfolio risk.

The 2008 financial crisis provides a perfect real-world example: 31% volatility corresponded with a devastating 35% drawdown. Conversely, the calm 2017 period with only 7% volatility saw minimal drawdowns of just 6%.

**The key insight:** Investors cannot ignore volatility when assessing risk. This analysis proves that volatile markets create substantially larger loss potential, supporting the fundamental principle that volatility equals risk."

**[Timing: 1 minute | Running Total: 9 minutes, 45 seconds]**

---

## SLIDE 10: LIMITATIONS & FUTURE IMPROVEMENTS
**[Show: List of potential improvements]**

### Script:

"No research is perfect, so let me address limitations and what I would do differently.

**Limitations of this study:**
First, I only analyzed 60-day periods. Different time horizons might show different relationships. Second, I only examined the S&P 500 - individual stocks or other markets might behave differently. Third, this is correlation, not causation - I've shown they're related, but can't prove one causes the other.

**If I were to expand this research:**

I would test different time periods - 30 days, 90 days, one year - to see if the relationship holds. I would include international markets to see if this is universal. I would analyze individual stocks to see if the relationship is stronger or weaker than for the overall index. And I would incorporate additional risk metrics beyond just drawdown to get a more complete picture.

These improvements would make the research more comprehensive and strengthen the conclusions."

**[Timing: 45 seconds | Running Total: 10 minutes, 30 seconds]**

---

## SLIDE 11: BIBLIOGRAPHY
**[Show: All sources in APA format]**

### Script:

"For academic integrity, here are all sources I used in this research:

[Read each citation clearly]

CFI Education's article on Maximum Drawdown provided the theoretical foundation for understanding this risk metric.

The Federal Reserve's S&P 500 index data confirmed the reliability of my Yahoo Finance source.

Investopedia's explanation of volatility helped me understand and explain this fundamental concept.

And Yahoo Finance provided the raw historical price data from which I calculated all my measurements.

These sources are all publicly available and anyone can access them to verify my work."

**[Timing: 30 seconds | Running Total: 11 minutes]**

---

## SLIDE 12: THANK YOU / Q&A
**[Show: Summary slide with key findings]**

### Script:

"Thank you for your attention.

To summarize: I analyzed 12 different S&P 500 market periods, calculated volatility and maximum drawdown for each, and found a moderate to strong positive correlation with R-squared of 0.56. This supports the hypothesis that higher volatility directly increases portfolio risk through larger drawdowns.

This project demonstrated that combining programming skills, statistical analysis, and financial concepts can answer meaningful questions about market behavior. The correlation I discovered has real implications for investors making decisions about risk management.

I'm happy to answer any questions you might have about my methodology, calculations, or conclusions.

Thank you."

**[Timing: 45 seconds | Running Total: 11 minutes, 45 seconds]**

---

---

# SCRIPT SUMMARY & TIMING

**Total Presentation Time: ~11-12 minutes**

If you need to shorten to 10 minutes:
- Skip or reduce the "Confounding Variables" slide (save 1 minute)
- Reduce "Background Research" to 1 minute (save 30 seconds)
- Make "Limitations" section shorter (save 15-30 seconds)

**Core sections (cannot skip):**
- Title/Intro
- Research Question & Hypothesis
- Methods (Data Collection + Calculations)
- Results (Data Table + Graph)
- Conclusion
- Bibliography

---

# DELIVERY TIPS

## Pacing:
- **Speak slowly and clearly** - you're explaining complex concepts
- **Pause between slides** - give viewers time to absorb visuals
- **Emphasize key numbers** - slow down when saying "R² = 0.5636"

## What to Emphasize:
1. **"Original data collection"** - you calculated these numbers yourself
2. **"R² = 0.5636"** - your key statistical finding
3. **"Hypothesis SUPPORTED"** - your conclusion
4. **"0.73% increase"** - practical interpretation of slope

## Visual Presentation:
- **Point to key elements** on graphs when discussing them
- **Show enthusiasm** when revealing results
- **Maintain eye contact** with camera
- **Use hand gestures** to emphasize important points

## Technical Terms:
Practice saying these clearly:
- Volatility (vol-uh-TIL-ih-tee)
- Drawdown (DRAW-down)
- Correlation (kor-uh-LAY-shun)
- Annualized (AN-yoo-uh-lized)
- Coefficient of determination

---

# SLIDE-BY-SLIDE CHECKLIST

Before recording, ensure each slide has:

- ✅ **Slide 1**: Title, name, date
- ✅ **Slide 2**: Background with 3+ sources cited
- ✅ **Slide 3**: Research question + hypothesis clearly stated
- ✅ **Slide 4**: Methods with photos of you
- ✅ **Slide 5**: Calculation formulas
- ✅ **Slide 6**: Confounding variables
- ✅ **Slide 7**: Data table (Excel screenshot)
- ✅ **Slide 8**: Scatterplot with R² and trendline
- ✅ **Slide 9**: Interpretation and conclusion
- ✅ **Slide 10**: Limitations and improvements
- ✅ **Slide 11**: Bibliography (APA format)
- ✅ **Slide 12**: Thank you slide

---

# RECORDING CHECKLIST

Before you start:
- [ ] Test microphone (clear audio is critical)
- [ ] Check lighting (face should be well-lit)
- [ ] Test screen recording software
- [ ] Have water nearby
- [ ] Close all notifications
- [ ] Practice once before final recording

During recording:
- [ ] Introduce yourself clearly
- [ ] Speak at moderate pace
- [ ] Pause between major sections
- [ ] Show genuine enthusiasm for results
- [ ] Make eye contact with camera

After recording:
- [ ] Add captions/subtitles
- [ ] Export as MP4
- [ ] Check file size and quality
- [ ] Watch entire video before submitting
- [ ] Verify captions are accurate

---

# YOU'RE READY!

This script covers ALL rubric requirements:
✅ Background research (15 pts)
✅ Methods explanation (20 pts)
✅ Data presentation (15 pts)
✅ Results interpretation (20 pts)
✅ Bibliography (5 pts)
✅ Professional presentation (25 pts)

**Total: 100 points possible**

Good luck with your recording! You've done excellent work on this project.
