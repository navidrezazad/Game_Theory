# 71. Multi-unit uniform-price auction

## Problem statement

A seller has $K$ identical units. Each bidder submits a demand schedule; the $K$ highest marginal bids win, and every winner pays the highest rejected bid. Construct a strategic-demand-reduction example and find equilibrium bids in a small instance with two bidders and two units.

## Solution

**A bidder can gain by winning fewer units.** A lower bid for an extra unit can reduce the price of units the bidder still wins. Economists call this incentive **strategic demand reduction**. [doi.org](https://doi.org/10.1093/RESTUD/RDU023?utm_source=chatgpt.com)

We will construct this result:

```math
\boxed{
v_A=(10,8),\quad v_B=(6,2),
\qquad
b_A^*=(10,0),\quad b_B^*=(6,0).
}
```

The $v$ vectors contain marginal values. The $b$ vectors contain bids.

These bids form a Nash equilibrium. Each bidder wins one unit at a price of zero. However, total value would be higher if bidder $A$ received both units.

The task is to explain why this outcome can persist.

## 1. The story: two coffee carts

A campus supplier has two identical boxes of coffee beans. Ada and Ben each operate a coffee cart. Each bidder can use two boxes.

The first box serves regular customers. The second box serves fewer extra customers. Thus, the second box has a lower value.

Their values are:

| Bidder | Value of the first box | Extra value of the second box | Total value of two boxes |
| --- | ---: | ---: | ---: |
| Ada, $A$ | \$10 | \$8 | \$18 |
| Ben, $B$ | \$6 | \$2 | \$8 |

The **marginal value** of a unit is the extra value from that unit.

For Ada, the second box adds \$8. Her total value for two boxes is therefore:

```math
V_A(2)=10+8=18.
```

For Ben:

```math
V_B(2)=6+2=8.
```

These values measure benefits before the auction payment.

We will use **net benefit** for value minus total payment:

```math
\boxed{\text{Net benefit}=\text{value received}-\text{total payment}.}
```

Each bidder wants the largest possible net benefit.

### Which allocation creates the most value?

Ada’s second value is greater than Ben’s first value:

```math
8>6.
```

Therefore, both boxes should go to Ada if the objective is maximum total value.

The possible allocations give:

| Ada’s units | Ben’s units | Total value |
| ---: | ---: | ---: |
| 2 | 0 | $10+8=18$ |
| 1 | 1 | $10+6=16$ |
| 0 | 2 | $6+2=8$ |

An **efficient allocation** is an allocation that creates the maximum total value.

Here, the efficient allocation gives both units to Ada.

## 2. State the auction rules precisely

Each bidder submits two marginal bids:

```math
b_i=(b_{i1},b_{i2}),
\qquad
b_{i1}\ge b_{i2}\ge0.
```

The first number is the bid for the first unit. The second number is the bid for an additional unit.

For example, the schedule $(10,8)$ expresses demand for two units at prices below \$8. At prices between \$8 and \$10, it expresses demand for one unit.

The seller ranks all four bids. The two highest bids win.

The third-highest bid sets the price for **each** unit.

### Assumptions for this example

- Both bidders know both value schedules.

- Both bidders submit their schedules at the same time.

- Bids can be any nonnegative amounts.

- The seller has no minimum price.

- Equal bids favor Ada.

- Each bidder maximizes value minus payment.

- We evaluate the allocation when the auction ends.

Known value schedules make this a **complete-information game**.

The rule for equal bids makes every possible bid profile well defined. Our equilibrium proof also works with any other fixed rule.

### The general payment rule

For $K$ units, order all marginal bids:

```math
\beta_{(1)}\ge \beta_{(2)}\ge \cdots.
```

The common price is:

```math
\boxed{p=\beta_{(K+1)}.}
```

If bidder $i$ wins $q_i$ units, the total payment is:

```math
T_i=q_i p.
```

With marginal values $v_{i1},v_{i2},\ldots$, net benefit is:

```math
u_i
=
\sum_{j=1}^{q_i}v_{ij}-q_i p.
```

For our two-unit auction:

```math
p=\beta_{(3)}.
```

A bidder who wins both units pays $2p$.

## 3. First, calculate the result from truthful bids

A **truthful bid** equals the marginal value of its unit.

Suppose both bidders submit truthful schedules:

```math
b_A=(10,8),
\qquad
b_B=(6,2).
```

The bids have this order:

```math
\underbrace{10_A,\ 8_A}_{\text{win}}
\quad
\underbrace{6_B,\ 2_B}_{\text{rejected}}.
```

Ada wins both units. The highest rejected bid is $6$, so:

```math
p=6.
```

Ada’s total payment is:

```math
T_A=2(6)=12.
```

Her net benefit is:

```math
u_A=10+8-12=6.
```

Ben receives no units and makes no payment:

```math
u_B=0.
```

Thus, truthful bids produce:

```math
(q_A,q_B)=(2,0),
\qquad
p=6,
\qquad
(u_A,u_B)=(6,0).
```

This allocation is efficient. We must still check whether the bids are stable.

## 4. Ada can gain by reducing demand

Keep Ben’s bids fixed:

```math
b_B=(6,2).
```

Ada changes only her second bid:

```math
(10,8)\longrightarrow(10,0).
```

The bids now have this order:

```math
\underbrace{10_A,\ 6_B}_{\text{win}}
\quad
\underbrace{2_B,\ 0_A}_{\text{rejected}}.
```

Each bidder wins one unit. The highest rejected bid is $2$:

```math
p=2.
```

Ada’s net benefit becomes:

```math
u_A=10-2=8.
```

Her net benefit has increased:

```math
8>6.
```

Therefore, the truthful bid profile is **not a Nash equilibrium**. Ada has a profitable change while Ben keeps his bids fixed.

### Why does Ada give up a box worth \$8?

Compare the changes in value and payment.

Ada gives up value of:

```math
18-10=8.
```

Her total payment falls by:

```math
12-2=10.
```

Therefore, her net benefit increases by:

```math
\underbrace{10}_{\text{payment reduction}}
-
\underbrace{8}_{\text{value lost}}
=
\boxed{2}.
```

Ada still values the second box at \$8. The lower bid changes her submitted demand.

At each positive price below \$8, truthful bids express demand for two units. Her new schedule expresses demand for only one unit.

This is strategic demand reduction.

### Ben can reduce the price further

At the current profile:

```math
b_A=(10,0),
\qquad
b_B=(6,2),
```

Ben wins one unit and pays \$2. His net benefit is:

```math
u_B=6-2=4.
```

Now keep Ada’s bids fixed. Let Ben reduce his second bid:

```math
(6,2)\longrightarrow(6,0).
```

The order becomes:

```math
\underbrace{10_A,\ 6_B}_{\text{win}}
\quad
\underbrace{0_A,\ 0_B}_{\text{rejected}}.
```

Each bidder still wins one unit. The common price falls to zero:

```math
p=0.
```

The net benefits become:

```math
u_A=10,
\qquad
u_B=6.
```

Ben gains \$2 from this change.

These comparisons explain incentives across different bid profiles. The auction itself still has one simultaneous submission stage.

### Explore the price effect

Move Ada’s second bid from \$8 to \$0. Then change Ben’s second bid from \$2 to \$0.

[![Demand reduction in a two-unit auction](docs/071_multi_unit_uniform_price_auction/preview.jpg)](https://navidrezazad.github.io/Game_Theory/071_multi_unit_uniform_price_auction/)

## 5. Prove that the final bids form a Nash equilibrium

The proposed bids are:

```math
\boxed{
b_A^*=(10,0),
\qquad
b_B^*=(6,0).
}
```

They give:

```math
(q_A^*,q_B^*)=(1,1),
\qquad
p^*=0,
\qquad
(u_A^*,u_B^*)=(10,6).
```

A **Nash equilibrium** has this property:

> No bidder can increase net benefit by changing that bidder’s own schedule, while the other schedule stays fixed.

We must check all possible changes. Each bidder can change either bid or both bids.

Every change produces zero, one, or two units. Thus, we can prove equilibrium through these three quantity cases.

### 5.1 Check every possible change by Ada

Keep Ben’s bids fixed at:

```math
b_B=(6,0).
```

Ada currently receives net benefit $10$.

**Case A: Ada wins zero units.**

Her net benefit is:

```math
u_A=0\lt 10.
```

This change cannot help.

**Case B: Ada wins one unit.**

Her value is $10$. Because bids are nonnegative, the price is nonnegative:

```math
p\ge0.
```

Therefore:

```math
u_A=10-p\le10.
```

Ada already receives the maximum possible net benefit from one unit.

**Case C: Ada wins two units.**

Both of Ben’s bids must be rejected. Those bids are $6$ and $0$.

Thus, the highest rejected bid is exactly $6$:

```math
p=6.
```

Ada must pay \$6 for each unit:

```math
u_A=18-2(6)=6\lt 10.
```

Even a very large bid cannot change this comparison.

The three cases imply:

```math
\max_{b_A}u_A\bigl(b_A,(6,0)\bigr)
=
\max\{0,10,6\}
=
10.
```

Ada’s proposed schedule already achieves this maximum.

### 5.2 Check every possible change by Ben

Keep Ada’s bids fixed at:

```math
b_A=(10,0).
```

Ben currently receives net benefit $6$.

**Case A: Ben wins zero units.**

```math
u_B=0\lt 6.
```

**Case B: Ben wins one unit.**

The price remains nonnegative:

```math
u_B=6-p\le6.
```

**Case C: Ben wins two units.**

Both of Ada’s bids must be rejected. The highest rejected bid is then $10$:

```math
p=10.
```

Ben’s total value for two units is $8$. Therefore:

```math
u_B=8-2(10)=-12\lt 6.
```

The three cases imply:

```math
\max_{b_B}u_B\bigl((10,0),b_B\bigr)
=
\max\{0,6,-12\}
=
6.
```

Ben’s proposed schedule also achieves this maximum.

### Equilibrium result

Neither bidder has a profitable change. Therefore:

```math
\boxed{\bigl((10,0),(6,0)\bigr)\text{ is a pure-strategy Nash equilibrium}.}
```

A **pure strategy** specifies definite bids, without random selection.

The proof covers changes to both bids at once. It also covers bids above marginal values and changes that create equal bids.

The equilibrium permits some changes that leave net benefit unchanged. For example, Ada can change her first bid from $10$ to $9$.

## 6. The central economic point: the second unit changes the full payment

Ada values a second unit at \$8. Ben values his first unit at \$6.

This comparison establishes that Ada should receive the unit for efficiency. However, Ada must compare \$8 with the change in her **total payment**.

At the proposed equilibrium, Ada receives one unit for free:

```math
u_A=10.
```

To obtain both units, Ada must displace Ben’s bid of $6$. That bid then sets the price for both units.

The extra value is:

```math
\Delta V_A=8.
```

The extra total payment is:

```math
\Delta T_A=2(6)-0=12.
```

Thus, the change in net benefit is:

```math
\Delta u_A=8-12=-4.
```

Ada loses \$4 if she takes the second unit.

The extra unit also increases the payment for her first unit. This price effect creates the incentive to reduce demand.

### Why the single-unit intuition fails

With one unit and one bid per bidder, a rejected bidder receives no unit.

Here, a bidder can have one accepted bid and one rejected bid. The rejected bid can set the price of that bidder’s accepted unit.

For example, suppose:

```math
b_A=(10,4),
\qquad
b_B=(6,2).
```

Ada wins one unit. Her rejected bid of $4$ sets the common price:

```math
p=4,
\qquad
u_A=10-4=6.
```

If Ada lowers her second bid to $2$, she still wins one unit. The price falls to $2$, and her net benefit increases to $8$.

A rejected bid can therefore affect money that its owner pays. This is the mechanism behind demand reduction. [users.ssc.wisc.edu](https://users.ssc.wisc.edu/~weretka/Drafts/ACPRW2014_June_p.pdf?utm_source=chatgpt.com#page=1)

## 7. Separate efficiency from seller revenue

The equilibrium gives one unit to each bidder:

```math
W_{\mathrm{eq}}=10+6=16.
```

Here, $W$ denotes total value.

The efficient allocation gives both units to Ada:

```math
W_{\mathrm{efficient}}=10+8=18.
```

The loss of total value is:

```math
\boxed{18-16=2.}
```

The second unit goes to Ben, who values it at $6$. Ada would obtain value $8$ from that unit.

### Revenue is a different calculation

Under truthful bids, seller revenue is:

```math
R_{\mathrm{truthful}}=2(6)=12.
```

At our selected equilibrium:

```math
R_{\mathrm{eq}}=2(0)=0.
```

Thus, seller revenue falls by \$12. Total value falls by \$2.

These quantities measure different effects:

| Measure | Truthful bids | Selected equilibrium |
| --- | ---: | ---: |
| Ada’s net benefit | \$6 | \$10 |
| Ben’s net benefit | \$0 | \$6 |
| Seller revenue | \$12 | \$0 |
| Total value | \$18 | \$16 |

Auction payments transfer money from bidders to the seller.

The accounting identity is:

```math
u_A+u_B+R=W.
```

For truthful bids:

```math
6+0+12=18.
```

For the selected equilibrium:

```math
10+6+0=16.
```

Both bidders gain from the change in bids. The seller loses revenue, and the allocation creates less total value.

The equilibrium follows from separate best responses. Its proof requires no agreement between Ada and Ben.

## 8. Equilibrium bids and prices need not be unique

The zero-price equilibrium is one valid answer. This instance also has positive-price equilibria.

For any $t\in[0,2]$, consider:

```math
b_A=(10,t),
\qquad
b_B=(6,t).
```

The two highest bids remain $10$ and $6$. Each bidder wins one unit, and:

```math
p=t.
```

Net benefits are:

```math
u_A=10-t,
\qquad
u_B=6-t.
```

### Why can these bids persist?

Suppose Ada lowers her second bid below $t$. Ben’s second bid remains $t$, so the price stays at least $t$ whenever Ada wins one unit.

The same argument applies to Ben.

Taking both units also fails to help:

- Ada would receive net benefit $6$, below her current benefit $10-t\ge8$.

- Ben would receive net benefit $-12$, below his current benefit $6-t\ge4$.

Receiving zero units gives zero net benefit.

Therefore:

```math
\boxed{
\bigl((10,t),(6,t)\bigr)
\text{ is a Nash equilibrium for every }t\in[0,2].
}
```

All bids in this family are at or below their corresponding marginal values.

For example:

```math
b_A=(10,1),
\qquad
b_B=(6,1)
```

is an equilibrium with price $1$.

Thus, the auction rules and values do not select one unique equilibrium price.

## 9. Derive a reusable condition for the zero-price equilibrium

Consider general marginal values:

```math
v_A=(a_1,a_2),
\qquad
v_B=(b_1,b_2),
```

where:

```math
a_1\ge a_2\ge0,
\qquad
b_1\ge b_2\ge0,
\qquad
a_1,b_1>0.
```

Consider these bids:

```math
b_A^*=(a_1,0),
\qquad
b_B^*=(b_1,0).
```

Each bidder receives one unit for free.

Ada therefore receives net benefit $a_1$. If Ada takes both units, the price becomes $b_1$.

Her net benefit from both units would be:

```math
a_1+a_2-2b_1.
```

Ada prefers to keep one free unit when:

```math
a_1\ge a_1+a_2-2b_1.
```

Cancel $a_1$:

```math
a_2\le2b_1.
```

Ben’s corresponding condition is:

```math
b_2\le2a_1.
```

Therefore:

```math
\boxed{
\bigl((a_1,0),(b_1,0)\bigr)
\text{ is a Nash equilibrium}
\iff
a_2\le2b_1
\ \text{and}\
b_2\le2a_1.
}
```

These conditions are sufficient because the three quantity cases cover every change.

They are also necessary. If a condition fails, that bidder can submit both bids above the other bidder’s first bid. The bidder then wins both units and gains net benefit.

### Apply the conditions to Ada and Ben

For Ada:

```math
8\le2(6)=12.
```

For Ben:

```math
2\le2(10)=20.
```

Both conditions hold.

The inefficient outcome is possible because:

```math
\boxed{b_1\lt a_2\le2b_1.}
```

The first inequality means Ada values the disputed unit more than Ben does.

The second inequality means Ada gains more from one free unit than from two units at price $b_1$.

Our numbers satisfy:

```math
6\lt 8\le12.
```

### A boundary check

Suppose Ben’s first value falls from $6$ to $3$.

The proposed zero-price bids would become:

```math
b_A=(10,0),
\qquad
b_B=(3,0).
```

Ada could then take both units at price $3$:

```math
u_A=18-2(3)=12.
```

This exceeds her benefit of $10$ from one free unit.

Thus, zero second bids do not always form an equilibrium. The value conditions determine whether they do.

## 10. Extend the reasoning to $K$ units

The same payment effect applies when the seller has more than two units.

Keep the other bidders’ schedules fixed. Suppose a lower bid changes a bidder’s allocation from $q$ units to $q-1$ units.

Let the price fall from $p_H$ to $p_L$.

The original net benefit is:

```math
u_H=V(q)-q p_H.
```

The new net benefit is:

```math
u_L=V(q-1)-(q-1)p_L.
```

Let $v_q$ be the marginal value of the unit given up. Then:

```math
V(q)-V(q-1)=v_q.
```

Subtract the original net benefit from the new net benefit:

```math
\begin{aligned}
u_L-u_H
&=-v_q+q p_H-(q-1)p_L\\[2mm]
&=(q-1)(p_H-p_L)-(v_q-p_H).
\end{aligned}
```

Therefore:

```math
\boxed{
\text{Demand reduction is profitable when }
(q-1)(p_H-p_L)>v_q-p_H.
}
```

The left side is the price saving on units the bidder keeps.

The right side is the net benefit of the unit the bidder gives up, at the original price.

For Ada’s first change:

```math
q=2,\qquad p_H=6,\qquad p_L=2,\qquad v_q=8.
```

Thus:

```math
u_L-u_H
=
\underbrace{1(6-2)}_{\text{saving on the retained unit}}
-
\underbrace{(8-6)}_{\text{net benefit given up}}
=
4-2
=
\boxed{2}.
```

The bidder’s decision depends on the extra value and the change in the full payment. That comparison explains both the profitable demand reduction and the equilibrium bids.
