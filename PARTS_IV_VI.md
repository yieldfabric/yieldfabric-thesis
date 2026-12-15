# Parts IV–VI — Financing the Alignment Economy

*Foundations, synthesis and verification for Parts IV, V and VI*

**Status.** Research continuation of the thesis: the consolidated edition dated 14 December 2026, added to this repository on the same day. The edition was written against revision `d7677dfa` of this repository, which is older than the rewrite of §II.6 and than the working extensions §II.10–II.16. The text is the author's, converted from its LaTeX source without rewording. Passages marked *Added in consolidation* are not part of the edition. Every number is synthetic. The figures the text prints were recomputed in Rust (crate `yfm-finance` of `yieldfabric-thesis-sim-rust`): 326 comparisons, all in agreement. The edition as received is kept in [`papers/financing/`](papers/financing/README.md) with its figures and LaTeX source.

| Order | Where | Content |
|---|---|---|
| 1 | Foundations, below | Why capital should wait, how the original thesis measures alignment, one ledger for the three Parts, a guide to rates, claims and units |
| 2 | [Part IV — From agreements to capital](PART_IV.md) | The order of meetings, consent, a two-date household with a flexible reserve, claims and their bounds, the credit charge and a first invoice market |
| 3 | [Part V — Financing discovery](PART_V.md) | A pilot and a second conversation, when disorder helps, research inside the household, matching funders to invoices, selling one block of liquidity |
| 4 | [Part VI — Pricing the last dollar](PART_VI.md) | Outside supply, the marginal bill against an average target, an adaptive rate that cycles, a moving ceiling that shuts capital out, a stopping rule |
| 5 | Synthesis, below | Discovery financed with outside capital, one invoice through the protocol, what the network should optimise |
| 6 | Technical notes, below | How the edition checked its calculations, its sources, its computational supplement |

## How these Parts join the rest of the thesis

*Added in consolidation.*

- **The law of motion.** [§II.5](PART_II.md#ii5-the-path-cost-hamiltonian) says its Lagrangian is a cost functional and not a generator of dynamics, and [§II.9](PART_II.md#ii9-deferred-extensions) lists the explicit operators as open. [§IV.3](PART_IV.md#iv3-two-roles-for-a-hamiltonian) supplies them for a meeting of two people, with a Hamiltonian that generates the channel.
- **One shared state.** The simulator behind Part II scores a pair by its best path. [§IV.4](PART_IV.md#iv4-from-a-meeting-to-a-future-use-of-capital) applies every meeting to one state of all three people. On the edition's example the two rules disagree: the route through the middle person scores 0.64 by the best-path rule and 17.42% on the shared state. The rewritten [§II.6](PART_II.md#ii6-phase-structure) records the same gap for larger structures. Part IV is the smallest case in which the shared-state rule can be computed exactly.
- **The standing of the quantum formalism.** [§II.1](PART_II.md#ii1-why-the-mathematics-is-quantum-in-form) uses quantum information theory as a working language and states the structural claim as a hypothesis. Parts IV–VI take the same position. [§IV.22](PART_IV.md#iv22-what-the-quantum-formulation-contributes) removes coherence between meetings and reports what changes, and [§VI.6](PART_VI.md#vi6-from-intent-to-demand-for-liquidity) states that a classical process with the same conditional law gives the same prices.
- **Goals that do not yet exist.** §II.6 notes that the reference simulation does not model how a goal comes to exist. Part V models one step of it: a pilot and a second conversation can add an opportunity that was not on the list. The list of what can be added is still supplied by the analyst.
- **Two invoice books.** [§II.14](PART_II_CAPITAL.md) §12 and [§IV.15–18](PART_IV.md#iv15-from-a-shadow-rate-to-a-funding-offer) price different invoices from different inputs: 5.9698% a year over a base rate of 3.603% in §II.14, 923.78 bp against an outside offer of 934.28 bp in Part IV. They are not two estimates of one quantity. Part IV's book is the one Parts V and VI continue. §II.14's figures are left as they are, since they are tied to its own Rust outputs.

| Earlier chapter | Now also treated in | How the two relate |
|---|---|---|
| [§II.10](PART_II_WORKING_EXTENSIONS.md) Antifragility | [§V.6–7](PART_V.md#v6-when-disorder-helps-and-when-it-hurts) | The same definition. Part V computes it for one decision tree: disorder helps only between shock sizes 41.31 and 341.54 |
| [§II.11–II.12](PART_II_WORKING_EXTENSIONS.md) Agreements as obligations and options | [§V.1–5](PART_V.md) | Part V gives the worked case: a right to search worth USD 14.71 when a second conversation is allowed and USD 7.07 when it is not |
| [§II.13](PART_II_WORKING_EXTENSIONS.md) The dynamics of intent | [§IV.3–5](PART_IV.md#iv3-two-roles-for-a-hamiltonian) | The two-state dynamics becomes a channel on three people, with a strict ranking of meeting orders that data could reject |
| [§II.14](PART_II_CAPITAL.md) The Price of an Agreement | [Part IV](PART_IV.md), [§V.9–14](PART_V.md) | A different household and a different book. §II.14 keeps what Parts IV–VI do not repeat: one valuation rule for equity, debt and first-loss capital, and the conservation law of its §11 |
| [§II.15](PART_II_NATURAL_RATE.md) Search, implementation and the real rate | [§V.8](PART_V.md#v8-returning-to-the-endogenous-real-rate), the synthesis below, [Part VI](PART_VI.md) | Compatible. The procedure moves the rate little and the financing terms move it a lot. §II.15 remains the reference for growth and the yield curve |
| [§II.16](PART_II_HIERARCHY.md) When a hierarchy is the right structure | Not treated | Stands unchanged |

## Changes made in conversion

*Added in consolidation.*

- Money is written "USD", as in the rest of the thesis. Where the edition uses the dollar sign as an index, the index is written USD.
- Figures are not embedded. Each caption is kept, with a link to the figure as a PDF in `papers/financing/figures/`.
- References to page numbers became links, and the contents page was left out.
- No sentence was reworded. Every number in the LaTeX source appears in the converted text.

## Reproducing in Rust

*Added in consolidation.*

```bash
cargo test --release -p yfm-finance                 # 2 tests, a few seconds
cargo run --release -p yfm-finance --bin finance    # writes results/finance/finance.md and finance.json
```

The crate rebuilds each construction from the definitions in the text: the meeting channel, the household, the claims, the credit charge, the invoice book, the discovery tree, the block sale, outside supply and the joint calculation. It makes 326 comparisons: 105 for Part IV, 88 for Part V, 104 for Part VI, 26 for the joint calculation and 3 for the notes added here. Of these, 291 are figures the text prints, and each was also confirmed to appear in the text of its Part. The remainder are identities, orderings and statements the text asserts.

Every printed figure is reproduced. All but one agree to the last printed digit. The exception is the supplier cost in §IV.18, printed 923.78140 and recomputed 923.78141, because the blended rate it is computed from is itself printed to five decimals.

Not recomputed in Rust: the simulated tables of §VI.2–5 and §VI.12, the supplier-protected rule across readiness states in §V.13, the strategic deviations of §V.14, and §IV.19–21 beyond the first column of the table in §IV.21.

The edition's own computational supplement is written in Python and is embedded in the PDF in `papers/financing/`. It was not run and is not part of the thesis's reproduction path, which is the Rust workspace.

---

# Foundations

## Why keep capital available?

A producer has a full order book and a customer who pays in 45 days. A carrier has spare space on the return trip. A conversation starts with the price of moving goods. It ends with a proposal to recover and reuse the customer's packaging.

There are now three different reasons to supply money. The producer needs to bridge a known payment date. Someone has to bear the loss if the customer defaults. And the partners need a small experiment to learn whether the new service is worth building. A financier might reasonably support any one of these activities and decline the other two.

### The question inherited from the thesis

In *The Alignment Economy and Human Quantum Diversity*, Arturo Rodriguez asks what people can come to want through interaction. His starting point changes the financial problem. Committing all available resources to the projects visible today can remove the ability to act on a more valuable project that tomorrow's conversation makes possible.

The argument of this volume is that the timing, dependence and discoverability of agreements can change the value of liquid capital. We develop this claim in three steps.

### IV. What is a unit of flexibility worth?

Model who meets whom and which proposals receive consent. Choose how much to invest and how much to leave available. The resulting exchange value between goods today and goods later gives a real interest rate. The distribution of outcomes still matters when pricing claims.

### V. Can a conversation be an investment?

Let a pilot change which agreements people can propose next. Its value includes the right to act on what is learned. The experiment also asks when wider variation in outcomes helps, who pays for an additional loan and whether auction proceeds can sustain further search.

### VI. How much outside capital should enter?

Before a promise, weigh the value of one more funded use against its full cost. After a promise, compare ways to provide the agreed amount on time. These decisions use different information. A cheap auction can leave an expensive shortfall.

> This is a research continuation of the original thesis, version 1.0.2026. The arguments, assumptions and worked examples needed here are stated in this volume. The numerical results come from synthetic economies. No observed loan performance or live pricing recommendation is implied.

## How the original thesis measures alignment

### Part I. The participants can change the goal

Two people can differ in skill while agreeing completely on the job. They can also interpret the same situation differently enough to change what the job should be. The second kind of diversity matters when the goal itself is still forming. A hierarchy can organise delivery of known tasks while filtering out the encounters that would reveal new ones.

Consider three people A, M and B. Routing a request through M takes two steps. A direct link takes one, costs something to maintain and permits a conversation that might alter the proposal. Whether to maintain it depends on how often the pair needs it, what they might discover and the cost of keeping it open.

### Part II. Two ways to score the network

Let $C$ be the active links of a connected graph on people $\Phi$. For a goal $g$, let $P(g)$ be its weight in a probability distribution of goals and $w_{ij}^{(g)}$ the importance of coordinating pair $i,j$. Part II evaluates a weighted loss

$$\mathcal D(C)=\sum_g P(g)\sum_{i\lt j}w_{ij}^{(g)}\thinspace \ell_{ij}^{(g)}(C).$$

For routing, $\ell$ is shortest-path distance. For lost alignment potential, $\ell=1-Q_C(i,j\enspace \Phi,g)$, where $Q_C$ is a normalised score for reaching a goal-compatible joint state along the best path. A graph can do well on one criterion and poorly on the other. A concentrated set of needs may justify few links. Broader needs can make additional links worthwhile.

The thesis adds link maintenance and a term measuring incompatibility of interpretive frames. The latter cancels when frames and people are fixed. Diversity can still affect how meetings unfold. In [§IV.3](PART_IV.md#iv3-two-roles-for-a-hamiltonian) we separate the score for a completed configuration from an operator that generates a meeting. In [§IV.7](PART_IV.md#iv7-one-economic-objective-for-three-choices) we choose a new criterion for comparing dated resource allocations.

### Part III. What the machine may do

Two humans use a shared conversational system to test possible terms. An AI agent can translate, remember the sequence, check resources and compare funding plans. Its optimisation needs a mandate. The parties determine what they accept. A modelled probability of consent cannot authorise a transaction.

> The original argument is developed in §§I.4–10, II.2–6, II.8–9 and III.1–4. We use its quantum formalism as a representation of context and meeting order. A classical process that preserves the same relevant history can reproduce the decisions in these examples.

## One ledger for the three parts

We can carry a single question through all three parts. How much would an extra unit of a real good today be worth in goods delivered at maturity? The underlying calculation has two dates, with 45 days between them. A household represents the agreed objective of the network for this experiment.

### What enters the ledger

There are 100 goods at each date before decisions. The household invests $K$ in an existing activity and keeps $L$ available for ordinary agreements. Each of $N$ approved opportunities can use .10 units. A trial may require $D$ goods set aside today. Its net outcome $X$ is measured in illustrative dollars, scaled by $\xi=.001$ goods per dollar. An outside source may supply $x$ goods today against certain repayment $P(x)$.

```math
\begin{aligned}
c_0&=100+x-K-L-D,\\
c_1&=100+1.02K-.025K^2+L+.012\min(L,.10N)\\
&\quad+D+\xi X-P(x).
\end{aligned}
```

Capital returns once. The term $D+\xi X$ releases unused research funds and credits the operating result after actual expenses. Under free deferral $D=0$ and the same net payments fall due at settlement. Choose $0\le K,x\le .5$ and $0\le L\le .30$ to maximise $\log c_0+\mathbb{E}\log c_1$ for each allowed programme.

### How to read each experiment

| Experiment | Which decisions and risks are present? |
|:--|:--|
| [IV.7–9](PART_IV.md#iv7-one-economic-objective-for-three-choices) | Set $x=D=X=0$. Vary the order and dependence of approvals. The probability of using reserves changes. |
| [V.8](PART_V.md#v8-returning-to-the-endogenous-real-rate) | Keep $x=0$. Add a pilot and a possible second project. Even without a pilot a shock can damage resources. |
| [VI.7–9](PART_VI.md#vi7-deriving-the-open-economy-rate) | Set $D=X=0$. Outside capital changes the amount available today and creates a bill at maturity. |
| [Joint calculation](PARTS_IV_VI.md#financing-discovery-with-outside-capital) | Choose investment, reserve, imports and a research mandate together. Compare the timing of the research outlay. |

### Where the ledger ends

The household's rate is a valuation of real goods. The receivables experiments work in dollars and add fees, default, recovery and actual terms of simulated offers. They test whether a set of commitments can be fulfilled at a mutually acceptable cost.

> The common ledger fixes the numerical case to make comparisons easy. The general derivation in §IV.7 allows other endowments and time preferences. A direct link between the real rate and an investor's available choices is an additional hypothesis, tested in §IV.19.

## A guide to rates, claims and units

The word *rate* has several meanings in a funding discussion. To pin down which is intended, identify the claim, whose opportunity is being valued, and when the money changes hands.

| Quantity | Economic meaning |
|:--|:--|
| Real shadow rate $r^{\ast}$ | A marginal exchange of current consumption for certain future consumption under the specified objective. |
| Outside rate $o_i$ | The return provider $i$ can obtain elsewhere on comparable terms, assumed available in the experiment. |
| Minimum coupon $k_j$ | The promised coupon that satisfies the participation condition for layer $j$ after risk, payment and capacity costs. |
| Supplier rate $u$ | The cost of receiving the net advance now in exchange for the invoice face value at the end of the term. |
| Clearing rate | An outcome of offered quantities, eligibility, matching and settlement. Different layers may clear at different rates. |
| Blended cost | The cost across sources, weighted by principal for a common term, including any standby fees that apply. |
| Marginal cost | The change in the entire funding bill for an extra unit. It can include increases on units already in the same auction. |

### Moving between units

Throughout, $T=45/365$ years and $\delta=T/10^4$. One annual basis point (bp) costs $\delta$ per dollar of principal over the term. The annual readings of a given real return satisfy

$$R=1+r^{\ast}T,\qquad r_H=\frac{R-1}{\delta}=10^4r^{\ast} .$$

Here $R$ is the gross real return over the term. The two annual readings are a decimal and basis points. For instance, 5.8349% and 583.49 bp describe the same annual rate.

### Local notation

In the real allocation $Q_n$ is a state weight, $A$ is the price of a sure unit, and $d$ is demand per approval. In procurement $Q$ is a funding amount and $A(G)$ is an average cost on gap $G$. The dollar loss charge $H$ in the invoice book differs from the pool budget $H$ in §VI.2. The trial shock $a$ and the outside supply intercept $a$ belong to different experiments. In the joint calculation we call the latter $s$.

> A venture equity fraction, a target after-risk yield on first-loss capital and a promised debt coupon give different rights. No conversion of units makes these claims interchangeable. The payoff waterfall is developed in §IV.12.

---

Parts IV, V and VI come here in the reading order: [Part IV](PART_IV.md), [Part V](PART_V.md), [Part VI](PART_VI.md).

---

# Synthesis

## Financing discovery with outside capital

What if the network could borrow to keep the experiment alive? We now solve the [common ledger](PARTS_IV_VI.md#one-ledger-for-the-three-parts) with all three parts active. The household can invest, hold flexible reserves, choose a research mandate and obtain outside goods. This calculation is new to the combined edition.

### One decision across the three parts

Use the direct-last order in [§IV.4](PART_IV.md#iv4-from-a-meeting-to-a-future-use-of-capital). Three ordinary approvals arrive independently of each other and of the research trial. Fix the trial shock amplitude at USD 100 and the scale at .001 goods per illustrative dollar. Compare the five mandates of [§V.8](PART_V.md#v8-returning-to-the-endogenous-real-rate). With prefunding, set aside zero, .109 or .118 goods according to the largest permitted spend. With free deferral, hold nothing up front. Disruption reduces resources by .008 goods under every mandate.

For an outside supply intercept $s$ in bp, take $P(x)=x+\delta(sx+300x^2)$ as in [§VI.8](PART_VI.md#vi8-one-supply-curve-three-prices). At each reserve choice, solve jointly for the gross rate $R$, investment $K$ and imports $x$. Brackets project to the stated interval.

$$R=\frac{1}{\mathbb{E}[c_0/c_1]},\quad K=\left[\frac{1.02-R}{.05}\right]_0^{.5}, \qquad x=\left[\frac{(R-1)/\delta-s}{600}\right]_0^{.5}.$$

Check the one-sided reserve conditions in [§IV.8](PART_IV.md#iv8-the-joint-solution) and compare utility across mandates. In every row below the chosen plan allows a second conversation after either pilot report.

| Outside supply | Pay at settlement: Imports | Pay at settlement: Rate (bp) | Reserve up front: Imports | Reserve up front: Rate (bp) |
|:--|--:|--:|--:|--:|
| Closed | 0 | 594.13 | 0 | 731.49 |
| Starts at 400 bp | .17597 | 505.58 | .23126 | 538.76 |
| Starts at 500 bp | .06460 | 538.76 | .13095 | 578.57 |
| Starts at 600 bp | 0 | 594.13 | .07434 | 644.61 |
| Starts at 800 bp | 0 | 594.13 | 0 | 731.49 |

### The same project can create a different need for cash

At 600 bp, prefunding alone changes the borrowing decision. The average rate paid is 622.30 bp and the marginal rate is 644.61 bp. At 400 bp, access to outside goods narrows the difference between the two domestic rates from 137.36 to 33.17 bp. The trial's payoff law is unchanged throughout.

> Rates in the table are domestic real shadow rates. Zero imports mean there is no external transaction price. Free deferral isolates timing. A commercial deferral facility would have to be priced. The model assumes certain external repayment and makes no claim about the cost of a risky invoice.

## One invoice through the protocol

Imagine the packaging trial has led to ordinary repeat orders. The supplier now seeks an advance against an accepted invoice. The research risk has already been taken. Financing the invoice requires a decision about the customer's obligation, the cost of capital and the risk borne by each provider.

### Follow request R4 through one frozen book

Use the five synthetic requests in [§IV.16](PART_IV.md#iv16-a-dollar-ledger-for-receivables). The supplier wants a USD 1m gross advance. At the stated fee, USD 999,383.56 reaches the supplier. Its alternative costs 933.2814 bp. The supplier asks for at least 10 bp of improvement, which puts the ceiling at 923.2814 bp.

The common-price allocation costs 923.7814 bp. R4 misses by half a basis point. The request is still eligible and the supplier still needs funding. Its recorded outcome should identify the price constraint.

In the supplier-protected allocation of [§V.12](PART_V.md#v12-who-pays-for-wider-access), S1 offers USD 800k at 530 bp and P4 offers USD 200k at 816 bp after risk. The originator separately posts USD 100k. The cost before stake and other charges is

$$w=.8(530)+.2(816)=587.2\ {\rm bp}.$$

The face calculation in [§IV.17](PART_IV.md#iv17-from-the-invoice-face-to-a-bid) gives USD 1,010,744.85. R4's cost becomes 922.0949 bp. Compared with its outside offer this saves USD 137.83 on full payment, or USD 137.31 in expectation under the model's paying share. The first three suppliers also improve their quotes. Some funders receive lower yields than in the common-price allocation.

### When it pays to reconsider the pairs

Now raise senior alternatives by 2 bp and remove S2 and P2. Matching equal ranks and then assigning the most expensive retained pair to the largest budget funds three requests. The four highest budgets, in descending order, are 629.20, 604.31, 589.38 and 588.38 bp. Rearranging the same first four available offers on each side gives

```math
\begin{array}{c|rrrr}
\text{Pair}&\text{S5/P5}&\text{S4/P4}&\text{S3/P1}&\text{S1/P3}\\
\text{Blend in bp}&594.4&591.2&589.2&586.6
\end{array}
```

Each fits. When the test in [§VI.15](PART_VI.md#vi15-a-stopping-rule-that-preserves-affordable-fills) passes, later bids cannot increase volume under that fixed matching rule. Changing the rule can still improve volume.

> The second example is a fresh allocation using the original supplier limits. It makes no guarantee to preserve earlier quotes. Permuting the pool assignments improves volume in 8 of 2,048 availability subsets after the 2 bp shock and in none at the original offers. Details are in the computational supplement.

## What the network should optimise

The original thesis asks what a network allows people to want together. A financial system adds a second question. Once an idea is possible, will the resources to try it still be available?

A meeting can create an opportunity. Keeping capital available can preserve it. A promise to one group then uses capacity that another group might need. A useful objective must account for all three effects.

### A proposed mandate for the first application

For new requests, compare the expected value of completed uses and future options with the real resources they consume, the cost of outside funds and the losses they expose the network to. Compare plans over the same horizon, allowing for how each decision changes the next set of opportunities. Treat consent, existing promises and risk limits as constraints. Cancel transfers between parties inside the chosen network when measuring their combined surplus.

For a first receivables pilot, protect the original supplier quotes and require every provider to clear its participation threshold. Publish the additional amount that could be funded by relaxing that protection, together with who would pay more. Where a provider has a contractual entitlement, preserve it. A gain relative to an unaccepted quote is different from a right established by a contract.

### Keep three records

**What people chose.** Preserve the goal, who approved it, changes in scope and the decisions that were declined. This is the evidence needed to distinguish a new possibility from a change of method.

**What the network could deliver.** Record the amount requested, offers at comparable depths, claims on shared liquidity, cost of backup funds and eventual settlement. Count rejected, withdrawn and unneeded requests separately. A vacant auction gives no evidence that the need disappeared.

**What survived the outcome.** Measure performance, losses, participation at the next auction and whether a failed pilot left a reusable capability. A network that withstands a shock has shown resilience. A claim of antifragility requires evidence of a gain after damage and adaptation costs against a specified comparison.

### The central result

A rate can summarise the value of moving one unit through time. It cannot preserve the joint history needed to value every claim or decide whose opportunity deserves support. For YieldFabric, retaining that history is as important as deriving the rate.

> The mathematical constructions establish conditional results. The mandate is a proposal for comparison in a shadow pilot. Its effects on real participants, strategic entry, growth and systemic stability remain empirical questions.

---

# Technical notes

## How the calculations were checked

### IV. Agreements and capital

Apply the pair maps in [§IV.3](PART_IV.md#iv3-two-roles-for-a-hamiltonian), form the count probabilities in [§IV.6](PART_IV.md#iv6-from-proposals-to-a-demand-distribution) and solve [§IV.8](PART_IV.md#iv8-the-joint-solution) for each schedule. At fixed $L$, maximise over $K$ using its derivative and endpoints. Check all reserve knots and intervening intervals. Compare values after maintenance. In the invoice book integrate the credit losses, sort offers and enumerate the provider subsets.

- Symbolic matrices verify both paths, all six three-edge orders, the gap signs and the endpoints. Matrix exponentiation checks the rotation. The count effects sum to the identity and reproduce the scalar probabilities.
- An independent optimiser agrees within $6\times10^{-8}$ goods across 100 seeded economies. Finite differences recover the gross return within $2\times10^{-9}$. A linear programme and 101 mixtures check the bounds in [§IV.14](PART_IV.md#iv14-an-exact-interval-for-the-residual).
- Independent integration checks the credit charge. The market tests include costs, ticks, strategic bids and timing. The first lab covers 924 economic states and 2,387 feasible schedule rows.

### V. Discovery and auctions

Backward induction on the event tree agrees with direct formulas. The checks cover the generator, 20 marginal-rate identities by finite differences, 2,048 readiness states and 120 full-book pairings. Order statistics and numerical integration provide independent checks on the scarce-block sale. The measured return on discovery depends on the specified opportunity set, cash timing and damage function.

### VI. External supply and feedback

An independent optimiser checks 96 allocation solutions. The stopping rule is compared with full affordable collection in 16,384 states. The pricing experiment separates calibration from evaluation on new draws. The stability experiment compares policies on the same random paths. Its intervals describe simulation uncertainty conditional on the inputs.

### Joint calculation

Across two shock sizes, two funding dates, five outside supply cases and five mandates, direct optimisation agrees within $10^{-7}$ goods for all 100 allocations. Twenty marginal endowment ratios agree to within .00002 bp. The separate controls recover the closed benchmark, the trial mandates and the open case without research. A second script checks the worked invoice and all 4,096 pairing comparisons.

> The three original numerical studies and their lab tests were rerun for this edition. Their distributed outputs matched the respective SHA-256 manifests. Internal agreement checks arithmetic and implementation. External validity still requires observations of actual decisions, costs and performance.

## Sources for the economic model

### The original thesis

[Rodriguez, Arturo. *The Alignment Economy and Human Quantum Diversity*. Version 1.0.2026.](https://github.com/yieldfabric/yieldfabric-thesis/tree/d7677dfa4a3e2f1d4689f0b154561d1515339f23) This edition follows the three parts and annex at revision `d7677dfa`. Part I develops the alignment interpretation. Part II supplies the formal objects, score and channel. Part III describes the conversational setting.

Sections II.2–5, II.8 and II.9 are especially relevant to the shift from a network comparison to an explicit sequence of meetings. The generator, the instrument recording consent, the dated allocation and the financing experiments are constructions of this continuation.

### Quantum channels and order

[IBM Quantum Learning, *Channel representations*](https://quantum.cloud.ibm.com/learning/en/courses/general-formulation-of-quantum-information/quantum-channels/representations-of-channels), covers dilation and Kraus maps. [Wang, Solloway, Shiffrin and Busemeyer (2014), PNAS](https://doi.org/10.1073/pnas.1407756111), motivate testing quantitative restrictions across question orders. Their empirical setting differs from commercial negotiations.

### Valuation, liquidity and incomplete information

[Kim and Wright (2005), FEDS 2005-33, §2.1](https://www.federalreserve.gov/pubs/feds/2005/200533/200533pap.pdf), give marginal-utility identities for real and nominal pricing. [Holmström and Tirole (1998), *Private and Public Supply of Liquidity*](https://doi.org/10.1086/250001), and [Kashyap, Rajan and Stein (2002), *Banks as Liquidity Providers*](https://doi.org/10.1111/1540-6261.00415), provide context for future liquidity demand and shared reserves.

[Bertsimas and Popescu (2002), *On the Relation Between Option and Stock Prices*](https://doi.org/10.1287/opre.50.2.358.424), develop optimisation bounds on contingent claims. [Cousin and Laurent (2008), *Comparison Results for Exchangeable Credit Risk Portfolios*](https://doi.org/10.1016/j.insmatheco.2008.02.005), address dependence and tranche payoffs. The bound in [§IV.14](PART_IV.md#iv14-an-exact-interval-for-the-residual) conditions on consent and an optimised reserve.

### Innovation and the value of learning

[Weitzman (1998), *Recombinant Growth*](https://doi.org/10.1162/003355398555595), and [March (1991), *Exploration and Exploitation in Organizational Learning*](https://doi.org/10.1287/orsc.2.1.71), motivate combining existing inputs and comparing exploration with production. [Blackwell (1953), *Equivalent Comparisons of Experiments*](https://doi.org/10.1214/aoms/1177729032), provides a decision-theoretic benchmark for valuing information.

> Titles and author names link to the cited works. All definitions and numerical inputs used to follow the worked examples are provided in the text. Citations identify intellectual starting points and comparisons.

## Sources for market design and stability

### Exposure to variation

[Taleb and Douady (2013), *Mathematical Definition, Mapping, and Detection of (Anti)Fragility*](https://doi.org/10.1080/14697688.2013.800219), motivate a comparison of responses to dispersion. Part V specifies when decisions can be revised, what information is available and which losses must be charged before testing for an improvement.

### Collection, bidding and payment

[Royal Swedish Academy of Sciences (2020), *Improvements to Auction Theory and Inventions of New Auction Formats*](https://www.nobelprize.org/uploads/2020/09/advanced-economicsciencesprize2020.pdf), discusses strategic equivalence across formats. [Katok and Kwasnica (2008), *Time Is Money*](https://doi.org/10.1007/s10683-007-9169-x), study clock speed experimentally.

[Ausubel, Cramton, Pycia, Rostek and Weretka (2014), *Demand Reduction and Inefficiency in Multi-Unit Auctions*](https://doi.org/10.1093/restud/rdu023), Review of Economic Studies 81, 1366–1400. Strategic responses are one reason that comparing outcomes from identical offers does not establish which mechanism will attract the best offers.

### Institutional comparisons

[Reserve Bank of India, *Trade Receivables Discounting System*, question 6](https://www.rbi.org.in/commonman/english/scripts/FAQs.aspx?Id=3138), describes financier bidding on accepted invoices. The [Federal Reserve's *Term Auction Facility Terms and Conditions*](https://www.federalreserve.gov/monetarypolicy/files/TAFtermsandconditions.pdf) give a historical example of common-price lending.

[US Treasury, *FAQs about Auctions*](https://www.treasurydirect.gov/help-center/faqs/auction-faqs/), describes awards tied to the highest accepted competitive rate, yield or discount margin. [Bank of England, *Using the ILTR*](https://www.bankofengland.co.uk/markets/using-the-iltr-guide-for-participants), illustrates an operation with bids for quantities and spreads. These markets operate with their own mandates and collateral arrangements.

### Feedback and price limits

[Ezekiel (1938), *The Cobweb Theorem*](https://doi.org/10.2307/1881734), Quarterly Journal of Economics 52, 255–280. The lagged adjustment mechanism in §§VI.10–11 is a form of cobweb dynamics. Its numerical bounds depend on the slopes in the model.

[Ferrari, Masetti and Ren (2018), *Interest Rate Caps: The Theory and The Practice*, World Bank Working Paper 8398](https://documents1.worldbank.org/curated/en/244551522770775674/pdf/WPS8398.pdf), review effects on credit access and fees. Retail price limits differ from the procurement rules in Part VI.

> The auction examples isolate incentives and accounting effects. The cited institutional arrangements supply context. They do not establish the performance of a YieldFabric market.

## Reproducing the research

The electronic edition contains one optional attachment, `YieldFabric-Research.zip`. The full argument, derivations and results can be read without opening it. To work with the simulation data, save the PDF locally and open the Attachments panel of a PDF reader that supports embedded files. Extract the archive into a new folder.

### Explore the three experiments

Under `series`, each folder is named for a part. Open the indicated page from its folder. These pages work offline and do not submit bids or connect to a financial service.

| Part | Interactive file | First comparison |
|:--|:--|:--|
| IV | `Network-Lab.html` | Keep direct contact last. Switch between independent and bundled approvals. Watch reserve use. |
| V | `Network-Lab.html` | Compare the value of a second conversation and the allocation protecting existing supplier quotes. |
| VI | `Stability-Lab.html` | Compare the 600 bp target with the least-cost tested ceiling. Change the outside conditions. |

### Run the numerical models

The archive includes the Python sources, fixed inputs, simulated tables, figure files and the source of this edition. Start with the top-level `README.md`. Reproduce each part from its own directory using Python with the listed dependencies. The optional lab checks also use Node.js. Run in a working copy because the scripts regenerate their output tables.

In `integration`, `joint.py` solves the combined example and `invoice.py` checks the supplier calculation and the scope for alternative matches. The preferred allocations are in `selected.csv`. The file `joint.csv` retains all 100 candidate allocations so that a reader can verify the alternatives.

### Reading the results

The chapter tests cover model arithmetic and simulated actions. The tests of the interactive pages exercise calculations and rendering routines. The approval states, timing, investor offers and defaults are examples. A policy that performs well here still needs prospective comparison on terms participants can genuinely obtain.

> Consolidated research edition, 14 December 2026. Original thesis by Arturo Rodriguez, version 1.0.2026. The text integrates the studies originally titled *From agreements to capital*, *Financing discovery* and *Pricing the last dollar*.
