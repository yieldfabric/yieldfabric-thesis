# Part II (continued) — §II.14 The Price of an Agreement

*Equity, debt and liquidity in the alignment economy*

**Status.** Working extension to [Part II](PART_II.md), continuing [§II.10–II.13](PART_II_WORKING_EXTENSIONS.md). Research draft for the thesis and protocol teams, 14 December 2026, revised and extended in the same month. Every number is synthetic and is reproduced by the Rust workspace `yieldfabric-thesis-sim-rust` (crates `yfm-econ`, `yfm-pricing` and `yfm-venture`; Appendix C gives the commands). Section numbers 1–21, 5A–5D and Appendices A–B are those of the original draft. Sections 4A, 5E, 5F, 11A, 16A and Appendices C–E are new.

**Relation to Parts IV–VI (added 14 December 2026).** [Part IV](PART_IV.md) is now the reference treatment of how agreements become demand for capital, and [§IV.15–18](PART_IV.md#iv15-from-a-shadow-rate-to-a-funding-offer) is the reference invoice book, which Parts V and VI continue. This chapter is kept as an earlier working paper. It still holds what Parts IV–VI do not repeat: one valuation rule for equity, debt and first-loss capital, the test for the order of negotiated terms in §4A, the economies of §5C–5F and the conservation law of §11. Its standard invoice (§12, a supplier cost of 5.9698% a year) and the invoice of Part IV (923.78 bp) are two books with different inputs. They are not two estimates of one quantity, and the figures here are left as they are because they are tied to this chapter's own Rust outputs.

---

## II.14 The price of an agreement

Consider a toolmaker who agrees to build a machine that has never existed. An investor can pay for the first attempt in exchange for a share of whatever the machine becomes. Six months later a buyer signs an order. A lender can now advance money against a payment with a specific amount and date. A third party may have to put its own capital at risk before the lender will fund the order.

What changed in those six months? Some uncertainty disappeared. A new capability appeared. An agreement that had been impossible became financeable. The same dollar could have helped at any of these moments, but each commitment would have given its owner a different claim and closed off different alternatives.

**The claim of this chapter is that we can price all three decisions with one question.** What must the investor receive, in the states in which it matters, to give up the next best use of their capital?

We derive a common valuation rule and apply it to a pilot and a book of receivables. The strongest result is a restriction on the model itself. When all investors price each future dollar alike and total resources and losses stay fixed, changing who bears a loss can change every layer’s rate while leaving the supplier’s aggregate financing cost unchanged. A genuine saving must have an identifiable source.

#### How to use this chapter

| Reader | Route through the argument |
|---|---|
| Thesis researcher | §§1–8 derive the model. §4A says when the order of terms matters and what could distinguish a quantum from a classical description. §§5A–5F build economies that generate their own safe rate. §§15–17 set out correspondence, evidence and tests of economic meaning. |
| Protocol engineer | §§9–14 translate claims into cash. §11A isolates the one component of supplier cost that the structure can remove. §§18–20 specify the comparison, the quantities available at a quote, fixtures and acceptance tests. |
| Both | §16A reports what the Rust runs establish. §21 sets out the common research decision. Appendices A and B specify the inputs, C the commands and seeds, D the units, E the assumptions and the status of each result. Model outputs are synthetic. Dollar examples use USD and simple annual rates. |

The 45-day protocol calculation takes its benchmark from assumed economic inputs. The separate one-year experiment solves for saving and investment. Neither exercise estimates a central bank rate. The new pricing rule has yet to be tested against the original contract engine.

#### What this revision changes

The draft of 14 December 2026 was checked line by line and its simulations were rebuilt in Rust. Its algebra stands: every displayed formula and every reported number was reproduced. The revisions are additions, placed in lettered sections so that the original numbering still resolves.

| Where | What is added | Why |
|---|---|---|
| §4A | The two-rotation model of §4 gives the same answer whichever conversation comes first. An instrument in which the order of terms matters, with a closed form in the sharp case. | §5B's hypothesis about sequence could not be stated in §4. |
| §4A | Retained history is identified by reversing an intervention, and is reproduced by a classical filter with one hidden signed number. Two cross-order restrictions and what they can certify. | States exactly where a quantum description could add predictive content, and where it cannot. |
| §5E | An alternative use for saving. The identity $(1+r_f)(1+\psi)=\mathbb E^q[R_m]$. The first-order condition when outcome probabilities depend on scale. | §5D measures the rate against an economy with no way of saving at all. |
| §5F | A many-date economy in which past agreements open later work and occupy capacity, solved with the curve fixed and then responsive. | The experiment §21 asks for. |
| §6 | The capacity value $\psi$ and the opportunity price $\lambda$ are one multiplier. | Two symbols, one object. |
| §11A | The conservation law is value additivity. One term in it, the time value of idle stake, is a real cost that the structure can remove. | Separates the audit identity from the only place a saving can come from at fixed losses. |
| §16A | Rust replication of every experiment, a forecasting contest between descriptions of a negotiation, a paired comparison on unseen economies and the venture experiment re-run with the pricing operator. | The reproducible evidence. |
| §19 | The quantities the model may use at a quote date. | Keeps the two teams' interface observable. |
| C–E | Commands and seeds, units, identifying assumptions and the status of each result. | |

Three conclusions are sharper than in the draft. First, **no price in this chapter can distinguish a quantum description of intent from a classical one that delivers the same outcome probabilities** (Lemma 2). The descriptions can differ only as forecasters of sequences not yet tried. Second, **the rise in the safe rate in §5D is an upper bound**, reached when the research programme is the only way to save. Third, **reallocating losses saves nothing, but paying a yield on posted stake does**.

### 1. From wanting to an obligation

Part I locates the beginning of economic activity in an encounter. Two people can arrive at an agreement that neither could have specified alone. Part II gives that claim a mathematical language. Part III asks what happens when a tool such as AI changes the cost of understanding one another.[^thesis]

We follow one agreement a step further. A commitment has a date. It can consume money before it produces anything useful. It may also leave the parties able to do something they could never have done before. An economy that agrees rapidly can therefore encounter two quite different limits. It may exhaust its means of delivery, or it may exhaust its capacity to pursue the next idea.

#### The state we need to remember

Write the state at a decision date as

$$s_t=(C_t,\rho_t,G_t,A_t,K_t,L_t).$$

| Symbol | Meaning at the instant of a quote |
|---|---|
| $C$ | Active channels between participants and the routes they can use. |
| $\rho$ | A density operator for the unresolved decisions relevant to this model. |
| $G$ | Proposals still available, including ones that may be refused. |
| $A$ | Signed agreements, dates, priorities, balances and obligations to deliver. |
| $K$ | Demonstrated capabilities and evidence that another party can use. |
| $L$ | Resources still available by owner, type and date, after existing locks. |

In the working extensions, §§II.10–II.13, we introduced the return to unfamiliar goals, the option to change a decision and a law for the dynamics of intent.[^sequence] Here we use all three. The ledger records a commitment even if its proceeds are uncertain. The proposal set can change even if no cash has yet moved.

This separation matters to an originator. A promise to supply capital next month might affect a negotiation today. Until it is irrevocably available on the required dates, its contribution to today’s drawable balance is zero.

### 2. What the thesis Hamiltonian tells us

Section II.5 measures the cost of an alignment configuration for a population $\Phi$. We retain its notation, adding a subscript to distinguish the cost from the operator that governs a conversation.[^part2]

$$H_A(C,\Phi,M)=\operatorname{Tr}[M\rho(C,\Phi)]+\mu |C|+\nu\,\mathrm{QDiv}(\Phi).$$

The trace scores a configuration for the chosen measurement. The second term charges for keeping channels open. The last records a structural property of the population. For two people the thesis measures diversity through their characteristic operators,

$$\mathrm{QDiv}(i,j)=\sum_{k,l}\left\|[A_i^{(k)},A_j^{(l)}]\right\|_F^2.$$

The commutator measures how much the order of two operations matters. When the same population is compared across financing choices, the additive diversity term cancels. Diversity can still matter through the quality of an encounter. The alignment cost for the quantum measurement is

$$H_Q=\sum_g P(g)\sum_{i,j}w_{ij}^{g}\left[1-Q_C(i,j,\Phi,g)\right].$$

Here $Q_C$ is fidelity to a goal through the available channels. A high value means less alignment potential is missing. This quantity and the probability that a buyer pays on time answer different questions.

#### Why a separate law of motion is necessary

For a fixed target projector $P$, the trajectory term in the thesis satisfies

$$\int_0^\tau\operatorname{Tr}(P\dot\rho_u)\,du=\operatorname{Tr}[P(\rho_\tau-\rho_0)].$$

Two paths with the same endpoints have the same value for this term. Moreover, a Lagrangian linear in velocity has a singular velocity Hessian. The path cost alone cannot select a unique time evolution. Section II.9 explicitly leaves that problem open.

We therefore specify the conversational generator, the conversion of alignment into economic value and the investor’s valuation of dated cash. Each is a separate assumption that can be challenged without discarding the rest of the model.

### 3. What collapses when equity is signed?

The investor and the toolmaker can agree to spend a defined sum on a prototype while remaining undecided about the design, the buyer and the eventual business. Signing resolves one question. It leaves others open. In the language of the thesis this is a **partial collapse**.

Let $a$ denote proposed terms. Between decisions, take a controlled open-system evolution in conversational time $u$ with $\hbar=1$.[^lindblad]

$$\frac{d\rho}{du}=-i[H_{\mathrm{int}}(s,a),\rho]+\sum_j\left(B_j\rho B_j^\dagger-\frac12\{B_j^\dagger B_j,\rho\}\right).$$

The commutator changes the state through interaction. The second term allows loss of coherence. The operator $H_{\mathrm{int}}$ has units of inverse conversational time. A dollar rate will require a different clock.

Represent a decision by operators $J_o$ for possible outcomes $o$. Write $\rho^-$ for the state just before the answer.[^watrous]

$$\sum_o J_o^\dagger J_o=I,\qquad p_o=\operatorname{Tr}(J_o\rho^-J_o^\dagger),\qquad \rho_o^+=\frac{J_o\rho^-J_o^\dagger}{p_o}.$$

The last expression applies when $p_o>0$. For example, a projector onto all funded designs can have rank greater than one. An affirmative answer can fix the budget while retaining uncertainty and coherence among the surviving designs.

#### What changes outside the state of intent

An acceptance locks the funds and records who owns each right. A successful demonstration may change $K$ and permit a new link in $C$. Participants may then propose new work. Subtracting closed proposals from the set, we can write

$$G_{t+1}=(G_t-G_{\mathrm{closed}})\cup G_{\mathrm{new}},\qquad G_{\mathrm{new}}\sim\Gamma(\rho_o^+,K_{t+1},C_{t+1}).$$

The numerical pilot starts after the investment decision. Its proof event opens specified links and changes possible future orders. The experiment does not estimate an unrestricted process for creating human goals.

### 4. A payment promise can change the outcome

Take two ways of pursuing the funded idea. State $|0\rangle$ means executing the present plan. State $|1\rangle$ means trying another design. Start in $|0\rangle$. A conversation rotates the state through angle $a_1$. An interim intervention leaves a fraction $h$ of the off-diagonal entries. The terms of debt then induce a second rotation $a_2$.

With $Y$ the Pauli matrix about the second axis and pulse duration $\Delta$, the generator and propagator for either rotation are

$$H_\theta=\frac{\theta Y}{2\Delta},\qquad U_\theta=e^{-i\Delta H_\theta}=\begin{pmatrix}\cos(\theta/2)&-\sin(\theta/2)\\\sin(\theta/2)&\cos(\theta/2)\end{pmatrix}.$$

Writing $\mathcal D_h$ for the intervening dephasing channel gives

$$\rho^-=U_{a_2}\mathcal D_h(U_{a_1}|0\rangle\langle0|U_{a_1}^\dagger)U_{a_2}^\dagger.$$

Multiplying the two matrices and reading the lower diagonal entry yields

$$p_{\mathrm{explore}}=\frac{1-\cos a_1\cos a_2+h\sin a_1\sin a_2}{2}.$$

The final term can have either sign. Two parties could have identical probabilities of choosing a design now and yet respond differently to the next proposal. The signed off-diagonal term records the part of history that the current verdict alone leaves out.

#### The hypothesis used in the pilot

Let $I_0$ be project cost and $F$ be promised repayment. Use radians and set

$$a_1=1.32,\qquad a_2=\operatorname{clip}(0.40-F/I_0,-1.2,1.2),\qquad h=0.8Q_V.$$

Here $Q_V$ measures the venture channel. The second angle encodes one possible response to repayment pressure. Emotion, ambition and fear could change its sign or magnitude. The equation gives us a way to test that hypothesis. It supplies no evidence that a particular person behaves this way.

Because $F$ affects the distribution of proceeds, the lender must solve for repayment under the very terms being offered. This feedback is the first connection between the governing dynamics and an interest rate.

### 4A. When the order of terms matters

*Added in revision. §5B asks what happens when two otherwise identical groups negotiate discovery milestones and repayment obligations in a different sequence. The model of §4 cannot answer, and this section says why and supplies one that can.*

#### The two-rotation model is blind to order

Write the verdict coordinate $z=\rho_{00}-\rho_{11}$, so $p_{\mathrm{explore}}=(1-z)/2$. The formula of §4 is

$$z=\cos a_1\cos a_2-h\sin a_1\sin a_2.$$

**Lemma 1.** Swapping the two conversations, $a_1\leftrightarrow a_2$, leaves $p_{\mathrm{explore}}$ unchanged for every retention $h$.

The proof is the formula. Both products are symmetric in the two angles. Nothing in the expression remembers which conversation came first. Two groups that discuss milestones and then repayment, or repayment and then milestones, are predicted to explore with the same probability. The reason is structural. Both conversations rotate about the same axis, and the loss of coherence between them is defined about the verdict axis.

What the model does predict is sensitivity to the *sign* of the second conversation,

$$p_{\mathrm{explore}}(a_1,a_2)-p_{\mathrm{explore}}(a_1,-a_2)=h\sin a_1\sin a_2.$$

This is how $h$ is identified. Run the second intervention in both directions and take the difference. The retained history is the odd part of the response. A dephased pair responds evenly. In the pilot, with $a_2=0.1976$, the retained term is $\tfrac12 h\sin a_1\sin a_2=6.45$ percentage points of exploration probability, which is the whole gap between 44.28% and 37.83% in §15. The measurement requires an intervention whose direction can be reversed, as §II.13 already notes. A change of sequence alone tells us nothing about $h$.

With three conversations about the same axis and retentions $h_1,h_2$ between them,

$$z=\cos a\cos b\cos c-h_1\sin a\sin b\cos c-h_2\cos a\sin b\sin c-h_1h_2\sin a\cos b\sin c.$$

Order now matters, but only through which conversations are adjacent. The last term pays the loss twice because its two factors are separated by a third conversation. That is fading memory. A classical model has it too.

#### The same numbers from a classical filter

Keep two real numbers for the pair. The first is the verdict coordinate $z$. The second is a signed lean $x$, positive when the last conversation left the pair tilting towards the alternative. A conversation of size $\theta$ rotates $(x,z)$ through $\theta$. The interim intervention multiplies $x$ by $h$. The probability of exploring is $(1-z)/2$.

This filter reproduces §4 at every $(a_1,a_2,h)$, and the three-step formula above. It is a linear system with one hidden signed number. **Within a fixed protocol the quantum and the classical description cannot be told apart.** The tie is algebraic, and §15 already uses it as a check. What the density matrix contributes at this point is a compact rule for composing interventions. It contributes no prediction that the filter lacks.

#### An instrument in which sequence matters

Order can matter when different terms are agreed in different frames. Give each negotiable term $j$ a unit vector $n_j$ on the Bloch sphere. It marks the mixture of executing and exploring at which that term is unambiguously acceptable. A repayment schedule sits near the execution pole. A discovery milestone sits further towards the alternative. Asking the parties to commit to term $j$ is a two-outcome instrument with

$$K_{\mathrm{yes}}=P_++\sqrt{1-\kappa_j}\,P_-,\qquad K_{\mathrm{no}}=\sqrt{\kappa_j}\,P_-,\qquad P_\pm=\tfrac12(I\pm n_j\cdot\sigma).$$

The sharpness $\kappa_j\in[0,1]$ says how demanding the commitment is. At $\kappa_j=1$ agreement projects the pair onto the term's frame. At $\kappa_j=0$ nothing is asked and nothing changes. The operators satisfy $K_{\mathrm{yes}}^\dagger K_{\mathrm{yes}}+K_{\mathrm{no}}^\dagger K_{\mathrm{no}}=I$. A refusal ends the negotiation.

For a Bloch vector $r$ with component $r_\parallel=n_j\cdot r$ along the frame and remainder $r_\perp$,

$$p_{\mathrm{yes}}=1-\tfrac12\kappa_j(1-r_\parallel),\qquad
r_\parallel'=\frac{(1+r_\parallel)-(1-\kappa_j)(1-r_\parallel)}{2p_{\mathrm{yes}}},\qquad
r_\perp'=\frac{\sqrt{1-\kappa_j}}{p_{\mathrm{yes}}}\,r_\perp.$$

Between terms the retention $h$ of §4 multiplies the components perpendicular to the verdict axis. The package is signed when every term is agreed. Write $\sigma$ for the probability of signature and $\pi$ for the probability of exploring given signature. Both now depend on the order in which the terms are taken.

#### The sharp case: the first term decides whether, the last decides what

Let every commitment be sharp and nothing be lost between terms. Put the frames in one plane at polar angles $\varphi_j$ from the execution pole, and let the parties arrive at angle $\varphi_0$. For the order $(j_1,j_2,j_3)$,

$$\sigma=\cos^2\!\frac{\varphi_{j_1}-\varphi_0}{2}\;\cos^2\!\frac{\varphi_{j_2}-\varphi_{j_1}}{2}\;\cos^2\!\frac{\varphi_{j_3}-\varphi_{j_2}}{2},\qquad
\pi=\frac{1-\cos\varphi_{j_3}}{2}.$$

Each agreement re-prepares the pair in the frame of the term just agreed. The chance of surviving the next term is the overlap between consecutive frames. So the probability of signature is a product of overlaps along the path from where the parties start, through the terms, in the order taken. What they then do depends only on the last frame.

Two design rules follow. To get an agreement signed, order the terms as the shortest path through their frames, starting with the one nearest to where the parties already are. To shape what the signed parties do next, end with the term whose frame is closest to the behaviour wanted. The two rules can conflict, and the conflict is the economic content of sequencing.

With softer commitments both $\sigma$ and $\pi$ depend on the whole order. The simulations use an illustrative pilot negotiation with three terms: milestones (M) at $\varphi=1.9$ with $\kappa=0.6$, ownership (O) at 1.2 with 0.5, and repayment (R) at 0.9 with 0.7. The parties arrive at $\varphi_0=1.32$ and $h=0.8Q_V$ as in §4.

| Order of terms | Signed, $\sigma$ | Explore if signed, $\pi$ | Dephased $\sigma$ | Dephased $\pi$ |
|---|---:|---:|---:|---:|
| M, O, R | 72.15% | 30.19% | 35.60% | 25.66% |
| M, R, O | 73.05% | 31.72% | 35.62% | 25.90% |
| O, M, R | 70.69% | 32.19% | 35.55% | 26.31% |
| O, R, M | 71.33% | 38.11% | 36.07% | 28.71% |
| R, M, O | 72.75% | 36.83% | 35.80% | 27.88% |
| R, O, M | 72.45% | 39.50% | 36.13% | 28.97% |

Ending on milestones rather than on repayment raises exploration by six to nine percentage points, while signature moves by less than three across all six orders. The dephased instrument, which carries only the current execute and explore probabilities from one term to the next, still shows an order effect. **An order effect is therefore not, by itself, evidence for the quantum description.** A classical state that is updated by each answer has one too.

#### What could distinguish the two descriptions

The descriptions differ in the restrictions they place *across* orders.

**The QQ equality.** Ask two terms $A$ and $B$ in both orders and record both answers. If the commitments are sharp projections,

$$p_{AB}(\text{yes},\text{no})+p_{AB}(\text{no},\text{yes})=p_{BA}(\text{yes},\text{no})+p_{BA}(\text{no},\text{yes}).$$

Expanding with $P_A'=I-P_A$ gives $\operatorname{Tr}[\rho\,(P_A+P_B-P_AP_B-P_BP_A)]$ for either side, and that expression is symmetric in the two terms. The equality holds for any state, any frames and any dimension. It has no free parameter.[^qq]

**Reciprocity.** If in addition each frame is a single direction, the chance of agreeing $B$ after agreeing $A$ equals the chance of agreeing $A$ after agreeing $B$. Both are $|\langle a|b\rangle|^2$.[^recip]

Neither restriction is a test of quantum structure, in either direction. *(Corrected December 2026; the evidence is in `papers/01_order_tests_methods.md`.)*

- **Classical models pass the QQ equality.** In a published classical model the second answer repeats or reverses the first with probabilities attached to the pair's latent position, and the equality holds for every value of its parameters.[^kellen] A quantum-instrument model built from commuting observables passes it as well, and its outcome law is the same classical family.[^ok] An order-blind model passes trivially.
- **The instrument of this section fails it.** A soft "yes" keeps part of the rejected component and a "no" keeps none. That asymmetry breaks the equality once $\kappa<1$. A response error that is the same for both answers does not.[^yearsley]
- **Loss of coherence between sharp terms breaks neither restriction.** With sharp commitments the two answers agree with probability $\tfrac12(1+n_B\cdot Dn_A)$ in order $AB$ and $\tfrac12(1+n_A\cdot Dn_B)$ in order $BA$, where $D$ is the map applied to the Bloch vector between the terms. The two are equal whenever $D$ is symmetric, and the dephasing of §4 is. An earlier version of this paragraph said that $h<1$ breaks both restrictions. It does not.
- **Reciprocity tests sharpness and sameness.** It holds when every pair shares one sharp frame per term. A population of pairs with different frames fails it although every pair is sharp, and so does a symmetric response error.
- **A classical model passes both.** If the second answer agrees with the first with one fixed probability, both restrictions hold. The sharp instrument adds one inequality to that model and nothing else.

So passing both tests supports sharp commitments in a population of similar pairs. It does not exclude a classical account. The generator this chapter proposes lies outside the region the tests can certify. §16A measures how many negotiations each test needs.

What remains is economy of description. The instrument ties all six orders together with nine numbers: an arrival state (two), three frames, three sharpness values and a retention. A classical model that conditions each answer on the preceding term needs a number for every context it meets, and has nothing to say about a transition it has not seen. Which description forecasts unseen sequences better is an empirical question. §16A runs that contest on synthetic data from both kinds of world.

*Added December 2026.* The economy is real but it is the whole of the difference. A classical memory with two states and eighteen free numbers reproduces the illustrative three-term negotiation of §16A so closely that at least 24,000 negotiations per order would be needed to tell the two apart, unless coherence is carried in full. In random coherent worlds the median is about 2,000 to 3,700. With twenty-four numbers a classical model fits any data from the design, and a published theorem says the same of every sequential design.[^ok] A test for carried coherence therefore compares descriptions of a given size. It cannot establish a mechanism. `papers/01_order_tests_methods.md` gives the test, its error rate and its power.

#### What reaches a price

Only two numbers leave this section: $\sigma$ and $\pi$ for the order actually used. They fix the outcome law $p_\omega(a)$ of §5.

**Lemma 2 (matched probabilities).** Two descriptions of intent that deliver the same conditional outcome law at the terms on offer give identical values for every price, rate and multiplier in §§5–14.

Every one of those quantities is a function of $p_\omega(a)$, the weights $m_\omega$, the payoffs and the constraints. The description of intent appears nowhere else. The economy cannot reward a description for being quantum. It can only reward a forecast for being right at terms and sequences that have not yet been tried.

[^qq]: Z. Wang, T. Solloway, R. M. Shiffrin and J. R. Busemeyer, [Context effects produced by question orders reveal quantum nature of human judgments](https://doi.org/10.1073/pnas.1407756111), PNAS 111 (2014). §II.9 lists this test among the deferred extensions.
[^recip]: T. Boyer-Kassem, S. Duchêne and E. Guerci, [Testing quantum-like models of judgment for question order effect](https://doi.org/10.1016/j.mathsocsci.2016.01.001), Mathematical Social Sciences 80 (2016). They report that the reciprocity restriction of non-degenerate models is violated in the survey data they examine.
[^kellen]: D. Kellen, H. Singmann and W. H. Batchelder, Classic-probability accounts of mirrored (quantum-like) order effects in human judgments, Decision 5 (2018). See also F. Costello and P. Watts, Invariants in probabilistic reasoning, Cognitive Psychology 100 (2018).
[^ok]: M. Ozawa and A. Khrennikov, [Modeling combination of question order effect, response replicability effect, and QQ-equality with quantum instruments](https://arxiv.org/abs/2010.10444), Journal of Mathematical Psychology 100 (2021). S. Tull and M. Ozawa, [Quantum-like cognition in process theories: an analysis](https://arxiv.org/abs/2604.08604) (2026), show that any sequential decision data admit a classical instrument model.
[^yearsley]: J. M. Yearsley, Advanced tools and concepts for quantum cognition: a tutorial, Journal of Mathematical Psychology 78 (2017), reports that the equality survives unbiased measurement error and fails under biased error.

### 5. Converting an alignment into a dollar value

Suppose a goal would, if fully accessible, produce a capturable annual surplus of $v_g$ per dollar on volume $y_g$. For horizon $T$ in years, assign its missing alignment the monetary cost $T v_g y_g(1-Q_g)$. Subtracting this from the full opportunity leaves

$$T v_g y_g-T v_g y_g(1-Q_g)=T v_g Q_g y_g.$$

This is a modelling choice. If a forecast already reflects the probability of channel failure, applying $Q_g$ again would understate the opportunity. A measurement of human diversity by itself carries no dollar amount.

#### Pricing a future dollar

An outcome $\omega$ includes negotiation, performance and external shocks. Its probability, conditional on terms $a$, is $p_\omega(a)$. Let $m_\omega$ be today’s marginal value of one dollar delivered in that state. For a payoff $Z$ define

$$\mathcal P_a[Z]=\sum_\omega p_\omega(a)m_\omega Z_\omega,\qquad D=\mathcal P_a[1].$$

For a representative investor, give up one unit of consumption now and receive $Z$ later. The ratio of discounted marginal utility tomorrow to marginal utility today supplies $m$. With power utility, time preference $\delta$ and risk aversion $\eta$, the familiar result is[^cochrane]

$$m_\omega=e^{-\delta T}(c_{t+T,\omega}/c_t)^{-\eta},\qquad r_0(T)=\frac{D^{-1}-1}{T}.$$

Assume log consumption growth is $gT+\sigma\sqrt{T}z$ for a standard normal $z$. Taking the normal exponential moment gives

$$D=\exp[(-\delta-\eta g+\eta^2\sigma^2/2)T].$$

For 45 days with $\delta=2\%$, $\eta=2$, $g=1\%$ and $\sigma=4.5\%$, the annual simple reference is **3.603%**. Growth and preferences are inputs here. For a protocol comparison, fix the reference curve and rescale $m$ by the ratio of the target discount factor to the model’s $D$. That keeps the relative weights of states intact. A change of benchmark must be reported separately from a change of method.

For an external simple rate $b$ over the same term, the explicit normalisation is

$$m_\omega^{\mathrm{anchor}}=m_\omega\frac{1}{(1+bT)D}.$$

This produces the target price of a certain dollar. Matching that price does not convert a real consumption model into a full model of inflation or currency risk.

### 5A. Which rate are we trying to explain?

The word *base* can point to four different prices. Confusing them makes an innovation result look like a monetary policy recommendation.

**The loan benchmark.** A facility may reference a market index. SOFR, for example, is computed from transactions in overnight borrowing secured by US Treasuries.[^sofr] A lender can take such a curve as given and charge for maturity, funding scarcity, capital, credit and servicing. In the supplied protocol the oracle base is an input, fixed at 4% in the handoff runs. That input is the right control for a first comparison.

**The policy rate.** A central bank chooses a short nominal rate or target range under its mandate. A Taylor-style rule illustrates a possible response to inflation and the output gap. Using coefficients from the standard illustrative rule, with all inputs in percentage points,[^fed]

$$i_t=r_t^{\mathrm{LR}}+\pi_t+0.5(\pi_t-\pi^\star)+0.5\,\mathrm{gap}_t.$$

A central bank may consider several such rules. This one already needs an estimate of the longer-run real rate. The innovation model in this chapter has no inflation target or central bank.

**The natural rate.** In the Laubach–Williams family, $r^\star$ is an unobserved real short rate associated with potential output and stable inflation. Researchers infer it from output, inflation and real interest rates alongside latent trend growth and other forces. Alternative approaches use term structures, surveys and structural models. The estimates can disagree materially.[^hlw]

**The real risk-free rate.** This is the price of transferring purchasing power across dates with a certain payoff. Section 5 values that transfer using marginal utility. In a frictionless equilibrium under suitable assumptions it can inform a natural-rate concept. A one-period shadow price alone cannot identify an economy’s long-run neutral rate.

The distinction matters for YieldFabric. The same improvement in access might raise the economy’s real safe rate while reducing the premium for scarce first-loss capacity. The next three sections show how the two effects can coexist in a small economy.

### 5B. How the literature models innovation and rates

There is a long tradition of asking what makes saving and investment balance. If firms can generate more useful output tomorrow from resources available today, their demand for investment can rise. If households become more anxious about future consumption, their demand for safe claims can rise. These forces can move the equilibrium return in opposite directions.[^growth]

#### The closest comparisons

| Approach | What changes the rate, or responds to it? |
|---|---|
| Consumption-based pricing | A future dollar is especially valuable in states of low consumption. This is the valuation rule we adopt in §5. |
| Structural growth models | Household saving and firms’ investment decisions jointly determine capital accumulation and consumption. Some models make innovation effort or the scale of a technological advance endogenous.[^schump] |
| Technology investment | In an IMF study, the effect of AI investment on the natural rate depends on how ICT capital interacts with labour. Complementarity and substitution can imply different policy paths.[^imf] |
| Financing constraints | A Bank of England working paper finds that monetary tightening reduces R&D more at firms without access to borrowing against cash flow. Financing arrangements help determine future productivity.[^boe] |

#### The hypothesis our formulation adds

Consider two groups with the same cash flows, skills, recorded credit history and current intentions. Change the sequence in which they negotiate discovery milestones and repayment obligations. Will they still propose the same projects? Will the same projects be feasible and will the same evidence unlock later finance? The two-rotation model of §4 cannot express this change of sequence. §4A supplies an instrument that can.

We give this sequence an explicit state, propagate it through the feasible set and value the agreements displaced by each commitment. Earlier research already connects finance, innovation and rates. The question for this thesis is whether the history of agreement formation adds predictive information beyond a well-specified classical model with memory.

If the same state prices, constraints and opportunity set are supplied to both models, both should price the same cash flows identically. The empirical contest is over where those probabilities and opportunities come from.

### 5C. A small economy that generates its own rate

The 45-day model takes consumption growth as given. To let innovation move a real reference rate, we now add a **separate two-date experiment**. There is one good, one representative household, a one-year interval and 100 units of endowment at each date. The household can use $i$ units today to fund a research programme with a real capacity limit $\bar i$.

$$c_0=100-i,\qquad c_{1,\omega}=100+R_\omega i-\tfrac12\kappa i^2.$$

The gross output coefficient $R_\omega$ takes values 0.10, 1.07 and 1.45. The last term represents rising implementation cost. Set $\kappa=0.08$. The programme’s probability of exploring is given by §4 with $a_1=1.32$, $a_2=0.20$, $h=0.8Q_V$ and $Q_V=0.848021377$. The second angle is fixed in this experiment. There is no loan whose face value depends on $i$.

| Conditional output probabilities | Failure | Ordinary | Breakthrough |
|---|---:|---:|---:|
| Execute | 1.15% | 94.10% | 4.75% |
| Explore | 1.85% | 78.15% | 20.00% |

Mix the rows with the exploration probability. These are assumed one-year aggregate technologies. They reuse the pilot’s illustrative payoffs without annualising a 45-day return.

With $u(c)=-1/c$ and $\beta=e^{-0.02}$, solve

$$\max_{0\le i\le\bar i} \left\{u(100-i)+\beta\sum_\omega p_\omega u(c_{1,\omega})\right\}.$$

At an interior optimum, giving up a little consumption now is just worthwhile. Divide the first-order condition by current marginal utility. Write $m_\omega=\beta(c_0/c_{1,\omega})^2$. For a positive optimum, including one at the upper bound,

$$\sum_\omega p_\omega m_\omega(R_\omega-\kappa i)=1+\psi,\qquad r_f=\frac{1}{\sum_\omega p_\omega m_\omega}-1.$$

The multiplier $\psi$ prices an extra unit of investment capacity. The second equation gives the return on a safe claim in zero net supply. Combining the two equations and putting $R_m=R-\kappa i$ gives

$$1+r_f=\mathbb E[R_m]+\frac{\operatorname{Cov}(m,R_m)-\psi}{\mathbb E[m]}.$$

Thus the safe rate depends on marginal productivity, its covariance with the value of consumption and whether capacity binds. If the outcome probabilities depend on scale, the first-order condition must also include their derivatives. §5E derives that term and measures it.

### 5D. Better access can move two prices apart

In this new experiment, the household gives up current consumption to improve future output. It can do so only to the extent that it can implement the programme. We solved the concave problem in §5C and integrated the three outcomes exactly.[^base]

| One-year scenario | Investment | Real safe rate | Value of capacity |
|---|---:|---:|---:|
| Limit of 0.25 units | 0.2500 | 3.091% | 4.708% |
| Limit of 0.50 units | 0.5000 | 4.163% | 1.696% |
| Open access, limit of 4 | 0.6431 | 4.777% | 0.000% |
| Open, execute only | 0.4619 | 3.978% | 0.000% |
| Open, fully dephased | 0.6165 | 4.659% | 0.000% |
| Open, high output 1.60 | 0.7789 | 5.388% | 0.000% |
| Open, cost curvature 0.16 | 0.3909 | 3.683% | 0.000% |

Investment uses units of today’s good. The last column is the marginal value $\psi$ of relaxing the ceiling, in units of present consumption per extra unit of capacity, expressed as a percentage. It is a scarcity value, **not a contractual spread**. The last four rows each change one assumption relative to open access.

#### The mechanism

At the tightest positive limit the household wants to invest more. The next unit of permissible investment is valuable. Relaxing the limit lets the household invest 0.6431 units. It consumes 99.3569 today and expects 100.6906 next year. Giving up another unit today now requires greater compensation. The real safe rate rises while the value of further permission to invest falls to zero.

The stronger breakthrough and higher implementation cost cases move the safe rate in opposite directions. A classical calculation supplied with exactly the same exploration probability reproduces the open-access rate. The difference between retained and dephased histories is about 11.8 basis points in this example.

These are model implications. The assignment of prototype outcomes to aggregate output is deliberately strong. To estimate a real economy’s rate, establish what fraction of activity these projects represent, how households save, which shocks are shared and how a nominal benchmark is formed. Never insert this annual result into the 45-day protocol quote.

The comparisons in this section are with an economy that has no means of saving at all. §5E shows how much of the rise in the safe rate survives once it has one.

### 5E. A reference for the reference rate

*Added in revision. §5D compares each economy with one in which the household has no way at all of moving goods from one date to the next. This section adds an alternative use for saving, states the identity that separates the two prices, and completes the first-order condition for outcome probabilities that depend on scale.*

#### What the autarky comparison measures

With no access the household of §5C consumes its endowment and the safe rate is the rate of time preference, $e^{0.02}-1=2.020\%$. Open access raises it to 4.777%. The 276 basis points do not measure innovation. They measure how reluctant this household is to move 0.64 units of consumption across one year when the research programme is the only vehicle it has. Any technology that absorbed the same saving would move the rate by a similar amount.

An economy with a functioning capital market has another vehicle. Add an established technology that turns $s$ units today into

$$g(s)=(1+\rho_s)s-\tfrac12\kappa_s s^2$$

units next year with certainty. The household now solves for $i$ and $s$ together. Its conditions are

$$\mathbb E[m]\,g'(s)=1\ \ \text{if }s>0,\qquad \mathbb E[mR_m]=1+\psi.$$

Whenever the established technology is in use, the safe rate equals its marginal product,

$$r_f=\rho_s-\kappa_s s.$$

Innovation can move the safe rate only by crowding out the alternative, and by exactly $\kappa_s$ per unit crowded out. The curvature $\kappa_s$ is the single parameter that decides how much of §5D survives.

| Economy | Rate, no access | Rate, open access | Change | Investment, open |
|---|---:|---:|---:|---:|
| §5D: no alternative | 2.020% | 4.777% | +275.7 bp | 0.6431 |
| Outside curve at 3%, perfectly elastic | 3.000% | 3.000% | 0.0 bp | 0.8635 |
| Established technology, $\rho_s=10\%$, $\kappa_s=0.02$ | 7.495% | 7.857% | +36.3 bp | 0.2609 |
| Established technology, $\rho_s=10\%$, $\kappa_s=0.08$ | 4.805% | 6.150% | +134.5 bp | 0.4727 |
| Weak alternative, $\rho_s=3\%$, $\kappa_s=0.02$ | 2.682% | 4.777% | +209.5 bp | 0.6431 |

The second row lets the household lend or borrow at a fixed outside rate. That is the situation of a single protocol facing an oracle benchmark, and of §5's anchored curve. Access then changes quantities and the value of capacity, which falls from 6.757% to zero. It changes the rate by nothing. In the last row the alternative is too poor to survive, the programme displaces it entirely, and the §5D figure returns.

The difference between retained and dephased histories shrinks in the same proportion. It is 11.8 basis points in §5D, 8.8 with $\kappa_s=0.08$, 4.9 with $\kappa_s=0.02$ and zero on the elastic curve, where it appears instead as a difference in investment of 0.8635 against 0.8224.

**The rate effect of better access is bounded by zero and by the autarky figure. Where it falls between them is a statement about the alternative uses of saving, which the innovation model does not determine.**

#### An identity that separates the two prices

Define risk-neutral weights $q_\omega=p_\omega m_\omega/\mathbb E[m]$ and divide the first-order condition by $\mathbb E[m]$.

$$(1+r_f)(1+\psi)=\mathbb E^{q}[R_m].$$

The priced marginal product of the programme is split between two owners. The safe rate is what any saving earns. The scarcity premium is what permission to invest earns. This is the covariance expression of §5C in multiplicative form, and it makes §5D's observation exact. When access improves, $\psi$ falls. If the priced marginal product falls by less, the safe rate must rise. On an elastic curve the safe rate cannot move, so the whole change appears in $\psi$.

At the 0.25 limit of §5D, $1.030914\times1.047076=1.079445$. At the 0.50 limit, $1.041633\times1.016960=1.059299$. The Rust tests check the identity to eleven decimal places in every scenario.

#### Outcome probabilities that depend on scale

§5C notes that if outcome probabilities depend on scale the first-order condition needs their derivatives. With $p_\omega=p_\omega(i)$, differentiating the objective gives

$$\mathbb E[mR_m]+\beta\sum_\omega p_\omega'(i)\,\frac{u(c_{1,\omega})}{u'(c_0)}=1+\psi.$$

The new term values the change in the *distribution* of outcomes caused by one more unit of scale. A planner counts it. An investor who takes the outcome law as given does not. The two therefore choose different scales, and the gap is a wedge in the sense of §II.11.4.

To give the term a mechanism, let risk equity available to the programme be $\bar E$. Scale beyond it is financed by debt, so the debt share is $d(i)=\max(0,1-\bar E/i)$. Let the second angle of §4 respond to it, $a_2=\operatorname{clip}(0.40-\gamma d,-1.2,1.2)$. The pilot's hypothesis is $\gamma=+1$: repayment pressure discourages exploration. The opposite sign is $\gamma=-1$.

| $\bar E$ | $\gamma$ | Who chooses | Investment | Explore | Safe rate | Probability term |
|---:|---:|---|---:|---:|---:|---:|
| 0.25 | $+1$ | Planner | 0.5386 | 33.26% | 4.322% | −0.701% |
| 0.25 | $+1$ | Price-taker | 0.5926 | 31.96% | 4.553% | −0.620% |
| 0.25 | $-1$ | Planner | 0.7941 | 73.27% | 5.449% | +0.400% |
| 0.25 | $-1$ | Price-taker | 0.7585 | 72.88% | 5.295% | +0.425% |
| 0.50 | $+1$ | Planner | 0.5266 | 49.60% | 4.280% | −1.632% |
| 0.50 | $+1$ | Price-taker | 0.6404 | 43.70% | 4.765% | −1.313% |
| 0.50 | $-1$ | Planner | 0.8057 | 64.27% | 5.492% | +0.962% |
| 0.50 | $-1$ | Price-taker | 0.7131 | 61.64% | 5.090% | +1.127% |

Under the pilot's hypothesis the planner stops short. The priced marginal product still exceeds one by 0.70%, but another unit of scale is another unit of debt and less exploration. A price-taking investor ignores that and invests 10% more at the tighter equity limit and 22% more at the looser one. Under the opposite sign the price-taker invests too little.

Three observations follow. The welfare cost of ignoring the term is small, between 0.004 and 0.04 basis points of consumption, because near an optimum a small error in scale costs little. The rate is another matter. It differs by 15 to 49 basis points between the planner and the price-taker. And **the sign of the behavioural response to debt moves the safe rate by about a percentage point**, from 4.3% to 5.4%. It is the most rate-relevant unknown in this chapter, and nobody has measured it.

### 5F. Many dates: old agreements open later work and occupy capacity

*Added in revision. §21 asks for one dynamic environment for consumption, saving, project formation and capital, solved first with the reference curve fixed and then with the curve free to respond. This section builds the smallest economy in which a past agreement can do both things §1 says it can: leave the parties able to do something new, and stand in the way of the next commitment.*

#### The economy

There is one good, one household and twelve annual decision dates followed by a terminal date. The endowment is 100 a year, raised or lowered by 2% by a common shock that is equally likely to go either way. At each date the household can carry resources forward in three ways.

**An established technology.** Storing $s$ returns $g(s)=(1+\rho_s)s-\tfrac12\kappa_ss^2$ a year later, with $\rho_s=10\%$ and $\kappa_s=0.08$, as in §5E.

**Delivery orders.** Each proven capability opens one unit of delivery work a year. Volume $j$ committed today returns $(1+\mu)j$ a year later, with $\mu=8\%$, less 2% of the volume when the common shock is adverse. Volume cannot exceed the work that capabilities have opened, $j\le\bar DK_t$ with $\bar D=1$, or the free risk capacity.

**A discovery agreement.** When no pilot is outstanding the household may propose one. It costs $I_0=1$. The parties negotiate, and sign with probability $\sigma$. A signed pilot pays $X_\omega I_0$ two years later, with $X=(0.10,1.07,1.45)$ and the outcome rows of Appendix A. With probability $\pi$ the signed parties explore. A breakthrough reached while exploring proves a capability, $K\to K+1$, up to three.

Risk capacity is $\bar L=1.5$. A pilot occupies $I_0$ of it from signature until it settles. Delivery orders occupy their volume for one year. So

$$j_t\le\min\{\bar DK_t,\ \bar L-I_0\,\mathbf 1[\text{pilot outstanding}]\}.$$

This is the whole of the coupling. An old agreement makes later work possible through $K$ and displaces it through the lock. The description of intent enters only through $(\sigma,\pi)$, as Lemma 2 requires.

The state is the date, the number of capabilities, whether a pilot is outstanding and the household's cash on hand $w$. The problem is solved by backward induction. Writing $V_t$ for the value function,

$$V_t(K,b,w)=\max\Big\{u(c)+\beta\,\mathbb E\big[V_{t+1}(K',b',w')\big]\Big\},\qquad c=w-s-j-I_0\,\mathbf 1[\text{signed at }t].$$

#### Two ways of valuing

**Fixed curve.** The household values goods linearly and discounts at a constant $\bar r$. Storage is redundant because the outside curve does the same job. This is the partial-equilibrium setting of the 45-day model. We set $\bar r$ equal to the average safe rate of the responsive economy without agreements, so the two regimes start from the same price of time.

**Responsive curve.** The household has power utility with $\eta=2$ and $\beta=e^{-0.02}$. The one-year safe rate at each date and state is $r_{f,t}=1/\mathbb E_t[m_{t+1}]-1$ with $m_{t+1}=\beta u'(c_{t+1})/u'(c_t)$. While storage is in use it equals $\rho_s-\kappa_ss_t$.

In both regimes the multipliers are read from the first-order condition for delivery volume, $\mathbb E_t[m_{t+1}R_j]=1+\psi$. When the lock is the binding limit the multiplier is the value of risk capacity, $\psi_L$. When the work opened by capabilities is the binding limit it is the value of one more unit of that work, $\psi_D$. The **lock cost** of a pilot is the value the household would gain if the same pilot occupied no capacity, converted to goods at the signing date. It is the finite-commitment price of §6, averaged over the two years of the lock.

Instruments are quoted at the signing date from the two-year state prices $q_\omega$ of the pilot's outcomes, which the backward recursion delivers. A loan of $B=0.2I_0$ has face value $F$ solving $\sum_\omega q_\omega\min(F,X_\omega I_0)=B$. The equity investor contributes $I_0-B$, bears the pilot's lock cost and receives the share $\alpha$ solving $\alpha\sum_\omega q_\omega(X_\omega I_0-F)_+=(I_0-B)+C_{\mathrm{lock}}$. This is the participation condition of §8 with the whole lock charged to risk capital.

#### What the economy does

Gains are measured as the permanent percentage of consumption the household would give up to keep the ability to make agreements. One basis point of consumption is 0.01 goods a year, or 1% of the cost of a pilot every year. The terms are taken in the order milestones, ownership, repayment, so $\sigma=72.15\%$ and $\pi=30.19\%$ from §4A. Path statistics are averages over 200,000 simulated histories.

| | Fixed curve | Responsive curve |
|---|---:|---:|
| Gain from agreements, basis points of consumption | 1.975 | 1.800 |
| Average safe rate | 2.284% | 2.475% |
| Pilots signed and refused per history | 4.67 and 1.80 | 4.23 and 1.63 |
| Capabilities proven per history | 0.281 | 0.255 |
| Delivery volume and work opened, yearly average | 0.087 and 0.125 | 0.090 and 0.118 |
| Value of risk capacity $\psi_L$, average | 0.344% | 0.298% |
| Value of one more unit of delivery work $\psi_D$, average | 4.19% | 4.09% |
| Lock cost of a pilot, share of its cost | 0.394% | 0.364% |
| Two-year safe yield at signing | 2.284% | 2.523% |
| Pilot loan: promised yield and expected return | 2.652% and 2.284% | 2.939% and 2.568% |
| Pilot equity: share for 80% of the cost, and expected return | 95.24% and 2.532% | 95.97% and 2.830% |

**Fixed, then responsive.** Holding the curve fixed, agreements are worth 1.98 basis points of consumption for ever. Letting the curve respond removes 9% of that gain and 9% of the signatures. The household's own willingness to save is finite, so each pilot raises the rate that the next one must beat. The average safe rate is 19.1 basis points higher than in the same economy without agreements. On the first date, when every history negotiates at once, it reaches 4.27%.

**Opening and displacing.** By the last decision date the capabilities proven so far have opened about a quarter of a unit of delivery work per year in the average history. Against that, a pilot's lock costs 0.36% to 0.39% of its cost, and risk capacity carries an average premium of about 0.3%. Raising capacity until the lock never binds lifts the gain to 2.169 and 1.950. Displacement therefore absorbs about 9% and 8% of what agreements could deliver. If delivery work did not depend on capabilities at all, the gain would be 1.668 and 1.458. The capabilities that old agreements leave behind account for 16% and 19% of the value of making them.

**The order of terms.**

| Order | $\sigma$ | $\pi$ | Gain, fixed | Gain, responsive | Capabilities | Change in safe rate |
|---|---:|---:|---:|---:|---:|---:|
| M, O, R | 72.15% | 30.19% | 1.975 | 1.800 | 0.255 | +19.1 bp |
| M, R, O | 73.05% | 31.72% | 2.032 | 1.857 | 0.272 | +19.3 bp |
| O, M, R | 70.69% | 32.19% | 2.009 | 1.828 | 0.270 | +18.9 bp |
| O, R, M | 71.33% | 38.11% | 2.185 | 1.998 | 0.325 | +19.6 bp |
| R, M, O | 72.75% | 36.83% | 2.172 | 1.990 | 0.317 | +19.9 bp |
| R, O, M | 72.45% | 39.50% | 2.243 | 2.056 | 0.340 | +19.9 bp |

Capabilities and the last column are for the responsive curve. Negotiating repayment first and milestones last, instead of the reverse, raises the gain by 14% and the number of capabilities proven by a third. It moves the safe rate by less than one basis point. Sequence matters for discovery and for welfare. For the price of time it is immaterial in this economy.

**The description of intent.**

| Source of $(\sigma,\pi)$ | $\sigma$ | $\pi$ | Gain, fixed | Gain, responsive | Change in safe rate |
|---|---:|---:|---:|---:|---:|
| Instrument of §4A | 72.15% | 30.19% | 1.975 | 1.800 | +19.1 bp |
| Classical rule with the same two probabilities | 72.15% | 30.19% | 1.975 | 1.800 | +19.1 bp |
| Dephased instrument | 35.60% | 25.66% | 1.175 | 0.980 | +10.2 bp |
| Dephased, signature held at 72.15% | 72.15% | 25.66% | 1.849 | 1.680 | +17.6 bp |
| No loss between terms | 89.29% | 31.71% | 2.267 | 2.124 | +23.2 bp |
| Signed parties only execute | 72.15% | 0% | 1.110 | 1.097 | +7.1 bp |

The second row is Lemma 2 at work. It agrees with the first in every column of every output file. In this calibration most of what retained history buys is signature. Holding signature fixed, the dephased instrument loses 0.12 basis points, 7% of the gain.

**Sensitivities on the responsive curve.**

| Single change | Gain | Change in safe rate |
|---|---:|---:|
| Baseline | 1.800 | +19.1 bp |
| Breakthrough output 1.60 | 2.261 | +20.6 bp |
| Curvature of the established technology 0.02 | 1.459 | +9.1 bp |
| Curvature of the established technology 0.16 | 1.877 | +20.9 bp |
| Pilot scale 1.4 | 2.178 | +24.8 bp |
| No common shock | 1.767 | +20.7 bp |
| Common shock of 5% | 2.629 | +16.3 bp |
| Debt does not affect exploration, $\pi=51.4\%$ | 2.369 | +21.8 bp |
| Debt discourages exploration, $\pi=44.4\%$ | 2.181 | +20.8 bp |
| Debt encourages exploration, $\pi=58.3\%$ | 2.553 | +22.2 bp |

The last three rows hold signature at 72.15% and take $\pi$ from §4 at $a_2=0.40$, 0.20 and 0.60. The rate responds most to the scale of projects and to the curvature of the alternative use of saving, as §5E predicts. Reversing the sign of the response to debt changes the gain by 17% and the rate by 1.4 basis points. The contrast with §5E is one of scale. There a single programme absorbed up to 0.8% of the endowment in one year and its exploration probability moved by forty points. With a larger common shock, pilots are proposed in good years, when the household's own rate is low. Signatures fall from 4.23 to 3.24 per history and each is worth more.

**Who decides to propose.** Let the proposers count only a share $\tau$ of the value of the capability a pilot may prove. For the baseline pilot the share hardly matters: the gain is 1.975, 1.973 and 1.962 on the fixed curve for $\tau=1$, 0.5 and 0. The pilot pays for itself in cash, so it is proposed anyway, and proposers who ignore capabilities merely stop once the first one exists. A thinner pilot behaves differently. With an ordinary payoff of 1.00 its cash is worth 1.73% less than its cost, while its value to the economy is 0.36% more. A planner signs 1.76 of them per history. Proposers who count half the capability value or none sign nothing, and no claim on the pilot's own cash can fund it: the equity share that would be required exceeds 100%. This is the gap between network surplus and privately recoverable cash of §II.11.4, with a number attached. On the responsive curve even cash-only proposers fund the thin pilot in good years, and the loss from ignoring capabilities is a quarter of the gain, 0.303 against 0.398.

#### The dispersion response

§17 asks for $\mathcal A(d)=\tfrac12[J(+d)+J(-d)]-J(0)$ in named directions. Here $J$ is the gain from agreements and each disturbance is a parameter that takes one of two values before the first date.

| Disturbance | Centre and spread | $\mathcal A$, fixed | $\mathcal A$, responsive |
|---|---|---:|---:|
| Breakthrough payoff | $1.45\pm0.30$ | +0.044 | +0.090 |
| Ordinary payoff | $1.07\pm0.10$ | +0.621 | +0.693 |
| Margin on delivery work | $8\%\pm6\%$ | +0.141 | +0.137 |
| Work opened by a capability | $1.0\pm0.5$ | +0.078 | +0.047 |
| Work opened by a capability | $1.0\pm1.0$ | −0.042 | −0.067 |
| Work opened by a capability | $2.0\pm1.0$ | −0.111 | −0.093 |
| Risk capacity | $1.5\pm0.5$ | +0.085 | +0.051 |
| Risk capacity, where it never binds | $5\pm1$ | 0.000 | 0.000 |

Values are basis points of consumption, against baseline gains of 1.975 and 1.800.

**Proposition.** On a fixed curve, with a planner choosing, the value of the economy is a convex function of every payoff coefficient. Hence $\mathcal A\ge0$ for any disturbance to payoffs.

For a fixed plan of proposals and volumes, discounted value is linear in the payoffs $X_\omega$ and $\mu$, and the set of feasible plans does not depend on them. The value is the maximum of these linear functions, and a maximum of linear functions is convex. The proof shows where the gain from dispersion comes from. It is the freedom to choose a different plan when the payoffs differ. With the ordinary payoff at 0.97 nobody proposes and nothing is lost. At 1.17 the gain is 5.19. The average of those two is 31% above the gain at the centre.

No such result holds for limits. If every activity were divisible, value would be concave in the capacities and $\mathcal A$ would be negative: a limit that binds costs more than the same amount of slack returns. Indivisible pilots break the concavity over small ranges, which is why the half-unit spreads come out positive. Over wider ranges the sign turns. **This economy gains from dispersion in what agreements pay and, beyond small spreads, loses from dispersion in how much it can carry.** A claim of antifragility needs its direction named, as §II.10 and §II.12 insist.

#### What this section does not show

The pilot is 1% of the endowment and all magnitudes scale with it. The curve responds through one household and one established technology. There is no default on delivery orders beyond a fixed loss, no entry of new households and no monetary authority. The economy shows that the two roles of a past agreement can be priced together and that the fixed-curve and responsive-curve answers differ by about a tenth. It does not estimate either number for a real economy.

### 6. What does the next dollar displace?

Express the thesis cost and a dated claim in the same units. For one period write

$$\mathcal H_t=C^{\mathrm{real}}+H_A^{\mathrm{money}}-\mathcal P_a[Y^{\mathrm{real}}+V_{t+T}(s')]+\xi^\top(x-L).$$

The first terms measure resources used and alignment costs. Subtract future output and continuation value. The multiplier prices the constraint on resources. Internally paid interest cancels in network surplus. Each private investor values only the cash they can capture.

#### A finite commitment

Let $W_\omega(L)$ be the best annual surplus from competing agreements feasible during the lock, net of their ordinary costs. Future choices can condition only on information available when they are made. Reserve $x$ now. Hold fixed the same opportunities and information on both sides of the capacity comparison. The present value of displacement is

$$C_{\mathrm{lock}}=T\mathcal P_a[W_\omega(L)-W_\omega(L-x)].$$

For a differentiable frontier, or the piecewise linear frontier used here, divide that loss among resources along the straight line from available to remaining balances. This is an Aumann–Shapley allocation.[^staum]

$$\lambda_j=\mathcal P_a\left[\int_0^1\partial_{L_j}W_\omega(L-u x)\,du\right],\qquad C_{\mathrm{lock}}=T\sum_j x_j\lambda_j.$$

The second equality follows by integrating the derivative of $W(L-u x)$. At a persistent tie choose and record a consistent marginal allocation. For indivisible opportunities compare feasible portfolios directly. The total displaced value is well defined even if its division is disputed.

Each $\lambda_j$ is a present dollar cost per dollar-year. Two uses of the same free risk budget face the same opportunity price. A posted dollar cannot be used again. If the owners cannot switch between uses before commitment, they require separate constraints.

#### One multiplier under two names

*Added in revision.* The capacity value $\psi$ of §5C and the opportunity price $\lambda_j$ of this section are the same object measured over different distances. Let $\psi_j(L)=\mathcal P_a[\partial_{L_j}W_\omega(L)]$ be the multiplier on resource $j$ at balances $L$. The Aumann–Shapley price is its average along the path of the commitment,

$$\lambda_j=\int_0^1\psi_j(L-ux)\,du.$$

For a marginal commitment the two coincide. For a commitment large enough to move the multiplier, $\lambda_j$ exceeds the multiplier quoted before the commitment whenever the frontier is concave. A quote that charges the pre-commitment shadow price for a block that exhausts a constraint under-charges for it.

The units also agree. In §5C the period is one year and $\psi$ is present consumption per unit of capacity for that year. Here $\lambda_j$ is present dollars per dollar-year.

The identity that separates the safe rate from scarcity in §5E reappears in §10. For a fully performing claim the rate there satisfies

$$1+r_jT=(1+r_0T)(1+\lambda_jT).$$

A funder's required return is the price of time multiplied by the price of the capacity it occupies. The two can move in opposite directions, which is the point of §5D.

#### The bridge to the quantum dynamics

For a fixed menu let $G_{j,\omega}$ be the integrated marginal value inside the expectation. The price can also be written directly on the state of intent,

$$\lambda_j=\operatorname{Tr}\left[\rho^-\sum_\omega m_\omega G_{j,\omega} E_\omega\right].$$

Intent weights future orders. Constraints price access. Count the capacity cost only once.

### 7. The equity and debt operators

Let $E_\omega$ be the effects of a joint measurement, including any external randomisation. They sum to the identity and give $p_\omega=\operatorname{Tr}(\rho^- E_\omega)$. Encode each outcome in a separate orthogonal record. The diagonal state-price operator on this record is

$$\Pi_a=\sum_\omega m_\omega\operatorname{Tr}(\rho^- E_\omega)|\omega\rangle\langle\omega|,\qquad \operatorname{Tr}\Pi_a=D.$$

For a recorded payoff $\widehat Z$, its price is $\operatorname{Tr}(\Pi_a\widehat Z)$. Equivalently, pull the payoff back to intent space by taking the trace of $\rho^-$ against $\sum_\omega m_\omega Z_\omega E_\omega$. The two expressions are identical by linearity.

#### One business, two rights

Let $\widehat X$ record the nonnegative proceeds available to the financiers at maturity. For a Hermitian operator $B$, the positive part $B_+$ retains each positive eigenvalue and replaces negative eigenvalues by zero. A single limited-recourse loan promises $F$. The remaining proceeds belong to common equity.[^merton]

$$\widehat Z_E=(\widehat X-FI)_+,\qquad \widehat Z_D=FI-(FI-\widehat X)_+.$$

Their discounted values are therefore

$$P_E(F)=\operatorname{Tr}\!\left[\Pi_F(\widehat X-FI)_+\right],$$

$$P_D(F)=FD-\operatorname{Tr}\!\left[\Pi_F(FI-\widehat X)_+\right].$$

Equity owns the excess above the promise. Debt owns the promise less its shortfall. In every outcome the two rights sum to $\widehat X$. Thus $P_E+P_D=\mathcal P_F[X]$ at the same terms and with the same state prices.

Apply the payoff rule to each realised cash amount **before** averaging. The positive part of an average generally gives the wrong answer. In particular, with a general measurement one cannot replace the outcome record by the mean cash operator on intent space and then take its positive part.

#### A two-state check

Imagine proceeds of 80 or 160 with equal probability and a promise of 100. Use unit discount weights. Debt pays 80 or 100, for a value of 90. Equity pays zero or 60, for a value of 30. Applying the waterfall to the mean of 120 would give 100 and 20. It preserves the sum while mispricing both claims.

### 8. Solving for ownership and the loan rate

An investor who commits $x_j$ gives up cash today and the share of displaced opportunity allocated to that use. After optimising over the other uses, the incremental cost to capital providers is

$$\Delta\mathcal H^{\mathrm{capital}}=\sum_j x_j+C_{\mathrm{lock}}-\sum_j\mathcal P_a[Z_j].$$

Setting the whole expression to zero prices the package. To quote each claim separately we impose competitive break-even on each allocated component. A common owner could instead transfer surplus between claims. Our convention gives

$$\mathcal P_a[Z_j]=x_j(1+T\lambda_j).$$

#### The lender solves for a promise

The pilot requires $I_0$ today and borrows $B$. Let $\lambda_B$ be the opportunity price of pilot credit. Solve

$$P_D(F)=B(1+T\lambda_B),\qquad r_B=\frac{F/B-1}{T}.$$

Search only the authorised range and recompute the state, probabilities and displacement at every trial $F$. A larger promise can reduce collectable proceeds. If no admissible root exists, the offer fails. Multiple roots require an explicit selection rule. At zero borrowing the loan rate is undefined.

#### The shareholder solves for a share

Risk capital contributes $I_0-B$. Its required ownership $\alpha$ and the implied value of the full residual after financing are

$$\alpha=\frac{(I_0-B)(1+T\lambda_R)}{P_E(F)},\qquad V_E^{\mathrm{post}}=\frac{P_E(F)}{1+T\lambda_R}.$$

A positive equity contribution requires positive residual value and $\alpha\leq1$. The implied annual expected return is $(\alpha\,\mathbb E[Z_E]/(I_0-B)-1)/T$. The founder retains $1-\alpha$.

In the pilot, USD 20,000 of debt requires USD 20,239.50 in 45 days, a 9.713% promised yield. USD 80,000 purchases 89.696% of a residual worth USD 89,190 after the capacity adjustment. This deliberately short project has no later rounds. A continuing company requires future distributions, dilution and refinancing terms.

The underlying discounted residual is USD 89,431.42. Dividing by $1+T\lambda_R$ gives the capacity-adjusted value above. The loan’s discounted value is USD 20,000 because spare pilot credit has zero shadow price here. The two discounted claims sum to USD 109,431.42.

### 9. First loss is a different right

The toolmaker’s first investor may profit enormously from a better machine. The originator who stakes capital against the buyer’s invoice can lose its stake if the buyer fails. Unless the contract grants further rights, the originator earns nothing from the machine’s unexpected commercial success beyond the agreed income.

The similarity is economic. Both commitments can make an activity feasible. The difference is contractual. A first-loss provider sells protection over a specified range of losses and receives a specified share of collections.

#### One loss operator for all priorities

Let $A$ now denote the advance on a book, distinct from the state’s obligation ledger $A_t$. The originator posts $kA$ separately. Pool cash $qA$ and senior cash $(1-q)A$ provide the advance. For a residual dollar loss $\widehat L$ after the applicable collections, define the loss absorbed between attachment $a$ and detachment $d$ by[^bis]

$$\widehat\ell_{[a,d]}=(\widehat L-aI)_+-(\widehat L-dI)_+.$$

| Claim | Capital at risk | Loss interval in dollars |
|---|---:|---|
| Originator stake, F | $kA$ | $[0,kA]$ |
| Intermediate pool, M | $qA$ | $[kA,(k+q)A]$ |
| Senior notes, S | $(1-q)A$ | $[(k+q)A,(1+k)A]$ |

The differences telescope. For losses between zero and $A$, the sum of the three loss operators equals $\widehat L$. No dollar disappears and none is charged twice.

The simplified book has one originator and earmarked pool capital. In the protocol, use the actual stake of the affected originator, followed by the available shared pool and then the drawn senior series. A pool allocation to an invoice need not be an isolated loss barrier.

Recoveries restore senior first, then pool and stake, with any remaining amount following the contract. Measure the loss both before and after recovery. A later payment cannot make a missed due date disappear.

### 10. From a loss operator to a rate

A dollar of capital can be returned, lost or paid income. Let $x_j$ be the amount committed, $\ell_j$ the dollars lost and $Y_j$ the share earning income. A gross simple annual rate $r_j$ produces terminal cash

$$Z_j=x_j-\ell_j+x_jTr_jY_j.$$

Discount each term and substitute the participation condition in §8.

$$x_jD-\mathcal P[\ell_j]+x_jTr_j\mathcal P[Y_j]=x_j(1+T\lambda_j).$$

Dividing by the priced income base gives the common rate and, separately, the physical expected return,

$$r_j=\frac{(1-D)/T+\lambda_j+\mathcal P[\ell_j]/(x_jT)}{\mathcal P[Y_j]},$$

$$\bar r_j=r_j\mathbb E[Y_j]-\frac{\mathbb E[\ell_j]}{x_jT}.$$

The numerator compensates for time, displaced opportunities and state-priced loss. The denominator means that paying accounts must generate the income. In the second equation the expectations use actual scenario probabilities. The distinction is largest where a small stake absorbs substantial losses.

#### Three checks on interpretation

**Fully performing and unconstrained.** If $Y_j=1$, $\ell_j=0$ and $\lambda_j=0$, the rate reduces to $(D^{-1}-1)/T$. If capacity becomes scarce, the increment is $\lambda_j/D$.

**No income base.** For a positive contribution and positive required income, $\mathcal P[Y_j]=0$ makes this structure infeasible. A rate cap cannot create cash.

**Price-dependent performance.** Treat this expression as an implicit equation whenever income, defaults, the capital mix or borrower behaviour depends on the quote. A fixed law is appropriate for the signed-book diagnostic. A live simulation must recalculate any affected behaviour.

In this application $r_F$ is required gross income on stake, $r_M$ is a target for the residual pool and $r_S$ is the rate required on drawn senior cash. Only the authorised note terms define the actual contractual coupon.

To implement the same rule directly on the outcome register, substitute the operator from §7. This gives a single expression for every layer,

$$r_j=\frac{x_j(1-D+T\lambda_j)+\operatorname{Tr}(\Pi_a\widehat\ell_j)}{x_j T\operatorname{Tr}(\Pi_a\widehat Y_j)}.$$

### 11. A conservation law for the funding protocol

Can we make the supplier’s advance cheaper merely by moving losses from the pool to the originator? A useful test of the entire framework is that under explicit conditions the answer must be no.

Use a common valuation operator, a common performing fraction $Y$, one maturity and no external floors. Put $w=(k,q,1-q)$. Each $x_j=w_j A$. The gross annual income needed per dollar advanced on a performing account is

$$c=\sum_j w_j r_j=k r_F+q r_M+(1-q)r_S.$$

Multiply the rate in §10 by each capital weight and add. Because $\sum_j w_j=1+k$ and $\sum_j\ell_j=L$, we obtain

$$c=\frac{(1+k)(1-D)/T+\sum_j w_j\lambda_j+\mathcal P[L]/(AT)}{\mathcal P[Y]}.$$

**Proposition.** At fixed stake, aggregate loss law, state weights, income base and total opportunity charge, changing the allocation of losses between layers leaves $c$ unchanged. The proof is the preceding sum. There is no independence assumption across buyers.

#### What could make a new capital structure cheaper?

A larger pool may unlock less expensive senior money elsewhere. A better underwriting incentive may reduce defaults. A provider with different risk preferences may offer better terms. An insurer may assume losses for a premium. Timing, participation floors and eligibility can change. Each mechanism changes a named input or breaks an assumption of the proposition.

Increasing $k$ changes the amount of capital tied up, even if expected losses are unchanged. Extra protection has a price. Changing $q$ at fixed $k$ can also alter which other agreements are feasible. That effect belongs in the capacity term.

In the numerical check, increasing the pool share from 20% to 24% leaves supplier cost at 5.969824% when the capacity charges are frozen. Reoptimising competing uses raises it to 6.043588%. The difference comes from what the new structure displaces.

This gives an implementation test. Hold these inputs fixed, shift the attachment points and recompute. If the aggregate moves beyond numerical tolerance, look for duplicated losses, mismatched denominators or a hidden subsidy. Then switch on the economic changes one at a time. The exercise separates a real financing advantage from redistribution among funders.

### 11A. Why the cost is conserved, and the one term that is not

*Added in revision.*

#### The proposition is value additivity

The sum in §11 can be read directly from the package. At maturity the three funders together hold

$$\sum_jZ_j=(1+k)A-L+ATc\,Y.$$

The attachment points do not appear. They decide who holds each dollar of that cash and nothing else. Price both sides with the common functional and use the participation condition of §8 for each layer,

$$(1+k)AD-\mathcal P[L]+ATc\,\mathcal P[Y]=(1+k)A+AT\sum_jw_j\lambda_j.$$

Solving for $c$ gives the expression in §11. The proposition is therefore the Modigliani–Miller statement for this structure.[^mm] A linear pricing rule values a package at the sum of its parts however the parts are cut. This is worth saying plainly because it locates the result. It is a property of pricing every layer with the same state prices. It is not a property of the funding protocol, and it would hold for any waterfall. Its use is as an audit: if the aggregate moves when only the attachment points move, the implementation has counted a loss twice, mixed denominators or hidden a transfer.

#### Four costs

Multiply out the numerator of §11,

$$c\,\mathcal P[Y]=\underbrace{\frac{1-D}{T}}_{\text{time on the advance}}+\underbrace{\frac{k(1-D)}{T}}_{\text{time on the idle stake}}+\underbrace{\sum_jw_j\lambda_j}_{\text{displaced agreements}}+\underbrace{\frac{\mathcal P[L]}{AT}}_{\text{priced loss}}.$$

The first and last terms belong to the book. The third is the capacity term of §6. The second is different in kind. It is the time value of USD 100,000 of stake that sits in cash for 45 days and earns nothing. It exists only because of how the stake is held.

At the central inputs this term is $k(1-D)/(T\,\mathcal P[Y])=0.362\%$ a year on the advance, about USD 446 on the USD 1 million book. It is the only part of the supplier's cost that depends on $k$ when losses and capacity charges are frozen.

#### A stake that earns its keep

Let the posted stake be held in an escrow asset that pays a simple rate $e$ at maturity, with the escrow income belonging to the originator. Then

$$Z_F=kA(1+eT)-\ell_F+kATr_FY,$$

and the participation condition gives

$$r_F=\frac{[1-D(1+eT)]/T+\lambda_F+\mathcal P[\ell_F]/(kAT)}{\mathcal P[Y]},$$

$$c=\frac{(1-D)/T+k[1-D(1+eT)]/T+\sum_jw_j\lambda_j+\mathcal P[L]/(AT)}{\mathcal P[Y]}.$$

Setting $e=0$ recovers §§10–11. If the escrow pays the reference rate, $D(1+eT)=1$ and the idle-stake term vanishes. **With a stake that earns the reference rate, more protection costs the supplier only what the extra risk capital displaces, $k\lambda_F$. Where risk capital is not scarce, the supplier's cost is invariant to the size of the stake as well as to the attachment points.**

The Rust engine confirms both statements on the standard book. The aggregate $c$ is shown for four sizes of stake, first with no capacity charge and then with the stake's opportunity price frozen at its central value, $\lambda_F=2.194\%$.

| Stake $k$ | Idle, no capacity charge | Earning $r_0$, no capacity charge | Idle, $\lambda_F$ frozen | Earning $r_0$, $\lambda_F$ frozen |
|---:|---:|---:|---:|---:|
| 6% | 5.100% | 4.883% | 5.233% | 5.016% |
| 10% | 5.245% | 4.883% | 5.466% | 5.104% |
| 14% | 5.390% | 4.883% | 5.699% | 5.193% |
| 20% | 5.607% | 4.883% | 6.049% | 5.326% |

The second column does not move. In the fourth, the only cost of a larger stake is $k\lambda_F/\mathcal P[Y]$, the agreements its capital displaces. Changing the pool share $q$ from 5% to 95% at fixed stake leaves $c$ at 5.466144% in every case, which is §11.

The protocol already places idle pool cash and undrawn senior commitments in a money fund at the oracle base less 0.15%. If the stake is held the same way and the curve is anchored to the oracle base $b$ as in §5, the term becomes

$$\frac{k(b-e)}{(1+bT)\,\mathcal P[Y]}=1.5\ \text{basis points},$$

against 36 basis points for an idle stake. This is a saving with an identified source, in the sense of §11. It does not come from reallocating losses.

*Added December 2026.* Neither the neutrality nor the remedy is new. Neutrality of the split is the Modigliani–Miller benchmark, and the literature has measured the frictions that break it: taxes and the premium on money-like debt add about 2.5 to 3.5 basis points of loan rate for each percentage point of loss-absorbing capital.[^ksh] Holding a first-loss interest in a cash-equivalent reserve account is permitted practice in securitisation, and yield-bearing cover that can be slashed exists on-chain.[^practice] What this section adds is the size of the term for a supplier's stake in receivable finance, and the conditions under which a yield-bearing stake stops being worth having. `papers/03_funding_protocol_white_paper.md` gives the sensitivities. The cost is 3.62 basis points of supplier cost for each percentage point of idle stake at a 3.6% safe rate, and it hardly depends on the term. A fund that can lose value when the stake is called removes the saving once its expected loss per term exceeds 0.44% of the stake. The unadvanced reserve of 5% to 20% in conventional factoring costs 19 to 90 basis points by the same formula, and is the fairer comparator. The 36.17 basis points quoted in this chapter are on the aggregate rate $c$. On the supplier's cost, which is grossed up for the operator's fee, the figure is 36.19.

[^ksh]: A. Kashyap, J. Stein and S. Hanson, An analysis of the impact of "substantially heightened" capital requirements on large financial institutions (2010).
[^practice]: US risk retention rule, [17 CFR 246.4](https://www.law.cornell.edu/cfr/text/17/246.4); [Aave Umbrella](https://aave.com/docs/primitives/umbrella); M. Aquilina, U. Lewrick, F. Ravenna and L. Schönleber, [The rise of tokenised money market funds](https://www.bis.org/publ/bisbull115.htm), BIS Bulletin 115 (2025).

[^mm]: F. Modigliani and M. H. Miller, [The cost of capital, corporation finance and the theory of investment](https://www.jstor.org/stable/1809766), American Economic Review 48 (1958).

### 12. The supplier’s quote, dollar by dollar

Consider a standard signed book advancing USD 1 million over 45 days. The originator posts USD 100,000 in addition to USD 200,000 supplied by the pool and USD 800,000 supplied by the senior series. This is one book of twelve equal exposures, separate from the pilot in §8.[^note8]

| Source | Gross rate | Expected net | Income if all pay |
|---|---:|---:|---:|
| Originator stake | 18.485% | 6.260% | USD 2,278.92 |
| Intermediate pool | 3.620% | 3.604% | USD 892.67 |
| Senior drawn | 3.617% | 3.603% | USD 3,567.49 |
| Total discount | | | USD 6,739.08 |

Use unrounded rates throughout. The aggregate is $c=5.466144\%$. Under the handoff, the discount applies to the contractual base $B_0$ and the upfront fee applies to the advance. Write $f_e=\phi f$. The standard class has $\phi=1$ and $f=0.5\%$.[^handoff]

$$A=B_0[1-(r_{\mathrm{quote}}-f_e)T],\qquad N=A(1-f_eT).$$

Equate the contractual discount to $AcT$. Solve for the base, the quoted rate and the cost calculated on the net proceeds $N$,

$$B_0=A(1+cT),\qquad r_{\mathrm{quote}}=f_e+\frac{c}{1+cT},$$

$$r_{\mathrm{supplier}}=\frac{B_0/N-1}{T}=\frac{c+f_e}{1-f_eT}.$$

The base is **USD 1,006,739.08**. The operator takes USD 616.44 upfront. The supplier nets **USD 999,383.56**. The contractual quote is 5.9296% and the annualised cost on those proceeds is **5.9698%**. The buyer’s obligation on a funded signed invoice remains the buyer’s.

Of the stake income, USD 718.75 is margin and USD 1,560.17 replenishes stake under the proposed split. The latter is a conditional receipt. The investor’s expected return deducts credit losses and recognises that defaulted accounts pay no income.

### 13. How one market changes another’s rate

Before commitment the investor can allocate USD 340,000 of free risk capital to shares or underwriting. The pilot uses USD 80,000. The stake uses a separate USD 100,000. The other available sources are USD 100,000 of venture credit, USD 380,000 of pool cash and USD 1.75 million of senior funding.

In each potential future state, let $v$ and $b$ denote thousands of dollars of alternative pilot and invoice volume. Let $(R,B_c,M,S)$ be the remaining balances in the same units. For this diagnostic we solve

$$W=\max_{v,b}\{0.12Q_V v+0.016Q_A b\},$$

$$0.75v+kb\le R,\quad 0.25v\le B_c,\quad qb\le M,\quad (1-q)b\le S.$$

Volumes are nonnegative and capped by available orders. We value feasible orders during the lock. The experiment books no income from these hypothetical orders. The central package displaces USD 486.99 in present value.

| Single change | Stake net | Pool gross | Senior gross | Supplier cost |
|---|---:|---:|---:|---:|
| Central case | 6.26% | 3.62% | 3.62% | 5.97% |
| Risk falls to 245k | 11.54% | 3.62% | 3.62% | 6.50% |
| Pool falls to 270k | 5.25% | 5.94% | 3.62% | 6.33% |
| Senior falls to 1.03m | 5.21% | 3.62% | 4.30% | 6.41% |
| Credit stress | 7.70% | 6.24% | 3.65% | 9.30% |

When senior funding contracts, new stake by itself enables fewer alternative transactions. Its opportunity cost falls. The senior coupon rises because senior cash has become the binding resource. The direction depends on the menu and the ability to substitute other uses. It is a prediction to test, rather than a general ordering of returns.

The last row doubles annual default probability to 6%, raises latent correlation from 0.15 to 0.35 and lowers recovery from 60% to 30%. Gross income required on stake reaches 46.28%. Most of that payment replaces expected principal losses.

### 14. Recovering the protocol’s existing rate curves

The supplier-finance handoff calls the reference formula Rm. Let $p$ be senior cash divided by the advance. Keep the actual cash share distinct from the minimum pool capital slice. The original quote is

$$r_{\mathrm{Rm}}=b+p s+(1-p)m_{\mathrm{pool}}+l+\phi(f+g).$$

Here $b$ is the oracle base, $s$ the drawn senior spread, $l$ the credit charge and $g$ the originator margin. The pool spread includes 2%, performance feedback and two rising segments. Can the last two segments arise from the value of alternative agreements?

Suppose $K_0$ is capacity, $u$ is utilisation and $k_0=K_0(1-u)$ is unused capacity. A future eligible request of size $D_f$ is worth $v$ annually per dollar served. Hold the request law fixed when computing this derivative.

$$W(k_0)=v\,\mathbb E[\min(k_0,D_f)],\qquad W'_+(k_0)=v\,\Pr(D_f>k_0).$$

Another dollar helps exactly when the next request exceeds the available balance. This gives two precise tests in the handoff’s spread units, before discount normalisation.[^note7]

**Rm.** Set $u$ to required pool capital divided by pool value. Give $D_f/K_0$ a uniform distribution on $[0.20,1]$ with probability $2/7$, and on $[0.05,0.20]$ otherwise. With $v=14\%$, the two tails produce

$$s_{\mathrm{Rm}}(u)=0.04\min(u/0.8,1)+0.10\operatorname{clip}((u-0.8)/0.15,0,1).$$

**Dm.** Use pool cash lent divided by pool value. Exponential demand with mean $0.075K_0$ and $v=20\%$ gives

$$s_{\mathrm{Dm}}(u)=0.20\exp[-(1-u)/0.075].$$

It crosses a 1.2% senior spread at 78.8994% utilisation. These demand laws were constructed to recover the curves. They establish mathematical compatibility for those components. They do not validate the assumed demand or reproduce Dm’s full split, tail and senior rules.

#### Other handoff models

The layers formula B assigns expected loss and a share of the portfolio tail to each layer. The insurance variants I and Is0 change recoveries and, for Is0, the minimum pool slice. Benchmark these separately. A state-price premium can overlap a tail allowance. Compare the actual loss protection and required return before combining charges.

### 15. When should intent affect a signed invoice?

Keep all economically relevant funding information in register $X$ and any remaining intent in register $I$. If the discounted funding observable is $M_X\otimes I_I$, its expectation obeys

$$\operatorname{Tr}[(M_X\otimes I_I)\rho_{XI}]=\operatorname{Tr}[M_X\operatorname{Tr}_I(\rho_{XI})].$$

This is the defining property of the partial trace. It holds even when the registers are correlated. A trace-preserving transformation acting only on the ignored register cannot change the answer. The identity is a powerful test for a signed, enforceable claim.

The proviso is substantive. The funding observable must include the value of alternative uses of capital. A new design might change the future orders competing for an originator’s stake without changing the default law of a single signed buyer.

#### Measuring that channel

Let $P_0$ and $P_1$ be the conditional discounted values of a particular cash flow or alternative opportunity under execution and exploration. At fixed terms, subtract the dephased result of §4 from the full result.

$$\Delta P=\tfrac12 h\sin(a_1)\sin(a_2)(P_1-P_0).$$

The equation identifies two ways the effect disappears. The state can lose the relevant interference term, or both decisions can have identical economic consequences for this claim.

| Re-solved pilot and book | Retained history | Dephased |
|---|---:|---:|
| Exploration probability | 44.28% | 37.83% |
| Promised pilot yield | 9.713% | 9.522% |
| Supplier cost | 5.970% | 5.960% |

The supplier difference was about one basis point. Eliminating competing opportunities removed it. Cutting the risk budget by USD 95,000 instead raised supplier cost by roughly 53 basis points. These magnitudes are conditional on the example.

A real two-component state holding the same signed history reproduces the rotations. Matching it checks the algebra. The model gives no basis for charging a premium simply because a transaction is described in quantum language.

### 16. What the experiments actually establish

#### A revolving funding experiment

We ran 16,384 matched histories of eight 45-day windows. Each accepted package finances one new pilot and one book. Settled stake and pilot equity gains or losses change the next risk budget. Proof opens links. The remaining lines renew at each window by assumption. The borrower ceiling is 9.5% effective cost.[^runs]

| Rule | Books per 8 | Supplier | Stake net | Pool net | Senior net |
|---|---:|---:|---:|---:|---:|
| Model alone | 7.996 | 6.16% | 6.64% | 3.60% | 3.60% |
| Participation floors | 6.923 | 8.50% | 10.23% | 8.00% | 5.18% |

The second rule imposes 10% expected net on stake, 8% expected net on pool and 5.2% gross on drawn notes. These are assumptions. A return target can make an otherwise acceptable order too expensive. Both rules recorded temporary senior impairment, six events under model prices and four with floors. All were restored in these paths.

#### A separate three-year venture experiment

A different experiment compared 8,192 matched cohorts of 30 ventures. It used fixed investor hurdles and a 4% network discount rate. Equity-only produced USD 3.282m in mean network NPV, adaptive financing USD 3.132m, fixed stages USD 2.905m and debt-heavy financing USD 2.609m. The adaptive policy raised founder proceeds by USD 190,114 against equity-only while reducing network value by USD 149,469.

At an 80% limit on equity availability, 4,096 fresh cohorts favoured adaptive financing by USD 332,641 over equity-only. Against a schedule refitted for that limit, the gain was USD 53,472, with a paired 95% interval of USD 32,069–74,876. The ranking depends on scarcity.

#### Compatibility has a narrower meaning

An earlier independent reconstruction reproduced the isolated liquidity components across 6,912 paired paths with no cent or event discrepancies. Its normal-market cost and unmet need differed materially from the handoff’s reported levels.[^bounds] It cannot establish non-inferiority against the original protocol. The new full pricing rule has yet to face that test.

### 16A. What the Rust runs establish

*Added in revision.* Every experiment behind this chapter was rebuilt in Rust from the reference code. This section reports the comparison, then four pieces of new evidence: the venture experiment under the pricing operator, a forecasting contest, the power of the two order tests, and a paired comparison on economies not used to choose anything. Appendix C gives the commands and seeds.

#### Replication

| Experiment | Reference | Compared | Result |
|---|---|---|---|
| Two-date economy, §§5C–5D | Python | Every row of the annual table | Investment agrees to $10^{-11}$, rates to $10^{-12}$ |
| 45-day engine: quotes, layers, protocol vectors, §§8–15, 19–20 | Python | 101,142 numeric cells in nine files | None outside tolerance. Largest relative deviation $7.5\times10^{-12}$ |
| Revolving experiment, §16 | Python, NumPy stream | 177 summary statistics | Independent sample, consistent with the reference (below) |
| Venture experiment, §16 | C++ | 643,487 cells in fourteen tables, and nine raw files against the compiled reference | Twelve tables and all nine raw files identical byte for byte. Largest relative deviation in the other two $4.3\times10^{-12}$ |

The venture experiment draws from a counter-addressed tape, so the port is exact, down to the 77-megabyte file of simulated histories. The revolving experiment cannot be reproduced draw for draw, because NumPy's random stream is not available in Rust. The Rust run is an independent sample of the same distribution. The exact expectation of defaults per history is 0.4086. The Rust sample of 16,384 histories has 0.4203, which is 2.2 standard errors high. The reference sample appears to be about 1.4 standard errors low, to judge from its senior return. More defaults lower the stake's return and the senior return together in all six variants, so the two samples differ by about 2.5 combined standard errors on those statistics and agree elsewhere. A Rust run of 262,144 histories removes the difference: none of the 177 summary statistics is then more than two standard errors from the reference. One feature of the reference sample remains visible in the statistics kept window by window. Its share of books in the weaker grade is 17.2% and 17.5% in the last two windows. The transition rule implies 16.6% in both, and the reference is 2.1 and 3.0 standard errors above that. The Rust samples are within 1.8. The average rate in those two windows inherits the difference.

| Rule | Run | Books per 8 | Supplier | Stake net | Pool net | Senior net |
|---|---|---:|---:|---:|---:|---:|
| Model alone | Reference, 16,384 | 7.996 | 6.16% | 6.64% | 3.60% | 3.60% |
| | Rust, 16,384 | 7.996 | 6.16% | 6.02% | 3.60% | 3.60% |
| | Rust, 262,144 | 7.996 | 6.15% | 6.35% | 3.61% | 3.60% |
| Participation floors | Reference, 16,384 | 6.923 | 8.50% | 10.23% | 8.00% | 5.18% |
| | Rust, 16,384 | 6.947 | 8.50% | 9.59% | 8.00% | 5.18% |
| | Rust, 262,144 | 6.940 | 8.50% | 9.99% | 8.00% | 5.18% |

Every column but one is stable to the second decimal. The stake's net return is the residual of the structure. Its standard error is 0.18 percentage points at 16,384 histories and 0.045 at 262,144. **The stake returns in §16 should be read as 6.35% and 9.99%, each within a tenth of a point.** The ordering of the two rules and the cost of the floors to the supplier, 2.34 percentage points, are unaffected.

Temporary senior impairment occurred in 77 of the 262,144 histories under model prices and in 41 with floors, about 3 and 1.6 in 10,000. No history ended with a loss on the senior notes.

#### The venture experiment under the pricing operator

The venture experiment of §16 prices equity at a fixed 20% hurdle and loans at the expected receipt. §17 asks for it to be rerun with the valuation of this chapter. We did so, leaving the simulation itself untouched and changing only how term sheets are written.

The new arm values both claims with state prices. Each venture's delivery depends on an economy-wide factor with weight 10%, on its market and on itself. Only the economy-wide part is priced, with the kernel $m=D\exp(-az-\tfrac12a^2)$ and $a=\eta\sigma=0.09$ from §5. Equity is then discounted at $(1+r_0)(1+\lambda_e)$, where $\lambda_e$ is the opportunity price of risk equity from §6. One check ties the two arms together: with $a=0$ and $\lambda_e=1.20/1.04-1=15.4\%$ the new arm reproduces the reference term sheets bit for bit. **A fixed hurdle is a risk-free rate and a capacity charge under another name.**

All figures are USD thousands per cohort of 30 ventures. Comparisons are paired on the same 8,192 cohorts, or the same 4,096 where equity is limited.

| Mean network value | Equity only | Debt heavy | Fixed stages | Adaptive |
|---|---:|---:|---:|---:|
| Debt discourages exploration (the pilot's hypothesis), 20% hurdle | 3,282 | 2,609 | 2,905 | 3,132 |
| The same, state prices and $\lambda_e=0$ | 2,959 | 2,358 | 2,563 | 2,958 |
| Debt encourages exploration, 20% hurdle | 3,282 | 3,473 | 3,509 | 3,608 |
| The same, state prices and $\lambda_e=0$ | 2,959 | 3,472 | 3,507 | 3,596 |

1. **The priced risk is small. Almost all of the hurdle is a capacity charge.** With ample funds the realised return on outside equity is 20.0% under the hurdle and 4.5% under state prices, against a 4% base. Systematic risk accounts for half a percentage point.
2. **A scarce resource priced at zero is rationed by the queue.** With $\lambda_e=0$ at the reference level of funds every application receives terms, where the hurdle left 8.5 per cohort without any. The yearly cash limit then turns away 7.5 per cohort instead of 1.1. Founders keep USD 2.99 million instead of 1.41 million. Outside investors, who priced their shares on the assumption that surviving ventures would be financed again, earn 2.4% and lose USD 199,000 at the 4% base. Network value falls by a tenth. The hurdle was doing the work of $\lambda$ in §6, crudely.
3. **Rankings survive the change of operator. One gap closes.** With unlimited equity the order of the four rules is the same under both operators in each of four behavioural cases, and no paired comparison reverses. The adaptive rule's shortfall against equity alone goes from −149.5 (interval −162.9 to −136.1) to −1.4 (−3.0 to 0.3). When equity is cheap the adaptive rule barely borrows: 60 per cohort, against 2,295. With limited equity seven paired comparisons do reverse. Four are in the diagnostic arm with $\lambda_e=0$. The other three occur when term sheets are written on the wrong sign of the response to debt.
4. **The sign of the response to debt decides the ranking, under either operator.** If debt discourages exploration, equity alone is best or equal best. If debt encourages it, equity alone is last and the adaptive rule is best, by 326 under the hurdle and 637 under state prices. This is the same unknown that §5E found to matter most for the safe rate.
5. **Under scarcity the capacity price restores the adaptive rule's advantage.** With equity available for 80% of needs, adaptive less equity-only is +332.6 under the hurdle and −0.2 (−6.9 to 6.5) under state prices with $\lambda_e=0$. Choosing $\lambda_e$ on separate training cohorts as the smallest value that leaves at most 1% of applications unserved gives 25%, and the difference is +174.4 (155.6 to 193.2). At a 60% limit it is +301.8 (280.8 to 322.9). The selected price is above the 15.4% implicit in the hurdle, at which about 5% of applications would go unserved at the 80% limit.
6. **No rule is antifragile to dispersion in second-round cash.** The response $\mathcal A$ of §17 to a 30% shock is zero for equity alone, whose value is linear in the shock, and negative for every rule that carries debt into the second round: −224 for debt-heavy, −146 for fixed stages and −191 for adaptive under the hurdle, each more than 40 standard errors from zero. Of 128 combinations of rule, behaviour, operator and equity limit, none is positive and 87 are significantly negative. A fixed repayment is a limit, and §5F found the same sign for limits.

Two cautions. Term sheets in both arms assume that a surviving venture is financed again, while the simulation rations cash. Under the hurdle the realised return on equity is 18.5% against a priced 20%. With $\lambda_e=0$ the gap is much larger, as point 2 shows, so that arm is a diagnostic and not a proposal. And $\lambda_e$ was selected on a coarse grid by a rationing criterion. Solving it from the funds constraint, as §6 prescribes, is the natural next step.

#### A forecasting contest between descriptions

Lemma 2 leaves one way for the descriptions of §4A to differ: as forecasters of sequences that have not been tried. That can be tested without any appeal to interpretation.

A *world* is a rule that gives, for each of the six orders of three terms, the probabilities of five outcomes: refusal at the first, second or third term, signature followed by execution, and signature followed by exploration. We drew 120 worlds from each of five families.

- **Instrument, soft.** The generator of §4A, with sharpness between 0.3 and 0.9 and retention between 0.4 and 1.
- **Instrument, sharp.** Projective commitments and no loss between terms.
- **Dephased instrument.** The same frames with all coherence removed between terms. This is a classical two-state process.
- **Classical history.** Acceptance of a term depends on the term agreed immediately before. Exploration depends on the last two terms. The numbers are otherwise unrestricted.
- **Order-blind.** Each term has its own chance of acceptance and order does not matter.

Four models compete: the sharp instrument (4 parameters), the soft instrument (9), a classical history model that records every transition it has seen and falls back on pooled frequencies for those it has not (15), and an order-blind model (4). Each is fitted on three of the six orders and scored on the other three, for all twenty ways of choosing the three. The score is the Kullback–Leibler divergence between the true law of the held-out orders and the forecast, in nats per negotiation. Lower is better, and zero is a perfect forecast. A difference of less than 0.01 was fixed in advance as immaterial.

With the training laws known exactly:

| World | Sharp instrument | Soft instrument | Classical history | Order-blind |
|---|---:|---:|---:|---:|
| Instrument, soft | 0.299 | **0.000** | 0.054 | 0.076 |
| Instrument, sharp | **0.000** | 0.015 | 0.298 | 0.488 |
| Dephased instrument | 0.617 | **0.002** | 0.013 | 0.015 |
| Classical history | 0.732 | 0.257 | **0.134** | 0.181 |
| Order-blind | 0.705 | 0.002 | **0.000** | **0.000** |

With 200 observed negotiations for each training order:

| World | Sharp instrument | Soft instrument | Classical history | Order-blind |
|---|---:|---:|---:|---:|
| Instrument, soft | 0.307 | **0.040** | 0.066 | 0.080 |
| Instrument, sharp | **0.027** | 0.062 | 0.359 | 0.516 |
| Dephased instrument | 0.605 | 0.049 | 0.021 | **0.018** |
| Classical history | 0.727 | 0.269 | **0.143** | 0.184 |
| Order-blind | 0.705 | 0.048 | 0.008 | **0.003** |

With 50:

| World | Sharp instrument | Soft instrument | Classical history | Order-blind |
|---|---:|---:|---:|---:|
| Instrument, soft | 0.330 | **0.095** | 0.135 | 0.097 |
| Instrument, sharp | **0.061** | 0.139 | 0.558 | 0.621 |
| Dephased instrument | 0.592 | 0.103 | 0.076 | **0.031** |
| Classical history | 0.728 | 0.333 | 0.211 | **0.199** |
| Order-blind | 0.699 | 0.110 | 0.055 | **0.015** |

Four results.

1. **Each description wins on its own ground, and by a margin that matters.** In a world generated by an instrument, the soft instrument forecasts unseen orders almost exactly from three seen ones, because nine numbers tie all six orders together. The classical history model cannot, because an unseen order contains transitions it has never observed. In a classical-history world the position reverses: the instrument is wrong by 0.26 nats and the classical model by 0.13. Neither description dominates. Which is better is a fact about the world that produced the data.
2. **The sharp instrument is a dangerous default.** It is exact in its own world. Everywhere else it is the worst of the four, with errors of 0.3 to 0.7 nats. A model built on projections should not be adopted before the tests below have been passed.
3. **The advantage needs data.** With 200 negotiations per order the soft instrument still beats both classical models in its own world, by 0.026 and 0.039. In dephased and order-blind worlds its nine parameters now cost it 0.03 to 0.05 against models with fewer. With 50 negotiations per order it can no longer be separated from the order-blind model even in its own world (0.095 against 0.097), and the order-blind model is the best or equal best forecaster in every world except the sharp one.
4. **Dephased worlds are nearly order-blind.** Their order effects are small: an order-blind forecast is within 0.015 nats of the truth. The soft instrument contains the dephased process as a special case and gains about 0.01 nats from that with exact laws, which is at the threshold of materiality. With finite samples it loses.

The practical reading for the protocol is the one §18 already gives. Until a few hundred negotiations per sequence have been recorded, an order-blind description of signature and exploration is as good a forecaster as any, and the funding operator should be proportional to the identity on intent.

#### How much data the two order tests need

The QQ equality and reciprocity of §4A were tested on simulated experiments in which two terms are put in both orders, with $n$ negotiations per order. The table gives the share of experiments in which each restriction is rejected at the 5% level.

| World | Test | $n=100$ | 400 | 1,600 | 6,400 |
|---|---|---:|---:|---:|---:|
| Instrument, sharp | QQ equality | 4% | 5% | 5% | 5% |
| | Reciprocity | 5% | 5% | 5% | 5% |
| Instrument, soft | QQ equality | 12% | 29% | 54% | 76% |
| | Reciprocity | 48% | 69% | 84% | 92% |
| Dephased instrument | QQ equality | 6% | 8% | 13% | 29% |
| | Reciprocity | 37% | 63% | 81% | 90% |
| Classical history | QQ equality | 55% | 75% | 86% | 93% |
| | Reciprocity | 54% | 74% | 86% | 93% |
| Order-blind | QQ equality | 5% | 5% | 5% | 5% |
| | Reciprocity | 54% | 75% | 87% | 93% |

Both tests have the right size. In sharp worlds each rejects about one experiment in twenty at every sample size. Three further points.

1. **The QQ equality alone cannot tell a sharp instrument from a world with no order effect.** Both pass it at the nominal rate. Reciprocity separates them, in 54% of experiments at 100 negotiations per order and 93% at 6,400.
2. **The QQ equality is weak against the generator this chapter proposes.** Against a soft instrument it rejects in 12% of experiments at 100 negotiations per order and needs about 1,600 to reject in half. Against a dephased world it rejects in 29% at 6,400. Passing the equality at survey sizes is therefore weak evidence of sharpness.
3. **Reciprocity is the stronger test at every size**, and against a classical history model the two are equally strong.

The rejection rates average over randomly drawn worlds, some of which lie close to the restriction, so they approach one slowly. An experiment that hopes to support sharp projective structure needs both tests and of the order of a thousand negotiations per order. Failure would not discredit the instrument of §4A, which predicts failure.

*Extended December 2026.* The study was repeated with eleven worlds, among them two published classical models, in `papers/01_order_tests_methods.md`. Three of its results change the reading of the table above.

1. **A classical model passes the QQ equality.** The repeat-choice model of Kellen, Singmann and Batchelder is rejected by the equality in 5% to 6% of experiments at every sample size, while its order effect is detected in 28% of experiments at 100 negotiations per order and 91% at 6,400.
2. **Sharp pairs that differ from one another fail reciprocity.** With forty pair types, each sharp and each with its own frames, reciprocity is rejected in 14% of experiments at 400 negotiations per order and 61% at 6,400. The four-way form of the test is rejected in 35% and 93%.
3. **Lost coherence between sharp terms is invisible to both tests.** Sharp commitments with coherence partly lost between terms pass both at the nominal rate.

Success on both tests would therefore support sharp commitments in a population of similar pairs. It would not reject a classical model in which the second answer agrees with the first with a fixed probability, and it would not show that coherence is carried from one term to the next.

#### Economies that were not used to choose anything

The many-date results of §5F come from one economy with one illustrative negotiation. To see what generalises we drew 96 new economies and, for each, a new negotiation. The draws vary the supplier's margin, demand per capability, shared capacity, the breakthrough multiple, the curvature of the established technology, the size of the common shock and the household's risk aversion. Each negotiation has three terms with frames on either side of where the parties arrive, sharpness between 0.3 and 0.9, and retention between 0.4 and 0.9. Each economy is solved with a responsive curve. The thresholds were fixed before the run: a difference matters if it exceeds 0.1 basis point of permanent consumption, or 1 basis point on the safe rate. For scale, the whole gain from agreements averages 1.35 basis points of consumption in these economies and the safe rate rises 16.0 basis points.

| Paired difference across the 96 economies | Mean | 95% interval | Share material | Share positive |
|---|---:|---:|---:|---:|
| Gain: retained history less dephased | +0.314 bp | 0.227 to 0.400 | 77% | 70% |
| Gain: the same, with signing matched | +0.038 bp | 0.018 to 0.057 | 20% | 57% |
| Gain: best order less worst order | +0.216 bp | 0.187 to 0.245 | 81% | 100% |
| Gain: order used less order-blind average | −0.010 bp | −0.028 to 0.008 | 21% | 45% |
| Safe rate: retained less dephased | +3.79 bp | 2.61 to 4.97 | 79% | 73% |
| Safe rate: the same, with signing matched | +0.24 bp | −0.12 to 0.60 | 10% | 53% |
| Safe rate: range across the six orders | 3.35 bp | 2.66 to 4.04 | 88% | |

Three readings.

1. **Retained history matters mainly through whether agreements are signed.** The full generator is worth about a quarter of the whole gain from agreements more than its dephased counterpart. Hold the probability of signature fixed and nine tenths of that difference goes. What signed parties then do, the channel §4 describes, is worth 0.04 basis point and is material in one economy in five.
2. **Retained history is not always worth having.** In 30% of the economies the dephased instrument produces the larger gain. Coherence carried between terms raises the chance of signature when consecutive frames are close and lowers it when they are far apart. The sign is a property of the negotiation, not of the description.
3. **Sequence is a design variable of the first order.** Choosing the best order of the three terms over the worst is worth 0.22 basis point, about a sixth of the whole gain from agreements, and moves the safe rate by 3.4 basis points. A randomly chosen order is no better than the average over orders, as it must be. The value lies in choosing.

These are statements about the synthetic economies of §5F. Their use is to rank the questions worth taking to data. On this evidence the first is the effect of the order of terms on signature, and the last is the effect of retained history on what signed parties do.

### 17. Research programme for the thesis agent

The question is whether a model that values opportunities before agreement can explain which agreements are financed and what becomes possible afterwards. Keep the costs, information dates and funding constraints identical across comparisons.

#### Distinguish creation from displacement

Let $W_0$ and $W_1$ be opportunity frontiers before and after a project creates access. For a common state and resources $L$,

$$W_1(L-x)-W_0(L)=[W_1(L)-W_0(L)]-[W_1(L)-W_1(L-x)].$$

The first bracket values new access at fixed resources. The second values scarcity holding access fixed. A future sale belongs either to the project payoff or to incremental continuation value. Count it once. A benefit accruing to a different supplier cannot service the inventor’s loan without a claim transferring that benefit.

#### Predefine the measurements

Build a capital-weighted second moment of normalised goals $g_j$ using investment weights $b_j$. Let $P_t$ project onto leading directions chosen using only past observations. Record the threshold and representation before evaluating returns.

$$D_t^G=\frac{\sum_j b_j |g_j\rangle\langle g_j|}{\sum_j b_j},\qquad o_t(g)=1-\langle g|P_t|g\rangle.$$

Measure the return on the orthogonal portfolio as net incremental surplus divided by initial capital. Include failed attempts, later costs and displaced work. Compare with the same money invested in the best feasible established direction. Novelty is a classification, never a premium.

For a named shock direction $d$, compute the following dispersion response with matched histories and a fixed initial cohort of obligations.[^taleb]

$$\mathcal A(d)=\tfrac12[J(+d)+J(-d)]-J(0).$$

Report settlement shortfall and time to recovery alongside this measure. A positive result at one shock size leaves other disturbances unresolved. Rerun the four financing policies with the new pricing operator and record any reversal in rankings, including the case in which debt encourages exploration. That is the missing link between the two experiments.

#### Where the programme stands

*Added in revision.* The table records what has now been done against the programme above and against §21, and what has not.

| Item | Status | Where |
|---|---|---|
| Replicate the two-date economy of §§5C–5D | Done. Reproduced to twelve decimal places. | §16A |
| Many dates with resource constraints | Done for one household, one established technology and one shared risk capacity. | §5F |
| Curve fixed, then responsive | Done. The gain falls by 9% and the safe rate rises 19 basis points when the curve responds. | §5F |
| Full generator against dephased, matched classical, simpler history-dependent and exogenous projects | Done. The matched model is identical by Lemma 2. Forecasting on unseen sequences is compared in a contest. | §§5F, 16A |
| Sensitivity to breakthrough output, curvature, scale, the common shock and the sign of the response to debt | Done. | §§5E, 5F |
| Safe rate, capacity values and returns on each instrument | Done: $r_f$, $\psi_L$, $\psi_D$, the lock cost, loan and equity quotes. | §5F |
| Old agreements enabling and displacing later goals | Done. Capabilities account for 16% to 19% of the gain; the lock absorbs 8% to 9%. | §5F |
| Planner against private incentives | Done in two forms: the probability term of §5E and the contractible share of §5F. | §§5E, 5F |
| Dispersion response in named directions | Done for payoffs and limits, with a proof of the sign for payoffs. | §5F |
| Rerun the financing policies with the pricing operator, including debt that encourages exploration | Done. | §16A |
| Paired comparison on unseen economies with thresholds fixed in advance | Done on 96 economies. | §16A |
| Orthogonality score $o_t(g)$ and the return on the orthogonal portfolio | Not done. The economies here have one kind of project, so there is no direction to score. | |
| Settlement shortfall and time to recovery | Reported for the 45-day engine only. | §16 |
| Any estimate from observed negotiations | Not done. No data. | |
| Non-inferiority against the protocol's contract engine | Not done. It belongs to the protocol experiment of §18. | |

### 18. Implementation brief for the protocol agent

Work in the protocol’s experiment harness. Read the current contract specification, parameter file, integer reference, replay and simulator before mapping a field. The handoff names the starting point as **yieldfabric-smart-contracts/protocol-v1**. Record the revision actually tested. Preserve the reference route and all existing contracts.[^work]

#### Three comparisons in order

**1. Recover the reference.** Run Rm untouched. Recompute only its variable pool spread through the survival expression in §14. At the same observable state, use a funding operator proportional to the identity on unresolved intent. Compare amounts and decisions at the integer boundary. Repeat for Dm’s bare curve with its own utilisation definition.

**2. Compute a shadow quote.** For each eligible standard signed invoice, freeze the actual series, expiry, observable risk grade and existing locks. Price the same application twice, without letting the shadow quote change any balance. Log the raw reservation rates, actual available financing terms, displacement by source, losses, quote and every binding constraint. Use the same external base for the comparison.

**3. Allow feedback in a separate experiment.** Give the supplier the candidate quote and the same outside options. Re-evaluate acceptance, allocation and later opportunities. Match exogenous events by actor, date and event identifier. Run the same rule in calm, normal and severe markets. Keep trigger and insurance changes in separate arms.

#### What the contract can actually pay

An existing senior series earns its contracted terms. Use the calculated senior requirement as a comparison for new issuance or as a participation test. If actual terms cost more, fund at the actual cost or decline. The pool receives the residual after senior, margin and stake credits. Test the realised residual against its target.

The handoff fixes invoice amounts at funding. Respect the eligibility order, dated default and recovery rules, exit queue, maturity extension, parameter bounds and oracle delays. Count only locked resources. Preserve the exclusions on new buyer collateral, trapped supplier cash and a standing reserve. A shadow calculation has no authority to change a signed term.

#### A common benchmark check

With the discount factor anchored to 4% and the pilot re-solved, the same standard package costs the supplier 6.4085% before floors, versus 5.9698% with the model’s 3.603% base. Both give 8.4957% under the three illustrative floors. Here the binding capital terms absorb the change in the reference. These are shadow quotes, not a reproduction of Rm.

### 19. Implementing a quote without double counting

Start with the standard class and the common 45-day maturity. For a target physical net return $h_j$, turn the target into gross income in the same units as §10. For a positive expected paying fraction,

$$r_j^{\mathrm{floor}}=\frac{h_j+\mathbb E[\ell_j]/(x_jT)}{\mathbb E[Y_j]},\qquad r_j^*=\max(r_j,r_j^{\mathrm{floor}}).$$

Use a gross floor directly for a gross commitment. This formula assumes the return target applies to the deployed balance over this term. Paid-in note capital, idle pool balances and revolving facilities need a dated ledger. One cannot replace a return on the facility with the drawn rate.[^liquidity]

#### Margin and stake replenishment

For the illustrated standard book, write $c^*=\sum_j w_jr_j^*$. Let $l_F$ be the annual amount credited to stake per dollar of discount base and $g$ the raw originator margin. The research convention allocates the priced loss to replenishment and the rest of the stake income to margin,

$$l_F=\frac{\mathcal P[\ell_F]}{A T\mathcal P[Y](1+c^*T)},\qquad \phi g=\frac{k r_F^*}{1+c^*T}-l_F.$$

Then $B_0 T(\phi g+l_F)=A T k r_F^*$. Pool and senior compensation already include their own loss allowances. Reapplying the old credit charge, tail loading or scarcity spread on top would count a component twice. Keep separate ledgers for any newly proposed risk constraint.

#### From a book to the next invoice

The pilot quotes a whole book. In a live book, revalue existing obligations and recoveries with and without the application under the same shocks. Use the change in each layer’s discounted loss, including changes elsewhere in the book. Preserve the actual balance already locked. Where an input depends on the new advance, solve $A=B_0/(1+c^*(A)T)$ subject to the authorised discrete checks.

Reject infeasible terms in the experiment. Never clip a rate and call the balance funded. Extend to attested, secured and strong classes only after reproducing their own discount bases, recourse, slices and fee multipliers.

#### What the thesis model hands to the quote

*Added in revision.* A quote may use only quantities that exist when it is made. The table lists what the model of this chapter needs at that date and where each number comes from. Nothing in it requires a future outcome, a realised multiplier or an unobserved state of mind.

| Quantity at the quote date | Source | Used in |
|---|---|---|
| Benchmark $b$ and term $T$ | Oracle and the invoice | Anchored $D=1/(1+bT)$, §5 |
| Relative state weights $m_\omega/D$ | Fixed preference inputs $\eta,\sigma$ of §5. They are a model choice and are versioned with the code. | $\mathcal P[Y]$, $\mathcal P[L]$, $\mathcal P[\ell_j]$ |
| Grade default probability, correlation and recovery | The risk grade observed at the quote and the calibration in force | Loss law of Appendix B |
| Attachment points $k$, $q$ and locked balances | Ledger | Loss intervals of §9 |
| Free balances by source and the eligible order menu | Ledger and the application queue at the quote | LP of §13 and $\lambda_j$ of §6 |
| Escrow yield $e$ on posted stake | Contract term | Idle-stake term of §11A |
| Authorised senior terms and any participation floors | Note terms and policy | §19 |
| Signature and exploration probabilities $(\sigma,\pi)$ for a pilot | Estimated only from negotiations completed before the quote. Until such an estimate exists, set the funding operator proportional to the identity on intent, as §18 prescribes. | §§4A, 8 |

Three quantities must never be passed. The annual safe rate of §§5C–5F belongs to a different economy and a different horizon. The capacity value $\psi$ of that economy is a scarcity value and has no contractual meaning. The second-difference measure of §17 is a property of a policy over many paths, with no value at a single date.

### 20. Acceptance tests for both implementations

These checkpoints use the fixed standard package in §12. Rates in the accompanying fixtures are annual decimals. Keep full precision until the final conversion. The original integer reference is authoritative for ordering and rounding.

| Test | Required result or diagnostic |
|---|---|
| State and split | Positive semidefinite state, unit trace. Pilot proceeds equal loan plus total residual in every state. |
| Central price weights | $D=0.995577616$. Priced paying fraction 0.991707554. Physical paying fraction 0.996251797. |
| Stake charge | Priced principal loss USD 1,547.24. Gross 18.484601%. Expected net 6.260304%. |
| Central quote | Quote 5.929554%. Supplier 5.969824%. Reconcile all cash to §12 before rounding. |
| Alternative floors | With 10% stake net, 8% pool net and 5.2% drawn gross, first-window supplier cost 8.495678%. |
| Invariance | With identical inputs as in §11, change only the loss split. Aggregate compensation must agree. With no competing uses, isolated intent cannot move the signed rate. |
| Rate limits | Rm’s variable component is 4%, 9% and 14% at 80%, 87.5% and 95% utilisation. Dm at 80% gives 1.389669%. |
| Failure paths | Reject insufficient available cash, a missing term, an infeasible root or a nonpositive paying base with positive required income. Zero debt has no yield. |

#### Checks added in revision

Each row is a test in the Rust workspace.

| Test | Required result |
|---|---|
| Order blindness of §4 | $p_{\mathrm{explore}}(a_1,a_2,h)=p_{\mathrm{explore}}(a_2,a_1,h)$ on random draws. The odd response equals $h\sin a_1\sin a_2$. |
| Instrument of §4A | The Bloch update equals the explicit Kraus operators. The sharp closed form holds for all six orders. The QQ statistic vanishes for sharp terms and not otherwise. |
| Two-date economy | `annual_base.csv` reproduced: investment to $10^{-11}$, rates to $10^{-12}$. $(1+r_f)(1+\psi)=\mathbb E^q[R_m]$ in every scenario. An elastic outside curve pins the rate. At the planner's optimum the priced marginal product and the probability term sum to zero. |
| Matched probabilities | A classical rule with the same $(\sigma,\pi)$ reproduces every output of §5F exactly. |
| Many-date economy | With no agreements and no storage the safe rate is $e^{0.02}-1$ at every date. On a fixed curve the state prices are discounted probabilities. A simulation is identical for a given seed, whatever the number of threads. |
| Attachment points | With capacity charges frozen, the aggregate is 5.466144387% for pool shares from 5% to 95%. |
| Idle stake | The idle-stake term is 36.170 basis points at a 10% stake. With the stake earning $r_0$ and no capacity charge, the aggregate is 4.883158% for stakes from 6% to 20%. |

#### The senior constraint has to be stated in time

Four defaults among twelve equal exposures put USD 333,333.33 of principal at risk. A 10% stake and 20% pool absorb USD 300,000. Senior suffers a **USD 33,333.33** shortfall before recovery. A 60% recovery reduces the ultimate total loss to USD 133,333.33. The senior impairment is then fully restored.

Either 14% stake or 24% pool covers four such defaults under the isolated assumptions. Five still breach 34% protection. If senior must never be impaired, reject any structure with a reachable uncovered state. A finite simulation cannot certify an absolute guarantee. An eight-week insurance receivable cannot settle a loss today.

### 21. What would justify adopting the model?

**For the thesis, the result worth preserving is the separation between creating an opportunity, funding it and owning the result.** A society can gain from financing exploration even when it cannot identify the winning project in advance. That proposition requires a positive net value from later choices after paying for failed trials and displaced alternatives. It is not guaranteed by the number of choices.

The next experiment should extend the two-date economy of §5C to one dynamic environment for consumption, saving, project formation, capital supply and settlement. First fix the reference curve and estimate the other terms. Then let households choose saving and clear funding markets. Compare the implied consumption-based reference rate with the supplied one. The 45-day model remains a partial equilibrium with an assumed consumption process. In §5C the household chooses consumption and investment, while the opportunity set is specified externally. §5F is a first version of this experiment. Its opportunity set is generated by past agreements, and it is solved in both ways.

**For the protocol, the decision depends on the parties who bear the consequences.** Evaluate the following outcomes on held-out markets and complete runoff, with paired uncertainty intervals. Freeze decision thresholds before seeing the holdout results.

| Party | What must be measured |
|---|---|
| Supplier and buyer | All-source cost, unmet eligible need, arrears, unique failures and time to settlement. |
| Originator | Net return on time-weighted locked stake, drawdown, replenishment and the worst book. |
| Pool | Return on paid-in funds, idle drag, losses, cash refusals and exit delays. |
| Senior | Peak write-down, final loss, coverage through maturity, extension and return on paid-in cash. |
| Network | Delivered surplus net of real costs, new feasible work, displaced orders and shock response. |

Return one shared reconciliation showing where every incremental dollar came from and who received it. If a simpler matched model predicts equally well, retain it as an implementation benchmark. If a higher price buys no measured protection, access or service, the proposed change has no demonstrated case.

A machine once considered impossible can become an ordinary invoice. A useful theory should follow it all the way from the first conversation to the last payment, and should know when the conversation has ceased to matter.

### A. Reproducing the 45-day decision

Use ACT/365 for the diagnostic. In the companion code internal money is in USD thousands. The test fixtures convert money to USD. Initial free resources in thousands are $(340,100,380,1750)$ for risk, pilot credit, pool and senior. Lock $(180,20,200,800)$, with 180 split between 80 in shares and 100 in posted stake.

**Channels.** On a chain of four people with adjacent links, take $A_j=\cos(\theta_j)Z+\sin(\theta_j)X$ for Pauli matrices $Z,X$, with angles 0, 1.12, 2.22 and 3.34. Let the transmission quality of an edge be $0.60+0.40\|[A_i,A_j]\|_F^2/8$. Choose the path with the highest product for pairs 02 and 13. Both qualities initially equal 0.848021377. A breakthrough adds both direct links. This is an effective channel for the example, with a flagged loss of transmission.

**Outcomes.** Use the standard normal factor $z$ from §5. The conditional probability of a weak economy is $\Phi_N(-z)$, where $\Phi_N$ denotes the normal CDF. Select a design as in §4. Conditional probabilities for the three pilot receipts are

| Action and economy | USD 10k | USD 107k | USD 145k |
|---|---:|---:|---:|
| Execute, strong | 0.006 | 0.924 | 0.070 |
| Execute, weak | 0.017 | 0.958 | 0.025 |
| Explore, strong | 0.011 | 0.729 | 0.260 |
| Explore, weak | 0.026 | 0.834 | 0.140 |

**Alternative orders.** Corresponding demand caps for $(v,b)$ in §13 are $(65,430)$, $(120,775)$ and $(265,1575)$. Multiply both by 0.75 if weak and 1.12 otherwise. The diagnostic assumes the relevant signals arrive in time to use uncommitted resources. If they arrive later, impose a common allocation before the signal. Perfect foresight would overvalue spare capacity.

Use the same state weights for the project valuation and the conditional opportunity loss. In the worked pilot the required debt payment implies $a_2=0.197605$. The venture, signed book and hypothetical competing orders are three different objects. Only the first two settle.

### B. Credit states, timing and the next simulation

Take twelve equal buyers. Convert the annual default probability $p_a=0.03$ to $p_T=1-(1-p_a)^T$. Given the common factor $z$ with latent correlation $\chi=0.15$, use the conditional default probability

$$p(z)=\Phi_N\!\left(\frac{\Phi_N^{-1}(p_T)-\sqrt{\chi}\,z}{\sqrt{1-\chi}}\right).$$

Conditional on $z$, the count $n$ is binomial with twelve trials. The simplified book pays income on $Y=1-n/12$. Its provisional principal loss is $An/12$ and its final loss is 40% of that amount. Sum exactly across counts and integrate across $z$. The reference checks 96 against 192 Gaussian quadrature nodes. It prices end-of-window losses and measures provisional impairment separately.

#### Dated claims in the original protocol

For a real facility, collect principal, interest, sweeps, margin, replenishment, insurance, late payments, recoveries and fees on their actual dates. Split net receipts into a rate-independent component $U_{jt}$ and income per unit rate $B_{jt}$. If this split is linear and the state law is fixed, the participation condition becomes

$$r_j=\frac{x_j+C_{\mathrm{lock},j}-\sum_t\mathcal P_t[U_{jt}]}{\sum_t\mathcal P_t[B_{jt}]}.$$

Here $x_j$ is the initial outlay. Later calls enter $U$ as negatives. Compute displacement once on the dated path of capital unavailable, including the effect of release dates. If the waterfall or term depends on the rate, solve the full cash-flow equation and verify participation after rounding.

For the eight-window diagnostic all paths start in the 3% grade. The next annual grade is 6% with probability 10% from the low grade and 50% from the high grade, otherwise 3%. The observable risk balance is rounded down to a USD 10,000 grid, capped at USD 500,000 for quoting. Actual capital remains unrounded. Rejected packages create no proof.

The protocol experiment must replace these renewals with the actual note manager, pool queue, exposure limits, default timing and signed versus attested recourse. A synthetic terminal-loss check does not certify that implementation.

### C. Reproducing the Rust results

*Added in revision.* Every number introduced in §§4A, 5E, 5F, 11A and 16A comes from the `yieldfabric-thesis-sim-rust` workspace. Four crates were added for this chapter. None of them changes the crates that verify Part II.

| Crate | Contents |
|---|---|
| `yfm-num` | Compensated sums, Gauss–Legendre nodes, root finding, the normal distribution, and a counter-addressed random stream. |
| `yfm-econ` | The intent instrument of §4A, the two-date economy of §§5C–5E, the many-date economy of §5F and the forecasting contest of §16A. |
| `yfm-pricing` | The 45-day pricing engine of §§5–15 and Appendices A–B: the unified quote, the layered loss operator, the protocol vectors, the revolving experiment and the conservation law of §11A. |
| `yfm-venture` | The three-year venture experiment of §16, and its rerun under the pricing operator. |

Build once, then run each binary from the workspace root. Outputs go to `results/ii14/`.

```sh
cargo build --release -p yfm-econ -p yfm-pricing -p yfm-venture
cargo test  --release -p yfm-num -p yfm-econ -p yfm-pricing -p yfm-venture
```

| Command | Reproduces | Seed |
|---|---|---|
| `econ_two_date results/ii14/econ` | §§5C–5E: the annual table, the storage table and the leverage table | none (deterministic) |
| `econ_orders results/ii14/econ` | §4A: signature and exploration for the six orders | none |
| `econ_many_date results/ii14/econ 200000` | §5F: every arm, the path of the economy, the dispersion table | 20261213 |
| `econ_unseen results/ii14/econ 96 20000` | §16A: the paired comparison on 96 drawn economies | `0x5eed_2026_1213` |
| `econ_contest results/ii14/econ 120 14` | §16A: the forecasting contest and the power of the two order tests | `0xc0de_2026_1213` |
| `pricing_unified`, `pricing_layers`, `pricing_protocol` | §§8–15, 19–20 and Appendix A: quotes, layers and the protocol vectors | none |
| `pricing_rolling 16384` | §16: the revolving experiment | 58752 |
| `pricing_conservation` | §11A: attachment points, idle stake and escrow | none |
| `pricing_compare <handoff folder>` | The cell-by-cell comparison with the Python reference | 58752 |
| `venture_experiment`, `venture_extension`, `venture_analyse` | §16: the venture experiment and its equity-limit follow-up | as in the reference |
| `venture_kernel` | §16A: the venture experiment under the pricing operator | as in the reference |
| `venture_compare <reference results>` | The cell-by-cell comparison with the C++ reference | none |

Three points about reproducibility.

- **Random streams.** Each simulated path draws from its own stream, addressed by the seed and the path number. A result therefore does not depend on the number of threads. The many-date simulation sums fixed blocks of 512 paths in order and is identical bit for bit on repeated runs.
- **What cannot be reproduced.** NumPy's random stream is not available in Rust. The revolving experiment is therefore an independent sample of the same distribution, and is compared with the reference statistically. All other reference tables are deterministic and are compared cell by cell.
- **Tolerances.** The deterministic comparisons allow $10^{-8}$ relative or $10^{-9}$ absolute. The largest deviation found is at the reference's own printed precision, about $10^{-12}$.

### D. Units

| Quantity | Symbol | Unit |
|---|---|---|
| Conversational time | $u$ | Pure number. $H_{\mathrm{int}}$ and $B_j^\dagger B_j$ are per unit of $u$. |
| Rotation angles and frame angles | $a_1,a_2,\varphi_j$ | Radians |
| Retention, sharpness, channel quality | $h,\kappa_j,Q$ | Pure numbers in $[0,1]$ |
| Signature, exploration and outcome probabilities | $\sigma,\pi,p_\omega$ | Probabilities |
| State weight | $m_\omega$ | Present dollars per dollar delivered in state $\omega$ |
| Price of a certain dollar | $D$ | Present dollars per future dollar |
| Term | $T$ | Years, ACT/365 |
| Reference, layer, aggregate and quoted rates | $r_0,r_j,c,r_{\mathrm{quote}}$ | Per year, simple |
| Opportunity price | $\lambda_j$ | Present dollars per dollar-year of resource $j$ |
| Capacity value | $\psi$ | Present goods per unit of capacity per period |
| Lock cost | $C_{\mathrm{lock}}$ | Present dollars |
| Output coefficient | $R_\omega$, $X_\omega$ | Goods at the later date per good committed |
| Curvatures | $\kappa$ of §5C, $\kappa_s$ of §5E | Per good. They multiply a squared quantity of goods. |
| Return of the established technology | $\rho_s$ | Per period |
| Welfare gain in §5F | | Fraction of consumption at every date, in basis points |
| Forecast loss in §16A | | Nats per negotiation |

The sharpness $\kappa_j$ of §4A, the cost curvature $\kappa$ of §5C and the complementarity $\kappa_{ij}$ of §II.11.3 are three different quantities. The retention $h$ of §4 is unrelated to the target return $h_j$ of §19.

### E. Assumptions and the status of each result

#### Identifying assumptions

1. **One valuation for all funders.** Every layer is priced with the same state weights. §11 and §11A fail between investors who value states differently.
2. **Exclusion.** The terms and their sequence affect cash flows only through signature and through the choice between executing and exploring. They do not alter the outcome rows of Appendix A.
3. **Stable frames.** Each term has a frame and a sharpness that do not depend on which other terms are on the table or on their order. Without this the instrument has no cross-order content.
4. **Retention belongs to the channel.** The loss of coherence between terms depends on the parties' channel, $h=0.8Q_V$, and not on the term.
5. **Technology is independent of finance.** The outcome rows, the payoffs and the curvature are the same under every financing rule.
6. **Capabilities come from explored breakthroughs** and open a fixed amount of delivery work per date.
7. **A representative household** with power utility and a common shock that is independent across dates.
8. **One pooled risk capacity** with locks of known length.
9. **Break-even claim by claim**, the convention of §8. A common owner could move surplus between claims.
10. **Signals arrive in time** for uncommitted resources to respond, as in Appendix A.

#### Classification

| Result | Status |
|---|---|
| §4 formula, Lemma 1, identification of $h$ by the odd response, equivalence with a classical filter | Identity |
| §4A sharp closed form, QQ equality for projections, Lemma 2 | Identity |
| §5E: $r_f=\rho_s-\kappa_ss$, $(1+r_f)(1+\psi)=\mathbb E^q[R_m]$, first-order condition with $p'_\omega$ | Identity |
| §6: $\lambda$ as the average multiplier; §7: debt plus equity equals proceeds | Identity |
| §11 conservation and §11A escrow formula; §12 quote algebra; §15 partial trace | Identity |
| Value convex in payoff coefficients on a fixed curve (§5F) | Identity |
| Every number in §§5D–5F, 8, 12–13, 15, 16 and 16A | Simulated from stated synthetic inputs, reproduced in Rust |
| Any statement about how real parties negotiate, explore or repay | No empirical result in this chapter |
| Sign and size of the response of exploration to debt | Unresolved. The largest lever on the safe rate in §5E. |
| Whether an instrument forecasts real negotiations better than a classical model with history | Unresolved. §16A shows the answer depends on which world generated the data. |
| Curvature of the alternative uses of saving, and the share of activity these projects represent | Unresolved. Together they decide whether any rate effect is visible. |
| Non-inferiority against the protocol's contract engine | Unresolved. Not attempted here. |
| Yield on posted stake | A protocol decision, worth about 35 basis points of supplier cost (§11A). |

[^sofr]: Federal Reserve Bank of New York, [“Secured Overnight Financing Rate,”](https://www.newyorkfed.org/markets/reference-rates/sofr) definition and calculation of the secured transaction benchmark.

[^fed]: Board of Governors of the Federal Reserve System, [“Policy Rules and How Policymakers Use Them,”](https://www.federalreserve.gov/monetarypolicy/policy-rules-and-how-policymakers-use-them.htm) table of illustrative rules. The example is a policy benchmark, not a binding formula.

[^hlw]: Federal Reserve Bank of New York, [“Measuring the Natural Rate of Interest.”](https://www.newyorkfed.org/research/policy/rstar) Claus Brand, Noëmie Lisack and Falk Mazelis, [“Natural Rate Estimates for the Euro Area,”](https://www.ecb.europa.eu/press/economic-bulletin/focus/2025/html/ecb.ebbox202501_08~3be5a005f9.en.html) ECB Economic Bulletin 1 (2025), charts A–C.

[^growth]: John C. Williams, [“R-Star: A Global Perspective,”](https://www.newyorkfed.org/newsevents/speeches/2024/wil240703) 3 July 2024, section on the global supply and demand for savings.

[^schump]: Po-yang Yu and Ching-chong Lai, [“Endogenous Innovation Scale and Patent Policy in a Monetary Schumpeterian Growth Model,”](https://www.cambridge.org/core/journals/macroeconomic-dynamics/article/endogenous-innovation-scale-and-patent-policy-in-a-monetary-schumpeterian-growth-model/5473582887203BDB376858704F88413D) Macroeconomic Dynamics 29, e26, introduction and model of R&D decisions.

[^imf]: Giovanni Melina and Stefania Villa, [“From Servers to Rates: AI, ICT Capital, and the Natural Rate,”](https://www.imf.org/-/media/files/publications/wp/2025/english/wpiea2025224-source-pdf.pdf) IMF Working Paper 25/224 (2025), abstract and scenario analysis.

[^boe]: Aydan Dogan and Ozgen Ozturk, [“Innovation, Financial Frictions, and Persistent Effects of Monetary Policy,”](https://www.bankofengland.co.uk/working-paper/2026/innovation-financial-frictions-and-persistent-effects-of-monetary-policy) Bank of England Staff Working Paper 1205 (2026), abstract.

[^base]: New numerical exercise for this draft. The companion base_rate.py solves the first-order condition by bisection, checks the boundaries and compares each optimum with a 501-point grid. See annual_base.csv for unrounded results. The Rust port in `yfm-econ` reproduces that file to twelve decimal places.

[^thesis]: Arturo Rodriguez, [The Alignment Economy and Human Quantum Diversity](https://github.com/yieldfabric/yieldfabric-thesis/tree/d7677dfa4a3e2f1d4689f0b154561d1515339f23), version 1.0.2026, §§I.1, I.7–I.8 and III.1–III.4.

[^sequence]: YieldFabric working papers, proposed §§II.10–II.13, on antifragility, new agreements, revision before commitment and the dynamics of intent. These drafts are separate from the published thesis snapshot.

[^part2]: Rodriguez, [The Alignment Economy, Part II](https://github.com/yieldfabric/yieldfabric-thesis/blob/d7677dfa4a3e2f1d4689f0b154561d1515339f23/PART_II.md), §§II.3–II.5, II.8 and II.9. The monetary extension and numerical channel are hypotheses introduced in this research.

[^lindblad]: G. Lindblad, [“On the Generators of Quantum Dynamical Semigroups,”](https://doi.org/10.1007/BF01608499) Communications in Mathematical Physics 48 (1976), 119–130. This is the mathematical precedent for the open-system form.

[^watrous]: John Watrous, [The Theory of Quantum Information](https://cs.uwaterloo.ca/~watrous/TQI/TQI.pdf) (Cambridge University Press, 2018), §§2.2–2.3. Here the instrument has one operator per recorded outcome.

[^cochrane]: John H. Cochrane, [Asset Pricing](https://peeps.unet.brandeis.edu/~yanzp/Study%20Notes/Asset%20Pricing_Cochrane.pdf), rev. ed. (Princeton University Press, 2005), chap. 1, §§1.1–1.3.

[^staum]: Jeremy Staum, [“Systemic Risk Components and Deposit Insurance Premia,”](https://www.fdic.gov/analysis/cfr/working-papers/2011/2011-03.pdf) FDIC Working Paper 2011-03, 9–11. The radial allocation here fixes the conditional opportunity law during the comparison.

[^merton]: Robert C. Merton, [“On the Pricing of Corporate Debt,”](https://doi.org/10.1111/j.1540-6261.1974.tb03058.x) Journal of Finance 29, no. 2 (1974), 449–470, esp. eqs. 10–13. The payoff split is classical. Here proposed terms may alter the distribution itself.

[^bis]: Adonis Antoniades and Nikola Tarashev, [“Securitisations: Tranching Concentrates Uncertainty,”](https://www.bis.org/publications/securitisations-tranching-concentrates-uncertainty) BIS Quarterly Review (December 2014), discussion of attachment and detachment points.

[^note8]: YieldFabric, “What Does a Commitment Cost?”, Research Note 08, 1–4. The underlying conditional results are in unified.csv, central case with debt equal to 20 in USD thousands.

[^handoff]: “Simulating a Mechanical Supplier-Finance Network,” protocol research handoff, 13 December 2026, §2, especially the specification references to §§7–10. The original implementation remains the authority.

[^note7]: YieldFabric, “When Should Intent Affect the Rate?”, Research Note 07, 2–4. The counterfactual demand distributions recover just the named variable components.

[^runs]: YieldFabric, Research Note 08, 5–8. Companion data include roll_means.csv, primary.csv, paired.csv and followup_pairs.csv. Intervals refer to independent cohorts conditional on the specified model.

[^bounds]: YieldFabric, Research Note 07, 4 and final comparison. The independent normal-market simulation gave 11.85% cost and 33.91% unmet need. The handoff, §4, reported 8.2–8.3% and 2.4% respectively.

[^taleb]: Nassim N. Taleb and Raphaël Douady, [“Mathematical Definition, Mapping, and Detection of (Anti)Fragility,”](https://arxiv.org/abs/1208.1189) §§1–2. The finite symmetric test is the adaptation used in working §II.10.

[^work]: Protocol research handoff, §§3, 5, 6 and 8. Read spec/CONTRACT_SPEC.md, spec/params.v1.json, ref/protocol.js and reports/experiments/HAMILTONIAN.md before integrating the experimental quote.

[^liquidity]: Financial Stability Institute, [“Liquidity Transfer Pricing: A Guide to Better Practice,”](https://www.bis.org/publications/fsi-paper-10-liquidity-transfer-pricing-guide-better-practice) FSI Occasional Papers 10 (2011), executive summary on marginal cost and maturity matching.
