<!-- converted from ESMA_Top3_Comparisons_v1.docx -->

# ESMA: top 3 supporting papers, phrases and comparisons (after the Oct 19 10PM pseudocode)
Based on ESMA_Pseudocode_Changes Oct 19 10PM.md / .pdf (the final version), the SOP and objective wording in the thesis (Slime Mould Algorithm (SMA).md, dated 2026-10-06) and ESMA_Panel_Revision_Papers.md. Page numbers are physical PDF pages of the repo copies (master page in brackets in the phrase tables). Every quoted phrase below was searched in the PDF text on the page given. Statements about ESMA come only from the pseudocode document; statements about a paper come only from the pages cited. Where something was not read or cannot be shown, it says so.
Contents
1. What changed in the pseudocode
1a. Oct 19 10PM version against the previous copy
1b. Before revision against after revision (unchanged by the 10PM version) and what each affects
1c. Wording that no longer matches the pseudocode
2. Top 3 papers per SOP and objective (updated)
3. Supporting phrases (verified)
SOP 1
Objective 1
SOP 2
Objective 2
SOP 3
Objective 3
4. Comparisons with ESMA
4a. SOP comparisons (problem, their solution, difference from ESMA)
4b. Objective comparisons (similarities, our novelty, our improvement)
5. Open questions
## 1. What changed in the pseudocode
### 1a. Oct 19 10PM version against the previous copy
The algorithm itself did not change. Four things changed:
- Kick step: "kick used; continue" became "reset stall count; kick used". This answers the earlier open question about the stall counter (Objective 3).
- Early-stopping row now gives BSDS500 results: 91.2% vs 91.4% hit rate (p = 0.50) with 2,313 vs 3,030 fitness evaluations (24% fewer); without the kick the hit rate was 89.3%. Before, it only said "about 24% fewer" on tuning images.
- Status changed from "being confirmed on BSDS500" to "final": on 20 BSDS500 images (160 cases) the revised ESMA reached the exact optimum in 91.2% of runs, ranked first among six SMA algorithms (Friedman 1.74), and was fastest (14.7 ms vs 17.5 ms for standard SMA).
- The code note no longer says "12 edits" (it says "the edits" in PATCH_sma_algorithms.txt).
### 1b. Before revision against after revision (unchanged by the 10PM version) and what each affects
| Step | Before | After | Objective | SOP |
| --- | --- | --- | --- | --- |
| Leader selection weights | w[j] = (k - j + 1) / 15 (leader 1: 33%, leader 5: 7%) | w[j] = 1/k (20% each) | 1 | 1 |
| Leader sampling | one leader drawn "with probability w[j]" | drawn "with equal probability" | 1 | 1 |
| Initialization header | Quasi-Uniform Initialization | Quasi-Uniform Initialization and Ordered Search (init code and ascending sort unchanged) | 2 | 2 |
| Acceptance of a moved agent | accept if S(new) > S(old) | accept if S(new) >= S(old) (equal-fitness moves allowed) | 2 | 2 (as proposed to be widened) |
| Control of a(t) | CR(t) / PD(t) feedback rule (needs h, gamma, delta, CR_max, PD) | ps(t) = accepted / N; a(t+1) = clamp(a(t) * exp((ps(t) - 0.2)/0.8), a_min, a_max) | 3 | 3 |
| Early stopping | break after P stalled iterations | after P: one kick (a <- a_max, stall count reset), break only if stalled again for P | 3 | 3 |
| Inputs / state | h, gamma, delta, CR_max; a_max = 1.0 | h, gamma, delta, CR_max removed; a_max = 3.0; "kick" state added | 3 | 3 |

Settings (both versions): N = 30, T = 100, k = 5, a(0) = 1.0, a_min = 0.05, P = 20.
### 1c. Wording that no longer matches the pseudocode
| Item | Current wording (thesis) | Mismatch with the pseudocode |
| --- | --- | --- |
| Objective 1 | "...through a fitness-weighted multi-leader guidance strategy" | Selection is now equal probability (1/k); there is no fitness or rank weighting. The panel list already proposes new wording. |
| Objective 2 | Latin Hypercube Sampling initialization only | The objective now also covers the ordered search and the >= acceptance step. |
| Objective 3 | "...based on real-time convergence rate and population diversity" | The rule now uses only the accepted fraction ps(t) (no CR, no PD) and adds one restart (kick) before stopping. |
| SOP 1 | Weight W set from fitness relative to a single global best Xb | The pseudocode still has "Update adaptive weight W[i]" unchanged; Objective 1 changes the leader (L_sel), not W. See open question 1. |
| SOP 2 | Random initialization only | Objective 2 now also acts during the search (ordered search, >= acceptance), which SOP 2 does not describe. Standard SMA has no acceptance step, so the >= rule is ESMA's own (panel list). |
| SOP 3 | z fixed at 0.03; vb and vc iteration-based | Only the bound a(t) of vb is adapted; the pseudocode has no z or vc. |

## 2. Top 3 papers per SOP and objective (updated)
Only one change was made: Objective 1. Yin et al. (D10) replaces Zhang & Sanderson (D29, JADE) in the top 3, because D10 is an SMA paper that uses the same five-candidate pool (selected at random, p.4-5) while JADE is a differential evolution paper; the list's own preference is SMA and metaheuristic papers. JADE stays in the other candidates and in the SOP 3 top 3. Faramarzi et al. (D49) is now in the repo and stays at #3. Please confirm the swap (open question 2). Every other top 3 was kept: each phrase still matches its item under the updated pseudocode (see section 3).
| Item | #1 | #2 | #3 | Change |
| --- | --- | --- | --- | --- |
| SOP 1 | Bei et al. 2024 (D36) | Conteh & Du 2025 (D20) | Xiong et al. 2024 (D06) | none |
| Objective 1 | Bei et al. 2024 (D36) | Yin et al. 2022 (D10) | Faramarzi et al. 2020 (D49) | D10 in, D29 out |
| SOP 2 | Conteh & Du 2025 (D20) | Duan et al. 2025 (D31) | Li, Bai & Gao 2021 (D24) | none; see open question 3 |
| Objective 2 | Li, Bai & Gao 2021 (D24) | Jansen & Wegener 2001 (D45) | Hu et al. 2024 (D44) | none |
| SOP 3 | Deng & Liu 2023 (D08) | Conteh & Du 2025 (D20) | Zhang & Sanderson 2009 (D29) | none |
| Objective 3 | Doerr et al. 2019 (D42) | Watanabe et al. 2023 (D48) | Auger & Hansen 2005 (D41) | none |

Why the others stay: SOP 1 and SOP 2 papers are SMA papers that state the problems SOP 1 and SOP 2 describe. SOP 3's three papers state the fixed-parameter problem; Lai et al. 2026 (D02, p.4, about the oscillation decay itself) would be closer for the oscillation bound but is an MDPI paper and stays an alternate, because the panel list had set the IEEE / ScienceDirect / ACM preference for the top 3. Objective 2 and Objective 3 papers match the unchanged acceptance rule and the success rule. For Objective 3, Okulewicz et al. 2022 (D47, restart management, p.14) is a possible alternate to Auger & Hansen; it was not read beyond its heading and has no phrase on the list.
Caveats on the sources: D49 is a journal pre-proof (not the typeset version), D45 a technical report, D42 the extended arXiv version, D48 the arXiv version, D41 a third-party-hosted copy. Check quotes and pages against the published versions before they go in the thesis.

## 3. Supporting phrases (verified)
### SOP 1
| Paper | Exact phrase | Page | Connection |
| --- | --- | --- | --- |
| Bei et al. (2024) (D36) | "It can be concluded that the probability of other individuals to abandon the current optimal solution for global search is very small, and it is simple to fall into the local optimal value and cannot jump out." | PDF p.6 (master p.1439) | In SMA nearly all agents stay with the current best, so the swarm gets stuck in a local optimum. This is the single-leader problem of SOP 1. |
| Conteh & Du (2025) (D20) | "Nevertheless, SMA often uses the best solution of the previous iteration, and as such, population diversity decreases, leading to early convergence." | PDF p.6 (master p.707) | States that SMA's reliance on the best solution lowers diversity and causes early convergence, the cause SOP 1 names. |
| Xiong et al. (2024) (D06) | "the entire population exhibits a tendency to converge towards the best slime mould individual Xb" | PDF p.9 (master p.159) | Says the whole population is pulled toward the one best individual Xb and can be trapped if Xb is off-direction; the same single reference point as SOP 1. |

### Objective 1
| Paper | Exact phrase | Page | Connection |
| --- | --- | --- | --- |
| Bei et al. (2024) (D36) | "where, Xh is a randomly selected individual among the top 20 % of individuals (excluding the optimal individual Xbest ) after sorting by fitness value" | PDF p.6 (master p.1439) | An SMA variant for Kapur thresholding that draws one leader at random from a top group, as Objective 1 draws one of the top k. |
| Yin et al. (2022) (D10) | "There are five candidate solutions in the equilibrium pool. Four are the best candidate solutions found so far, and another is the average concentration (center location) of these four candidate solutions" | PDF p.4 (master p.291) | SMA hybrid whose guide is picked at random from a five-candidate pool (p.5: Xeq "is a randomly selected solution from the equilibrium pool"); the same pool size as k = 5, inside SMA. Equal probability is not stated here; it is stated in D49. |
| Faramarzi et al. (2020) (D49) | "Each particle in each iteration updates its concentration with random selection among candidates chosen with the same probability." | PDF p.7 (master p.1793) | Equal-probability choice among five candidates each iteration: the selection rule w[j] = 1/k of ESMA's Objective 1. |

### SOP 2
| Paper | Exact phrase | Page | Connection |
| --- | --- | --- | --- |
| Conteh & Du (2025) (D20) | "However, the standard initialization scheme of both classical and refined SMA only depends on the random uniform numbers that do not cover the search space entirely, which leads to poor convergence performance and low diversity of the population in the early stage of the optimization process." | PDF p.7 (master p.708) | SMA's random uniform initialization does not cover the search space; this is the coverage gap of SOP 2. |
| Duan et al. (2025) (D31) | "However, the utilization of random initialization in SMA may lead to uneven population distribution, reduced diversity, and low population quality, thereby affecting the algorithm's convergence speed" | PDF p.4 (master p.977) | Random initialization in SMA gives an uneven population, the problem SOP 2 states. |
| Li, Bai & Gao (2021) (D24) | "Since population-based algorithms rely on random guessing during initialization, there are chances that a specific search may restrict the population to certain parts of the space. This can lead to premature convergence." | PDF p.5 (master p.802) | General metaheuristic evidence that random starts can confine the population to part of the space. |

### Objective 2
| Paper | Exact phrase | Page | Connection |
| --- | --- | --- | --- |
| Li, Bai & Gao (2021) (D24) | "Compared with the simple random sampling of the Monte Carlo simulation method, the Latin hypercube sampling method has a higher spatial coverage rate, and its essence is that the standard deviation of samples is smaller." | PDF p.4 (master p.801) | Latin hypercube sampling covers the space better than simple random sampling: the reason for ESMA's quasi-uniform initialization. |
| Jansen & Wegener (2001) (D45) | "accepts a child if its fitness is at least as large (in the case of maximization) as the fitness of its parent" | PDF p.2 (master p.1675) | Defines the (1+1)EA rule of accepting a child of equal or higher fitness, the ≥ rule ESMA uses in its Objective 2 acceptance step. The abstract continues: "The (1 + 1)EA can pass a path of constant fitness and polynomial length in polynomial time." |
| Hu et al. (2024) (D44) | "The dimensions of the population are sorted in ascending order before executing the objective function" | PDF p.7 (master p.1659) | A thresholding paper sorts threshold dimensions ascending before evaluating, as ESMA's ordered search does. |

### SOP 3
| Paper | Exact phrase | Page | Connection |
| --- | --- | --- | --- |
| Deng & Liu (2023) (D08) | "However, the optimization process of SMA is nonlinear and highly complex, so the fixed value strategy is not suitable for the actual situation." | PDF p.4 (master p.223) | SMA's fixed parameter value (the constant z) does not suit its nonlinear process: a fixed-parameter problem of SOP 3 (SOP 3 as written also names vb and vc). |
| Conteh & Du (2025) (D20) | "One of the SMAs' most deficient features is the overreliance on fixed exploration and exploitation balance" | PDF p.7 (master p.708) | SMA's fixed exploration-exploitation balance is a main weakness, the stagnation cause SOP 3 names. |
| Zhang & Sanderson (2009) (D29) | "In addition, it clearly shows that there is no fixed control parameter setting suitable for various problems or even at different optimization stages of a single problem." | PDF p.1 (master p.931) | General principle (differential evolution): no fixed setting suits all stages, which supports adapting the control parameter. |

### Objective 3
| Paper | Exact phrase | Page | Connection |
| --- | --- | --- | --- |
| Doerr, Doerr & Lengler (2019) (D42) | "The one-fifth success rule is one of the best-known and most widely accepted techniques to control the parameters of evolutionary algorithms." | PDF p.1 (master p.1599) | The 1/5 success rule is an accepted control technique, the basis of ESMA's ps / exp((ps - 0.2)/0.8) rule. |
| Watanabe et al. (2023) (D48) | "Based on the 1/5-success rule [17], the (1+1)-CMA-ES with margin updates the step-size as" | PDF p.4 (master p.1781) | The step-size update that follows (Eq. 29) has the exponential form ESMA uses for the oscillation bound a. |
| Auger & Hansen (2005) (D41) | "By increasing the population size the search characteristic becomes more global after each restart." | PDF p.1 (master p.1591) | A restart that widens the search is the nearest precedent for ESMA's single kick (a set to a_max) before stopping. |

Other verified phrases used in section 4: D49 p.2 (abstract): "The search agents randomly update their concentration with respect to best-so-far solutions, namely equilibrium candidates"; D49 p.7: "using less than four candidates degrades the performance of the method in multimodal and composition functions but will improve the results in unimodal functions. More than four candidates will have the opposite effect."; D45 p.2: "The (1 + 1)EA can pass a path of constant fitness and polynomial length in polynomial time."; D08 p.5: "the core idea of this improvement is to employ the dynamic process of" z (the symbol is a math glyph in the PDF; the formula for z is read from the page, not quoted). No phrase is marked unverified.
## 4. Comparisons with ESMA
ESMA below means the Oct 19 10PM pseudocode: N = 30, T = 100, k = 5; the leader L_sel is drawn from the top-k with equal probability and used in X_i(t+1) = L_sel + vb(W*XA - XB); thresholds sorted ascending; a move is accepted if S(new) >= S(old); a(t+1) = clamp(a(t) * exp((ps - 0.2)/0.8)); one kick (a <- a_max) before early stopping.
### 4a. SOP comparisons (problem, their solution, difference from ESMA)
SOP 1: single leader
| Paper | Problem it addressed | Their solution | Difference from ESMA |
| --- | --- | --- | --- |
| Bei et al. 2024 (D36) | In SMA almost no agent leaves the current best, so the search falls into a local optimum (p.6). | SMA-MLS adds a leadership position update: Xh is drawn at random from the top 20% of individuals, excluding the best, as a third branch next to the random re-initialization and the Xbest branch (Eq. 10, p.6); it also adds an adaptive combined mutation and a self-phagocytosis mechanism (highlights, p.1). | ESMA keeps SMA's one update and replaces its leader term by L_sel from the top 5 including the best, equal probability. No extra branch, no mutation, no self-phagocytosis. Bei's top group is 20% of the population and excludes the best; ESMA's is a fixed k = 5 and includes it. |
| Conteh & Du 2025 (D20) | SMA uses the best solution of the previous iteration, so diversity drops and it converges early (p.6). | iSMA adds a chaotic initialization strategy, enhanced opposition-based learning, orthogonal learning and a restart strategy (abstract, p.1). On p.6 the stated answer to this specific problem is the chaotic initialization strategy. | As read (abstract and p.6), iSMA does not change which solution guides the update; ESMA does, with several leaders. ESMA adds no opposition-based or orthogonal learning. |
| Xiong et al. 2024 (D06) | The whole population converges toward the best individual Xb, which traps it if Xb is off-direction (p.9). | EISMA adds an elite learning operator that arithmetically hybridizes the best individual with an offset individual to improve its position, plus a new global search equation and dual mutation with adaptive selection (p.9; abstract). | EISMA keeps Xb as the one guide but improves it. ESMA spreads guidance over the top 5 instead of improving one leader. |

SOP 2: random initialization
| Paper | Problem it addressed | Their solution | Difference from ESMA |
| --- | --- | --- | --- |
| Conteh & Du 2025 (D20) | SMA's random uniform initialization does not cover the search space (p.7). | A chaotic initialization strategy (CIS) generates a diverse starting population (abstract, p.1; p.6-7). | ESMA uses stratified (Latin-hypercube style) sampling: one random permutation per dimension gives each agent its own stratum, then thresholds are sorted ascending. Chaotic maps give no such stratum guarantee in the text read. |
| Duan et al. 2025 (D31) | Random initialization in SMA gives an uneven, less diverse, lower-quality population (p.4). | QCMSMA uses Bloch-sphere (quantum state) mapping for initialization with elite selection to ensure high-quality initial solutions (abstract; p.4). | ESMA has no quantum mapping and no elite-selection stage; it only stratifies the start. It then keeps coverage during the search with ordered search and >= acceptance, which D31 does not do. |
| Li, Bai & Gao 2021 (D24) | Random guessing can confine the population to parts of the space and cause premature convergence (p.5). | DLU (diagonal linear uniform) initialization samples a diagonal subspace instead of the whole space and considers the algorithm's update mechanism (abstract). | ESMA samples the whole space with strata (the Latin hypercube idea, which D24 p.4 lists as having higher spatial coverage than simple random sampling), not a diagonal. D24 is general (DE, PSO, CS, ABC), not SMA. |

SOP 3: fixed parameters
| Paper | Problem it addressed | Their solution | Difference from ESMA |
| --- | --- | --- | --- |
| Deng & Liu 2023 (D08) | The constant switch probability z is a fixed value that does not suit SMA's nonlinear process (p.4). | AGSMA makes z a nonlinear switch probability, z = 1/(2 + exp(-t/tmax)) (p.5), removes the random mutation from the search equation, adds greedy selection, an adaptive two-subpopulation grouping sized by average fitness, and a learning operator (p.4-5; abstract). | AGSMA's z is a fixed function of the iteration counter, so it is still a schedule. ESMA's pseudocode does not touch z; it adapts the bound a(t) every iteration from the accepted fraction, so it responds to search progress. |
| Conteh & Du 2025 (D20) | Over-reliance on a fixed exploration-exploitation balance is one of SMA's most deficient features (p.7). | Enhanced opposition-based learning, orthogonal learning for the balance, and a restart strategy (abstract; p.7). | These are added operators. ESMA changes the control of one parameter (a) by a success rule and adds one kick. |
| Zhang & Sanderson 2009 (D29) | No fixed control parameter setting suits all problems or all stages of one run (p.1). | JADE (differential evolution) adapts its control parameters: Table I (p.5) sets mu_CR = mu_F = 0.5, draws CR_i and F_i around them each generation and collects the successful values S_CR and S_F. | Different algorithm and parameters (F, CR). ESMA adapts SMA's oscillation bound a with a 1/5-style rule on the accepted fraction; no per-agent parameters. |

### 4b. Objective comparisons (similarities, our novelty, our improvement)
"Our improvement" uses only what your documents report. The only reported comparisons are ESMA against its own earlier version (Tables 4.10 to 4.12 are cited in the pseudocode document but their numbers are not in it) and the overall BSDS500 result (91.2% exact-optimum runs, first of six SMA algorithms with Friedman 1.74, 14.7 ms vs 17.5 ms for standard SMA). No head-to-head test against any paper below is in your documents, so none is claimed.
Objective 1: multi-leader guidance
| Paper | Similarities | Our novelty or difference | Our improvement |
| --- | --- | --- | --- |
| Bei et al. 2024 (D36) | A leader is drawn at random from a top group of the sorted population, inside SMA, for Kapur thresholding. | ESMA draws from the top 5 including the best, every agent, with probability 1/k, in SMA's own update; no extra branches, mutation or self-phagocytosis. | Over its own earlier rank weights: equal probability gave a higher hit rate (Table 4.10; numbers not in the document). Over SMA-MLS: not tested in your documents. |
| Yin et al. 2022 (D10) | SMA hybrid: the guide is a randomly selected solution from a five-candidate pool (four best-so-far plus their average), p.4-5. | ESMA's candidates are the current top 5 ranked each iteration, with no average and no memory of past bests, and the equal probability is explicit; EOSMA also adds greedy updates of personal and global bests and a difference mutation (abstract). | Not tested against EOSMA. ESMA is simpler (one extra rule, no mean candidate); whether it is better is not shown. |
| Faramarzi et al. 2020 (D49) | Each agent picks one of five equilibrium candidates with the same probability each iteration (p.7). | EO's pool holds the four best-so-far particles of the whole run plus their arithmetic mean; ESMA uses the current top 5 and no mean. EO says fewer than four candidates helps unimodal and hurts multimodal functions, and more than four does the opposite (p.7). | EO is a general optimizer, not SMA. ESMA's use is in SMA for OPG thresholding. EO p.7 is a published argument about the number of candidates (4 plus a mean); it does not prove k = 5 for ESMA. |

Objective 2: quasi-uniform initialization and ordered search
| Paper | Similarities | Our novelty or difference | Our improvement |
| --- | --- | --- | --- |
| Li, Bai & Gao 2021 (D24) | Space-filling initialization: LHS has a higher spatial coverage rate than simple random sampling (p.4). | ESMA adds ordered search (thresholds sorted ascending) and >= acceptance after the LHS-style start, so coverage is kept while searching, not only at the start (panel reason, Table 4.11). D24's own method (DLU) is a different sampler. | Over its own strict > acceptance: Table 4.11 (numbers not in the document). Not compared with DLU. |
| Jansen & Wegener 2001 (D45) | The (1+1)EA accepts a child that is at least as fit as its parent; it can cross a constant-fitness path in polynomial time (p.2). | ESMA uses the same >= rule for a population of threshold vectors in SMA. The paper also shows the strict variant (1+1)*EA behaves oppositely on another function, so >= is not better in general; it matters only on plateaus. | The reason for >= in ESMA is the authors' own (agents keep moving across equal-segmentation positions). The theory is for (1+1) EAs on pseudo-Boolean functions, not SMA. |
| Hu et al. 2024 (D44) | MGWO sorts the threshold dimensions ascending before evaluating the objective (p.7). | ESMA does the same (sort after initialization and after every move), so the ordering itself is not new. | Not a claimed improvement. The difference is the combination: ordered search with LHS-style start and >= acceptance in SMA. |

Objective 3: success-rate adaptive control
| Paper | Similarities | Our novelty or difference | Our improvement |
| --- | --- | --- | --- |
| Doerr, Doerr & Lengler 2019 (D42) | A success-based update of a control parameter (the one-fifth rule family, with an update strength F and a success rate); on LeadingOnes the best results are for F = 1 + o(1) and success rate 1/e (abstract, p.1). | ESMA applies a success rule to SMA's oscillation bound, with ps the fraction of N agents accepted each iteration and target 0.2, plus one kick. | Over its own earlier CR/PD rule: no h, gamma, delta, CR_max or PD (Table 4.12; numbers not in the document). The paper's optimum (1/e) is a result for the (1+1) EA on LeadingOnes; it is not proven for SMA, so 0.2 is a choice, not derived. |
| Watanabe et al. 2023 (D48) | (1+1)-CMA-ES with margin: sigma(t+1) = sigma(t) * exp((1/d_sigma) * (p_succ - p_target)/(1 - p_target)) (Eq. 29, p.4). | With d_sigma = 1 and p_target = 0.2 this is ESMA's a(t+1) = a(t) * exp((ps - 0.2)/0.8) (checked algebraically). The update is the same in form. | Differences: Watanabe smooths the success rate over iterations (Eq. 28, factor c_p) and uses it for a single candidate's step size; ESMA uses the raw accepted fraction of the population each iteration, clamps a to [0.05, 3.0], and adds the kick. Both count an equal-fitness result as a success (their <=, ESMA's >=). |
| Auger & Hansen 2005 (D41) | Restarts widen the search: IPOP-CMA-ES increases the population size at each restart (abstract, p.1); each restart samples a new start and sets the initial step size to (B - A)/2 (p.2). | ESMA's one kick sets a to a_max, resets the stall count and continues with the same population, then stops if it stalls again. | Their goal is solution quality on multimodal functions; ESMA's goal is fewer evaluations: on 20 BSDS500 images the kick matched the full 100 iterations (91.2% vs 91.4%, p = 0.50) with 24% fewer evaluations (2,313 vs 3,030), and without the kick the hit rate fell to 89.3%. This is ESMA's own result, not a comparison with IPOP. |


## 5. Open questions
- SOP 1 and the weight W. SOP 1 blames the weight W set from fitness relative to the single best Xb; the pseudocode still updates W as before and Objective 1 changes only the leader. Should SOP 1 be reworded to the single leader, or should W also change?
- Objective 1 top 3. Do you accept replacing Zhang & Sanderson (JADE) with Yin et al. (EOSMA)? JADE stays as an alternate. The panel list had a publisher preference (IEEE / ScienceDirect / ACM); Yin et al. is in Scientific Reports (Nature Portfolio).
- SOP 2 scope. The three SOP 2 papers cover initialization only; none shows that unordered or equal-fitness-rejecting search updates hurt. Decide whether to widen SOP 2 (panel list issue) or move the ordered search and >= rule elsewhere; Jansen & Wegener (D45) could then support the widened problem.
- ps counts accepted, not improved. The pseudocode says accepted / N (so equal-fitness moves count), while the explanation says "more than one in five agents improving". Watanabe counts equal fitness as success too, so "accepted" is defensible; choose one wording.
- Evaluation set. The 10PM results are on 20 BSDS500 images; the thesis scope is dental OPG with 300 DENTEX images. Will the full evaluation be repeated on DENTEX, and which six SMA algorithms were ranked?
- Tables 4.10 to 4.12 are cited as evidence for equal probability, the >= rule and the success rule, but their numbers are not in your documents; the "our improvement" cells cannot quote them until you supply them.
- Versions. D49 is a journal pre-proof; D41, D42, D45 and D48 are not the typeset versions; confirm which to cite and check pages against the published versions.
- Equations in D49. The Markdown conversion of D49 is missing most equations (the PDF text layer has none); use the PDF page for formulas.