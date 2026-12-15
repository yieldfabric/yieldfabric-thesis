# Part II (continued) — §II.15 Search, Implementation and the Real Rate

*What a better way of reaching agreement does to growth and to the price of time*

**Status.** Working extension to [Part II](PART_II.md), continuing [§II.14](PART_II_CAPITAL.md). It assesses and extends the working paper *Innovation, Economic Alignment and the Endogenous Natural Rate of Interest* (YieldFabric research draft 1.0, 14 December 2026; [PDF](papers/natural_rate/Innovation-and-the-Natural-Rate.pdf), [source](papers/natural_rate/Innovation-and-the-Natural-Rate.tex)). The paper's economy was rebuilt independently in Rust, in the crate `yfm-natrate` of `yieldfabric-thesis-sim-rust`. Every number is synthetic. Appendix B gives the commands and Appendix C the status of each result. Which results could be published, and where, is assessed in [`papers/06_natural_rate_assessment.md`](papers/06_natural_rate_assessment.md). A revised draft of the paper, version 1.1, applies the eight edits which that assessment lists ([source](papers/natural_rate/Innovation-and-the-Real-Rate.tex), [revision notes](papers/natural_rate/REVISION-NOTES.md)). The revised source was compiled with Tectonic.

**Relation to Parts IV–VI (added 14 December 2026).** [Parts IV–VI](PARTS_IV_VI.md) treat the real rate in a different economy: two dates 45 days apart, log utility and a flexible reserve ([§IV.7–9](PART_IV.md#iv7-one-economic-objective-for-three-choices), [§V.8](PART_V.md#v8-returning-to-the-endogenous-real-rate) and the [joint calculation](PARTS_IV_VI.md#financing-discovery-with-outside-capital)). The two agree where they overlap: a better procedure moves the rate little, and the way the work is financed moves it a lot. This chapter remains the reference for growth, the yield curve and the long end, which Parts IV–VI do not treat.

---

## II.15 Search, implementation and the real rate

An economy can turn only so much of a year's output into projects. Part of that effort improves what it already does. The rest looks for something it cannot do yet. Suppose its people become better at agreeing on what to try. They will look for new things more often and find them sooner. Does the economy grow faster? And what happens to the real rate of interest?

The working paper answers with an economy small enough to solve exactly. Growth rises. The average short rate and the long real yield rise with it. The one-year rate *falls* in the state where the search takes place. The paper calls this a reversal between horizons and offers it as a new account of the natural rate.

**The claim of this chapter is that the paper's mathematics is right and its reading of the rate needs to change.** All seven propositions check, and all 221 comparisons with the numbers the paper prints or stores agree. Under the paper’s lagged timing, binding limits in both states isolate the effect of displaced implementation. Paying within the year reverses the sign in the benchmark. Other parameter choices give a fall even with immediate payment and spare capacity. The results that hold up are about growth, long yields and welfare. A better procedure is worth about 1% of consumption for ever in the benchmark and moves interest rates by three basis points.

#### How to use this chapter

| Reader | Route |
|---|---|
| Thesis researcher | §§1–5 restate the economy and re-derive its results from one number, the premium for being open. §§6–8 take the interest rates apart. §9 says what an experiment on procedure can and cannot show. |
| Protocol engineer | §10 gives the magnitudes. §12 joins this chapter to the pricing rule of §II.14. Nothing here sets a quote. |
| Both | The table below lists what the check found. §11 says what is already in print. §13 lists what the chapter does not show. |

#### What the check found

| Subject | Finding | Where |
|---|---|---|
| Algebra | Propositions 1 to 7 and the corollary were re-derived. No error was found. | §§3–8 |
| Numbers | All 221 comparisons with the numbers the paper prints or stores agree. They include every row of its 1,458-row robustness table. | Appendix C |
| The two orders | Classifying first is the same as never classifying. The paper compares a classification after the first discussion with none. | §2 |
| Return to search | A better procedure raises the chance that search succeeds and lowers the premium that success collects. In the benchmark 38% of the direct gain survives. | §4 |
| Growth | The planner searches less than would maximise long-run growth, because it discounts. This is why more search always raises growth at the planner's choice. | §5 |
| The one-year rate | Its change splits exactly into three parts. The paper's Proposition 6 isolates the smallest. With capacity alone varied the sign turns twice. | §6 |
| Timing | If an opening pays within the year the legacy rate rises in 882 of 1,000 cases. | §6 |
| The curve | In the benchmark only the one-year yield from a legacy start falls. Every longer yield rises. | §7 |
| The long end | The gap between the mean short rate and the limiting yield is a difference of two entropies. The identity is known. | §8 |
| The experiment | Four cells test one equality and one range. Any account in which a classification pulls answers toward their average passes both. A third arm with no classification tests more. | §9 |
| Size | Across its whole range the procedure moves the legacy rate by 6 basis points and the mean rate by 51. | §10 |

---

### 1. The economy

There is one good. A stock $Y$ delivers $Y$ goods a year. The economy is in one of two states. In the **legacy** state it uses an established technology. In the **open** state a better one is available.

Each year output is divided three ways. A share $s$ is consumed. A share $x$ goes to **implementation**, which improves the technology in use. In the legacy state a share $d$ goes to **search** for the better technology. The working paper calls this share discovery. The two project shares are limited by a capacity $K$:

$$s=1-x-d,\qquad x+d\le K.$$

Implementation makes the stock grow. With $z$ one of two equally likely loadings for the current state,

$$Y'=Y\,G,\qquad G=g_b+z\,x-\tfrac12k\,x^2.$$

Search opens the better technology next year with probability

$$p(d)=q\,\big(1-e^{-\alpha d}\big).$$

Here $q$ is the probability that the parties' negotiation produces a new direction that can be verified, and $1-e^{-\alpha d}$ is the chance that an effort $d$ verifies it. Once open, the technology stays open each year with probability $\varphi$.

Households have log utility, or constant relative risk aversion $\gamma$, and discount at $\beta$. A planner chooses $x$ and $d$ in each state. The paper shows that prices for contingent claims support the plan (its Proposition 2), so the planner's marginal valuations are market prices.

**The lag.** Growth between this year and next uses the loading of *this* year's state. An opening found this year changes the loading next year, and so raises output the year after. A bond bought in the legacy state and maturing in one year is repaid before any opening found today can raise output. §6 shows how much rests on this.

Appendix A lists the benchmark inputs. They are chosen by hand. None is estimated.

---

### 2. Where the probability comes from

The paper obtains $q$ from a two-level instrument. A proposal starts wholly on the incumbent record. A discussion rotates it by an angle. A request to classify the proposal as incumbent or novel multiplies the link between the two records by a retention $h$ between 0 and 1. The probability of a novel direction after a first discussion of angle $a$, a classification and a final discussion of angle $b$ is

$$q_{\text{after}}=\tfrac12\big[1-\cos a\cos b+h\,\sin a\sin b\big].$$

If the classification comes before both discussions it is

$$q_{\text{first}}=\tfrac12\big[1-\cos(a+b)\big].$$

With $a=1.32$, $b=0.75$ and $h=0.678$ these are 0.63319 and 0.73936.

Three observations fix what this construction can claim.

**Classifying first is the same as never classifying.** At the start the proposal has no link between the two records for a classification to weaken. For every retention from 0 to 1 the "classify first" order gives exactly the probability of a negotiation with no classification at all. The paper's comparison of two orders is therefore a comparison of a classification after the first discussion with no classification. It is the size of $h$, and nothing about sequence as such, that moves $q$:

| Retention $h$ | $q$ with a classification after the first discussion | $q$ with none |
|---:|---:|---:|
| 0 | 0.40921 | 0.73936 |
| 0.5 | 0.57428 | 0.73936 |
| 0.678 (benchmark) | 0.63319 | 0.73936 |
| 0.9 | 0.70635 | 0.73936 |
| 1 | 0.73936 | 0.73936 |

**A point in a disk does the same work.** The paper's Proposition 7 shows that two real numbers updated by the same rotations and the same shrinkage give every probability the instrument gives. The Rust crate runs both and they agree to fourteen decimal places.

**So does a plain mixture.** Suppose that with probability $1-h$ a team that has been asked to classify stops responding to the direction of the final discussion and gives the average of the two possible answers. The four probabilities of the paper's experiment follow exactly (§9). No amplitude is needed for the numbers the paper uses.

The economy that follows uses $q$ and nothing else from the instrument. A coin with the same probability gives the same allocation and the same prices. The paper says so. The instrument is a way of writing down a hypothesis about how a classification changes a later answer. Whether that hypothesis is right is a question for §9.

---

### 3. One number decides how much to search

Take log utility. The value of the economy in state $i$ is $\log Y/(1-\beta)+v_i$. Write

$$\Delta=v_1-v_0$$

for the premium of already being open. Search has one benefit. It raises the chance of collecting $\Delta$ next year. The legacy state's problem is

$$v_0=\max_{x,d}\Big\{\log(1-x-d)+B\,g_0(x)+\beta\big[v_0+p(d)\,\Delta\big]\Big\},\qquad B=\frac{\beta}{1-\beta},$$

where $g_0(x)$ is expected log growth. A unit of resources is worth its consumption value $1/s_0$ plus the shadow value $\lambda_0$ of the capacity it occupies. Search is used until its marginal product equals that worth:

$$\beta\,p'(d)\,\Delta=\frac1{s_0}+\lambda_0 .$$

**When the first unit is spent.** The first unit of search buys $\alpha q$ of opening probability. Search starts when that is worth more than the unit costs, which gives the paper's threshold (Proposition 4):

$$q>q^\dagger=\frac{1+\psi_0}{\beta\,s_0\,\alpha\,\Delta},\qquad\psi_0=\lambda_0 s_0 ,$$

with every quantity on the right taken from the economy without search. In the benchmark $q^\dagger=0.05148$. Below it a better procedure changes nothing. The threshold exists because the first unit of search has a finite product. The same economy with a search technology that is infinitely productive at zero would always search a little.

**What the premium is.** Let $U_1$ be the best flow of utility in the open state and $F_0(x,d)$ the flow in the legacy state. Subtracting the two value equations gives

$$\Delta=\frac{U_1-F_0(x,d)}{S+\beta\,p(d)},\qquad S=1-\beta\varphi .$$

**The premium for being open is the yearly advantage of the open state divided by the speed at which the two states mix.** The advantage is lost when the opening lapses, which is the term $S$. It matters less when the legacy state is left quickly, which is the term $\beta p$. The planner's choice minimises this ratio, which is the paper's scalar solution. In the benchmark $\Delta=0.36819$.

---

### 4. A better procedure

Raise $q$ and hold everything else fixed. The ratio above gives, by the envelope theorem,

$$\frac{d\log\Delta}{d\log q}=-\frac{\beta p}{S+\beta p},\qquad\frac{d\log(q\Delta)}{d\log q}=\frac{S}{S+\beta p} .$$

**A better procedure raises the chance that a unit of search succeeds and lowers the premium that success collects.** If the door opens sooner in any case, being shut out costs less. The return to search is the product $q\Delta$. It rises, but by less than $q$ does.

| $q$ | Share of the direct gain that survives, $S/(S+\beta p)$ | Premium $\Delta$ | Search per 100 of output added by a 1% better procedure |
|---:|---:|---:|---:|
| 0.25 | 0.634 | 0.582 | 0.0124 |
| 0.50 | 0.446 | 0.423 | 0.0094 |
| 0.633 (benchmark) | 0.384 | 0.368 | 0.0082 |
| 0.739 | 0.346 | 0.334 | 0.0074 |
| 1.00 | 0.278 | 0.271 | 0.0061 |

The better the procedure already is, the less a further improvement adds. This is the paper's Proposition 5, with the reason for the factor $S/(S+\beta p)$ made explicit. Finite differences of the Rust solution agree with the paper's formulas to nine decimal places.

When the capacity limit binds, the extra search comes out of implementation one for one. When it is slack, part comes out of consumption.

---

### 5. Growth: the planner stops short

Suppose the limit binds in both states, so that $x_0=K-d$ and $x_1=K$. Long-run growth is the average of growth in the two states, weighted by the time spent in each:

$$\bar g=\omega_0\,g_0(K-d)+\omega_1\,g_1,\qquad\omega_1=\frac{p}{1-\varphi+p}.$$

More search lowers growth in the legacy state and raises the time spent in the open state. The search that makes $\bar g$ largest satisfies

$$g_0'=\frac{1}{1-\varphi+p}\;p'(d)\,(g_1-g_0).$$

The planner's condition from §3, with the premium written out, is

$$g_0'=\frac{\beta}{1-\beta\varphi+\beta p}\;p'(d)\,(g_1-g_0)=\frac{1}{1/\beta-\varphi+p}\;p'(d)\,(g_1-g_0).$$

The two conditions differ in one place. The planner's weight has $1/\beta$ where the growth weight has 1.

**The planner searches less than would maximise long-run growth, because search costs growth now and pays later.** Discounting acts like an extra chance of $1/\beta-1$ a year, 2.6% in the benchmark, that the opening never pays. This is the search counterpart of the modified golden rule of growth theory.

| $q$ | Planner's search per 100 | Growth-maximising search per 100 | Planner's weight | Growth weight |
|---:|---:|---:|---:|---:|
| 0.63319 | 5.318 | 5.388 | 1.2563 | 1.2981 |
| 0.73936 | 5.439 | 5.503 | 1.1315 | 1.1653 |

The paper's Proposition 6 states that a better procedure raises stationary growth under these conditions. This reading shows why. The direct effect of $q$ on the opening probability raises growth, and the induced rise in search also raises it, since the planner starts below the growth-maximising level. No offsetting term exists. In the benchmark the gap is small: 0.07 of a unit of output per 100.

---

### 6. The one-year rate has three parts

The real one-year rate in the legacy state satisfies

$$\frac1{R_0}=\beta\;\mathbb E\big[G_0^{-\gamma}\big]\;\big[1+p\,(\rho-1)\big],\qquad\rho=\Big(\frac{s_0}{s_1}\Big)^{\gamma}.$$

The first bracket is next year's output growth. Because of the lag it depends only on this year's implementation. The second is the expected change in the share of output that is consumed, which depends on the chance of opening and on the two consumption shares.

A change of procedure therefore moves the rate in three ways, and the change in $\log R_0$ is their exact sum.

1. **Displaced implementation.** Less implementation lowers next year's growth and the rate.
2. **The consumption share today.** If search is paid for partly out of consumption, consumption today falls relative to next year and the rate rises.
3. **The opening probability.** If the open state consumes a smaller share of output than the legacy state, a higher chance of opening lowers expected consumption next year and the rate falls.

When the limit binds in both states the consumption shares are both $1-K$, $\rho=1$, and parts 2 and 3 are exactly zero. That is the case of the paper's Proposition 6. Only the first part is left, and the rate falls.

| Economy | Limit in the legacy state | Total (bp) | Displaced implementation | Consumption share | Opening probability |
|---|---|---:|---:|---:|---:|
| Benchmark, capacity 10% | binds | −0.45 | −0.45 | 0 | 0 |
| Capacity 12% | binds | −0.32 | −0.32 | 0 | 0 |
| Capacity 13% | slack | +3.90 | −0.03 | +11.64 | −7.72 |
| Capacity 14% | slack | −6.63 | −0.03 | +11.71 | −18.31 |
| Capacity 16% | slack | −13.81 | −0.03 | +11.75 | −25.53 |
| The paper's counterexample (costly search) | slack | +53.82 | −0.04 | +27.03 | +26.84 |
| Risk aversion 2, capacity 10% | slack | −19.32 | −0.52 | +13.78 | −32.58 |

*Changes in the log rate from the first procedure to the second, in basis points.*

**Proposition 6 isolates the smallest of the three parts.** Once the limit is slack in either state the other two are ten to a hundred times larger and usually have opposite signs.

**Capacity alone turns the sign twice.** In the benchmark the legacy limit stops binding at a capacity of 12.15% and the open limit at 14.66%. The change in the legacy rate is −0.33 basis points at 12%, +4.02 at 13%, −6.80 at 14% and −14.09 from 15% upward.

**The paper's own grid, read by regime.** The paper reports that the legacy rate falls in 925 of the 1,052 parameter pairs in which search is active, and rises in 100. The split shows that these counts mix two mechanisms.

| Capacity limit | Pairs | Rate falls | Unchanged | Rises |
|---|---:|---:|---:|---:|
| Binds in both states | 411 | 384 | 27 | 0 |
| Binds in the legacy state only | 6 | 0 | 0 | 6 |
| Legacy limit changes status | 14 | 6 | 0 | 8 |
| Legacy limit slack under both procedures | 621 | 535 | 0 | 86 |
| All | 1,052 | 925 | 27 | 100 |

Only 384 of the 925 falls come from displaced implementation. In the 27 unchanged pairs the legacy state already implements nothing, so there is nothing to displace. The legacy limit is slack under both procedures in 621 pairs. The rate falls in 535 of them. In another 14 pairs the legacy limit binds under just one procedure, with six falls and eight rises. Outside the regime with both limits binding, changes in consumption shares and in the probability of opening can also move the rate. Displaced implementation never raises the rate in any of the 1,052 pairs. The share paid from consumption raises it in 618 and the opening probability lowers it in 607.

**The rate is not monotone in the procedure.** Just above the threshold the limit is slack, and the legacy rate drops by 10 basis points as $q$ rises from 0.05 to 0.12. It then climbs back almost to its starting level. The limit starts to bind at $q=0.208$, and from there the slow decline of Proposition 6 takes over.

| $q$ | Search per 100 | Legacy limit | Legacy rate, change from $q=0$ (bp) |
|---:|---:|---|---:|
| 0.06 | 0.52 | slack | −3.29 |
| 0.12 | 2.68 | slack | −10.35 |
| 0.20 | 4.02 | slack | −1.94 |
| 0.208 | 4.12 | starts to bind | −0.50 |
| 0.50 | 5.11 | binds | −3.78 |
| 1.00 | 5.64 | binds | −5.83 |

#### If an opening pays within the year

The benchmark sign also depends on the lag of §1. Let this year's implementation earn the loading of *next* year's state, so that an opening found this year pays at once. Nothing else changes.

| Quantity | Lagged: change | Same year: change |
|---|---:|---:|
| Search per 100 | +0.121 | −0.031 |
| Opening probability | +8.78 points | +6.76 points |
| Legacy one-year rate | −0.47 bp | +2.93 bp |
| Mean short rate | +2.66 bp | +2.33 bp |
| Limiting yield | +2.68 bp | +2.35 bp |
| Mean log growth | +2.58 bp | +2.26 bp |

Over the paper's grid, counting pairs with search under the second procedure:

| Timing | Pairs | Legacy rate falls | Rises | Growth, mean rate and limiting yield rise |
|---|---:|---:|---:|---:|
| Lagged (the working paper) | 1,052 | 925 | 100 | 1,052 |
| Same year | 1,000 | 118 | 882 | 1,000 |

**The lag changes how often the rate falls.** Among the 254 same-year pairs with log utility and both limits binding under both procedures, the rate rises in 216 and falls in 38. Even with both limits slack under both procedures it falls in 31 of 312 same-year pairs. Proposition 6 isolates the displacement effect under its lagged timing. Neither a lag nor binding limits are necessary for a decline. Growth, the mean short rate and the limiting yield rise in every active pair on both grids.

---

### 7. The curve twists

The same point appears inside the paper's own timing. Compare the two procedures at every maturity.

| Maturity (years) | Legacy start (bp) | Open start (bp) |
|---:|---:|---:|
| 1 | −0.47 | 0.00 |
| 2 | +2.98 | −0.07 |
| 3 | +3.38 | +0.53 |
| 5 | +3.21 | +1.32 |
| 10 | +2.95 | +2.00 |
| 30 | +2.77 | +2.45 |
| Limit | +2.68 | +2.68 |

*Change in the real yield, second procedure less first, benchmark.*

**In the benchmark only the one-year yield from a legacy start falls.** It is the only yield repaid before an opening found today can raise output. The two-year yield already rises by 3 basis points, and the slope between one and two years steepens by 3.45.

Over the grid the legacy yield first rises at two years in 343 of the 411 pairs with both limits binding, and by ten years in 400. In three pairs it takes more than thirty years. A twist of the curve at the gestation lag describes the result better than a fall in the natural rate. A reader who observed two-year money in the benchmark would see a rise.

---

### 8. The long end and two entropies

Write the price today of a good delivered next year in state $j$ as $Q_{ij}$. The price of a bond of long maturity shrinks each year by the largest root $\varrho$ of this matrix, so the limiting yield is $y_\infty=-\log\varrho$. The paper then shows that the stationary mean of the one-year log rate $\bar y$ and the limiting yield differ by

$$\bar y-y_\infty=J(v)-J(b),\qquad J(z)=\sum_i\omega_i\big[\log(Pz)_i-\log z_i\big]\ge0,$$

where $b_i=s_i^{-\gamma}$ and $v$ combines $b$ with the eigenvector of $Q$.

The identity has a plainer form. For a positive random variable $X$ define its entropy as $L(X)=\log\mathbb EX-\mathbb E\log X$, which is zero when $X$ is certain. Let $M$ be the pricing kernel, the value today of a good next year in each outcome. Then, with $c$ the stationary mean of $-\log M$:

- The one-year rate is $y_i=-\log\mathbb E_iM$, so $\bar y=c-H_M$, where $H_M$ is the mean one-year entropy of the kernel.
- The kernel has a permanent component $M^P_{ij}=M_{ij}\,e_j/(\varrho\,e_i)$, with $e$ the eigenvector of $Q$. It has conditional mean one, so its entropy is $-\mathbb E_i\log M^P$. Averaging, the eigenvector terms cancel and $y_\infty=c-H_P$.

Hence

$$\bar y-y_\infty=H_P-H_M .$$

**The mean short rate lies above the limiting yield exactly when the permanent part of the kernel is more dispersed than the kernel itself.** The paper's two terms are these two entropies less a common term, the mean entropy of the output shock.

| Economy | Entropy of the kernel (bp) | Entropy of its permanent component (bp) | Mean log short rate less limiting yield (bp) |
|---|---:|---:|---:|
| Capacity 10% | 0.374 | 0.472 | +0.098 |
| Capacity 14% | 1.199 | 0.878 | −0.321 |
| Risk aversion 4, capacity 14% | 35.88 | 5.52 | −30.36 |

With both limits binding the consumption shares are equal, the transitory part of the kernel vanishes, and the average curve slopes down. With slack capacity the shares differ between states and the average curve slopes up, as curves usually do in the data.

Both the limiting yield and this identity are in the literature (§11). What the paper adds is the link to a capacity limit: whether the limit binds decides the sign of the average slope. The size is a tenth of a basis point in the benchmark.

---

### 9. What an experiment on procedure can show

The paper proposes to randomise teams over two orders and two final framings of opposite sign, $+b$ and $-b$. With $u=\cos a\cos b$ and $w=\sin a\sin b$ the four probabilities are

| Cell | Probability | Benchmark |
|---|---|---:|
| Classification first, framing $+b$ | $(1-u+w)/2$ | 0.73936 |
| Classification first, framing $-b$ | $(1-u-w)/2$ | 0.07905 |
| Classification after the first discussion, $+b$ | $(1-u+hw)/2$ | 0.63319 |
| Classification after the first discussion, $-b$ | $(1-u-hw)/2$ | 0.18522 |

Four cells are described by three free numbers. The design therefore tests two things.

1. **One equality.** Both orders have the same average over the two framings.
2. **One range.** The ratio of the two contrasts is $h$, which must lie between 0 and 1. A classification shrinks the difference between framings and does not reverse it.

The second is a range because $h$ is not measured anywhere else. Any account in which a classification pulls later answers toward their average satisfies both. The mixture of §2 reproduces the four benchmark cells to sixteen decimal places. A violation would be informative: a classification that shifted the average answer, or reversed the contrast, would reject the instrument and the mixture together. Passing cannot favour the instrument over the mixture.

**A third arm sharpens the test.** Classifying first is the same as never classifying (§2). A third arm with no classification should therefore match the classify-first arm exactly. This is the instrument's most exposed prediction. Studies of group decisions find that positions taken or seen before a discussion reduce the use made of new information,[^group] which points the other way, although those positions were disclosed to others and the classification here is private. Detecting a difference of 0.10 between the two arms needs 333 teams per arm. A difference of 0.05 needs 1,278.

| Retention $h$ | Order effect at $+b$ | Teams per cell to detect the order effect | Teams per cell to reject "classification changes nothing" |
|---:|---:|---:|---:|
| 0.5 | 0.165 | 126 | 36 |
| 0.678 (benchmark) | 0.106 | 296 | 88 |
| 0.8 | 0.066 | 743 | 232 |
| 0.9 | 0.033 | 2,882 | 940 |

*Two-sided 5% tests with 80% power, by the delta method.*

Simulation puts the benchmark requirement a little higher, at about 100 teams per cell or 400 teams in all. The equality is harder to test. Detecting a shift of 0.10 in the average answer needs 510 teams per cell, and a shift of 0.05 needs 2,037. With 300 per cell the test has 58% power against the first and 19% against the second.

The unit is a team and each team negotiates once, so these are numbers of teams. If a classification changes later answers as little as the published laboratory evidence on a related task suggests (§11), the required sample is in the thousands.

The paper's second experiment, on three doses of verification effort, is sound. Two doses identify $\alpha$ and $q$ and the third tests the form of $p(d)$. The Rust crate recovers the benchmark values from the three predicted frequencies.

---

### 10. How large the effects are

The whole range of the procedure, from one that never produces a new direction to one that always does:

| $q$ | Search per 100 | Opening probability | Legacy rate | Mean short rate | Limiting yield | Mean log growth | Gain over $q=0$, % of consumption for ever |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0% | 3.687% | 3.687% | 3.687% | 1.089% | 0 |
| 0.10 | 2.15 | 4.5% | 3.587% | 3.783% | 3.782% | 1.183% | 0.90 |
| 0.25 | 4.35 | 17.6% | 3.675% | 3.954% | 3.952% | 1.348% | 5.38 |
| 0.50 | 5.11 | 38.1% | 3.650% | 4.081% | 4.079% | 1.471% | 10.48 |
| 0.633 | 5.32 | 49.0% | 3.642% | 4.123% | 4.122% | 1.512% | 12.30 |
| 0.739 | 5.44 | 57.8% | 3.637% | 4.150% | 4.148% | 1.538% | 13.46 |
| 1 | 5.64 | 79.4% | 3.629% | 4.198% | 4.197% | 1.584% | 15.60 |

Across its whole range the procedure moves the legacy rate by 6 basis points and the mean short rate by 51. The paper's change of order moves $q$ by 0.106, the legacy rate by −0.47 basis points and the mean rate by +2.66. A household in the legacy state would give up 1.03% of consumption for ever to have the better procedure.

Moving each assumed primitive by 10% in turn leaves the change in the legacy rate between −0.36 and −0.58 basis points and the change in the mean rate between +2.05 and +3.29. The limit binds in every one of these variants. Capacity would have to be 21% larger before the sign of the short rate could turn.

Over the 1,052 grid pairs the median gain from the better procedure is 0.51% of consumption for ever. The median absolute change is 10 basis points in the legacy rate and 5 in the limiting yield.

**The value of a better procedure shows up in welfare and in what gets discovered. It barely shows up in the price of time.** Estimates of the natural rate from different methods disagree by far more than three basis points (§II.14 §5A), and the measured link between trend growth and real rates is itself loose.[^hlw] No number in this chapter could be confirmed or rejected with interest-rate data.

---

### 11. What is known and what is new

The literature survey is in [`reports/Innovation search and real interest rates.md`](reports/Innovation%20search%20and%20real%20interest%20rates.md). The assessment of what could be published is in [`papers/06_natural_rate_assessment.md`](papers/06_natural_rate_assessment.md). In brief:

| Result | Standing |
|---|---|
| A fixed pool split between current production and search for a better technology | Standard. It appears as labour split between production and research, a budget split between short and long projects, and time split between producing and searching.[^split] |
| A threshold below which nothing is searched | A consequence of a finite marginal product at zero. The nearest exact statement is the exploration threshold of the two-armed bandit.[^manso] |
| The premium $\Delta$ and its fall when the procedure improves | The pair of values for an adopted and an unadopted technology is standard.[^acgm] The comparative static in the form of §4 was not found stated. |
| A matched economy with fixed switching reproduces every price | Related to a published result that endogenous and exogenous regime switching agree to first order.[^bfor] Here the match is exact at one point by construction. |
| The limiting yield as the largest root of the price matrix | Known since 1989 and restated many times.[^perron] |
| The gap between the mean short rate and the limiting yield as two entropies | Known in general form as horizon dependence and as the decomposition of the kernel into permanent and transitory parts.[^entropy] The two one-sided inequalities are also in print.[^slope] |
| A fall in the short real rate together with a rise in growth and long yields | Not found as a flexible-price result. The usual sign is the opposite: the real rate rises on good news about future productivity.[^news] The nearest evidence finds a fall in the real short rate after such news and attributes it to monetary policy.[^ko] |
| A capacity limit that decides which effects reach the short rate, and the sign of the average slope | Not found. §§6–8 isolate displacement with both limits binding under lagged timing. The benchmark curve twists at the gestation lag. |
| A choice probability from a quantum-style instrument inside a growth and pricing economy | Not found in a general-equilibrium model. The instrument is classically reproducible, as a recent general theorem implies it must be.[^tull] |
| An experiment that randomises a private classification before or after a design discussion | Not found. The nearest laboratory evidence concerns a categorisation before an individual decision, with small and unstable effects.[^wb] |

---

### 12. How this joins §II.14

§II.14 priced a claim by asking what its owner must receive, in the states in which it matters, to give up the next best use of capital. Its §§5C–5F built economies that generate their own safe rate.

Three findings carry over and agree.

**The rate is a poor measure of what a procedure is worth.** In the twelve-date economy of §II.14 §5F, changing the order of negotiated terms raised the gain from agreements by 14% and the capabilities proven by a third, and moved the safe rate by less than one basis point. Here a better procedure is worth 1% of consumption and moves rates by half a basis point at one year and under three at long maturities.

**The rate effect depends on the alternative use of resources.** §II.14 §5E showed that the rate effect of better access lies between zero and the autarky figure, depending on how elastic the alternative use of saving is. §6 above shows the same dependence in a growing economy. Whether search is paid for out of implementation or out of consumption decides which of three effects reach the rate, and their sum takes either sign.

**A classical rule with the same probabilities gives the same prices.** §II.14 §5F showed this for a three-term instrument. Proposition 7 of the working paper and §2 above show it here. The comparison between a quantum and a classical description can only be made on choices, before any price is formed (§II.14 §4A, and [`papers/01_order_tests_methods.md`](papers/01_order_tests_methods.md)).

The shadow value of capacity in this chapter, $\psi_i=\lambda_is_i^\gamma$, is the capacity value $\psi$ of §II.14 §6: the present goods that one more unit of this year's capacity would add. In the benchmark it is 0.292 in the legacy state and 1.200 in the open state. The working paper's last section restates the participation conditions of §II.14 §8 with these prices and warns that nothing in an annual real model sets a 45-day nominal quote. That warning stands.

---

### 13. What this chapter does not show

- **No number is estimated.** The loadings, the capacity, the survival probability, the verification efficiency, the angles and the retention are chosen by hand. The benchmark was chosen so that the limit binds in both states.
- **It is a planner's economy.** Prices support the plan when one body owns the gain from an opening. The paper's own calculation shows that an inventor who keeps half the prize searches 2.84 per 100 where the planner searches 5.32, and one who keeps less than 22.6% does not search at all.
- **There is no money and no central bank.** The rates are real rates in an economy with flexible prices. Calling any of them the natural rate assumes a link to monetary policy that the model does not contain (§II.14 §5A).
- **One switchable technology.** The economy moves between two states. It has no ladder of technologies, no entry, and no obsolescence other than the lapse of the opening.
- **The same-year variant of §6 is this chapter's, not the paper's.** It changes the timing of one payoff and is solved by the same method. It shows that the sign depends on the lag. It does not say which timing is right.
- **The link from procedure to $q$ is a hypothesis.** No experiment of the proposed design has been run, and §9 shows that the design cannot separate the instrument from a simple mixture.

---

### Appendix A. Benchmark inputs

| Symbol | Meaning | Value |
|---|---|---:|
| $\beta$ | Discount factor | 0.975 |
| $\gamma$ | Relative risk aversion | 1 |
| $g_b$ | Gross growth with no implementation | 1.008 |
| $k$ | Curvature of the return to implementation | 0.70 |
| $K$ | Capacity | 0.10 |
| $Z_0$ | Legacy loadings, equally likely | 0.045, 0.095 |
| $Z_1$ | Open loadings, equally likely | 0.025, 0.245 |
| $\varphi$ | Probability that an opening survives a year | 0.72 |
| $\alpha$ | Verification efficiency | 28 |
| $a$, $b$ | Angles of the first and final discussion | 1.32, 0.75 |
| $h$ | Retention at a classification | 0.67842 |

The grid of §6 crosses three values each of $K$ (0.04, 0.10, 0.15), $\beta$ (0.96, 0.975, 0.985), $\varphi$ (0.4, 0.72, 0.9), $\alpha$ (8, 28, 50), $\gamma$ (1, 2, 4) and the upper open loading (0.12, 0.245, 0.32) with two values of the lower open loading (0.025, 0.065). That is 1,458 pairs of economies, one for each procedure.

### Appendix B. Reproducing the numbers

```bash
cd yieldfabric-thesis-sim-rust
cargo test --release -p yfm-natrate                           # 30 tests
cargo run --release -p yfm-natrate --bin natrate_replicate    # every number the working paper prints
cargo run --release -p yfm-natrate --bin natrate_extend       # §§2, 4–10 of this chapter
cargo run --release -p yfm-natrate --bin natrate_tables       # tables for version 1.1 of the paper
```

The first two programs write `results/natrate/replication.md`, `replication.json`, `extensions.md` and `extensions.json`. Both run in a few seconds. The third writes eight LaTeX tables and a file of numbers to `results/natrate/tables/`, or to a directory given as its argument. The revised paper reads its copy in `papers/natural_rate/tables/`. The simulation in §9 uses seed 20261214.

The solver works on the continuous problem. Policy evaluation is a two-by-two linear solve. Policy improvement finds implementation by a bracketed root of the first-order condition and search by comparing every stationary point with both corners. At the benchmark it converges in 6 steps with a Bellman residual of 3.6e-15. Over both grids it needs at most 7 steps and the largest residual is 7.5e-13. A 241-by-241 lattice of feasible choices cannot improve on the solution in any of the twelve economies tested.

### Appendix C. Status of each result

| Result | Source | Status | Check |
|---|---|---|---|
| Unique value and policy (Proposition 1) | Working paper | Re-derived | Lattice search cannot beat the solution, both timings |
| Supporting prices (Proposition 2) | Working paper | Re-derived | State prices sum to the bond price; stationary law consistent |
| Incentive scores and partial capture (Proposition 3) | Working paper | Reproduced | Prize 0.32309; capture cutoff 22.56%; half capture 2.843 per 100 |
| Threshold $q^\dagger$ (Proposition 4) | Working paper | Re-derived, §3 | 0.05148; search is zero below and positive above |
| Premium falls, search rises (Proposition 5) | Working paper | Re-derived, §4 | Formulas against finite differences to 2e-9 |
| Growth rises, legacy rate falls (Proposition 6) | Working paper | Re-derived, §§5–6; scope narrowed | 384 falls and no rise in 411 pairs with both limits binding |
| Mean log rate rises (Corollary) | Working paper | Reproduced | The condition holds: 0.0000577 against a bound of 0.0002360 |
| Term gap $J(v)-J(b)$ | Working paper | Re-derived as two entropies, §8 | Three expressions agree to 1e-13 |
| Classical equivalence (Proposition 7) | Working paper | Reproduced and extended to a mixture, §2 | Density matrix, disk point and closed form agree to 1e-14 |
| Classifying first equals never classifying | This chapter | Proved in one line, §2 | Unit test over all retentions |
| Three-part split of the legacy rate | This chapter | Exact identity, §6 | Parts sum to the total in all 1,052 pairs |
| Sign turns twice with capacity | This chapter | Numerical, §6 | Unit test at 10%, 12%, 13%, 14%, 16% |
| Same-year timing reverses the benchmark sign | This chapter | Numerical, §6 | 882 rises in 1,000 pairs; unit test |
| Only the one-year yield falls | This chapter | Numerical, benchmark, §7 | Unit test at maturities 1 to 30 |
| Planner searches below the growth maximum | This chapter | Derived, §5 | Unit test at the benchmark |
| Size of the experiment | This chapter | Delta method and simulation, §9 | 100,000 replications |
| All printed and stored numbers | Working paper | 221 of 221 comparisons agree | `natrate_replicate` exits with an error on any disagreement |

[^hlw]: K. Holston, T. Laubach and J. C. Williams impose a one-for-one link between trend growth and the natural rate because the relationship "is not well identified in the data" ([FRBSF Working Paper 2016-11](https://www.frbsf.org/wp-content/uploads/wp2016-11.pdf)). J. D. Hamilton, E. S. Harris, J. Hatzius and K. D. West find a correlation between average growth and average real rates across US cycles of −0.40, or +0.32 with one cycle dropped ([Hutchins Center Working Paper 16](https://www.brookings.edu/wp-content/uploads/2016/07/WP16-Hamilton-et-al-equilibrium-real-funds-rate-1.pdf)).

[^split]: G. Barlevy, [On the timing of innovation in stochastic Schumpeterian growth models](https://www.chicagofed.org/-/media/publications/working-papers/2004/wp2004-11-pdf.pdf), Federal Reserve Bank of Chicago Working Paper 2004-11; P. Aghion, G.-M. Angeletos, A. Banerjee and K. Manova, [Volatility and growth: credit constraints and the composition of investment](https://economics.mit.edu/sites/default/files/publications/AABM-final-web.pdf), Journal of Monetary Economics 57 (2010); B. Jovanovic and R. Rob, [Long waves and short waves: growth through intensive and extensive search](https://www.econometricsociety.org/publications/econometrica/1990/11/01/long-waves-and-short-waves-growth-through-intensive-and), Econometrica 58 (1990), the last from its abstract only.

[^manso]: G. Manso, [Motivating innovation](https://faculty.haas.berkeley.edu/manso/mi.pdf), Journal of Finance 66 (2011), equation 3.

[^acgm]: D. Anzoategui, D. Comin, M. Gertler and J. Martinez, [Endogenous technology adoption and R&D as sources of business cycle persistence](https://lbsresearch.london.edu/id/eprint/1035/1/ACGMJun2018.pdf), American Economic Journal: Macroeconomics 11 (2019).

[^bfor]: G. Benigno, A. Foerster, C. Otrok and A. Rebucci, [Estimating macroeconomic models of financial crises: an endogenous regime-switching approach](https://www.frbsf.org/wp-content/uploads/wp2020-10.pdf), FRBSF Working Paper 2020-10, Proposition 1.

[^perron]: I. Martin and S. Ross, [Notes on the yield curve](https://researchonline.lse.ac.uk/id/eprint/90208/1/Martin_Ross_Notes%20on%20the%20yield%20curve_Author.pdf), Journal of Financial Economics 134 (2019), Results 1 to 3; L. P. Hansen, [Dynamic valuation decomposition within stochastic economies](https://larspeterhansen.org/wp-content/uploads/2016/10/Dynamic-Valuation-Decomposition-Within-Stochastic-Economies-Fisher%E2%80%93Schultz-Lecture.pdf), Econometrica 80 (2012), §5, who credits D. Backus, A. Gregory and S. Zin, [Risk premiums in the term structure: evidence from artificial economies](https://econpapers.repec.org/RePEc:eee:moneco:v:24:y:1989:i:3:p:371-399), Journal of Monetary Economics 24 (1989). The 1989 paper was not read directly.

[^entropy]: D. Backus, M. Chernov and S. Zin, [Sources of entropy in representative agent models](https://archive.nyu.edu/bitstream/2451/29940/2/Backus11Jul2011.pdf), Journal of Finance 69 (2014), read in its 2011 working-paper version, where the measure is called time dependence: its equations 9 and 10 state that the difference between entropy per period over $n$ periods and over one equals minus the mean yield spread. F. Alvarez and U. Jermann, [Using asset prices to measure the persistence of the marginal utility of wealth](https://knowledge.wharton.upenn.edu/wp-content/uploads/2013/09/1216.pdf), Econometrica 73 (2005), give the permanent and transitory decomposition. The finite-state expression with the stationary weights and the eigenvector was not found written out.

[^slope]: Martin and Ross (2019), Result 8: on average the yield curve lies below the long yield when the kernel has no permanent component. The opposite case, with equal marginal-utility levels across states, is an inequality for the largest root of a non-negative matrix due to S. Friedland and S. Karlin, [Some inequalities for the spectral radius of non-negative matrices and applications](https://projecteuclid.org/euclid.dmj/1077311194), Duke Mathematical Journal 42 (1975), known here from later papers that restate it.

[^news]: R. Barsky and E. Sims, [News shocks and business cycles](https://sites.nd.edu/esims/files/2023/05/barsky_sims_news_final.pdf), Journal of Monetary Economics 58 (2011): in standard models real interest rates rise after good news. N. Gârleanu, S. Panageas and J. Yu, [Technological growth and asset pricing](https://nbgarleanu.github.io/GPY.pdf), Journal of Finance 67 (2012): rates rise at the onset of a technological epoch and fall as it is adopted. D. Papanikolaou, [Investment shocks and asset prices](https://dimitris-papanikolaou.github.io/website/assets/papers/InvTech.pdf), Journal of Political Economy 119 (2011): a positive investment shock lowers consumption today and raises the risk-free rate.

[^ko]: A. Kurmann and C. Otrok, [News shocks and the slope of the term structure of interest rates](https://fraser.stlouisfed.org//docs/publications/frbsl_wp/2012-011.pdf), American Economic Review 103 (2013), read in the working-paper version. The long rate barely moves in their estimates, and the sign of the real short-rate response depends on the price index used: with consumer prices it rises, as Barsky and Sims find.

[^group]: A. Mojzisch and S. Schulz-Hardt, [Knowing others' preferences degrades the quality of group decisions](https://www.psych.uni-goettingen.de/de/ecosop/publikationen/publications-folder/mojzisch-et-schulz-hardt-2010), Journal of Personality and Social Psychology 98 (2010), from its abstract; J. N. Lane and co-authors, [Conservatism gets funded? A field experiment on the role of negative information in novel project evaluation](https://pmc.ncbi.nlm.nih.gov/articles/PMC9531843), Management Science 68 (2022).

[^tull]: S. Tull and M. Ozawa, [Quantum-like cognition in process theories: an analysis](https://arxiv.org/abs/2604.08604), arXiv 2604.08604 (April 2026): sequential decision data of any kind admit a classical model whose hidden state is updated by each decision.

[^wb]: Z. Wang and J. Busemeyer, [Interference effects of categorization on decision making](https://jbusemey.pages.iu.edu/quantum/CatDec2016.pdf), Cognition 150 (2016): pooled over two experiments with 455 participants, the effect of a prior categorisation on a later choice probability was 0.035 for one type of stimulus and 0.008 for the other.
