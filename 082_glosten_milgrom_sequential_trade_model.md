# 82. Glosten–Milgrom Sequential-Trade Model

## Problem statement

An asset value is either $`v_H`$ or $`v_L`$. In each round, the arriving trader is informed with probability $`\mu`$ and otherwise is a noise trader who buys or sells with equal probability. A competitive market maker posts bid and ask prices before seeing the order and must earn zero expected profit conditional on the order. Find the bid, ask, and spread.

## Solution

**The ask equals the expected asset value after a buy order. The bid equals the expected asset value after a sell order.**

If the two asset values are equally likely before the order, define

```math
m=\frac{v_H+v_L}{2},
\qquad
\Delta=v_H-v_L.
```

Then

```math
\boxed{\text{Bid }b=m-\frac{\mu\Delta}{2}},
```

```math
\boxed{\text{Ask }a=m+\frac{\mu\Delta}{2}},
```

and

```math
\boxed{\text{Spread }a-b=\mu(v_H-v_L)}.
```

The question does not state the prior probability of the high value. This probability matters. We will derive the prices for any prior, then examine the equal-probability case.

## 1. The story: a dealer who cannot see the value

Maya operates a trading desk. She buys and sells an asset that will pay either **\$120** or **\$80**.

Maya does not know which payment will occur. Before the first trade, she gives each payment the same probability.

Some traders know the payment amount. These are the **informed traders**.

Other traders select their orders without information about the payment. These are the **noise traders**. In this model, each noise trader buys or sells with equal probability.

Maya posts two prices:

| Price | Trader’s action | Maya’s action |
|---|---|---|
| **Ask** | The trader buys the asset. | Maya sells the asset. |
| **Bid** | The trader sells the asset. | Maya buys the asset. |

The **spread** is the ask minus the bid.

### Why a single price of \$100 fails

Before an order arrives, the expected payment is

```math
\frac{1}{2}(120)+\frac{1}{2}(80)=100.
```

Maya might therefore try to buy and sell at \$100.

An informed trader can use this price against her.

- If the payment is \$120, the informed trader buys for \$100. Maya sells an asset worth \$120 and loses \$20.
- If the payment is \$80, the informed trader sells for \$100. Maya buys an asset worth \$80 and loses \$20.

Thus, every informed trade causes a \$20 loss at the common price.

Noise trades produce zero expected profit at \$100. Their orders do not depend on the asset value.

Maya’s expected profit per arrival is therefore

```math
\mu(-20)+(1-\mu)(0)=-20\mu.
```

A common price of \$100 cannot satisfy the zero-profit condition when $`\mu>0`$.

### What the order tells Maya

A buy order gives Maya evidence that the value is high. An informed trader buys only when the value is high.

A sell order gives Maya evidence that the value is low. An informed trader sells only when the value is low.

Maya must use this information when she sets her prices.

This information problem is called **adverse selection**. Private information can cause a positive spread even when the dealer earns zero expected profit. This is a central result of Glosten and Milgrom. [Columbia Business School](https://business.columbia.edu/faculty/research/bid-ask-and-transaction-prices-specialist-market-heterogeneously-informed-traders?utm_source=chatgpt.com)

## 2. The model and its assumptions

The random asset value is $`V`$, where

```math
V\in\{v_H,v_L\},
\qquad
v_H>v_L.
```

The dealer’s current probability of the high value is

```math
p=\Pr(V=v_H).
```

This is the **prior probability**. It uses all public information available before the current order.

The difference between the two possible values is

```math
\Delta=v_H-v_L>0.
```

We use the standard interpretation of an informed trader: the trader knows the true value. Each trader submits an order for one unit.

The probability of an informed arrival is $`\mu`$ in either value state. Noise orders are independent of the value.

The order events are

```math
B=\{\text{the trader buys}\},
\qquad
S=\{\text{the trader sells}\}.
```

First, consider $`0\lt p\lt1`$ and $`0\leq\mu\lt1`$. We examine the boundary cases later.

For prices strictly between $`v_L`$ and $`v_H`$, an informed trader follows this rule:

```math
\begin{cases}
\text{Buy},&V=v_H,\\[0pt]
\text{Sell},&V=v_L.
\end{cases}
```

We will check that the resulting prices support this rule.

## 3. Find the probability of each order

The first step is to find the order probabilities under each possible value.

### When the value is high

An informed trader always buys. A noise trader buys with probability $`1/2`$.

Thus,

```math
\Pr(B\mid V=v_H)
=
\mu+(1-\mu)\frac12
=
\frac{1+\mu}{2}.
```

Only a noise trader sells when the value is high. Thus,

```math
\Pr(S\mid V=v_H)
=
(1-\mu)\frac12
=
\frac{1-\mu}{2}.
```

### When the value is low

Only a noise trader buys when the value is low. Thus,

```math
\Pr(B\mid V=v_L)
=
\frac{1-\mu}{2}.
```

An informed trader always sells when the value is low. Thus,

```math
\Pr(S\mid V=v_L)
=
\mu+(1-\mu)\frac12
=
\frac{1+\mu}{2}.
```

The four probabilities form this table:

| True value | Probability of a buy | Probability of a sell |
|---|---:|---:|
| $`v_H`$ | $`\dfrac{1+\mu}{2}`$ | $`\dfrac{1-\mu}{2}`$ |
| $`v_L`$ | $`\dfrac{1-\mu}{2}`$ | $`\dfrac{1+\mu}{2}`$ |

For $`\mu>0`$, buys occur more often when the value is high. Sells occur more often when the value is low.

### The total order probabilities

A buy can occur in either value state. Therefore,

```math
\begin{aligned}
\Pr(B)
&=
p\Pr(B\mid V=v_H)
+(1-p)\Pr(B\mid V=v_L)\\[2pt]
&=
p\frac{1+\mu}{2}
+(1-p)\frac{1-\mu}{2}\\[2pt]
&=
\frac{1-\mu+2\mu p}{2}.
\end{aligned}
```

Similarly,

```math
\Pr(S)=\frac{1+\mu-2\mu p}{2}.
```

Noise traders buy and sell equally often. The complete population need not do so.

For example, if the high value is more likely, informed traders are more likely to buy.

## 4. Use Bayes’ rule to interpret the order

A **posterior probability** is a probability after new information arrives.

Here, the new information is the order direction.

### After a buy

Bayes’ rule gives

```math
\Pr(V=v_H\mid B)
=
\frac{\Pr(B\mid V=v_H)\Pr(V=v_H)}
{\Pr(B)}.
```

The numerator measures the probability of both a high value and a buy. The denominator measures the probability of any buy.

Substitution gives

```math
\begin{aligned}
p_B
&\equiv \Pr(V=v_H\mid B)\\[2pt]
&=
\frac{p(1+\mu)/2}
{p(1+\mu)/2+(1-p)(1-\mu)/2}\\[2pt]
&=
\boxed{\frac{p(1+\mu)}{1-\mu+2\mu p}}.
\end{aligned}
```

### After a sell

The same calculation gives

```math
\begin{aligned}
p_S
&\equiv \Pr(V=v_H\mid S)\\[2pt]
&=
\frac{p(1-\mu)/2}
{p(1-\mu)/2+(1-p)(1+\mu)/2}\\[2pt]
&=
\boxed{\frac{p(1-\mu)}{1+\mu-2\mu p}}.
\end{aligned}
```

For $`0\lt p\lt1`$ and $`\mu>0`$,

```math
p_B>p>p_S.
```

A buy raises the probability of the high value. A sell lowers that probability.

The dealer still does not know whether the trader is informed. The order provides useful evidence without revealing the trader’s type.

## 5. Apply the conditional zero-profit rule

This step connects the probability calculation to the prices.

### The ask

When the trader buys, the dealer sells one unit for $`a`$. The dealer’s profit, measured against the asset’s value, is

```math
\pi_B=a-V.
```

The required zero-profit condition is

```math
\mathbb E[\pi_B\mid B]=0.
```

Therefore,

```math
a-\mathbb E[V\mid B]=0,
```

so

```math
\boxed{a=\mathbb E[V\mid B]}.
```

The asset has only two possible values. Its conditional expected value is therefore

```math
a=p_Bv_H+(1-p_B)v_L.
```

Using $`\Delta=v_H-v_L`$,

```math
a=v_L+p_B\Delta.
```

Substitution gives the general ask:

```math
\boxed{
a
=
v_L+
\frac{p(1+\mu)}{1-\mu+2\mu p}(v_H-v_L)
}.
```

### The bid

When the trader sells, the dealer buys one unit for $`b`$. The dealer’s profit is

```math
\pi_S=V-b.
```

The required zero-profit condition is

```math
\mathbb E[\pi_S\mid S]=0.
```

Therefore,

```math
\mathbb E[V\mid S]-b=0,
```

so

```math
\boxed{b=\mathbb E[V\mid S]}.
```

Thus,

```math
b=p_Sv_H+(1-p_S)v_L
=v_L+p_S\Delta.
```

Substitution gives the general bid:

```math
\boxed{
b
=
v_L+
\frac{p(1-\mu)}{1+\mu-2\mu p}(v_H-v_L)
}.
```

### How can Maya condition on an order before it arrives?

Maya posts both prices before the order arrives. Each price applies to a different possible order.

The ask applies if the trader buys. The bid applies if the trader sells.

Maya can calculate both conditional expectations in advance. She does not need to know which order will occur.

### Check the informed trader’s decision

The expected value before the order is

```math
m_p=\mathbb E[V]=v_L+p\Delta.
```

For $`0\lt p\lt1`$ and $`0\lt\mu\lt1`$, the prices satisfy

```math
v_L\lt b\lt m_p\lt a\lt v_H.
```

An informed trader gains $`v_H-a>0`$ from buying in the high state. The trader gains $`b-v_L>0`$ from selling in the low state.

Thus, the prices support the informed trading rule used in the calculation.

## 6. Find the general spread

The spread is

```math
s=a-b.
```

Because $`a=v_L+p_B\Delta`$ and $`b=v_L+p_S\Delta`$,

```math
s=\Delta(p_B-p_S).
```

This equation gives a useful interpretation:

**The spread measures the difference between the values implied by a buy and a sell.**

Substitution gives

```math
s
=
\Delta
\left[
\frac{p(1+\mu)}{1-\mu+2\mu p}
-
\frac{p(1-\mu)}{1+\mu-2\mu p}
\right].
```

Combining the fractions gives

```math
s
=
\frac{
4\mu p(1-p)\Delta
}{
(1-\mu+2\mu p)(1+\mu-2\mu p)
}.
```

The denominator can also be written as

```math
\begin{aligned}
&(1-\mu+2\mu p)(1+\mu-2\mu p)\\[0pt]
&\qquad=
[1+\mu(2p-1)][1-\mu(2p-1)]\\[0pt]
&\qquad=
1-\mu^2(2p-1)^2.
\end{aligned}
```

Therefore, the general spread is

```math
\boxed{
s=
\frac{
4\mu p(1-p)(v_H-v_L)
}{
1-\mu^2(2p-1)^2
}
}.
```

These general formulas apply to the dealer’s current belief in any round.

## 7. The equal-probability case

Suppose that

```math
p=\frac12.
```

Then the posterior probabilities simplify to

```math
p_B=\frac{1+\mu}{2},
\qquad
p_S=\frac{1-\mu}{2}.
```

The ask is

```math
\boxed{
a=
\frac{1+\mu}{2}v_H
+
\frac{1-\mu}{2}v_L
}.
```

The bid is

```math
\boxed{
b=
\frac{1-\mu}{2}v_H
+
\frac{1+\mu}{2}v_L
}.
```

The ask gives more weight to the high value. The bid gives more weight to the low value.

Using

```math
m=\frac{v_H+v_L}{2},
\qquad
\Delta=v_H-v_L,
```

these prices become

```math
a=m+\frac{\mu\Delta}{2},
\qquad
b=m-\frac{\mu\Delta}{2}.
```

The ask is $`\mu\Delta/2`$ above $`m`$. The bid is $`\mu\Delta/2`$ below $`m`$.

The full spread adds these two distances:

```math
\boxed{s=\mu\Delta=\mu(v_H-v_L)}.
```

This formula gives two direct results.

- A larger informed-trader probability produces a larger spread.
- A larger difference between the possible values produces a larger spread.

Both results have a clear cause. Informed traders create greater expected losses for the dealer.

## 8. Return to Maya: a numerical example

Suppose

```math
v_H=120,
\qquad
v_L=80,
\qquad
\mu=0.20,
\qquad
p=\frac12.
```

Then

```math
m=100,
\qquad
\Delta=40.
```

The prices are

```math
a=100+\frac{0.20(40)}{2}
=\boxed{104},
```

```math
b=100-\frac{0.20(40)}{2}
=\boxed{96}.
```

The spread is

```math
s=104-96=\boxed{8}.
```

### A frequency explanation of Bayes’ rule

Consider 100 separate copies of the first round. The following table gives the expected counts.

| Asset value | Buy orders | Sell orders | Total |
|---|---:|---:|---:|
| \$120 | 30 | 20 | 50 |
| \$80 | 20 | 30 | 50 |
| **Total** | **50** | **50** | **100** |

For the high-value markets, 10 traders are informed and buy. The other 40 traders are noise traders. They produce 20 buys and 20 sells.

For the low-value markets, 10 traders are informed and sell. The other 40 traders produce 20 buys and 20 sells.

Among the 50 buy orders, 30 come from high-value markets. Thus,

```math
\Pr(V=120\mid B)=\frac{30}{50}=0.60.
```

The expected value after a buy is

```math
0.60(120)+0.40(80)=104.
```

Among the 50 sell orders, 20 come from high-value markets. Thus,

```math
\Pr(V=120\mid S)=\frac{20}{50}=0.40.
```

The expected value after a sell is

```math
0.40(120)+0.60(80)=96.
```

The two prices follow directly from the two groups of orders.

### Why an \$8 spread gives zero expected profit

A positive spread does not guarantee a gain on each trade.

At this equal prior, 20% of buy orders come from informed traders. The other 80% come from noise traders.

An informed buyer knows that the value is \$120. Maya sells for \$104, so her profit is

```math
104-120=-16.
```

A noise buyer’s order gives no information about the value. Conditional on a noise buy, the expected value remains \$100.

Maya’s expected profit from a noise buy is therefore

```math
104-100=4.
```

Her expected profit conditional on a buy is

```math
0.20(-16)+0.80(4)
=-3.20+3.20
=0.
```

The sell side gives the same balance.

An informed seller knows that the value is \$80. Maya pays \$96 and loses \$16.

For a noise sell, Maya buys an asset with expected value \$100 for \$96. Her expected gain is \$4.

Thus,

```math
\mathbb E[\pi_S\mid S]
=
0.20(-16)+0.80(4)
=0.
```

**Expected gains from noise trades cover expected losses from informed trades.**

## 9. What “sequential trade” changes

The asset has one fixed value across rounds. The dealer updates her belief after each order.

The updated belief becomes the prior for the next round.

Let $`p_t`$ denote the probability of the high value before round $`t`$. Then

```math
p_{t+1}
=
\begin{cases}
\displaystyle
\frac{p_t(1+\mu)}{1-\mu+2\mu p_t},
&\text{after a buy},\\[12pt]
\displaystyle
\frac{p_t(1-\mu)}{1+\mu-2\mu p_t},
&\text{after a sell}.
\end{cases}
```

The dealer uses $`p_t`$ in the general bid and ask formulas each round.

An equal prior in the first round does not remain equal after an informative order.

### The next round in Maya’s example

Before the first order,

```math
p_1=0.50,
\qquad
b_1=96,
\qquad
a_1=104.
```

Suppose the first trader buys. Maya updates her belief to

```math
p_2=0.60.
```

The next ask is

```math
\begin{aligned}
a_2
&=
80+
40\frac{0.60(1.20)}
{1-0.20+2(0.20)(0.60)}\\[2pt]
&\approx 107.69.
\end{aligned}
```

The next bid is

```math
\begin{aligned}
b_2
&=
80+
40\frac{0.60(0.80)}
{1+0.20-2(0.20)(0.60)}\\[2pt]
&=100.
\end{aligned}
```

Thus:

| Public information | Probability of high value | Bid | Ask | Spread |
|---|---:|---:|---:|---:|
| Before the first order | 0.50 | \$96.00 | \$104.00 | \$8.00 |
| After one buy | 0.60 | \$100.00 | \$107.69 | \$7.69 |

The buy raises both quotes because it raises the probability of the high value.

The quotes are no longer equally far from the current expected value of \$104. Equal distances require the symmetry of the equal-prior case.

The spread also need not decrease after every order. In this example, a subsequent sell returns the belief to $`p=0.50`$. The spread then returns to \$8.

## 10. Checks on the answer

These cases help verify the formulas.

| Case | Bid and ask | Interpretation |
|---|---|---|
| No informed traders: $`\mu=0`$ | $`a=b=\mathbb E[V]`$ | Orders give no information about value. |
| Equal prior: $`p=\tfrac12`$ | $`a=m+\mu\Delta/2,\ b=m-\mu\Delta/2`$ | The spread is $`\mu\Delta`$. |
| Known value: $`p=0`$ or $`p=1`$, with $`\mu\lt1`$ | Both quotes equal the known value. | The dealer has no uncertainty about value. |
| $`\mu\to1`$, with $`0\lt p\lt1`$ | $`a\to v_H,\ b\to v_L`$ | Each order almost fully reveals the value. |

At exactly $`\mu=1`$, the prices $`a=v_H`$ and $`b=v_L`$ give informed traders zero gains from trade. Actual trade then requires a convention that traders trade when indifferent.

For the usual case with some noise traders, the prices give informed traders positive gains. The spread supplies the offsetting expected gains from noise trades.
