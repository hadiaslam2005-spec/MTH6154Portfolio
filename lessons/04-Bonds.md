# Week 4 – Bonds

## Summary

### 4.1 Terminology and Main Features

To raise capital, a firm may choose to issue bonds instead of selling equity. A bond is a debt instrument used by companies (corporate bonds) and governments (sovereign bonds).

Sovereign bonds are generally considered to be safe as governments have some influence over the central bank to change interest rates. However, this isn't always the case. For example, an Asian government issuing bonds denominated in US dollars.

#### General Bond Structure

Let's look at a \$500, 5-year bond.

You pay for the bond, and you receive identical coupon payments at set intervals (yearly, semi-annually, etc.) until the maturity of the bond (in this case, 5 years). At maturity, you receive the final coupon payment along with the face value of the bond times the redemption rate (usually considered 100%).

Annual coupon payments are equal to the face value times the coupon rate. Coupons of higher frequency are found by dividing by the number of payments per year.

So, if the coupon rate was 5% and the coupons were annual, there would be 5 coupon payments of \$25, and your very last payment would be \$525 (\$25 coupon + \$500 face value multiplied by the redemption rate of 1).

### 4.2 Zero-coupon Bonds

Zero-coupon bonds are the simplest form of bond, where there are no coupon payments. You simply receive the face value at the bond's maturity.

The yield for a zero-coupon bond is just the annualised return of the bond:

$$
y=\frac{1}{T}\left(\frac{F-P}{P}\right)
$$

Where:

- $P$ is the price of the bond.
- $F$ is the face value.
- $T$ is the maturity of the bond in years.

Naturally, one might ask, what should the price of the bond be?

The answer is that the only fair price a person should pay for the bond is the present value of the bond's payments. Written differently, for a zero-coupon bond, the fair value is the discount factor times the face value.

The fair price of a bond paying $F$ at time $t=T$ is:

$$
D(T)F
$$

This is due to the proof by no-arbitrage, which says that at any other price, someone can potentially make risk-free profits (in financial mathematics, no-arbitrage is a common assumption).

One thing to note is that there are other factors that affect a bond's price that are not focused on in this course. For example, two identical bonds could be valued differently if the companies issuing them differ in status (one is stable whilst the other is near bankruptcy).

### 4.3 Coupon-paying Bonds

Similarly, the fair price of a coupon-paying bond is equal to the present value of all of its future payments.

The fair price of a bond with face value $F$, redemption rate $R$, and coupons $C$ paid at times $t_1,\ldots,t_n$ is:

$$
V=\sum_{i=1}^{n}D(t_i)C_i+D(t_n)R\cdot F
$$

### 4.4 Bond Yield

The yield for a coupon-paying bond is the IRR (internal rate of return) of the bond, including its initial value.

The following is the formula:

$$
-V+\sum_{i=1}^{n}\frac{C_i}{(1+r)^{t_i}}
+\frac{R\cdot F}{(1+r)^{t_n}}=0
$$

Where:

- $r$ is the yield/IRR.
- $C_i$ are the coupons.
- $F$ is the face value.
- $R$ is the redemption rate.
- $t_i$ are the times of the cash flows.
- $V$ is the price of the bond.



## Solved Exercises

### Question 1

Coupon payments:

$$
C=\frac{0.06\times200000}{2}=£6,000
$$

The cash flows occur at times $t=1,2,3,4,5,6$, where each period represents half a year.

| Time (half-year periods) | Cash flow |
|---|---:|
| 1 | £6,000 |
| 2 | £6,000 |
| 3 | £6,000 |
| 4 | £6,000 |
| 5 | £6,000 |
| 6 | £206,000 |

### Question 3

The connection between a zero-coupon bond and the discount factor is that the discount factor multiplied by the face value of the zero-coupon bond equals the fair price or fair value of the bond.

$$
P=D(T)\times F
$$

Therefore, if the face value is one, then the discount factor is equal to the price or fair value of the bond.


## My Worked Example

What is the fair value of a bond that matures in two years with a face value of \$500 and an annual coupon rate of 4%, with semi-annual coupon payments?

Assume a discount rate of 5% per annum, compounded semi-annually, and that the bond is redeemed at par.

To find the answer, we need to find the present value of all future cash flows.

### Coupon Payments

$$
C=\frac{0.04\times500}{2}=\$10
$$

### Fair Value of the Bond

$$
V=\frac{10}{(1+\frac{0.05}{2})}
+\frac{10}{(1+\frac{0.05}{2})^2}
+\frac{10}{(1+\frac{0.05}{2})^3}
+\frac{510}{(1+\frac{0.05}{2})^4}
$$

$$
V=\$490.60
$$

Therefore, the fair value of the bond is \$490.60.


## Spreadsheet

This is a simple Bond Pricing Calculator. The user can change the input variables (highlighted in yellow) including the Face Value, Coupon rate, Discount rate, years to maturity, coupon payment frequency and redemption rate. 

The Bond Calculator will output useful outputs (highlighted in green) like value of coupon payments, redemption amount and Fair Value of the bond. 

[Download the Bond Pricing Calculator](../spreadsheets/04-Bonds.xlsx)
