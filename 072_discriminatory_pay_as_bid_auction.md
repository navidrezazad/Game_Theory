# 72. Discriminatory / Pay-as-Bid Auction

## Problem statement

A seller has $K$ identical units. Bidders submit marginal bids, the $K$ highest bids win, and each winning unit is paid at its own bid. For a specified set of decreasing marginal values, determine equilibrium bidding incentives and compare revenue with a uniform-price auction.

## Solution

**A pay-as-bid bidder must balance two effects.** A lower bid reduces payment when the bidder wins. However, a lower bid can also reduce the chance of winning.

Uniform pricing creates another incentive. A bidder can reduce a bid for an additional unit to reduce the price of other units. Economists call this **demand reduction**. [ausubel.com](https://ausubel.com/auction-papers/demand-reduction-restud.pdf?utm_source=chatgpt.com)

**The payment rule alone does not determine which auction earns more revenue.** The comparison must include the bids that each rule produces.

Your question does not give numerical values or an information model. I will specify one model and solve both auctions. Then I will derive the general bidding condition.

The example gives three useful results:

- Both auctions produce bids below some marginal values.

- Either auction can collect more revenue in a particular sale.

- Both auctions have the same expected revenue in this model.

## 1. The story: three computing sessions

A research laboratory sells three identical computing sessions.

Alice and Ben each need computing time. Each researcher can use at most two sessions.

The first session completes the main experiment. The second session adds a useful check.

Their marginal values are:

| Researcher | Value of the first session | Value of the second session |
| --- | ---: | ---: |
| Alice | \$120 | $x_A$ |
| Ben | \$120 | $x_B$ |

Each second value lies between \$0 and \$100. Thus, each researcher has strictly decreasing marginal values:

```math
120>x_i,\qquad 0\le x_i\le100.
```

A **marginal value** is the value of one additional unit.

If Alice has $x_A=90$, her total value for two sessions is

```math
120+90=210.
```

The number $90$ is the value of her second session. It is not her total value for both sessions.

### The information model

Each researcher knows their own second value. Neither researcher knows the other researcher’s second value.

Both know the following distribution:

```math
x_A,x_B\overset{\text{independent}}{\sim}U[0,100].
```

The notation $U[0,100]$ means a uniform distribution. Equal-length intervals have equal probabilities.

For example,

```math
\Pr(x_B\lt 40)=\frac{40}{100}=0.4.
```

We use these additional assumptions:

| Item | Assumption |
| --- | --- |
| Supply | Three units |
| Capacity | Each bidder can receive at most two units |
| Bids | Two nonnegative bids per bidder |
| Bid order | The first bid is at least the second bid |
| Reserve price | Zero |
| Payment objective | Each bidder maximizes expected value minus expected payment |
| Budget | No binding budget constraint |
| Uniform price | The highest rejected bid |

The payment objective makes each bidder **risk neutral**.

The bid order permits equal bids:

```math
b_{i1}\ge b_{i2}\ge0.
```

Equal bids between bidders occur with probability zero under the equilibrium strategies below. A fixed tie rule can handle those cases.

### One unit is guaranteed

There are three units. A rival can win at most two units.

Therefore, each researcher receives at least one unit.

The auction determines who receives the third unit.

This feature makes the example solvable. It also shows why a high value does not necessarily produce a high bid.

The first unit has value \$120. However, the bidder does not need a high bid to secure that unit.

---

## 2. The allocation rule and the payment rules

Let the seller rank all bids from highest to lowest:

```math
b^{[1]}\ge b^{[2]}\ge b^{[3]}\ge b^{[4]}.
```

The three highest bids win.

Both auction formats use this allocation rule. They differ in payment.

### Pay-as-bid auction

Each winning unit costs its own bid.

If Alice wins two units, her payment is

```math
P_A^D=b_{A1}+b_{A2}.
```

If she wins one unit, her payment is

```math
P_A^D=b_{A1}.
```

The superscript $D$ denotes the discriminatory auction.

Seller revenue is

```math
R_D=b^{[1]}+b^{[2]}+b^{[3]}.
```

The term *discriminatory* refers to the payment rule. Different winning units can have different prices.

### Uniform-price auction

Here, the uniform price is the highest rejected bid:

```math
p=b^{[4]}.
```

Every winning unit costs $p$.

If Alice wins $q_A$ units, her payment is

```math
P_A^U=q_Ap.
```

Seller revenue is

```math
R_U=3p=3b^{[4]}.
```

Some auction rules use the lowest winning bid instead. The calculations below use the highest rejected bid.

### Bidder surplus

A bidder’s **surplus** is total value minus payment:

```math
U_i=V_i(q_i)-P_i.
```

In this example,

```math
V_i(0)=0,\qquad
V_i(1)=120,\qquad
V_i(2)=120+x_i.
```

A bidder chooses bids to maximize expected surplus.

A **Bayesian Nash equilibrium** is a set of bidding strategies with the following property. Each strategy maximizes expected surplus against the other strategies, given the bidder’s information.

A strategy specifies bids for every possible private value. It is more than a bid pair for one observed auction.

---

## 3. The basic incentive in each auction

### Pay-as-bid: reduce the cost of winning

Suppose Alice submits

```math
(b_{A1},b_{A2})=(70,50).
```

Her first unit is guaranteed. Her second bid determines whether she receives the additional unit.

Alice can reduce her first bid from $70$ to $50$:

```math
(70,50)\longrightarrow(50,50).
```

This change leaves her quantity unchanged. It reduces her payment by \$20.

Therefore, unequal bids cannot be optimal in this particular pay-as-bid model.

At equilibrium,

```math
\boxed{b_{i1}=b_{i2}.}
```

This result concerns bids, not values. The marginal values remain different.

### Uniform pricing: a losing bid can set the price

Suppose Alice’s second bid is below Ben’s second bid.

Alice receives one unit. Her second bid loses.

However, that losing bid is the highest rejected bid. It sets the price of her first unit.

A reduction in her second bid can therefore reduce her payment.

The cost is a lower chance of receiving the additional unit.

That is the demand reduction incentive:

> A bidder can accept a lower chance of winning an additional unit to reduce the price of a unit already secured.

This incentive explains why truthful bidding generally fails for bidders with demand for several units in uniform-price auctions. [ausubel.com](https://ausubel.com/auction-papers/demand-reduction-restud.pdf?utm_source=chatgpt.com)

---

## 4. Derive the pay-as-bid equilibrium

Let

```math
H=120,\qquad L=100.
```

Here, $H$ is the first marginal value. The second marginal value $x$ is uniform on $[0,L]$.

Let $d(x)$ be the common bid submitted by a bidder with second value $x$.

We seek an increasing equilibrium strategy:

```math
(b_1,b_2)=(d(x),d(x)).
```

An increasing strategy assigns a larger bid to a larger second value.

### Step 1: Consider an alternative bid

Suppose Ben uses $d$.

Alice’s actual second value is $x$. She can choose the bid assigned to another value $z$:

```math
(b_{A1},b_{A2})=(d(z),d(z)).
```

Because $d$ is increasing, Alice wins the additional unit when Ben’s value is below $z$.

Thus,

```math
\Pr(\text{Alice wins two units})=\frac{z}{L}.
```

Alice always wins one unit.

Her expected quantity is therefore

```math
1+\frac{z}{L}.
```

### Step 2: Write expected surplus

Alice receives value $H$ from the guaranteed unit.

She receives additional value $x$ with probability $z/L$.

She pays $d(z)$ for every unit she wins.

Therefore,

```math
\begin{aligned}
U_D(x,z)
&=H+\frac{xz}{L}
-\left(1+\frac{z}{L}\right)d(z).
\end{aligned}
```

Each term has a direct meaning:

| Term | Meaning |
| --- | --- |
| $H$ | Value of the guaranteed unit |
| $xz/L$ | Expected value of the additional unit |
| $(1+z/L)d(z)$ | Expected payment |

### Step 3: Derive the bidding equation

At equilibrium, a bidder with value $x$ must prefer $z=x$.

Differentiate expected surplus with respect to $z$:

```math
\frac{\partial U_D}{\partial z}
=
\frac{x}{L}
-\frac{d(z)}{L}
-\left(1+\frac{z}{L}\right)d'(z).
```

Set this derivative to zero at $z=x$:

```math
x-d(x)-(L+x)d'(x)=0.
```

Thus,

```math
(L+x)d'(x)+d(x)=x.
```

The left side is the derivative of $(L+x)d(x)$:

```math
\frac{d}{dx}\left[(L+x)d(x)\right]=x.
```

Integration gives

```math
(L+x)d(x)=\frac{x^2}{2}+C.
```

A bidder with $x=0$ can bid zero and obtain the guaranteed unit without payment. We use the boundary condition $d(0)=0$.

Hence, $C=0$, and

```math
\boxed{
d(x)=\frac{x^2}{2(L+x)}.
}
```

For $L=100$,

```math
\boxed{
b_{i1}^D=b_{i2}^D
=\frac{x_i^2}{2(100+x_i)}.
}
```

### Step 4: Verify every alternative bid

A first-order condition alone does not prove equilibrium.

Substitute the proposed strategy into expected surplus:

```math
\left(1+\frac{z}{L}\right)d(z)
=
\left(\frac{L+z}{L}\right)
\frac{z^2}{2(L+z)}
=
\frac{z^2}{2L}.
```

Therefore,

```math
U_D(x,z)
=
H+\frac{xz}{L}-\frac{z^2}{2L}.
```

Complete the square:

```math
\boxed{
U_D(x,z)
=
H+\frac{x^2}{2L}
-\frac{(z-x)^2}{2L}.
}
```

The final term is never positive. It equals zero only when $z=x$.

Thus, no alternative $z\in[0,L]$ improves expected surplus.

We must also check bids outside the proposed strategy’s range.

The largest equilibrium bid is

```math
d(L)=\frac{L}{4}.
```

A bid above $L/4$ wins both units with probability one. However, the endpoint bid already does that, apart from a zero-probability tie.

A higher bid only increases payment.

Unequal bid pairs also cannot help. The bidder can reduce the first bid to the second bid without changing quantity.

These checks establish a Bayesian Nash equilibrium.

### What the formula means

For a second value of \$90,

```math
d(90)=\frac{90^2}{2(100+90)}
=\frac{8100}{380}
\approx21.32.
```

The bidder submits

```math
(21.32,21.32).
```

The first marginal value is \$120. The second marginal value is \$90. Both bids are much lower.

This large reduction follows from the supply and capacity assumptions. One unit is guaranteed, and competition concerns only the additional unit.

The bidder must also pay the higher common bid on the guaranteed unit. That cost limits the incentive to bid aggressively.

---

## 5. Derive the uniform-price equilibrium

Let $a(x)$ denote the second bid in the uniform-price auction.

Consider the strategy

```math
(b_1,b_2)=(H,a(x)).
```

The first bid can equal $H=120$. The second bid determines the additional allocation and the uniform price.

We again seek an increasing strategy.

### Step 1: Identify the two possible outcomes

Suppose Alice’s second value is $x$. She submits second bid $a(z)$.

Let Ben’s second value be $y$.

There are two cases:

| Rival value | Alice’s quantity | Price per unit | Alice’s payment |
| --- | ---: | ---: | ---: |
| $y\lt z$ | 2 | $a(y)$ | $2a(y)$ |
| $y>z$ | 1 | $a(z)$ | $a(z)$ |

When Alice wins two units, Ben’s second bid sets the price.

When Alice wins one unit, her own second bid sets the price.

That second case creates the incentive to reduce her second bid.

### Step 2: Write expected payment

Since $y$ is uniform on $[0,L]$,

```math
P_U(z)
=
\frac{2}{L}\int_0^z a(y)\,dy
+
\left(1-\frac{z}{L}\right)a(z).
```

The integral covers outcomes where Alice wins two units.

The second term covers outcomes where she wins one unit.

Expected surplus is

```math
U_U(x,z)
=
H+\frac{xz}{L}-P_U(z).
```

### Step 3: Derive the bidding equation

Differentiate expected payment:

```math
\begin{aligned}
P_U'(z)
&=
\frac{2a(z)}{L}
-\frac{a(z)}{L}
+\left(1-\frac{z}{L}\right)a'(z)\\
&=
\frac{a(z)+(L-z)a'(z)}{L}.
\end{aligned}
```

At equilibrium, $z=x$ maximizes expected surplus. Therefore,

```math
\frac{x}{L}-P_U'(x)=0.
```

This gives

```math
a(x)+(L-x)a'(x)=x.
```

The solution with $a(0)=0$ is

```math
\boxed{
a(x)=x+(L-x)\ln\left(1-\frac{x}{L}\right),
\qquad 0\le x\lt L.
}
```

Here, $\ln$ is the natural logarithm.

At the upper endpoint, the continuous extension gives

```math
a(L)=L.
```

For our dollar values,

```math
\boxed{
b_{i1}^U=120,
\qquad
b_{i2}^U
=
x_i+(100-x_i)\ln\left(1-\frac{x_i}{100}\right).
}
```

### Step 4: Verify the incentive to reduce the second bid

For $0\lt x\lt L$,

```math
\ln\left(1-\frac{x}{L}\right)\lt 0.
```

Therefore,

```math
\boxed{a(x)\lt x.}
```

The bidder submits a second bid below the second marginal value.

The derivative is

```math
a'(x)=-\ln\left(1-\frac{x}{L}\right)>0.
```

Thus, larger second values still produce larger second bids.

Bid reduction does not change the order of second values in this example.

### Step 5: Verify all deviations

The bidding equation implies

```math
P_U'(z)=\frac{z}{L}.
```

Since $P_U(0)=0$,

```math
P_U(z)=\frac{z^2}{2L}.
```

Expected surplus becomes

```math
\begin{aligned}
U_U(x,z)
&=H+\frac{xz}{L}-\frac{z^2}{2L}\\
&=H+\frac{x^2}{2L}-\frac{(z-x)^2}{2L}.
\end{aligned}
```

Again, $z=x$ maximizes expected surplus globally.

A second bid above $L$ gives the same allocation and payment as the endpoint bid. It cannot improve the result.

Changes to the first bid also cannot help, provided that the first bid remains at least the second bid. Quantity and price depend on the two second bids.

Thus, the proposed strategy is a Bayesian Nash equilibrium.

---

## 6. Compare the auctions for specific marginal values

Suppose the private values happen to be

```math
v_A=(120,90),
\qquad
v_B=(120,80).
```

The equilibrium bids are:

| Bidder | Pay-as-bid bids | Uniform-price bids | Units won |
| --- | ---: | ---: | ---: |
| Alice | $(21.32,\ 21.32)$ | $(120,\ 66.97)$ | 2 |
| Ben | $(17.78,\ 17.78)$ | $(120,\ 47.81)$ | 1 |

The table rounds bids to cents. The revenue calculations use unrounded bids.

### Pay-as-bid revenue

Alice pays her bid twice. Ben pays his bid once.

```math
\begin{aligned}
R_D
&=2d(90)+d(80)\\
&=
2\left(\frac{90^2}{2(190)}\right)
+\frac{80^2}{2(180)}\\
&\approx\boxed{\$60.41}.
\end{aligned}
```

### Uniform-price revenue

Ben’s second bid loses. It sets the price for all three units.

```math
p=a(80)
=
80+20\ln(0.2)
\approx47.8112.
```

Thus,

```math
R_U=3p\approx\boxed{\$143.43}.
```

For these values,

```math
R_U>R_D.
```

Both auctions allocate two units to Alice and one unit to Ben.

Total value is the same:

```math
120+120+90=330.
```

The revenue difference comes from payments. It does not require a different allocation.

### Change Ben’s second value

Now suppose

```math
v_A=(120,90),
\qquad
v_B=(120,10).
```

The comparison reverses:

| Second values $(x_A,x_B)$ | Pay-as-bid revenue | Uniform-price revenue |
| --- | ---: | ---: |
| $(90,80)$ | \$60.41 | \$143.43 |
| $(90,10)$ | \$43.09 | \$1.55 |

When Ben’s second value is low, his second uniform-price bid is very low. That bid sets the price for every unit.

Pay-as-bid revenue still includes Alice’s two bids.

Therefore, this model has **no revenue ordering that holds for every value realization**.

These are outcomes under Bayesian equilibrium strategies. The bidders do not know both private values when they bid.

If Alice knew Ben’s exact bid before bidding, her best response could change. That would be a different information model.

---

## 7. Compare expected revenue

Revenue from one auction can differ from average revenue across possible private values.

The previous table concerns revenue from particular value realizations.

We now calculate **expected revenue**.

### Expected payment from one bidder

In the pay-as-bid auction,

```math
P_D(x)
=
\left(1+\frac{x}{L}\right)d(x)
=
\frac{x^2}{2L}.
```

In the uniform-price auction, we derived

```math
P_U(x)=\frac{x^2}{2L}.
```

Thus, every private value produces the same conditional expected payment under both formats:

```math
\boxed{P_D(x)=P_U(x).}
```

This equality does not mean that payment is identical in every sale.

The equality averages over the rival’s possible private values.

### Expected seller revenue

There are two bidders. Each private value is uniform on $[0,L]$.

Therefore,

```math
\begin{aligned}
\mathbb E[R_D]
&=\mathbb E[R_U]\\
&=
2\left[
\frac{1}{L}
\int_0^L\frac{x^2}{2L}\,dx
\right]\\
&=
2\left(\frac{L}{6}\right)\\
&=\frac{L}{3}.
\end{aligned}
```

With $L=100$,

```math
\boxed{
\mathbb E[R_D]
=
\mathbb E[R_U]
=
\frac{100}{3}
\approx\$33.33.
}
```

### Why equality occurs here

Both formats give one unit to each bidder.

Both give the additional unit to the bidder with the higher second value.

Therefore, a bidder with value $x$ receives the additional unit with probability

```math
\frac{x}{L}.
```

Both formats also give the lowest type the same surplus:

```math
U(0)=H.
```

For any type $x$, equilibrium expected surplus is

```math
U(x)=H+\frac{x^2}{2L}.
```

Expected value is

```math
H+x\left(\frac{x}{L}\right).
```

Subtract expected surplus from expected value:

```math
P(x)
=
H+\frac{x^2}{L}
-\left(H+\frac{x^2}{2L}\right)
=
\frac{x^2}{2L}.
```

This calculation explains the revenue equality.

The equality depends on the model’s allocation and incentives across all possible values. Decreasing marginal values alone do not imply revenue equality.

---

## 8. The general pay-as-bid bidding condition

The example gives an exact solution. We can now state the general incentive.

Suppose bidder $i$ has marginal values

```math
v_{i1}\ge v_{i2}\ge\cdots\ge v_{iK}\ge0.
```

The bidder submits

```math
b_{i1}\ge b_{i2}\ge\cdots\ge b_{iK}\ge0.
```

Assume private values and risk neutrality.

Let

```math
G_{ij}(b)
```

be the probability that bid $b$ wins the bidder’s $j$-th unit, given the bidder’s information.

Rival bids determine this probability.

Ignoring ties, the $j$-th unit wins when at most $K-j$ rival bids exceed $b$.

### Expected surplus

Each winning marginal unit contributes

```math
v_{ij}-b_{ij}.
```

Therefore,

```math
\boxed{
\mathbb E[U_i]
=
\sum_{j=1}^{K}
(v_{ij}-b_{ij})G_{ij}(b_{ij}).
}
```

The bidder maximizes this expression subject to the bid-order constraints.

### An interior optimum

Suppose a particular bid can change without violating those constraints.

Let

```math
g_{ij}(b)=G_{ij}'(b).
```

Differentiate the expected surplus contribution:

```math
\frac{\partial \mathbb E[U_i]}{\partial b_{ij}}
=
-G_{ij}(b_{ij})
+
(v_{ij}-b_{ij})g_{ij}(b_{ij}).
```

At an interior optimum,

```math
(v_{ij}-b_{ij})g_{ij}(b_{ij})
=
G_{ij}(b_{ij}).
```

Hence,

```math
\boxed{
b_{ij}
=
v_{ij}
-
\frac{G_{ij}(b_{ij})}{g_{ij}(b_{ij})}.
}
```

This condition assumes $g_{ij}(b_{ij})>0$.

### The economic meaning

The two sides measure the effects of a small bid increase.

| Effect | Mathematical term |
| --- | --- |
| Gain from additional winning probability | $(v_{ij}-b_{ij})g_{ij}(b_{ij})$ |
| Cost of a higher payment when winning | $G_{ij}(b_{ij})$ |

At the optimum, the marginal gain equals the marginal cost.

When both terms are positive,

```math
b_{ij}\lt v_{ij}.
```

This is **bid shading**: the bid is below the marginal value.

However, the formula does not give a universal discount.

The distribution $G_{ij}$ depends on rival values, rival strategies, and the number of available units.

At equilibrium, each bidder’s assumptions about rival bids must match the rival strategies.

### Why separate calculations can fail

The bid-order constraints can bind.

Our computing example has

```math
b_1=b_2=b.
```

The bidder cannot raise the second bid above the first bid. A higher common bid increases payment on the guaranteed unit.

Let $G(b)$ be the probability of winning the additional unit.

Expected surplus is

```math
H-b+(x-b)G(b).
```

Its derivative is

```math
-1-G(b)+(x-b)g(b).
```

Thus, the correct condition is

```math
\boxed{
(x-b)g(b)=1+G(b).
}
```

The extra $1$ represents the payment increase on the guaranteed first unit.

An independent calculation for the second unit would omit that cost.

**A multiunit auction must be solved as a joint bidding problem.** Separate first-price formulas can give incorrect bids when the bid-order constraints bind.

---

## 9. Why fixed-bid revenue comparisons can mislead

Suppose both formats receive exactly the same bids.

For $K$ units, pay-as-bid revenue is

```math
R_D(b)=\sum_{r=1}^{K}b^{[r]}.
```

Under the highest rejected bid rule, uniform-price revenue is

```math
R_U(b)=K\,b^{[K+1]}.
```

Every winning bid is at least the highest rejected bid. Therefore,

```math
\boxed{R_D(b)\ge R_U(b).}
```

This is a valid comparison for a fixed bid profile.

An equilibrium comparison uses different bid profiles:

```math
R_D(b^D)
\quad\text{and}\quad
R_U(b^U).
```

The fixed-bid inequality does not order these two quantities.

Our example makes the distinction concrete. Uniform pricing produces much higher first bids and different second bids.

A seller cannot change the payment rule and assume that all bids remain fixed.

### What can be concluded generally?

Our constructed model proves equal expected revenue and different revenue rankings across realized values.

It does not prove that expected revenues are always equal.

General multiunit auction theory permits different revenue and efficiency rankings across environments. A ranking requires additional assumptions about information, demand, and equilibrium behavior. [ausubel.com](https://ausubel.com/auction-papers/demand-reduction-restud.pdf?utm_source=chatgpt.com)

Efficiency also needs a separate calculation.

An **efficient allocation** maximizes the sum of bidder values. Both equilibria in our example are efficient because both preserve the order of second values.

More general models can produce inefficient allocations under either format. Different amounts of bid shading can change the order of winning marginal values. [ausubel.com](https://ausubel.com/auction-papers/demand-reduction-restud.pdf?utm_source=chatgpt.com)

---

## 10. How to solve a supplied value table

A complete solution must connect values, information, bids, allocation, and payments.

### 1. Specify what bidders know

Distinguish between public values and private values.

With public values, test deviations against known rival bids.

With private values, specify beliefs and maximize expected surplus.

A value table alone does not identify which calculation applies.

### 2. Specify the auction rules

State the supply, capacity limits, reserve price, bid increments, and tie rule.

For uniform pricing, identify the exact price rule.

These details can affect equilibrium existence and equilibrium bids.

### 3. Write the full surplus function

For pay-as-bid,

```math
U_i^D
=
\sum_{j=1}^{q_i}(v_{ij}-b_{ij}).
```

For uniform pricing,

```math
U_i^U
=
\sum_{j=1}^{q_i}v_{ij}-q_i p.
```

Both $q_i$ and $p$ can depend on the bid vector.

### 4. Check complete bid-vector deviations

A bidder can change several bids together.

The check must include changes that preserve quantity and changes that alter quantity.

First-order conditions need separate checks for boundaries, ties, and binding bid-order constraints.

### 5. Compare the correct revenue quantities

Use equilibrium bids for each format.

Distinguish revenue from one value realization from expected revenue across possible values.

For the model solved here, the complete answer is

```math
\boxed{
\begin{aligned}
b_i^D(x_i)
&=
\left(
\frac{x_i^2}{2(100+x_i)},
\frac{x_i^2}{2(100+x_i)}
\right),\\[4pt]
b_i^U(x_i)
&=
\left(
120,\,
x_i+(100-x_i)\ln\left(1-\frac{x_i}{100}\right)
\right),\\[4pt]
\mathbb E[R_D]
&=\mathbb E[R_U]=\frac{100}{3}.
\end{aligned}
}
```

The uniform-price second bid equals $100$ at $x_i=100$, by continuity.

The seller’s payment rule determines how a bid affects cost. The information model determines how that bid affects the chance of winning. Both are necessary to solve the auction.
