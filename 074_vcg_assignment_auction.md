# 74. VCG Assignment Auction

## Problem statement

There are $n$ bidders and $m$ heterogeneous items, with bidder $i$’s value $v_{ij}$ for item $j$. Each bidder may receive at most one item. Find the welfare-maximizing assignment and compute VCG payments in a specified numerical valuation matrix.

## Solution

**Choose the feasible assignment with the greatest total value. Each bidder then pays the value that the other bidders lose because that bidder participates.**

VCG means **Vickrey–Clarke–Groves**. We use its standard **Clarke pivot payment rule**.

Your message does not include a numerical valuation matrix. The example below shows the complete calculation.

## 1. The story: two spaces at a campus fair

A campus fair has two display spaces, $A$ and $B$. Ada, Ben, and Chen each want a space.

Each person can receive at most one space. Each space can go to at most one person.

The spaces have different locations. Thus, each person can have a different value for each space.

Suppose their values are:

| Bidder | Name | Value for $A$ | Value for $B$ |
| --- | --- | ---: | ---: |
| 1 | Ada | 10 | 9 |
| 2 | Ben | 8 | 4 |
| 3 | Chen | 7 | 1 |

All numbers use the same money unit. The valuation matrix is

```math
V=
\begin{pmatrix}
10&9\\[0pt]
8&4\\[0pt]
7&1
\end{pmatrix}.
```

Ada has the highest value for both spaces. However, she can receive only one.

Ada values $A$ only slightly more than $B$. Ben has a stronger preference for $A$. The assignment must account for these differences.

We must answer two questions:

1. Who receives each space?

2. How much does each bidder pay?

The assignment rule answers the first question. The VCG payment rule answers the second.

### Three terms

We will use these terms throughout the solution:

| Term | Meaning |
| --- | --- |
| **Value** | The benefit that a bidder gets from an item, measured in money. |
| **Welfare** | The sum of the values of the assigned items to their recipients. |
| **Utility** | A bidder’s received value minus that bidder’s payment. |

For example, a bidder who receives value $9$ and pays $3$ has utility

```math
u=9-3=6.
```

Assume that receiving no item has value zero. Also assume that the seller has no item cost.

Each bidder cares about their own item and payment. Their utility follows the rule above.

## 2. Write the assignment problem

Let

```math
x_{ij}=
\begin{cases}
1,&\text{if bidder }i\text{ receives item }j,\\[0pt]
0,&\text{otherwise}.
\end{cases}
```

The variables must satisfy three conditions.

### Each bidder receives at most one item

```math
\sum_{j=1}^{m}x_{ij}\leq 1
\qquad\text{for every bidder }i.
```

### Each item goes to at most one bidder

```math
\sum_{i=1}^{n}x_{ij}\leq 1
\qquad\text{for every item }j.
```

### Items cannot be divided

```math
x_{ij}\in\{0,1\}.
```

An assignment that satisfies these conditions is **feasible**. Let $\mathcal X$ be the set of feasible assignments.

The value that bidder $i$ receives under assignment $x$ is

```math
v_i(x)=\sum_{j=1}^{m}v_{ij}x_{ij}.
```

The welfare is

```math
W(x)=\sum_{i=1}^{n}v_i(x)
=\sum_{i=1}^{n}\sum_{j=1}^{m}v_{ij}x_{ij}.
```

Therefore, choose

```math
\boxed{
x^*\in
\arg\max_{x\in\mathcal X}
\sum_{i=1}^{n}\sum_{j=1}^{m}v_{ij}x_{ij}.
}
```

The notation $\arg\max$ means “an assignment that gives the largest objective value.”

Write the resulting maximum welfare as

```math
\boxed{
W^*=\sum_{i=1}^{n}\sum_{j=1}^{m}v_{ij}x_{ij}^*.
}
```

For this calculation, assume that bidders report their true values. We prove the incentive for truthful reporting below.

## 3. Find the best assignment in the example

All six values are positive. Thus, an optimal assignment uses both spaces.

To see why, suppose a space remains unused. At least one bidder also remains without a space. Assigning that space to that bidder increases welfare.

There are six assignments that use both spaces:

| Recipient of $A$ | Recipient of $B$ | Welfare |
| --- | --- | ---: |
| Ada | Ben | $10+4=14$ |
| Ada | Chen | $10+1=11$ |
| **Ben** | **Ada** | **$8+9=17$** |
| Ben | Chen | $8+1=9$ |
| Chen | Ada | $7+9=16$ |
| Chen | Ben | $7+4=11$ |

The unique best assignment is

```math
\boxed{
A\longrightarrow \text{Ben},
\qquad
B\longrightarrow \text{Ada},
\qquad
\text{Chen receives no item}.
}
```

Its assignment matrix is

```math
x^*=
\begin{pmatrix}
0&1\\[0pt]
1&0\\[0pt]
0&0
\end{pmatrix}.
```

Therefore,

```math
\boxed{W^*=8+9=17.}
```

### Why does Ada receive her second-choice space?

Compare these two assignments:

```math
(A\to\text{Ada},\ B\to\text{Ben})
```

and

```math
(A\to\text{Ben},\ B\to\text{Ada}).
```

Moving Ada from $A$ to $B$ reduces her value by

```math
10-9=1.
```

Moving Ben from $B$ to $A$ increases his value by

```math
8-4=4.
```

The net increase is

```math
4-1=3.
```

This change raises welfare from $14$ to $17$.

**The one-item limit links the assignment decisions across items.** A choice for one item changes the options for the other items.

## 4. Define the VCG payment

For each bidder $i$, compare two situations:

- The best assignment when bidder $i$ is absent.

- The chosen assignment when bidder $i$ is present.

In both situations, count only the values received by the **other bidders**.

This difference is the bidder’s **externality**. The Clarke pivot rule charges that amount. [cs.cornell.edu](https://www.cs.cornell.edu/~rafael/networks-html/chapter10.html?utm_source=chatgpt.com)

### First quantity: best welfare without bidder $i$

Let $\mathcal X_{-i}$ contain the feasible assignments that give bidder $i$ no item.

Define

```math
W_{-i}^*
=
\max_{x\in\mathcal X_{-i}}
\sum_{k\ne i}\sum_{j=1}^{m}v_{kj}x_{kj}.
```

To compute this quantity:

1. Remove bidder $i$’s row.

2. Keep every item column.

3. Solve the assignment problem again.

The remaining bidders can change items.

### Second quantity: others’ value in the original assignment

The other bidders receive total value

```math
\sum_{k\ne i}\sum_{j=1}^{m}v_{kj}x_{kj}^*.
```

Since bidder $i$ receives value $v_i(x^*)$, this quantity also equals

```math
W^*-v_i(x^*).
```

### Payment formula

Subtract the second quantity from the first:

```math
\boxed{
p_i
=
W_{-i}^*
-
\sum_{k\ne i}\sum_{j=1}^{m}v_{kj}x_{kj}^*.
}
```

The convenient calculation form is

```math
\boxed{
p_i=W_{-i}^*-\bigl(W^*-v_i(x^*)\bigr).
}
```

In words,

```math
\boxed{
\text{Payment}
=
\text{best value for others without you}
-
\text{value for others with you}.
}
```

Use values **before payments** in this calculation.

## 5. Compute each payment

The original assignment gives $B$ to Ada and $A$ to Ben. Its welfare is $17$.

### Ada’s payment

Remove Ada. Ben and Chen remain.

Their values are:

| Bidder | $A$ | $B$ |
| --- | ---: | ---: |
| Ben | 8 | 4 |
| Chen | 7 | 1 |

Compare the two assignments that use both items:

```math
A\to\text{Ben},\quad B\to\text{Chen}
\quad\Rightarrow\quad
8+1=9,
```

```math
A\to\text{Chen},\quad B\to\text{Ben}
\quad\Rightarrow\quad
7+4=11.
```

Thus,

```math
W_{-1}^*=11.
```

In the original assignment, the other bidders receive:

- Ben: value $8$.

- Chen: value $0$.

Their total value is $8$. Therefore,

```math
\boxed{p_1=11-8=3.}
```

The same calculation follows from the compact formula:

```math
p_1
=
W_{-1}^*-\bigl(W^*-v_1(x^*)\bigr)
=
11-(17-9)
=
3.
```

#### What does the payment of 3 mean?

When Ada leaves, Ben moves from $A$ to $B$. Ben’s value falls by $4$.

Chen then receives $A$. Chen’s value rises by $7$.

The net increase for the other bidders is

```math
7-4=3.
```

Ada therefore pays $3$.

This example shows why we must solve the assignment again. Keeping Ben on $A$ would miss the best available assignment.

It also shows that the externality measures a **total** effect. The effects on individual bidders can have different signs.

### Ben’s payment

Remove Ben. Ada and Chen remain.

Their values are:

| Bidder | $A$ | $B$ |
| --- | ---: | ---: |
| Ada | 10 | 9 |
| Chen | 7 | 1 |

Compare:

```math
A\to\text{Ada},\quad B\to\text{Chen}
\quad\Rightarrow\quad
10+1=11,
```

```math
A\to\text{Chen},\quad B\to\text{Ada}
\quad\Rightarrow\quad
7+9=16.
```

Thus,

```math
W_{-2}^*=16.
```

In the original assignment, Ada receives value $9$, and Chen receives value $0$.

Therefore,

```math
\boxed{p_2=16-9=7.}
```

Equivalently,

```math
p_2=16-(17-8)=7.
```

Ben’s presence prevents Chen from receiving $A$. Ada keeps $B$ in both situations.

Thus, the other bidders lose total value $7$ when Ben participates.

### Chen’s payment

Remove Chen. Ada and Ben remain.

Their best assignment is still

```math
A\to\text{Ben},
\qquad
B\to\text{Ada}.
```

Therefore,

```math
W_{-3}^*=17.
```

In the original assignment, Ada and Ben already receive total value $17$.

Thus,

```math
\boxed{p_3=17-17=0.}
```

Chen receives no item and pays zero.

## 6. Record the result and check the totals

The complete outcome is:

| Bidder | Assigned item | Received value | VCG payment | Utility |
| --- | --- | ---: | ---: | ---: |
| Ada | $B$ | 9 | 3 | $9-3=6$ |
| Ben | $A$ | 8 | 7 | $8-7=1$ |
| Chen | None | 0 | 0 | 0 |
| **Total** |  | **17** | **10** | **7** |

Hence,

```math
\boxed{(p_1,p_2,p_3)=(3,7,0)}
```

and

```math
\boxed{(u_1,u_2,u_3)=(6,1,0).}
```

The seller receives revenue

```math
R=3+7+0=10.
```

The bidders receive total utility

```math
6+1+0=7.
```

Together,

```math
\underbrace{7}_{\text{bidder utility}}
+
\underbrace{10}_{\text{seller revenue}}
=
\underbrace{17}_{\text{welfare}}.
```

Payments transfer money from bidders to the seller. This transfer explains why payments do not reduce the total welfare defined here.

The seller collects the VCG payments. The formula does not require payments to individual losing bidders.

### A useful identity

Start with the utility definition:

```math
u_i=v_i(x^*)-p_i.
```

Insert the payment formula:

```math
\begin{aligned}
u_i
&=
v_i(x^*)
-
\left[
W_{-i}^*-\bigl(W^*-v_i(x^*)\bigr)
\right]\\[0pt]
&=W^*-W_{-i}^*.
\end{aligned}
```

Therefore, under truthful reports,

```math
\boxed{u_i=W^*-W_{-i}^*.}
```

A bidder’s utility equals the increase in maximum welfare caused by that bidder’s participation.

For Ada,

```math
u_1=17-11=6.
```

Her payment is $3$. Her contribution to maximum welfare is $6$.

These quantities answer different questions.

## 7. Why truthful reporting is best

A payment rule must account for strategic behavior. A bidder might report false values to obtain a different item.

VCG makes truthful reporting a **weakly dominant strategy**. This means that no false report gives greater utility, for any fixed reports from the other bidders.

### First, try a false report in the example

Suppose Ada reports

```math
b_1=(20,0)
```

instead of her true values

```math
v_1=(10,9).
```

Ben and Chen keep their original reports.

The auction now chooses

```math
A\to\text{Ada},
\qquad
B\to\text{Ben}.
```

Its reported welfare is

```math
20+4=24.
```

Without Ada, the other bidders can still obtain maximum welfare $11$.

With Ada in this new assignment, the other bidders receive value $4$.

Thus, Ada pays

```math
p_1=11-4=7.
```

Her true value for $A$ is $10$. Her actual utility is

```math
u_1=10-7=3.
```

Truthful reporting gave her utility $6$. This false report reduces her utility.

One example cannot prove the general result. We now give the proof.

### The general proof

Use $v_{ij}$ for true values and $b_{ij}$ for reported values.

Define

```math
b_i(x)=\sum_j b_{ij}x_{ij}.
```

The auction chooses

```math
x(b)\in\arg\max_{x\in\mathcal X}\sum_k b_k(x).
```

Fix the other bidders’ reports, $b_{-i}$. Define

```math
H_i(b_{-i})
=
\max_{x\in\mathcal X_{-i}}
\sum_{k\ne i}b_k(x).
```

This quantity does not depend on bidder $i$’s report.

Under the VCG payment rule,

```math
p_i(b)
=
H_i(b_{-i})
-
\sum_{k\ne i}b_k(x(b)).
```

Therefore, bidder $i$’s true utility is

```math
\begin{aligned}
u_i(b)
&=v_i(x(b))-p_i(b)\\[0pt]
&=
\underbrace{
v_i(x(b))+\sum_{k\ne i}b_k(x(b))
}_{\text{depends on the chosen assignment}}
-
\underbrace{H_i(b_{-i})}_{\text{fixed}}.
\end{aligned}
```

A truthful report sets $b_i=v_i$. The auction then maximizes the first bracket over every feasible assignment.

Every false report also produces a feasible assignment. Thus, no false report can give greater utility.

Formally, for every alternative report $\widehat b_i$,

```math
\boxed{
u_i(v_i,b_{-i})
\geq
u_i(\widehat b_i,b_{-i}).
}
```

This proves weak dominance. The proof also allows false reports from the other bidders. [timroughgarden.org](https://timroughgarden.org/f13/l/l7.pdf?utm_source=chatgpt.com)

“Weakly” allows equality. Some false reports can produce the same utility as a truthful report.

Also, a bidder’s report can change their assignment and payment. The term that excludes their report is $H_i(b_{-i})$.

## 8. Prove three useful checks

These checks help detect calculation errors.

### Check 1: payments are nonnegative

Remove bidder $i$ from the original assignment. Leave that bidder’s item unused.

The other bidders can keep their original items. This gives a feasible assignment without bidder $i$.

Therefore,

```math
W_{-i}^*\geq W^*-v_i(x^*).
```

Subtract the right side:

```math
\boxed{p_i\geq 0.}
```

### Check 2: a truthful bidder pays at most their received value

The auction can leave bidder $i$ unassigned and use the best assignment for everyone else.

Therefore,

```math
W^*\geq W_{-i}^*.
```

It follows that

```math
p_i
=
W_{-i}^*-W^*+v_i(x^*)
\leq v_i(x^*).
```

Together, the two checks give

```math
\boxed{0\leq p_i\leq v_i(x^*).}
```

Consequently,

```math
u_i=v_i(x^*)-p_i\geq 0.
```

This property is called **individual rationality**. A truthful bidder receives utility at least equal to the zero outside option.

### Check 3: an unassigned bidder pays zero

If bidder $i$ receives no item, then

```math
v_i(x^*)=0.
```

The payment bounds become

```math
0\leq p_i\leq 0.
```

Hence,

```math
\boxed{p_i=0.}
```

This proves the result used for Chen. It also reduces the number of calculations needed for a large auction.

## 9. Connect VCG to the second-price auction

Suppose there is only one item.

Let bidder $i$ win. Every other bidder receives value zero in the chosen assignment.

Without bidder $i$, the best remaining bidder receives the item. Thus,

```math
p_i
=
\max\left(\{0\}\cup\{v_{k1}:k\ne i\}\right).
```

The winner pays the highest competing value. This is the usual second-price auction.

For multiple items, the remaining bidders can change items. The payment must account for those changes.

In our example, the second-largest value in column $B$ is $4$. Ada receives $B$ and pays $3$.

The payment of $3$ follows from the best assignment of **both** items after Ada leaves.

## 10. Use this procedure for any matrix

For a small matrix, list feasible assignments. For a large matrix, use a maximum weight bipartite matching algorithm.

In that representation, bidders and items form two groups of vertices. The edge from bidder $i$ to item $j$ has weight $v_{ij}$.

Choose edges with no shared endpoint. Maximize their total weight. This gives the required assignment. [cs.cornell.edu](https://www.cs.cornell.edu/~rafael/networks-html/chapter10.html?utm_source=chatgpt.com)

### Calculation procedure

1. **Find the best assignment.**<br>
   Maximize total value subject to the assignment constraints.

2. **Record the maximum welfare.**<br>
   Call this value $W^*$.

3. **Record each bidder’s received value.**<br>
   Use $v_i(x^*)=0$ for an unassigned bidder.

4. **Remove one winning bidder.**<br>
   Keep all original items.

5. **Solve the remaining assignment problem.**<br>
   Record its maximum welfare as $W_{-i}^*$.

6. **Compute that bidder’s payment.**

   $
   p_i=W_{-i}^*-\bigl(W^*-v_i(x^*)\bigr).
   $

7. **Repeat for every other winning bidder.**

8. **Set every unassigned bidder’s payment to zero.**

9. **Check payments and utilities.**

   $
   0\leq p_i\leq v_i(x^*),
   \qquad
   u_i=W^*-W_{-i}^*.
   $

This procedure needs at most

```math
1+\min(n,m)
```

assignment solves: one original solve and one solve for each winner.

Use a fixed rule when assignments tie. Each solve must find an exact maximum for the stated truthfulness proof.

### A worksheet for the numerical answer

For each bidder, fill in this row:

| Bidder | Received item | Received value | $W_{-i}^*$ | Others’ original value | Payment |
| --- | --- | ---: | ---: | ---: | ---: |
| $i$ | $j$ or none | $v_i(x^*)$ | Solve without $i$ | | $i$ | $j$ or none | $v_i(x^*)$ | Solve without $i$ | W^*-v_i(x^*)`$ | | $i$ | $j$ or none | $v_i(x^*)$ | Solve without $i$ | | $i$ | $j$ or none | $v_i(x^*)$ | Solve without $i$ | W^*-v_i(x^*)`$ | W_{-i}^*-W^*+v_i(x^*)`$ |

**The crucial operation is to remove one bidder and solve the whole assignment again.** That operation gives the externality and, therefore, the VCG payment.
