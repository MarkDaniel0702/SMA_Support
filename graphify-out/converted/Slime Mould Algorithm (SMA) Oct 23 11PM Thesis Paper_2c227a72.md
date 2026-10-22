<!-- converted from Slime Mould Algorithm (SMA) Oct 23 11PM Thesis Paper.docx -->


AN ENHANCEMENT OF SLIME MOULD ALGORITHM APPLIED IN AUTOMATED DENTAL IMAGE ANALYSIS SYSTEM                                               FOR SEGMENTATION OF ABNORMALITIES IN                                                              ORTHOPANTOMOGRAM IMAGES


A Thesis Presented to the
Faculty of the Computer Science Department
College of Information Systems and Technology Management
Pamantasan ng Lungsod ng Maynila
(University of the City of Manila)
Intramuros, Manila


In Partial Fulfillment of the Requirements for the Degree
Bachelor of Science in Computer Science (BSCS)


By:

Apelledo, Mark Daniel A.
Camus, Angel Lyn R.





Prof. Jamillah S. Guialil                                                                                                                    Thesis Adviser

October 2026

APPROVAL SHEET
The thesis hereto titled
AN ENHANCEMENT OF SLIME MOULD ALGORITHM APPLIED IN AUTOMATED DENTAL IMAGE ANALYSIS SYSTEM                                               FOR SEGMENTATION OF ABNORMALITIES IN                                                              ORTHOPANTOMOGRAM IMAGES
prepared and submitted by APELLEDO, Mark Daniel A. and CAMUS, Angel Lyn R.  in partial fulfillment of the requirements for the degree of Bachelor of Science in Computer Science has been examined and is recommended for acceptance and approval for ORAL EXAMINATION.

_____________________                                      ___________________
Prof.  Jamillah S. Guialil                                          Dr. Khatalyn E. Mata
Thesis Adviser                                                 Thesis Coordinator

PANEL OF EXAMINERS

Approved by the Committee on Oral Examination
with a grade of _________ on _______.

_______________________                          	 _______________________
Dr. Dan Michael A. Cortez			 Mr. Neil Marcus T. Manubay
Panel Member                                                   Panel Member

Accepted and approved in partial fulfillment of the requirements for the degree of Bachelor of Science in Computer Science.

_______________________                               	______________________
Dr. Ronald B. Fernandez                            		Dr. Khatalyn E. Mata
CS Chairperson                                                     	               Dean
College of Information Systems and 			  College of Information Systems and
Technology Management                                              Technology Management

TABLE OF CONTENTS
TITLE PAGE	i
APPROVAL SHEET	ii
TABLE OF CONTENTS	iii
LIST OF FIGURES	iv
Chapter ONE	1
1.1 Background of the Study	1
1.2 Statement of the Problem	4
1.3 Objective of the Study	9
1.4 Significance of the Study	9
1.5 Scope and Limitations	10
1.6 Definition of Terms	12
Chapter TWO	20
2.1 Related Literature	20
2.1.1 Local Literature	20
2.1.2 International Literature	21
2.2 Related Studies	27
2.2.1 Local Studies	27
2.3 Synthesis	38
Chapter THREE	50
3.1 Research Design	50
3.2 Proposed Algorithm and System Architecture	52
3.3 System Requirements	61
3.4 Theories, Methods, and Tools	65
Chapter FOUR	87
Chapter FIVE	106
REFERENCES	109




LIST OF FIGURES
| Figure No. | Figure Title | Page |
| --- | --- | --- |

Figure 1.1 Premature Convergence due to Single-Leader Weight Dependence	5
Figure 1.2 Random Initialization Causes Uneven Coverage	6
Figure 1.3 Fixed Parameter Causes Stagnation	8
Figure 2.1 Literature map of the Enhanced Slime Mould Algorithm	37
Figure 3.1 ESMA Pseudocode	56
Figure 3.2 System Architecture	57
Figure 3.4 System Flowchart	83
Figure 4.1 Standard SMA vs. ESMA Segmentation Output (Sample OPG Image)	88











iv
LIST OF TABLES
| Table No. | Table Name | Page |
| --- | --- | --- |

Table 2.1 Feasibility Precedent for Multi-Modification Internal Enhancement	40
Table 2.2 Evidence Mapping for the Three Proposed ESMA Objectives	41
Table 2.3 Task-Aligned Precedent (SMA-MLS)	45
Table 2.4 Task-Aligned Precedents in Medical & Image Segmentation	46
Table 2.5 Justification for SMA Selection (vs. PSO, GWO, WOA)	47
Table 3.1. Local Workstation Hardware Requirements	61
Table 3.2. Software Requirements and Dependencies	62
Table 3.3. ESMA Parameter Values and Basis for Selection	81
Table 4.1 Comparative Performance of Standard SMA and ESMA	86
Table 4.2 Objective 1: Ablation of the Leader Mechanism	89
Table 4.3 Objective 2: Ablation of Initialization, Ordering, and Acceptance	91
Table 4.4 Objective 3: Ablation of the Control Rule and Early Stopping	93
Table 4.5 Standard SMA, ESMA-RC Variant, and ESMA	94
Table 4.6 Sensitivity of the ESMA to the Number of Leaders k	94
Table 4.7 Contribution of Each Component	95
Table 4.8 Objective 1: Comparison of Leader Strategies	97
Table 4.9 Objective 2: Comparison of Population Handling Strategies	98
Table 4.10 Objective 3: Comparison of Parameter Control Strategies	99
Table 4.11 Comparison of ESMA with Other SMA Variants	100
Table 4.12 Hit Rate (%) by Number of Thresholds	101
Table 4.13 DENTEX Classifier Performance by Segmentation Source	102
Table 4.14 YOLO Detection Performance of the Two Deployed Detectors	104

v

# Chapter ONE
INTRODUCTION
## 1.1 Background of the Study
The Slime Mould Algorithm (SMA) is a nature-inspired metaheuristic introduced by Li et al. (2020), modeled after the oscillatory foraging behavior of the plasmodium Physarum polycephalum. The organism navigates its environment by constructing adaptive vein networks that efficiently connect food sources through positive and negative feedback mechanisms, which are mathematically encoded in SMA's weight-based position update strategy. Since its introduction, SMA has attracted considerable research attention due to its simple structure, parameter efficiency, and competitive performance across a wide range of benchmark optimization problems (Li et al., 2020). These properties have motivated its application in diverse engineering and scientific domains, including medical image segmentation tasks such as COVID-19 chest X-ray segmentation (Abdel-Basset et al., 2020) and histological image analysis (X. Chen et al., 2022). Nevertheless, documented limitations in SMA's core mechanisms, particularly its single-leader dependence, biased weight distribution, and rigid exploration-exploitation control, have been shown to reduce its effectiveness in high-dimensional and complex search spaces (Wei et al., 2024; Kaveh et al., 2022).
In the field of dental diagnostics, the Orthopantomogram (OPG), commonly referred to as a panoramic radiograph, has become one of the most widely used imaging modalities in clinical practice. OPG images provide a comprehensive two-dimensional view of the full dentition, supporting jaw structures, and surrounding tissues in a single exposure, making them indispensable for the detection of dental abnormalities including caries, periapical lesions, alveolar bone loss, and impacted teeth. Despite their clinical value, the accurate interpretation of OPG images remains challenging due to the presence of noise, low-contrast regions, and overlapping anatomical structures inherent to panoramic radiography. Manual segmentation by dental professionals is time-consuming, labor-intensive, and susceptible to inter-observer variability, highlighting the critical need for automated, objective, and reproducible segmentation methods that can support clinical decision-making.
Multilevel thresholding has been widely adopted as an effective technique for the automated segmentation of medical images, wherein the grayscale intensity histogram of an image is partitioned into multiple classes by identifying optimal threshold values that maximize inter-class separability. When applied to OPG images, this approach must precisely locate threshold combinations that distinguish diagnostically significant structures, such as enamel, dentin, pulp, and surrounding bone, from one another and from the image background. As the number of thresholds increases to capture finer anatomical detail, the computational cost of exhaustive search grows exponentially, rendering it infeasible for practical applications. Metaheuristic optimization algorithms are therefore employed to efficiently search the threshold space and identify near-optimal solutions without requiring gradient information or exhaustive enumeration.
This study proposes targeted enhancements to the Slime Mould Algorithm for the automated segmentation of dental abnormalities in OPG images. The proposed modifications address three core components of the standard SMA: a multi-leader guidance strategy replaces the original single-best-leader position update mechanism, a quasi-uniform initialization and ordered search strategy replaces random uniform population initialization and unordered threshold handling, and a success-rate adaptive control mechanism replaces the fixed switching parameter and iteration-based oscillation schedule. These enhancements are designed to collectively improve population diversity, ensure structured coverage of the threshold search space, and enable dynamic adjustment of the exploration-exploitation balance in response to actual search progress. By addressing the documented algorithmic limitations of the standard SMA, the proposed algorithm aims to deliver more accurate, consistent, and clinically meaningful segmentation of dental abnormalities across OPG images of varying contrast and artifact complexity.

Existing Algorithm:


## 1.2 Statement of the Problem
Despite its competitive performance across various optimization benchmarks, the standard Slime Mould Algorithm exhibits three structural limitations rooted in its core mathematical components. These limitations reduce the algorithm's effectiveness when applied to multilevel thresholding segmentation of dental orthopantomogram images, where the search space is high-dimensional, and the intensity histogram contains numerous overlapping regions that correspond to distinct anatomical structures and pathological abnormalities.
Single-Leader Weight Dependence Reduces Segmentation Accuracy by Causing Premature Convergence
The standard SMA assigns an adaptive weight W to each agent based solely on its fitness relative to a single global best individual Xb, meaning the entire population’s movement is governed by one reference point throughout the search. When this leader occupies a local optimum, no alternative guidance exists, causing the swarm to converge toward the same suboptimal region with no built-in corrective mechanism. Conteh and Du (2025) note that the SMA often uses the best solution of the previous iteration, so that population diversity decreases and the search converges early. Kaveh et al. (2022) report that the classical SMA often converges prematurely to non-optimal solutions, especially in large-scale problems; Xiong et al. (2024) observe that the entire population tends to converge toward the best individual Xb, so that when this individual deviates from the correct direction the search can become trapped in a premature state; and Bei et al. (2024) demonstrate that the probability of an agent abandoning its orientation toward the current best individual for broader global search is very small, making escape practically impossible without external modification. In dental OPG segmentation, this causes the algorithm to settle on suboptimal threshold configurations that fail to distinguish clinically significant structures, such as carious lesions, periapical pathologies, and alveolar bone loss, from surrounding tissue.
Figure 1.1. At Iteration 5, agents are spread across the space, but Xb is already locked onto the local optimum, pulling all movement away from the global optimum in the upper-right, which remains completely unreached.

### Figure 1.1 Premature Convergence due to Single-Leader Weight Dependence
Random Initialization and Unordered Thresholds Degrade Segmentation Performance Through Search Space Coverage Gaps
The standard SMA initializes its population using a random uniform distribution that provides no guarantee of even coverage, frequently producing clusters of agents in some regions while leaving others entirely unexplored. Conteh and Du (2025) identify this directly, noting that initialization depends entirely on random uniform numbers that do not cover the search space, leading to poor convergence and low diversity from the outset. H. Chen et al. (2022) replaced the original random initialization with chaotic maps in order to improve population diversity; Bei et al. (2024) demonstrate that even well-known chaotic sequences produce non-uniform distributions; and Deng and Liu (2023) report that random initialization in the SMA may lead to an uneven population distribution, reduced diversity, and low population quality. The problem continues beyond initialization. Throughout the search, the standard SMA keeps each agent’s thresholds in arbitrary order, so the same segmentation can be represented by many different positions, and the position update combines thresholds from different agents that do not correspond to each other. Because thresholds are applied as whole gray levels, many nearby positions also produce exactly the same fitness, and an agent that accepts only strictly better positions stops moving in these flat regions. In dental OPG segmentation, these gaps mean that entire ranges of threshold combinations, including potentially the global optimum for delineating dental abnormalities, are never evaluated, both at the start of and during the search.
Figure 1.2. The standard SMA's random initialization shows agents clustering in the lower-left. At the same time, a clear coverage gap appears in the lower-right, with only 1 out of 30 agents landing near the optimal region.

### Figure 1.2 Random Initialization Causes Uneven Coverage



Fixed Parameter Scheduling Reduces Convergence Speed by Preventing Adaptive Response to Search Stagnation
The standard SMA governs its exploration-exploitation balance through predetermined, iteration-based schedules with no sensitivity to actual search progress: the switching probability z is fixed at 0.03, and the oscillation parameters vb and vc decrease based solely on iteration count, regardless of whether the algorithm is improving, stalled, or converging. Conteh and Du (2025) identify this as one of the most deficient features of the standard SMA, noting that overreliance on a fixed balance leads to stagnation, particularly when excessive exploitation traps the algorithm in local optima with no capacity to escape. Deng and Liu (2023) state that z is a constant determined experimentally and that this fixed-value strategy is not suitable for the nonlinear and highly complex optimization process of the SMA, replacing it with a nonlinear switch probability; and Duan et al. (2025) note that the oscillation parameter vc decreases linearly from 1 to 0, a schedule that may not effectively balance global and local search. In dental OPG segmentation, this rigidity prevents the algorithm from adapting when threshold improvement stalls, causing it to terminate at suboptimal boundaries that either over- or under-segment pathological regions such as carious lesions and periapical abscesses.
Figure 1.3. The fitness line flattens into a prolonged stagnation zone while the exploration rate z stays completely flat at 0.03 the entire time, unable to respond even when progress has fully stopped.


### Figure 1.3 Fixed Parameter Causes Stagnation
## 1.3 Objective of the Study
This study aims to enhance the Slime Mould Algorithm by modifying three of its core components and to apply the enhanced algorithm to the automated segmentation of dental abnormalities in orthopantomogram images. Specifically, the study seeks to achieve the following objectives.
To use a Multi-Leader Guidance strategy in which each agent follows one leader selected from the top-k best-performing individuals, to prevent the premature convergence caused by the standard SMA’s dependence on a single best leader.
To apply a Quasi-Uniform Initialization and Ordered Search strategy that combines Latin Hypercube Sampling initialization, ordered thresholds, and acceptance of equal-fitness moves, to maintain coverage of the threshold search space at the start of and throughout the search.
To integrate a Success-Rate Adaptive Control mechanism with early stopping that adjusts the search oscillation bound according to the proportion of improving agents, to prevent stagnation caused by the standard SMA’s fixed parameter settings.
## 1.4 Significance of the Study
This study holds significant value across multiple domains, from algorithmic research to clinical practice. The following groups stand to benefit from the findings of this research:
To Algorithm Researchers and Computer Scientists. This study contributes an empirically verified set of modifications to a widely used metaheuristic algorithm, along with a systematic ablation methodology, an exact-optimum reference solver for evaluating multilevel thresholding algorithms, and a component-level comparison against published SMA variants on standard grayscale and colour test images. These contribute a reusable evaluation framework applicable beyond dental image segmentation to other Kapur’s-entropy-based optimization problems.
To Dentists and Student Dentists. The proposed system offers a supplementary reference tool for reviewing panoramic radiographs, potentially reducing manual interpretation time and providing a consistent, repeatable second look at OPG images. For student dentists in particular, the system’s side-by-side segmentation comparison can serve as an educational aid for studying threshold-based image analysis and radiographic pattern recognition, supporting clinical training rather than replacing supervised instruction.
To Patients. The system's side-by-side visual segmentation output gives dentists an immediate, tangible aid for explaining findings directly to patients during consultation, allowing them to point to and walk through exactly where and why a region was flagged rather than relying on verbal description alone. This is particularly valuable for visual learners, who often understand and retain information more effectively when shown a clear image alongside the explanation, supporting better patient comprehension of their own dental condition and encouraging more informed decisions about treatment.
To Medical Imaging Developers and Engineers. This study provides a validated optimization pipeline for OPG image segmentation that addresses common challenges such as initialization sensitivity and poor adaptability to varying image conditions. The proposed enhancements and the testing methodology used to verify them serve as a practical reference for building more robust segmentation modules in dental imaging software.
## 1.5 Scope and Limitations
This section defines the boundaries of the study and acknowledges constraints that may affect the generalizability and interpretation of its findings.
This study is focused on the development and evaluation of an enhanced version of the Slime Mould Algorithm through three targeted modifications: a multi-leader guidance strategy, a quasi-uniform initialization and ordered search strategy, and a success-rate adaptive control mechanism, and its application to the automated multilevel thresholding-based segmentation of dental abnormalities in orthopantomogram images. The proposed algorithm is assessed against the standard Slime Mould Algorithm using 300 real dental OPG images from the DENTEX dataset, evaluated via paired statistical testing to measure improvements in segmentation quality and optimization behavior. To evaluate the algorithm independently of the dental application, it is also tested on 20 images from the BSDS500 dataset in both grayscale and colour, where colour images are segmented channel by channel (red, green, and blue), and compared with four published SMA variants (BWSMA, SMA-MLS, AGSMA, and QCMSMA), both as complete algorithms and component by component.
As a supplementary, exploratory extension beyond the core segmentation objectives, this study also evaluates whether the proposed algorithm’s segmentation improvements carry over to two downstream tasks: a Random Forest diagnosis classifier and a YOLO-based per-tooth detector, both trained on the DENTEX dataset and a supplementary Mendeley dental radiograph dataset. These supplementary components are exploratory in nature, achieve modest accuracy, and are not validated diagnostic tools; they do not extend the scope of this study’s core algorithmic contribution and should not be interpreted as clinically deployable outputs.
The dental application is limited to grayscale OPG images and does not extend to other dental imaging modalities such as cone beam computed tomography (CBCT) or intraoral radiographs. The comparison with BWSMA, SMA-MLS, AGSMA, and QCMSMA uses re-implementations based on the equations published in each paper, as the original code was not available, and details not specified in the papers were filled in with documented assumptions. A supplementary benchmark against PSO, GWO, and WOA is additionally reported solely to justify the selection of SMA as the base algorithm, and does not constitute a full comparative benchmarking against other metaheuristic families. All experiments were conducted on a CPU-only local workstation, without GPU acceleration. Beyond dental OPG images and the BSDS500 test images, the proposed enhancements may require further validation before being applied to other medical imaging domains or optimization problems.
## 1.6 Definition of Terms
The definitions provided below clarify the specific application of technical terminology within the context of this research:
Adaptive Weight (W). A position-specific parameter in the Slime Mould Algorithm that quantifies the relative fitness of each search agent with respect to the best and worst fitness values in the current population, used to modulate the influence of the best agent on individual position updates.
BSDS500 (Berkeley Segmentation Dataset 500). A public dataset of 500 natural colour images widely used to evaluate image segmentation methods. In this study, 20 BSDS500 images, in both colour and grayscale versions, are used to evaluate the proposed algorithm independently of the dental application.
Caries. Tooth decay caused by bacterial acid production that progressively demineralizes and destroys enamel and dentin. Caries is one of four diagnostic categories classified by the supplementary Random Forest classifier and YOLO detector in this study (Section 4.4), and was the most frequently occurring finding in the DENTEX dataset.
CBCT (Cone Beam Computed Tomography). A specialized dental imaging modality that produces three-dimensional volumetric images of the dentition and surrounding anatomical structures. Distinguished from the OPG by its three-dimensional output and significantly higher radiation dose, CBCT falls outside the scope of this study, which is limited to two-dimensional grayscale orthopantomogram images.
Deep Caries. An advanced stage of dental caries in which decay has progressed close to or into the dental pulp, the innermost tissue containing nerves and blood vessels. Deep Caries is treated as a diagnostic category distinct from Caries in this study's supplementary classification and detection components (Section 4.4), reflecting its greater clinical severity.
Dental Abnormality. Any structural or pathological deviation from normal dental anatomy detectable in radiographic images, including but not limited to dental caries, periapical lesions, alveolar bone loss, and impacted teeth.
Dice Score (Dice Similarity Coefficient). An overlap-based image segmentation evaluation metric that quantifies the degree of spatial overlap between a segmented region and a reference region, expressed as twice the size of the intersection divided by the sum of the two region sizes. Dice values range from 0 (no overlap) to 1 (perfect overlap). In the comparative analysis of this study, Dice Score is used alongside IoU and SSIM to evaluate structural boundary preservation.
ESMA (Enhanced Slime Mould Algorithm). The proposed algorithm of the present study, incorporating three targeted internal modifications to the standard SMA: (1) a multi-leader guidance strategy replacing single-best-leader dependence, (2) a quasi-uniform initialization and ordered search strategy replacing random uniform initialization and unordered threshold handling, and (3) a success-rate adaptive control mechanism replacing fixed parameter scheduling. The ESMA is applied to the automated multilevel thresholding segmentation of dental abnormalities in orthopantomogram images.
Exploration-Exploitation Balance. The trade-off in metaheuristic optimization between broadly searching new regions of the solution space (exploration) and refining solutions within already-identified promising regions (exploitation), which governs the ability of an algorithm to avoid local optima while converging toward the global optimum.
Fitness Function. A mathematical criterion used to evaluate the quality of a candidate solution during optimization. In the context of this study, it measures the separability between image segments produced by a given set of threshold values, specifically implemented as Kapur's entropy, which maximizes the sum of class-specific Shannon entropies across the partitioned intensity histogram.
Global Optimum. The single best solution across the entire search space of an optimization problem. In the context of multilevel OPG image thresholding, the global optimum corresponds to the threshold configuration that maximizes Kapur's entropy and produces the most informative segmentation of anatomical and pathological structures.
Grayscale Intensity Histogram. A graphical representation of the distribution of pixel intensity values in a grayscale image, ranging from 0 (black) to 255 (white), used as the basis for determining optimal threshold values in image segmentation.
Hit Rate. The percentage of optimization runs that reach the exact optimum of Kapur’s entropy, computed independently by dynamic programming. It is used in this study as a strict measure of optimization accuracy.
Impacted (Tooth). A tooth that has failed to erupt fully into its expected position, often because it is obstructed by an adjacent tooth, bone, or soft tissue; most commonly observed in third molars. Impacted teeth constitute one of the four diagnostic categories classified by the supplementary Random Forest classifier and YOLO detector in this study (Section 4.4).
IoU (Intersection over Union). A standard image segmentation evaluation metric that measures the ratio of the area of overlap between a predicted segmentation region and the ground-truth region to the area of their union, producing values between 0 and 1. In the comparative analysis of this study, IoU is used alongside Dice Score to assess the spatial accuracy of threshold-defined segmentation boundaries.
Kapur's Entropy. An information-theoretic fitness criterion for multilevel image thresholding that selects threshold values by maximizing the sum of Shannon class entropies across all segmented intensity regions, thereby maximizing inter-class separability. Kapur's entropy serves as the primary objective function of the ESMA in this study.
Local Optimum. A candidate solution that is better than all neighboring solutions within a restricted neighborhood of the search space but is not necessarily the best solution globally. In multilevel OPG thresholding, a local optimum corresponds to a threshold configuration that produces reasonable but suboptimal segmentation boundaries, representing a common failure point for optimization algorithms with insufficient exploration mechanisms.
mAP (Mean Average Precision). An object detection and segmentation evaluation metric defined as the mean of the Average Precision values computed across all object categories and intersection-over-union thresholds. This study reports mAP50 (mAP at an IoU threshold of 0.50) to evaluate the supplementary YOLO per-tooth detector in Section 4.4.2.
Metaheuristic Algorithm. A class of high-level, nature-inspired computational methods designed to search for near-optimal solutions to complex optimization problems by simulating natural processes such as biological evolution, swarm behavior, or physical phenomena, without requiring gradient information.
MSE (Mean Squared Error). A pixel-level image quality measure defined as the average of squared differences between corresponding pixel intensity values of the original and segmented images. MSE serves as the primary intermediate quantity in the computation of PSNR, where higher MSE reflects greater pixel-level distortion introduced by the segmentation process.
Multi-Leader Guidance. A position update strategy proposed in this study in which each agent follows one leader selected with equal probability from the top-k best-performing individuals in the population, so that different agents are guided toward different promising regions, preventing premature convergence toward a single suboptimal solution.
Multilevel Thresholding. An image segmentation technique that partitions the grayscale intensity histogram of an image into multiple classes by identifying two or more optimal threshold values, enabling the separation of distinct structural regions within the image.
One-Fifth Success Rule. A step-size adaptation rule from evolution strategies (Rechenberg, 1973), which states that the search is most efficient when about one fifth of the attempted moves are successful. It is the basis of the success-rate adaptive control mechanism of the proposed ESMA.
Orthopantomogram (OPG). A panoramic radiographic image that provides a two-dimensional view of the entire dentition, mandible, maxilla, and surrounding anatomical structures in a single exposure, widely used in clinical dental practice for diagnostic evaluation of conditions such as caries, periapical lesions, alveolar bone loss, and impacted teeth.
Periapical Lesion. An area of infection or inflammation localized at the tip (apex) of a tooth's root, typically arising from untreated caries or dental trauma that has progressed to affect the pulp and surrounding bone. Periapical Lesion is one of the four diagnostic categories classified by the supplementary Random Forest classifier and YOLO detector in this study (Section 4.4), and was the least represented category in the training data.
Premature Convergence. A phenomenon in metaheuristic optimization where the population of search agents collapses toward a suboptimal solution before the global optimum has been found, typically caused by insufficient diversity, over-reliance on a single reference solution, or rigid parameter schedules that prevent adaptive response to search stagnation.
PSNR (Peak Signal-to-Noise Ratio). A standard quantitative image quality metric expressed in decibels (dB), defined as ten times the base-10 logarithm of the ratio of the squared maximum possible pixel value to the Mean Squared Error between the original and segmented images. Higher PSNR values indicate greater pixel-level fidelity between the segmented output and the original image.
Quasi-Uniform Initialization and Ordered Search. A population handling strategy proposed in Objective 2 of this study that (1) initializes the population using Latin Hypercube Sampling, dividing each dimension of the threshold search space into N equal strata and assigning one agent per stratum per dimension; (2) keeps each agent’s thresholds in ascending order at the start of and after every position update; and (3) accepts a new position when its fitness is at least equal to the current one, allowing agents to move across positions that produce the same segmentation instead of stopping.
Segmentation. The process of partitioning a digital image into meaningful and distinct regions based on pixel characteristics such as intensity, texture, or color, enabling the identification and delineation of specific structures or objects within the image.
Slime Mould Algorithm (SMA). A nature-inspired metaheuristic optimization algorithm modeled after the oscillatory foraging behavior of the plasmodium Physarum polycephalum, which constructs adaptive vein networks to efficiently connect food sources through positive and negative feedback mechanisms encoded in an adaptive weight-based position update strategy.
SSIM (Structural Similarity Index Measure). A perceptual image quality metric that simultaneously captures luminance, contrast, and structural information, producing values between −1 and 1 where 1 indicates perfect structural similarity. SSIM is selected as the primary segmentation quality metric in this study because it is directly associated with structural boundary preservation in OPG images.
Success-Rate Adaptive Control. A parameter regulation mechanism proposed in this study that adjusts the search oscillation bound of the Slime Mould Algorithm after every iteration according to the proportion of agents whose positions improved, following the one-fifth success rule: the bound increases when more than one fifth of the agents improve and decreases when fewer do. It is combined with early stopping, which ends the search when the best solution has not improved for a fixed number of consecutive iterations, after first widening the search bound once to give the search a second chance.
Switching Parameter (z). A probability value in the Slime Mould Algorithm that determines the likelihood of a search agent performing random exploration rather than directed movement toward the best-known solution. In the standard SMA, z is fixed at a constant value of 0.03 throughout the entire optimization run, rendering the algorithm unable to respond adaptively to stagnation or convergence events.
YOLO (You Only Look Once). A real-time object detection algorithm that predicts bounding boxes and class labels directly from an input image in a single pass, rather than through a two-stage region-proposal process. This study uses YOLOv8, trained on DENTEX ground-truth annotations, as a supplementary per-tooth detector that localizes individual teeth and their associated diagnostic category, evaluated using mAP50. As with the Random Forest classifier, the YOLO detector is an exploratory supplementary component and is not a validated diagnostic tool.




## Chapter TWO
REVIEW OF RELATED LITERATURE

This chapter reviews existing literature and studies relevant to this research. Section 2.1 covers related literature — the key concepts, theories, and technologies behind the study. Section 2.2 covers related studies — prior research whose methods and findings directly inform the proposed Enhanced Slime Mould Algorithm (ESMA). The chapter ends with a synthesis that ties these sources together.
## 2.1 Related Literature
## 2.1.1 Local Literature
The Department of Health of the Philippines (2018) presents the National Survey on Oral Health (NSOH), a comprehensive nationwide assessment of the oral health status of Filipinos across all age groups. The survey documented the prevalence of dental caries, periodontal disease, and other oral conditions through clinical examinations conducted by trained dental health officers across multiple regions. The findings revealed that 73% of Filipinos suffer from dental caries, with prevalence reaching 85.2% among five-year-old children, and that only approximately 50% of Filipinos maintain a healthy periodontal status. Furthermore, the survey found that 44 million Filipinos are affected by oral disorders, with 29 million living with untreated dental caries. These statistics show that dental abnormalities, the conditions this study aims to segment automatically from OPG images, are a significant public health concern in the Philippines, directly motivating the need for automated, scalable, and objective diagnostic tools that can reduce the burden of manual radiographic interpretation in local dental practice.
Reinforcing this public health concern, Oliveros-Villarico, Pungchanchaikul, and Watthanasaen (2024) examined early childhood caries (ECC) among 703 Filipino toddlers aged 4 to 24 months in Caloocan City, Metro Manila, using WHO-recommended ICDAS clinical examinations and Poisson regression analysis. Their findings revealed a caries prevalence of 29.2%, with rates doubling between ages one and two, yet most affected children received no radiographic or clinical follow-up. Together with the DOH–PSA survey data, this confirms that the accurate radiographic detection of dental abnormalities like caries and bone loss is not merely a technical challenge, but a pressing and unmet diagnostic need in the Philippine healthcare setting.
The scale of untreated dental disease documented in the same DOH (2018) survey highlights the importance of developing computationally efficient and annotation-free automated segmentation algorithms that can function accurately on OPG images of variable quality, underscoring the practical relevance of the optimization-based approach pursued in the present study.
## 2.1.2 International Literature
Li, Chen, Liu, Wang, Liu, Heidari, and Chen (2020) introduced the Slime Mould Algorithm (SMA), a nature-inspired metaheuristic modeled after the oscillatory foraging behavior of the plasmodium Physarum polycephalum, published in Future Generation Computer Systems (Volume 111). The algorithm assigns each search agent an adaptive weight W derived from its fitness relative to the current best and worst fitness values in the population, and uses this weight to modulate each agent’s movement toward the best-known solution. Tested on 23 benchmark functions and compared with established algorithms, including Particle Swarm Optimization (PSO) and the Whale Optimization Algorithm (WOA), SMA demonstrated competitive convergence speed, solution accuracy, and a notably simple two-parameter structure. The foundational work of Li et al. (2020) establishes SMA as a strong base algorithm for high-dimensional problems, including the multilevel thresholding of medical images, and directly motivates its selection as the algorithm to be enhanced in the present study.

Building upon the selection of SMA, Kapur, Sahoo, and Wong (1985) proposed the entropy-based multilevel thresholding criterion known as Kapur’s entropy, published in Computer Vision, Graphics, and Image Processing (Volume 29, Issue 3). The method partitions the intensity histogram of a grayscale image into multiple classes by selecting threshold values that maximize the sum of class-specific Shannon entropies, thereby maximizing inter-class separability. This criterion is particularly well suited to medical images with complex multi-modal histograms, such as OPG images, because it does not assume uniform class distributions and is sensitive to fine-grained histogram peaks that correspond to distinct tissue types, including enamel, dentin, pulp, and surrounding bone. Kapur’s entropy has been widely adopted as the standard fitness function in metaheuristic-based multilevel thresholding research (Abdel-Basset et al., 2020; Bei et al., 2024; Wang et al., 2024), and it serves as the primary objective function in the present study.

Connecting the theoretical fitness criterion to its application context, Abualigah, Almotairi, and Abd Elaziz (2023) provided a comprehensive survey of metaheuristic algorithms applied to multilevel thresholding problems in Applied Intelligence. Their analysis of nine widely used algorithms, including PSO, WOA, and GWO, confirmed that the quality of the final segmentation is highly sensitive to the algorithm’s ability to balance exploration and exploitation throughout the search and that no single algorithm universally dominates across all thresholding scenarios. This survey provides the methodological reference for the algorithm selection comparison in Section 2.3 and reinforces the value of algorithm-specific enhancement for targeted imaging domains.

Establishing the clinical imaging context, the European Commission (2012); Radiation Protection No. 172) defines the clinical and technical standards governing panoramic radiographic imaging in dentistry. Orthopantomogram (OPG) images provide a comprehensive two-dimensional view of the full dentition, mandible, maxilla, and surrounding anatomical structures in a single exposure, and are recognized as one of the most information-dense and widely used modalities in dental diagnostics. The standard identifies that OPG images are particularly challenging for automated analysis due to their panoramic projection geometry, which introduces overlapping structures, variable contrast gradients, and artifacts arising from patient positioning. These inherent imaging characteristics directly define the difficulty of the threshold search space that the proposed ESMA must navigate.

Abdel-Basset, Chang, and Mohamed (2020) demonstrated the suitability of SMA for medical image segmentation by applying a hybrid SMA–WOA variant to COVID-19 chest X-ray segmentation using Kapur’s entropy, published in Applied Soft Computing. Their results showed that the standard SMA outperformed LSHADE, WOA, FFA, HHA, and SSA on all the reported metrics, and that the hybrid improved further on the standard SMA under Kapur's entropy. This work supports the choice of SMA as the base algorithm for threshold-based segmentation of radiographs and establishes a precedent for SMA-based multilevel thresholding with Kapur's entropy on chest X-ray images.

Extending the application evidence for SMA in medical image segmentation, Chen, Huang, Heidari, Sun, Lv, Gui, Liang, Gu, Chen, Li, and Chen (2022) developed an improved SMA named ASMA for the multilevel segmentation of lupus nephritis histological images, published in Computers in Biology and Medicine. The study introduced a bee foraging mechanism into SMA's position update phase to address the algorithm's known tendency toward premature convergence and poor solution diversity in high-threshold-level segmentation tasks. Tested across threshold levels ranging from 3 to 20 and evaluated using PSNR, SSIM, and FSIM, ASMA demonstrated that targeted internal enhancement of SMA's search behavior directly and measurably improves multilevel medical image segmentation quality. This work is significant to the present study in two respects: it confirms that SMA-based multilevel thresholding is applicable and effective in complex medical imaging contexts beyond chest radiographs, and it demonstrates that PSNR and SSIM are the appropriate and accepted performance metrics for evaluating SMA-based segmentation algorithms.
Building on the evidence that SMA variants improve segmentation through structured internal modifications, Wei, Othman, Daud, Luo, and Zhou (2024) published a comprehensive survey of SMA advances titled Advances in Slime Mould Algorithm: A Comprehensive Survey in Biomimetics. Drawing on 130 articles published between 2022 and 2023, the survey maps the full landscape of SMA variants across engineering optimization, energy, machine learning, scheduling, and image segmentation domains, systematically categorizing improved SMA variants according to the approaches used to apply them.
Providing methodological grounding for performance evaluation in metaheuristic medical image segmentation, Hosny, Khalid, Hamza, and Mirjalili (2022) proposed a hybrid Coronavirus Optimization Algorithm (COVIDOA-HHO) for multilevel segmentation of both 2D and volumetric medical images, published in Computers in Biology and Medicine. The study employed Kapur's entropy as the fitness function to determine optimal threshold values and used PSNR, SSIM, and NCC as primary image quality metrics, alongside best fitness values to measure optimization effectiveness, conducting the Wilcoxon rank-sum test across 30 independent runs to prove statistical significance.
Reinforcing the theoretical need for population-level diversity control in metaheuristic optimization, Kang, Bei, Shen, Sun, and Chen (2021) proposed dimension entropy as a formal measure of population diversity and developed a diversity control mechanism for swarm intelligence algorithms, published in Entropy. Their study proposes a mechanism that maintains higher diversity in the early stages of optimization and reduces it in later stages to promote convergence, demonstrating experimentally that algorithms employing population diversity control consistently outperform unmodified counterparts across most benchmark functions. This foundational work supports the rationale for maintaining population diversity throughout the search rather than only at initialization, which the present study addresses through the ordered search strategy of Objective 2 and the success-rate adaptive control mechanism of Objective 3, the latter enlarging the search step while agents continue to improve and reducing it as improvements become rare, a behavior consistent with the high-early, low-late diversity profile recommended by Kang et al., and a strategy for preventing premature convergence stagnation, precisely the stagnation problem documented by Conteh and Du (2025), Xiong et al. (2024), and Deng and Liu (2023) in the specific context of the standard SMA.

Providing direct empirical evidence for the importance of structured initialization in swarm-based medical image segmentation, Ma and Hu (2024) proposed CIWP-PSO, an improved Particle Swarm Optimization applying complementary inertia weights and Kapur's entropy for multilevel thresholding of high-bit-depth medical images, published in PLOS ONE. Their study employs Kapur entropy as the fitness function to search for optimal segmentation thresholds and validates the algorithm on nine high-bit-depth benchmark images and brain tumor MRI images, demonstrating that a random opposition learning strategy applied to agents with the worst fitness values measurably improves both population diversity and convergence speed across increasing threshold levels. The core finding, that diversity-preserving initialization strategies consistently improve segmentation performance in high-dimensional medical imaging, directly supports the quasi-uniform initialization strategy adopted in Objective 2 of the present study, confirming across a different swarm algorithm family that the initialization coverage gap documented by Conteh and Du (2025) for SMA is a broadly applicable limitation with a structured solution.

Closer still to the present study's application domain, Wang, Zhao, Heidari, Chen, Chen, and Liang (2024) proposed an improved Latin hypercube sampling initialization for the Whale Optimization Algorithm, published in Scientific Reports, applied to multi-threshold segmentation of COVID-19 chest X-ray images using Kapur's entropy as the fitness function. The study observes that “the traditional initialization method based on random numbers is memoryless” and “cannot effectively sample the features of the problem space,” and resolves this by replacing random initialization with a cosine-transformed Latin hypercube sampling scheme. The scheme, named the COS sampling initialization strategy (COSI), “leverages probability density functions created from Latin hypercube sampling, ensuring even solution space coverage”. The authors note that plain Latin hypercube initialization “is limited by the number of samples and the range of the solution space,” so that “it is necessary to introduce a certain degree of randomness based on LHS”. In COSI, each Latin hypercube sample is therefore not used directly: it is passed through a cosine transform together with a random number b drawn independently on each dimension, X = cos(π × (1/2 − p) × b) × (ub − lb) + lb (Eq. 12), “combining the advantages of LHS-based and random number-based initialization methods”. This confirms, across a different swarm algorithm family and a different medical imaging modality, that random-uniform initialization is a documented weakness in Kapur's-entropy-based multilevel thresholding specifically, and not only in general-purpose benchmark optimization.

## 2.2 Related Studies
## 2.2.1 Local Studies
Mao, et al. (2021) investigated the automated detection of dental caries and restorations from bitewing radiographic films using Convolutional Neural Networks (CNN) enhanced with transfer learning, with Patricia Angela R. Abu of Ateneo de Manila University serving as the Philippine co-author. The study employed pre-trained deep learning architectures, including VGG and AlexNet, fine-tuned on annotated dental radiograph datasets, alongside Gaussian high-pass filtering and Otsu’s thresholding for image preprocessing and tooth region extraction. Their key finding demonstrated that transfer learning with CNNs could achieve clinically competitive detection accuracy for caries and restoration identification. However, the study documented that structural overlap and low-contrast regions in dental radiographs produce persistent boundary delineation challenges that Otsu’s single-threshold preprocessing could not fully resolve, a segmentation difficulty that the multilevel thresholding approach of the present study is specifically designed to address. In relation to the present research, Mao et al. (2021) establish a foundational local reference for automated dental image analysis and directly contextualize the contrast and overlap challenges in dental radiographs that motivate the proposed enhancements.

Extending this line of inquiry, Mao, et al. (2025) presented an automated deep learning system for detecting dental caries beneath restorations and orthodontic braces from bitewing radiographs, developed with co-authorship from the Ateneo Laboratory for Intelligent Visual Environments at Ateneo de Manila University. The system combined YOLOv8 for individual tooth detection and AlexNet for caries classification, introducing a rotation-aware segmentation strategy, and achieved a sensitivity of 99.40%, a recall of 98.5% for tooth detection, and 95.83% caries classification accuracy. Despite these strong results, the study’s reliance on large annotated datasets and supervised learning limits its scalability to clinical environments where labeled radiographic data are scarce, a constraint that does not apply to the unsupervised, optimization-based multilevel thresholding approach of the present study. As the most recent locally affiliated publication in automated dental image analysis, Mao et al. (2025) define the current Philippine state of the art and reinforce the present research’s motivation: the persistent challenges of structural overlap and imaging complexity in dental radiographs demand robust, annotation-free segmentation algorithms capable of adapting to diverse OPG image conditions.


2.2.2 International Studies
Zhang, Liu, and Bai (2023) proposed SMA-CSA, an enhanced Slime Mould Algorithm integrating Cauchy mutation and simulated annealing to overcome local optima stagnation and limited global exploration. Tested on CEC 2013 benchmark functions, SMA-CSA outperformed ten competing metaheuristics with Friedman and Wilcoxon statistical validation. While the results confirm that mutation-based strategies targeting SMA’s stagnation produce measurable convergence gains, SMA-CSA introduces Cauchy perturbation and the Metropolis acceptance criterion as external operators lying outside SMA’s original architectural components.

Complementing the algorithmic evidence, Kanuri, Abdelkarim, and Rathore (2022) investigated machine learning-based segmentation of dental panoramic radiographs using the Trainable WEKA Segmentation (TWS) framework, evaluated through Dice similarity coefficient and Jaccard index metrics. While the study confirmed that supervised machine learning can extract meaningful features from OPG images, it exposed persistent limitations: poor boundary delineation caused by noise, anatomical overlap, and low image contrast, compounded by the framework’s dependence on extensive manual annotation. This work directly contextualizes the segmentation challenge addressed in the present study and underscores why threshold-level precision through optimized multilevel thresholding is critical for reliably separating dental structures in annotation-scarce clinical settings.


Building on this clinical context, Jiang, Zhang, Zhu, and Wang (2023) proposed an improved SMA for multilevel thresholding image segmentation incorporating elite opposition-based learning, an adaptive probability threshold, and a historical leader strategy that draws guidance from past optimal positions. The improved algorithm outperformed the standard SMA and several competing metaheuristics in both convergence accuracy and segmentation quality. The study identifies that in the standard SMA “the update of the ith slime mould concentration at the t+1 iteration mainly depends on the best global slime mould concentration at the current iteration number t, resulting in an insufficient global search, rendering it easy to fall into the local extreme value region”. To resolve this, “the first- and second-best positions of the previous generation and the global optimal position are introduced as leaders in the slime mould position update formula”, so that three leaders rather than a single global best guide the position update.

Addressing the same single-leader problem within SMA-based multilevel thresholding, Bei, Wang, Song, and Liu (2024) proposed SMA-MLS, published in Applied Soft Computing, concluding that in the standard SMA “the probability of other individuals to abandon the current optimal solution for global search is very small, and it is simple to fall into the local optimal value and cannot jump out”. To resolve this, a leadership mechanism adds a second guide, “a randomly selected individual among the top 20 % of individuals (excluding the optimal individual Xbest) after sorting by fitness value,” which “avoids the algorithm from sticking for the local optimal value”. The study also replaces the random choice of mutation operator with an adaptively combined mutation mechanism: “if the fitness value of the mutation is better than that before the mutation, the current mutation formula is continued to be selected next time”, so that the operator is selected from the measured improvement in fitness.

Exploring the initialization problem further, Lin, Jia, Abualigah, and Altalhi (2021) proposed an Enhanced Slime Mould Algorithm (ESMA) for multilevel image segmentation that introduced Lévy flights to improve exploration capability and quasi-opposition-based learning to enhance exploration-exploitation balance. Validated on 23 benchmark functions and multiple segmentation tasks, ESMA outperformed the original SMA in solution quality and convergence speed. The quasi-opposition-based learning technique is directly related to the quasi-uniform initialization strategy of the present research, both use structured agent positioning to ensure adequate search space coverage.

Providing direct methodological evidence for the initialization enhancement, Conteh and Du (2025) proposed the improved SMA (iSMA), published in Computers in Biology and Medicine, identifying that the standard SMA’s initialization ‘only depends on the random uniform numbers that do not cover the search space entirely, which leads to poor convergence performance and low diversity’. To address this, their iSMA generates the initial population with a chaotic strategy based on the logistic map to obtain a more diverse start, and combines it with enhanced opposition-based learning, orthogonal learning, and a restart strategy. The study therefore supports the problem addressed by Objective 2, that random uniform initialization does not cover the search space, whereas the present study adopts a different remedy, Latin Hypercube Sampling, drawn from the stratified-sampling literature (Li et al., 2021; Wang et al., 2024; Lai et al., 2026).

Providing complementary evidence for adaptive parameter control, Deng and Liu (2023) introduced the Adaptive Grouping Slime Mould Algorithm (AGSMA), published in Expert Systems with Applications, directly stating that z “is a constant determined experimentally” and that “the optimization process of SMA is nonlinear and highly complex, so the fixed value strategy is not suitable for the actual situation”. To resolve this, “the random mutation is removed from the original search equation, and z is modified as a nonlinear switch probability,” followed by a greedy selection strategy. AGSMA further divides the population into two subpopulations in which “the size of each subpopulation is dynamically tuned according to the average fitness value”. Validated on 28 benchmark functions and four engineering design problems, AGSMA consistently outperformed competing metaheuristics. However, its adaptive probability is driven by iteration count rather than measured runtime feedback, a limitation that constrains its responsiveness to actual search dynamics.

Supporting the multi-leader architectural rationale, Dong, Tang, and Cai (2024) proposed the Enhanced Multi-Strategy Slime Mould Algorithm (EMSMA), published in Biomimetics, incorporating a leader covariance learning strategy, a non-monopoly search mechanism, and a restart mechanism. Validated on CEC 2017 and CEC 2022 benchmarks with Wilcoxon and Friedman tests, EMSMA significantly outperformed the standard SMA in accuracy and stability. The demonstrated effectiveness of diversity-preserving leader learning directly supports the rationale for the multi-leader guidance proposed here. However, EMSMA’s covariance learning operator introduces matrix-based computations that substantially increase per-iteration cost, while the multi-leader guidance of the present study preserves diversity by letting each agent follow one leader selected with equal probability from the top-k solutions, with no additional computational overhead.

Further corroborating the multi-leader guidance rationale, Yin, Luo, and Zhou (2022) proposed the Equilibrium Optimizer Slime Mould Algorithm (EOSMA), published in the Arabian Journal for Science and Engineering and later applied to 7-DOF robotic manipulator inverse kinematics. EOSMA resolves the single-leader problem by replacing the single best agent with an equilibrium pool of five candidate solutions, the four best-performing agents plus their averaged centroid, from which one member is selected uniformly at random each iteration to serve as the global-best reference. While this confirms that distributing leader influence across multiple top agents improves SMA's search behavior, EOSMA's pool is drawn from the Equilibrium Optimizer, an external algorithm, and introduces an additional hybrid parameter (z = 0.5) not present in the original SMA architecture. Its pool also holds the best solutions found so far together with their average, whereas the present study draws each leader with equal probability from the current top k agents of the SMA population, without an averaged candidate.

Similarly, Li, Meng, Wang, Fu, Shao, and Liu (2025) introduced an Enhanced Slime Mould Algorithm Based on Best–Worst Management (BWSMA), published in Biomimetics, addressing both the single-leader and static-parameter limitations of the standard SMA within a single study. For leader guidance, BWSMA designates a reference individual as “a randomly selected individual from the top three individuals in terms of fitness,” supplemented by a weighted average position of the best individuals. For parameter control, BWSMA replaces the fixed setting with an adaptive greedy parameter that is updated each iteration from the ratio of successful offspring, scaled by the elapsed-iteration fraction t/T. These results confirm that both a broader leader pool and a feedback-influenced parameter improve SMA's numerical and structural optimization performance. However, its leader pool is limited to three candidates, and its parameter feedback is still multiplied by the deterministic schedule t/T, placing it, in the adaptive-parameter-control taxonomy of Zhang and Sanderson (2009), as a hybrid of adaptive and deterministic control rather than a purely feedback-driven one. The study identifies the underlying problems directly: “superior individuals may guide the population to gradually fall into the local optimum trap”, and the random reset of the standard SMA “is too blind, and resetting without timing risks resetting good individuals, which, in turn, slows down convergence”. Stagnation is detected by a per-individual counter that records whether each individual “has gotten better” after each iteration.

At the level of general metaheuristics, Wang et al. (2023) proposed the Weighted-Leader Search (WLS), published in Advances in Engineering Software. The study states that when a single base point guides the search, “if this base point is located near the local optimum, the population may be trapped in premature convergence. Thus, we develop the weighted-leader mechanism to avoid this deficiency”. In WLS, the selected leader solutions “are also ranked according to their values of the objective function, and combined with the weights to obtain the base point,” with weights in descending rank order and an initial leader-set size of five, since “the value of K is taken as 5 following the 1/5 success rule”. The authors explain that this weighting emphasizes “the importance of the current optimal solution while taking into account the diversity of the distribution of other excellent solutions”.

The same problem has been documented outside SMA. Han, Zhang, Han, Dai, and Wu (2026) proposed an Improved Red-Billed Blue Magpie Optimization (IRBMO), published in Biomimetics, observing that the position update of the original algorithm “primarily relies on the current best solution and group average position” and that “this single guidance mechanism tends to lead to overly concentrated search directions”. To resolve this, IRBMO maintains an elite archive of high-quality solutions and adds an elite guidance term in which the guide is “an elite individual randomly selected from the elite archive, with the guidance coefficient set to 0.1 and activation probability of 0.4”, within a four-subpopulation framework that also applies adaptive differential evolution and quasi-opposition-based learning. IRBMO exceeded the original algorithm on 26 benchmark functions and several engineering design problems.

Addressing the initialization problem specifically, Lai, Dai, Luo, and Song (2026) proposed a chaotic bimodal mirrored Latin hypercube sampling scheme within a broader hybrid SMA variant (MDHSMA), published in Symmetry, for sustainable microgrid economic dispatch under battery degradation constraints. MDHSMA partitions each dimension of the search space into equiprobable intervals and draws Latin hypercube samples from them; it further transforms these samples through a logistic chaotic map and pairs agents into mirror-symmetric positions (the scheme is named CBLHSM). Specifically, a logistic chaotic sequence assigns each individual its own scaling exponent, which reshapes the uniform Latin hypercube sample into a bimodal sample that either contracts toward the centre or expands toward the boundaries of the search space (Eqs. 8–10). A mirror pairing mechanism then takes the first N/2 individuals as a base population and constructs the other half as their mirror, U′mirror = 1 − U′base (Eq. 11), which “assigns each candidate solution a mirrored counterpart in the opposite region of the hypercube”. MDHSMA additionally embeds a history-driven adaptive Differential Evolution operator elsewhere in the algorithm. MDHSMA also resolves stagnation through a state-aware handling mechanism, dynamic restart, reverse learning for underperforming individuals, and Gaussian perturbation for elite agents, that allows the search to continue rather than terminate when progress stalls. MDHSMA applies Latin hypercube sampling, together with chaotic transformation and a differential-evolution hybrid, to a continuous economic-dispatch problem. The study states that “in standard SMA, random initialization may produce local crowding and uncovered regions, especially in high-dimensional spaces”, which it resolves by partitioning each dimension “into N equiprobable intervals based on the population size N, after which normalized samples are produced using Latin hypercube sampling”. It further states that “the rapid decay of oscillatory weights during later iterations often strips the population of diversity, predisposing the algorithm to premature stagnation”; its state-aware module "continuously tracks both a stagnation counter, k_stag, and a population-wide diversity metric" and “is activated only when the population state indicates stagnation, diversity loss, or late-stage refinement demand”.

Providing the general basis for stratified initialization, Li et al. (2021) reviewed initialization methods for metaheuristic algorithms in IEEE Access, stating that “initialization seriously affects the convergence speed and solution accuracy”. The study defines Latin hypercube sampling by the requirement that “each hyperplane perpendicular to the axis contains at most one sample” and reports that, compared with simple random sampling, “the Latin hypercube sampling method has a higher spatial coverage rate” and “produces more stable analysis results than random sampling”. It also notes a scope condition: “LHS performs well in low-dimensional space but becomes inefficient as the dimensionality increases”.

Duan, Qian, and Song (2025) proposed QCMSMA, published in IEEE Access, and state that “the utilization of random initialization in SMA may lead to uneven population distribution, reduced diversity, and low population quality”. To resolve this, the study “maps the search space onto a spherical surface using the Bloch sphere concept and initializes population individuals using quantum state methods”; the mapping “yields three feasible solutions,” and the one with the best fitness is adopted for each individual. The same study replaces the linearly decreasing parameter of the original algorithm with a Cauchy inverse cumulative distribution operator and adds a local Gaussian perturbation strategy. QCMSMA ranked first against the compared algorithms on 23 benchmark functions and the CEC2017 suite and was applied to UAV path planning.

On the parameter-scheduling side, Tang, Tang, Han, Zhou, and Xie (2021) proposed a modified Slime Mould Algorithm, published in Computational Intelligence and Neuroscience, replacing the standard SMA's oscillation parameter a with what the authors describe as a “self-adaptive” nonlinear decreasing formula. Despite this label, the proposed formula takes only the current iteration and the maximum iteration count as inputs, with no dependence on measured search progress; by the taxonomy of Zhang and Sanderson (2009), this places the mechanism in the same deterministic, time-dependent category as the standard SMA's own schedule, rather than the feedback-driven category its name suggests.

Outside the SMA literature, Lu et al. (2020) proposed an adaptive online data-driven closed-loop parameter control (CLPC) strategy for swarm intelligence algorithms, published in Information Sciences. The study identifies that “a common shortcoming of these existing adaptive methods is that parameter control still depends on deterministic rules and models”. To resolve this, the parameters are adjusted online in a closed loop from feedback that “can reflect the diversity and convergence of the population while the swarm intelligence algorithms are run”, on the reasoning that such algorithms “should have better diversity in the early stage and better convergence in the later period”. The strategy improved performance on both single-objective and multi-objective problems.


On the dental imaging side, Çelik, Savaştaer, Kaya, and Çelik (2023) investigated the automated detection of periapical lesions in OPG images using ten deep learning detection models, including YOLOv3, Faster R-CNN, and RetinaNet, applied to 357 panoramic radiographs containing 454 lesions and evaluated using mean average precision (mAP), accuracy, and F1 score. The models reached mAP values between 0.832 and 0.953 and accuracy between 0.673 and 0.812. On an external test set, a radiologist and an endodontist remained more accurate than the models, while the models produced their predictions in under one second per image. These results show that deep learning can support the detection of periapical lesions on panoramic radiographs but depends on annotated training data, which is the limitation that the annotation-free multilevel thresholding approach of the present study is intended to avoid.

Extending the dental OPG segmentation evidence, Boztuna, Firincioglulari, Akkaya, and Orhan (2024) examined automated segmentation of periapical lesions in panoramic radiographs using deep learning, evaluating model consistency across images of varying contrast and artifact complexity. The segmentation model achieved clinically meaningful performance with high consistency, demonstrating that automated OPG segmentation is both feasible and clinically valuable. The study’s emphasis on the need for algorithms capable of handling variability in image quality, noise, and structural overlap directly contextualizes the conditions under which the ESMA of the present study must perform reliably.

Finally, Li, Lin, Lv, Yu, Heidari, Zhang, Chen, and Liang (2023) proposed an Advanced Slime Mould Algorithm incorporating Differential Evolution and Powell Mechanism (PSMADE) for engineering design.
The differential evolution operator generates new candidate positions by combining multiple reference points from the current population, eliminating the single-leader bottleneck and introducing directional variability. Validated across 23 classical benchmark functions and CEC 2017 test functions, PSMADE demonstrated substantially improved exploration-exploitation balance over the standard SMA. This multi-reference approach provides strong empirical precedent for the multi-leader guidance strategy proposed here.


## 2.3 Synthesis

### Figure 2.1 Literature map of the Enhanced Slime Mould Algorithm
The figure presents a mind map illustrating the thematic organization of the literature reviewed in Chapter 2, with the Enhanced Slime Mould Algorithm (ESMA) positioned as the central node from which six thematic clusters radiate outward. Each cluster is color-coded to distinguish its conceptual domain and the type of source, whether foundational literature or related studies, that it represents.

The Algorithm Foundations cluster (blue, upper left) anchors the theoretical basis of the proposed algorithm, comprising three foundational works: the comprehensive survey on metaheuristic multilevel thresholding by Abualigah et al. (2023), the entropy-based fitness criterion introduced by Kapur et al. (1985), and the original Slime Mould Algorithm proposed by Li et al. (2020). Together, these sources establish the algorithmic lineage and fitness function upon which the ESMA is built.
The Medical Segmentation cluster (teal, upper right) groups international literature that validates the application of SMA-based optimization to radiographic and histological medical image segmentation, including the evaluation metric framework proposed by Hosny et al. (2022), the ASMA variant for lupus nephritis segmentation by X. Chen et al. (2022), and the hybrid SMA+WOA approach for COVID-19 chest X-ray segmentation by Abdel-Basset et al. (2020).
The Dental OPG cluster (yellow, middle right) consolidates related studies that directly address the clinical imaging domain of the present research, including deep learning-based periapical lesion detection by Çelik et al. (2023), automated OPG lesion segmentation by Boztuna et al. (2024), and the machine learning-based OPG segmentation framework by Kanuri et al. (2022). These studies contextualize the segmentation challenges, anatomical overlap, noise, and low contrast that the ESMA is designed to address.
The Local Studies cluster (green, middle left) situates the present research within the Philippine clinical and public health context, encompassing the National Survey on Oral Health by the Department of Health of the Philippines (2018) and two studies by Mao et al. (2021, 2025) representing the current state of the art in locally affiliated automated dental radiograph analysis.
The Initialization and Diversity cluster (orange, lower left) groups international studies providing direct empirical and theoretical grounding for the quasi-uniform initialization and ordered search strategy proposed in Objective 2, including iSMA by Conteh and Du (2025), ESMA by Lin et al. (2021), CIWP-PSO by Ma and Hu (2024), and the dimensional entropy framework by Kang et al. (2021).
The Slime Mould Algorithm Variants and Adaptive Parameters cluster (red, lower right) encompasses related studies addressing the stagnation and static parameter limitations of the standard SMA, informing Objectives 1 and 3, including AGSMA by Deng and Liu (2023), EMSMA by Dong et al. (2024), SMA-CSA by Zhang et al. (2023), and PSMADE by Li et al. (2023).
The reviewed local and international literature and studies converge on three intersecting findings that establish the rationale for the present study. From the clinical perspective, the DOH National Survey on Oral Health (2018), Oliveros-Villarico et al. (2024), and Mao et al. (2021, 2025) consistently document that dental abnormalities represent a severe and under-addressed diagnostic challenge in the Philippine healthcare setting, where annotation-dependent tools and limited radiographic infrastructure compound the difficulty of delivering accurate automated diagnosis. Internationally, Kanuri et al. (2022), Çelik et al. (2023), and Boztuna et al. (2024) confirm that deep learning methods achieve strong detection rates for dental pathologies in OPG images but share a common dependence on large annotated datasets and domain-specific training pipelines that restrict generalizability to resource-constrained clinical environments.
The multilevel thresholding paradigm pursued in the present study is complementary to these deep learning approaches: it requires no annotation, produces interpretable segmentation boundaries defined by optimal threshold values, and is well suited for supporting diagnostic workflows in data-limited settings, precisely the context described in the Philippine literature.
From the algorithmic perspective, the reviewed SMA-enhancement studies, Conteh and Du (2025), Deng and Liu (2023), Dong et al. (2024), Zhang et al. (2023), Jiang et al. (2023), Lin et al. (2021), and Li et al. (2023), share a consistent finding: the standard SMA's performance in complex, high-dimensional optimization problems is meaningfully improved when its three core structural components are individually targeted.
Conteh and Du (2025) resolve the initialization problem but leave the leader mechanism and z parameter unchanged. Deng and Liu (2023) improve the switching strategy through iteration-count scheduling but do not address multi-leader guidance or initialization quality. Dong et al. (2024) and Li et al. (2023) improve exploration through mechanisms that borrow structural elements from other computational paradigms. This pattern of partial, individually targeted improvements leaves a clear and unoccupied research position: a unified, internally consistent enhancement of all three core SMA components within the algorithm's original architectural framework, applied specifically to dental OPG image segmentation.
The strongest available evidence for the feasibility of the proposed ESMA comes from prior studies that modified the standard SMA directly and reported the standard SMA as the baseline. The Adaptive Grouping Slime Mould Algorithm (AGSMA) of Deng and Liu (2023) provides a per-strategy ablation structurally analogous to the ablation design adopted in this study. Their results demonstrate that individual, isolated modifications to the SMA's core components each contribute measurable improvements, and that the combined algorithm consistently performs at least as well as the best isolated configuration, establishing the precedent for a multi-modification enhancement strategy.








Table 2.1 Feasibility Precedent for Multi-Modification Internal Enhancement
| (a) Per-strategy ablation against the standard SMA, 13 benchmark functions | (a) Per-strategy ablation against the standard SMA, 13 benchmark functions | (a) Per-strategy ablation against the standard SMA, 13 benchmark functions | (a) Per-strategy ablation against the standard SMA, 13 benchmark functions |
| --- | --- | --- | --- |
| Configuration | Modification Isolated | vs. SMA (200-D) Better/Equal/Worse | vs. SMA (500-D) Better/Equal/Worse |
| SMA | Baseline (none) | — | — |
| SMA1 | Adaptive grouping only | 4 / 8 / 1 | 5 / 8 / 0 |
| SMA2 | New search mechanism only | 5 / 8 / 0 | 5 / 8 / 0 |
| SMA3 | Efficient learning operator only | 5 / 8 / 0 | 5 / 8 / 0 |
| AGSMA | All three combined | 5 / 8 / 0 | 5 / 8 / 0 |
| (b) Solution-quality gain on hard benchmark functions, 200 dimensions | (b) Solution-quality gain on hard benchmark functions, 200 dimensions | (b) Solution-quality gain on hard benchmark functions, 200 dimensions | (b) Solution-quality gain on hard benchmark functions, 200 dimensions |
| Function | Standard SMA (M ± SD) | AGSMA (M ± SD) | Order-of-Magnitude Gain |
| P5 | 4.08E+01 ± 4.33E+01 | 1.97E-05 ± 2.33E-05 | ~10⁶ |
| P12 | 9.10E-04 ± 8.68E-04 | 4.50E-12 ± 5.62E-12 | ~10⁸ |
| P13 | 7.22E-02 ± 1.17E-01 | 6.21E-10 ± 6.65E-10 | ~10⁸ |

No isolated modification produced a net degradation, and the combined AGSMA matched or exceeded the best isolated configuration — the modifications are complementary rather than mutually interfering. On functions exhibiting premature convergence, the enhanced variant improves solution quality by six to eight orders of magnitude (CEC2021 t-test p < 0.05), establishing the scale of gain achievable by internally modifying the SMA’s leader-guidance and parameter-control mechanisms.

Table 2.2 Evidence Mapping for the Three Proposed ESMA Objectives
| Study | Host Algorithm | Modification | Reported Effect |
| --- | --- | --- | --- |
| SOP 1 — Multi-Leader Guidance (Objective 1) | SOP 1 — Multi-Leader Guidance (Objective 1) | SOP 1 — Multi-Leader Guidance (Objective 1) | SOP 1 — Multi-Leader Guidance (Objective 1) |
| EMSMA (Dong, Tang & Cai, 2024) | SMA | Leader covariance learning replaces single-agent anisotropic search | Superior to DTSMA, ISMA, AOSMA, LSMA, ESMA, MSMA on CEC2017/CEC2022 |
| Weighted-Leader Search (Wang et al., 2023) | General metaheuristic | Weighted mean of multiple top solutions replaces single-leader guidance | Outstanding accuracy/convergence on CEC2008/CEC2017 |
| GLF-GWO (Gupta and Deep, 2019) | Grey Wolf Optimizer | Lévy-flight leader update with greedy selection | Significantly improved GWO on CEC2014/CEC2006 and engineering problems |
| EMSMA (Dong, Tang & Cai, 2024) | SMA | Non-monopoly search redistributing guidance on stagnation | Directly corroborates SOP 1 mechanism |
| HKTSMA (Li, Y. et al., 2025) | SMA | K-nearest-neighbor multi-neighbor guidance beyond single global best | Confirms inadequate leader guidance as a recognized root cause |
| EOSMA (Yin, Luo & Zhou, 2022) | SMA (hybridized with Equilibrium Optimizer) | Equilibrium pool of 4 best agents + their centroid; uniform random selection as global best each iteration | Improved engineering design and 7-DOF robotic manipulator inverse-kinematics performance vs. baseline SMA |
| BWSMA (Li, T. et al., 2025) | SMA | Random selection from top-3 individuals (best–worst grouping) as leader reference | Outperformed baseline SMA on numerical and structural optimization problems |
| SOP 2 — Quasi-Uniform Initialization and Ordered Search (Objective 2) | SOP 2 — Quasi-Uniform Initialization and Ordered Search (Objective 2) | SOP 2 — Quasi-Uniform Initialization and Ordered Search (Objective 2) | SOP 2 — Quasi-Uniform Initialization and Ordered Search (Objective 2) |
| iSMA (Conteh and Du, 2025) | SMA | Identifies a random-uniform population as the root cause | "Does not cover the search space entirely, leading to poor convergence" |
| SMA-MLS (Bei et al., 2024) | SMA | Logistic-Tent chaotic initialization | "Poor diversity leads to premature convergence" |
| Agushaka and Ezugwu (2022) | Ten population-based metaheuristics (review) | Comparative evaluation of non-random initialization schemes | Initialization control improved performance across surveyed algorithms |
| Kazimipour et al. (2014) | PSO, Differential Evolution | Low-discrepancy / quasi-random sequence replaces uniform random | Improved convergence and accuracy vs. random initialization |
| HKTSMA (Li, Y. et al., 2025) | SMA | Scrambled Halton sequence initialization | "Increase population uniformity" |
| QCMSMA (Duan et al., 2025) | SMA | Bloch sphere quantum-bit mapping for structured initialization | Directly improves SMA optimization performance |
| MDHSMA (Lai et al., 2026) | SMA (hybrid, embeds adaptive DE) | Chaotic bimodal mirrored Latin hypercube sampling (LHS + logistic chaos + mirror pairing) | Improved microgrid dispatch performance under battery degradation constraints |
| SOP 3 — Success-Rate Adaptive Control (Objective 3) | SOP 3 — Success-Rate Adaptive Control (Objective 3) | SOP 3 — Success-Rate Adaptive Control (Objective 3) | SOP 3 — Success-Rate Adaptive Control (Objective 3) |
| AGSMA (Deng and Liu, 2023) | SMA | Nonlinear adaptive switch probability replaces fixed z = 0.03 | Beat standard SMA on ablation and CEC2021 t-test (p < 0.05) |
| CLPC (Lu et al., 2020) | Swarm intelligence | Closed-loop controller driven by diversity/convergence feedback | Improved single- and multi-objective optimization |
| JADE (Zhang and Sanderson, 2009) | Differential Evolution | Adaptive control sampling F/CR from distributions updated by successful values | Improved convergence over classical and adaptive DE |
| SHADE (Tanabe and Fukunaga, 2013) | Differential Evolution | Success-history memory adapts F/CR from feedback | Competitive with state-of-the-art DE on CEC2013/CEC2005 |
| QCMSMA (Duan et al., 2025) | SMA | Adaptive Cauchy inverse-CDF operator with dynamic b parameter | Confirms fixed SMA parameter schedule as inadequate |
| HKTSMA (Li, Y. et al., 2025) | SMA | Dynamic adaptation of oscillation factor (vb/vc) | Fixed vb/vc/z confirmed as recognized inadequacy |
| BWSMA (Li, T. et al., 2025) | SMA | Adaptive greedy parameter updated from success ratio, scaled by t/T | Outperformed baseline SMA; feedback still time-scaled (hybrid adaptive/deterministic) |
| Modified SMA (Tang et al., 2021) | SMA | “Self-adaptive” nonlinear decreasing formula for a; input is iteration count only | Improved over baseline SMA; mechanism remains deterministic despite its label |
Table 2.2 establishes a two-level empirical foundation: SMA-native studies (Tier 1) confirm the standard SMA itself responds positively to each category of modification, while cross-algorithm studies (Tier 2: PSO, GWO, DE, and general metaheuristic families) confirm the technique classes are not SMA-specific phenomena.
Table 2.3 Task-Aligned Precedent (SMA-MLS)
| (a) Outcome relative to competing optimizers | (a) Outcome relative to competing optimizers | (a) Outcome relative to competing optimizers | (a) Outcome relative to competing optimizers |
| --- | --- | --- | --- |
| Evaluation Dimension | Metric | Reported SMA-MLS Outcome | Comparison Set |
| Segmentation fidelity | PSNR | Best in 36 of 40 experiments | OBPSO, GOA, IWOA, HSMA, NCHHO, LASCA, EABC |
| Structural similarity | SSIM | Optimal in the majority of images | OBPSO, IWOA, HSMA, NCHHO, LASCA, MGABC |
| Objective quality | Kapur entropy | Highest fitness in the majority of threshold levels | Seven competing optimizers |
| (b) Friedman test significance at increasing threshold levels | (b) Friedman test significance at increasing threshold levels | (b) Friedman test significance at increasing threshold levels | (b) Friedman test significance at increasing threshold levels |
| Threshold Level | Chi-Squared Statistic | Critical Value | p-Value (Sig. at α=0.05) |
| TH = 2 | 18.37 | 14.07 | 1.04E-02 (Yes) |
| TH = 6 | 24.38 | 14.07 | 1.00E-03 (Yes) |
| TH = 10 | 27.88 | 14.07 | 2.00E-04 (Yes) |
| TH = 14 | 28.62 | 14.07 | 2.00E-04 (Yes) |
| TH = 18 | 23.86 | 14.07 | 1.20E-03 (Yes) |

A modified SMA, enhanced along the same three structural axes proposed in this study, attained the best result on the large majority of segmentation experiments, with significance confirmed at every tested threshold level. The chi-squared statistic increases as threshold level rises, indicating the advantage grows more pronounced in higher-dimensional segmentation problems — directly relevant to dental OPG segmentation, which requires many threshold levels to delineate enamel, dentin, pulp, and pathological boundaries.

Table 2.4 Task-Aligned Precedents in Medical & Image Segmentation
| Study | Domain / Task | Component Modified | Reported Direction of Effect |
| --- | --- | --- | --- |
| Ren et al. (2022) | Multi-level image segmentation, TH = 2–20 | Gaussian-kernel probability-driven movement | Improved segmentation; Friedman-confirmed ranking advantage at high threshold levels |
| Abdel-Basset et al. (2020) | Chest X-ray segmentation (Kapur entropy) | Hybridized/enhanced SMA search mechanism | SMA confirmed superior core component in radiographic segmentation |
| X. Chen et al. (2022), ASMA | Lupus nephritis histological segmentation | Bee foraging mechanism targeting premature convergence | Targeted enhancement directly improved multilevel medical segmentation |
Across these studies and SMA-MLS above, the host algorithm is the SMA, the task is image segmentation, and the reported effect is consistently positive.
Table 2.5 Justification for SMA Selection (vs. PSO, GWO, WOA)
| (a) Aggregate mean performance across six independent test conditions | (a) Aggregate mean performance across six independent test conditions | (a) Aggregate mean performance across six independent test conditions | (a) Aggregate mean performance across six independent test conditions | (a) Aggregate mean performance across six independent test conditions |
| --- | --- | --- | --- | --- |
| Metric | SMA | PSO | GWO | WOA (Best marked) |
| Entropy | 21.5107 | 21.5096 | 21.5116* | 21.5098 |
| PSNR (dB) | 20.759 | 20.679 | 20.701 | 20.788* |
| SSIM | 0.6636* | 0.6607 | 0.6622 | 0.6618 |
| Dice Score | 0.7363 | 0.7346 | 0.7367 | 0.7569* |
| IoU | 0.6044 | 0.6024 | 0.6058 | 0.6312* |
| Time (s) | 0.2139 | 0.1998* | 0.3526 | 0.2844 |
| (b) Friedman mean rank per metric (lower = better) | (b) Friedman mean rank per metric (lower = better) | (b) Friedman mean rank per metric (lower = better) | (b) Friedman mean rank per metric (lower = better) | (b) Friedman mean rank per metric (lower = better) |
| Metric | SMA | PSO | GWO | WOA |
| Entropy | 2.50 | 3.17 | 1.33 | 3.00 |
| PSNR | 2.83 | 2.50 | 2.17 | 2.50 |
| SSIM | 2.50 | 2.67 | 2.50 | 2.33 |
| Dice | 3.17 | 2.83 | 2.33 | 1.67 |
| IoU | 3.17 | 2.83 | 2.33 | 1.67 |
| Time | 1.83 | 1.17 | 4.00 | 3.00 |
| Overall Friedman | 2.667 | 2.528 | 2.444 | 2.361 |

An honest interpretation: no single algorithm dominates all metrics; WOA leads aggregate Dice/IoU and ranks first overall (2.361), while SMA ranks last (2.667) — a result that directly contradicts simpler claims of SMA superiority and is acknowledged transparently. However, SMA achieves the highest aggregate SSIM (0.6636, the metric most associated with structural boundary preservation, the primary clinical output of OPG segmentation) and the most consistent performance (Dice SD averaging ±0.0143 vs. WOA’s ±0.0257); WOA’s Dice/IoU advantage is achieved through a single-attractor mechanism structurally ill-suited to simultaneous multi-boundary detection. Most critically, SMA was selected not for current aggregate performance but because its three documented structural weaknesses (Chapter 1) are precisely the type of internal components directly addressable through the three proposed ESMA modifications, without borrowing external operators from other algorithms.

































# Chapter THREE
METHODOLOGY

This chapter presents the methodology used in the present study. It covers the research design adopted to achieve the study's objectives, the proposed modifications to the Slime Mould Algorithm and the architecture of the resulting system, the hardware and software requirements needed for implementation, and the theories, methods, and tools used to address each of the problems identified in Chapter 1.

## 3.1 Research Design
The present study adopts an experimental research design, which is the most fitting approach given that the central goal is to evaluate whether specific changes to the Slime Mould Algorithm (SMA) lead to measurable improvements in performance. In experimental research, the researcher deliberately modifies one or more variables and observes how those changes affect measured outcomes. In this study, the independent variables are the three internal components of the SMA that are modified: the position update mechanism, the population initialization strategy, and the exploration-exploitation control parameters. The dependent variables are the measurable results of running the algorithm, including segmentation accuracy, convergence speed, and consistency of solutions across repeated runs. By modifying only the targeted components while keeping all other settings fixed and identical across every trial, the study can reasonably attribute any differences in performance to those modifications, rather than to outside factors.
The experiment is structured as a three-phase evaluation. In the first phase, the proposed Enhanced Slime Mould Algorithm (ESMA) is compared directly against the standard SMA on the same set of dental orthopantomogram (OPG) images, under identical conditions. Segmentation quality is measured using Peak Signal-to-Noise Ratio (PSNR) and Structural Similarity Index Measure (SSIM), with Kapur’s entropy serving as the fitness criterion that guides the algorithm toward the best threshold configurations. The selection of these metrics is grounded in the comparative analysis reported in Chapter 2.3, specifically Tables 2.1 and 2.2, which demonstrate that SSIM is the metric most directly associated with structural boundary preservation in OPG segmentation, and that the Friedman non-parametric rank test provides a statistically robust basis for cross-algorithm comparison. In the second phase, an ablation study is conducted in which each of the three modifications is tested separately and then in combination. This step is important because it ensures that any observed improvement can be traced back to a specific modification, rather than simply resulting from all three working together by coincidence. The ablation design is structurally analogous to the per-strategy ablation documented in Table 2.1 of Chapter 2, which showed that individual modifications to the standard SMA each contribute isolated improvements that combine without conflict. The ablation study provides a clearer picture of how much each component individually contributes to the overall result. In the third phase, the algorithm is evaluated independently of the dental application on standard grayscale and colour test images from the BSDS500 dataset, where each objective is compared with the corresponding components of published SMA variants and the complete ESMA is compared with these variants under the same evaluation budget (Section 3.4.2).
The dataset used in this study consists of grayscale dental OPG images that include a variety of abnormalities, such as caries, periapical lesions, and alveolar bone loss. OPG images were chosen as the target domain because they are both clinically important and technically demanding. They frequently contain overlapping anatomical structures, areas of low contrast, and artifacts that arise from the panoramic imaging process, all of which make accurate segmentation difficult. These characteristics make OPG images a suitable and challenging testbed for assessing whether the proposed modifications improve the performance of the algorithm under the conditions where the standard SMA is known to struggle. As stated in Chapter 1, the dental application is limited to grayscale OPG images and does not include other imaging formats such as cone beam computed tomography (CBCT) or intraoral radiographs. To evaluate the algorithm itself beyond this application, the third phase uses 20 images from the BSDS500 dataset (Arbeláez et al., 2011) in both colour and grayscale versions.
To ensure that performance differences between the two algorithms can be attributed solely to the modifications being studied, all experimental parameters are kept constant across every trial. These include population size, maximum number of iterations, threshold levels, and all other control values. Because metaheuristic algorithms involve randomness, each configuration is run multiple times, and the results are reported as mean values with standard deviations to provide a statistically reliable basis for comparison. All experiments are implemented in Python and executed locally on a CPU-only workstation, which provides a consistent and accessible computing environment without dependence on a cloud runtime (see Section 3.3.1). The implementation is documented in sufficient detail to allow independent replication of the reported results.
## 3.2 Proposed Algorithm and System Architecture
The proposed Enhanced Slime Mould Algorithm (ESMA) addresses three structural weaknesses in the standard SMA through targeted modifications to its core update mechanisms. Each modification replaces a specific component documented as a source of performance degradation in high-dimensional optimization problems (Conteh and Du, 2025; Deng and Liu, 2023). The mathematical formulation of each enhancement is presented below, followed by a description of the system architecture used to apply the ESMA to automated multilevel thresholding segmentation on dental orthopantomogram images.
3.2.1 Proposed Algorithm
Objective 1: Multi-Leader Guidance Strategy
In the standard SMA, every agent directs its movement toward a single globally best agent Xb, using the adaptive weight W described in Section 3.4.1. The fundamental problem with this design is that the movement of the entire population is anchored to a single reference point: once Xb occupies a local optimum, no mechanism exists within the update equation to redirect the swarm elsewhere (Conteh and Du, 2025; Kaveh et al., 2022; Bei et al., 2024).
The proposed modification distributes movement influence across the top-k best-performing agents (k = 5). Let L = {L1, L2, ..., Lk} be the set of the k best agents ranked by fitness. Each leader is given the same selection probability:
w_j = 1 / k, for j = 1, ..., k
Each agent is guided toward one leader selected stochastically at each iteration, with equal probability among the k leaders. Equal probabilities were adopted because rank-based probabilities (5/15, 4/15, ..., 1/15) still directed one third of the agents toward the best leader, which partly reproduced the single-leader concentration that this objective aims to remove; in the per-objective comparison (Section 4.3), equal probabilities gave a significantly higher accuracy than rank-based probabilities. Because different agents may follow different leaders within the same iteration, the population is guided toward several promising regions at once rather than toward one identical point. The modified position update for agent Xi is:
X_i(t+1) = L_selected + vb · (W · XA − XB)
where L_selected is the stochastically chosen leader, and W, vb, XA, and XB retain their standard-SMA definitions (Section 3.4.1). This preserves population diversity and reduces the probability of premature convergence toward any single suboptimal threshold configuration across repeated runs on OPG images of varying contrast and artifact complexity. In the ESMA, this single update is applied to every agent at each iteration, the thresholds of the new position are sorted in ascending order, and the new position is accepted if its fitness is at least equal to that of the agent’s current position (Objective 2); the vc contraction branch and the random re-initialization branch of the standard SMA are not used.
Objective 2: Quasi-Uniform Initialization and Ordered Search Strategy
The standard SMA draws initial positions from a random uniform distribution over the d-dimensional search space, which carries no structural guarantee of coverage and frequently leaves regions of the threshold space entirely unsampled (Conteh and Du, 2025; Duan et al., 2025; Bei et al., 2024).
The proposed initialization strategy uses Latin Hypercube Sampling (LHS): each of the d dimensions is independently partitioned into N equally spaced strata, and each stratum in each dimension is assigned to exactly one agent via an independent random permutation per dimension. This guarantees that the N agents collectively span the full extent of the search space in EVERY dimension, while — unlike a single shared stratum index across all dimensions — also ensuring the population covers diverse threshold COMBINATIONS rather than concentrating along the diagonal of the search space where all d thresholds of a given agent are numerically similar to one another. Each agent’s threshold vector is additionally kept sorted in ascending order at every iteration, since Kapur’s entropy depends only on the sorted threshold set; without this, a given coordinate position could reference different thresholds in different agents, causing leader guidance and the difference vector (XA − XB) to combine unrelated threshold values.
For OPG multilevel thresholding, where optimal threshold values may exist anywhere in the grayscale intensity range [0, 255], this structured placement eliminates the possibility of systematically missing any region of the threshold space before optimization has begun.

The strategy continues during the search. Because thresholds are applied as whole gray levels, many nearby positions produce exactly the same segmentation and the same fitness. If an agent accepted only strictly better positions, it would stop moving whenever it reached such a flat region of the search space. The ESMA therefore accepts a new position when its fitness is at least equal to that of the agent’s current position:
X_i(t+1) = X_new if S(X_new) ≥ S(X_i(t)); otherwise X_i(t+1) = X_i(t)
This allows agents to continue moving across equivalent positions until they reach a better region. Together, Latin hypercube initialization, the ordering of thresholds after every update, and the acceptance of equal-fitness moves keep the population distributed across the threshold space at the start of and throughout the search, directly addressing the coverage and representation gaps identified in Chapter 1.
Objective 3: Success-Rate Adaptive Control Mechanism
The standard SMA governs its exploration-exploitation balance through parameters that follow predetermined, iteration-based schedules, entirely insensitive to actual search progress (Deng and Liu, 2023; Duan et al., 2025).
The proposed mechanism adapts the oscillation amplitude a(t), which sets the range [−a(t), a(t)] of the parameter vb in the position update, according to the success rate of the population, following the one-fifth success rule of evolution strategies (Rechenberg, 1973). After each iteration, the success rate ps(t) is the fraction of agents whose new position was accepted:
ps(t) = (number of agents whose new position was accepted) / N
The amplitude is then updated as:
a(t+1) = clamp( a(t) × exp( (ps(t) − 0.2) / 0.8 ), a_min, a_max )
When more than one fifth of the agents move successfully (ps(t) > 0.2), the moves are productive for the current region, and a(t) increases so that the search covers a wider area. When fewer than one fifth succeed (ps(t) < 0.2), the moves are too large for the current region, and a(t) decreases so that the search refines the area around the current solutions. When exactly one fifth succeed, a(t) is unchanged. In this way, the search moves from exploration to exploitation according to its own progress rather than a fixed iteration schedule, addressing the static parameter deficiency of the standard SMA identified in Chapter 1. The amplitude starts at a(0) = 1.0 and is kept within a_min = 0.05 and a_max = 3.0.
An early-stopping criterion is applied within the same mechanism: when the best fitness has not improved for P = 20 consecutive iterations, the oscillation bound is first reset to a_max once (a "kick") so that the search can widen again; if the best fitness then stalls for another P iterations, the search terminates rather than continuing to the fixed iteration budget T.




### Figure 3.1 ESMA Pseudocode

3.2.2 System Architecture
The complete system for automated segmentation of dental abnormalities in orthopantomogram images is structured around three sequential stages: image input and preprocessing, optimization-based threshold search using the ESMA, and segmented image output with performance evaluation. Figure 3.2 presents the system architecture as an input-process-output diagram.
### Figure 3.2 System Architecture


Input
The system accepts grayscale dental OPG images as its primary input. Each image is represented as a two-dimensional array of pixel intensity values in the range [0, 255]. Prior to optimization, the grayscale intensity histogram of the input image is extracted; this histogram defines the threshold search space over which the ESMA operates and serves as the sole input to the fitness function. Alongside the image data, the system receives configuration parameters that govern the optimization process: population size N, maximum number of iterations T, the number of threshold levels d, the number of leaders k used in the multi-leader guidance strategy, the bounds a_min and a_max of the oscillation amplitude used by the success-rate adaptive control mechanism, and the early-stopping patience P.
Process
The process stage encompasses the full execution of the ESMA pipeline. The algorithm begins with quasi-uniform initialization, placing N agents across the d-dimensional threshold search space in a structured manner that ensures complete coverage of the full intensity range, with each agent’s thresholds kept in ascending order. Each agent Xi represents a candidate threshold vector of length d, where each element Xi,j specifies a proposed threshold value in [0, 255].
At each iteration, the fitness of every candidate threshold vector is evaluated using Kapur's entropy as the objective function. Kapur's entropy maximizes inter-class separability among the image regions defined by a given threshold configuration; higher entropy values indicate thresholds that better distinguish anatomically distinct structures , such as enamel, dentin, pulp, and surrounding bone , from one another and from the radiographic background. The multi-leader guidance strategy then updates each agent’s position around one leader selected with equal probability from the top-k best performers; the thresholds of the new position are sorted, and the new position is accepted when its fitness is at least equal to the current one. After each iteration, the success-rate adaptive control mechanism adjusts the oscillation bound a according to the proportion of agents whose new positions were accepted. This process continues until the maximum number of iterations T is reached or the early-stopping criterion is met.
Output
Upon termination, the system outputs the optimal threshold vector X* , the set of d threshold values that maximizes Kapur's entropy over the input OPG histogram. Applying these thresholds to the original image partitions it into d + 1 intensity-defined segments, each corresponding to a distinct anatomical or pathological region within the radiograph. Dental abnormalities such as caries, periapical lesions, and alveolar bone loss are thereby delineated from surrounding healthy tissue based on the intensity separability captured by the optimal thresholds.
Segmentation quality is quantified using two standard image quality metrics: Peak Signal-to-Noise Ratio (PSNR) and Structural Similarity Index Measure (SSIM). PSNR measures the ratio of the maximum possible signal power to the noise introduced by the segmentation process, with higher values indicating greater fidelity between the segmented output and the original image. SSIM captures structural, luminance, and contrast similarity simultaneously, providing a perceptually relevant measure of segmentation quality. Both metrics are reported for each experimental run to provide a reproducible and quantitative basis for performance comparison against the standard SMA baseline, as described in Section 3.1.
The segmentation of each orthopantomogram follows four steps, illustrated in Figure 3.3. First, the input image is read in grayscale and its black borders are removed. Second, the gray-level histogram of the image is computed, giving the number of pixels at each intensity level from 0 to 255. The histogram, not the image itself, is the input to the optimization: both the standard SMA and the ESMA search for the set of four thresholds that maximizes Kapur’s entropy of the histogram. Third, the four thresholds returned by the algorithm divide the intensity range into five classes. Fourth, every pixel is assigned to the class that contains its intensity, producing the segmented image. For display, the five classes are also rendered with a pseudo-color map so that the boundaries between classes are easier to see; the pseudo-color image contains the same segmentation as the grayscale output.

Figure 3.3 Multilevel Thresholding Process on a Sample OPG Image
## 3.3 System Requirements
The implementation and evaluation of the Enhanced Slime Mould Algorithm (ESMA) for automated segmentation of dental abnormalities in orthopantomogram (OPG) images was carried out entirely on a local workstation, without reliance on a cloud-based execution environment. This section specifies the minimum and recommended hardware configuration, and the complete software stack, required to reproduce the system’s development, training, and evaluation.
3.3.1 Hardware Requirements
All algorithm execution, model training, and system operation in this study were performed locally on a CPU-only workstation; no GPU or cloud computing service was used at any stage. This includes execution of the standard SMA and ESMA optimizers, training of the supplementary Random Forest classifier, and training of the supplementary YOLOv8 object detector. GPU-accelerated training, while not required, would reduce YOLOv8 training time relative to the CPU-only runtimes reported in Chapter 4.
Table 3.1. Local Workstation Hardware Requirements
| Component | Minimum Specification | Recommended Specification |
| --- | --- | --- |
| Processor | Quad-core CPU, 2.0 GHz or higher | 6-core CPU, 3.0 GHz or higher (e.g., AMD Ryzen 5 / Intel Core i5, mobile or desktop class) |
| Random-Access Memory (RAM) | 8 GB | 16 GB or higher |
| Storage | 15 GB free disk space (datasets, model weights, dependencies) | 30 GB or higher free disk space |
| GPU | Not required (CPU-only execution supported) | Optional; CUDA-capable GPU reduces YOLOv8 training time |
| Internet Connection | Required only for initial dataset/dependency download | Broadband connection (10 Mbps or higher) |
| Operating System | Windows 10, macOS 12, or Ubuntu 20.04 LTS | Windows 11, macOS 14, or Ubuntu 22.04 LTS |
The CPU-only configuration used throughout this study’s experiments (a 6-core AMD Ryzen 5 4600H mobile processor) completed a full YOLOv8 training run (40 epochs, 678–839 images) in approximately three hours, and a complete 300-image Standard SMA vs. ESMA comparative run in under one minute, confirming that the minimum specification in Table 3.1 is sufficient for full reproduction of this study’s results, given adequate time allowance for model training.
3.3.2 Software Requirements
The software stack required for this study spans three layers: the core SMA/ESMA optimization and evaluation code, a backend API that exposes the optimizers and trained models over HTTP, and a browser-based frontend for interactive use. All components are open-source and installable via standard package managers (pip and npm).
Table 3.2. Software Requirements and Dependencies
| Component / Library | Version | Purpose |
| --- | --- | --- |
| Python | 3.10 or higher (developed and tested on 3.14) | Primary language for all algorithm implementations, backend API, and evaluation scripts |
| NumPy | 1.24.x or higher | Core numerical computing; population matrices, vectorized fitness evaluation |
| OpenCV (cv2) | 4.8.x or higher | Image loading, preprocessing, histogram extraction, and annotated-overlay rendering |
| scikit-learn | 1.3.x or higher | Random Forest classifier training and stratified cross-validation (supplementary analysis) |
| scikit-image | 0.20.x or higher | SSIM and PSNR evaluation metrics |
| Matplotlib | 3.7.x or higher | Convergence curves, comparison charts, and result visualization |
| Ultralytics (YOLOv8) | 8.x | Training and inference for the supplementary per-tooth object detector |
| PyTorch | 2.x (CPU build) | Backing framework for YOLOv8 training and inference |
| pytest | 7.x or higher | Automated unit and regression testing of the SMA/ESMA implementation |
| FastAPI | 0.11x or higher | Backend REST API exposing the optimizers and trained models |
| Uvicorn | 0.30.x or higher | ASGI server used to run the FastAPI backend |
| Node.js | 18.x or higher | JavaScript runtime for the frontend build tooling |
| React + TypeScript | React 18.x | Frontend user interface (image upload, results display) |
| Vite | 5.x or higher | Frontend development server and build tool |
| Axios | 1.x | HTTP client used by the frontend to call the backend API |
| Git | 2.x or higher | Version control for source code and experiment tracking |
NumPy provides the vectorized array operations central to both the standard SMA and the ESMA, including population matrix management, fitness evaluation via Kapur’s entropy, and the position-update calculations associated with the multi-leader guidance, quasi-uniform initialization and ordered search, and success-rate adaptive control mechanisms described in Section 3.2.1. OpenCV handles all image I/O and preprocessing, including grayscale conversion, histogram extraction, border auto-cropping, and rendering of annotated diagnostic overlays. scikit-image supplies the structural_similarity and peak_signal_noise_ratio functions used to compute SSIM and PSNR. scikit-learn and Ultralytics/PyTorch support the two supplementary downstream evaluations described in Section 4.4 (diagnostic classification and per-tooth object detection, respectively) and are not part of the core SMA/ESMA optimizer itself. pytest supports the automated correctness verification described in Section 3.5. FastAPI, Uvicorn, React, TypeScript, Vite, and Axios together form the interactive system described in Section 3.2.2, allowing a user to upload an OPG image through a browser interface and receive segmentation and diagnostic results computed by the underlying Python implementation.

## 3.4 Theories, Methods, and Tools
Section 3.4 presents the theoretical underpinnings, methodological procedures, and computational tools employed in the present study to address each of the three statements of the problem identified in Chapter 1. The discussion is organized into two subsections: Section 3.4.1 elaborates on the theories that form the conceptual and mathematical foundations of the proposed enhancements and their evaluation, while Section 3.4.2 describes the specific methods and tools applied to each objective, detailing how each component of the Enhanced Slime Mould Algorithm (ESMA) was implemented and evaluated within the full segmentation and optimization pipeline.
3.4.1 Theories
Metaheuristic Optimization Theory
Metaheuristic algorithms constitute a class of stochastic, nature-inspired computational methods designed to find near-optimal solutions to complex optimization problems that are otherwise intractable through exact or gradient-based methods. Unlike deterministic optimization approaches, which require derivative information and are prone to becoming trapped in local optima when applied to non-convex search landscapes, metaheuristics employ probabilistic mechanisms drawn from natural processes, such as biological evolution, swarm behavior, and physical phenomena , to explore the solution space without prior knowledge of the objective function's structure (Mirjalili & Lewis, 2016). This characteristic makes metaheuristic algorithms particularly well-suited for high-dimensional, multimodal optimization tasks such as multilevel image thresholding, where the search space grows exponentially with the number of thresholds and exhaustive enumeration is computationally infeasible.

All metaheuristic algorithms are governed by a fundamental tension between two competing behaviors: exploration and exploitation. Exploration refers to the broad sampling of previously unvisited regions of the search space in order to avoid premature convergence to suboptimal solutions, while exploitation refers to the concentrated refinement of already-identified promising regions to converge toward the best available solution. Achieving an effective balance between these two behaviors is a central challenge in the design and enhancement of metaheuristic optimization algorithms (Yang, 2021). When exploration dominates, the algorithm diversifies its search but risks slow convergence; when exploitation dominates, the algorithm converges quickly but may settle at local rather than global optima. The theoretical goal of each of the three ESMA enhancements proposed in this study is to improve one or more aspects of this exploration-exploitation balance within the standard Slime Mould Algorithm, directly addressing the structural limitations identified in the three statements of the problem.

The Standard Slime Mould Algorithm
The Slime Mould Algorithm (SMA) is a nature-inspired metaheuristic introduced by Li et al. (2020), modeled after the oscillatory foraging behavior of the plasmodium Physarum polycephalum, a type of slime mould that constructs adaptive vein networks to efficiently connect food sources through positive and negative feedback. The SMA encodes this biological behavior through three mathematical phases: approach food (exploitation), wrap food (balanced search), and oscillate (exploration). These phases are governed by an adaptive weight W assigned to each search agent, which quantifies the agent's fitness relative to the current population's best and worst solutions.

The position update equation of the standard SMA is formulated as a conditional rule. When a random value r is less than the threshold probability p, the agent moves toward the best-known position with weighted guidance from two randomly selected population members. When r is greater than or equal to p and a second random value rand is greater than or equal to the switching parameter z, the agent performs exploitation guided by the oscillation parameter vc. When r is greater than or equal to p and rand is less than z, the agent is reinitalized randomly within the search bounds. Formally:

X(t+1) = Xb(t) + vb · [W · XA(t) − XB(t)]   if r < p
X(t+1) = vc · X(t)                        	if r ≥ p and rand ≥ z
X(t+1) = lb + rand · (ub − lb)           	if r ≥ p and rand < z

In this formulation, X(t) and X(t+1) are the current and updated agent positions, Xb is the position of the single best-performing individual (the global leader), XA and XB are randomly selected population members, W is the adaptive weight, vb and vc are oscillation parameters that decrease monotonically with iteration count, lb and ub are the lower and upper bounds of the search space, r and rand are random values drawn from a uniform distribution over [0, 1], and z is a fixed switching parameter held constant at 0.03 throughout the entire optimization run. The adaptive weight W is computed through a logarithmic formula that produces values greater than one for agents ranked in the top half of the population by fitness and values less than one for those in the lower half, encoding positive and negative feedback effects analogous to the biological slime mould's vein reinforcement mechanism.

The theoretical limitation of the standard SMA that motivates the first enhancement of the present study is that the weight W is calculated and applied exclusively relative to a single global best individual Xb. When Xb occupies a local rather than global optimum, the entire population's movement is directed toward that suboptimal region, with no internal corrective mechanism to redirect the search. This single-leader dependence is mathematically encoded as a structural constraint within the position update equation, making premature convergence an inherent property of the algorithm rather than an incidental or parameter-dependent one (Kaveh et al., 2022; Conteh & Du, 2025).
Multi-Leader Guidance Theory
To address premature convergence, the first ESMA modification replaces the single-best-leader Xb in the standard SMA position update with guidance drawn from the top-k best-performing individuals in the current population. This is grounded in ensemble guidance theory from evolutionary computation, in which directing agent movement toward multiple high-quality solutions has been demonstrated to preserve population diversity and reduce the probability of the entire swarm collapsing toward a single suboptimal attractor (Liang et al., 2006; Kaveh et al., 2022; Xiong et al., 2024). The complete mathematical formulation, including the equal-probability leader selection adopted in this study, is presented in Section 3.2.1.
Quasi-Uniform Initialization Theory
The second ESMA modification replaces the standard SMA’s random uniform initialization with a structured initialization strategy. The theoretical foundation is drawn from space-covering initialization theory in optimization, which holds that the quality of the initial population distribution has a measurable and direct effect on both convergence speed and solution quality, particularly in high-dimensional search spaces (Conteh and Du, 2025; Hussain et al., 2019). Because thresholds are applied as whole gray levels, the search space also contains flat regions in which many positions produce the same segmentation; allowing agents to accept equal-fitness moves keeps them moving across such regions instead of stopping. The complete mathematical formulation, including the Latin Hypercube Sampling scheme, the ordering of thresholds, and the acceptance rule adopted in this study, is presented in Section 3.2.1.
Success-Rate Adaptive Control Theory
The third ESMA modification replaces the standard SMA’s fixed switching parameter and iteration-based oscillation schedule with a success-rate adaptive control mechanism. The theoretical foundation is the one-fifth success rule of evolution strategies (Rechenberg, 1973), which holds that a search is most efficient when about one fifth of its attempted moves are successful, and adapts the step size of the search according to the observed success rate rather than a predetermined, iteration-based schedule. This follows the broader principle of adjusting algorithm parameters at runtime based on signals measured from the ongoing search (Deng and Liu, 2023; Zhang and Sanderson, 2009). The complete mathematical formulation is presented in Section 3.2.1.
Multilevel Thresholding Theory
Multilevel thresholding is an image segmentation technique that partitions the grayscale intensity histogram of an image into multiple classes by selecting two or more threshold values that maximize inter-class separability. Given a grayscale image I with pixel intensity levels ranging from 0 to L-1 and a set of threshold values {t₁, t₂, …, tₖ}, the image is divided into k+1 segments such that all pixels with intensity in the interval [tⱼ, tⱼ₊₁) belong to segment j. The challenge of multilevel thresholding lies in identifying the combination of threshold values that produces the most informative and diagnostically meaningful segmentation, a task whose computational complexity grows exponentially as k increases, making metaheuristic optimization essential for practical applications.

In the context of dental OPG image segmentation, multilevel thresholding must precisely locate threshold combinations that distinguish diagnostically significant structures, including enamel, dentin, pulp, alveolar bone, and pathological lesions such as carious lesions and periapical abscesses, from one another and from the radiographic background. The accuracy of these threshold boundaries directly determines the clinical utility of the segmentation output. An insufficient number of thresholds fails to resolve fine anatomical boundaries, while an excessive number introduces over-segmentation artifacts. Accordingly, the ESMA must consistently identify near-optimal threshold configurations across repeated runs to ensure reproducible diagnostic output across OPG images of varying contrast and artifact complexity.
Kapur's Entropy as a Fitness Function
Kapur's entropy is a well-established information-theoretic criterion for evaluating the quality of multilevel threshold configurations in image segmentation. It is grounded in the maximum entropy principle: the optimal set of thresholds is the one that maximizes the total entropy across all segmented classes, reflecting maximum uncertainty and thereby maximum information content in the partition of the intensity histogram (Kapur et al., 1985; Bei et al., 2024). The entropy of each class is computed using the Shannon entropy formula applied to the normalized histogram probabilities within that class.

For a set of k thresholds producing k+1 classes, let pᵢ denote the normalized probability of pixel intensity i in the image, and ωⱼ = Σ pᵢ for all i in class j denote the cumulative probability of class j. The entropy of each class Hⱼ is:
Hⱼ = − Σ (pᵢ / ωⱼ) · ln(pᵢ / ωⱼ)   for all i in class j

The total Kapur's entropy fitness value H is the sum of class entropies:

H = H₀ + H₁ + ... + Hₖ

The optimal threshold set Kbest is the one that maximizes H:

Kbest = max H = max(H₀ + H₁ + ... + Hₖ)   subject to 0 ≤ t₁ ≤ t₂ ≤ ... ≤ tₖ ≤ L-1

This formulation rewards threshold configurations that produce classes with high internal entropy relative to their cumulative probability, directly encoding the goal of maximizing inter-class separability. Kapur's entropy is selected as the fitness function for the ESMA in this study because of its information-theoretic justification, its independence from assumptions about class shape or distribution, and its well-validated performance in the metaheuristic multilevel thresholding literature (Bei et al., 2024; Deng & Liu, 2023).
Peak Signal-to-Noise Ratio (PSNR)
Peak Signal-to-Noise Ratio (PSNR) is a standard quantitative metric for evaluating the fidelity of a segmented image relative to the original. It is expressed in decibels (dB) and defined as:

PSNR = 10 · log₁₀(MAX² / MSE)
MSE = (1 / M·N) · Σ_j Σ_k [I(j,k) − I'(j,k)]²

where MAX is the maximum possible pixel value (255 for 8-bit grayscale images), MSE is the mean squared error between the original image I and the segmented image I', and M and N are the image height and width in pixels, respectively. Higher PSNR values indicate closer fidelity between the segmented and original images, reflecting more accurate reconstruction of the original pixel intensity distribution by the identified threshold configuration. In the present study, PSNR serves as the primary quantitative measure of segmentation quality: a higher PSNR indicates that the threshold values identified by the ESMA more accurately partition the OPG image's intensity histogram, producing segmentation output that preserves a greater proportion of the original image's informational content.

Structural Similarity Index Measure (SSIM)
The Structural Similarity Index Measure (SSIM) is a perceptual image quality metric that quantifies the similarity between two images by comparing their luminance, contrast, and structural information simultaneously. Unlike PSNR, which evaluates pixel-level reconstruction error without regard to perceptual quality, SSIM incorporates human visual system principles by examining structured patterns of pixel intensities that correspond to meaningful image features. SSIM is defined as:

SSIM(I, I') = [(2μI·μI' + C₁)(2σII' + C₂)] / [(μI² + μI'² + C₁)(σI² + σI'² + C₂)]

where μI and μI' are the mean pixel values of the original and segmented images, σI² and σI'² are their respective variances, σII' is the covariance between the two images, and C₁ = 6.50² and C₂ = 58.52² are stability constants that prevent instability when the denominator approaches zero. SSIM values range from -1 to 1, where a value of 1 indicates perfect structural similarity between the two images. In the present study, SSIM serves as a complementary evaluation metric to PSNR, together providing a comprehensive two-dimensional assessment of segmentation quality that captures both pixel-level fidelity and the preservation of perceptually meaningful structural boundaries, a particularly critical consideration in medical image segmentation, where clinical utility depends not only on numerical accuracy but also on the visual coherence of anatomical delineations.
3.4.2 Methods and Tools
The methods and tools employed in the present study are organized per statement of the problem, directly linking each identified limitation of the standard SMA to the specific methodological approach used to address it, the mathematical implementation of the corresponding enhancement, and the computational tools used to execute and evaluate the experimental results. Additionally, the methods for comparative analysis and ablation study evaluation are described, along with the full suite of computational libraries and platforms used throughout the implementation.
SOP 1: Multi-Leader Guidance Mechanism
The first statement of the problem identifies premature convergence due to the standard SMA's single-leader weight dependence as the primary algorithmic limitation affecting segmentation accuracy on complex OPG images. To address this, the Multi-Leader Guidance Mechanism was implemented as a direct internal replacement of the single global best position Xb in the SMA's position update equation, consistent with the requirement that modifications target existing algorithmic components without introducing new external mechanisms.

The implementation proceeds as follows. At each iteration t, the current population of N agents is ranked in descending order of fitness, and the top-k individuals (k = 5) are identified as the leader set. The leader-set size follows the initial size used in the weighted-leader search of Wang et al. (2023) and was examined through a sensitivity analysis over k. Each leader has the same selection probability, 1/k (0.20 for k = 5). Every agent then samples one leader from the leader set with this probability, and the sampled leader replaces Xb in the position update given in Section 3.2.1. The leaders are not averaged into a single composite point, so that different agents may follow different leaders within the same iteration. In the ESMA this update is applied to every agent, the thresholds of the new position are sorted in ascending order, and the new position is accepted if its fitness is at least equal to the agent’s current fitness (Objective 2); the vc contraction branch and the random re-initialization branch of the standard SMA are not used.

This mechanism is evaluated through two experimental procedures. In the primary comparative experiment described in Section 3.1, the full ESMA, including this modification, is tested against the standard SMA on the same set of dental OPG images under identical conditions. In the ablation study, the mechanism is examined by changing it alone within the full ESMA while the other two enhancements remain active: the leader set is reduced to a single leader (k = 1), the sampled leader is replaced by the centroid of the five leaders, and the equal probabilities are replaced by rank-based probabilities. In the generic-image comparison, the leader rule is replaced in turn by the leader rules of the standard SMA, SMA-MLS, BWSMA, and EOSMA. The implementation of this mechanism is carried out in Python using NumPy for vectorized fitness ranking, leader sampling, and position update computation.

SOP 2: Quasi-Uniform Initialization and Ordered Search Strategy
The second statement of the problem identifies degraded segmentation performance due to uneven search space coverage resulting from the standard SMA's random uniform initialization. To address this, the Quasi-Uniform Initialization and Ordered Search Strategy was implemented. It replaces the random number generator used in the SMA's population generation phase with structured interval-based placement, and keeps the population spread during the search by ordering thresholds and accepting equal-fitness moves.

The implementation proceeds as follows. Before the first iteration, each of the d threshold dimensions is divided into N equal intervals over the grayscale intensity range [0, 255], and an independent random permutation of the intervals is drawn for each dimension, so that every interval of every dimension contains exactly one agent. The position of an agent within its interval is drawn uniformly at random, which preserves randomness in the initial population. The thresholds of each agent are then sorted in ascending order, and the same ordering is re-applied after every position update, so that a given coordinate refers to the same ordered threshold in every agent and every leader. In addition, a new position is accepted when its fitness is at least equal to the agent’s current fitness (S(X_new) ≥ S(X_i)), so that agents can continue to move across positions that produce the same segmentation instead of stopping in flat regions of the search space.

This method is evaluated in the ablation study by changing it alone within the full ESMA while multi-leader guidance and adaptive control remain active: Latin Hypercube initialization is replaced by random uniform initialization, the threshold ordering is switched off, and the acceptance of equal-fitness moves is replaced by strict improvement. In the generic-image comparison, the strategy is replaced in turn by the initialization strategies of the standard SMA, SMA-MLS, iSMA, HKTSMA, MDHSMA, and QCMSMA. The implementation is carried out in Python using NumPy’s array indexing and vectorized arithmetic operations to compute the stratified initialization and the threshold ordering across all N agents and d dimensions.

SOP 3: Success-Rate Adaptive Control Mechanism
The third statement of the problem identifies reduced convergence speed due to the standard SMA's fixed switching parameter z and static oscillation schedule, which prevent the algorithm from adapting its exploration-exploitation balance to actual search progress. To address this, the Success-Rate Adaptive Control Mechanism was implemented to adjust the oscillation bound a(t), which sets the range of the parameter vb, according to the success rate of the population measured during the search, together with an early-stopping criterion.

The implementation proceeds as follows. After the position update at each iteration t, the success rate ps(t) is computed as the fraction of the N agents whose new position was accepted. The oscillation bound is then updated as a(t+1) = clamp(a(t) × exp((ps(t) − 0.2) / 0.8), a_min, a_max), so that a(t) increases when more than one fifth of the agents move successfully and decreases when fewer do. The bound starts from a(0) = 1.0 and is kept within a_min = 0.05 and a_max = 3.0. When the best fitness has not improved for P = 20 consecutive iterations, the bound is reset once to a_max (a "kick") and the stall count is reset; the search terminates early only if the best fitness then stalls for another P iterations. No additional exploration move is triggered by the switching parameter z, and the remaining components of the position update are as described in Section 3.2.1.

This method is evaluated through the full comparative experiment (ESMA versus standard SMA), the ablation study, in which the success-rate rule is replaced by a fixed bound and by a convergence-rate and population-diversity (CR/PD) feedback rule, and the early-stopping criterion is switched off or used without the kick, while the other two enhancements remain active, and the generic-image comparison, in which the control rule is replaced in turn by the iteration-based schedule of the standard SMA, a fixed bound, the stagnation-triggered restart of MDHSMA, and the stagnant replacement of BWSMA. The implementation is carried out in Python using NumPy for vectorized computation of the success rate across the full population at each iteration.
Comparative Analysis Methodology
The comparative analysis methodology evaluates the overall performance of the complete ESMA, incorporating all three enhancement mechanisms simultaneously, against the standard SMA as the baseline. Both algorithms are applied to the same set of 300 dental OPG images, sampled from the DENTEX dataset using a fixed random seed, under strictly identical experimental conditions: identical population size (N = 30), maximum iterations (T = 100), threshold levels (d = 4), and random seed per image, ensuring both algorithms face exactly the same optimization landscape for each image.

Because each image is processed once by each algorithm under matched conditions, the resulting 300 paired observations (one Standard SMA result and one ESMA result per image) constitute the unit of statistical comparison, rather than repeated runs on a single image. Performance is reported as the mean and standard deviation of Kapur’s entropy, PSNR, SSIM, and runtime across the 300 images for each algorithm.

Statistical significance of the observed performance differences is assessed using the Wilcoxon signed-rank test, a non-parametric test appropriate for paired, non-normally-distributed samples, applied independently to each metric across the 300 paired image results. The null hypothesis — that the paired differences between ESMA and standard SMA are symmetric about zero — is rejected at a significance level of α = 0.05. This procedure, together with reporting the percentage of images on which ESMA outperforms the standard SMA for each metric, ensures that reported improvements are attributable to the algorithmic modifications rather than to stochastic variation or favorable conditions on a small subset of images.
Ablation Study Methodology
The ablation study evaluates the contribution of each ESMA component by varying one component at a time relative to the full ESMA configuration while the others are held fixed, and measuring the resulting change in the proportion of runs that reach the exact Kapur’s entropy optimum (obtained independently via dynamic programming, Section 3.5), the mean gap to that optimum, and the mean number of iterations used. The gap to the optimum is used rather than raw entropy alone because it is directly interpretable regardless of the difficulty of the underlying image. Two sets of ablations are reported. Each objective is examined by replacing its components one at a time: a single leader, averaged leaders, and rank-based probabilities for Objective 1; random initialization, unordered thresholds, and strict-improvement acceptance for Objective 2; and a fixed oscillation bound, a convergence-rate and population-diversity (CR/PD) feedback rule, no early stopping and early stopping without the kick for Objective 3. All configurations are run on the same 300 images with 20 seeds per image, giving 6,000 runs per configuration, at N = 30, T = 100, and d = 4. A sensitivity analysis over the number of leaders (k = 1, 2, 3, 4, 5, 7, 10, 15) is run under the same conditions.
By comparing each single-component variation against the full ESMA configuration, the ablation study directly attributes each enhancement’s contribution to overall segmentation performance, identifying which components account for the improvement in accuracy and which account for the reduction in the number of iterations.

Generic Image and SMA-Variant Comparison Methodology
To evaluate the algorithm independently of the dental application, a third experiment uses 20 images from the test set of the BSDS500 dataset (Arbeláez et al., 2011), each in its colour and grayscale versions, so that both image types carry equal weight. Colour images are thresholded separately in the red, green, and blue channels, following Bei et al. (2024), and the three channels of an image are averaged into one case for the statistical tests. All images are tested at d = 2, 3, 4, and 5 thresholds, giving 160 test cases, each run with 20 independent seeds using N = 30 and T = 100. The exact Kapur optimum of every case is computed with the dynamic-programming solver of Section 3.5.
Two comparisons are performed. In the per-objective comparison, one component of the ESMA is replaced by the corresponding component of a published SMA variant while the other two components are kept unchanged, so that any difference can be attributed to that component alone. In the full-algorithm comparison, the ESMA is compared with the standard SMA and four published SMA variants, BWSMA (Li, T. et al., 2025), SMA-MLS (Bei et al., 2024), AGSMA (Deng & Liu, 2023), and QCMSMA (Duan et al., 2025). Because some variants evaluate more than one candidate per agent in each iteration, all algorithms are limited to the same maximum number of fitness evaluations, N × (T + 1) = 3,030, rather than the same number of iterations. Since the authors of these variants did not release their code, they were re-implemented from the equations published in each paper, and details not specified in the papers were filled in with documented assumptions.
Performance is measured by the hit rate (the percentage of runs that reach the exact optimum), the mean gap to the optimum, the mean number of fitness evaluations, PSNR, and SSIM. Algorithms are ranked using the Friedman mean rank, and the ESMA is compared with each alternative using the Wilcoxon signed-rank test over the 160 cases at a significance level of α = 0.05.
Computational Tools and Libraries
The complete software stack, including all libraries used for numerical computation, image processing, evaluation metrics, visualization, statistical testing, and the supplementary backend/frontend system, is listed in Table 3.2 (Section 3.3.2). NumPy performs all vectorized array operations central to both algorithms, including population matrix management and the fitness, weighting, and adaptive-control computations described in Section 3.2.1. OpenCV handles image loading, grayscale histogram extraction, and threshold application. scikit-image supplies the PSNR and SSIM evaluation functions. SciPy’s Wilcoxon signed-rank implementation supports the statistical testing described above. Matplotlib is used for all result visualization, including convergence curves and comparative charts.
Parameter Selection
The specific numeric values used for k, the oscillation bounds (a_min, a_max), the target success rate, and the patience P are hyperparameters of the ESMA, distinct from the structural design choices (equal-probability leader selection, sampled leader selection, Latin Hypercube initialization, ordered thresholds, and equal-fitness acceptance) justified above through literature precedent and in-text mathematical reasoning. Consistent with standard practice in the metaheuristic optimization literature, where comparable SMA variants such as AGSMA (Deng & Liu, 2023), EMSMA (Dong, Tang, & Cai, 2024), and QCMSMA (Duan et al., 2025) each report their own tuned constants without deriving them analytically, these values were determined empirically prior to the reported evaluation.
A development subset of 40 dental OPG images, drawn from the 300 images used for the comparative results reported in Chapter 4, was used for this tuning process. Each candidate configuration was evaluated across multiple random seeds (3 to 8 per configuration) on this development set, with the mean gap to the exact Kapur optimum (obtained via the dynamic-programming solver in Section 3.5) as the selection criterion, using N = 30 and T = 50 for all trials. This mirrors, at smaller scale, the same optimality-gap evaluation methodology used for the full comparative and ablation results in Chapter 4, ensuring the tuning criterion and the reported evaluation criterion are consistent with one another. Each objective was then compared with the designs used in existing SMA variants, and four components were selected through this comparison: equal-probability leader selection, the acceptance of equal-fitness moves, the success-rate control rule, and a single "kick" of the oscillation bound before early stopping. These components were selected on a separate set of standard test images from the scikit-image library, which was split into two halves: candidate components were tested on one half and retained only if they also improved results on the other half. Neither the BSDS500 images nor the DENTEX images were used in this selection. The configuration without these four components, which uses rank-based leader probabilities, strict-improvement acceptance, and a convergence-rate and population-diversity (CR/PD) feedback rule, is kept as a reference variant in Chapter 4 and is denoted ESMA-RC.



Table 3.3. ESMA Parameter Values and Basis for Selection
| Parameter | Value Selected | Basis for Selection |
| --- | --- | --- |
| k (number of leaders) | 5 | Leader-set size of Wang et al. (2023); sensitivity analysis over k (Chapter 4). |
| Leader selection: sampled vs. centroid | Sampled | Lower mean gap than centroid guidance on the development set. |
| Leader probabilities: equal vs. rank-based | Equal (1/k) | Significantly better than rank-based probabilities on the tuning images, confirmed on the held-out half. |
| Agent ordering: canonical (sorted) vs. unsorted | Canonical | Substantially lower mean gap than unsorted agents, the largest single effect observed during tuning. |
| Acceptance rule: ≥ vs. > | ≥ (equal-fitness moves) | Higher hit rate than strict improvement on both halves of the tuning images. |
| Control rule: success rate vs. CR/PD | Success | Higher hit rate than the CR/PD rule on both halves of the tuning images. |
| Target success rate | 0.2 | One-fifth success rule (Rechenberg, 1973). |
| a₀ (initial oscillation amplitude) | 1.0 | Default starting value of the oscillation bound; adjusted every iteration by the success-rate rule. |
| a_min, a_max (bounds of a(t)) | 0.05, 3.0 | a_max = 3.0 gave a higher hit rate than 1.0 on the tuning images; a_min retained. |
| patience (early-stopping window) | 20 iterations | With one kick, matched the accuracy of the full 100 iterations on the tuning images while using about 24% fewer fitness evaluations; P = 15 and P = 10 lowered accuracy. |
| kicks before stopping | 1 | One reset of a(t) to a_max before stopping; stopping without the kick lowered the hit rate on the tuning images. |
This tuning process also validated a design decision not adopted in the final ESMA: an optional z(t)-gated exploration channel, in which a small probability of random re-initialization is applied to non-leader agents, was tested but did not improve results at T = 50 over leaving it disabled. This is consistent with the interpretation that, for Kapur’s-entropy-based thresholding specifically, evaluation budget is better spent refining promising candidates than reserved for random restarts — and is reported here as a negative result ruled out during development, rather than omitted from the study.


### Figure 3.4 System Flowchart

3.5 Exact Kapur Optimum via Dynamic Programming
To evaluate how closely a given run of Standard SMA or ESMA approaches the true best possible answer, rather than only comparing the two algorithms against each other, this study computes the EXACT global maximum of Kapur’s entropy for each image independently, using dynamic programming rather than search. This provides a fixed, verifiable ground truth against which both algorithms’ outputs are graded -- serving the same role that a known optimum plays when benchmarking any optimization algorithm.
This is possible because Kapur’s entropy is additively separable: the total score of a given threshold configuration is simply the sum of the entropy contributed by each resulting intensity class independently, with no interaction term between classes. Consequently, the entropy of every possible class -- defined by every possible pair of boundary positions within the 256-level grayscale histogram -- can be precomputed once per image into a lookup table H, where H[lo, hi] gives the entropy of the class spanning intensity values lo to hi.
Finding the best way to place d thresholds is then equivalent to finding the best way to partition the histogram into d + 1 contiguous classes, which can be solved with the following recurrence: let g_j(t) denote the best attainable score using j thresholds, with the j-th threshold placed at position t. Then:
g₁(t) = H[0, t]
gⱼ(t) = maxₛ≤ₜ ( gⱼ₋₁(s) + H[s, t] ),  for j = 2, …, d
H* = maxₜ ( g_d(t) + H[t, L] )
where L = 256 is the number of intensity levels. Solving this recurrence for all t at each of the d stages, then tracing back the sequence of boundary choices that produced the final maximum H*, yields both the exact optimal entropy value and the exact optimal threshold vector, in O(d·L²) time -- a few milliseconds per image, since L = 256 is fixed and small.
This exact solver is used strictly as an EVALUATION REFERENCE. It is never called by Standard SMA or ESMA while either algorithm is searching for a solution; doing so would defeat the purpose of testing a metaheuristic search method, which must find a good answer without knowing it in advance. Instead, it is run once per image, after both algorithms have already produced their results, solely to compute two evaluation quantities reported throughout Chapter 4: the optimality gap (the difference between an algorithm’s achieved entropy and the true maximum H*) and the percentage of images on which an algorithm’s result exactly matches H*.















# Chapter FOUR
RESULTS AND DISCUSSION
This chapter presents the findings derived from the study conducted on multilevel thresholding segmentation of dental orthopantomogram (OPG) images. It outlines the differences in output between the standard Slime Mould Algorithm (SMA) and the proposed Enhanced Slime Mould Algorithm (ESMA), per the implementation specified in Section 3.5. Sections 4.1 and 4.2 use the same 300-image dental OPG sample (seed = 42) for direct comparability across metrics; Section 4.3 evaluates the algorithm on generic BSDS500 images, and Section 4.4 reports two supplementary diagnostic analyses.
4.1 Results of Thesis in General
Performance was evaluated using paired Wilcoxon signed-rank testing across five metrics, plus an exact Kapur's entropy optimum computed via dynamic programming (Section 3.5) as an independent evaluation reference. Both algorithms were run once per image with N = 30, T = 100, d = 4, and seed 42.
Table 4.1 Comparative Performance of Standard SMA and ESMA                                            (n = 300 dental OPG images)
| Metric | Standard SMA (M ± SD) | ESMA (M ± SD) | Mean Gain | % Images Better | p-value | Sig.? |
| --- | --- | --- | --- | --- | --- | --- |
| Kapur's Entropy | 19.2569 ± 0.2413 | 19.2600 ± 0.2411 | +0.0031 | 98.3% | < 0.001 | Yes |
| PSNR (dB) | 20.0031 ± 0.9185 | 20.0103 ± 0.9647 | +0.0072 | 48.7% | 0.769 | No |
| SSIM | 0.4959 ± 0.0324 | 0.4974 ± 0.0326 | +0.0015 | 56.0% | 0.004 | Yes |
| Runtime (ms) | 39.3 ± 6.5 | 34.8 ± 5.3 | −4.5 | 78.3% | < 0.001 | Yes |
| Iterations Used | 100.0 | 83.6 | −16.4 | 97.0% | < 0.001 | Yes |
ESMA achieved a higher Kapur's entropy than Standard SMA in 98.3% of the 300 tested images (p < 0.001), reaching the verified exact optimum on 95.3% of images compared to 1.3% for Standard SMA, while also completing significantly faster (34.8 ms vs. 39.3 ms, p < 0.001) with fewer iterations on average (83.6 vs. 100) through success-rate adaptive control with early stopping. PSNR did not differ significantly (20.01 vs. 20.00 dB, p = 0.769), and SSIM was slightly higher for ESMA (0.4974 vs. 0.4959, p = 0.004). Compared with the ESMA-RC variant (rank-based leader probabilities, strict acceptance, and CR/PD control; Table 4.5), the ESMA used more iterations (83.6 vs. 43.2) but reached the exact optimum on 95.3% of images instead of 81.7%.


### Figure 4.1 Standard SMA vs. ESMA Segmentation Output (Sample OPG Image)
The Original view shows the unmodified input OPG image. The Findings view shows the corresponding annotated output after threshold-based segmentation and region flagging, run under identical parameters (N = 30, T = 100, seed = 42) for both algorithms on the same sample image.
4.2 Results (Per Objective)
This section presents the results attributable to each of the three proposed ESMA objectives. Each configuration changes exactly one component of the full ESMA while all other components and parameters are kept unchanged, so that any difference in performance is attributable to that component. All configurations were run on the same 300 DENTEX panoramic radiographs used in Section 4.1, with 20 independent runs per image (seeds 0 to 19), giving 6,000 runs per configuration, with N = 30, T = 100, and d = 4. The hit rate is the percentage of runs that reached the exact Kapur optimum, the mean gap is the mean difference between the exact optimum and the entropy reached, and the columns "ESMA better / tie / worse" give the number of the 300 images in which the full ESMA's mean entropy over the 20 runs was higher, equal, or lower; the p-value is from the Wilcoxon signed-rank test.

4.2.1 Objective 1: Multi-Leader Guidance
This objective replaces Standard SMA's single-best-leader dependence with guidance from the top-k best-performing agents, each agent following one leader chosen with equal probability.
Pseudocode for Objective 1
| BEGIN RANK population; SELECT top-k leaders L ASSIGN equal probability w[j] = 1/k to each leader FOR EACH agent Xi: SAMPLE one leader L_selected with equal probability X[i](t+1) = L_selected + vb · (W · XA − XB) END |
| --- |

Table 4.2 Objective 1: Ablation of the Leader Mechanism
(n = 300 images × 20 runs)
| Configuration | Hit rate (%) | Mean gap | Mean iterations | ESMA better / tie / worse | p-value |
| --- | --- | --- | --- | --- | --- |
| Top-5 leaders, equal probability (ESMA) | 93.1 | 0.00004 | 83.6 | – | – |
| Top-5 leaders, rank-based probabilities | 92.0 | 0.00006 | 82.2 | 79 / 172 / 49 | < 0.001 |
| Single leader (k = 1) | 88.4 | 0.00008 | 79.6 | 129 / 146 / 25 | < 0.001 |
| Five leaders averaged into one point (centroid) | 88.4 | 0.00009 | 77.6 | 111 / 154 / 35 | < 0.001 |

Sampling one of the top five leaders with equal probability reached the exact optimum in 93.1% of runs, against 88.4% for a single leader and 88.4% for the five leaders averaged into one point, and it was significantly better than both (p < 0.001). Averaging the leaders gave no gain over a single leader because all agents were still drawn toward one point; the improvement therefore comes from letting different agents follow different leaders. Equal probabilities were also significantly better than rank-based probabilities (93.1% against 92.0%, p < 0.001), which still sent one third of the agents to the best leader.

4.2.2 Objective 2: Quasi-Uniform Initialization and Ordered Search
This objective replaces Standard SMA's random uniform initialization with Latin Hypercube Sampling and keeps the population spread during the search by ordering each agent's thresholds and accepting moves of equal fitness.

Pseudocode for Objective 2
| BEGIN FOR j = 1 TO d: GENERATE independent random permutation π_j of {1, ..., N} FOR i = 1 TO N, j = 1 TO d: X[i,j] = LB[j] + ((π_j[i]−1)/N + rand/N) × (UB[j] − LB[j]) SORT each agent's thresholds ascending AFTER EACH position update: SORT thresholds of X[i](t+1) ascending IF S(X[i](t+1)) ≥ S(X[i]): ACCEPT X[i](t+1) END |
| --- |

Table 4.3 Objective 2: Ablation of Initialization, Ordering, and Acceptance
(n = 300 images × 20 runs)
| Configuration | Hit rate (%) | Mean gap | Mean iterations | ESMA better / tie / worse | p-value |
| --- | --- | --- | --- | --- | --- |
| LHS + ordered thresholds + equal-fitness moves (ESMA) | 93.1 | 0.00004 | 83.6 | – | – |
| LHS + ordered thresholds, strict improvement | 89.7 | 0.00005 | 83.0 | 129 / 145 / 26 | < 0.001 |
| Random initialization, no ordering, strict improvement | 88.7 | 0.00007 | 83.1 | 146 / 117 / 37 | < 0.001 |
| LHS, no ordering, strict improvement | 88.3 | 0.00008 | 83.2 | 151 / 124 / 25 | < 0.001 |
| Random initialization + ordered thresholds + equal-fitness moves | 93.4 | 0.00004 | 83.3 | 51 / 182 / 67 | 0.249 |

The full population-handling strategy reached the exact optimum in 93.1% of runs. Without threshold ordering and with strict acceptance, the hit rate was 88.3–88.7%; ordering the thresholds raised it to 89.7%, and also accepting moves of equal fitness raised it to 93.1%, the largest single step. All three reduced configurations were significantly worse than the ESMA (p < 0.001). When Latin Hypercube Sampling was replaced by random initialization while ordering and equal-fitness moves were kept, the hit rate remained the same (93.4%, p = 0.249). The benefit of Objective 2 therefore comes from how positions are handled during the search, while Latin Hypercube Sampling guarantees a spread initial population without a measurable gain in final accuracy, the same pattern observed on the generic images in Section 4.3.

4.2.3 Objective 3: Success-Rate Adaptive Control
This objective replaces Standard SMA's fixed, iteration-based parameter schedule with a control rule that adjusts the oscillation bound a(t) from the share of agents whose moves were accepted, together with early stopping that gives the search one "kick" before it stops.
Pseudocode for Objective 3
| BEGIN ps(t) = (number of agents whose new position was accepted) / N a(t+1) = clamp( a(t) × exp((ps(t) − 0.2) / 0.8), a_min, a_max ) IF S(X*) unimproved for P consecutive iterations: IF kick unused: a(t+1) ← a_max; reset stall count; kick ← used ELSE: BREAK (early stopping) END |
| --- |

Table 4.4 Objective 3: Ablation of the Control Rule and Early Stopping
(n = 300 images × 20 runs)

| Configuration | Hit rate (%) | Mean gap | Mean iterations | ESMA better / tie / worse | p-value |
| --- | --- | --- | --- | --- | --- |
| Success rule + early stopping with kick (ESMA) | 93.1 | 0.00004 | 83.6 | – | – |
| Success rule, no early stopping (full T) | 94.0 | 0.00003 | 100.0 | 28 / 206 / 66 | 0.014 |
| Success rule, early stopping without kick | 89.0 | 0.00008 | 63.3 | 150 / 150 / 0 | < 0.001 |
| CR/PD rule + early stopping | 84.0 | 0.00010 | 43.9 | 215 / 67 / 18 | < 0.001 |
| Fixed a = 1, no early stopping (full T) | 93.1 | 0.00004 | 100.0 | 67 / 170 / 63 | 0.673 |
| Fixed a = 1 + early stopping with kick | 91.7 | 0.00005 | 69.8 | 91 / 152 / 57 | 0.009 |

Under the same early stopping, the success-rate rule was significantly more accurate than a fixed bound (93.1% against 91.7%, p = 0.009) and than the CR/PD rule (84.0%, p < 0.001). The kick was essential: stopping without it lowered the hit rate to 89.0% (p < 0.001). Compared with running all 100 iterations, early stopping with the kick used 16% fewer iterations (83.6 against 100) at the cost of 0.9 percentage points in hit rate (93.1% against 94.0%, p = 0.014), and it matched the accuracy of a fixed bound run for the full budget (p = 0.673). Objective 3 therefore provides the speed of the ESMA while keeping its accuracy close to that of a full run.

4.2.4 Overall Comparison and Sensitivity to k
Table 4.5 Standard SMA, ESMA-RC Variant, and ESMA
 (n = 300 images × 20 runs)
| Configuration | Hit rate (%) | Mean gap | Mean iterations | ESMA better / tie / worse | p-value |
| --- | --- | --- | --- | --- | --- |
| ESMA (all three objectives) | 93.1 | 0.00004 | 83.6 | – | – |
| ESMA-RC (rank-based leaders, strict acceptance, CR/PD control) | 82.8 | 0.00012 | 41.4 | 235 / 51 / 14 | < 0.001 |
| Standard SMA | 1.5 | 0.00460 | 100.0 | 300 / 0 / 0 | < 0.001 |
Over 6,000 runs, the ESMA reached the exact optimum in 93.1% of runs, compared with 82.8% for the ESMA-RC variant and 1.5% for the standard SMA, and it was better than the standard SMA on all 300 images.
Table 4.6 Sensitivity of the ESMA to the Number of Leaders k
 (n = 300 images × 20 runs)
| k | 1 | 2 | 3 | 4 | 5 | 7 | 10 | 15 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hit rate (%) | 88.4 | 90.6 | 91.3 | 92.2 | 93.1 | 94.0 | 95.2 | 95.6 |
| Mean iterations | 79.6 | 80.5 | 81.7 | 82.8 | 83.6 | 85.4 | 87.6 | 90.7 |

Every k greater than 1 was significantly better than a single leader (p < 0.001). The hit rate continued to rise slowly with more leaders, but so did the number of iterations, from 83.6 at k = 5 to 90.7 at k = 15. The value k = 5 was fixed before testing as a balance between accuracy and speed; larger leader sets are noted as future work.
Table 4.7 Contribution of Each Component
 (DENTEX, 300 images × 20 runs)
| Component | Effect on hit rate | Effect on iterations | Conclusion |
| --- | --- | --- | --- |
| Per-agent leader sampling (Obj. 1) | +4.7 points vs. single leader and vs. averaged leaders | +4.0 to +6.0 | Main source of the Objective 1 gain |
| Equal vs. rank-based probabilities (Obj. 1) | +1.1 points (p < 0.001) | +1.4 | Small but significant gain |
| Ordered thresholds (Obj. 2) | +1.4 points (strict acceptance in both) | −0.2 | Small gain |
| Equal-fitness moves (Obj. 2) | +3.4 points vs. strict improvement | +0.6 | Main source of the Objective 2 gain |
| LHS vs. random initialization (Obj. 2) | −0.3 points (p = 0.249) | about 0 | No measurable effect on final accuracy |
| Success rule vs. fixed a, same stopping (Obj. 3) | +1.4 points (p = 0.009) | +13.8 | More accurate control |
| Kick before stopping (Obj. 3) | +4.1 points vs. no kick | +20.3 | Essential for accuracy with early stopping |
| Early stopping with kick vs. full T (Obj. 3) | −0.9 points (p = 0.014) | −16.4 (−16%) | Main source of the speed gain |

Taken together, the ablation shows that the accuracy of the ESMA comes mainly from per-agent sampling among the top five leaders and the acceptance of equal-fitness moves, supported by the ordered threshold representation, while the success-rate rule with early stopping and one kick keeps the search shorter than the full budget with only a small loss of accuracy. Latin Hypercube initialization had no measurable effect on final accuracy in this setting.
4.3 Generalization to Generic Images and Comparison with Other SMA Variants
To evaluate the algorithm independently of the dental application, the ESMA was tested on 20 images from the test set of the BSDS500 dataset, each in its colour and grayscale versions, at d = 2, 3, 4, and 5 thresholds (160 test cases, 20 runs each), following the procedure described in Section 3.4.2. Tables 4.8 to 4.10 report the per-objective comparison, in which one component of the ESMA is replaced by the corresponding component of another SMA variant, and Tables 4.11 and 4.12 report the comparison of the complete algorithms. In all tables, the hit rate is the percentage of runs that reached the exact Kapur optimum, the columns "ESMA better / tie / worse" give the number of the 160 cases in which the ESMA's mean fitness was higher, equal, or lower, and the p-value is from the Wilcoxon signed-rank test. A lower Friedman rank indicates better performance.



4.3.1 Per-Objective Comparison
Table 4.8 Objective 1: Comparison of Leader Strategies
 (BSDS500, 160 cases)
| Leader strategy | Hit rate (%) | Mean gap | Friedman rank | ESMA better / tie / worse | p-value |
| --- | --- | --- | --- | --- | --- |
| ESMA: top-5, equal probability | 91.2 | 0.00108 | 3.34 | – | – |
| Top-5, rank-based probabilities | 90.3 | 0.00157 | 3.91 | 54 / 82 / 24 | 0.008 |
| SMA: single best | 86.7 | 0.00284 | 5.11 | 86 / 69 / 5 | < 0.001 |
| SMA-MLS: random from top 20%, best excluded | 90.6 | 0.00119 | 3.27 | 38 / 80 / 42 | 0.499 |
| BWSMA: random from top 3 | 89.3 | 0.00161 | 4.04 | 56 / 84 / 20 | < 0.001 |
| BWSMA / WLS: weighted average of top half | 85.9 | 0.00208 | 4.55 | 66 / 79 / 15 | < 0.001 |
| EOSMA: pool of 4 best and their average | 90.0 | 0.00142 | 3.78 | 46 / 86 / 28 | 0.043 |

Selecting one of the top five leaders with equal probability reached the exact optimum in 91.2% of runs, the highest hit rate and the smallest mean gap among all leader strategies. It was significantly better than rank-based selection, following the single best agent, the random top-3 selection of BWSMA, the weighted average of the top agents, and the leader pool of EOSMA. Against the top-20% selection of SMA-MLS, the two strategies were statistically equivalent (p = 0.499): the ESMA had the higher hit rate and smaller gap, while SMA-MLS had a slightly lower Friedman rank (3.27 against 3.34). The result shows that the benefit of Objective 1 comes from letting agents follow one of several good leaders rather than a single best agent or a single averaged point.
Table 4.9 Objective 2: Comparison of Population Handling Strategies
 (BSDS500, 160 cases)
| Strategy | Hit rate (%) | Mean gap | Friedman rank | ESMA better / tie / worse | p-value |
| --- | --- | --- | --- | --- | --- |
| ESMA: LHS + ordered thresholds + equal-fitness moves | 91.2 | 0.00108 | 3.60 | – | – |
| LHS + ordered thresholds, strict improvement only | 89.3 | 0.00112 | 4.26 | 59 / 86 / 15 | < 0.001 |
| SMA: random uniform | 88.0 | 0.00147 | 4.93 | 68 / 72 / 20 | < 0.001 |
| SMA-MLS: Logistic-Tent map | 88.6 | 0.00133 | 4.66 | 60 / 75 / 25 | 0.001 |
| iSMA: Logistic map | 88.7 | 0.00149 | 4.51 | 62 / 74 / 24 | 0.002 |
| HKTSMA: scrambled Halton | 88.2 | 0.00144 | 4.76 | 67 / 73 / 20 | < 0.001 |
| MDHSMA: chaotic bimodal mirrored LHS | 88.7 | 0.00120 | 4.86 | 68 / 70 / 22 | < 0.001 |
| QCMSMA: Bloch sphere (best of 3) | 89.0 | 0.00133 | 4.42 | 57 / 75 / 28 | 0.021 |

The population handling strategy of the ESMA reached the exact optimum in 91.2% of runs and had the best Friedman rank. It was significantly better than the version without equal-fitness moves and than the initialization strategies of all six compared SMA variants (p ≤ 0.021), indicating that keeping the search moving across equal-fitness positions adds to the coverage provided by the Latin hypercube at the start.
Table 4.10 Objective 3: Comparison of Parameter Control Strategies
 (BSDS500, 160 cases)
| Control strategy | Hit rate (%) | Mean FEs | Friedman rank | ESMA better / tie / worse | p-value |
| --- | --- | --- | --- | --- | --- |
| ESMA: success-rate control + early stopping with one kick | 91.2 | 2,313 | 2.79 | – | – |
| Fixed a (full budget) | 89.9 | 3,030 | 3.12 | 54 / 77 / 29 | 0.019 |
| SMA: arctanh schedule (full budget) | 88.3 | 3,030 | 3.34 | 56 / 73 / 31 | 0.053 |
| BWSMA: stagnant replacement | 87.5 | 3,317 | 3.60 | 71 / 67 / 22 | < 0.001 |
| MDHSMA: stagnation-triggered restart | 87.8 | 3,048 | 3.80 | 74 / 69 / 17 | < 0.001 |
| CR/PD feedback rule + early stopping | 84.3 | 1,271 | 4.35 | 84 / 63 / 13 | < 0.001 |
FEs = fitness evaluations; the maximum budget is N × (T + 1) = 3,030. The BWSMA and MDHSMA components use extra evaluations by design.
The success-rate control reached the exact optimum in 91.2% of runs and had the best Friedman rank among all control strategies, while using 24% fewer fitness evaluations than the strategies that ran the full budget (2,313 against 3,030). It was significantly better than a fixed step size, the stagnation-triggered restart of MDHSMA, the stagnant replacement of BWSMA, and the CR/PD feedback rule; against the arctanh schedule of the standard SMA it had more wins than losses (56 against 31) at the edge of significance (p = 0.053). An additional comparison of the ESMA's own stopping options showed that early stopping with one kick was statistically equivalent to running all 100 iterations (91.2% against 91.4%, p = 0.496) while saving 24% of the evaluations, whereas stopping without the kick lowered the hit rate to 89.3% (p < 0.001).
4.3.2 Full-Algorithm Comparison
Table 4.11 Comparison of ESMA with Other SMA Variants
 (BSDS500, 160 cases; maximum 3,030 fitness evaluations)
| Algorithm | Hit rate (%) | Mean gap | Mean FEs | Runtime (ms) | Friedman rank | ESMA better / tie / worse | p-value |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ESMA | 91.2 | 0.00108 | 2,313 | 14.7 | 1.50 | – | – |
| SMA-MLS (Bei et al., 2024) | 68.6 | 0.00225 | 3,015 | 68.9 | 2.33 | 99 / 47 / 14 | < 0.001 |
| BWSMA (Li, T. et al., 2025) | 74.4 | 0.00253 | 3,017 | 274.0 | 2.39 | 109 / 40 / 11 | < 0.001 |
| AGSMA (Deng & Liu, 2023) | 29.0 | 0.00462 | 3,018 | 73.3 | 3.90 | 148 / 4 / 8 | < 0.001 |
| Standard SMA (Li et al., 2020) | 15.5 | 0.00901 | 3,030 | 17.5 | 5.32 | 159 / 0 / 1 | < 0.001 |
| QCMSMA (Duan et al., 2025) | 14.8 | 0.00899 | 3,019 | 47.6 | 5.55 | 160 / 0 / 0 | < 0.001 |
FEs = fitness evaluations. Runtime is the mean time per run for one channel and one threshold level, measured on the same computer for all algorithms.


Table 4.12 Hit Rate (%) by Number of Thresholds
| Algorithm | d = 2 | d = 3 | d = 4 | d = 5 |
| --- | --- | --- | --- | --- |
| ESMA | 98.9 | 95.6 | 87.3 | 83.1 |
| BWSMA | 97.1 | 92.6 | 67.2 | 40.8 |
| SMA-MLS | 98.7 | 94.3 | 62.1 | 19.4 |
| AGSMA | 89.6 | 23.2 | 2.5 | 0.4 |
| Standard SMA | 44.8 | 13.5 | 2.7 | 1.1 |
| QCMSMA | 42.0 | 14.3 | 2.2 | 0.9 |

The ESMA reached the exact optimum in 91.2% of runs, compared with 74.4% for BWSMA and 68.6% for SMA-MLS, had the best Friedman rank (1.50), and was significantly better than every compared algorithm (p < 0.001). The same result held on the grayscale images alone (90.8%) and on the colour images alone (91.4%). The ESMA was also the fastest: it used 23% fewer fitness evaluations than the other algorithms (2,313 against about 3,017) and had the shortest runtime, 14.7 ms per run against 17.5 ms for the standard SMA and 47.6 to 274.0 ms for the other variants. At two and three thresholds, ESMA, BWSMA, and SMA-MLS performed similarly, but the difference grew with the number of thresholds: at d = 5, the ESMA reached the optimum in 83.1% of runs, against 40.8% for BWSMA and 19.4% for SMA-MLS. PSNR and SSIM differed by less than 0.04 dB and 0.002 among the algorithms, because thresholds near the Kapur optimum produce almost identical segmentations; the hit rate and the gap are therefore the more informative measures of optimization performance.
4.4 Supplementary Analysis: Diagnostic Utility Validation
As an exploratory extension beyond the primary segmentation objectives, this section examines whether the segmentation produced by the ESMA carries over to two downstream diagnostic tasks, using the DENTEX dataset and its dentist-verified annotations as ground truth. This analysis is separate from, and does not modify, the algorithmic results reported in Sections 4.1 to 4.3, and it is not part of the three objectives of the study.
4.4.1 Random Forest Classification of Segmented Regions
Threshold-derived features from tooth regions segmented by the Standard SMA and by the ESMA were used to train Random Forest classifiers against the DENTEX diagnosis labels for four diagnostic categories (Caries, Deep Caries, Periapical Lesion, and Impacted). For each tooth crop, both algorithms searched for two thresholds (d = 2) with a population of N = 20 and a maximum of T = 40 iterations, and nine features were derived from the result: the Kapur's entropy value, the two thresholds, and six shape descriptors of the darkest region. The classifiers (200 trees, balanced class weights) were evaluated by 5-fold stratified cross-validation on 3,529 annotated tooth crops. Table 4.13 reports the mean accuracy with its standard deviation across folds and the macro F1 score.
Table 4.13 DENTEX Classifier Performance by Segmentation Source
 (5-fold cross-validation, n = 3,529 tooth crops)
| Metric | Standard SMA-derived Features | ESMA-derived Features |
| --- | --- | --- |
| Accuracy | 65.20% ± 1.86% | 65.85% ± 2.63% |
| Macro F1 | 0.4557 | 0.4673 |

ESMA-derived features gave a slightly higher accuracy (65.85% against 65.20%) and macro F1 (0.4673 against 0.4557) than Standard SMA-derived features. The difference in accuracy is smaller than the fold-to-fold standard deviation of either configuration, so the two are best regarded as comparable on this task; the result indicates that the ESMA segmentation does not degrade downstream classification, but it does not establish a clear advantage. These classifiers were trained with images preprocessed by the ESMA-RC variant.
4.4.2 YOLO-Based Per-Tooth Detection
A YOLOv8n object detector provides per-tooth localization of the four diagnostic categories in the system. Two trained detectors are deployed, one loaded when the Standard SMA is selected and one loaded when the ESMA is selected; each was trained for 40 epochs at an image size of 640 pixels on a CPU. Detection performance is reported as mAP50, the mean average precision at an intersection-over-union threshold of 0.50. Table 4.14 reports the performance of each detector on its own validation set. The two detectors were trained and validated on different image sets, so the table describes each detector separately and is not a controlled comparison between Standard SMA and ESMA preprocessing.

Table 4.14 YOLO Detection Performance of the Two Deployed Detectors
| Detector | mAP50 | Basis of the figure |
| --- | --- | --- |
| Detector used with Standard SMA | 0.479 | Validation set of 125 images (649 annotated teeth) |
| Detector used with ESMA | 0.461 | Validation result at the best training epoch (epoch 25) |

For the detector used with the Standard SMA, the per-class AP50 values were 0.938 for Impacted, 0.426 for Deep Caries, 0.354 for Caries, and 0.199 for Periapical Lesion. Detection was therefore reliable only for impacted teeth and weak for the least represented classes, which is the same class-imbalance limitation observed for the Random Forest classifier. Per-class values are not available for the detector used with the ESMA. Because the two detectors do not share a validation set, and because the detection datasets were prepared with the ESMA-RC variant, this study draws no conclusion on whether ESMA preprocessing improves or degrades detection relative to Standard SMA preprocessing; a controlled comparison on a common split is identified as future work in Chapter 5. In the system, the ESMA detector is run on images preprocessed with the same ESMA settings used to prepare its training data. Both detectors are exploratory components of the system and are not validated diagnostic tools.





# Chapter FIVE
CONCLUSION AND RECOMMENDATION
Conclusion:
This study successfully achieved its objective of enhancing the Slime Mould Algorithm (SMA) for multilevel thresholding segmentation of dental orthopantomogram images by addressing three structural limitations of the standard algorithm identified in Chapter 1: single-leader weight dependence, random uniform initialization, and fixed parameter scheduling.

ESMA achieved a higher Kapur’s entropy than Standard SMA in 98.3% of 300 tested images (p < 0.001) and reached the verified exact optimum on 95.3% of images compared to 1.3% for Standard SMA. It also completed significantly faster than Standard SMA (34.8 ms vs. 39.3 ms, p < 0.001), because the success-rate adaptive control with early stopping ended the search after 83.6 iterations on average instead of the full 100. On 20 generic BSDS500 images in colour and grayscale, the ESMA reached the exact optimum in 91.2% of runs and ranked first among six SMA algorithms, ahead of BWSMA (74.4%) and SMA-MLS (68.6%), while being the fastest of them, which shows that the improvement is not limited to dental images.

The component ablation (300 images, 20 runs per image) identified which parts of each objective produced these gains. For Objective 1, letting each agent follow one of the top five leaders with equal probability raised the proportion of runs reaching the exact optimum from 88.4% with a single leader, or with the five leaders averaged into one point, to 93.1%. For Objective 2, ordering the thresholds of every agent and accepting moves of equal fitness raised the hit rate by about four to five percentage points, while Latin Hypercube initialization by itself made no measurable difference to final accuracy. For Objective 3, the success-rate rule was more accurate than a fixed bound under the same stopping rule, and early stopping with one kick used 16% fewer iterations than a full run at a cost of 0.9 percentage points in hit rate; without the kick, the hit rate fell to 89.0%. The same pattern was observed on the generic BSDS500 images, where each objective was also compared with the corresponding components of published SMA variants.
On the supplementary DENTEX classification task, ESMA-derived features gave a slightly higher accuracy and macro F1 than Standard SMA-derived features (65.85% against 65.20%), but the difference is smaller than the variation between folds, so the two are regarded as comparable. The supplementary YOLO detectors reached an mAP50 of about 0.46 to 0.48 and were reliable only for impacted teeth; because they were not trained and validated on a common split, no conclusion is drawn on the effect of ESMA preprocessing on detection. Segmentation-level improvement therefore cannot be assumed to carry over to downstream applications, and this remains an open limitation of the study.

Recommendation:
Future researchers are encouraged to conduct a controlled comparison of object detectors trained on raw, Standard SMA-preprocessed, and ESMA-preprocessed images using a common training and validation split, to determine whether the segmentation-level improvement of the ESMA carries over to detection.
Researchers working with metaheuristic algorithms in future capstone or thesis projects are encouraged to incorporate automated unit testing and, where feasible, an independent verification reference such as the exact-optimum solver used in this study, to strengthen confidence in reported algorithmic behavior.
Future studies may also expand the training dataset to address class imbalance, particularly for Periapical Lesion and Deep Caries, and may extend the comparative benchmarking conducted in this study, which covered the standard SMA and four published SMA variants, to metaheuristic algorithms outside the SMA family.
Future studies may also evaluate the ESMA at higher numbers of thresholds and on other search problems, where Latin Hypercube initialization, which showed no measurable effect in this study, may contribute more than it did here. They may also examine larger leader sets, since the hit rate continued to rise slowly beyond k = 5 at the cost of more iterations, and may tune the early-stopping patience to balance accuracy against computation.

















# REFERENCES
Abdel-Basset, M., Chang, V., & Mohamed, R. (2020). HSMA_WOA: A hybrid novel slime mould algorithm with whale optimization algorithm for tackling the image segmentation problem of chest X-ray images. Applied Soft Computing, 95, 106642. https://doi.org/10.1016/j.asoc.2020.106642
Abualigah, L., Almotairi, K. H., & Abd Elaziz, M. (2023). Multilevel thresholding image segmentation using meta-heuristic optimization algorithms: Comparative analysis, open challenges and new trends. Applied Intelligence, 53(10), 11654–11704. https://doi.org/10.1007/s10489-022-04064-4
Agushaka, J. O., & Ezugwu, A. E. (2022). Initialisation approaches for population-based metaheuristic algorithms: A comprehensive review. Applied Sciences, 12(2), 896. https://doi.org/10.3390/app12020896
Arbeláez, P., Maire, M., Fowlkes, C., & Malik, J. (2011). Contour detection and hierarchical image segmentation. IEEE Transactions on Pattern Analysis and Machine Intelligence, 33(5), 898–916. https://doi.org/10.1109/TPAMI.2010.161
Bei, J., Wang, J., Song, H., & Liu, H. (2024). Slime mould algorithm with mechanism of leadership and self-phagocytosis for multilevel thresholding of color image. Applied Soft Computing, 163, 111836. https://doi.org/10.1016/j.asoc.2024.111836
Boztuna, M., Firincioglulari, M., Akkaya, N., & Orhan, K. (2024). Segmentation of periapical lesions with automatic deep learning on panoramic radiographs: An artificial intelligence study. BMC Oral Health, 24, 1332. https://doi.org/10.1186/s12903-024-05126-4
Çelik, B., Savaştaer, E. F., Kaya, H. I., & Çelik, M. E. (2023). The role of deep learning for periapical lesion detection on panoramic radiographs. Dentomaxillofacial Radiology, 52(8), 20230118. https://doi.org/10.1259/dmfr.20230118
Chen, H., Li, X., Li, S., Zhao, Y., & Dong, J. (2022). Improved slime mould algorithm hybridizing chaotic maps and differential evolution strategy for global optimization. IEEE Access, 10, 66811–66830. https://doi.org/10.1109/ACCESS.2022.3183627
Chen, X., Huang, H., Heidari, A. A., Sun, C., Lv, Y., Gui, W., Liang, G., Gu, Z., Chen, H., Li, C., & Chen, P. (2022). An efficient multilevel thresholding image segmentation method based on the slime mould algorithm with bee foraging mechanism: A real case with lupus nephritis images. Computers in Biology and Medicine, 142, 105179. https://doi.org/10.1016/j.compbiomed.2021.105179
Conteh, I. M., & Du, Q. (2025). Enhanced slime mould algorithm with chaotic and orthogonal optimization-based learning for improved severity prediction accuracy in malaria patient outcomes. Computers in Biology and Medicine, 192, 110302. https://doi.org/10.1016/j.compbiomed.2025.110302
Deng, L., & Liu, S. (2023). An enhanced slime mould algorithm based on adaptive grouping technique for global optimization. Expert Systems with Applications, 222, 119877. https://doi.org/10.1016/j.eswa.2023.119877
Department of Health. (2018). National survey on oral health in the Philippines 2018: Final report. Department of Health – Disease Prevention and Control Bureau.
Dong, Y., Tang, R., & Cai, X. (2024). Enhanced multi-strategy slime mould algorithm for global optimization problems. Biomimetics, 9(8), 500. https://doi.org/10.3390/biomimetics9080500
Duan, Z., Qian, X., & Song, W. (2025). Multi-strategy enhanced slime mould algorithm for optimization problems. IEEE Access, 13, 7850–7871. https://doi.org/10.1109/ACCESS.2025.3527509
European Commission. (2012). Radiation protection No 172: Cone beam CT for dental and maxillofacial radiology: Evidence-based guidelines. Directorate-General for Energy.
Gupta, S., & Deep, K. (2019). A novel random walk grey wolf optimizer. Swarm and Evolutionary Computation, 44, 101–112. https://doi.org/10.1016/j.swevo.2018.01.001
Han, C., Zhang, T., Han, H., Dai, W., & Wu, W. (2026). An improved red-billed blue magpie optimization for function optimization and engineering problems. Biomimetics, 11(1), 27. https://doi.org/10.3390/biomimetics11010027
Hosny, K. M., Khalid, A. M., Hamza, H. M., & Mirjalili, S. (2022). Multilevel segmentation of 2D and volumetric medical images using hybrid Coronavirus Optimization Algorithm. Computers in Biology and Medicine, 150, 106003. https://doi.org/10.1016/j.compbiomed.2022.106003
Hussain, K., Mohd Salleh, M. N., Cheng, S., & Shi, Y. (2019). On the exploration and exploitation in popular swarm-based metaheuristic algorithms. Neural Computing and Applications, 31(11), 7665–7683. https://doi.org/10.1007/s00521-018-3592-0
Jiang, Y., Zhang, D., Zhu, W., & Wang, L. (2023). Multi-level thresholding image segmentation based on improved slime mould algorithm and symmetric cross-entropy. Entropy, 25(1), 178. https://doi.org/10.3390/e25010178
Kang, H., Bei, F., Shen, Y., Sun, X., & Chen, Q. (2021). A diversity model based on dimension entropy and its application to swarm intelligence algorithm. Entropy, 23(4), 397. https://doi.org/10.3390/e23040397
Kanuri, N., Abdelkarim, A. Z., & Rathore, S. A. (2022). Trainable WEKA (Waikato Environment for Knowledge Analysis) segmentation tool: Machine-learning-enabled segmentation on features of panoramic radiographs. Cureus, 14(1), e21777. https://doi.org/10.7759/cureus.21777
Kapur, J. N., Sahoo, P. K., & Wong, A. K. C. (1985). A new method for gray-level picture thresholding using the entropy of the histogram. Computer Vision, Graphics, and Image Processing, 29(3), 273–285. https://doi.org/10.1016/0734-189X(85)90125-2
Kaveh, A., Biabani Hamedani, K., & Kamalinejad, M. (2022). Improved slime mould algorithm with elitist strategy and its application to structural optimization with natural frequency constraints. Computers & Structures, 264, 106760. https://doi.org/10.1016/j.compstruc.2022.106760
Kazimipour, B., Li, X., & Qin, A. K. (2014). A review of population initialization techniques for evolutionary algorithms. In 2014 IEEE Congress on Evolutionary Computation (CEC) (pp. 2585–2592). IEEE. https://doi.org/10.1109/CEC.2014.6900618
Lai, X., Dai, M., Luo, Y., & Song, X. (2026). A symmetry-guided multi-strategy differential hybrid slime mold algorithm for sustainable microgrid dispatch under refined battery degradation models. Symmetry, 18(4), 692. https://doi.org/10.3390/sym18040692
Li, Q., Bai, Y., & Gao, W. (2021). Improved initialization method for metaheuristic algorithms: A novel search space view. IEEE Access, 9, 121366–121384. https://doi.org/10.1109/ACCESS.2021.3073480
Li, S., Chen, H., Wang, M., Heidari, A. A., & Mirjalili, S. (2020). Slime mould algorithm: A new method for stochastic optimization. Future Generation Computer Systems, 111, 300–323. https://doi.org/10.1016/j.future.2020.03.055
Li, T., Meng, H., Wang, D., Fu, B., Shao, Y., & Liu, Z. (2025). An enhanced slime mould algorithm based on best–worst management for numerical optimization problems. Biomimetics, 10(8), 504. https://doi.org/10.3390/biomimetics10080504
Li, X., Lin, Z., Lv, H., Yu, L., Heidari, A. A., Zhang, Y., Chen, H., & Liang, G. (2023). Advanced slime mould algorithm incorporating differential evolution and Powell mechanism for engineering design. iScience, 26(10), 107736. https://doi.org/10.1016/j.isci.2023.107736
Li, Y., Wang, X., Yuan, Q., & Shen, N. (2024). HKTSMA: An improved slime mould algorithm based on multiple adaptive strategies for engineering optimization problems. KSCE Journal of Civil Engineering, 28(10), 4436–4456. https://doi.org/10.1007/s12205-024-1922-6
Liang, J. J., Qin, A. K., Suganthan, P. N., & Baskar, S. (2006). Comprehensive learning particle swarm optimizer for global optimization of multimodal functions. IEEE Transactions on Evolutionary Computation, 10(3), 281–295. https://doi.org/10.1109/TEVC.2005.857610
Lin, S., Jia, H., Abualigah, L., & Altalhi, M. (2021). Enhanced slime mould algorithm for multilevel thresholding image segmentation using entropy measures. Entropy, 23(12), 1700. https://doi.org/10.3390/e23121700
Lu, H., Liu, Y., Cheng, S., & Shi, Y. (2020). Adaptive online data-driven closed-loop parameter control strategy for swarm intelligence algorithm. Information Sciences, 536, 25–52. https://doi.org/10.1016/j.ins.2020.05.016
Ma, J., & Hu, J. (2024). An improved particle swarm optimization for multilevel thresholding medical image segmentation. PLOS ONE, 19(12), e0306283. https://doi.org/10.1371/journal.pone.0306283
Mao, Y.-C., Chen, T.-Y., Chou, H.-S., Lin, S.-Y., Liu, S.-Y., Chen, Y.-A., Liu, Y.-L., Chen, C.-A., Huang, Y.-C., Chen, S.-L., Li, C.-W., Abu, P. A. R., & Chiang, W.-Y. (2021). Caries and restoration detection using bitewing film based on transfer learning with CNNs. Sensors, 21(13), 4613. https://doi.org/10.3390/s21134613
Mao, Y.-C., Lin, Y.-J., Hu, J.-P., Liu, Z.-Y., Chen, S.-L., Chen, C.-A., Chen, T.-Y., Li, K.-C., Wang, L.-H., Tu, W.-C., & Abu, P. A. R. (2025). Automated caries detection under dental restorations and braces using deep learning. Bioengineering, 12(5), 533. https://doi.org/10.3390/bioengineering12050533
Mirjalili, S., & Lewis, A. (2016). The whale optimization algorithm. Advances in Engineering Software, 95, 51–67. https://doi.org/10.1016/j.advengsoft.2016.01.008
Mirjalili, S., Mirjalili, S. M., & Lewis, A. (2014). Grey wolf optimizer. Advances in Engineering Software, 69, 46–61. https://doi.org/10.1016/j.advengsoft.2013.12.007
Oliveros-Villarico, M., Pungchanchaikul, P., Watthanasaen, S., Chaichit, R., & Pitiphat, W. (2024). Prevalence and risk indicators of early childhood caries among toddlers in Caloocan City, Philippines: A cross-sectional study. BMC Oral Health, 24, 642. https://doi.org/10.1186/s12903-024-04407-2
Rechenberg, I. (1973). Evolutionsstrategie: Optimierung technischer Systeme nach Prinzipien der biologischen Evolution. Frommann-Holzboog.
Ren, L., Heidari, A. A., Cai, Z., Shao, Q., Liang, G., Chen, H.-L., & Pan, Z. (2022). Gaussian kernel probability-driven slime mould algorithm with new movement mechanism for multi-level image segmentation. Measurement, 192, 110884. https://doi.org/10.1016/j.measurement.2022.110884
Tanabe, R., & Fukunaga, A. (2013). Success-history based parameter adaptation for differential evolution. In 2013 IEEE Congress on Evolutionary Computation (pp. 71–78). IEEE. https://doi.org/10.1109/CEC.2013.6557555
Tang, A.-D., Tang, S.-Q., Han, T., Zhou, H., & Xie, L. (2021). A modified slime mould algorithm for global optimization. Computational Intelligence and Neuroscience, 2021, 2298215. https://doi.org/10.1155/2021/2298215
Wang, X., Wu, B., Xuan, Y., Liang, Y., & Yang, H. (2023). Weighted-leader search: A new choice in metaheuristic and its application in real-world large-scale optimization. Advances in Engineering Software, 176, 103405. https://doi.org/10.1016/j.advengsoft.2022.103405
Wang, Z., Zhao, D., Heidari, A. A., Chen, Y., Chen, H., & Liang, G. (2024). Improved Latin hypercube sampling initialization-based whale optimization algorithm for COVID-19 X-ray multi-threshold image segmentation. Scientific Reports, 14, 13239. https://doi.org/10.1038/s41598-024-63739-9
Wei, Y., Othman, Z., Daud, K. M., Luo, Q., & Zhou, Y. (2024). Advances in slime mould algorithm: A comprehensive survey. Biomimetics, 9(1), 31. https://doi.org/10.3390/biomimetics9010031
Xiong, W., Zhu, D., Li, R., Yao, Y., Zhou, C., & Cheng, S. (2024). An effective method for global optimization – Improved slime mould algorithm combine multiple strategies. Egyptian Informatics Journal, 25, 100442. https://doi.org/10.1016/j.eij.2024.100442
Yang, X.-S. (2021). Nature-inspired optimization algorithms (2nd ed.). Elsevier.
Yin, S., Luo, Q., & Zhou, Y. (2022). EOSMA: An equilibrium optimizer slime mould algorithm for engineering design problems. Arabian Journal for Science and Engineering, 47, 10115–10146. https://doi.org/10.1007/s13369-021-06513-7
Zhang, J., & Sanderson, A. C. (2009). JADE: Adaptive differential evolution with optional external archive. IEEE Transactions on Evolutionary Computation, 13(5), 945–958. https://doi.org/10.1109/TEVC.2009.2014613
Zhang, X., Liu, Q., & Bai, X. (2023). Improved slime mould algorithm based on hybrid strategy optimization of Cauchy mutation and simulated annealing. PLOS ONE, 18(1), e0280512. https://doi.org/10.1371/journal.pone.0280512

