# 78. Tullock rent-seeking contest

## Problem statement

Two players choose efforts $e_1,e_2\ge0$ at unit cost. Player $i$ wins a prize worth $V_i$ with probability
```math
\frac{e_i^r}{e_1^r+e_2^r},
```
with an appropriate tie convention at zero effort. Find Nash equilibrium efforts for $r=1$, and analyze how effort changes with prize asymmetry.

## Solution

Assume $V_1>0$ and $V_2>0$. For $r=1$, the unique Nash equilibrium in pure strategies is

```math
\boxed{
e_1^*=\frac{V_1^2V_2}{(V_1+V_2)^2},
\qquad
e_2^*=\frac{V_1V_2^2}{(V_1+V_2)^2}.
}
```

The player with the larger prize value chooses more effort.

**If the sum of prize values stays fixed, greater prize asymmetry reduces total equilibrium effort.** However, the effort of the player with the larger value can first increase, then decrease.

The condition about the sum matters. We will examine it after the derivation.

## 1. A story: Two firms want one permit

Suppose two firms compete for one operating permit.

Alpha values the permit at $V_1$. Beta values it at $V_2$. There is one permit, but the firms can value it differently.

Each firm spends resources to improve its probability of winning. We call this spending **effort**. One unit of effort costs one unit of money.

Each firm pays its effort cost, even if it loses. Both firms know both prize values. They choose their efforts at the same time.

For $r=1$, each firm’s probability of winning equals its share of total effort:

```math
p_1=\frac{e_1}{e_1+e_2},
\qquad
p_2=\frac{e_2}{e_1+e_2}.
```

For example, efforts of $3$ and $1$ give winning probabilities of $3/4$ and $1/4$.

A firm can increase its probability of winning through more effort. But it must pay for that increase.

This tradeoff determines equilibrium effort.

The model gives effort no separate productive benefit. Effort changes who receives the permit. This is the rent-seeking feature of the example.

## 2. Write the payoff

Let $u_i$ denote player $i$’s expected payoff. Let $j$ denote the other player.

For positive total effort,

```math
\boxed{
u_i(e_i,e_j)
=
\underbrace{V_i\frac{e_i}{e_i+e_j}}_{\text{expected prize benefit}}
-
\underbrace{e_i}_{\text{effort cost}}.
}
```

Expected prize benefit equals the prize value multiplied by the probability of winning.

Each player chooses effort to maximize this payoff.

For definiteness, use a fair tie when both efforts equal zero:

```math
p_1(0,0)=p_2(0,0)=\frac12.
```

This convention will not affect the equilibrium formula when both prize values are positive.

A **best response** gives the largest payoff for a fixed effort from the other player.

At a **Nash equilibrium**, each player chooses a best response. Neither player can improve its payoff by changing its own effort alone.

## 3. Establish that both equilibrium efforts must be positive

We must check zero effort before we use calculus.

### Both efforts cannot equal zero

At $(0,0)$, player $i$ receives expected payoff $V_i/2$.

Suppose that player chooses a small effort $\varepsilon>0$. The other player still chooses zero.

Player $i$ now wins with probability one. Its payoff becomes

```math
V_i-\varepsilon.
```

For any

```math
0\lt\varepsilon\lt\frac{V_i}{2},
```

we have

```math
V_i-\varepsilon>\frac{V_i}{2}.
```

Thus, $(0,0)$ cannot be an equilibrium.

The same conclusion holds under any fixed rule that allocates the prize at zero effort. At least one player has a probability below one. That player can gain through a sufficiently small positive effort.

### Exactly one effort cannot be positive

Suppose $e_1>0$ and $e_2=0$.

Player 1 wins with probability one. It can reduce effort to $e_1/2$ and still win with probability one.

Its cost decreases. Its prize benefit stays the same.

Thus, the original effort cannot be a best response. The same argument applies when player 2 supplies the only positive effort.

Therefore, every equilibrium in pure strategies must satisfy

```math
\boxed{e_1>0,\qquad e_2>0.}
```

This result permits an interior calculation.

## 4. Find each player’s best response

Hold the other player’s effort $e_j>0$ fixed.

Player $i$ solves

```math
\max_{e_i\geq0}
\left[
V_i\frac{e_i}{e_i+e_j}-e_i
\right].
```

### The probability gain from extra effort

First, differentiate the probability of winning:

```math
\frac{\partial}{\partial e_i}
\left(\frac{e_i}{e_i+e_j}\right)
=
\frac{(e_i+e_j)-e_i}{(e_i+e_j)^2}
=
\frac{e_j}{(e_i+e_j)^2}.
```

This derivative measures the probability gain from a small effort increase, per added effort unit.

Multiplication by $V_i$ converts that probability gain into an expected prize benefit.

Thus,

```math
\frac{\partial u_i}{\partial e_i}
=
\underbrace{\frac{V_i e_j}{(e_i+e_j)^2}}_{\text{marginal benefit}}
-
\underbrace{1}_{\text{marginal cost}}.
```

Here, **marginal benefit** means the expected prize benefit from a small effort increase, per added effort unit.

If marginal benefit exceeds one, the player gains from increasing effort.

If marginal benefit is below one, a player with positive effort gains from reducing effort.

At an interior best response, the two quantities are equal:

```math
\boxed{
\frac{V_i e_j}{(e_i+e_j)^2}=1.
}
```

This is the first-order condition.

### Why the condition gives a maximum

The second derivative is

```math
\frac{\partial^2u_i}{\partial e_i^2}
=
-\frac{2V_i e_j}{(e_i+e_j)^3}\lt0.
```

For a fixed positive effort from the other player, marginal benefit decreases as own effort increases.

This property is called **strict concavity**. It ensures that the first-order condition identifies the unique maximum when the solution is positive.

Solving the first-order condition gives

```math
e_i+e_j=\sqrt{V_i e_j}.
```

Therefore, the best response is

```math
\boxed{
BR_i(e_j)=
\max\left\{0,\sqrt{V_i e_j}-e_j\right\},
\qquad e_j>0.
}
```

The restriction $e_j>0$ matters. Against zero effort, the fair-tie rule creates a discontinuity at own effort zero.

## 5. Solve the two equilibrium conditions together

Let

```math
E=e_1+e_2
```

denote total effort.

At equilibrium, the first-order conditions are

```math
\frac{V_1e_2}{E^2}=1,
\qquad
\frac{V_2e_1}{E^2}=1.
```

Equivalently,

```math
V_1e_2=E^2,
\qquad
V_2e_1=E^2.
```

### Step 1: Find the effort ratio

The two left sides must be equal:

```math
V_1e_2=V_2e_1.
```

Hence,

```math
\boxed{
\frac{e_1}{e_2}=\frac{V_1}{V_2}.
}
```

This is a central result.

If Alpha values the prize three times as much, Alpha chooses three times the equilibrium effort.

Let

```math
S=V_1+V_2.
```

The effort ratio implies

```math
e_1=\frac{V_1}{S}E,
\qquad
e_2=\frac{V_2}{S}E.
```

### Step 2: Find total effort

Substitute the expression for $e_2$ into player 1’s condition:

```math
V_1\left(\frac{V_2}{S}E\right)=E^2.
```

Since $E>0$, division by $E$ gives

```math
\boxed{
E^*=\frac{V_1V_2}{V_1+V_2}.
}
```

### Step 3: Find each effort

Multiply total effort by each player’s effort share:

```math
e_1^*
=
\frac{V_1}{V_1+V_2}
\frac{V_1V_2}{V_1+V_2},
```

```math
e_2^*
=
\frac{V_2}{V_1+V_2}
\frac{V_1V_2}{V_1+V_2}.
```

Thus,

```math
\boxed{
e_1^*=\frac{V_1^2V_2}{(V_1+V_2)^2},
\qquad
e_2^*=\frac{V_1V_2^2}{(V_1+V_2)^2}.
}
```

Both efforts are positive when both prize values are positive.

Every equilibrium in pure strategies must satisfy the two first-order conditions. Those conditions give only this pair.

Strict concavity proves that each effort is a best response. Therefore, this pair is the unique equilibrium in pure strategies.

## 6. Interpret the equilibrium

### Winning probabilities follow the value shares

For $r=1$, the effort share equals the probability of winning. Therefore,

```math
\boxed{
p_1^*=\frac{V_1}{V_1+V_2},
\qquad
p_2^*=\frac{V_2}{V_1+V_2}.
}
```

The player with the larger value has a larger probability of winning.

However, each player retains a positive probability when both values are positive.

### Each player receives a positive expected payoff

For player $i$,

```math
u_i^*
=
V_i\frac{V_i}{S}
-
\frac{V_i^2V_j}{S^2}.
```

Since $S-V_j=V_i$,

```math
\boxed{
u_i^*=\frac{V_i^3}{(V_1+V_2)^2}>0.
}
```

Thus, each player prefers its equilibrium effort to zero effort against the other player’s equilibrium effort.

### Equal values give a useful benchmark

If

```math
V_1=V_2=V,
```

then

```math
\boxed{
e_1^*=e_2^*=\frac V4,
\qquad
E^*=\frac V2.
}
```

Each player wins with probability $1/2$. Each receives expected payoff $V/4$.

For a common prize value of $100$, each player spends $25$. Total effort equals $50$.

Thus, total effort equals half the common prize value.

### A numerical example

Suppose Alpha values the permit at $120$. Beta values it at $40$.

The equilibrium outcomes are:

| Player | Prize value | Effort | Probability of winning | Expected payoff |
|---|---:|---:|---:|---:|
| Alpha | $120$ | $22.5$ | $0.75$ | $67.5$ |
| Beta | $40$ | $7.5$ | $0.25$ | $2.5$ |

Total effort is $30$.

We can check the marginal conditions directly:

```math
\frac{120(7.5)}{30^2}=1,
\qquad
\frac{40(22.5)}{30^2}=1.
```

Each player’s marginal benefit equals the unit cost.

Beta participates despite its smaller value. Its positive probability of winning gives enough expected benefit to justify its effort.

## 7. Separate prize asymmetry from prize scale

“More asymmetry” needs a precise definition.

The values can become less equal in several ways:

- Increase the larger value.
- Decrease the smaller value.
- Increase one value and decrease the other by the same amount.

These changes can produce different effort responses.

There is also a separate scale effect. If both prize values increase by the same factor $t>0$, then

```math
e_i^*(tV_1,tV_2)=t\,e_i^*(V_1,V_2).
```

Winning probabilities stay the same.

Thus, relative prize values determine effort shares. The scale of prize values also determines effort levels.

We first examine changes in one value. We then isolate asymmetry by holding the sum fixed.

## 8. Change one prize value at a time

Recall that

```math
e_i^*=\frac{V_i^2V_j}{(V_i+V_j)^2}.
```

### A larger own prize value increases own effort

Hold $V_j$ fixed. Then

```math
\boxed{
\frac{\partial e_i^*}{\partial V_i}
=
\frac{2V_iV_j^2}{(V_i+V_j)^3}>0.
}
```

A player always increases equilibrium effort when its own prize value increases alone.

The prize offers a larger benefit. This supports a larger effort cost.

This derivative compares complete equilibria. It allows the other player to choose a new equilibrium effort.

### A larger value for the other player has two possible effects

Hold $V_i$ fixed. Then

```math
\boxed{
\frac{\partial e_i^*}{\partial V_j}
=
\frac{V_i^2(V_i-V_j)}{(V_i+V_j)^3}.
}
```

The sign depends on the ordering of values:

| Condition | Effect of increasing $V_j$ on $e_i^\ast$ |
|---|---|
| $V_j\lt V_i$ | Own effort increases |
| $V_j=V_i$ | The derivative equals zero |
| $V_j>V_i$ | Own effort decreases |

If the other player values the prize less, its value increase makes the contest more equal. Player $i$ increases effort.

If the other player already values the prize more, another increase makes the contest less equal. Player $i$ decreases effort.

For a fixed own value, own effort is largest when the two values are equal.

### Total effort increases when either value increases alone

Since

```math
E^*=\frac{V_1V_2}{V_1+V_2},
```

we obtain

```math
\boxed{
\frac{\partial E^*}{\partial V_1}
=
\frac{V_2^2}{(V_1+V_2)^2}>0,
\qquad
\frac{\partial E^*}{\partial V_2}
=
\frac{V_1^2}{(V_1+V_2)^2}>0.
}
```

This gives a useful counterexample to an unconditional claim about asymmetry.

Start with

```math
(V_1,V_2)=(100,100).
```

Total effort is

```math
E^*=50.
```

Now increase only $V_1$ to $200$:

```math
E^*=\frac{200(100)}{300}
=\frac{200}{3}
\approx66.67.
```

The prize values become less equal, but total effort increases.

The change increases both prize asymmetry and prize scale.

## 9. Hold the sum of prize values fixed

This comparison isolates the effect of asymmetry.

Let $V_H$ denote the larger value. Let $V_L$ denote the smaller value.

Hold

```math
S=V_H+V_L
```

fixed.

Define the asymmetry measure

```math
d=\frac{V_H-V_L}{S},
\qquad 0\leq d\lt1.
```

Then

```math
V_H=\frac S2(1+d),
\qquad
V_L=\frac S2(1-d).
```

At $d=0$, the values are equal. A larger $d$ means greater asymmetry.

As $d$ approaches one, the smaller value approaches zero.

### Total effort decreases with asymmetry

Substitute these values into the total effort formula:

```math
E^*
=
\frac{\left[\frac S2(1+d)\right]
      \left[\frac S2(1-d)\right]}{S}.
```

Therefore,

```math
\boxed{
E^*(d)=\frac S4(1-d^2).
}
```

Its derivative is

```math
\boxed{
\frac{dE^*}{dd}=-\frac S2d.
}
```

For $d>0$, this derivative is negative.

Therefore, **total effort is largest when the two prize values are equal**:

```math
\boxed{
E_{\max}^*=\frac S4,
\qquad
V_H=V_L=\frac S2.
}
```

The reduction from this maximum is

```math
E_{\max}^*-E^*(d)=\frac S4d^2.
```

For example, $d=1/2$ reduces total effort by $`25\%`$ relative to equality.

### The player with the smaller value always reduces effort

Individual effort becomes

```math
e_L^*(d)
=
\frac S8(1-d)^2(1+d).
```

Differentiate:

```math
\boxed{
\frac{de_L^*}{dd}
=
-\frac S8(1-d)(1+3d)\lt0,
\qquad 0\leq d\lt1.
}
```

This player faces two changes.

Its own prize value decreases. The other player’s prize value increases.

Both changes reduce its equilibrium effort.

### The player with the larger value first increases effort, then decreases it

For this player,

```math
e_H^*(d)
=
\frac S8(1+d)^2(1-d).
```

Its derivative is

```math
\boxed{
\frac{de_H^*}{dd}
=
\frac S8(1+d)(1-3d).
}
```

Thus:

- Effort increases for $0\leq d\lt1/3$.
- Effort reaches its maximum at $d=1/3$.
- Effort decreases for $1/3\lt d\lt1$.

At the maximum,

```math
\frac{V_H}{V_L}
=
\frac{1+d}{1-d}
=
\frac{4/3}{2/3}
=2.
```

Therefore,

```math
\boxed{
\text{With the sum fixed, }e_H^*
\text{ is largest when }V_H=2V_L.
}
```

The maximum effort is

```math
e_{H,\max}^*=\frac{4S}{27}.
```

### Explain the change in simple terms

Near equality, the increase in $V_H$ gives player $H$ a stronger reason to spend.

Player $L$ reduces effort because its prize value decreases.

Initially, player $H$ increases effort. Player $L$’s reduction is larger, so total effort decreases.

With a sufficiently large value gap, player $L$ uses very little effort.

Player $H$ can then obtain a large probability of winning with less effort. Its equilibrium effort also decreases.

These effects produce the maximum at $V_H=2V_L$.

The plot below holds $S=120$. Its horizontal axis shows $100d$.

[![Equilibrium effort as prize asymmetry increases](docs/078_tullock_rent_seeking_contest/preview.svg)](https://navidrezazad.github.io/Game_Theory/078_tullock_rent_seeking_contest/)

## 10. Distinguish effort levels from effort shares

The limit under extreme asymmetry reveals an important feature.

With $S$ fixed, let $d\to1$. Then

```math
V_H\to S,
\qquad
V_L\to0.
```

The equilibrium efforts satisfy

```math
e_H^*\to0,
\qquad
e_L^*\to0.
```

However, the winning probabilities satisfy

```math
p_H^*=\frac{1+d}{2}\to1,
\qquad
p_L^*=\frac{1-d}{2}\to0.
```

Player $H$ becomes almost certain to win while its effort approaches zero.

There is no contradiction.

**The probability of winning depends on the effort share. The cost depends on the effort level.**

Both efforts can become small while one player supplies almost all the effort.

A different limit gives a different result. Hold $V_L>0$ fixed and let $V_H\to\infty$. Then

```math
e_H^*\to V_L,
\qquad
e_L^*\to0,
\qquad
E^*\to V_L.
```

This difference explains why every asymmetry comparison must state what stays fixed.

## 11. A technical note about zero prize values

The main result assumes strictly positive prize values.

If both values equal zero, both players choose zero effort.

If exactly one value equals zero, the tie convention matters.

Under a fair tie, no Nash equilibrium exists in that case. The player with zero value chooses zero effort.

The player with positive value wants to win through a small positive effort. But any positive effort can be reduced while preserving certain victory.

Zero effort also fails to maximize payoff because a small positive effort improves the winning probability.

Thus, the positive-value formulas describe a limit as a value approaches zero. The endpoint requires a separate equilibrium check.
