# Week 2 – Present Value

## Summary

### 2.1 Present Value and Discount Factors

Would you rather have \$100 today or in 1 year? Clearly although in monetary terms they are equivalent, they don’t hold the same value. However, comparing \$100 today and \$110 in a year is trickier.

In this case we can say:

- PV (Present value) = Not sure.
- C (Future Cash flow) = \$110

Present Value is the value of a future cash flow, $C$, discounted to its present value.

The discount factor, denoted $D(t)$ is the present value of 1 at time $t$.

We can use the following formula:

$$
PV = \frac{C}{(1+r)^n}
$$

Where $\frac{1}{(1+r)^n}$ is the discount factor,

To find the PV of future cash flows.

In our case, at a rate of 4%,

$$
PV = \frac{110}{1.04} = \$105.77
$$

Therefore, \$110 in a years’ time is more valuable than \$100 today.

We also have the following formulae for monthly and continuous compounding:

$$
PV = \frac{C}{(1+r/12)^n}
$$

Where n = number of months


$$
PV = Ce^{-rt}
$$

### 2.2 Net Present Value

Net Present Value, or NPV, is the present value of multiple future cash flows $C_1,\ldots,C_n$.

We can find it by summing the PV’s of the individual future cash flows as seen in the following formula:

$$
NPV = \sum_{i=1}^{n}D(t_i)\times C_i
$$

Or

$$
NPV = \sum_{i=1}^{n}C_i e^{-rt_i}
$$

In cases where the future cash flows are all the same value and occur in the same interval (i.e. monthly) and the discount rate remains constant, the discount factors become a geometric sum, and we can use the following formula:

$$
S = \frac{x^a-x^{b+1}}{1-x}
$$

A Perpetuity is a series of identical cash flows that go on forever. For example, receiving \$1000 every year indefinitely.

The formula for finding the present value of a Perpetuity is very simple and is shown below:

$$
PV = \frac{C}{r}
$$

**NOTE:** This assumes the interest rate is > 0,  doesn’t change and the first payment occurs one period from today.

### 2.3 Balancing Assets and Liabilities

In simple terms, an Asset is a positive cash flow whilst a liability is a negative cash flow.

In finance we can have an instrument that gives us both. For example spending an initial \$1000 on a bond and then receiving 5 annual coupons of \$100 plus the bonds face value (\$1000).

This is a good investment iff

$$
NPV^+ > NPV^-
$$

Where $NPV^+$ is the NPV of the positive cash flows (Assets) and $NPV^-$ is the NPV of the negative cash flows (liabilities).

Assets and Liabilities are balanced when their NPV’s are equal:

$$
NPV^+ = NPV^-
$$

Therefore:

$$
NPV = NPV^+ - NPV^- = 0
$$

### 2.4 Internal Rate of Return

In our previous bond example, we might ask what our expected yearly return is; that is what we call the Internal Rate of Return or IRR.

It is essentially the rate at which the NPV of future cash flows is zero.

IRR is important for comparison, if the IRR of an investment is greater than the interest rate, we could say that investment is valuable.

The general equation is:

$$
NPV(r) = C_0 + \sum_{i=1}^{n}\frac{C_i}{(1+r)^{t_i}} = 0
$$

If the initial cash flow is negative, and the rest are positive, there exists one unique value for the IRR. In cases where this condition doesn’t hold, there could be multiple IRRs, 1 IRR or no IRRS.

### 2.5 Market Risk

Despite all of this, in finance there are many types of unexpected risks that can occur.

A few of which are:

- **Market risk:** The risk of the market going down causing losses.
- **Credit risk:** The risk of someone not fulfilling their financial obligation.

Bearing this in mind, it’s important to note that changes in interest rates (a market risk), can cause changes in the NPV of an investment.


## Solved Exercises

### Question 2

**Company A:**

$$
C_1 = £65,000,\quad C_2 = £75,000,\quad C_3 = £115,000
$$

**Company B:**

$$
C_0 = £15,000,\quad C_1=C_2=C_3=£79,000
$$

$$
r=3.75\%
$$

#### i) Annual compounding

**Company A:**

$$
NPV=\frac{65000}{1+0.0375}
+\frac{75000}{(1+0.0375)^2}
+\frac{115000}{(1+0.0375)^3}
$$

$$
NPV=£235,302.31
$$

**Company B:**

$$
NPV=15000+79000
\left(
\frac{\frac{1}{1.0375}-\frac{1}{(1.0375)^4}}
{1-\frac{1}{1.0375}}
\right)
$$

$$
NPV=£235,276.57
$$

#### ii) Continuous compounding

**Company A:**

$$
NPV=65000e^{-0.0375}
+75000e^{-0.0375\times2}
+115000e^{-0.0375\times3}
$$

$$
NPV=£234,952.09
$$

**Company B:**

$$
NPV=15000+79000
\left(
\frac{e^{-0.0375}-e^{-0.0375\times4}}
{1-e^{-0.0375}}
\right)
$$

$$
NPV=£234,978.28
$$

### Question 4

$$
r=4\%,\quad C=£2,500
$$

#### a) First payment is next year

$$
PV=\frac{2500}{0.04}=£62,500
$$

#### b) First payment is today

$$
PV=62500+2500=£65,000
$$

#### c) First payment is in 10 years

$$
PV=62500-2500
\left(
\frac{\frac{1}{1.04}-\frac{1}{1.04^{10}}}
{1-\frac{1}{1.04}}
\right)
$$

$$
PV=£43,911.67
$$


## My Worked Example

You are offered:

- **Option A:** \$15,000 which you receive in 15 years.
- **Option B:** \$950 annually (received at the end of each year) for 15 years.

Which should you choose? (Given a rate of 4% compounded annually)

### Option A

$$
NPV=\frac{15000}{1.04^{15}}
$$

$$
NPV=\$8,328.97
$$

### Option B

$$
NPV=950\left(
\frac{\frac{1}{1.04}-\frac{1}{1.04^{16}}}
{1-\frac{1}{1.04}}
\right)
$$

$$
NPV=\$10,562.47
$$

Therefore, Option B is more valuable.


## Spreadsheet

This is a simple car loan repayment calculator. The user can change the variables highlighted in yellow, including the car price, down payment, annual interest rate and repayment period.

The spreadsheet automatically generates the repayment schedule and calculates the monthly payments, outstanding loan balance and total interest paid.

[Download the Car Loan Repayment Calculator](../spreadsheets/02-PresentValue.xlsx)
