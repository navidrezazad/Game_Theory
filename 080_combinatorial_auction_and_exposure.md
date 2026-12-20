# 80. Combinatorial Auction and Exposure

## Problem statement

Two complementary items $`A,B`$ are sold. Bidder 1 values only the bundle $`\{A,B\}`$ at $`10`$ and values either item alone at $`0`$. Bidders 2 and 3 value only $`A`$ and $`B`$, respectively. Compare separate first-price auctions with a package-bidding mechanism, and formulate equilibrium or strategic-exposure issues.

## Solution

**Separate first-price auctions can leave bidder 1 with one paid item that has no value.** A conditional package bid removes this risk. The payment rule then determines whether truthful bidding is optimal.

The problem does not give numerical values for bidders 2 and 3. Write their values as $`x`$ and $`y`$. The efficient allocation depends on whether $`x+y`$ exceeds $`10`$.

## 1. The story: two parts for one job

A repair shop needs two parts for a job. Item $`A`$ is a motor. Item $`B`$ is its controller.

Bidder 1 operates the shop. The job gives value $`10`$ if the shop gets both parts. Either part alone gives value $`0`$.

The other bidders have different needs. Bidder 2 already has a controller and needs only the motor. Bidder 3 already has a motor and needs only the controller.

Bidder 1 therefore faces a clear problem:

> “I can use both parts together. If I buy only one part, I pay for something that cannot complete my job.”

The auction format determines whether bidder 1 can make one purchase conditional on the other purchase.

## 2. The model and the efficient allocation

### Values

The values are as follows.

| Bidder | No items | Only $`A`$ | Only $`B`$ | Both $`A,B`$ |
|---|---:|---:|---:|---:|
| 1 | $`0`$ | $`0`$ | $`0`$ | $`10`$ |
| 2 | $`0`$ | $`x`$ | $`0`$ | $`x`$ |
| 3 | $`0`$ | $`0`$ | $`y`$ | $`y`$ |

Here, $`x,y\geq 0`$. An extra unwanted item does not change a bidder’s value.

The analysis uses these assumptions:

- The separate auctions occur at the same time.
- Bidder 2 bids only for $`A`$.
- Bidder 3 bids only for $`B`$.
- All bids are nonnegative.
- Winners must complete their purchases.
- There are no reserve prices, budget limits, or resale opportunities.

A bidder’s **utility** is its value minus its payment:

```math
u_i=v_i(S_i)-P_i.
```

Here, $`S_i`$ is the set of items that bidder $`i`$ receives. The amount $`P_i`$ is its total payment.

For decisions under uncertainty, each bidder maximizes expected utility.

### Why the items are complementary

The items are **complements** for bidder 1 because their joint value exceeds their separate values:

```math
v_1(\{A,B\})
>
v_1(\{A\})+v_1(\{B\}).
```

In this problem,

```math
10>0+0.
```

There is no basis for assigning value $`5`$ to each item. Bidder 1’s additional value for $`A`$ depends on whether it has $`B`$:

```math
\begin{aligned}
v_1(\{A\})-v_1(\varnothing)&=0,\\[0pt]
v_1(\{A,B\})-v_1(\{B\})&=10.
\end{aligned}
```

The same relation applies to $`B`$.

This dependence makes the two bidding decisions inseparable.

### The efficient allocation

An **efficient allocation** maximizes total value.

Two allocations determine the maximum.

| Allocation | Total value |
|---|---:|
| Give both items to bidder 1 | $`10`$ |
| Give $`A`$ to bidder 2 and $`B`$ to bidder 3 | $`x+y`$ |

Therefore,

```math
\boxed{W^*=\max\{10,x+y\}.}
```

The allocation rule for efficiency is:

```math
\boxed{
\begin{cases}
\text{Give both items to bidder 1},&10>x+y,\\[2mm]
\text{Give \(A\) to bidder 2 and \(B\) to bidder 3},&10\lt x+y,\\[2mm]
\text{Either allocation is efficient},&10=x+y.
\end{cases}}
```

Payments transfer money from buyers to the seller. With no seller cost, these transfers do not change total value.

Thus, efficiency concerns who receives the items. Seller revenue concerns how much the winners pay.

## 3. Separate first-price auctions

### The auction rules

Bidder 1 submits two bids:

```math
b_A\quad\text{for }A,
\qquad
b_B\quad\text{for }B.
```

Bidder 2 submits bid $`c`$ for $`A`$. Bidder 3 submits bid $`d`$ for $`B`$.

The highest bid wins each item. Each winner pays its own bid. A specified rule resolves equal bids.

Bidder 1 cannot make its bid for $`A`$ conditional on winning $`B`$.

### Bidder 1’s possible outcomes

| Items received by bidder 1 | Value | Payment | Utility |
|---|---:|---:|---:|
| Both $`A,B`$ | $`10`$ | $`b_A+b_B`$ | $`10-b_A-b_B`$ |
| Only $`A`$ | $`0`$ | $`b_A`$ | $`-b_A`$ |
| Only $`B`$ | $`0`$ | $`b_B`$ | $`-b_B`$ |
| Neither item | $`0`$ | $`0`$ | $`0`$ |

The second and third rows show the **exposure problem**. The bidder risks paying for an incomplete set of complementary items. This is a standard concern in auctions that sell complementary items separately. [theory.stanford.edu](https://theory.stanford.edu/~tim/f13/l/l8.pdf?utm_source=chatgpt.com)

A limit on total bids does not remove this problem:

```math
b_A+b_B\leq 10.
```

This inequality prevents a loss when bidder 1 wins both items. It does not prevent a loss when bidder 1 wins only one item.

### A numerical exposure example

For this example,

```math
x=3,\qquad y=5.
```

The efficient allocation gives both items to bidder 1 because

```math
10>3+5=8.
```

Now take the following illustrative bids.

| Item | Bidder 1’s bid | Other bidder’s bid | Winner |
|---|---:|---:|---|
| $`A`$ | $`4`$ | Bidder 2 bids $`3`$ | Bidder 1 |
| $`B`$ | $`4`$ | Bidder 3 bids $`5`$ | Bidder 3 |

Bidder 1 wins only $`A`$. It pays $`4`$ and receives value $`0`$:

```math
\boxed{u_1=0-4=-4.}
```

Its total submitted bids were only $`8`$. Nevertheless, it loses money.

These bids also produce an inefficient allocation:

```math
W=v_1(\{A\})+v_3(\{B\})=0+5=5.
```

The maximum possible value is $`10`$.

This example shows a possible auction outcome. It does not establish a Nash equilibrium. An equilibrium analysis must check whether any bidder can improve its result by changing its bids.

### The strategic choice

A higher bid for $`A`$ can help bidder 1 obtain the bundle. It also increases the payment if bidder 1 receives $`A`$ alone.

A lower bid reduces that possible payment. It can also reduce the chance of completing the bundle.

Bidder 1 must therefore choose its bids together.

## 4. A rigorous formulation under uncertainty

Let $`W_A`$ be the event that bidder 1 wins $`A`$. Let $`W_B`$ be the event that it wins $`B`$.

Its expected utility is

```math
\boxed{
U_1(b_A,b_B)
=
10\Pr(W_A\cap W_B)
-b_A\Pr(W_A)
-b_B\Pr(W_B).
}
```

The value term requires both wins. Each payment term requires only its own item win.

The same expression can show the exposure losses directly:

```math
\begin{aligned}
U_1(b_A,b_B)
={}&(10-b_A-b_B)\Pr(\text{both})\\[0pt]
&-b_A\Pr(\text{only }A)\\[0pt]
&-b_B\Pr(\text{only }B).
\end{aligned}
```

The last two terms can reduce expected utility even when the bundle would give a positive gain.

Thus, exposure matters even for a bidder that maximizes expected monetary gain. It does not require an additional dislike of risk.

### Independent competing bids

For a more specific formulation, let the competing bids be random variables $`C`$ and $`D`$.

For this calculation, their distributions are continuous. Equal bids therefore have probability zero.

Define

```math
F_A(t)=\Pr(C\lt t),
\qquad
F_B(t)=\Pr(D\lt t).
```

If $`C`$ and $`D`$ are independent, then

```math
\boxed{
U_1(b_A,b_B)
=
10F_A(b_A)F_B(b_B)
-b_AF_A(b_A)
-b_BF_B(b_B).
}
```

The product $`F_A(b_A)F_B(b_B)`$ connects the two auctions. The benefit from winning one item depends on the probability of winning the other item.

For fixed $`b_B`$, the expression becomes

```math
U_1
=
F_A(b_A)\bigl[10F_B(b_B)-b_A\bigr]
-b_BF_B(b_B).
```

This form gives a useful interpretation. The benefit attached to an $`A`$-win depends on $`10F_B(b_B)`$, the bundle value multiplied by the other win probability.

It is not a fixed standalone value of $`5`$.

### Equilibrium conditions

Bidder 1’s best response must satisfy

```math
(b_A^*,b_B^*)
\in
\mathop{\mathrm{arg\,max}}\limits_{b_A,b_B\geq 0}
U_1(b_A,b_B).
```

The other bidders also need best responses. Their expected utilities have the forms

```math
U_2(c)=(x-c)\Pr(c\text{ wins }A),
```

and

```math
U_3(d)=(y-d)\Pr(d\text{ wins }B).
```

An equilibrium requires these choices to be consistent with each other.

With unknown values, a Bayesian equilibrium also requires beliefs about those values. The problem supplies neither these beliefs nor their probability distributions.

Therefore, the stated information does not determine one numerical Bayesian equilibrium.

## 5. Exposure does not imply inevitable equilibrium failure

A **Nash equilibrium** permits no profitable change by one bidder while the other bidders keep their strategies fixed.

Bidder 1 can change both of its bids in such a deviation.

A **pure equilibrium** uses fixed bids. A mixed strategy instead uses random bids.

### An efficient pure equilibrium

Return to

```math
x=3,\qquad y=5.
```

For this example, all bidders know all values. Equal bids favor bidder 1 in both auctions.

The following bids form a pure Nash equilibrium:

```math
\boxed{
(b_A,b_B)=(3,5),
\qquad c=3,
\qquad d=5.
}
```

Bidder 1 wins both items. Its utility is

```math
u_1=10-3-5=2.
```

Each bidder’s possible changes explain the equilibrium.

- **Bidder 2:** Winning $`A`$ requires a bid above $`3`$. Its value is $`3`$, so such a win gives negative utility.
- **Bidder 3:** Winning $`B`$ requires a bid above $`5`$. Its value is $`5`$, so such a win gives negative utility.
- **Bidder 1:** Keeping both items requires bids of at least $`3`$ and $`5`$. The current total payment is therefore the smallest possible payment for both.

Bidder 1 also cannot gain by abandoning the bundle. Receiving neither item gives utility $`0`$. Receiving one item gives utility at most $`0`$.

Thus, no bidder has a profitable deviation.

This equilibrium achieves total value $`10`$, which is efficient.

### A stronger result for this small model

The following result holds under complete information, positive $`x,y`$, continuous bids, and deterministic rules for equal bids:

> **Every pure Nash equilibrium of these separate auctions is efficient, if such an equilibrium exists.**

The proof has three parts.

**First, bidder 1 cannot receive exactly one item in equilibrium.**

If it pays a positive amount, it loses money. Nonparticipation gives utility $`0`$.

If it pays zero, the corresponding local bidder can win with a small positive bid. That bidder has a positive value and can gain.

Thus, bidder 1 receives either both items or neither item.

**Second, suppose bidder 1 receives both items.**

Let its payments be $`p_A`$ and $`p_B`$.

The local bidders must have no profitable winning deviation. Therefore,

```math
p_A\geq x,
\qquad
p_B\geq y.
```

Bidder 1 must also prefer participation to receiving utility $`0`$:

```math
p_A+p_B\leq 10.
```

Together, these conditions imply

```math
x+y\leq p_A+p_B\leq 10.
```

Giving both items to bidder 1 is therefore efficient.

**Third, suppose bidders 2 and 3 receive their desired items.**

Their participation conditions give

```math
p_A\leq x,
\qquad
p_B\leq y.
```

If $`p_A+p_B\lt10`$, bidder 1 can bid slightly more for each item. It then wins both and earns positive utility.

Equilibrium therefore requires

```math
p_A+p_B\geq 10.
```

Hence,

```math
x+y\geq p_A+p_B\geq 10.
```

Giving the items to the local bidders is therefore efficient.

This result does not guarantee existence under every rule for equal bids. Those rules can affect pure equilibrium existence with continuous bids.

It also does not remove the exposure risk under uncertain competing bids.

## 6. A first-price package mechanism

### The package bid

A package mechanism allows bidder 1 to submit one conditional bid:

> “I offer $`q`$ for both items. I pay only if I receive both items.”

The auctioneer must accept or reject the complete package. It cannot accept only the $`A`$ part of this bid.

Bidders 2 and 3 submit bids $`c`$ and $`d`$ for their individual items.

### The allocation rule

The auctioneer compares

```math
q
\quad\text{with}\quad
c+d.
```

The single-item bids can both succeed because they request different items.

| Bid comparison | Allocation |
|---|---|
| $`q>c+d`$ | Give both items to bidder 1 |
| $`q\lt c+d`$ | Give $`A`$ to bidder 2 and $`B`$ to bidder 3 |
| $`q=c+d`$ | Apply the specified equality rule |

This rule chooses the feasible allocation with the largest total submitted bid.

### The payment rule

In a **first-price package auction**, each winner pays its accepted bid.

Bidder 1’s utility becomes

```math
\boxed{
u_1=
\begin{cases}
10-q,&\text{if the package wins},\\[1mm]
0,&\text{if the package loses}.
\end{cases}}
```

There is no outcome in which bidder 1 pays for one item alone.

Therefore,

```math
q\leq 10
\quad\Longrightarrow\quad
u_1\geq 0
```

for every possible set of competing bids.

This is stronger protection than the condition $`b_A+b_B\leq 10`$ in separate auctions.

### Strategic bidding remains

Package bidding does not make a first-price bid of $`10`$ optimal.

For example, the other bids can be

```math
c=3,\qquad d=5.
```

A package bid of $`10`$ wins and gives utility

```math
10-10=0.
```

A package bid of $`9`$ also wins and gives utility

```math
10-9=1.
```

Thus, reporting the full value is not a dominant strategy in this first-price mechanism.

With uncertain competing bids, define

```math
H(q)=\Pr(\text{the package wins with bid }q).
```

Expected utility is

```math
\boxed{U_1^{\mathrm{package}}(q)=(10-q)H(q).}
```

Bidder 1 must balance a higher winning probability against a higher payment. The mechanism removes exposure while retaining this first-price bidding problem.

### A shared threshold for the local bidders

The local bidders must jointly satisfy

```math
c+d>q
```

to defeat a package bid, apart from equality rules.

For fixed $`q`$ and $`d`$, bidder 2 needs

```math
c>q-d.
```

A higher bid from bidder 3 reduces the amount that bidder 2 must contribute.

This creates a shared bidding threshold. In mechanisms with repeated bidding rounds, each local bidder can prefer that the other bidder supplies more of the required total.

This observation identifies a coordination issue. It does not establish an inefficient pure equilibrium in the static game.

## 7. A package mechanism with truthful bidding: VCG

A payment rule can give package bidding a stronger incentive property.

The **Vickrey–Clarke–Groves mechanism**, or **VCG**, selects the allocation with the largest reported total value. It charges each winner for the value that its participation displaces from other bidders. [theory.stanford.edu](https://theory.stanford.edu/~tim/f13/l/l7.pdf?utm_source=chatgpt.com)

The allocation still compares

```math
q\quad\text{with}\quad c+d.
```

The payments differ from first-price payments.

### VCG payments from reported values

| Winner | Items received | VCG payment |
|---|---|---:|
| Bidder 1 | Both $`A,B`$ | $`c+d`$ |
| Bidder 2 | $`A`$ | $`\max\{0,q-d\}`$ |
| Bidder 3 | $`B`$ | $`\max\{0,q-c\}`$ |

Each losing bidder pays zero.

These amounts are **critical prices**. They mark the thresholds at which the corresponding bidders can win.

For fixed reports from the other bidders, each bidder’s critical price is independent of its own report.

### Why truthful reporting works

A bidder prefers to win when its value exceeds its critical price. It prefers to lose when its value is below that price.

At equality, either outcome gives utility zero.

A truthful report makes these choices correctly. A different report cannot produce a better choice at the same critical price.

Thus, truthful reporting is a **weakly dominant strategy**. No alternative report gives higher utility for any fixed reports from the other bidders.

The truthful reports are

```math
q=10,\qquad c=x,\qquad d=y.
```

They form a dominant-strategy equilibrium. The resulting allocation achieves

```math
W^*=\max\{10,x+y\}.
```

### Case 1: bidder 1 receives the bundle

When

```math
10>x+y,
```

bidder 1 wins both items.

Without bidder 1, the best allocation gives value $`x+y`$ to the other bidders. With bidder 1 receiving both items, those bidders receive value zero.

Therefore,

```math
\boxed{P_1=x+y.}
```

Bidder 1’s utility is

```math
\boxed{u_1=10-x-y.}
```

For $`x=3`$ and $`y=5`$,

```math
P_1=8,
\qquad
u_1=2.
```

Bidder 1 reports its bundle value of $`10`$. It pays $`8`$.

The report and the payment serve different functions.

### Case 2: bidders 2 and 3 receive their items

When

```math
x+y>10,
```

the efficient allocation gives $`A`$ to bidder 2 and $`B`$ to bidder 3.

To calculate bidder 2’s payment, remove bidder 2 from the auction.

The remaining bidders can generate either:

- Value $`10`$, by giving both items to bidder 1.
- Value $`y`$, by giving $`B`$ to bidder 3.

The best value without bidder 2 is therefore

```math
\max\{10,y\}.
```

When bidder 2 wins $`A`$, the other bidders receive total value $`y`$.

Thus,

```math
\boxed{
P_2=\max\{10,y\}-y
=\max\{0,10-y\}.
}
```

The corresponding calculation for bidder 3 gives

```math
\boxed{
P_3=\max\{10,x\}-x
=\max\{0,10-x\}.
}
```

For example,

```math
x=y=6.
```

The local bidders generate total value

```math
6+6=12>10.
```

Each local bidder pays

```math
P_2=P_3=10-6=4.
```

Their utilities are

```math
u_2=u_3=6-4=2.
```

Seller revenue is $`8`$, while total value is $`12`$.

### Case 3: equal total values

When

```math
x+y=10,
```

either main allocation is efficient.

If bidder 1 wins, it pays $`10`$ and receives utility zero.

If the local bidders win, their payments equal their values. Their utilities are also zero.

The specified equality rule selects the allocation.

## 8. Comparison of the mechanisms

| Question | Separate first-price auctions | First-price package auction | VCG package auction |
|---|---|---|---|
| What does bidder 1 submit? | Separate bids $`b_A,b_B`$ | One conditional bid $`q`$ | One reported bundle value $`q`$ |
| Can bidder 1 pay for only one item? | Yes | No | No |
| What does bidder 1 pay when it wins both? | $`b_A+b_B`$ | $`q`$ | $`c+d`$ |
| Does a total bid at most $`10`$ prevent exposure losses? | No | Yes | Truthful reporting prevents a loss |
| Is truthful reporting a dominant strategy? | No general truthful item bid exists | No | Yes, weakly |
| What determines bidder 1’s strategy? | Joint winning chances and payments for partial wins | Winning chance and package payment | Its true bundle value |
| What can this problem establish about equilibrium? | Efficient pure equilibria can exist under specified rules | Exposure disappears, but strategic bid choice remains | Truthful bids form an efficient dominant-strategy equilibrium |
