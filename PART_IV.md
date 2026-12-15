# Part IV — From agreements to capital

*Investment, liquidity and the price of time*

**Status.** Part IV of the thesis, from the consolidated edition *Financing the alignment economy* (14 December 2026). Read the [foundations](PARTS_IV_VI.md) first; [Part V](PART_V.md) follows. The text is the author's, converted from its LaTeX source without rewording. Passages marked *Added in consolidation* are not part of the edition. Every number is synthetic. 105 statements of this Part, most of them printed figures, were recomputed in Rust by the crate `yfm-finance` and agree with the text; see [Reproducing in Rust](PARTS_IV_VI.md#reproducing-in-rust).

---

What should a network do with a unit of capital today if the people who could put it to best use have yet to agree on what they want to do together?

Part I treats human negotiation as a source of new goals. We begin with the simpler case where a specific project is already possible. The order of meetings shapes which proposals emerge. Consent determines which proposals become agreements. The timing of those agreements determines whether a unit of capacity will be useful. A network that values consumption at two dates can then price a marginal transfer between them.

### An example in which the average is misleading

Three opportunities each have a 53.57% chance of acceptance. Each can use up to 0.10 units of a real good. We compare separate decisions with one decision on the whole bundle.

| Quantity | Independent | Together |
|:--|--:|--:|
| Expected future demand | 0.16072 | 0.16072 |
| Investment committed now, $K^{\ast}$ | 0.25613 | 0.27142 |
| Flexible reserve, $L^{\ast}$ | 0.10000 | 0.04705 |
| Expected reserve drawn | 0.08999 | 0.02521 |
| Annualised real rate, $r^{\ast}$ | 5.8349% | 5.2145% |

Bundling reduces the chance that any project needs the first unit. The optimal reserve falls by 53%. At higher acceptance probabilities the reserve response reverses. The expected value of the household’s objective weakly falls under bundling in both cases.

### Even the right rate leaves a pricing problem

Suppose an observer knows the proposal process, individual consent rates, investment, reserve, average draw, real rate and total asset value. In our example *all* those observations are consistent with every residual equity value from **4.7039 to 5.6986** in present goods per claim. We derive the exact interval and identify the missing statistic.

### A first application

A separate dollar market tests receivables financing. Its prices follow from feasible offers and cash flows. Our tests show how a change in service cost, a different definition of surplus or a common payment outage can overturn an apparent advantage.

> Part IV establishes the closed-economy benchmark. Part V lets a trial change the set of opportunities. Part VI lets outside capital change what the network can afford. The [joint calculation](PARTS_IV_VI.md#financing-discovery-with-outside-capital) brings both changes into the same allocation.

## How the pieces fit together

A reader interested in the economic claim can start with the example below. A reader implementing the protocol can start at [§IV.15](PART_IV.md#iv15-from-a-shadow-rate-to-a-funding-offer). The verification notes are on [this page](PARTS_IV_VI.md#how-the-calculations-were-checked).

| Sections | Question | Result to look for |
|:--|:--|:--|
| 1–5 | What changes in a meeting? | The same people and relationships can generate different proposals in a different order. |
| 6–9 | How much should wait? | The next unit earns a return only in states with remaining demand, above the value of principal. |
| 10–11 | Can uses share a reserve? | A temporary call can preserve value exactly when it fits state by state in unused capacity. |
| 12–14 | What can the rate price? | The same marginal rate and total cash value permit a range of residual claim prices. |
| 15–19 | How does an invoice clear? | Risk allocation, funding offers and the supplier’s ceiling determine a feasible price interval. |
| 20–23 | When should cash arrive? | The decision depends on the cost of a shortfall, available alternatives and common failures. |
| 24–25 | What evidence is missing? | A test plan separates mathematical implications from predictions requiring market data. |

### One calculation from beginning to end

In the direct-last example, the interaction model gives a proposal probability $q=.669675$. Conditional consent is $\alpha=.8$, so an opportunity is accepted with probability $z=.535740$. With three independent opportunities, the probability of at least one acceptance is $1-(1-z)^3=.899935$.

The optimal reserve $L=.10$ can cover one whole opportunity. It therefore supplies $.10\times.899935=.0899935$ goods on average. The same draw occurs whether one, two or three opportunities arrive. A payment due only on the third acceptance can change in value without changing the expected draw.

The price today of a sure unit at maturity is $A=1/1.007193745$ goods today. A simple annualised real rate is $(1/A-1)\times365/45=5.8349$%. The separate invoice market produces an all-in supplier rate of 9.2378%. Subtracting one number from the other would mix two different opportunity sets.

> All rates use simple annualisation on actual days over 365. The output gain on a deployed unit is a one-time gain. A present claim value is an amount per unit of the claim. A basis point is one hundredth of a percentage point.

## IV.1 What remains open after an agreement?

A producer and a buyer meet through an intermediary. The buyer wants more reliable supply. The producer wants a way to try a different production process. They might jointly discover a third possibility, a small trial whose scale depends on repeat orders. A later invoice may be payable in 45 days. Someone must finance the wait.

### The argument inherited from Parts I–III

Part I treats people as sources of evolving wants. Skill diversity helps solve a problem once defined. Diversity of interpretation can change the problem itself. Negotiating delivery before discussing a trial can lead to a different proposal from discussing the trial first. Part II represents such interactions by ordered operations on a shared state. Part III places AI in a supporting role. An agent may translate, compare terms, find dependencies and act within delegated authority. The participants retain the decision.

A superposition in this account represents unresolved possibilities. A recorded outcome selects a branch of the model. Neither a probability nor a state update supplies legal authority. Emotion, trust and private motives can affect the process. We estimate none of them from a person’s behaviour here.

### Two networks and a ledger

Let $C$ be the graph of active relationships. A prospective agreement $j$ may require a set $S_j$ of people, an amount $a_{jtr}$ of resource $r$ at date $t$, and a decision $x_j$ to undertake it. Write $s_{ij}=1$ for a valid sign-off, $B_{tr}$ for available capacity and $O_{tr}$ for prior obligations. A minimal feasibility test is

$$x_j\in\lbrace 0,1\rbrace ,\qquad x_j\le\prod_{i\in S_j}s_{ij},\qquad \sum_j a_{jtr}x_j\le B_{tr}-O_{tr}\quad\text{for every }t,r.$$

The second network links agreements through common obligors, funding and settlement resources. A new edge in $C$ can create several dependencies in this second network. A signed proposal, a funded invoice and a performing asset are separate events.

### How the argument proceeds

The next sections fix a menu and derive proposal probabilities. We then solve for investment and reserves, price claims, and carry out a separate dollar auction. The final sections test competing explanations and define when the protocol should abstain.

> The ledger is a general design constraint. The real example allows divisible funding after acceptance. The auction uses indivisible advances. Part V opens the menu to new goals. How participants choose the mandate remains a separate question.

## IV.2 Representing a change of mind

### States and questions

Let $\mathcal H=\mathbb C^2$ be a common space of interpretations with orthonormal labels $\ket0,\ket1$. A ket is a column, its bra the conjugate transpose, and $\otimes$ joins systems. A state $\rho$ is a positive semidefinite matrix of trace one. A pure state has form $\ket\psi\bra\psi$ for a unit vector. A question with effect $0\le E\le I$ has probability $\operatorname{Tr}(\rho E)$. A complete list of effects sums to $I$.

The diagonal in a chosen basis is a probability vector. Off-diagonal entries can affect later questions in another basis. For example $\lvert \pm\rangle=(\ket0\pm\ket1)/\sqrt2$ give identical probabilities for 0 and 1. Asking for projection onto $\ket+$ gives probabilities 1 and 0 respectively. A memory model can store the missing sign. The example establishes the limit of one fixed list of probabilities.

### Diversity as a property of frames

Following §§II.2–3, person $i$ has Hermitian characteristic operators $A_i^{(k)}$ on the common space. Define $[A,B]=AB-BA$, $\Vert D\Vert _F^2=\operatorname{Tr}(D^\dagger D)$ and

$$D_{ij}=\sum_{k,l}\Vert [A_i^{(k)},A_j^{(l)}]\Vert _F^2,\qquad \mathrm{QDiv}(\Phi)=\frac{2\sum_{i\lt j}D_{ij}}{|\Phi|(|\Phi|-1)}.$$

Compute these commutators *before* placing people on distinct tensor factors, where local operators would commute. Following the simulation in §II.8 we set meeting strength $p=(s/(\pi/4))(1-e^{-D_{ij}})$ with $0\le s\le\pi/4$. This functional form is an assumption. Rescaling frames changes the answer.

### A reproducible choice for three participants

Use one operator each, $cX,cY,cZ$, with

```math
X=\begin{pmatrix}0&1\\1&0\end{pmatrix},\quad
Y=\begin{pmatrix}0&-i\\i&0\end{pmatrix},\quad Z=\begin{pmatrix}1&0\\0&-1\end{pmatrix}.
```

Since $[X,Y]=2iZ$ and cyclically, each $D_{ij}=8c^4$. Choose $c^4=\log(2.5)/8$ and $s=\pi/4$ to get $p=.60$. These are illustrative inputs. Observing a proposal frequency generally cannot identify a person’s operators.

> A partial trace removes a subsystem by summing the diagonal blocks indexed by its basis. A channel updates a state and preserves total probability. These mathematical choices carry no assumption of physical quantum coherence in the participants.

## IV.3 Two roles for a Hamiltonian

### The thesis scores a configuration

Part II, §II.5, describes a population $\Phi$, active relationships $C$, a joint state $\rho$ and a cost observable $M$. With the order of interaction $\sigma$ made explicit, its score is

$$H_{\rm align}(C,\Phi\enspace M)=\operatorname{Tr}(M\rho_\sigma)+\mu |C|+\nu\thinspace \mathrm{QDiv}(\Phi).$$

The measurement depends on what the network wants to evaluate. Holding the population fixed makes the last term cancel in a comparison. Diversity may still affect how people interact. The maintenance term matters when the set of active relationships changes.

A real-valued score alone cannot tell us how $\rho$ changes with time. For a fixed target $P$, the velocity term in the thesis’s Lagrangian is a total derivative,

$$\operatorname{Tr}(P\dot\rho)=\frac{\mathrm{d}}{\mathrm{d} t}\operatorname{Tr}(P\rho),\qquad \frac{\partial\mathcal L}{\partial\dot\rho}=P .$$

Its integral depends only on the endpoints. The momentum is independent of velocity, so we cannot invert it to recover a unique evolution. We supply a generator explicitly.

### A generator for the negotiation rule

Consider one interacting pair with target $\lvert\tau\rangle$, projector $P=\lvert\tau\rangle\langle\tau\rvert$ and orthonormal complement $\lbrace e_k\rbrace _{k=1}^3$. Attach a four-state auxiliary register, initially in $\lvert0\rangle$. Write $\lvert e_k,0\rangle=\lvert e_k\rangle\otimes\lvert0\rangle$. For a meeting of duration $\Delta$ choose $\hbar=1$, $\theta=\arcsin\sqrt p$ and

$$\boxed{\widehat H_e=\frac{i\theta}{\Delta} \sum_{k=1}^3\Big( \lvert\tau,k\rangle\langle e_k,0\rvert -\lvert e_k,0\rangle\langle\tau,k\rvert\Big).}$$

Each difference is anti-Hermitian, so the generator is Hermitian. The three two-dimensional rotation planes are mutually orthogonal. For $U_e=\exp(-i\Delta\widehat H_e)$,

$$U_e\lvert e_k,0\rangle=\sqrt{1-p}\lvert e_k,0\rangle+ \sqrt p\lvert\tau,k\rangle,\qquad U_e\lvert\tau,0\rangle=\lvert\tau,0\rangle .$$

Taking the partial trace over the register gives exactly the target channel in Kraus form

$$K_0=P+\sqrt{1-p}(I-P),\qquad K_k=\sqrt p\lvert\tau\rangle\langle e_k\rvert, \qquad\mathcal N_e(\rho)=\sum_{k=0}^3 K_k\rho K_k^\dagger .$$

Completeness follows from $P+(1-p)(I-P)+p(I-P)=I$. A fresh register is required for each meeting in this construction. Reusing the same register would specify a different memory model.

> The interaction generator is a nonunique mathematical realisation of the Part II channel. It extends the thesis without changing that channel. For the general construction see [IBM Quantum Learning, Channel representations](https://quantum.cloud.ibm.com/learning/en/courses/general-formulation-of-quantum-information/quantum-channels/representations-of-channels). Numerical checks use the matrix exponential directly.

> *Added in consolidation.* [§II.5](PART_II.md#ii5-the-path-cost-hamiltonian) describes its Lagrangian as a cost functional and not a generator of dynamics, and [§II.9](PART_II.md#ii9-deferred-extensions) leaves the explicit operators open. This section supplies them for one meeting of two people. [§II.14](PART_II_CAPITAL.md) §2 gives the same argument for why a separate law of motion is needed, without building the channel.

## IV.4 From a meeting to a future use of capital

Let A and B be principals and M an intermediary. Initialise the three-person state in A, M, B order at $\lvert010\rangle$. A meeting acts on its pair and leaves the third system untouched. The target is $\lvert\tau\rangle=(\lvert01\rangle+\lvert10\rangle)/\sqrt2$. Apply the channels in sequence and read the A–B pair at the end.

$$\rho_\sigma=\mathcal N_{e_m}\circ\cdots\circ\mathcal N_{e_1}(\rho_0), \qquad \eta_\sigma=\operatorname{Tr}_M\rho_\sigma,\qquad q_\sigma=\operatorname{Tr}(P\eta_\sigma).$$

The two role labels in the symmetric target are assigned anew for each pair. This is a specialisation of the thesis’s symmetrised goal target. Three people cannot all be pairwise opposite in a fixed binary labelling. The initial state and the meeting targets therefore have different roles. We compose channels on one eight-dimensional space, allowing shared participants to carry history across meetings.

### A proposal, a refusal and an acceptance

For the reduced pair $\eta=\eta_\sigma$, $q$ is the probability of shared framing. Here each successful framing yields one concrete proposal. Conditional consent has probability $\alpha$. One complete measurement with recorded outcomes uses the operators

$$J_0=I-P,\qquad J_D=\sqrt{1-\alpha}\thinspace P,\qquad J_A=\sqrt\alpha\thinspace P .$$

Their effects $J_h^\dagger J_h$ sum to $I$. The probabilities of no proposal, decline and acceptance are $1-q,(1-\alpha)q,z=\alpha q$. After outcome $h$ of positive probability $p_h$, the conditional state is $J_h\eta J_h^\dagger/p_h$. Decline and acceptance leave the same pair state in this minimal model. The recorded label distinguishes them.

### Fix the people and change the schedule

Take $p=.60$ on every active edge and $\alpha=.80$. Read sequences left to right. The last three schedules have exactly the same relationships.

| Direct meeting | Sequence | Proposal $q$ | Acceptance $z$ |
|:--|:--|--:|--:|
| Absent | AM, MB | 17.42% | 13.94% |
| First | AB, AM, MB | 35.01% | 28.00% |
| Middle | AM, AB, MB | 45.48% | 36.38% |
| Last | AM, MB, AB | 66.97% | 53.57% |

The last meeting can rebuild agreement that a later conversation would otherwise disturb. To interpret that idea empirically we must be able to observe proposals separately from approvals. Only observing the product $\alpha q$ confounds the two.

> The exercise uses finite ordered interactions. It replaces the max-product path approximation in the thesis simulation with explicit joint evolution for a small graph. It makes no stationary-state or large-network approximation.

> *Added in consolidation.* The simulator behind Part II scores a pair by its best path: each link is scored as an isolated pair, and a route by the product of its links. Applied to this example, the links A–M and M–B score 0.80 each and the route A–M–B scores 0.64. With both meetings acting on one state of all three people, as here, the same route gives 17.42%. The rewritten [§II.6](PART_II.md#ii6-phase-structure) reports the same kind of gap for larger structures, so this Part agrees with §II.6 as it now stands. The comparison is computed in the crate `yfm-finance` (`meeting::best_path_rule`).

## IV.5 An order prediction that can fail

### Lemma. A strict ranking for every interior strength

Let $q_0,q_1,q_2,q_3$ denote the four rows of [§IV.4](PART_IV.md#iv4-from-a-meeting-to-a-future-use-of-capital). Set $t=\sqrt{1-p}$. For an edge $e$, reorder factors to put the pair first. With $B_e=P_e+t(I-P_e)$, summing the three jump terms in [§IV.3](PART_IV.md#iv3-two-roles-for-a-hamiltonian) gives the following update, with identities on the spectator implicit.

$$\mathcal N_e(\rho)=B_e\rho B_e^\dagger+ (1-t^2)P_e\otimes\operatorname{Tr}_e[(I-P_e)\rho(I-P_e)] .$$

Restore the original order after each update. Start at $\lvert 010\rangle\langle 010\rvert$, put $P_{01,01}=P_{01,10}=P_{10,01}=P_{10,10}=1/2$ with other entries zero, and take the final AB trace. Collecting powers of $t$ gives

```math
\begin{aligned}
8q_0&=(1-t)(2+3t+t^2-2t^3),\\
16(q_1-q_0)&=t^2(1-t^2)(t^2+10t+5),\\
16(q_2-q_1)&=t(1-t)^2(3t^3+15t^2+14t+4),\\
16(q_3-q_2)&=(1-t)^2(2t^4-t^3+5t^2+18t+12).
\end{aligned}
```

Each gap is positive for $0\lt t\lt 1$, since $5t^2\gt t^3$. Swapping A and B preserves the initial state and target, covering both paths and all six three-edge orders.

> **Figure IV.1.** Dots mark the example at 60%. At full strength the first three schedules give $1/4$ and the last gives 1. Stronger meetings can lower the probability of a proposal when the principals meet early. [Open the figure (PDF)](papers/financing/figures/order.pdf).

### A check across schedules

An isolated AB meeting starts at $\lvert 00\rangle$ and gives $q_{AB}=p$. An AB meeting applied last maps any incoming target probability $q$ to $q+p(1-q)$. Hence

$$\boxed{1-q_3=(1-q_{AB})(1-q_0).}$$

> The identity uses matched starting conditions and stable strength. It allows a forecast of the last sequence from two other experiments with no extra parameter. It is also consistent with a classical process offering an independent second chance.

## IV.6 From proposals to a demand distribution

One decision may generate several claims on the same capital. To price the option of waiting we need a distribution for their joint arrival. We use two explicit experiments with the same marginal acceptance probability $z$.

### Separate projects

Prepare three independent negotiation trials with the same reduced state $\eta_\sigma$. They give a $64\times64$ state on three four-dimensional pair spaces. This product is a declared repeatable experiment. It does not copy an unknown human state.
Let $\varrho=\eta_\sigma^{\otimes3}$ and $A_1=\alpha P$, $A_0=I-A_1$. For $n=0,1,2,3$ the independent count effects are

$$E_n^{\thinspace i}=\sum_{b_1+b_2+b_3=n} A_{b_1}\otimes A_{b_2}\otimes A_{b_3}.$$

Each bit $b_i$ records acceptance. A count $n$ has probability $\binom3n z^n(1-z)^{3-n}$.

### A bundled decision

Use one proposal for the package, with a single conditional approval. Record all three uses when it succeeds. The unused factors carry identity operators.
Set $E_3^{\thinspace c}=A_1\otimes I\otimes I$, $E_0^{\thinspace c}=I-E_3^{\thinspace c}$, with the other two effects zero. For $0\le\lambda\le1$,

$$E_n=(1-\lambda)E_n^{\thinspace i}+\lambda E_n^{\thinspace c},\quad \pi_n=\operatorname{Tr}(\varrho E_n),\quad N\sim\pi,\quad D=dN .$$

Here $\lambda$ is the chance of using the bundled procedure, $N$ the number of accepted uses, $d\gt 0$ their individual size and $D$ total potential demand. Both lists of effects are positive and sum to the identity, hence so does their mixture. Equivalently,

$$\pi_n=(1-\lambda)\binom3n z^n(1-z)^{3-n} +\lambda\left[(1-z)\mathbf{1}_{\lbrace n=0\rbrace }+z\mathbf{1}_{\lbrace n=3\rbrace }\right].$$

The mean demand $3dz$ is constant. If $0\lt z\lt 1$, the frequency of no arrival identifies the mixture weight within this family,

$$\lambda=\frac{\pi_0-(1-z)^3}{(1-z)-(1-z)^3}.$$

### A restriction that matters

Three independent proposals can all be approved only if all were proposed. At $q=.669675$ the probability of three approvals is at most $q^3=.300326$. The bundled probability $.535740$ violates that bound. Correlating the approvals alone cannot produce the bundled experiment from these independent proposals.

> The shared decision is a change in procedure. The interaction generator does not identify $\lambda$. Sections 13–14 return to strictly independent proposals and vary only their joint consent law.

## IV.7 One economic objective for three choices

### A dated resource ledger

The household starts with $Y_0$ units and expects an endowment $Y_1$ at maturity. It commits $K$ to existing activities and holds $L$ ready for projects that arrive before maturity. Those projects can use any amount up to demand $dN$. Unused reserves return principal. Each used unit earns an additional $v$ in real output. Write

$$F(K)=aK-\tfrac12 bK^2,\quad c_0=Y_0-K-L,\quad c_{1n}=Y_1+F(K)+L+v\min(L,dn).$$

The principal in $\min(L,dn)$ is already in $L$. No unit is counted twice. The project return $v$ is a net gain over the remaining interval. It is a technological assumption. Project failure, completion thresholds and any future effects on human goals require additional states.

### Select the thesis measurement

Take $u(c)=\log c$ and $\beta\gt 0$. The economic cost of a feasible allocation is the negative of its utility. With $I$ the identity on the expanded project space, define

$$\widehat M_{K,L}=-u(c_0)I-\beta\sum_n u(c_{1n})E_n .$$

This is a family of observables selected for one explicit mandate. Evaluating the score on $\varrho$ gives the value function

$$\boxed{ V(Y_0,Y_1)= \max_{\sigma,K,L} \left\lbrace u(c_0)+\beta\sum_n\pi_n^\sigma u(c_{1n}) -\mu |C_\sigma|-\nu\thinspace \mathrm{QDiv}(\Phi)\right\rbrace . }$$

We compare schedules with the same population. One edge means one maintained relationship over the whole horizon. The maintenance coefficient must be in utility units consistent with that convention. If an edge consumes real resources, charge them to the ledger and omit the corresponding utility cost.

### Which choices are endogenous?

For each $\sigma$, hold $\pi^\sigma$ independent of $K,L$. Call its maximised value $V_\sigma$, so $V=\max_\sigma V_\sigma$. The model solves $K,L$ and values an extra unit at each date. It can also select from the allowed meeting schedules at specified costs. Endowments, technology, preferences, the available schedules, the measurement, consent probability and the pattern of overlap remain assumptions.

### Feasible set

Use $0\le K\le\bar K$, $0\le L\le 3d$, $Y_0\gt \bar K+3d$, $Y_1\gt 0$, $a\gt b\bar K\gt 0$ and $v,d\gt 0$. The reserve is earmarked for three possible uses. A general savings or storage technology beyond that amount would need a separate decision variable.

> The two-date model is a closure of the thesis for one real good and an agreed welfare criterion. It does not assume every person shares this objective. Unresolved intentions stay latent. Only actual declarations, resource rights and valid consent can generate enforceable obligations.

## IV.8 The joint solution

### Proposition 1. The optimal allocation and its marginal rate

For a fixed meeting schedule the feasible set is compact. Both consumption terms are positive, and $F$ is strictly concave. If two allocations have distinct sums $K+L$, current utility is strictly concave between them. If their sums agree but the allocations differ, strict concavity of $F$ gives the strict improvement at maturity. The objective is continuous and strictly concave, so there is exactly one optimal pair. A finite choice of schedules may still tie.

### A real rate from the optimised value

At the solution define the marginal discount factors $m_n$, the price $A$ of a unit delivered in every state, and the weights $Q_n$ used for valuation.

$$m_n=\frac{\beta u'(c_{1n})}{u'(c_0)}=\beta\frac{c_0}{c_{1n}}, \qquad A=\sum_n\pi_n m_n,\qquad Q_n=\frac{\pi_n m_n}{A}.$$

A marginal transfer of current goods into a sure future claim is neutral at gross return $R=1/A$. Equivalently, by the envelope rule, $V_{\sigma,Y_0}=u'(c_0)$ and $V_{\sigma,Y_1}=\beta\mathbb{E} u'(c_1)$ for the chosen schedule. For a fixed or uniquely winning schedule,

$$\boxed{\ 1+r^{\ast} T=R^{\ast}=\frac{V_{\sigma,Y_0}}{V_{\sigma,Y_1}} =\frac{1}{\operatorname{Tr}(\varrho\sum_n m_n E_n)}\ },\qquad T=45/365.$$

At a unique winning schedule the same ratio holds for $V$. The price is a marginal valuation. A competitive interpretation needs a tradable small claim at that price. If several schedules tie, specify the schedule or report the possible prices.

### Invest now or wait for a use?

Divide the derivative in $K$ by $u'(c_0)$. The result is $-1+AF'(K)$. In $L$ the right derivative in the same units is $-1+A[1+vQ(D\gt L)]$. The left derivative includes $D=L$. This gives the two other equations

$$\boxed{\ K^{\ast}=\left[\frac{a-R^{\ast}}{b}\right]_0^{\bar K}\ },\qquad \boxed{\ Q(D\gt L^{\ast})\le \frac{R^{\ast}-1}{v}\le Q(D\ge L^{\ast})\ }.$$

Brackets clip to the feasible interval. At zero use only the first reserve inequality and at the upper bound use only the second. All three equations must hold together because $m_n$ depends on both decisions. Concavity makes these conditions sufficient.

> A unit invested in the existing activity earns its marginal product. Flexible capital earns principal plus the extra return in the states that can still use it. $Q$ values those states in marginal utility units. Physical delivery forecasts use $\pi$.

## IV.9 When does liquidity first become valuable?

### The threshold for a fixed schedule

Fix a schedule and its demand law. At $L=0$ all terminal consumption levels agree. The valuation weights equal the physical probabilities. Solve the investment problem once at zero reserve to obtain $K_0,R_0$. The conditional solution has a positive reserve exactly when

$$v\thinspace \Pr(D\gt 0)\gt R_0-1.$$

To see why, evaluate the right derivative of the optimised value at zero using [§IV.8](PART_IV.md#iv8-the-joint-solution). Strict concavity rules out another optimum at equality. Under the project mixture this becomes

$$(1-\lambda)\big[1-(1-z)^3\big]+\lambda z\gt \frac{R_0-1}{v}.$$

The first small increment needs at least one useful project. Once two projects can be covered in full, the next increment needs a third.

### Numerical economy

Take $Y_0=Y_1=100$, $\beta=1$, $a=1.02$, $b=.05$, $\bar K=.50$, $d=.10$ and $v=.012$. The no-reserve gross return is $1.0057522$ over 45 days. The first unit needs a use probability above 47.935%. With 80% conditional consent, the corresponding proposal threshold is 24.44% for independent arrivals and 59.92% for a common arrival.

| Independent arrivals | $K^{\ast}$ | $L^{\ast}$ | Mean draw | Real rate |
|:--|--:|--:|--:|--:|
| Via M only | 0.28496 | 0 | 0 | 4.6657% |
| Direct first | 0.25617 | 0.10000 | 0.06268 | 5.8330% |
| Direct in the middle | 0.25615 | 0.10000 | 0.07425 | 5.8338% |
| Direct last | 0.25613 | 0.10000 | 0.08999 | 5.8349% |

### Why similar rates can conceal different economies

Moving the direct meeting from first to last raises the modelled acceptance probability from 28.00% to 53.57%. The expected reserve draw rises by 43.6%, yet the base rate moves less than 0.2 basis points. Both decisions sit at the same reserve threshold. A high rate of agreement alone tells us little about how much fresh capital to admit.

### Counterexample when the route is a choice

At zero reserve, the cheapest path wins for any $\mu\gt 0$. Its use probability $.36250$ misses the $.47935$ threshold. Yet direct last, after optimising $K,L$, gains $4.3124\times10^{-6}$ utility units over that path before the cost of one extra edge. At $\mu=2\times10^{-6}$ it wins with $L^{\ast}=.10$. A test confined to the initially cheapest path would reject the reserve.

> The upper envelope of the schedules need not be concave. Solve each feasible schedule first and compare its net value. The proposal thresholds rely on constant conditional consent. One basis point (bp) is 0.01 percentage point.

## IV.10 What synchronisation changes

### Proposition 2. Bundling weakly lowers value

Fix $z$, a meeting schedule, costs and any feasible $K,L$. The function of demand

$$f(D)=\log\negthinspace \left(Y_1+F(K)+L+v\min(L,D)\right)$$

is concave. The chord joining its values at $0$ and $3d$ lies below it. Taking expectations at the fixed mean $3dz$ shows that the all-or-none law has weakly lower expected utility than any law on this interval with that mean. The result holds for every allocation, so taking the maximum preserves the ordering. The same argument orders mixtures by their bundled weight.

The optimal reserve can move either way. Its marginal benefit depends on the probability that demand exceeds the capacity already held.

> **Figure IV.2.** The model holds technology, preferences and the probability of each project fixed across the two curves. At 53.57% acceptance, shared arrivals reduce the reserve. At 80%, shared arrivals increase it. [Open the figure (PDF)](papers/financing/figures/reserve.pdf).

| Acceptance per project | Independent $L^{\ast}$ | Shared $L^{\ast}$ | Change |
|:--|--:|--:|--:|
| 53.57% | 0.10000 | 0.04705 | $-0.05295$ |
| 80.00% | 0.20000 | 0.26690 | $+0.06690$ |

At high acceptance, a shared outcome can make a third unit useful more frequently. With 80% acceptance the probability of all three arriving is 80% under the common draw and 51.2% under independence. One crossing occurs near 71.95% for these parameters.

### Connection to the thesis

Novel ideas and independent demands for funding are distinct. Two technically unrelated ideas may still depend on the same approval, client or window of opportunity. Measuring those shared dependencies is essential to valuing flexibility.

> The signed value result uses divisible projects, log utility and the concavity of deployed output in demand. Large indivisible opportunities, thresholds for success or learning from shocks can change it. This result alone establishes no gain from volatility or antifragility.

## IV.11 One reserve for two competing uses

Consider a temporary cash call $B\ge0$ on an existing agreement. Bridging it preserves performance and the money returns by maturity. Any shortfall incurs real damage $\kappa$ per uncovered unit. The bridge comes first. Write $x_+=\max(x,0)$. Only what remains can finance optional projects. Allow $0\le L\le .40$ and replace terminal consumption by

$$c_1=Y_1+F(K)+L-\kappa(B-L)_+ +v\min\lbrace (L-B)_+,D\rbrace .$$

For $\kappa\ge v$ the return is concave in $L$. The extra return on the next unit, above principal, is

$$g_+(L)=\kappa\thinspace \mathbf{1}_{\lbrace B\gt L\rbrace }+v\thinspace \mathbf{1}_{\lbrace B\le L\lt B+D\rbrace } .$$

At an interior optimum $\mathbb{E}_Qg_+(L)\le R-1\le \mathbb{E}_Qg_-(L)$, where $g_-$ is the left limit. The investment and pricing equations in [§IV.8](PART_IV.md#iv8-the-joint-solution) remain unchanged, using the new consumption. The probabilities are joint. A conditional cash-call law simply refines each effect $E_n$ into $\Pr(B=b\mid N=n)E_n$.

### Proposition 3. Exactly when a call preserves welfare

Fix the meeting schedule, demand law and a common compact feasible set with $L\le .40$ and positive consumption. For $\kappa\ge v\gt 0$, let $L_0$ be the unique no-call optimum’s reserve. Optimised utility is unchanged if and only if $B\le(L_0-D)_+$ almost surely.

At any allocation the call weakly reduces future consumption. At the old optimum it leaves every positive-probability outcome unchanged exactly when the condition holds. Otherwise, in some states it displaces a productive draw or incurs damage. Strictly increasing utility gives a strict loss there. All other allocations already had lower no-call value. A maximum exists, so reoptimising cannot restore the old value. When the condition holds the allocation and rate are unchanged. A welfare loss need not move the rate appreciably.

### An exact stress test

Take direct last and independent projects. The optimal reserve is $.10$. No project arrives with probability $(1-z)^3=10.0065$%. A call for $.10$ occurs in 10% of states. Set $\kappa=.08$. Shift only which states contain that call.

| Timing of the call | $K^{\ast}$ | $L^{\ast}$ | Optional draw | Real rate |
|:--|--:|--:|--:|--:|
| No call | .25613 | .10000 | .08999 | 5.8349% |
| Only with no project | .25613 | .10000 | .08999 | 5.8349% |
| Independent of projects | .25614 | .10000 | .08099 | 5.8343% |
| Highest demand first | .25614 | .10000 | .07999 | 5.8342% |

Every call is covered in this test. Timing alone can displace 11.1% of optional deployment while barely moving the rate. This is a reason to record overlapping uses and opportunity losses alongside balances and yields.

> This result assumes enforceable priority, no extra fee, prompt repayment and no separate ring-fencing obligation. A statistical tendency toward non-overlap cannot justify pledging the same money twice. Hard coverage requirements enter the feasible set before optimisation.

## IV.12 A common valuation for debt and equity

Any small terminal payoff $X_n$ in real units has the following present value under the same marginal valuation as the sure claim.

$$\boxed{\ \mathcal P(X)=\operatorname{Tr}\negthinspace \left(\varrho\sum_n m_n X_n E_n\right) =\frac{1}{R^{\ast}}\mathbb{E}_Q X\ }.$$

The observable changes with the claim. The underlying probabilities and state prices stay fixed for a small transaction. Currency payoffs require $m_n^{\mathrm{USD}}=m_n/\Pi_n$, where $\Pi_n$ is the gross change in the price of the consumption good. The model of real agreements does not determine $\Pi_n$.

### Allocate cash before pricing the claims

A project has available cash $X\ge0$ after expenses. Senior and mezzanine investors have promised amounts $S$ and $M$. The residual owner receives the remainder.

$$X_s=\min(X,S),\quad X_m=\min((X-S)_+,M),\quad X_e=(X-S-M)_+ .$$

Each layer is worth $\mathcal P(X_j)$. The values add to $\mathcal P(X)$ because the cash flows add in every state. For an investor supplying $B_e$ for fraction $\theta$ of the residual, $\theta=(B_e+c_e)/\mathcal P(X_e)$ at indifference, where $c_e$ is any separate present cost. Require positive value and $\theta\le1$.

### A test with equal average cash

Take the direct-last law and an illustrative claim paying $X=80+15N$, with $S=85$, $M=20$. Quantities are quoted per unit of a small claim. Both laws give expected cash of 104.1083 before discounting.

| Present value | Independent | Together | Change |
|:--|--:|--:|--:|
| Senior | 83.8961 | 82.1506 | $-1.7456$ |
| Mezzanine | 14.4307 | 10.6463 | $-3.7844$ |
| Residual equity | 5.0379 | 10.6463 | $+5.6085$ |
| Underlying claim | 103.3647 | 103.4432 | $+0.0785$ |

Bundled opportunities more than double the value of residual equity here while reducing the network’s optimised utility. The residual captures the upside and has a floor of zero. Most of the shift is a redistribution across claims. The small shift in total value reflects changed state prices. These prices alone cannot tell us whether investors would choose concentration. The welfare comparison uses the specified household objective.

> The example is an illustrative claim indexed to accepted projects. It does not represent realised receivables performance. Venture equity owns new upside. First-loss capital protects other funders and receives only the residual or fees specified by its contract. Contract payoffs, including recourse, must be modelled separately.

## IV.13 What the joint solution leaves out

### Proposition 4. Identical economic signals can price claims differently

Can the rate, investment, reserve and average draw together identify the value of the capital stack? Even adding each project’s acceptance probability and the underlying asset price can leave a range of mezzanine and equity prices.

### Hold the proposal channel fixed

Start with direct last and three independent proposals. Each has probability $q=0.669675$. In case A consent is independent with probability 0.8 per proposal. Case B changes consent dependence only when all three proposals arise. In that event, shift conditional probability $\epsilon/q^3$ from exactly two acceptances to one, and the same amount from two to three. Select the consenting subset uniformly at each count. Take $\epsilon=.05$. The available conditional mass at two is $.384\gt 2\epsilon/q^3$.

The expected count conditional on any proposed subset is unchanged. Symmetry therefore preserves 80% consent for each proposed project. The unconditional count probabilities change by $\epsilon(0,1,-2,1)$. This is a wider set of consent laws than the mixture in [§IV.6](PART_IV.md#iv6-from-proposals-to-a-demand-distribution).

| Observable or value | A | B |
|:--|--:|--:|
| Probability all three are accepted | 15.3767% | 20.3767% |
| Investment / reserve / mean draw | .25613 / .10 / .08999 | .25613 / .10 / .08999 |
| Real annual rate | 5.8349% | 5.8349% |
| Underlying asset / senior | 103.3647 / 83.8961 | 103.3647 / 83.8961 |
| Mezzanine | 14.4307 | 13.9343 |
| Residual equity | 5.0379 | 5.5343 |

### Why the allocation stays fixed

At $L=d$, every positive count uses the whole reserve. Its consumption and discount factor $m_+$ are the same for $n=1,2,3$. The shift leaves $\pi_0$ and the mean count fixed. The investment condition and $Q(N\ge1)$ are unchanged, while $Q(N\ge2)$ falls. Both reserve inequalities in [§IV.8](PART_IV.md#iv8-the-joint-solution) still hold, so the same allocation remains optimal. A payoff $X_n$ changes in value by exactly

$$\Delta\mathcal P(X)=\epsilon m_+(X_1-2X_2+X_3).$$

The asset and senior claim have zero curvature here. Equity gains the amount mezzanine loses. For this three-project case the mean draw identifies $\pi_0$ at $L=d$. With the mean count known, knowing the population frequency $\pi_3$ then determines $\pi_1,\pi_2$ by total mass and mean.

> One additional population statistic suffices here. One observed negotiation does not. When cash depends on project identity, keep the identities and common exposures. A count distribution alone can then be insufficient.

## IV.14 An exact interval for the residual

### Proposition 5. Both price bounds are attainable

Keep the direct-last state, three independent proposals, 80% individual consent conditional on every proposed subset, and the mean draw of [§IV.13](PART_IV.md#iv13-what-the-joint-solution-leaves-out) at $L=d$. Permit dependence among consents. Let $J$ count proposals and $w_j=\binom3j q^j(1-q)^{3-j}$. Then $N\le J$ and $\mathbb{E}[N\mid J=j]=.8j$. The observed draw implies $\pi_0=1-\mathbb{E}[\min(d,D)]/d=.10006514$.

For $J=0,1$ the probabilities are fixed. The remaining joint mass at zero acceptance is $b_0=\pi_0-w_0-.2w_1=.02017930$. For $J=3$ we have

$$\mathbf{1}_{\lbrace N\gt 0\rbrace }+2\mathbf{1}_{\lbrace N=3\rbrace }\le N\le 2+\mathbf{1}_{\lbrace N=3\rbrace }.$$

Multiply by $\mathbf{1}_{\lbrace J=3\rbrace }$ and take expectations. The middle term is $2.4w_3$. At most $b_0$ of the three-proposal mass can have zero approvals. Consequently

$$\boxed{.12013045\simeq .4w_3\le\pi_3\le .7w_3+b_0/2\simeq .22031794.}$$

### Constructing both endpoints

Write $u=b_0/w_2=.0454062$ and $h=b_0/w_3=.0671913$. Each row gives the conditional probabilities of $N=0,1,2,3$ in order. Choose the accepting subset uniformly given the count. Thus each proposed item has the required chance of consent.

| Proposals | Lower endpoint | Upper endpoint |
|:--|:--|:--|
| $J=2$ | $(u,.4-2u,.6+u,0)$ | $(0,.4,.6,0)$ |
| $J=3$ | $(0,0,.6,.4)$ | $(h,.3-1.5h,0,.7+.5h)$ |

Both endpoints and every mixture preserve the two consumption levels at $L=d$. At the old solution $Q(N\ge2)\le.58716\lt (R-1)/v\simeq.59948\lt Q(N\ge1)\simeq.89993$. Thus [§IV.8](PART_IV.md#iv8-the-joint-solution) verifies optimality throughout. Investment, rate and utility are unchanged.

### What the missing frequency is worth

Residual payments are $(0,0,5,20)$. Eliminate $\pi_2$ using mass and mean to obtain

$$\mathcal P(X_e)=m_+\left[5(3z-1+\pi_0)+10\pi_3\right]\in[4.70389,5.69861].$$

Mezzanine moves from 14.76468 to 13.76996. Senior stays at 83.89614 and the whole claim at 103.36471. Any tighter interval would exclude an admissible economy.

> The bounds condition on this proposal process and cash-flow map. A linear programme over the ten feasible $(J,N)$ cells independently recovers both endpoints. The algebra proves attainability for the entire interval.

## Which claims require the full distribution?

### Corollary. A criterion for any finite number of opportunities

Suppose there are $m$ equal opportunities, a fixed schedule and the technology of [§IV.7](PART_IV.md#iv7-one-economic-objective-for-three-choices) with $0\le L\le md$. At the optimum let $L=kd$ for $1\le k\le m-2$, and assume both reserve inequalities in [§IV.8](PART_IV.md#iv8-the-joint-solution) are strict. Call counts $k,\ldots,m$ the saturated region. Every one of these counts uses the full reserve.

Suppose we know the count probabilities below $k$, total probability and mean count. Allow sufficiently small redistributions of probability on every consecutive triple of saturated counts that preserve mass and mean. In a neighbourhood of this solution, the price of a count payoff $X_n$ is determined by these data *if and only if*

$$\boxed{X_n=a_X+b_X n\quad\text{for } n=k,\ldots,m.}$$

The claim can have any payoffs below $k$.

### Proof

The data fix the mass and first moment of the saturated region. For the old allocation, consumption and the discount factor $m_+$ are constant there. The investment condition, value and rate are unchanged. The strict reserve inequalities survive small changes by continuity. Hence the same allocation stays optimal. An affine payoff on that region is priced by its mass and first moment.

Conversely, if the payoff is not affine, some triple $j,j+1,j+2$ has a nonzero second difference. Perturb its probabilities by $\epsilon(1,-2,1)$. This preserves mass and mean but moves the price by

$$\epsilon m_+\thinspace [X_j-2X_{j+1}+X_{j+2}]\ne0 .$$

Such changes are feasible, for example, if all proposals sometimes occur and every conditional count then has positive probability with uniform consenting subsets. Apply the perturbation within that event divided by its probability. The conditional mean stays fixed, preserving each proposed item’s consent chance.

### An eight-project check

At the same direct-last inputs with eight independent projects, $K=.198363$ and $L=.30$. The reserve test reads $.711729\lt .840152\lt .897447$. Moving $\epsilon=10^{-5}$ on counts 3, 4, 5 leaves the value of $80+15N$ unchanged. The value of $(N-4)_+$ rises by $.9900173\epsilon$. An extra payment triggered at a threshold needs information the aggregate rate can discard.

> This is a local result. Restrictions on feasible laws, zero-probability events, binding reserve equalities and project-specific cash flows can change the criterion. Section [IV.14](PART_IV.md#iv14-an-exact-interval-for-the-residual) gives a global interval for one specified example.

## IV.15 From a shadow rate to a funding offer

### A participation condition for each layer

Let $B_j$ be money advanced, $\ell_j$ a maturity principal loss, $Y_j$ the fraction paying interest and $c_j$ the present cost of tying up scarce capacity beyond what the pricing rule captures. For a simple annual coupon $k_j$, value the maturity cash as

$$\mathcal P^{\mathrm{USD}}(B_j-\ell_j+B_j k_j T Y_j)=B_j+c_j.$$

With $A^{\mathrm{USD}}=\mathcal P^{\mathrm{USD}}(1)$ and positive paying value, solve for the minimum coupon

$$\boxed{\ k_j= \frac{B_j(1-A^{\mathrm{USD}})+c_j+\mathcal P^{\mathrm{USD}}(\ell_j)} {B_j T\thinspace \mathcal P^{\mathrm{USD}}(Y_j)}\ } .$$

If there is full payment, no loss and no extra cost, this reduces to the nominal sure rate. If losses or payment depend on the coupon, solve the original participation condition with those dependencies. A separately computed opportunity cost belongs here only when the full reservation price has yet to include it.

### Where an owner’s cost of flexibility belongs

Suppose the owner has $k$ units of a scarce funding limit. Write $W_i(k)$ for the best attainable present value of other opportunities *net* of funding, using the same state prices. If the new deal locks $x$ units before those opportunities arise, one consistent choice is $c_i=W_i(k)-W_i(k-x)$. For a small lock this is about $xW_i'(k)$ when differentiable. A reserve with several possible future uses can make that cost positive even when much of it is usually idle.

This valuation is local. If the deal changes the state prices, other opportunities or the negotiated outcomes, solve the allocation again. An owner’s all-inclusive offer can be used directly without adding a second estimate of lost flexibility.

### Which rate is endogenous?

The interaction law contributes probabilities. The real endowments, technology and preferences select discount factors. The real base rate summarises the marginal price of a safe transfer. Inflation, credit exposures and market access are further inputs. Owners with different portfolios can require different returns on the same cash flow.

The following application takes a small market with outside opportunities. It uses an explicit loss budget in place of estimating a nominal state-price system. The market determines its own clearing terms within those constraints. Treating the model’s real rate as a mandatory floor would add an economic assumption.

> A residual ownership fraction from [§IV.12](PART_IV.md#iv12-a-common-valuation-for-debt-and-equity), a required after-risk return on posted protection and a promised debt coupon measure different things. The pricing equation above is conditional on a positive paying value and a specified loss process.

## IV.16 A dollar ledger for receivables

### What is financed

Five eligible suppliers each seek a gross advance $J=\text{USD }1{,}000{,}000$ for $T=45/365$ years. A 50 bp annual fee leaves $U=J(1-.005T)=\text{USD }999{,}383.56$ in the supplier’s hands. Each block has $.8J$ senior and $.2J$ pool capital. The originator posts another $.1J$ as first-loss collateral. This posting does not increase the advance. Each request has its own approved stake. Blocks are interchangeable for the auction, with no cross-guarantees.

### A fully specified loss distribution

A block contains twelve equal buyers. Annual default probability is 3%, giving paying share $y=.97^T=.996251797$ in expectation. Let $\Phi_G$ denote the standard normal cumulative distribution. Conditional on a standard normal factor $Z$, the number of defaults $D_c$ is binomial with 12 trials and probability

$$p(Z)=\Phi_G\negthinspace \left(\frac{\Phi_G^{-1}(1-y)-\sqrt{.15}\thinspace Z}{\sqrt{.85}}\right).$$

Integrate $\binom{12}{k}p(Z)^k(1-p(Z))^{12-k}$ over $Z$ for each $k$. Defaulted principal recovers 60% at maturity. Only performing balances pay financing charges. At $k$ defaults final loss is $.4Jk/12$. For attachment $a_j$ and width $f_j$ as fractions of $J$, allocate $\ell_j(k)=J\min(f_j,(.4k/12-a_j)_+)$.

### A stipulated charge for tail exposure

Let $EL_j$ be the mean loss and $ES_j$ the mean in the worst 0.5% of cases. Accumulate mass from the highest default count down, using just enough of the last count to reach $.005$, then divide weighted losses by $.005$. Set $H_j=EL_j+.10T(ES_j-EL_j)$.

| Layer | $(a_j,f_j)$ | Mean loss | Tail mean | Charge |
|:--|--:|--:|--:|--:|
| Stake | $(0,.1)$ | 1,498.563 | 51,696.089 | 2,117.437 |
| Pool | $(.1,.2)$ | 0.718 | 143.566 | 2.479 |
| Senior | $(.3,.8)$ | $\lt .001$ | $\lt .001$ | $\lt .001$ |

The total $H=\sum_j H_j$ is USD 2,119.9158. The senior estimate relies on diversification and recovery assumptions. Shared buyer exposure, disputes and delayed collections could materially change it. The service expense is separate.

As a check, at four defaults the USD 133,333.33 net principal loss exhausts the USD 100,000 stake. The pool loses USD 33,333.33 and the senior loses zero. The senior takes a principal loss only at ten or more defaults. No interest is collected on defaulted balances.

> All dollar figures are synthetic. The annual 10% multiplier on excess tail loss is a policy input. Expected shortfall here uses probability mass, including ties, rather than a strict threshold that could discard a large discrete state.

## IV.17 From the invoice face to a bid

Use simple annual basis points throughout this market. One bp on a full block is $b_{\mathrm{USD}}=JT/10^4=\text{USD }12.328767$ over the term. Denote after-risk annual requirements by $s$ for senior, $p_f$ for pool and $e$ for stake. Write $w=.8s+.2p_f$ and $c$ for the service expense in dollars per block.

### Solve the cash identity in both directions

The performing fraction must cover each target, the layer charges and service. If $F$ is the full invoice face, expected financing proceeds are $y(F-J)$. Thus

$$\boxed{F=J+\frac{b_{\mathrm{USD}}(w+.1e)+H+c}{y}},\qquad u=\frac{10^4}{T}\left(\frac FU-1\right).$$

A supplier’s annual ceiling $u_j$ caps $F$ at $U(1+u_jT/10^4)$. Solving for the highest acceptable senior and pool blend gives

$$\boxed{B^{\rm bid}_j=\frac{y[U(1+u_jT/10^4)-J]-H-c}{b_{\mathrm{USD}}}-.1e.}$$

Gross senior and pool coupons on performing balances are $(s+H_s/(.8b_{\mathrm{USD}}))/y$ and $(p_f+H_p/(.2b_{\mathrm{USD}}))/y$. Stake earns its contract margin and reimbursement for risk. At $k$ defaults scale the three full financing components by $1-k/12$, charge service once to the originator, then deduct each layer’s final principal loss from [§IV.16](PART_IV.md#iv16-a-dollar-ledger-for-receivables).

### The five requests and eleven capital offers

For the reference offer, take $s=520$, $p_f=800$, $e=1000$ and $c=\text{USD }400$. The same cash identity gives $u_{\rm ref}=934.281405$ bp. The five assumed supplier alternatives are $u_{\rm ref}+(40,15,0,-1,-2)$ bp. Each supplier requires a 10 bp saving, so subtract ten once to obtain its ceiling. These alternatives are synthetic.

For the protocol take $e=1010$ and $c=\text{USD }100$. In ID order the senior outside yields are $(517,521,522,523,526,532)$ and pool yields are $(794,799,803,806,810)$. Each owner offers one layer of one block at its alternative plus 10 bp, subject to minimum senior and pool requirements of 530 and 810 bp. All alternatives are assumed comparable after risk.

> The synthetic issue screens require nonnegative receipts, a raw annual quote $10^4[.005+(F-J)/(FT)]$ of at most 2,000 bp, and originator margin $10^4(.1 e b_{\mathrm{USD}}+c)/(yFT)$ of at most 250 bp. They are slack at the reported solution.

## IV.18 Which offers clear and how fragile is the quote?

Sort senior and pool asks $s_j,p_j$ ascending, and budgets $B_j=B^{\rm bid}_j$ descending, breaking ties by ascending ID. The minimum common blend at rank $j$ is $C_j=.8s_j+.2p_j$. Choose the largest available $n$ with $C_n\le B_n$. If there is none, trade zero and publish no new price. At any greater volume even the cheapest marginal layer asks exceed the weakest winning budget under uniform terms.

| Rank | 1 | 2 | 3 | 4 | 5 |
|:--|--:|--:|--:|--:|--:|
| Budget | 629.202 | 604.312 | 589.377 | 588.381 | 587.386 |
| Cost | 586.000 | 586.800 | 588.200 | 589.600 | 592.800 |

### One price convention

For $n\gt 0$ use the midpoint of each interval below, first for $w$, then for $s$. A missing next ask is $+\infty$ and a missing next budget is $-\infty$.

```math
\begin{aligned}
w&\in[\max(C_n,B_{n+1}),\thinspace \min(B_n,C_{n+1})],\\
s&\in\left[\max\left(s_n,\frac{w-.2p_{n+1}}{.8}\right),
\min\left(s_{n+1},\frac{w-.2p_n}{.8}\right)\right].
\end{aligned}
```

The rank inequalities ensure nonempty intervals. Set $p_f=(w-.8s)/.2$. Three requests clear with $w=588.87914$, $s=532.47392$, $p_f=814.50000$. Gross coupons are 534.47725 and 818.57354 bp. Face is USD 1,010,765.63 and supplier cost is 923.78140 bp. The marginal supplier saves 10.5 bp or USD 129.37 against its assumed alternative.

The marginal senior and pool providers earn 10.474 and 11.5 bp above their respective outside yields after the modelled charges. The originator’s target of 1,010 bp is an input. There is no demonstrated gain to a real originator without its actual costs and alternatives.

### Three ways to break the result

**Costs.** The third trade has USD 6.14 of service headroom at the quoted prices, USD 14.51 if repriced to minimum asks. At USD 114 service three fit, at USD 115 two fit. At the same USD 400 service as the comparator only one fits.

**Rounding.** Gross coupons of 535 and 819 bp imply supplier cost 924.2852, above the 924.2814 cap. The pair 535 and 818 gives 924.0851 and passes the winning limits.

**Bidding.** Senior S3 can raise its ask from 532 to 533 bp and still win the tie with S4. Its term proceeds rise USD 5.19. Truthful reporting is not guaranteed.

> The procedure maximises quantity only within this homogeneous uniform-price setting with the stated screens slack. Rounding requires a fresh feasibility check. Neither this clearance nor the synthetic saving establishes superior risk pricing.

> *Added in consolidation.* [§II.14](PART_II_CAPITAL.md) §12 prices a different standard invoice: a supplier cost of 5.9698% a year over a base rate of 3.603% that its own model economy generates. The book of this Part costs the supplier 923.78 bp against an outside offer of 934.28 bp, and takes the funders' alternatives (about 520 bp senior and 800 bp pool) as inputs. These are two books with different inputs, not two estimates of one quantity. The book of this Part is the one Parts V and VI continue.

## IV.19 Should the protocol impose the rate?

### A controlled transmission experiment

First keep all submitted offers fixed. Three requests clear. Each supplier pays 9.2378%, the senior owner receives 5.3247% after modelled risk and the pool receives 8.1450%. Changing a forecast alone leaves these terms unchanged.

Now assume constant prices and that owners can actually obtain a comparable new yield $r$ elsewhere. Express all yields in annual basis points. For each investor compare the new opportunity to its existing outside option $o_i$,

$$h_i(r)=\max\lbrace \underline h_i,\ \max(o_i,r)+10\rbrace .$$

This is an assumption about a funder’s opportunity set. An estimated marginal rate need not be tradable. A full alternative yield already reflects its own risks and costs.

> **Figure IV.3.** All providers ready at draw. The three points use the via-M economy, direct last with shared projects, and direct last with independent projects. Supplier budgets stay fixed. [Open the figure (PDF)](papers/financing/figures/funding.pdf).

For this book the third, second and first requests cease to fit above 5.2347%, 5.4289% and 5.7400% respectively. Only senior asks change at these boundaries. For rank $j$ the break point is $(B^{\rm bid}_j-.2p_j)/.8-10$ in bp. At 5.8349%, the best request misses by 7.59 weighted annual bp. All five requests still need funding.

### What if the supplier’s alternatives also change?

At the same 5.8349% investor alternative, increase each supplier ceiling by the amount below. These are imposed changes in willingness to pay.

| Supplier increase | 0 bp | 10 bp | 30 bp | 40 bp | 50 bp | 60 bp |
|:--|--:|--:|--:|--:|--:|--:|
| Advances funded | 0 | 1 | 1 | 2 | 4 | 5 |

The same real rate supports zero to five advances in this sensitivity check. The price of capital informs the decision only through what participants can and will do.

> The rate experiment uses full-precision prices. The interactive lab rounds the hypothetical outside yield to the nearest whole bp for its lookup. A real market must recheck the executable price grid, size, expiry, seniority, currency and availability of each offer.

## IV.20 How much should be secured in advance?

Return to the original offers. Admit the highest-budget $\ell=0,1,2$ requests to an early window. All providers are available then. One day at 400 bp in settlement before a 45-day draw changes a funder’s required draw rate $h$ to $h+(h-400)/45$ bp. Clear [§IV.18](PART_IV.md#iv18-which-offers-clear-and-how-fragile-is-the-quote) with these adjusted asks. Require all $\ell$ to clear. Only winners transfer. Freeze those terms, remove winners and clear the remaining book at draw using ready providers at normal asks.

### What counts as a gain?

Let $q_\ell$ count both windows’ advances. In each window sum the surplus above submitted limits $b_{\mathrm{USD}}\sum_{j\le n}(B_j-C_j)$, with the asks applicable then. Let $G_\ell$ be the sum across windows. For a single USD 500 loss whenever fewer than two requests clear, choose

$$\ell^{\ast}=\arg\max_{\ell\ \mathrm{feasible}} \lbrace \mathbb{E} G_\ell-500\Pr(q_\ell\lt 2)\rbrace .$$

Break ties toward less early cash. A subset of $k$ ready among $m=11-2\ell$ remaining providers has probability $(1-x).9^k.1^{m-k}+x(.9\mathbf{1}_{\lbrace k=m\rbrace }+.1\mathbf{1}_{\lbrace k=0\rbrace })$. Enumerate each subset once. The weight $x$ changes dependence at fixed individual readiness.

> **Figure IV.4.** With fully protected early funds the preferred action changes from waiting to securing two at $x=80.46$%. Each score is affine in $x$ because the two availability laws are mixed. [Open the figure (PDF)](papers/financing/figures/schedules.pdf).

### The feasible choices matter

At $x=1$, waiting and securing two tie for a batch loss of USD 272.84. Securing one beats both there. One and two switch at USD 295.89. Keeping 90% readiness but charging USD 500 *per missing advance* below two makes securing one optimal between shared weights 46.81% and 69.95%.

> There are $2^{11}+2^9+2^7$ provider subsets across the three schedules. The mandate is risk neutral in term dollars. Cash readiness is independent of credit. Early transfers survive subsequent outages in this baseline. No extra auction or cancellation cost applies.

## IV.21 Two reversals in the timing decision

### Change the benchmark and keep the trades

The limit score values a trade at the remaining margin after each participant’s minimum gain has already been deducted. That is useful if the mandate rewards improvement beyond the quoted limits. It omits gains built into those limits. To value surplus relative to the stated outside opportunities, restore them once.

Let $o_s,o_p$ be the selected providers’ outside yields and $h_s,h_p$ their minimum asks including floors, before the extra day. For each block add the following term dollars to $G_\ell$, using $t=46$ paid-in days for early capital and 45 otherwise,

$$b_{\mathrm{USD}}\left[10y\thinspace \frac UJ+\frac{t}{45} \left\lbrace .8(h_s-o_s)+.2(h_p-o_p)\right\rbrace \right].$$

The first term restores the supplier’s 10 bp through the slope of the budget in [§IV.17](PART_IV.md#iv17-from-the-invoice-face-to-a-bid). The others restore the capital providers’ margins over the full period. Keep stake and service fully costed. Keep the same USD 500 batch penalty.

| Shared weight of 70% | Wait | Secure one | Secure two |
|:--|--:|--:|--:|
| Expected advances | 2.745 | 2.836 | 2.922 |
| Probability below two | 7.015% | 7.003% | 0.000% |
| Above limits, dollars | **671.51** | 659.31 | 659.34 |
| Above alternatives, dollars | 1,389.03 | 1,407.29 | **1,431.54** |

On the second measure the best schedule switches from zero to one at $x=.374216$ and one to two at $.394386$. The original switch at $.804613$ belongs to the first objective alone. The two rows answer different questions. Neither measures general social welfare.

### Let the same outage trap early cash

Return to the limit score with $x=1$. In the 10% shared outage, suppose with conditional probability $\eta$ that all early trades fail and unwind at zero trading surplus. The short-batch charge then applies. The three expected scores in dollars become

```math
\begin{aligned}
S_0&=636.7351,\qquad S_1=639.0395-.1\eta(481.6742),\\
S_2&=659.4510-.1\eta(646.3916+500).
\end{aligned}
```

One early trade already missed the target. Two lose their protection as well. Waiting overtakes two at $\eta=.198151$. At 20% the scores are USD 636.74, USD 629.41 and USD 636.52.

> Both reversals hold the offer book fixed. Observing unreliable payment rails or valuing the minimum participant gains differently can change the decision even with identical credit risk. Additional unwind losses would require a further charge.

## IV.22 What the quantum formulation contributes

### An experiment that changes a decision

Remove off-diagonal entries in the computational basis between meetings. Keep the interaction strengths, consent and resource parameters fixed. The following independent-arrival cases compare the full channel with this restricted version.

| Channel | Proposal | Reserve | Real rate | Fills if linked |
|:--|--:|--:|--:|--:|
| Direct first | 35.01% | 0.10000 | 5.8330% | 0 |
| Direct first, dephased | 23.52% | 0 | 4.6657% | 3 |
| Direct last | 66.97% | 0.10000 | 5.8349% | 0 |
| Direct last, dephased | 65.57% | 0.10000 | 5.8349% | 0 |

The first pair straddles the 24.44% proposal threshold. Fills use the hypothetical outside opportunity in [§IV.19](PART_IV.md#iv19-should-the-protocol-impose-the-rate). For the path alone, applying the diagonal projection between the two updates in [§IV.5](PART_IV.md#iv5-an-order-prediction-that-can-fail) gives

$$q_0^{\thinspace d}=(2-t-t^3)/8,\qquad q_0-q_0^{\thinspace d}=t(1-t)^2(1+t)/4 .$$

At $p=.6$ these two models predict 17.42% intact and 13.93% dephased. Both satisfy the final-meeting identity. A test of that identity alone cannot separate them.

### A stronger control gives exact equivalence

In the count economy, conditional on an action, random consumption and payoffs enter through $\pi_n=\operatorname{Tr}(\varrho E_n)$. Any classical model producing the same conditional distribution for every admissible action yields the same objective at every feasible allocation. It therefore gives the same optimiser, shadow prices and policy under the same tie rule. This is an identity, independent of the numerical tests.

Across 60 cases the largest discrepancy in $K,L$ or rate in bp between the matrix calculation and the matched count law was below $4\times10^{-11}$. All corresponding full-availability fill counts agreed. The case for the interaction model rests on the restrictions it places on forecasting across different meeting orders.

### Economic assumptions matter just as much

Hold direct last, independent arrivals and 80% conditional consent fixed.

| Net gain on a drawn unit | $K^{\ast}$ | $L^{\ast}$ | Real rate |
|:--|--:|--:|--:|
| 0.6% | 0.28496 | 0 | 4.6657% |
| 1.2% | 0.25613 | 0.10000 | 5.8349% |
| 1.8% | 0.22721 | 0.20000 | 7.0078% |

> The gain is earned once during the project interval. It is separate from the annualised rate. At the middle gain, changing the 45-day weight $\beta$ from 1 to .999 raises the rate to 6.4171%. None of these parameters has been fitted to human or funding records.

> *Added in consolidation.* [§II.1](PART_II.md#ii1-why-the-mathematics-is-quantum-in-form) uses quantum information theory as a working language and puts the stronger, structural claim forward as a hypothesis. This section tests how much of Part IV depends on coherence between meetings: removing it lowers direct contact first from 35.01% to 23.52% and direct contact last from 66.97% to 65.57%. The ranking of the meeting orders survives. What is lost is most of the difference between having no direct meeting and having it first.

## IV.23 What the funding protocol should compute

### Three quantities with different units

$L^{\ast}$ measures real resources available to pursue opportunities. $J\ell^{\ast}$ is the senior and pool cash secured early for dated dollar advances. A third decision limits total cash admitted to a pool. Capital that cannot be deployed dilutes returns whenever idle cash earns less than the required yield. No conversion from a model good into a dollar is assumed.

### The admission constraint

Let $P_c$ be total new paid-in cash including $D_p$ drawn. Over the same term, with drawn yield $d_p$, idle yield $i$ and effective investor hurdle $h$, require

$$D_p d_p+(P_c-D_p)i\ge P_c h \quad\Longrightarrow\quad D_p\le P_c\le D_p\thinspace \frac{d_p-i}{h-i}\quad(d_p\ge h\gt i).$$

At the three-block quote, pool principal is USD 600,000 at 814.5 bp. With a common hurdle of 813 bp and idle cash at 400 bp, only USD 2,179.18 extra fits. If a USD 5,000 buffer is required, that quote fails. Reprice, resize or decline. When $h\le i$ this dilution test alone gives no upper bound. Existing cash, fees and withdrawal rights require a new calculation.

### Shadow decisions for new requests

1. **Evaluate eligibility independently.** Verify rights, consent, credit quality, concentration, protection, collateral, available balances and settlement paths. Preserve current contracts and all required buffers.
2. **Compute the economic scenario.** Estimate proposal, consent, joint arrival and realised net output from prior histories. Record the range of $r^{\ast},K^{\ast},L^{\ast}$ under alternative models. Keep measured and modelled alternatives separate.
3. **Simulate new funding.** Collect firm quantities and after-risk bids, adjust for time committed and evaluate complete blocks. Recheck the waterfall after rounding. Keep unselected expressions of interest outside the paid-in balance.
4. **Choose protection.** Compare feasible early schedules, actual standby offers and outages. Charge for shortfalls only once. Treat an undeliverable backup as unavailable. Block new commitments if risk or liquidity limits fail.
5. **Record the outcome.** Distinguish no funding need, withdrawal, a better outside offer, price rejection, credit denial, missing stake and failed cash delivery. Record realised payment and losses when the position matures.

> This limits subscriptions at a given return and deployment level. It creates no money and changes no official policy rate. A simulation cannot waive an eligibility check, transfer funds or amend existing obligations.

## IV.24 What evidence could change the decision?

### A test with records available before each decision

Define a meeting, proposal, consent and funding need before extracting logs. Retain timestamps, the participants’ roles, alternative offers, terms and expiry, common obligors, approval identifiers, bank paths, draws, collections and recoveries. Preserve withdrawals and failed attempts. Record only authorised events. An absence of funding alone cannot distinguish an unused option from a denial.

**Test the interaction law.** Fit strength and consent separately, using only prior information. Reserve later dates and previously unseen counterparty groups for testing. Compare the rank restrictions and final-meeting identity with matched proposal frequencies. Score complete event probabilities with mean negative log probability of the realised outcome. Compare an unordered graph, the restricted dephased channel and a classical model with order and memory at comparable complexity. Report calibration and uncertainty by independent group and date.

**Test the financial decision.** Replay the same eligible requests and available bids under the incumbent and proposed rules with identical capital, risk limits, offer expiry and clocks. Predeclare the objective, tolerances and protected outcomes. Compare net dollars saved per supplier, after-loss return on all paid-in capital, timely fills per eligible request, cash shortfall and realised loss. Report differences on like-for-like orders and separately for requests served by only one rule.

**Decide when to abstain.** If alternatives are unverifiable, report the limit score and leave outside-relative gains unknown. If joint approvals are unobserved, give a price range. If a plausible outage or cost estimate reverses the action, report the crossing and defer to the existing controls. Keep the simpler forecast when its performance is indistinguishable within the predeclared tolerance.

### What would still be missing?

Participants choose when to meet. An observational comparison cannot by itself show that changing their order causes the difference. Replaying offers cannot reveal strategic reactions to a new rule. Unfunded requests generally have no observed repayment under the hypothetical loan. Bound those missing outcomes or identify the additional assumptions explicitly. Matching the quantum prediction would support its usefulness without establishing a unique underlying psychology.

> These are prospective tests. No borrower tape, bid history, participant record or live deployment enters the numerical results. A separate assessment is required for heterogeneous contracts, recourse, legal enforceability and settlement finality.

## IV.25 What changes when the menu can grow?

### What the construction establishes

Two different mechanisms enter the price of capital. How people meet can change the distribution of future opportunities. How people choose to value future goods determines what those opportunities are worth today. The first mechanism admits a compact operator representation with exact restrictions across meeting orders. The second requires an economic mandate. Changing either can change the rate.

A base rate compresses information. When the first accepted project already uses all available capital, additional acceptances can be almost invisible in consumption and decisive for a residual claim. This is why the protocol should retain the joint record of agreements even when it can estimate a rate accurately.

### Three questions for the next two parts

**Innovation.** Here the menu and return $v$ are given. [Part V](PART_V.md#v1-when-a-new-goal-has-actually-formed) lets a decision today change the future set of feasible projects. Compare incremental continuation value against the cost of the experiment, counting failures and displaced alternatives. A direction that differs technically from existing projects may depend on the same buyer or payment rail.

**Antifragility.** Covering a call with unused capacity preserves value under [§IV.11](PART_IV.md#iv11-one-reserve-for-two-competing-uses). A stronger claim would require higher expected continuation value after a specified mean-preserving increase in shocks, net of damage and adaptation costs. Section [IV.10](PART_IV.md#iv10-what-synchronisation-changes) gives the opposite weak inequality for bundled demand in the present model. Learning or changes in the opportunity set would need their own evidence.

**A rate for the whole economy.** The model prices one safe marginal transfer at one horizon under a common criterion. Deriving an entire nominal curve across heterogeneous owners would require a price-level process, asset supply, market clearing and a treatment of incomplete risk sharing. The small open auction takes the alternatives of participants as inputs.

### Returning to the producer and the buyer

The original trial might warrant equity because someone must bear the cost of discovering a new possibility. A later invoice has a defined obligor and payment date. A first-loss provider may enable that invoice to be financed without acquiring any share of the trial’s long-term upside. The network must preserve those distinctions as it converts a negotiation into a commitment.

> The next part asks how the producer and buyer might discover a third use for a capability that a trial reveals. The later market test asks whether keeping that joint history improves decisions at the same level of risk.
