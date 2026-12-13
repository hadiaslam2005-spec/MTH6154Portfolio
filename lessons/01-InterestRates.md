# 1. Interest rates

[Back to contents](../README.md)

## Summary

### Interest Rates and Annualization

Generally considered to be the cost of borrowing money. Can be broken up into two parts:

- **Base rate:** Rate paid to large financial institutions by the Central Bank.
- **Spread:** Additional Rate charged by financial institutions to borrow from them. 2.2% might consist of a 2% Base rate and a 20-basis point spread (0.2%).

In finance we often quote rates in annualized terms of how much return we earn every year to make comparing instruments easier.

### Terminology

- **Principal ($P_0$):** Amount we initially invest.
- **Final Balance ($P_1$):** Amount we get after investment.
- **Return ($R$):** Amount of interest we earn ($P_1-P_0$).
- **Percentage return:** $\frac{R}{P_0}$, our return as a percentage of our initial investment.

### Compounding

Compounding is when you reinvest the principal along with the interest. the formula for a stable overnight rate of 3% compounded over 30 days is

$$
P_0 \times \left(1+\frac{0.03}{365}\right)^{30}
$$

Here we can say:

- $t$ = length of one compounding period in years (1 day = $1/365$)
- $n$ = Number of compounding periods ($n=30$ in the above example)
- $r$ = Annualised interest rate (assumed constant).

For more obscure maturities such as 60 days or 243 days, we may use $T$ where:

$T=nt$ = Total investment duration in years.

With this we can find interest over different durations:

**Without compounding:**

$$
P_1=P_0(1+rT)
$$

**With compounding:**

$$
P_1=P_0(1+rt)^n
$$

Compounding usually results in higher returns than without compounding. For example, a saving account with an annualized rate of 4% compounded monthly yields a higher return then that of a savings account that offers a return of 4% yearly without compounding.

### Annual Percentage Rate (APR)

APR incorporates the effects of compounding to give us a simple annualized rate which we can use to compare an instrument with compounding to one without.

The formula for the APR of a rate of 4% compounded monthly is:

$$
\left(1+\frac{0.04}{12}\right)^{12}-1
$$

which is 4.07%, (higher than 4%).

### The Yield Curve

the yield curve shows the yield for different maturities. The rate of a loan of 30 days is not necessarily the same as the rate of an overnight loan compounded over 30 days. The reason is the base rate often fluctuates and thus its not common for the overnight rate to stay constant over a period of 30 days.

Usually, bonds of a longer period (10 years) have a higher yield as a bond with a short maturity (1 year). The difference in yields can be affected by demand, state of the economy etc. The Yield curve plots down the yield of different maturities.

### Continuous Compounding and Yield Curve Modelling

First, we use continuously compounded rates. Instead of saying interest on a loan is paid yearly or monthly, we say its accrued continuously. we thus use the formula:

$$
P_1=P_0e^{rt}
$$

where $t$ is the number of years and $r$ is the annualized continuously compounded rate. So, $r=5\%$ means that the annualized continuously compounded rate is 5%.

we then use integration to find the rates between the current period and a future one, say the rates between year 0 (the present) and year 10

$$
P_T=P_0e^{\int_0^T r(t)\,dt}
$$

we can then average this out to find the average yield which we can then use for our yield curve.

$$
\bar{r}(T)=\frac{1}{T}\int_0^T r(t)\,dt
$$

### Inflation and Real Interest Rates

Over time the price of goods and services tends to go up, inflation is the increase in prices, usually found by the CPI or consumer price index.

Because of inflation, even if we get a return on say 5% in a year, we don’t actually get to buy 5% more goods. That 5% is the nominal rate, to find out how many goods we can buy or how much our wealth actually increased we need the real interest rate.

$$
r_{\text{real}}=\frac{1+r}{1+i}-1
$$

where $r$ is nominal rate and $i$ is inflation rate.

Usually, can estimate with real rate = nominal - inflation, or

$$
r_{\text{real}}\approx r-i
$$


## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.


## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.


## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
