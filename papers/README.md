# Papers and reviews drawn from the thesis

*December 2026. Working drafts. Everything numerical here is simulated; there is no field data.*

| File | What it is | Status |
|---|---|---|
| [01_order_tests_methods.md](01_order_tests_methods.md) | Methods paper: what tests on the order of settled terms can and cannot show | Complete draft; all results simulated or proved |
| [02_settlement_order_experiment.md](02_settlement_order_experiment.md) | Design and analysis plan for a negotiation experiment, with sample sizes | Draft awaiting final sample plan and ethics approval |
| [03_funding_protocol_white_paper.md](03_funding_protocol_white_paper.md) | What a first-loss stake costs in receivable funding, and what removes the cost | Complete draft; synthetic parameters |
| [04_novelty_review.md](04_novelty_review.md) | Revised review of what is new, what is not, and what could be published | Complete |
| [05_proposed_core_patches.md](05_proposed_core_patches.md) | Eight patches to Part II and the original simulator, with what was applied | Applied to Part II and the simulator on 14 December 2026 |
| [06_natural_rate_assessment.md](06_natural_rate_assessment.md) | Which results of the working paper on innovation and the natural rate could be published, and what a referee would ask | Complete |
| [financing/](financing/README.md) | *Financing the alignment economy*, the consolidated edition of Parts IV–VI as received: PDF, LaTeX source and figures | Converted into [Parts IV–VI](../PARTS_IV_VI.md) of the thesis; printed figures recomputed in Rust |

The literature survey behind the review is in [`../reports/Thesis novelty and prior work.md`](../reports/Thesis%20novelty%20and%20prior%20work.md). The working notes it was written from quote the surveyed papers at length and are not part of this repository.

The working paper assessed in 06 is kept in [`natural_rate/`](natural_rate/) as received. A revised draft, version 1.1, sits beside it as [`Innovation-and-the-Real-Rate.tex`](natural_rate/Innovation-and-the-Real-Rate.tex), with [revision notes](natural_rate/REVISION-NOTES.md). It applies the eight edits listed in 06 and was compiled with Tectonic. Its check and extension form [§II.15](../PART_II_NATURAL_RATE.md). The literature survey behind 06 is in [`../reports/Innovation search and real interest rates.md`](../reports/Innovation%20search%20and%20real%20interest%20rates.md). That survey was written from a description of the paper's results and before the numerical extensions, so 06 corrects it on one point.

## Reproducing the numbers

All programs are in the crate `crates/yfm-papers` of the Rust simulation repository. Each writes a Markdown and a JSON file under `results/papers/`.

```bash
cargo run --release -p yfm-papers --bin papers_core          # closed form of the tree-versus-graph comparison
cargo run --release -p yfm-papers --bin papers_order_tests   # two-question tests in eleven worlds
cargo run --release -p yfm-papers --bin papers_coherence     # three-term test: size and power (about 45 minutes on 8 cores)
cargo run --release -p yfm-papers --bin papers_rivals        # classical two-state rivals of the coherent model
cargo run --release -p yfm-papers --bin papers_calibration -- results/papers 200 59 160
cargo run --release -p yfm-papers --bin papers_calibration -- results/papers/size_800 800 59 160
cargo run --release -p yfm-papers --bin papers_calibration -- results/papers/size_1600 1600 59 160
cargo run --release -p yfm-papers --bin papers_protocol      # cost of the stake
cargo run --release -p yfm-papers --bin papers_synth -- data.csv pilot 400
cargo run --release -p yfm-papers --bin papers_analyze -- data.csv out/
cargo test --release -p yfm-papers
```

The seed is 20260411 throughout.

The numbers in 06 and in §II.15 come from the crate `crates/yfm-natrate`, which writes to `results/natrate/`:

```bash
cargo run --release -p yfm-natrate --bin natrate_replicate   # every number the working paper prints or stores
cargo run --release -p yfm-natrate --bin natrate_extend      # the three-part split, timing, the curve, the experiment
cargo run --release -p yfm-natrate --bin natrate_tables -- ../yieldfabric-thesis/papers/natural_rate/tables   # tables and numbers read by version 1.1 of the paper
cargo test --release -p yfm-natrate
```

Its simulation seed is 20261214.

The model in which goals decide which pairs of people must be aligned, listed in section 5 of 04, is [§II.16](../PART_II_HIERARCHY.md). Its numbers come from the crate `crates/yfm-breadth`, which writes to `results/breadth/`:

```bash
cargo run --release -p yfm-breadth --bin breadth   # every table of §II.16 (two to three minutes on a shared 8-core machine)
cargo test --release -p yfm-breadth
```

Its seed is 20260411.

The figures printed in Parts IV–VI come from the crate `crates/yfm-finance`, which writes to `results/finance/`:

```bash
cargo run --release -p yfm-finance --bin finance             # 326 comparisons with the text of Parts IV–VI; about two seconds
cargo test --release -p yfm-finance
```
