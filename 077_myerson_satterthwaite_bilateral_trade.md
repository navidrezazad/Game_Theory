# 77. Myerson–Satterthwaite Bilateral Trade

## Problem statement

A seller privately knows cost $c$ and a buyer privately knows value $v$, drawn independently from overlapping distributions. A mechanism should be Bayesian incentive compatible, individually rational, budget balanced, and ex post efficient. Determine whether all four properties can be achieved simultaneously and establish the relevant impossibility result for a concrete distributional example.

## Solution

**No. Under the standard continuous-type assumptions, the four properties cannot hold together.** This is the Myerson–Satterthwaite impossibility theorem. The result applies when both type distributions have positive densities on intervals whose interiors overlap. [cs.princeton.edu](https://www.cs.princeton.edu/courses/archive/spr10/cos444/papers/myerson_satterthwaite83.pdf?utm_source=chatgpt.com#page=9)

The participation condition needs a precise meaning. Each person must accept the mechanism after they learn their own type. This condition is **interim individual rationality**.

For independent uniform types on $[0,1]$, we will prove a stronger numerical result:

```math
\boxed{
\text{Efficiency + truthful incentives + interim participation}
\quad\Longrightarrow\quad
\text{expected outside subsidy}\ge \frac16.
}
```

Thus, even a requirement to balance the budget **on average** is impossible.

## 1. The story: a campus bicycle exchange

In our story, Sara owns a bicycle. Ben wants to buy it.

Sara knows the value of keeping the bicycle. We call this value her **cost**, $c$. It is the opportunity cost of selling the bicycle.

Ben knows his value for the bicycle. We call this value $v$.

Both values use the same money unit. Suppose:

```math
c=0.40,\qquad v=0.70.
```

A trade creates a total gain of:

```math
v-c=0.30.
```

A price of $0.55$ gives each person a gain of $0.15$. Both people benefit.

The difficulty is private information. The exchange does not know either value. Sara can report a larger cost to seek a larger payment. Ben can report a smaller value to seek a lower price.

The exchange wants a rule with four properties:

1. Each person has a reason to report the truth.
2. Each person wants to participate.
3. The exchange needs no outside money.
4. Every trade with positive total gain occurs.

The impossibility concerns the combination of these properties. It does not say that Sara and Ben can never reach an agreement.

## 2. The model and the four requirements

### The distributional example

The model draws the two types independently:

```math
c\sim \mathrm{Uniform}[0,1],
\qquad
v\sim \mathrm{Uniform}[0,1].
```

Each person knows their own type. Both people know the distributions.

We assume quasilinear utility. One additional money unit increases utility by one unit. Each person maximizes expected utility.

We measure utility relative to no trade. This makes each person’s outside option equal to zero.

### What a mechanism specifies

A direct mechanism asks both people to report their types. It then chooses trade and payments.

| Symbol | Meaning |
|---|---|
| $q(c,v)$ | Probability of trade |
| $p_B(c,v)$ | Payment from the buyer |
| $p_S(c,v)$ | Payment to the seller |
| $p_B(c,v)-p_S(c,v)$ | Revenue that the mechanism retains |

The mechanism can use random transfers. In that case, the payment symbols denote expected transfers conditional on the reports.

We allow payments even when no trade occurs. We also allow the buyer’s payment to differ from the seller’s receipt. These choices give the mechanism substantial freedom.

At truthful reports, the expected utilities conditional on both types are:

```math
u_B(c,v)=vq(c,v)-p_B(c,v),
```

```math
u_S(c,v)=p_S(c,v)-cq(c,v).
```

The seller’s expression includes the cost of giving up the bicycle.

### Why direct reports are sufficient

A mechanism can use bids, offers, messages, or several negotiation rounds. We can still study direct reports for this existence question.

A direct mechanism can simulate the equilibrium actions associated with each reported type. A profitable false report would then give a profitable deviation in the original mechanism.

This argument is the **revelation principle**. It lets us test whether any suitable equilibrium outcome is possible.

### Requirement 1: Bayesian incentive compatibility

**Bayesian incentive compatibility**, or **BIC**, means that truthful reports maximize expected utility when the other person reports truthfully.

Define the truthful interim utilities:

```math
U_B(v)=\mathbb E_c\!\left[vq(c,v)-p_B(c,v)\right],
```

```math
U_S(c)=\mathbb E_v\!\left[p_S(c,v)-cq(c,v)\right].
```

The buyer knows $v$, but does not know $c$. For every possible report $r$, BIC requires:

```math
U_B(v)
\ge
\mathbb E_c\!\left[vq(c,r)-p_B(c,r)\right].
```

The seller knows $c$, but does not know $v$. For every possible report $s$, BIC requires:

```math
U_S(c)
\ge
\mathbb E_v\!\left[p_S(s,v)-cq(s,v)\right].
```

These conditions compare expected utilities. A dominant-strategy condition would require truthful reports to be best at every opposing report.

### Requirement 2: individual rationality

**Interim individual rationality**, or **interim IR**, requires:

```math
U_B(v)\ge 0
\quad\text{for every }v,
```

```math
U_S(c)\ge 0
\quad\text{for every }c.
```

Each person can refuse after they learn their own type. Neither person must accept an expected loss.

**Ex post IR** is stronger. It requires nonnegative utility at every realized type pair.

The proof will use only interim IR.

### Requirement 3: budget balance

Exact budget balance means that buyer payments equal seller receipts in every outcome.

We will test a weaker requirement:

```math
\boxed{
\mathbb E[p_B-p_S]\ge 0.
}
```

This condition permits the mechanism to retain money. It also permits deficits in some outcomes if other outcomes cover them.

The mechanism must avoid an expected loss. We call this condition **weak expected budget balance**.

If this weaker condition is impossible, exact budget balance is also impossible.

### Requirement 4: ex post efficiency

Trade creates a total gain of $v-c$. Thus, efficiency requires trade whenever $v>c$, and no trade whenever $v\lt c$.

We choose no trade at equality:

```math
\boxed{
q^*(c,v)=\mathbf 1\{v>c\}.
}
```

The symbol $\mathbf 1$ denotes an indicator. It equals one when the condition is true.

At $v=c$, either decision is efficient. These ties have probability zero in the uniform example.

## 3. The proof for independent uniform types

The proof has one central comparison:

> The utility that incentives and participation require exceeds the total gain that efficient trade creates.

We will calculate both quantities.

### Step 1: calculate the available gain

Efficiency gives:

```math
G
=
\mathbb E[(v-c)_+],
```

where $(v-c)_+=\max\lbrace v-c,0\rbrace$.

The joint density equals one on the unit square. Therefore:

```math
\begin{aligned}
G
&=
\int_0^1\int_c^1(v-c)\,dv\,dc\\[0pt]
&=
\int_0^1\frac{(1-c)^2}{2}\,dc\\[0pt]
&=
\boxed{\frac16}.
\end{aligned}
```

This is the expected gain available from the bicycle trade.

Payments between the buyer and seller do not increase this gain. They determine how the two people divide it.

To track outside money, define mechanism revenue:

```math
R(c,v)=p_B(c,v)-p_S(c,v).
```

The utility formulas give the accounting identity:

```math
\boxed{
u_B(c,v)+u_S(c,v)+R(c,v)
=
(v-c)q(c,v).
}
```

Under efficiency, its expectation is:

```math
\mathbb E[U_B(v)]
+
\mathbb E[U_S(c)]
+
\mathbb E[R]
=
\frac16.
```

If expected revenue is nonnegative, the two people can receive at most $1/6$ in total expected utility.

### Step 2: calculate each type’s trade probability

Define the buyer’s interim trade probability:

```math
Q_B(v)=\mathbb E_c[q(c,v)].
```

An efficient mechanism trades when the seller’s cost is below $v$. The seller’s cost is uniform. Hence:

```math
\boxed{Q_B(v)=v.}
```

For example, a buyer with value $0.70$ trades with probability $0.70$.

Define the seller’s interim trade probability:

```math
Q_S(c)=\mathbb E_v[q(c,v)].
```

An efficient mechanism trades when the buyer’s value exceeds $c$. Hence:

```math
\boxed{Q_S(c)=1-c.}
```

For example, a seller with cost $0.40$ trades with probability $0.60$.

Efficiency therefore fixes both interim trade probabilities.

### Step 3: derive the buyer’s required utility

Take two buyer types with $v>w$.

A buyer with true value $v$ can report $w$. This report gives the allocation and payment associated with type $w$.

The true buyer values each unit of allocation by an additional $v-w$. BIC therefore requires:

```math
U_B(v)
\ge
U_B(w)+(v-w)Q_B(w).
```

The type $w$ buyer can also report $v$. BIC for that buyer requires:

```math
U_B(w)
\ge
U_B(v)-(v-w)Q_B(v).
```

Together, these inequalities give:

```math
(v-w)Q_B(w)
\le
U_B(v)-U_B(w)
\le
(v-w)Q_B(v).
```

Efficiency gives $Q_B(t)=t$. Thus:

```math
w
\le
\frac{U_B(v)-U_B(w)}{v-w}
\le
v.
```

As the two types approach each other, the two bounds approach the same value. Hence:

```math
\boxed{U_B'(v)=v.}
```

This is an **envelope identity**. The two incentive inequalities establish it without any assumption that the payment rule is differentiable.

Integration gives:

```math
U_B(v)=U_B(0)+\int_0^v t\,dt.
```

Write:

```math
a=U_B(0).
```

Then:

```math
\boxed{
U_B(v)=a+\frac{v^2}{2}.
}
```

Interim IR requires $a\ge 0$. Therefore:

```math
\boxed{
U_B(v)\ge \frac{v^2}{2}.
}
```

The mechanism cannot remove this utility from higher buyer types while preserving both BIC and participation.

### Step 4: derive the seller’s required utility

The seller has the opposite relationship between cost and utility.

A lower cost makes trade more attractive. BIC must preserve enough utility for lower seller types.

For two seller types with $c\lt d$, the two incentive inequalities give:

```math
(d-c)Q_S(d)
\le
U_S(c)-U_S(d)
\le
(d-c)Q_S(c).
```

Efficiency gives $Q_S(t)=1-t$. Therefore:

```math
(d-c)(1-d)
\le
U_S(c)-U_S(d)
\le
(d-c)(1-c).
```

The resulting derivative is:

```math
\boxed{
U_S'(c)=-(1-c).
}
```

Integration from $c$ to the highest cost gives:

```math
U_S(c)
=
U_S(1)+\int_c^1(1-t)\,dt.
```

Write:

```math
b=U_S(1).
```

Then:

```math
\boxed{
U_S(c)=b+\frac{(1-c)^2}{2}.
}
```

Interim IR requires $b\ge 0$. Therefore:

```math
\boxed{
U_S(c)\ge \frac{(1-c)^2}{2}.
}
```

We have not assumed that $a$ or $b$ equals zero. Participation requires only that both constants are nonnegative.

### Step 5: compare required utility with available gain

The buyer’s expected utility is:

```math
\begin{aligned}
\mathbb E[U_B(v)]
&=
\int_0^1\left(a+\frac{v^2}{2}\right)dv\\[0pt]
&=
a+\frac16.
\end{aligned}
```

The seller’s expected utility is:

```math
\begin{aligned}
\mathbb E[U_S(c)]
&=
\int_0^1\left(b+\frac{(1-c)^2}{2}\right)dc\\[0pt]
&=
b+\frac16.
\end{aligned}
```

Thus:

```math
\boxed{
\mathbb E[U_B]+\mathbb E[U_S]
=
a+b+\frac13
\ge
\frac13.
}
```

But efficient trade creates only $1/6$.

The accounting identity now gives:

```math
\begin{aligned}
\mathbb E[R]
&=
G-\mathbb E[U_B]-\mathbb E[U_S]\\[0pt]
&=
\frac16-\left(a+b+\frac13\right)\\[0pt]
&=
-\frac16-a-b.
\end{aligned}
```

Since $a,b\ge 0$:

```math
\boxed{
\mathbb E[p_B-p_S]
\le
-\frac16
\lt
0.
}
```

This contradicts weak expected budget balance.

**Therefore, no mechanism can satisfy all four requirements for independent uniform types on $[0,1]$.**

### The same contradiction in payment terms

The payment calculation makes the funding problem concrete.

The buyer’s expected payment conditional on $v$ must equal:

```math
\begin{aligned}
P_B(v)
&=
vQ_B(v)-U_B(v)\\[0pt]
&=
v^2-\left(a+\frac{v^2}{2}\right)\\[0pt]
&=
\frac{v^2}{2}-a.
\end{aligned}
```

The seller’s expected receipt conditional on $c$ must equal:

```math
\begin{aligned}
P_S(c)
&=
U_S(c)+cQ_S(c)\\[0pt]
&=
b+\frac{(1-c)^2}{2}+c(1-c)\\[0pt]
&=
b+\frac{1-c^2}{2}.
\end{aligned}
```

Taking expectations gives:

| Quantity | Expected amount | Consequence of interim IR |
|---|---:|---:|
| Buyer payment | $\frac16-a$ | At most $\frac16$ |
| Seller receipt | $\frac13+b$ | At least $\frac13$ |
| Outside funding required | $\frac16+a+b$ | At least $\frac16$ |

The seller’s receipt includes compensation for the cost of giving up the bicycle. It is larger than the seller’s utility.

## 4. The economic reason: information rents

The required utilities are **information rents**. This term means the gains that incentive constraints require the mechanism to leave with the participants.

A buyer with a high value can imitate a buyer with a lower value. The mechanism must make truthful reports at least as attractive.

The buyer’s trade probability determines how much additional utility a higher value must receive:

```math
U_B'(v)=Q_B(v).
```

A seller with a low cost can imitate a seller with a higher cost. The mechanism must preserve the corresponding seller utility:

```math
U_S'(c)=-Q_S(c).
```

Participation fixes the lower bounds at the least favorable types:

```math
U_B(0)\ge 0,
\qquad
U_S(1)\ge 0.
```

These bounds propagate through the incentive constraints to every other type.

In the uniform example, each person needs expected utility of at least $1/6$. Their combined requirement is at least $1/3$.

The bicycle trade creates only $1/6$ in expected gain. A mechanism can change payments, but payments cannot create the missing resources.

## 5. Why a midpoint price does not solve the problem

A natural proposal is:

> Trade when the reported buyer value exceeds the reported seller cost. Set the price halfway between the reports.

At truthful reports, this rule is efficient and budget balanced. Both participants also receive nonnegative utility.

However, the rule fails BIC.

Suppose the seller reports truthfully. A buyer with true value $v$ reports $r$.

Trade occurs when $c\lt r$. The price is:

```math
p=\frac{c+r}{2}.
```

The buyer’s expected utility from report $r$ is:

```math
\begin{aligned}
\widetilde U_B(v,r)
&=
\int_0^r
\left(v-\frac{c+r}{2}\right)dc\\[0pt]
&=
vr-\frac{3r^2}{4}.
\end{aligned}
```

This expression reaches its maximum at:

```math
r=\frac{2v}{3}.
```

For every $v>0$, this report is below the true value.

Truthful reporting gives:

```math
\widetilde U_B(v,v)=\frac{v^2}{4}.
```

The best report gives:

```math
\widetilde U_B\!\left(v,\frac{2v}{3}\right)
=
\frac{v^2}{3}
>
\frac{v^2}{4}.
```

The buyer accepts a lower trade probability in return for a better price.

This calculation establishes an expected benefit from a false report. It therefore shows a failure of Bayesian incentive compatibility.

## 6. The general Myerson–Satterthwaite result

The uniform calculation illustrates a general result.

Suppose the seller’s cost and buyer’s value are independent:

```math
c\in[\underline c,\overline c],
\qquad
v\in[\underline v,\overline v].
```

Assume that each distribution has a positive density on its interval. Assume that the interval interiors overlap:

```math
L=\max\{\underline c,\underline v\}
\lt
H=\min\{\overline c,\overline v\}.
```

Under these assumptions, BIC, interim IR, budget balance, and ex post efficiency are incompatible. Myerson and Satterthwaite establish this result in their 1983 paper. [cs.princeton.edu](https://www.cs.princeton.edu/courses/archive/spr10/cos444/papers/myerson_satterthwaite83.pdf?utm_source=chatgpt.com#page=9)

The uniform proof extends directly.

### The general trade probabilities

Write $F_C$ and $F_V$ for the cumulative distribution functions. Efficiency gives:

```math
Q_B(v)=F_C(v),
```

```math
Q_S(c)=1-F_V(c).
```

The envelope identities become:

```math
U_B(v)
=
U_B(\underline v)
+
\int_{\underline v}^{v}F_C(t)\,dt,
```

```math
U_S(c)
=
U_S(\overline c)
+
\int_c^{\overline c}[1-F_V(t)]\,dt.
```

### The general budget calculation

Define:

```math
h(t)=F_C(t)[1-F_V(t)].
```

Independence gives:

```math
G=\mathbb E[(v-c)_+]
=
\int_{\mathbb R}h(t)\,dt.
```

One way to see this identity is to write:

```math
(v-c)_+
=
\int_{\mathbb R}\mathbf 1\{c\lt t\lt v\}\,dt.
```

Each interval between $c$ and $v$ contributes its length to the trade gain. Independence makes the probability of $c\lt t\lt v$ equal to $h(t)$.

The expected envelope utilities are:

```math
\mathbb E[U_B]
=
U_B(\underline v)
+
\int_{\underline v}^{\overline v}h(t)\,dt,
```

```math
\mathbb E[U_S]
=
U_S(\overline c)
+
\int_{\underline c}^{\overline c}h(t)\,dt.
```

The two type intervals overlap. Their union covers every point where $h(t)$ can be positive.

The sum of the utility integrals therefore counts the overlap twice. The total trade gain counts it once.

The accounting identity gives:

```math
\boxed{
\mathbb E[p_B-p_S]
=
-U_B(\underline v)
-U_S(\overline c)
-\int_L^H F_C(t)[1-F_V(t)]\,dt.
}
```

Interim IR makes both endpoint utilities nonnegative.

For every $t$ inside the overlap:

```math
F_C(t)>0,
\qquad
1-F_V(t)>0.
```

The integral is strictly positive. Therefore:

```math
\boxed{\mathbb E[p_B-p_S]\lt0.}
```

The uniform example replaces the general integral with:

```math
\int_0^1 t(1-t)\,dt=\frac16.
```

## 7. A subsidy can preserve efficient trade

The subsidy bound is exact. A simple mechanism attains it.

The mechanism trades when $v>c$. On trade, it:

- Charges the buyer $c$.
- Pays the seller $v$.

It makes no payments when trade does not occur.

Thus:

```math
q(c,v)=\mathbf 1\{v>c\},
```

```math
p_B(c,v)=cq(c,v),
\qquad
p_S(c,v)=vq(c,v).
```

### Why truthful reports work

For any fixed seller report, the buyer faces a fixed price. The buyer benefits from trade exactly when their value exceeds that price.

For any fixed buyer report, the seller faces a fixed receipt. The seller benefits from trade exactly when that receipt exceeds their cost.

A person’s own report can change whether trade occurs. It cannot improve the payment conditional on trade.

Truthful reports therefore form dominant strategies. This property implies BIC.

At truthful reports, each person receives:

```math
u_B(c,v)=u_S(c,v)=(v-c)_+.
```

The mechanism is also ex post individually rational.

### Where the extra utility comes from

When trade occurs, the mechanism pays out more than it collects:

```math
p_S-p_B=v-c.
```

For the story values $c=0.40$ and $v=0.70$, the buyer pays $0.40$. The seller receives $0.70$.

Each person gains $0.30$. An outside subsidy supplies the additional $0.30$.

The expected subsidy is:

```math
\mathbb E[p_S-p_B]
=
\mathbb E[(v-c)_+]
=
\boxed{\frac16}.
```

This construction attains the lower bound from the proof.

## 8. A fixed price can preserve the budget

A second mechanism sets a fixed price $p$. It trades only when both people accept:

```math
c\le p\le v.
```

The buyer pays $p$. The seller receives $p$.

The price does not change with either report. Each person therefore accepts exactly when trade gives nonnegative utility.

This mechanism has three useful properties:

- Dominant-strategy incentive compatibility.
- Ex post individual rationality.
- Exact budget balance.

However, it misses some beneficial trades.

For example, let $p=0.50$. If $c=0.10$ and $v=0.40$, trade creates a gain of $0.30$.

The buyer rejects the price. The beneficial trade does not occur.

### The expected gain under a fixed price

For the uniform example:

```math
\begin{aligned}
G(p)
&=
\int_0^p\int_p^1(v-c)\,dv\,dc\\[0pt]
&=
\frac{p(1-p)}{2}.
\end{aligned}
```

This expression reaches its maximum at $p=1/2$. Hence:

```math
G(1/2)=\frac18.
```

The efficient gain is $1/6$. The best fixed price therefore retains:

```math
\frac{1/8}{1/6}=\frac34
```

of the efficient expected gain.

The expected loss is:

```math
\frac16-\frac18=\frac1{24}.
```

This calculation establishes the best choice within the fixed-price family. It does not establish the best mechanism among all BIC mechanisms.

## 9. Why the timing of participation matters

The theorem requires interim IR. **Ex ante IR** requires participation only before either person learns their own type.

These conditions differ substantially.

A person can expect a positive gain before they know their type. The same person can expect a loss after they learn an unfavorable type.

The following construction shows that this distinction changes the result.

### An efficient mechanism with exact balance

For the uniform example, use efficient trade:

```math
q(c,v)=\mathbf 1\{v>c\}.
```

Use one transfer from buyer to seller:

```math
\boxed{
t(c,v)=\frac14+\frac{v^2-c^2}{2}.
}
```

The transfer occurs whether trade occurs or not. A negative transfer reverses the direction of payment.

Set:

```math
p_B(c,v)=p_S(c,v)=t(c,v).
```

This mechanism has exact budget balance at every type pair.

Its truthful interim utilities are:

```math
U_B(v)=\frac{v^2}{2}-\frac1{12},
```

```math
U_S(c)=\frac{(1-c)^2}{2}-\frac1{12}.
```

### Truthful reports remain optimal

A buyer with true value $v$ and report $r$ receives expected utility:

```math
\widetilde U_B(v,r)
=
U_B(v)-\frac{(r-v)^2}{2}.
```

A seller with true cost $c$ and report $s$ receives expected utility:

```math
\widetilde U_S(c,s)
=
U_S(c)-\frac{(s-c)^2}{2}.
```

Both squared terms are nonnegative. Truthful reports maximize both expressions. The mechanism is BIC.

Before either person knows their type:

```math
\mathbb E[U_B]=\mathbb E[U_S]=\frac1{12}>0.
```

Thus, ex ante IR holds.

But interim IR fails:

```math
U_B(0)=U_S(1)=-\frac1{12}.
```

The failure also affects intervals of types. Buyer types below $1/\sqrt6$ receive negative expected utility. Seller types above $1-1/\sqrt6$ receive negative expected utility.

Some participants therefore want to leave after they learn their types.

## 10. The precise scope of the impossibility

### Continuous overlap is a substantive assumption

The phrase “overlapping distributions” needs care. Arbitrary discrete distributions can permit all four properties.

For example, suppose both types independently take values in:

```math
\{0,1\}.
```

A fixed price of $1/2$ trades exactly when:

```math
c=0,\qquad v=1.
```

This is the only state with a strictly positive trade gain. No trade at equal values causes no efficiency loss.

The fixed-price mechanism therefore satisfies all four properties on these discrete supports.

Positive density throughout overlapping intervals prevents this construction from solving the continuous problem.

### Random payments cannot remove the deficit

The proof permits random payments and payments without trade. Expected utility and expected revenue already include these possibilities.

Efficiency fixes the interim trade probabilities. BIC then fixes the utility functions up to the constants $a$ and $b$.

Interim IR prevents either constant from being negative. The expected deficit follows.

### The proof does not depend on rare endpoint events

The uniform distribution assigns probability zero to $v=0$ and $c=1$.

The proof still works if participation holds almost everywhere. The envelope utilities are continuous. Nonnegative utility for nearby types forces nonnegative endpoint limits.

Thus, the contradiction concerns the whole distribution of types.

### The available choices

The explicit constructions show which requirement each mechanism gives up.

| Mechanism | BIC | Interim IR | Exact budget balance | Ex post efficiency |
| --- | --- | --- | --- | --- |
| Efficient trade with the subsidy | Yes | Yes | No | Yes |
| Fixed price $p=1/2$ | Yes | Yes | Yes | No |
| Efficient common-transfer rule from Section 9 | Yes | No | Yes | Yes |

For independent uniform types, the decisive restriction is:

```math
\boxed{
\mathbb E[p_B-p_S]
=
-\frac16-U_B(0)-U_S(1).
}
```

Voluntary participation makes the last two utility terms nonnegative. Efficient, truthful trade must therefore require outside money.
