# Week 5 – Stochastic Rates

## Summary

### 5.1 Forward Rate Agreements

Previously in the course, we discussed hedging and, in general, checking whether our investments or cash flows were safe under the assumption of known interest rates. In this lesson, we look at the more realistic scenario — future interest rates are not known.

One way to hedge against unknown future interest rate changes is by entering into a forward rate agreement. For example, let's suppose you will receive \$100 in a year's time, and you owe \$110 in two years' time. Ideally, you would put it in a bank with a 10% annual rate, but you don't know what the rates will be in a year's time. So instead, you enter an FRA with a bank. You agree to give the bank \$100 in a year's time, and they will give you \$110 in two years' time. Put differently, they agree to give you a rate of 10%.

In this scenario, you are now hedged. The bank has taken the interest rate risk upon itself. If the bank does not hedge its position, it will earn money if rates go higher than what it offered you.

This is a hypothetical example. In reality, the rate that they will actually agree upon in the forward rate agreement will be dependent on the spot rates.

For example, a two-year spot rate would be an annualised effective rate agreed upon today to borrow or lend money for two years. So, a two-year spot rate of 3.5% means that you can borrow money for two years at an effective annual interest rate of 3.5%.

The following is the formula that relates the discount factor $D(T)$ at time $T$ to the corresponding spot rate $s_T$:

$$
D(T)=\frac{1}{(1+s_T)^T}
$$

The forward rate stems from spot rates and is the rate that will start in $X$ years in the future and will last for $Y$ years. For example, a forward rate that starts in two years and lasts for one year uses the two-year and three-year spot rates.

To find it, we use the $X$-year and $(X+Y)$-year spot rates, as seen in the following formula:

$$
(1+f_{t_1,t_2})^{t_2-t_1}
=\frac{(1+s_{t_2})^{t_2}}{(1+s_{t_1})^{t_1}}
$$

Where $t_1$ is $X$ years in the future and $t_2$ is $X+Y$ years in the future.

This defines the fair FRA rate. Under the assumptions of the model, any other rate would give rise to arbitrage, meaning it is possible to make money with no risk of loss. No-arbitrage is a common assumption in financial mathematics.

### 5.2 Stochastic Rates

Stochastic rates are essentially rates that involve random variables. Let's consider future continuously compounded interest rates to be random. We can model them with the random variable $R(t,t+\Delta T)$, which represents the annualised interest rate between time $t$ and $t+\Delta T$.

Normally, we assume it to be normally distributed. For example:

$$
R(t,t+\Delta T)\sim\mathcal{N}(\mu,\sigma^2)
$$

With $\mu$ being the mean and $\sigma$ being the standard deviation.

Using this, we can now look at what value we will get if we invest \$100 in a savings account starting in one year for a total of three years.

Since we are dealing with random variables, we will use probabilities. For example:

$$
\mathbb{P}(100e^{3R}>120)
$$

This gives us the probability that our investment will grow above \$120.

Whilst this is good, we can make our calculations simpler by considering the entire growth factor ($e^{3R}$) as a lognormal random variable, which has useful properties such as only having positive values and being right-skewed.

#### What is a Lognormal Distribution?

If $X$ is a normally distributed variable, then $e^X$ is a lognormally distributed variable. Therefore, $e^{R\Delta t}$ is also a lognormal random variable.

The notation

$$
X\sim\mathrm{LogNormal}(\mu,\sigma^2)
$$

means that

$$
X=\exp(Y),\quad Y\sim\mathcal{N}(\mu,\sigma^2)
$$

#### Expectation and Variance of a Lognormal Distribution

The expectation of our variable $e^R$ is not $e^\mu$. Even though $\mu$ is the expected value of $R$, we need to add a variance term, as shown in the following equation.

If

$$
X\sim\mathrm{LogNormal}(\mu,\sigma^2)
$$

Then:

$$
\mathbb{E}(X)=\exp\left(\mu+\frac{\sigma^2}{2}\right)
$$

Similarly, the variance of the same lognormal random variable is given by the following equation:

$$
\mathrm{Var}(X)
=e^{2\mu+\sigma^2}(e^{\sigma^2}-1)
$$

#### Product of Independent Lognormal Variables

In statistics, the sum of independent normal random variables results in a normal random variable whose mean and variance are the sums of the means and variances of the underlying random variables.

From this, we derive that the product of independent lognormal random variables is itself a lognormal random variable whose underlying normal distribution has parameters equal to the sums of the underlying normal distributions' means and variances.

For example, if $X$ and $Y$ are independent:

$$
X\sim\mathrm{LogNormal}(5,2^2)
$$

$$
Y\sim\mathrm{LogNormal}(3,1.5^2)
$$

And

$$
Z=X\times Y
$$

Then $Z$ is lognormally distributed with the following distribution:

$$
Z\sim\mathrm{LogNormal}(8,4+1.5^2)
$$

Knowing this is important for tackling rolling deposits.

#### Rolling Deposits

Imagine we deposit \$100 in a savings account and reinvest the accumulated balance at the end of every year. We know the current rate for the first year. For the second year and subsequent years, the rates, and more particularly the growth factors, are unknown.

We make the following assumptions to simplify the calculations:

- **Assumption 1:** $R(1,2),\ldots,R(n-1,n)$ are normally distributed.
- **Assumption 2:** $R(1,2),\ldots,R(n-1,n)$ are independent.
- **Assumption 3:** $R(1,2),\ldots,R(n-1,n)$ are identically distributed.

We know that the following will apply to our \$100:

$$
P_n=100e^{R_1}\cdot e^{R_2}\cdots e^{R_n}
$$

$$
P_n=100e^{R_1+R_2+\cdots+R_n}
$$

However, we know $100e^{R_1}$, so we separate it out:

$$
P_n=100e^{R_1}\cdot e^{R_2+\cdots+R_n}
$$

The remaining growth factor is a random variable. However, we know that it is actually a lognormal random variable with the distribution:

$$
e^{R_2+\cdots+R_n}
\sim\mathrm{LogNormal}
((n-1)\mu,(n-1)\sigma^2)
$$

Therefore, using the expected value formula above, we can find the expected value of our savings.

For an initial deposit of $P$:

$$
\mathbb{E}(P_n)
=Pe^{R_1}e^{(n-1)\mu+(n-1)\sigma^2/2}
$$

**NOTE:** The additional variance term in the exponent is called the convexity adjustment. Also, the assumptions we made are not all entirely realistic, mainly assumptions 2 and 3.


## Solved Exercises

### Question 1

We are given the random variable:

$$
R=
\begin{cases}
0.03 & \text{with probability }0.3\\
0.035 & \text{with probability }0.7
\end{cases}
$$

#### a) Continuous Compounding

We will have $Pe^R$ at the end, but we do not know what its value will be since it is a random variable.

$$
Pe^R=
\begin{cases}
Pe^{0.03} & \text{with probability }0.3\\
Pe^{0.035} & \text{with probability }0.7
\end{cases}
$$

The expected value is simply a weighted average:

$$
\mathbb{E}(Pe^R)=0.3Pe^{0.03}+0.7Pe^{0.035}
$$

$$
=P(0.3e^{0.03}+0.7e^{0.035})
$$

$$
\approx 1.03407P
$$

#### b) Effective Interest Rate

We will have $P(1+R)$, but we do not know what its value will be as it is a random variable.

$$
P(1+R)=
\begin{cases}
P(1.03) & \text{with probability }0.3\\
P(1.035) & \text{with probability }0.7
\end{cases}
$$

The expected value is simply a weighted sum:

$$
\mathbb{E}(P(1+R))=0.3P(1.03)+0.7P(1.035)
$$

$$
=P(0.3(1.03)+0.7(1.035))
$$

$$
=1.0335P
$$

### Question 2

#### a) Expected Interest Rate

$$
\mathbb{E}(R)=0.3(0.03)+0.7(0.035)
$$

$$
=0.0335=3.35\%
$$

#### b) Growth Factor Using the Expected Rate

$$
e^{\mathbb{E}(R)}=e^{0.0335}
$$

$$
\approx 1.03406744
$$

#### c) Expected Growth Factor

$$
\mathbb{E}(e^R)=0.3e^{0.03}+0.7e^{0.035}
$$

$$
\approx 1.034070156
$$

#### d) Comparison

No, they should not be equal.

$$
\mathbb{E}(e^R)\neq e^{\mathbb{E}(R)}
$$


## My Worked Example

Find the fair forward rate, $f_{1,3}$, given the following spot rates:

- 1-year spot rate = 3%
- 2-year spot rate = 3.5%
- 3-year spot rate = 4%

Since we are looking for $f_{1,3}$, we only need the 1-year and 3-year spot rates.

We can then use the formula:

$$
(1+f_{1,3})^2=\frac{(1.04)^3}{(1.03)^1}
$$

Rearranging:

$$
f_{1,3}=\sqrt{\frac{1.04^3}{1.03}}-1
$$

$$
f_{1,3}\approx4.5\%
$$


## Spreadsheet

Users can enter the necessary spot rates and maturities (highlighted in yellow)

The Calculator will output the implied Forward Rate. 

[Download the Forward Interest Rate Calculator](../spreadsheets/05-StochasticRates.xlsx)
