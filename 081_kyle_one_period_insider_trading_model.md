# 81. Kyle’s one-period insider-trading model

## Problem statement

An asset value $`v\sim N(0,\Sigma_0)`$ is observed by an informed trader. Noise order flow is $`u\sim N(0,\sigma_u^2)`$. The insider submits order $`x(v)`$, the market maker observes total order flow $`y=x+u`$, and sets $`p(y)=\mathbb E[v\mid y]`$. Find a linear equilibrium $`x(v)=\beta v`$, $`p(y)=\lambda y`$.

## Solution

The linear equilibrium is

```math
\boxed{\beta=\frac{\sigma_u}{\sqrt{\Sigma_0}}}
\qquad\text{and}\qquad
\boxed{\lambda=\frac{\sqrt{\Sigma_0}}{2\sigma_u}}.
```

Thus,

```math
\boxed{x(v)=\frac{\sigma_u}{\sqrt{\Sigma_0}}\,v}
\qquad\text{and}\qquad
\boxed{p(y)=\frac{\sqrt{\Sigma_0}}{2\sigma_u}\,y}.
```

We use the standard Kyle assumptions: independent $`v`$ and $`u`$, and an insider who maximizes expected profit. This objective is called **risk neutrality**. We also assume $`\Sigma_0>0`$, $`\sigma_u>0`$, and no limits on order size. These assumptions match the single-auction model in Kyle’s original paper. [auctions.martinsewell.com](https://auctions.martinsewell.com/Kyle85.pdf?utm_source=chatgpt.com#page=2)

The main economic force is simple. A larger order increases the potential gain from private information. It also changes the price against the insider.

## 1. The story: a trader who knows too much

Maya sees a report that reveals an asset’s final value. She can submit one order in a single auction.

Other traders also submit orders. One trader needs cash and sells. Another trader receives cash and buys. Their combined order is unrelated to the asset’s final value.

Lee, the market maker, sees only the total order. Lee cannot separate Maya’s order from the other orders. A large total purchase can reflect private information, random purchases, or both.

Maya wants to buy when the value is high. But a large purchase makes Lee raise the price. Maya must pay that higher price for every unit in her order.

This price response limits Maya’s order. She wants to use her information without moving the price too far.

The model uses these symbols:

| Symbol | Meaning |
|---|---|
| $`v`$ | The asset’s final value |
| $`x`$ | The insider’s order |
| $`u`$ | The combined noise order |
| $`y=x+u`$ | The total order observed by the market maker |
| $`p(y)`$ | The price paid for each unit |
| $`\beta`$ | The change in the insider’s order per unit of value |
| $`\lambda`$ | The change in price per unit of total order |

Positive orders are purchases. Negative orders are sales.

The zero mean sets the reference level for value and price. Adding the same constant to both leaves trading profit unchanged.

### What each participant knows

The insider observes $`v`$ before choosing $`x`$. The insider does not observe $`u`$.

The market maker observes $`y`$. The market maker also knows the insider’s strategy in equilibrium.

All units execute at the same price $`p(y)`$. This feature will explain the factor of two in the insider’s calculation.

## 2. What an equilibrium must satisfy

A linear equilibrium contains two rules:

```math
x(v)=\beta v,
\qquad
p(y)=\lambda y.
```

These rules must satisfy two conditions.

1. **The insider chooses the best order.** For the given price rule, no other order gives higher expected profit.
2. **The market maker estimates value correctly.** For the given insider strategy, the price equals $`\mathbb E[v\mid y]`$.

We solve each condition, then require them to hold together.

The coefficients have different roles. The coefficient $`\beta`$ controls how much the insider trades. The coefficient $`\lambda`$ controls how strongly the price responds.

Also, $`\Sigma_0`$ is a **variance**. Its standard deviation is $`\sqrt{\Sigma_0}`$. The parameter $`\sigma_u`$ is already a standard deviation.

## 3. The insider’s best order

### 3.1 Hold the price rule fixed

Suppose the market maker uses

```math
p(y)=\lambda y.
```

For a given observed value $`v`$, let $`q`$ be any possible insider order. The total order then becomes

```math
y=q+u.
```

The insider’s profit is the order quantity times the difference between value and price:

```math
\pi(q;v,u)
=
q\bigl(v-p(q+u)\bigr).
```

Substitute the price rule:

```math
\pi(q;v,u)
=
q\bigl(v-\lambda(q+u)\bigr).
```

Therefore,

```math
\pi(q;v,u)
=
qv-\lambda q^2-\lambda qu.
```

The insider knows $`v`$ and chooses $`q`$. The insider must average over the unknown noise order $`u`$.

Independence gives

```math
\mathbb E[u\mid v]=0.
```

Thus expected profit is

```math
\begin{aligned}
\Phi(q;v)
&:=\mathbb E[\pi(q;v,u)\mid v]\\[0pt]
&=qv-\lambda q^2.
\end{aligned}
```

So the insider solves

```math
\max_{q\in\mathbb R}
\left\{qv-\lambda q^2\right\}.
```

**The insider holds $`\lambda`$ fixed when comparing orders.** A change in $`q`$ still changes the execution price through $`p(q+u)`$.

### 3.2 Find the maximum

The first derivative is

```math
\frac{\partial\Phi}{\partial q}
=
v-2\lambda q.
```

At the best order,

```math
v-2\lambda q=0.
```

Hence,

```math
q^*(v)=\frac{v}{2\lambda}.
```

The second derivative is

```math
\frac{\partial^2\Phi}{\partial q^2}
=
-2\lambda.
```

For $`\lambda>0`$, this derivative is negative. Expected profit curves downward, so the order above is the unique maximum.

A nonpositive $`\lambda`$ cannot support the required maximum. If $`\lambda=0`$, expected profit is unbounded for nonzero $`v`$. If $`\lambda\lt0`$, the quadratic term makes expected profit unbounded.

Therefore, equilibrium requires

```math
\lambda>0
```

and

```math
x(v)=\frac{v}{2\lambda}.
```

Compare this result with $`x(v)=\beta v`$:

```math
\boxed{\beta=\frac{1}{2\lambda}}
\qquad\Longleftrightarrow\qquad
\boxed{\lambda\beta=\frac12}.
```

This calculation checks every possible order $`q`$. It does not restrict the insider’s alternatives to linear strategies.

### 3.3 Why the factor of two appears

Consider a purchase. A larger order has two effects on its expected cost.

First, the insider buys more units. Second, the larger order raises the price paid for all units.

Expected total payment is

```math
q\,\mathbb E[p(q+u)\mid v]
=
q(\lambda q)
=
\lambda q^2.
```

Its derivative is $`2\lambda q`$. This explains why the best order satisfies $`v=2\lambda q`$.

## 4. The market maker’s price rule

Now suppose the insider uses

```math
x(v)=\beta v.
```

The market maker observes

```math
y=\beta v+u.
```

This observation contains information about $`v`$, mixed with noise.

### 4.1 Use the normal conditional-mean formula

The independent variables $`v`$ and $`u`$ are normal. Therefore, $`v`$ and $`y`$ are jointly normal.

For a jointly normal pair, the conditional mean is

```math
\mathbb E[v\mid y]
=
\mathbb E[v]
+
\frac{\mathop{\mathrm{Cov}}(v,y)}
{\mathop{\mathrm{Var}}(y)}
\bigl(y-\mathbb E[y]\bigr).
```

Both means are zero. Thus,

```math
\mathbb E[v\mid y]
=
\frac{\mathop{\mathrm{Cov}}(v,y)}
{\mathop{\mathrm{Var}}(y)}\,y.
```

This formula gives the exact conditional mean.

### 4.2 Calculate the covariance

Since $`y=\beta v+u`$,

```math
\begin{aligned}
\mathop{\mathrm{Cov}}(v,y)
&=\mathop{\mathrm{Cov}}(v,\beta v+u)\\[0pt]
&=\beta\mathop{\mathrm{Var}}(v)+\mathop{\mathrm{Cov}}(v,u).
\end{aligned}
```

Independence gives $`\mathop{\mathrm{Cov}}(v,u)=0`$. Therefore,

```math
\mathop{\mathrm{Cov}}(v,y)=\beta\Sigma_0.
```

### 4.3 Calculate the variance of total order flow

Again, independence removes the covariance term:

```math
\begin{aligned}
\mathop{\mathrm{Var}}(y)
&=\mathop{\mathrm{Var}}(\beta v+u)\\[0pt]
&=\beta^2\Sigma_0+\sigma_u^2.
\end{aligned}
```

The market maker’s estimate is therefore

```math
p(y)
=
\mathbb E[v\mid y]
=
\frac{\beta\Sigma_0}
{\beta^2\Sigma_0+\sigma_u^2}\,y.
```

Compare this result with $`p(y)=\lambda y`$:

```math
\boxed{
\lambda
=
\frac{\beta\Sigma_0}
{\beta^2\Sigma_0+\sigma_u^2}
}.
```

The numerator measures the link between value and total order flow. The denominator measures total variation in order flow.

Noise increases that total variation. For a fixed insider strategy, more noise makes the observed order less informative.

## 5. Solve the two conditions together

We now have

```math
\lambda\beta=\frac12
```

and

```math
\lambda
=
\frac{\beta\Sigma_0}
{\beta^2\Sigma_0+\sigma_u^2}.
```

Multiply the second equation by $`\beta`$:

```math
\lambda\beta
=
\frac{\beta^2\Sigma_0}
{\beta^2\Sigma_0+\sigma_u^2}.
```

Use $`\lambda\beta=\tfrac12`$:

```math
\frac12
=
\frac{\beta^2\Sigma_0}
{\beta^2\Sigma_0+\sigma_u^2}.
```

Multiply both sides by the denominator:

```math
\beta^2\Sigma_0+\sigma_u^2
=
2\beta^2\Sigma_0.
```

Hence,

```math
\boxed{\beta^2\Sigma_0=\sigma_u^2}.
```

Since $`\lambda>0`$, the insider’s condition requires $`\beta>0`$. We therefore select the positive root:

```math
\boxed{\beta=\frac{\sigma_u}{\sqrt{\Sigma_0}}}.
```

Then,

```math
\boxed{
\lambda=\frac{1}{2\beta}
=\frac{\sqrt{\Sigma_0}}{2\sigma_u}
}.
```

These coefficients satisfy both equilibrium conditions. They give the unique equilibrium within the stated linear form.

## 6. What the equilibrium tells us

### 6.1 The insider’s order and noise flow have equal variances

Since $`x=\beta v`$,

```math
\mathop{\mathrm{Var}}(x)=\beta^2\Sigma_0.
```

The equilibrium condition gives

```math
\boxed{
\mathop{\mathrm{Var}}(x)=\sigma_u^2=\mathop{\mathrm{Var}}(u)
}.
```

The insider’s order has the same variance as noise flow.

This equality concerns their distributions. Their realized orders can differ in size and sign.

For Maya, noise permits a larger order before the total order becomes too informative. Her best response adjusts order size to the amount of noise.

### 6.2 The expected price captures half of the value

Substitute $`y=\beta v+u`$ into the price rule:

```math
p=\lambda(\beta v+u).
```

Since $`\lambda\beta=\tfrac12`$,

```math
\boxed{
p=\frac12v+\lambda u
}.
```

The insider knows $`v`$, but does not know $`u`$. Conditional on $`v`$,

```math
\boxed{
\mathbb E[p\mid v]=\frac12v
}.
```

The expectation is essential. Noise can put the realized price above or below $`v/2`$.

For a positive value, the expected price lies halfway between the initial mean and the final value. The insider retains an expected gain per unit.

### 6.3 Half of the initial variance remains

The market maker’s remaining uncertainty is the conditional variance of $`v`$:

```math
\mathop{\mathrm{Var}}(v\mid y)
=
\Sigma_0
-
\frac{\mathop{\mathrm{Cov}}(v,y)^2}
{\mathop{\mathrm{Var}}(y)}.
```

Substitute the covariance and variance:

```math
\mathop{\mathrm{Var}}(v\mid y)
=
\Sigma_0
-
\frac{\beta^2\Sigma_0^2}
{\beta^2\Sigma_0+\sigma_u^2}.
```

At equilibrium, $`\beta^2\Sigma_0=\sigma_u^2`$. Therefore,

```math
\begin{aligned}
\mathop{\mathrm{Var}}(v\mid y)
&=
\Sigma_0-\frac{\sigma_u^2\Sigma_0}{2\sigma_u^2}\\[0pt]
&=\frac{\Sigma_0}{2}.
\end{aligned}
```

Thus,

```math
\boxed{
v\mid y
\sim
N\!\left(p(y),\frac{\Sigma_0}{2}\right)
}.
```

The observed order removes half of the initial variance. The remaining standard deviation is $`\sqrt{\Sigma_0}/\sqrt2`$.

Lee learns from the order, but uncertainty remains after the auction.

## 7. Expected profit and the source of the gain

### 7.1 The insider’s expected profit

At the best order, $`x(v)=v/(2\lambda)`$. Substitute this order into expected profit:

```math
\begin{aligned}
\mathbb E[\pi\mid v]
&=x(v)v-\lambda x(v)^2\\[0pt]
&=\frac{v^2}{2\lambda}-\frac{v^2}{4\lambda}\\[0pt]
&=\frac{v^2}{4\lambda}.
\end{aligned}
```

Therefore,

```math
\boxed{
\mathbb E[\pi\mid v]
=
\frac{\sigma_u}{2\sqrt{\Sigma_0}}v^2
}.
```

Before the insider sees $`v`$, average over its distribution. Since $`\mathbb E[v^2]=\Sigma_0`$,

```math
\begin{aligned}
\mathbb E[\pi]
&=
\frac{\sigma_u}{2\sqrt{\Sigma_0}}\mathbb E[v^2]\\[0pt]
&=
\boxed{\frac12\sigma_u\sqrt{\Sigma_0}}.
\end{aligned}
```

The expected profit is positive. An individual trade can still lose money because noise changes the execution price.

### 7.2 The market maker breaks even in expectation

The market maker takes the opposite side of the total order $`y`$. Its profit is

```math
\pi_M=(p-v)y.
```

Conditional on the observed order,

```math
\begin{aligned}
\mathbb E[\pi_M\mid y]
&=y\bigl(p(y)-\mathbb E[v\mid y]\bigr)\\[0pt]
&=0.
\end{aligned}
```

Thus,

```math
\boxed{\mathbb E[\pi_M\mid y]=0}.
```

The price is fair given the market maker’s information. The insider has additional information, so the insider can still earn positive expected profit.

### 7.3 Noise traders bear the expected trading loss

The combined profit of noise traders is

```math
\pi_N=u(v-p).
```

Use $`p=\lambda(\beta v+u)`$:

```math
\begin{aligned}
\mathbb E[\pi_N]
&=\mathbb E[uv]-\lambda\beta\mathbb E[uv]
-\lambda\mathbb E[u^2]\\[0pt]
&=-\lambda\sigma_u^2\\[0pt]
&=
\boxed{-\frac12\sigma_u\sqrt{\Sigma_0}}.
\end{aligned}
```

Their expected trading loss equals the insider’s expected gain.

This calculation measures trading profit. The model does not measure benefits from the outside reasons for their trades.

## 8. A numerical example

Suppose

```math
\Sigma_0=4,
\qquad
\sigma_u=4.
```

The value standard deviation is $`2`$. The noise standard deviation is $`4`$, so its variance is $`16`$.

The equilibrium coefficients are

```math
\beta=\frac{4}{2}=2,
\qquad
\lambda=\frac{2}{2(4)}=\frac14.
```

Thus,

```math
x(v)=2v,
\qquad
p(y)=\frac14y.
```

Suppose Maya observes $`v=2`$. Her equilibrium order is

```math
x(2)=2(2)=4.
```

To check this choice, compare several possible orders. Keep the market maker’s rule $`p(y)=y/4`$ fixed.

For a candidate order $`q`$,

```math
\mathbb E[p(q+u)\mid v=2]=\frac q4
```

and

```math
\mathbb E[\pi\mid v=2,\text{ order }q]
=
q\left(2-\frac q4\right).
```

| Candidate order $`q`$ | Expected execution price | Expected profit |
|---:|---:|---:|
| $`0`$ | $`0`$ | $`0`$ |
| $`2`$ | $`0.5`$ | $`3`$ |
| **$`4`$** | **$`1`$** | **$`4`$** |
| $`6`$ | $`1.5`$ | $`3`$ |
| $`8`$ | $`2`$ | $`0`$ |

Maya earns the highest expected profit with an order of $`4`$.

An order of $`8`$ moves the expected price to the known value of $`2`$. That order removes her expected gain.

For her chosen order of $`4`$, the realized price is

```math
p=\frac14(4+u)=1+\frac u4.
```

Her realized profit is

```math
\pi=4\left(2-1-\frac u4\right)=4-u.
```

If $`u=0`$, her profit is $`4`$. If $`u=4`$, her profit is zero. If $`u=8`$, she loses $`4`$.

The order maximizes expected profit despite this execution risk.

## 9. How the parameters change the equilibrium

The solution gives three useful expressions:

```math
\beta=\frac{\sigma_u}{\sqrt{\Sigma_0}},
\qquad
\lambda=\frac{\sqrt{\Sigma_0}}{2\sigma_u},
\qquad
\mathbb E[\pi]=\frac12\sigma_u\sqrt{\Sigma_0}.
```

The table holds all other parameters fixed.

| Change | Insider coefficient $`\beta`$ | Price coefficient $`\lambda`$ | Expected insider profit |
|---|---:|---:|---:|
| More noise: higher $`\sigma_u`$ | Increases | Decreases | Increases |
| More value uncertainty: higher $`\sqrt{\Sigma_0}`$ | Decreases | Increases | Increases |

More noise reduces the price change caused by one extra unit of order flow. The insider responds with a larger order.

However, the fraction of variance revealed stays at one half. The insider’s larger order offsets the increase in noise.

The decrease in $`\beta`$ under greater value uncertainty needs careful interpretation. It compares orders at the same numerical value $`v`$.

For a value measured in standard deviations, define

```math
z=\frac{v}{\sqrt{\Sigma_0}}.
```

The insider’s order then becomes

```math
\boxed{x=\sigma_u z}.
```

Thus, a value one standard deviation above the mean produces an order equal to one noise standard deviation. This relation expresses the equilibrium balance between private information, noise, and price impact.
