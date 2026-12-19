# 79. War-of-Attrition Auction

## Problem statement

Two players privately value a prize at $v_i$. Each chooses a nonnegative bid interpreted as waiting cost. The higher bid wins the prize, but both players pay the lower bid; ties are split. Find a symmetric Bayesian equilibrium for i.i.d. private values.

## Solution

For a continuous value distribution, the symmetric equilibrium bid is

```math
\boxed{
b^*(v)=\int_a^v \frac{x f(x)}{1-F(x)}\,dx,
\qquad a\le v\lt\bar v.
}
```

Here, $`F`$ is the common value distribution, $`f`$ is its density, and $`a\ge 0`$ is the lowest possible value. The upper endpoint is $`\bar v`$. This is the standard two-player equilibrium rule. [web.stanford.edu](https://web.stanford.edu/~jdlevin/Econ%20286/Wars%20of%20Attrition.pdf?utm_source=chatgpt.com)

For uniform values on $`[0,1]`$, the rule becomes

```math
\boxed{b^*(v)=-v-\ln(1-v),\qquad 0\le v\lt1.}
```

We will derive this rule and prove that no player can gain from a different bid. We will then examine bids above value. The last section covers value distributions with atoms.

## 1. The story: Two players and one clock

Ana and Ben want one laboratory slot. Each knows the value of the slot to them. Neither knows the other player’s value.

The organizer starts a clock. Each minute costs each player one unit. Before the contest, each player chooses a departure time. The contest ends when the first player departs. The other player gets the slot.

A bid is the planned departure time.

Suppose Ana chooses 12 minutes and Ben chooses 7 minutes. Ben departs at minute 7. Ana wins the slot. Each player incurs a cost of 7.

Ana’s unused five minutes cost nothing. Her bid specifies how long she will wait if necessary.

Thus,

```math
\text{cost paid by each player}=\min\{b_1,b_2\}.
```

This rule creates the main tradeoff. A larger bid increases the chance of a win. It also increases the cost when the player still loses.

**The task is to choose the best departure time for each private value.**

## 2. State the model precisely

We first use these assumptions:

- Values are nonnegative.
- Values are independent and have the same distribution $`F`$.
- The distribution has a positive density $`f`$ inside its support.
- Each player maximizes expected prize value minus expected cost.
- Players can submit any finite, nonnegative bid.

The fourth assumption is *risk neutrality*.

Independence means that your value gives no information about the other player’s value. The common distribution means that both players face the same statistical problem.

Let $`v`$ be your value. Let $`b`$ be your bid, and let $`c`$ be the other player’s bid. Your payoff is

```math
u(v;b,c)=
\begin{cases}
v-c, & b>c,\\[4pt]
-b, & b\lt c,\\[4pt]
\dfrac v2-b, & b=c.
\end{cases}
```

The tie payoff includes half the prize value and the full common cost.

A **strategy** assigns a bid to each value. A **symmetric strategy** uses the same assignment for both players.

A **Bayesian equilibrium** requires each player’s assigned bid to maximize expected payoff, given the other player’s strategy.

We seek an increasing rule $`b(v)`$. Under such a rule, a player with a higher value submits a higher bid. Since values are continuous, equal bids then have probability zero.

## 3. Describe a different bid with a value cutoff

Suppose the other player uses an increasing rule $`b(\cdot)`$.

Your actual value is $`v`$. You can submit the bid $`b(z)`$, for some number $`z`$. The number $`z`$ is a convenient label for your chosen bid.

You do not report $`z`$. You only submit $`b(z)`$.

Let $`Y`$ denote the other player’s value. Since the bid rule increases with value, your bid $`b(z)`$ gives these outcomes:

| Other player’s value | Your result | Your cost | Your payoff |
|---|---|---|---|
| $`Y\lt z`$ | Win | $`b(Y)`$ | $`v-b(Y)`$ |
| $`Y>z`$ | Lose | $`b(z)`$ | $`-b(z)`$ |

Thus, $`z`$ is the highest rival value that you can beat.

Your expected payoff is

```math
\boxed{
U(v,z)
=
\int_a^z [v-b(y)]f(y)\,dy
-
b(z)[1-F(z)].
}
```

The integral covers the outcomes in which you win. The last term covers the outcomes in which you lose.

We can also write

```math
U(v,z)
=
vF(z)
-
\int_a^z b(y)f(y)\,dy
-
b(z)[1-F(z)].
```

This expression has three parts:

1. The expected prize value is $`vF(z)`$.
2. The expected cost from winning outcomes is $`\int_a^z b(y)f(y)\,dy`$.
3. The expected cost from losing outcomes is $`b(z)[1-F(z)]`$.

Both cost terms are necessary.

## 4. Derive the equilibrium bid

### Find the boundary condition

The lowest possible value is $`a`$. A player with this value has no lower-valued rival, except on events of probability zero.

A positive minimum bid would make this player pay a positive cost and lose. A zero bid gives a payoff of zero.

The same argument applies to values close to $`a`$. Their chance of a win is close to zero.

Therefore,

```math
\boxed{b(a)=0.}
```

### Calculate the effect of a larger cutoff

Differentiate expected payoff with respect to the chosen cutoff $`z`$:

```math
\begin{aligned}
\frac{\partial U(v,z)}{\partial z}
&=
vf(z)-b(z)f(z)
-b'(z)[1-F(z)]
+b(z)f(z)\\[4pt]
&=
vf(z)-b'(z)[1-F(z)].
\end{aligned}
```

The two terms that contain $`b(z)f(z)`$ cancel.

This cancellation has an economic meaning. When a close outcome changes from a loss to a win, the cost changes very little. The player gains the prize.

At a symmetric equilibrium, a player with value $`v`$ must choose $`z=v`$. For an interior value, the derivative must equal zero there:

```math
vf(v)-b'(v)[1-F(v)]=0.
```

Therefore,

```math
\boxed{
b'(v)=\frac{vf(v)}{1-F(v)}.
}
```

Now integrate from the lowest value $`a`$ to $`v`$. Use $`b(a)=0`$:

```math
\boxed{
b^*(v)=\int_a^v\frac{x f(x)}{1-F(x)}\,dx.
}
```

The integrand is nonnegative. It is positive at positive interior values. Thus, the proposed rule increases with value, as required.

## 5. Prove that the rule is an equilibrium

A zero derivative only identifies a possible optimum. We must check all other bids.

Substitute the proposed rule into the payoff derivative:

```math
\begin{aligned}
\frac{\partial U(v,z)}{\partial z}
&=
vf(z)-b^{*\prime}(z)[1-F(z)]\\[4pt]
&=
vf(z)-zf(z)\\[4pt]
&=
\boxed{(v-z)f(z).}
\end{aligned}
```

Since $`f(z)>0`$, the sign depends only on $`v-z`$.

| Chosen cutoff | Sign of the derivative | Effect of a larger cutoff |
|---|---:|---|
| $`z\lt v`$ | Positive | Expected payoff increases |
| $`z=v`$ | Zero | Expected payoff reaches its maximum |
| $`z>v`$ | Negative | Expected payoff decreases |

Thus, a player gains from raising the cutoff until it reaches the player’s actual value. A further increase reduces expected payoff.

Therefore,

```math
\boxed{
z^*=v
\quad\Longrightarrow\quad
\text{optimal bid}=b^*(v).
}
```

This is a global maximum. It covers large changes in the cutoff as well as small changes.

A random choice among bids cannot improve the payoff. Its expected payoff is an average of the payoffs from those bids.

### Check that every finite bid is covered

We also need to show that a player cannot choose a bid outside the proposed rule’s range.

Choose any positive interior value $`c`$. For $`z>c`$,

```math
\begin{aligned}
b^*(z)-b^*(c)
&=
\int_c^z\frac{x f(x)}{1-F(x)}\,dx\\[4pt]
&\ge
c\int_c^z\frac{f(x)}{1-F(x)}\,dx\\[4pt]
&=
c\ln\!\left(\frac{1-F(c)}{1-F(z)}\right).
\end{aligned}
```

As $`z`$ approaches the upper endpoint, $`F(z)`$ approaches 1. The last expression grows without bound.

The bid rule therefore runs continuously from zero to arbitrarily large bids. Every finite, nonnegative bid equals $`b^*(z)`$ for some cutoff $`z`$.

**The proof checks every permitted bid. Hence, the rule is a symmetric Bayesian equilibrium.**

## 6. Understand the tradeoff without calculus

Suppose you increase your cutoff from $`z`$ to $`z+dz`$.

Two effects determine the change in expected payoff.

### Effect 1: You win against more rivals

The chance that the rival’s value lies in this small interval is approximately

```math
f(z)\,dz.
```

In these outcomes, the larger bid changes a loss into a win. The cost stays almost the same. The prize adds approximately $`v`$ to your payoff.

The expected gain is therefore

```math
v f(z)\,dz.
```

### Effect 2: You pay more when you still lose

The bid increases by approximately

```math
b'(z)\,dz.
```

You pay this extra amount when the rival still submits a higher bid. To first order, that event has probability $`1-F(z)`$.

The expected extra cost is therefore

```math
[1-F(z)]b'(z)\,dz.
```

At the best cutoff, these effects balance:

```math
\underbrace{vf(z)\,dz}_{\text{expected extra prize value}}
=
\underbrace{[1-F(z)]b'(z)\,dz}_{\text{expected extra cost}}.
```

At a symmetric equilibrium, $`z=v`$. This gives the same differential equation.

### The role of the hazard rate

Define the **hazard rate of values** as

```math
h(v)=\frac{f(v)}{1-F(v)}.
```

To understand this ratio, suppose the rival’s value exceeds $`v`$. The conditional chance that it lies just above $`v`$ is approximately

```math
\Pr(v\lt Y\le v+dv\mid Y>v)
\approx h(v)\,dv.
```

The equilibrium rule satisfies

```math
\boxed{b^{*\prime}(v)=v h(v).}
```

The value $`v`$ measures the benefit of a win. The hazard rate describes the distribution of rivals just above the current cutoff.

Together, these determine how much the bid must increase.

### Return to the clock

Suppose the clock reaches time $`t=b^*(x)`$, with $`x>0`$.

If the rival remains, their value exceeds $`x`$. Their conditional rate of departure is

```math
\lambda(t)
=
\frac{f(x)}
{[1-F(x)]b^{*\prime}(x)}
=
\frac1x.
```

A player with value $`v`$ receives an expected prize gain at rate $`v/x`$. The cost rate is 1.

Thus, the net benefit rate from a short extra wait is

```math
\frac vx-1.
```

This rate is positive when $`v>x`$. It reaches zero when $`x=v`$.

The player therefore plans to depart at $`t=b^*(v)`$.

## 7. Calculate expected cost and expected payoff

The bid is a maximum possible waiting cost. We can also calculate the expected cost.

Let $`m(v)`$ denote the expected cost of a player with value $`v`$. Under the equilibrium rule,

```math
m(v)
=
\int_a^v b^*(y)f(y)\,dy
+
b^*(v)[1-F(v)].
```

Differentiate:

```math
\begin{aligned}
m'(v)
&=
b^*(v)f(v)
+b^{*\prime}(v)[1-F(v)]
-b^*(v)f(v)\\[4pt]
&=
b^{*\prime}(v)[1-F(v)]\\[4pt]
&=
vf(v).
\end{aligned}
```

Since $`m(a)=0`$,

```math
\boxed{
m(v)=\int_a^v x f(x)\,dx.
}
```

The player wins with probability $`F(v)`$. Expected payoff is therefore

```math
U^*(v)=vF(v)-m(v).
```

Integration by parts gives

```math
\boxed{
U^*(v)=\int_a^v F(x)\,dx.
}
```

This payoff is nonnegative.

The result does not promise a nonnegative payoff in each contest. A player who loses pays a cost and receives no prize. The strategy maximizes the average payoff across the rival’s possible values.

### Total expected cost

When the expectations are finite, the two players’ total expected cost is

```math
\begin{aligned}
2\mathbb E[m(V)]
&=
2\int_a^{\bar v}
\left[\int_a^v x f(x)\,dx\right]f(v)\,dv\\[4pt]
&=
2\int_a^{\bar v}x f(x)[1-F(x)]\,dx\\[4pt]
&=
\boxed{\mathbb E[\min\{V_1,V_2\}]}.
\end{aligned}
```

The last equality follows from the density of the lower value:

```math
f_{\min}(x)=2[1-F(x)]f(x).
```

The higher-value player wins almost surely. However, both players incur costs before the contest ends.

## 8. Work through the uniform example

Suppose each value is uniform on $`[0,1]`$. Then

```math
F(v)=v,
\qquad
f(v)=1.
```

The equilibrium rule is

```math
b^*(v)=\int_0^v\frac{x}{1-x}\,dx.
```

Use

```math
\frac{x}{1-x}=\frac1{1-x}-1.
```

Then

```math
\begin{aligned}
b^*(v)
&=
\int_0^v\left(\frac1{1-x}-1\right)dx\\[4pt]
&=
\boxed{-\ln(1-v)-v}.
\end{aligned}
```

The formula gives these bids:

| Value $`v`$ | Equilibrium bid $`b^*(v)`$ |
|---:|---:|
| $`0.25`$ | $`0.0377`$ |
| $`0.50`$ | $`0.1931`$ |
| $`0.75`$ | $`0.6363`$ |
| $`0.90`$ | $`1.4026`$ |
| $`0.99`$ | $`3.6152`$ |

### Verify the optimum directly

For uniform values, a bid $`b^*(z)`$ wins with probability $`z`$. Its expected cost is

```math
m(z)=\int_0^z x\,dx=\frac{z^2}{2}.
```

A player with actual value $`v`$ therefore receives

```math
U(v,z)=vz-\frac{z^2}{2}.
```

Complete the square:

```math
\boxed{
U(v,z)
=
\frac{v^2}{2}
-
\frac{(z-v)^2}{2}.
}
```

The second term is the exact loss from choosing the wrong cutoff. It equals zero only when $`z=v`$.

For example, suppose $`v=0.6`$. The correct cutoff gives

```math
U(0.6,0.6)=0.18.
```

Either cutoff $`z=0.4`$ or $`z=0.8`$ gives

```math
U=0.16.
```

Both changes reduce expected payoff by $`0.02`$.

### Explain a bid above value

A player with value $`0.9`$ bids approximately $`1.4026`$.

This bid can produce a large loss. If the rival bids more, the player pays $`1.4026`$ and receives no prize.

However, the player wins with probability $`0.9`$. In those outcomes, the player pays the rival’s smaller bid.

The expected cost is

```math
m(0.9)=\frac{0.9^2}{2}=0.405.
```

The expected prize value is

```math
0.9\times 0.9=0.81.
```

Thus,

```math
U^*(0.9)=0.81-0.405=0.405.
```

A bid above value can therefore maximize expected payoff.

The clock also explains this result. After a long wait, each player has already incurred the elapsed cost. A departure cannot recover that cost. The next decision depends on the extra cost and the chance that the rival departs.

### Explain the upper endpoint

As $`v`$ approaches 1,

```math
b^*(v)=-v-\ln(1-v)\longrightarrow\infty.
```

Every value below 1 gives a finite bid. The bids have no finite upper bound.

There is a precise endpoint qualification. Against this strategy, a player with value exactly 1 has no finite best bid. Each larger finite bid improves that player’s expected payoff.

The uniform distribution assigns probability zero to that exact value. Thus, the equilibrium condition holds for almost every value. We do not need to treat an infinite bid as a permitted action.

For this example, total expected cost is

```math
\mathbb E[\min\{V_1,V_2\}]=\frac13.
```

Since both players pay the same cost, the expected cost per player is $`1/6`$.

## 9. If the value distribution has atoms

The phrase “i.i.d. private values” does not itself imply a continuous distribution.

An **atom** is a value with positive probability. For example, each player might have value 1 or 2.

A positive-value atom prevents a symmetric pure strategy for that value. If all players with that value submit the same bid, ties occur with positive probability.

A player can raise that bid slightly. The increase changes those ties into wins. The added expected cost approaches zero as the increase approaches zero.

We therefore need random bids for values at positive atoms.

### Construct the mixed equilibrium

Let $`Q(p)`$ be the quantile function:

```math
Q(p)=\inf\{x:F(x)\ge p\},
\qquad 0\lt p\lt1.
```

The quantile function converts a probability rank into a value.

Define a bid rule for ranks:

```math
\boxed{
B(p)=\int_0^p\frac{Q(s)}{1-s}\,ds.
}
```

For a player with value $`v`$, use this procedure:

1. If $`v=0`$, bid zero.
2. If $`v>0`$ is an atom, draw $`P`$ uniformly from $`(F(v^-),F(v))`$.
3. If $`v>0`$ is not an atom, set $`P=F(v)`$.
4. Submit the bid $`B(P)`$.

Here, $`F(v^-)`$ is the probability of a value strictly below $`v`$. Each player makes their random draw independently.

This procedure spreads each atom across its probability ranks.

### Verify the rank rule

For a positive bid $`B(p)`$, the win probability is $`p`$. Direct calculation gives the expected payoff

```math
U(v,p)=vp-\int_0^p Q(s)\,ds.
```

Hence,

```math
\boxed{
\frac{\partial U(v,p)}{\partial p}=v-Q(p)
}
```

where the derivative exists.

Below the ranks assigned to value $`v`$, the derivative is nonnegative. Above those ranks, it is nonpositive. Within an atom’s rank interval, $`Q(p)=v`$, so the derivative is zero.

Each assigned rank therefore maximizes expected payoff. A zero-value player also maximizes payoff with a zero bid.

If zero itself has an atom, positive types still have no reason to bid zero. A small positive bid wins against zero bids. An exact zero bid splits the prize against them.

For a continuous distribution, substitute $`p=F(v)`$. The rank formula then gives

```math
B(F(v))
=
\int_a^v\frac{x f(x)}{1-F(x)}\,dx.
```

### A useful special case

Suppose every player has the same known value $`c>0`$. Then $`Q(p)=c`$, so

```math
B(p)=-c\ln(1-p).
```

Each player therefore draws a bid from the exponential distribution

```math
\boxed{
\Pr(B\le b)=1-e^{-b/c},
\qquad b\ge0.
}
```

Against this distribution, every finite bid gives expected payoff zero:

```math
\begin{aligned}
U(c,b)
&=
c(1-e^{-b/c})
-
\int_0^b e^{-t/c}\,dt\\[4pt]
&=0.
\end{aligned}
```

This example shows why the distribution assumption matters. Continuous private values support the increasing pure rule. Atoms at positive values require random bids.
