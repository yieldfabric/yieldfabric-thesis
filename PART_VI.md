# Part VI — Pricing the last dollar

*An endogenous rate for an open network*

**Status.** Part VI of the thesis, from the consolidated edition *Financing the alignment economy* (14 December 2026). Read the [foundations](PARTS_IV_VI.md) first; [Part V](PART_V.md) comes before it and the [synthesis](PARTS_IV_VI.md#financing-discovery-with-outside-capital) follows. The text is the author's, converted from its LaTeX source without rewording. Passages marked *Added in consolidation* are not part of the edition. Every number is synthetic. 104 statements of this Part, most of them printed figures, were recomputed in Rust by the crate `yfm-finance` and agree with the text; see [Reproducing in Rust](PARTS_IV_VI.md#reproducing-in-rust).

---

A network has agreed to finance ten million dollars of invoices. Its investors cover eight million. Can it set the terms of an auction for the remaining two million so that its average funding cost matches the rate implied by economic activity?

It can sometimes hit that average precisely. Whether doing so helps depends on the cost of any shortfall. When the network can still choose which agreements to finance, its endogenous rate values the *next* unit of liquidity. Once it promises delivery, every missing dollar must have a credible source. The price of keeping that promise belongs in the decision to make it.

### A test of the proposed rule

In a separate controlled experiment the entire USD 10m is an external requirement. A committed line guarantees completion. Using 20,000 simulated auctions, we tune a mixture of two ceilings to deliver a 6% expected all-in cost. We then freeze the rule and test 20,000 new auctions drawn from the same distribution.

| Rule for the same USD 10m | Mean cost | Gap covered |
|:--|--:|--:|
| Aim for 6% in expectation | 5.9976% | 100% |
| Stop auction bids at 6% | 5.7978% | 100% |
| Choose the least costly tested fixed ceiling | 5.6419% | 100% |
| Compare all feasible quantities with the backup line | 5.6358% | 100% |

The targeted rule works as designed. It also spends about USD 4,386 more per 45-day batch than the cost-minimising fixed ceiling. The extra cost goes to expensive backup funding. A lower auction quote can hide a higher bill.

### Decision for a first implementation

Use the endogenous rate to decide how much funding the network can justify. Give the auction a quantity, a cost budget and an explicit completion plan. Let it improve on the budget. Treat a surprising quote as a reason to check the supply curve before changing the next batch.

> Here 6% is a test budget. It is independent of the real shadow rate derived in §§VI.6–8. The opening question concerns a USD 2m gap. The ceiling experiment uses a separate USD 10m gap to isolate the cost of completing a promise.

## VI.1 Two decisions at different times

### Before approval

Let $D$ be the value of eligible requests and $I$ be unencumbered internal liquidity after existing commitments and reserves. Credit approval determines eligibility. The network still chooses a promised amount $Q\le D$ and an external gap $G=(Q-I)_+$. If internal liquidity can be redeployed or must earn a minimum return, compare that opportunity cost with outside supply before fixing $I$.

For a common term $T$ in years put $\delta=T/10^4$. Let $V(Q)$ be the dollar value of the funded uses above principal, net of separately modelled risks and operating costs. Let $C^{\ast}(Q)$ be the lowest admissible expected dollar cost of providing the funds, including the cost of completion. In a risk-neutral cash approximation,

$$Q^{\ast}\in\arg\max_{Q\in\mathcal F}\lbrace V(Q)-C^{\ast}(Q)\rbrace ,\qquad h(Q^{\ast})=\frac{V'(Q^{\ast})}{\delta}=\frac{C^{*\prime}(Q^{\ast})}{\delta}.$$

The equality needs a smooth interior optimum. At a kink compare both sides. For indivisible invoices, compare complete feasible portfolios. The rate $h$ here is a marginal willingness to pay in annual basis points. Section [VI.7](PART_VI.md#vi7-deriving-the-open-economy-rate) derives its real consumption counterpart.

### After approval

A firm promise fixes $Q$. A supplier needs the agreed dollars even if an auction fails. Select terms $\theta$ and a fallback plan that minimise the funding bill for that promise subject to enforceable price, capacity, collateral, concentration and settlement limits. A costly shortfall can justify paying above the old marginal hurdle on some dollars. Record that cost for future commitments.

### Where an average belongs

Write $A(G)$ for the external average in bp, inclusive of standby charges attributable to this gap. Holding the internal book fixed, the incremental rate on the next dollar is

$$M(G)=\frac{1}{\delta}\frac{\mathrm{d}[\delta G A(G)]}{\mathrm{d} G} = A(G)+G A'(G).$$

So an optimum can imply an *average* target $A^{\ast}=h^{\ast}-G^{\ast}A'(G^{\ast})$. This quantity depends on the auction and the slope of supply. The two rates coincide at a locally flat average or for a buyer who takes a common quote as given.

> A fixed cost makes the average undefined at zero. Use dollar differences there. For stochastic obligations use state-valued cash flows as in [§VI.7](PART_VI.md#vi7-deriving-the-open-economy-rate). Each risk, fee and outside option enters the accounts once.

## VI.2 Translating a pool budget into auction terms

Suppose governance chooses an all-in budget $H$ from the value of the funded portfolio. Internal principal $I$ costs $r_I$ bp. Standby and other non-interest fees total $F$ dollars. For a fixed gap $G\gt 0$, the maximum *interest-only* external average consistent with that budget is

$$\bar r_{\rm ext}^{\max}= \frac{(I+G)H-Ir_I-F/\delta}{G}.$$

If the backup line is used, its drawn interest counts in this average. A negative numerator signals a funding deficit at non-negative rates. With $G=0$ there is no residual auction. With different maturities, sum actual cash flows or use matching principal-years throughout.

### An eight-million-dollar internal book

Take $I=\text{USD }8$m at 475 bp, $G=\text{USD }2$m, $H=500$ bp, $F=0$. The external budget is 600 bp. Two funders each offer USD 1m for 45 days, one at 510 bp and one at 590 bp. The lower offer stays firm when the higher one is taken.

| Settlement | External mean | Pool mean | Second lot cost |
|:--|--:|--:|--:|
| Pay each offer | 550 bp | 490 bp | 590 bp |
| Pay both the clearing yield | 590 bp | 498 bp | 670 bp |

The uniform second lot changes the bill by $2(590)-510=670$ bp on USD 1m. Both full allocations meet the blended budget. Paying each offer saves USD 986.30 under these fixed bids. Actual bidders can respond to the pricing rule.

### A budget can conceal a loss on expansion

Suppose each optional additional lot contributes just 500 bp. Buying both at their own offers destroys USD 1,232.88 relative to keeping the existing portfolio alone, despite the 490 bp blend. Under uniform payment the loss is USD 2,219.18. If both lots are already promised, the relevant alternative is the cost of fulfilling that promise elsewhere.

The original eight million may have generated genuine savings. Directing those savings to a new activity is a separate allocation decision. State the beneficiary, expected benefit and maximum subsidy.

### Competition as a constraint

A funder can compare the offered return on committed capital, including idle time and losses, with its outside option. If too little arrives within the budget, that is evidence about the feasibility of the plan. Paying every provider the budget rate would erase the information in cheaper commitments.

> One bp on USD 1m for 45 days equals USD 12.32877 on a simple 365-day basis. The offline lab varies each input. The 720 cases in `blend.csv` hold the existing book fixed and separate optional volume from full completion.

## VI.3 What it costs to fill the gap every time

A guaranteed line is a strong assumption. To isolate the mechanism, let it cover all ten outstanding USD 1m lots. In each state $\omega$, sort firm asks $s_1\le\cdots\le s_n$. The auction takes $k$ lots. Express the cash bill in bp times lots, excluding principal, and set $b_{\mathrm{USD}}=10^6\delta$.

$$P_k=\sum_{j=1}^{k}s_j\quad\text{or}\quad P_k=k s_k,\qquad C_\omega(k)=b_{\mathrm{USD}}\lbrace P_k+(10-k)f_\omega+10\phi\rbrace .$$

Here $P_0=0$, $f_\omega$ is the draw rate and $\phi$ a fee in bp on the whole commitment. With uniform settlement compare every feasible $k$, since adding a lot can reprice previous lots. With fixed individual offers use those cheaper than the line, subject to feasibility.

### How a low reported price can cost more

Take two equally likely states with $\phi=0$. In calm conditions all ten offers cost 500 bp. Under stress two cost 550 and eight cost 700. Uniform settlement pays the highest accepted rate. The line costs 800 bp. An auction accepts the largest prefix allowed by its ceiling.

| Rule | Auction share | Auction mean | All-in mean |
|:--|--:|--:|--:|
| Allow 700 bp | 100% | 600.00 bp | 600.00 bp |
| Cap at 550 bp | 60% | 508.33 bp | 625.00 bp |

The capped auction pays $[10(500)+2(550)]/12=508.33$ bp per auction-funded dollar. Its simple mean across windows is 525 bp. Neither number includes the eight missing lots in the stressed window. Paying for the residual brings the two-state average to $305+0.4f$. The cap helps relative to full auction execution precisely when $f\lt 737.5$ bp at equal fees.

### The right denominator

Measure cost on the entire requested principal over the agreed term. Report auction share and completion separately. Without a committed fallback, report dollars short, settlement delay and resulting losses. An empty auction has no observed clearing price.

### The limiting case of perfect external supply

If every residual dollar is available immediately at an identical, enforceable all-in rate $f$, independent of size, the marginal and average replacement costs both equal $f$. For optional finance expand until marginal benefit reaches $f$, or a constraint binds. An auction adds value only if it improves terms, access or information enough to justify its costs.

> The 140 scenarios in `completion.csv` include two fee assumptions, five ceilings and seven line rates under both settlements. A binding ceiling with incomplete supply gives a lower bound on the full-size quote under fixed asks.

## VI.4 Can the auction hit a target in expectation?

Yes, if the target lies in the attainable range. We require USD 10m externally for 45 days and commit the entire line at a 5 bp fee. The line draws at 800 bp. Fourteen unit providers face a common market state $S$ with stress probability .20 and a common normal shock $Z$ of standard deviation 12 bp. Each asks

$$s_j=\lceil510+110 S+Z+\epsilon_j\rceil,\qquad \epsilon_j\sim N(0,32^2).$$

Conditional readiness is independent with probability $.90-.15S$. The idiosyncratic errors are independent of each other, readiness and the common shocks. A uniform-price auction accepts up to ten eligible offers, cheapest first.

> **Figure VI.1.** Expected cost including the line. Markers give ceilings of 540, 600 and 675 bp. The second environment raises stress probability to .45 and the line rate to 900 bp. The plotted costs come from separate test samples. [Open the figure (PDF)](papers/financing/figures/cap.pdf).

### Setting the parameters before the bids arrive

Search 85 ceilings, 480 to 900 bp in five-bp steps, on 20,000 training books. The nearest to a 600 bp expected cost is 540 bp. The least expensive is 675 bp. To remove rounding as an explanation, randomise independently between 540 and 545, with probability .805662 on the former. This hits 600 bp exactly on the training distribution.

On 20,000 fresh books the mixture costs 599.76 bp. The frozen 675 ceiling costs 564.19 bp. The paired difference is 35.57 bp with a 95% Monte Carlo interval of 34.82 to 36.33 bp. All strategies cover the same principal. The mixture is a diagnostic for equality targeting.

> Each state draws one common $Z$ with mean zero. Randomisation is integrated out analytically. The interval uses independent test books and conditions on the trained policies. It excludes uncertainty about the model itself.

## VI.5 What the ceiling changes

### The ledger behind the result

The table separates the share procured in auction from the cost of getting all ten lots on time. The tail column averages the costliest 5% of complete books. All rates are annual bp. The flexible rule compares every firm prefix with the backup line once the book is known.

| Ordinary test | Auction share | Auction bp | All-in bp | Tail bp |
|:--|--:|--:|--:|--:|
| 540 ceiling | 74.52% | 525.56 | 600.48 | 805.00 |
| 600 ceiling | 85.73% | 537.30 | 579.78 | 791.63 |
| 675 ceiling | 98.48% | 555.46 | 564.19 | 698.29 |
| Flexible quantity | 97.96% | 553.55 | 563.58 | 694.72 |
| **Stress test** |  |  |  |  |
| 540 ceiling | 52.37% | 525.39 | 708.83 | 905.00 |
| 600 ceiling | 68.55% | 544.11 | 661.05 | 898.83 |
| 675 ceiling | 96.77% | 583.00 | 598.23 | 740.57 |
| Flexible quantity | 97.35% | 583.81 | 597.18 | 731.64 |

The 540 ceiling keeps the visible rate almost unchanged between environments. The cost of the complete obligation rises by 108.35 bp. The policy tuned to exactly 600 bp in training costs 707.95 bp under stress. A strategy can appear stable precisely because its expensive trades have moved off the auction screen.

### What a 6% objective means

A mean budget is different from a promise about every auction. In the stressed sample the 675 ceiling satisfies the mean budget and still exceeds 600 bp in 44.56% of windows. A hard constraint in every state would fail whenever no offers arrive and the line costs more than the budget.

Before promising the amount, specify expected expense, maximum tolerated shortfall probability and a tail-loss budget. If these cannot coexist, reduce new commitments, secure cheaper capacity or explicitly fund the deficit. A price ceiling cannot create capacity.

> The 675 bp choice is specific to this supply model. Holding offers unchanged under individual payment gives a lower test cost of 530.35 bp with flexible execution. That comparison excludes strategic changes to bids and entry.

## VI.6 From intent to demand for liquidity

The 600 bp experiment asks what happens *given* a budget. Now derive the marginal rate in the real economy carried forward from Parts IV and V. The model has two stages. A sequence of meetings generates potential agreements. A household values the resources needed to act on them.

### What we carry forward

Fix the meeting order AM, MB, AB. Use the channel in [§IV.3](PART_IV.md#iv3-two-roles-for-a-hamiltonian) with its final AB projection. Use independent approvals and no trial or disruption. This returns us to the same domestic opportunities as the closed benchmark. The only new instrument is access to outside goods against a future payment.

At strength $p$ write $t=\sqrt{1-p}$. After AM and MB, the target overlap of the two principals is $q_0$. The final meeting transfers a fraction $p$ of the remaining mass into the target. Hence

$$q_0=(1-t)(2+3t+t^2-2t^3)/8,\qquad q=q_0+p(1-q_0).$$

This is a concrete route from the generator to an input of the economic model. A change in meeting order can change the distribution before an auction has taken place.

### From a proposal to an exercise opportunity

At $p=.6$ the overlap is .669675. Assume independent conditional consent .8, so each of three independent opportunities is approved with probability $z=.8q=.535740$. The count $N$ of approvals has law $\pi_n=\binom3n z^n(1-z)^{3-n}$. Liquidity demand is $D_N=.1N$ goods. No consent means no funded request.

This is where the Hamiltonian enters the rate calculation. It changes the distribution of possible uses. Preferences, technology, reserves and external terms are additional assumptions. A classical process reproducing the same conditional law yields the same prices here.

### An order effect with outside finance

With identical outside supply starting at 400 bp, moving from the indirect path alone to direct contact last raises optimal imports from .03771 to .16995 and the domestic rate from 422.63 to 501.97 bp under incremental settlement. The comparison changes the probability of acting, holding technology and funding conditions fixed.

> The [joint calculation](PARTS_IV_VI.md#financing-discovery-with-outside-capital) restores research and disruption. Keeping them out of this comparison isolates the effect of opening the economy. `open_economy.csv` also evaluates no direct meeting and direct contact first or second.

> *Added in consolidation.* In the closed economy of [§IV.9](PART_IV.md#iv9-when-does-liquidity-first-become-valuable) the rate moves by 0.19 bp between direct contact first and direct contact last (5.8330% against 5.8349% a year), although the proposal probability rises from 35.01% to 66.97%. With outside supply the same change of order moves imports and the rate visibly. [§II.15](PART_II_NATURAL_RATE.md) §13 reaches the matching conclusion in its own economy: the rate is a poor measure of what a procedure is worth.

## VI.7 Deriving the open-economy rate

Imports $x$ arrive today and create repayment $P(x)$ at settlement. The household invests $K$ and keeps reserve $L$. One good serves as numeraire at both dates. Let $Y_0=Y_1=100$, $0\le x,K\le .5$, $0\le L\le .3$, $T=45/365$ and $\delta=T/10^4$.

```math
\begin{aligned}
c_0 &=Y_0+x-K-L,\\
c_{1n}&=Y_1+1.02K-.025K^2+L+.012\min(L,.1n)-P(x),\\
W(x)&=\max_{K,L}\lbrace \log c_0+\textstyle\sum_n\pi_n\log c_{1n}\rbrace .
\end{aligned}
```

At fixed $x$, let $\mu_0=1/c_0$ and $\mu_1=\sum_n\pi_n/c_{1n}$. These are the value derivatives of the endowments. One more good now trades against $R=\mu_0/\mu_1$ certain goods at settlement. The annualised rate and the envelope derivative follow directly.

$$r_H(x)=\frac{R-1}{\delta},\qquad W'(x)=\mu_0-\mu_1P'(x)=\mu_1\delta\left[r_H(x)-\frac{P'(x)-1}{\delta}\right].$$

Thus the domestic optimum equates the value of the next good with its full marginal bill. At zero, stop if $W'(0)\le0$. At the upper limit a positive derivative signals a binding constraint.

### How the domestic rate adjusts

For interior investment $1.02-.05K=R$. Put $\mathbb Q_n=R c_0\pi_n/c_{1n}$, which sums to one. For an interior reserve the one-sided derivatives require

$$\mathbb Q(D_N\gt L)\ \le\ (R-1)/.012\ \le\ \mathbb Q(D_N\ge L).$$

The reserve can move substantially while the probability of drawing the next unit changes very little. A stable rate can coexist with rapidly changing capacity.

If external payment depends on state, use $W'(x)=\mu_0-\sum_n\pi_nP_n'(x)/c_{1n}$ when payment schedules and probabilities are otherwise fixed. Bad-state costs carry higher weight. A simple expected cash cost can miss this exposure.

### Why the market observation matters

At $a=400$ in the supply example that follows, access to imports lowers the shadow from 583.49 to 501.97 bp. At $a=600$ the first unit already costs more than 583.49 bp. The optimal import is zero and there is no transaction rate to feed back.

> Both consumption levels stay positive. Concave output, convex payment and log utility make the first-order and boundary checks sufficient here. If approvals change with $x$, add the derivative of their probabilities.

## VI.8 One supply curve, three prices

Let investors' minimum compensation rise with the amount supplied, $s(x)=a+600x$ bp. Hold bids fixed and certain. Under incremental settlement each small supplier receives its required price. Under uniform settlement the whole new cohort receives $s(x)$. Both return principal.

```math
\begin{aligned}
P_{\rm inc}(x)&=x+\delta\int_0^x s(u)\thinspace \mathrm{d} u=x+\delta(ax+300x^2),\\
P_{\rm uni}(x)&=x[1+\delta\thinspace s(x)].
\end{aligned}
```

For $a=400$, the closed economy values the next unit at 583.49 bp. Opening to new capital changes this shadow price as well as the allocation.

| Decision rule | Imports | Mean paid | Last ask | Shadow |
|:--|--:|--:|--:|--:|
| Incremental bill | .169949 | 450.98 | 501.97 | 501.97 |
| Uniform, buyer internalises repricing | .115630 | 469.38 | 469.38 | 538.76 |
| Uniform, price-taking equilibrium | .169914 | 501.95 | 501.95 | 501.95 |

> **Figure VI.2.** Incremental settlement. The dark curve comes from optimising domestic investment and reserve at each import level. The first crossing prices the last dollar. The second equates the shadow rate with the average payment. [Open the figure (PDF)](papers/financing/figures/crossing.pdf).

A buyer who moves the common rate faces $a+1200x$ at the margin. A competitive buyer takes the common rate as given, then the market clears. In the latter case the endogenous rate really is the average external rate. This is an equilibrium property. A clock alone cannot enforce the price-taking assumption.

> Uniform payment transfers $300\delta x^2$ extra goods to outside lenders relative to their reservation costs at the same $x$. The domestic criterion treats payments abroad as a cost. A joint welfare analysis must also include the recipients.

## VI.9 The price of forcing equality

**Proposition.** *With a rising linear average bill, using the optimal marginal rate as a fixed average target doubles the chosen amount before bounds.*

Let $A(x)=a+\beta x$, $\beta\gt 0$. The derivative of $xA(x)$ is $a+2\beta x$. At an interior optimum $h^{\ast}=a+2\beta x^{\ast}$. If the operator adjusts volume until $A(x)=h^{\ast}$, the solution is $2x^{\ast}$. The result describes this particular volume rule. It does not apply to a fixed gap, a flat curve or a price-taking buyer.

### What if the network recomputes its rate after every fill?

Compare four rules with incremental settlement. The gain column is the change in domestic log utility from the closed economy, multiplied by one million. A negative number means the network would have done better without imports.

| Target used for procurement | Imports | Mean bp | Gain |
|:--|--:|--:|--:|
| Marginal bill equals current shadow | .169949 | 450.98 | 1.8670 |
| Average equals closed shadow, capped | .500000 | 550.00 | $-9.9169$ |
| Average equals solved optimal shadow | .339898 | 501.97 | $-1.2702$ |
| Average equals current shadow | .204720 | 461.42 | 1.7357 |

Re-solving the shadow improves the last rule, yet sacrifices 7.03% of attainable gains. At $a=500$, it buys .129185 against an optimum of .064596 and loses 59.35% of attainable gains. Both domestic rates round to 538.76 bp. Near a flat section, matching the displayed rate is a poor check of the allocation.

### A blended target can introduce several solutions

Add a legacy position $D=.2$ at 600 bp with an exactly offsetting asset, leaving net endowments unchanged. The reported blended cost is $B(x)=[600D+x A(x)]/(D+x)$. Its marginal bill remains $B+(D+x)B'=A+xA'$.

At $a=400$, $r_H(x)=B(x)$ has crossings at .118781 and .141926. A small positive adjustment in the direction $r_H-B$ moves away from the first and toward the second. At zero the gap is negative, so a projected adjustment can also stay at zero. No economic opportunity changed.

### An average target derived from the optimum

For these linear bills, when the buyer internalises the full change in payments, $A^{\ast}=(a+h^{\ast})/2$. For the incremental case, the network values the last unit at 501.97 bp and budgets 450.98 bp on average. Both figures come from the same optimum. Any average goal should move with volume and the shape of outside supply.

> The gap slopes at the two crossings are $+211.68$ and $-1021.76$ bp per good. A matched legacy position at 300 bp instead produces a crossing at .257571. These examples isolate accounting feedback from changes in net wealth.

## VI.10 An optimal rate can destabilise execution

Suppose the network observes its exact shadow rate after choosing imports for one cohort. All fundamentals remain fixed. The next independent cohort moves a fraction $\alpha$ towards the quantity offered at that rate, with brackets denoting projection to the feasible interval.

$$x_{t+1}=(1-\alpha)x_t+\alpha \left[\frac{r_H(x_t)-a}{600}\right]_0^{.5},\qquad \lambda=1-\alpha+\alpha r_H'(x^{\ast})/600.$$

A small error shrinks when $|\lambda|\lt 1$. Even the right target can produce an unstable path if reacting to it changes the value of the next unit too rapidly.

> **Figure VI.3.** With $a=400$ and $x_0=0$, the undamped rule alternates between zero and .305821. A ceiling 10 bp above the true equilibrium narrows the cycle. Quarter adjustment converges. The dotted line marks the optimum. [Open the figure (PDF)](papers/financing/figures/cycle.pdf).

### The stability threshold can be derived

At the optimum with $L=.2$ fixed at a demand knot, let $H_1=1/\mathbb{E}[1/c_1]$ and $J_1=H_1^2\mathbb{E}[1/c_1^2]$. Differentiate $R=H_1/c_0$. Use $K'=-R'/.05$, $P'=R$ and $H_1'=J_1(RK'-P')$ to obtain

$$r_H'=-\frac{R(1+J_1)}{\delta[c_0+R(1+J_1)/.05]}=-1166.39 .$$

Local stability requires $0\lt \alpha\lt .67935$. Responses stop alternating locally at $\alpha\le .33968$. At $a=500$ the reserve adjusts in the interior and the numerical slope is only $-.02877$. Full adjustment then converges. The appropriate gain is state dependent.

### A stale limit can look accurate

Raise the supply intercept from 400 to 500 bp. A ceiling 10 bp above the old equilibrium leaves imports 69.1% below the new optimum. Widening the old margin to 25 bp still leaves a 30.4% shortfall, yet the domestic shadow differs from the optimal shadow by less than .001 bp. Monitor missing volume as well as the rate.

> Eighty cohorts per policy. At $a=400$ the undamped cycle loses .0690 millionths of utility relative to remaining closed, averaged over the last 40 windows. With the 10 bp margin it oscillates between .137551 and .186616.

## VI.11 Learning from an auction without chasing it

Price and volume move together. Let $q$ be millions of dollars of capacity, restricted here to $[1,5]$. Set marginal value $v-aq$ and the market quote $y_t=c_t+bq_t+\epsilon_t$. The observed price can rise solely because the network asked for more. Estimate the intercept using an assumed slope $B$ and gain $g$.

$$q_t=\left[\frac{v-h_t}{a+B}\right]_1^5,\qquad h_{t+1}=(1-g)h_t+g(y_t-Bq_t).$$

In this section $h_t$ estimates external supply at zero depth. It is separate from the domestic rate $v-aq_t$. With no noise and interior quantities, the equilibrium is $q^{\ast}=(v-c)/(a+b)$. Substituting the first equation into the second gives the error multiplier

$$\lambda=1-g\frac{a+b}{a+B},\qquad 0\lt g\lt \frac{2(a+B)}{a+b}\quad\text{for convergence}.$$

For $v=560$, $a=10$, $b=20$ and $c=470$, efficient capacity is USD 3m. Raw feedback with $B=0$ and $g=1$ has multiplier $-2$. Correctly removing the volume effect gives zero. With one extra window of delay, the characteristic equation becomes

$$z^2-(1-g)z+g(b-B)/(a+B)=0.$$

At $B=0$ and $g=.6$ the immediate rule is stable. With delay the roots have modulus $\sqrt{1.2}\gt 1$. Projection bounds losses but allows persistent oscillation.

### When a quote is missing

A capped book may not reveal the next quote. A print on a smaller amount cannot stand in for a full-size observation. Record the observed depth, the last executable tick, rejected volume and why collection ended. Compare quotes at common depth, currency, term, priority and protection. If several curves fit the data, retain a range.

Once a new external curve is plausible, solve the quantity and domestic shadow together. Adding the whole clearing yield to an internal rate would charge for the same marginal dollar twice.

### What is identified?

One price and one volume give one equation for the intercept and slope. Estimating both needs variation in depth or a structural assumption. Unobserved risk changes, bidder markups and readiness shifts can all move the fitted intercept. Treat it as an effective offer curve until the components are independently identified.

> This is a separate local model. The offline lab starts at USD 2.9m to reveal small instabilities. Its control limits apply to an estimator or to capacity. Section [VI.13](PART_VI.md#vi13-what-happens-to-the-five-invoices) separately tests hard contractual price limits.

## VI.12 How wide should a review band be?

Under the linear curves of [§VI.11](PART_VI.md#vi11-learning-from-an-auction-without-chasing-it), the dollar loss from choosing $q$ instead of $q^{\ast}$ is the triangle between value and cost. With $b_{\mathrm{USD}}=\text{USD }12.32877$ per million per bp, a correct slope and an interior decision,

$$\mathcal L=\frac{b_{\mathrm{USD}}(a+b)}{2}(q-q^{\ast})^2 =\frac{b_{\mathrm{USD}}}{2(a+b)}(h-c)^2 .$$

A USD 10 loss tolerance implies an intercept error no greater than 6.98 bp. If an independent estimate $\tilde c$ has a credible error bound $e$, a sufficient test is $|h-\tilde c|+e\le6.98$. If $e$ already exceeds the budget, improve the measurement or review the decision. The number has no standing as a live auction limit.

### An outlier or a genuine move?

A 30 bp surprise is either temporary noise or a persistent change with conditional probability $\pi$. With two possible intercepts and quadratic loss, the best next adjustment is $30\pi$ bp. At even odds the expected loss is USD 46.23. Blindly accepting or ignoring the signal costs USD 92.47 in expectation. Independent verification can be worth buying.

### A controlled comparison

We simulate 2,000 independent paths of 96 windows per regime. The intercept switches between 470 and 500 bp. Each quote has 2 bp normal noise plus an occasional random $\pm60$ bp error. When the adjusted surprise exceeds 6 bp, the verification policy buys two extra quotes for USD 2 total and uses the median of three. Values below are mean loss per window, including checks.

| Controller | Base | Fast | Shared error | Noisy |
|:--|--:|--:|--:|--:|
| Remove depth, update fully | USD 33.24 | USD 37.42 | USD 33.24 | USD 78.83 |
| Remove depth, update half | 20.64 | 35.19 | 20.64 | 31.01 |
| Fixed reference $\pm5$ bp | 60.76 | 69.65 | 60.76 | 38.44 |
| Move at most 5 bp | 19.58 | 46.28 | 19.58 | 6.32 |
| Move at most USD 250k | 16.49 | 43.07 | 16.49 | 6.19 |
| Verify large changes | 10.88 | 37.70 | 33.58 | 12.64 |

Independent confirmation helps in the base regime. Shared errors remove that advantage. Tight limits work well against rare real changes and frequent bad observations. They delay adjustment when fundamentals move often.

> Switch and spike probabilities are 5% and 4% in base and shared, 20% and zero in fast, 1% and 12% in noisy. Only the spike is shared. Paired base saving from verification versus full adjustment is USD 22.35, 95% interval USD 21.79–22.92.

## VI.13 What happens to the five invoices?

Return to the five synthetic requests in Part V. Each requires an USD 800k senior and a USD 200k pool commitment together. A separate USD 100k first-loss stake requires 1,010 bp. Let $J=\text{USD }1$m, $U=J(1-.005T)$ net of deduction, $y=.97^T$, $b_{\mathrm{USD}}=J\delta$. Hold the combined risk charge at USD 2,119.9158 and service cost at USD 100. For after-risk senior and pool rates $s,p$, the required face amount and supplier cost are

$$w=.8s+.2p,\quad F=J+\frac{b_{\mathrm{USD}}(w+.1\times1010)+2219.9158}{y}, \qquad u=(F/U-1)/\delta .$$

The supplier limits are $924.2814+(40,15,0,-1,-2)$ bp, already 10 bp better than their outside quotes. Solving $u\le u_i$ gives maximum $w$ of 629.20, 604.31, 589.38, 588.38 and 587.39 bp.

### The reverse Dutch clock used here

The protocol raises its offered yield by one bp per tick. Providers privately accept at their first eligible tick and receive their individual committed yields. Each has one unit. Senior alternatives are $(517,521,522,523,526,532)+\Delta$ and pool alternatives are $(794,799,803,806,810)$ bp. Require each alternative plus 10 bp and minima of 530 and 810. A later start pays every cheaper entrant the opening yield.

Rank each layer in ascending order, breaking ties by ID. Pair equal ranks. Retain the largest feasible prefix and assign its most expensive pair to the highest supplier budget, continuing downwards. Both legs must be present. This reproduces the Part V rule.

| Senior shock | Affordable | Cap 538 | 534–538 | Fifth ask |
|:--|--:|--:|--:|--:|
| 0 bp | 5 | 5 | 3 | 536 |
| $+2$ bp | 4 | 4 | 3 | 538 |
| $+8$ bp | 2 | 1 | 1 | 544 |
| $+12$ bp | 2 | 0 | 0 | 548 |
| $+25$ bp | 2 | 0 | 0 | 561 |

With all providers ready, a 2 bp increase raises the fifth ask from 536 to 538. The last winning senior yield *falls* from 536 to 535 because one invoice drops out. The auction result alone gives the wrong direction for a supply update.

> Counts are complete invoices. The affordability ceiling is 584 bp, the highest possible integer senior rate given the richest supplier and cheapest pool. The 536 reference is a book observation, independent of the real shadow rate.

## VI.14 A ceiling can permanently exclude capital

Keep the actual opportunity costs fixed. Each of eleven providers is independently ready with probability .9 in each window. Start with centre 536 bp and set the next ceiling to the last winning senior price plus a width $w$. Keep the centre if nothing fills. Enumerating all $2^{11}$ subsets gives an exact transition matrix for the centre.

> **Figure VI.4.** Identical fundamentals and readiness probabilities. Changing only the ceiling increment changes the expected number funded. The 12 bp rule can reach every baseline senior quote even from the lowest centre. [Open the figure (PDF)](papers/financing/figures/trap.pdf).

At zero shock the senior asks are 530, 531, 532, 533, 536 and 542. At a width of 2 bp, once the centre drops to 533 or below, the ceiling cannot reach 536 again. A batch starting at 536 stays there with probability .636454. After twelve batches the probability of excluding the fifth quote from the next round is $1-.636454^{12}=99.56$%. Expected fills decline from 4.174 to 3.541, versus 4.417 without this moving cap.

### Path dependence even with every provider present

An immediate jump in senior costs from 0 to $+8$ gives five, then one, then one fill. A path through $+1$ to $+8$ gives five, five, two, two. In the latter case a temporary increase raises the centre just enough to admit the next offer. The same final market supports different volumes.

A symmetric band can hurt on the lower side too. At baseline a 534 opening lifts three winning rates and removes two invoices. Total gains over outside alternatives drop from USD 1,958.30 to USD 1,548.00. The remaining contracts have more headroom against limits. These metrics measure different priorities.

> At width 3 bp the exclusion probability after twelve batches is 7.74%. A width of 3 bp reconnects 533 to 536. Exclusion refers to the eligibility of that quote, regardless of readiness. It is a property of this discrete book.

## VI.15 A stopping rule that preserves affordable fills

Under fixed commitments, one can limit the initial search and still recover the full affordable book for the Part V matching rule. Treat the band edge as a checkpoint. Keep transaction-specific affordability limits binding throughout.

1. Lock pool offers. Collect private, irrevocable senior stops through a first checkpoint of 538 bp. Calculate the current feasible number of complete invoices.
2. For every unseen possible senior order, add a hypothetical order one tick higher than the checkpoint. Recompute the maximum feasible prefix.
3. If even this optimistic completion adds no volume, stop. Otherwise continue to the next checkpoint. Test 540, 544, 552, 568 and finally 584 bp.

### Why the certificate works

Any remaining genuine offer must be at least one tick higher, and missing providers may never appear. The hypothetical list has weakly cheaper ordered costs at every rank. It therefore upper-bounds feasible volume. When it cannot improve the count, later orders also cannot displace the cheaper prefix at unchanged volume.

| All ready | Through 538 | Final fills | Stop in bp |
|:--|--:|--:|--:|
| No shock | 5 | 5 | 538 |
| $+8$ bp | 1 | 2 | 540 |
| $+12$ bp | 0 | 2 | 544 |
| $+25$ bp | 0 | 2 | 568 |

Across eight stresses and all 2,048 readiness subsets, the procedure produces the same winners and prices as full affordable collection in all 16,384 cases. With .9 independent readiness and no shock, it extends 26.92% of batches and gains a fill in 24.22%. It uses 3.49 extra ticks per batch on average.

### The cost of waiting

Relative to a hard 538 stop, the expected outside-alternative score rises USD 30.85 per batch, while the limit score falls USD 28.76. Both deduct USD 500 when fewer than two invoices clear. At a constant cost per extra tick, the first gain disappears at approximately USD 8.85 per tick. Timing and strategic entry can change both calculations.

> The stopping certificate proves execution equivalence for this prefix rule with firm offers and budgets. It does not reveal the unobserved fifth quote, prove globally efficient matching or establish that a clock beats sealed orders.

## VI.16 A new incentive to withhold

Today's winner may own a large exposure to tomorrow's benchmark. Even a one-shot truthful auction can acquire a strategic problem when the protocol reuses its price. Isolate that problem in two windows with no discounting, USD 1m lots and the same 45-day term.

### A transparent two-window counterexample

A reverse second-price auction buys one unit. A, B and C have costs 520, 530 and 550 bp. The winner receives the next lowest offer up to a 570 bp maximum. In the next window only A is offered four new lots at

$$p_2=\min\lbrace 565,\ 530+[\tfrac12(p_1-530)]_{-u}^{u}\rbrace .$$

A accepts if the offer covers its cost. With no first-window trade set the change to zero. B and C bid at cost throughout.

If A competes honestly, it earns ten bp on the first lot. Withholding raises $p_1$ from 530 to 550 and sacrifices that margin. Its private gain from withholding is $b_{\mathrm{USD}}[4\min(10,u)-10]$. Without a limit it earns USD 369.86 more while the network loses USD 123.29 from using a costlier first provider. Transfers cancel in this network measure.

| Update limit | Gain from withholding | Fills after real $+15$ bp shock |
|:--|--:|--:|
| Unrestricted | USD 369.86 | 5 of 5 |
| 3 bp | USD 24.66 | 1 of 5 |
| 2.5 bp | USD 0.00 | 1 of 5 |
| 2 bp | −USD 24.66 | 1 of 5 |

### The same incentive on a yield clock

Let A cost 529, B 531 and C 550. Start at 530, raise by one bp, give B priority on ties. A can win now only at 530. Withdrawing gives B the lot at 531. The half-bp increase on four future lots outweighs A's current one-bp margin. Net private gain is USD 12.33.

In the second-price example, excluding A from both the contemporaneous signal and its historical baseline eliminates its direct influence. The control price is 550 without a shock and 565 after a genuine 15 bp shift. The new offer then rises to 537.5 and all five lots clear under honest participation.

> These are unilateral deviations, with fixed rivals and no collusion. Related entities, weak competition or shared data can defeat exclusion. Changing tick size can also change the best strategy. See `strategic/feedback.csv`.

## VI.17 An operating rule for YieldFabric

### 1. Value the opportunities

For each term and currency, derive a schedule of willingness to pay from documented agreements, expected exercise, reserves and competing uses. Separate eligible requests, desired draws and irrevocable promises. Retain the closed shadow as a counterfactual and solve the open allocation using current outside supply. The difference measures the effect of access to external funding in that model.

### 2. Approve a feasible funding plan

For each candidate volume, compare internal opportunity cost, outside auction offers and committed lines. Include standby fees, drawn interest, collateral and operational expense. Check adverse states, late settlement and lost providers. Charge expected losses and capital protection once. Commit only the quantity covered by the approved plan.

The model's real rate requires a currency and term conversion before use. With certain gross inflation $\Pi_T$, the nominal gross counterpart is $R\Pi_T$. With uncertain inflation or defaults, use state-contingent cash flows. Price each senior, mezzanine or first-loss claim through its waterfall and its own participation constraint. A first-loss target return is contingent. A senior print alone cannot identify it.

### 3. Give the auction a budget and a fallback

Set the requested residual $G$, a maximum dollar bill, permitted maturities and risk limits. Collect firm quotes, evaluate complete allocations and use a checkpoint when a soft review boundary is reached. Honour binding supplier limits. Route any pre-authorised shortfall to committed capacity. Never increase the paid rate just to consume unused budget.

### 4. Update the network after settlement

Store every quote's size, time, eligibility, ownership group and execution outcome. Preserve censoring and reasons for a failed fill. Track the external curve at common sizes alongside actual all-in interest per requested dollar-year. Estimate feedback speed from local slopes and observation delay. Freeze automated benchmark updates when the signal depends on its beneficiary or lacks comparable depth.

### 5. Assign gains explicitly

Distinguish savings for originators, returns to providers, reserves and funding for exploration. If the protocol wants to sustain participation, a transparent commitment fee can purchase availability. Compare its cost with the shortfalls avoided.

> These are proposed controls for shadow testing. No benchmark in this paper is an executable quote, a facility commitment or a recommended production limit.

## VI.18 What would change the conclusion?

### When an average is the right target

With a competitive common rate taken as given, a marginal buyer can face the same price as the average on new funds. A network may also have a contractual distribution objective or a long-run participation requirement that explicitly values what funders receive. Then the additional benefit of paying more must enter the objective, and it should be measured against direct capacity commitments.

The controlled experiments hold future supply fixed except for the stated strategic responses. They cannot tell us how much extra capital a better history of realised returns would attract. To assess that possibility, model available capital next period as a function of realised net returns, idle time, loss experience and competing investments. Include the continuation value of reliable capacity in the marginal decision.

### A shadow pilot with a falsifiable comparison

Freeze each book before seeing its outcomes. Record identical eligibility, inventory and backup terms for every replay. Run four policies on the same offers. Compare the current process, an expected-average target, a hard threshold and a least-cost complete allocation with review checkpoints.

| Question | Evidence to retain |
|:--|:--|
| Was capital needed? | Eligible demand, actual draw request, alternative funding, withdrawal and reason for rejection. |
| Was execution better? | Total dollars per matched term, committed line cost, fulfilment by deadline and avoidable delay. |
| Who gained? | Supplier cost versus outside offer, funder net yield including idle balances, fees, realised losses and reserve transfers. |
| Was it stable? | Coverage after a shock, time to recover, excess changes in quantity and sensitivity to removing a provider group. |
| Did access persist? | Repeat participation, depth at constant terms, concentration, renewals and future shortfalls. |

Reject a savings claim if it disappears after including the line, matching volume or controlling for risk. Reconsider equality targeting if it demonstrably buys sufficient future capacity or creates a separately valued transfer. A static replay cannot establish that effect.

> The strongest finding is a decision rule under explicit assumptions. A fixed-book replay cannot recover unsubmitted bids or estimate outcomes of unfunded contracts. The effects on growth, innovation and systemic stability remain open.
