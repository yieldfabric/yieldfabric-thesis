# What the order of answers can and cannot show

**Two-question tests, a three-term test and their classical rivals**

*Working draft, December 2026. All results are proved in the text or simulated; there is no field data. Programs and seeds are in section 9.*

## Summary

Tests on the order of two questions are used as evidence for quantum models of judgment. The thesis proposes to carry them over to negotiation, where the "questions" are the terms two parties settle. This note asks what such tests can establish. It has four results.

1. **The two-question tests do not separate quantum from classical descriptions, in either direction.** In eleven simulated worlds the QQ equality holds in four quantum-style worlds and three classical ones, and fails in the instrument the thesis itself proposes. Reciprocity fails for sharp quantum pairs as soon as pairs differ from one another. That classical models can pass the QQ equality is known, and so is the fact that unsharp measurements can fail it. The table of error rates and power is new as far as we found.
2. **Three small identities explain the table.** (a) Loss of coherence between two sharp tests leaves both restrictions intact whenever the loss is symmetric. (b) The quantum-instrument model of Ozawa and Khrennikov (2021) and the classical repeat-choice model of Kellen, Singmann and Batchelder (2018) give the same family of two-question laws. (c) The sharp two-dimensional model is a classical "the second answer agrees with the first with a fixed probability" model plus one inequality.
3. **Three terms in six orders let us ask whether a frame description needs retention.** First test whether the joint distribution of signing and subsequent outcomes differs by order. Then check the fit of the frame instrument and test its zero-retention restriction. With 200 pairs per order, the programmed rule detected carried coherence in 17 of 80 illustrative experiments. The endpoint comparison can be the limiting step.
4. **That test measures economy of description and nothing more.** A classical two-state memory with free response probabilities, eighteen numbers, imitates the coherent model. At the illustrative negotiation's own retention the estimated lower bound is 75,273 pairs per order. Across the partial retentions tested in Table 6, the smallest such estimate is 23,827. In random coherent worlds the median is about 2,000 to 3,700.

The general fact behind result 4 is a theorem of Tull and Ozawa (2026): any sequential decision data admit a classical instrument model. What this note adds is how many numbers the classical model needs in a concrete design, and how much data would separate it.

## 1. Setting

Two terms, A and B, are put to a pair of negotiators in one of two orders. Each term is accepted or refused, and both answers are recorded. An experiment with n pairs per order yields two tables of four counts.

Four tests are in use.

| Test | Null hypothesis | Statistic used here |
|---|---|---|
| Order effect | The joint law of the two answers is the same in both orders | Chi-square for homogeneity, 3 degrees of freedom |
| QQ equality (Wang and Busemeyer 2013) | The probability that the two answers differ is the same in both orders | Difference of two proportions |
| Reciprocity | P(B yes given A yes, A first) = P(A yes given B yes, B first) | Difference of two conditional proportions |
| Grand reciprocity (Boyer-Kassem, Duchêne and Guerci 2016) | P(B yes given A yes), P(B no given A no), P(A yes given B yes) and P(A no given B no) are all equal | Chi-square for homogeneity of four proportions, 3 degrees of freedom |

All tests are run at the 5% level.

The QQ equality holds for any two projective measurements on any state, with nothing happening between them. Grand reciprocity holds when the two measurements are sharp tests onto single directions of a two-dimensional state.

## 2. Eleven worlds

Each world is a rule that produces the two joint laws. A fresh world is drawn for every simulated experiment, so each cell below averages over the family.

**Quantum-style worlds.** The state is a vector in the plane spanned by "carry out as written" and "reopen". Each term has a frame, a direction in that plane.

- *Sharp.* Each term is a projective test onto its frame.
- *Sharp, forty pair types.* Forty kinds of pair, each sharp, each with its own frames and arriving state. An experiment samples pairs at random.
- *Unbiased error.* Sharp tests, with each recorded answer flipped with the same small probability whatever the answer.
- *Sharp, coherence partly lost.* Between the two terms the component of the state across the verdict axis is multiplied by a retention between 0 and 1.
- *One-sided instrument.* The instrument of §II.14 §4A. Acceptance keeps a fraction of the rejected component: "yes" acts as P₊ + √(1−κ)·P₋ and "no" as √κ·P₋, where P₊ and P₋ project onto the frame and its opposite and κ is the sharpness. Coherence is partly lost between terms.

**Classical worlds.**

- *One-sided instrument, dephased.* The same with all coherence removed before and between the terms. This is a two-state hidden Markov model.
- *Repeat-choice M1.* Each pair holds a latent pair of answers. The first answer is read from it. With some probability the second answer is then tied to the first, repeating it or opposing it; otherwise it is read from the latent pair. The probabilities depend on the latent pair. This is the first model of Kellen, Singmann and Batchelder (2018), by our reading (see section 8).
- *Repeat-choice M1, forty pair types.*
- *Repeat-choice M2.* The same, with the probabilities depending on the first answer given and the latent answer to the second question, whichever question came first.
- *Full history.* The two joint laws are unrelated. A classical respondent who remembers which question came first can produce any such pair.
- *Order-blind.* The two answers are independent and do not depend on the order.

### Table 1. Rejection rates at the 5% level

4,000 simulated experiments per cell. Cells read order effect / QQ equality / reciprocity / grand reciprocity, in percent. The three middle columns are population values averaged over the worlds drawn: the total-variation distance between the two orders, and the absolute sizes of the QQ and reciprocity gaps.

| World | Classical? | Distance between orders | QQ gap | Reciprocity gap | n = 100 | n = 400 | n = 1,600 | n = 6,400 |
|---|---|---|---|---|---|---|---|---|
| Sharp | no | 0.269 | 0.000 | 0.000 | 79 / 4 / 5 / 5 | 89 / 5 / 5 / 4 | 94 / 5 / 5 / 5 | 97 / 5 / 5 / 5 |
| Sharp, forty pair types | no | 0.225 | 0.000 | 0.028 | 82 / 5 / 9 / 12 | 96 / 5 / 14 / 35 | 99 / 5 / 37 / 75 | 100 / 5 / 61 / 93 |
| Unbiased error | no | 0.048 | 0.000 | 0.149 | 14 / 5 / 45 / 88 | 32 / 5 / 70 / 98 | 59 / 5 / 85 / 99 | 77 / 5 / 92 / 100 |
| Sharp, coherence partly lost | no | 0.311 | 0.000 | 0.000 | 90 / 5 / 6 / 4 | 96 / 5 / 5 / 4 | 99 / 5 / 5 / 4 | 100 / 5 / 5 / 5 |
| One-sided instrument | no | 0.118 | 0.035 | 0.119 | 65 / 13 / 49 / 88 | 89 / 29 / 70 / 98 | 97 / 54 / 84 / 100 | 99 / 75 / 91 / 100 |
| One-sided instrument, dephased | yes | 0.020 | 0.010 | 0.103 | 8 / 5 / 37 / 95 | 18 / 7 / 63 / 100 | 42 / 14 / 79 / 100 | 61 / 30 / 90 / 100 |
| Repeat-choice M1 | yes | 0.077 | 0.000 | 0.170 | 28 / 5 / 42 / 74 | 56 / 5 / 66 / 93 | 79 / 5 / 82 / 98 | 91 / 6 / 92 / 99 |
| Repeat-choice M1, forty pair types | yes | 0.058 | 0.000 | 0.155 | 18 / 5 / 36 / 70 | 47 / 5 / 62 / 91 | 77 / 5 / 80 / 97 | 92 / 6 / 90 / 99 |
| Repeat-choice M2 | yes | 0.084 | 0.027 | 0.155 | 29 / 10 / 37 / 73 | 57 / 19 / 61 / 92 | 81 / 33 / 78 / 98 | 93 / 49 / 89 / 100 |
| Full history | yes | 0.388 | 0.232 | 0.296 | 94 / 67 / 64 / 93 | 99 / 83 / 80 / 99 | 100 / 91 / 90 / 100 | 100 / 95 / 95 / 100 |
| Order-blind | yes | 0.000 | 0.000 | 0.204 | 5 / 5 / 49 / 82 | 5 / 5 / 73 / 95 | 5 / 4 / 87 / 99 | 5 / 5 / 94 / 100 |

### What the table shows

- **The QQ equality sorts the worlds by something other than quantum against classical.** It holds exactly in four quantum-style worlds and in three classical ones. It fails in the one-sided instrument, which is quantum, and in three classical worlds.
- **Reciprocity is a test of sharpness and of sameness.** It holds in exactly two rows: sharp tests in a population of identical pairs, with or without loss of coherence. Forty sharp pair types are rejected by grand reciprocity in 35% of experiments at 400 pairs per order and 93% at 6,400.
- **Passing both tests does not exclude a classical account.** Section 3.3 gives a classical model that passes both by construction.
- **The tests have low power against the classical alternative closest to the thesis's instrument.** The dephased one-sided instrument is rejected by the QQ test in 7% of experiments at 400 pairs per order and 30% at 6,400.

As a check on the classical models, the second repeat-choice model with flat priors puts 95% of QQ gaps within ±0.224 here, against a published ±0.22, and within ±0.112 when the dependence probability is at most one half, against a published ±0.11.

## 3. Three identities

### 3.1 Symmetric loss between sharp tests keeps both restrictions

Let the state be a qubit with Bloch vector r. Let the two tests be sharp, along unit vectors a and b. Between them let a channel act on Bloch vectors as v → Dv + t.

After the answer "yes" to A the state is a, whatever r was, and after "no" it is −a. So

- P(B yes given A yes) = ½(1 + b·Da + b·t),
- P(B no given A no) = ½(1 + b·Da − b·t).

If the channel is unital, t = 0, and the probability that the second answer agrees with the first is ½(1 + b·Da) whatever the first answer and whatever the state. In the other order it is ½(1 + a·Db). The two are equal for every a and b exactly when D is a symmetric matrix.

**Remark 1.** *For sharp tests on a qubit separated by a unital channel with symmetric D, the QQ equality and grand reciprocity hold for every state.* Dephasing about any axis and depolarising are of this kind.

Three things break it. A rotation between the questions makes D asymmetric. A channel that is not unital adds ½[(b·t)(a·r) − (a·t)(b·r)] to the QQ statistic. And a soft acceptance, as in the one-sided instrument, makes the state after "yes" depend on r.

The remark corrects a statement in the first version of §II.14 §4A, which said that loss of coherence breaks both restrictions. For the one-sided instrument, what breaks them is the asymmetry between acceptance and refusal.

We did not find Remark 1 stated in the literature. It is elementary, and it may be known.

### 3.2 A quantum-instrument model and a classical model that coincide

Ozawa and Khrennikov (2021) construct quantum instruments from commuting observables that reproduce three effects together: an order effect, the QQ equality, and exact repetition of an answer when a question is asked again. In their model a respondent has a belief about each question and a third variable γ with three values. Answering one question leaves the belief about the other alone (γ = 0), sets it to the opposite of the answer (γ = 1) or sets it to the answer (γ = 2). The statistics depend only on a probability distribution over the 2 × 2 × 3 = 12 combinations, which has 11 free numbers.

The first repeat-choice model of Kellen, Singmann and Batchelder (2018), as we read it, has a latent pair of answers s, a probability d(s) that the second answer is tied to the first, and a probability q(s) that a tied answer repeats the first. That is 3 + 4 + 4 = 11 free numbers.

**Remark 2.** *On two-question data the two models are the same family, under the correspondence*

P(γ = 0 given s) = 1 − d(s), P(γ = 2 given s) = d(s)·q(s), P(γ = 1 given s) = d(s)·(1 − q(s)).

In both, the probability that the two answers agree is the sum over s of P(s)·[(1 − d(s))·(s is an agreeing pair) + d(s)·q(s)]. The expression does not mention the order, so the QQ equality holds for every parameter value. The joint laws still differ between orders, because the first answer is read from a different coordinate of s.

So the model offered as a quantum account of the QQ equality and the model offered as a classical account of it make the same predictions for this design.

The authors of the instrument model have discussed its status themselves. Fuyama, Khrennikov and Ozawa (2025) point out that its observables commute, that "from the traditional viewpoint, such models should be treated as classical", and that they locate what is non-classical in the state updates, which do not commute. Tull and Ozawa (2026) describe it as a simple deterministic classical instrument model. Neither paper mentions the repeat-choice models, and we found no reference to Kellen et al. in Ozawa and Khrennikov (2021). The specific correspondence above therefore appears not to have been noted. We read the first of these papers in full and the introduction of the second.

### 3.3 The sharp two-dimensional model is a classical model plus one inequality

With sharp tests on a qubit and nothing between them, write

- x = 2·P(A yes, A first) − 1 = a·r,
- y = 2·P(B yes, B first) − 1 = b·r,
- c = a·b, so the second answer agrees with the first with probability p = ½(1 + c).

The two joint laws are functions of (x, y, p) alone. A state r with the required projections exists if and only if

x² + y² − 2xyc ≤ 1 − c².

Now take a classical respondent whose first answer is "yes" with probability ½(1 + x) if asked A and ½(1 + y) if asked B, and whose second answer agrees with the first with probability p. This model produces the same joint laws for every x and y in [−1, 1] and every p.

**Remark 3.** *The set of two-question laws of the sharp qubit model is the set of laws of the classical agree-with-probability-p model, cut down by the inequality above.*

Two-question data can therefore refute the sharp qubit model, by violating grand reciprocity or the inequality. They cannot favour it over the classical model, which fits whenever the quantum model does.

## 4. Asking a term twice

One two-term design does separate some of the worlds by construction: ask A, then B, then A again. In the repeat-choice and belief-update models the second answer to A repeats the first with probability one. In the frame models it does not.

| World | Probability that A gets the same answer twice: mean | 5th to 95th percentile over 20,000 worlds |
|---|---|---|
| Sharp | 0.751 | 0.503 to 0.997 |
| Unbiased error | 0.693 | 0.576 to 0.851 |
| Sharp, coherence partly lost | 0.688 | 0.502 to 0.956 |
| One-sided instrument | 0.790 | 0.637 to 0.924 |
| One-sided instrument, dephased | 0.700 | 0.532 to 0.854 |
| Repeat-choice and belief-update models | 1 | by construction |

Khrennikov, Basieva, Dzhafarov and Busemeyer (2014) raised this as a problem for sharp quantum models of surveys, where respondents do repeat themselves. In a negotiation the prediction is less clear. A term that is reopened after another has been settled may well get a different answer, and that would count against the repeat-choice family. It would not count for a quantum mechanism: the dephased instrument, which is classical, gives 0.700.

## 5. A three-term test

### 5.1 Design and models

Three terms are settled in one of the six possible orders. A negotiation ends in one of five outcomes: refusal at the first, second or third term, or signature followed by the agreement being carried out as written or reopened. Each pair negotiates once, in one order. Six orders with four free probabilities each give 24 free cell probabilities.

The primary comparison pools the three refusal positions into one unsigned outcome and retains execution and reopening as separate outcomes. For order i with nᵢ pairs, the expected count Eᵢⱼ is nᵢ times the pooled proportion in category j. Compare G² = 2 Σ Oᵢⱼ log(Oᵢⱼ/Eᵢⱼ) over positive counts to a chi-square reference with 5(k − 1) degrees of freedom, where k is the number of categories observed anywhere. Usually k = 3. With only one observed category, G² = 0 and p = 1. Sparse expected counts weaken the approximation.

Consider 100 pairs in each order with identical counts of 50, 16 and 8 refusals followed by 13 executions and 13 reopenings. These are the expected counts for equally many pairs with independent term acceptance probabilities 0.2 or 0.8 and a reopening chance of one half. All six terminal distributions are identical. Their comparison gives G² = 0 and p = 1. A model that requires one fixed acceptance probability for each term gives deviance 57.43 on 20 degrees of freedom. Its rejection alone cannot establish an effect on signing or reopening.

We also fit three descriptions by maximum likelihood using all five outcome categories. The first is a diagnostic. The last two are nested.

| Description | Free numbers | What it says |
|---|---|---|
| Order-blind | 4 | Each term has its own acceptance probability, and reopening has one probability, whatever the order |
| Frame instrument, no carried coherence | 8 | The one-sided instrument with retention fixed at zero. Between terms it is a classical two-state memory. The first answer depends on the arriving state through the term's frame |
| Frame instrument | 9 | The same with the retention free |

The eight numbers are the arriving state (two), a frame for each term (three) and a sharpness for each term (three).

The last two descriptions differ by one parameter. Under the null, retention is at the boundary of its range. With the other parameters identified and the usual regularity conditions, the reference law for the likelihood ratio is an equal mixture of zero and a chi-square with one degree of freedom (Self and Liang 1987), with 95th percentile 2.71. We estimate a critical value at each size using 1,000 zero-retention frame experiments. Section 5.5 instead simulates from the model fitted to each data set.

### 5.2 The test alone misleads in two worlds

Table 2 gives rejection rates in percent for the retention test alone. The cutoffs for the six sample sizes, in order, are 2.85, 2.68, 2.61, 2.27, 2.50, 2.56. Each cell uses 500 new experiments. Here and below n counts pairs per order.

| World | n = 100 | n = 200 | n = 400 | n = 800 | n = 1,600 | n = 3,200 |
| --- | --- | --- | --- | --- | --- | --- |
| Random frames, retention 0 | 6.4 | 5.0 | 7.0 | 6.4 | 4.2 | 6.0 |
| Illustrative negotiation, retention 0 | 10.0 | 11.0 | 10.2 | 8.4 | 7.8 | 6.0 |
| Forty classical pair types, spread 0.2 | 4.4 | 3.8 | 3.6 | 5.6 | 4.4 | 7.0 |
| Forty classical pair types, spread 0.5 | 5.8 | 5.2 | 4.0 | 9.8 | 8.4 | 9.2 |
| Nearly order-blind, spread 0.15 | 10.4 | 12.0 | 11.4 | 14.6 | 10.8 | 10.6 |
| Order-blind | 16.2 | 19.8 | 20.8 | 22.2 | 22.8 | 20.2 |
| Classical first-order history | 61.6 | 60.4 | 69.0 | 70.8 | 68.6 | 69.2 |

When outcomes are order-blind, the frames are poorly identified and this test alone rejects in 16.2% to 22.8% of experiments. Under classical first-order history, the retention parameter can absorb the misfit of the frame model. The same test rejects in 60.4% to 70.8%.

### 5.3 The guarded procedure

For the fixed-cutoff study, record evidence of carried coherence within the frame family only if all three conditions hold.

1. The terminal distribution differs across orders at p < 0.05 under the homogeneity test in section 5.1.
2. The frame instrument passes the fit test (deviance at most 25.00 on 15 degrees of freedom).
3. The coherence statistic exceeds the simulated 95th percentile for that sample size.

### Table 3. Evidence for retention under the fixed-cutoff procedure (%)

The first seven rows carry no coherence. The last six do.

| World | n = 100 | n = 200 | n = 400 | n = 800 | n = 1,600 | n = 3,200 |
| --- | --- | --- | --- | --- | --- | --- |
| Random frames, retention 0 | 3.0 | 4.0 | 6.2 | 5.6 | 4.2 | 5.4 |
| Illustrative negotiation, retention 0 | 2.6 | 4.0 | 4.6 | 6.2 | 7.0 | 5.2 |
| Forty classical pair types, spread 0.2 | 2.2 | 2.2 | 3.0 | 4.8 | 4.0 | 6.6 |
| Forty classical pair types, spread 0.5 | 2.2 | 2.6 | 3.8 | 8.2 | 5.2 | 5.2 |
| Nearly order-blind, spread 0.15 | 1.6 | 1.0 | 1.4 | 2.4 | 1.8 | 2.4 |
| Order-blind | 0.8 | 1.2 | 1.6 | 0.8 | 2.0 | 1.0 |
| Classical first-order history | 1.2 | 0.2 | 0.0 | 0.0 | 0.0 | 0.0 |
| Random frames, retention 0.25 | 19.6 | 42.4 | 64.6 | 80.4 | 88.4 | 92.0 |
| Random frames, retention 0.5 | 33.8 | 52.8 | 76.8 | 87.2 | 89.2 | 92.4 |
| Random frames, retention 0.75 | 30.2 | 49.0 | 71.0 | 84.8 | 91.4 | 91.6 |
| Random frames, retention 1 | 26.4 | 42.0 | 58.4 | 70.0 | 80.2 | 87.0 |
| Illustrative negotiation, retention 0.68 | 9.8 | 20.6 | 48.8 | 79.2 | 91.6 | 89.2 |
| Forty frame pair types, retention 0.75 | 14.4 | 25.6 | 50.8 | 71.4 | 76.8 | 76.2 |

With 500 experiments, the standard error of a 5% rate is about one percentage point. Across the seven worlds without retention, positive decisions ranged from 0.0% to 8.2%. In the illustrative negotiation at 200 pairs per order, the endpoint test rejected in 27.8% of experiments, and the complete sequence found evidence for retention in 20.6%. Detecting a difference in terminal outcomes can be the limiting step even when retention distinguishes the five-outcome descriptions.

### Table 4. Estimated 80% power under the fixed-cutoff procedure

| World | Pairs per order | Pairs over six orders |
| --- | --- | --- |
| Random frames, retention 0.5 | 496 | 2,976 |
| Random frames, retention 0.75 | 629 | 3,774 |
| Random frames, retention 0.25 | 787 | 4,722 |
| Illustrative negotiation, retention 0.68 | 837 | 5,022 |
| Random frames, retention 1 | 1,579 | 9,474 |
| Forty frame pair types, retention 0.75 | Not reached by 3,200 | Not reached by 19,200 |

The estimates use the first upward crossing of 80% between simulated sizes, interpolated linearly in log sample size and rounded up to whole pairs before multiplying by six. A row without a crossing gives no sample-size estimate. These simulations do not guarantee monotone power or specify a sample size for the fitted-model rule.

### 5.4 What a positive result would mean

It would mean that, among descriptions built on frames, the data need the ninth number. It would not mean that the negotiation is non-classical. Section 6 measures the difference.

### 5.5 The decision rule with simulated p-values

The analysis program uses the same endpoint test as Table 3. For steps 2 and 3, it simulates from the fitted frame model and its fitted zero-retention restriction, respectively. Each test uses 59 refits and p = (1 + number of simulated statistics at least as large as observed)/60. Only 1/60 and 2/60 are strictly below 0.05. A different draw count requires recalibration. The calibration program can stop a simulation once further refits cannot change its decision.

### Table 5. Decisions using the analysis program's defaults

The last four columns count experiments and sum to the number in the third column. Each experiment contributes only its first stopping decision.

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

At 200 pairs per order the positive counts in the three worlds without retention were 0/160, 0/80 and 1/80. These are estimates for particular worlds. They do not establish a universal false-positive bound.

## 6. Classical rivals

The eight-number description is one classical model among many. A referee will ask about a classical memory that is not tied to frames. We consider three families and ask how near each can come to a coherent instrument.

| Family | Free numbers | Definition |
|---|---|---|
| Frame instrument at zero retention | 8 | As in section 5 |
| Two-state chain | 13 | A hidden two-valued state with an arriving probability. Each term has two acceptance probabilities and two transition probabilities after acceptance |
| Two-state memory, free first answer | 18 | The same between terms. The first answer to each term has its own acceptance probability and leaves its own state |

The third contains the first. For each coherent instrument we find the member of each family nearest to it in Kullback–Leibler divergence, averaged over the six orders, working with exact probabilities and not with samples. The remaining gap converts into the number of pairs per order at which a chi-square fit test would reject the classical family with 80% power.

The search is a descent from many starting points (300 here), so each gap is an upper limit and each sample size a lower limit.

### Table 6. The illustrative negotiation at different retentions

Gaps are in thousandths of a nat per negotiation.

| Retention | 8 numbers: gap | Pairs per order | 13 numbers: gap | Pairs per order | 18 numbers: gap | Pairs per order |
|---|---|---|---|---|---|---|
| 0.25 | 1.169 | 1,374 | 0.340 | 4,113 | 0.024 | 46,511 |
| 0.50 | 2.958 | 543 | 0.249 | 5,632 | 0.014 | 79,379 |
| 0.68 (its own) | 3.879 | 414 | 0.157 | 8,932 | 0.015 | 75,273 |
| 0.80 | 4.317 | 372 | 0.094 | 14,958 | 0.029 | 39,435 |
| 0.90 | 4.738 | 339 | 0.091 | 15,308 | 0.021 | 53,349 |
| 0.95 | 5.167 | 311 | 0.153 | 9,171 | 0.048 | 23,827 |
| 1.00 | 6.997 | 230 | 1.590 | 881 | 0.771 | 1,472 |

The first pair of columns uses a general fit test on 16 degrees of freedom. Table 4 concerns a sequence of tests, starting with terminal outcomes and ending with a test of one parameter. The two sample sizes answer different questions.

### Table 7. Twenty-four random coherent worlds per retention

Median gap, with the smallest and largest in brackets.

| Retention | 8 numbers | 13 numbers | 18 numbers | Pairs per order against the 18-number family: median (smallest, largest) |
|---|---|---|---|---|
| 0.5 | 2.777 (0.566 to 8.426) | 1.660 (0.042 to 7.201) | 0.430 (0.001 to 1.922) | 2,761 (591 to 1,224,833) |
| 0.8 | 5.004 (1.710 to 16.711) | 2.136 (0.079 to 9.830) | 0.581 (0.021 to 2.188) | 1,970 (519 to 54,097) |
| 1.0 | 7.806 (3.151 to 26.123) | 1.805 (0.161 to 12.684) | 0.312 (0.027 to 2.427) | 3,657 (468 to 42,487) |

### Reading

- **For the illustrative negotiation, the 18-number classical memory is indistinguishable in practice.** At its own retention the gap is 0.015 thousandths of a nat, and at least 75,000 pairs per order would be needed.
- **The exception is full retention.** There the coherent model predicts that refusal at the second or the third term almost never happens in one order (probability below 0.001) and happens in more than 8% of negotiations in another. The best two-state fit found leaves a larger gap there.
- **In random coherent worlds separation is usually feasible for a large study and sometimes impossible.** The median requirement is about 2,000 to 3,700 pairs per order, with a range from about 500 to over a million.
- **Beyond two states nothing can be excluded.** A description with 24 numbers fits any data from this design. By the theorem of Tull and Ozawa (2026) the same holds for any sequential design.

The following table uses 400 synthetic pairs per order from the illustrative negotiation. For observed data the eighteen-parameter rival maximises the individual log-likelihood, so an order with twice as many observations has twice the weight. This differs from the equal-order comparison of exact laws above if the observed design is unbalanced. The numerical search gives an upper bound on the minimum deviance.

| Description | Numbers | Deviance | AIC | BIC |
|---|---|---|---|---|
| Order-blind | 4 | 308.04 | 6,576.7 | 6,599.8 |
| Frame instrument, no carried coherence | 8 | 31.18 | 6,307.8 | 6,354.1 |
| Frame instrument | 9 | 8.99 | 6,287.7 | 6,339.7 |
| Classical two-state memory, free response probabilities | 18 | 4.45 | 6,301.1 | 6,405.2 |
| Saturated | 24 | 0 | 6,308.7 | 6,447.5 |

Neither fit test rejects at this sample size. AIC and BIC favour the nine-parameter fit. This is evidence about economy of description. For the separate forecast comparison, all estimates and initial values based on observations use only the five training orders. The sixth is used solely to score their predictions.

## 7. Prices cannot tell the descriptions apart

§II.14 values an agreement from the probabilities of its outcomes. Its Lemma 2 says that two descriptions of a negotiation which give the same outcome probabilities give the same price for every claim written on those outcomes. With the theorem of Tull and Ozawa this closes one line of argument: no price observed in a market for such claims can show that the negotiation behind it was quantum. The descriptions can differ only as forecasters of sequences that have not yet been tried, and section 6 shows how small that difference can be.

## 8. Relation to earlier work, and what is not claimed

**Known before this note.**

- The QQ equality as a parameter-free prediction of projective models, and its fit to survey data: Wang and Busemeyer (2013); Wang, Solloway, Shiffrin and Busemeyer (2014). A short derivation is in Yearsley and Busemeyer (2016).
- Classical models that satisfy it: Kellen, Singmann and Batchelder (2018); Costello and Watts (2018); and, for question-order effects in language models, Kang (2026).
- Its survival under unbiased response error and failure under biased error: Yearsley (2017), which we know from a summary and have not read in full.
- Its failure under generalised (unsharp) measurements: Lebedev and Khrennikov (2018); Fuyama, Khrennikov and Ozawa (2025). The one-sided instrument of section 2 is a case of this.
- The reciprocity restrictions of non-degenerate models and their failure in most survey data sets: Boyer-Kassem, Duchêne and Guerci (2016).
- The repetition problem: Khrennikov, Basieva, Dzhafarov and Busemeyer (2014). Its resolution with quantum instruments: Ozawa and Khrennikov (2021).
- That any sequential decision data have a classical instrument model, and that only designs with parallel composition could exclude one: Tull and Ozawa (2026).

**Offered here.**

- Error rates and power of the four tests across quantum-style and classical worlds, including populations of differing pairs (Table 1). We found no earlier power analysis of these tests.
- Remarks 1 to 3.
- The three-term design, its guarded test, and its error rate and power (Tables 2 to 5).
- The size of classical model needed to imitate a coherent instrument in that design, and the sample that would separate them (Tables 6 and 7).

**Not claimed.**

- That any of this bears on whether cognition or negotiation is quantum. The note is about what a class of experiments can show.
- That the frame instrument is a good model of negotiation. No data exist.
- That the remarks are new. Each is short enough to be folklore.

**Caveats.**

- The definitions of the two repeat-choice models were taken from a secondary transcription. The paper could not be retrieved. Our implementation reproduces one of its published figures (section 2), which supports the transcription and does not prove it. Remark 2 depends on it.
- The frame models live in a two-dimensional real state space. Higher-dimensional and degenerate models have more freedom, and Boyer-Kassem et al. treat them separately.
- The gaps in section 6 are upper limits from a numerical search.
- Pairs are treated as independent, and each pair is assumed to negotiate once.

## 9. Reproducing the results

Programs are in `crates/yfm-papers` of the Rust simulation repository. The seed is 20260411.

| Result | Command | Output |
|---|---|---|
| Table 1, section 4 | `cargo run --release -p yfm-papers --bin papers_order_tests -- results/papers` | `results/papers/order_tests/order_tests.md` |
| Tables 2 to 4 | `cargo run --release -p yfm-papers --bin papers_coherence -- results/papers 500 4` | `results/papers/coherence/coherence.md` |
| Tables 6 and 7 | `cargo run --release -p yfm-papers --bin papers_rivals -- results/papers 300` | `results/papers/rivals/rivals.md` |
| Table in section 6 | `papers_synth` then `papers_analyze` (see the experiment design) | `results/papers/analysis/pilot/report.md` |
| Table 5 | `cargo run --release -p yfm-papers --bin papers_calibration -- results/papers 200 59 160` | `results/papers/calibration/calibration.md` |
| Table 5, larger samples | Replace `results/papers 200` with `results/papers/size_800 800` or `results/papers/size_1600 1600` in the calibration command | `calibration/calibration.md` under that output directory |

The remarks are checked numerically by unit tests in `order_tests.rs` (`cargo test --release -p yfm-papers`):

| Remark | Test |
|---|---|
| 1 | `loss_of_coherence_between_sharp_tests_keeps_every_equality`, `one_sided_error_breaks_qq_even_with_nothing_lost_between_terms` |
| 2 | `repeat_choice_with_common_parameters_is_the_belief_update_model_with_a_product_prior`, which compares the repeat-choice law with the eight joint probabilities printed by Ozawa and Khrennikov for a product prior. The general case follows from the two definitions |
| 3 | `sharp_frames_obey_the_marginal_bound` |

## References

- Boyer-Kassem, T., Duchêne, S. and Guerci, E. (2016). Testing quantum-like models of judgment for question order effect. *Mathematical Social Sciences* 80. [arXiv:1501.04901](https://arxiv.org/abs/1501.04901)
- Costello, F. and Watts, P. (2018). Invariants in probabilistic reasoning. *Cognitive Psychology* 100.
- Fuyama, M., Khrennikov, A. and Ozawa, M. (2025). Quantum-like cognition and decision making in the light of quantum measurement theory. *Philosophical Transactions of the Royal Society A* 383(2309), 20240372. [arXiv:2503.05859](https://arxiv.org/abs/2503.05859)
- Kang, P. (2026). Auditing question-order effects in large language models with the QQ equality: mechanism characterization and a saturation caveat. [arXiv:2607.17219](https://arxiv.org/abs/2607.17219)
- Kellen, D., Singmann, H. and Batchelder, W. H. (2018). Classic-probability accounts of mirrored (quantum-like) order effects in human judgments. *Decision* 5.
- Khrennikov, A., Basieva, I., Dzhafarov, E. N. and Busemeyer, J. R. (2014). Quantum models for psychological measurements: an unsolved problem. *PLoS ONE* 9, e110909.
- Lebedev, A. and Khrennikov, A. (2018). Quantum-like modeling of the order effect in decision making: POVM viewpoint on the Wang-Busemeyer QQ-equality. [arXiv:1811.00045](https://arxiv.org/abs/1811.00045)
- Ozawa, M. and Khrennikov, A. (2021). Modeling combination of question order effect, response replicability effect, and QQ-equality with quantum instruments. *Journal of Mathematical Psychology* 100, 102491. [arXiv:2010.10444](https://arxiv.org/abs/2010.10444)
- Self, S. G. and Liang, K.-Y. (1987). Asymptotic properties of maximum likelihood estimators and likelihood ratio tests under nonstandard conditions. *Journal of the American Statistical Association* 82, 605–610.
- Tull, S. and Ozawa, M. (2026). Quantum-like cognition in process theories: an analysis. [arXiv:2604.08604](https://arxiv.org/abs/2604.08604)
- Wang, Z. and Busemeyer, J. R. (2013). A quantum question order model supported by empirical tests of an a priori and precise prediction. *Topics in Cognitive Science* 5, 689–710.
- Wang, Z., Solloway, T., Shiffrin, R. M. and Busemeyer, J. R. (2014). Context effects produced by question orders reveal quantum nature of human judgments. *Proceedings of the National Academy of Sciences* 111, 9431–9436.
- Yearsley, J. M. (2017). Advanced tools and concepts for quantum cognition: a tutorial. *Journal of Mathematical Psychology* 78, 24–39.
- Yearsley, J. M. and Busemeyer, J. R. (2016). Quantum cognition and decision theories: a tutorial. *Journal of Mathematical Psychology* 74, 99–116.
