# 75. Generalized Second-Price Ad Auction

## Problem statement

There are three advertising slots with click-through rates $\alpha_1>\alpha_2>\alpha_3$ and three advertisers with per-click values $v_1,v_2,v_3$. Advertisers submit bids; rank determines slots, and each winner pays the next bid per click. Find pure-strategy equilibria and compare them with VCG payments.

## Solution

**GSP has many pure-strategy Nash equilibria. One efficient equilibrium gives exactly the VCG payments.**

The full equilibrium set is larger. Some equilibria give lower revenue than VCG. Some assign the best slot to an advertiser with a lower value.

A more restrictive class is called **envy-free equilibria**. Within this class, the lowest payments equal the VCG payments. This distinction is central to the standard analysis of GSP. [cramton.umd.edu](https://cramton.umd.edu/market-design-papers/edelman-ostrovsky-schwarz-internet-advertising-and-generalized-second-price-auction.pdf?utm_source=chatgpt.com)

We will develop these results from a simple story.

## 1. The story and the auction rules

Three tutoring firms buy ads for the same search phrase.

- Firm A values a click at \$10.
- Firm B values a click at \$6.
- Firm C values a click at \$2.

These values measure the expected benefit before the advertising payment.

The platform has three slots:

| Slot | Click-through rate | Expected clicks per 100 page views |
|---|---:|---:|
| 1 | $0.3$ | 30 |
| 2 | $0.2$ | 20 |
| 3 | $0.1$ | 10 |

Each firm submits one bid per click. The platform assigns the slots in decreasing bid order.

The advertiser in slot 1 pays the second bid. The advertiser in slot 2 pays the third bid.

### The price for slot 3

The problem has no fourth advertiser. We therefore need a rule for the final price.

**We assume a zero reserve price.** We represent this rule with a dummy fourth bid:

```math
b_{(4)}=0.
```

Thus, the advertiser in slot 3 pays zero.

### The mathematical model

We assume:

- Values and bids are nonnegative.
- Bids can be any nonnegative real number.
- All values and click-through rates are known.
- A fixed priority rule resolves equal bids.
- Each advertiser maximizes expected value minus expected payment.

For the main derivation, assume

```math
\alpha_1>\alpha_2>\alpha_3>0.
```

The formulas also extend to $\alpha_3=0$.

If advertiser $i$ gets slot $k$ at price $p$ per click, its utility is

```math
\boxed{u_i=\alpha_k(v_i-p).}
```

There are two different payment measures:

```math
\underbrace{p}_{\text{price per click}},
\qquad
\underbrace{\alpha_kp}_{\text{expected payment per page view}}.
```

We must keep these measures separate.

For example, a price of \$2 in slot 2 gives an expected payment of

```math
0.2(2)=\$0.40
```

per page view.

## 2. A lower bid can increase utility

Suppose the three firms bid their true values:

```math
(b_A,b_B,b_C)=(10,6,2).
```

Firm A gets slot 1. It pays \$6 per click. Its utility per page view is

```math
u_A=0.3(10-6)=1.2.
```

Now suppose A lowers its bid to \$3.

The new bid order is

```math
6>3>2.
```

Firm A gets slot 2 and pays \$2 per click. Its new utility is

```math
u_A'=0.2(10-2)=1.6.
```

Therefore,

```math
1.6>1.2.
```

Firm A gets fewer clicks, but each click gives more value after payment. Its total utility increases.

Thus, truthful bids are **not generally a Nash equilibrium** in GSP. Truthful bids are also not a dominant strategy.

The payment rule alone does not remove strategic choices. An advertiser can change its bid to select a different slot and price.

## 3. All pure-strategy Nash equilibria

A **pure strategy** is one fixed bid.

A **Nash equilibrium** is a bid profile where no advertiser can increase utility through its own bid change. The other advertisers keep their bids fixed.

An alternative bid can give the same utility. Equal utility does not violate Nash equilibrium.

### 3.1 Keep advertiser values separate from bid ranks

We must not assume that the largest value submits the largest bid.

Let

```math
B_1\ge B_2\ge B_3\ge0
```

be the bids in slot order.

Let

```math
w_1,w_2,w_3
```

be the values of the advertisers in those slots.

The values $w_1,w_2,w_3$ need not decrease with rank.

Their current utilities are

```math
U_1=\alpha_1(w_1-B_2),
```

```math
U_2=\alpha_2(w_2-B_3),
```

```math
U_3=\alpha_3w_3.
```

### 3.2 The price after a move

This is the most important step.

Suppose the bids are distinct. The advertiser in slot 3 can obtain slot 2 with a bid between $B_2$ and $B_1$.

After that move, the old second bidder occupies slot 3. The moving advertiser therefore pays $B_2$ per click.

The old price in slot 2 was $B_3$.

Thus, the advertiser cannot obtain slot 2 at its old price through a unilateral bid increase.

The same rule applies to every upward move:

> An advertiser who moves up pays the bid of the advertiser displaced.

For a downward move, the advertiser pays the next bid below its new position.

### 3.3 The six equilibrium conditions

Each advertiser has two other slots to consider.

| Move | Price per click after the move | Required equilibrium condition |
|---|---:|---|
| Slot $1\to2$ | $B_3$ | $\alpha_1(w_1-B_2)\ge\alpha_2(w_1-B_3)$ |
| Slot $1\to3$ | $0$ | $\alpha_1(w_1-B_2)\ge\alpha_3w_1$ |
| Slot $2\to1$ | $B_1$ | $\alpha_2(w_2-B_3)\ge\alpha_1(w_2-B_1)$ |
| Slot $2\to3$ | $0$ | $\alpha_2(w_2-B_3)\ge\alpha_3w_2$ |
| Slot $3\to1$ | $B_1$ | $\alpha_3w_3\ge\alpha_1(w_3-B_1)$ |
| Slot $3\to2$ | $B_2$ | $\alpha_3w_3\ge\alpha_2(w_3-B_2)$ |

**These six inequalities characterize the pure-strategy Nash equilibria.**

To see sufficiency, consider any bid change. The advertiser either keeps its slot or moves to another slot.

If it keeps its slot, its price stays the same. If it moves, the table gives its new utility. The six inequalities rule out every profitable move.

The conditions also cover equal bids under the stated priority rule. Some intermediate slots can then be unavailable. Their comparison inequalities follow from an available move or from the current utility.

### 3.4 Explicit bid ranges

We can rearrange the six inequalities into bid bounds.

Define

```math
\Delta_{12}=\alpha_1-\alpha_2,\qquad
\Delta_{23}=\alpha_2-\alpha_3,\qquad
\Delta_{13}=\alpha_1-\alpha_3.
```

Together with $B_1\ge B_2\ge B_3\ge0$, the conditions become

```math
\boxed{
0\le B_3\le \frac{\Delta_{23}}{\alpha_2}w_2,
}
```

```math
\boxed{
\frac{\Delta_{23}}{\alpha_2}w_3
\le B_2
\le
\min\left\{
\frac{\Delta_{12}w_1+\alpha_2B_3}{\alpha_1},
\frac{\Delta_{13}}{\alpha_1}w_1
\right\},
}
```

and

```math
\boxed{
B_1\ge
\max\left\{
\frac{\Delta_{12}w_2+\alpha_2B_3}{\alpha_1},
\frac{\Delta_{13}}{\alpha_1}w_3
\right\}.
}
```

These bounds provide a direct method to find every equilibrium:

1. Choose an ordering of the three advertisers.
2. Put their values into $(w_1,w_2,w_3)$.
3. Choose bids that satisfy the bounds and the bid order.
4. Repeat for the other advertiser orderings.

If a required interval is empty, that ordering cannot support an equilibrium.

The upper bounds prevent profitable moves down. The lower bounds prevent profitable moves up.

The top bid has no upper bound in this model. It does not enter any current payment. A sufficiently large top bid prevents profitable moves into slot 1.

If an additional rule prohibits bids above values, also impose

```math
B_k\le w_k.
```

The examples below satisfy this additional restriction.

## 4. The efficient allocation and VCG payments

We now relabel advertisers by value:

```math
v_1\ge v_2\ge v_3\ge0.
```

An **efficient allocation** maximizes the total expected value of clicks. This total is called welfare:

```math
W=\sum_{k=1}^{3}\alpha_kv_{\text{advertiser in slot }k}.
```

Payments transfer money from advertisers to the platform. They do not reduce this total value.

### 4.1 Why larger values belong in higher slots

Suppose $v_i\ge v_j$, but advertiser $i$ occupies the lower slot $s$. Advertiser $j$ occupies the higher slot $r$.

Exchanging their slots changes welfare by

```math
\begin{aligned}
&\left(\alpha_rv_i+\alpha_sv_j\right)
-\left(\alpha_rv_j+\alpha_sv_i\right)\\[0pt]
&\qquad=(\alpha_r-\alpha_s)(v_i-v_j)\ge0.
\end{aligned}
```

Thus, an efficient allocation puts advertiser $i$ in slot $i$, after the value ordering.

For our firms, the efficient order is A, B, C. Welfare is

```math
W^*=0.3(10)+0.2(6)+0.1(2)=4.4.
```

### 4.2 The VCG payment rule

VCG charges each advertiser for the value that its presence removes from the other advertisers.

More precisely,

```math
\boxed{
P_i^{VCG}
=
\text{maximum value for others without }i
-
\text{value for others with }i.
}
```

Here, $P_i^{VCG}$ is an expected payment per page view. This is the externality payment rule used by VCG. [cramton.umd.edu](https://cramton.umd.edu/market-design-papers/edelman-ostrovsky-schwarz-internet-advertising-and-generalized-second-price-auction.pdf?utm_source=chatgpt.com)

#### Advertiser 1

With advertiser 1 present, the other advertisers get value

```math
\alpha_2v_2+\alpha_3v_3.
```

Without advertiser 1, both move up. Their value becomes

```math
\alpha_1v_2+\alpha_2v_3.
```

Therefore,

```math
\begin{aligned}
P_1^{VCG}
&=(\alpha_1v_2+\alpha_2v_3)
-(\alpha_2v_2+\alpha_3v_3)\\[0pt]
&=\boxed{\Delta_{12}v_2+\Delta_{23}v_3}.
\end{aligned}
```

Advertiser 1 removes some clicks from advertiser 2. It also removes some clicks from advertiser 3.

#### Advertiser 2

Without advertiser 2, advertiser 1 stays in slot 1. Advertiser 3 moves from slot 3 to slot 2.

Thus,

```math
\boxed{P_2^{VCG}=\Delta_{23}v_3}.
```

#### Advertiser 3

Without advertiser 3, the other advertisers keep their slots.

Thus,

```math
\boxed{P_3^{VCG}=0}.
```

### 4.3 Expected payments and prices per click

Divide each positive-slot expected payment by its click-through rate:

| Advertiser | Expected VCG payment per page view | Equivalent price per click |
|---|---|---|
| 1 | $\Delta_{12}v_2+\Delta_{23}v_3$ | $\displaystyle p_1^{VCG}=\frac{\Delta_{12}v_2+\Delta_{23}v_3}{\alpha_1}$ |
| 2 | $\Delta_{23}v_3$ | $\displaystyle p_2^{VCG}=\frac{\Delta_{23}v_3}{\alpha_2}$ |
| 3 | $0$ | $p_3^{VCG}=0$ |

The platform’s expected VCG revenue is

```math
\boxed{
R^{VCG}
=\Delta_{12}v_2+2\Delta_{23}v_3.
}
```

The value $v_1$ does not appear in these payments. Advertiser 1’s payment depends on its effect on others.

### 4.4 The story in numbers

Over 100 page views, A’s presence removes ten expected clicks from B. It also removes ten expected clicks from C.

The removed value is

```math
10(6)+10(2)=\$80.
```

B’s presence removes ten expected clicks from C. The removed value is

```math
10(2)=\$20.
```

C removes no clicks from another advertiser.

Therefore, the expected VCG payments per page view are

```math
(P_1^{VCG},P_2^{VCG},P_3^{VCG})=(0.8,0.2,0).
```

The equivalent prices per click are

```math
\boxed{
(p_1^{VCG},p_2^{VCG},p_3^{VCG})
=
\left(\frac83,1,0\right).
}
```

The platform receives \$1 per page view in expectation.

## 5. Envy-free equilibria

The VCG comparison becomes precise when we add an equilibrium restriction.

An outcome is **envy-free** if no advertiser prefers another slot at that slot’s current price.

Let $p_k$ be the current price per click in slot $k$. Envy-freeness requires

```math
\boxed{
\alpha_i(v_i-p_i)\ge\alpha_j(v_i-p_j)
\quad\text{for every }i,j.
}
```

This condition differs from the Nash condition.

Nash equilibrium compares utilities after an actual bid change. Envy-freeness compares slots at their current prices.

An upward bid change can increase the target slot’s price. Thus, envy-freeness imposes a stronger condition.

In this model, adjacent comparisons suffice. The resulting class is called locally envy-free equilibrium, or symmetric Nash equilibrium in Varian’s analysis. [di.ens.fr](https://www.di.ens.fr/~lelarge/soc/varian1.pdf?utm_source=chatgpt.com)

### 5.1 Why envy-free allocations are efficient

Consider two slots, $r\lt s$, with assigned values $w_r,w_s$. Let their expected payments be $P_r,P_s$.

The two no-envy inequalities are

```math
\alpha_rw_r-P_r\ge\alpha_sw_r-P_s
```

and

```math
\alpha_sw_s-P_s\ge\alpha_rw_s-P_r.
```

Add them:

```math
(\alpha_r-\alpha_s)(w_r-w_s)\ge0.
```

Since $\alpha_r>\alpha_s$,

```math
w_r\ge w_s.
```

Thus, envy-freeness requires the values to decrease with slot rank. The allocation is efficient.

### 5.2 The exact envy-free payment bounds

Use the efficient order $v_1\ge v_2\ge v_3$.

Under GSP,

```math
p_1=b_2,\qquad p_2=b_3,\qquad p_3=0.
```

Define the expected payments

```math
P_1=\alpha_1b_2,\qquad
P_2=\alpha_2b_3,\qquad
P_3=0.
```

First, compare slots 2 and 3.

Advertiser 2 must prefer slot 2:

```math
\alpha_2v_2-P_2\ge\alpha_3v_2.
```

Therefore,

```math
P_2\le\Delta_{23}v_2.
```

Advertiser 3 must prefer slot 3:

```math
\alpha_3v_3\ge\alpha_2v_3-P_2.
```

Therefore,

```math
P_2\ge\Delta_{23}v_3.
```

Together,

```math
\boxed{
\Delta_{23}v_3
\le P_2
\le\Delta_{23}v_2.
}
```

Now compare slots 1 and 2.

Advertiser 1 must prefer slot 1:

```math
\alpha_1v_1-P_1\ge\alpha_2v_1-P_2.
```

Advertiser 2 must prefer slot 2:

```math
\alpha_2v_2-P_2\ge\alpha_1v_2-P_1.
```

Together,

```math
\boxed{
\Delta_{12}v_2
\le P_1-P_2
\le\Delta_{12}v_1.
}
```

These two payment bands have a simple meaning.

The extra payment for a higher slot must satisfy two limits. It must be small enough for the advertiser above. It must be large enough to prevent envy from below.

### 5.3 Why these comparisons are sufficient

The only remaining comparison is between slots 1 and 3.

Add the lower payment bounds:

```math
P_1\ge\Delta_{12}v_2+\Delta_{23}v_3
\ge(\alpha_1-\alpha_3)v_3.
```

This prevents advertiser 3 from preferring slot 1.

Add the upper bounds:

```math
P_1\le\Delta_{12}v_1+\Delta_{23}v_2
\le(\alpha_1-\alpha_3)v_1.
```

This prevents advertiser 1 from preferring slot 3.

Thus, all slot comparisons hold.

These conditions also imply Nash equilibrium. Downward moves use the current lower-slot prices. Upward moves cost at least the current higher-slot prices.

### 5.4 The revenue comparison with VCG

The lower bounds imply

```math
P_2\ge\Delta_{23}v_3=P_2^{VCG}
```

and

```math
P_1
\ge P_2+\Delta_{12}v_2
\ge\Delta_{23}v_3+\Delta_{12}v_2
=P_1^{VCG}.
```

Therefore,

```math
\boxed{
P_i^{GSP}\ge P_i^{VCG}
\quad\text{within the envy-free equilibrium class}.
}
```

It follows that

```math
\boxed{R^{GSP}\ge R^{VCG}}
```

within that class.

**This lower bound does not apply to all Nash equilibria.**

## 6. A GSP equilibrium with exactly the VCG payments

Choose both lower endpoints of the envy-free payment bands:

```math
P_2^*=\Delta_{23}v_3,
```

```math
P_1^*-P_2^*=\Delta_{12}v_2.
```

Since GSP charges the next bid, use

```math
\boxed{
\begin{aligned}
b_1^*&=v_1,\\[2pt]
b_2^*&=
\frac{(\alpha_1-\alpha_2)v_2+(\alpha_2-\alpha_3)v_3}{\alpha_1},\\[4pt]
b_3^*&=
\frac{(\alpha_2-\alpha_3)v_3}{\alpha_2}.
\end{aligned}
}
```

These bids produce

```math
p_1^{GSP}=b_2^*=p_1^{VCG},
```

```math
p_2^{GSP}=b_3^*=p_2^{VCG},
```

```math
p_3^{GSP}=0=p_3^{VCG}.
```

This is the standard GSP equilibrium with the VCG allocation and payments. [cramton.umd.edu](https://cramton.umd.edu/market-design-papers/edelman-ostrovsky-schwarz-internet-advertising-and-generalized-second-price-auction.pdf?utm_source=chatgpt.com)

### 6.1 The bids have the correct order

First,

```math
0\le b_3^*
=\left(1-\frac{\alpha_3}{\alpha_2}\right)v_3
\le v_3\le v_2.
```

Next,

```math
b_2^*
=
\frac{\alpha_1-\alpha_2}{\alpha_1}v_2
+
\frac{\alpha_2}{\alpha_1}b_3^*.
```

The two weights are nonnegative and sum to one. Therefore, $b_2^\ast$ lies between $b_3^\ast$ and $v_2$:

```math
b_3^*\le b_2^*\le v_2\le v_1=b_1^*.
```

Thus, the bids give the efficient order.

They also satisfy

```math
b_i^*\le v_i
```

for every advertiser.

### 6.2 The reason for the formulas

At these prices,

```math
\alpha_3v_3
=
\alpha_2(v_3-b_3^*).
```

Advertiser 3 is indifferent between its own slot and slot 2 at slot 2’s current price.

Also,

```math
\alpha_2(v_2-b_3^*)
=
\alpha_1(v_2-b_2^*).
```

Advertiser 2 is indifferent between its own slot and slot 1 at slot 1’s current price.

These are comparisons at current slot prices. An actual upward bid change can require a higher price.

### 6.3 The numerical equilibrium

For the tutoring firms,

```math
\boxed{
(b_A^*,b_B^*,b_C^*)
=
\left(10,\frac83,1\right).
}
```

The utilities are

```math
u_A=0.3\left(10-\frac83\right)=2.2,
```

```math
u_B=0.2(6-1)=1,
```

```math
u_C=0.1(2)=0.2.
```

Revenue is

```math
R=0.3\left(\frac83\right)+0.2(1)=1.
```

The bids differ from the values. The payments equal the VCG payments.

## 7. Other equilibria give different outcomes

We retain

```math
\alpha=(0.3,0.2,0.1),
\qquad
v=(10,6,2).
```

### 7.1 An envy-free equilibrium with higher payments

Consider

```math
(b_A,b_B,b_C)=(10,4,2).
```

The expected payments are

```math
P_1=0.3(4)=1.2,
\qquad
P_2=0.2(2)=0.4.
```

The lower-slot payment satisfies

```math
0.2\le0.4\le0.6.
```

The payment difference satisfies

```math
0.6\le1.2-0.4=0.8\le1.
```

Thus, both envy-free payment bands hold.

Revenue is

```math
R=1.2+0.4=1.6>1=R^{VCG}.
```

Therefore, envy-free GSP payments need not equal VCG payments. VCG gives the minimum payments within this class.

### 7.2 An efficient Nash equilibrium with lower revenue than VCG

Now consider

```math
(b_A,b_B,b_C)=(10,1,0.5).
```

The allocation remains efficient.

The utilities are

```math
(u_A,u_B,u_C)=(2.7,1.1,0.2).
```

Every possible slot change gives the following utility:

| Firm | Current utility | Utility in first alternative slot | Utility in second alternative slot |
|---|---:|---:|---:|
| A | $2.7$ | Slot 2: $0.2(10-0.5)=1.9$ | Slot 3: $0.1(10)=1$ |
| B | $1.1$ | Slot 1: $0.3(6-10)=-1.2$ | Slot 3: $0.1(6)=0.6$ |
| C | $0.2$ | Slot 1: $0.3(2-10)=-2.4$ | Slot 2: $0.2(2-1)=0.2$ |

No firm can increase its utility. Thus, this is a Nash equilibrium.

Revenue is

```math
\boxed{
R=0.3(1)+0.2(0.5)=0.4\lt 1=R^{VCG}.
}
```

The outcome is not envy-free.

Firm C would prefer slot 2 at its current price of $0.5$:

```math
0.2(2-0.5)=0.3>0.2.
```

But an actual move to slot 2 requires C to pay $1$:

```math
0.2(2-1)=0.2.
```

This example shows exactly why Nash equilibrium permits lower payments.

### 7.3 An inefficient Nash equilibrium

Consider bids by advertiser identity:

```math
(b_A,b_B,b_C)=(2,6,0.5).
```

The slot order is now

```math
B,\ A,\ C.
```

The firm with value $6$ gets slot 1. The firm with value $10$ gets slot 2.

The utilities after possible moves are:

| Firm and current slot | Current utility | Utility in first alternative slot | Utility in second alternative slot |
|---|---:|---:|---:|
| B in slot 1 | $0.3(6-2)=1.2$ | Slot 2: $0.2(6-0.5)=1.1$ | Slot 3: $0.1(6)=0.6$ |
| A in slot 2 | $0.2(10-0.5)=1.9$ | Slot 1: $0.3(10-6)=1.2$ | Slot 3: $0.1(10)=1$ |
| C in slot 3 | $0.1(2)=0.2$ | Slot 1: $0.3(2-6)=-1.2$ | Slot 2: $0.2(2-2)=0$ |

Every move gives less utility. Thus, this is also a Nash equilibrium.

Its welfare is

```math
W=0.3(6)+0.2(10)+0.1(2)=4.0.
```

The efficient welfare is $4.4$. Therefore, this equilibrium is inefficient.

Every firm bids at or below its value. A prohibition on bids above values does not eliminate this example.

## 8. The comparison with VCG

The numerical outcomes make the distinctions visible.

All bids in this table use advertiser order A, B, C.

| GSP bids | Slot order | Nash equilibrium? | Envy-free? | Revenue per page view | Welfare per page view |
|---|---|---|---|---:|---:|
| $(10,6,2)$ | A, B, C | No | No | $2.2$ | $4.4$ |
| $(10,\frac83,1)$ | A, B, C | Yes | Yes | $1.0$ | $4.4$ |
| $(10,4,2)$ | A, B, C | Yes | Yes | $1.6$ | $4.4$ |
| $(10,1,0.5)$ | A, B, C | Yes | No | $0.4$ | $4.4$ |
| $(2,6,0.5)$ | B, A, C | Yes | No | $0.7$ | $4.0$ |

The first row has high revenue, but the bids are not stable. Firm A can increase its utility through a lower bid.

The second row reproduces truthful VCG. The remaining rows show that GSP equilibrium alone does not select that outcome.

### The incentive guarantee also differs

In VCG, truthful reporting is a dominant strategy. It gives at least as much utility as any other report for each fixed set of rival reports.

GSP gives a weaker guarantee. The displayed equilibrium bids are best responses to the particular bids of the other advertisers.

The distinction follows from the VCG utility formula. Fix the rival reports $\hat v_{-i}$. Let $s_j$ denote advertiser $j$’s assigned slot.

Then

```math
U_i^{VCG}
=
v_i\alpha_{s_i}
+
\sum_{j\ne i}\hat v_j\alpha_{s_j}
-
H_i(\hat v_{-i}),
```

where $H_i(\hat v_{-i})$ is the maximum reported value for the others without advertiser $i$.

The final term does not depend on advertiser $i$’s report. A truthful report makes the allocation rule maximize the preceding terms. Thus, another report cannot give greater utility.

For the stated problem, the precise results are:

- **All pure GSP equilibria** satisfy the six slot-change inequalities.
- **Envy-free GSP equilibria** are efficient and have payments at least as large as VCG payments.
- **The minimum-payment envy-free equilibrium** uses the displayed bids $b_1^\ast,b_2^\ast,b_3^\ast$ and reproduces VCG.
- **Truthful VCG** obtains its outcome through dominant strategies. GSP obtains the same outcome only at particular equilibrium bids.
