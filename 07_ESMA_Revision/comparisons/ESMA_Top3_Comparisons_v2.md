# ESMA: top 3 supporting papers, phrases, comparisons and novelty (v2, matched to the Oct 23 11PM thesis)

This is a new version. `ESMA_Top3_Comparisons_v1.md` (the Oct 19 file) is kept unchanged next to it.

Sources: the thesis `Slime Mould Algorithm (SMA) Oct 23 11PM Thesis Paper.md` (read from the Markdown copy; cited by section, table and line number, written "l.123"), `ESMA_Pseudocode_Changes_v2_2026-10-19_final` (the Oct 19 10PM pseudocode note), v1 of this file, `ESMA_Panel_Revision_Papers.md`, and the paper PDFs in `01_Deduplicated/` (page numbers are physical PDF pages; the master page is in brackets in the phrase tables). Statements about ESMA come from the thesis (Sec 3.2.1, 3.4, Fig 3.1, Table 3.3, Chapter 4). Statements about a paper come from the pages cited; where only the thesis describes a paper, the text says "per thesis". Where something is not shown, it says so. The original thesis files were not edited.

**Linked documents (added after v2).** Results and rankings of Chapter 4, converted from PDF: [ESMA_Results_and_Rankings](../../ESMA_Results_and_Rankings.md) (cited as Tables 4.1 to 4.14; used in 4b, 4c and 5.5). Defense notes for Objective 1 (why the leader strategy was kept at rank 2): [Objective1_Defense_Notes](../../Objective1_Defense_Notes.md) (used in 4b, Objective 1). Note: the defense notes still give the Table 4.11 Friedman ranks as 1.74 vs 2.93 (reason 7); the thesis and the results file give 1.50 vs 2.33 (see 1a).

**Language.** The columns "Connection" (Section 3), "Difference from ESMA" (4a), "Our improvement (thesis)" (4b) and "Explanation" (5.5) are written in Taglish. Technical terms, algorithm names, equations and numbers are kept in English. The version before this change is saved as `ESMA_Top3_Comparisons_v2_backup_before_taglish.md`.

## 1. What changed from v1

### 1a. Summary of changes

| Item | v1 (Oct 19 basis) | v2 (Oct 23 thesis) |
|---|---|---|
| Source for ESMA | Pseudocode note; thesis dated 2026-10-06 | Thesis Sec 3.2.1, Fig 3.1, Table 3.3. Fig 3.1 (image extracted from the thesis) was read line by line against the Oct 19 10PM pseudocode: the same algorithm (1/k leader choice, sorted thresholds, >= acceptance, ps = accepted / N, exp((ps - 0.2)/0.8) rule, one kick, a(0) = 1.0, a_min = 0.05, a_max = 3.0, P = 20). |
| Objective wording | Three mismatches listed (old Objectives 1, 2, 3) | Thesis Sec 1.3 (l.240-242) now matches Objectives 1 and 2; Objective 3 still says "improving agents" (see 1c). |
| Results | Tables "4.10 to 4.12" cited by the pseudocode note, numbers not available | Numbers are now in the thesis: DENTEX ablations Tables 4.2, 4.3, 4.4; BSDS500 per-objective Tables 4.8, 4.9, 4.10; full comparison Tables 4.11, 4.12. The old "Table 4.10 / 4.11 / 4.12" correspond to the Objective 1 / 2 / 3 comparisons, now Tables 4.8 / 4.9 / 4.10 (and 4.2 / 4.3 / 4.4). |
| Friedman rank of ESMA (Table 4.11) | 1.74 | **1.50**. Other ranks also changed: SMA-MLS 2.93 to 2.33, BWSMA 3.02 to 2.39, AGSMA 4.78 to 3.90, standard SMA 6.28 to 5.32, QCMSMA 6.49 to 5.55. In Table 4.11 the hit rates, gaps, evaluations and runtimes did not change. |
| Early stopping vs full run (BSDS500) | p = 0.50 | p = 0.496 (same result: 91.2% vs 91.4%) |
| Thesis text on cited papers | iSMA described as quasi-uniform; Abdel-Basset described by mechanism | Thesis l.403 now says iSMA uses a logistic-map chaotic start (checked: D20 p.7 [master p.708]); l.367 now reports Abdel-Basset's results. |
| New thesis sources for the designs | none | Wang et al. 2023 (weighted-leader search, k = 5) and Liang et al. 2006 (Obj 1); Hussain et al. 2019, Li et al. 2021, Wang et al. 2024, Lai et al. 2026 (Obj 2, LHS); Rechenberg 1973 (one-fifth rule, Obj 3). |
| Top 3 selections | Section 2 | Kept; new column "cited in thesis?" (Section 2). New: head-to-head results (4b, 4c) and a novelty section (5). |

### 1b. Standard SMA against ESMA (thesis wording)

| Component | Standard SMA (Sec 3.4.1, l.735-741) | ESMA (Sec 3.2.1, Fig 3.1) | Objective |
|---|---|---|---|
| Leader | one global best Xb | L_sel drawn with probability 1/k from the current top k = 5 (best included) for every agent | 1 |
| Update branches | three: Xb + vb(W*XA - XB) if r < p; vc*X if r >= p and rand >= z; random re-initialization if r >= p and rand < z (z = 0.03) | one update for every agent: X_i(t+1) = L_sel + vb(W*XA - XB); the vc branch and the random re-initialization branch are not used (l.603, l.820) | 1, 3 |
| Weight W | logarithmic, from the population best and worst fitness | unchanged (l.603) | none |
| Initialization | random uniform | Latin Hypercube Sampling: independent random permutation per dimension, position uniform inside its stratum | 2 |
| Threshold order | none | sorted ascending after initialization and after every update | 2 |
| Acceptance of a moved agent | none shown (position replaced) | accept if S(new) >= S(old) | 2 |
| Oscillation range | vb, vc decrease with the iteration count; z fixed | vb ~ U(-a(t), a(t)); ps(t) = accepted / N; a(t+1) = clamp(a(t) * exp((ps(t) - 0.2)/0.8), 0.05, 3.0); a(0) = 1.0 | 3 |
| Stopping | fixed T | after P = 20 stalled iterations: one kick (a <- a_max, stall count reset); stop only if it stalls again for P | 3 |

Settings (thesis Table 3.3 and Sec 3.2.1): N = 30, T = 100, k = 5, a(0) = 1.0, a_min = 0.05, a_max = 3.0, P = 20, target success rate 0.2, one kick.

### 1c. Wording check: thesis text against the ESMA above

| Item | Thesis wording (location) | Status |
|---|---|---|
| Objective 1 | "each agent follows one leader selected from the top-k best-performing individuals" (l.240) | Matches. Resolved since v1. |
| Objective 2 | "Latin Hypercube Sampling initialization, ordered thresholds, and acceptance of equal-fitness moves" (l.241) | Matches. Resolved since v1. |
| Objective 3 | "adjusts the search oscillation bound according to the proportion of improving agents" (l.242) | Mismatch: Sec 3.2.1 (l.625) counts agents whose new position was **accepted**, and equal-fitness moves are accepted. Open (question 4). |
| SOP 1 | W is "based solely on its fitness relative to a single global best individual Xb" (l.208) | Sec 3.4.1 (l.733, l.741) says W compares each agent with the population best and worst, and ESMA keeps W unchanged (l.603); Objective 1 changes only the leader term. Open (question 1). |
| SOP 2 | now includes unordered thresholds and equal-fitness moves (l.217) | Matches Objective 2. But the literature cited for SOP 2 (Chapter 1, Table 2.2 l.497-503) covers initialization only; nothing is cited for ordering or the >= rule. Open (question 3). |
| SOP 3 and Objective 3 theory | Objective 3 "replaces the standard SMA's fixed switching parameter" (l.755) | ESMA removes the z-gated re-initialization branch (l.603) and "no additional exploration move is triggered by z" (l.820); only the bound a(t) of vb is adapted. z is dropped, not made adaptive. Open (question 10). |

## 2. Top 3 papers per SOP and objective

The selections are unchanged from v1. The new column shows whether the thesis (reference list and text, Oct 23) cites the paper.

| Item | #1 | #2 | #3 | Change | Cited in thesis? (#1 / #2 / #3) |
|---|---|---|---|---|---|
| SOP 1 | Bei et al. 2024 (D36) | Conteh & Du 2025 (D20) | Xiong et al. 2024 (D06) | none | yes / yes / yes |
| Objective 1 | Bei et al. 2024 (D36) | Yin et al. 2022 (D10) | Faramarzi et al. 2020 (D49) | none | yes / yes (but see below) / **no** |
| SOP 2 | Conteh & Du 2025 (D20) | Duan et al. 2025 (D31) | Li, Bai & Gao 2021 (D24) | none | yes / yes / yes |
| Objective 2 | Li, Bai & Gao 2021 (D24) | Jansen & Wegener 2001 (D45) | Hu et al. 2024 (D44) | none | yes / **no** / **no** |
| SOP 3 | Deng & Liu 2023 (D08) | Conteh & Du 2025 (D20) | Zhang & Sanderson 2009 (D29) | none | yes / yes / yes |
| Objective 3 | Doerr et al. 2019 (D42) | Watanabe et al. 2023 (D48) | Auger & Hansen 2005 (D41) | none | **no / no / no** |

What the thesis settles and what it leaves open:

- **Open question 2 of v1 is settled by the thesis.** The thesis lists EOSMA (Yin et al.) under SOP 1 (Table 2.2 l.494, text l.409) and tests the EOSMA leader pool in Table 4.8; JADE appears only under SOP 3 (Table 2.2 l.507). So Yin et al. in the Objective 1 top 3 agrees with the thesis.
- **Citation mismatch for Yin et al.** The thesis reference list gives Yin, Luo & Zhou (2022), EOSMA, *Arabian Journal for Science and Engineering* 47:10115-10146, and the text says it was "later applied to 7-DOF robotic manipulator inverse kinematics" (l.409). The repo file D10 is Yin et al. 2022, *Scientific Reports* 12:9421, on inverse kinematics. The pages and phrases used here come from D10, not from the Arabian Journal paper, which is not in the repo.
- **Six top-3 slots are not cited in the thesis**: Faramarzi (D49), Jansen & Wegener (D45), Hu (D44), Doerr (D42), Watanabe (D48), Auger & Hansen (D41). The panel list already marks D49 "Not cited". All three Objective 3 papers are uncited. If the top 3 should come from the thesis's own references, these are in the repo (verified on the page shown): Objective 1: Wang et al. 2023 (D39; p.3: "the value of K is taken as 5 following the 1/5 success rule"); Objective 2: Wang et al. 2024 (D25) and Lai et al. 2026 (D02) for Latin hypercube sampling; Objective 3: Zhang & Sanderson (D29), Lu et al. 2020 (D03), Wang et al. 2023 (D39). The one-fifth rule itself is cited to Rechenberg (1973), a book that is not in the repo and was not read. Please choose (question 2).

Why the others stay and the source caveats are as in v1: SOP 1 and SOP 2 papers are SMA papers that state the problem; SOP 3's papers state the fixed-parameter problem; D49 is a journal pre-proof, D45 a technical report, D42 the extended arXiv version, D48 the arXiv version, D41 a third-party-hosted copy. Check quotes and pages against the published versions before they go in the thesis.

## 3. Supporting phrases (verified)

### SOP 1

| Paper | Exact phrase | Page | Connection |
|---|---|---|---|
| Bei et al. (2024) (D36) | "It can be concluded that the probability of other individuals to abandon the current optimal solution for global search is very small, and it is simple to fall into the local optimal value and cannot jump out." | PDF p.6 (master p.1439) | Sa SMA, halos lahat ng agents ay nananatili sa current best, kaya na-stuck ang swarm sa local optimum. Ito ang single-leader problem ng SOP 1. |
| Conteh & Du (2025) (D20) | "Nevertheless, SMA often uses the best solution of the previous iteration, and as such, population diversity decreases, leading to early convergence." | PDF p.6 (master p.707) | Sinasabi nito na ang pag-depende ng SMA sa best solution ay nagpapababa ng diversity at nagdudulot ng early convergence, ang cause na binabanggit ng SOP 1. |
| Xiong et al. (2024) (D06) | "the entire population exhibits a tendency to converge towards the best slime mould individual Xb" | PDF p.9 (master p.159) | Sinasabi nito na hinihila ng one best individual na Xb ang buong population, at puwedeng ma-trap kung off-direction ang Xb; iisa lang ang reference point, same sa SOP 1. |

### Objective 1

| Paper | Exact phrase | Page | Connection |
|---|---|---|---|
| Bei et al. (2024) (D36) | "where, Xh is a randomly selected individual among the top 20 % of individuals (excluding the optimal individual Xbest ) after sorting by fitness value" | PDF p.6 (master p.1439) | Isang SMA variant para sa Kapur thresholding na pumipili ng isang leader nang random mula sa top group, gaya ng Objective 1 na pumipili ng isa sa top k. |
| Yin et al. (2022) (D10) | "There are five candidate solutions in the equilibrium pool. Four are the best candidate solutions found so far, and another is the average concentration (center location) of these four candidate solutions" | PDF p.4 (master p.291) | SMA hybrid na ang guide ay random na pinipili mula sa five-candidate pool (p.5: Xeq "is a randomly selected solution from the equilibrium pool"); pareho ang pool size sa k = 5, nasa loob ng SMA. Hindi stated dito ang equal probability; stated ito sa D49. |
| Faramarzi et al. (2020) (D49) | "Each particle in each iteration updates its concentration with random selection among candidates chosen with the same probability." | PDF p.7 (master p.1793) | Equal-probability na pagpili sa limang candidates bawat iteration: ito ang selection rule na w[j] = 1/k ng Objective 1 ng ESMA. |

### SOP 2

| Paper | Exact phrase | Page | Connection |
|---|---|---|---|
| Conteh & Du (2025) (D20) | "However, the standard initialization scheme of both classical and refined SMA only depends on the random uniform numbers that do not cover the search space entirely, which leads to poor convergence performance and low diversity of the population in the early stage of the optimization process." | PDF p.7 (master p.708) | Hindi nasasakop ng random uniform initialization ng SMA ang buong search space; ito ang coverage gap ng SOP 2. |
| Duan et al. (2025) (D31) | "However, the utilization of random initialization in SMA may lead to uneven population distribution, reduced diversity, and low population quality, thereby affecting the algorithm's convergence speed" | PDF p.4 (master p.977) | Ang random initialization sa SMA ay nagbibigay ng uneven na population, ang problem na sinasabi ng SOP 2. |
| Li, Bai & Gao (2021) (D24) | "Since population-based algorithms rely on random guessing during initialization, there are chances that a specific search may restrict the population to certain parts of the space. This can lead to premature convergence." | PDF p.5 (master p.802) | General metaheuristic evidence na puwedeng ma-confine ng random starts ang population sa isang parte lang ng space. |

### Objective 2

| Paper | Exact phrase | Page | Connection |
|---|---|---|---|
| Li, Bai & Gao (2021) (D24) | "Compared with the simple random sampling of the Monte Carlo simulation method, the Latin hypercube sampling method has a higher spatial coverage rate, and its essence is that the standard deviation of samples is smaller." | PDF p.4 (master p.801) | Mas mataas ang coverage ng Latin hypercube sampling kaysa simple random sampling: ito ang dahilan ng quasi-uniform initialization ng ESMA. |
| Jansen & Wegener (2001) (D45) | "accepts a child if its fitness is at least as large (in the case of maximization) as the fitness of its parent" | PDF p.2 (master p.1675) | Dine-define nito ang (1+1)EA rule na tumatanggap ng child na equal o mas mataas ang fitness, ang ≥ rule na ginagamit ng ESMA sa Objective 2 acceptance step. Tuloy ng abstract: "The (1 + 1)EA can pass a path of constant fitness and polynomial length in polynomial time." |
| Hu et al. (2024) (D44) | "The dimensions of the population are sorted in ascending order before executing the objective function" | PDF p.7 (master p.1659) | Isang thresholding paper na sine-sort ascending ang threshold dimensions bago i-evaluate, tulad ng ordered search ng ESMA. |

### SOP 3

| Paper | Exact phrase | Page | Connection |
|---|---|---|---|
| Deng & Liu (2023) (D08) | "However, the optimization process of SMA is nonlinear and highly complex, so the fixed value strategy is not suitable for the actual situation." | PDF p.4 (master p.223) | Hindi bagay sa nonlinear process ng SMA ang fixed parameter value (ang constant z): isang fixed-parameter problem ng SOP 3 (nakasulat din sa SOP 3 ang vb at vc). |
| Conteh & Du (2025) (D20) | "One of the SMAs' most deficient features is the overreliance on fixed exploration and exploitation balance" | PDF p.7 (master p.708) | Isa sa mga pangunahing weakness ng SMA ang fixed exploration-exploitation balance, ang stagnation cause na binabanggit ng SOP 3. |
| Zhang & Sanderson (2009) (D29) | "In addition, it clearly shows that there is no fixed control parameter setting suitable for various problems or even at different optimization stages of a single problem." | PDF p.1 (master p.931) | General principle (differential evolution): walang fixed setting na bagay sa lahat ng stages, kaya sinusuportahan nito ang pag-adapt ng control parameter. |

### Objective 3

| Paper | Exact phrase | Page | Connection |
|---|---|---|---|
| Doerr, Doerr & Lengler (2019) (D42) | "The one-fifth success rule is one of the best-known and most widely accepted techniques to control the parameters of evolutionary algorithms." | PDF p.1 (master p.1599) | Ang 1/5 success rule ay isang tinatanggap na control technique, ang basehan ng ps / exp((ps - 0.2)/0.8) rule ng ESMA. |
| Watanabe et al. (2023) (D48) | "Based on the 1/5-success rule [17], the (1+1)-CMA-ES with margin updates the step-size as" | PDF p.4 (master p.1781) | Ang step-size update na kasunod (Eq. 29) ay may exponential form na ginagamit ng ESMA para sa oscillation bound na a. |
| Auger & Hansen (2005) (D41) | "By increasing the population size the search characteristic becomes more global after each restart." | PDF p.1 (master p.1591) | Ang restart na nagpapalawak ng search ang pinakamalapit na precedent sa isang kick ng ESMA (a set to a_max) bago mag-stop. |

Other verified phrases used in section 4: D49 p.2 (abstract): "The search agents randomly update their concentration with respect to best-so-far solutions, namely equilibrium candidates"; D49 p.7: "using less than four candidates degrades the performance of the method in multimodal and composition functions but will improve the results in unimodal functions. More than four candidates will have the opposite effect."; D45 p.2: "The (1 + 1)EA can pass a path of constant fitness and polynomial length in polynomial time."; D08 p.5: "the core idea of this improvement is to employ the dynamic process of" z (the symbol is a math glyph in the PDF; the formula for z is read from the page, not quoted). No phrase is marked unverified.

**Re-check in v2 (2026-10-23).** All 18 quoted phrases in the tables above were searched again in the PDF text on the page given: 18 of 18 found. Three differ from the Markdown conversion only by a hyphenated line break (D10 p.4, D41 p.1, D48 p.4); they were found in the PDF text. The other phrases in this paragraph were found on the master pages shown (D49 p.2 and p.7, D45 p.2, D08 p.5).

**Added in v2** (searched in the PDF text on the page given):

| Paper | Exact phrase | Page | Used for |
|---|---|---|---|
| Wang et al. (2023) (D39) | "the value of K is taken as 5 following the 1/5 success rule" | PDF p.3 (master p.1519) | k = 5 and its link to the one-fifth rule (5.4) |
| Li, T. et al. (2025) (D09) | "is a randomly selected individual from the top three individuals in terms of fitness" | PDF p.7 (master p.245) | BWSMA leader rule (5.4) |
| Li, T. et al. (2025) (D09) | "is the number of offspring individuals that outperform the parent individuals after selecting the greedy mechanism" | PDF p.6 (master p.244) | BWSMA adaptive greedy mechanism built from success counts (5.4) |
| Conteh & Du (2025) (D20) | "this study uses a logistic chaotic sequence for initial population generation to enhance diversity" | PDF p.7 (master p.708) | iSMA initialization (1a, Table 4.9) |
| Bei et al. (2024) (D36) | "an initial population production method based on Logistic-Tent mapping" | PDF p.3 (master p.1436) | SMA-MLS initialization (Table 4.9) |

## 4. Comparisons with ESMA

ESMA below means the algorithm in the Oct 23 thesis (Sec 3.2.1, Fig 3.1; identical to the Oct 19 10PM pseudocode): N = 30, T = 100, k = 5; the leader L_sel is drawn from the top-k with equal probability and used in X_i(t+1) = L_sel + vb(W*XA - XB); thresholds sorted ascending; a move is accepted if S(new) >= S(old); a(t+1) = clamp(a(t) * exp((ps - 0.2)/0.8)); one kick (a <- a_max) before early stopping.

### 4a. SOP comparisons (problem, their solution, difference from ESMA)

**SOP 1: single leader**

| Paper | Problem it addressed | Their solution | Difference from ESMA |
|---|---|---|---|
| Bei et al. 2024 (D36) | In SMA almost no agent leaves the current best, so the search falls into a local optimum (p.6). | SMA-MLS adds a leadership position update: Xh is drawn at random from the top 20% of individuals, excluding the best, as a third branch next to the random re-initialization and the Xbest branch (Eq. 10, p.6); it also adds an adaptive combined mutation and a self-phagocytosis mechanism (highlights, p.1). | Pinapanatili ng ESMA ang first-branch update ng SMA para sa bawat agent (tinanggal ang vc at re-initialization branches) at pinapalitan ang leader term nito ng L_sel mula sa top 5 kasama ang best, equal probability. Walang extra branch, walang mutation, walang self-phagocytosis. Ang top group ni Bei ay 20% ng population at hindi kasama ang best; ang sa ESMA ay fixed k = 5 at kasama ang best. |
| Conteh & Du 2025 (D20) | SMA uses the best solution of the previous iteration, so diversity drops and it converges early (p.6). | iSMA adds a chaotic initialization strategy, enhanced opposition-based learning, orthogonal learning and a restart strategy (abstract, p.1). On p.6 the stated answer to this specific problem is the chaotic initialization strategy. | As read (abstract at p.6), hindi binabago ng iSMA kung aling solution ang gumagabay sa update; binabago ito ng ESMA gamit ang several leaders. Walang idinagdag na opposition-based o orthogonal learning ang ESMA. |
| Xiong et al. 2024 (D06) | The whole population converges toward the best individual Xb, which traps it if Xb is off-direction (p.9). | EISMA adds an elite learning operator that arithmetically hybridizes the best individual with an offset individual to improve its position, plus a new global search equation and dual mutation with adaptive selection (p.9; abstract). | Pinapanatili ng EISMA ang Xb bilang iisang guide pero ini-improve ito. Ang ESMA ay ikinakalat ang guidance sa top 5 sa halip na i-improve ang isang leader. |

**SOP 2: random initialization**

| Paper | Problem it addressed | Their solution | Difference from ESMA |
|---|---|---|---|
| Conteh & Du 2025 (D20) | SMA's random uniform initialization does not cover the search space (p.7). | A chaotic initialization strategy (CIS) generates a diverse starting population (abstract, p.1; p.6-7). | Gumagamit ang ESMA ng stratified (Latin-hypercube style) sampling: isang random permutation per dimension para may sariling stratum ang bawat agent, tapos sine-sort ascending ang thresholds. Walang ganitong stratum guarantee ang chaotic maps sa text na nabasa. |
| Duan et al. 2025 (D31) | Random initialization in SMA gives an uneven, less diverse, lower-quality population (p.4). | QCMSMA uses Bloch-sphere (quantum state) mapping for initialization with elite selection to ensure high-quality initial solutions (abstract; p.4). | Walang quantum mapping at walang elite-selection stage ang ESMA; ini-stratify lang nito ang start. Pagkatapos, pinapanatili nito ang coverage habang naghahanap gamit ang ordered search at >= acceptance, na hindi ginagawa ng D31. |
| Li, Bai & Gao 2021 (D24) | Random guessing can confine the population to parts of the space and cause premature convergence (p.5). | DLU (diagonal linear uniform) initialization samples a diagonal subspace instead of the whole space and considers the algorithm's update mechanism (abstract). | Sinasample ng ESMA ang buong space gamit ang strata (ang Latin hypercube idea, na nakalista sa D24 p.4 na may mas mataas na spatial coverage kaysa simple random sampling), hindi diagonal. General ang D24 (DE, PSO, CS, ABC), hindi SMA. |

**SOP 3: fixed parameters**

| Paper | Problem it addressed | Their solution | Difference from ESMA |
|---|---|---|---|
| Deng & Liu 2023 (D08) | The constant switch probability z is a fixed value that does not suit SMA's nonlinear process (p.4). | AGSMA makes z a nonlinear switch probability, z = 1/(2 + exp(-t/tmax)) (p.5), removes the random mutation from the search equation, adds greedy selection, an adaptive two-subpopulation grouping sized by average fitness, and a learning operator (p.4-5; abstract). | Ang z ng AGSMA ay fixed function ng iteration counter, kaya schedule pa rin ito. Tinatanggal ng ESMA ang z-gated re-initialization branch (thesis l.603, l.820) at ina-adapt ang bound a(t) bawat iteration mula sa accepted fraction, kaya tumutugon ito sa progress ng search. |
| Conteh & Du 2025 (D20) | Over-reliance on a fixed exploration-exploitation balance is one of SMA's most deficient features (p.7). | Enhanced opposition-based learning, orthogonal learning for the balance, and a restart strategy (abstract; p.7). | Added operators ang mga ito. Ang ESMA ay binabago ang control ng isang parameter (a) gamit ang success rule at nagdadagdag ng isang kick. |
| Zhang & Sanderson 2009 (D29) | No fixed control parameter setting suits all problems or all stages of one run (p.1). | JADE (differential evolution) adapts its control parameters: Table I (p.5) sets mu_CR = mu_F = 0.5, draws CR_i and F_i around them each generation and collects the successful values S_CR and S_F. | Ibang algorithm at ibang parameters (F, CR). Ina-adapt ng ESMA ang oscillation bound a ng SMA gamit ang 1/5-style rule sa accepted fraction; walang per-agent parameters. |

### 4b. Objective comparisons (similarities, our novelty, our improvement)

"Our improvement" uses only results in the Oct 23 thesis. Two test sets: DENTEX, 300 images x 20 runs (Tables 4.2 to 4.7), and BSDS500, 160 cases x 20 runs (Tables 4.8 to 4.12). In each per-objective table one ESMA component is replaced by another method's component and the other two are kept (l.842, l.928). Published SMA variants are re-implementations from the papers' equations (l.264, l.842), so their numbers depend on the thesis's documented assumptions. "Hit rate" is the share of runs that reach the exact Kapur optimum.

**Objective 1: multi-leader guidance**

| Paper | Similarities | Our novelty or difference | Our improvement (thesis) |
|---|---|---|---|
| Bei et al. 2024 (D36) | A leader is drawn at random from a top group of the sorted population, inside SMA, for Kapur thresholding. | ESMA draws from the top 5 including the best, for every agent, with probability 1/k, in SMA's own update; no extra branch, mutation or self-phagocytosis. | **Leader rule lang (Table 4.8): equivalent, hindi mas better.** 91.2% vs 90.6% hit rate, gap 0.00108 vs 0.00119, ESMA better / tie / worse 38 / 80 / 42, p = 0.499; ang SMA-MLS ang may bahagyang mas mababang Friedman rank (3.27 vs 3.34, l.1056). Whole algorithm (Table 4.11): 91.2% vs 68.6%, p < 0.001, pero kasama roon ang bawat ESMA component. Laban sa sariling rank-based weights ng ESMA: 93.1% vs 92.0% sa DENTEX (Table 4.2, p < 0.001); 91.2% vs 90.3% sa BSDS500 (Table 4.8, p = 0.008). Tingnan ang [Objective1_Defense_Notes](../../Objective1_Defense_Notes.md) at [ESMA_Results_and_Rankings](../../ESMA_Results_and_Rankings.md). |
| Yin et al. 2022 (D10) | SMA hybrid: the guide is a randomly selected solution from a five-candidate pool (four best-so-far plus their average), p.4-5. | ESMA's candidates are the current top 5 ranked each iteration, with no average and no memory of past bests, and the equal probability is explicit; EOSMA also adds greedy updates of personal and global bests and a difference mutation (abstract). | Leader pool ng EOSMA kapalit ng rule ng ESMA (Table 4.8): 90.0% vs 91.2%, gap 0.00142 vs 0.00108, 46 / 86 / 28, p = 0.043: mas better ang ESMA, malapit sa 0.05 edge. Hindi pinatakbo ang full EOSMA. |
| Faramarzi et al. 2020 (D49) | Each agent picks one of five equilibrium candidates with the same probability each iteration (p.7). | EO's pool holds the four best-so-far particles of the whole run plus their mean; ESMA uses the current top 5 and no mean. EO says fewer than four candidates helps unimodal and hurts multimodal functions, and more than four does the opposite (p.7). | Hindi na-compare sa thesis (hindi SMA ang EO). Na-fix ang k = 5 bago mag-test; patuloy na tumataas ang hit rate hanggang 95.6% sa k = 15 habang tumataas ang iterations mula 83.6 hanggang 90.7 (Table 4.6, l.1017), kaya hindi na-test para sa ESMA ang "four candidates" argument ng EO. |

**Objective 2: quasi-uniform initialization and ordered search**

| Paper | Similarities | Our novelty or difference | Our improvement (thesis) |
|---|---|---|---|
| Li, Bai & Gao 2021 (D24) | Space-filling initialization: LHS has a higher spatial coverage rate than simple random sampling (p.4). | ESMA adds ordered search (thresholds sorted ascending) and >= acceptance after the LHS-style start, so coverage is kept while searching. D24's own method (DLU) is a different sampler. | **Ang LHS mismo ay walang measurable na gain:** random initialization na may ordering at >= na pinanatili ay umabot sa 93.4% vs 93.1% (Table 4.3, p = 0.249). Ang buong population-handling package laban sa strict acceptance: 93.1% vs 89.7% sa DENTEX (p < 0.001), 91.2% vs 89.3% sa BSDS500 (Table 4.9, p < 0.001). Hindi na-test ang DLU. Tingnan ang [ESMA_Results_and_Rankings](../../ESMA_Results_and_Rankings.md). |
| Jansen & Wegener 2001 (D45) | The (1+1)EA accepts a child that is at least as fit as its parent; it can cross a constant-fitness path in polynomial time (p.2). | ESMA uses the same >= rule for a population of threshold vectors in SMA. The paper also shows the strict variant (1+1)*EA behaves oppositely on another function, so >= is not better in general; it matters on plateaus. | Ang equal-fitness moves ang pinakamalaking single step: +3.4 points kumpara sa strict improvement (89.7% to 93.1%, Table 4.3 at 4.7, p < 0.001). Ang dahilan sa thesis ay ang flat regions na dulot ng whole gray levels (l.613), hindi ang paper na ito, na hindi sini-cite ng thesis. Ang theory ay para sa (1+1) EAs sa pseudo-Boolean functions, hindi SMA. |
| Hu et al. 2024 (D44) | MGWO sorts the threshold dimensions ascending before evaluating the objective (p.7). | ESMA does the same (sort after initialization and after every move), so the ordering itself is not new. | Ordering: +1.4 points na may strict acceptance sa pareho (88.3% to 89.7%, Tables 4.3 at 4.7). Hindi ito claimed na improvement kumpara sa MGWO; ang pagkakaiba ay ang combination (LHS start, ordering, >= acceptance) sa SMA. |

Caution for Table 4.9 (BSDS500): ESMA beats the initialization strategies of six SMA variants (iSMA logistic 88.7%, QCMSMA Bloch sphere 89.0%, SMA-MLS Logistic-Tent 88.6%, MDHSMA 88.7%, HKTSMA 88.2%, standard SMA random 88.0%; all p <= 0.021). The thesis does not say whether ordering and >= acceptance are kept for those comparators. On DENTEX, random initialization with both kept equals ESMA (Table 4.3), so if they were kept the Table 4.9 gaps could not come from initialization alone. State this in the thesis before using Table 4.9 as evidence for Latin hypercube sampling.

**Objective 3: success-rate adaptive control**

| Paper | Similarities | Our novelty or difference | Our improvement (thesis) |
|---|---|---|---|
| Doerr, Doerr & Lengler 2019 (D42) | A success-based update of a control parameter (the one-fifth rule family, with an update strength F and a success rate); on LeadingOnes the best results are for F = 1 + o(1) and success rate 1/e (abstract, p.1). | ESMA applies a success rule to SMA's oscillation bound, with ps the fraction of N agents accepted each iteration and target 0.2, plus one kick. | Success rule vs fixed a sa ilalim ng parehong stopping: 93.1% vs 91.7% (Table 4.4, p = 0.009); vs fixed a sa full budget sa BSDS500: 91.2% vs 89.9%, p = 0.019 (Table 4.10). Vs sa naunang CR/PD rule na may early stopping: 93.1% vs 84.0% (p < 0.001) at 91.2% vs 84.3% (BSDS500, p < 0.001). Vs arctanh schedule ng standard SMA: 91.2% vs 88.3%, p = 0.053, hindi significant sa 0.05. Target 0.2 lang ang ginamit; walang test ng ibang targets sa thesis, at ang 1/e result ng paper ay para sa (1+1) EAs sa LeadingOnes, kaya ang 0.2 ay choice, hindi derived. Tingnan ang [ESMA_Results_and_Rankings](../../ESMA_Results_and_Rankings.md). |
| Watanabe et al. 2023 (D48) | (1+1)-CMA-ES with margin: sigma(t+1) = sigma(t) * exp((1/d_sigma) * (p_succ - p_target)/(1 - p_target)) (Eq. 29, p.4). | With d_sigma = 1 and p_target = 0.2 this is ESMA's a(t+1) = a(t) * exp((ps - 0.2)/0.8) (checked algebraically in v1). Watanabe smooths the success rate over iterations (Eq. 28, factor c_p) and sets the step size of one candidate; ESMA uses the raw accepted fraction of the population each iteration, clamps a to [0.05, 3.0], and adds the kick. | Hindi na-compare sa thesis, at hindi sini-cite ng thesis ang paper na ito. |
| Auger & Hansen 2005 (D41) | Restarts widen the search: IPOP-CMA-ES increases the population size at each restart (abstract, p.1); each restart samples a new start and sets the initial step size to (B - A)/2 (p.2). | ESMA's one kick sets a to a_max, resets the stall count and continues with the same population, then stops if it stalls again. | Ang kick: 93.1% vs 89.0% kapag wala ito (Table 4.4, p < 0.001, +4.1 points). Early stopping na may kick vs lahat ng 100 iterations: DENTEX 93.1% vs 94.0%, 16% fewer iterations, p = 0.014 (maliit pero significant na loss); BSDS500 91.2% vs 91.4%, 24% fewer evaluations (2,313 vs 3,030), p = 0.496 (equivalent). Ibang SMA restarts sa BSDS500 (Table 4.10): MDHSMA stagnation-triggered restart 87.8%, BWSMA stagnant replacement 87.5%; mas better ang ESMA, p < 0.001. Hindi na-compare ang IPOP. |

### 4c. Thesis head-to-head: the three closest competitors in Table 4.11

BSDS500, 160 cases, 20 runs each, maximum 3,030 evaluations per run (Table 4.11 and 4.12, l.1094-1118; full tables in [ESMA_Results_and_Rankings](../../ESMA_Results_and_Rankings.md)). The three nearest by Friedman rank are SMA-MLS, BWSMA and AGSMA. SMA-MLS (Bei) is an Objective 1 and SOP 1 top-3 paper and AGSMA (Deng & Liu) a SOP 3 top-3 paper; BWSMA is not in the top 3 of any item.

| Algorithm | Hit rate (%) | Mean gap | Mean evaluations | Runtime (ms) | Friedman rank | ESMA better / tie / worse | p | Hit rate at d = 5 |
|---|---|---|---|---|---|---|---|---|
| **ESMA** | **91.2** | **0.00108** | **2,313** | **14.7** | **1.50** | - | - | **83.1** |
| SMA-MLS (Bei et al. 2024) | 68.6 | 0.00225 | 3,015 | 68.9 | 2.33 | 99 / 47 / 14 | < 0.001 | 19.4 |
| BWSMA (Li, T. et al. 2025) | 74.4 | 0.00253 | 3,017 | 274.0 | 2.39 | 109 / 40 / 11 | < 0.001 | 40.8 |
| AGSMA (Deng & Liu 2023) | 29.0 | 0.00462 | 3,018 | 73.3 | 3.90 | 148 / 4 / 8 | < 0.001 | 0.4 |

At d = 2 and 3 ESMA, BWSMA and SMA-MLS are close (98.9 / 97.1 / 98.7% at d = 2); the gap opens with more thresholds (l.1118). The thesis does not repeat this comparison on the DENTEX images.

## 5. Novelty of ESMA

### 5.0 Short answer

- **What is new is the combination and its fit to SMA, not any single idea.** The thesis's own claim is "a unified, internally consistent enhancement of all three core SMA components within the algorithm's original architectural framework" (Sec 2.3, l.460). Each part has a precedent in another paper (5.4).
- **Against the original SMA:** ESMA replaces the single leader by a per-agent equal-probability draw from the top 5, drops the vc and random re-initialization branches, adds Latin hypercube start, ordered thresholds and >= acceptance, and replaces the fixed schedules by a success-rate rule with one kick and early stopping (5.2).
- **Against the top 3 papers:** the leader rule is equivalent to SMA-MLS's on BSDS500 (p = 0.499) and better than EOSMA's pool (p = 0.043); ordering and the >= rule are known ideas applied to SMA; the success-rate rule is a one-fifth-rule family update applied at population level to SMA's oscillation bound (5.3).
- **What the thesis measures as effective:** per-agent leader sampling, >= acceptance, ordering, and the kick. **Latin hypercube initialization had no measurable effect** on final accuracy (Table 4.3, p = 0.249; Sec 4.2.4).
- **Inspiration:** best fit is category 3, a mathematical or statistical concept (Latin hypercube stratification, the one-fifth success rule, the sorted-threshold form of Kapur's entropy). Category 1 does not fit as worded (the borrowed ideas come from other metaheuristics, inside the family), category 2 has no support. For three components (the >= rule, the kick, the exponential form of the update) the thesis does not say where the idea came from (5.5).

### 5.1 What the thesis claims

| Claim | Where |
|---|---|
| A unified three-component enhancement inside SMA's architecture "leaves a clear and unoccupied research position" | Sec 2.3, l.460 |
| SMA was chosen because its weaknesses can be fixed "without borrowing external operators from other algorithms" | Sec 2.3, l.565 |
| EOSMA is criticized for a pool "drawn from the Equilibrium Optimizer, an external algorithm" plus an extra parameter z = 0.5; ESMA draws from the current top k without an average | Sec 2.2.2, l.409 |
| Contributions named: verified modifications, an ablation method, an exact-optimum reference solver (dynamic programming, Sec 3.5), a component-level comparison with published SMA variants | Sec 1.4, l.248 |

The thesis has no section or paragraph headed "novelty" or "contribution of the study" for ESMA itself. Section 5 of this file can supply the text.

### 5.2 Against the original SMA

| Component | Original SMA (Sec 3.4.1) | ESMA (Sec 3.2.1) | Thesis evidence of effect | New relative to SMA? |
|---|---|---|---|---|
| Leader | Xb, the single best | L_sel from the top 5 with probability 1/k | 93.1% vs 88.4% for k = 1 and for the centroid (Table 4.2, p < 0.001); BSDS500 91.2% vs 86.7% (Table 4.8, p < 0.001) | Yes (design change) |
| Update structure | three branches (Xb branch, vc branch, random re-initialization with z) | one update for every agent; vc and re-initialization branches not used | not isolated; an optional z-gated exploration channel "did not improve results at T = 50" on the tuning set (l.872) | Yes; effect not measured alone |
| Initialization | random uniform | Latin Hypercube Sampling | 93.4% with random initialization vs 93.1% with LHS (Table 4.3, p = 0.249) | Yes in form; no measured effect |
| Threshold order | none | sorted ascending after init and every update | +1.4 points (Table 4.7) | Yes |
| Acceptance | none shown | accept if S(new) >= S(old) | +3.4 points over strict improvement (Table 4.7); BSDS500 91.2% vs 89.3% | Yes |
| Oscillation control | fixed z, iteration-based vb and vc | a(t) from the accepted fraction ps, target 0.2 | +1.4 points vs fixed a (Table 4.4, p = 0.009); vs arctanh schedule 91.2% vs 88.3% (p = 0.053) | Yes |
| Stopping | fixed T | early stopping with one kick | kick +4.1 points; 16% fewer iterations for -0.9 points (DENTEX) | Yes |
| Weight W, XA, XB, vb form | as in SMA | unchanged | - | No |

### 5.3 Against the top 3 papers of each objective

| Item | What the top 3 do | What ESMA adds or changes | Measured in the thesis |
|---|---|---|---|
| Objective 1 (Bei, Yin, Faramarzi) | Draw one guide at random from a top group: top 20% without the best plus extra mutation and self-phagocytosis (SMA-MLS); a pool of four best-so-far plus their average (EOSMA, EO) | Current top 5 including the best, equal probability, no average, no memory, no extra branch | Equivalent to SMA-MLS (p = 0.499), better than EOSMA pool (p = 0.043), better than BWSMA top-3 random (89.3%, p < 0.001) and rank-based weights (p = 0.008). EO not tested. |
| Objective 2 (Li, Jansen, Hu) | LHS for coverage; the (1+1)EA >= rule; sorting thresholds ascending | All three together inside SMA: LHS start, ordering after every move, >= acceptance | ordering +1.4, >= +3.4, LHS about 0 (Tables 4.3, 4.7). Comparators not isolated (see the caution under 4b). |
| Objective 3 (Doerr, Watanabe, Auger & Hansen) | One-fifth success rule and its exponential form for a step size; restart with a wider search | The success rule applied to the accepted fraction of the whole population, to the oscillation bound of SMA, with one kick and a stop on the second stall | Better than fixed a, CR/PD, MDHSMA restart, BWSMA stagnant replacement; not significantly better than SMA's arctanh schedule (p = 0.053); IPOP, Watanabe not tested. |

### 5.4 What is not new, and limits on the claim

- **Random draw from a top group.** SMA-MLS (D36 p.6), BWSMA ("a randomly selected individual from the top three individuals", D09 p.7), EOSMA (D10 p.4-5) and EO (equal probability among five candidates, D49 p.7) all do it. The thesis result is that ESMA's version is equivalent to SMA-MLS's, not better.
- **k = 5.** Taken from weighted-leader search (thesis l.805), where "the value of K is taken as 5 following the 1/5 success rule" (D39 p.3).
- **Sorting thresholds** is done in MGWO (D44 p.7); **>= acceptance** is the (1+1)EA rule (D45 p.2). The thesis cites neither.
- **Latin hypercube sampling in an SMA variant** already exists (MDHSMA, thesis l.417; D02) and in WOA (D25). ESMA uses plain per-dimension permutations; MDHSMA adds a logistic chaotic map and mirror pairing. The thesis's own result is that LHS did not change final accuracy.
- **Success-based control** exists: the one-fifth rule (D42 p.1), and in SMA the adaptive greedy mechanism of BWSMA, whose probability S is computed from counts of offspring that beat their parents (D09 p.6; the thesis adds a t/T scaling, l.411, which could not be read from the Markdown conversion of D09, so check the PDF). Table 4.10 compares only BWSMA's stagnant replacement, not this mechanism.
- **Restarts** exist in iSMA (D20 abstract), EMSMA and MDHSMA (thesis l.407, l.417). ESMA's kick differs in acting on the step bound, in being used once, and in stopping on the second stall.
- **"Without borrowing external operators from other algorithms" (l.565)** sits uneasily with the one-fifth rule (from evolution strategies) and with LHS (from sampling theory). They are concepts rather than operators, so the sentence can stand if it says so.
- **Scope of the evidence.** The comparison with published SMA variants is on 20 BSDS500 images with re-implementations; the DENTEX comparison is only against standard SMA and ESMA variants.

### 5.5 What inspired the novelty

Categories from the request: (1) borrowed from another algorithm outside the metaheuristic family, (2) inspired by a real-world experience or natural phenomenon, (3) derived from a mathematical formula or concept.

| Component | Source the thesis gives (location) | Category | Explanation |
|---|---|---|---|
| Equal-probability top-k leader draw | "Ensemble guidance theory from evolutionary computation" (Liang et al. 2006; Kaveh et al. 2022; Xiong et al. 2024; l.747); k = 5 from weighted-leader search (l.805, Table 3.3 l.860); equal probability reasoned from rank weights 5/15 to 1/15 sending one third to the best leader (l.599) and tuned (Table 3.3 l.862) | None fits cleanly. Borrowed from other metaheuristics (inside the family); the 1/k rule is a uniform distribution (3) chosen empirically. | Galing ito sa "ensemble guidance theory" ng evolutionary computation (Liang et al. 2006; Kaveh et al. 2022; Xiong et al. 2024). Kinuha ang k = 5 sa weighted-leader search (Wang et al. 2023), at ang equal probability ay inisip mula sa rank weights na 5/15 hanggang 1/15 na nagpapadala ng one third ng agents sa best leader, tapos na-tune sa Table 3.3. Kaya nag-inspire ito ng novelty: iisang Xb lang ang sinusundan ng standard SMA, kaya ikinalat ng ESMA ang guidance sa top 5. Sa DENTEX, 93.1% ang top-5 vs 88.4% ang k = 1 (Table 4.2). |
| Latin Hypercube Sampling | "drawn from the stratified-sampling literature (Li et al., 2021; Wang et al., 2024; Lai et al., 2026)" (l.403); formula X[i,j] = LB[j] + ((pi_j[i] - 1)/N + rand/N)(UB[j] - LB[j]) in the Objective 2 pseudocode (Sec 4.2.2, l.955) and the strata description (l.609) | **3** (statistical concept) | Galing sa stratified-sampling literature (Li et al. 2021; Wang et al. 2024; Lai et al. 2026). Sinasabi ng Li, Bai & Gao (D24 p.4) na mas mataas ang spatial coverage ng Latin hypercube sampling kaysa simple random sampling, kaya ginamit ito para mas sakop ng starting population ang space (SOP 2). Pero sa results, walang measurable effect ang LHS sa final accuracy (Table 4.3, p = 0.249). |
| Ordered thresholds | Kapur's entropy "depends only on the sorted threshold set" (l.609); constraint 0 <= t1 <= ... <= tk <= L-1 in the Kapur formula (Sec 3.4.1, l.776) | **3** (a property of the fitness formula) | Ang Kapur's entropy ay depende lang sa sorted threshold set (l.609), at may constraint na 0 <= t1 <= ... <= tk <= L-1 sa Kapur formula (Sec 3.4.1, l.776). Kaya sine-sort ascending ang thresholds sa ESMA, na nagbigay ng +1.4 points (Table 4.7). Ordering din ang ginagawa ng MGWO (D44 p.7), pero hindi ito sini-cite ng thesis. |
| >= acceptance | Whole gray levels make many nearby positions give the same fitness, so strict acceptance freezes agents (l.613, l.217); chosen because it gave a higher hit rate on both tuning halves (Table 3.3 l.864) | Not made clear: a problem-structure argument plus tuning, no source. Closest to 3, but no formula or concept is cited. | Dahil whole gray levels ang gamit, maraming magkakalapit na positions ang may parehong fitness, kaya kapag strict ang acceptance ay nag-freeze ang agents (l.613, l.217). Pinili ito dahil mas mataas ang hit rate sa dalawang tuning halves (Table 3.3). Ito ang pinakamalaking gain sa Objective 2: +3.4 points (Table 4.7). Walang source na binanggit ang thesis; ang Jansen & Wegener (D45) ay may parehong ≥ rule, pero hindi ito sini-cite ng thesis. |
| Success-rate rule | "the one-fifth success rule of evolution strategies (Rechenberg, 1973)" (Sec 3.2.1 l.623; Sec 3.4.1 l.755; Table 3.3 l.866); update formula a(t+1) = clamp(a(t) * exp((ps - 0.2)/0.8), a_min, a_max) (l.629) | **3** (a success-rate rule). Evolution strategies are a metaheuristic family, so category 1 ("outside the family") does not apply as worded. | Galing sa one-fifth success rule ng evolution strategies (Rechenberg, 1973), para palitan ang fixed switching parameter ng SMA (l.755). Ang ps ay ang accepted fraction ng N agents at 0.2 ang target, kaya ina-adjust ang a(t) bawat iteration. Sinusuportahan ito ng Doerr et al. 2019 (D42): ang one-fifth rule ay isa sa pinakakilalang techniques sa pag-control ng parameters ng evolutionary algorithms. |
| Exponential form and the 0.8 | Not stated. The thesis cites Rechenberg for the 0.2 target and the direction of change only. The closest published form in the repo is Watanabe et al. Eq. 29 (D48 p.4), which the thesis does not cite. | Not made clear | Hindi sinasabi ng thesis kung saan galing ang exponential form at ang 0.8; ang Rechenberg ay cino-cite lang para sa 0.2 target at sa direction ng change. Ang pinakamalapit na published form sa repo ay ang Eq. 29 ni Watanabe et al. (D48 p.4), pero hindi ito sini-cite ng thesis, kaya hindi malinaw ang inspiration. |
| Kick and early stopping | Chosen by tuning: "stopping without the kick lowered the hit rate" (Table 3.3 l.870; l.854). Restart ideas appear in iSMA, EMSMA and MDHSMA (l.403, l.407, l.417) but the thesis does not say the kick came from them. | Not made clear | Na-tune ito: bumaba ang hit rate kapag early stopping na walang kick (Table 3.3, l.870). Sa results, +4.1 points ang kick (Table 4.4 at 4.7). May restart ideas sa iSMA, EMSMA at MDHSMA, at ang IPOP-CMA-ES (D41) ay nagre-restart na nagpapalawak ng search, pero hindi sinasabi ng thesis na doon galing ang kick, kaya hindi malinaw ang inspiration. |

**Verdict: category 3 (a mathematical or statistical concept) fits best.** It supports Latin hypercube stratification (Sec 3.2.1 l.609; Sec 4.2.2 pseudocode), the one-fifth success rule (Sec 3.2.1 l.623-631; Table 3.3 l.866) and the sorted-threshold form of Kapur's entropy (Sec 3.4.1 l.776). Category 1 is partly right (the ideas come from other algorithms such as evolution strategies and leader-based PSO and SMA variants) but they all lie inside the metaheuristic family, and the thesis itself says it avoids external algorithms (l.565). Category 2 has no support: the only natural-phenomenon inspiration in the thesis is the slime mould that SMA already models (l.191, l.733); no ESMA change is justified by a natural phenomenon or real-world experience. The thesis does not state one overall inspiration; the table above is read from the separate justifications in Sec 3.2.1, 3.4.1, 3.4.2 and Table 3.3.

## 6. Open questions

1. **SOP 1 and the weight W.** SOP 1 blames W for being set from fitness relative to the single best Xb (l.208); Sec 3.4.1 says W uses the population best and worst, and ESMA keeps W. Reword SOP 1 to the single leader, or should W also change?
2. **Top 3 sources.** Keep the v1 picks, or replace the six uncited slots (Faramarzi, Jansen & Wegener, Hu, Doerr, Watanabe, Auger & Hansen) by papers the thesis cites (Section 2)? Also fix the Yin et al. citation: thesis cites the Arabian Journal paper, repo D10 is the Scientific Reports paper.
3. **SOP 2 literature.** The thesis now puts ordering and equal-fitness moves into SOP 2 and Objective 2 but cites no paper for them. D44 (sorted thresholds) and D45 (>= rule) in the repo could be cited.
4. **"Improving" vs "accepted".** Objective 3 (l.242) says improving agents; Sec 3.2.1 (l.625) counts accepted agents, which include equal-fitness moves. Choose one wording.
5. **Table 4.9 comparators.** Say whether ordering and >= acceptance are kept for the other variants' initialization (see 4b).
6. **Early stopping.** DENTEX shows a small significant loss against the full run (-0.9 points, p = 0.014); BSDS500 shows no difference (p = 0.496). Both are in the thesis; the Conclusion mentions the DENTEX loss only for the 16% iteration saving.
7. **Versions of papers.** D49 is a journal pre-proof; D41, D42, D45, D48 are not the typeset versions. Check quotes and pages against the published versions.
8. **Equations in D49.** The Markdown conversion misses most equations; use the PDF page.
9. **Evaluation set.** Full comparison with SMA variants is only on 20 BSDS500 images; DENTEX has only standard SMA and ESMA variants. Decide whether to say so in the novelty text.
10. **z.** Sec 3.4.1 (l.755) says the success rule replaces the fixed switching parameter; ESMA removes the z-gated branch instead (l.603, l.820). Align the wording.
11. **Novelty text.** The thesis has no explicit novelty statement; the "no external operators" sentence (l.565) needs the wording noted in 5.4.
12. **LHS.** It is in the title of Objective 2 and SOP 2 but shows no measurable effect (p = 0.249). Say how it is justified (spatial coverage at the start, d = 4 only; the thesis suggests it may matter at higher d, l.1187).
