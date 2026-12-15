# Part II (continued) — Working Extensions §II.10–II.13

*Antifragility, agreements as obligations, agreements that can still change, and the dynamics of intent.*

**Status.** These four sections are working extensions to [Part II](PART_II.md). They take up items that §II.9 defers and prepare the ground for [§II.14, The Price of an Agreement](PART_II_CAPITAL.md). They are reproduced here as drafted, so that the references in §II.14 resolve inside this repository. Their empirical propositions are hypotheses. Nothing in them has been estimated on data.

**Relation to Parts IV–VI (added 14 December 2026).** [Parts IV–VI](PARTS_IV_VI.md) now carry these four questions further and are the reference treatment: [§V.6–7](PART_V.md#v6-when-disorder-helps-and-when-it-hurts) for antifragility, [§V.1–5](PART_V.md) for an agreement as a source of later opportunity and for the value of waiting, and [§IV.3–5](PART_IV.md#iv3-two-roles-for-a-hamiltonian) for the dynamics of intent. This chapter is kept as the earlier working paper. §II.14 refers to it, and its propositions are stated more generally than the worked cases in Parts IV–VI.

| Section | Question | What §II.14 takes from it |
|---|---|---|
| II.10 | Does greater variation raise expected net value, and what does a dollar earn in unfamiliar directions? | The dispersion response $\mathcal A(d)=\tfrac12[J(+d)+J(-d)]-J(0)$, computed in §II.14 §5F and §16A. |
| II.11 | How does an agreement act as both an obligation and a source of later opportunity? | The state $(C,I,G,A,K,L)$, the split between access and goal formation, and the gap between network surplus and privately recoverable cash. |
| II.12 | What is an agreement worth while it can still change? | The interval between proposal and commitment, and the test that separates a lasting change of purpose from a bargaining convention. |
| II.13 | What law moves intent between decisions? | The two-state open-system dynamics, the effect of an interim declaration and the reversal test that identifies retained history. |

---

## II.10 Antifragility and the return on capital deployed towards new goals

*Proposed extension to The Alignment Economy and Human Quantum Diversity*

A group can align very closely on a goal that lies far outside the directions in which the economy has invested. The strength of the agreement and the novelty of its direction answer different questions. A third question concerns the value of having that direction available when circumstances change.

Consider a network of buyers, manufacturers and financiers. One investment expands an existing invoice finance programme. A second creates a way to finance verified production milestones before an invoice exists. The first can help an established supplier produce more. The second may enable a new supplier to accept an order it could never previously have funded. Whether that second possibility is valuable depends on what subsequently happens to demand, who can exercise it and what it costs to keep available.

| Dimension | Question for the network |
|---|---|
| Efficiency | What does it cost to coordinate on a given set of goals? |
| Resilience | Which commitments can still be fulfilled after a disruption? |
| Generativity | What previously unimagined agreements can emerge? |
| Antifragility | Does greater variation increase expected net value? |
| Return on capital deployed in orthogonal directions | How much net value does each dollar earn by pursuing goals outside the dominant funded directions? |

### II.10.1 Antifragility

**A network exhibits economic antifragility with respect to a specified disturbance when greater dispersion of that disturbance, holding its mean fixed, increases the expected net value the network realises over a specified horizon.** A viable network must also respect an explicit limit on failure of its outstanding commitments.

Let $W_T(C,z)$ be the expected present value of economic surplus through horizon $T$, given initial configuration $C$ and disturbance $z$. Allow the network to adapt by forming new relationships, discovering new goals and changing production. Charge the costs of experimentation, adaptation, unsuccessful projects and failed commitments. Compare networks with the same initial resources and information.

For a simple test, compare a constant environment with two equally probable disturbances of the same magnitude and opposite sign.

$$
A_T(C,\delta)=
\frac{W_T(C,+\delta)+W_T(C,-\delta)}{2}-W_T(C,0).
$$

Positive, zero and negative values indicate a gain, neutrality and a loss from this particular increase in dispersion. This finite, symmetric test adapts Taleb and Douady's idea of sensitivity to dispersion.[1] It does not establish a response at other shock sizes, over other horizons or in the extreme downside tail.

Let $L_T$ measure the loss on agreements already outstanding when the disturbance arrives. Require $\Pr(L_T>B)\leq\epsilon$ for a stated loss budget $B$ and probability tolerance $\epsilon$. Fix the cohort of initial commitments so that abandoning obligations cannot improve the result by removing them from the denominator.

Resilience asks how well the economy continues to deliver through disruption. Antifragility asks whether exposure to variation improves the chosen outcome. To test whether the network has learned, remove the disturbance and give the exposed and unexposed networks the same subsequent set of opportunities. A persistent gain in the exposed network provides evidence of a capability acquired through experience.

### II.10.2 Return on capital deployed in orthogonal directions

**A goal is economically orthogonal to the extent that it lies outside the dominant directions of previously funded activity.** The reference economy, period and representation of goals must be specified before observing returns.

Represent each funded goal by a unit vector $g_j$ in a shared space of capabilities and intended outcomes. Let $K_j$ be the dollars committed to it during the reference period. Define the capital-weighted operator

$$
D_t=\frac{\sum_j K_j |g_j\rangle\langle g_j|}{\sum_j K_j}.
$$

Let $P_t$ project onto the leading eigenspaces of $D_t$ that account for a preselected share of its trace, for example 90%. For a proposed unit goal $g$ define

$$
o_t(g)=\|(I-P_t)g\|^2=1-\langle g|P_t|g\rangle.
$$

A score of zero places the goal inside the dominant subspace. A score of one places it entirely outside. The use of a dominant subspace matters because a small number of historical projects may already span a finite-dimensional space. The result depends on how capabilities are represented. If innovation can arise from a new combination of familiar capabilities, the representation should include their interactions.[2]

This score measures direction. The fidelity $Q_C$ of §II.5 measures how well participants can align on a particular target. An agreement can score highly on both. Orthogonality of goals also leaves open the possibility that their financial returns share a common funding risk.

Define an experimental portfolio using a threshold on $o_t(g)$ fixed before funding. Let $K$ be the initial capital deployed, and $B_T$ the present value of its incremental network benefits against a common baseline, net of all subsequent costs. Include failed experiments, effects on third parties and displaced activity. Count each gain once across the network. Record private cash returns separately from wider economic benefits.[3]

$$
\mathrm{ROI}_{\perp}(K,T)=\frac{\mathbb E[B_T^{\perp}(K)]-K}{K}.
$$

Compare it with the return on the same capital allocated to established directions. For a funding decision, estimate the incremental net value of the next dollar in each portfolio at a common horizon and under the same risk limits. Call a return high only against an explicit benchmark such as the best feasible alternative use of that dollar. A high average return on early experiments may disappear as the opportunity becomes crowded.

### II.10.3 When does exploration earn its cost?

Suppose either investment requires USD 1 million. The following figures are illustrative present values of incremental benefits in USD millions, before deducting the initial investment. Demand shifts down or up by the same amount. The probability of a shift is $p$, split equally between the two directions.

| Use of capital | Demand falls | Unchanged | Demand rises | ROI if unchanged | Expected ROI if a shift is certain |
|---|---:|---:|---:|---:|---:|
| Expand existing invoice finance | 0.80 | 1.20 | 1.40 | 20% | 10% |
| Enable milestone finance | 0.60 | 1.05 | 2.10 | 5% | 35% |

Expansion contributes negative USD 100,000 to the network's dispersion response. Milestone finance contributes positive USD 300,000. The latter can finance more orders when demand accelerates, but has a larger loss when demand falls. Both figures measure contributions relative to the common baseline. The economy as a whole could still be fragile.

$$
\mathbb E[R_{\parallel}]=0.20-0.10p,
\qquad
\mathbb E[R_{\perp}]=0.05+0.30p.
$$

The two allocations have equal expected returns at $p=37.5\%$. Above that threshold, milestone finance earns more per dollar under the assumed payoffs. If the network cannot absorb its downside, a smaller or staged experiment may be necessary. These hypothetical cash flows determine the crossover. Other payoff profiles imply different thresholds.

### II.10.4 A test for the network simulation

Hold population, initial commitments and capital constant. Compare a reporting tree, a dense graph and an intermediate configuration. For each, allocate the same experimental budget either to established goals or to goals outside the dominant funded subspace. Apply matched shock histories to all configurations and allow the same opportunities to change course.

Report the return per dollar, the change in the dispersion response and the tail loss on pre-existing commitments. Track newly discovered agreements separately from completed ones. A new goal earns economic value when realised, or through a separately justified terminal valuation of the remaining opportunity.

**Testable hypothesis.** Funding unfamiliar directions makes an economy more antifragile when successful experiments can expand across the network and the losses on unsuccessful ones remain contained. The hypothesis fails in settings where the experiments merely replicate common exposures, consume scarce resources needed for execution or spread losses faster than useful discoveries.

### References

1. Nassim Nicholas Taleb and Raphaël Douady, [Mathematical Definition, Mapping, and Detection of (Anti)Fragility](https://arxiv.org/abs/1208.1189).
2. D. Verhoeven, J. Bakker and R. Veugelers, [Measuring technological novelty with patent-based indicators](https://doi.org/10.1016/j.respol.2015.11.010).
3. Nicholas Bloom, Mark Schankerman and John Van Reenen, [Identifying Technology Spillovers and Product Market Rivalry](https://www.nber.org/papers/w13060).

---

## II.11 Agreements as obligations and sources of future opportunity

*Proposed extension to The Alignment Economy and Human Quantum Diversity. This section develops an economic interpretation of the relationship structure in §II.5 and the account of interaction in Part III. The empirical propositions below remain hypotheses.*

Consider two suppliers that finish the same order on the same day for the same margin. One had performed the task many times. The other has, for the first time, convinced a buyer and a lender to recognise a verified production milestone as grounds for financing work in progress. The accounts can show the same current profit while the suppliers face different economic futures.

There are two distinct ways in which this difference can matter. The second supplier may now accept orders it already wanted but could never finance. Alternatively, in working out what could be verified, the parties may conceive a new service that none of them had proposed. The first change concerns what the parties can do. The second concerns what they want to do together.

### II.11.1 The state of the economy

At date $t$ let the state be

$$
X_t=(C_t,I_t,G_t,A_t,K_t,L_t).
$$

- $C_t$ describes which parties can interact, as in the configuration of §II.5.
- $I_t$ describes the participants’ intentions. This state can be latent. Initial statements provide imperfect measurements.
- $G_t$ is the current set of proposed goals and agreements, including proposals that may be refused.
- $A_t$ contains outstanding obligations, their dates, terms and dependence on other commitments. Each is a realised alignment with an outcome still to be delivered.
- $K_t$ records capabilities, evidence and relationships that parties can reuse. A failed experiment can also produce useful information if subsequent behaviour demonstrates its use.
- $L_t$ records available funding, collateral, labour and bottlenecks. Financial liquidity cannot by itself relax every physical constraint.

A signed contract is a transition from a proposal to an obligation. It can consume capacity today. Successful delivery can generate surplus, release capacity and establish an ability that remains useful after the obligation disappears. Negotiation itself can change the set of goals. The dates of these changes need not coincide.

An agreement can involve several parties and prerequisites. The communication graph can remain pairwise while a contract is represented by a hyperedge linking a set of signatories and a set of required prior outcomes.

### II.11.2 Access and goal formation

For a fixed stock of resources and outstanding obligations, let $W(G,K)$ be the expected net surplus of the best feasible portfolio of future agreements. Include execution costs, losses, spillovers and displacement. Set policies 0 and 1 against the same external history. Write $G_0,G_1$ for the proposals each policy would generate and $K_0,K_1$ for its capabilities.

$$
\begin{aligned}
W(G_1,K_1)-W(G_0,K_0)
&=\big[W(G_0,K_1)-W(G_0,K_0)\big]\\
&\quad+\big[W(G_1,K_1)-W(G_0,K_1)\big].
\end{aligned}
$$

The first bracket values access to existing goals. The second values the change in proposed goals given the expanded capabilities. Reversing the order changes the allocation of any interaction. Averaging the two orders shares it equally. Neither convention makes unobserved counterfactuals measurable. If the two policies also change liquidity or outstanding agreements, either include those changes in the value function or report an additional term.

This separation matters because an economy can be very good at making a fixed menu feasible and very poor at creating new proposals. It is also possible to create many new proposals which the economy cannot execute. Both failures are visible in this formulation.

A minimal dynamic specification for the missing step is

$$
I_{t+1}\sim T(\cdot\mid I_t,C_t,H_t),\quad
G_{t+1}=(G_t\setminus D_t)\cup\Gamma(I_{t+1},K_t,C_t,H_t).
$$

$H_t$ is the ordered record of encounters and information. $D_t$ contains proposals retired because they were signed, withdrawn or superseded. $\Gamma$ is a rule for proposing goals and can generate a description absent from the initial list. The model must predict variation in that event using information available before it occurs. Simply introducing an unobserved variable for novelty would explain nothing.

A finite economic experiment can leave $T$ unspecified. The choice between a classical model with memory and a quantum formulation of intent should be settled by their predictions under controlled changes in who meets whom and in what order. The financing results below do not distinguish these representations.

### II.11.3 The value of research without the ability to rank it

Suppose the economy can scale one success, worth $v$. Each of $n$ statistically indistinguishable experiments costs $c$ and succeeds independently with probability $p$. The expected value of the programme is

$$
V(n)=v[1-(1-p)^n]-nc.
$$

The $n$th experiment is justified when $vp(1-p)^{n-1}>c$. This follows by subtracting $V(n-1)$ from $V(n)$. Knowledge of the distribution can determine a positive research budget even if every ranking of individual experiments is equally uninformative.

The network case is more interesting. One proof may substitute for another, make another valuable or compete with it for the same bottleneck. A useful local measure of complementarity is

$$
\kappa_{ij}(S)=W(S\cup\{i,j\})-W(S\cup\{i\})-W(S\cup\{j\})+W(S),
$$

holding the proposals and other resources fixed. A positive value means the two capabilities are worth more together at that state. Novel directions can be redundant. A familiar capability may be the missing complement. Geometric distance describes novelty, while this finite difference describes economic interaction.

If prior identities are randomly reassigned to $M$ future capability labels and the network has obtained $k$ distinct proofs, the probability of covering a specified requirement of $r$ distinct proofs is

$$
\Pr(R\subseteq S\mid k)=\frac{\binom{k}{r}}{\binom{M}{r}}.
$$

A single requirement gives $k/M$, while a two-proof requirement gives $k(k-1)/(M(M-1))$. This is an eligibility probability. Turning it into a surplus requires valuing the new contracts and the ones they displace. The calculation also illustrates why concentrating the research budget on a forecast of one future use may be misguided when that forecast has little information.

### II.11.4 Funding and the value of the next dollar

Let the policy $\pi$ set the price of preparation, the signing reference and the repricing terms on existing balances. Under the model's accounting, interest passed between members of the network is an internal transfer. Whether monetary support consumes real resources must be specified separately.

$$
J(\pi)=\mathbb E_\pi\left[\sum_{t=0}^{T}\beta^tY_t+\beta^{T+1}F(X_{T+1})\right].
$$

$Y_t$ is realised net social surplus, including the cost of failed commitments and actual experimentation costs. $F$ values only activity beyond the accounting horizon. A capability has no automatic dollar reward. Counting anticipated later sales in $F$ and again in $Y_t$ for the same dates would overstate the result.

For a fixed relief budget, the central policy experiment is to move a small amount $h$ from protecting existing commitments to supporting discovery, holding the signing price fixed. Define

$$
m_{D\leftarrow C}(h)=
\frac{J(B_D+h,B_C-h)-J(B_D,B_C)}{h}.
$$

Use this derivative only where support can be varied locally in this way. Otherwise compare the complete feasible policies. In particular, changing the discovery rate can change the composition of the loan book and hence the cost of protecting existing obligations. Fit all affected transfers before claiming budget neutrality.

A positive marginal value supports the transfer if the new policy satisfies stress and service limits. If limits bind, account for their shadow costs. Total unfinished obligations alone do not supply a sufficient rate signal. Their coverage, timing and dependence matter. The price of preparing an idea can fall while the price of signing another crowded commitment rises.

The corresponding model of a social planner is different from the pricing problem of a private lender. A lender can recover only the contractible share of future benefits. The gap between network surplus and privately recoverable cash flow is a reason to examine co-finance, shared facilities or contingent claims. It does not establish the size of an optimal subsidy. That requires the counterfactual private investment response and costs of raising funds.

### II.11.5 What would make this theory informative?

The claim that experimentation can pay under uncertainty is familiar in economics. The consequential empirical question for the alignment thesis is whether a history of interactions predicts the formation of valuable new agreements even after accounting for project quality, resources and access to pre-existing opportunities.

A field experiment could record independently stated goals before contact and randomly vary both access to a counterparty and allocation of a fixed financing allowance. Track proposals, revisions, failed attempts, later uses of evidence and the orders displaced. Assess novel proposals against a fixed definition without revealing treatment assignment to assessors. Include participants who accepted no offers.

For a cluster-level outcome $Y$ measuring verified surplus on goals absent from both initial lists, let $Y_{af}$ be the mean under contact invitation $a$ and discovery-oriented financing $f$. The interaction

$$
(Y_{11}-Y_{10})-(Y_{01}-Y_{00})
$$

estimates how the financing effect changes with assigned contact, given random assignment and appropriate handling of spillovers. Also report the two main effects, overall surplus and failure of existing obligations. An initially undisclosed goal can be mistaken for a new one. Independent pre-contact elicitation, prior records and coding of the sequence of negotiation reduce that risk but cannot eliminate it.

If contact changes proposal formation without private or social value, the economic claim weakens. If only old orders become feasible, the access mechanism is sufficient. If the interaction creates additional valuable goals after opportunity costs, the stronger proposition has support. A comparison with stateful classical alternatives would then be needed before attributing the result to quantum structure.

---

## II.12 The value of an agreement that can still change

*Proposed continuation of §II.11, with a link to the account of conversation in §III.2.*

A supplier wants payment before a product is dispatched. A buyer wants to pay only on acceptance. The supplier needs to finance production. The buyer needs protection against a failure to deliver. Their statements about timing conflict. Their underlying purposes may be compatible.

Suppose a third party can verify progress before the first payment. The two parties can now write an agreement whose payment schedule depends on that evidence. The new rule might have appeared on neither party’s initial list. It could have arisen through a conversation, a suggestion from an intermediary or a standard clause in a contract library. All three paths can lead to the same signature.

This ambiguity matters for the economic theory. We can often measure the value of the new agreement before we can identify the cognitive process that produced it.

### II.12.1 Four distinct changes

Let the state in §II.11 be augmented by a set of available contract rules $B_t$, a set of verifiable events $\mathcal E_t$ and a time at which a decision becomes irreversible. An interaction can connect people who could not previously find one another. It can enlarge $B_t$ by making new evidence verifiable. It can change what either party wants. It can also change when resources become committed.

Write $\mathcal P_t$ for the set of feasible portfolios of agreements. Members must be jointly acceptable, consistent with evidence and enforceable terms, compatible with existing obligations and feasible under common funding and production constraints. Two agreements can each be sensible in isolation while the pair is infeasible because both require the same person at the same time.

For a known state $s$, define the value of a portfolio as realised social surplus net of resources consumed, delays, losses and displacement, with transfers accounted for consistently. Let

$$
W(\mathcal P,s)=\max_{p\in\mathcal P} V(p,s).
$$

This is a benchmark for allocation. A particular market protocol may fail to attain it. A proposed agreement is economically additional if admitting it raises attainable surplus after its real costs. A newly signed agreement that simply replaces a better one can reduce realised value.

### II.12.2 A constructive account of a new agreement

Represent a payment schedule by shares at three dates. Let $a$ and $b$ be the two preferred schedules. Let $D(a,b)=\tfrac12\sum_j|a_j-b_j|$ and $d=D(a,b)$. Each party tolerates a distance $t$. The midpoint minimises the larger loss at $d/2$. Every other schedule has maximum distance at least as large by the triangle inequality. Thus a single unconditional agreement exists exactly when $d\le2t$.

Now permit a payment rule $(x,y)$ for two verifiable circumstances. If the parties have opposite decision weights $w$ and $1-w$ on those circumstances, with $w\ge1/2$, the best attainable maximum weighted loss is $(1-w)d$. To see this, the sum of losses is at least $(1-w)[D(a,x)+D(b,x)+D(a,y)+D(b,y)]\ge2(1-w)d$. Taking $x=a$ and $y=b$ attains equality.

The new payment rule contains a direction absent from the old set. For $m=(a+b)/2$,

$$
(a,b)=(m,m)+\tfrac12(a-b,b-a).
$$

The second term is orthogonal to every state-independent schedule $(z,z)$ in the Euclidean product on the two states. It vanishes for identical targets. A direction defined this way need have neither independent returns nor positive economic value. Its value depends on its future use.

If the second speaker adjusts a fraction $\lambda$ toward the first, and the first replies in the same way to the new message, the distance becomes $(1-\lambda)^2 d$. A verifiable agreement after the two replies is feasible if and only if

$$
(1-w)(1-\lambda)^2 d\le t.
$$

In some regions of the parameter space both changes are necessary. In others either one suffices. The return on an additional negotiation therefore depends on the contracts that are already available.

The construction shows how an interaction can generate a new feasible joint action. Both original needs may have remained intact. A stronger account of endogenous human goals must explain an independently observable change in what someone values.

### II.12.3 The time of commitment

The value of deferring irreversible investment is a familiar result in [real options theory](https://www.nber.org/papers/w3307). The question for an alignment economy is how the prior history of contact, contract design and financing alters the set of options available to exercise.

Suppose an economy can learn something material about demand before it has to choose the orders it will deliver. Let $\xi$ be the information then revealed. The value of retaining discretion, given a fixed set of available portfolios, is

$$
F(\mathcal P)=
\mathbb E_\xi\left[\max_{p\in\mathcal P}\mathbb E[V(p,s)\mid\xi]\right]
-\max_{p\in\mathcal P}\mathbb E[V(p,s)].
$$

With free information and no expiry the first decision maker can always ignore the signal. Hence $F\ge0$. If news never changes which portfolio is best, the value is zero. If waiting loses a customer or uses scarce collateral, the available sets differ and the sign must be recalculated.

Consider two financing regimes, 0 and 1, with similar expected relief budgets. Let $J_i^E$ be total value when later commitments are fixed before news. Let $F_i$ average the value of waiting over histories generated by regime $i$. Let $C_i$ be the additional real cost of retaining discretion, excluding expenses already in $J_i^E$. The difference in total value after allowing flexible commitment is

$$
\Delta J=\underbrace{J_1^E-J_0^E}_{\text{early commitment}}
+\underbrace{F_1-F_0}_{\text{additional flexibility}}
-\underbrace{(C_1-C_0)}_{\text{additional cost}}.
$$

The value of discretion is nonnegative for either regime under the assumptions above. Its difference across regimes can be negative. The original economy may already have excellent alternatives. Enlarging its menu can even add an order that is always preferred, reducing the value of learning while increasing the value of trade.

In a simulated example without a special upside for experimentation, reallocating relief to discovery costs $763 in expected discounted surplus per network under early commitment. When news moves the value of each submitted bid by ±$2,000, waiting adds $2,384 to the original network and $2,657 to the alternative. The incremental benefit is only $272 using unrounded numbers. At ±$5,000, the incremental benefit reaches $1,270 and the financing comparison becomes positive by $507. These figures illustrate a mechanism. They do not calibrate a real economy.

The relevant empirical object is the frequency and magnitude with which information changes the best feasible allocation before the commitment deadline. Counting opportunities misses that quantity. Counting contracts misses it too.

### II.12.4 Stability and the identification of intent

Measure delivery risk through the distribution of failures among commitments already undertaken. Measure sensitivity to dispersion along a named shock direction using $A(h)=[J(+h)+J(-h)]/2-J(0)$. A financing change can improve $A$ and worsen the adverse outcome, while leaving $A$ negative. State the direction, horizon, baseline and failure constraint whenever making a claim about antifragility. The value of waiting for information and the convexity of total output under a shock are different quantities.

A similar distinction applies to human intent. In the two-reply model, the final unconditional terms give the first speaker weight $(1+\lambda^2)/2$ and the second the remaining weight. Parties with unchanged private targets can adopt the same bargaining convention and temporarily accept an initial gap of at most $2t/(1-\lambda)^2$. Public decisions then agree exactly. Encoding the same update in a density matrix whose diagonal gives the date shares also reproduces these decisions.

A private test can discriminate between the first two mechanisms. Re-elicit incentivised choices in a payoff-matched decision without the original counterparty, now and after a delay. Under a lasting update the mean shift of the two private schedules is $\lambda(1-\lambda/2)d$. Under the specified temporary convention it is zero. Other mechanisms, including remembered information and temporary anchoring, call for matched controls. A claim about a new purpose requires additional evidence about the objective itself. A quantum account must specify observable choices that impose additional predictive restrictions and survive comparison with classical alternatives on new interactions.

A practical record of an alignment economy should therefore preserve the dates of first contact, proposal, verification, commitment and delivery. The interval between proposal and commitment is where a possibility can still change the allocation. After commitment, the same contract appears on the other side of the ledger as an obligation that the network must be able to honour.

---

## II.13 The dynamics of intent

*Proposed continuation of the working notes on the [YieldFabric thesis](https://github.com/yieldfabric/yieldfabric-thesis/blob/d7677dfa4a3e2f1d4689f0b154561d1515339f23/PART_II.md). Sections II.10–II.12 belong to the separate research series. The extension below is a hypothesis.*

Suppose a lender asks a supplier to prove that a shipment has arrived. Suppose it asks the supplier to decide which of two financing arrangements it prefers. Both questions produce information. The second may also change which arrangement the pair will eventually choose. This distinction matters whenever the design of an agreement determines how often its parties must declare their intentions.

### From a cost to a trajectory

Take the fixed goal projector $P$ of §II.5. Its contribution to the action is

$$
\int_0^T \operatorname{Tr}(P\dot\rho_t)\,dt
=\operatorname{Tr}(P\rho_T)-\operatorname{Tr}(P\rho_0).
$$

A normalised state also has constant trace. These terms and a penalty on entropy can score a path. A separate law must specify which path an interaction generates. If $P$ itself evolves, a further term $-\int \operatorname{Tr}(\dot P_t\rho_t)\,dt$ enters this identity. That is a distinct route to modelling the emergence of goals. Here the two alternatives are fixed.

Following the opening in §II.9, consider a minimal effective state for one unresolved joint decision. Let A be the incumbent rule, B the alternative, $Y$ and $Z$ Pauli matrices in this basis, and $\hbar=1$. Take

$$
\dot\rho=-i[\Omega Y/2,\rho]+\frac{\gamma}{2}(Z\rho Z-\rho),
\qquad \rho(0)=|A\rangle\langle A|.
$$

The dissipator corresponds to $L=\sqrt{\gamma/2}\,Z$. Here $\gamma\geq0$ is an inverse time, distinct from the entropy penalty weight of §II.5. The signed rate $\Omega$ quantifies a particular conversational protocol. Neither coefficient has been estimated in negotiations. The effective state concerns two possible agreements. It cannot establish entanglement between two people.

### A prediction hidden by a probability

Write $x=2\operatorname{Re}\rho_{AB}$ and $z=\rho_{AA}-\rho_{BB}$. The trajectory remains in the real plane with $x^2+z^2\leq1$. Then

$$
p_B=(1-z)/2,\qquad
\dot x=\Omega z-\gamma x,\qquad
\dot z=-\Omega x,\qquad
\dot p_B=\Omega x/2.
$$

Consider two states $(|A\rangle\pm|B\rangle)/\sqrt2$. Both give the same verdict distribution and have zero von Neumann entropy. A fixed protocol with positive $\Omega$ drives their probabilities of B in opposite directions. An equal incoherent mixture gives the same verdict distribution and stays stationary. Even the magnitude of coherence fails to distinguish the two pure states. The relevant quantity is relative phase expressed in a specified basis with respect to a specified generator.

The population difference obeys $\ddot z+\gamma\dot z+\Omega^2 z=0$ for a fixed drive. This equation is also a classical damped oscillator. It makes clear why the current choice distribution alone may omit a necessary initial condition. It provides a classical implementation of the richer state as well.

### What an interim declaration does

For a private, compulsory, nonbinding A/B answer with both outcomes retained, the full measurement channel is $\mathcal D(\rho)=P_A\rho P_A+P_B\rho P_B$. A partial disturbance $\mathcal D_\eta=(1-\eta)I_{\rm channel}+\eta\mathcal D$ sends $x\mapsto(1-\eta)x$ and leaves $z$ unchanged. This is an assumption about how asking works. An answer is neither an enforcement action nor an instruction to retain only the pairs giving a particular response.

In the ideal limit, a progress check acts on a separate evidence register. If the outcome is averaged and there is no feedback, a trace-preserving operation on that register alone leaves the reduced intent state unchanged. The dual channel maps the evidence identity to itself. Real evidence can convey news or alter incentives, so an experiment must hold information and consequences constant to isolate the effect of declaration.

Let $u$ be the probability of B after half a session from A. In the homogeneous, symmetric model it is also the reverse switch probability. The law of total probability after a full declaration gives

$$
p_{\rm vote}(T)=(1-u)u+u(1-u)=2u(1-u)\leq\tfrac12.
$$

This particular relation requires a restart and symmetric transition probabilities. It also follows from a classical restart rule. In a heterogeneous population with stable pair-specific $u_i$, the population prediction is $2\bar u(1-\bar u)-2\operatorname{Var}(u_i)$. A single pooled half-session probability is generally insufficient for the exact prediction.

### A sharper comparison using reversal

Let $(x,z)$ denote the state immediately before the midpoint. Write the half-session propagator as

$$
M_s=\begin{pmatrix} a & s x \\ -s x & z \end{pmatrix},\qquad s\in\{+1,-1\}.
$$

Here the first half has sign $+1$, and $s$ indexes the sign of the second drive relative to the first. For $g=\gamma/2$, $v^2=\Omega^2-g^2$ and $t=T/2$, the entries are $x=e^{-gt}\Omega\sin(vt)/v$, $a=e^{-gt}[\cos(vt)-g\sin(vt)/v]$ and $z=e^{-gt}[\cos(vt)+g\sin(vt)/v]$. Use the continuous limit at zero and real hyperbolic functions for $v^2<0$.

Multiplying $M_s$ by $((1-\eta)x,z)^\top$ yields

$$
p_s(\eta)=2u(1-u)+s(1-\eta)x^2/2.
$$

The full declaration should bring the two outcomes to the same value, exactly halfway between the two uninterrupted outcomes. This remains true under common dephasing. With no damping the uninterrupted reversal restores the incumbent with certainty. The uninterrupted forward sequence has $p_+(0)=\sin^2(\Omega T/2)$. A full declaration reduces this probability by half while raising the reversed outcome by the same amount.

The sign reversal is a hypothesis about an intervention. Simply arguing against B does not ensure it. Because standalone choice rates are even in the drive, independent reference sequences or a separately justified mapping from scripts to generators are needed to assign signs. A successful test should predict held-out script combinations before seeing them.

### The frequency of asking

For $n$ equal intervals and $n-1$ full interim choices under constant drive,

$$
p_n(T)=\frac{1-[1-2p_{\rm free}(T/n)]^n}{2}
\sim\frac{(\Omega T)^2}{4n}.
$$

The initial switch probability is quadratic in time because $x(0)=0$. Repeated projections can preserve the incumbent, a quantum Zeno analogue. A direct classical jump term gives a first-order contribution and can remove this limiting freeze. Constant drive also fails to select a permanently favoured option. For $\gamma>0$ and $\Omega\ne0$ the model tends to equal shares at long times, and for $\gamma=0$ it oscillates. The model is intended for finite conversations.

### Connecting intent to network value

Let $J_k(s)$ be discounted network surplus for rule $k$ in margin state $s$, and $\mathcal A_k(h)=[J_k(-h)+J_k(h)]/2-J_k(0)$. Under a single pre-shock choice independent of the network history,

$$
\mathcal A(p)=(1-p)\mathcal A_A+p\mathcal A_B,\qquad
\Delta J_{\rm lost}=s\,\eta\,x^2(\bar J_B-\bar J_A)/2,
$$

where $s$ in the second formula denotes drive orientation and $\bar J_k$ averages over the economic states with probabilities ¼, ½, ¼. The lost value is relative to no question, before any direct costs or informational benefits. The formula separates the value of the alternative from the effect of the protocol on reaching it. A positive spread gain is a finite test at a particular shock size. It leaves downside risk as a separate constraint.

A protocol that asks for more frequent declarations can reduce the incentive to fund a pilot even if the financing rate and fundamental quality of the project stay fixed. In a minimal example a pilot with real cost $C$ and benefit $V>0$ conditional on adoption is worthwhile if $pV>C$. Under undamped, constant-direction dynamics the midpoint vote changes the decision whenever $p_{\rm free}V/2<C<p_{\rm free}V$. This is a testable complement to the liquidity channel. It relies on actual declaration effects and fixed benefits.

### What evidence could decide

Randomise matched pairs across terminal-only, half-duration, neutral interruption, progress-only and provisional choice groups. Equalise exposure time, private incentives, information and enforcement. Reverse the starting rule in independent arms. Score half-session, timing, sign and frequency predictions on new groups, allowing for stable heterogeneity. Predefine the scripts, estimators and competing models.

Passive observation of a fixed latent preference has no intervention effect. A classical renewal model storing the last answer and time since elicitation reproduces the constant-script full-vote predictions by flipping with probability $p_{\rm free}(t)$ after elapsed time $t$. A signed classical state can reproduce even the reversal. The empirical case for quantum notation rests on useful joint restrictions and predictive economy across new settings. This two-state test cannot settle a physical claim about cognition.

**Mathematical and experimental background**

- [Lindblad (1976), On the generators of quantum dynamical semigroups](https://doi.org/10.1007/BF01608499)
- [Facchi and Pascazio (2008), Quantum Zeno dynamics](https://arxiv.org/abs/0903.3297)
- [Kvam and colleagues (2015), Interference effects of choice on confidence](https://doi.org/10.1073/pnas.1500688112). Their perceptual decision study motivates testing the effects of a prior choice. The economic magnitudes above have no empirical calibration from it.

---

*The working extensions continue in [§II.14, The Price of an Agreement](PART_II_CAPITAL.md).*
