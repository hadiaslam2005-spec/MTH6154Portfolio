# Week 6 – Equities and Derivatives

## Summary

### 6.1 Basic Definitions

A share is a financial contract that represents part ownership of a company, usually a very small percentage.

### 6.2 Forward Contracts

A forward is a specific contract where two parties agree to buy and sell an asset for a fixed price in the future. For example, agreeing to sell 10 shares of Microsoft to your friend in six months' time for a price of \$5 per share is a forward contract.

**NOTE:** Futures are a similar type of contract. The difference between a forward and a future is that a future is traded on an exchange and is standardised, whilst a forward is traded over the counter (OTC) and can be tailored.

We will use the following notation:

- $K$ = Agreed forward price.
- $N$ = Number of units (shares, barrels of oil, things we are selling or buying in the forward).
- $S_0$ = Current price of the good.

The benefit of forwards is their use in hedging. For example, if a restaurant uses 5 kg of expensive black truffle every month costing \$10/kg, they will need to buy more next month, but they are worried that the price may rise. Therefore, they can enter a forward contract with a black truffle supplier to lock in a price.

#### What is the Fair Forward Price?

Given a current price of $S_0$ and a discount factor to time $T$ of $D(T)$, the fair forward price $F_T$ is:

$$
F_T=\frac{S_0}{D(T)}
$$

Essentially, the fair forward price is the current price compounded into the future.

The idea behind this is the no-arbitrage condition we have seen before.

If $K$ = \$11/kg and this is the fair forward price, the truffle supplier can borrow \$50, buy the 5 kg of truffle now, then later sell it for \$11/kg and pay back the loan. At the fair forward price, the supplier has hedged their price risk, assuming no storage costs or deterioration.

#### Payoffs of Forward Contracts

Even with a fair forward price, there can still be winners and losers in the forward contract. This depends on $S_T$, or the price of the good at the forward's expiry at time $T$.

In our previous example, $K$ = \$11/kg. If $S_T$, or the price of the black truffle in one month's time, is \$12/kg, the restaurant receives a positive payoff. Without the forward, they would be paying \$1/kg more.

Conversely, if $S_T$ was \$10/kg, then the supplier receives a positive payoff. They could have sold it for \$10/kg, but because of the forward, they can sell it for \$1/kg more.

The payoff of a long forward (buying) is:

$$
\mathrm{Payoff}=N(S_T-K)
$$

The payoff of a short forward (selling) is:

$$
\mathrm{Payoff}=N(K-S_T)
$$

### 6.3 Options

Options are slightly more complicated instruments that address the remaining uncertainty we found at the end of the forwards section. Options, similarly to forwards, are agreements between two parties for the future. However, options give the holder the choice of buying or selling the asset at the strike price.

Back to our previous example, if the restaurant entered a call option (option to buy) for $K$ = \$11/kg in a month's time, then after a month they could check the market. If the market price, $S_T$, is cheaper than the strike price, they can choose not to exercise the call option.

We can see that options are quite powerful and have the extra property of not having a negative payoff for the holder.

#### Call Options

Let's look at call options, or the option to buy something with a quantity of one.

If $S_T<K$, the option holder will simply refuse to exercise the option and will walk away. The payoff is zero.

If $S_T>K$, the option holder will exercise the option, and the payoff will be $S_T-K$. That value is the amount they saved, the difference between the market price and the strike price.

#### Put Options

The opposite is true for a put option holder.

- Positive payoff if $K>S_T$.
- Zero payoff if $K\leq S_T$.

#### Hockey Stick Function

We can express these payoffs using the hockey stick function:

$$
(x)^+=\max(x,0)
$$

Therefore, the payoff of a call option is:

$$
\mathrm{Payoff}=(S_T-K)^+
$$

And the payoff of a put option is:

$$
\mathrm{Payoff}=(K-S_T)^+
$$

**NOTE:** A put option holder is NOT the same thing as a call option seller. The above non-negative payoffs apply only to option holders.

### 6.4 Model Independent Results

Because of the added benefit options hold over forwards, they usually come with a premium.

Now this begs the question: we found out the fair forward price, but what is the price of an option?

This is quite complicated to figure out. However, we can discuss call-put parity, a relationship that helps us answer this question under certain conditions.

#### Call-Put Parity

Given that $C(K,T)$ is the price of a European call option and $P(K,T)$ is the price of a European put option to purchase or sell a good at a strike price of $K$ at time $T$, the call-put parity is:

$$
C(K,T)-P(K,T)=S_0-D(T)K
$$

This means that the difference between the call and put prices is the same as the difference between the current market price and the present value of the strike price.

Therefore, if you know the call price, you can find the put price and vice versa.

#### American Options vs European Options

The options we have been discussing are called European options. American options also exist, and the main difference is that American options can be exercised before or on the expiry date if the holder wishes.

American options are even harder to price and therefore will not be discussed in detail here. However, there is a handy theorem that is independent of the model.

It is never optimal to exercise an American call option early under the following conditions:

- The options are specifically call options for non-dividend-paying assets.
- Interest rates are positive.

Under these conditions, American and European calls have equal prices.


## Solved Exercises

### Question 1

#### a) Forward Contract

A forward contract is an agreement between two parties to buy or sell, depending on which perspective we are looking from, a good for a fixed, predetermined price at a set time.

#### b) European Call Option

A European call option is an agreement where the call option buyer purchases the option to buy an agreed good at an agreed price at an agreed time.

They are able to exercise this option only at the call option's expiry and not earlier. It is up to their discretion whether or not they want to exercise it.

#### c) American Put Option

An American put option is an option to sell a good for a predetermined price at or before a predetermined expiry date.

The difference between American options and European options is that American options can be exercised before the expiry date.

Therefore, an American put option holder can choose to sell their good at the predetermined price at or before the expiry date.

### Question 3

Under annual compounding, the discount factor is:

$$
D(T)=\frac{1}{(1+r)^T}
$$

Under continuous compounding, the discount factor becomes:

$$
D(T)=\frac{1}{e^{rT}}
$$

Therefore, put-call parity becomes:

$$
C(K,T)-P(K,T)=S_0-\frac{K}{e^{rT}}
$$

## My Worked Example

Given the following information:

- Call option price: $C(K,T)$ = \$10
- Strike price: $K$ = \$50
- Time to expiry: $T$ = 1 year
- Current share price: $S_0$ = \$40

And given the discount factor:

$$
D(T)=\frac{1}{1.05}
$$

Find the price of the corresponding put option, $P(K,T)$.

### Answer

Using put-call parity:

$$
10-P(K,T)=40-\frac{50}{1.05}
$$

Rearranging:

$$
P(K,T)=-30+\frac{50}{1.05}
$$

$$
P(K,T)\approx\$17.62
$$


## Spreadsheet

The user can edit the option premium and the strike price (highlighted in yellow).

The calculator will calculate the payoff and the profit for bot call and put options. 

Note: The calculator is limited to Underlying asset prices at expiry between 0-150usd. 

[Download the Call and Put Payoff and Profit Calculator](../spreadsheets/06-EquitiesAndDerivatives.xlsx)
