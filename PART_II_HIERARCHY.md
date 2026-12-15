# Part II (continued) — §II.16 When a Hierarchy Is the Right Structure

*How many goals a chain of command can serve*

**Status.** Working extension to [Part II](PART_II.md), continuing [§II.15](PART_II_NATURAL_RATE.md). It builds the model that §II.6 describes and the reference implementation does not contain: one in which the goals of a population decide which pairs of people need to be aligned. The model is written in Rust, in the crate `yfm-breadth` of `yieldfabric-thesis-sim-rust`, and its path-length results are checked against the original pipeline. Every number is synthetic. There are no field data. Appendix A gives the proofs, Appendix B the commands and Appendix C the status of each result.

---

## II.16 When a hierarchy is the right structure

Part II says that a hierarchy suits a population with few goals and a network suits one with many (§II.5, §II.6). The reference implementation could not test this. In it every pair of people carries the same average weight whatever the goals are, so the breadth of the goals changes the spread of outcomes and not which structure wins (§II.6, "What the reference implementation shows about breadth").

This chapter builds the missing model. A goal names the pairs of people who must be aligned for it to be reached. A population has a distribution over goals. A structure is a set of links. Each link costs something to keep, and two people who are not linked coordinate through others.

**The claim of this chapter is that the narrow regime of the thesis exists, that it is much narrower than the thesis says, and that breadth is not the quantity that decides it.** Three results carry the claim.

1. **For equally likely leader goals and 0 < μ < 1, the threshold for a star to beat the complete graph tends to 1/(1 − μ) goals**, where μ is the cost of a link measured against the average demand on a pair. At the thesis's default of μ = 0.3 that is one goal. At μ = 0.8 it is two to four, depending on the size of the population. From μ = 1 upward the best star does at least as well as the complete network whatever the goals are.
2. **What decides is the detour.** A hierarchy loses by the extra steps that coordination travels when it follows reporting lines. Many goals that all use the same reporting lines cost a hierarchy nothing. Two equally likely goals that need different people at the centre defeat it at μ = 0.3.
3. **Every optimal network links each pair whose demand exceeds the link cost.** For goals with one leader each and μ ≤ 1/2, an optimal construction connects the most likely leader to everyone and adds every other pair above cost.

A fourth result concerns the thesis's second measurement, which scores a pair by the quality of the link between them. A hierarchy scores low on it whatever its goals are. Under the frame pressure that the reference implementation puts on reporting lines, a hierarchy fails to form 84% of the goal it was built for and 92% of a goal it was not built for. The second measurement is therefore not a test of fit. §II.6 reads it as the cost of work on goals that do not yet exist, and §8A gives the result that follows.

4. **A hierarchy can carry a limited share of new work.** For five people at the default link cost and quality (μ = 0.3), a hierarchy built for one known goal stays the cheaper structure while less than about a fifth of the work is new. The share is smaller when its known goals are spread, and larger when links are dear. The figure depends on how links that share a person are combined: under the stricter of the two rules tried it is close to a half.

#### How to use this chapter

| Reader | Route |
|---|---|
| Thesis researcher | §§1–3 set up the model and the one identity everything follows from. §§4–7 give the results on path length. §8 gives the second measurement, and §8A the test with known work and new work. §12 lists what changes in Part II. |
| Organisation theorist | §11 says what is already in the literature. §10 says what could be measured in a real organisation. |
| Engineer | Appendix B gives the commands. The crate's `closed` module holds every formula, and its `work` module the test of §8A. |

---

### 1. What the reference implementation could not show

On the first measurement of §II.5 the cost of a structure is a sum over goals, each weighted by its probability. The distribution over goals therefore enters only through one table: the demand on each pair, averaged over goals (Appendix A, A1). In the sampler of §II.8 a goal puts a random weight on every pair, with mean one. The average over goals then has mean one for every pair at every breadth. Breadth cannot move the expected verdict. It can only move the spread around it.

The first experiment confirms this with five people and three goals. The star on a fixed person costs more than the complete graph by (1 − μ) × 6 = 4.2 at μ = 0.3, and the simulated means are 4.204, 4.202, 4.206, 4.201 and 4.202 as the distribution over goals goes from one dominant goal to three equal ones (20,000 draws each).

The reference implementation compares the complete graph with a star on a fixed person. A tree chosen to fit the demand does better, and how much better does depend on breadth, even in this sampler. At μ = 0.8 the cheapest tree loses to the complete graph in 11.4% of draws when one goal holds 94% of the probability on average, and in 56.2% when the three goals are nearly equal. At μ = 0.3 it loses in 97.8% to 100.0% of draws. A goal that weighs every pair cannot be served by N − 1 links at that cost.

So two things were missing: goals that need some pairs and not others, and a tree fitted to them.

### 2. The model

There are N people and M = N(N − 1)/2 pairs. A goal g gives each pair a weight w_ij^(g) ≥ 0, which says how much reaching g depends on i and j being aligned (§II.5). As in §II.8, the weights of each goal are scaled so that their mean over pairs is one.

The **demand** on a pair is its weight averaged over goals:

  W_ij = Σ_g P(g) · w_ij^(g).

Total demand is Ω = M. A **structure** G is a set of links. The distance d_G(i, j) is the number of links on the shortest path between i and j. The cost of a structure is

  C(G) = Σ_{i<j} W_ij · d_G(i, j) + μ · |G|.

This is the first measurement of §II.5 together with its maintenance term. The crate checks it against the original pipeline on 60 random populations and arbitrary trees, to nine decimal places.

The scaling fixes the unit. **μ is the cost of keeping one link, measured against the cost of sending an average pair's coordination one step further.** A link is worth having between two people when it saves more than it costs.

A tree has N − 1 links. The complete graph has M. Write L = (N − 1)(N − 2)/2 for the difference.

Five shapes of goal are used:

| Shape | Pairs the goal needs |
|---|---|
| One leader with everybody | Person i with each of the others: N − 1 pairs, weight N/2 each |
| The links of a tree | N − 1 pairs that form a random tree |
| N − 1 pairs at random | Any N − 1 pairs |
| A team of three | The three pairs among three people |
| Every pair | A random weight on every pair, as in §II.8 |

**A worked case.** Take five people and μ = 0.3. One goal is led by person 0, so each of the four pairs that include person 0 carries a demand of 2.5. The star on person 0 costs 10 + 4 × 0.3 = 11.2 and the complete graph costs 10 + 10 × 0.3 = 13. The hierarchy wins by 1.8.

Now let two goals be equally likely, one led by person 0 and one by person 1. The pair (0, 1) carries 2.5 and the six other pairs that include a leader carry 1.25 each. The star on person 0 has 6.25 of the 10 units on its own links. The other 3.75 travel two steps. It costs 6.25 + 7.5 + 1.2 = 14.95, and the complete graph still costs 13. The hierarchy loses by 1.95. The cheapest structure links both leaders to everyone: seven links, cost 10 + 7 × 0.3 = 12.1.

One goal more was enough.

### 3. One identity: a tree pays for detours

Every pair on a tree is one step apart, as it is in the complete graph. Every other pair is further apart on the tree. Call the extra steps, weighted by demand, the **detour** of the tree:

  D_T(W) = Σ_{pairs not on T} W_ij · (d_T(i, j) − 1).

**Result 1.** For any tree T and any demand,

  C(T) − C(complete) = D_T(W) − μ · L.

A tree beats the complete graph exactly when its detour is smaller than what the complete graph pays for its L extra links (A2).

For a star every pair off the tree is two steps apart, so the detour is the demand that is not on the star's own links. Call the share that is on them the **coverage** θ. Then:

**Result 2.** A star beats the complete graph exactly when

  θ > θ* = 1 − μ · (N − 2)/N.

For a tree that is not a star the same coverage is necessary and not sufficient, because demand off the tree may be three or more steps apart.

| Coverage a star needs | μ = 0.3 | μ = 0.5 | μ = 0.8 |
|---|---|---|---|
| N = 5 | 0.82 | 0.70 | 0.52 |
| N = 10 | 0.76 | 0.60 | 0.36 |
| N = 50 | 0.71 | 0.52 | 0.23 |
| N = 1,000 | 0.70 | 0.50 | 0.20 |

Three consequences follow at once.

- **Even demand.** When every pair carries the same demand, a star covers 2/N of it, and the break-even is μ = 1. This is the result recorded in §II.9.
- **Dear links.** The N possible stars cover 2/N on average, so the best one covers at least that. **From μ = 1 upward the best star never loses to the complete graph, whatever the goals are** (A3). Breadth matters only when links are cheap.
- **The cheapest tree can be computed.** It is the cut tree of the demand (Hu, 1974).[^hu] The crate builds it by Gusfield's method and checks it against every tree for 840 demands on three to seven people.

### 4. Goals with one leader each

Let goal i need person i aligned with everybody, and let p_i be its probability. The demand on a pair is (N/2)(p_i + p_j).

**Result 3.** The cheapest tree is the star on the most likely leader. It beats the complete graph exactly when that leader's goal has probability

  p_max > 1 − μ · (N − 1)/N.

With B equally likely goals, it wins exactly when

  B < B* = N / (N − μ · (N − 1)),

which tends to 1/(1 − μ) in a large population (A4).

The first number in each cell is the probability the leading goal needs. The second is B*.

| N | μ = 0.1 | μ = 0.3 | μ = 0.5 | μ = 0.8 | μ = 0.95 | μ = 1 |
|---|---|---|---|---|---|---|
| 5 | 0.920 ; 1.09 | 0.760 ; 1.32 | 0.600 ; 1.67 | 0.360 ; 2.78 | 0.240 ; 4.17 | 0.200 ; 5.00 |
| 10 | 0.910 ; 1.10 | 0.730 ; 1.37 | 0.550 ; 1.82 | 0.280 ; 3.57 | 0.145 ; 6.90 | 0.100 ; 10.00 |
| 20 | 0.905 ; 1.10 | 0.715 ; 1.40 | 0.525 ; 1.90 | 0.240 ; 4.17 | 0.097 ; 10.26 | 0.050 ; 20.00 |
| 50 | 0.902 ; 1.11 | 0.706 ; 1.42 | 0.510 ; 1.96 | 0.216 ; 4.63 | 0.069 ; 14.49 | 0.020 ; 50.00 |
| 1,000 | 0.900 ; 1.11 | 0.700 ; 1.43 | 0.500 ; 2.00 | 0.201 ; 4.98 | 0.051 ; 19.63 | 0.001 ; 1000.00 |

At the thesis's default μ = 0.3, a hierarchy needs one goal to hold 70% to 76% of the population's intent. With equally likely goals it serves one. At μ = 0.8 it serves two to four. At μ = 0.95 it serves four to nineteen.

The result was checked three ways. On 2,000 random distributions over five or six leaders, the star on the most likely leader was the cheapest of all 125 or 1,296 trees in 2,000 of 2,000, and the verdict against the complete graph followed the threshold in 8,000 of 8,000 comparisons. In simulation with B equally likely leaders, the largest B at which the tree wins was the whole part of B* in eleven of twelve cases: 1, 1, 2, 4 for six people at μ = 0.3, 0.5, 0.8, 0.95; then 1, 1, 3, 7 for twelve; then 1, 1, 4, 11 for twenty-four. The twelfth, six people at μ = 0.8, has B* = 3 exactly, where three goals tie and two win.

This is the critical breadth of §II.6 for equally likely leader goals and 0 < μ < 1. At μ = 1 the best star ties the complete graph for uniform demand.

### 5. Breadth is not the quantity that decides

§II.6 states the transition in terms of the breadth of the distribution over goals. Results 1 to 3 state it in terms of the detour, the coverage and the probability of the leading goal. These are different quantities, and they can disagree.

**Result 4.** Entropy does not decide the verdict. Take ten people, goals with one leader each, and μ = 0.3, so the leading goal needs 0.73.

| Distribution over goals | Effective number of goals | Tree minus complete |
|---|---|---|
| 0.75 on one goal, 0.25 spread over nine | 3.04 | −0.80 (tree wins) |
| 0.5 on each of two goals | 2.00 | +9.20 (tree loses) |

The broader distribution is the one the tree serves. The reverse case is as plain: when six goals all need the links of the same tree, that tree beat the complete graph in every one of 40,000 draws, at every breadth.

In random draws the usual measures of breadth do track the verdict, because they move with the share of the leading goal. The table gives, for each measure, the probability that it ranks a draw where the tree wins above a draw where it loses. One is a perfect ranking and one half is chance. There are 40,000 draws per row with ten people.

| Goals | μ | Tree wins | Share of leading goal | Shannon breadth | Inverse Simpson | Coverage of cheapest tree | Detour of cheapest tree |
|---|---|---|---|---|---|---|---|
| Ten leaders | 0.3 | 27.8% | 1.000 | 0.992 | 1.000 | 1.000 | 1.000 |
| Six tree-shaped goals | 0.3 | 28.0% | 0.998 | 0.997 | 0.998 | 0.999 | 1.000 |
| Six tree-shaped goals | 0.6 | 40.2% | 0.990 | 0.985 | 0.991 | 0.997 | 1.000 |
| Six goals on N − 1 random pairs | 0.6 | 36.1% | 0.966 | 0.965 | 0.968 | 0.982 | 1.000 |

Breadth is a good proxy in these draws and no more than a proxy. The detour ranks perfectly because it is the verdict (Result 1). Where Part II says "when intent is narrow", the exact statement is "when the demand for coordination fits the reporting lines".

### 6. Other shapes of goal

Leaders are the best case for a tree, because a star serves a leader's goal on its own links and leaves everything else two steps away. Other shapes do worse. Each figure below is the share of 2,000 draws in which the cheapest tree beats the complete graph.

**Goals shaped like trees.** One such goal is served exactly, by its own tree. A second goal needs pairs that are several steps apart on the first goal's tree. With two equally likely goals the tree wins as follows.

| Two tree-shaped goals | μ = 0.3 | μ = 0.5 | μ = 0.8 | μ = 0.95 |
|---|---|---|---|---|
| N = 6 | 0.7% | 21.3% | 88.8% | 100.0% |
| N = 12 | 0.0% | 0.4% | 36.9% | 100.0% |
| N = 24 | 0.0% | 0.0% | 0.9% | 99.2% |

At μ = 0.8 a tree serves two, three or four leader goals in populations of six, twelve and twenty-four. It serves two tree-shaped goals in 89%, 37% and 1% of draws. The cheapest tree for two such goals carries 61%, 39% and 21% of the demand on its own links: in a larger population it stops fitting either goal.

A bound explains the direction. A tree has N − 1 links. If B equally likely goals share no pairs and each needs N − 1 of them, a tree carries at most 1/B of the demand on its own links, and by Result 2 it can win only if B < N/(N − μ(N − 2)). At μ = 0.8 that is 2.14 for six people and 3.75 for twenty-four. Leader goals do better than this bound because they share pairs: the star on one leader also holds one pair of every other leader's goal. Tree-shaped goals drawn at random share few pairs in a large population and leave the rest several steps apart, so they do worse.

**Goals on pairs that do not form a tree.** With one goal on N − 1 random pairs, no tree need fit it. At μ = 0.3 the cheapest tree wins in 43.1%, 40.8% and 25.3% of draws for six, twelve and twenty-four people.

**Teams.** A team of three needs three pairs that form a triangle. A tree can hold two of them. The tree therefore covers two thirds of a single team's demand, and it beats the complete graph only when μ exceeds N/(3(N − 2)): 0.50, 0.40 and 0.36 for six, twelve and twenty-four people. At μ = 0.3 no tree serves even one team in any draw. With several teams the shares are not monotone in the number of goals, because the demand comes in equal lumps and the verdict changes at whole numbers of them.

### 7. Between the hierarchy and the full network

Neither pure form is the cheapest structure in general. The following necessary condition also gives a lower bound.

**Result 5.** Every cheapest structure links every pair whose demand exceeds μ. No structure costs less than

  Σ_{i<j} min(W_ij + μ, 2 · W_ij).

A hub linked to everybody, plus a link for every other pair whose demand exceeds μ, costs within μ(N − 1) of that bound. It meets the bound, and is therefore a cheapest structure, when every pair that includes the hub carries a demand of at least μ (A5). The required links by themselves need not connect everyone. With six people and a single three-person team, for instance, only the team's triangle exceeds μ = 0.3. The other three people still need links.

**Result 6.** For goals with one leader each and μ ≤ 1/2, the cheapest structure is the most likely leader linked to everybody, plus every other pair with (N/2)(p_i + p_j) > μ. A pure tree is the cheapest structure exactly when the second and third most likely goals together have probability at most 2μ/N. With B equally likely leaders, the cheapest structure links every pair that includes a leader (A6).

In a population of ten at μ = 0.3, a pure tree is the cheapest structure only when the second and third goals together hold at most 6% of the probability. The number of links then grows with the number of goals:

| Equally likely leaders, N = 10 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Links in the cheapest structure (of 45) | 9 | 17 | 24 | 30 | 35 | 39 | 42 | 44 | 45 | 45 |

One goal gives one hub. Each further goal adds a hub linked to everyone. The structure reaches the complete graph only when nearly everyone leads a goal. This is the "dense graph, short of complete" that §II.6 describes, with the links named.

There are three regimes, not two. With ten people, μ = 0.3 and 20,000 random distributions per row:

| Mean share of leading goal | A tree is the cheapest structure | A tree beats the complete graph, and a sparser graph beats the tree | The complete graph beats every tree | Mean links in the cheapest structure (of 45) |
|---|---|---|---|---|
| 0.944 | 78.6% | 13.0% | 8.4% | 10.8 |
| 0.852 | 47.9% | 27.8% | 24.3% | 13.9 |
| 0.664 | 9.8% | 28.6% | 61.7% | 20.9 |
| 0.463 | 0.2% | 5.5% | 94.3% | 30.4 |
| 0.293 | 0.0% | 0.0% | 100.0% | 40.6 |
| 0.154 | 0.0% | 0.0% | 100.0% | 45.0 |

The middle regime is the hybrid of §II.9: a hierarchy with lateral links.

**Checks.** For five and six people the cheapest of all 1,024 or 32,768 structures was found by trying each. With leader goals at μ ≤ 0.5 it cost exactly the bound, and had exactly the links Result 6 gives, in 2,000 of 2,000 draws. Across four shapes of goal, three link costs and five numbers of goals, it linked every pair whose demand exceeded μ in 12,000 of 12,000 draws.

**How far the pure forms are from the cheapest.** With twelve people and μ = 0.3 there are too many structures to try. The best structure found by adding and removing single links cost within 0.0% of the bound for leader goals, tree-shaped goals and goals on every pair, and within 4.0% for teams. Whenever the cheapest tree was not itself the best structure, it cost between 30.6% and 58.9% more than the best found. The complete graph cost between 0.0% and 23.8% more.

**Result 6 guarantees optimality for leaders at μ ≤ 1/2.** Outside those conditions the hub with laterals can cost more. With six people it cost up to 3.9% more than the true cheapest structure at μ = 0.3, up to 9.3% at μ = 0.8 and up to 14.4% at μ = 1.5. The largest gaps are for a single tree-shaped goal, where the cheapest structure is the goal's own tree and a hub adds links nobody needs.

**When links are dear the direction reverses.** With six people, leader goals and μ = 1.5, a pure tree is the cheapest structure for one, two, four and six equally likely goals, and not for three. With six goals every pair carries a demand of one, which is below 1.5, and the hub alone is cheapest. Broad and even demand gives back the pure hub when μ is above one. The monotone comparison in Result 3 concerns equally likely leader goals and the complete graph at 0 < μ < 1.

### 8. The second measurement: link quality

The second measurement of §II.5 scores each pair by the quality of the channel between them. The reference implementation gives the links of the tree a frame pressure of 0.85 and the links of the graph none (§II.8.1). With five people and the thesis's calibration, the mean quality of a tree link is 0.163 and that of a full-strength link is 1.000.

Suppose every tree link has quality q_t and every direct link of the complete graph has quality q_g. A pair on the star gets q_t. A pair off it is two tree links apart and gets q_t². Then (A7):

  star − complete = Ω · [ q_g − q_t² − θ · q_t · (1 − q_t) ] − μ · L.

With all the demand on the star's own links (θ = 1) and q_g = 1, the star wins exactly when

  q_t > 1 − μ · (N − 2)/N.

**The threshold of Result 2 appears a second time.** On path length it is the share of demand the tree must carry. On link quality it is the quality the tree's links must keep. At N = 5 and μ = 0.3 both are 0.82.

The same goals were given to the original pipeline: 2,000 random populations per row, five people, goals with one leader each, the star on person 0, who leads with probability p₀.

| p₀ | Share of demand on the star's links | Path length: star minus complete (pipeline) | Closed form | Link quality: star minus complete (mean) | Star loses on link quality | Formula with mean qualities | Link cost at which the star breaks even on link quality |
|---|---|---|---|---|---|---|---|
| 1 | 1.000 | −1.8000 | −1.8000 | 6.571 | 100.0% | 6.570 | 1.395 |
| 0.9 | 0.925 | −1.0500 | −1.0500 | 6.671 | 100.0% | 6.672 | 1.412 |
| 0.76 | 0.820 | 0.0000 | 0.0000 | 6.813 | 100.0% | 6.813 | 1.436 |
| 0.5 | 0.625 | 1.9500 | 1.9500 | 7.080 | 100.0% | 7.080 | 1.480 |
| 0.2 | 0.400 | 4.2000 | 4.2000 | 7.387 | 100.0% | 7.387 | 1.531 |

Three things are in this table.

The path-length column agrees with the closed form of Result 3 in every population, to fourteen decimal places. The model of this chapter is the first measurement of the thesis and nothing else.

On link quality **a hierarchy that carries every unit of demand on its own links still loses, in all 2,000 populations.** Its links have 16% of full quality, and it would need 82%.

On link quality breadth hardly matters. From all the demand on the tree to evenly spread demand, the break-even link cost moves from 1.40 to 1.53. The assumption about frame pressure decides this measurement, and the goals do not.

Varying the frame pressure, with one goal and full coverage:

| Frame pressure on tree links | 0 | 0.05 | 0.1 | 0.15 | 0.2 | 0.3 | 0.5 | 0.7 | 0.85 |
|---|---|---|---|---|---|---|---|---|---|
| Mean quality of a tree link | 1.000 | 0.951 | 0.902 | 0.852 | 0.803 | 0.705 | 0.508 | 0.311 | 0.163 |
| Link quality: star minus complete | −1.800 | −1.308 | −0.815 | −0.323 | 0.170 | 1.155 | 3.124 | 5.094 | 6.571 |
| Star loses | 0.0% | 0.0% | 0.0% | 0.0% | 100.0% | 100.0% | 100.0% | 100.0% | 100.0% |

The verdict turns at a frame pressure of about 0.18.

**What this means for §II.6.** Its paragraph on the narrow regime used to say that under the second measurement "the relevant direct channels carry full entanglement", and that both measurements confirm the hierarchy. In the reference implementation those channels are reporting lines under a frame pressure of 0.85. The two statements cannot both stand. There are three ways to resolve them. The first two keep the second measurement as a test of fit. The third is the one the thesis now takes.

- *Reporting lines are degraded whatever they carry, and the hierarchy must win on link quality as well.* The first half is what the code computes. Then a hierarchy never wins on link quality at μ = 0.3, and the historical claim has to rest on link cost: with links costing more than about 1.4 to 1.5 units, the hierarchy wins on both measurements for every distribution in the table above. (These figures are for five people. The formula carries a factor N/(N − 2), so the break-even is lower in a larger population and stays near one.) Hierarchies were then right because links were dear, and no narrowness of goals is needed.
- *A reporting line is not degraded when it carries the goal it was built for.* Then the narrow regime exists on both measurements, as §II.6 used to say. Frame pressure becomes a function of the fit between a goal and a line. That is a new assumption, and it would need its own measurement.
- *The second measurement is not a test of fit.* It scores what people can form of goals that nobody has specified, and a structure cannot be fitted to those. A hierarchy then scores low on it in every regime, and it is still the right structure when little of the work is new. §II.6 has been rewritten on this reading. §8A states it and tests it.

**The AI tool.** The thesis's tool has a quality boost of 0.5 and a link-cost reduction of 0.4 (§II.5, §II.8). Applied to both structures in the same populations:

| p₀ | Link quality, no tool | Link quality, with tool | Path length, no tool | Path length, with tool |
|---|---|---|---|---|
| 1 | 6.571 | 3.105 | −1.800 | −1.080 |
| 0.76 | 6.813 | 3.542 | 0.000 | 0.720 |
| 0.2 | 7.387 | 4.564 | 4.200 | 4.920 |

Better links help the tree on link quality, because its links are the weak ones, and the tree still loses. Cheaper links move the path-length verdict against the tree. The effective link cost falls from 0.3 to 0.18, so by Result 3 the probability the leading goal needs rises from 0.76 to 0.856. A cheaper link shrinks the set of goal distributions a hierarchy can serve. This is the two-dial finding of §II.8.4, now stated as a threshold.

### 8A. Known work and new work

§8 ends with two statements that cannot both stand. This section resolves them by asking what the second measurement is for.

**The reading.** Part I describes two failures of a hierarchy. The first is the cost of carrying out what a population already wants. The second is "the deals that never happened at all" ([§I.6](PART_I.md#i6-the-double-failure)). §II.5 gives the second its formal place: the alignment that is missing, taken over "future goals whose required pairs are not on tree edges". On this reading the two measurements score two kinds of work.

- **Known work** is work on goals that exist when the structure is chosen. Each goal names the pairs it needs. Its cost is demand times path length, the first measurement. A structure can be fitted to known work, and §§2–7 say when a hierarchy fits.
- **New work** is work on goals that do not exist yet. Nobody can fit a structure to them. Its cost is the part of an agreement that two people cannot form through the links they have, the second measurement.

§8 asked the second measurement a question about fit, and fit is the first measurement's subject. The test that belongs to the second measurement is to build the structure for the goals that are known, and to score it on goals it was not built for.

**The cost.** Let λ be the share of the work that is new. Write W^K for the demand of the known goals and W^F for that of the new ones, each scaled to the same total Ω. A structure S has two kinds of link. A **reporting line** has quality q_r, lowered by frame pressure. A **peer link** has quality q_p. The cost of S is

  C_λ(S) = (1 − λ) · Σ W^K_ij · d_S(i, j) + λ · Σ W^F_ij · (1 − Q_S(i, j)) + μ · |S|,

where Q_S(i, j) is the quality of the best path between i and j: the product of the qualities of its links, as in the pipeline. One unit of new work that cannot be formed counts the same as one unit of known work sent one step further. §II.5 makes the same choice when it sets both measurements against the same μ. It is an assumption, and a different rate rescales the forming gap G below.

**Result 7.** Let the hierarchy be a star of reporting lines whose detour on the known work is D, and let θ_F be the share of the new work's demand that falls on its lines. Write

  G = Ω · [ q_p − q_r² − θ_F · q_r · (1 − q_r) ]

for the **forming gap**: what the hierarchy fails to form of the new work, less what the complete network of peer links fails to form. Then

  C_λ(hierarchy) − C_λ(complete) = (1 − λ) · D + λ · G − μ · L,

and when D < μL < G the hierarchy is the cheaper of the two exactly when

  λ < λ* = (μL − D) / (G − D).

At λ = 0 this is Result 1. For G < μL < D the hierarchy is cheaper **above** the same λ*. If both D and G are below μL, it wins throughout. If both exceed μL, it loses throughout. Equality gives a tie at the corresponding endpoint, with the other endpoint deciding the entire open interval. If D = G = μL the structures tie everywhere.

With five people, uniform demand on both kinds of work and μ = 0.3, the hierarchy saves μL = 1.8 and D = 6. Perfect links give G = 0, so the difference is 4.2 − 6λ. The hierarchy loses at zero, ties at 0.70 and wins above it. At q_r = 0.95 and q_p = 1, G = 0.785 and the crossing moves to 0.805369. The generated H2 results include the perfect-link case. The Rust tests compare both crossings against direct costs.

New work spread evenly over pairs has θ_F = 2/N, and so does the average new goal when no person is more likely than another to lead it. With one known goal on the hierarchy's own lines D = 0. When G > μL the crossing is λ* = μL/G, which tends to μ/(q_p − q_r²) as the population grows (A8).

**The test.** Five people, Hilbert-space dimension eight, 2,000 random populations, frame pressure 0.85, through the original pipeline. The hierarchy is the star on person 0, built for one known goal that person 0 leads. It is scored on that goal and on two goals it was not built for. Each cell is the share of a goal's work that the structure fails to form.

| Goal | Share of its demand on the hierarchy's lines | Hierarchy | Formula with mean qualities | Hierarchy plus a chain of peer links among the reports | The same star with peer links and no reporting line | Complete network |
|---|---|---|---|---|---|---|
| The goal it was built for | 1.00 | 83.6% | 83.7% | 82.1% | 0.0% | 0.0% |
| A new goal led by another person | 0.25 | 93.9% | 93.9% | 20.5% | 0.0% | 0.0% |
| A new goal that needs every pair (the §II.8 sampler) | 0.40 | 91.9% | 91.9% | 32.7% | 0.0% | 0.0% |

The mean quality of a reporting line is 0.163 and that of a peer link is 1.000. What this crate counts as unformed work is the measurement term of the pipeline's second reading, to nine decimal places, on 60 populations and arbitrary trees.

Three things are in this table.

**Fit moves the score by about ten points.** The hierarchy fails to form 84% of the goal it was built for and 92% to 94% of a goal it was not built for. On this measurement a hierarchy does badly at every goal, its own included.

**The kind of link moves it by more than eighty.** The same four links with no reporting line among them form all of every goal, and so does the complete network. In the reference implementation the second measurement registers the frame pressure on reporting lines and almost nothing else.

**A few peer links help with new goals and not with the old one.** A chain of three peer links among the four reports brings the unformed share of a new goal that needs every pair from 92% to 33%. It leaves the hierarchy's own goal at 82%, because that goal runs along reporting lines.

**How much new work a hierarchy can carry.** For a new goal that needs every pair the forming gap is G = 9.19 of 10 units (the formula with mean qualities gives the same to two decimal places). At μ = 0.3 the hierarchy saves L = 6 links, worth 1.8. Known work: goals with one leader each, person 0 leading with probability p₀.

| p₀ | Detour D of the known work | λ*, mean over populations | Closed form | Hierarchy cheaper at λ = 0.1 | 0.15 | 0.2 | 0.25 |
|---|---|---|---|---|---|---|---|
| 1 | 0.00 | 0.196 | 0.196 | 100.0% | 100.0% | 19.9% | 0.0% |
| 0.95 | 0.38 | 0.162 | 0.162 | 100.0% | 100.0% | 0.0% | 0.0% |
| 0.9 | 0.75 | 0.124 | 0.124 | 100.0% | 0.0% | 0.0% | 0.0% |
| 0.85 | 1.13 | 0.084 | 0.084 | 0.0% | 0.0% | 0.0% | 0.0% |
| 0.8 | 1.50 | 0.039 | 0.039 | 0.0% | 0.0% | 0.0% | 0.0% |

**For five people at the default link cost and quality, a hierarchy built for one known leader goal beats the complete graph while less than about a fifth of the work is new.** With the leading goal at 0.9 that falls to an eighth, and at 0.76, the threshold of Result 3, to nothing. The two conditions draw on the same saving: every unit of detour on the known work leaves less room for new work.

The threshold rises with the cost of a link (N = 5, p₀ = 1):

| μ | 0.1 | 0.2 | 0.3 | 0.5 | 0.8 | 1 | 1.4 | 1.6 |
|---|---|---|---|---|---|---|---|---|
| λ*, mean over populations | 0.065 | 0.131 | 0.196 | 0.327 | 0.523 | 0.653 | 0.915 | 1.000 |
| Closed form μL/G | 0.065 | 0.131 | 0.196 | 0.327 | 0.522 | 0.653 | 0.914 | 1.000 |

It rises with the size of the population, towards μ/(q_p − q_r²). These rows are the closed form with the mean qualities above:

| N | μ = 0.1 | μ = 0.3 | μ = 0.5 | μ = 0.8 |
|---|---|---|---|---|
| 5 | 0.065 | 0.196 | 0.327 | 0.522 |
| 10 | 0.085 | 0.254 | 0.423 | 0.676 |
| 20 | 0.094 | 0.281 | 0.469 | 0.750 |
| 50 | 0.099 | 0.298 | 0.496 | 0.793 |
| 200 | 0.102 | 0.306 | 0.509 | 0.815 |
| 1,000 | 0.103 | 0.308 | 0.513 | 0.820 |
| Limit μ/(q_p − q_r²) | 0.103 | 0.308 | 0.514 | 0.822 |

The row for ten people was checked through the pipeline on 400 populations: a forming gap of 42.57 against 42.56, and λ* of 0.254 at μ = 0.3 against the 0.254 of the table.

It falls as frame pressure rises. Below a frame pressure of about 0.1 the hierarchy is the cheaper structure at any share, because its lines are then nearly as good as peer links and there are fewer of them (N = 5, p₀ = 1, μ = 0.3):

| Frame pressure | 0 | 0.05 | 0.1 | 0.2 | 0.3 | 0.5 | 0.7 | 0.85 | 1 |
|---|---|---|---|---|---|---|---|---|---|
| Mean quality of a reporting line | 1.000 | 0.951 | 0.902 | 0.803 | 0.705 | 0.508 | 0.311 | 0.163 | 0.015 |
| Forming gap G (of 10) | 0.00 | 0.77 | 1.52 | 2.92 | 4.21 | 6.43 | 8.18 | 9.19 | 9.94 |
| λ*, mean over populations | 1.000 | 1.000 | 1.000 | 0.621 | 0.430 | 0.281 | 0.220 | 0.196 | 0.181 |
| Hierarchy cheaper at any share | 100.0% | 100.0% | 99.6% | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% |

**Structures between the two.** With five people every structure of two families can be tried: the hierarchy with any set of peer links added (64 structures), and every connected network with no reporting line (728). One known goal on the hierarchy's lines, new work spread evenly, μ = 0.3, link qualities as above:

| λ | Hierarchy alone (4 links) | Cheapest hierarchy with peer links added | Complete network (10 links) | Cheapest network with no reporting line |
|---|---|---|---|---|
| 0 | 11.20 | 11.20 (4 links) | 13.00 | 11.20 (4 links) |
| 0.05 | 11.16 | 11.16 (4 links) | 12.50 | 10.70 (4 links) |
| 0.1 | 11.12 | 11.12 (4 links) | 12.00 | 10.20 (4 links) |
| 0.15 | 11.08 | 11.08 (4 links) | 11.50 | 9.70 (4 links) |
| 0.2 | 11.04 | 10.77 (7 links) | 11.00 | 9.20 (4 links) |
| 0.3 | 10.96 | 10.10 (7 links) | 10.00 | 8.20 (4 links) |
| 0.5 | 10.79 | 8.77 (7 links) | 8.00 | 6.20 (4 links) |
| 1 | 10.39 | 5.45 (7 links) | 3.00 | 1.20 (4 links) |

Between the hierarchy and the complete network there is a middle structure: the hierarchy with peer links among the reports. Of those three it is the cheapest for λ between about 0.15 and 0.27. This is the hybrid of §II.9 again, reached this time through new work and not through spread goals.

The last column is cheaper than the other three at every λ above zero. It is the same star with peer links in place of reporting lines. **In this model a reporting line is never the better link.** It costs the same as a peer link and forms less. The one advantage of a hierarchy here is that a tree has few links, and a tree of peer links has that advantage too. Result 7 therefore compares a sparse structure of degraded links with a dense structure of full-strength links, and says when the first is still cheaper. It does not say why anyone would choose a reporting line over a peer link. For that a reporting line would have to be cheaper to keep, or to carry known work at lower cost. Neither is in the model.

The last column also never has more than four links. Under the best-path rule a peer link of quality one loses nothing when two people reach each other through a third, so a tree of peer links forms everything. That is a property of the rule, and the next test removes it.

**Every link on one joint state.** Everything above scores a pair by its best path, with the quality of each link worked out as if its two people had no other link. §II.7's reading of monogamy says that a person cannot hold deep alignment with many others at once, and this rule does not contain that limit. The stricter rule is the proper composition of §II.8.1: one joint state of all the people, every link applied to it once as a channel on its pair, and each pair read off the result. Links that share a person then disturb each other. The joint state has dimension d^N, so the test is small: 4 people, dimension 3, 48 populations, frame pressure 0.85. The result depends on the order in which the links are applied, and two orders are shown. The last row of each goal has no links at all. On a joint state two people with no link still overlap a little with their target, which the best-path rule counts as nothing, so that row is the zero of the scale.

| Goal | Structure | Best path | One joint state | One joint state, links applied in reverse order |
|---|---|---|---|---|
| The goal it was built for | Hierarchy | 75.9% | 75.2% | 75.2% |
| The goal it was built for | The same star with peer links and no reporting line | 0.1% | 34.8% | 36.0% |
| The goal it was built for | Complete network | 0.0% | 56.9% | 35.9% |
| The goal it was built for | No links at all | 100.0% | 89.3% | 89.3% |
| A new goal that needs every pair | Hierarchy | 85.0% | 79.8% | 79.8% |
| A new goal that needs every pair | The same star with peer links and no reporting line | 0.1% | 46.4% | 46.8% |
| A new goal that needs every pair | Complete network | 0.0% | 49.2% | 46.7% |
| A new goal that needs every pair | No links at all | 100.0% | 88.9% | 88.9% |

The same new goal, with every link of a structure at the same strength. A strength of 1 is a peer link and 0.15 is a reporting line under the thesis's frame pressure. The joint figures are the mean of the two orders.

| Strength of every link | 0.15 | 0.3 | 0.5 | 0.75 | 1 |
|---|---|---|---|---|---|
| Star, best path | 85.0% | 73.9% | 56.5% | 30.6% | 0.1% |
| Star, one joint state | 79.8% | 71.9% | 62.8% | 53.4% | 46.6% |
| Complete network, best path | 75.6% | 62.3% | 44.5% | 22.3% | 0.0% |
| Complete network, one joint state | 72.9% | 60.5% | 49.3% | 43.3% | 47.9% |

Four things are in these tables.

- **The ordering survives.** The hierarchy forms least under both rules: 80% of a new goal unformed on one joint state, against 46% to 49% for the two structures of peer links. With no links at all 89% is unformed, so on this rule the hierarchy forms nine points more than no structure and the peer-link structures about forty.
- **Fit still matters little.** On one joint state the hierarchy fails to form 75% of its own goal and 80% of a new one.
- **The sizes do not survive.** Full-strength peer links leave between 35% and 57% of a goal unformed on one joint state, where the best-path rule says they form all of it. The forming gap falls from 5.1 to 1.9 of 6 units, and λ* at μ = 0.3 rises from 0.18 to 0.47.
- **More links do not form more.** At full strength the complete network forms no more than a star of the same links (48% unformed against 47%), and of the strengths tried it forms most at three quarters of full. With weak links the complete network does form more than the star, because weak links disturb each other less.

Population by population, on the new goal, the share of the 48 populations in which each statement holds:

| | Best path | One joint state | One joint state, reverse order |
|---|---|---|---|
| The hierarchy forms less than the complete network | 100.0% | 97.9% | 100.0% |
| The hierarchy is the dearer of the two on this measurement, links counted at μ = 0.3 | 100.0% | 89.6% | 89.6% |
| The complete network forms more than the star of peer links | 83.3% | 37.5% | 89.6% |

Under the best-path rule the hierarchy loses in every population, as in the ensembles of §II.8. On one joint state, with links counted at μ = 0.3, it loses in 43 of 48. In the other five the hierarchy is the cheaper structure on the second measurement. Whether a complete network forms more than a star of the same links depends on the order in which the links are applied.

The disturbance among links that share a person is what §II.7's reading of monogamy leads one to expect. This test is not a measurement of the monogamy bound. The channel used here resets a pair towards its target and in doing so loosens what either person holds with anyone else, and other channels would share capacity differently.

In the cases run, a hierarchy built for one known goal can therefore carry between a fifth and a half of new work at μ = 0.3, depending on how a person's capacity is shared among their links. The ensembles of §II.8 score the complete graph by the best-path rule, so the size of the tree's loss on the second measurement that they report carries the same dependence. Earlier tests in the reference implementation put a complete graph of three or four people on one joint state only to check that the values are valid. This is the first comparison of what a complete graph and a tree form under that rule, and it was run at one small size.

**What this means for §II.6.** In the default example the star beats the complete graph when known work fits its links and little work is new. Its saving on maintenance covers the detour. On the second it forms less than a network of peer links in every case tested, and that costs little when there is little to form. The second measurement does not confirm the choice of a hierarchy. It prices what that choice gives up. §II.6 has been rewritten on this reading, with two thresholds in place of one: the detour of the known work, and the share of new work.

### 9. Hierarchies with a limited number of reports

A star is the best case for a tree: among all trees it has the smallest total distance.[^wiener] No real hierarchy of any size is a star. Under even demand, a tree breaks even with the complete graph at μ = (total distance − M)/L. The table gives that link cost, with the mean number of steps between two people, for hierarchies filled level by level in which nobody has more than the stated number of reports.

| N | Star | At most 8 reports | At most 5 | At most 3 | At most 2 | Single chain |
|---|---|---|---|---|---|---|
| 7 | 1.00 (1.71) | 1.00 (1.71) | 1.27 (1.90) | 1.40 (2.00) | 1.80 (2.29) | 2.33 (2.67) |
| 15 | 1.00 (1.87) | 1.46 (2.27) | 1.84 (2.59) | 2.34 (3.03) | 2.89 (3.50) | 5.00 (5.33) |
| 31 | 1.00 (1.94) | 2.09 (2.95) | 2.38 (3.23) | 3.19 (3.99) | 4.23 (4.95) | 10.33 (10.67) |
| 63 | 1.00 (1.97) | 2.52 (3.44) | 3.20 (4.10) | 4.21 (5.07) | 5.77 (6.59) | 21.00 (21.33) |
| 127 | 1.00 (1.98) | 3.13 (4.08) | 3.95 (4.89) | 5.36 (6.28) | 7.47 (8.35) | 42.33 (42.67) |
| 255 | 1.00 (1.99) | 3.87 (4.84) | 4.73 (5.70) | 6.54 (7.49) | 9.28 (10.21) | 85.00 (85.33) |

Under even demand, a hierarchy of 255 people with at most eight reports each beats the complete graph only when a link costs 3.87 units or more. The comparison with the complete graph is a weak one at this size, because the cheapest structure is neither. Result 5 still applies: every pair whose demand exceeds μ should be linked. What is not computed here is the cheapest hierarchy with a limited number of reports for a given set of goals.

### 10. What could be measured

Three quantities in this chapter can be observed in an organisation.

- **Demand.** Who has to agree with whom, and how much: messages, shared tasks, dependencies between pieces of work.
- **Reporting lines.** The tree.
- **Lateral links.** Standing relations that are not reporting lines.

Three predictions follow from Results 2, 5 and 6, on the first measurement.

1. *A lateral link exists where the demand on a pair exceeds μ.* The presence of a lateral link should be a step in pair demand. The location of the step estimates μ in units of mean demand.
2. *A pure hierarchy is found only where the share of demand on reporting lines exceeds 1 − μ(N − 2)/N.* With μ estimated from the first prediction, this has no free parameter.
3. *The number of hubs follows the number of live goals.* People linked to nearly everyone should be as many as the goals that hold a material share of the organisation's intent.

§8A adds a fourth quantity and a fourth prediction. Both are weaker than the three above.

- **The share of new work.** How much of an organisation's work is on goals that did not exist when its structure was last set: products, customers or projects with no precedent in it.

4. *A pure hierarchy is found where the share of new work is low. Peer links among the reports appear as the share rises, before the hierarchy itself is given up.* The order is the prediction. The share at which each change happens is not, because it rests on the quality of a reporting line relative to a peer link, which this chapter takes from the reference implementation as an assumption, and on the rule for combining links (§8A). That mechanistic structures go with stable conditions and organic ones with changing conditions was observed in firms long ago (Burns and Stalker, 1961).[^bs] A field study would add the order in which links appear and an estimate of the threshold.

Nothing here measures the quality of a link.

### 11. What is known and what is new

The cost function is not new, and most of the qualitative conclusions are not new either.

- **The problem.** Choosing the tree that minimises demand times path length is the optimum communication spanning tree problem. With equal link lengths its solution is the cut tree of the demand (Hu, 1974).[^hu] Choosing a general structure under a cost per link is a network design problem, which is hard to solve exactly even with equal weights (Johnson, Lenstra and Rinnooy Kan, 1978).[^jlr]
- **Star or complete.** With symmetric demand, the efficient network is complete when links are cheap and a star when they are dearer (Jackson and Wolinsky, 1996).[^jw] A monopoly airline facing symmetric demand chooses a hub-and-spoke network or a fully point-to-point one (Hendricks, Piccione and Tan, 1995).[^hpt] Results 2 and 3 under even demand are of this kind.
- **Structure follows interdependence.** That an organisation's structure should match the dependencies among its tasks, and that lateral relations are added as tasks become more uncertain, is the core of the information-processing view (Galbraith, 1974).[^galbraith] The mirroring hypothesis states the match directly, and a review of 142 empirical studies assesses the evidence for it (Colfer and Baldwin, 2016).[^mirror]
- **Hierarchies as communication networks.** Bolton and Dewatripont (1994), Garicano (2000), Dessein and Santos (2006) and Crémer, Garicano and Prat (2007) derive hierarchy and its limits from the cost of communication, specialisation and shared codes.[^econ] A recent paper relates the size of teams to how many dimensions a problem has (Libgober, 2026).[^libgober] Only its abstract was read.
- **Known work and new work.** March (1991) separates the exploitation of what an organisation already does from the exploration of what it does not yet do, and argues that the first tends to crowd out the second.[^march] Burns and Stalker (1961) find that a hierarchy with fixed roles suits stable conditions and a network of lateral relations suits changing ones.[^bs] Lazer and Friedman (2007) report from a simulation that a well-connected network does worse at exploration in the long run, because solutions spread quickly and their diversity is lost.[^lf] The distinction of §8A is theirs. Lazer and Friedman's mechanism is not the one of §8A, but both say that more links do not always produce more new work.
- **Load.** A star is optimal at low communication load and a decentralised network at high load when hubs congest (Guimerà and co-authors, 2002, cited in §II.6). Congestion is not in this chapter's model.

Within that literature this chapter adds the following, for the cost function the thesis already uses:

1. the identity of Result 1 and the coverage threshold of Result 2, which turn "narrow" into a measurable share;
2. the closed forms of Result 3, and with them the limiting threshold of 1/(1 − μ) equally likely leader goals for 0 < μ < 1;
3. the observation that entropy is not the deciding quantity (Result 4);
4. the exact cheapest structure for leader goals at μ ≤ 1/2 (Result 6), with its three regimes;
5. the counterpart on the second measurement (§8), including the fact that the same threshold appears there as a floor on link quality;
6. one cost that holds known work and new work (Result 7), with both crossing directions and the limit μ/(q_p − q_r²) for one perfectly routed known goal and an interior crossing;
7. a comparison, at one small size, of what a hierarchy and a complete network form when every link acts on one joint state (§8A).

Each of the first six follows in a few lines from known results. No paper stating them in this form was found. The search was not exhaustive, and the organisational-economics literature is large. For the sixth no search was made beyond confirming the three references above, so a published model with such a threshold may exist. They are best presented as a worked application of network design to the thesis's claim, and not as a new theory of organisation.

### 12. What this changes in Part II

- **§II.5, "The Tree's Narrow Optimality".** The regime exists on the first measurement, with the thresholds of Results 2 and 3. The text now says that the second measurement does not favour the tree in that regime, and gives the share of new work a tree can carry.
- **§II.6, the whole section.** Rewritten around two kinds of work (§8A). The sentence that the tree's direct channels "carry full entanglement", and the claim that both measurements confirm the tree in the narrow regime, are withdrawn.
- **§II.6, phase transition.** The boundary has two coordinates. One is the detour of the known work: Result 3 gives a critical breadth for equally likely leader goals at 0 < μ < 1. Entropy alone does not determine detour. The other is the share of new work (Result 7).
- **§II.6, "The optimal C is a dense graph".** Made exact by Results 5 and 6 on the first measurement. On the second it rests on the best-path rule (§8A).
- **§II.8, the two rules for combining links.** The earlier comparison of the two rules was made on trees. A sentence there now says so.
- **§II.9, open items.** The item on goal distributions whose pair weights depend on breadth is closed. Three items are added: how a person's capacity is shared among their links, why a reporting line would be chosen over a peer link, and the test of §8A at a larger size. The items left open are listed in §13.

### 13. What this chapter does not show

- **No field data.** Every demand here is generated. The shapes of goal are assumptions.
- **The scaling matters.** Every goal carries the same total demand. If a population with few goals also needed less coordination in total, the tree would do better than these thresholds say: Result 1 holds in absolute units, and a tree wins whenever its detour is below μL.
- **The comparison with the complete graph is a convention.** It is the comparison the thesis makes. Result 5 gives a necessary condition and a bound. Result 6 attains that bound for leader goals at μ ≤ 1/2. The general enumeration here goes up to seven people. At twelve the best structure found is bounded and not proved.
- **The second measurement depends on two assumptions.** One is the frame pressure on reporting lines, a parameter of the reference implementation. §8 shows that it decides the verdict. The other is the rule for combining links. Under the best-path rule a complete network of peer links forms everything. With every link on one joint state it left 47% to 49% of a new goal unformed in the one case run, and the hierarchy lost on the second measurement in 43 of 48 populations where the best-path rule gives 48 of 48 (§8A).
- **The test on one joint state is small.** Four people, dimension three, 48 populations. In dimension three two people with no link already overlap with their target by about a tenth, which is why the row with no links reads 89% and not 100%. The cost of the calculation grows as d^N. A run with five people was started and stopped because it was too slow on the machine used. The result depends on the order in which links are applied, and only two orders were tried.
- **A reporting line has no advantage in the model.** It costs the same as a peer link and forms less, so a tree of peer links is never dearer than a hierarchy. Result 7 says when a sparse structure of degraded links is cheaper than a dense one of full-strength links. It does not explain why reporting lines exist.
- **One rate of exchange between the two measurements.** A unit of new work that is not formed counts the same as a unit of known work sent one step further. The thesis makes the same choice in its Hamiltonian. Another rate rescales the forming gap and moves λ*.
- **New work is not modelled as arising.** A new goal here is a goal that was not known when the structure was chosen, scored against a target built afterwards from the two people's goal vectors. How a goal comes to exist is not in the simulator.
- **Homogeneous link qualities in the formulas.** The formulas of §8 and §8A use mean qualities. The pipeline's qualities vary by pair. The two agree to 0.001 in the cases run.
- **No congestion.** A hub has unlimited attention here, except in the joint-state test of §8A, where links that share a person disturb each other. A limit on attention would count against the star and against every tree with few managers. In that test it counted against the complete network as well.
- **No dynamics and no incentives.** Goals are fixed, structures are compared and not grown, and nobody withholds effort or information.
- **No hierarchy with limited reports fitted to goals.** §9 covers even demand only.
- **The third term of the Hamiltonian plays no part.** The diversity term is the same for every structure in the reference implementation.

---

### Appendix A. Proofs

Throughout, sums run over pairs i < j, and Ω = Σ W_ij.

**A1. Only the demand matters.** The first measurement is Σ_g P(g) Σ_ij w_ij^(g) d_G(i, j). Exchanging the sums gives Σ_ij W_ij d_G(i, j). The maintenance term does not involve the goals.

**A2. Result 1.** C(T) = Σ W_ij d_T(i, j) + μ(N − 1) and C(complete) = Σ W_ij + μM. Subtracting gives Σ W_ij (d_T(i, j) − 1) − μL. Pairs on T contribute nothing to the sum, which leaves the detour. For a star with hub h every pair off the tree has d = 2, so the detour is Ω minus the demand on pairs that include h, which is Ω(1 − θ). With Ω = M and L/M = (N − 2)/N this gives Result 2. For any tree a pair off the tree has d ≥ 2, so D_T ≥ Ω(1 − θ_T).

**A3. Dear links.** Each pair includes two of the N people, so the coverages of the N stars sum to 2. Their mean is 2/N and the largest is at least 2/N. The best star's detour is then at most M(1 − 2/N) = L, and its cost exceeds the complete graph's by at most L(1 − μ), which is not positive when μ ≥ 1.

**A4. Result 3.** With W_ij = (N/2)(p_i + p_j), the first term of the cost of a tree is (N/2) Σ_i p_i s_T(i), where s_T(i) is the sum of the distances from i to everyone else. Person i has deg(i) neighbours at distance one and the rest at distance two or more, so s_T(i) ≥ 2(N − 1) − deg(i). The degrees of a tree sum to 2(N − 1) and each is at least one, so Σ_i p_i deg(i) ≤ 1 + (N − 2) p_max, with equality when all the spare degree is on the most likely leader. Therefore Σ_i p_i s_T(i) ≥ (2N − 3) − (N − 2) p_max, and the star on the most likely leader attains it. Subtracting the complete graph's first term, which is M, leaves a detour of (N(N − 2)/2)(1 − p_max). By Result 1,

  C(star) − C(complete) = ((N − 2)/2) · [ N(1 − p_max) − μ(N − 1) ].

Setting p_max = 1/B gives B*.

**A5. Result 5.** Take any connected structure and a pair that is not linked, with demand W > μ. Adding the link shortens that pair's distance from d ≥ 2 to one, lengthens no distance, and costs μ. The cost changes by at most −W(d − 1) + μ < 0. So no cheapest structure leaves such a pair unlinked. For the bound, a linked pair costs W + μ counting its link, and an unlinked pair costs at least 2W. In a hub with laterals every unlinked pair is exactly two steps apart, so the structure differs from the bound only on hub links whose demand is below μ, by μ − W each, and there are at most N − 1 of them.

**A6. Result 6.** The most likely leader has p_max ≥ 1/N, so each pair that includes it carries at least (N/2)(1/N) = 1/2 ≥ μ. By A5 the hub with laterals meets the bound. It is a pure tree exactly when no other pair exceeds μ. The largest such demand is (N/2)(p_(2) + p_(3)), which gives the condition. With B equally likely leaders, a pair of leaders carries N/B, a leader and a non-leader N/(2B) ≥ 1/2, and two non-leaders nothing.

**A7. Link quality.** The second measurement charges each pair its demand times the shortfall of its path quality from one, and path quality multiplies along a path. On the star, pairs on the tree fall short by 1 − q_t and pairs off it by 1 − q_t². On the complete graph every pair falls short by 1 − q_g. The difference is Ω[θ(q_g − q_t) + (1 − θ)(q_g − q_t²)] − μL, which rearranges to the formula of §8. It factorises as Ω[(q_g − 1) + (1 − q_t)(1 + q_t(1 − θ))] − μL.

**A8. Result 7.** The known work costs Ω + D to route on the hierarchy and Ω on the complete network, a difference of D. Of the new work, the hierarchy fails to form Ω[θ_F(1 − q_r) + (1 − θ_F)(1 − q_r²)], as in A7, and the complete network Ω(1 − q_p). The difference is G. The hierarchy has L fewer links. Weighting the first difference by 1 − λ and the second by λ gives (1 − λ)D + λG − μL, an affine function with endpoints D − μL and G − μL. Opposite signs give exactly one zero at λ*. The slope G − D determines which side favours the hierarchy. Like signs or a zero endpoint give the remaining cases by interpolation. For the limit, D = 0 gives λ* = μL/G with L/Ω = (N − 2)/N and G/Ω = q_p − q_r² − (2/N) q_r(1 − q_r), and both ratios tend to their values without the terms in 1/N.

### Appendix B. Reproducing the numbers

```bash
cd yieldfabric-thesis-sim-rust
cargo test --release -p yfm-breadth
cargo run --release -p yfm-breadth --bin breadth    # writes results/breadth/breadth.md and breadth.json
```

The program took between two and three minutes on the eight-core machine used, which other work was sharing, and about seven minutes of processor time. The seed is 20260411. Two runs give the same files byte for byte. The tables of this chapter are parts A to H of `results/breadth/breadth.md`, in this order: §1 is part A, §§4 and 7 are part B, §5 is part C, §6 is part D, §7 also uses part E, §8 is part F, §9 is part G and §8A is part H.

| Module | Holds |
|---|---|
| `demand` | Demand, the five shapes of goal, distributions over goals, measures of breadth |
| `tree` | Trees, their cost, every tree by enumeration, the cheapest tree as the cut tree of the demand |
| `graph` | The lower bound, the hub with laterals, single-link descent, the cheapest structure by enumeration |
| `closed` | Every closed form of this chapter |
| `work` | Known work and new work: structures with reporting lines and peer links, their cost, and the cheapest structure of two families by enumeration |
| `bridge` | The same goals given to the original pipeline of `yfm-core`, and to the joint-state composition of `yfm-sim` |

### Appendix C. Status of each result

| Result | Status |
|---|---|
| Only the demand matters (A1) | Proved. Seen in 100,000 draws (§1). |
| Result 1, the detour identity | Proved. Checked on 2,000 random trees and demands, and against the original pipeline on 60 populations. |
| Result 2, the coverage a star needs | Proved. The necessary half for other trees is asserted in the same 2,000 cases. |
| Dear links (A3) | Proved. The cheapest tree lost in none of 200,000 draws at μ = 1.0 and 1.2 (§1). |
| The cheapest tree is the cut tree | Known (Hu, 1974). Checked against every tree for 840 demands. |
| Result 3, leader goals | Proved. Checked against every tree: 2,000 of 2,000, and 8,000 of 8,000 verdicts. |
| Result 4, entropy does not decide | Exact counterexample. |
| Result 5, the threshold rule | Proved. 12,000 of 12,000 draws by enumeration at six people. |
| Result 6, the cheapest structure for leaders | Proved for μ ≤ 1/2. 2,000 of 2,000 by enumeration. |
| Other shapes of goal (§6) | Simulated only. |
| Structures at twelve people (§7) | Best found by descent, bounded from below, not proved. |
| The formula of §8 | Derived for equal link qualities. Agrees with the pipeline's mean to 0.001 in five cases. |
| Frame pressure of 0.85 on reporting lines | An assumption of the reference implementation (§II.8.1). Not a result. |
| What a hierarchy fails to form (§8A, first table) | Simulated through the pipeline on 2,000 populations. The formula with mean qualities agrees to 0.1 of a percentage point. |
| Result 7, the share of new work | Proved for equal link qualities under the best-path rule. λ* agrees with the pipeline's mean to 0.001, at five people (2,000 populations) and at ten (400). |
| One unit of unformed new work costs one step of known work | An assumption, shared with the thesis's Hamiltonian. Not a result. |
| Structures between the hierarchy and the complete network (§8A) | Exact, by trying each of 64 and 728 structures at five people, with mean link qualities and even new demand. Not run population by population. |
| Every link on one joint state (§8A) | Simulated at one size: four people, dimension three, 48 populations, two orders of application. The hierarchy forms least on average and loses in 43 of 48 populations. Not established for larger populations. |
| Hierarchies with limited reports (§9) | Exact arithmetic on fixed trees. Even demand only. |

[^hu]: T. C. Hu, [Optimum communication spanning trees](https://doi.org/10.1137/0203015), SIAM Journal on Computing 3 (1974), 188–195. The construction used in the crate is D. Gusfield, Very simple methods for all pairs network flow analysis, SIAM Journal on Computing 19 (1990), 143–155; this second reference is cited from memory and was not re-read.

[^wiener]: R. C. Entringer, D. E. Jackson and D. A. Snyder, [Distance in graphs](https://doi.org/10.21136/CMJ.1976.101401), Czechoslovak Mathematical Journal 26 (1976), 283–296: among trees the star has the smallest total distance and the path the largest.

[^jlr]: D. S. Johnson, J. K. Lenstra and A. H. G. Rinnooy Kan, [The complexity of the network design problem](https://doi.org/10.1002/net.3230080402), Networks 8 (1978), 279–285.

[^jw]: M. O. Jackson and A. Wolinsky, [A strategic model of social and economic networks](https://doi.org/10.1006/jeth.1996.0108), Journal of Economic Theory 71 (1996), 44–74. Its thresholds were checked against the paper for the review in [`papers/04_novelty_review.md`](papers/04_novelty_review.md).

[^hpt]: K. Hendricks, M. Piccione and G. Tan, The economics of hubs: the case of monopoly, Review of Economic Studies 62 (1995), 83–99.

[^galbraith]: J. R. Galbraith, [Organization design: an information processing view](https://doi.org/10.1287/inte.4.3.28), Interfaces 4 (1974), 28–36.

[^mirror]: L. J. Colfer and C. Y. Baldwin, [The mirroring hypothesis: theory, evidence, and exceptions](https://doi.org/10.1093/icc/dtw027), Industrial and Corporate Change 25 (2016), 709–738.

[^econ]: P. Bolton and M. Dewatripont, The firm as a communication network, Quarterly Journal of Economics 109 (1994), 809–839. L. Garicano, Hierarchies and the organization of knowledge in production, Journal of Political Economy 108 (2000), 874–904. W. Dessein and T. Santos, Adaptive organizations, Journal of Political Economy 114 (2006), 956–985. J. Crémer, L. Garicano and A. Prat, Language and the theory of the firm, Quarterly Journal of Economics 122 (2007), 373–407.

[^libgober]: Libgober, [Organization design for complex worlds](https://arxiv.org/abs/2607.16640), arXiv 2607.16640 (July 2026).

[^march]: J. G. March, [Exploration and exploitation in organizational learning](https://doi.org/10.1287/orsc.2.1.71), Organization Science 2 (1991), 71–87. The reference and its argument were confirmed from the journal's record. The paper was not re-read for this chapter.

[^bs]: T. Burns and G. M. Stalker, The Management of Innovation, Tavistock, London, 1961. Cited from encyclopaedia accounts of the book. The book was not read.

[^lf]: D. Lazer and A. Friedman, [The network structure of exploration and exploitation](https://doi.org/10.2189/asqu.52.4.667), Administrative Science Quarterly 52 (2007), 667–694. Cited from descriptions of it in later papers. The paper was not read.
