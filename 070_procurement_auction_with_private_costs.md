# 70. Procurement auction with private costs

## Problem statement

A buyer needs one contract. Each of $N$ suppliers has private cost $c_i\sim U[0,1]$ and submits a sealed price. The lowest bid wins and is paid its own bid. Find the symmetric increasing equilibrium bidding function and the buyer’s expected payment.

## Solution

For **$N\ge 2$** independent, risk-neutral suppliers, the equilibrium bid is

```math
\boxed{b(c)=c+\frac{1-c}{N}.}
```

The buyer’s expected payment is

```math
\boxed{\mathbb E[\text{payment}]=\frac{2}{N+1}.}
```

Each supplier adds a **markup** to its cost. This markup equals $(1-c)/N$. More suppliers reduce the markup.

## 1. The story: a university needs one contract

A university needs a supplier to install laboratory equipment. Each supplier knows its own installation cost.

A supplier can have a low cost because it already has suitable staff and tools. Another supplier can have a higher cost.

The university cannot observe these costs. It asks each supplier to submit one sealed bid.

The rules are simple:

- The supplier with the lowest bid gets the contract.

- The university pays that supplier its own bid.

- The winner pays its installation cost.

- Each losing supplier earns zero.

Suppose your cost is $0.40$. All amounts use the same money unit.

A bid of $0.40$ gives zero profit if you win. A higher bid gives positive profit if you win.

However, a higher bid also reduces your chance of winning.

Your decision must account for both effects:

```math
\boxed{
\text{Expected profit}
=
\text{Profit if you win}
\times
\text{Probability of winning}.
}
```

This product determines the best bid.

## 2. State the assumptions and define equilibrium

We use the standard assumptions for this problem.

The costs are **independent**. Information about one supplier’s cost gives no information about another supplier’s cost.

Each supplier is **risk-neutral**. It chooses the bid with the largest expected profit.

A supplier incurs its cost only if it wins. The buyer always awards the contract. There is no reserve price.

We seek a **symmetric increasing equilibrium**.

“Symmetric” means that every supplier uses the same function $b(c)$.

“Increasing” means that a higher cost produces a higher bid.

“Equilibrium” means that no supplier can increase its expected profit through a different bid, given the other suppliers’ rules.

Because bids increase with costs, the supplier with the lowest cost wins.

Thus, the auction selects the supplier that can perform the work at the lowest cost. We must still determine its payment.

## 3. Write the expected profit from any bid

Consider one supplier with actual cost $c$.

Assume that all other suppliers use an increasing function $b$. Our supplier can choose the bid $b(z)$.

Here, $z$ is a label for the selected bid. The actual cost remains $c$.

For example, a supplier with cost $0.40$ could submit the bid that the rule assigns to cost $0.60$.

### The probability of winning

The bid $b(z)$ wins when every other supplier submits a higher bid.

Since $b$ is increasing,

```math
b(c_j)>b(z)
\quad\Longleftrightarrow\quad
c_j>z.
```

Each other supplier has a uniform cost on $[0,1]$. Therefore,

```math
\Pr(c_j>z)=1-z.
```

There are $N-1$ other suppliers. Independence gives

```math
\boxed{
\Pr(\text{win with bid }b(z))=(1-z)^{N-1}.
}
```

Ties have probability zero because the cost distribution is continuous.

### The profit calculation

If our supplier wins, it receives $b(z)$ and pays its actual cost $c$.

Its profit is $b(z)-c$. Therefore, its expected profit is

```math
\boxed{
\pi(z;c)=[b(z)-c](1-z)^{N-1}.
}
```

This equation contains the full decision.

An increase in $z$ increases the bid. It also decreases the probability of winning.

## 4. Find the equilibrium bidding rule

In a symmetric equilibrium, a supplier with cost $c$ must choose $z=c$.

We first derive a necessary condition. We then check that this choice gives the largest possible expected profit.

### Step 1: Differentiate expected profit

Differentiate with respect to the selected bid label $z$:

```math
\frac{\partial\pi(z;c)}{\partial z}
=
b'(z)(1-z)^{N-1}
-
(N-1)[b(z)-c](1-z)^{N-2}.
```

For an interior optimum at $z=c$, this derivative must equal zero:

```math
b'(c)(1-c)^{N-1}
-
(N-1)[b(c)-c](1-c)^{N-2}
=0.
```

For $c\lt 1$, divide by $(1-c)^{N-2}$:

```math
\boxed{
(1-c)b'(c)=(N-1)[b(c)-c].
}
```

This condition balances the two effects of a small bid increase.

The higher bid increases profit when the supplier wins. The higher bid also causes the supplier to lose some contracts.

### Step 2: Express the condition through expected profit

Define the supplier’s equilibrium expected profit:

```math
U(c)=[b(c)-c](1-c)^{N-1}.
```

Differentiate:

```math
\begin{aligned}
U'(c)
&=
[b'(c)-1](1-c)^{N-1}\\
&\quad -(N-1)[b(c)-c](1-c)^{N-2}.
\end{aligned}
```

The optimality condition cancels the terms that contain $b'(c)$ and $b(c)-c$. Thus,

```math
\boxed{
U'(c)=-(1-c)^{N-1}.
}
```

This result has a useful meaning.

A supplier with a higher cost earns less expected profit. The rate of decrease equals its probability of winning.

### Step 3: Apply the boundary condition

As $c$ approaches $1$, the probability of winning approaches zero.

For a bounded bidding function, expected profit therefore approaches zero:

```math
\lim_{c\uparrow 1}U(c)=0.
```

Integrate the derivative from $c$ to $1$:

```math
U(c)=\int_c^1(1-t)^{N-1}\,dt.
```

Evaluate the integral:

```math
\boxed{
U(c)=\frac{(1-c)^N}{N}.
}
```

Now return to the definition of $U(c)$:

```math
[b(c)-c](1-c)^{N-1}
=
\frac{(1-c)^N}{N}.
```

For $c\lt 1$, divide by the probability of winning:

```math
b(c)-c=\frac{1-c}{N}.
```

Therefore,

```math
\boxed{
b(c)=c+\frac{1-c}{N}
=\frac{1+(N-1)c}{N}.
}
```

The continuous extension gives $b(1)=1$.

### Step 4: Check that bids increase with costs

Differentiate the bidding rule:

```math
b'(c)=\frac{N-1}{N}.
```

For $N\ge 2$,

```math
b'(c)>0.
```

Thus, the derived rule satisfies our assumption that bids increase with costs.

## 5. Check that no other bid gives more expected profit

A zero derivative alone does not prove that a choice gives the largest expected profit.

We must check all possible deviations.

Substitute the proposed bidding rule into the expected profit equation:

```math
\pi(z;c)
=
\left[\frac{1+(N-1)z}{N}-c\right](1-z)^{N-1}.
```

Differentiate and simplify:

```math
\boxed{
\frac{\partial\pi(z;c)}{\partial z}
=
(N-1)(1-z)^{N-2}(c-z).
}
```

For $z\lt 1$, the first two factors are positive. Thus, $c-z$ determines the sign.

- If $z\lt c$, the derivative is positive. An increase in $z$ increases expected profit.

- If $z>c$, the derivative is negative. An increase in $z$ decreases expected profit.

- At $z=c$, the derivative is zero.

Therefore, expected profit reaches its maximum at $z=c$.

We must also check bids outside the range of the equilibrium function. That range is

```math
b([0,1])=\left[\frac1N,1\right].
```

A bid below $1/N$ wins with probability one. Raising it to $1/N$ still wins with probability one and increases profit.

A bid above $1$ loses with probability one. It gives zero profit.

For every $c\lt 1$, the equilibrium gives positive expected profit:

```math
U(c)=\frac{(1-c)^N}{N}>0.
```

For $c=1$, the equilibrium gives zero profit. No other bid gives positive expected profit.

Thus, the proposed rule is an equilibrium.

## 6. Calculate the buyer’s expected payment

The buyer pays the lowest bid.

Because the bidding function is increasing, the lowest bid comes from the supplier with the lowest cost.

Define that cost as

```math
C_{(1)}=\min\{c_1,\ldots,c_N\}.
```

The payment is

```math
P=b(C_{(1)}).
```

We first find the expected lowest cost.

### Step 1: Find the distribution of the lowest cost

The event $C_{(1)}>x$ means that all $N$ supplier costs exceed $x$.

Therefore,

```math
\Pr(C_{(1)}>x)=(1-x)^N,
\qquad 0\le x\le1.
```

For a nonnegative variable, its expectation equals the area under its survival probability:

```math
\mathbb E[C_{(1)}]
=
\int_0^1\Pr(C_{(1)}>x)\,dx.
```

Hence,

```math
\mathbb E[C_{(1)}]
=
\int_0^1(1-x)^N\,dx
=
\boxed{\frac{1}{N+1}}.
```

This is the expected production cost of the winning supplier.

### Step 2: Apply the bidding rule

Write the payment as

```math
P
=
C_{(1)}+\frac{1-C_{(1)}}{N}
=
\frac1N+\frac{N-1}{N}C_{(1)}.
```

Take expectations:

```math
\begin{aligned}
\mathbb E[P]
&=
\frac1N+\frac{N-1}{N}\mathbb E[C_{(1)}]\\[4pt]
&=
\frac1N+\frac{N-1}{N(N+1)}\\[4pt]
&=
\frac{N+1+N-1}{N(N+1)}.
\end{aligned}
```

Therefore,

```math
\boxed{\mathbb E[P]=\frac{2}{N+1}.}
```

The buyer’s expected payment includes both the winner’s cost and the winner’s profit.

## 7. Work through an example with three suppliers

Return to the university story.

There are three suppliers, so $N=3$. The equilibrium rule is

```math
b(c)=c+\frac{1-c}{3}
=\frac13+\frac23c.
```

Suppose your cost is $c=0.40$.

Your equilibrium bid is

```math
b(0.40)
=
0.40+\frac{0.60}{3}
=
\boxed{0.60}.
```

Your profit if you win is

```math
0.60-0.40=0.20.
```

You win when both other suppliers have costs above $0.40$:

```math
\Pr(\text{win}\mid c=0.40)
=
(1-0.40)^2
=
0.36.
```

Your expected profit is

```math
0.20\times0.36
=
\boxed{0.072}.
```

### Compare three possible bids

The other suppliers use $b(z)=\frac13+\frac23z$.

Thus, a bid $p$ corresponds to the cost label

```math
z=\frac{3p-1}{2}.
```

For your actual cost of $0.40$, the results are:

| Your bid | Profit if you win | Probability of winning | Expected profit |
| ---: | ---: | ---: | ---: |
| $0.50$ | $0.10$ | $0.5625$ | $0.05625$ |
| **$0.60$** | **$0.20$** | **$0.3600$** | **$0.07200$** |
| $0.70$ | $0.30$ | $0.2025$ | $0.06075$ |

The bid of $0.50$ wins more often. However, it gives a smaller profit when it wins.

The bid of $0.70$ gives a larger profit when it wins. However, it wins less often.

The equilibrium bid balances these effects. The derivative calculation proves that no other bid gives higher expected profit.

### The university’s expected payment

Before the suppliers’ costs are known,

```math
\mathbb E[P]=\frac{2}{3+1}=\boxed{0.50}.
```

The expected winning cost is

```math
\mathbb E[C_{(1)}]=\frac{1}{3+1}=\boxed{0.25}.
```

The winner’s expected profit is therefore

```math
0.50-0.25=\boxed{0.25}.
```

These averages cover all possible sets of supplier costs. They do not assume that your cost always equals $0.40$.

## 8. Understand the economic result

### More suppliers reduce the markup

For a supplier with cost $c$, the markup is

```math
b(c)-c=\frac{1-c}{N}.
```

As $N$ increases, this markup decreases.

Each supplier must compete against more bids. A large markup then causes a larger loss of winning opportunities.

For any fixed cost $c$,

```math
\lim_{N\to\infty}b(c)=c.
```

Competition makes the bid approach the supplier’s cost.

### More suppliers also reduce the winning cost

The expected lowest cost is

```math
\mathbb E[C_{(1)}]=\frac1{N+1}.
```

A larger group gives the buyer more chances to find a supplier with a low cost.

Thus, additional suppliers help the buyer through two effects. They reduce markups and reduce the expected cost of the selected supplier.

### Separate three different quantities

For a supplier with known cost $c$,

```math
\begin{aligned}
\text{Probability of winning}
&=(1-c)^{N-1},\\[3pt]
\text{Profit if it wins}
&=\frac{1-c}{N},\\[3pt]
\text{Expected profit}
&=\frac{(1-c)^N}{N}.
\end{aligned}
```

These quantities answer different questions. In particular, the markup is profit conditional on winning.

For the buyer, the expected payment has this decomposition:

```math
\underbrace{\frac{2}{N+1}}_{\text{Expected payment}}
=
\underbrace{\frac{1}{N+1}}_{\text{Expected winning cost}}
+
\underbrace{\frac{1}{N+1}}_{\text{Expected winner's profit}}.
```

The two components are equal in expectation. An individual winning bid need not equal twice the winner’s cost.

## 9. The special case $N=1$

The result requires at least two suppliers.

With one supplier, every bid wins under the stated purchase rule. The supplier can always increase its profit through a higher bid.

Thus, without a bid cap or buyer rejection rule, **there is no finite equilibrium bid for $N=1$**.
