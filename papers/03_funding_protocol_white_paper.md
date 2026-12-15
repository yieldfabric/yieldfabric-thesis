# What a first-loss stake costs in receivable funding, and what removes the cost

*Working note, December 2026. Every parameter is synthetic and comes from §II.14 of the thesis. There is no field data. Nothing here is investment, legal, tax or accounting advice.*

## Summary

A supplier sells a 45-day invoice for cash today. The supplier posts a stake that takes the first loss, a pool takes the next loss, and senior notes fund the rest. The note asks what this structure costs the supplier and which part of the cost the design can remove.

1. **Moving losses between the three layers does not change the total cost.** Across fifteen structures (stake from 2% to 30% of the advance, pool share from 5% to 60%) the aggregate rate is 4.8832% in every case once the stake earns the safe rate. This is the Modigliani–Miller result. It is a benchmark and an audit test, not a discovery.
2. **The one cost that depends on the form of the structure is the time value of a stake that sits in cash.** It equals the stake, times the gap between the safe rate and what the stake earns, discounted over the term and grossed up for non-performance. At a 10% stake and a 3.6% safe rate it is 36.19 basis points of the supplier's annual cost, or 3.62 basis points for each percentage point of stake.
3. **Holding the stake in a money fund removes about 96% of that cost.** With a fund that yields 15 basis points less than the safe rate the cost falls to 1.51 basis points. The saving is lost only if the fund's expected loss per 45-day term exceeds 0.44% of the stake, for example a 10% loss with a 4.4% chance every term.

Results 1 and 3 restate known finance and existing practice. What appears to be unpublished is the costing itself: a closed form and a basis-point figure for the idle stake in receivable finance, with its sensitivities and the conditions under which a yield-bearing stake stops being worth it.

## 1. The structure

Per dollar advanced to the supplier:

| Layer | Who | Capital | Loss it absorbs |
|---|---|---|---|
| Stake | the supplier (originator) | k, posted separately | the first k |
| Pool | shared intermediate capital | q of the advance | the next q |
| Senior | note holders | 1 − q of the advance | the remainder |

The term is T = 45 days. The operator charges a fee of 0.5% a year. Each funder requires the safe rate, the price of the losses its layer bears, and an opportunity price λ for the capacity it commits. The central book has twelve equal buyers, a stake of 10%, a pool share of 20%, an annual default probability of 3% for each buyer, a recovery of 60% and a default correlation of 0.15.

In the central case the safe rate is 3.603%, the priced share of the advance that performs is 0.99171, and the priced loss per dollar advanced is 15.47 basis points in the stake, 0.01 in the pool and effectively zero in the senior notes. The layers therefore earn 18.48%, 3.62% and 3.62% a year, and the supplier pays 5.970% a year on net proceeds.

## 2. Four costs

Let D be the discount factor over the term, P[Y] the priced performing share, and e the simple rate the posted stake earns. The income the book must pay per performing dollar advanced is

```text
c · P[Y] = (1 − D)/T                 time on the advance
         + k · (1 − D(1 + eT))/T     time on the stake
         + Σ w_j λ_j                 agreements displaced by the capital used
         + P[L]/(A·T)                priced loss
```

The first and last terms belong to the invoice book. The third is the price of scarce capital. The second exists only because of how the stake is held. With r0 = (1/D − 1)/T it simplifies to

```text
time cost of the stake = k · (r0 − e) / ((1 + r0·T) · P[Y])
```

## 3. The split of losses is neutral, and when it is not

With every opportunity price set to zero and the stake earning the safe rate:

| Stake | Stake rate | Pool rate at q = 5% / 20% / 60% | Total |
|---:|---:|---|---:|
| 2% | 35.58% | 14.59% / 6.39% / 4.54% | 4.8832% |
| 6% | 20.75% | 4.03% / 3.72% / 3.65% | 4.8832% |
| 10% | 12.65% | 3.63% / 3.62% / 3.62% | 4.8832% |
| 20% | 6.33% | 3.62% / 3.62% / 3.62% | 4.8832% |
| 30% | 4.22% | 3.62% / 3.62% / 3.62% | 4.8832% |

The individual rates move a great deal. The total does not. The package pays the same cash whoever holds each dollar of it, and one set of state prices values the package at the sum of its parts.

This is useful as an audit. If an implementation's aggregate cost moves when only the attachment points move, it has counted a loss twice, mixed denominators or hidden a transfer.

It is not a claim that structure never matters. The literature has measured several ways in which it does, and none of them is in this model:

| Friction | Published size | Effect on this structure |
|---|---|---|
| Tax and a money-like premium on short safe debt | 2.5 to 3.5 basis points of loan rate per percentage point of loss-absorbing capital (Kashyap, Stein and Hanson 2010) | A larger stake or pool costs more than the neutral benchmark says. |
| Demand for safe, liquid claims | about 72 basis points on Treasuries, 1926–2008 (Krishnamurthy and Vissing-Jorgensen) | Senior notes that are money-like are cheaper than their risk implies, so a thicker senior layer saves money. |
| Asymmetric information | retention by the informed party is costly but raises the price of what is sold (DeMarzo and Duffie 1999) | The supplier's stake is a signal as well as a cushion. |
| Moral hazard | about 47 basis points higher loan rates, with tighter underwriting, after the 5% US retention rule (Furfine 2018) | The size of the stake changes the losses themselves. |
| Segmented investors | leverage-constrained investors overpay for risky claims (Frazzini and Pedersen 2014) | Senior and first-loss money have different opportunity prices. |

In the model's own terms, the last row is the capacity term. When the pool share rises from 20% to 24% with capacity prices frozen, the supplier's cost stays at 5.969824%. When competing uses of the capital are re-solved it rises to 6.043588%. The difference is what the new structure displaces.

## 4. The time cost of the stake

Basis points of the supplier's annual cost:

| Stake | Earns the safe rate | 15 to 25 bp short | 100 bp short | Earns nothing |
|---:|---:|---:|---:|---:|
| 2% | 0.00 | 0.30 to 0.50 | 2.01 | 7.24 |
| 5% | 0.00 | 0.75 to 1.26 | 5.02 | 18.10 |
| 10% | 0.00 | 1.51 to 2.51 | 10.05 | 36.19 |
| 20% | 0.00 | 3.01 to 5.02 | 20.09 | 72.39 |
| 30% | 0.00 | 4.52 to 7.53 | 30.14 | 108.58 |

The cost is proportional to the stake and to the yield gap. It barely depends on the term: for an idle 10% stake at a 3.6% safe rate it is 36.10 basis points at 15 days and 36.43 at 120. It scales with the level of rates: 10.05 basis points at a 1% safe rate, 50.23 at 5% and 80.36 at 8%.

On a book of USD 1 million with a 10% stake, the idle stake costs about USD 446 over the 45 days.

Once the stake earns the safe rate, a larger stake costs the supplier only the opportunity price of the extra capital. With that price frozen at its central value of 2.19%, a 10% stake costs 5.466% idle and 5.104% earning the safe rate.

## 5. What a yield-bearing stake can lose back

A fund is not the safe rate. Four frictions remain. The numbers are for a 10% stake, to be compared with the 36.19 basis points that an idle stake costs.

**Fee or yield shortfall.** A shortfall of 5, 15, 25, 50 or 100 basis points costs 0.50, 1.51, 2.51, 5.02 or 10.05 basis points. Even a fund yielding a full point less than the safe rate recovers 72% of the idle cost.

**Redemption gate.** Suppose the whole stake is unavailable when it is needed and must be bridged at 5% over the safe rate. This is an upper bound, because it assumes every gate coincides with a claim on the full stake.

| Chance of a gate per term | 5 days | 30 days | 90 days |
|---:|---:|---:|---:|
| 1% | 0.06 | 0.34 | 1.01 |
| 5% | 0.28 | 1.68 | 5.04 |
| 20% | 1.12 | 6.73 | 20.18 |

**Loss of value.** Suppose the fund loses value exactly when the stake is needed in full, so the layers behind it absorb the loss. This is again a worst case.

| Chance per term | Loss 3% | Loss 10% | Loss 30% |
|---:|---:|---:|---:|
| 0.1% | 0.25 | 0.82 | 2.46 |
| 1% | 2.46 | 8.18 | 24.55 |
| 5% | 12.28 | 40.92 | 122.76 |

The yield-bearing stake stops being better than idle cash when the chance per term times the loss exceeds 0.442%. That is a 10% loss with a 4.42% chance every 45 days, or a 3% loss with a 14.74% chance every 45 days.

**Collateral haircut.** If the stake is valued at a haircut h, the supplier posts k/(1 − h) for it to count as k, and the extra capital is priced at the stake's opportunity price. A haircut of 2%, 5% or 10% costs 0.45, 1.17 or 2.46 basis points.

The conclusion that survives all four is narrower than "the cost is removable". A stake in a fund with a modest fee, a small haircut and a liquidity line for redemption delays keeps roughly nine tenths of the saving. A fund with a material chance of loss in a credit event does not, because that is when the stake is called.

## 6. Comparators

**The factoring reserve.** In conventional recourse factoring the factor advances part of the invoice and holds the rest until the buyer pays. That reserve is a first-loss layer that earns nothing. By the same formula, a reserve of 5%, 10%, 15% or 20% of the invoice costs the supplier 19.05, 40.21, 63.87 or 90.48 basis points a year on the money actually advanced. An explicit, separately held, yield-bearing stake is cheaper than the usual practice at the same level of protection. This is a stronger comparison than stake against no stake.

**Existing practice.** The remedy is already in use. US risk-retention rules allow a securitisation sponsor to hold its first-loss interest as a cash-equivalent reserve account. Aave's Umbrella makes slashable cover out of deposit tokens that keep earning. The Bank for International Settlements describes the opportunity cost of collateral that pays no interest and presents tokenised money-market funds as the response, while listing their liquidity mismatch, concentration and run risks. Huma's documentation describes its separate first-loss cover as unproductive.

**Margin-based pricing.** The rule that each layer earns the safe rate, a loss price and a shadow price times the capacity it uses is the standard form of margin-based asset pricing (Gârleanu and Pedersen 2011).

## 7. What this note does not cover

The on-chain credit defaults of 2022 to 2024 were caused by misreported exposure, concentration in one borrower and, in one case, a loan written with no junior capital at all. None of that is touched by a neutrality argument or by where the stake is held. Concentration limits, verification of the receivable and enforceability of the stake are separate controls.

The model has one maturity, one valuation rule for all funders and no taxes. It takes the loss distribution as given, so it cannot show the stake improving underwriting. It treats the correlation between a fund's stress and a default only through worst-case bounds. The regulatory treatment of a yield-bearing stake as collateral is not examined.

## 8. Checklist for an implementation

1. Run the audit: freeze stake, losses and capacity prices, move the attachment points, and confirm that the aggregate cost does not move.
2. Hold the stake in the same vehicle as idle pool cash, with the income belonging to the supplier.
3. Report the stake's time cost net of the fund's fee.
4. Set a haircut and price the extra capital it ties up.
5. Arrange a liquidity line sized to the longest redemption delay.
6. Exclude funds whose value is exposed to the same credit events as the invoices.
7. Treat concentration and verification as separate risk limits.

## 9. Reproducing the numbers

```bash
cargo run --release -p yfm-papers --bin papers_protocol
```

The tables are written to `results/papers/protocol/protocol.md` in the simulation repository. The closed form is checked against the pricing engine of §II.14 in the unit tests of `crates/yfm-papers/src/protocol.rs`.

## Sources

Opened or confirmed during the literature survey of December 2026 (see `reports/Thesis novelty and prior work.md`):

- Kashyap, Stein and Hanson (2010), [An analysis of the impact of "substantially heightened" capital requirements on large financial institutions](https://leeds-faculty.colorado.edu/bhagat/kashyap-stein-hanson.pdf).
- Gârleanu and Pedersen (2011), [Margin-based asset pricing and deviations from the law of one price](https://w4.stern.nyu.edu/facdir/lpederse/papers/MarginPricingLoOP.pdf).
- Krishnamurthy and Vissing-Jorgensen, [The aggregate demand for Treasury debt](https://home.treasury.gov/system/files/276/2011-session-4-vissing-tsy-demand-PAPER.pdf).
- DeMarzo and Duffie (1999), [A liquidity-based model of security design](https://www.darrellduffie.com/uploads/1/4/8/0/148007615/demarzoduffie1999.pdf).
- Furfine (2018), [The impact of risk retention regulation on the underwriting of securitized mortgages](https://www.fdic.gov/analysis/cfr/bank-research-conference/annual-18th/21-furfine.pdf).
- Frazzini and Pedersen (2014), [Betting against beta](https://research-api.cbs.dk/ws/portalfiles/portal/60082899/lasse_heje_pedersen_et_al_betting_against_beta_publishersversion.pdf).
- US risk retention rule, [17 CFR 246.4](https://www.law.cornell.edu/cfr/text/17/246.4).
- Aquilina, Lewrick, Ravenna and Schönleber (2025), [The rise of tokenised money market funds](https://www.bis.org/publ/bisbull115.htm), BIS Bulletin 115.
- [Aave Umbrella documentation](https://aave.com/docs/primitives/umbrella) and [Huma first-loss cover documentation](https://docs.huma.finance/products/huma-institutional/first-loss-covers).
- Default record: [The Block on Maple and Orthogonal Trading](https://www.theblock.co/post/192097/maple-finance-default-orthogonal-trading); [rwa.xyz case study on Goldfinch](https://app.rwa.xyz/blog/case-study-goldfinch-distressed-debt).

The published magnitudes in §3 are taken from the survey's notes on these papers. They were not recomputed here.
