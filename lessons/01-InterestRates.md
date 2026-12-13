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

### Exercise 1 (from Exercise Sheet 1)

Suppose you put £700 in a bank account with nominal interest rate 3%.

#### (a) How much money will be in the bank account three years from now?

Sanity check: Because of compounding, (iv) > (ii) > (iii) > (i).

**(i) Compounded annually**

$$
700(1+0.03)^3 \approx 764.91
$$

**(ii) Compounded monthly**

$$
700\left(1+\frac{0.03}{12}\right)^{36}
\approx 765.84
$$

**(iii) Compounded semi-annually**

$$
700\left(1+\frac{0.03}{2}\right)^6
\approx 765.41
$$

**(iv) Compounded continuously**

$$
700e^{0.03\times3}\approx765.92
$$

#### (b) Find the effective interest rates for each case.

**(i) Compounded annually**

$n=1$

$$
r_{\text{eff}}=\left(1+\frac{0.03}{1}\right)^1-1
=0.03
$$

or 3%.

**(ii) Compounded monthly**

$n=12$

$$
r_{\text{eff}}=\left(1+\frac{0.03}{12}\right)^{12}-1
\approx0.03041595691
$$

or 3.04%.

**(iii) Compounded semi-annually**

$n=2$

$$
r_{\text{eff}}=\left(1+\frac{0.03}{2}\right)^2-1
=0.030225
$$

or 3.02%.

**(iv) Compounded continuously**

$n\to\infty$

$$
r_{\text{eff}}=e^{0.03}-1
\approx0.03045453395
$$

or 3.05%.

#### (c) Suppose the inflation rate is 2%. Calculate the inflation-adjusted interest rate for each case.

Inflation rate = 2%.

**(i) Compounded annually**

$$
r_{\text{real}}=\frac{1+0.03}{1+0.02}-1
\approx0.009804
$$

**(ii) Compounded monthly**

$$
r_{\text{real}}=\frac{1+0.03041595691}{1+0.02}-1
\approx0.01021172246
$$

**(iii) Compounded semi-annually**

$$
r_{\text{real}}=\frac{1+0.030225}{1+0.02}-1
\approx0.0100245098
$$

**(iv) Compounded continuously**

$$
r_{\text{real}}=\frac{1+0.03045453395}{1+0.02}-1
\approx0.01024954309
$$

#### (d) Suppose interest is compounded semi-annually. How long will it take for the bank balance to grow to £1,000?

Assume semi-annual compounding.

$$
700\left(1+\frac{0.03}{2}\right)^{2t}
\geq1000
$$

$$
(1.015)^{2t}\geq\frac{10}{7}
$$

$$
1.015^t\geq\sqrt{\frac{10}{7}}
$$

$$
\log_{1.015}\sqrt{\frac{10}{7}}\leq t
$$

$$
11.978\lesssim t
$$

Therefore, $t=12$ years.

---

### Exercise 8 (from Exercise Sheet 1)

Consider a deposit of $1 that accrues a nominal interest rate of 100% compounded n times a year. Calculate how much money you will have in the bank in one year as n tends to infinity.

$$
\lim_{n\to\infty}
\left(1+\frac{1\times1}{n}\right)^n
=e^{1\times1}
$$

Therefore,

$$
1\times e^{1\times1}\approx2.718281828
$$

or $2.72.


## My example

Imagine you want to save money into an account with a rate of 5% compounded yearly, how much will the balance be in 10 years if

- a) the initial deposit is 1000 USD, and
- b) you do not take out or put money into the account during the 10 years?

To solve this we can use the following formula:

$$
P_0(1+rt)^n
$$

where:

- $P_0$ = initial deposit
- $r$ = annualised interest rate
- $t$ = length of compounding periods in years
- $n$ = number of compounding periods

$r=5\%$, $t=1$ (due to yearly compounding), and $n=10$.

Therefore:

$$
1,000\times(1+0.05\times1)^{10}\approx1,628.89
$$



## Spreadsheet

This Excel spreadsheet contains a 10-year Savings Account Calculator.

To use it, simply change the initial deposit and interest rate (highlighted in yellow) to your desired values. The calculator will show the yearly changes in your account balance and the total interest earned over the investment period.

**Important note:** The investment period is fixed at 10 years, and the calculator assumes annual compounding.

[Download the Excel spreadsheet](../spreadsheets/01-InterestRates.xlsx)
