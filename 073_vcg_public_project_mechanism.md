# 73. VCG Public-Project Mechanism

## Problem statement

A public project costs $C$. Agent $i$ privately values the completed project at $v_i$. Design the Vickrey–Clarke–Groves decision and transfer rule, determine when the project is built, and compute payments for a given vector of reported values.

## Solution

**Build the project when the total reported value is at least its cost.** Use a fixed rule that selects construction at equality.

For nonnegative reports, an agent pays only when its report changes the decision from no construction to construction. The payment equals the gap between the project cost and the total value reported by the other agents. This is the **Clarke pivot version of VCG**. [conferences.mpi-inf.mpg.de](https://conferences.mpi-inf.mpg.de/adfocs-24/material/Elias/lecture1.pdf?utm_source=chatgpt.com)

Your question gives no numerical cost or report vector. The worked example uses

```math
C=100,
\qquad
\mathbf b=(70,40,20).
```

Here, $b_i$ denotes the reported value of agent $i$.

## 1. The story: A town needs a bridge

A town must decide whether to build a bridge. Every resident can use the bridge after construction.

The town knows the construction cost. Each resident knows how much the bridge is worth to them. The town cannot directly observe these private values.

Three residents submit reports:

| Resident | Reported value |
| --- | ---: |
| Ava | $70$ |
| Ben | $40$ |
| Cleo | $20$ |

The bridge costs $100$. All amounts use the same money unit.

The reports total $130$. Thus, the reported benefit exceeds the cost by $30$. Construction appears to be a good choice.

But the town also needs a payment rule. Each resident can select a report to improve their own result. The payment rule must make a truthful report a best choice.

A **mechanism** specifies the project decision and the payments. VCG connects these two parts through a simple idea:

> Each agent pays for the loss that its participation causes the other participants.

For this problem, the other participants include the project operator. The operator bears the construction cost. This cost is essential to the payment calculation.

A reported value describes a benefit. It does not promise a payment of that amount. The mechanism calculates each payment separately.

## 2. The mathematical model

There are $n$ agents. The project has a known cost $C>0$.

The main case uses nonnegative true values and reports:

```math
v_i\ge 0,
\qquad
b_i\ge 0.
```

A later section covers negative values.

### The notation

| Symbol | Meaning |
| --- | --- |
| $v_i$ | True value of agent $i$ for the completed project |
| $b_i$ | Value that agent $i$ reports |
| $x$ | Project decision: $1$ means construction, and $0$ means no construction |
| $p_i$ | Payment from agent $i$ to the mechanism |
| $t_i$ | Transfer from the mechanism to agent $i$, so $t_i=-p_i$ |
| $S$ | Total reported value, $\sum_j b_j$ |
| $S_{-i}$ | Total reported value of all agents except $i$, $\sum_{j\ne i}b_j$ |

The subscript $-i$ means “all agents except agent $i$.” Therefore,

```math
S_{-i}=S-b_i.
```

### Utility

Assume **quasilinear utility**:

```math
\boxed{u_i=v_i x-p_i.}
```

Utility is the value of the outcome to the agent, after payment. One additional unit of payment reduces utility by one unit.

If the town builds, the agent receives value $v_i$. If the town does not build, the agent receives project value zero. This is the standard utility model for VCG. [cs.cornell.edu](https://www.cs.cornell.edu/~rafael/networks-html/chapter10.html?utm_source=chatgpt.com)

The project operator receives the payments and pays the construction cost. Its net balance is

```math
\Pi_0=\sum_i p_i-Cx.
```

Assume that the mechanism can enforce the required payments. Also assume that the construction cost remains $C$ in every comparison.

## 3. The decision rule

### Total benefit after cost

**Social surplus** means total project value minus the project cost.

Payments move money between the agents and the operator. Thus, payments cancel when we add their utilities:

```math
\begin{aligned}
\sum_i u_i+\Pi_0
&=
\sum_i(v_i x-p_i)+\sum_i p_i-Cx\\[0pt]
&=
x\left(\sum_i v_i-C\right).
\end{aligned}
```

The two possible outcomes have these social surpluses:

```math
W(0;\mathbf v)=0,
\qquad
W(1;\mathbf v)=\sum_i v_i-C.
```

An **efficient decision** selects the outcome with the greatest social surplus.

The town does not know the true values. It therefore applies this comparison to the reports.

### The VCG choice

The reported social surplus is

```math
\widehat W(x;\mathbf b)
=
x\left(\sum_i b_i-C\right)
=
x(S-C).
```

The mechanism selects

```math
x^*(\mathbf b)
\in
\mathop{\mathrm{arg}\,\mathrm{max}}\limits_{x\in\{0,1\}}
x(S-C).
```

The notation $\text{arg max}$ selects a value of $x$ that gives the largest expression.

With construction at equality, the rule is

```math
\boxed{
x^*(\mathbf b)=
\begin{cases}
1,&\displaystyle \sum_i b_i\ge C,\\[2mm]
0,&\displaystyle \sum_i b_i\lt C.
\end{cases}
}
```

At equality, both outcomes give reported surplus zero. Either choice can form a valid VCG rule. We use construction at equality throughout this explanation.

If all agents report their true values, the condition becomes

```math
\boxed{\text{Build if and only if }\sum_i v_i\ge C.}
```

Thus, truthful reports produce an efficient decision.

## 4. Derivation of the Clarke pivot payment

The payment calculation uses a separate comparison for each agent.

For agent $i$, the town temporarily excludes that agent’s value. It keeps all other reports. It also keeps the full construction cost.

**Excluding one agent’s value does not reduce the construction cost.** The standard public-project model represents this cost through the project operator. [cs.cmu.edu](https://www.cs.cmu.edu/~sandholm/cs15-892F13/algorithmic-game-theory.pdf?utm_source=chatgpt.com)

### Step 1: Calculate the best result without agent $i$

The other agents report total value $S_{-i}$.

Their combined net value, including the operator’s construction cost, is

```math
W_{-i}(x)=x(S_{-i}-C).
```

There are two possibilities:

| Decision | Net value for the other agents and the operator |
| --- | ---: |
| No construction | $0$ |
| Construction | $S_{-i}-C$ |

Their best available net value is therefore

```math
\boxed{
H_i(\mathbf b_{-i})
=
\max\{0,S_{-i}-C\}.
}
```

The symbol $\mathbf b_{-i}$ denotes the reports of all agents except $i$.

### Step 2: Calculate their result under the actual decision

The actual decision is $x^*(\mathbf b)$. Under this decision, the same group receives net value

```math
W_{-i}(x^*)=(S_{-i}-C)x^*.
```

These calculations use project values and construction cost. They exclude the VCG payments, which the mechanism calculates from this comparison.

### Step 3: Charge the difference

The Clarke pivot payment equals the group’s best available net value minus its net value under the actual decision:

```math
p_i(\mathbf b)
=
H_i(\mathbf b_{-i})-W_{-i}(x^*).
```

This difference is the agent’s **externality**. Here, externality means the loss in net value that the agent causes the other participants. [cs.cornell.edu](https://www.cs.cornell.edu/~rafael/networks-html/chapter10.html?utm_source=chatgpt.com)

Substitution gives the full formula:

```math
\boxed{
p_i(\mathbf b)
=
\max\{0,S_{-i}-C\}
-
(S_{-i}-C)x^*(\mathbf b).
}
```

A maximum is at least as large as each available value. Thus,

```math
p_i(\mathbf b)\ge 0.
```

If a transfer means money that the agent receives, reverse the sign:

```math
\boxed{
t_i(\mathbf b)
=
(S_{-i}-C)x^*(\mathbf b)
-
\max\{0,S_{-i}-C\}.
}
```

The payment and transfer formulas describe the same money flow.

## 5. The simple payment rule

For nonnegative reports, three cases explain the full formula.

### Case A: The town does not build

Suppose

```math
S\lt C.
```

Because reports are nonnegative,

```math
S_{-i}\le S\lt C.
```

Therefore, $H_i=0$. Also, $x^*=0$. The payment is

```math
p_i=0.
```

Every agent pays zero.

### Case B: The town builds, and the other reports already justify construction

Suppose

```math
S_{-i}\ge C.
```

The town selects construction even when the comparison excludes agent $i$. The best result without agent $i$ equals the result under the actual decision.

Thus,

```math
p_i
=
(S_{-i}-C)-(S_{-i}-C)
=
0.
```

The agent receives the public benefit and pays zero.

### Case C: The town builds because agent $i$ supplies the missing reported value

Suppose

```math
S_{-i}\lt C\le S.
```

Without agent $i$, the best decision is no construction. This gives the other participants net value zero.

With agent $i$, the town builds. The other participants then have net value

```math
S_{-i}-C\lt 0.
```

The payment covers this loss:

```math
p_i=0-(S_{-i}-C)=C-S_{-i}.
```

An agent is **pivotal** when its report changes the decision in this comparison. For nonnegative reports, a positive payment occurs exactly when

```math
\boxed{S_{-i}\lt C\le S.}
```

Several agents can be pivotal for the same project. Each comparison excludes one agent at a time.

### The resulting rule

```math
\boxed{
p_i(\mathbf b)=
\begin{cases}
\displaystyle
\max\left\{0,\ C-\sum_{j\ne i}b_j\right\},
&\displaystyle \sum_j b_j\ge C,\\[4mm]
0,
&\displaystyle \sum_j b_j\lt C.
\end{cases}
}
```

Equivalently,

```math
\boxed{
p_i(\mathbf b)
=
x^*(\mathbf b)\max\{0,C-S_{-i}\}.
}
```

The gap uses other agents’ **reported values**. Those values are benefits in the calculation. They are not payments already collected.

## 6. Worked example

Let

```math
C=100,
\qquad
\mathbf b=(70,40,20).
```

### The decision

The total report is

```math
S=70+40+20=130.
```

Since $130\ge100$, the town builds:

```math
x^*=1.
```

The reported social surplus is

```math
S-C=130-100=30.
```

### The payments

| Agent | Report $b_i$ | Other reports $S_{-i}$ | Decision without this agent’s value | Payment $p_i$ |
| --- | ---: | ---: | --- | ---: |
| Ava | $70$ | $40+20=60$ | No construction | $100-60=40$ |
| Ben | $40$ | $70+20=90$ | No construction | $100-90=10$ |
| Cleo | $20$ | $70+40=110$ | Construction | $0$ |

Ava is pivotal. Without her value, the other reported benefits fall $40$ below the construction cost. Her payment is $40$.

Ben is also pivotal. Without his value, the other reported benefits fall $10$ below the cost. His payment is $10$.

Cleo pays zero. The other reports already total $110$. Her report does not change the construction decision.

The full pivot calculation confirms Cleo’s payment:

```math
p_3
=
\max\{0,110-100\}-(110-100)
=
10-10
=
0.
```

Thus,

```math
\boxed{\mathbf p=(40,10,0).}
```

Under the convention that transfers go to the agents,

```math
\boxed{\mathbf t=(-40,-10,0).}
```

### Utilities under truthful reports

The payment calculation works for any reports. To calculate the following utilities, assume that the reports equal the true values:

```math
\mathbf v=\mathbf b=(70,40,20).
```

Then

```math
\begin{aligned}
u_1&=70-40=30,\\[0pt]
u_2&=40-10=30,\\[0pt]
u_3&=20-0=20.
\end{aligned}
```

Therefore,

```math
\boxed{\mathbf u=(30,30,20).}
```

Cleo receives positive utility despite a zero payment. Her payment reflects her effect on the decision.

## 7. Why a truthful report is a best choice

The VCG mechanism makes truthful reporting a **weakly dominant strategy**. This means that no other report gives an agent higher utility, for any fixed reports from the other agents. Some other reports can give equal utility. [cs.cmu.edu](https://www.cs.cmu.edu/~sandholm/cs15-892F13/algorithmic-game-theory.pdf?utm_source=chatgpt.com)

There are two useful ways to understand this result.

### A. The threshold explanation

Fix the reports of all agents except $i$.

Define

```math
\boxed{\tau_i=\max\{0,C-S_{-i}\}.}
```

This is the **threshold value** for agent $i$.

If $S_{-i}\lt C$, the agent faces two possible results:

```math
\begin{array}{c|c|c}
\text{Report}&\text{Decision}&\text{Payment}\\[0pt]
\hline
b_i\lt \tau_i&\text{No construction}&0\\[0pt]
b_i\ge\tau_i&\text{Construction}&\tau_i
\end{array}
```

The agent’s report can select between these results. It cannot change the payment for construction while the other reports remain fixed.

The agent’s true value determines which result is better.

| True value | Preferred result | Utility from a truthful report |
| --- | --- | ---: |
| $v_i>\tau_i$ | Construction | $v_i-\tau_i>0$ |
| $v_i\lt \tau_i$ | No construction | $0$ |
| $v_i=\tau_i$ | Either result | $0$ |

A truthful report selects a preferred result in every case.

If $S_{-i}\ge C$, the town builds for every nonnegative report by agent $i$. The agent pays zero for every such report.

#### Ava’s threshold

In the example, the other reports total $60$. Thus,

```math
\tau_1=100-60=40.
```

Ava’s true value is $70$.

If Ava reports $90$, her payment remains $40$. If Ava reports $40$, her payment also remains $40$.

If Ava reports $39$, the town cancels construction. Her utility then falls from $30$ to zero.

Ava can change her report without changing her result. She cannot improve her result through a false report.

### B. The formal proof

Fix $\mathbf b_{-i}$. Let agent $i$ have true value $v_i$.

Substitute the pivot payment into utility:

```math
\begin{aligned}
u_i
&=v_i x^*-p_i\\[0pt]
&=v_i x^*-
\left[H_i-(S_{-i}-C)x^*\right]\\[0pt]
&=
(v_i+S_{-i}-C)x^*-H_i.
\end{aligned}
```

Therefore,

```math
\boxed{
u_i=(v_i+S_{-i}-C)x^*-H_i.
}
```

Both $S_{-i}$ and $H_i$ depend only on the other reports. Agent $i$ cannot change either quantity through its own report.

Thus, the agent wants the mechanism to select an $x$ that maximizes

```math
(v_i+S_{-i}-C)x.
```

When the agent reports $b_i=v_i$, the mechanism selects exactly such an $x$:

```math
x^*(v_i,\mathbf b_{-i})
\in
\mathop{\mathrm{arg}\,\mathrm{max}}\limits_{x\in\{0,1\}}
(v_i+S_{-i}-C)x.
```

Any other report can only select another available outcome. That outcome cannot give a larger value of the expression.

For every alternative report $r_i$,

```math
\boxed{
\begin{aligned}
&v_i x^*(v_i,\mathbf b_{-i})
-p_i(v_i,\mathbf b_{-i})\\[0pt]
&\qquad\ge
v_i x^*(r_i,\mathbf b_{-i})
-p_i(r_i,\mathbf b_{-i}).
\end{aligned}
}
```

This proves weak dominance.

The proof does not require the other reports to be true. It also does not require agent $i$ to know those reports.

### The broader VCG family

VCG permits a more general payment rule:

```math
p_i^h(\mathbf b)
=
h_i(\mathbf b_{-i})
-
(S_{-i}-C)x^*(\mathbf b).
```

The function $h_i$ can depend on other agents’ reports. It must not depend on $b_i$.

The same proof applies because $h_i$ remains constant when agent $i$ changes its report. The Clarke pivot choice is

```math
h_i(\mathbf b_{-i})=\max\{0,S_{-i}-C\}.
```

This choice fixes the payment level through the comparison without agent $i$. [cs.cornell.edu](https://www.cs.cornell.edu/~rafael/networks-html/chapter10.html?utm_source=chatgpt.com)

### Nonnegative utility under a truthful report

For nonnegative values, the Clarke pivot rule also gives **individual rationality**. Here, this means that truthful utility is at least zero.

If the town does not build, utility is zero.

If the town builds after a truthful report by agent $i$, then

```math
v_i+S_{-i}\ge C.
```

Therefore,

```math
p_i=\max\{0,C-S_{-i}\}\le v_i.
```

It follows that

```math
u_i=v_i-p_i\ge0.
```

The agent’s payment cannot exceed its true value when it reports truthfully.

## 8. The funding problem

**Budget balance** requires the payments to equal the actual construction cost:

```math
\sum_i p_i=Cx^*.
```

Clarke pivot payments do not guarantee budget balance. An efficient project can collect too little money to cover its cost. [timroughgarden.org](https://timroughgarden.org/overview.html?utm_source=chatgpt.com)

### The example leaves a funding gap

The payments are

```math
\mathbf p=(40,10,0).
```

Total revenue is

```math
R=\sum_i p_i=50.
```

The project costs $100$. Therefore, the funding gap is

```math
\boxed{C-R=100-50=50.}
```

Another funding source must supply this amount.

The decision uses total reported benefits. It does not require pivot payments to cover the construction cost.

### The complete welfare account

The agents’ utilities total

```math
30+30+20=80.
```

The operator’s balance is

```math
\Pi_0=50-100=-50.
```

Together, these amounts give

```math
80-50=30.
```

This agrees with the social surplus:

```math
130-100=30.
```

The operator’s loss accounts for the part of the cost that the agent payments do not cover.

### A useful revenue bound

For nonnegative reports, total pivot payments satisfy

```math
\boxed{0\le R\le Cx^*.}
```

If the town does not build, all payments are zero.

Now suppose that the town builds. Each payment satisfies

```math
0\le p_i\le b_i.
```

To verify the upper bound, observe that

```math
C-S_{-i}=b_i-(S-C)\le b_i.
```

If nobody pays, then $R=0$.

Otherwise, select an agent $k$ with $p_k>0$. This agent pays

```math
p_k=C-S_{-k}.
```

The other payments satisfy $p_j\le b_j$. Thus,

```math
\begin{aligned}
R
&=p_k+\sum_{j\ne k}p_j\\[0pt]
&\le C-S_{-k}+\sum_{j\ne k}b_j\\[0pt]
&=C.
\end{aligned}
```

Exact cost recovery can occur. For example, if $S=C$, then

```math
p_i=C-S_{-i}=b_i.
```

Hence,

```math
R=\sum_i b_i=C.
```

The rule permits cost recovery in some cases. It does not ensure cost recovery for every report vector.

## 9. Extension: Negative values

An agent can have a negative value if the project causes harm.

The decision rule still compares $S$ with $C$. The full pivot formula also remains valid:

```math
\boxed{
p_i
=
\max\{0,S_{-i}-C\}
-
(S_{-i}-C)x^*.
}
```

However, no construction can now produce a positive payment. When $x^*=0$,

```math
p_i=\max\{0,S_{-i}-C\}.
```

An agent can pay for preventing a project that gives positive net value to the other participants. The public-project VCG model covers this case. [cs.cmu.edu](https://www.cs.cmu.edu/~sandholm/cs15-892F13/algorithmic-game-theory.pdf?utm_source=chatgpt.com)

For example, let

```math
C=100,
\qquad
\mathbf b=(70,50,-30).
```

The total report is $90$, so the town does not build.

Without agent $3$, the reported value is $120$. Construction then gives the other participants net value $20$.

Agent $3$ prevents that result. Its payment is

```math
p_3=120-100=20.
```

Thus,

```math
\mathbf p=(0,0,20).
```

The earlier rule of zero payments without construction requires nonnegative reports. The earlier guarantee of nonnegative truthful utility also requires nonnegative values.

## 10. Procedure for any report vector

For nonnegative reports, use these steps.

1. **Calculate the total report.**

   ```math
   S=\sum_i b_i.
   ```

2. **Select the project decision.**

   ```math
   x^*=
   \begin{cases}
   1,&S\ge C,\\[0pt]
   0,&S\lt C.
   \end{cases}
   ```

3. **Calculate the total without each agent.**

   ```math
   S_{-i}=S-b_i.
   ```

4. **Calculate each payment.**

   ```math
   p_i=x^*\max\{0,C-S_{-i}\}.
   ```

5. **Reverse the signs if transfers mean money received by agents.**

   ```math
   t_i=-p_i.
   ```

Calculate $S$ once. Each payment then requires only a subtraction, a comparison, and the project decision.

The following cases show how the rule behaves. Each case uses $C=100$.

| Report vector $\mathbf b$ | Total $S$ | Build? | Payments $\mathbf p$ | Revenue |
| --- | ---: | --- | --- | ---: |
| $(40,30,20)$ | $90$ | No | $(0,0,0)$ | $0$ |
| $(70,40,20)$ | $130$ | Yes | $(40,10,0)$ | $50$ |
| $(60,60,60)$ | $180$ | Yes | $(0,0,0)$ | $0$ |
| $(50,30,20)$ | $100$ | Yes | $(50,30,20)$ | $100$ |
| $(150,0,0)$ | $150$ | Yes | $(100,0,0)$ | $100$ |

The third row shows why a valuable project can collect zero payments. Any two agents already justify construction. No single agent changes the decision.

The last row shows the payment threshold directly. One agent supplies all reported value, so that agent faces the full project cost as its price.
