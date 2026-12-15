# Annex — Technical Glossary

*Definitions of the mathematical and quantum-information-theoretic terms used in Part II, ordered by the sequence in which they appear. Each entry gives the term, a self-contained definition accessible to a reader with undergraduate-level mathematics, and a pointer to the section of Part II where the term enters the argument. Terms from standard quantum information theory are marked **(QI standard)**; terms specific to this framework are marked **(framework)**.*

---

### Hilbert space

**(QI standard)** A complex vector space equipped with an inner product — a rule for measuring the "angle" and "length" of vectors. Finite-dimensional Hilbert spaces are the state spaces of quantum systems: each possible state of a system corresponds to a vector (or, more generally, a density matrix) in the space. The framework uses a single shared Hilbert space **H** of dimension *d* for all humans in a population, so that cross-human operations (commutators, tensor products) are well-defined. §II.1 Step 4; §II.2.

### Complex vector

**(QI standard)** A list of *d* complex numbers, representing a point in a *d*-dimensional Hilbert space. A "complex unit vector" has length 1 under the inner product. In the framework, each human's fiber state and each goal state are complex unit vectors in **H**.

### Inner product

**(QI standard)** A generalisation of the dot product to complex vectors. For two vectors *a* and *b* in ℂ^d, the inner product ⟨a|b⟩ = Σ_i conj(a_i) · b_i is a complex number whose squared magnitude |⟨a|b⟩|² measures the overlap — how "similar" the two states are. An overlap of 1 means the states are identical; 0 means they are orthogonal (maximally different).

### Density matrix

**(QI standard)** A *d* × *d* matrix ρ that represents the state of a quantum system, generalising the notion of a probability distribution. The diagonal entries ρ_ii are the classical probabilities of each outcome; the off-diagonal entries ρ_ij (the *coherences*) encode the live correlations between outcomes that have not yet been measured. A density matrix must be Hermitian (ρ = ρ†), positive semi-definite (all eigenvalues ≥ 0), and have trace 1 (probabilities sum to 1). A *pure state* has ρ = |ψ⟩⟨ψ| (rank 1); a *mixed state* has rank > 1, representing genuine uncertainty or entanglement with another system. §II.1 Step 4; §II.2.

### <a id="hermitian-operator-hermitian-matrix"></a>Hermitian operator / Hermitian matrix

**(QI standard)** A matrix *A* that equals its own conjugate transpose: *A* = *A*†. Hermitian operators have real eigenvalues and orthogonal eigenvectors, which is why they represent physical observables in quantum theory — the eigenvalues are the possible measurement outcomes, and the eigenvectors are the corresponding states. In the framework, each human's characteristic operators {*A_h^(k)*} are Hermitian. §II.2.

### <a id="eigenvalue-eigenstate"></a>Eigenvalue / eigenstate

**(QI standard)** For a Hermitian operator *A*, an eigenvalue λ is a real number such that *A*|v⟩ = λ|v⟩ for some non-zero vector |v⟩ (the eigenstate). The eigenvalues are the possible outcomes when the observable *A* is measured, and the eigenstates are the states in which those outcomes are certain.

### Observable

**(QI standard)** A Hermitian operator on a Hilbert space, representing a physical quantity that can be measured. The expectation value of observable *M* in state ρ is Tr[*M* · ρ] — the trace of the product. Different observables on the same state extract different information, and two observables that do not commute cannot be measured simultaneously with arbitrary precision. §II.5.

### Operator algebra

**(QI standard)** A collection of operators on a Hilbert space that is closed under addition, multiplication, and scalar multiplication. The key property for the thesis is that operator multiplication is non-commutative: *AB* ≠ *BA* in general. The *commutator* [*A*, *B*] = *AB* − *BA* measures the degree of non-commutativity. §II.1 Step 3.

### Commutator

**(QI standard)** For two operators *A* and *B*, the commutator [*A*, *B*] = *AB* − *BA*. When [*A*, *B*] = 0, the operators commute (order doesn't matter). When [*A*, *B*] ≠ 0, they don't commute, and the order of application changes the result. In the framework, non-zero commutators between different humans' characteristic operators are the formal content of quantum diversity. §II.3.

### Frobenius norm

**(QI standard)** A measure of the "size" of a matrix: ‖*M*‖_F = √(Σ_ij |*M*_ij|²) — the square root of the sum of squared magnitudes of all entries. The framework uses the squared Frobenius norm of commutators to quantify quantum diversity: QDiv(h_i, h_j) = Σ_{k,l} ‖[*A_i^(k)*, *A_j^(l)*]‖²_F. §II.3.

### Trace

**(QI standard)** The sum of the diagonal entries of a square matrix: Tr[*M*] = Σ_i *M*_ii. For density matrices, Tr[ρ] = 1 (normalisation). The expectation value of observable *M* in state ρ is Tr[*M* · ρ]. Trace preservation — the property that a quantum operation preserves Tr[ρ] = 1 — is a defining requirement of legitimate quantum channels.

### Tensor product

**(QI standard)** The operation ⊗ that combines two Hilbert spaces into a larger one: if system A lives in ℋ_A (dimension *d_A*) and system B lives in ℋ_B (dimension *d_B*), the joint system lives in ℋ_A ⊗ ℋ_B (dimension *d_A* · *d_B*). A *product state* |ψ_A⟩ ⊗ |ψ_B⟩ is one where A and B are independent. An *entangled state* is one that cannot be written as a product or a classical mixture of products. §II.1 Step 6; §II.4.

### Partial trace

**(QI standard)** The operation that extracts one subsystem's state from a joint system. If ρ_AB is a density matrix on ℋ_A ⊗ ℋ_B, the partial trace Tr_B[ρ_AB] = ρ_A gives the state of A alone, with B "traced out." This is the quantum generalisation of marginalisation in classical probability. §II.8.

### <a id="entanglement-entangled-state"></a>Entanglement / entangled state

**(QI standard)** A joint state of two or more subsystems that cannot be written as a classical mixture of product states. Entangled states exhibit correlations that no classical shared information can produce. The definition is non-separability; the operational hallmark — sharpest for maximally entangled states — is support for correlated measurement outcomes across observables that were not specified when the state was created. In the framework, entanglement represents the joint wanting that two humans build through interaction, which cannot be reproduced by classical briefing. §II.1 Step 6; §II.4.

### Separable state

**(QI standard)** A joint state that *can* be written as a classical mixture of product states: ρ_AB = Σ_i p_i · ρ_A^(i) ⊗ ρ_B^(i). Separable states contain only classical correlations. In the framework, a separable joint state is what classical mediation (briefing, documentation, third-party coordination) can produce; entanglement is what it cannot. §II.1 Step 6.

### Superposition

**(QI standard)** A state that is a weighted sum of two or more basis states: |ψ⟩ = α|0⟩ + β|1⟩. The complex coefficients α, β encode the amplitudes (not probabilities — probabilities are |α|², |β|²). Superposition is the quantum phenomenon of "holding multiple possibilities simultaneously" until a measurement collapses the state to one outcome.

### <a id="measurement-measurement-event"></a>Measurement / measurement event

**(QI standard)** The process by which a quantum state collapses from a superposition to a definite outcome. Formally, measuring observable *M* on state ρ produces outcome *m_k* with probability Tr[*P_k* · ρ], where *P_k* is the projector onto the eigenspace of eigenvalue *m_k*. After measurement, the state is *P_k* ρ *P_k* / Tr[*P_k* · ρ]. Measurement is irreversible — it destroys the coherences (superposition) between the measured alternatives. In the framework, alignment-as-event is the measurement event. §II.1 Step 7; §II.4.

### <a id="quantum-channel-cptp-map"></a>Quantum channel / CPTP map

**(QI standard)** A *completely positive trace-preserving* (CPTP) map is any legitimate transformation of a quantum state. "Completely positive" means the transformation produces valid density matrices even when applied to part of an entangled system. "Trace-preserving" means probabilities still sum to 1 after the transformation. CPTP maps are the quantum generalisation of stochastic matrices (transition probabilities) in classical theory. In the framework, each pair-interaction is a CPTP channel. §II.1 Step 5; §II.4.

### <a id="kraus-operators-kraus-representation"></a>Kraus operators / Kraus representation

**(QI standard)** Any CPTP map N can be written as N(ρ) = Σ_k *K_k* ρ *K_k*†, where the *K_k* are the Kraus operators satisfying Σ_k *K_k*† *K_k* = *I* (the completeness relation that guarantees trace preservation). The Kraus representation is the constructive form of a quantum channel — it tells you exactly what operators to apply. The framework's amplitude-damping channel toward a target τ has Kraus operators *K_0* = *P_τ* + √(1−p) · *P_⊥* and *K_k* = √p · |τ⟩⟨*e_k*| for each basis vector *e_k* orthogonal to τ. §II.8.

### <a id="amplitude-damping-amplitude-damping-channel"></a>Amplitude damping / amplitude-damping channel

**(QI standard, specialised)** A CPTP channel that drives a quantum state toward a specific target state |τ⟩ with rate parameter *p* ∈ [0, 1]. At *p* = 0, the state is unchanged (no interaction). At *p* = 1, the state collapses entirely to |τ⟩. The channel's fidelity update on a pure input state |ψ⟩ has the closed form ⟨τ|N(|ψ⟩⟨ψ|)|τ⟩ = (1 − *p*) · |⟨τ|ψ⟩|² + *p*. In the framework, *p* is the effective channel strength between two humans, determined by their quantum diversity and the interaction strength. §II.8.

### Fidelity

**(QI standard)** A measure of how close a quantum state is to a target state. For a density matrix ρ and a target pure state |τ⟩, the fidelity is ⟨τ|ρ|τ⟩ ∈ [0, 1]. Fidelity 1 means the state perfectly matches the target; fidelity 0 means the state is orthogonal to it. In the framework, Q_C(i, j) is the fidelity of the composed channel's output with the goal-favourable target τ_{g,ij}. §II.4; §II.5.

### <a id="unitary-unitary-operator"></a>Unitary / unitary operator

**(QI standard)** A transformation *U* that preserves inner products: *U*†*U* = *UU*† = *I*. Unitary transformations are the "reversible" quantum operations — they rotate the state without destroying information. Every closed quantum system evolves by unitary transformations. Channels (CPTP maps) are the generalisation that allows irreversible transformations (measurement, interaction with an environment).

### Schmidt decomposition

**(QI standard)** A way of writing any bipartite pure state |Ψ⟩ on ℋ_A ⊗ ℋ_B as |Ψ⟩ = Σ_i √λ_i |a_i⟩ ⊗ |b_i⟩, where {|a_i⟩} and {|b_i⟩} are orthonormal bases for A and B, and the λ_i ≥ 0 sum to 1. The number of non-zero λ_i is the *Schmidt rank*. Rank 1 means the state is a product (not entangled); rank > 1 means entangled. The Shannon entropy of the λ_i is the *entanglement entropy*.

### Decoherence

**(QI standard)** The process by which a quantum state's off-diagonal coherences decay — the superposition "leaks" into the environment, and the state becomes increasingly classical (diagonal). In the framework, decoherence represents the natural decay of joint wanting under competing goals, personnel drift, and noise. §II.7.

### Monogamy of entanglement

**(QI standard)** A fundamental constraint: if subsystem A is maximally entangled with B, it cannot simultaneously be entangled with C. More generally, the total entanglement one subsystem can share across many partners is strictly bounded — quantitatively by the Coffman–Kundu–Wootters inequality and its generalisations, which cap the sum of squared pairwise entanglement measures. In the framework, monogamy means a single human cannot sustain deep joint wanting with many partners simultaneously — there is a hard budget set by the mathematics, not just by attention or time. §II.7.

### No-cloning theorem

**(QI standard)** It is impossible to create an exact copy of an arbitrary unknown quantum state using only quantum operations. In the framework, no-cloning means the non-classical component of a deeply collaborative relationship cannot be reproduced by documenting the classical information that flowed through it. §II.7.

### Data-processing inequality (DPI)

**(QI standard)** Applying a quantum channel to a state can only preserve or reduce its information content, never increase it. Formally, for any channel N and the contractive divergence measures of quantum information (relative entropy, trace distance, and their relatives), *D*(N(ρ) ‖ N(σ)) ≤ *D*(ρ ‖ σ). In the framework, the DPI motivates the expectation that multi-hop composition through intermediates degrades channel quality at each step. §II.5.

### Strong subadditivity (SSA)

**(QI standard)** For any tripartite quantum state ρ_ABC, the von Neumann entropies satisfy S(ρ_AB) + S(ρ_BC) ≥ S(ρ_ABC) + S(ρ_B). This is one of the deepest inequalities in quantum information theory. In the framework's computational verification, SSA is checked on every 3-body composed state to confirm the multi-hop CPTP pipeline produces legitimate quantum states. §II.8.

### Von Neumann entropy

**(QI standard)** The quantum generalisation of Shannon entropy: S(ρ) = −Tr[ρ log ρ] = −Σ_i λ_i log λ_i, where the λ_i are the eigenvalues of ρ. Pure states have S = 0 (no uncertainty); the maximally mixed state has S = log *d* (maximum uncertainty). Used in the entropic-consistency invariants (strong subadditivity, weak monotonicity) checked on composed states. §II.8.

### Gaussian Unitary Ensemble (GUE)

**(QI standard)** A probability distribution over random Hermitian matrices. Diagonal entries are drawn from N(0, √2 · σ); off-diagonal entries have independent real and imaginary parts from N(0, σ). GUE matrices are generically non-commuting, which is why the framework uses them as the prior for characteristic operators — it ensures quantum diversity is present without hand-tuning. §II.8.

### Dirichlet distribution

**(statistics)** A probability distribution over probability vectors — vectors of non-negative numbers that sum to 1. Parameterised by a concentration α: at α → 0, the distribution concentrates near corners (one entry dominates); at α = 1, it is uniform over the simplex; at α → ∞, it concentrates near the uniform vector (1/k, ..., 1/k). In the framework, the Dirichlet is used to sample random goal-importance weights w_{ij}^(g) and the intent distribution P(g). §II.8.

### Floyd-Warshall algorithm

**(computer science)** An O(N³) algorithm that computes the shortest path between every pair of nodes in a weighted graph. The framework uses it for d_C(i, j) in H_classical (with edge weights 1) and, in a max-product variant, for the composed Q_C paths in H_quantum (replacing addition with multiplication and minimum with maximum). §II.5; §II.8.

---

### Framework-specific notation

The following terms are defined by the thesis rather than inherited from quantum information theory.

### <a id="fiber-_hg"></a>Fiber ρ_h(g)

**(framework)** The density matrix representing human *h*'s state with respect to goal *g*. The diagonal encodes classical probabilities; the off-diagonal encodes the live wanting (coherences) that has not yet collapsed into a definite action. §II.2.

### Characteristic operators {A_h^(k)}

**(framework)** A set of Hermitian operators on the shared Hilbert space **H** encoding the axes of distinction human *h* naturally draws. Non-zero cross-human commutators [*A_i^(k)*, *A_j^(l)*] are the formal content of quantum diversity. §II.2.

### Quantum diversity QDiv(h_i, h_j)

**(framework)** Scalar measure of the non-commutativity between two humans' characteristic operators: QDiv(h_i, h_j) = Σ_{k,l} ‖[*A_i^(k)*, *A_j^(l)*]‖²_F. Zero iff all operator pairs commute; positive iff any pair does not. Population-level quantum diversity is the average over all pairs: QDiv(Φ) = [2 / (N(N−1))] · Σ_{i<j} QDiv(h_i, h_j). §II.3.

### <a id="goal-favourable-target-_gij"></a>Goal-favourable target τ_{g,ij}

**(framework)** The entangled joint state that two humans ideally build toward on goal *g*. Constructed as the normalised symmetric superposition: |τ_{g,ij}⟩ = N · (|g_i⟩ ⊗ |g_j⟩ + |g_j⟩ ⊗ |g_i⟩). Alternative constructions (product, maximally entangled, asymmetric blend) have been tested; the qualitative results are invariant across all four. §II.4; §II.8.

### Configuration C

**(framework)** An N × N symmetric binary matrix with C_ij = 1 if the interaction channel between humans *i* and *j* is active. The configuration defines a graph on the population. Three configurations matter: C_tree (N−1 edges, one connected component, no cycles), C_graph (dense, many paths), and C_relaxed (the complete graph). §II.5.

### <a id="quantum-state-of-the-economy-c"></a>Quantum state of the economy ρ(C, Φ)

**(framework)** The density matrix on the joint Hilbert space ⊗_h **H** representing the population Φ under configuration C. Constructed from individual fibers shaped by the channels C turns on. Both canonical measurements are expectations on this state. §II.5.

### <a id="path-cost-hamiltonian-hc-m-t"></a>Path-cost Hamiltonian H(C, Φ; M; T)

**(framework)** The single scalar H(C, Φ; M; T) = Tr[*M* · ρ(C, Φ; T)] + μ · |C| + ν · QDiv(Φ). Three terms: a measurement term (cost extracted by observable *M* from the quantum state), a maintenance term (cost per active edge), and a diversity term (function of population structure alone). The optimal configuration C* minimises H. §II.5.

### Classical measurement M_classical

**(framework)** A diagonal observable whose expectation yields the weighted shortest-path coordination cost: H_classical = Σ_g P(g) · Σ_{(i,j)} w_{ij}^(g) · d_C(i,j). Insensitive to off-diagonal coherences — purely classical. §II.5.

### Quantum measurement M_entanglement

**(framework)** An observable sensitive to off-diagonal coherences whose expectation yields the alignment-potential-missing: H_quantum = Σ_g P(g) · Σ_{(i,j)} w_{ij}^(g) · (1 − Q_C(i,j; Φ, g)). Depends essentially on the non-commutative structure of the population. §II.5.

### <a id="q_ci-j-g"></a>Q_C(i, j; Φ, g)

**(framework)** The normalised decay functional measuring how close the composed channel along the best path from *i* to *j* in C can bring the joint state to the goal-favourable target τ_{g,ij}. Q_C = 1 means the channel reaches τ perfectly; Q_C = 0 means it cannot reach τ at all. §II.5.

### Effective channel strength s_eff

**(framework)** The parameter *p* in the amplitude-damping channel, computed as s_eff = (strength / (π/4)) · (1 − exp(−QDiv(h_i, h_j))). The first factor is frame-pressure scaling (tree edges run at reduced strength); the second is a saturating map of quantum diversity to [0, 1]. §II.8.

### Frame pressure

**(framework)** A multiplicative reduction in channel strength on tree edges, representing the hierarchy's dominant frame suppressing the collaborative interaction. At frame pressure *f*, tree edges interact at strength (1 − *f*) · π/4 instead of the full π/4. §II.5 (concept); §II.8 (implementation formula).

### <a id="tool-t-t_ai"></a>Tool T / T_AI

**(framework)** A coefficient operator on channel quality: T modifies active edges without adding nodes or restructuring topology. T_AI (the default AI tool) has two parameters: a channel-quality boost (pulling Q_C toward 1 on each active edge) and a maintenance reduction (lowering the effective μ). §II.5.

### Intent distribution P(g)

**(framework)** A probability distribution over goals, representing how the population's wanting is distributed across its active objectives. Narrow P(g) concentrates on few goals (tree-favourable regime); broad P(g) activates many goals simultaneously (graph-favourable regime). §II.5; §II.6. §II.16 shows that the quantity that decides between the two is the detour of demand off the tree, for which breadth is a proxy. P(g) covers the goals that are known when a structure is chosen; §II.6 adds the share of work on goals that are not yet known (see [Known work and new work](#known-work-and-new-work)).

### Pair-importance weights w_{ij}^(g)

**(framework)** Scalars indicating how much goal *g* depends on alignment between humans *i* and *j*. Drawn from a symmetric Dirichlet distribution, rescaled by the pair count so each pair's expected weight is 1. §II.5.

### <a id="calibration-parameters"></a>Calibration parameters μ, ν, γ

**(framework)** μ is the per-edge maintenance cost per unit time — the cost of sustaining one active conversation. ν is the weight on the quantum-diversity term. γ is the decoherence sensitivity — the cost of losing one unit of coherence (von Neumann entropy) per unit time. Together with the pair-weight scale, they bring the Hamiltonian terms into comparable magnitude. The qualitative phase structure is robust across calibrations; the specific phase boundary location is not. Default values: μ = 0.3, ν = 0.01. γ appears only in the Lagrangian formulation of §II.5 — the implemented Hamiltonian replaces the entropy term with the two measurement observables, so γ carries no default in the reference implementation. §II.5; §II.8.

### Lagrangian L(ρ, ρ̇)

**(framework)** The instantaneous cost of one moment of alignment. Defined as L(ρ, ρ̇) = ⟨τ|ρ̇|τ⟩ − μ·Tr[ρ] − γ·S(ρ), where ⟨τ|ρ̇|τ⟩ is the rate of fidelity gain toward the goal-favourable target, μ·Tr[ρ] is the maintenance cost, and γ·S(ρ) is the coherence penalty (S = von Neumann entropy). The action A[ρ(·)] = ∫L dt over a full conversation scores the net alignment value of that trajectory — accumulated alignment gain minus accumulated cost. The Hamiltonian is derived from the Lagrangian via the Legendre transform at equilibrium (ρ̇ = 0). §II.5.

### Action A[ρ(·)]

**(framework)** The integral of the Lagrangian over a conversation trajectory: A[ρ(·)] = ∫₀ᵀ L(ρ(t), ρ̇(t)) dt. (Written as A rather than the conventional S to avoid collision with von Neumann entropy S(ρ).) Positive action means the conversation produced more alignment than it cost. Negative action means the participants spent more than they built. The optimal conversation extremises the action. §II.5.

### Legendre transform

**(QI standard / classical mechanics)** The mathematical operation that converts a Lagrangian (a function of state and velocity) into a Hamiltonian (a function of state and momentum). The conjugate momentum is π = ∂L/∂ρ̇, and the Hamiltonian is H = Tr[π·ρ̇] − L. In the thesis's Lagrangian, the kinetic terms cancel identically (because L is linear in ρ̇), giving H = μ·Tr[ρ] + γ·S(ρ) — maintenance plus coherence penalty. §II.5.

---

### Capital-extension notation (§II.14)

The following terms are introduced by the working extension [§II.14, The Price of an Agreement](PART_II_CAPITAL.md). They are standard in asset pricing or quantum measurement theory unless marked as thesis-specific.

### Stochastic discount factor m_ω

**(asset pricing)** Today's value of one unit of the good delivered in outcome ω, per unit of probability. For a household with utility u and time preference β, m_ω = β·u′(c_{later,ω})/u′(c_today). The price of any payoff Z is 𝒫[Z] = Σ_ω p_ω·m_ω·Z_ω, and the price of a certain unit is D = 𝒫[1]. The safe rate over a period is 1/D − 1. §II.14 §5.

### State-price operator Π_a

**(thesis-specific)** The diagonal operator Π_a = Σ_ω m_ω·Tr(ρ⁻E_ω)·|ω⟩⟨ω| on the record of outcomes, where ρ⁻ is the state of intent just before the decision under terms a and {E_ω} are the effects of the joint measurement. The price of a recorded payoff Ẑ is Tr(Π_a·Ẑ). It carries the whole dependence of prices on intent: two descriptions of intent with the same outcome probabilities give the same Π_a and therefore the same prices. §II.14 §7, §4A.

### Opportunity price λ_j / capacity value ψ

**(mathematical programming)** The multiplier on a resource constraint: the present value of the agreements that one more unit of resource j would have made feasible. ψ is its value at the current balances; λ_j is its average along the path of a finite commitment (the Aumann–Shapley allocation), so that the cost of locking x is T·Σ_j x_j·λ_j. Units: present dollars per dollar-year. A funder's required return on a fully performing claim satisfies 1 + r_j·T = (1 + r_0·T)(1 + λ_j·T). §II.14 §5C, §6, §10.

### Tranche loss operator

**(structured finance)** For a residual loss L̂ and a layer that absorbs losses between an attachment point a and a detachment point d, ℓ̂_{[a,d]} = (L̂ − a·I)₊ − (L̂ − d·I)₊. The operators of consecutive layers telescope to L̂, so no dollar of loss is dropped or counted twice. §II.14 §9.

### Instrument (quantum instrument) / Lüders update

**(QI standard)** A measurement described together with the state it leaves behind: a set of Kraus operators {K_o} with Σ_o K_o†K_o = I, outcome probabilities p_o = Tr(K_o ρ K_o†) and post-outcome states K_o ρ K_o†/p_o. When each K_o is a projector the update is the Lüders rule. §II.14 §3 uses a general instrument for a signature; §4A uses a two-outcome instrument K_yes = P₊ + √(1−κ)·P₋, K_no = √κ·P₋ for the commitment to one term, with sharpness κ.

### Order effect

**(decision theory)** A dependence of the distribution of answers on the sequence in which questions are asked. Non-commuting instruments produce one; so does any classical state that is updated by each answer. An order effect alone therefore does not discriminate between the two descriptions. §II.14 §4A.

### QQ equality

**(quantum cognition)** For two yes/no questions A and B asked in both orders with both answers recorded, p_AB(yes,no) + p_AB(no,yes) = p_BA(yes,no) + p_BA(no,yes). It holds for projective (sharp) measurements in any state and any dimension, with no free parameter. It also holds for published classical models in which the second answer repeats or reverses the first symmetrically (Kellen, Singmann & Batchelder 2018; Costello & Watts 2018), for sharp tests with a symmetric loss of coherence between them, and for an unbiased response error. It fails for instruments whose "yes" and "no" are not mirror images, and for classical models in which the carry-over depends on which question came first. Passing it is therefore not evidence of quantum structure. Wang, Solloway, Shiffrin & Busemeyer (2014). §II.9; §II.14 §4A, §16A; `papers/01_order_tests_methods.md`.

### Reciprocity

**(quantum cognition)** For sharp tests onto single directions, the probability of agreeing B after agreeing A equals the probability of agreeing A after agreeing B (both are |⟨a|b⟩|²). It fails when pairs differ in their frames, even if every pair is sharp, and under response error. Together with the QQ equality it supports sharp commitments in a population of similar pairs; a classical model in which the second answer agrees with the first with a fixed probability passes both. Boyer-Kassem, Duchêne & Guerci (2016) find that most survey data sets fail it. §II.14 §4A, §16A.

### Dispersion response 𝒜(d)

**(thesis-specific, after Taleb and Douady)** The second difference 𝒜(d) = ½[J(+d) + J(−d)] − J(0) of a value J in a named disturbance d. Positive values mean that a mean-preserving spread of that disturbance raises expected value. On a fixed discount curve, the value of an economy that chooses which agreements to make is convex in every payoff coefficient, so 𝒜 ≥ 0 for payoffs; for capacity limits the sign is not determined. §II.10; §II.14 §5F, §17.

### Real-rate notation (§II.15)

The following terms are introduced by the working extension [§II.15, Search, Implementation and the Real Rate](PART_II_NATURAL_RATE.md). They are standard in growth theory or asset pricing unless marked.

### Implementation x / search d / capacity K

**(growth theory)** The shares of a year's output spent on improving the technology in use (x) and on looking for a better one (d), limited by x + d ≤ K. Consumption takes the rest. When the limit binds, search displaces implementation one for one. §II.15 §1.

### Opening probability p(d) and procedure quality q

**(thesis-specific)** p(d) = q·(1 − e^(−αd)) is the chance that search d makes the better technology available next year. q is the probability that the parties' negotiation produces a new direction that can be verified, and α is the efficiency of verification. The economy uses q as a number; any procedure with the same q gives the same allocation and prices. §II.15 §§1–2.

### Premium for being open Δ

**(dynamic programming)** The difference between the normalised values of the open and legacy states. It equals the yearly advantage of the open state divided by S + βp, where S = 1 − βφ and φ is the chance that an opening survives a year. It is the only channel through which search pays. A better procedure lowers it. §II.15 §§3–4.

### Gestation lag

**(growth theory)** The time between finding a technology and being paid by it. In §II.15 it is one year: an opening found this year raises output the year after next. A real bond that matures inside the lag is repaid before the opening can raise output, which is why only the one-year yield falls. §II.15 §§6–7.

### Limiting yield y_∞

**(asset pricing)** The yield on a real bond of very long maturity. With a finite number of states it equals minus the logarithm of the largest root of the matrix of one-year state prices (Backus, Gregory & Zin 1989; Martin & Ross 2019). §II.15 §8.

### Entropy of the pricing kernel / permanent component

**(asset pricing)** For a positive random variable X, L(X) = log E[X] − E[log X]. The permanent component of the pricing kernel is the kernel rescaled by the eigenvector of the state-price matrix so that its conditional mean is one. The stationary mean of the one-year log rate less the limiting yield equals the mean entropy of the permanent component less that of the kernel (Alvarez & Jermann 2005; Backus, Chernov & Zin 2014). §II.15 §8.

### Structure notation (§II.16)

The following terms are introduced by the working extension [§II.16, When a Hierarchy Is the Right Structure](PART_II_HIERARCHY.md).

### Demand W_ij

**(framework)** The pair-importance weight of i and j averaged over goals: W_ij = Σ_g P(g) · w_ij^(g). The first measurement depends on the distribution over goals only through this table. With every goal scaled to a mean pair weight of one, total demand equals the number of pairs, and μ is the cost of a link measured against sending an average pair's coordination one step further. §II.16 §2.

### Detour and coverage

**(framework)** The detour of a tree is the demand on pairs that are not tree links, each weighted by its extra steps along the tree. A tree costs more than the complete graph by its detour less μ times the links it saves. The coverage of a tree is the share of demand that lies on its own links. A star beats the complete graph exactly when its coverage exceeds 1 − μ(N − 2)/N. §II.16 §3.

### Leader goal

**(framework)** A goal that needs one person aligned with each of the others. With one such goal per person, the cheapest tree is the star on the most likely leader, and it beats the complete graph when that goal has probability above 1 − μ(N − 1)/N. §II.16 §4.

### Lateral link and the threshold rule

**(network design)** A link that is not a reporting line. Every cheapest structure links every pair whose demand exceeds μ, and no structure costs less than Σ min(W_ij + μ, 2·W_ij). §II.16 §7.

### Cut tree

**(combinatorial optimisation)** A tree on the people in which the smallest link weight on the path between two of them equals the smallest total demand that must be cut to separate them (Gomory & Hu). It is the tree that minimises demand times path length when all links have the same length (Hu 1974). §II.16 §3.

### Known work and new work

**(framework)** Known work is work on goals that exist when a structure is chosen. Each such goal names the pairs it needs, and its cost is demand times path length, the first measurement. New work is work on goals that do not exist yet. A structure cannot be fitted to them, and their cost is the part of an agreement that two people cannot form through the links they have, the second measurement. The distinction is close to that between exploitation and exploration in the study of organisations (March 1991). §II.6; §II.16 §8A.

### Share of new work (λ) and the forming gap

**(framework)** λ is the share of a population's work that is new. The forming gap G is what a hierarchy fails to form of the new work, less what the complete network fails to form. A hierarchy whose known work has detour D saves L links against the complete network, and the two cost the same at λ* = (μL − D)/(G − D). When D < μL < G the hierarchy is cheaper while λ is below λ*. When G < μL < D it is cheaper while λ is above λ*. §II.16 §8A.

### Reporting line and peer link

**(framework)** The two kinds of link in a structure. A reporting line is lowered in quality by [frame pressure](#frame-pressure). A peer link is not. In the reference implementation both cost the same to keep, so a reporting line is never the better link, and a hierarchy's only saving is that it has few links. §II.8.1; §II.16 §8A.

---

*End of glossary.*
