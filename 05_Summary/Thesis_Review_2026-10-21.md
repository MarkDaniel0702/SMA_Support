# Review of the Oct 21 11PM thesis update: sources, issues, file sorting

Reviewed: `Slime Mould Algorithm (SMA) Oct 21 11PM Thesis Paper.md` and the `.docx` it was converted from. All line numbers (`L###`) refer to the `.md`. I did not edit the thesis.

**How this was checked, and what was not.**
- I read the whole thesis text (front matter through References), looked at all embedded figures that carry content (Fig 1.x "Existing Algorithm", 2.1, 3.1, 3.2, 3.3, 3.4), opened the `.docx` for comments and tracked changes, recomputed the arithmetic in the tables, and cross-checked in-text citations against the reference list.
- Source phrases and page numbers in Part 2 come from `07_ESMA_Revision/ESMA_Top3_Comparisons.md` and `00_Reports/Thesis_Claim_Check.csv`, which earlier work verified against the PDFs. I did **not** re-open the PDFs. I re-confirmed three of them by searching `02_Master/SMA_Master_Merged.md`: the phrases "quasi-uniform", "equally spaced", "dampen" and "noise-dominated" occur nowhere in the collection, and the SMA description there tests `rand < z` first.
- About 20 sources the thesis cites have **no PDF in the collection**, so claims about them could not be checked: Kapur 1985, Abualigah 2023, Chen H. 2022, Chen X. 2022, Hosny 2022, Kang 2021, Ma & Hu 2024, Wei 2024, Dong 2024, Gupta & Deep 2019, Çelik 2023, Boztuna 2024, Kanuri 2022, Ren 2022, Tanabe 2013, Kazimipour 2014, Hussain 2019, Yang 2021, Rechenberg 1973, Arbeláez 2011.
- No earlier copy of the thesis is in the repo (it is untracked in git). "What changed" is therefore inferred from the old numbers quoted in `05_Summary/SMA_Thesis_Connection_Summary.md` and `07_ESMA_Revision/*`, not from a diff.

---

## 1. What changed in this update

**Design wording now matches the final pseudocode** (`ESMA_Pseudocode_Changes Oct 19 10PM`). Figure 3.1 also matches it (equal probability 1/k, `≥` acceptance, success-rate rule `exp((ps−0.2)/0.8)`, one kick, P = 20).
- Objective 1: "fitness-weighted" is gone. It is now one leader per agent, drawn with equal probability from the top-5.
- Objective 2: now LHS **plus ordered thresholds plus equal-fitness acceptance**. SOP 2 now mentions the ordering and the flat-region problem.
- Objective 3: the CR/PD rule is replaced by the success-rate rule with early stopping and one kick.

**Chapter 4 is new.** Tables 4.1–4.14 now hold:
- the 300-image DENTEX comparison;
- the ablations per objective;
- the k-sensitivity table;
- the BSDS500 generalisation against BWSMA, SMA-MLS, AGSMA and QCMSMA;
- the supplementary Random Forest and YOLO results.

Headline numbers moved from the old version (entropy +0.0030, 97.3% of images, 18.0 vs 31.7 ms, 43.2 vs 100 iterations, PSNR p = 0.4134) to the current ones:

| Metric | Old | Now (Table 4.1) |
|---|---|---|
| Entropy gain | +0.0030 | +0.0031 |
| Images better | 97.3% | 98.3% |
| Runtime | 18.0 vs 31.7 ms | 34.8 vs 39.3 ms |
| Iterations | 43.2 vs 100 | 83.6 vs 100 |
| PSNR p-value | 0.4134 | 0.769 |

The old design is kept as the **ESMA-RC** variant.

**Other changes.**
- New Section 3.5 (exact Kapur optimum by dynamic programming), Parameter Selection and Table 3.3, and a third evaluation phase on BSDS500.
- Chapter 2 now cites sources that were previously uncited: Lai 2026 (MDHSMA), Wang 2024 (LHS-WOA), Li Q. 2021, Duan 2025, Tang 2021, Lu 2020, Han 2026, Wang 2023 (WLS), Yin 2022, Li T. 2025.
- The Chapter 5 conclusion and recommendations were rewritten, and Section 1.5 scope was extended.

**Fixed since the last claim check** (`Thesis_Claim_Check.csv`):
- k = 5 is now attributed to Wang 2023 (WLS) instead of Kaveh/Xiong.
- The Xiong "fixed z structurally insufficient" line and the DOH "no panoramic equipment" line are gone.
- The invented page numbers p. 66 and p. 128 are gone.
- Reference-list titles and authors were corrected for Bei, Zhang, Lin, Conteh, Kaveh, Xiong, Agushaka, Oliveros, Abdel-Basset, Wang WLS and the Mao first author.

---

## 2. Connection table: thesis claim → supporting paper

Tags: **cited** = the thesis cites the paper; **NOT cited** = in `01_Deduplicated` but absent from the thesis. Page = physical PDF page. "Verified earlier" = checked in `ESMA_Top3_Comparisons.md` or `Thesis_Claim_Check.csv`.

| Thesis location | Claim | Supporting paper | Phrase / page | How it connects |
|---|---|---|---|---|
| §1.2(1) SOP 1; §3.2.1 Obj 1 | SMA's single best leader causes premature convergence | Bei et al. 2024 (D36), cited | p.6: "the probability of other individuals to abandon the current optimal solution for global search is very small, and it is simple to fall into the local optimal value and cannot jump out." | Nearly all agents stay with the current best. The thesis adds "making escape practically impossible without external modification", which is not in the source. |
| §1.2(1) | Same | Conteh & Du 2025 (D20), cited | p.6: "SMA often uses the best solution of the previous iteration, and as such, population diversity decreases, leading to early convergence." | States the cause SOP 1 names. This is the sentence that leaked into the text as a stray comment (see Issue 28). |
| §1.2(1) | Same | Xiong et al. 2024 (D06), cited | p.9: "the entire population exhibits a tendency to converge towards the best slime mould individual Xb" | Same single reference point. |
| §1.2(1) | Same | Kaveh et al. 2022 (D27), cited | Abstract: classical SMA "often converges prematurely to non-optimal solutions, especially for large-scale optimization problems" (verified earlier) | Supports the outcome. Kaveh blames SMA's random-position rule, not a missing redirect mechanism. |
| §1.3(1), §3.2.1, Table 2.2 | One leader drawn at random from a top group | Bei 2024 (D36), cited | p.6: "Xh is a randomly selected individual among the top 20 % of individuals (excluding the optimal individual Xbest) after sorting by fitness value" | Same idea inside SMA. Bei's group is 20% of the population and excludes the best. |
| same | Pool of five candidates, one chosen at random | Yin et al. 2022 (D10), cited | p.4: "There are five candidate solutions in the equilibrium pool. Four are the best candidate solutions found so far, and another is the average concentration…"; p.5: random selection | An SMA hybrid with a five-member pool. The pool holds best-so-far solutions plus a mean, not the current top-5. |
| same | **Equal probability** among candidates | Faramarzi et al. 2020 (D49), **NOT cited** | p.7: "Each particle in each iteration updates its concentration with random selection among candidates chosen with the same probability." | The closest statement of the 1/k rule. D49 is a journal pre-proof, so check pages against the published version. |
| §3.4.2, Table 3.3 | k = 5 | Wang et al. 2023 WLS (D39), cited | p.3: "the value of K is taken as 5 following the 1/5 success rule" (the thesis already quotes this) | Source of the leader-set size. WLS weights leaders by rank, which the thesis no longer does. |
| §1.2(2) SOP 2 | Random uniform init leaves coverage gaps | Conteh & Du (D20), cited | p.7: "…only depends on the random uniform numbers that do not cover the search space entirely, which leads to poor convergence performance and low diversity" | Supports the **problem**. D20's own fix is a logistic chaotic map, **not** a quasi-uniform strategy (Issue 6). |
| same | Same | Duan 2025 (D31), cited | p.4: "the utilization of random initialization in SMA may lead to uneven population distribution, reduced diversity, and low population quality…" | Same problem, stated for SMA. |
| §3.2.1 Obj 2 | LHS covers the space better than random | Li, Bai & Gao 2021 (D24), cited | p.4: "…the Latin hypercube sampling method has a higher spatial coverage rate…" | General evidence for the choice of LHS. |
| §2.2.2, Table 2.2 | LHS inside an SMA variant | Lai 2026 (D02, p.7) and Wang 2024 (D25, p.1–2), cited | Verified earlier | D02 is a chaotic, mirrored LHS with a DE hybrid. D25 is LHS on WOA with Kapur on X-rays. |
| §3.2.1, §4.2.2 | **Accept moves of equal fitness (≥)** | Jansen & Wegener 2001 (D45), **NOT cited** | p.2: "accepts a child if its fitness is at least as large (in the case of maximization) as the fitness of its parent" | Theory for the ≥ rule on plateaus. Currently the thesis justifies it only by its own tuning. |
| §3.2.1 | **Sort thresholds ascending** | Hu et al. 2024 (D44), **NOT cited** | p.7: "The dimensions of the population are sorted in ascending order before executing the objective function" | A thresholding paper that sorts the same way, so the ordering itself is not new. |
| §1.2(3) SOP 3 | Fixed z is unsuitable | Deng & Liu 2023 (D08), cited | p.4: "…the optimization process of SMA is nonlinear and highly complex, so the fixed value strategy is not suitable for the actual situation." | Supports SOP 3. |
| §1.2(3) | Fixed exploration–exploitation balance is a main weakness | Conteh & Du (D20), cited | p.7: "One of the SMAs' most deficient features is the overreliance on fixed exploration and exploitation balance" | Same. |
| §3.2.1 Obj 3 | **One-fifth success rule** | Doerr et al. 2019 (D42), **NOT cited**. The thesis cites Rechenberg 1973 (no PDF) | p.1: "The one-fifth success rule is one of the best-known and most widely accepted techniques to control the parameters of evolutionary algorithms." | Modern backing for the rule. |
| §3.2.1 Obj 3 | Exponential update `a·exp((ps−0.2)/0.8)` | Watanabe et al. 2023 (D48), **NOT cited** | p.4: "Based on the 1/5-success rule [17], the (1+1)-CMA-ES with margin updates the step-size as…" (Eq. 29) | With d_σ = 1 and p_target = 0.2 this is the same formula. |
| §3.2.1 Obj 3 | One "kick" before stopping | Auger & Hansen 2005 (D41), **NOT cited** | p.1: "By increasing the population size the search characteristic becomes more global after each restart." | Nearest precedent for a restart that widens the search. |
| §2.2.2, Table 2.2 | Closed-loop control from feedback | Lu et al. 2020 (D03), cited | Quoted in the thesis; p.2: feedback that "can reflect the diversity and convergence of the population" | Principle of runtime feedback control. |
| §2.2.2, §3.4.1 | Parameter-control taxonomy (deterministic / adaptive) | Zhang & Sanderson 2009 (JADE, D29), cited | p.1: "…no fixed control parameter setting suitable for various problems or even at different optimization stages of a single problem." | Supports "adapt the parameter". The taxonomy itself is Eiben et al. 1999 (D43, **NOT cited**), see Issue 24. |
| Table 2.1 | Ablation precedent | Deng & Liu (D08), cited | Tables 9–10, p.10 | Numbers match exactly (verified earlier). |
| Table 2.3 | SMA-MLS results | Bei (D36), cited | Table 17, p.20–21 | Numbers match (verified earlier). The commentary does not (Issue 11). |
| §2.1.1 | 73% caries, 85.2% at age 5 | DOH 2018 (D32), cited | pp.27, 110, 112 (verified earlier) | Supported. The "44 / 29 million" totals are not in the PDF. |
| §2.1.1 | 703 toddlers, 29.2% prevalence | Oliveros-Villarico 2024 (D34), cited | p.1 abstract | Supported. "Doubling" and "no radiographic follow-up" are not. |
| §2.2.1 | Local deep-learning dental studies | Mao 2021 (D14), Mao 2025 (D12), cited | p.1 / pp.1, 3 | Content supported. The data are Taiwanese, see Issue 21. |
| Table 2.2 and others | Evidence cited that has **no PDF in the collection** | Dong 2024, Kapur 1985, Wei 2024, Hosny 2022, Kang 2021, Ma & Hu 2024, Çelik 2023, Boztuna 2024, Kanuri 2022, Chen X. 2022, Abualigah 2023… | n/a | Cannot be checked from the repo. Add the PDFs. |
| §1.6, Table 2.5 | Dice, IoU | none | n/a | No source in the collection (Issue 14). |
| §3.5, §3.4.2 | Exact optimum by dynamic programming, hit rate, optimality gap | none | n/a | No source in the collection. This is the thesis's own method, so say so. |

**Cited-but-weak connections**: Issues 6, 7, 8, 9, 11 and 16.

**In the collection but not used by the thesis**: D04 (Aine), D07 (Sun), D13 (Zhou), D15 (Hussain 2017, a different paper from the Hussain 2019 that is cited), D16 (Bangyal), D33 (PSO), D38 (Cheng), D40–D49 (the panel papers, except those listed above as useful), and D21 (GWO), which is in the reference list but never cited.

---

## 3. Issues found

Severity: **High** = factually contradicted by the documents, or likely to be challenged at the oral defense. **Med** = inconsistency or unsupported detail. **Low** = typo or formatting. "Confirmed" means I can show it from the documents. "Please verify" means it rests on a PDF I did not re-open, on a PDF that is not in the collection, or on an interpretation.

| # | Sev | Location | Issue | Suggested check |
|---|---|---|---|---|
| 1 | High | Table 4.11, L1094–1101; Ch. 5 L1169 | **Friedman ranks cannot be right for six algorithms.** They run up to 6.49 and sum to 25.24; six algorithms must sum to 21.0 and cap at 6. Tables 4.8, 4.9 and 4.10 do sum correctly (28.0, 36.0, 21.0). Confirmed arithmetic. | Re-run the ranking. The ranks may have been computed over more configurations than the six shown. Fix the table or state the set. The text "best Friedman rank (1.74)" depends on it. |
| 2 | High | §3.4.2 Parameter Selection, L854; Table 3.3, L860–870 | **Contradictory tuning data.** It says a 40-image DENTEX subset "drawn from the 300 images used for the comparative results" was used for tuning (with N = 30, T = 50). The same paragraph says components were selected on scikit-image images and "neither BSDS500 nor DENTEX" were used. Table 3.3 says only "tuning images". Table 3.3 also says early stopping "matched the accuracy of the full 100 iterations on the tuning images", but tuning ran at T = 50. The "24% fewer evaluations" figure equals the BSDS500 result in Table 4.10, not a tuning result. | State exactly which images tuned which parameters. If any of the 300 evaluation images were used for tuning, say so (leakage). Please verify the 24% source. |
| 3 | High | §3.4.1, L735–741 vs Figure under "Existing Algorithm" (§1.1, L201) | **Standard SMA update is described two ways.** Text nests the random re-initialisation inside `r ≥ p` (`r ≥ p and rand < z`). The figure and the SMA description in the collection test `rand < z` **first**, independent of r. | Check Li et al. 2020, Eq. 2.7. Make text, equations and figure agree. |
| 4 | High | §2.1.2, L365 (European Commission 2012) | **Wrong source for the claim.** RP172 is the SEDENTEXCT guideline on **cone-beam CT**. The thesis cites it as defining standards for panoramic radiography and for OPG being hard to analyse automatically. The thesis itself excludes CBCT (L264, L276). Reference title in L1221 confirms CBCT. Carried over from the earlier check (not found in PDF). | Replace with a panoramic-imaging source, or drop the sentence. |
| 5 | High | §2.1.2, L367 (Abdel-Basset 2020) | **Unsupported attribution.** "SMA's weight mechanism … dampens the influence of agents near noise-dominated histogram peaks while amplifying … tissue-boundary entropy peaks". Nothing like it is in the PDF (the phrases do not occur anywhere in the collection). What the paper shows is that standard SMA beat LSHADE, WOA, FFA, HHA and SSA, and the hybrid beat SMA. | Delete or rewrite as the thesis's own interpretation. |
| 6 | High | §2.2.2 L403; §2.3 L450; Fig 2.1 vs Table 4.9 L1066 | **iSMA's initialisation is described three ways.** Text says Conteh & Du use a "quasi-uniform strategy … equally spaced intervals". Table 4.9 labels iSMA "Logistic map". The PDF uses a chaotic (logistic) initialisation and contains no "quasi-uniform / equally spaced" wording. The thesis therefore cites D20 as grounding for the quasi-uniform technique, which it does not support. | Rewrite L403 and the cluster description at L450. Keep D20 as support for the problem only. |
| 7 | High | §2.3, L460 vs Table 2.3 note L532 and §2.2.2 | **Novelty claim contradicts the thesis's own review.** L460 claims "a clear and unoccupied research position: a unified … enhancement of all three core SMA components". L532 says SMA-MLS is "enhanced along the same three structural axes proposed in this study". §2.2.2 also describes BWSMA (leader + parameter), MDHSMA (LHS init + stagnation handling) and SMA-MLS (structured init + leader + adaptive mutation). | Narrow the claim (for example: "unified, within SMA's own update equation, with a success-rate rule, applied to dental OPG thresholding"). The earlier summary (Section 10) already advised this. |
| 8 | High | Title; §1.1, §1.2, §3.2.2 ("clinically meaningful", "Dental abnormalities … are thereby delineated") vs Chapter 4 | **Claims go beyond what was measured.** No result compares segments with DENTEX abnormality masks. The measures are Kapur entropy and hit rate (optimiser quality), PSNR/SSIM (fidelity to the original), runtime. PSNR is not significant (p = 0.769) and SSIM gain is +0.0015. The RF/YOLO part (modest) uses a different pipeline. | Reword the objective/title language to "multilevel-thresholding optimisation on OPG images", or add an abnormality-level evaluation. |
| 9 | Med | §2.1.2 L361 (Kapur "widely adopted … Jiang 2023; Lin 2021; Abdel-Basset 2020") | Jiang et al. use **symmetric cross-entropy**, Lin et al. use **minimum cross-entropy** (verified earlier). They are not Kapur-based. | Remove them from this citation or reword. |
| 10 | Med | §2.2 L405 (AGSMA) and L432 (PSMADE) | AGSMA: "28 benchmark functions and four engineering problems"; the PDF reports 13 standard + 10 CEC2021 functions and eight engineering problems. PSMADE: "23 classical … and CEC 2017"; the PDF uses CEC 2014 plus four engineering problems. Carried over from the earlier check. | Correct to the PDF values. |
| 11 | Med | Table 2.3 note, L532, and L526–530 | "The chi-squared statistic increases as threshold level rises". The table's own values go 28.62 (TH 14) → 23.86 (TH 18). Also "same three structural axes": SMA-MLS keeps z fixed and adds self-phagocytosis, and its initialisation is chaotic not LHS (verified earlier). Confirmed from the table. | Say "up to TH = 14". Drop or qualify "same three axes". |
| 12 | Med | Table 2.2 rows for QCMSMA (SOP 3), HKTSMA (SOP 1, SOP 3), L493, L509–510 | "dynamic b parameter … confirms fixed schedule inadequate": the PDF fixes b = 0.01 and does not say that. HKTSMA never states single-best guidance is a "root cause" and uses an iteration-based schedule for vb/vc (verified earlier). | Reword as the thesis's interpretation. |
| 13 | Med | §3.4.1 L795 | **SSIM constants wrong.** "C₁ = 6.50² and C₂ = 58.52²". The standard values are C₁ = (0.01·255)² = 6.5025 and C₂ = (0.03·255)² = 58.5225; the text squares them again. Confirmed arithmetic. | Write C₁ = 6.5025, C₂ = 58.5225. |
| 14 | Med | §1.6 L282, L298; Table 2.5 L552–553, L560–561; §3.1; Ch. 4 | **Dice/IoU defined as used in "the comparative analysis of this study" but Chapter 4 never reports them.** They appear only in Table 2.5. No source in the collection for them. Also "primary metric" is SSIM in §1.6 (L330), PSNR in §3.4.1 (L787), and hit rate/entropy in Ch. 4. | Remove the Dice/IoU definitions or add the results. Pick one "primary" metric. |
| 15 | Med | Table 2.5 and L565 | Table 2.5 comes from "six independent test conditions" that are not described anywhere in Chapter 3. WOA is first overall and SMA last (the text admits this). "WOA's advantage comes from a single-attractor mechanism structurally ill-suited to multi-boundary detection" has no citation or evidence. PSO/GWO/WOA originals (Kennedy 1995, Mirjalili 2014) are not cited here. | Describe the six conditions or move the table to the results. Cite or drop the mechanism claim. |
| 16 | Med | §2.1.1 L352–353 | "44 million … 29 million" (DOH 2018) is not in the PDF (verified earlier). "Rates doubling between ages one and two" is background in Oliveros's paper, not its finding. "Most affected children received no radiographic or clinical follow-up" is not in the paper. | Remove or source differently. |
| 17 | Med | §3.1 L579 | The choice of PSNR/SSIM and Friedman is said to come from "Tables 2.1 and 2.2". Those tables are the AGSMA ablation and the evidence map; Table 2.5 and 2.3 are the relevant ones. | Fix the cross-reference. |
| 18 | Med | L715 ("pytest … described in Section 3.5"), L900, Ch. 5 L1183 | Section 3.5 is the exact-DP solver. There is no testing section, yet Chapter 5 recommends "automated unit testing" as if it had been done. Chapter 4 intro also says "implementation specified in Section 3.5". | Add a short testing subsection or fix the references. |
| 19 | Med | SOP 1 (L208, L743) vs Fig 3.1 | SOP 1 blames the weight **W** "calculated … relative to a single global best". ESMA still updates W unchanged; only the leader term changes. SOP 3 blames fixed z and vc, but ESMA removes those branches rather than adapting them. This is the open question 1 from `ESMA_Top3_Comparisons.md`. | Reword SOP 1/SOP 3 to match what ESMA changes, or state the W/z/vc handling explicitly. |
| 20 | Med | Obj 3 / SOP 3 vs Table 4.4 | SOP 3 says the problem is *convergence speed*. The speed gain comes from **early stopping**, and early stopping with a fixed a uses fewer iterations (69.8) than ESMA (83.6). The success-rate rule buys accuracy (+1.4 points), not speed. | Attribute speed to early stopping and accuracy to the success rule. |
| 21 | Med | §2.2.1 L387–389 | Mao 2021/2025 are called "locally affiliated … the current Philippine state of the art". The data are from a Taiwan hospital; the Philippine link is one co-author (verified earlier). "Otsu … structural overlap and low-contrast" is the thesis's wording, not the paper's. | Reword. |
| 22 | Med | §4.4, Table 4.13 L1130, L1137, L1152; Ch. 5 L1175 | The RF and YOLO components used **ESMA-RC** preprocessing, but the table says "ESMA-derived" and Chapter 5 says "ESMA". They also use N = 20, T = 40, d = 2, unlike the main runs. | Label them ESMA-RC everywhere. |
| 23 | Med | §4.1 L916 vs Table 4.5 L1003 | ESMA-RC iterations are 43.2 in §4.1 (single run, seed 42) and 41.4 in Table 4.5 (20 runs): plausible, different bases. But ESMA's 83.6 is identical in both bases (L914, L1002). Entropy gain (+0.0031) and SSIM gain (+0.0015) are statistically significant but tiny. | Please verify that Table 4.1 was not filled from the 20-run mean. Add a sentence on practical size. |
| 24 | Med | Design components with no citation: ≥ acceptance, sorted thresholds, kick, exponential 1/5 update, equal-probability pool | The papers that support them are in the repo but uncited (D40–D49; see Part 2). The thesis cites only Rechenberg 1973 and its own tuning. Taxonomy attributed to Zhang & Sanderson 2009 (L411, L423, L755); the taxonomy source is Eiben et al. 1999. | Add citations. Please verify D29 actually presents the taxonomy. |
| 25 | Med | SOP 2 vs Tables 4.3 and 4.7 | Own ablation: random init + ordering + ≥ = 93.4% vs ESMA (LHS) 93.1%, p = 0.249. LHS gives **no measurable gain**; the gain is from ordering (+1.4) and ≥ acceptance (+3.4). The thesis says this honestly (L970, L1034, L1187), but SOP 2's first claim ("random init degrades segmentation", Fig 1.2) and the Objective 2 title are not supported by it. | Reframe SOP 2 around the search-time handling, or add evidence for the init claim. |
| 26 | Med | Table 2.2 row GLF-GWO (Gupta & Deep 2019), L491 vs reference L1223 | Table describes a "Lévy-flight leader update with greedy selection". The reference is "A novel random walk grey wolf optimizer". No PDF. | Please verify the title/description pairing. |
| 27 | Med | Original SMA citation, L359 | In-text authors "Li, Chen, Liu, Wang, Liu, Heidari, and Chen (2020)"; the reference list has Li, Chen, Wang, Heidari, Mirjalili. The same paragraph says "23 benchmark functions" and "notably simple two-parameter structure"; the earlier check could not find the latter. Also HKTSMA is "Li, Y. et al., 2025" in text (L493, 501, 510) but 2024 in the reference list (L1253). | Fix the author list and year; delete or source "two-parameter". |
| 28 | Low | §1.2(1), L208 (also in the .docx) | **Stray text pasted into a sentence**: "assigns an adaptive weightnote that the SMA often uses the best solution of the previous iteration, so that population diversity decreases and the search converges early.W to each agent…" The clause appears again correctly a few lines later. | Delete the stray clause. |
| 29 | Low | Fig 3.1 image | Typo "(carly stopping)". §3.4.1 L735 "reinitalized". L655 space before commas. Table 2.5 header "WOA (Best marked)". ALL-CAPS emphasis in §3.2.1 and §3.5. | Fix. |
| 30 | Low | Fig 2.1 (image5) vs §2.3 text | The figure labels "Mostafa et al. (2022) — MLT survey" (not in the references; the text says Abualigah 2023), "DASMA" (text and reference use PSMADE), "Mao & Abu et al." (text "Mao et al."), and a "… et al. (2024) — CIWP-PSO" that reads like "Hang" where the text says Ma and Hu. | Please verify at full resolution in the .docx and redraw. |
| 31 | Low | List of Figures, L113–121 | Figure 3.3 is missing from the list. The "Existing Algorithm" figure in §1.1 has no number or caption. | Add them. |
| 32 | Low | §1.1, §1.2, §3.1, §3.2.2 | Alveolar bone loss is named as a detected abnormality; the DENTEX classes in §1.6 and §4.4 are caries, deep caries, periapical lesion and impacted tooth. | Please verify the DENTEX label set. |
| 33 | Low | References | Mirjalili et al. (2014) (GWO) is listed but never cited in the text. Mirjalili & Lewis (2016) is the WOA paper, used as a general reference for metaheuristic theory (L727). "Oliveros-Villarico, Pungchanchaikul, and Watthanasaen" omits two authors in the text. | Add the citations or remove the entry. |
| 34 | Low | Name clash | Lin et al. 2021 also call their algorithm "ESMA" (L401, L450, Table 2.2 L489). | Call Lin's algorithm "Lin-ESMA" or similar. |
| 35 | Low | §4.3, L1118 | Grayscale 90.8% and colour 91.4% average to 91.1, against 91.2 overall (rounding?). EMSMA is described as costly and ESMA as having "no additional computational overhead" (L407) with no measurement against EMSMA. | Please verify. |
| 36 | Low | Whole document | No Abstract or Acknowledgements in the file (front matter has only the approval sheet, TOC and lists). In-text citations link to Google Drive share links (for example L208, L352). Chapter heading levels differ (Chapter ONE is `#`, Chapter TWO is `##`). | Please verify whether the Abstract is kept elsewhere. Remove personal Drive links before submission. |

### 3b. The wrong phrase for each issue, with page

Quotes are copied from the thesis exactly as written (including its typos). **Page** = the number Word prints in the footer of the `.docx` (Chapter ONE = page 1). Your table of contents agrees with Word up to about page 42 and is out of step after that, so after about page 42 your own editor may show different numbers. Ctrl+F on the quote always finds the spot.

| # | Page | Wrong phrase (exact quote) |
|---|---|---|
| 1 | 145 | Table 4.11, "Friedman rank" column: 1.74 / 2.93 / 3.02 / 4.78 / 6.28 / 6.49. Text: "had the best Friedman rank (1.74)". Ch. 5: "ranked first among six SMA algorithms" |
| 2 | 96–97 | "A development subset of 40 dental OPG images, drawn from the 300 images used for the comparative results reported in Chapter 4, was used for this tuning process." Same section: "Neither the BSDS500 images nor the DENTEX images were used in this selection." Table 3.3: "matched the accuracy of the full 100 iterations on the tuning images while using about 24% fewer fitness evaluations" |
| 3 | 82 | "When r is greater than or equal to p and rand is less than z, the agent is reinitalized randomly within the search bounds." Equation: "X(t+1) = lb + rand · (ub − lb)   if r ≥ p and rand < z" |
| 4 | 22 | "defines the clinical and technical standards governing panoramic radiographic imaging in dentistry"; "The standard identifies that OPG images are particularly challenging for automated analysis due to their panoramic projection geometry" |
| 5 | 22 | "it naturally dampens the influence of agents near noise-dominated histogram peaks while amplifying the influence of agents near genuine tissue-boundary entropy peaks" |
| 6 | 29, 39, 140 | "Their quasi-uniform strategy, which divides the search space into equally spaced intervals and distributes agents accordingly" (§2.2.2). "providing direct empirical and theoretical grounding for the quasi-uniform initialization and ordered search strategy" (§2.3). Contradicted by Table 4.9: "iSMA: Logistic map" |
| 7 | 41, 53 | "leaves a clear and unoccupied research position: a unified, internally consistent enhancement of all three core SMA components". Contradicted by the Table 2.3 note: "A modified SMA, enhanced along the same three structural axes proposed in this study" |
| 8 | 2, 71 | "aims to deliver more accurate, consistent, and clinically meaningful segmentation of dental abnormalities" (§1.1). "Dental abnormalities such as caries, periapical lesions, and alveolar bone loss are thereby delineated from surrounding healthy tissue" (§3.2.2) |
| 9 | 21 | "Kapur’s entropy has been widely adopted as the standard fitness function in metaheuristic-based multilevel thresholding research (Jiang et al., 2023; Lin et al., 2021; Abdel-Basset et al., 2020)" |
| 10 | 30, 37 | "Validated on 28 benchmark functions and four engineering design problems" (AGSMA). "Validated across 23 classical benchmark functions and CEC 2017 test functions" (PSMADE) |
| 11 | 53 | "The chi-squared statistic increases as threshold level rises, indicating the advantage grows more pronounced in higher-dimensional segmentation problems". The table's own rows show 28.62 at TH = 14 and 23.86 at TH = 18 |
| 12 | 46, 48 | Table 2.2, QCMSMA: "Adaptive Cauchy inverse-CDF operator with dynamic b parameter" → "Confirms fixed SMA parameter schedule as inadequate". HKTSMA: "K-nearest-neighbor multi-neighbor guidance beyond single global best" → "Confirms inadequate leader guidance as a recognized root cause"; "Dynamic adaptation of oscillation factor (vb/vc)" → "Fixed vb/vc/z confirmed as recognized inadequacy" |
| 13 | 87 | "C₁ = 6.50² and C₂ = 58.52²" |
| 14 | 12, 17, 87 | "In the comparative analysis of this study, Dice Score is used alongside IoU and SSIM to evaluate structural boundary preservation." (§1.6). "SSIM is selected as the primary segmentation quality metric in this study" (§1.6). "PSNR serves as the primary quantitative measure of segmentation quality" (§3.4.1) |
| 15 | 58 | "WOA’s Dice/IoU advantage is achieved through a single-attractor mechanism structurally ill-suited to simultaneous multi-boundary detection". Table 2.5 label: "Aggregate mean performance across six independent test conditions" (conditions never described) |
| 16 | 19–20 | "the survey found that 44 million Filipinos are affected by oral disorders, with 29 million living with untreated dental caries". "with rates doubling between ages one and two, yet most affected children received no radiographic or clinical follow-up". "85.2% among five-year-old children" (the PDF gives 85.29%, so 85.3% when rounded) |
| 17 | 61 | "specifically Tables 2.1 and 2.2, which demonstrate that SSIM is the metric most directly associated with structural boundary preservation" |
| 18 | 80, 159 | "pytest supports the automated correctness verification described in Section 3.5" (§3.3.2). "per the implementation specified in Section 3.5" (Ch. 4 intro). "are encouraged to incorporate automated unit testing" (Ch. 5) |
| 19 | 4, 83 | "the weight W is calculated and applied exclusively relative to a single global best individual Xb" (§3.4.1). SOP 1 title: "Single-Leader Weight Dependence Reduces Segmentation Accuracy by Causing Premature Convergence" (ESMA leaves W unchanged) |
| 20 | 7, 123–125 | "Objective 3 therefore provides the speed of the ESMA while keeping its accuracy close to that of a full run." SOP 3 title: "Fixed Parameter Scheduling Reduces Convergence Speed by Preventing Adaptive Response to Search Stagnation" |
| 21 | 27 | "Mao et al. (2025) define the current Philippine state of the art in automated dental image analysis". "As the most recent locally affiliated publication in automated dental image analysis". "structural overlap and low-contrast regions in dental radiographs produce persistent boundary delineation challenges that Otsu’s single-threshold preprocessing could not fully resolve" |
| 22 | 153–154, 159 | Table 4.13 header "ESMA-derived Features"; "ESMA-derived features gave a slightly higher accuracy and macro F1" (§4.4.1 and Ch. 5). The same section admits: "These classifiers were trained with images preprocessed by the ESMA-RC variant." |
| 23 | 106–107 | "the ESMA used more iterations (83.6 vs. 43.2)" versus Table 4.5 (ESMA-RC iterations 41.4); Table 4.1 shows ESMA "83.6", identical to the 20-run value in Table 4.2 |
| 24 | 31, 35, 66 | "in the adaptive-parameter-control taxonomy of Zhang and Sanderson (2009)"; "by the taxonomy of Zhang and Sanderson (2009)". Uncited design support: "following the one-fifth success rule of evolution strategies (Rechenberg, 1973)" with no citation for the ≥ acceptance, the sorted thresholds, the exponential update or the kick |
| 25 | 5–7, 120 | SOP 2 title: "Random Initialization and Unordered Thresholds Degrade Segmentation Performance Through Search Space Coverage Gaps"; Figure 1.2 caption "Random Initialization Causes Uneven Coverage". Own result in §4.2.2: "When Latin Hypercube Sampling was replaced by random initialization while ordering and equal-fitness moves were kept, the hit rate remained the same (93.4%, p = 0.249)" |
| 26 | 46 | Table 2.2: "GLF-GWO (Gupta and Deep, 2019)" → "Lévy-flight leader update with greedy selection". The reference list entry is "A novel random walk grey wolf optimizer" |
| 27 | 20, 46–48 | "Li, Chen, Liu, Wang, Liu, Heidari, and Chen (2020)" (reference list: Li, Chen, Wang, Heidari, Mirjalili). "a notably simple two-parameter structure". "Li, Y. et al., 2025" (reference list: 2024) |
| 28 | 4 | "assigns an adaptive weightnote that the SMA often uses the best solution of the previous iteration, so that population diversity decreases and the search converges early.W to each agent" |
| 29 | 82, 68, 58, 71 | "reinitalized" (§3.4.1); "(carly stopping)" in the Figure 3.1 image; Table 2.5 header "WOA (Best marked)"; "pulp, and surrounding bone , from one another" |
| 30 | 38 | Figure 2.1 labels (read from the image, please verify at full size): "Mostafa et al. (2022) — MLT survey" (text says Abualigah et al., 2023), "Li et al. (2023) — DASMA" (text and reference say PSMADE) |
| 31 | 72, iv | "Figure 3.3 Multilevel Thresholding Process on a Sample OPG Image" is missing from the List of Figures. The "Existing Algorithm:" figure in §1.1 (page 3) has no figure number |
| 32 | 1, 5, 12, 16, 62, 71 | "such as caries, periapical lesions, and alveolar bone loss" (§3.1 and similar wording elsewhere). The four categories in §1.6 are caries, deep caries, periapical lesion and impacted tooth |
| 33 | 165, 81, 20 | Reference entry "Mirjalili, S., Mirjalili, S. M., & Lewis, A. (2014). Grey wolf optimizer." is never cited. "(Mirjalili & Lewis, 2016)" is the WOA paper, used as a general theory source (§3.4.1). "Oliveros-Villarico, Pungchanchaikul, and Watthanasaen (2024)" omits two of the five authors |
| 34 | 29 | "proposed an Enhanced Slime Mould Algorithm (ESMA) for multilevel image segmentation" (Lin et al.) — the same name as your ESMA |
| 35 | 30, 150 | "with no additional computational overhead" (EMSMA comparison, never measured). "on the grayscale images alone (90.8%) and on the colour images alone (91.4%)" against the overall 91.2% |
| 36 | whole document (Chapter TWO heading: 19) | No Abstract in the file. Citations link to Google Drive, for example "https://drive.google.com/file/d/1vmde1G5LLS2EMSZxHkUo-B9riavaNk1P/view?usp=sharing". "Chapter TWO" is a second-level heading while Chapter ONE is first-level |

**Open Word comments in the .docx** (all by a co-author): "add to presentation" (at 3.3 System Requirements); "will update it to easier-to-read pseudocode" and "done" (both at "Existing Algorithm"); "revised" (Objective 1); "wiil update" (at 3.2.2 System Architecture). There are no tracked changes.

**Not checked.** Figure 4.1 and Figures 1.1–1.3 (illustrative), Table 4.13/4.14 raw data, and the numbers in Tables 4.2–4.12 beyond internal arithmetic. Everything in Chapter 4 adds up: the better/tie/worse columns sum to 300 or 160, the Table 4.7 deltas match Tables 4.2–4.4, the Table 4.12 averages match Table 4.11, and the Friedman sums for Tables 4.8–4.10 are right. Table 4.11 is the exception (Issue 1).

---

## 4. Proposed file structure (nothing has been moved)

Full old → new list: `00_Reports/Rename_Plan_PROPOSED.csv` (233 rows for the PDFs and their `03_Organized` copies, plus 7 other moves). Existing `00_Reports/Rename_Log.csv` is left untouched; I would append to it when the moves are done.

```
SMA_Support/
├─ README.md                      rewrite as a one-page index
├─ .gitignore                     add: graphify-out/
├─ 00_Reports/                    unchanged (+ Rename_Plan_PROPOSED.csv until executed)
├─ 01_Deduplicated/               same folder, 49 PDFs renamed Year_FirstAuthor_ShortTitle.pdf
├─ 02_Master/                     unchanged
├─ 03_Organized/                  same subfolders; every copy renamed the same way
│   ├─ SOP1 / SOP2 / SOP3
│   ├─ Objective 1 / 2 / 3
│   ├─ Methodology / Validation
│   ├─ Performance / Accuracy / Speed
│   └─ Background                 (was "Other Supporting Documents")
├─ 04_Evidence/                   unchanged
├─ 05_Summary/                    unchanged (+ this review)
├─ 07_ESMA_Revision/              keep the number (no reference updates needed)
│   ├─ _superseded/               ESMA_Pseudocode_Changes.md/.pdf (older version)
│   └─ ESMA_Pseudocode_Changes_2026-10-19_2200.md/.pdf   (was "… Oct 19 10PM")
└─ 08_Thesis/                     NEW: the two loose files from the root,
                                  2026-10-21_2300_Thesis_ESMA_Dental_OPG.docx/.md
```

Naming examples (full list in the CSV):

| Now | Proposed |
|---|---|
| `Slime mould algorithm - A new method for stochastic optimization.pdf` | `2020_Li_SMA_Original.pdf` |
| `An enhanced slime mould algorithm based on adaptive grouping technique for global optimization.pdf` | `2023_Deng_AGSMA_Adaptive_Grouping.pdf` |
| `Slime mould algorithm with mechanism of leadership and self-phagocytosis for multilevel thresholding of color image.pdf` | `2024_Bei_SMA_MLS_Leadership_Self_Phagocytosis.pdf` |
| `Self-Adjusting Mutation Rates with Provably Optimal Success Rules.pdf` | `2019_Doerr_Self_Adjusting_Mutation_One_Fifth.pdf` |

Rules I followed: nothing is deleted, the `03_Organized` copies are kept (172 renamed copies), no folder is renumbered, and the D-IDs stay in `Source_Catalog.csv`, which I would extend with a "New file name" column.

After the moves, these references need updating: `Source_Catalog.csv` ("Original file name kept"), `Placement_Log.md`, `Placement_Matrix.csv`, `page_map.csv`, `QA_Report.md`, the twelve `_About_this_folder.txt` files, `SMA_Thesis_Connection_Summary.md`, and any path mentioned in `07_ESMA_Revision`. I would script the replacement, then re-run the QA checks.

Two things to settle first:
- D45 (Jansen & Wegener): the catalog gives 2000 and the earlier checks say 2001; I used 2001.
- D13 (Zhou) has no year in the catalog; I used "nd".

---

## 5. Open questions for you

1. **File sort**: approve the structure and names above (or tell me what to change) so I can run it and update the references.
2. **Issue 1 (Table 4.11 Friedman ranks)**: which set of algorithms were ranked? I cannot resolve it from the documents.
3. **Issue 2 (tuning data)**: which images were used to select each parameter? If any of the 300 evaluation images were used, the thesis should say so.
4. **Issues 6 and 7 (iSMA description, novelty claim)**: do you want these narrowed, or do you have evidence I am missing?
5. **Issue 8 (scope)**: keep "segmentation of abnormalities" in the title, or reword to match what was measured?
6. **Issue 19 (W, z, vc)**: should SOP 1 and SOP 3 be reworded to match what ESMA changes (leader term only; z and vc removed)?
7. **Uncited support (Issue 24)**: add D40–D49 (Jansen & Wegener, Doerr, Watanabe, Auger & Hansen, Hu, Faramarzi, Eiben) to the references? Their phrases and pages are in Part 2, but they come from preprints and pre-proofs, so confirm which versions you will cite.
8. **Missing PDFs**: add the sources listed at the top (especially Dong 2024, Kapur 1985, Wei 2024, Hosny 2022, Kang 2021) so their claims can be checked.
9. **The five open Word comments**: which are still live?
