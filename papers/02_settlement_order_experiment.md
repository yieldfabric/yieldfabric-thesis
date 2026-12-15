# The order in which terms are settled: an experiment

**Draft design, decision rule and simulation-based sample sizes**

*Working draft, December 2026. Nothing here has been run on people. The sample sizes and error rates come from simulation.*

## 1. Question

Two parties have to agree three terms. Does the assigned order change the proportions of pairs that leave unsigned, sign and execute, or sign and reopen? This is one joint question. It can detect differences in signing or in what follows signature. It cannot isolate a causal effect among signers, because different pairs may sign in different orders.

If it does, a second question follows: how should the dependence be described? The thesis proposes a description in which each settled term leaves the pair in a state that the next term meets, and in which part of the relation between consecutive terms is carried forward. The experiment can say whether that description forecasts well and whether it needs the carried part. It cannot say whether negotiation is "quantum". The companion note, [01_order_tests_methods.md](01_order_tests_methods.md), shows why no experiment of this kind can.

## 2. Why this has not been done

**Theory says order can matter, for strategic reasons.** Bargaining theory has studied the agenda since Fershtman (1990). Order changes who gets what when agreements are carried out as they are reached (Busch and Horstmann 1997), when the agenda signals private information (Bac and Raff 1996; Busch and Horstmann 1999) and when some issues carry a risk of breakdown (Flamini 2007). When the parties can make package offers under complete information, the package usually dominates settling issues one at a time (Inderst 2000). All of these models hold preferences fixed and stop at the agreement. The survey behind this design found no theoretical paper in which the agenda affects what happens after agreement.

**Experiments compare procedures, and rarely orders.** The well-replicated finding is that settling issues together gives better joint outcomes than settling them one at a time (Mannix, Thompson and Bazerman 1989; Weingart, Bennett and Brett 1993). Only one experiment found holds the procedure sequential and varies which issue comes first. Patton and Balakrishnan (2012) had sellers negotiate three issues with buying teams. When the seller's most important issue came first, 5 of 16 groups failed to agree. When it came last, none of 11 failed. Every failure happened on the first issue.

**Nobody has recorded settlement order as data.** The survey found no dataset in which the order of settled terms is recorded together with the outcome, and no application of the order tests from the judgment literature to negotiation.

The citations in this section come from the survey notes, except Patton and Balakrishnan (2012), whose figures were checked against the paper.

## 3. Design

### 3.1 Task

Pairs negotiate a small funding agreement between a supplier and a funder. Three terms must each be accepted or refused:

| Code | Term | Example of what is put to the pair |
|---|---|---|
| M | Milestones | Payment is released in three stages against stated deliverables |
| O | Ownership | The funder takes a stated share of what the work produces |
| R | Repayment | The advance is repaid on a stated date at a stated rate |

Each term is put as a proposal with fixed content. The pair discuss it and then each answers yes or no. A term is settled when both say yes. If either says no, the negotiation ends without agreement.

Fixed content is a deliberate restriction. It turns each term into one yes-or-no event, which is what the analysis needs. A version with open bargaining over each term is a later study.

### 3.2 Treatment

The order of the three terms. There are six orders. Each pair is assigned one at random and negotiates once.

A pair must not negotiate twice. The analysis treats negotiations as independent.

### 3.3 Outcomes

Each negotiation ends in exactly one of five outcomes.

| Code | Meaning |
|---|---|
| R1 | Refused at the first term discussed |
| R2 | Refused at the second |
| R3 | Refused at the third |
| EXEC | All three accepted. In the follow-up stage the pair carry the agreement out as written |
| EXPL | All three accepted. In the follow-up stage at least one party asks to reopen a term |

The follow-up stage comes after signing. Each party is told privately that circumstances have changed in a small, stated way and is asked to choose between "carry out as written" and "ask to reopen". The change is the same for every pair. This stage measures what the thesis calls execution against exploration.

### 3.4 What is held fixed

- The content of each term and the payoffs attached to each outcome.
- The roles, assigned at random within a pair.
- The time allowed per term.
- The channel. Text chat is preferred, because the whole exchange is then recorded.

### 3.5 What is recorded

One row per negotiation: a pair identifier, the order, the outcome. Also, for secondary analysis: the answer of each party at each term, the time taken, and the text of the discussion.

### 3.6 Optional arms

| Arm | What it adds | Cost |
|---|---|---|
| **Re-ask.** After the second term, the first is put again | A direct test of whether a settled term keeps its answer. Classical repeat-choice models predict that it always does. The frame models predict about 70% to 80% (methods note, section 4) | A separate sample; these pairs cannot be pooled with the main design |
| **AI mediator.** Half the pairs negotiate through an assistant that rewrites each message for clarity | Tests the thesis's claim that an AI tool on the link changes how terms carry over. It joins the two halves of the thesis in one design | Doubles the sample |
| **Two terms, both answers recorded.** A pair who refuse the first term are still asked the second | Allows the QQ and reciprocity tests | A separate sample. These tests cannot separate the descriptions (methods note, Table 1), so this arm is for comparison with the survey literature only |

## 4. Hypotheses and decision rule

The three tests are read in a fixed sequence. At each step reject for p < 0.05. The report displays the later tests even when the decision stops early.

| Step | Question | Test | When to stop |
|---|---|---|---|
| 1 | Are the terminal proportions the same in all six orders? | Likelihood-ratio test of homogeneity on the six orders by three outcomes | If p ≥ 0.05, no terminal difference was detected |
| 2 | Does the nine-parameter frame instrument fit the five outcomes in each order? | Deviance against the saturated description, simulated under the fitted instrument | If p < 0.05, the endpoint difference lies outside the fitted description |
| 3 | Can the frame instrument dispense with retention? | Likelihood ratio against the same instrument at zero retention, simulated under the restriction | If p ≥ 0.05, evidence for carried coherence is insufficient |

Step 1 pools R1, R2 and R3 as unsigned. The other columns are EXEC and EXPL. Under equality each order has the pooled proportions multiplied by its own sample size. With k observed categories, the chi-square reference has 5(k − 1) degrees of freedom, usually 10. An empty column is omitted. With only one category the statistic is zero and p = 1. The four-parameter model with fixed term probabilities is a separate diagnostic. It can fail even with identical signing and reopening rates in all six orders.

Steps 2 and 3 each refit 59 simulated data sets at the observed order sizes. The p-value is (1 + number of simulated statistics at least as large as observed)/60. With the strict cutoff, only 1/60 and 2/60 reject. Freeze the draw count and seed before analysis. Changing the draw count changes the rule and requires new calibration.

### What each verdict would license

Failure to reject at step 1 leaves small effects unresolved. A rejection establishes evidence of a difference in the joint distribution. If the frame instrument then fails the fit test, the coherence comparison cannot be interpreted. Passing that test leaves model uncertainty. If the last test rejects, the data favour retention within this particular family. They cannot rule out a classical memory or establish a quantum mechanism.

The report also fits an eighteen-parameter classical two-state memory with free response probabilities. It maximises the log-likelihood weighted by negotiation counts, including for unequal order sizes. Its numerical search gives an upper bound on the best attainable deviance. Its fit and the reported AIC and BIC comparisons are descriptive and do not enter the decision.

### Secondary analyses, declared in advance

1. **Forecasting an unseen order.** Fit the fixed-term, zero-retention and full frame descriptions to five orders, including all starting values derived from data. Hold the sixth order out until scoring. Report log score per pair in each order and the equally weighted mean over orders. The held-out frequencies give an in-sample scoring bound.
2. **First-term effect.** Refusal rate at the first term by which term came first. This repeats the Patton and Balakrishnan comparison with a larger sample.
3. **Reopening among signers.** Report by order the fraction of signed agreements reopened. This is descriptive because signing is itself an outcome of the assigned order. Leave this fraction undefined if no pair signs.

## 5. Sample size

Sizes below are pairs per order. A balanced design has six times that many pairs and twelve times that many participants. The [methods note](01_order_tests_methods.md) gives the models and reproduction commands.

The fixed-cutoff study uses 500 experiments per cell. It checks the frame deviance against 25.00 on 15 degrees of freedom and compares the retention statistic to the 95th percentile of 1,000 independent zero-retention frame simulations for that size. The programmed decision rule instead refits the two reference distributions to each data set. The two studies share the terminal comparison in step 1.

### 5.1 Step 1. Equal terminal distributions across orders

These are rejection rates in percent. The order-blind row measures false positives.

| World | n = 100 | n = 200 | n = 400 | n = 800 | n = 1,600 | n = 3,200 |
| --- | --- | --- | --- | --- | --- | --- |
| Illustrative negotiation, retention 0.68 | 14.8 | 27.8 | 54.6 | 90.0 | 100.0 | 100.0 |
| Illustrative negotiation, retention 0 | 9.6 | 19.8 | 33.0 | 63.6 | 92.8 | 100.0 |
| Random frames, retention 1 | 32.2 | 49.0 | 65.0 | 80.6 | 90.6 | 97.2 |
| Nearly order-blind, spread 0.15 | 7.2 | 8.2 | 7.6 | 12.0 | 19.6 | 33.0 |
| Order-blind | 5.2 | 4.4 | 5.6 | 3.6 | 5.6 | 5.4 |

At 100 pairs per order, the test detects 14.8% of the illustrative effects with retention 0.68. The chance of detecting a difference depends on the terminal proportions. Differences in refusal position alone cannot trigger this test.

### 5.2 Estimated 80% power for the fixed-cutoff sequence

| World | Pairs per order | Pairs over six orders |
| --- | --- | --- |
| Random frames, retention 0.5 | 496 | 2,976 |
| Random frames, retention 0.75 | 629 | 3,774 |
| Random frames, retention 0.25 | 787 | 4,722 |
| Illustrative negotiation, retention 0.68 | 837 | 5,022 |
| Random frames, retention 1 | 1,579 | 9,474 |
| Forty frame pair types, retention 0.75 | Not reached by 3,200 | Not reached by 19,200 |

The estimates use the first upward crossing of 80% between simulated sizes, interpolated linearly in log sample size and rounded up to whole pairs before multiplying by six. A row without a crossing gives no sample-size estimate. These simulations do not guarantee monotone power or specify a sample size for the fitted-model rule.

### 5.3 Decisions using the default analysis program

The last four columns give counts of experiments. The first three worlds at each size have zero retention.

| Pairs per order | World | Experiments | No terminal difference detected | Frame rejected | Retention unresolved | Evidence for retention |
| --- | --- | --- | --- | --- | --- | --- |
| 200 | Illustrative, retention 0 | 160 | 136 | 5 | 19 | 0 |
| 200 | Nearly order-blind | 80 | 76 | 0 | 4 | 0 |
| 200 | Random frames, retention 0 | 80 | 18 | 3 | 58 | 1 |
| 200 | Illustrative, retention 0.68 | 80 | 58 | 1 | 4 | 17 |
| 800 | Illustrative, retention 0 | 160 | 52 | 6 | 96 | 6 |
| 800 | Nearly order-blind | 80 | 76 | 0 | 4 | 0 |
| 800 | Random frames, retention 0 | 80 | 5 | 3 | 71 | 1 |
| 800 | Illustrative, retention 0.68 | 80 | 6 | 4 | 0 | 70 |
| 1,600 | Illustrative, retention 0 | 160 | 11 | 7 | 138 | 4 |
| 1,600 | Nearly order-blind | 80 | 69 | 1 | 10 | 0 |
| 1,600 | Random frames, retention 0 | 80 | 1 | 4 | 74 | 1 |
| 1,600 | Illustrative, retention 0.68 | 80 | 0 | 2 | 0 | 78 |

For the illustrative negotiation with retention 0.68, the programmed rule found evidence for retention in 17/80 at 200 (21.25%, interval 14–31%), 70/80 at 800 (87.50%, interval 78–93%) and 78/80 at 1,600 (97.50%, interval 91–99%). The intervals are approximate 95% Wilson intervals for the simulation proportions. They measure uncertainty from the finite number of experiments within each scenario. They do not cover uncertainty about which scenario represents actual negotiations.

### 5.4 Recommended plan

Use a preliminary sample of 100 pairs per order (600 pairs) to check feasibility, measure terminal proportions and estimate plausible effect sizes. Publish those estimates regardless of significance. An inconclusive pilot alone is a poor reason to rule out order effects.

For an independent confirmatory sample, choose a minimum meaningful difference in terminal outcomes and decide whether the target is step 1 or the whole sequence. Simulate the chosen rule across plausible scenarios, including heterogeneous pairs, and check its false-positive rate. The supplied `papers_calibration` runs the four scenarios above. A study-specific fit requires changing its data generator. Freeze the sample size, decision rule, seed and draw count before collecting confirmatory data.

If the illustrative negotiation is the planning scenario, 800 pairs per order (4,800 pairs) is the first of the three tested sizes with an observed positive rate above 80% for the programmed sequence. Its simulation interval includes values below 80%. Run more experiments around the target before committing to a field sample. The pilot and confirmatory samples must be disjoint.

## 6. Threats to the design

| Threat | Effect | Response |
|---|---|---|
| Pairs differ from one another | A single frame may fail the fit test as the sample grows, even when individual pairs carry coherence | Report the fit test. Record covariates that could define pair types. A mixture model is a later extension |
| Discussion between terms | The model treats what happens between two settlements as one loss of coherence. Free talk may do more | Fix the time per term. Record the text. A fit failure at step 2 is the signal |
| An imposed order | Real negotiators choose their agenda, and the choice is informative (Busch and Horstmann 1999) | State the result as one about imposed orders. An arm with a chosen agenda is a separate study |
| Fixed-content terms | Real terms are bargained, not accepted or refused | Deliberate. It is what makes each term one event |
| Students as participants | The one earlier experiment used business students with one population | Use practitioners where possible. Report the population |
| Rare outcomes | A small expected count can distort the chi-square approximation at step 1 | Inspect the expected counts and the warning for counts below five. Validate the primary reference law at the planned sizes before freezing the design. Only steps 2 and 3 use simulated p-values |
| Trying several models after seeing the data | Any data can be fitted by some classical model with enough numbers | The three descriptions, the rival and the rule are fixed here, before data |

## 7. Running the analysis

The data file has one row per negotiation and a header:

```
dyad_id,order,outcome
D00001,MRO,R1
D00002,ORM,EXEC
```

`order` is the three letters in the order the terms were discussed. `outcome` is one of `R1`, `R2`, `R3`, `EXEC`, `EXPL`.

```bash
# analyse a data set (writes report.md and report.json)
cargo run --release -p yfm-papers --bin papers_analyze -- data.csv out/

# make a synthetic data set to rehearse on: pilot, pilot-dephased, order-blind or history
cargo run --release -p yfm-papers --bin papers_synth -- data.csv pilot 400
```

Use a distinct nonempty pair ID for each negotiation and include all six orders. An absent order stops analysis. A repeated ID produces a warning because the program still treats rows as independent. Resolve such violations before interpreting the report. The defaults are 59 draws and seed 20260411.

### Rehearsal on synthetic data

Four synthetic data sets of 400 pairs per order were analysed with the defaults. After a stopping decision, subsequent p-values are shown only as diagnostics and the retention estimate is omitted here. Its interval in the first row gives the fitted-model simulation percentiles.

| How the data were made | Step 1 deviance (p) | Step 2 deviance (simulated p) | Step 3 statistic (simulated p) | Fitted retention (5th to 95th percentile) | 18-number classical fit: deviance (p) | Verdict |
|---|---|---|---|---|---|---|
| Illustrative negotiation, retention 0.68 | 21.45 (0.018) | 8.99 (0.850) | 22.18 (0.017) | 0.708 (0.633 to 0.762) | 4.45 (0.616) | Evidence for retention within the frame family |
| The same with retention 0 | 16.24 (0.093) | 11.89 (0.700) | 0.00 (1.000) | — | 3.52 (0.742) | No terminal difference detected |
| Order-blind | 12.50 (0.253) | 13.23 (0.567) | 0.13 (0.450) | — | 5.12 (0.528) | No terminal difference detected |
| Classical first-order history | 259.51 (< 0.001) | 231.06 (0.017) | 57.18 (0.017) | — | 37.52 (< 0.001) | Difference outside the frame model |

In the first row the eighteen-parameter classical memory also fits. In the second, the fixed-term diagnostic has deviance 886.50, yet the randomized endpoint comparison gives p = 0.093. The latter determines the stopping decision. The final row fails the fit test at step 2, so its small step-3 p-value cannot support a claim about retention.

## 8. Before pre-registration

- [ ] Write the content of the three terms and the payoffs, and test them on a few pairs for comprehension.
- [ ] Fix the follow-up stage: the stated change of circumstances and the two choices.
- [ ] Decide which optional arms to run.
- [ ] Fix the stage-1 sample and the stopping rule.
- [ ] Read Busemeyer, Asano and Lu (2024), "Explaining interference effects in prisoner dilemma games", *Experimental Economics* 27(4). It brings question-order reasoning to a strategic game and is the nearest neighbouring work found. Its full text could not be opened, so this draft has not been checked against it.
- [ ] Freeze the analysis program, draw count, seed, target effect, sample size and handling of sparse outcomes.
- [ ] Ethics approval and consent wording.

## Sources

Read for this design:

- Patton, C. and Balakrishnan, P. V. (2012). Negotiating when outnumbered: agenda strategies for bargaining with buying teams. *International Journal of Research in Marketing* 29(3), 280–291.

Taken from the working notes behind the [literature survey](../reports/Thesis%20novelty%20and%20prior%20work.md), where each is listed with its link and with a note of whether it could be opened. The notes quote the papers at length and are not part of this repository:

- Bac, M. and Raff, H. (1996). Issue-by-issue negotiations: the role of information and time preference. *Games and Economic Behavior* 13(1), 125–134.
- Busch, L.-A. and Horstmann, I. (1997). Bargaining frictions, bargaining procedures and implied costs in multiple-issue bargaining. *Economica* 64(256), 669–680.
- Busch, L.-A. and Horstmann, I. (1999). Signaling via an agenda in multi-issue bargaining with incomplete information. *Economic Theory* 13(3), 561–575.
- Fershtman, C. (1990). The importance of the agenda in bargaining. *Games and Economic Behavior* 2(3), 224–238.
- Flamini, F. (2007). First things first? The agenda formation problem for multi-issue committees. *Journal of Economic Behavior & Organization* 63(1), 138–157.
- Inderst, R. (2000). Multi-issue bargaining with endogenous agenda. *Games and Economic Behavior* 30(1), 64–82.
- Mannix, E., Thompson, L. and Bazerman, M. (1989). Negotiation in small groups. *Journal of Applied Psychology* 74(3), 508–517.
- Weingart, L., Bennett, R. and Brett, J. (1993). The impact of consideration of issues and motivational orientation on group negotiation process and outcome. *Journal of Applied Psychology* 78(3), 504–517.
