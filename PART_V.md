# Part V — Financing discovery

*How networks learn and auction liquidity*

**Status.** Part V of the thesis, from the consolidated edition *Financing the alignment economy* (14 December 2026). Read the [foundations](PARTS_IV_VI.md) first; [Part IV](PART_IV.md) comes before it and [Part VI](PART_VI.md) follows. The text is the author's, converted from its LaTeX source without rewording. Passages marked *Added in consolidation* are not part of the edition. Every number is synthetic. 88 statements of this Part, most of them printed figures, were recomputed in Rust by the crate `yfm-finance` and agree with the text; see [Reproducing in Rust](PARTS_IV_VI.md#reproducing-in-rust).

---

A buyer wants reliable delivery. A carrier wants to fill an empty truck on the return trip. Neither arrived with a plan to run a shared packaging service. If they invent one together, where should the money for the first experiment come from?

Part IV priced the flexibility to pursue an agreement once it arises. Here, spending on a conversation or a trial can change the set of agreements the parties will be able to make. That gives the network two decisions. It must allocate scarce liquidity among current claims and decide how much freedom to preserve for activities nobody has yet proposed.

### What the calculations show

In a two-stage experiment, a new goal can be valuable even if the pilot that creates it disappoints. A network can gain from increased dispersion when it can act on timely information and develop a complementary use. Keeping the search policy designed for calm conditions reverses that finding.

In a separate five-request market, changing the allocation rule funds two more invoices. One can be added while improving all three existing supplier quotes. The other requires at least one of those suppliers to pay more under the tested terms.

| Full synthetic book | Funded | Above limits | Above alternatives |
|:--|--:|--:|--:|
| Common clearing rates | 3 | USD 763.04 | USD 1,548.00 |
| Protect supplier quotes | 4 | USD 748.01 | USD 1,779.01 |
| Maximum with fixed pairs | 5 | USD 681.26 | USD 1,958.30 |

These are two measures of combined gains over 45 days. A clock and sealed offers give the same matches under equivalent instructions. What the network chooses to protect determines which allocation it prefers.

### How to read this chapter

Sections 1–8 develop the theory and its link to the real rate. Sections 9–14 test a market that procures capital. Sections 15–17 reverse the direction and sell scarce lending capacity, then use the proceeds to fund discovery. Section [V.18](PART_V.md#v18-what-to-test-in-yieldfabric) sets out the tests. [Verification notes](PARTS_IV_VI.md#how-the-calculations-were-checked) follow the synthesis.

> The comparison holds provider readiness, credit assumptions and the underlying offers fixed. The same clock can support different allocation rules, and the same allocation rule can run without a clock.

## V.1 When a new goal has actually formed

Parts I and III of the YieldFabric thesis treat the economy as a means by which people make commitments together. A negotiation can change what the participants want to achieve. Part IV supplied a list of possible projects. Here the list of actionable projects becomes a state variable.

### An observable definition

Represent a goal by a beneficiary, a verifiable outcome, a deadline and the required signatories. Keep a separate record of methods. A cheaper truck for the same delivery changes a method. A promise to recover damaged packaging creates a different completion test. Record the pre-meeting goals of each party, using only the information they choose to provide.

Let $G_t$ contain registered goals, $K_t$ available capabilities and $U_t$ expressed unmet needs. A composition rule $\phi$ proposes an outcome from a need and a capability. For a meeting with record $h_t$, the candidate set is

$${\cal D}_t=\lbrace \phi(u,k,h_t):u\in U_t,\ k\in K_t,\ \phi\text{ defined}\rbrace \setminus G_t .$$

After a proposal is recorded, add its key to the register. A separate set $A_t$ contains goals with valid approval. Only approved and financed trials can add tested capabilities, so $K_{t+1}=K_t\cup\Psi(g,Y)$ after a trial of $g$ with result $Y$. Duplicates keep their provenance and receive no extra novelty credit.

### A concrete genealogy

| Event | Inputs now available | New completion test |
|:--|:--|:--|
| First meeting | Crate shortage and empty backhaul | Return a tagged crate within 48 hours. |
| Positive pilot | Verified reuse and other firms’ stock needs | Clear a shared crate shortage by day three. |
| Negative pilot | Verified breakage and wasted packaging | Recover damaged material by day three. |

The latter two proposals cannot be generated at the initial meeting because the required evidence is missing. A failed trial can therefore supply the input to a different agreement. The pilot may also generate no follow-on commitment at all.

> This is endogenous formation of an actionable menu within a specified grammar. The analyst supplies the vocabulary, composition rule and test technology. The experiment cannot establish what a person privately wanted, whether they had already imagined an idea, or how unrestricted human creativity works.

> *Added in consolidation.* [§II.6](PART_II.md#ii6-phase-structure) notes that the reference simulation represents new work as goals that are unknown when a structure is chosen, and does not model how a goal comes to exist. Part V models one step of that: a pilot and a second conversation can add an opportunity that was not on the list. The list of what can be added is still written down by the analyst. The earlier working papers [§II.11 and §II.12](PART_II_WORKING_EXTENSIONS.md) state the same questions more generally and without a worked case.

## V.2 What the Hamiltonian can contribute

A buyer may describe waste as a disposal cost. A carrier may see unused capacity. Before a specific proposal exists, can they come to see a common problem? We call this shared framing. The rule in [§V.1](PART_V.md#v1-when-a-new-goal-has-actually-formed) then determines which proposals become possible.

### What changes from the fixed menu

In [§IV.4](PART_IV.md#iv4-from-a-meeting-to-a-future-use-of-capital), a successful framing generated a proposal because a candidate was already specified. Here the group must first have an unmet need and a capability it can use. If no combination produces a distinct goal, a successful conversation can still improve an existing plan. It creates no new entry in the goal register.

For a compatible combination we use the same three-person state $\lvert 010\rangle$ and the same channel as in [§IV.3](PART_IV.md#iv3-two-roles-for-a-hamiltonian). The pair target is $\lvert \tau\rangle=(\lvert 01\rangle+\lvert 10\rangle)/\sqrt2$. With a fresh register for each contact and unit duration, the rotation angle is $\arcsin\sqrt p$. Direct contact can change the result even when all three links are present.

### From framing to an approved trial

For a compatible pair of inputs, set $q_\sigma=\operatorname{Tr}(P_{AB}\rho_\sigma)$ and conditional consent $\alpha=.8$. Then $z_\sigma=\alpha q_\sigma$. Keeping framing and consent separate lets an observer test which step failed. At $p=.60$ the three-person calculation gives

| Direct contact | Order | Framing $q$ | Approved $z$ |
|:--|:--|--:|--:|
| Absent | AM, MB | 17.42% | 13.94% |
| First | AB, AM, MB | 35.01% | 28.00% |
| Middle | AM, AB, MB | 45.48% | 36.38% |
| Last | AM, MB, AB | 66.97% | 53.57% |

For the last order $q_{\rm last}=p+(1-p)q_{\rm absent}$. A history model with the same conditional probabilities will give the same economic decisions. This identity supplies an observable restriction for matched sequences.

### A goal register alongside the state

Write $P$ for the lifted AB projector. For a compatible pair use $J_0=I-P$, $J_D=\sqrt{1-\alpha}\thinspace P$ and $J_A=\sqrt\alpha\thinspace P$. Attach the distinct records of absence, decline and signed approval by the update

$$\rho_\sigma\longmapsto\sum_{j\in\lbrace 0,D,A\rbrace } J_j\rho_\sigma J_j^\dagger\otimes\ket j\bra j .$$

The effects sum to $I$. The label governs the register update in [§V.1](PART_V.md#v1-when-a-new-goal-has-actually-formed). Without a compatible input no candidate can be registered.

> Following Part II, one may set $p=1-\exp(-D)$ at its reference strength with frame incompatibility $D=\log(2.5)$. This is a model choice. The generator implements the ordered channel. It supplies neither authorisation nor a welfare objective.

## V.3 The experiment and its timing

### First, decide whether to search

A team can keep doing its ordinary work, worth zero in incremental terms, or pay USD 3 per relationship to attempt one of the schedules in [§V.2](PART_V.md#v2-what-the-hamiltonian-can-contribute). The direct-last schedule therefore costs USD 9, even without an agreement. After approval it can spend USD 100 on a pilot. All dollar figures are incremental over the same cycle. Operating gains already deduct the value of ordinary work displaced by scaling.

### Second, learn what the trial revealed

The parent project has unknown quality $\theta\in\lbrace H,L\rbrace$ with equal prior probabilities. Scaling yields USD 400 or −USD 300 before a demand shock. The pilot reports $Y\in\lbrace +,-\rbrace$, correct with probability $.80$ for either type. Thus $\Pr(H\mid+) =.8$ and $\Pr(H\mid-)=.2$. The posterior means are

$$m_+=.8(400)+.2(-300)=260,\qquad m_-=-160.$$

The same report also creates a verified capability. It can open the corresponding second conversation in [§V.1](PART_V.md#v1-when-a-new-goal-has-actually-formed). That conversation costs USD 9 and uses a fresh direct-last group with approval probability $z=.53574036$. A signed follow-on goal has baseline operating value $c_+=230$ or $c_-=70$, depending on which capability exists. We assume those amounts are known after the pilot.

### Third, decide which activity to run

A shock $Z=\pm a$ has equally likely signs, independent of quality, pilot and consent. Its amplitude is known before search. After all search decisions a cue reports its sign with accuracy $r\in[.5,1]$. One team can scale the parent, pursue an approved follow-on or do neither. At maturity all outcomes settle.

| Use of the team | Actual operating value | Conditional mean |
|:--|--:|--:|
| Ordinary work | 0 | 0 |
| Parent project | $x_\theta+Z$ | $m_Y+s b$ |
| Follow-on project | $c_Y-Z$ | $c_Y-s b$ |

Here $x_H=400$, $x_L=-300$, $s=\pm1$ is the reported sign and $b=(2r-1)a$. The network suffers disruption $\kappa a^2$, with $\kappa=.0008$ per dollar, whether it participates or stays out. In the main case $r=1$.

> The countercyclical exposure is an explicit assumption. A packaging analogy does not establish a negative correlation. Section [V.7](PART_V.md#v7-which-kind-of-diversity-pays) changes that exposure. The amounts are designed to expose thresholds and have no market calibration.

## V.4 The value of creating another choice

### Backward induction

A network maximising expected dollars chooses the best conditional mean after seeing the cue. Let $B_y$ be expected operating value with the parent alone, and $C_y$ its counterpart when the second goal is also available. Write $[v]_+=\max(v,0)$.

```math
\begin{aligned}
B_y &= \tfrac12\sum_{s=\pm1}[m_y+s b]_+,\\
C_y &= \tfrac12\sum_{s=\pm1}\max(0,m_y+s b,c_y-s b),\\
F_y &= B_y+[z(C_y-B_y)-9]_+ .
\end{aligned}
```

The last line follows because a second meeting costs nine dollars before consent and adds $C_y-B_y$ only when approved. Its value depends on what the network could have done without it. Counting the full revenue of the new project would overstate the gain.

For initial meeting cost $f_\sigma$ the option value of exploration and the terminal net value are

$$\boxed{O(a)=\max\left(0,\ \max_\sigma\left\lbrace z_\sigma\left[\tfrac12(F_++F_-)-100\right]_+-f_\sigma\right\rbrace \right)},\qquad J(a)=O(a)-\kappa a^2 .$$

The inner positive part allows abandonment before the pilot. The outer one preserves the option to skip the first meeting. We assume sufficient cash for these choices until [§V.17](PART_V.md#v17-can-the-auction-pay-for-the-next-goal).

### Why a disappointing pilot can justify more work

At $a=0$ the parent is worth USD 260 after a positive report and is rejected after a negative one. The follow-on goal adds zero in the first case and USD 70 in the second. The network therefore searches again only after the disappointing result.

$$F_+=260,\quad F_-=70z-9=28.50,\quad O(0)=z\left[(260+28.50)/2-100\right]-9\simeq14.71 .$$

Without the second conversation, $O(0)=\text{USD }7.07$. Almost half the combined option value comes from what the pilot makes possible after its original purpose looks unattractive.

### The agent’s role

An agent can maintain the record of tests, find a compatible unmet need and compare incremental values. A suggested recombination enters the approved set only with the required signatures. Authority, evidence and funding are separate tests.

### Does the operator choice affect a real decision?

At zero shock with only the path through M, search is worth USD 0.17 above abstention. Removing off-diagonal terms between meetings in both stages lowers the framing probability on that path from 17.42% to 13.93%. The best decision becomes abstention. A classical model retaining enough history to match the original probabilities still reproduces the original choice.

> The direct-last route wins in the illustrated cases. Recompute every route when costs change. If an outside opportunity already appears in incremental operating value, deducting its cost again would bias the decision against exploration.

## V.5 Pricing learning and innovation

### Three kinds of value

With a settled menu and no shock, the prior mean of the parent is USD 50. A signal before scaling raises expected operating value to $\tfrac12[260]_++\tfrac12[-160]_+=\text{USD }130$. The information alone is worth USD 80 conditional on having the opportunity to run the experiment. This is an upper limit on what to pay for that signal alone.

The second conversation adds a separate possibility. At zero shock its expected value conditional on a trial is $\tfrac12(70z-9)=\text{USD }14.25$ after search cost. The initial framing and consent step scales both contributions by $z_\sigma$. Confusing these three stages inflates projected returns.

### How much did each research dollar buy?

For a policy $P$, define $S(P)$ as expected search and pilot outlay, including unsuccessful meetings. Compare the extra option value with the extra expected outlay over the best permitted alternative $P_0$,

$$\mathrm{ROI}_{\rm incremental}= \frac{O(P)-O(P_0)}{S(P)-S(P_0)} \quad\text{when }S(P)\gt S(P_0).$$

This ratio uses net gains after the additional costs. At $a=100$ the common USD 8 damage cancels. Each row allows the optimal first route or abstention.

| Experiment | Expected spend | Option value | Net per USD 1 |
|:--|--:|--:|--:|
| Parent only | USD 62.57 | USD 7.07 | USD 0.113 |
| Search only after a negative report | USD 64.98 | USD 16.86 | USD 0.259 |
| Search after either report | USD 67.40 | USD 26.65 | USD 0.395 |

Relative to the parent alone the full search policy adds USD 19.57 for USD 4.82 of extra expected spend. That unusually high ratio comes from the assumed payoffs and low price of a conversation. It is a sensitivity result. The expected net value after disruption is USD 18.65, and 69.96% of paths still lose money relative to abstaining in the same environment.

### Check the attribution

Reducing the pilot’s accuracy to 50% preserves the capability created by its report but removes information about the parent. At $a=100$, option value falls from USD 26.65 to USD 8.66. In calm conditions the network now skips the pilot.

> The table’s final column uses abstention as the reference. None of these ratios is an annualised return on invested assets. Search outlays exclude the separate capacity needed to bear operating losses.

## V.6 When disorder helps and when it hurts

### A finite test of antifragility

Compare two equally likely disturbances $+a,-a$ with the calm case at the same mean. Define $A(a)=J(a)-J(0)$, with a specified information set, mandate and timing of decisions. Positive $A$ means that the network benefits in expectation from that particular increase in dispersion after damage. It says nothing about every possible shock.

> **Figure V.1.** The shaded interval has positive $A$ under adaptive search. Curves are clipped at the lower edge for detail. With no timely information the operating policy cannot exploit the sign and the network bears the full damage. [Open the figure (PDF)](papers/financing/figures/shock.pdf).

### Deriving the interval

At a perfect cue the incremental operating values $\Delta_y=C_y-B_y$ reduce to

```math
\begin{aligned}
\Delta_+&=\begin{cases}0&a\le15,\\a-15&15\lt a\le260,\\(230+a)/2&a\gt 260,\end{cases}
&\Delta_-&=\begin{cases}70&a\le70,\\(70+a)/2&70\lt a\le160,\\115&a\gt 160.\end{cases}
\end{aligned}
```

For example, after a positive pilot the follow-on beats the parent in the adverse state if $230+a\gt 260-a$. The meeting becomes worth paying for at $a\gt 15+9/z=31.80$. Each interval gives a linear operating value minus quadratic damage. Substitution in [§V.4](PART_V.md#v4-the-value-of-creating-another-choice) gives $A(a)\gt 0$ for approximately $\text{USD }41.31\lt a\lt \text{USD }341.54$.

### What was decided before the shock?

At $a=100$ the optimised network gains USD 3.94 over its calm optimum. Committing in advance to seek both follow-ons in either environment yields a USD 6.35 gain from its own lower calm baseline. Keeping the calm outreach rule while still adapting production loses USD 5.85. It matters whether the organisation can prepare for a change in volatility.

> Symmetric dispersion holds gross project means fixed. The explicit damage term then lowers net resources. This finite comparison differs from a global convexity claim. In particular, even the optimal response loses for small shocks and sufficiently large ones.

> *Added in consolidation.* The definition is the one in [§II.10.1](PART_II_WORKING_EXTENSIONS.md#ii101-antifragility): greater dispersion of a disturbance, at a fixed mean, raises expected net value. §II.10 states it as a property a network may have. This section computes it for one decision tree and finds that it holds only on a finite interval of shock sizes, and only with a second conversation and an informative cue.

## V.7 Which kind of diversity pays?

### A new direction and a useful hedge

For a predeclared vector $v_g$ of project characteristics and the span $S$ of current activities, a possible measure of novelty is $\omega_g=\Vert (I-P_S)v_g\Vert ^2/\Vert v_g\Vert ^2$, with $P_S$ the orthogonal projection and $v_g\ne0$. It requires a fixed choice of units and features. A new outcome can share every financial risk of the activity it replaces. An opposite exposure can be valuable even though it lies in the same linear span.

Keep each follow-on’s expected payoff and variation fixed. Change how its sign relates to the parent. For the independent case use a second independent sign and reveal both. At $a=100$ the results are

| Exposure | Option value | After damage | Change from calm |
|:--|--:|--:|--:|
| Same sign | USD 16.86 | USD 8.86 | −USD 5.85 |
| Independent | USD 20.55 | USD 12.55 | −USD 2.16 |
| Opposite sign | USD 26.65 | USD 18.65 | +USD 3.94 |

### Information, ownership and the chosen objective

Replace $a$ with $(2r-1)a$ in the option terms, leaving damage unchanged. At $a=100$ a positive effect requires accuracy above 90.85% in the opposite-sign case. At 75% the network loses USD 5.39 versus calm. Under log utility with USD 1,000 initial wealth, enumerate actual wealth in every leaf and choose by conditional expected log utility. The certainty-equivalent change is +USD 4.22. The calm optimiser abstains in this case.

If a sponsor bears all research expenses and receives half of the follow-on cash flows, it pays for a second meeting only after a negative trial. Its own net value is USD 2.76. Counting the remaining cash flows to other beneficiaries, the network obtains USD 8.86 instead of USD 18.65. A sponsor expecting less upside can rationally leave a useful goal unexplored.

### Did the network become permanently better?

Suppose signed options persist for one further calm use at the same posterior without a new search or further information. Both the calm and adaptive policies add $\tfrac12 z^2(70)=\text{USD }10.05$ from the follow-on relative to the parent menu. The additional positive-report option is never exercised in calm conditions. The stress advantage does not persist in this test.

> Log certainty equivalents use $W_0[\exp(\mathbb{E}\log(1+X/W_0))-1]$ for net payoff $X$. The future reuse diagnostic is excluded from the original objective. It isolates the difference between learning something valuable and obtaining a lasting advantage from a shock.

## V.8 Returning to the endogenous real rate

### An experiment in the Part IV economy

Take 100 goods at each of two dates, $T=45/365$, and three independent ordinary approvals $N\sim\mathrm{Binomial}(3,z)$ independent of the research trial. Assign a scale $\xi=.001$ real goods per illustrative dollar. The saver chooses a research mandate, productive investment $K\in[0,.5]$ and a flexible reserve $L\in[0,.30]$ for ordinary opportunities.

The mandate can abstain, fund the parent only, or authorise follow-on search after a negative, a positive or either signal. Use direct last and commit the team to the dollar operating rule of [§V.4](PART_V.md#v4-the-value-of-creating-another-choice). Reserve the maximum search and pilot spend $B=0,109,118$ respectively. Write $X$ for the actual research outcome net of costs and disruption, including failed approvals. With $D=\xi B$ set aside today,

```math
\begin{aligned}
c_0 &=100-K-L-D,\\
c_1 &=100+1.02K-.025K^2+L+.012\min(L,.10N)+D+\xi X .
\end{aligned}
```

The return of $D$ plus net $X$ releases only the unspent amount and realised operating output. Compare a free deferral benchmark with $D=0$ and unchanged net payments. Both assume operating losses can be borne from other wealth.

### The price of a sure transfer

Maximise $\log c_0+\mathbb{E}\log c_1$ at each mandate, then compare values. Write $R=1/\mathbb{E}[c_0/c_1]$ and tilt event probabilities by $R c_0/c_1$ to obtain $Q$. At an interior solution,

$$1+r^{\ast}T=R=1.02-.05K,\qquad Q(.10N\gt L)\le (R-1)/.012\le Q(.10N\ge L).$$

These follow by differentiating with respect to $K$ and taking both one-sided derivatives in $L$. At a boundary use only feasible directions. At $a=100$ the results are

| Financing assumption | $K$ | $L$ | Annual real rate |
|:--|--:|--:|--:|
| Research unavailable | .25727 | .10 | 5.7886% |
| Optimise, pay expenses at settlement | .25350 | .10 | 5.9413% |
| Optimise, reserve expenses up front | .21963 | .10 | 7.3149% |

Both optimised cases seek either follow-on. Moving the cash requirement forward changes the rate by 137.36 bp with the same research response. A superior opportunity and a more expensive way to finance it can both raise the rate.

> At $a=100$, even without research, damage costs .008 goods. Removing both shock and trial recovers 5.8349%. Reducing $\xi$ tenfold gives a prefunded rate of 5.9830% at $a=100$. These are scale-sensitive real shadow prices. The auction uses assumed outside yields as inputs to its own synthetic order book.

> *Added in consolidation.* [§II.15](PART_II_NATURAL_RATE.md) studies the real rate in a different economy: many dates, growth, and a planner. The two agree on the point they share. How the research is paid for moves the rate far more than the research itself: 5.9413% a year when it is paid at settlement, 7.3149% when the budget is set aside in advance, with the same trial and the same payoffs.

## V.9 Which side of liquidity is on the clock?

A Dutch auction starts with a price too high to attract a buyer and lowers it until someone accepts. In finance the direction depends on what is being sold. Before programming a clock we must identify who already controls the cash.

### A network seeking liquidity

An originator has approved receivables and needs capital. The network raises the yield offered to funders from a low floor. Each funder can commit at a chosen tick. This is a reverse Dutch procurement clock. A lending block requires both a senior and a junior pool contribution, so an isolated stop is conditional until a complete match is confirmed.

### A network offering liquidity

A pool already has money and a group of eligible borrowers competes to use it. The pool starts with a high all-in borrowing rate and lowers it to a fully costed minimum. The first valid acceptance wins. For a single unit with no interim information, submitting a private maximum stopping rate implements the same strategy as watching the clock. Section [V.15](PART_V.md#v15-selling-a-scarce-block-of-liquidity) solves that game.

### A batch at one clearing price

Bidders can instead submit limits privately for a common close. All accepted providers of a given layer can receive a single yield. This is a pricing rule. It may coexist with several ways of collecting orders. Equally, sealed offers can be paid at each bidder’s own rate.

| Choice | What changes | Main test |
|:--|:--|:--|
| Clock or sealed | Timing, visibility and access | Can the same orders reach the market? |
| Uniform or individual | Division of gains | Who pays and who receives more? |
| Pairing rule | Which groups can trade | Can a new request fit without harming existing winners? |
| Budget rule | Uses of retained gains | Can the next trial be financed? |

Financier bidding on accepted invoices has a practical precedent in the Reserve Bank of India’s description of TReDS. The historical Federal Reserve Term Auction Facility instead illustrates single-price lending. Neither example validates the mechanism proposed here.

> The procurement and sale experiments are separate. An annual basis point (bp) is 0.01 percentage point. A contractual rate is converted into a term amount before comparing gains. Sources appear on [this page](PARTS_IV_VI.md#sources-for-market-design-and-stability).

## V.10 Reconstructing the 45-day market

### Capital, losses and the supplier ceiling

Each of five requests requires a gross advance $J=\text{USD }1$ million, funded by $.8J$ senior and $.2J$ pool capital. A separate $.1J$ first-loss posting is approved for each. The supplier receives $U=J(1-.005T)$ after a 50 bp annual fee. Each funder can fill one position. Let $b_{\mathrm{USD}}=JT/10^4=\text{USD }12.328767$ and $y=.97^T$ be the expected paying share.

Using annual after-risk bp for senior $s$, pool $p_f$ and stake $e$, set $w=.8s+.2p_f$. If $c$ is the service expense and $H=\text{USD }2{,}119.915802$ the loss and tail charge, the invoice face $F$, supplier cost $u$ and highest affordable blend given ceiling $u_i$ are

```math
\begin{aligned}
F&=J+\frac{b_{\mathrm{USD}}(w+.1e)+H+c}{y},\qquad u=\frac{10^4}{T}(F/U-1),\\
B_i&=\frac{y[U(1+u_iT/10^4)-J]-H-c}{b_{\mathrm{USD}}}-.1e .
\end{aligned}
```

Only performing balances pay financing charges. A pair fits when $w\le B_i$. The main book uses $e=1010$ and $c=\text{USD }100$.

### Recreate all offers

The reference alternative has $s=520$, $p_f=800$, $e=1000$ and $c=\text{USD }400$, giving $u_{\rm ref}=934.281405$ bp. Add $(40,15,0,-1,-2)$ bp to obtain the five supplier alternatives in ID order, then subtract 10 bp from each for its ceiling.

Senior alternatives are 517, 521, 522, 523, 526 and 532 bp. Pool alternatives are 794, 799, 803, 806 and 810 bp. Add 10 bp to each, subject to floors of 530 and 810. These are the minimum acceptable yields. Break ties by ascending ID.

### How the fixed risk charge is obtained

For a standard normal factor $Z$, draw the default count $k$ from 12 trials with conditional probability $\Phi((\Phi^{-1}(1-y)-\sqrt{.15}Z)/\sqrt{.85})$, where $\Phi$ is the normal CDF. Integrate over $Z$. Allocate $.4Jk/12$ of losses to stake, pool, then senior up to each balance. For each layer charge mean loss plus $.10T$ times the excess of the mean worst 0.5% over mean loss, using fractional boundary mass. Sum the charges once.

> The five blocks are interchangeable and independently secured. The benchmark keeps eligibility, credit class and loss parameters fixed. It assumes that all participant alternatives are comparable after risk. At USD 400 service, both the common-price and flexible full-book mechanisms fund only one request.

## V.11 What produces the fifth match?

Rank the highest supplier budgets $B_i$ first, and the cheapest senior and pool asks $s_i,p_i$ first. Define $C_i=.8s_i+.2p_i$.

| Rank | 1 | 2 | 3 | 4 | 5 |
|:--|--:|--:|--:|--:|--:|
| Budget | 629.202 | 604.312 | 589.377 | 588.381 | 587.386 |
| Pair cost | 586.000 | 586.800 | 588.200 | 589.600 | 592.800 |

### The common-price control

Take the largest $n$ with $C_n\le B_n$. At positive volume use the midpoint

$$w=\tfrac12\big[\max(C_n,B_{n+1})+\min(B_n,C_{n+1})\big].$$

 Use $+\infty$ for absent asks and $-\infty$ for absent budgets. Choose the senior midpoint over

$$\left[\max\lbrace s_n,(w-.2p_{n+1})/.8\rbrace ,\ \min\lbrace s_{n+1},(w-.2p_n)/.8\rbrace \right]$$

and set the pool yield to $(w-.8s)/.2$. This clears three at 532.474 senior and 814.500 pool, or 923.7814 bp all-in to each supplier. The fourth pair exceeds the fourth budget. At zero volume there is no quote.

### Two controls that isolate the mechanism

First pay each provider its own ask but leave the cheapest pair allocated to the highest budget. Three still clear. Now select the cheapest $n$ pairs and give the most expensive selected pair to the highest budget. Search downward from the largest possible $n$ until

$$\boxed{C_{n+1-i}\le B_i\quad\text{for each }i=1,\ldots,n.}$$

All five fit. For fixed pairs this test is exact. If the $i$th highest cost exceeds the $i$th highest budget, fewer than $i$ requests can take the $i$ most expensive pairs. Conversely, the displayed assignment constructs a feasible match. Each block pays its own way.

### Now run the clock

Before the market opens suppliers commit ceilings. Two clocks start at 530 and 810 bp and rise 1 bp per second through second 12. Assume each funder stops at its first eligible tick. Stops bind subject to a complete match and remain private until closing. Every minimum is on the grid and reached by closing. The clock therefore collects exactly the sealed asks. Both versions make identical trades for every tested provider subset.

> The clocks test a specified bidding policy. Stopping at the minimum need not be optimal. The model assumes no cost to holding capacity over 12 seconds and no withdrawal, post-award failure or inter-block guarantee.

## V.12 Who pays for wider access?

> **Figure V.2.** Every point is an individual supplier’s quote with all five funded. The dashed rate was available only to R1–R3 under the common-price control. The two highest-budget suppliers absorb the more expensive capital. [Open the figure (PDF)](papers/financing/figures/customers.pdf).

### Protect the original supplier quotes

For each availability state compute the uniform counterfactual first. Retain its winning requests and funders. Cap each original supplier’s rate at that quote. Test the cheapest $n$ offers of each layer and every pairing between them. Match the highest blended costs to the highest adjusted ceilings. Maximise $n$ and then minimise the highest cost, followed by the next highest, using IDs to resolve ties. This produces a fourth trade.

| Request | Senior and pool | Protected rate | Common rate |
|:--|--:|--:|--:|
| R1 | S4, P1 | 923.3002 | 923.7814 |
| R2 | S3, P2 | 922.4967 | 923.7814 |
| R3 | S2, P3 | 922.2958 | 923.7814 |
| R4 | S1, P4 | 922.0949 | No match |

All selected funders meet their asks. Some still give up yield compared with the uniform outcome. These are simultaneous alternatives for new business. Existing obligations are never repriced.

### Why the fifth trade requires a concession

Five senior positions require S5 or a costlier alternative. Even S5 paired with the cheapest pool costs 590.8 bp blended. R4 and R5 cannot bear it. At least one of R1–R3 must therefore pay an extra $(590.8-588.87914)/(yU/J)=1.9293$ annual bp. Searching all 120 pool permutations attains this bound, compared with 3.9380 bp in the simple five-way batch.

> If funders also keep the yields available under uniform clearing, each protected or new pair costs at least 588.87914 bp in the full book. R4’s budget is 588.38132. No fourth trade fits. This obstruction holds in every enumerated state with room to expand.

## V.13 Measuring the benefit to the network

### A price transfer cancels at fixed allocation

Let $o_s,o_p$ be the two funders’ outside yields, $u_i^o$ the supplier alternative and $u_i^t$ the transaction rate. Let $h_s,h_p$ be the providers’ effective original minimums and $B_i$ the original supplier budget. The combined gains per matched block are

```math
\begin{aligned}
G_i^{\rm out}&= b_{\mathrm{USD}}\lbrace (yU/J)(u_i^o-u_i^t)+.8(s-o_s)+.2(p_f-o_p)\rbrace ,\\
G_i^{\rm lim}&= b_{\mathrm{USD}}\lbrace B_i-.8h_s-.2h_p\rbrace .
\end{aligned}
```

The supplier’s saving is weighted by the paying share. Stake, credit and service costs are fully charged. Substitute [§V.10](PART_V.md#v10-reconstructing-the-45-day-market) and the internal transfer $w$ cancels. Changing a payment alone redistributes surplus. Increasing volume can add gains already built into the limits while reducing the slack above them. Neither score measures total social welfare.

### Who can actually deliver?

For each of the $2^{11}$ subsets of available funders let $k$ be its size. Its probability is

$$(1-x).9^k.1^{11-k}+x(.9\mathbf{1}_{\lbrace k=11\rbrace }+.1\mathbf{1}_{\lbrace k=0\rbrace }).$$

Each funder is 90% ready. With probability $x$, everyone depends on one channel. Subtract USD 500 once per batch with fewer than two matches. For $x=0$ we obtain

| Mechanism | Mean fills | Limit score | Outside score |
|:--|--:|--:|--:|
| Uniform or protect all winners | 2.850 | USD 752.64 | USD 1,495.96 |
| Protect original suppliers | 3.543 | USD 741.48 | USD 1,655.43 |
| Individual pricing and batch pairing | 4.417 | USD 676.65 | USD 1,805.48 |

The two expansion rules improve volume in 276 and 613 subsets respectively. All three have the same 0.0515% probability of funding fewer than two. With $x=.7$ that probability rises to 7.0154% even though the flexible rule’s mean fills rise to 4.475. No pairing algorithm can repair a common loss of access to cash.

### The objective chooses the quantity

With full availability, maximise $(1-\theta)G^{\rm lim}+\theta G^{\rm out}$ over feasible quantity caps. Three requests are optimal up to $\theta=.06107$, four until $.27131$, then five. At crossings the neighbours tie. This weight is a governance choice. Without comparable alternatives the second score is unverified.

> The opening table gives the full-book totals. Preserving both sides’ original gains while adding new winners at their minimum improvement requires at least USD 15.02 of extra value for four or USD 81.78 for five, even if transfers across blocks are allowed.

## V.14 How the clock can fail

> **Figure V.3.** All providers are initially available. Left, each extra second allows higher-cost capital to enter. Right, the deadline stays at 12 seconds while every provider waits extra ticks. The dotted line is the original three-trade control. [Open the figure (PDF)](papers/financing/figures/stops.pdf).

### Clock speed and precision

At independent 90% readiness, shortening the one-bp clock to three seconds reduces expected funding from 4.417 to 2.658 requests. The outside score falls from USD 1,805.48 to USD 1,425.55, below the uniform control’s USD 1,495.96. Funding fewer than two requests becomes a 3.16% event. A five-bp grid also clears only three when everyone is available. The clock can exclude capital by stopping early or by rounding its price too far.

### Two profitable deviations

**Funder.** With everyone available, S1 waits until 531 instead of 530 bp, remains selected and earns another USD 9.86. A sealed individual ask can be increased in the same way.

**Supplier.** Under flexible matching R2 lowers its declared ceiling by 16 bp. It stays funded and saves another USD 34.65 on performance. The batch now excludes R5, cutting the network’s outside score by USD 179.29. A buyer with a flexible budget has an incentive to look constrained. Storing maximum willingness to pay on a ledger does not make it truthful.

### Can visible activity help?

At second two reveal the number of earlier commitments on one layer. Let a single participant choose up to nine extra ticks, holding everyone else at minimums. With independent readiness, S4’s best response to the count raises its own expected gain by USD 0.64 and network value by USD 5.73 relative to its best fixed stop. For P3 the corresponding changes are +USD 0.63 and −USD 0.08. Both strategic outcomes trail the original minimum-stop network score.

> The feedback experiment measures unilateral best responses. A full equilibrium with several strategic layers, common ownership and entry remains open. Publishing partial order flow can change behaviour in either direction.

## V.15 Selling a scarce block of liquidity

### A separate game with a strategic solution

Consider one fully funded USD 1 million *net* 45-day loan, known to perform. Five equally eligible suppliers have independent private values $X_i$ uniformly distributed from zero to 60 annual bp above a fully costed borrower floor. The floor covers funders and all expenses. The network retains any premium. Values above the floor represent gains from this loan over the borrower’s fallback.

In a descending auction the first supplier to accept pays the displayed premium. Each supplier is able to enter independently with probability $p$ and knows only its own entry status. A bidder acting as though its type were $t$ wins with probability

$$H(t)=(1-p+pt/60)^4 .$$

For risk-neutral bidders, a symmetric equilibrium stopping premium is

$$\boxed{\beta(x)=x-\frac{\int_0^x H(t)\thinspace \mathrm{d} t}{H(x)}} .$$

Set $\beta(0)=0$. A type $x$ imitating $t$ obtains $(x-\beta(t))H(t)$. Differentiating gives $(x-t)H'(t)$, proving optimality. With full participation $\beta(x)=4x/5$. At a value of 50 bp an equilibrium supplier stops at 40 bp. A sealed first-price proxy implements the same action.

### Same expected premium, different cash distribution

For a sealed second-price comparison, bid truthfully and pay the runner-up value or zero if alone. Conditional on the top active value $x$, the rival maximum below it has CDF $H(t)/H(x)$ for $0\le t\le x$. Its mean is $\beta(x)$. The Dutch payment is therefore the conditional expectation of the second price. Jensen’s inequality ranks the payments for every convex or concave function of retained proceeds.

| Full access, annual bp | Dutch / sealed first | Sealed second |
|:--|--:|--:|
| Expected value allocated | 50.00 | 50.00 |
| Expected premium retained | 40.00 | 40.00 |
| Expected gain to winner | 10.00 | 10.00 |
| Standard deviation of premium | 6.76 | 10.69 |
| Standard deviation of winner gain | 1.69 | 8.45 |

The mean retained premium is USD 493.15 under both rules. The distribution matters when later decisions depend on the receipts available from this specific trade.

> This equilibrium requires a single block, private values, common risk-neutral preferences, no interim participant information and a frictionless clock. It does not apply directly to the two-layer procurement in §§V.10–14.

## V.16 How much is smoother funding worth?

Let $P$ be the retained premium in annual bp and $M$ the highest active value, both zero if nobody enters. A reserve target of 40 bp leaves a shortfall costing $\ell$ per missing unit, while excess can earn incremental project profit $g$ per extra unit. Count original value once and only the additional benefits or damages from deployment,

$$W=b_{\mathrm{USD}}\mathbb{E}\left[M-\ell(40-P)_++g(P-40)_+\right] .$$

This is one policy for a separately funded activity. It assumes that the network owns the premium and can act on it. It is distinct from the auction’s contractual charges.

### Derive the crossover

With full entry the price CDFs inside their supports are $F_D(t)=(t/48)^5$ and $F_S(t)=5(t/60)^4-4(t/60)^5$. The second expression is the probability that at most one value exceeds $t$. Integrating each CDF from 0 to 40 gives the expected shortfall, 2.67918 and 4.38957 bp. Since the means equal 40, expected positive excess equals expected shortfall under each rule.

$$\boxed{W_D-W_S=\text{USD }21.0870\thinspace (\ell-g).}$$

With $\ell=.50,g=.25$, the clock gives USD 608.18 compared with USD 602.91. Reverse the two weights and the preference reverses by the same USD 5.27. At equal access both results hold for sealed first price as well.

### An access cost can erase the advantage

If every entrant consumes an extra USD 1.05435 in real resources, five entrants absorb the full USD 5.27 advantage. For an entry decision made before learning one’s value, let $j\sim{\rm Binomial}(4,p)$ count rivals. Conditional on $j$, an entrant has a $1/(j+1)$ chance of winning and the expected top spacing is $60/(j+2)$. Its expected gross gain in dollars before learning its type is

$$b_{\mathrm{USD}}\thinspace 60\thinspace \mathbb{E}[1/((j+1)(j+2))] .$$

Full entry lasts until a cost of USD 24.66. Above it, equate this expression to monitoring cost for an interior symmetric entry probability. At USD 30, $p=.90658$. The block still fills 99.9993% of the time. After monitoring costs, expected allocated value falls from USD 616.44 to USD 467.75, before the reserve term.

> The entry comparison assumes a costless alternative mechanism. If costs are identical across mechanisms the entry prediction is the same. A fee retained inside the network is a transfer unless it consumes real resources. Fill rate alone misses this loss.

## V.17 Can the auction pay for the next goal?

### Replace the assumed return with the actual pilot

Now replace the linear deployment rule of [§V.16](PART_V.md#v16-how-much-is-smoother-funding-worth). Suppose the network is authorised to retain the settled premium of one prior fully performing loan. Ring-fence $h$ annual bp of receipts first, leaving $b_{\mathrm{USD}}(P-h)_+$ for research. There is no borrowing against future receipts, pooling across loans or use of credit protection. The operating team separately bears any post-launch loss. Each loan’s fee and the later pilot are measured in common dollars with zero intervening discount for this illustration.

At $a=100$, direct last requires USD 9 for search plus USD 100 if the trial proceeds. Covering one additional meeting raises this to USD 118. Below USD 109, the cheaper two-meeting path with USD 106 is not worth initiating without the follow-on. Between USD 115 and USD 118 its expanded version loses to the direct-last parent. Evaluating all four routes and abstention yields

$$V_{\rm research}(P)=7.07221\thinspace \mathbf{1}_{\lbrace P\ge h+109/b_{\mathrm{USD}}\rbrace } +19.57484\thinspace \mathbf{1}_{\lbrace P\ge h+118/b_{\mathrm{USD}}\rbrace } .$$

The second payment is the incremental option value of the wider menu. Both amounts are net of expected search expenses. The common disruption cancels against abstention. Unused money stays with the network. These thresholds cover pre-launch spending only.

> **Figure V.4.** Expected option value equals each increment times its funding probability, obtained from the two CDFs in [§V.16](PART_V.md#v16-how-much-is-smoother-funding-worth). The horizontal axis shows how much of the prior premium must be set aside first. [Open the figure (PDF)](papers/financing/figures/pilot.pdf).

At $h=30$, expected next-cycle value is USD 16.74 under Dutch or sealed first price and USD 14.91 under sealed second. At $h=40$, the first-price premium can never exceed 48 bp, leaving at most USD 98.63. The corresponding values are zero and USD 5.77. The interior ranking switches at 33.16 bp for these parameters.

> Indivisible pilot spending makes the value function a staircase. A mean-preserving reduction in revenue dispersion has no universal sign here. This experiment requires rights to residual receipts and a separate loss bearer. Neither is supplied by a first-loss posting or an investor’s coupon.

## V.18 What to test in YieldFabric

### Keep collection, allocation and settlement separate

For the first receivables trial use private standing instructions with a common close. Collect amount, tenor, credit eligibility, net minimum or all-in ceiling, expiry, settlement channel and required protection. Bind offers only under the agreed rules. Let AI agents compute within signed mandates. Preserve existing obligations throughout the replay.

Run three allocations side by side on every frozen set of offers. The uniform quote gives each participant a reference. A second calculation protects those supplier quotes and holds funders to their stated minima. A third maximises complete matches for the fixed rank pairs under the original limits. Report which participant would lose how much relative to the common quote before drawing conclusions about efficiency.

### A falsifiable sequence of tests

**1. Reproduce the prices.** Replay the cost, grid, timing, collateral, concentration and cash constraints of the real book. Count an advance only when both layers, the stake and supplier approval can settle. Report no need, withdrawal, price rejection, credit denial and failed delivery separately.

**2. Test the clock itself.** Use identical instructions and matching. A silent clock should match its sealed proxy whenever it reaches the same thresholds. Log late joins, cancellations, tick losses, monitoring costs and post-award performance. Test live participation only if access, new information or settlement speed can plausibly offset those costs.

**3. Test formation and learning.** Freeze the recorded goal vocabulary, meeting histories, predecessor keys and success tests before outcomes. Compare new approved goals, duplicate rates, time to first trial and realised gains including abandoned trials. Hold out later dates and separate counterparties. Score the order model against a history model using the same information. New goals must change a completion test or beneficiary.

**4. Test adaptation.** Predeclare the shock, its timing, the downside measure, a fixed-policy comparison and the horizon for reuse. Estimate whether early information could change the action. Separate improved performance during stress from value that survives after stress.

### Decision

The four-request result merits a shadow test. Any live adoption also needs a credible model of strategic reporting and funder retention. A separate, explicitly authorised research budget could buy the option to form new agreements. Reporting gains to each constituency makes that policy open to challenge.

> These are proposed tests. Replaying logged offers cannot recover hidden demand, strategic responses or hypothetical repayment for unfunded loans. No production settings, financial mandates or actual payments were changed.
