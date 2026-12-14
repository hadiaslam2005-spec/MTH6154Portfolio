# Week 3 – Immunisation

## Summary

### 3.1 Terminology

In finance, the term hedging is equivalent to the term immunisation used in insurance.

Hedging refers to safeguarding your position from changes in a market.

### 3.2 Calculus Approach

We previously learned about NPV and how it is dependent on the interest rate. Therefore, when rates change, our position is impacted. This section looks at the mathematical tools we can use to see if our position is hedged against changes in the interest rate.

Ideally, we want our series of cash flows Reddington immunised. A position is Reddington immunised if:

- $NPV(r_0)=0$ (it is immunised to order zero).
- $NPV'(r_0)=0$ (it is immunised to order one).
- $NPV''(r_0)\geq0$ (we are long convexity).

Let's examine these further to see what each sub-condition means.

#### Zero-order Immunisation

This is what we discussed in the previous week. It is when a series of cash flows has an $NPV(r_0)=0$ given the prevailing interest rate $r_0$.

Equivalently, we can say the trade is fair or assets are equal to liabilities.

The zero-order condition only looks at the current rate. What about when the rate changes?

#### First-order Immunisation

We know that changing rates can cause our NPV to potentially change. For the purposes of hedging, we want it so that small changes in the interest rate don't change our NPV or have approximately no effect. This occurs when a series of cash flows is first-order immunised.

We can find out whether this is true for a series of cash flows by looking at the derivative of its NPV, also called the delta. In general:

We say that a sequence of cash flows is immune to the first order if:

- $NPV(r_0)=0$
- $NPV'(r_0)=0$

**NOTE:** These conditions are cumulative; therefore, a first-order immunised series of cash flows is automatically zero-order immunised.

This looks at small changes in the interest rates. Under first-order immunisation, slightly larger changes in either direction will either always reduce our NPV or increase it (this is due to our graph around $r_0$ being approximated by a quadratic). We of course want to have our NPV increased. This is found out by looking at the second derivative of the NPV, also called gamma.

A series of cash flows whose second derivative $NPV''(r_0)$ is greater than or equal to zero increases in value with slightly larger changes to the interest rate and is said to be Reddington immunised as it fulfils the conditions mentioned above.

An important note is that equivalent interest rates, regardless of their compounding frequency, produce the same NPV. They may differ in delta and gamma values. However, if one compounding convention satisfies the Reddington conditions, the rest of them will.

### 3.3 Separating Assets and Liabilities

These same concepts apply to positions with both positive and negative cash flows, or assets and liabilities.

Recapping from last week:

- $NPV_+$ refers to the net present value of assets.
- $NPV_-$ refers to the net present value of liabilities.

Looking at the zero-order condition again, we can see that:

$$
NPV(r_0)=0
$$

And since

$$
NPV=NPV_+-NPV_-
$$

($NPV_-$ expressed in absolute values)

We can rewrite the condition as:

$$
NPV_+=NPV_-
$$

With this in mind, we can now put the Reddington conditions into the context of assets and liabilities.

A sequence of cash flows is Reddington immune iff:

$$
NPV_+(r_0)=NPV_-(r_0)
$$

$$
NPV'_+(r_0)=NPV'_-(r_0)
$$

$$
NPV''_+(r_0)\geq NPV''_-(r_0)
$$

Where $r_0$ is the prevailing interest rate.

### 3.4 Interpretation of $NPV'_+(r_0)$

There are many important quantities we can find using the above-discussed conditions. However, we should first revise what a weighted average is.

A weighted average is like a normal average but with each input having its own weight, with the weights ideally adding up to 1.

This is useful in many applications, and the below quantities are examples of weighted averages. Looking at them will help with understanding weighted averages.

#### Duration

Duration gives us an idea of when we receive our cash flows and is in terms of years. We can get paid \$10 monthly with an end-of-year bonus of \$100, and therefore most of our income is heavily weighted towards the end of the year. This is essentially what duration tells us; it is the PV-weighted average of pay times.

It is calculated with the following equation:

$$
\tau=-\frac{NPV'(r_0)}{NPV(r_0)}
$$

#### Effective Duration

Essentially the same as duration except it uses annually compounded rates. The equation is as follows:

$$
-\frac{NPV'(r_0)}{NPV(r_0)}
=\frac{\tau}{r+1}
$$

#### Convexity

Whilst duration and effective duration are concerned with delta, convexity is concerned with gamma. Convexity is less intuitive; it is the PV-weighted average of the squared payment times. It can be thought of as somewhat of a variance of the payment times.

Its formula is as follows:

$$
c=\frac{NPV''(r_0)}{NPV(r_0)}
$$

We can now go back to the Reddington condition and express it in terms of duration and convexity:

$$
NPV_+(r_0)=NPV_-(r_0)
$$

(i.e. present values of assets are equal to those of liabilities.)

$$
\tau_+(r_0)=\tau_-(r_0)
$$

(i.e. duration of assets is equal to that of liabilities.)

$$
c_+(r_0)\geq c_-(r_0)
$$

(i.e. convexity of assets is larger than or equal to that of liabilities.)


## Solved Exercises

### Question 2

Nominal interest rate: 4%, continuously compounded.

#### a) Investment

**Present Value:**

$$
PV=1000e^{-0.04\times2}+500e^{-0.04\times3}
$$

$$
PV=£1,366.58
$$

**Duration:**

$$
NPV'(r_0)=-(2000e^{-0.04\times2}+1500e^{-0.04\times3})
$$

$$
NPV'(r_0)=-3176.61
$$

$$
\tau=-\frac{NPV'(r_0)}{NPV(r_0)}
=-\frac{-3176.61}{1366.58}
$$

$$
\tau=2.32\text{ years}
$$

**Effective Duration:**

Effective duration is equal to duration due to continuous compounding.

$$
\tau_{\text{eff}}=\tau=2.32\text{ years}
$$

**Convexity:**

$$
NPV''(r_0)=4000e^{-0.04\times2}+4500e^{-0.04\times3}
$$

$$
NPV''(r_0)=7683.61
$$

$$
c=\frac{NPV''(r_0)}{NPV(r_0)}
=\frac{7683.61}{1366.58}
=5.6225
$$

#### b) Liability

**Present Value:**

$$
PV=-1500e^{-0.04\times3}-1500e^{-0.04\times4}
$$

$$
PV=-£2,608.60
$$

**First Derivative:**

$$
NPV'(r_0)=4500e^{-0.04\times3}+6000e^{-0.04\times4}
$$

$$
NPV'(r_0)=9104
$$

**Second Derivative:**

$$
NPV''(r_0)=-13500e^{-0.04\times3}-24000e^{-0.04\times4}
$$

$$
NPV''(r_0)=-32424.88
$$

**Duration and Effective Duration:**

$$
\tau=\tau_{\text{eff}}
=-\frac{9104}{-2608.60}
$$

$$
\tau=\tau_{\text{eff}}=3.49\text{ years}
$$

**Convexity:**

$$
c=\frac{-32424.88}{-2608.60}=12.43
$$

### Question 3

**Liabilities:**

- £20 million in 10 years.
- £40 million in 15 years.

**Assets:**

- A 25-year zero-coupon bond paying £P million.
- £Q million in the bank.

Interest rate: 7%, continuously compounded.

#### a) First-order Immunisation

The NPV of the entire portfolio is:

$$
NPV(r_0)=-20e^{-0.07\times10}
-40e^{-0.07\times15}
+Pe^{-0.07\times25}+Q
$$

The first derivative is:

$$
NPV'(r_0)=200e^{-0.07\times10}
+600e^{-0.07\times15}
-25Pe^{-0.07\times25}
$$

Let

$$
x=e^{-0.07}
$$

For first-order immunisation:

$$
NPV(r_0)=0
$$

$$
NPV'(r_0)=0
$$

Therefore:

$$
-20x^{10}-40x^{15}+Px^{25}+Q=0
$$

$$
200x^{10}+600x^{15}-25Px^{25}=0
$$

Rearranging for P:

$$
P=\frac{200x^{10}+600x^{15}}{25x^{25}}
$$

$$
P=£71.19\text{ million}
$$

Therefore:

$$
Q=20x^{10}+40x^{15}
-\left(\frac{200x^{10}+600x^{15}}{25x^{25}}\right)x^{25}
$$

$$
Q=£11.56\text{ million}
$$

#### b) Reddington Immunisation

$$
c=\frac{NPV''(r_0)}{NPV(r_0)}
$$

We cannot use the convexity of the entire portfolio because its NPV is zero. We must separate the assets and liabilities.

**Assets:**

$$
NPV_A(r_0)=Pe^{-0.07\times25}+Q
$$

$$
NPV_A'(r_0)=-25Pe^{-0.07\times25}
$$

$$
NPV_A''(r_0)=625Pe^{-0.07\times25}
$$

**Liabilities:**

$$
NPV_L(r_0)=-20e^{-0.07\times10}
-40e^{-0.07\times15}
$$

$$
NPV_L'(r_0)=200e^{-0.07\times10}
+600e^{-0.07\times15}
$$

$$
NPV_L''(r_0)=-2000e^{-0.07\times10}
-9000e^{-0.07\times15}
$$

**Convexity of Assets:**

$$
c_A=\frac{NPV_A''(r_0)}{NPV_A(r_0)}
$$

$$
c_A=\frac{7731.85}{23.93}=323.10
$$

**Convexity of Liabilities:**

$$
c_L=\frac{NPV_L''(r_0)}{NPV_L(r_0)}
$$

$$
c_L=\frac{-4142.61}{-23.93}=173.11
$$

Therefore:

$$
c_A>c_L
$$

The portfolio is therefore Reddington immunised.

#### c) Five-year Zero-coupon Bonds

If instead of a 25-year zero-coupon bond, they owned a five-year zero-coupon bond, then the duration of the assets would fall and therefore would not match the duration of their liabilities, whose minimum of 10 years is greater than the maximum of five years for the assets.

Therefore, the duration of the assets would not match the duration of the liabilities and first-order immunisation would not be achieved.


## My Worked Example

How well protected are the following cash flows against changes in interest rates?

- Year 3: −\$200
- Year 7: \$800
- Year 10: \$500

All cash flows occur at the end of their respective years.

Assume a continuously compounded interest rate of 5%.

We are going to see if the position is Reddington immune.

### Assets

**Net Present Value:**

$$
NPV_+(r_0)=800e^{-0.05\times7}+500e^{-0.05\times10}
$$

$$
NPV_+(r_0)=\$867.02
$$

**First Derivative (Delta):**

$$
NPV'_+(r_0)=-5600e^{-0.05\times7}-5000e^{-0.05\times10}
$$

$$
NPV'_+(r_0)=-6978.91
$$

**Second Derivative (Gamma):**

$$
NPV''_+(r_0)=39200e^{-0.05\times7}+50000e^{-0.05\times10}
$$

$$
NPV''_+(r_0)=57950.31
$$

### Liabilities

**Net Present Value:**

$$
NPV_-(r_0)=200e^{-0.05\times3}
$$

$$
NPV_-(r_0)=\$172.14
$$

**First Derivative (Delta):**

$$
NPV'_-(r_0)=-600e^{-0.05\times3}
$$

$$
NPV'_-(r_0)=-516.42
$$

**Second Derivative (Gamma):**

$$
NPV''_-(r_0)=1800e^{-0.05\times3}
$$

$$
NPV''_-(r_0)=1549.27
$$

### Conclusion

Since

$$
NPV_+(r_0)>NPV_-(r_0)
$$

the zero-order immunisation condition is not met.

Therefore, the position is not Reddington immune.


## Spreadsheet

Users can input 5 cashflows received at the end of the year and the discount rate (all highlighted in yellow).

The calculator will output the NPV, Duration and Convexity.

Note: The calculator assumes a consitent discount rate for all periods. 

[Download the Duration and Convexity Calculator](../spreadsheets/03-Immunisation.xlsx)
