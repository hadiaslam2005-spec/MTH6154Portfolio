```markdown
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
```
