# What is new, what is not, and what could be published

*Revised review, December 2026. It replaces the short answer given earlier in this work. It rests on a literature survey of six strands ([report](../reports/Thesis%20novelty%20and%20prior%20work.md)) and on new numerical checks of the thesis's own model.*

## Verdict

The thesis is interesting, and it is new as a synthesis. Most of its individual theoretical claims are already in print, and two of its strongest statements run against published evidence. Its own central simulation does not show what the text says it shows.

Three things survive as new, each narrower than the thesis claims:

1. **An experiment on the order in which two parties settle terms.** Nobody has recorded that order or run the quantum-cognition tests on a negotiation. The claim it can support is about which description forecasts better. It cannot show that negotiation is quantum.
2. **A short methods result.** The published two-question tests cannot separate a quantum description from a classical one in either direction, and a three-term design can test one specific thing: whether a nine-number description needs the number that links consecutive terms.
3. **A basis-point costing of an idle supplier stake** in receivable finance, with the conditions under which a yield-bearing stake stops being worth having.

The earlier answer rated two items "yes" that should have been "partly", and it missed that the model's headline is a hand formula and that its population table was computed with a bug.

## 1. Corrections to the earlier answer

| Claim | Earlier verdict | Revised verdict | Why it changed |
|---|---|---|---|
| One state scored two ways, as routing cost and as lost potential for agreement | New, as far as found | **The framing is new in organisation theory. The result is not a finding.** | The routing reading is a network-formation model of the Jackson–Wolinsky (1996) type. The headline is a hand formula. The second reading's verdict comes from an assumed gap in link quality. |
| The order of negotiated terms as an experiment | New, as far as found | **New as data. Old as theory.** | Agenda effects have been studied in bargaining theory since 1990. One experiment varies which issue comes first. No one has applied the order tests to negotiation, and no dataset of settlement order exists. |
| Prices cannot tell a quantum description from a classical one | Appears new, but simple | **A special case of a result published in April 2026.** | Tull and Ozawa prove that any sequential decision data admit a classical instrument model. |
| Hierarchy against network by the cost of communication | Not new (cited from memory) | **Not new, and the evidence has the opposite sign.** | The exact thresholds are Jackson and Wolinsky (1996). The best-identified data find that cheaper communication centralises decisions. |
| A quantum model of organisational alignment | Partly new | **Partly new, less than thought.** | Wants as states, bargains as entangled states and pricing with a density operator all date from 2001 to 2009. Two people who talk cannot be entangled in any sense that survives the standard results. |

## 2. What the thesis's own model shows when re-run

These findings come from rebuilding the tree-against-graph comparison in closed form. Details and exact patches are in [05_proposed_core_patches.md](05_proposed_core_patches.md). The patches were applied to Part II and the Rust simulator on 14 December 2026.

1. **The headline is arithmetic.** The star routes (N − 1)(N − 2)/2 pairs one step further and saves the same number of links. It loses on a draw when the mean demand on those pairs exceeds the link price. At N = 5 the expected classical excess is 4.200. The parallel runner gives 4.196 on 10,000 draws.
2. **A bug corrupts the population table.** From 11 people upward the simulator drops some pair weights. The published excess at N = 13, 20 and 30 is 22.13, 39.48 and 134.41. The corrected figures are 46.35, 119.78 and 284.60 on this check's draws, and 46.33, 119.79 and 284.32 on the original runner's draws, which are the ones Part II now reports. The text built on the wrong table, "between N^1.5 and N^2, no closed-form law", is wrong: the law is exactly quadratic.
3. **The quantum reading's verdict is an assumption.** Tree links are given a penalty of 0.85 and graph links none. With equal link quality the tree is the cheaper structure on that reading.
4. **A hybrid can beat both pure forms.** At N = 13 and the break-even link cost, the best star with added lateral links saves 9.7% on average relative to the cheaper pure form on each draw. The comparison leaves open whether a network without a universal hub would cost less. This is the "hierarchy plus shortcuts" of Dodds, Watts and Sabel (2003).
5. **The AI tool has two dials that pull in opposite directions.** Better links help the tree, because its links are the weak ones. Cheaper links help the graph. The published boundary shift comes from the link-cost dial. This matches Bloom, Garicano, Sadun and Van Reenen (2014), where communication technology centralises and information technology decentralises.
6. **Breadth of goals does not select the structure in the simulator.** The break-even link cost is the same at every breadth. The thesis's central mechanism, hierarchy for narrow goals and network for broad ones, is not what the code computes. A model in which the goals do decide was built afterwards ([§II.16](../PART_II_HIERARCHY.md)). For equally likely leader goals at 0 < μ < 1, the threshold for beating the complete graph tends to 1/(1 − μ), allowing one goal at the default link cost. Detour decides the result.
7. **The quantum reading does not test fit.** At the simulator's frame pressure a hierarchy fails to form 84% of the goal it was built for and 92% of a goal it was not built for. Fit moves that score by about ten points and the kind of link by more than eighty. §II.6 has been rewritten to read the two measurements as the cost of known work and the cost of new work ([§II.16](../PART_II_HIERARCHY.md) §8A). On that reading a hierarchy built for one known goal stays the cheaper structure while less than about a fifth of the work is new, at the default link cost with five people. The distinction between the two kinds of work is March (1991) and Burns and Stalker (1961), not the thesis's.
8. **The complete graph had not been compared with a tree with every link on one state.** The simulator scores a pair by its best path and treats each link as if its two people had no other link. The earlier check of that rule against the proper composition was made on trees. With four people in dimension three, a complete graph of full-strength links leaves 47% to 49% of a new goal unformed when every link acts on one joint state, where the simulator's rule gives 0%. The tree still forms least on average (80% unformed), so the direction of the thesis's claim holds in that case. It does not hold on every draw: with links counted at the default cost the tree loses on that measurement in 43 of 48 populations, where the simulator's rule gives 48 of 48. The gap between tree and graph is under half of what the simulator's rule gives, and the complete graph forms no more than a star of the same links. The size of the "second failure" therefore depends on a rule the thesis has not settled.

## 3. Claim by claim

| Thesis claim | Status in the literature | Status in the thesis's own numbers | What remains open |
|---|---|---|---|
| Wants are states; framing is a measurement that moves them | Established as a model: the type-indeterminacy programme, 2006 to 2021, with one experiment | Not tested | Nothing in kind |
| An agreement is an entangled joint state | Anticipated in 2002 and 2018. The literal reading is ruled out: conversation is local processing plus classical communication, which cannot create entanglement | A separable target gives the same verdicts (the thesis's own robustness check) | Deriving the joint state from what each party wants |
| The order of conversation matters | Order effects are well documented, and classical models produce them | Confirmed in the channel model, with a median difference of 0.19% | Any measurement on real negotiations |
| The QQ equality would test the central premise | Refuted as a test of mechanism: three published classical models satisfy it | The thesis's own instrument violates it | A design that discriminates between descriptions |
| Hierarchy for narrow goals, network for broad | Link-cost and load transitions are known. That structure should match the dependencies among tasks is the information-processing view (Galbraith 1974) and the mirroring hypothesis (Colfer and Baldwin 2016), and the underlying optimisation is the optimum communication spanning tree (Hu 1974). Field evidence is mixed to contrary | Not delivered by the original simulator. Delivered by the model of §II.16 on path length, in a much narrower form: a large-population threshold of 1/(1 − μ) equally likely leader goals for 0 < μ < 1. On link quality a hierarchy scores low whatever its goals are, so that measurement is not a test of fit. §II.6 now reads it as the cost of new work, with a crossing near one fifth new work for the five-person example with one known goal and default links. That split is March (1991) and Burns and Stalker (1961) | Demand, reporting lines and lateral links measured in a real organisation |
| Cheaper communication and AI move organisations toward networks | Anticipated by Malone (1997) in non-monotone form. Contradicted in monotone form by Bloom et al. (2014) | Holds for the cost dial only | A before-and-after measurement of an internal network when AI is deployed |
| Hierarchies erode diversity of wants | Organisations homogenise in general. In experiments, dense networks lose diversity fastest | Diversity term is the same for every structure in the simulator | Any measurement of diversity of wants, as opposed to solutions |
| AI is a tool on the links, not an agent | A stance with three formal precedents (Farach 2026; Shahidi et al. 2025; Hancock et al. 2020). Field evidence partly against: one person with AI matched a team of two | Modelled as a coefficient | A link coefficient in a model with differing goals |
| The split of losses does not change the funding cost | The Modigliani–Miller benchmark. Fails under taxes, safe-asset demand, private information, moral hazard and segmented investors | Confirmed to machine precision | A statement for this specific structure, which is a small gap |
| An idle stake has a time cost that a yield-bearing stake removes | Known cost. The remedy is existing practice in securitisation and on-chain | 36.19 basis points at a 10% stake | The figure, its sensitivities and its break-even conditions |

## 4. New results from this round

Each is stated with its limits. The first two are in [01_order_tests_methods.md](01_order_tests_methods.md).

**The two-question tests do not discriminate.** In eleven simulated worlds, the QQ equality holds exactly in four quantum-style worlds and in three classical ones, and fails in the thesis's own instrument, in its classical dephased form and in two other classical worlds. Reciprocity holds only when every pair shares one sharp frame. Forty sharp pair types with different frames are rejected by its four-way form in 35% of experiments at 400 negotiations per order and 93% at 6,400. The general point is known (Kellen, Singmann and Batchelder 2018; Tull and Ozawa 2026). Three specifics appear not to be stated in print:

- The quantum-instrument model of Ozawa and Khrennikov (2021) and the classical repeat-choice model of Kellen et al. (2018) produce the same family of two-question laws. Fuyama, Khrennikov and Ozawa (2025) and Tull and Ozawa (2026) both discuss whether that instrument model is classical, and neither mentions the repeat-choice models.
- Loss of coherence between two sharp tests leaves the QQ equality and reciprocity intact whenever the loss is symmetric. (That unsharp measurements can break the equality is already known: Lebedev and Khrennikov 2018; Fuyama, Khrennikov and Ozawa 2025.)
- The sharp single-frame model adds exactly one inequality to a classical model in which the second answer agrees with the first with a fixed probability.

**A three-term test, and its limit.** With three terms in six orders, a likelihood-ratio test can ask whether a nine-number description needs the number that carries coherence from one term to the next. The rule first tests for differences in signing, execution and reopening across orders, then checks whether the frame model fits. With 200 pairs per order the programmed rule found evidence for retention in 17 of 80 illustrative experiments. In the three zero-retention scenarios at that size it did so in 0 of 160, 0 of 80 and 1 of 80. The limit matters as much as the test. A classical two-state memory with unrestricted response probabilities (18 numbers) reproduces the illustrative coherent model so closely that the estimated lower bound at the illustrative retention is 75,273 pairs per order (methods note, Table 6). In random coherent worlds the median is about 2,000 to 3,700. The test therefore measures economy of description. It cannot establish a non-classical mechanism, and by Tull and Ozawa's theorem no test on sequential data can.

**The corrected core model**, as in section 2.

**The cost of the stake**, in [03_funding_protocol_white_paper.md](03_funding_protocol_white_paper.md): 3.62 basis points of supplier cost per percentage point of idle stake at a 3.6% safe rate; about 96% of it recovered by a money fund 15 basis points below the safe rate; break-even against a fund that can lose value at an expected loss of 0.44% of the stake per term; and 19 to 90 basis points for the idle reserve of 5% to 20% in conventional factoring.

## 5. What could be published

| Piece | Needs | Honest assessment |
|---|---|---|
| **The settlement-order experiment** ([design](02_settlement_order_experiment.md)) | A final sample plan, ethics approval and participants | The one result that could carry the thesis. It yields the first dataset of settlement order whatever the outcome. It has to be framed as a comparison of descriptions, with the classical models named in advance. |
| **The methods note** (01) | Nothing further | A short clarifying paper for a mathematical-psychology or decision journal. Its contribution is modest: a negative result stated precisely, three small identities, the first power analysis of these tests found in this survey, and a design. Reviewers will check the three identities against the latest papers by Ozawa's group. |
| **The costing note** (03) | Ideally one real fee schedule | A working paper or practitioner note. As academic finance it applies textbook results. Its value is the figure and the comparison with factoring. |
| **The corrected core model** | Patches applied to Part II and the simulator | Not publishable as a result: it re-derives Jackson and Wolinsky (1996). Worth fixing because the thesis cites the wrong numbers. |
| **The model in which goals decide which pairs matter** ([§II.16](../PART_II_HIERARCHY.md)) | Built and tested; nothing further | An earlier version of this review called this the one organisational claim with no published model. That was too strong. The cost function is the optimum communication spanning tree problem (Hu 1974). Star-or-complete results under symmetric demand are in Jackson and Wolinsky (1996) and in Hendricks, Piccione and Tan (1995). That structure follows the dependencies among tasks is Galbraith (1974) and the mirroring literature. What §II.16 adds is closed forms for the thesis's own comparison, the finding that breadth is not the deciding quantity, and one cost for known and new work with a threshold on the share of new work. It could be a short note. It is not a paper on its own. |
| **Parts I and III as an essay** | Editing | Not assessed numerically. The survey's cautions apply: drop the literal entanglement claim, the monotone claim about communication, and the claim that hierarchies in particular erode diversity. |

## 6. Claims to withdraw or reword

1. "Two people who agree are entangled." Say correlated. The joint state is a description, and the survey found no route to more.
2. "The QQ equality would confirm the premise." It would not, and its failure would not refute it.
3. "The tree loses on both readings in every draw" as evidence. It is a consequence of the calibration, visible in one line.
4. "The penalty grows between N^1.5 and N^2." It is quadratic, and the table is wrong.
5. "AI shifts the boundary toward the network." Only through link cost. Through link quality it does the reverse.
6. "Hierarchies erode diversity." The experimental evidence is that dense networks do, and nothing measures diversity of wants.
7. "Reallocating losses cannot save money" without the condition. It holds when every layer is priced by the same rule, and the literature lists five ways that fails.

## 7. How far to trust this review

The "open" verdicts are absence of evidence in open-web searches made in December 2026. Search allowances ran out during the order-effect and finance strands.

Checked against the paper itself: Ozawa and Khrennikov (2021), including the theorems on replicability and the QQ equality; Fuyama, Khrennikov and Ozawa (2025); the introduction of Tull and Ozawa (2026); Patton and Balakrishnan (2012), where 5 of 16 groups failed to agree when the seller's most important issue came first and none of 11 in the reverse order; the thresholds of Jackson and Wolinsky (1996).

Checked against the abstract or the publisher's summary only: Kang (2026); Farach (2026); Boyer-Kassem, Duchêne and Guerci (2016); Bloom et al. (2014); Kellen, Singmann and Batchelder (2018); BIS Bulletin 115.

Everything else is cited from the survey's notes, which mark each source as opened or not.

Not read in full: Kellen, Singmann and Batchelder (2018), whose file could not be fetched. Its model equations come from the survey's notes, and the identity claimed above depends on them. One of its published figures, the range of the QQ statistic under its second model, was reproduced numerically here (0.224 against a published 0.22, and 0.112 against 0.11), which supports the transcription. Also not read: Busemeyer, Asano and Lu (2024), the nearest neighbour to the proposed experiment, which is behind a paywall (its abstract concerns the prisoner's dilemma and does not mention negotiation); the full text of Yearsley (2017); and the finance papers behind the published magnitudes quoted in the white paper.

Before any claim of priority, those three should be read, and the latest papers of Ozawa's group checked for the identity in section 4.

Added on 14 December 2026 for [§II.16](../PART_II_HIERARCHY.md). Hu (1974), Entringer, Jackson and Snyder (1976), Johnson, Lenstra and Rinnooy Kan (1978), Galbraith (1974), Colfer and Baldwin (2016), Hendricks, Piccione and Tan (1995), Bolton and Dewatripont (1994), Garicano (2000), Dessein and Santos (2006) and Crémer, Garicano and Prat (2007) were checked against a publisher's page or an index entry, and not read in full. Libgober (2026) was read in abstract only. The search for a published statement of the closed forms of §II.16 was short. That none was found is weak evidence, and the organisational-economics literature should be searched properly before any of them is called new. For §8A, added the same day, March (1991) was checked against the journal's record; Burns and Stalker (1961) and Lazer and Friedman (2007) are cited from descriptions of them by others and were not read. No search was made for a published model with a threshold on the share of new work.
