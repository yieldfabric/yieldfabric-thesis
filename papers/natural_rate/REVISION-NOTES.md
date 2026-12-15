# Revision notes: version 1.1 of the working paper

*14 December 2026. Covers [`Innovation-and-the-Real-Rate.tex`](Innovation-and-the-Real-Rate.tex), a revision of the working paper received as [`Innovation-and-the-Natural-Rate.tex`](Innovation-and-the-Natural-Rate.tex) ([PDF](Innovation-and-the-Natural-Rate.pdf)).*

Version 1.1 applies the eight edits listed in §6 of [`../06_natural_rate_assessment.md`](../06_natural_rate_assessment.md). The source and PDF of version 1.0 are kept as received.

The revised source builds with Tectonic 0.17.0 and Latin Modern. See [Building](#building) and [What was checked](#what-was-checked).

## Files

| File | What it is |
|---|---|
| `Innovation-and-the-Real-Rate.tex` | Version 1.1. |
| `tables/numbers.tex` | 69 numbers used in the new prose, as LaTeX macros. |
| `tables/*.tex` (8 files) | The eight new tables. |
| `figures/*.pdf` (5 files) | The figures of version 1.0, byte for byte. |
| `Innovation-and-the-Natural-Rate.tex`, `.pdf` | Version 1.0, as received. |

Everything in `tables/` is written by the Rust program `natrate_tables`. Do not edit those files. Rerun the program instead:

```bash
cd yieldfabric-thesis-sim-rust
cargo run --release -p yfm-natrate --bin natrate_replicate
cargo run --release -p yfm-natrate --bin natrate_tables -- ../yieldfabric-thesis/papers/natural_rate/tables
```

The program stops with an error if a numerical assertion in the table generator fails, for example that the legacy rate never rises when the limit binds in both states.

## Building

```bash
cd yieldfabric-thesis/papers/natural_rate
xelatex Innovation-and-the-Real-Rate.tex
xelatex Innovation-and-the-Real-Rate.tex
```

LuaLaTeX also works. pdfLaTeX does not, because the source loads `fontspec` and `unicode-math`, as version 1.0 did. The only change to the build is the figure path: version 1.0 read `../figures/`, version 1.1 reads `figures/` beside the source.

## The eight edits

**1. A real rate, not a natural rate.** The title is now *Innovation, Economic Alignment and the Endogenous Real Rate of Interest*, and the running head follows. The note under the abstract and the paragraph on Reis (2025) say that the model has no nominal rigidity, so it has no gap between an actual and a natural rate and no counterpart to the medium-run natural rate of Holston, Laubach and Williams (2017). The symbols $r_i^n$, $r_0^n$ and $r_1^n$ lose their superscript in eight places. In the funding section a clause says that $r_j$ indexes a layer and not a state.

**2. Proposition 6 as the displacement channel.** The proposition is restated: with a binding limit in both states the consumption shares are equal, and the negotiation probability moves the legacy one-year rate only through the implementation that search displaces. A new subsection, *An exact split of the change in the legacy rate*, writes the change in the log rate as the sum of three parts (displaced implementation, the consumption share, the opening probability). Table 2 gains a row for the legacy two-year yield. Table 4a applies the split at five capacities and in three other economies. Table 5a gives the change in yield at selected maturities and in the limit from each starting state. The abstract, the statement of the contribution and the conclusion are changed to match.

**3. Table 6 by regime.** Table 6a sorts the 1,052 pairs with search by which limit binds. It separates the 14 pairs where legacy capacity changes status from the 621 where it stays slack. Table 6b gives the shortest maturity at which the legacy yield rises. The paper's own Table 6 is unchanged.

**4. The timing assumption.** Assumption 1 (gestation lag) is stated after the technology equation. A new subsection, *If a design pays within the year*, solves the variant without the lag. Table 6c gives the benchmark under both timings and Table 6d the counts over the grid.

**5. Classifying first is not classifying.** A paragraph and equation after the order formula show that the second procedure equals a negotiation with no classification, for every retention. The order comparison is described as the effect of one classification. Table 7 gains a row for no classification.

**6. Credits.** A new subsection, *Results taken from earlier work*, credits the threshold (Manso 2011; Barlevy 2004), the limiting yield (Backus, Gregory and Zin 1989; Hansen 2012; Martin and Ross 2019), the term gap (Backus, Chernov and Zin 2014; Alvarez and Jermann 2005; Friedland and Karlin 1975), the matched control (Benigno, Foerster, Otrok and Rebucci 2020) and the classical realisation (Tull and Ozawa 2026). The same credits are repeated where each result is derived. Twelve entries are added to the reference list.

**7. The experiment.** The section on restrictions is retitled *One equality and one range*. The four cells are written with three free numbers, the second restriction becomes a range, and a paragraph says that a mixture account satisfies both. New subsections add *A third arm* and *How many teams*, with Table 8 (teams per cell by retention) and Table 9 (teams for the third arm).

**8. Lagrangian.** The section *The economic Hamiltonian* is now *The one-step Lagrangian*, with the symbol $\mathcal L_i$. The text says that the only Hamiltonian in the paper is the Hermitian generator of the instrument.

Also added: a paragraph on the Rust implementation in the replication guide, and a list of changes before the research status.

## Decisions you may want to reverse

- **Table numbers.** New tables carry a letter (4a, 5a, 6a to 6d), and the two at the end are 8 and 9. This keeps the numbers of Tables 1 to 7 as in version 1.0, which §II.15 and the replication program cite. Captions are numbered by hand in this source, so renumbering means editing each `\capn` and each mention.
- **The labels $AB$ and $BA$ are kept.** The text now says how to read them. Renaming them throughout would touch every table and figure.
- **Version 1.0 is named in the text.** Two sentences say what version 1.0 called the rate and the Lagrangian. Delete them if the paper should not refer to its own history.
- **Section numbers are unchanged.** All new material sits in subsections.
- **The date in the footer** is still 14 December 2026.

## What was checked

The source checks cover the following items.

- braces, environments and the table wrapper balance, and every paragraph has an even number of `$`;
- every `\ref` and `\eqref` has a label, and no label is defined twice;
- every generated number that is used is defined, every one defined is used, and `numbers.tex` is read in the preamble;
- every file named by `\input` and every figure exists;
- every table row has as many cells as its table has columns;
- every table and figure named in the text has a caption, and no caption number repeats;
- the only control sequences new to this version are `\Theta`, `\kappa` and `\delta`;
- no new non-ASCII character, and no `%` inside a link;
- no `r_i^n`, `sec:ham` or `\mathcal H_i` remains. "Natural rate" remains only in the sentences that explain the change and in one reference title. "Hamiltonian" remains only for the generator of the instrument and in the sentence that corrects version 1.0.

The Rust replication agrees on 221 of 221 comparisons. The eight regenerated tables and the macro file match the thesis copies byte for byte. The revised paper compiled with Tectonic. The layout check covered selected pages including Tables 4a and 6a–6d.

## What was not checked

- **The figures.** They were copied unchanged. Figure 2 was drawn for version 1.0 and does not show Assumption 1.
- **The paper's Python package.** It was not run, as before. It does not produce the new tables, and the timing variant exists only in the Rust crate.
- **Sources.** Backus, Gregory and Zin (1989) is cited as credited by Hansen (2012), and Friedland and Karlin (1975) from later papers that restate it. Neither was read directly. Backus, Chernov and Zin (2014) and Hansen (2012) were read in working-paper versions and Manso (2011) in the copy on its author's page. The reference entries say so.
