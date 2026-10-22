# Graph Report - SMA_Support  (2026-10-23)

## Corpus Check
- 75 files · ~1,053,848 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 513 nodes · 600 edges · 52 communities (37 shown, 15 thin omitted)
- Extraction: 89% EXTRACTED · 11% INFERRED · 0% AMBIGUOUS · INFERRED: 65 edges (avg confidence: 0.79)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- SMA Variant Papers
- Latin Hypercube and Thresholding
- ESMA Lin and Tang Variants
- PSO and Parameter Control Theory
- One-Fifth Rule and Adaptive Control
- Top-3 Comparisons v2
- Placement Log and Evidence
- Plateaus and Pseudocode Revision
- iSMA Chaotic Initialization
- Thesis Fix Suggestions
- GWO and WOA
- Panel Papers D40-D49
- Standard vs Enhanced Ranking
- Elitist and EOSMA
- Thesis Review Issues
- CLPSO and Benchmarks
- Weighted-Leader Search
- Self-Adapting PSO and AGSMA
- Uncited Papers and iSMA Fix
- Dental Guidelines and Survey
- Weighted SMA and EISMA
- SOP and LHS Wording Fixes
- Objective 1 Leader Papers
- Results Compilation
- Per-Image Entropy Gains
- Low-Discrepancy Initialization
- Initialization Review
- QCMSMA
- LASMA Feature Selection
- Objective 3 Uncited Papers
- Equilibrium Optimizer
- Bitewing Caries Detection
- HKTSMA
- RP172 Citation Fix
- JADE
- SMA Update Rule Fix
- Abdel-Basset Fix
- ESMA-RC Labeling
- IPOP Restart
- Early Childhood Caries
- DOH and Caloocan Surveys
- Minor Concept 41
- Minor Concept 42
- Minor Concept 43
- Minor Concept 45
- Minor Concept 46
- Minor Concept 47
- Minor Concept 49
- Minor Concept 50
- Minor Concept 51

## God Nodes (most connected - your core abstractions)
1. `Deduplicated collection (98 originals -> 39 unique, now 49 documents D01-D49)` - 41 edges
2. `ESMA top 3 papers, comparisons and novelty v2 (matched to Oct 23 thesis)` - 27 edges
3. `ESMA Panel Revision: Changes and Top Supporting Papers` - 17 edges
4. `Enhanced vs Standard SMA ranked comparison (100 images)` - 12 edges
5. `ESMA (N=30, T=100, k=5, 1/k leader, sorted thresholds, >= acceptance, success-rate a(t), one kick)` - 12 edges
6. `ESMA (Enhanced Slime Mould Algorithm)` - 12 edges
7. `Papers D40-D48 added 2026-10-19, D49 supplied later; not in the duplicate-removal run` - 10 edges
8. `Thesis citation check: none of D40-D48 is cited in the thesis (2026-10-06 version)` - 10 edges
9. `ESMA (proposed Enhanced Slime Mould Algorithm)` - 10 edges
10. `How the supporting literature connects to the SMA thesis` - 9 edges

## Surprising Connections (you probably didn't know these)
- `(1+1)EA accepting children of at least equal fitness` --semantically_similar_to--> `Objective 2: ordered search with >= acceptance of equal-fitness moves`  [INFERRED] [semantically similar]
  01_Deduplicated/2001_Jansen_Plateaus_Equal_Fitness_Acceptance.pdf → 07_ESMA_Revision/pseudocode/ESMA_Pseudocode_Changes_v2_2026-10-19_final.md
- `Kennedy & Eberhart 1995 Particle Swarm Optimization` --conceptually_related_to--> `Standard Slime Mould Algorithm (Li et al. 2020)`  [INFERRED]
  01_Deduplicated/1995_Kennedy_Particle_Swarm_Optimization.pdf → 08_Thesis/Slime Mould Algorithm (SMA) Oct 23 11PM Thesis Paper.md
- `Converted: SMA_Supporting_Evidence` --shares_data_with--> `How the supporting literature connects to the SMA thesis`  [INFERRED]
  graphify-out/converted/SMA_Supporting_Evidence_b746d5fa.md → 05_Summary/SMA_Thesis_Connection_Summary.md
- `Novelty of ESMA: combination inside SMA` --semantically_similar_to--> `Novelty of ESMA: the combination inside SMA, not any single idea`  [INFERRED] [semantically similar]
  graphify-out/converted/ESMA_Top3_Comparisons_v2_c2bf466a.md → 07_ESMA_Revision/comparisons/ESMA_Top3_Comparisons_v2.md
- `Classification of parameter control (deterministic, adaptive, self-adaptive)` --conceptually_related_to--> `Objective 3: success-rate adaptive control`  [INFERRED]
  01_Deduplicated/1999_Eiben_Parameter_Control_EAs.pdf → 08_Thesis/Slime Mould Algorithm (SMA) Oct 23 11PM Thesis Paper.md

## Hyperedges (group relationships)
- **ESMA objectives 1-3 addressing SOP 1-3** — 05_summary_thesis_review_2026_10_21_esma, 05_summary_thesis_review_2026_10_21_objective_1_leader_selection, 05_summary_thesis_review_2026_10_21_objective_2_lhs_ordering_equal_fitness, 05_summary_thesis_review_2026_10_21_objective_3_success_rate_rule, 05_summary_thesis_review_2026_10_21_sop1_single_leader, 05_summary_thesis_review_2026_10_21_sop2_random_init, 05_summary_thesis_review_2026_10_21_sop3_fixed_scheduling [EXTRACTED 1.00]
- **Uncited papers supporting ESMA design components** — 05_summary_thesis_review_2026_10_21_faramarzi_2020, 05_summary_thesis_review_2026_10_21_jansen_wegener_2001, 05_summary_thesis_review_2026_10_21_hu_2024, 05_summary_thesis_review_2026_10_21_doerr_2019, 05_summary_thesis_review_2026_10_21_watanabe_2023, 05_summary_thesis_review_2026_10_21_auger_hansen_2005, 05_summary_thesis_review_2026_10_21_eiben_1999 [EXTRACTED 1.00]
- **ESMA three revised objectives (multi-leader, ordered search with >= acceptance, success-rate control)** — 07_esma_revision_pseudocode_esma_pseudocode_changes_v2_2026_10_19_final_equal_probability_leader_selection, 07_esma_revision_pseudocode_esma_pseudocode_changes_v2_2026_10_19_final_equal_fitness_acceptance, 07_esma_revision_pseudocode_esma_pseudocode_changes_v2_2026_10_19_final_success_rate_control, 07_esma_revision_pseudocode_esma_pseudocode_changes_v2_2026_10_19_final_early_stopping_with_kick [EXTRACTED 0.95]
- **Objective 3 top-3 papers (Doerr, Watanabe, Auger & Hansen) all uncited in thesis** — 07_esma_revision_comparisons_esma_top3_comparisons_v2_doerr_2019_one_fifth_rule, 07_esma_revision_comparisons_esma_top3_comparisons_v2_watanabe_2023_cma_es_margin, 07_esma_revision_comparisons_esma_top3_comparisons_v2_auger_hansen_2005_ipop_cma_es [EXTRACTED 0.95]
- **Random guide drawn from a top group (SMA-MLS, EOSMA, Equilibrium Optimizer, JADE) precedents for Objective 1** — 07_esma_revision_comparisons_esma_top3_comparisons_v2_bei_2024_sma_mls, 07_esma_revision_comparisons_esma_top3_comparisons_v2_yin_2022_eosma, 07_esma_revision_comparisons_esma_top3_comparisons_v2_faramarzi_2020_equilibrium_optimizer, 07_esma_revision_comparisons_esma_top3_comparisons_v2_zhang_sanderson_2009_jade [INFERRED 0.85]
- **Adaptive parameter control methods for evolutionary and swarm algorithms** — 01_deduplicated_2009_zhang_jade_adaptive_parameter_control_of_f_and_cr, 01_deduplicated_2009_aine_adaptive_parameter_control_quality_time_adaptive_parameter_control_framework, 01_deduplicated_2020_lu_closed_loop_parameter_control_closed_loop_parameter_control_clpc, 01_deduplicated_2019_doerr_self_adjusting_mutation_one_fifth_self_adjusting_mutation_rate [INFERRED 0.75]
- **Nature-inspired population metaheuristics (GWO, WOA, EO, SMA)** — 01_deduplicated_2020_li_sma_original_slime_mould_algorithm [INFERRED 0.75]
- **Distribution-learning evolution strategies (CMA-ES, IPOP, one-fifth rule)** — 01_deduplicated_2005_auger_restart_cmaes_ipop_ipop_cma_es, 01_deduplicated_2004_kern_learning_probability_distributions_eas_one_fifth_success_rule, 01_deduplicated_2019_doerr_self_adjusting_mutation_one_fifth_one_fifth_success_rule [INFERRED 0.75]
- **Improved SMA variants addressing premature convergence** — 01_deduplicated_2021_tang_modified_sma_msma, 01_deduplicated_2022_kaveh_isma_elitist_isma_kaveh, 01_deduplicated_2023_deng_agsma_adaptive_grouping_agsma, 01_deduplicated_2023_li_psmade_de_powell_psmade, 01_deduplicated_2023_zhang_sma_csa_cauchy_annealing_sma_csa, 01_deduplicated_2024_li_hktsma_hktsma [INFERRED 0.85]
- **Diversity-oriented population initialization strategies** — 01_deduplicated_2024_wang_lhs_woa_xray_thresholding_cos_sampling_initialization_cosi_from_latin_hypercube_sampling, 01_deduplicated_2026_lai_mdhsma_microgrid_dispatch_chaotic_bimodal_mirrored_latin_hypercube_sampling_initialization, 01_deduplicated_2025_conteh_isma_chaotic_orthogonal_chaotic_initialization_strategy_cis, 07_esma_revision_pseudocode_esma_pseudocode_changes_v2_2026_10_19_final_latin_hypercube_style_quasi_uniform_initialization_permutation_per_dimension [INFERRED 0.85]
- **Stagnation detection and restart/replacement mechanisms** — 01_deduplicated_2025_li_bwsma_best_worst_management_stagnant_replacement_mechanism, 01_deduplicated_2025_conteh_isma_chaotic_orthogonal_restart_strategy_rs, 01_deduplicated_2026_lai_mdhsma_microgrid_dispatch_state_aware_stagnation_handling_framework, 07_esma_revision_pseudocode_esma_pseudocode_changes_v2_2026_10_19_final_early_stopping_with_one_kick_a_set_to_a_max_stall_count_reset [INFERRED 0.75]
- **Differential evolution operators hybridized into metaheuristics** — 01_deduplicated_2024_xiong_eisma_multiple_strategies_dual_differential_mutation_search, 01_deduplicated_2026_lai_mdhsma_microgrid_dispatch_history_driven_adaptive_differential_evolution [INFERRED 0.75]

## Communities (52 total, 15 thin omitted)

### Community 0 - "SMA Variant Papers"
Cohesion: 0.06
Nodes (44): Papers D40-D48 added 2026-10-19, D49 supplied later; not in the duplicate-removal run, D02 Lai et al. 2026 MDHSMA (LHS + chaotic init in SMA-DE hybrid), D03 Lu et al. 2020 Adaptive online data-driven closed-loop parameter control (CLPC), D05 Li et al. 2023 PSMADE (SMA + DE + Powell), D06 Xiong et al. 2024 EISMA improved SMA multiple strategies, D08 Deng and Liu 2023 AGSMA adaptive grouping SMA, D09 Li et al. 2025 BWSMA best-worst management SMA, D10 Yin et al. 2022 EOSMA equilibrium optimizer SMA (+36 more)

### Community 1 - "Latin Hypercube and Thresholding"
Cohesion: 0.07
Nodes (30): Adaptive global search (GS), All-dimensional neighborhood mechanism (ADN), CAGWOA, COS sampling initialization (COSI) from Latin hypercube sampling, Improved Latin hypercube sampling initialization-based whale optimization algorithm for COVID-19 X-ray multithreshold image segmentation, Kapur's entropy multi-threshold image segmentation, Adaptive greedy mechanism, AlexNet and Inception-v3 caries classification (+22 more)

### Community 2 - "ESMA Lin and Tang Variants"
Cohesion: 0.06
Nodes (12): Enhanced Slime Mould Algorithm for Multilevel Thresholding Image Segmentation Using Entropy Measures (Lin 2021), Minimum cross-entropy fitness, A Modified Slime Mould Algorithm for Global Optimization (Tang 2021), Engineering design optimization problems, Multi-Level Thresholding Image Segmentation Based on Improved SMA and Symmetric Cross-Entropy (Jiang 2023), Segmentation quality metrics PSNR SSIM FSIM, Symmetric cross-entropy, Improved SMA based on hybrid strategy optimization of Cauchy mutation and simulated annealing (Zhang 2023) (+4 more)

### Community 3 - "PSO and Parameter Control Theory"
Cohesion: 0.09
Nodes (26): Kennedy & Eberhart 1995 Particle Swarm Optimization, Eiben, Hinterding & Michalewicz 1999 Parameter Control in Evolutionary Algorithms, Controlling parameter values of an evolutionary algorithm while it solves the problem, Classification of parameter control (deterministic, adaptive, self-adaptive), Thesis draft Oct 21 11PM (ESMA for dental OPG segmentation), ESMA (Enhanced Slime Mould Algorithm), Objective 2: Quasi-Uniform Initialization and Ordered Search (LHS, ordered thresholds, equal-fitness moves), One-Fifth Success Rule (Rechenberg 1973) (+18 more)

### Community 4 - "One-Fifth Rule and Adaptive Control"
Cohesion: 0.10
Nodes (21): Adaptive parameter control of EAs to improve quality-time trade-off (Aine 2009), Adaptive parameter control framework, Meta-reasoning, Probabilistic profiling, Traveling salesman and standard cell placement, Self-Adjusting Mutation Rates with Provably Optimal Success Rules (Doerr 2019), (1+1) EA, LeadingOnes (+13 more)

### Community 5 - "Top-3 Comparisons v2"
Cohesion: 0.13
Nodes (23): ESMA top 3 papers, comparisons and novelty v2 (matched to Oct 23 thesis), Auger & Hansen 2005 IPOP-CMA-ES restart (D41), Bei et al. 2024 SMA-MLS (D36), Conteh & Du 2025 iSMA (D20), Deng & Liu 2023 AGSMA (D08), Doerr, Doerr & Lengler 2019 one-fifth success rule (D42), Duan et al. 2025 QCMSMA (D31), ESMA (N=30, T=100, k=5, 1/k leader, sorted thresholds, >= acceptance, success-rate a(t), one kick) (+15 more)

### Community 6 - "Placement Log and Evidence"
Cohesion: 0.12
Nodes (19): Placement Log (why each PDF is in each folder), D40-D48 papers added 2026-10-19 from panel list, Evidence strength labels (Strong/Moderate direct, indirect), SOP1 folder: single-leader dependence evidence (21 docs), How the supporting literature connects to the SMA thesis, Collection: 98 PDFs reduce to 49 unique documents, 255 evidence passages, D02 Lai et al. symmetry-guided differential hybrid SMA (LHS + stagnation control + elite guide), D03 closed-loop parameter control from diversity and convergence feedback (+11 more)

### Community 7 - "Plateaus and Pseudocode Revision"
Cohesion: 0.13
Nodes (16): Jansen & Wegener 2001 EAs: coping with plateaus of constant fitness and rejecting equal-fitness strings, Plateaus of constant fitness (path of constant fitness crossed in polynomial time), (1+1)EA accepting children of at least equal fitness, Strict-acceptance variant (1+1)*EA (rejects equal fitness), ESMA top 3 papers, phrases and comparisons v1 (Oct 19), Oct 19 10PM pseudocode changes (before vs after revision), Thesis wording that no longer matches the pseudocode, ESMA Pseudocode: Before and After the Panel Revision (final) (+8 more)

### Community 8 - "iSMA Chaotic Initialization"
Cohesion: 0.10
Nodes (20): Chaotic Initialization Strategy (CIS), Enhanced Opposition-Based Learning (eOBL), Enhanced slime mould algorithm with chaotic and orthogonal optimization-based learning for malaria severity prediction, iSMA, Orthogonal Learning (OL), Restart Strategy (RS), RF-iSMA-SVM malaria severity model, An Enhanced Slime Mould Algorithm Based on Best-Worst Management for Numerical Optimization Problems (+12 more)

### Community 9 - "Thesis Fix Suggestions"
Cohesion: 0.11
Nodes (18): Thesis Fix Suggestions 2026-10-22, Auger and Hansen 2005 IEEE CEC, Doerr et al. 2019 GECCO, Eiben et al. 1999 IEEE TEVC, Faramarzi et al. 2020 Equilibrium Optimizer, Fix 24: citation table for ESMA design components, Fix types: Replace, Decide, Needs you, Hu et al. 2024 Biomimetics (+10 more)

### Community 10 - "GWO and WOA"
Cohesion: 0.15
Nodes (14): Grey Wolf Optimizer (Mirjalili 2014), Engineering design problems, Leadership hierarchy alpha beta delta omega, The Whale Optimization Algorithm (Mirjalili 2016), Spiral position update, Structural design problems, HSMA_WOA hybrid SMA-WOA for chest X-ray image segmentation (Abdel-Basset 2020), HSMA_WOA (+6 more)

### Community 11 - "Panel Papers D40-D49"
Cohesion: 0.23
Nodes (15): D46 Kern et al. 2004 Learning probability distributions in continuous EAs, D40 Antipov & Doerr 2021 Precise Runtime Analysis for Plateau Functions, D41 Auger & Hansen 2005 Restart CMA Evolution Strategy With Increasing Population Size, D42 Doerr, Doerr & Lengler 2019 Self-Adjusting Mutation Rates with Provably Optimal Success Rules, D43 Eiben, Hinterding & Michalewicz 1999 Parameter control in evolutionary algorithms, D44 Hu, Han & Zhang 2024 Multi-Level Thresholding Color Image Segmentation Using Modified Gray Wolf Optimizer, D45 Jansen & Wegener 2001 Evolutionary Algorithms - plateaus of constant fitness, D47 Okulewicz et al. 2022 Self-Adapting Particle Swarm Optimization (+7 more)

### Community 12 - "Standard vs Enhanced Ranking"
Cohesion: 0.20
Nodes (15): Enhanced vs Standard SMA ranked comparison (100 images), Backend /analyze/compare/ endpoint (seeded: Standard, ESMA, ESMA v2), enhanced_vs_standard_ranking.csv / shots2/metrics.json, Image 383 (delta Kapur +0.0704) only row clearly above noise, Enhanced beats Standard on Kapur entropy in 93/100 images (4 loss, 3 tie), PSNR: Enhanced better in 55/100 (no real effect, p ~ 0.18), Unseeded run-to-run noise exceeds median gain (0.0026), Live system: Standard SMA and Enhanced SMA endpoints (+7 more)

### Community 13 - "Elitist and EOSMA"
Cohesion: 0.14
Nodes (5): Truss structure size optimization with natural frequency constraints, 7-DOF manipulator inverse kinematics, Equilibrium optimizer concentration update operator, MOEOSMA, Constrained engineering problems

### Community 14 - "Thesis Review Issues"
Cohesion: 0.16
Nodes (14): Fix 1: recompute Friedman ranks with scipy rankdata, Fix 2: state which images tuned which parameters, Fix 7: narrow the novelty claim (Option A) or drop it (Option B), Fix 8: add scope limits or retitle (no lesion-mask evaluation), BSDS500 generalisation dataset, DENTEX dental OPG dataset (300 images), ESMA (proposed Enhanced Slime Mould Algorithm), Exact Kapur optimum by dynamic programming (Section 3.5) (+6 more)

### Community 15 - "CLPSO and Benchmarks"
Cohesion: 0.20
Nodes (9): CEC 2005 real-parameter test suite, Comprehensive Learning Particle Swarm Optimizer (Liang 2006), CLPSO, Composition benchmark functions, Common Benchmark Functions for Metaheuristic Evaluation: A Review (Hussain 2017), Benchmark test function test-bed, Experimental settings and evaluation criteria, Function modality unimodal and multimodal (+1 more)

### Community 16 - "Weighted-Leader Search"
Cohesion: 0.18
Nodes (9): Weighted-leader search: A new choice in metaheuristic and its application in real-world large-scale optimization (Wang 2023), CEC 2017 and CEC 2008 large-scale benchmarks, Local search mechanisms against premature convergence, UAV swarm cooperative path planning, Weighted mean point of top solutions, Weighted average algorithm: A novel meta-heuristic based on the weighted average position concept (Cheng 2024), ANN optimized by WAA for WAAM waviness, Engineering design benchmark problems (+1 more)

### Community 17 - "Self-Adapting PSO and AGSMA"
Cohesion: 0.20
Nodes (6): Self-Adapting Particle Swarm Optimization for continuous black box optimization (Okulewicz 2022), BBOB and CEC-2017 benchmarks, Hyper-heuristic framework, M-GAPSO, Model-based optimizers, An enhanced slime mould algorithm based on adaptive grouping technique for global optimization (Deng 2023)

### Community 18 - "Uncited Papers and iSMA Fix"
Cohesion: 0.20
Nodes (9): Conteh and Du 2025 (chaotic logistic-map initialisation), Fix 6: describe iSMA as chaotic logistic-map initialisation, Conteh and Du 2025 (iSMA, D20), Duan 2025 (D31), Hu et al. 2024 modified gray wolf thresholding (D44, uncited), Issue 6: iSMA initialisation (quasi-uniform vs logistic map), Jansen and Wegener 2001 plateaus of constant fitness (D45, uncited), Li, Bai and Gao 2021 (D24, Latin hypercube) (+1 more)

### Community 19 - "Dental Guidelines and Survey"
Cohesion: 0.28
Nodes (9): European Commission Cone Beam CT for Dental and Maxillofacial Radiology, RP172 (2012), Cone beam CT dental guidelines, Dental and maxillofacial radiology, Radiation protection evidence-based guidelines, National Survey on Oral Health in the Philippines 2018 (DOH), Dental caries prevalence, DMFT index, National Survey on Oral Health Philippines 2018 (+1 more)

### Community 20 - "Weighted SMA and EISMA"
Cohesion: 0.22
Nodes (9): An efficient weighted slime mould algorithm for engineering optimization, CCHSMA, Engineering design benchmarks (spring, pressure vessel, three-bar truss), An effective method for global optimization - Improved slime mould algorithm combine multiple strategies, Average-position plus Levy flight exploration, CEC2013 and CEC2017 benchmarks, Dual differential mutation search, EISMA (+1 more)

### Community 21 - "SOP and LHS Wording Fixes"
Cohesion: 0.25
Nodes (8): Fix 19: reword SOP 1 and state z and vc removal, Fix 20: split speed (early stopping) from accuracy (success rule), Fix 25: acknowledge ordering and equal-fitness drive gain, not LHS, Deng and Liu 2023 (AGSMA, D08), Issue 19: SOP 1/SOP 3 blame W, z, vc that ESMA treats differently, Issue 20: speed comes from early stopping, accuracy from success rule, Issue 25: SOP 2 contradicted by own LHS ablation, SOP 3: fixed parameter scheduling

### Community 22 - "Objective 1 Leader Papers"
Cohesion: 0.32
Nodes (7): Bei et al. 2024 (SMA-MLS, D36), Faramarzi et al. 2020 Equilibrium Optimizer (D49, uncited), Kaveh et al. 2022 (D27), SOP 1: single-leader weight dependence, Wang et al. 2023 (WLS, D39), Xiong et al. 2024 (D06), Yin et al. 2022 (D10)

### Community 23 - "Results Compilation"
Cohesion: 0.33
Nodes (6): Enhanced SMA vs. Standard SMA -- Ranked Comparison, Kapur's entropy win rate: Enhanced better on 93/100 images, PSNR and SSIM show no significant difference (p 0.18, 0.90), Seeded /analyze/compare/ endpoint recommendation, 100-image dataset results per image (metrics and findings), Standard SMA vs Enhanced SMA -- Results Compilation (images 1096 down to 306)

### Community 24 - "Per-Image Entropy Gains"
Cohesion: 0.47
Nodes (5): Enhanced SMA vs Standard SMA ranked comparison (100 images), Kapur's entropy gain ranking (primary metric, rank 1 = image 383), Win rate by metric: entropy 93/100, PSNR 55, SSIM 44, runtime 5, Standard SMA vs Enhanced SMA results compilation (images 1096 to 306), Per-image Standard vs Enhanced metrics and findings (100 images)

### Community 25 - "Low-Discrepancy Initialization"
Cohesion: 0.50
Nodes (4): Comparative Analysis of Low Discrepancy Sequence-Based Initialization (Bangyal 2021), Low discrepancy sequence initialization, PSO and DE initialization comparison, Sobol and Halton sequences

### Community 26 - "Initialization Review"
Cohesion: 0.40
Nodes (5): Population-based metaheuristic algorithms, Population diversity, Population initialisation schemes, Population size and iteration balance, Random number initialisation

### Community 27 - "QCMSMA"
Cohesion: 0.40
Nodes (5): Adaptive search operator via Cauchy inverse cumulative distribution, CEC2017 and 23 classical benchmark functions, Multi-Strategy Enhanced Slime Mould Algorithm for Optimization Problems, QCMSMA, UAV path planning application

### Community 28 - "LASMA Feature Selection"
Cohesion: 0.40
Nodes (5): bLASMA binary feature selection, Boosted local dimensional mutation and all-dimensional neighborhood slime mould algorithm for feature selection, CEC2014 benchmark suite, LASMA, Local dimensional mutation strategy

### Community 29 - "Objective 3 Uncited Papers"
Cohesion: 0.60
Nodes (4): Auger and Hansen 2005 restart CMA-ES (D41, uncited), Doerr et al. 2019 self-adjusting mutation rates (D42, uncited), Lu et al. 2020 (D03), Watanabe et al. 2023 (1+1)-CMA-ES with margin (D48, uncited)

### Community 30 - "Equilibrium Optimizer"
Cohesion: 0.67
Nodes (3): Equilibrium Optimizer: A Novel Optimization Algorithm (Faramarzi 2020), Equilibrium pool candidates, Generation rate

### Community 31 - "Bitewing Caries Detection"
Cohesion: 0.50
Nodes (4): Bitewing radiograph caries detection, Dental caries, Dental restoration detection, Transfer learning with CNNs

### Community 33 - "RP172 Citation Fix"
Cohesion: 0.50
Nodes (4): Fix 4: replace RP172 claim with Mao 2021 evidence, Mao et al. 2021 (uneven grayscale evidence), European Commission 2012 (RP172 SEDENTEXCT CBCT guideline), Issue 4: European Commission 2012 is a CBCT guideline

### Community 34 - "JADE"
Cohesion: 0.67
Nodes (3): DE/current-to-pbest mutation, JADE, Optional external archive

### Community 35 - "SMA Update Rule Fix"
Cohesion: 0.67
Nodes (3): Fix 3: three-way SMA update rule (rand < z first), Issue 3: standard SMA update rule described two ways, Standard Slime Mould Algorithm (SMA)

### Community 36 - "Abdel-Basset Fix"
Cohesion: 0.67
Nodes (3): Fix 5: rewrite Abdel-Basset paragraph to reported results, Abdel-Basset et al. 2020, Issue 5: unsupported Abdel-Basset noise-dampening claim

### Community 37 - "ESMA-RC Labeling"
Cohesion: 0.67
Nodes (3): Fix 22: relabel supplementary features as ESMA-RC, ESMA-RC variant (old CR/PD design), Issue 22: RF/YOLO use ESMA-RC but labelled ESMA

## Ambiguous Edges - Review These
- `DENTEX dental OPG dataset (300 images)` → `Mao et al. 2021 and 2025 (D14, D12)`  [AMBIGUOUS]
  05_Summary/Thesis_Review_2026-10-21.md · relation: conceptually_related_to

## Knowledge Gaps
- **206 isolated node(s):** `D02 Lai et al. 2026 MDHSMA (LHS + chaotic init in SMA-DE hybrid)`, `D24 Li, Bai and Gao 2021 Improved initialization (search space view)`, `D25 Wang et al. 2024 LHS-initialized WOA COVID-19 X-ray thresholding`, `D27 Kaveh et al. 2022 SMA with elitist strategy`, `Fix types: Replace, Decide, Needs you` (+201 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 224 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **15 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Repository folder layout (00_Reports to 08_Thesis, graphify-out)` connect `PSO and Parameter Control Theory` to `Top-3 Comparisons v2`, `Placement Log and Evidence`, `Plateaus and Pseudocode Revision`?**
  _High betweenness centrality (0.086) - this node is a cross-community bridge._
- **Are the 4 inferred relationships involving `ESMA (N=30, T=100, k=5, 1/k leader, sorted thresholds, >= acceptance, success-rate a(t), one kick)` (e.g. with `Auger & Hansen 2005 IPOP-CMA-ES restart (D41)` and `Faramarzi et al. 2020 Equilibrium Optimizer (D49)`) actually correct?**
  _`ESMA (N=30, T=100, k=5, 1/k leader, sorted thresholds, >= acceptance, success-rate a(t), one kick)` has 4 INFERRED edges - model-reasoned connections that need verification._
- **What connects `D02 Lai et al. 2026 MDHSMA (LHS + chaotic init in SMA-DE hybrid)`, `D24 Li, Bai and Gao 2021 Improved initialization (search space view)`, `D25 Wang et al. 2024 LHS-initialized WOA COVID-19 X-ray thresholding` to the rest of the system?**
  _206 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `SMA Variant Papers` be split into smaller, more focused modules?**
  _Cohesion score 0.06086956521739131 - nodes in this community are weakly interconnected._
- **Why does `ESMA Panel Revision: Changes and Top Supporting Papers` connect `Panel Papers D40-D49` to `iSMA Chaotic Initialization`, `Latin Hypercube and Thresholding`?**
  _High betweenness centrality (0.082) - this node is a cross-community bridge._
- **Should `Latin Hypercube and Thresholding` be split into smaller, more focused modules?**
  _Cohesion score 0.06507936507936508 - nodes in this community are weakly interconnected._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `DENTEX dental OPG dataset (300 images)` and `Mao et al. 2021 and 2025 (D14, D12)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._