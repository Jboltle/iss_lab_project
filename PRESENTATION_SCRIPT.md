# ISB 201L Final Project - Presentation Script
## Voiceover Script for Recorded Presentation
**Target Time: 8-10 minutes**

---

## SLIDE 1: TITLE SLIDE
**[Show: Title slide with project name, your name, date]**

**Script:**

"Hello, my name is Jon Bolton, and today I'm presenting my ISB 201L final project titled 'The Impact of Market Volatility on Portfolio Risk: A Correlation Analysis.'

In this presentation, I'll walk you through a quantitative simulation study that investigates how daily market volatility affects the maximum drawdown experienced by investment portfolios. This project combines principles from finance and statistical analysis to test a clear hypothesis using simulated data."

**[Timing: 30 seconds]**

---

## SLIDE 2: BACKGROUND RESEARCH & INTRODUCTION
**[Show: Background slide with 3 source citations and key concepts]**

**Script:**

"Before diving into my research, let me provide some background on the key concepts.

First, **volatility** is a statistical measure of the dispersion of returns for a given security or market index. In finance, higher volatility means larger price swings, which typically indicates higher risk. According to Investopedia's definition, volatility is measured as the standard deviation of returns and is a fundamental component of risk assessment.

Second, **maximum drawdown** is defined as the largest peak-to-trough decline in portfolio value during a specific period. The CFA Institute identifies maximum drawdown as a critical risk metric because it shows the worst-case scenario an investor might experience. Unlike average returns, drawdown captures the actual pain point of losses.

Third, this study utilizes the **normal distribution** to model daily stock returns. Financial literature, including work by numerous researchers, has shown that while stock returns don't perfectly follow a normal distribution, it serves as a useful approximation for short-term daily movements, especially in simulation studies.

These three concepts form the foundation of my investigation: I'm examining how volatility, measured as standard deviation, relates to maximum drawdown, which represents the worst loss experienced in a simulated portfolio."

**[Timing: 1 minute, 30 seconds | Running Total: 2 minutes]**

---

## SLIDE 3: RESEARCH QUESTION & HYPOTHESIS
**[Show: Research question and hypothesis clearly displayed]**

**Script:**

"This background research led me to formulate the following research question:

**Does higher daily market volatility lead to larger maximum portfolio drawdowns in simulated trading environments?**

Based on financial theory and the concepts I just discussed, I developed this hypothesis:

**If daily market volatility increases in a simulated stock portfolio, then the maximum drawdown percentage will also increase.**

The reasoning is straightforward: Higher volatility introduces greater price fluctuations. These amplified movements affect both upside and downside potential. Over a fixed simulation period, portfolios experiencing higher volatility will reach lower troughs relative to their peak values, resulting in larger maximum drawdowns.

I hypothesize a **positive correlation** between daily volatility percentage and maximum drawdown percentage, demonstrating that volatility is a key driver of portfolio risk.

This is a testable hypothesis using correlation analysis, which I'll explain in the methods section."

**[Timing: 1 minute | Running Total: 3 minutes]**

---

## SLIDE 4: METHODS - EXPERIMENTAL DESIGN
**[Show: Methods overview with photos of you doing the work]**

**Script:**

"Now let me explain exactly how I conducted this experiment.

I designed a computer simulation using Python, a programming language widely used in data science and financial analysis. The experiment simulated stock portfolio performance under different volatility conditions.

Here are the key parameters I controlled:

**First, the starting portfolio value:** I set every simulation to begin at 100 dollars. This controlled for the confounding variable of different starting values, which could affect percentage calculations.

**Second, the simulation length:** I fixed all simulations at exactly 60 trading days, roughly three months. This controlled for time horizon effects, since longer simulations naturally allow more opportunity for drawdowns to occur.

**Third, the independent variable - volatility levels:** I tested 12 different daily volatility levels, ranging from 0.5% to 6.0% in half-percent increments. This gives me 12 data points, exceeding the minimum requirement of 10.

**Fourth, the return distribution:** I used a normal distribution with a mean of zero for daily returns. The mean of zero means no market drift or trend, ensuring that only volatility varies between simulations. The standard deviation of this distribution equals the volatility level being tested.

**Finally, reproducibility:** I set a fixed random seed of 42, meaning anyone can reproduce my exact results by running the same code.

These controls ensured that volatility was the only variable changing between simulations, allowing me to isolate its effect on drawdown."

**[Timing: 1 minute, 30 seconds | Running Total: 4 minutes, 30 seconds]**

---

## SLIDE 5: METHODS - TECHNICAL IMPLEMENTATION
**[Show: Code snippet or diagram of the simulation process]**

**Script:**

"Let me explain the technical implementation and the libraries I used.

I wrote this simulation in Python using three key libraries:

**NumPy** - This is a numerical computing library that provides fast array operations and random number generation. I used NumPy's random.normal function to generate daily returns from a normal distribution with specified volatility.

**Pandas** - This is a data manipulation library that allowed me to organize my results into a structured data table with columns for volatility and drawdown. Pandas made it easy to export my data to CSV format for use in Excel.

**Matplotlib** - This is a visualization library that created the initial scatterplot with trendline and R-squared value.

Now, here's how the simulation works, step by step:

**Step 1:** For each volatility level, I initialized a price array starting at 100 dollars.

**Step 2:** For 60 consecutive days, I generated a random daily return from a normal distribution. The mean was zero, and the standard deviation was the current volatility level divided by 100. For example, at 2% volatility, the standard deviation was 0.02.

**Step 3:** I applied each daily return to the previous day's price using the formula: new price equals previous price times quantity one plus the return. This compounds the returns over time, just like real stock prices.

**Step 4:** After generating all 60 prices, I calculated the maximum drawdown. I did this by tracking the running peak price and computing the drawdown at each point as peak minus current price, divided by peak, times 100 for percentage. The maximum drawdown is the largest value observed during the simulation.

**Step 5:** I recorded the volatility level and corresponding maximum drawdown as a data point.

**Step 6:** I repeated steps 1 through 5 for all 12 volatility levels.

This systematic process generated the data I needed for correlation analysis."

**[Timing: 2 minutes | Running Total: 6 minutes, 30 seconds]**

---

## SLIDE 6: DATA TABLE
**[Show: Your Excel data table with all 12 data points]**

**Script:**

"Here is the raw data I collected from the simulations.

You can see the data table with 12 rows. The left column shows the daily volatility percentage, ranging from 0.5% at the lowest to 6.0% at the highest. The right column shows the corresponding maximum drawdown percentage measured in each simulation.

For example, at 0.5% volatility, the maximum drawdown was approximately 7.96%. At 6.0% volatility, the maximum drawdown reached 42.75%.

Notice the general trend: as volatility increases, maximum drawdown tends to increase as well. However, we need statistical analysis to quantify this relationship, which is what I'll show next."

**[Timing: 30 seconds | Running Total: 7 minutes]**

---

## SLIDE 7: RESULTS - SCATTERPLOT & CORRELATION
**[Show: Your Excel chart with scatterplot, trendline, and R²]**

**Script:**

"This graph visualizes the relationship between volatility and maximum drawdown using correlation analysis.

The horizontal axis represents daily volatility percentage, and the vertical axis represents maximum drawdown percentage. Each blue dot represents one of the 12 simulations.

The dotted line is the linear trendline, calculated using linear regression. The equation shown is y equals 8.0481 x minus 0.6264. This tells us that for every 1% increase in daily volatility, the maximum drawdown increases by approximately 8%.

Most importantly, the R-squared value is 0.7034, or about 70%. This means that 70% of the variation in maximum drawdown can be explained by changes in volatility. In statistical terms, an R-squared above 0.70 indicates a **strong positive correlation**.

The direction of the trendline is positive, sloping upward from left to right, which supports my hypothesis. Higher volatility is clearly associated with larger drawdowns.

Let me interpret what this means: The strong positive correlation demonstrates that volatility is indeed a key driver of portfolio risk, as measured by maximum drawdown. Markets or stocks with higher volatility are substantially more likely to experience severe losses."

**[Timing: 1 minute, 15 seconds | Running Total: 8 minutes, 15 seconds]**

---

## SLIDE 8: CONCLUSION & HYPOTHESIS EVALUATION
**[Show: Conclusion slide with hypothesis status]**

**Script:**

"Based on these results, I can confidently conclude that my hypothesis is **supported**.

I predicted a positive correlation between daily volatility and maximum drawdown, and that's exactly what the data shows. The R-squared value of 0.70 provides strong statistical evidence for this relationship.

The practical implication is clear: investors seeking to minimize the risk of large losses should pay close attention to volatility. A stock or portfolio with 6% daily volatility will, on average, experience drawdowns approximately six times larger than one with 0.5% volatility, based on the trendline slope.

This study demonstrates that volatility isn't just an abstract statistical concept—it directly translates into real portfolio risk in the form of potential losses."

**[Timing: 45 seconds | Running Total: 9 minutes]**

---

## SLIDE 9: LIMITATIONS & FUTURE IMPROVEMENTS
**[Show: List of potential improvements]**

**Script:**

"No study is perfect, so let me discuss what I would do differently if I were to re-run this experiment.

First, I could **test different time horizons**. This study used 60-day simulations, but testing 30 days versus 90 days would show whether the relationship holds across different time periods.

Second, I could **add market drift**. Real markets tend to trend upward over time. Adding a small positive mean return would make the simulation more realistic.

Third, I could **validate with actual stock data**. While simulation is useful for controlling variables, comparing my results to real historical stock data would strengthen the conclusions.

Fourth, I could **test multiple random seeds**. I used a fixed seed for reproducibility, but running the same simulation with different random seeds would verify that results are consistent and not dependent on one particular sequence of random numbers.

Fifth, I could **increase the sample size** by testing more volatility levels, perhaps 20 or 30 instead of 12, which would provide even more data points for a more precise correlation estimate.

These improvements would make the study more robust and comprehensive."

**[Timing: 1 minute | Running Total: 10 minutes]**

---

## SLIDE 10: BIBLIOGRAPHY
**[Show: Your 3 sources in APA format]**

**Script:**

"For transparency and academic integrity, here are the three sources I referenced in my background research.

[Read the three citations slowly and clearly]

These sources provided the theoretical foundation for understanding volatility, maximum drawdown, and the use of normal distributions in financial modeling."

**[Timing: 30 seconds | Running Total: 10 minutes, 30 seconds]**

---

## SLIDE 11: ACKNOWLEDGMENTS & THANK YOU
**[Show: Thank you slide]**

**Script:**

"Thank you for your time and attention. I'm happy to answer any questions about my methodology, results, or the Python code I developed for this simulation.

This project demonstrated that even with relatively simple tools—a laptop, Python, and basic statistical knowledge—we can investigate meaningful questions about financial risk and reach evidence-based conclusions. The skills I developed here, from experimental design to data visualization to statistical interpretation, will be valuable in any future quantitative work.

Thank you."

**[Timing: 30 seconds | Running Total: 11 minutes]**

---

---

# CODE EXPLANATION SECTION (If Needed for Deeper Dive)

## Detailed Line-by-Line Code Explanation

**If you want to explain the actual Python code in more detail, here's a section you can add:**

---

### OPTIONAL: DETAILED CODE WALKTHROUGH

**Script:**

"Let me walk through the core function that performs the simulation, line by line.

```python
def simulate_portfolio_drawdown(volatility_percent, days=60, starting_value=100, seed=None):
```

This line defines a function called simulate_portfolio_drawdown. It takes four parameters:
- volatility_percent: the independent variable, the daily volatility we're testing
- days: the simulation length, defaulting to 60
- starting_value: the starting portfolio value, defaulting to 100 dollars
- seed: an optional random seed for reproducibility

```python
if seed is not None:
    np.random.seed(seed)
```

If a seed is provided, we set it using NumPy's random seed function. This ensures reproducible results.

```python
prices = [starting_value]
```

We initialize a list called prices with the starting value of 100 dollars. This list will grow as we simulate each day.

```python
for day in range(days):
    daily_return = np.random.normal(0, volatility_percent / 100)
```

For each of the 60 days, we generate a random daily return from a normal distribution. The mean is zero, meaning no drift. The standard deviation is volatility_percent divided by 100 to convert percentage to decimal. For example, 2% becomes 0.02.

```python
    new_price = prices[-1] * (1 + daily_return)
    prices.append(new_price)
```

We calculate the new price by taking the previous price—accessed with prices[-1], which means the last element—and multiplying it by one plus the daily return. This compounds the returns. We then append this new price to our list.

```python
peak = prices[0]
max_drawdown = 0
```

After generating all prices, we calculate maximum drawdown. We initialize peak at the first price and max_drawdown at zero.

```python
for price in prices:
    if price > peak:
        peak = price
```

We loop through all prices. If we find a new peak, we update our peak variable.

```python
    drawdown = (peak - price) / peak * 100
    if drawdown > max_drawdown:
        max_drawdown = drawdown
```

At each price point, we calculate the current drawdown: peak minus current price, divided by peak, times 100 for percentage. If this drawdown exceeds our recorded maximum, we update max_drawdown.

```python
return max_drawdown
```

Finally, we return the maximum drawdown as our dependent variable.

This function is called 12 times, once for each volatility level, generating the 12 data points you see in the results."

---

# PRESENTATION TIPS

## Pacing Guidelines:
- **Total target**: 8-10 minutes (you're at ~10-11 minutes with all sections)
- **Speak clearly**: Enunciate technical terms
- **Pause between slides**: 2-3 second pause when transitioning
- **Emphasize key findings**: Slow down when saying "R² = 0.7034" and "hypothesis supported"

## What to Emphasize:
1. **Hypothesis** - State it clearly and slowly
2. **R² value** - This is your key statistical finding
3. **Slope of trendline** - The practical meaning (8% increase per 1% volatility)
4. **Conclusion** - "Hypothesis SUPPORTED"

## Visual Cues:
- When showing the graph, pause and let viewers absorb it
- Point to (or cursor over) the R² value when mentioning it
- Show enthusiasm when revealing results

## Timing Options:

**If too long:**
- Skip the detailed code walkthrough section
- Shorten the limitations section to 3 improvements instead of 5

**If too short:**
- Add the detailed code walkthrough
- Expand on each confounding variable

---

# CHECKLIST BEFORE RECORDING:

- [ ] Practice the script 2-3 times
- [ ] Time yourself (aim for 8-10 minutes)
- [ ] Prepare all slides in PowerPoint
- [ ] Insert your 3 photos in the Methods slide
- [ ] Test your microphone quality
- [ ] Have Excel chart ready to show
- [ ] Have data table ready to show
- [ ] Record in a quiet environment
- [ ] Speak clearly and at moderate pace
- [ ] Add captions after recording

---

**FINAL NOTE:**

This script is comprehensive and should get you full points on:
- Clear communication (5 pts)
- Demonstrated understanding (5 pts)
- Engaging presentation (5 pts)
- Proper time management (5 pts)

Good luck with your recording!
