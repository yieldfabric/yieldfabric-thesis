# Patches to the thesis core and the original simulator

*December 2026. Applied on 14 December 2026 to Part II of the thesis and to the simulator (`yieldfabric-thesis-sim-rust`). Sections 1 to 8 set out the proposals and evidence. The headline figures use the current command-line runner. Section 2 retains the original diagnostic draws for comparison. [What was applied](#what-was-applied-14-december-2026) records what was done and where it differs from the proposal.*

The evidence is in `results/papers/core/core_check.md` in the Rust repository, produced by `cargo run --release -p yfm-papers --bin papers_core`.

## Summary

| # | Patch | Why | Effect on the thesis's claims |
|---|---|---|---|
| 1 | Fix the lookup of pair weights in both simulators | From 11 people upward some pairs silently get weight zero | The population table in §II.8 is wrong at N = 13, 20 and 30. The verdict "the tree loses in 100% of draws" does not change. |
| 2 | Replace the population table and the scaling sentence in §II.8 | The corrected classical excess is exactly quadratic in N | Removes "between N^1.5 and N^2, no closed-form law". |
| 3 | State the closed form and close the open item on the critical point | The headline is a hand formula | The 10,000-draw ensemble confirms arithmetic, not a discovery. |
| 4 | Reword the tool claims (Ensemble C and Phase diagram C) | The tool's two dials act in opposite directions | "The tool shifts the boundary toward the graph" holds for the link-cost dial only. |
| 5 | Say that link quality on the tree is an assumption that decides the quantum result | With equal link quality the star wins on the quantum reading | The quantum reading's verdict depends on the frame-pressure setting. |
| 6 | Add the prior work | The tree-to-network transition under a link cost is a 1996 result | Positions the model correctly. |
| 7 | Narrow the breadth-of-goals claim | In the simulator, breadth does not move the break-even link cost | §II.6's central mechanism is not what the simulator shows. |
| 8 | Reword the negotiation-order item in §II.9 | Classical models produce the QQ equality | The experiment stays; the claim that it separates quantum from classical goes. |

## 1. The pair-weight lookup

Goals are written with each pair keyed in index order. The cost function looks pairs up in string order. The two agree while every id has one digit. From `h10` upward they disagree, because `"h10" < "h2"` as strings, and the lookup returns no weight for those pairs.

| N | pairs | pairs given weight zero |
|---:|---:|---:|
| 5, 8, 10 | 10, 28, 45 | 0 |
| 11 | 55 | 8 |
| 13 | 78 | 24 |
| 20 | 190 | 80 |
| 30 | 435 | 150 |

In `crates/yfm-core/src/hamiltonian/dispatcher.rs`, in the loop over pairs:

```diff
-                let key = pair_key(&humans[i].id, &humans[j].id);
-                let w = goal.pair_weights.get(&key).copied().unwrap_or(0.0);
+                // Goals are keyed with the pair in index order
+                // (random/population.rs). Accept the reverse order too.
+                let w = goal
+                    .pair_weights
+                    .get(&format!("{}-{}", humans[i].id, humans[j].id))
+                    .or_else(|| goal.pair_weights.get(&format!("{}-{}", humans[j].id, humans[i].id)))
+                    .copied()
+                    .unwrap_or(0.0);
```

The private function `pair_key` in that file is then unused and can be removed. The function of the same name in `crates/yfm-core/src/invariants/structural.rs` writes and reads its own map with the same key, so it is consistent and needs no change.

A regression test worth adding: with 13 people and every pair weight equal to one, the classical excess of the star over the complete graph must equal (N − 1)(N − 2)/2 · (1 − μ) = 46.2 at μ = 0.3.

Any stored reference outputs for more than ten people should be regenerated.

## 2. The population table in §II.8

Excess cost of the star over the complete graph, median of 1,000 draws per size:

| N | classical, published | classical, corrected | closed form | quantum, published | quantum, corrected |
|---:|---:|---:|---:|---:|---:|
| 5 | 4.32 | 4.16 | 4.20 | 7.40 | 7.38 |
| 8 | 14.75 | 14.80 | 14.70 | 20.02 | 20.01 |
| 13 | 22.13 | 46.35 | 46.20 | 31.07 | 54.49 |
| 20 | 39.48 | 119.78 | 119.70 | 53.08 | 131.10 |
| 30 | 134.41 | 284.60 | 284.20 | 152.21 | 297.75 |

The published figures at N = 5 and 8 differ slightly from the corrected ones because the published runner and this check draw from different seeds. The differences at 13, 20 and 30 are the bug.

**Proposed replacement** for the paragraph "Population-scaling sweep" in §II.8 (and the matching sentences in the summary paragraph that begins "The main broad-intent claim is verified"):

> **Population-scaling sweep — K = 1,000 at N ∈ {5, 8, 13, 20, 30}, broad intent.** The tree loses on both readings at every N. Median classical excess: +4.16, +14.80, +46.35, +119.78, +284.60. Median quantum excess: +7.38, +20.01, +54.49, +131.10, +297.75. On the classical reading the expected excess is exactly (N − 1)(N − 2)/2 · (1 − μ_eff), which is quadratic in N: a star leaves (N − 1)(N − 2)/2 pairs one step further apart and saves the same number of links. An earlier version of this table was computed with a lookup that dropped pair weights from 11 people upward and understated the excess at N = 13, 20 and 30.

Remove "roughly between N^1.5 and N^2 in this range" and "the thesis should still not cite a specific closed-form scaling law" wherever they appear (three places in Part II).

## 3. The closed form

With pair weights of mean one, a star with N people and a complete graph differ on the classical reading by

```text
E[star − complete] = L · (1 − μ_eff),   L = (N − 1)(N − 2)/2
```

At N = 5 and μ = 0.3 this is 4.200. The mean over the 10,000 headline draws is 4.196. The corresponding quantum mean is 7.386. The headline check in `papers_core` uses the parallel `run_ensemble` seed schedule and quantile convention for both measurements. The largest difference from the closed form is 1.3 × 10⁻¹⁴. Its sensitivity studies use separate streams.

The open item in §II.9, "the analytical location of the phase critical point as a closed-form function", can therefore be closed for the star-against-complete comparison:

> On the classical reading the star and the complete graph break even at μ_eff = 1 in expectation, whatever N and whatever the breadth of the goal distribution. A lateral link between i and j is worth adding to a star exactly when its mean weight exceeds μ_eff. For each candidate hub this gives the cheapest network containing its star. At μ = 1 the best such hybrid saves an average of 3.5% at N = 5 and 9.7% at N = 13 relative to the cheaper pure form in each draw. Global optimality requires further conditions (§II.16, Results 5 and 6).

## 4. The tool

The tool has two dials. A quality boost raises every link's quality toward one. A maintenance cut lowers the cost of every link. Excess cost of the star over the complete graph at N = 5 (positive means the star loses):

| quality boost | maintenance cut | classical excess | quantum excess |
|---:|---:|---:|---:|
| 0 | 0 | 4.183 | 7.386 |
| 0.25 | 0 | 4.183 | 5.876 |
| 0.50 | 0 | 4.183 | 3.841 |
| 0.75 | 0 | 4.183 | 1.282 |
| 0.90 | 0 | 4.183 | −0.504 |
| 0 | 0.4 | 4.903 | 8.106 |
| 0.50 | 0.4 | 4.903 | 4.561 |

Better links help the star more than the graph, because the star's links are the weak ones. At a boost of 0.9 the star wins on the quantum reading. Cheaper links help the graph, because the graph has more of them.

In Phase diagram C the tool's maintenance cut is set to half the boost. The six mixed cells at full boost come from that link-cost setting: it lowers the link cost from 2.0 to 1.0, the classical break-even, so the classical comparison in that row is a tie decided by sampling. At link cost 2.0, a boost of 0.5 with no maintenance cut makes the star's lead larger on the quantum reading (−6.359 against −2.814 with no tool).

**Proposed wording** for the sentence "This is §II.5's 'T_AI shifts the phase boundary' claim realised as a reproducible computational fact":

> The shift comes from the tool's reduction of link cost, which in this grid is set to half the quality boost. The quality boost alone moves the boundary the other way on the quantum reading, because it improves the tree's weak links most. Which effect dominates in practice is an empirical question. The best-identified evidence, Bloom, Garicano, Sadun and Van Reenen (2014), finds that cheaper communication centralises decisions while cheaper access to information decentralises them.

## 5. Link quality on the tree

The simulator gives tree links a frame pressure of 0.85 and graph links none. That assumption decides the quantum result. With the graph at full strength the star loses on the quantum reading only when frame pressure exceeds about 0.12. With equal link quality on both structures the star wins on the quantum reading at every frame pressure tested (it loses in at most 12% of draws, at 0.5).

**Proposed addition** to the limitations in §II.8:

> The quantum reading's verdict against the tree rests on the assumption that reporting lines carry a frame pressure that peer links do not. With equal link quality the tree is the cheaper structure on that reading. The assumption is the claim of §I, and the simulator does not test it.

## 6. Prior work to cite

- Jackson and Wolinsky (1996), "A strategic model of social and economic networks", Journal of Economic Theory 71. In their connections model the efficient network is complete when the link cost is below δ − δ², a star in an intermediate range, and empty above it. The thesis's classical reading is a model of this type with heterogeneous pair weights.
- Guimerà, Díaz-Guilera, Vega-Redondo, Cabrales and Arenas (2002), "Optimal network topologies for local search with congestion", Physical Review Letters 89: a star is optimal at low communication load and a decentralised network at high load.
- Dodds, Watts and Sabel (2003), "Information exchange and the robustness of organizational networks", PNAS 100: the robust structure is a hierarchy plus shortcuts, which is the hybrid of item 3.
- Bloom, Garicano, Sadun and Van Reenen (2014), "The distinct effects of information technology and communication technology on firm organization", Management Science 60.

## 7. Breadth of goals

§II.6 says the tree suits a narrow distribution of goals and the graph a broad one. In the simulator the mean weight of every pair is one at every breadth, so the break-even link cost stays at one. Breadth changes only the spread of outcomes around it:

| goal concentration | share of draws in which the star loses, link cost 0.8 | link cost 1.0 | link cost 1.2 |
|---:|---:|---:|---:|
| 0.05 (one goal dominates) | 0.789 | 0.496 | 0.204 |
| 1 | 0.867 | 0.503 | 0.120 |
| 100 (goals equally likely) | 0.908 | 0.497 | 0.071 |

A narrow goal distribution makes the outcome more variable. It does not favour the tree.

For breadth to select the structure, pair weights have to depend on breadth: a narrow goal set must concentrate weight on few pairs, which a tree can then cover with direct links. That is a different model from the one simulated, and it is the version of the claim that no published model appears to contain. It is the natural next piece of theory.

## 8. The negotiation-order experiment in §II.9

The list of deferred extensions says the QQ equality is a constraint "that quantum probability predicts in advance and classical order-effect models do not naturally produce", and that a failure would be informative "because the constraint cannot be fitted post hoc".

Both halves are out of date. Kellen, Singmann and Batchelder (2018) give a classical repeat-choice model that satisfies the equality for every parameter value while producing order effects. Costello and Watts (2018) and Kang (2026) give two more. Ozawa and Khrennikov (2021) obtain it from commuting observables. In the other direction, the instrument that §II.14 proposes for a negotiation violates the equality, so a failure would not count against the thesis either.

**Proposed replacement:**

> **A negotiation-order experiment adapted from quantum cognition.** Record the order in which two parties settle the terms of an agreement, with the order assigned at random, and compare descriptions of the result. The QQ equality (Wang, Solloway, Shiffrin & Busemeyer, PNAS 2014) and the reciprocity test (Boyer-Kassem, Duchêne & Guerci 2016) are the natural first statistics, with one caution: published classical models satisfy the first, and most survey data fail the second, so neither separates a quantum description from a classical one. What the experiment can establish is whether the order of terms changes what is signed and what the parties do next, whether a description with few numbers forecasts orders it has not seen, and whether that description needs a quantity that carries the relation between consecutive terms. No dataset of this kind exists. §II.14 §4A and `papers/` give the models, the tests and their power.

The paragraph that follows the list in §II.9 was added in the first revision and has already been corrected to agree with this.

## What was applied (14 December 2026)

| # | Applied to | What was done | Difference from the proposal |
|---|---|---|---|
| 1 | Rust: `yfm-core`, `yfm-sim` | One lookup, `Goal::pair_weight` in `crates/yfm-core/src/model/types.rs`, tries both key orders. It replaces the lookup in `hamiltonian/dispatcher.rs` and a second copy of the same lookup in `crates/yfm-sim/src/ensemble/robustness.rs`. Four tests added. | The proposal named one place. The robustness sweep had its own copy, which the proposal missed. |
| 2 | Part II §II.8.4, §II.8.5, §II.8.7 | Population paragraph and the two summary sentences replaced. | The figures are the original runner's, on its own draws, so N = 5 and N = 8 do not move (see below). The paragraph also gives the closed-form values and the superseded figures. |
| 3 | Part II §II.8.4, §II.9 | New paragraph "Ensemble A in closed form". The open item on the critical point is replaced by the proposed text. | The §II.9 item adds what stays open: deeper trees, and weights that depend on breadth. |
| 4 | Part II §II.8.4, and §II.5, §II.8.5, §II.8.6, §II.8.7 | The sentence in Phase diagram C is replaced by the proposed wording. | The same claim was repeated in four other sentences. Each now carries the qualification, so the text does not contradict itself. |
| 5 | Part II §II.8.1 | Limitation (v) added. | It also states the closed form with equal link quality q, L · (q − q² − μ_eff), which is negative for every q once μ_eff exceeds 1/4, and says the 0.12 threshold is at N = 5. |
| 6 | Part II §II.6 | Paragraph "Prior work" with the four references. | As proposed, with one sentence on what the framework adds. |
| 7 | Part II §II.6, §II.8.4, §II.8.6 | Paragraph "What the reference implementation shows about breadth", one sentence in Phase diagram A and one clause in §II.8.6. | The proposal gave findings and no wording. The paragraphs of §II.5 and §II.6 that describe a critical breadth are unchanged: they state the theory, and the new paragraph says the simulator does not contain it. |
| 8 | Part II §II.9 | Item replaced by the proposed text. | None. |

**The population table, before and after.** Medians of 1,000 draws from the original runner (`run_sweep --axis n`), seed 20260411:

| N | classical, before | classical, now | closed form | quantum, before | quantum, now | star loses, now |
|---:|---:|---:|---:|---:|---:|---:|
| 5 | 4.32 | 4.32 | 4.20 | 7.40 | 7.40 | 100% on both |
| 8 | 14.75 | 14.75 | 14.70 | 20.02 | 20.02 | 100% on both |
| 10 | 25.28 | 25.28 | 25.20 | 31.80 | 31.80 | 100% on both |
| 11 | 23.61 | 31.56 | 31.50 | 31.13 | 38.67 | 100% on both |
| 13 | 22.13 | 46.33 | 46.20 | 31.07 | 54.50 | 100% on both |
| 20 | 39.48 | 119.79 | 119.70 | 53.08 | 131.07 | 100% on both |
| 30 | 134.41 | 284.32 | 284.20 | 152.21 | 297.75 | 100% on both |

Up to ten people every field of the runner's output is identical before and after, to the last bit. The figures in section 2 above (46.35, 119.78, 284.60) were computed on a different set of draws and differ from these in the second decimal. Part II reports the runner's.

**The earlier figures stay reproducible.** `yfm_papers::core_check::as_published` removes exactly the pair weights the old lookup missed. Run through the corrected code it returns the old results: 36 of 36 per-draw values recorded before the change are reproduced to the last bit, and `papers_core` checks the seven medians above against the values recorded before the change each time it runs.

**Checks.** The four new tests fail when the old lookup is put back (at N = 11 the complete graph counts 47 of 55 pairs) and pass with the new one. Four further tests in those crates compare against reference files at N = 5, where nothing changes. The files were not in the repository when the fix was made, so those tests could not run. They now read reference files kept with the crates, written by the corrected code, and pass.

**Phase diagram C, 15 December 2026.** The four sentences of §II.8.4 to §II.8.7 on the six mixed cells now say that the full-boost row sits at the classical break-even link cost. Those cells record a tie decided by the six draws behind each cell, not a shift of the boundary.

**Not done.** Nothing in this list is outstanding.
