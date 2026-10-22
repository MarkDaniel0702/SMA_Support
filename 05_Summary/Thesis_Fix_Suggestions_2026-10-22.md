# Suggested fixes for the Oct 21 11PM thesis

Companion to `Thesis_Review_2026-10-21.md` (issue numbers match). Nothing in the thesis has been changed.

How to read each entry (each starts with the **wrong phrase**, copied exactly from the thesis, so you can find it with Ctrl+F):
- **Fix type**: *Replace* = paste the new wording. *Decide* = two or more options. *Needs you* = I need data or a decision I do not have, so the wording is a template with `[brackets]`.
- Every replacement sentence uses only facts already checked against the PDFs (`ESMA_Top3_Comparisons.md`, `Thesis_Claim_Check.csv`) or against your own tables. Anything I could not check is marked **please verify**.
- Page numbers (`p.`) are the printed page numbers in the footer of the `.docx` as laid out by Word (Chapter ONE = page 1). They agree with your table of contents up to about page 42 and may differ in other editors after that.

Suggested order of work: start with the "Needs you" items (1, 2, 8, 15, 18), then the "Replace" items from the top, then the typos (28–36).

---

## High priority

### 1. Table 4.11, Friedman ranks (p.145) — *Needs you*

**Wrong phrase (Ctrl+F):**
- Table 4.11, "Friedman rank" column: 1.74 / 2.93 / 3.02 / 4.78 / 6.28 / 6.49
- had the best Friedman rank (1.74)
- ranked first among six SMA algorithms

**Problem.** Six algorithms are ranked, but the ranks go up to 6.49 and sum to 25.24. They must sum to 21.0 and cannot exceed 6.

**How to fix.** Recompute the ranks from the per-case mean fitness (160 cases × 6 algorithms):

```python
import numpy as np
from scipy.stats import rankdata
# fitness[case, algo]: higher Kapur fitness = better = rank 1
ranks = np.vstack([rankdata(-row, method="average") for row in fitness])
mean_rank = ranks.mean(axis=0)      # must sum to 21.0 for 6 algorithms
```

Then do one of the following.
- If the ranks were taken over more configurations (for example the ablation variants too), say so in the table note: *"Friedman ranks are computed over [N] configurations (the six algorithms and [list])."*
- If it was an error, replace the column with the recomputed values. Then re-check the sentence "had the best Friedman rank (1.74)" in the paragraph after the table and the Chapter 5 sentence "ranked first among six SMA algorithms". Both stay true only if ESMA is still first.

### 2. Tuning data contradiction, §3.4.2 Parameter Selection and Table 3.3 (p.96–97) — *Needs you*

**Wrong phrase (Ctrl+F):**
- A development subset of 40 dental OPG images, drawn from the 300 images used for the comparative results reported in Chapter 4, was used for this tuning process.
- Neither the BSDS500 images nor the DENTEX images were used in this selection.
- matched the accuracy of the full 100 iterations on the tuning images while using about 24% fewer fitness evaluations

**Problem.** The text says a 40-image DENTEX subset "drawn from the 300 images used for the comparative results" was used for tuning. It also says components were selected on scikit-image images, and "neither the BSDS500 images nor the DENTEX images were used in this selection". Table 3.3 also says the patience matched "the full 100 iterations", but tuning ran at T = 50, and the "24%" figure equals the BSDS500 result in Table 4.10.

**Fix.** First decide which statement is true, then use the matching text.

*If the 40 DENTEX images were used for the numeric parameters, and the scikit-image set only for the four structural components:*

> The numeric hyperparameters (k, a_min, a_max, P) were tuned on a development subset of 40 DENTEX images (N = 30, T = 50; 3 to 8 seeds per configuration), with the mean gap to the exact Kapur optimum as the criterion. Because these 40 images are part of the 300 images used in Section 4.1, the Chapter 4 comparison on those 40 images is not fully independent of tuning; the BSDS500 results (Section 4.3), which were not used for tuning, are the independent check. The four structural components (equal-probability leader selection, equal-fitness acceptance, the success-rate rule, and a single kick) were selected on a separate set of standard scikit-image test images, split into two halves: a component was retained only if it also improved results on the held-out half.

*If the 40 images were excluded from the 300:* change "drawn from the 300 images" to "drawn from DENTEX images outside the 300 used in Chapter 4" and keep the rest.

Also fix Table 3.3:
- Replace "tuning images" with "development subset (DENTEX, 40 images)" or "scikit-image set (held-out half)" in each row, so a reader can tell which set supports which parameter.
- Patience row: replace "matched the accuracy of the full 100 iterations … about 24% fewer" with the real tuning result at T = 50, or move the 24% claim to Table 4.10, where it is measured.

### 3. Standard SMA update rule, §3.4.1 (p.82) and the "Existing Algorithm" figure (p.3) — *Replace*

**Wrong phrase (Ctrl+F):**
- When r is greater than or equal to p and rand is less than z, the agent is reinitalized randomly within the search bounds.
- X(t+1) = lb + rand · (ub − lb)   if r ≥ p and rand < z

**Problem.** The text nests the random reset inside `r ≥ p`. The figure and the original SMA test `rand < z` first.

**Replace the paragraph starting "The position update equation of the standard SMA…" and the three equations with:**

> The position update of the standard SMA is a three-way rule. If a random value rand is less than the switching parameter z, the agent is re-initialised at random within the search bounds. Otherwise, if a second random value r is less than the threshold probability p, the agent moves toward the best-known position with weighted guidance from two randomly selected population members. Otherwise, the agent oscillates around its current position under vc. Formally:
>
> *X(t+1) = lb + rand · (ub − lb)   if rand < z*
> *X(t+1) = Xb(t) + vb · [W · XA(t) − XB(t)]   if rand ≥ z and r < p*
> *X(t+1) = vc · X(t)   if rand ≥ z and r ≥ p*

Keep the sentence defining the symbols. **Please verify** against Li et al. (2020), Eq. 2.7: the SMA description in the collection and your own figure both test `rand < z` first. Also update the §3.2.1 phrase "the vc contraction branch and the random re-initialization branch of the standard SMA are not used", which stays correct.

### 4. European Commission (2012), §2.1.2 (p.22) — *Replace*

**Wrong phrase (Ctrl+F):**
- defines the clinical and technical standards governing panoramic radiographic imaging in dentistry
- The standard identifies that OPG images are particularly challenging for automated analysis due to their panoramic projection geometry

**Problem.** RP172 is the SEDENTEXCT guideline on cone-beam CT. It does not define panoramic imaging standards or say OPG is hard to analyse automatically.

**Replace the whole paragraph beginning "Establishing the clinical imaging context…" with:**

> Orthopantomogram (OPG) images provide a comprehensive two-dimensional view of the full dentition, mandible, maxilla, and surrounding anatomical structures in a single exposure. Their segmentation is difficult because of overlapping structures and uneven grey levels: Mao et al. (2021) reported that uneven grayscale values in dental radiographs prevent accurate separation by simple thresholding, and that Otsu's method alone left an imprecise tooth-separation line that required an additional Gaussian high-pass filter. These characteristics define the difficulty of the threshold search space that the proposed ESMA must navigate.

(Mao 2021 evidence: pp.4 and 12 of its PDF, verified earlier. The statement is about bitewing films, so the first sentence about OPG stays uncited general background.) **Keep** the European Commission citation only in §1.6 (CBCT definition), where it is supported (pp.32–33). Keep the reference entry, since §1.6 uses it.

### 5. Abdel-Basset et al. (2020), §2.1.2 (p.22) — *Replace*

**Wrong phrase (Ctrl+F):**
- it naturally dampens the influence of agents near noise-dominated histogram peaks while amplifying the influence of agents near genuine tissue-boundary entropy peaks

**Problem.** The "dampens noise-dominated peaks" claim is not in the paper.

**Replace the second half of the paragraph (from "Their findings confirmed that…") with:**

> Their results showed that the standard SMA outperformed LSHADE, WOA, FFA, HHA and SSA on the reported metrics, and that the hybrid improved on the standard SMA (abstract, p.1 of the PDF). This work supports the choice of SMA as the base algorithm for threshold-based segmentation of radiographs and establishes a precedent for SMA-based multilevel thresholding with Kapur's entropy on medical images with complex, multi-modal histograms.

### 6. iSMA initialisation, §2.2.2 (p.29), §2.3 and Fig 2.1 — *Replace*

**Wrong phrase (Ctrl+F):**
- Their quasi-uniform strategy, which divides the search space into equally spaced intervals and distributes agents accordingly
- providing direct empirical and theoretical grounding for the quasi-uniform initialization and ordered search strategy
- Contradicted by your own Table 4.9 row: iSMA: Logistic map

**Problem.** Conteh & Du use a chaotic (logistic-map) initialisation, not a quasi-uniform one, and your Table 4.9 already says "Logistic map".

**Replace the sentence "Their quasi-uniform strategy, which divides the search space into equally spaced intervals… produced measurable gains…" with:**

> Their initialisation uses a chaotic strategy based on the logistic map to generate a more diverse starting population, and the study pairs it with enhanced opposition-based learning, orthogonal learning, and a restart strategy. The paper therefore supports the **problem** targeted by Objective 2 (random uniform initialisation does not cover the search space) but not the Latin Hypercube technique, which the present study adopts from the stratified-sampling literature (Li et al., 2021; Wang et al., 2024; Lai et al., 2026).

Also change the §2.3 cluster text "providing direct empirical and theoretical grounding for the quasi-uniform initialization… including iSMA by Conteh and Du (2025)" to "…grounding for the initialization problem… including iSMA…". In the Fig 2.1 box keep "iSMA" but nothing else needs to change.

### 7. Novelty claim, §2.3 (p.41) and Table 2.3 note (p.53) — *Decide*

**Wrong phrase (Ctrl+F):**
- leaves a clear and unoccupied research position: a unified, internally consistent enhancement of all three core SMA components
- A modified SMA, enhanced along the same three structural axes proposed in this study
- Issue 11: The chi-squared statistic increases as threshold level rises, indicating the advantage grows more pronounced in higher-dimensional segmentation problems

**Problem.** The thesis says there is an "unoccupied research position: a unified … enhancement of all three core SMA components", then says SMA-MLS is "enhanced along the same three structural axes proposed in this study".

**Option A (recommended): narrow the claim.** Replace "This pattern of partial, individually targeted improvements leaves a clear and unoccupied research position: …" with:

> Several variants combine more than one modification (SMA-MLS, BWSMA, MDHSMA), but each adds operators from other paradigms (mutation, self-phagocytosis, differential evolution) or keeps the iteration-based schedule. None of the reviewed studies combines, within SMA's own update equation and without added operators, (i) a leader drawn from the current top-k with equal probability, (ii) stratified initialisation with ordered thresholds and equal-fitness acceptance, and (iii) a success-rate control of the oscillation bound with early stopping, and none evaluates the combination against an exact optimum on dental OPG images.

Replace the Table 2.3 note with:

> A modified SMA with a structured initial population, a leader drawn from the top 20% of the population, and an adaptively chosen mutation (but a fixed switching parameter z) attained the best result on the large majority of segmentation experiments, with significance confirmed at every tested threshold level. The chi-squared statistic rises from 18.37 at TH = 2 to 28.62 at TH = 14 and is 23.86 at TH = 18, so the advantage is largest at medium-to-high threshold levels.

This also fixes Issue 11.

**Option B: drop the novelty sentence** and keep only the factual summary.

---

## Medium priority

### 8. Scope: "segmentation of abnormalities" (title, §1.1, §1.2, §3.2.2) — *Decide*

**Wrong phrase (Ctrl+F):**
- aims to deliver more accurate, consistent, and clinically meaningful segmentation of dental abnormalities
- Dental abnormalities such as caries, periapical lesions, and alveolar bone loss are thereby delineated from surrounding healthy tissue

**Option A (recommended): keep the title, add limits.** Add to §1.5:

> The segmentation quality in this study is evaluated by the optimisation criteria (Kapur's entropy, hit rate and gap to the exact optimum) and by PSNR and SSIM between the original and segmented image. No pixel-level comparison against expert-annotated abnormality masks was performed, so the study does not claim a measured improvement in the delineation of individual lesions.

Then change "clinically meaningful segmentation" and "Dental abnormalities … are thereby delineated" (§3.2.2) to "segmentation of the intensity structure of OPG images, which may help separate dental structures and regions of interest". Add a matching sentence to the Chapter 5 limitation paragraph.

**Option B:** change the title to "…for Multilevel Thresholding of Orthopantomogram Images in an Automated Dental Image Analysis System". Ask your adviser first, because the title appears on the approval sheet.

### 9. Kapur's entropy citation, §2.1.2 (p.21) — *Replace*

**Wrong phrase (Ctrl+F):**
- Kapur’s entropy has been widely adopted as the standard fitness function in metaheuristic-based multilevel thresholding research (Jiang et al., 2023; Lin et al., 2021; Abdel-Basset et al., 2020)

Replace "(Jiang et al., 2023; Lin et al., 2021; Abdel-Basset et al., 2020)" with "(Abdel-Basset et al., 2020; Bei et al., 2024; Wang et al., 2024)". Those three use Kapur's entropy; Jiang uses symmetric cross-entropy and Lin uses minimum cross-entropy.

### 10. AGSMA and PSMADE test sets, §2.2 (p.30, p.37) — *Replace*

**Wrong phrase (Ctrl+F):**
- Validated on 28 benchmark functions and four engineering design problems
- Validated across 23 classical benchmark functions and CEC 2017 test functions

- AGSMA: "Validated on 28 benchmark functions and four engineering design problems" → "Validated on 13 standard benchmark functions and 10 CEC2021 functions (23 in total) and eight practical engineering problems".
- PSMADE: "Validated across 23 classical benchmark functions and CEC 2017 test functions" → "Validated on the 30 functions of the CEC 2014 benchmark and four constrained real-world engineering problems".

### 12. Table 2.2 rows (p.46, p.48) — *Replace*

**Wrong phrase (Ctrl+F):**
- Table 2.2, QCMSMA: Adaptive Cauchy inverse-CDF operator with dynamic b parameter → Confirms fixed SMA parameter schedule as inadequate
- Table 2.2, HKTSMA: K-nearest-neighbor multi-neighbor guidance beyond single global best → Confirms inadequate leader guidance as a recognized root cause
- Table 2.2, HKTSMA: Dynamic adaptation of oscillation factor (vb/vc) → Fixed vb/vc/z confirmed as recognized inadequacy

| Row | Modification column | Reported effect column |
|---|---|---|
| HKTSMA, SOP 1 | K-nearest-neighbour learning replaces single-target guidance | Better speed, accuracy and stability reported; the paper does not call single-best guidance a root cause |
| HKTSMA, SOP 3 | Oscillation factor replaced by a descending function (iteration-based) | Improved results; the control is still a schedule |
| QCMSMA, SOP 3 | Cauchy inverse-CDF step operator replaces the linearly decreasing parameter (scale b fixed at 0.01) | Improved results; no feedback from search state |

### 13. SSIM constants, §3.4.1 (p.87) — *Replace*

**Wrong phrase (Ctrl+F):**
- C₁ = 6.50² and C₂ = 58.52²

Replace "C₁ = 6.50² and C₂ = 58.52²" with:

> C₁ = (K₁L)² = (0.01 × 255)² = 6.5025 and C₂ = (K₂L)² = (0.03 × 255)² = 58.5225

### 14. Dice, IoU, and "primary" metric (p.12, 17, 58, 87) — *Decide*

**Wrong phrase (Ctrl+F):**
- In the comparative analysis of this study, Dice Score is used alongside IoU and SSIM to evaluate structural boundary preservation.
- SSIM is selected as the primary segmentation quality metric in this study
- PSNR serves as the primary quantitative measure of segmentation quality

**Recommended:** keep Dice/IoU only where they are used (Table 2.5) and fix the wording.

- §1.6 Dice and IoU: replace "In the comparative analysis of this study, Dice Score is used alongside IoU and SSIM to evaluate structural boundary preservation" with "In this study, Dice Score and IoU are used only in the algorithm-selection comparison of Table 2.5."
- §1.6 SSIM: "SSIM is selected as the primary segmentation quality metric … " → "SSIM is used as the structural-fidelity measure of segmentation quality because it is directly associated with structural boundary preservation in OPG images."
- §3.4.1 PSNR: "PSNR serves as the primary quantitative measure of segmentation quality" → "PSNR serves as a pixel-level fidelity measure of the segmented image".
- Add one sentence to §3.1: "The primary measures of optimisation accuracy are the hit rate and the gap to the exact Kapur optimum; PSNR and SSIM are reported as image-fidelity measures."

If you prefer to drop Dice/IoU completely, also remove the Dice/IoU rows from Table 2.5 and their text mention.

### 15. Table 2.5 and the WOA mechanism claim (p.58–59) — *Needs you*

**Wrong phrase (Ctrl+F):**
- WOA’s Dice/IoU advantage is achieved through a single-attractor mechanism structurally ill-suited to simultaneous multi-boundary detection
- Aggregate mean performance across six independent test conditions

1. Add a paragraph (in §3.4.2 or as a note under Table 2.5): *"The six test conditions were [list image sets / threshold levels / N / T / runs / seeds]; the results are averaged over [n] runs."* I cannot fill this in from the documents.
2. Cite the algorithms where they are named: PSO (Kennedy & Eberhart, 1995), GWO (Mirjalili et al., 2014), WOA (Mirjalili & Lewis, 2016). The PDFs are in `01_Deduplicated` (D33, D21, D37); Mirjalili 2014 is already in the reference list.
3. Replace "WOA's Dice/IoU advantage is achieved through a single-attractor mechanism structurally ill-suited to simultaneous multi-boundary detection" with "A possible reason for WOA's higher Dice/IoU is its single-attractor update; this was not tested here."

### 16. DOH and Oliveros statements, §2.1.1 (p.19–20) — *Replace*

**Wrong phrase (Ctrl+F):**
- the survey found that 44 million Filipinos are affected by oral disorders, with 29 million living with untreated dental caries
- with rates doubling between ages one and two, yet most affected children received no radiographic or clinical follow-up
- 85.2% among five-year-old children

- Delete "Furthermore, the survey found that 44 million Filipinos are affected by oral disorders, with 29 million living with untreated dental caries." (Not in the PDF.)
- "85.2% among five-year-old children" → "85.3%" (the PDF's Table 77 gives 85.29%; **please verify**).
- Oliveros: delete "with rates doubling between ages one and two, yet most affected children received no radiographic or clinical follow-up", and keep: "…revealed a caries prevalence of 29.2% among toddlers aged 4 to 24 months." Then replace "Together with the DOH–PSA survey data, this confirms that the accurate radiographic detection…" with "Together with the DOH survey data, this shows that dental caries is common among Filipino children, which motivates affordable and objective tools for reading dental radiographs."
- The next paragraph begins "The scale of untreated dental disease documented in the same DOH (2018) survey…": change to "The high prevalence of dental caries documented in the same DOH (2018) survey…".

### 17. Cross-reference, §3.1 (p.61) — *Replace*

**Wrong phrase (Ctrl+F):**
- specifically Tables 2.1 and 2.2, which demonstrate that SSIM is the metric most directly associated with structural boundary preservation

"specifically Tables 2.1 and 2.2" → "specifically Tables 2.3 and 2.5".

### 18. Section 3.5 / unit testing (p.80, 159) — *Needs you*

**Wrong phrase (Ctrl+F):**
- pytest supports the automated correctness verification described in Section 3.5
- per the implementation specified in Section 3.5
- are encouraged to incorporate automated unit testing

- §3.3.2: replace "pytest supports the automated correctness verification described in Section 3.5" with: "pytest supports automated regression tests of the SMA and ESMA implementation, and the exact dynamic-programming solver of Section 3.5 serves as an independent correctness reference." **Only keep the first half if you actually wrote tests.** If not, delete the pytest row from Table 3.2 and the Chapter 5 recommendation about unit testing, or change the recommendation to "…encouraged to add automated unit testing".
- Chapter 4 intro: "per the implementation specified in Section 3.5" → "per the evaluation procedure of Sections 3.4.2 and 3.5".

### 19. SOP 1 weight W, SOP 3 z and vc (§1.2, §3.4.1, p.4, 83) — *Replace*

**Wrong phrase (Ctrl+F):**
- the weight W is calculated and applied exclusively relative to a single global best individual Xb
- SOP 1 title: Single-Leader Weight Dependence Reduces Segmentation Accuracy by Causing Premature Convergence

Replace the first sentence of §1.2(1) (see also Issue 28):

> The standard SMA assigns an adaptive weight W to each agent based on its fitness relative to the best and worst individuals, and moves every agent relative to one global best Xb, so the whole population's movement is governed by one reference point throughout the search.

Add to §3.2.1 after the Objective 1 update formula:

> The adaptive weight W is computed as in the standard SMA; Objective 1 changes only the leader term.

Add to §3.2.1 Objective 3, after the amplitude description:

> Because the success-rate rule controls vb through a(t), the iteration-based vc schedule and the z-gated random re-initialisation of the standard SMA are not used in the ESMA (a z-gated exploration channel did not improve results in tuning; Section 3.4.2).

### 20. Speed attribution, SOP 3 and Chapter 5 (Table 4.4, TOC p.94) — *Replace*

**Wrong phrase (Ctrl+F):**
- Objective 3 therefore provides the speed of the ESMA while keeping its accuracy close to that of a full run.
- SOP 3 title: Fixed Parameter Scheduling Reduces Convergence Speed by Preventing Adaptive Response to Search Stagnation

Replace the last sentence of §4.2.3 ("Objective 3 therefore provides the speed of the ESMA while keeping its accuracy close to that of a full run") with:

> The saving in iterations comes from early stopping with the kick (−16.4 iterations, −16%); with a fixed bound, early stopping is faster still (69.8 iterations) but less accurate (91.7% against 93.1%). The success-rate rule therefore contributes accuracy under early stopping (+1.4 points), and early stopping contributes speed.

Retitle SOP 3 (§1.2(3) and the figure list entry) to "Fixed Parameter Scheduling Reduces Search Efficiency by Preventing Adaptive Response to Search Stagnation". Add the same split to Chapter 5.

### 21. Mao et al. descriptions, §2.2.1 (p.27) — *Replace*

**Wrong phrase (Ctrl+F):**
- Mao et al. (2025) define the current Philippine state of the art in automated dental image analysis
- As the most recent locally affiliated publication in automated dental image analysis
- structural overlap and low-contrast regions in dental radiographs produce persistent boundary delineation challenges that Otsu’s single-threshold preprocessing could not fully resolve

- "…serving as the Philippine co-author" is fine. Change "As the most recent locally affiliated publication … Mao et al. (2025) define the current Philippine state of the art" to "As the most recent study with a Philippine co-author, Mao et al. (2025) show current deep-learning results on bitewing radiographs (505 images from a hospital in Taiwan)".
- For Mao 2021, replace "documented that structural overlap and low-contrast regions … Otsu's single-threshold preprocessing could not fully resolve" with "reported that uneven grayscale values prevent accurate separation by simple thresholding and that Otsu's method alone gave an imprecise tooth-separation line, which they corrected with a Gaussian high-pass filter".
- Change the "Local Studies" label in Fig 2.1 and §2.3 to "Studies with Philippine involvement".

### 22. ESMA vs ESMA-RC in §4.4 (p.154) — *Replace*

**Wrong phrase (Ctrl+F):**
- Table 4.13 header: ESMA-derived Features
- ESMA-derived features gave a slightly higher accuracy and macro F1
- These classifiers were trained with images preprocessed by the ESMA-RC variant.

- Table 4.13 column header "ESMA-derived Features" → "ESMA-RC-derived Features"; Table 4.14 row "Detector used with ESMA" → "Detector used with ESMA-RC preprocessing".
- §4.4.1 text "ESMA-derived features gave…" → "ESMA-RC-derived features gave…"; delete the later sentence "These classifiers were trained with images preprocessed by the ESMA-RC variant" (it becomes redundant).
- Chapter 5: "ESMA-derived features" → "features derived with the ESMA-RC variant".
- §1.5: add "…the supplementary components used the ESMA-RC variant and the settings N = 20, T = 40, d = 2 for the classifier."

### 23. Table 4.1 iterations (p.107) — *Needs you*

**Wrong phrase (Ctrl+F):**
- the ESMA used more iterations (83.6 vs. 43.2)

Check that Table 4.1's "83.6" (one run per image, seed 42) was computed on its own and is not copied from the 20-run mean in Table 4.2. If it is a coincidence, nothing to change. Add a practical-size sentence after the Table 4.1 text:

> The gains in Kapur's entropy (+0.0031) and SSIM (+0.0015) are statistically significant but small in absolute terms, and PSNR did not differ significantly; the main practical differences are the exact-optimum rate and the number of iterations.

### 24. Missing citations for design components (§3.2.1, §3.4.1) — *Replace*

**Wrong phrase (Ctrl+F):**
- in the adaptive-parameter-control taxonomy of Zhang and Sanderson (2009)
- by the taxonomy of Zhang and Sanderson (2009)
- following the one-fifth success rule of evolution strategies (Rechenberg, 1973)  [the only citation behind the design parts listed in the table]

Add these citations and reference entries (check each against the PDF first page; D41, D42, D45, D48 and D49 are preprints or pre-proofs).

| Where | Add | Reference entry (verify details against the PDF) |
|---|---|---|
| Objective 1, equal probability | "(Faramarzi et al., 2020, Equilibrium Optimizer: each particle selects among candidates 'chosen with the same probability')" | Faramarzi, A., Heidari, M., Mirjalili, S., & Gandomi, A. H. (2020). Equilibrium optimizer: A novel optimization algorithm. *Knowledge-Based Systems*, 191, 105190. |
| Objective 2, ≥ acceptance | "(Jansen & Wegener, 2001)" | Jansen, T., & Wegener, I. (2001). Evolutionary algorithms – how to cope with plateaus of constant fitness and when to reject strings of the same fitness. [venue and pages from the PDF; it is a technical report] |
| Objective 2, sorted thresholds | "(Hu et al., 2024)" | Hu, P., Han, Y., & Zhang, Z. (2024). Multi-level thresholding color image segmentation using modified gray wolf optimizer. *Biomimetics*, 9(11), 700. https://doi.org/10.3390/biomimetics9110700 |
| Objective 3, one-fifth rule | "(Rechenberg, 1973; Doerr et al., 2019)" | Doerr, B., Doerr, C., & Lengler, J. (2019). Self-adjusting mutation rates with provably optimal success rules. *GECCO '19*. https://doi.org/10.1145/3321707.3321733 |
| Objective 3, exponential update | "(Watanabe et al., 2023)" | Watanabe, Y., Uchida, K., Hamano, R., Saito, S., Nomura, M., & Shirakawa, S. (2023). (1+1)-CMA-ES with margin for discrete and mixed-integer problems. *GECCO '23*. https://doi.org/10.1145/3583131.3590516 |
| Objective 3, kick | "(Auger & Hansen, 2005)" | Auger, A., & Hansen, N. (2005). A restart CMA evolution strategy with increasing population size. *IEEE CEC 2005*. https://doi.org/10.1109/CEC.2005.1554902 |
| Taxonomy (§2.2.2, §3.4.1) | Replace "taxonomy of Zhang and Sanderson (2009)" with "taxonomy of Eiben et al. (1999)" (**please verify** that D29 does not itself define it) | Eiben, A. E., Hinterding, R., & Michalewicz, Z. (1999). Parameter control in evolutionary algorithms. *IEEE Transactions on Evolutionary Computation*, 3(2), 124–141. https://doi.org/10.1109/4235.771166 |

Sample sentence for §3.2.1: *"Accepting a child of equal fitness is the standard rule of the (1+1) evolutionary algorithm and allows it to cross plateaus of constant fitness (Jansen & Wegener, 2001); the same reasoning applies to the flat regions of the Kapur's entropy landscape."*

### 25. SOP 2 versus your own ablation (§1.2(2), §1.3, p.120) — *Replace*

**Wrong phrase (Ctrl+F):**
- SOP 2 title: Random Initialization and Unordered Thresholds Degrade Segmentation Performance Through Search Space Coverage Gaps
- Figure 1.2 caption: Random Initialization Causes Uneven Coverage
- Your own result that contradicts them: When Latin Hypercube Sampling was replaced by random initialization while ordering and equal-fitness moves were kept, the hit rate remained the same (93.4%, p = 0.249)

Add after the last sentence of §1.2(2):

> The ablation in Chapter 4 later shows that, for this four-threshold problem, the benefit comes mainly from ordering the thresholds and accepting equal-fitness moves; Latin Hypercube initialisation guarantees an evenly spread starting population but gave no measurable gain in final accuracy.

Add "(illustrative)" to the Figure 1.2 caption. Keep Objective 2 as is.

### 26. GLF-GWO row, Table 2.2 (p.46) — *Needs you*

**Wrong phrase (Ctrl+F):**
- GLF-GWO (Gupta and Deep, 2019)  (row says: Lévy-flight leader update with greedy selection)
- Reference entry says: A novel random walk grey wolf optimizer

Open the PDF of the paper you meant. If it is Gupta & Deep (2019), "A novel random walk grey wolf optimizer", change the row label to "RW-GWO" and describe its random-walk mechanism. If the row really describes a Lévy-flight GWO, correct the reference to that paper. I cannot decide this without the PDF.

### 27. Original SMA citation details (p.20, 46–48) — *Replace*

**Wrong phrase (Ctrl+F):**
- Li, Chen, Liu, Wang, Liu, Heidari, and Chen (2020)
- a notably simple two-parameter structure
- Li, Y. et al., 2025  (three places in Table 2.2; the reference list says 2024)

- §2.1.2: "Li, Chen, Liu, Wang, Liu, Heidari, and Chen (2020)" → "Li, Chen, Wang, Heidari, and Mirjalili (2020)".
- Same paragraph: delete "and a notably simple two-parameter structure" (not found in the paper). Replace "Tested on 23 benchmark functions and compared with established algorithms, including PSO and WOA" with "Tested on 23 benchmark functions, the CEC 2014 suite and four engineering problems, and compared with established algorithms including WOA, GWO and PSO" (**please verify**).
- HKTSMA: change "Li, Y. et al., 2025" to "Li, Y. et al., 2024" in the three places (Table 2.2) to match the reference list.

---

## Low priority (typos, formatting, house-keeping)

### 28. Stray text, §1.2(1) (p.4) — *Replace*

**Wrong phrase (Ctrl+F):**
- assigns an adaptive weightnote that the SMA often uses the best solution of the previous iteration, so that population diversity decreases and the search converges early.W to each agent

Delete "note that the SMA often uses the best solution of the previous iteration, so that population diversity decreases and the search converges early." from the middle of the sentence. The corrected start is:

> The standard SMA assigns an adaptive weight W to each agent based solely on its fitness relative to a single global best individual Xb, …

The same clause already appears correctly later in the paragraph (Conteh and Du (2025) note…).

### 29. Typos

**Wrong phrase (Ctrl+F):**
- reinitalized
- (carly stopping)  [inside the Figure 3.1 image]
- WOA (Best marked)
- pulp, and surrounding bone , from one another

- §3.4.1: "reinitalized" → "re-initialized".
- Figure 3.1 image: "(carly stopping)" → "(early stopping)". The image must be edited in the source file; the same pseudocode is also in `07_ESMA_Revision`.
- §3.2.2 Process paragraph: remove the space before commas ("pulp, and surrounding bone , from one another").
- Table 2.5 header: "WOA (Best marked)" → "WOA" and add a note "* best value in row".
- Replace the all-caps emphasis in §3.2.1 and §3.5 ("EVERY", "COMBINATIONS", "EXACT", "EVALUATION REFERENCE") with italics or plain text.

### 30. Figure 2.1 labels (p.38) — *Replace*

**Wrong phrase (Ctrl+F):**
- Figure 2.1 labels, read from the image: Mostafa et al. (2022) — MLT survey  and  Li et al. (2023) — DASMA

Edit the figure so the labels match the text: "Mostafa et al. (2022) — MLT survey" → "Abualigah et al. (2023) — MLT survey"; "Li et al. (2023) — DASMA" → "Li et al. (2023) — PSMADE"; "Mao & Abu et al." → "Mao et al."; the box that reads like "Hang et al. (2024) — CIWP-PSO" → "Ma and Hu (2024) — CIWP-PSO" (**please verify** in the original resolution). The "Local studies" box: see Issue 21.

### 31. List of Figures and the unnumbered figure (p.72, 3)

**Wrong phrase (Ctrl+F):**
- Missing from the List of Figures: Figure 3.3 Multilevel Thresholding Process on a Sample OPG Image
- Unnumbered figure under the heading: Existing Algorithm:

- Add "Figure 3.3 Multilevel Thresholding Process on a Sample OPG Image" to the List of Figures, and apply the same caption style as the other figures.
- The "Existing Algorithm" figure in §1.1 needs a number and caption. Simplest fix: caption it "Figure 1.0 Pseudocode of the Standard SMA (problem areas marked)" and add it to the list; or renumber it Figure 1.1 and shift the three problem figures to 1.2–1.4.

### 32. "Alveolar bone loss" (p.1, 5, 12, 16, 62, 71) — *Decide*

**Wrong phrase (Ctrl+F):**
- such as caries, periapical lesions, and alveolar bone loss

If DENTEX has no such class, replace "caries, periapical lesions, and alveolar bone loss" with "caries, deep caries, periapical lesions, and impacted teeth" wherever it describes the dataset or the system's output. Where it describes OPG findings in general (clinical background), you can keep it. **Please verify** the DENTEX label set against §1.6, which lists four classes.

### 33. References and citations (p.165)

**Wrong phrase (Ctrl+F):**
- Reference entry never cited: Mirjalili, S., Mirjalili, S. M., & Lewis, A. (2014). Grey wolf optimizer.
- (Mirjalili & Lewis, 2016)
- Oliveros-Villarico, Pungchanchaikul, and Watthanasaen

- Either cite Mirjalili et al. (2014) where GWO is named (Table 2.5, §2.1.2 Abualigah paragraph) or delete the reference entry.
- §3.4.1 first sentence: replace "(Mirjalili & Lewis, 2016)" with "(Yang, 2021)" because the WOA paper is not a general reference on metaheuristic theory.
- Add Kennedy & Eberhart (1995) for PSO if Table 2.5 stays: Kennedy, J., & Eberhart, R. (1995). Particle swarm optimization. *Proceedings of ICNN'95*, 1942–1948.
- §2.1.1: "Oliveros-Villarico, Pungchanchaikul, and Watthanasaen (2024)" → "Oliveros-Villarico et al. (2024)" (the reference lists five authors).

### 34. "ESMA" name clash (p.29)

**Wrong phrase (Ctrl+F):**
- proposed an Enhanced Slime Mould Algorithm (ESMA) for multilevel image segmentation  (Lin et al., 2021: same name as your ESMA)

Rename the Lin et al. (2021) algorithm in the text, Fig 2.1 and Table 2.2 to "Lin-ESMA" (or call it "the Lévy-flight ESMA of Lin et al."), and keep "ESMA" for your algorithm only.

### 35. Smaller number and wording checks (p.30, 150)

**Wrong phrase (Ctrl+F):**
- with no additional computational overhead
- on the grayscale images alone (90.8%) and on the colour images alone (91.4%)

- §4.3: check the gray/colour figures against the overall hit rate (90.8 and 91.4 average to 91.1, not 91.2). If the overall is 91.2 after weighting, add "(rounded)". Otherwise correct.
- §2.2.2 EMSMA sentence: replace "…with no additional computational overhead" with "…and needs only a sort of the population fitness (no covariance computation)". It is then a description, not an unmeasured comparison.

### 36. Whole document

**Wrong phrase (Ctrl+F):**
- No Abstract anywhere in the file
- Example Drive link: https://drive.google.com/file/d/1vmde1G5LLS2EMSZxHkUo-B9riavaNk1P/view?usp=sharing
- Heading Chapter TWO is second level; Chapter ONE is first level

- **Abstract.** None is in the file. If you want, I can draft one (about 250 words) from the Chapter 4 and 5 numbers once the issues above are settled.
- **Google Drive links.** The in-text citations link to Google Drive share links. Strip them before submission (Word: select all, then Ctrl+Shift+F9 removes hyperlinks).
- **Heading levels.** Make "Chapter TWO" a Heading 1 like the other chapter titles.
- **Open comments.** Resolve or delete the five Word comments listed in the review.

---

## What I need from you to finish

| Item | Question |
|---|---|
| 1 | Which configurations were ranked in Table 4.11, or can you share the per-case fitness data? |
| 2 | Which images tuned which parameters? |
| 7 | Option A (narrow the claim) or B (drop it)? |
| 8 | Keep the title (Option A) or change it (Option B)? |
| 14 | Keep Dice/IoU in Table 2.5 only, or remove them entirely? |
| 15 | What were the six test conditions in Table 2.5? |
| 18 | Do you have pytest tests? |
| 26 | Which paper does the GLF-GWO row describe? |
| 32 | What is the DENTEX label set? |

When you answer these, I can apply every replacement to a **copy** of the `.docx` with Word tracked changes, so you can accept or reject each one, and leave the original untouched.
