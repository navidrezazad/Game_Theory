# 69. Revenue Equivalence Comparison

## Problem statement

For $N$ risk-neutral bidders with i.i.d. private values and identical allocation rules, compare expected payments in first-price, second-price, English, and Dutch auctions. State the assumptions needed for revenue equivalence and identify what breaks when bidders are risk-averse or values are affiliated.

## Solution

**Under the standard assumptions, all four auctions give the seller the same expected revenue.** Each bidder also makes the same expected payment, conditional on their value.

For a sale without a reserve price,

```math
\boxed{
R_{\mathrm{first\text{-}price}}
=
R_{\mathrm{second\text{-}price}}
=
R_{\mathrm{English}}
=
R_{\mathrm{Dutch}}
=
\mathbb E[V_{(N-1)}].
}
```

Here, $R_A$ means expected seller revenue in auction $A$. The variable $V_{(N-1)}$ is the second-highest of the $N$ values.

This equality concerns expectations. The four auctions need not produce the same payment for each realized set of values. The allocation rule and the lowest-value bidder’s expected utility are both essential to the result. [cs.princeton.edu](https://www.cs.princeton.edu/courses/archive/spring09/cos444/papers/myerson81.pdf?utm_source=chatgpt.com)

## 1. The story: One telescope, four auction rules

A campus astronomy club sells one telescope. Its quality is known. Each bidder wants the telescope for personal use.

Maya values the telescope at \$90. Other bidders have different values because they have different needs. Each bidder knows their own value.

The club can use one of four rules.

| Auction | Procedure | Winner’s payment |
| --- | --- | --- |
| **First-price** | Each bidder submits a sealed bid. The highest bid wins. | The winner’s own bid |
| **Second-price** | Each bidder submits a sealed bid. The highest bid wins. | The highest losing bid |
| **English** | The price increases. Bidders leave as the price becomes too high. | The price when the last rival leaves |
| **Dutch** | The price decreases. The first bidder to accept wins. | The accepted price |

For English auctions, use an ideal clock with continuous prices. This removes differences caused by minimum bid increments.

Maya first considers the first-price auction. A \$90 bid gives her zero surplus if she wins. She therefore has a reason to bid below \$90.

Now she considers the second-price auction. A \$90 bid does not commit her to a \$90 payment. Her payment depends on the strongest rival.

**The payment rule changes the bidding strategy.** Thus, we must compare the auctions after bidders choose their strategies.

We cannot keep the numerical bids fixed and then compare payment rules. That would omit the main strategic response.

The analysis below shows how these responses produce equal expected payments.

## 2. The assumptions

Use the following standard model.

There are $N\geq 2$ bidders. Each value $V_i$ has a common distribution $F$, with density $f$, on $[\underline v,\overline v]$.

For simple calculations, assume a finite interval and a positive density on its interior.

| Assumption | Meaning |
| --- | --- |
| **One object** | The seller has one indivisible object. Each bidder wants at most one object. |
| **Private values** | Each bidder knows their own value. Other bidders’ information does not change that value. |
| **Independent values** | A bidder’s value gives no information about rivals’ values. |
| **Identical distributions** | Every bidder draws a value from the same distribution $F$. |
| **Risk neutrality** | Each bidder maximizes expected monetary surplus. |
| **Equilibrium behavior** | Each bidder chooses an optimal strategy against the other bidders’ strategies. |
| **Same allocation** | The auctions give each value type the same probability of winning. |
| **Same boundary utility** | A bidder with the lowest possible value has the same expected utility in every auction. |
| **Same participation conditions** | The comparison uses the same bidders, information, and participation rules. |

In the standard comparison, the highest-value bidder wins. The lowest-value bidder has zero expected utility.

We also exclude binding budget constraints, collusion, and entry costs. For the clock auctions, waiting has no cost.

### Two conditions need special care

**First, compare allocation as a function of values.**

The statement “the highest bid wins” is insufficient. Different bidding strategies can produce different winners from the same values.

Under the standard symmetric equilibria, higher values produce higher bids. Thus, all four formats award the telescope to the highest-value bidder.

**Second, match the lowest-value bidder’s utility.**

Suppose the club gives every bidder an unconditional \$1 rebate. Bids and allocation remain unchanged.

However, seller revenue falls by $N$ dollars. Each bidder’s utility increases by \$1.

This example shows why allocation alone cannot determine revenue.

### Which assumptions are essential?

The general payment theorem does not require identical distributions. It also does not require allocation to the highest-value bidder.

It requires independent private values, linear monetary utility, incentive compatibility, identical allocation probabilities, and identical boundary utilities.

Symmetry makes the four standard auctions satisfy the allocation condition.

A common reserve price can also preserve revenue equivalence. However, the revenue formula then differs from $\mathbb E[V_{(N-1)}]$.

## 3. Define the payment that we compare

Fix one bidder with value $v$. Define

```math
q(v)
=
\Pr(\text{bidder wins}\mid V_i=v),
```

and

```math
m(v)
=
\mathbb E[\text{bidder's payment}\mid V_i=v].
```

The expected payment $m(v)$ includes losing outcomes. In these four standard auctions, a losing bidder pays zero.

This distinction matters:

```math
\text{Expected payment}
=
\Pr(\text{win})
\times
\mathbb E[\text{payment}\mid \text{win}].
```

The bidder’s expected utility is

```math
\boxed{U(v)=v q(v)-m(v).}
```

Risk neutrality gives this linear expression.

For the highest-value allocation, the bidder wins when every rival has a lower value. Independence gives

```math
\boxed{q(v)=F(v)^{N-1}.}
```

Each rival has probability $F(v)$ of having a lower value. We multiply these probabilities because the values are independent.

## 4. Derive the revenue equivalence formula

The main proof uses a simple idea: a bidder can imitate another value type.

### 4.1 Treat each equilibrium strategy as a choice

Suppose a bidder with value $v$ uses the strategy intended for value $z$.

In a first-price auction, this means submitting the equilibrium bid for $z$. It does not mean bidding $z$ dollars.

Independence makes the rivals’ distribution unchanged by the bidder’s true value. Thus, imitation gives expected utility

```math
v q(z)-m(z).
```

At equilibrium, the strategy for $v$ must be at least as good:

```math
U(v)\geq vq(z)-m(z).
```

Since $U(z)=zq(z)-m(z)$, we obtain

```math
U(v)\geq U(z)+(v-z)q(z).
```

Apply the same argument to a bidder with value $z$:

```math
U(z)\geq U(v)+(z-v)q(v).
```

For $v>z$, the two inequalities imply

```math
q(z)
\leq
\frac{U(v)-U(z)}{v-z}
\leq
q(v).
```

As $z$ approaches $v$, continuity gives

```math
\boxed{U'(v)=q(v).}
```

This is the relevant **envelope condition**.

### 4.2 Explain the envelope condition

Suppose Maya’s value increases by one dollar.

That extra dollar matters only when she wins the telescope. Therefore, its expected contribution equals her probability of winning.

Her optimal strategy can also change. But a small strategy change has no first-order benefit at an optimum.

This gives the mathematical result $U'(v)=q(v)$.

### 4.3 Use the lowest-value utility

Integrate the envelope condition:

```math
U(v)
=
U(\underline v)
+
\int_{\underline v}^{v}q(t)\,dt.
```

Substitute this expression into $m(v)=vq(v)-U(v)$:

```math
\boxed{
m(v)
=
v q(v)
-
\int_{\underline v}^{v}q(t)\,dt
-
U(\underline v).
}
```

This formula establishes the comparison.

If two auctions have the same $q(v)$ and $U(\underline v)$, they have the same $m(v)$.

For the standard four auctions,

```math
U(\underline v)=0,
\qquad
q(v)=F(v)^{N-1}.
```

Therefore,

```math
\boxed{
m(v)
=
vF(v)^{N-1}
-
\int_{\underline v}^{v}F(t)^{N-1}\,dt.
}
```

The formula applies to every bidder and every value in the support.

The seller receives the sum of the bidders’ payments. Symmetry therefore gives

```math
\boxed{
R
=
N\int_{\underline v}^{\overline v}m(v)f(v)\,dv.
}
```

Equal expected payments imply equal expected revenue.

## 5. Apply the formula to each auction

Let

```math
Y_i=\max_{j\ne i}V_j
```

be bidder $i$’s highest rival value.

Its distribution is

```math
\Pr(Y_i\leq y)=F(y)^{N-1}=q(y).
```

### 5.1 Second-price auction

A bidder with value $v$ bids $v$.

To see why, fix the highest rival bid at $y$.

- If $y\lt v$, winning at price $y$ gives positive surplus.

- If $y>v$, winning at price $y$ gives negative surplus.

- A bid of $v$ selects the preferred outcome in both cases.

Thus, truthful bidding is a weakly dominant strategy.

The bidder pays $Y_i$ when $Y_i\lt v$. Otherwise, the bidder pays zero:

```math
m_{\mathrm{SP}}(v)
=
\mathbb E\!\left[Y_i\mathbf 1_{\{Y_i\lt v\}}\right].
```

Using the density of $Y_i$,

```math
m_{\mathrm{SP}}(v)
=
\int_{\underline v}^{v}yq'(y)\,dy.
```

Integration by parts gives

```math
m_{\mathrm{SP}}(v)
=
vq(v)-\int_{\underline v}^{v}q(y)\,dy.
```

This is the payment formula from the theorem.

The seller receives the second-highest value:

```math
R_{\mathrm{SP}}=\mathbb E[V_{(N-1)}].
```

### 5.2 English auction

A bidder remains active while the price is below their known value. The bidder leaves when the price reaches that value.

The highest-value bidder remains after the second-highest-value bidder leaves.

Therefore, in the continuous clock model,

```math
P_{\mathrm{English}}=V_{(N-1)}.
```

English and second-price auctions produce the same winner and payment for each value profile under these strategies. These private-value relationships underlie the classic comparison of auction formats. [cramton.umd.edu](https://cramton.umd.edu/market-design-papers/vickrey-counterspeculation-auctions-and-competitive-sealed-tenders.pdf?utm_source=chatgpt.com)

### 5.3 First-price auction

Let $\beta(v)$ be the symmetric equilibrium bid.

The bidder wins with probability $q(v)$. Upon winning, the bidder pays $\beta(v)$. Thus,

```math
m_{\mathrm{FP}}(v)=q(v)\beta(v).
```

Insert the payment formula:

```math
q(v)\beta(v)
=
vq(v)-\int_{\underline v}^{v}q(t)\,dt.
```

For $v>\underline v$,

```math
\boxed{
\beta(v)
=
v-
\frac{\displaystyle\int_{\underline v}^{v}F(t)^{N-1}\,dt}
{\displaystyle F(v)^{N-1}}.
}
```

The subtracted amount is positive. Therefore, the bidder bids below their value.

We can also verify optimality directly. A bidder with value $v$ who imitates type $z$ receives

```math
\pi(z;v)
=
(v-\beta(z))q(z)
=
vq(z)-m(z).
```

The payment formula implies $m'(z)=zq'(z)$. Hence,

```math
\frac{\partial \pi(z;v)}{\partial z}
=
(v-z)q'(z).
```

Utility increases when $z\lt v$ and decreases when $z>v$. Thus, $z=v$ is optimal.

There is also a useful interpretation:

```math
\boxed{
\beta(v)=\mathbb E[Y_i\mid Y_i\lt v].
}
```

The first-price bid equals the average second-price payment, conditional on winning with value $v$.

First-price bidding fixes this amount before the sale. Second-price bidding uses the realized highest rival value.

### 5.4 Dutch auction

In a Dutch auction, a bidder selects a price at which to stop the clock.

The highest stopping price wins. The winner pays that stopping price.

These consequences match a first-price bid exactly. Under the standard rules, the two auctions are strategically equivalent.

Therefore,

```math
\beta_{\mathrm{Dutch}}(v)=\beta_{\mathrm{FP}}(v).
```

They produce the same winner and payment when bidders use corresponding strategies.

### The common revenue formula

The second-highest value has density

```math
f_{V_{(N-1)}}(y)
=
N(N-1)F(y)^{N-2}[1-F(y)]f(y).
```

At this value, one bidder has a higher value. The other $N-2$ bidders have lower values.

Thus, all four formats have expected revenue

```math
\boxed{
R
=
N(N-1)
\int_{\underline v}^{\overline v}
yF(y)^{N-2}[1-F(y)]f(y)\,dy.
}
```

Each bidder’s expected payment before learning their value is $R/N$.

## 6. A complete numerical example

Return to the telescope.

Assume three bidders draw independent values uniformly from \$0 to \$100:

```math
N=3,
\qquad
F(v)=\frac{v}{100}.
```

### First-price and Dutch strategies

The probability of winning is

```math
q(v)=\left(\frac{v}{100}\right)^2.
```

The equilibrium bid is

```math
\begin{aligned}
\beta(v)
&=
v-
\frac{\displaystyle\int_0^v(t/100)^2\,dt}
{\displaystyle(v/100)^2}\\[4pt]
&=v-\frac v3\\[4pt]
&=\frac23v.
\end{aligned}
```

Maya’s value is \$90. She bids \$60 in the first-price auction.

In the Dutch auction, she accepts when the clock reaches \$60.

### Second-price and English strategies

In the second-price auction, Maya bids \$90.

In the English auction, Maya remains active until the price reaches \$90.

These strategies differ. However, they give Maya the same probability of winning:

```math
q(90)=0.9^2=0.81.
```

Her expected first-price payment is

```math
m_{\mathrm{FP}}(90)=0.81\times \$60=\$48.60.
```

Conditional on both rivals having values below \$90, their highest value averages \$60. Thus,

```math
m_{\mathrm{SP}}(90)=0.81\times \$60=\$48.60.
```

Her expected monetary surplus is also equal:

```math
U(90)
=
\$90(0.81)-\$48.60
=
\$24.30.
```

### Seller revenue

For $N$ uniform values on $[0,H]$,

```math
\mathbb E[V_{(N)}]=\frac{N}{N+1}H,
\qquad
\mathbb E[V_{(N-1)}]=\frac{N-1}{N+1}H.
```

Here,

```math
\mathbb E[V_{(3)}]=\$75,
\qquad
\mathbb E[V_{(2)}]=\$50.
```

Therefore,

```math
R_{\mathrm{FP}}
=
\frac23(\$75)
=
\$50,
```

and

```math
R_{\mathrm{SP}}=\$50.
```

English revenue is also \$50. Dutch revenue is also \$50.

### Equal expectations do not imply equal realized prices

Consider two possible value profiles.

| Values, highest first | First-price and Dutch payment | Second-price and English payment |
| --- | ---: | ---: |
| \$90, \$70, \$20 | \$60 | \$70 |
| \$90, \$40, \$20 | \$60 | \$40 |

In the first row, second-price revenue is higher. In the second row, first-price revenue is higher.

The \$50 expectation uses the full distribution of possible values. It does not come from averaging these two examples.

## 7. What changes with risk-averse bidders?

Keep independent private values. Keep the same distribution and the same bidders.

Now let all bidders share an increasing, concave utility function $u(s)$. Here, $s$ is monetary surplus, and $u(0)=0$.

### 7.1 The linear utility equation fails

Under risk neutrality,

```math
U(v)=vq(v)-m(v).
```

Under risk aversion, expected utility depends on the distribution of payments.

For an auction where losers pay zero,

```math
U(v)
=
\mathbb E\!\left[
u(v-P)\mathbf 1_{\{\text{win}\}}
\mid V_i=v
\right].
```

The envelope condition becomes

```math
U'(v)
=
\mathbb E\!\left[
u'(v-P)\mathbf 1_{\{\text{win}\}}
\mid V_i=v
\right].
```

This derivative depends on payments through $u'(v-P)$.

Thus, allocation probabilities alone no longer determine expected utility. The previous payment formula cannot follow.

### 7.2 Second-price and English behavior remains unchanged

In a second-price auction, truthful bidding still selects the preferred outcome for every rival bid.

An increasing utility function preserves the comparison:

```math
y\lt v
\quad\Longrightarrow\quad
u(v-y)>u(0).
```

Similarly,

```math
y>v
\quad\Longrightarrow\quad
u(v-y)\lt u(0).
```

Concavity does not change either inequality.

Therefore, bidders still bid their known values in the second-price auction. They still leave the English auction at their known values.

### 7.3 First-price and Dutch bids increase

A risk-averse bidder can increase the probability of winning by bidding more.

This choice reduces the surplus received after winning. Concavity changes the balance between these two effects.

Let $\beta_A(v)$ be the risk-averse first-price bid. A bidder with value $v$ who imitates type $z$ receives

```math
q(z)u(v-\beta_A(z)).
```

The first-order condition at $z=v$ gives

```math
\boxed{
\beta_A'(v)
=
\frac{q'(v)}{q(v)}
\frac{u(v-\beta_A(v))}
{u'(v-\beta_A(v))}.
}
```

For positive surplus $s$, concavity and $u(0)=0$ imply

```math
u(s)\geq s u'(s).
```

Therefore,

```math
\beta_A'(v)
\geq
\frac{q'(v)}{q(v)}(v-\beta_A(v)).
```

Multiply by $q(v)$ and rearrange:

```math
\frac{d}{dv}\left[q(v)\beta_A(v)\right]
\geq vq'(v).
```

For the risk-neutral bid $\beta_0(v)$, equality holds:

```math
\frac{d}{dv}\left[q(v)\beta_0(v)\right]
=
vq'(v).
```

The same boundary condition then gives

```math
\boxed{\beta_A(v)\geq\beta_0(v).}
```

Thus, with symmetric bidders and independent private values,

```math
\boxed{
R_{\mathrm{FP}}
=
R_{\mathrm{Dutch}}
\geq
R_{\mathrm{SP}}
=
R_{\mathrm{English}}.
}
```

The inequality is strict under strict risk aversion and the usual nondegenerate conditions. This ranking requires the retained symmetry and private-value assumptions. [bugarinmauricio.com](https://bugarinmauricio.com/wp-content/uploads/2021/04/1981-riley-samuelson.pdf?utm_source=chatgpt.com)

### 7.4 An exact risk-aversion example

Use uniform values on $[0,H]$. For nonnegative surplus, let

```math
u(s)=s^\alpha,
\qquad
0\lt \alpha\lt 1.
```

Since $u(s)/u'(s)=s/\alpha$, the equilibrium bid is

```math
\boxed{
\beta_A(v)
=
\frac{N-1}{N-1+\alpha}v.
}
```

For three bidders with square-root utility, $\alpha=\tfrac12$:

```math
\beta_A(v)=\frac{2}{2.5}v=0.8v.
```

With values from \$0 to \$100,

```math
R_{\mathrm{FP}}
=
R_{\mathrm{Dutch}}
=
0.8(\$75)
=
\$60.
```

Second-price and English revenue remain \$50.

**The allocation remains unchanged, but expected payments change.** Risk aversion breaks the linear utility step in the proof.

## 8. What changes with affiliated values?

Affiliation is a strong form of positive dependence. High observations make other high observations more likely.

For a joint density $h$, affiliation requires

```math
\boxed{
h(x\vee y)h(x\wedge y)\geq h(x)h(y).
}
```

The symbols $\vee$ and $\wedge$ mean componentwise maximum and minimum.

Affiliation is stronger than ordinary positive correlation. Independent variables satisfy this condition with equality.

Therefore, affiliation alone does not imply a strict revenue difference. The relevant change is dependence within an affiliated model. [web.stanford.edu](https://web.stanford.edu/~milgrom/publishedarticles/A%20Theory%20of%20Auctions%20and%20Competitive%20Bidding.pdf?utm_source=chatgpt.com)

### 8.1 The independence step fails

First, keep private values.

A bidder still knows their value. However, that value now gives information about rivals.

A bidder with value \$90 can face a different distribution of rivals than a bidder with value \$30.

Therefore, imitation must use two arguments:

```math
Q(z,v)
=
\Pr(\text{win when imitating }z\mid V_i=v),
```

and

```math
M(z,v)
=
\mathbb E[\text{payment when imitating }z\mid V_i=v].
```

The first argument describes the chosen strategy. The second argument describes the bidder’s information.

Expected utility is now

```math
U(v)=\max_z\{vQ(z,v)-M(z,v)\}.
```

Assume differentiability for this calculation. At the equilibrium choice $z=v$, the envelope condition gives

```math
\boxed{
U'(v)
=
Q(v,v)
+
v\,\partial_2Q(v,v)
-
\partial_2M(v,v).
}
```

The symbol $\partial_2$ means differentiation with respect to the second argument.

Under independence, both extra terms are zero. Under dependence, they need not be zero.

One extra term contains the payment rule. Consequently, identical allocation and identical boundary utility no longer determine expected payment.

Also,

```math
\Pr(Y_i\lt v\mid V_i=v)
```

need not equal $F(v)^{N-1}$.

### 8.2 Affiliated private values

Suppose each bidder still knows exactly what the telescope is worth to them.

Correlation does not change the second-price dominance argument. It also does not change the English exit value.

Therefore,

```math
P_{\mathrm{English}}
=
P_{\mathrm{SP}}
=
V_{(N-1)}.
```

The expectation now uses the dependent joint distribution.

Under the standard symmetric, risk-neutral affiliated private-value model,

```math
\boxed{
R_{\mathrm{English}}
=
R_{\mathrm{SP}}
\geq
R_{\mathrm{FP}}
=
R_{\mathrm{Dutch}}.
}
```

The second-price advantage is weak. Strict inequality requires additional conditions. This is a private-value case of the affiliated-values revenue comparison. [web.stanford.edu](https://web.stanford.edu/~milgrom/publishedarticles/A%20Theory%20of%20Auctions%20and%20Competitive%20Bidding.pdf?utm_source=chatgpt.com)

### 8.3 Affiliated signals and interdependent values

Now change the story.

The club’s telescope becomes an oil field. Each firm receives a geological survey. The surveys provide information about the same unknown oil quantity.

Assume the surveys are affiliated.

A firm’s survey does not fully reveal the field’s value. Other firms’ information can change its estimate.

Winning also provides information. It can indicate that the winner received an unusually favorable survey.

A bidder must account for this selection effect. Ignoring it can produce overpayment, commonly called the **winner’s curse**.

In an English auction, earlier exits reveal information before the final price is set. The remaining bidders can use this information.

Under the symmetric, risk-neutral Milgrom–Weber model,

```math
\boxed{
R_{\mathrm{English}}
\geq
R_{\mathrm{SP}}
\geq
R_{\mathrm{FP}}
=
R_{\mathrm{Dutch}}.
}
```

The model uses affiliated signals, suitable monotonicity conditions, and the standard equilibria. The English comparison also uses observable exits. The inequalities are weak. [web.stanford.edu](https://web.stanford.edu/~milgrom/publishedarticles/A%20Theory%20of%20Auctions%20and%20Competitive%20Bidding.pdf?utm_source=chatgpt.com)

The distinction between the two value models is essential:

| Value model | What a rival’s exit can reveal |
| --- | --- |
| **Private values** | Information about the rival’s value |
| **Interdependent values** | Information that can also change the remaining bidder’s estimate of their own value |

For private values, each bidder already knows their own value. For interdependent values, public bidding can supply additional value information.

## 9. Comparison across the three environments

Here, every $R$ denotes expected seller revenue.

| Environment | Revenue comparison | Step that changes |
| --- | --- | --- |
| Risk-neutral bidders with i.i.d. private values | $R_{\mathrm{FP}}=R_{\mathrm{SP}}=R_{\mathrm{English}}=R_{\mathrm{Dutch}}$ | The standard payment identity applies. |
| Symmetric risk-averse bidders with i.i.d. private values | $R_{\mathrm{FP}}=R_{\mathrm{Dutch}}\geq R_{\mathrm{SP}}=R_{\mathrm{English}}$ | Expected utility is nonlinear in monetary surplus. |
| Symmetric risk-neutral bidders with affiliated private values | $R_{\mathrm{English}}=R_{\mathrm{SP}}\geq R_{\mathrm{FP}}=R_{\mathrm{Dutch}}$ | A bidder’s value changes beliefs about rivals. |
| Symmetric risk-neutral bidders with affiliated, interdependent values | $R_{\mathrm{English}}\geq R_{\mathrm{SP}}\geq R_{\mathrm{FP}}=R_{\mathrm{Dutch}}$ | Beliefs depend on signals. Public exits can also reveal value information. |

If risk aversion and affiliation occur together, the first-price versus second-price ranking is generally ambiguous. The two changes can work in opposite directions. [web.stanford.edu](https://web.stanford.edu/~milgrom/publishedarticles/A%20Theory%20of%20Auctions%20and%20Competitive%20Bidding.pdf?utm_source=chatgpt.com)
