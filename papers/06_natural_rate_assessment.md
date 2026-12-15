# Innovation and the natural rate: what could be published

*Assessment, December 2026, of the working paper "Innovation, Economic Alignment and the Endogenous Natural Rate of Interest" (draft 1.0, 14 December 2026; [PDF](natural_rate/Innovation-and-the-Natural-Rate.pdf), [source](natural_rate/Innovation-and-the-Natural-Rate.tex)). It rests on an independent rebuild of the paper's economy in Rust, written up as [§II.15](../PART_II_NATURAL_RATE.md), and on a survey of five strands of literature ([report](../reports/Innovation%20search%20and%20real%20interest%20rates.md)).*

## Verdict

The paper is correct. Every proposition was re-derived without finding an error, and all 221 comparisons with the numbers it prints or stores agree with a separate program. It is also unusually candid: it gives its own counterexamples, proves that its quantum-style instrument has an exact classical equivalent, and says that priority is open.

As written it would not be accepted by an economics journal, for three reasons.

1. **The headline does not survive its own extensions.** The fall in the one-year rate is the smallest of three effects on that rate. It is the only one left when the limit on projects binds in both states. In the benchmark it is gone at two years' maturity, and it reverses if an opening pays within the year.
2. **No number is estimated.** The primitives are chosen by hand, and the paper's change of procedure moves no yield by more than three and a half basis points in the benchmark.
3. **The instrument adds nothing to the economics.** The economy uses one probability from it. The paper proves this.

Three things in it are worth carrying forward.

| Piece | What it is | Standing |
|---|---|---|
| A theory note on search, implementation and the yield curve | A capacity-limited choice between improving the technology in use and searching for a new one, priced exactly | Publishable after reframing, as a short theory paper in a field journal. Not as a result about the natural rate. |
| An experiment on when a classification is requested | Randomise a private classification before or after a design discussion, with a no-classification arm | New design. Belongs with the experiment already planned in [02](02_settlement_order_experiment.md). Needs participants. |
| The reading of the average slope as two entropies, tied to a capacity limit | An application of a known identity | A proposition inside the theory note. Too close to published results to stand alone. |

## 1. Result by result

| Result of the working paper | Correct? | In print already? | Robust? | Verdict |
|---|---|---|---|---|
| Unique value and policy (Proposition 1) | Yes | Standard method | Yes | Needed, not a contribution |
| Prices support the plan (Proposition 2) | Yes | Standard | Planner only | Needed, not a contribution |
| Threshold on the procedure below which nothing is searched (Proposition 4) | Yes | The type of condition is known (exploration thresholds; zero research at a corner). The closed form for this search technology was not found. | Yes | A lemma |
| A better procedure lowers the premium for being open and raises search (Proposition 5) | Yes | The value pair is standard. The comparative static was not found stated. | Yes under log utility | A lemma with a clean reading (§II.15 §4) |
| Stationary growth rises (Proposition 6, first part) | Yes | The direction is standard | Yes: every pair with search under either timing (1,052 and 1,000) | Keep. The reason is that the planner searches below the growth maximum (§II.15 §5). |
| The legacy one-year rate falls (Proposition 6, second part) | Yes under its conditions | Not found. The usual sign in flexible-price models is the opposite. | No. See §2. | New but narrow. Restate as a twist at the gestation lag. |
| Mean short rate and limiting yield rise | Yes | The direction is standard | Yes: all 1,052 pairs | Keep as the main rate result |
| Limiting yield is minus the log of the largest root | Yes | Yes, since 1989 | — | Cite |
| Gap between mean short rate and limiting yield, $J(v)-J(b)$ | Yes | In general form, yes (horizon dependence; permanent and transitory parts of the kernel) | — | Cite, and state as two entropies |
| Matched economy with fixed switching (Table 3) | Yes | A related first-order result is in a 2020 paper | — | Useful identification device. Credit the precedent. |
| Classical equivalence of the instrument (Proposition 7) | Yes | Implied by a general result in an April 2026 preprint | — | State once. Not a contribution. |
| Four-cell order experiment | Design is sound | No such experiment found | Identifies less than stated. See §3. | Run it, with a third arm |
| Three-dose verification experiment | Yes | No dose-response of this kind found | — | Run it |

## 2. What the rebuild adds to the paper

**The change in the one-year rate has three parts, and Proposition 6 isolates the smallest.** The legacy rate obeys $1/R_0=\beta\,\mathbb E[G_0^{-\gamma}]\,[1+p(\rho-1)]$ with $\rho=(s_0/s_1)^\gamma$. A better procedure moves it by displacing implementation, by changing today's consumption share, and by changing the chance of moving to a state with a different consumption share. With both limits binding the last two are zero. Otherwise they are ten to a hundred times larger than the first and usually of opposite sign.

| Capacity limit | Pairs with search | Rate falls | Unchanged | Rises |
|---|---:|---:|---:|---:|
| Binds in both states | 411 | 384 | 27 | 0 |
| Binds in the legacy state only | 6 | 0 | 0 | 6 |
| Legacy limit changes status | 14 | 6 | 0 | 8 |
| Legacy limit slack under both procedures | 621 | 535 | 0 | 86 |

The paper reports 925 falls. Only 384 of them come from the mechanism of Proposition 6.

**The sign turns twice with capacity alone.** At a capacity of 12% the legacy rate changes by −0.33 basis points, at 13% by +4.02, at 14% by −6.80.

**The timing of payment reverses the benchmark sign.** In the benchmark the two-year yield from a legacy start rises by 2.98 basis points while the one-year yield falls by 0.47. If an opening found this year pays within the year, the one-year rate rises by 2.93 basis points in the benchmark and rises in 882 of 1,000 grid pairs. The other 118 include 38 falls among 254 log-utility cases with both limits binding and 31 among 312 cases with both limits slack. Each classification applies under both procedures.

**The planner searches less than would maximise growth.** Its weight on the growth gain from an opening is $1/(1/\beta-\varphi+p)$ where long-run growth uses $1/(1-\varphi+p)$. This is why a better procedure always raises growth, and it is the cleanest new statement in the model.

**The two orders are one classification and none.** A classification before any discussion has nothing to act on. The paper's "order effect" is the effect of asking for a classification after the first discussion.

### A correction to the survey's framing

The literature survey was written from the description of the results, without these numbers. It suggests that a binding limit is what produces the reversed sign and that slack capacity returns the usual one. Under lagged timing the rate still falls in 535 of 621 pairs with slack legacy capacity under both procedures. The 14 pairs in which the legacy limit changes status account for another six falls. What mostly returns the usual sign is the timing: the rate rises in 882 of 1,000 pairs when an opening pays within the year. The organising idea for a paper is the lag between finding a technology and being paid by it, with the limit deciding which of three channels is active.

## 3. The experiment

With $u=\cos a\cos b$ and $w=\sin a\sin b$ the four cells are $(1-u\pm w)/2$ and $(1-u\pm hw)/2$. Three numbers describe four cells. The design tests one equality, that both orders have the same average over the two framings, and one range, that the ratio of contrasts lies between 0 and 1. A mixture in which a classified team ignores the direction of the final discussion with probability $1-h$ reproduces the cells exactly. The design can reject the instrument and the mixture together. It cannot prefer one to the other.

A third arm with no classification makes the test sharper, because the instrument says it must equal the classify-first arm. Group-decision studies suggest that early positions do harm, which is the opposite prediction, although in those studies the positions were disclosed.

| Purpose | Teams per cell |
|---|---:|
| Reject "a classification changes nothing" at the benchmark retention of 0.68 | about 100 (88 by the delta method) |
| Detect the benchmark order effect of 0.106 in one framing | 296 |
| The same if the retention is 0.9 | 2,882 |
| Detect a shift of 0.10 in the average answer (the equality) | 510 |
| Detect a difference of 0.10 between no classification and classifying first | 333 |

The nearest laboratory evidence, on a categorisation before an individual choice, finds a pooled effect of 0.035 for one stimulus type and none for the other. If the effect in teams is of that size, the experiment needs thousands of teams.

## 4. What a referee would ask

| Question | Can we answer it now? |
|---|---|
| Why does the short rate fall here when it rises in the standard models of news and investment shocks? | Yes. The binding limit stops consumption from responding today, and the lag keeps the opening from raising output before the bond matures. §II.15 §6 gives the split and the timing variant. |
| Does it hold outside log utility? | Partly. With both limits binding the rate falls in 128 of 139 pairs at risk aversion 2 and 32 of 35 at 4, and never rises. There is no proof for those cases. |
| How often does the limit bind? | No. The evidence on whether research inputs are in fixed supply is mixed. |
| Is the economy calibrated? | No. |
| Does it survive decentralisation? | No. It is a planner's economy. An inventor who keeps half the prize does about half the search. |
| What is the empirical counterpart? | Weak. One study finds that the real short rate falls and the slope steepens after news about future productivity, but the long rate does not rise, the authors attribute the result to monetary policy, and the sign depends on the price index. |
| Why the quantum notation? | It is not needed for any result in the economy. |
| Is the entropy identity new? | No. It is the infinite-horizon case of a published identity. |

## 5. A plan

**Paper A. Search, implementation and the yield curve.** A short theory paper. Its propositions, in order:

1. The premium for being open and the threshold on the procedure.
2. The return to search rises by the fraction $S/(S+\beta p)$ of an improvement in the procedure.
3. The planner searches below the growth-maximising level; growth, the mean short rate and the limiting yield rise.
4. The exact three-part split of the short-rate response. In the lagged benchmark, displacement lowers the one-year rate and the curve twists. Same-year payment reverses that benchmark result. Show the exceptions on the grid.
5. The average slope of the curve is the difference of two entropies and changes sign with the limit.

State the instrument in its two-number classical form or replace it with a probability. Drop "natural rate" from the title unless a monetary block is added. A realistic target is a field journal that accepts closed-form theory. The top finance and monetary journals would require an estimated version and an empirical counterpart, which this model cannot yet supply.

**Paper B. The classification-timing experiment.** Add it as a module to the design in [02](02_settlement_order_experiment.md): three arms (none, first, after the first discussion), two framings, a pre-registered equality and range, and a classical baseline. Frame it as a comparison of mechanisms. Sequential choice data cannot show non-classicality.

**Not a paper.** The magnitudes, the label "economic Hamiltonian" for what is a Lagrangian with multipliers, and the entropy identity alone.

## 6. Suggested edits to the working paper

1. Retitle, and state the rates as real rates of a flexible-price economy.
2. Restate Proposition 6 as the displacement channel, add the three-part split, and report the two-year yield beside the one-year.
3. Report Table 6 by regime, so that falls from displaced implementation are separated from falls with slack capacity.
4. State the timing assumption as an assumption and show the same-year variant.
5. Say that the classify-first order equals no classification, and describe the comparison accordingly.
6. Credit the limiting-yield result to Backus, Gregory and Zin (1989) and Martin and Ross (2019), the entropy identity to Backus, Chernov and Zin (2014) and Alvarez and Jermann (2005), the threshold to Manso (2011) and Barlevy, and the matched control to Benigno, Foerster, Otrok and Rebucci.
7. State the experiment's content as one equality and one range, add the third arm, and give the sample sizes.
8. Call the constrained one-step objective a Lagrangian.

**Applied.** Version 1.1 of the paper makes all eight edits: [`natural_rate/Innovation-and-the-Real-Rate.tex`](natural_rate/Innovation-and-the-Real-Rate.tex). The changes, and the choices made in applying them, are listed in [`natural_rate/REVISION-NOTES.md`](natural_rate/REVISION-NOTES.md). Its eight new tables and 69 numerical macros are written by the Rust program `natrate_tables`. The revised source compiled with Tectonic. Version 1.0 is kept as received.

## 7. What was and was not verified

- **Verified by computation.** All seven propositions at the benchmark and over the grid; 221 comparisons with the paper's printed and stored numbers; its 1,458-row robustness table on seven columns to 9e-13; global optimality of the solution against a lattice of feasible choices; the extensions of §2 and §3. The crate has 30 tests.
- **Not run.** The paper's own Python package, because this workstation has no numerical Python libraries. The Rust rebuild is independent of it and was compared with its stored outputs. The figures in the PDF were not inspected.
- **Literature.** Every statement that something was "not found" is a search result, in several cases from a single query. The published versions of several papers could not be opened and were read as working papers. Backus, Gregory and Zin (1989) and Friedland and Karlin (1975) are cited from later papers that restate them. A 2016 paper on repeated judgments, which could be a precedent for the retention parameter, could not be opened. The survey lists these gaps in full.

## Reproducing the numbers

```bash
cargo test --release -p yfm-natrate
cargo run --release -p yfm-natrate --bin natrate_replicate   # results/natrate/replication.md
cargo run --release -p yfm-natrate --bin natrate_extend      # results/natrate/extensions.md
cargo run --release -p yfm-natrate --bin natrate_tables      # results/natrate/tables/, read by version 1.1 of the paper
```
