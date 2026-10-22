# Graph Report - SMA_Support  (2026-10-22)

## Corpus Check
- 71 files · ~167,614 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 10 file(s) not represented in the graph (top: .csv 8, (none) 2)

## Summary
- 1334 nodes · 1831 edges · 97 communities (94 shown, 3 thin omitted)
- Extraction: 89% EXTRACTED · 11% INFERRED · 0% AMBIGUOUS · INFERRED: 195 edges (avg confidence: 0.81)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- ESMA & Grey Wolf Context
- SMA Variants (MSMA, BWSMA)
- Population Initialization
- Closed-Loop Parameter Control
- Benchmark Test Functions
- Multi-Strategy DE-SMA
- ESMA Panel Revision
- Dental Caries Detection
- SMA with DE Hybrids
- Dedup Collection & Claim Check
- Red-Billed Blue Magpie
- CLPSO Learning
- PSO Foundations
- Self-Adapting PSO & CMA-ES
- Objective 3 Adaptive Control
- Objective 2 & SOPs
- ESMA Pseudocode Changes
- Plateau Runtime Analysis
- Thesis Fix Suggestions
- Chaotic Covariance HHO-SMA
- Evolutionary Distributions
- ESMA Results & Gaps
- Equilibrium Optimizer SMA
- HKTSMA & Halton Init
- Modified Gray Wolf
- Community 25
- Community 26
- Community 27
- Community 28
- Community 29
- Community 30
- Community 31
- Community 32
- Community 33
- Community 34
- Community 35
- Community 36
- Community 37
- Community 38
- Community 39
- Community 40
- Community 41
- Community 42
- Community 43
- Community 44
- Community 45
- Community 46
- Community 47
- Community 48
- Community 49
- Community 50
- Community 51
- Community 52
- Community 53
- Community 54
- Community 55
- Community 56
- Community 57
- Community 58
- Community 59
- Community 60
- Community 61
- Community 62
- Community 63
- Community 64
- Community 65
- Community 66
- Community 67
- Community 68
- Community 69
- Community 70
- Community 71
- Community 72
- Community 73
- Community 74
- Community 75
- Community 76
- Community 77
- Community 78
- Community 79
- Community 80
- Community 81
- Community 82
- Community 83
- Community 84
- Community 85
- Community 86
- Community 87
- Community 88
- Community 89
- Community 90
- Community 91
- Community 92
- Community 93
- Community 94
- Community 95
- Community 96

## God Nodes (most connected - your core abstractions)
1. `Deduplicated collection (98 originals -> 39 unique, now 49 documents D01-D49)` - 45 edges
2. `SMA Thesis Paper Oct 21 11PM (md)` - 37 edges
3. `Common Benchmark Functions for Metaheuristic Evaluation: A Review (Hussain, Salleh, Cheng, Naseem 2017)` - 27 edges
4. `Particle swarm optimization algorithm` - 22 edges
5. `Appendix A: thesis statements checked against PDFs (13 mismatches, 9 not found, partial, supported)` - 20 edges
6. `Objective 3: Success-Rate Adaptive Control with early stopping` - 20 edges
7. `ESMA (Levy flight + quasi-opposition-based learning SMA)` - 20 edges
8. `Objective 1: Multi-Leader Guidance (top-k, equal probability)` - 17 edges
9. `Diagonal Linear Uniform initialization (DLU)` - 17 edges
10. `ESMA (Enhanced SMA) for multilevel threshold search on OPG images` - 16 edges

## Surprising Connections (you probably didn't know these)
- `Equal-probability leader selection w_j = 1/k` --semantically_similar_to--> `D49 Faramarzi et al. 2020 Equilibrium optimizer`  [INFERRED] [semantically similar]
  Slime Mould Algorithm (SMA) Oct 21 11PM Thesis Paper.md → 01_Deduplicated/Equilibrium optimizer - A novel optimization algorithm.pdf
- `Ordered (ascending-sorted) threshold vectors` --semantically_similar_to--> `D44 Hu, Han and Zhang 2024 Modified Gray Wolf Optimizer thresholding`  [INFERRED] [semantically similar]
  Slime Mould Algorithm (SMA) Oct 21 11PM Thesis Paper.md → 00_Reports/Dedup_Report.md
- `Leader weights w[j] = 1/k (was (k-j+1)/15)` --semantically_similar_to--> `Equal-probability leader selection w_j = 1/k`  [INFERRED] [semantically similar]
  07_ESMA_Revision/ESMA_Pseudocode_Changes Oct 19 10PM.md → Slime Mould Algorithm (SMA) Oct 21 11PM Thesis Paper.md
- `Equal-fitness acceptance (S(new) >= S(old))` --semantically_similar_to--> `D45 Jansen and Wegener 2001 Plateaus of constant fitness`  [INFERRED] [semantically similar]
  Slime Mould Algorithm (SMA) Oct 21 11PM Thesis Paper.md → 00_Reports/Dedup_Report.md
- `One kick (a <- a_max, reset stall count) before early stopping` --semantically_similar_to--> `Kick: reset a to a_max once before early stopping`  [INFERRED] [semantically similar]
  07_ESMA_Revision/ESMA_Pseudocode_Changes Oct 19 10PM.md → Slime Mould Algorithm (SMA) Oct 21 11PM Thesis Paper.md

## Hyperedges (group relationships)
- **Random/equal-probability guide selection from a candidate group (ESMA Obj 1 and precedents)** — slime_mould_algorithm__sma__oct_21_11pm_thesis_paper_obj1_multi_leader_guidance, 00_reports_dedup_report_d36, 00_reports_dedup_report_d10, 01_deduplicated_equilibrium_optimizer___a_novel_optimization_algorithm, 00_reports_dedup_report_d29 [INFERRED 0.85]
- **Success-rate step-size control and restart lineage behind ESMA Objective 3** — slime_mould_algorithm__sma__oct_21_11pm_thesis_paper_obj3_success_rate_adaptive_control, 00_reports_dedup_report_d42, 00_reports_dedup_report_d48, 00_reports_dedup_report_d41, 07_esma_revision_esma_pseudocode_changes_oct_19_10pm_success_rate_rule [INFERRED 0.85]
- **ESMA: three coordinated modifications of standard SMA** — slime_mould_algorithm__sma__oct_21_11pm_thesis_paper_obj1_multi_leader_guidance, slime_mould_algorithm__sma__oct_21_11pm_thesis_paper_obj2_quasi_uniform_init_ordered_search, slime_mould_algorithm__sma__oct_21_11pm_thesis_paper_obj3_success_rate_adaptive_control, slime_mould_algorithm__sma__oct_21_11pm_thesis_paper_esma [EXTRACTED 1.00]
- **Components of (1+1)-CMA-ES with margin** — 01_deduplicated_1_1_cma_es_with_margin_for_discrete_and_mixed_integer_problems_margin_correction, 01_deduplicated_1_1_cma_es_with_margin_for_discrete_and_mixed_integer_problems_discretized_elitist_solution_as_mean, 01_deduplicated_1_1_cma_es_with_margin_for_discrete_and_mixed_integer_problems_margin_correction_not_moving_elitist_solution, 01_deduplicated_1_1_cma_es_with_margin_for_discrete_and_mixed_integer_problems_post_process_numerical_error [EXTRACTED 1.00]
- **MDHSMA enhancement modules** — 01_deduplicated_a_symmetry_guided_multi_strategy_differential_hybrid_slime_mold_algorithm_for_sustainable_microgrid_dispatch_under_refined_battery_cblhsm, 01_deduplicated_a_symmetry_guided_multi_strategy_differential_hybrid_slime_mold_algorithm_for_sustainable_microgrid_dispatch_under_refined_battery_hade, 01_deduplicated_a_symmetry_guided_multi_strategy_differential_hybrid_slime_mold_algorithm_for_sustainable_microgrid_dispatch_under_refined_battery_sas [EXTRACTED 1.00]
- **BWSMA improvement mechanisms** — 01_deduplicated_an_enhanced_slime_mould_algorithm_based_on_best_worst_management_for_numerical_optimization_problems_agm, 01_deduplicated_an_enhanced_slime_mould_algorithm_based_on_best_worst_management_for_numerical_optimization_problems_bws, 01_deduplicated_an_enhanced_slime_mould_algorithm_based_on_best_worst_management_for_numerical_optimization_problems_srm [EXTRACTED 1.00]
- **IRBMO three synergistic strategies** — 01_deduplicated_an_improved_red_billed_blue_magpie_optimization_for_function_optimization_and_engineering_problems_elite_guidance, 01_deduplicated_an_improved_red_billed_blue_magpie_optimization_for_function_optimization_and_engineering_problems_adaptive_de, 01_deduplicated_an_improved_red_billed_blue_magpie_optimization_for_function_optimization_and_engineering_problems_qol, 01_deduplicated_an_improved_red_billed_blue_magpie_optimization_for_function_optimization_and_engineering_problems_multi_pop [EXTRACTED 1.00]
- **CCHSMA three mechanisms** — 01_deduplicated_an_efficient_weighted_slime_mould_algorithm_for_engineering_optimization_cls, 01_deduplicated_an_efficient_weighted_slime_mould_algorithm_for_engineering_optimization_cma, 01_deduplicated_an_efficient_weighted_slime_mould_algorithm_for_engineering_optimization_hho_strat [EXTRACTED 1.00]
- **EOSMA three components** — 01_deduplicated_an_equilibrium_optimizer_slime_mould_algorithm_for_inverse_kinematics_of_the_7_dof_robotic_manipulator_eo, 01_deduplicated_an_equilibrium_optimizer_slime_mould_algorithm_for_inverse_kinematics_of_the_7_dof_robotic_manipulator_greedy, 01_deduplicated_an_equilibrium_optimizer_slime_mould_algorithm_for_inverse_kinematics_of_the_7_dof_robotic_manipulator_rdm [EXTRACTED 1.00]
- **CLPSO diversity-preserving mechanism** — 01_deduplicated_comprehensive_learning_particle_swarm_optimizer_for_global_optimization_of_multimodal_functions_compstrat, 01_deduplicated_comprehensive_learning_particle_swarm_optimizer_for_global_optimization_of_multimodal_functions_learnprob, 01_deduplicated_comprehensive_learning_particle_swarm_optimizer_for_global_optimization_of_multimodal_functions_tournament, 01_deduplicated_comprehensive_learning_particle_swarm_optimizer_for_global_optimization_of_multimodal_functions_refreshgap [EXTRACTED 1.00]
- **GWO leadership hierarchy and prey-encircling mechanism** — 01_deduplicated_grey_wolf_optimizer_hier, 01_deduplicated_grey_wolf_optimizer_leaders, 01_deduplicated_grey_wolf_optimizer_encircle, 01_deduplicated_grey_wolf_optimizer_coeff [EXTRACTED 1.00]
- **HKTSMA's four combined improvement strategies** — 01_deduplicated_hktsma_an_improved_slime_mould_algorithm_based_on_multiple_adaptive_strategies_for_engineering_optimization_problems_hktsma, 01_deduplicated_hktsma_an_improved_slime_mould_algorithm_based_on_multiple_adaptive_strategies_for_engineering_optimization_problems_scrambled_halton_init, 01_deduplicated_hktsma_an_improved_slime_mould_algorithm_based_on_multiple_adaptive_strategies_for_engineering_optimization_problems_optimized_oscillation_factor, 01_deduplicated_hktsma_an_improved_slime_mould_algorithm_based_on_multiple_adaptive_strategies_for_engineering_optimization_problems_adaptive_knn_learning, 01_deduplicated_hktsma_an_improved_slime_mould_algorithm_based_on_multiple_adaptive_strategies_for_engineering_optimization_problems_adaptive_t_mutation [EXTRACTED 1.00]
- **Improved SMA variants (hybridization, mutation, elitism)** — 01_deduplicated_hsma_woa_a_hybrid_novel_slime_mould_algorithm_with_whale_optimization_algorithm_for_tackling_the_image_segmentation_problem_of_chest_hsma_woa, 01_deduplicated_improved_slime_mould_algorithm_based_on_hybrid_strategy_optimization_of_cauchy_mutation_and_simulated_annealing_sma_csa, 01_deduplicated_improved_slime_mould_algorithm_with_elitist_strategy_and_its_application_to_structural_optimization_with_natural_frequency_constraints_isma, 01_deduplicated_hktsma_an_improved_slime_mould_algorithm_based_on_multiple_adaptive_strategies_for_engineering_optimization_problems_hktsma [INFERRED 0.75]
- **Population initialization strategies improving metaheuristics** — 01_deduplicated_hktsma_an_improved_slime_mould_algorithm_based_on_multiple_adaptive_strategies_for_engineering_optimization_problems_scrambled_halton_init, 01_deduplicated_improved_latin_hypercube_sampling_initialization_based_whale_optimization_algorithm_for_covid_19_x_ray_multi_threshold_image_segmentation_cosi, 01_deduplicated_improved_initialization_method_for_metaheuristic_algorithms_a_novel_search_space_view_dlu, 01_deduplicated_initialisation_approaches_for_population_based_metaheuristic_algorithms_a_comprehensive_review_init_review [INFERRED 0.85]
- **ISMA three improvement strategies** — 01_deduplicated_multi_level_thresholding_image_segmentation_based_on_improved_slime_mould_algorithm_and_symmetric_cross_entropy_eobl, 01_deduplicated_multi_level_thresholding_image_segmentation_based_on_improved_slime_mould_algorithm_and_symmetric_cross_entropy_adaptive_probability_threshold, 01_deduplicated_multi_level_thresholding_image_segmentation_based_on_improved_slime_mould_algorithm_and_symmetric_cross_entropy_historical_leader [EXTRACTED 1.00]
- **QCMSMA three strategies** — 01_deduplicated_multi_strategy_enhanced_slime_mould_algorithm_for_optimization_problems_bloch_sphere_init, 01_deduplicated_multi_strategy_enhanced_slime_mould_algorithm_for_optimization_problems_cauchy_inverse_cdf_operator, 01_deduplicated_multi_strategy_enhanced_slime_mould_algorithm_for_optimization_problems_local_gaussian_mutation [EXTRACTED 1.00]
- **Deterministic, adaptive and self-adaptive control forms** — 01_deduplicated_parameter_control_in_evolutionary_algorithms_deterministic_control, 01_deduplicated_parameter_control_in_evolutionary_algorithms_adaptive_control, 01_deduplicated_parameter_control_in_evolutionary_algorithms_self_adaptive_control [EXTRACTED 1.00]
- **M-GAPSO hybrid components (PSO, DE, model-based optimizers, adaptation)** — 01_deduplicated_self_adapting_particle_swarm_optimization_for_continuous_black_box_optimization_pso, 01_deduplicated_self_adapting_particle_swarm_optimization_for_continuous_black_box_optimization_de, 01_deduplicated_self_adapting_particle_swarm_optimization_for_continuous_black_box_optimization_model_based_opt, 01_deduplicated_self_adapting_particle_swarm_optimization_for_continuous_black_box_optimization_adaptation_scheme [INFERRED 0.85]
- **SMA-MLS four improvement mechanisms** — 01_deduplicated_slime_mould_algorithm_with_mechanism_of_leadership_and_self_phagocytosis_for_multilevel_thresholding_of_color_image_logistic_tent_init, 01_deduplicated_slime_mould_algorithm_with_mechanism_of_leadership_and_self_phagocytosis_for_multilevel_thresholding_of_color_image_leadership_update, 01_deduplicated_slime_mould_algorithm_with_mechanism_of_leadership_and_self_phagocytosis_for_multilevel_thresholding_of_color_image_adaptive_combined_mutation, 01_deduplicated_slime_mould_algorithm_with_mechanism_of_leadership_and_self_phagocytosis_for_multilevel_thresholding_of_color_image_self_phagocytosis [EXTRACTED 1.00]
- **Weighted-position guided metaheuristics (SMA, WAA, WLS)** — 01_deduplicated_slime_mould_algorithm_a_new_method_for_stochastic_optimization_sma, 01_deduplicated_weighted_average_algorithm_a_novel_meta_heuristic_optimization_algorithm_based_on_the_weighted_average_position_concept_waa, 01_deduplicated_weighted_leader_search_a_new_choice_in_metaheuristic_and_its_application_in_real_world_large_scale_optimization_wls [INFERRED 0.65]
- **ESMA three objectives (guidance, init/ordered search, adaptive control)** — 07_esma_revision_esma_pseudocode_changes_obj1, 07_esma_revision_esma_pseudocode_changes_obj2, 07_esma_revision_esma_pseudocode_changes_obj3 [EXTRACTED 1.00]
- **Panel-revision changes (equal weights, equal-fitness acceptance, success-rate control, kick)** — 07_esma_revision_esma_pseudocode_changes_equal_weights, 07_esma_revision_esma_pseudocode_changes_equal_accept, 07_esma_revision_esma_pseudocode_changes_success_rule, 07_esma_revision_esma_pseudocode_changes_kick [EXTRACTED 1.00]
- **Metric win-rate results (Kapur, PSNR, SSIM, runtime)** — 07_esma_revision_enhanced_vs_standard_sma_ranking_win_kapur, 07_esma_revision_enhanced_vs_standard_sma_ranking_win_psnr, 07_esma_revision_enhanced_vs_standard_sma_ranking_win_ssim, 07_esma_revision_enhanced_vs_standard_sma_ranking_win_rt [EXTRACTED 1.00]
- **Uncited papers supporting ESMA design components** — 05_summary_thesis_review_2026_10_21_faramarzi_2020, 05_summary_thesis_review_2026_10_21_jansen_wegener_2001, 05_summary_thesis_review_2026_10_21_hu_2024, 05_summary_thesis_review_2026_10_21_doerr_2019, 05_summary_thesis_review_2026_10_21_watanabe_2023, 05_summary_thesis_review_2026_10_21_auger_hansen_2005, 05_summary_thesis_review_2026_10_21_eiben_1999 [EXTRACTED 1.00]
- **ESMA objectives 1-3 addressing SOP 1-3** — 05_summary_thesis_review_2026_10_21_esma, 05_summary_thesis_review_2026_10_21_objective_1_leader_selection, 05_summary_thesis_review_2026_10_21_objective_2_lhs_ordering_equal_fitness, 05_summary_thesis_review_2026_10_21_objective_3_success_rate_rule, 05_summary_thesis_review_2026_10_21_sop1_single_leader, 05_summary_thesis_review_2026_10_21_sop2_random_init, 05_summary_thesis_review_2026_10_21_sop3_fixed_scheduling [EXTRACTED 1.00]

## Communities (97 total, 3 thin omitted)

### Community 0 - "ESMA & Grey Wolf Context"
Cohesion: 0.06
Nodes (48): Enhanced Slime Mould Algorithm for Multilevel Thresholding Image Segmentation Using Entropy Measures (Lin, Jia, Abualigah, Altalhi; Entropy 2021), Aquila Optimizer, Arithmetic Optimization Algorithm, DE, Diffusion-association SMA for COPD CT segmentation (Zhao et al.), ESMA (Levy flight + quasi-opposition-based learning SMA), Grey Wolf Optimizer (compared), Eight greyscale benchmark images (+40 more)

### Community 1 - "SMA Variants (MSMA, BWSMA)"
Cohesion: 0.05
Nodes (42): A Modified Slime Mould Algorithm for Global Optimization (MSMA, Comput. Intell. Neurosci. 2021), 13 variable-dimension and 10 fixed-dimension benchmark functions, Chaotic mapping, Differential evolution, SMA limitation: diminished population diversity, Two engineering optimization problems, SMA limitation: slow late convergence and exploration-exploitation imbalance, Friedman statistical test (+34 more)

### Community 2 - "Population Initialization"
Cohesion: 0.05
Nodes (36): Artificial Bee Colony, Metaheuristic application areas: engineering design, IoT, scheduling, biomedical, CEC2014 and CEC2017 additional experiments, Cuckoo Search, Population diversity analysis over iterations, Diagonal Linear Uniform initialization (DLU), Diagonal uniform distribution (DUD), Eight compared initialization strategies (+28 more)

### Community 3 - "Closed-Loop Parameter Control"
Cohesion: 0.05
Nodes (42): Adaptive online data-driven closed-loop parameter control strategy for swarm intelligence algorithm (Lu et al., Inf. Sci. 2020), Adaptive PSO variants, CLPC (closed-loop parameter control) strategy, CLPC-PSO, Convergence entropy, Decision tree for reference selection (single-objective), Decreasing inertia weight PSO variants, Range of convergence and extension entropy as reference (multi-objective) (+34 more)

### Community 4 - "Benchmark Test Functions"
Cohesion: 0.08
Nodes (26): Common Benchmark Functions for Metaheuristic Evaluation: A Review (Hussain, Salleh, Cheng, Naseem 2017), Artificial Bee Colony / qABC, Bat Algorithm, Brain Storm Optimization, CEC benchmark suites, Chicken Swarm Optimization, Cuckoo Search, Differential Evolution (+18 more)

### Community 5 - "Multi-Strategy DE-SMA"
Cohesion: 0.08
Nodes (27): A Symmetry-Guided Multi-Strategy Differential Hybrid Slime Mold Algorithm for Sustainable Microgrid Dispatch Under Refined Battery Degradation Models (Symmetry 2026), Ablation study on CEC benchmarks, Refined BESS degradation model (cycle and calendar aging), Battery energy storage system (BESS), CDGWO improved Grey Wolf with chaotic maps and adversarial learning (Wang et al.), CEC2017 benchmark suite, CEC2022 benchmark suite, Chaotic-map DE for multi-microgrid scheduling (Dong and Lee) (+19 more)

### Community 6 - "ESMA Panel Revision"
Cohesion: 0.10
Nodes (29): ESMA pseudocode before and after panel revision, Sort threshold vector ascending before evaluation, BSDS500 20-image test (colour and grayscale), CR/PD feedback rule (before): needs h, gamma, delta, CR_max, PD, Early stopping with one kick (a <- a_max) after P stalled iterations, Multi-leader guidance with equal probability w[j]=1/k (after), 1/5 success rule, Ordered search + accept equal-fitness moves (S(new) >= S(old)) (+21 more)

### Community 7 - "Dental Caries Detection"
Cohesion: 0.10
Nodes (25): AlexNet, Bitewing (BW) radiography, Caries detection under restorations and dental braces, Convolutional neural network classification, Chang Gung Memorial Hospital BW dataset (505 radiographs, IRB 02002030B0), Image processing enhancement (histogram equalization, ROI extraction), Inception-v3, MobileNet (+17 more)

### Community 8 - "SMA with DE Hybrids"
Cohesion: 0.09
Nodes (25): Advanced slime mould algorithm incorporating differential evolution and Powell mechanism for engineering design (PSMADE, iScience 2023), CEC 2014 benchmark, DFSMA (dispersed foraging SMA), Differential evolution (DE), Four constrained real-world engineering problems, Exploration-exploitation balance challenge, Gaussian barebone mutation enhanced SMA (Wu et al.), Grey wolf optimizer (+17 more)

### Community 9 - "Dedup Collection & Claim Check"
Cohesion: 0.19
Nodes (23): D05 Li et al. 2023 PSMADE (SMA + DE + Powell), D06 Xiong et al. 2024 EISMA improved SMA multiple strategies, D08 Deng and Liu 2023 AGSMA adaptive grouping SMA, D12 Mao et al. 2025 caries detection under restorations, D14 Mao et al. 2021 bitewing caries transfer learning, D18 European Commission 2012 CBCT guidelines (SEDENTEXCT), D19 Lin et al. 2021 ESMA Levy flight + quasi-OBL thresholding, D21 Mirjalili et al. 2014 Grey Wolf Optimizer (+15 more)

### Community 10 - "Red-Billed Blue Magpie"
Cohesion: 0.11
Nodes (23): Dual differential mutation (global and local), Ablation study of three components, Adaptive differential evolution operator, Attacking prey and food storage phases, 26 classical benchmark functions, Differential Evolution (DE), Elite archive (30% of population), Engineering design problems: speed reducer, step-cone pulley, gear train, rolling element bearing (+15 more)

### Community 11 - "CLPSO Learning"
Cohesion: 0.15
Nodes (20): Comprehensive Learning Particle Swarm Optimizer for Global Optimization of Multimodal Functions (Liang et al., IEEE TEVC 2006), Search-bound handling (evaluate and update pbest only inside range), CLPSO, Composition benchmark functions (CF1-CF6), Comprehensive learning strategy (multi-exemplar velocity update), Constriction factor PSO (Clerc & Kennedy), Cooperative PSO CPSO-H, Eight compared PSO variants (+12 more)

### Community 12 - "PSO Foundations"
Cohesion: 0.10
Nodes (19): Artificial life (A-life), Comparison with error backpropagation, Bird flocking and fish schooling simulation, Craziness stochastic variable, Davis 1991 Handbook of Genetic Algorithms, EEG spike waveform classification, Relation to evolutionary programming, Explorers and settlers variant (+11 more)

### Community 13 - "Self-Adapting PSO & CMA-ES"
Cohesion: 0.10
Nodes (21): Belbin's Team Roles Inventory (optimization agent teams), BIPOP-CMA-ES, Continuous black-box optimization, CEC-2017 benchmark (29 functions), CMA-ES, COCO/BBOB benchmark (24 continuous functions), Differential Evolution (DE), DOBL: Dual Opposition-Based Learning for DE (+13 more)

### Community 14 - "Objective 3 Adaptive Control"
Cohesion: 0.25
Nodes (18): Papers D40-D48 added 2026-10-19, D49 supplied later; not in the duplicate-removal run, D40 Antipov and Doerr 2021 Precise runtime analysis for plateau functions, D41 Auger and Hansen 2005 Restart CMA-ES with increasing population size, D42 Doerr, Doerr and Lengler 2019 Self-adjusting mutation rates (success rules), D43 Eiben, Hinterding and Michalewicz 1999 Parameter control in EAs, D44 Hu, Han and Zhang 2024 Modified Gray Wolf Optimizer thresholding, D45 Jansen and Wegener 2001 Plateaus of constant fitness, D46 Kern et al. 2004 Learning probability distributions in continuous EAs (+10 more)

### Community 15 - "Objective 2 & SOPs"
Cohesion: 0.22
Nodes (14): D02 Lai et al. 2026 MDHSMA (LHS + chaotic init in SMA-DE hybrid), D24 Li, Bai and Gao 2021 Improved initialization (search space view), D25 Wang et al. 2024 LHS-initialized WOA COVID-19 X-ray thresholding, D27 Kaveh et al. 2022 SMA with elitist strategy, Placement rules: SOP1-3, Objective 1-3, Performance, Accuracy, Speed, Methodology, Validation, Other, D16 Bangyal et al. 2021 Low-discrepancy sequence initialization comparison, D20 Conteh and Du 2025 iSMA chaotic and orthogonal learning (malaria severity), Most useful PDFs for the thesis (D36, D02, D08, D20, D09, D25, D30, D39, D24, D23) (+6 more)

### Community 16 - "ESMA Pseudocode Changes"
Cohesion: 0.15
Nodes (19): Pre-revision ESMA pseudocode, ESMA Pseudocode: Before and After the Panel Revision, Equal-fitness acceptance S(new) >= S(old), Equal-probability leader selection w[j]=1/k, ESMA (Enhanced SMA) for multilevel threshold search on OPG images, Kapur's entropy fitness, Evaluate S(X) via Kapur's entropy, Multi-level thresholding (+11 more)

### Community 17 - "Plateau Runtime Analysis"
Cohesion: 0.15
Nodes (16): Evolutionary Algorithms: How to Cope With Plateaus of Constant Fitness and When to Reject Strings of the Same Fitness (Jansen & Wegener, 2000), Chernoff bounds, Droste, Jansen, Wegener analyses of (1+1) EA, (1+1) EA, (1+1)* EA (strict acceptance), Long path functions (Horn, Goldberg, Deb), Multi-start strategy, Needle-in-the-haystack function (+8 more)

### Community 18 - "Thesis Fix Suggestions"
Cohesion: 0.11
Nodes (18): Thesis Fix Suggestions 2026-10-22, Auger and Hansen 2005 IEEE CEC, Doerr et al. 2019 GECCO, Eiben et al. 1999 IEEE TEVC, Faramarzi et al. 2020 Equilibrium Optimizer, Fix 24: citation table for ESMA design components, Fix types: Replace, Decide, Needs you, Hu et al. 2024 Biomimetics (+10 more)

### Community 19 - "Chaotic Covariance HHO-SMA"
Cohesion: 0.12
Nodes (15): CCHSMA (Chaotic Covariance Harris SMA), IEEE CEC2017 30 test functions, Chaotic Local Search (CLS), Covariance Matrix Adaptation (CMA), Cited engineering optimization works (SIMP, ABC, sand cat, AOA-CS, BWO), Harris Hawks Optimization (HHO) strategy, An efficient weighted slime mould algorithm for engineering optimization (Sun et al., Journal of Big Data 2024), Pressure vessel design (+7 more)

### Community 20 - "Evolutionary Distributions"
Cohesion: 0.15
Nodes (16): Beyer and Schwefel 2002 ES overview, Common EA loop: select, estimate distribution, sample, replace, Unimodal and multimodal test functions comparison, Estimation of Distribution Algorithms (EDA/PMBGA), Gaussian sampling distribution, IDEA: iterated density estimation EA (Gaussian), Larranaga 2002 continuous EDA summary, MBOA: mixed Bayesian optimization algorithm (+8 more)

### Community 21 - "ESMA Results & Gaps"
Cohesion: 0.17
Nodes (15): Checks needing a person (strength labels, D43 poor text layer, D40/D43/D46/D47 no evidence row), BSDS500 dataset (20 images), Dental OPG (orthopantomogram) segmentation, DENTEX dataset (300 OPG images), Dice and IoU metrics, Enhanced Slime Mould Algorithm (ESMA), Exact-optimum dynamic-programming solver, Hit rate (runs reaching exact Kapur optimum) (+7 more)

### Community 22 - "Equilibrium Optimizer SMA"
Cohesion: 0.13
Nodes (16): 7-DOF robotic manipulator (DH parameters, forward kinematics), Equilibrium Optimizer (EO) concentration update, EOSMA (equilibrium optimizer slime mould algorithm), Greedy selection with individual and global historical best, Inverse kinematics (IK) of redundant manipulators, Prior IK metaheuristics: PSO, FA, ABC, RDV-PSO, GA, MOEOSMA (multi-objective EOSMA), 9 multi-objective comparison algorithms (incl. MOSMA) (+8 more)

### Community 23 - "HKTSMA & Halton Init"
Cohesion: 0.14
Nodes (13): Strategy ablation and statistical analysis, 23 classic benchmark functions, CEC2019 test suite, CEC2021 test suite, Computational complexity analysis O(D + T*N*(1+logN+D)), Three real-world engineering optimization problems, Halton sequence (van der Corput generalisation), High-dimensional optimization problems (+5 more)

### Community 24 - "Modified Gray Wolf"
Cohesion: 0.13
Nodes (14): alpha chosen with 50% probability, BSD500 dataset (ten images), Friedman and Wilcoxon rank-sum tests, Keep original position if new position is worse, Adaptive leader mutation with decreasing amplitude, Leader pool {alpha, beta, gamma, rho}, MGWO: modified gray wolf optimizer, Multi-level thresholding of color images per RGB channel (+6 more)

### Community 25 - "Community 25"
Cohesion: 0.14
Nodes (16): (1+(lambda,lambda)) GA with self-adjusting lambda (Doerr and Doerr 2018), Doerr and Wagner (2018) success-based parameter selection, Optimal fitness-dependent mutation rate, Kern et al. (2004) F-based one-fifth interpretation, Lassig and Sudholt (2011) adaptive offspring population size, One-fifth success rule, Optimal 1/e success rule (s = e-1), (1+lambda) EA (+8 more)

### Community 26 - "Community 26"
Cohesion: 0.17
Nodes (16): Caries finding, Standard vs Enhanced bar chart (Kapur, PSNR, SSIM, runtime), Dataset images 1096-306 (non-contiguous, 100 images), Standard SMA vs Enhanced SMA - Results Compilation (images 1096-306), Per-image Findings view (caries, impacted teeth by region), Image 1096 example: Kapur 18.9579 (Standard) vs 18.9579 (Enhanced), Impacted tooth finding, Kapur's entropy (+8 more)

### Community 27 - "Community 27"
Cohesion: 0.15
Nodes (13): D03 Lu et al. 2020 Adaptive online data-driven closed-loop parameter control (CLPC), ESMA Pseudocode Changes Oct 19 10PM (pdf), ESMA pseudocode after panel revision (final), ESMA pseudocode before panel revision, BSDS500 validation: 91.2% exact optimum, first of six SMA algorithms (Friedman 1.74), CR/PD feedback rule (replaced; needs h, gamma, delta, CR_max, PD), Leader weights w[j] = 1/k (was (k-j+1)/15), ESMA settings N=30, T=100, k=5, a0=1.0, a_min=0.05, a_max=3.0, P=20 (+5 more)

### Community 28 - "Community 28"
Cohesion: 0.25
Nodes (11): D09 Li et al. 2025 BWSMA best-worst management SMA, D10 Yin et al. 2022 EOSMA equilibrium optimizer SMA, D29 Zhang and Sanderson 2009 JADE, D36 Bei et al. 2024 SMA-MLS leadership and self-phagocytosis, D39 Wang et al. 2023 Weighted-leader search, D49 Faramarzi et al. 2020 Equilibrium optimizer, Ablation findings (leaders, ordering/acceptance, control rule), Ablation study design (+3 more)

### Community 29 - "Community 29"
Cohesion: 0.14
Nodes (14): All-dimensional neighborhood search (ADN) strategy, Qualitative analysis: historical trajectory and balance-diversity, bLASMA (binary LASMA), CEC2014 30 benchmark functions, Diversity mechanisms: elitism, crossover, mutation, Feature selection (wrapper approach), LASMA (local dimensional mutation and all-dimensional neighborhood SMA), Local dimensional mutation (LDM) strategy (+6 more)

### Community 30 - "Community 30"
Cohesion: 0.15
Nodes (14): Caloocan City primary health centers (study site), Cross-sectional study design (703 toddlers, 4-24 months), Early childhood caries (ECC), IAPD 2018 Global Summit on ECC, ICDAS dental examination, Prevalence and risk indicators of early childhood caries among toddlers in Caloocan City, Philippines (Oliveros-Villarico et al., BMC Oral Health 2024), Philippines 2018 national oral health survey (85.2% caries at 5 y), Poisson regression with robust variance (+6 more)

### Community 31 - "Community 31"
Cohesion: 0.16
Nodes (7): Dedup method: SHA-256 plus page-by-page text/render comparison, D40-D48 placed from panel list, not by direct-passage rule, Evidence strength labels (Strong/Moderate direct, other host algorithm, indirect), Automated QA checks (27 original + addenda A1-A16, B1-B5, all PASS), Evidence labels: Direct / Direct other algorithm / Indirect, Proposed objective/SOP wording (Obj 1-3, SOP 2, SOP 3), Converted: SMA_Supporting_Evidence

### Community 32 - "Community 32"
Cohesion: 0.20
Nodes (9): (1+1)-CMA-ES with Margin for Discrete and Mixed-Integer Problems (Watanabe et al., GECCO 2023), (1+1)-CMA-ES with Margin, (1+1)-EA, Compact genetic algorithm (cGA), CMA-ES with Margin, Diagonal matrix A used for margin correction, Benchmark functions on mixed-integer, integer and binary domains, Population-based incremental learning (PBIL) (+1 more)

### Community 33 - "Community 33"
Cohesion: 0.15
Nodes (13): AGSMA (adaptive grouping SMA), 13 standard benchmarks and CEC2021 suite, AGSMA public source code (GitHub), Practical engineering problems, Adaptive grouping technique (two subpopulations), Efficient learning operator, Metaheuristic taxonomy: evolutionary vs swarm intelligence, New search mechanism (+5 more)

### Community 34 - "Community 34"
Cohesion: 0.18
Nodes (12): Classic mutation rate 1/n, Doerr, Le, Makhmara, Nguyen 2017 fast mutation on jump functions, Fast mutation operator (Doerr et al. 2017), Fitness level method and drift analysis, Garnier, Kallel, Schoenauer 1999 needle/plateau runtime, Jump function, Needle function (Garnier, Kallel, Schoenauer), OneMax function (+4 more)

### Community 35 - "Community 35"
Cohesion: 0.15
Nodes (13): Adaptive weight W (feedback of propagation wave), Position update formula with leadership mechanism (leader Xh besides best), 10 CEC2019 benchmark functions, 23 classical benchmark functions, Constrained engineering design problems, Friedman and Wilcoxon statistical analyses, Weighted Average Algorithm (WAA), Public MATLAB source code of WAA (+5 more)

### Community 36 - "Community 36"
Cohesion: 0.15
Nodes (13): Benchmark test suites for algorithm evaluation, CHIWOA (hybrid improved WOA with combined mutation, Wang 2023), Elite-strategy PSO for corn leaf disease segmentation (Chen 2021), EMOE (electromagnetic optimization with energy curve, Srikanth 2023), Future work: mechanical parameter optimization, neural networks, HHO + Otsu for COVID-19 chest images (Ryalat 2022), LCWOA (Levy and chaotic WOA for skin cancer, Zhu et al.), Logistic-Tent mapping population initialization (+5 more)

### Community 37 - "Community 37"
Cohesion: 0.14
Nodes (14): Differential Evolution (DE), Football Team Training Algorithm (FTTA), Genetic Algorithm (GA), Imperialist Competitive Algorithm (ICA), Nutcracker Optimization Algorithm (NOA), Weighted average algorithm: A novel meta-heuristic optimization algorithm based on the weighted average position concept (Cheng and De Waele, Knowledge-Based Systems 2024), PSO, PSO-optimized ANN baseline (+6 more)

### Community 38 - "Community 38"
Cohesion: 0.16
Nodes (14): Fix 1: recompute Friedman ranks with scipy rankdata, Fix 2: state which images tuned which parameters, Fix 7: narrow the novelty claim (Option A) or drop it (Option B), Fix 8: add scope limits or retitle (no lesion-mask evaluation), BSDS500 generalisation dataset, DENTEX dental OPG dataset (300 images), ESMA (proposed Enhanced Slime Mould Algorithm), Exact Kapur optimum by dynamic programming (Section 3.5) (+6 more)

### Community 39 - "Community 39"
Cohesion: 0.17
Nodes (9): Future validation on Berkeley Segmentation Dataset, Compared algorithms: LSHADE, WOA, FFA, HHA, SSA, SMA, Exponential time growth of traditional thresholding, HSMA_WOA hybrid algorithm, Image segmentation problem (ISP), Multi-level threshold segmentation, Metrics: fitness, PSNR, UQI, SSIM, CPU time, std dev, 12 chest X-ray test images, thresholds up to 30 (+1 more)

### Community 40 - "Community 40"
Cohesion: 0.17
Nodes (11): Kapur entropy objective, Adaptive probability threshold p = tanh(10|bF-S(i)|/(|bF-wF|+eps)), 14 benchmark functions (F1-F7 unimodal, F8-F14 multimodal), Compared: SMA, SOA, MFO, POA, GWO, ESMA, DFSMA, Eight grayscale test images, Historical leader strategy (best plus first and second best of previous generation), ISMA: improved slime mould algorithm, Compared criteria: Otsu, Kapur entropy, minimum cross-entropy (+3 more)

### Community 41 - "Community 41"
Cohesion: 0.15
Nodes (10): 29 mathematical optimization benchmark problems, Bubble-net feeding strategy of humpback whales, Coefficient vectors a (linear decrease 2 to 0), A and C, Encircling prey (agents move toward current best), Search for prey (random agent, exploration when |A|>=1), Spiral updating position (bubble-net attack), 6 structural design problems, Probability switch p=0.5 between shrinking circle and spiral (+2 more)

### Community 42 - "Community 42"
Cohesion: 0.17
Nodes (9): COVID-19 chest X-ray images, Whale Optimization Algorithm (WOA), Ablation of COSI, GS, ADN, CAGWOA (COSI + GS + ADN enhanced WOA), IEEE CEC2014 benchmark, IEEE CEC2019 benchmark, IEEE CEC2022 benchmark, COVID-19 lung X-ray segmentation (+1 more)

### Community 43 - "Community 43"
Cohesion: 0.17
Nodes (8): Slime Mould Algorithm (SMA), CEC2013 benchmark functions, Capacitated Vehicle Routing Problem (CVRP), Two CVRP standard instance packages, Slime Mould Algorithm (SMA), SMA-CSA algorithm, Friedman and Wilcoxon rank-sum tests, Ten state-of-the-art comparison metaheuristics

### Community 44 - "Community 44"
Cohesion: 0.17
Nodes (12): Ma et al.: bald eagle search with crossovers for Kapur thresholding, Future work: dam crack detection, Xing: emperor penguin optimization with Gaussian mutation, Levy flight, adversarial learning, Guo and Peng: improved firefly with energy curve, GWO: grey wolf optimizer (Mirjalili 2014), Fu et al.: improved chimp optimization with Gaussian chaos and OBL, Nguyen et al.: improved moth-flame with Levy flight, Anitha et al.: modified whale optimization algorithm (+4 more)

### Community 45 - "Community 45"
Cohesion: 0.18
Nodes (11): 23 standard benchmark functions, Bloch sphere-based elite population initialization, CEC2017 test suite (dim 30, 50, 100), Compared: AOA, MFO, HHO, GWO, DE, SCA, RCLSMAOA, CSSMA, Complexity O(Max_iter x N x Dim), same as SMA, Greedy selection of best of three Bloch solutions and for next iteration, Local Gaussian perturbation mutation, QCMSMA: multi-strategy enhanced SMA (+3 more)

### Community 46 - "Community 46"
Cohesion: 0.21
Nodes (12): Angeline 1995 adaptation classification, Taxonomy of control techniques by mechanism and EA component, De Jong recommended GA parameters, EA components that can be parameterized, Evidence for change (performance, diversity), Grefenstette meta-GA for parameters, Hinterding, Michalewicz, Eiben survey, Parameter Control in Evolutionary Algorithms (Eiben, Hinterding, Michalewicz 1999) (+4 more)

### Community 47 - "Community 47"
Cohesion: 0.17
Nodes (10): CEC 2008 large-scale suite (100D-1000D), CEC 2017 test suite (10D-100D), Constrained engineering design problems, Exploration behavior (boundary-information and normal-distribution search), Four search behaviors activated under different conditions, Large-scale benchmarks (1000D or beyond), Local search around base point / leaders to prevent premature convergence, No-Free-Lunch theorem (+2 more)

### Community 48 - "Community 48"
Cohesion: 0.18
Nodes (12): Estimation of Distribution Algorithm (EDA), EDA with multi-leader (Wang, Han, Zhao), Equilibrium Optimizer (EO), GWO, Heap-based Optimizer (HBO), HHO, jDEdynNP-F (CEC 2008 DE variant), LSEDA-gl (univariate EDA, CEC 2008) (+4 more)

### Community 49 - "Community 49"
Cohesion: 0.23
Nodes (10): Backend /analyze/compare/ endpoint (seeded Standard, ESMA, ESMA v2), enhanced_vs_standard_ranking.csv and shots2/metrics.json, Dataset images 1096-306 (100 images), Enhanced SMA vs. Standard SMA - Ranked Comparison, Run-to-run noise: 12 unseeded repeats on images 306 and 1092, Median entropy gain 0.0026 is 3-9x smaller than self-noise, Rank 1: image 383, delta Kapur +0.0704 (only row exceeding noise), Full ranking of 100 images by Kapur entropy gain (+2 more)

### Community 50 - "Community 50"
Cohesion: 0.20
Nodes (11): Post-revision ESMA pseudocode, Amplitude a(t) with bounds a_min, a_max, BSDS500 validation (20 images, colour and grayscale), CR/PD performance-feedback adaptive rule, Early stopping after P stalled iterations, About 24% fewer fitness evaluations with kick on tuning images, Single kick (a <- a_max) before early stop, Objective 3: Adaptive Control (+3 more)

### Community 51 - "Community 51"
Cohesion: 0.25
Nodes (10): AOSMA, DFSMA (dispersed foraging SMA), EOSMA (SMA + equilibrium optimizer), MSMA (Tent-map modified SMA), HSCA, AGWO, ESOA improved algorithms, An effective method for global optimization - Improved slime mould algorithm combine multiple strategies (Xiong et al., Egyptian Informatics Journal 2024), Slime Mould Algorithm (SMA, Li et al.), Three categories of SMA improvement: parameters, added search methods, hybridization (+2 more)

### Community 52 - "Community 52"
Cohesion: 0.18
Nodes (11): Multi-strategy SMA with centroid opposition and adaptive mutation (Deng & Liu 2023), SMA with Elite-OBL and quadratic interpolation (Guo et al. 2021), GBSMA: Gaussian barebone mutation + greedy selection (Wu et al. 2023), Glover (1986) metaheuristic concept, MSISMA: Brownian motion + Levy flight + interval adaptive OBL (Qiu et al. 2022), HKTSMA: Improved SMA Based on Multiple Adaptive Strategies (Li et al., KSCE J. Civil Eng. 2024), Particle Swarm Optimization (Kennedy & Eberhart 1995), SMA applications: scheduling, damage detection, water allocation, reactive power, PV (+3 more)

### Community 53 - "Community 53"
Cohesion: 0.22
Nodes (7): ISMA with elite and slight modification strategies (Kaveh et al. 2022), Comparison with classical SMA and other state-of-the-art methods, Three large-scale benchmark dome trusses, Generational replacement in classical SMA, ISMA (improved slime mould algorithm), Premature convergence of SMA, Truss size optimization with natural frequency constraints

### Community 54 - "Community 54"
Cohesion: 0.18
Nodes (8): Differential Evolution (primary test algorithm), Set of 20 benchmark problems, Classic differential evolution (DE/rand/1/bin), DE/current-to-best/1 greedy variant, Promising results for relatively high-dimensional problems with archive, JADE algorithm, Future work: parameter adaptation for multiobjective EAs, Canonical particle swarm optimization comparator

### Community 55 - "Community 55"
Cohesion: 0.22
Nodes (10): DFSMA dispersed foraging SMA (Hu et al. 2022), Yu: ensemble GWO with weighted top-3 wolves for segmentation, ESMA enhanced SMA (Ornek et al. 2022): sine-cosine position update, Lin et al. 2021: enhanced SMA for multilevel thresholding with entropy measures, Chen et al.: multi-strategy shuffled frog leaping for breast cancer, Multi-Level Thresholding Image Segmentation Based on ISMA and Symmetric Cross-Entropy (Jiang et al. 2023), SMA: slime mould algorithm (Li et al. 2020), SMA mechanism: weight W, vb in [-a,a], vc decreasing 1 to 0, random restart z=0.03 (+2 more)

### Community 56 - "Community 56"
Cohesion: 0.18
Nodes (11): Zhang et al.: chaotic reverse SMA with dandelion optimizer, DTSMA dominant swarm with adaptive t-distribution mutation (Yin 2022), Future work: multi-objective SMA, photovoltaic, financial forecasting, HG-SMA hierarchical guided SMA (Hu 2023), No Free Lunch theorem, Multi-Strategy Enhanced Slime Mould Algorithm for Optimization Problems (Duan et al. 2025), PSO (Kennedy and Eberhart), RCLSMAOA hybrid SMA and arithmetic optimization (Chen 2023) (+3 more)

### Community 57 - "Community 57"
Cohesion: 0.18
Nodes (10): Approaching food (position update toward best with vb), 33 benchmark functions, Four classical engineering design problems (constrained), Grabbling food (random re-initialization with probability z), No-Free-Lunch theorem, Slime mould diffusion and foraging behavior (bio-oscillator), Slime Mould Algorithm (SMA), Public source code (alimirjalili.com/SMA) (+2 more)

### Community 58 - "Community 58"
Cohesion: 0.20
Nodes (10): (1+1)-CMA-ES (elitist CMA-ES), CMA-ES (covariance matrix adaptation evolution strategy), Constraint handling for CMA-ES, Covariance matrix adaptation, Well-tuned default hyperparameter setting (quasi-hyperparameter-free), Invariance properties of CMA-ES, Multi-objective CMA-ES, Multivariate Gaussian sampling distribution (mean, step-size, covariance) (+2 more)

### Community 59 - "Community 59"
Cohesion: 0.22
Nodes (9): Cone Beam CT for Dental and Maxillofacial Radiology: Evidence-Based Guidelines (SEDENTEXCT, EC Radiation Protection 172, 2012), Dental Cone Beam Computed Tomography (CBCT), Euratom Basic Safety Standards Directive 96/29, Euratom Medical Exposures Directive 97/43, Evidence-based guidelines: justification, optimization, referral criteria, Justification of patient exposure, Optimisation of patient and staff protection, Quality assurance / acceptance testing of dental CBCT units (+1 more)

### Community 60 - "Community 60"
Cohesion: 0.20
Nodes (10): ABC with chaotic initialization and differential evolution for satellite images, Bacterial foraging algorithm variants and PSO-BFA hybrid, Equilibrium optimizer and ranking-based IMPA for chest X-ray thresholding, GA-based thresholding (real-coded GA, cluster-validity bounds), Metaheuristics applied to ISP: ACO, BCA, CS, SOS, HHA, FPA, GWO, MFA, MVO, ALO and Locust Search Algorithm for thresholding, Otsu and fuzzy entropy objectives, HSMA_WOA: hybrid SMA + WOA for chest X-ray image segmentation (Abdel-Basset, Chang, Mohamed) (+2 more)

### Community 61 - "Community 61"
Cohesion: 0.20
Nodes (10): AOSMA: adaptive opposition-based learning, ASMA: adaptive parameter selection + opposition learning, Classic and recent metaheuristics: GA, DE, IA, ACO, PSO, SA, WOA, HHO, GWO, Chaotic SMA variants (CSMA, CO-SMA), ISMA borrowing two Sine Cosine Algorithm equations, Other cited optimizers: WSA, FDB, RDA, DA, MGO, SMO, SPO, Improved SMA based on hybrid strategy of Cauchy mutation and simulated annealing (SMA-CSA; Zhang, Liu, Bai; PLOS ONE 2023), SMA with Brownian motion, tournament selection and adaptive beta-hill climbing (+2 more)

### Community 62 - "Community 62"
Cohesion: 0.20
Nodes (10): Artificial Bee Colony (ABC), Differential Evolution (DE), Genetic Algorithm (GA), Grey Wolf Optimizer (GWO), Harris Hawks Optimizer (HHO), Moth-Flame Optimization (MFO), Monismith and Mayfield slime-mould (Dictyostelium) optimizer, Slime mould algorithm: A new method for stochastic optimization (Li, Chen, Wang, Heidari, Mirjalili, FGCS 2020) (+2 more)

### Community 63 - "Community 63"
Cohesion: 0.20
Nodes (10): Ant Colony Optimization (ACO), Differential Evolution (DE), Genetic Algorithm (GA), Gravitational Search Algorithm (GSA), Grey Wolf Optimizer (GWO), The Whale Optimization Algorithm (Mirjalili and Lewis, Advances in Engineering Software 2016), Particle Swarm Optimization (PSO), Simulated Annealing (SA) (+2 more)

### Community 64 - "Community 64"
Cohesion: 0.20
Nodes (9): Conteh and Du 2025 (chaotic logistic-map initialisation), Fix 6: describe iSMA as chaotic logistic-map initialisation, Conteh and Du 2025 (iSMA, D20), Duan 2025 (D31), Hu et al. 2024 modified gray wolf thresholding (D44, uncited), Issue 6: iSMA initialisation (quasi-uniform vs logistic map), Jansen and Wegener 2001 plateaus of constant fitness (D45, uncited), Li, Bai and Gao 2021 (D24, Latin hypercube) (+1 more)

### Community 65 - "Community 65"
Cohesion: 0.22
Nodes (10): Kapur's entropy (primary ranking metric), PSNR, One-sided sign test p~2e-23 on 93/97 decisive comparisons, Enhanced SMA, Standard SMA, SSIM, Enhanced wins entropy, PSNR and SSIM together on 31/100 images, Result: Enhanced beats Standard on Kapur in 93/100 images (4 losses, 3 ties) (+2 more)

### Community 66 - "Community 66"
Cohesion: 0.22
Nodes (9): CEC2013 and CEC2017 benchmark suites (39 functions), EISMA (Elite-learning Improved SMA), Information-exchange hybrid elite learning operator, Levy flight, Population mean position combined with Levy flight, Pressure vessel design, Robot gripper problem, Friedman and Wilcoxon tests (+1 more)

### Community 67 - "Community 67"
Cohesion: 0.25
Nodes (9): CMA-ES with rank-mu covariance update, Covariance matrix adaptation, CSA-ES: cumulative step size adaptation, Evolution path, Hansen and Ostermeier 1996 CMA-ES, Intermediate recombination, Gaussian mutation operator, Self-adaptation of mutation step sizes (+1 more)

### Community 68 - "Community 68"
Cohesion: 0.25
Nodes (9): Global step size adaptation, 1/5th success rule (Rechenberg 1973), Rechenberg 1973 Evolutionsstrategie, Adaptive parameter control (feedback), Adaptive penalty (Bean and Hadj-Alouane), Dynamic penalty (Joines and Houck), 1/5 success rule, Penalty functions for constrained optimization (+1 more)

### Community 69 - "Community 69"
Cohesion: 0.22
Nodes (9): Asian Social Project Services, Inc. (consultant), Dental caries and DMFT index, Department of Health, Disease Prevention and Control Bureau, Recommendations for oral health program, Oral health clinical assessment survey, National Survey on Oral Health (NSOH) in the Philippines 2018 (DOH Final Report), Periodontal disease and loss of attachment, Philippines survey population (2018) (+1 more)

### Community 70 - "Community 70"
Cohesion: 0.25
Nodes (7): Boundary handling by penalizing infeasible individuals, Restart strategy with constant population size (baseline), Hansen & Kern: Evaluating the CMA evolution strategy on multimodal test functions, IPOP-CMA-ES (restart CMA-ES with increasing population size), Larger population improves CMA-ES on multimodal functions (Hansen & Kern), Restart strategy with independent restarts, Initial point sampled uniformly, sigma0 = (B-A)/2

### Community 71 - "Community 71"
Cohesion: 0.25
Nodes (8): Prior frequency-constrained methods: OMGSA, HS+FA, DPSO, enhanced DE, GA, PSO, SMA hybrid for chest X-ray segmentation (cited), Taxonomy: evolutionary, swarm, physics, human-based, Nguyen et al.: SMA stuck in local optima on large problems, Improved SMA with elitist strategy for structural optimization with natural frequency constraints (Kaveh et al., Computers & Structures 2022), Frequency sensitivity to layout vs size changes (Sergeyev & Mroz), Other SMA applications: chest X-ray segmentation, ANN water demand, Original SMA source code by Heidari

### Community 72 - "Community 72"
Cohesion: 0.29
Nodes (6): Cauchy inverse cumulative distribution adaptive search operator, Heavy-tailed Cauchy distribution, Wang et al.: Harris hawk with Cauchy inverse CDF and tangent flight, Deterministic parameter control, Parameter control (change during run), Time-varying mutation step size sigma(t)

### Community 73 - "Community 73"
Cohesion: 0.25
Nodes (6): LeadingOnes benchmark, Parameter control in evolutionary algorithms, Expected runtime ~0.68 n^2 + o(n^2) for s=e-1, Self-adjusting (1+1) EA (multiplicative mutation-rate update), Lemma: self-adjusted rate tracks target rate ln(s+1)/Lo(x), Adaptive combined mutation mechanism

### Community 74 - "Community 74"
Cohesion: 0.25
Nodes (8): Fix 19: reword SOP 1 and state z and vc removal, Fix 20: split speed (early stopping) from accuracy (success rule), Fix 25: acknowledge ordering and equal-fitness drive gain, not LHS, Deng and Liu 2023 (AGSMA, D08), Issue 19: SOP 1/SOP 3 blame W, z, vc that ESMA treats differently, Issue 20: speed comes from early stopping, accuracy from success rule, Issue 25: SOP 2 contradicted by own LHS ablation, SOP 3: fixed parameter scheduling

### Community 75 - "Community 75"
Cohesion: 0.32
Nodes (7): Bei et al. 2024 (SMA-MLS, D36), Faramarzi et al. 2020 Equilibrium Optimizer (D49, uncited), Kaveh et al. 2022 (D27), SOP 1: single-leader weight dependence, Wang et al. 2023 (WLS, D39), Xiong et al. 2024 (D06), Yin et al. 2022 (D10)

### Community 77 - "Community 77"
Cohesion: 0.29
Nodes (7): Storn & Price DE (1997), Self-adaptive DESAP and SPDE, Fuzzy-logic adaptive DE, jDE, JADE: Adaptive Differential Evolution With Optional External Archive (Zhang & Sanderson; IEEE TEVC 2009), SaDE, SaNSDE

### Community 78 - "Community 78"
Cohesion: 0.47
Nodes (6): A Restart CMA Evolution Strategy With Increasing Population Size (Auger & Hansen, CEC 2005), CEC 2005 special session real-parameter test suite (25 functions), Hansen & Ostermeier: Completely derandomized self-adaptation, Rastrigin function, Success performance criterion, Suganthan et al.: CEC 2005 problem definitions

### Community 79 - "Community 79"
Cohesion: 0.33
Nodes (6): (mu/mu_w, lambda)-CMA-ES, Covariance matrix adaptation with evolution path, Cumulative step-size adaptation (path length control), Default population size growing with log n, Log-linear convergence on convex-quadratic functions, Weighted recombination of best offspring

### Community 80 - "Community 80"
Cohesion: 0.33
Nodes (5): Three exploitation movement strategies (weights w11,w12,w13), Two exploration movement strategies, Short vs long movement distance (step-length parameter beta), Two movement strategies chosen by a parameter function, Personal best and global best positions

### Community 81 - "Community 81"
Cohesion: 0.40
Nodes (5): Stop: covariance condition number above 1e14 (conditioncov), Stop: zero range of best function values (equalfunvalhist, TolFun 1e-12), Stop: noeffectaxis and noeffectcoord, Restart stopping criteria, Stop: step-size and evolution path below TolX 1e-12

### Community 82 - "Community 82"
Cohesion: 0.40
Nodes (3): Student t-distribution (Cauchy at df=1, Gaussian as df to infinity), IFFA: firefly with Cauchy mutation and neighborhood strategy, DTSMA: dominant swarm + adaptive t-distribution mutation

### Community 83 - "Community 83"
Cohesion: 0.40
Nodes (5): Deep-learning segmentation (nnU-Net, fetal MRI, brain tumor), Improved Latin hypercube sampling initialization-based WOA for COVID-19 X-ray multi-threshold segmentation (Wang et al., Sci Rep 2024), Five segmentation categories: deep learning, clustering, histogram, edge, thresholding, Swarm algorithms list: DE, ACO, WDO, MFO, SCA, CPA, BA, HGS, HHO, PSO, FA, GWO, RUN, Prior WOA variants (army planning, TSP, structural damage, gas usage, cloud scheduling)

### Community 84 - "Community 84"
Cohesion: 0.40
Nodes (4): Acceleration by distance, Cornfield vector simulation, Holland 1992 Adaptation in Natural and Artificial Systems, Velocity update: v += 2*rand*(pbest-x) + 2*rand*(gbest-x)

### Community 85 - "Community 85"
Cohesion: 0.40
Nodes (4): Color image segmentation (RGB channels), Kapur entropy objective, Multilevel thresholding (MT) image segmentation, Otsu between-class variance method

### Community 86 - "Community 86"
Cohesion: 0.60
Nodes (4): Auger and Hansen 2005 restart CMA-ES (D41, uncited), Doerr et al. 2019 self-adjusting mutation rates (D42, uncited), Lu et al. 2020 (D03), Watanabe et al. 2023 (1+1)-CMA-ES with margin (D48, uncited)

### Community 87 - "Community 87"
Cohesion: 0.50
Nodes (4): Differential evolution, Equilibrium optimizer, Genetic algorithm, Four categories: evolution, physics, human, swarm

### Community 88 - "Community 88"
Cohesion: 0.50
Nodes (4): Kapur's entropy objective, 2D Kapur's entropy, Multi-threshold image segmentation (MTIS), Nonlocal means and 2D histogram

### Community 89 - "Community 89"
Cohesion: 0.50
Nodes (4): Rapid mixing Theta(sqrt(n) log n) on plateau, Sudholt 2020 noise robustness, mixing argument, Combined analysis of search-point chain and Hamming-level chain, Vitanyi 2000 rapidly mixing Markov chains

### Community 90 - "Community 90"
Cohesion: 0.50
Nodes (4): Fix 4: replace RP172 claim with Mao 2021 evidence, Mao et al. 2021 (uneven grayscale evidence), European Commission 2012 (RP172 SEDENTEXCT CBCT guideline), Issue 4: European Commission 2012 is a CBCT guideline

### Community 91 - "Community 91"
Cohesion: 0.67
Nodes (3): Binary optimization domain, Integer optimization domain, Mixed-integer black-box optimization

### Community 92 - "Community 92"
Cohesion: 0.67
Nodes (3): Fix 3: three-way SMA update rule (rand < z first), Issue 3: standard SMA update rule described two ways, Standard Slime Mould Algorithm (SMA)

### Community 93 - "Community 93"
Cohesion: 0.67
Nodes (3): Fix 5: rewrite Abdel-Basset paragraph to reported results, Abdel-Basset et al. 2020, Issue 5: unsupported Abdel-Basset noise-dampening claim

### Community 94 - "Community 94"
Cohesion: 0.67
Nodes (3): Fix 22: relabel supplementary features as ESMA-RC, ESMA-RC variant (old CR/PD design), Issue 22: RF/YOLO use ESMA-RC but labelled ESMA

## Ambiguous Edges - Review These
- `Dice and IoU metrics` → `Results: ESMA vs standard SMA on 300 DENTEX images`  [AMBIGUOUS]
  Slime Mould Algorithm (SMA) Oct 21 11PM Thesis Paper.md · relation: conceptually_related_to
- `Cone Beam CT for Dental and Maxillofacial Radiology: Evidence-Based Guidelines (SEDENTEXCT, EC Radiation Protection 172, 2012)` → `No metaheuristics content in read pages; medical-imaging radiation protection document`  [AMBIGUOUS]
  01_Deduplicated/Cone Beam CT for Dental and Maxillofacial Radiology (Evidence-Based Guidelines).pdf · relation: references
- `DENTEX dental OPG dataset (300 images)` → `Mao et al. 2021 and 2025 (D14, D12)`  [AMBIGUOUS]
  05_Summary/Thesis_Review_2026-10-21.md · relation: conceptually_related_to

## Knowledge Gaps
- **595 isolated node(s):** `Evidence strength labels (Strong/Moderate direct, other host algorithm, indirect)`, `Evidence labels: Direct / Direct other algorithm / Indirect`, `PATCH_sma_algorithms flags (weight_mode, accept_equal, adapt, a_max, kicks)`, `ESMA settings N=30, T=100, k=5, a0=1.0, a_min=0.05, a_max=3.0, P=20`, `ESMA pseudocode before and after panel revision` (+590 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 659 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **3 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `State-aware stagnation handling framework (SAS)` connect `Multi-Strategy DE-SMA` to `SMA Variants (MSMA, BWSMA)`?**
  _High betweenness centrality (0.006) - this node is a cross-community bridge._
- **Are the 3 inferred relationships involving `SMA Thesis Paper Oct 21 11PM (md)` (e.g. with `Thesis citation check: none of D40-D48 is cited in the thesis (2026-10-06 version)` and `Converted: SMA Thesis Paper Oct 21 11PM`) actually correct?**
  _`SMA Thesis Paper Oct 21 11PM (md)` has 3 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Evidence strength labels (Strong/Moderate direct, other host algorithm, indirect)`, `Evidence labels: Direct / Direct other algorithm / Indirect`, `PATCH_sma_algorithms flags (weight_mode, accept_equal, adapt, a_max, kicks)` to the rest of the system?**
  _595 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `ESMA & Grey Wolf Context` be split into smaller, more focused modules?**
  _Cohesion score 0.05647058823529412 - nodes in this community are weakly interconnected._
- **Are the 3 inferred relationships involving `Particle swarm optimization algorithm` (e.g. with `PSO (Kennedy and Eberhart)` and `GWO: grey wolf optimizer (Mirjalili 2014)`) actually correct?**
  _`Particle swarm optimization algorithm` has 3 INFERRED edges - model-reasoned connections that need verification._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `Dice and IoU metrics` and `Results: ESMA vs standard SMA on 300 DENTEX images`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `Cone Beam CT for Dental and Maxillofacial Radiology: Evidence-Based Guidelines (SEDENTEXCT, EC Radiation Protection 172, 2012)` and `No metaheuristics content in read pages; medical-imaging radiation protection document`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._