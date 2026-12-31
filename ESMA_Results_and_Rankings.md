
# ESMA: All Results and Rankings

Final manuscript (SMA_20), Chapter 4. DENTEX tables are ranked by hit rate; BSDS500 tables are ranked by Friedman mean rank (lower = better). Green rows are the ESMA.

## 1. Where the ESMA ranks

|Comparison|Data|Ranked by|ESMA position|Note|
|---|---|---|---|---|
|ESMA vs. Standard SMA (Table 4.1)|DENTEX, 300 images|Kapur, SSIM, runtime|**1st of 2**|Better Kapur on 98.3% of images; optimum 95.3% vs. 1.3%|
|Obj. 1 ablation (Table 4.2)|DENTEX, 300 × 20|Hit rate|**1st of 4**|Significantly better than all (p < 0.001)|
|Obj. 2 ablation (Table 4.3)|DENTEX, 300 × 20|Hit rate|**2nd of 5 (tie)**|Random init + ordering + ≥ was 93.4% vs. 93.1%, not significant (p = 0.249); shows LHS alone adds no accuracy|
|Obj. 3 ablation (Table 4.4)|DENTEX, 300 × 20|Hit rate|**2nd of 6**|Only the no-early-stopping run is higher (94.0%), but it uses all 100 iterations; best among all early-stopping options|
|Overall (Table 4.5)|DENTEX, 300 × 20|Hit rate|**1st of 3**|93.1% vs. 82.8% (ESMA-RC) and 1.5% (SMA)|
|Obj. 1 vs. variants (Table 4.8)|BSDS500, 160 cases|Friedman|**2nd of 7 (tie)**|SMA-MLS 3.27 vs. 3.34, p = 0.499; ESMA has the highest hit rate|
|Obj. 2 vs. variants (Table 4.9)|BSDS500, 160 cases|Friedman|**1st of 8**|Significantly better than all|
|Obj. 3 vs. variants (Table 4.10)|BSDS500, 160 cases|Friedman|**1st of 6**|Fewest FEs of the accurate strategies|
|Full algorithm (Table 4.11)|BSDS500, 160 cases|Friedman|**1st of 6**|Significantly better than all (p < 0.001); fastest|
|By number of thresholds (Table 4.12)|BSDS500|Hit rate|**1st at d = 2, 3, 4, 5**|Lead grows with d: 83.1% vs. 40.8% at d = 5|
|Per image (Section 5)|BSDS500, 20 images|Hit rate|**1st on all 20 images**|Highest hit rate on every BSDS500 image|

## 2. Comparative results (Section 4.1)

### Table 4.1 Comparative Performance of Standard SMA and ESMA

_n = 300 dental OPG images, one run each (seed 42), N = 30, T = 100, d = 4_

|Metric|Standard SMA (M ± SD)|ESMA (M ± SD)|Mean gain|% images ESMA better|p-value|
|---|---|---|---|---|---|
|Kapur’s entropy|19.2569 ± 0.2413|19.2600 ± 0.2411|+0.0031|98.3%|< 0.001|
|PSNR (dB)|20.0031 ± 0.9185|20.0103 ± 0.9647|+0.0072|48.7%|0.769|
|SSIM|0.4959 ± 0.0324|0.4974 ± 0.0326|+0.0015|56.0%|0.004|
|Runtime (ms)|39.3 ± 6.5|34.8 ± 5.3|−4.5|78.3%|< 0.001|
|Iterations used|100.0|83.6|−16.4|97.0%|< 0.001|

Exact Kapur optimum reached: ESMA 95.3% of images, Standard SMA 1.3%. PSNR is not significant because thresholds near the optimum give almost identical segmentations.

## 3. Per-objective ablation on DENTEX (Section 4.2)

300 images × 20 runs (6,000 runs per configuration), N = 30, T = 100, d = 4. Each row changes one component of the ESMA.

### Table 4.2 Objective 1: Ablation of the Leader Mechanism

|Rank|Configuration|Hit rate (%)|Mean gap|Mean iterations|ESMA better / tie / worse|p-value|
|---|---|---|---|---|---|---|
|**1**|**ESMA: top-5 leaders, equal probability**|**93.1**|**0.00004**|**83.6**|**–**|**–**|
|2|Top-5 leaders, rank-based probabilities|92.0|0.00006|82.2|79 / 172 / 49|< 0.001|
|3 (tie)|Single leader (k = 1)|88.4|0.00008|79.6|129 / 146 / 25|< 0.001|
|3 (tie)|Five leaders averaged into one point (centroid)|88.4|0.00009|77.6|111 / 154 / 35|< 0.001|

### Table 4.3 Objective 2: Ablation of Initialization, Ordering, and Acceptance

|Rank|Configuration|Hit rate (%)|Mean gap|Mean iterations|ESMA better / tie / worse|p-value|
|---|---|---|---|---|---|---|
|**2**|**ESMA: LHS + ordered thresholds + equal-fitness moves**|**93.1**|**0.00004**|**83.6**|**–**|**–**|
|3|LHS + ordered thresholds, strict improvement|89.7|0.00005|83.0|129 / 145 / 26|< 0.001|
|4|Random initialization, no ordering, strict improvement|88.7|0.00007|83.1|146 / 117 / 37|< 0.001|
|5|LHS, no ordering, strict improvement|88.3|0.00008|83.2|151 / 124 / 25|< 0.001|
|1|Random initialization + ordered thresholds + equal-fitness moves|93.4|0.00004|83.3|51 / 182 / 67|0.249|

The top two are statistically tied (p = 0.249): ordering and equal-fitness moves give the gain; LHS alone has no measurable effect on final accuracy.

### Table 4.4 Objective 3: Ablation of the Control Rule and Early Stopping

|Rank|Configuration|Hit rate (%)|Mean gap|Mean iterations|ESMA better / tie / worse|p-value|
|---|---|---|---|---|---|---|
|**2 (tie)**|**ESMA: success rule + early stopping with kick**|**93.1**|**0.00004**|**83.6**|**–**|**–**|
|1|Success rule, no early stopping (full T)|94.0|0.00003|100.0|28 / 206 / 66|0.014|
|5|Success rule, early stopping without kick|89.0|0.00008|63.3|150 / 150 / 0|< 0.001|
|6|CR/PD rule + early stopping|84.0|0.00010|43.9|215 / 67 / 18|< 0.001|
|2 (tie)|Fixed a = 1, no early stopping (full T)|93.1|0.00004|100.0|67 / 170 / 63|0.673|
|4|Fixed a = 1 + early stopping with kick|91.7|0.00005|69.8|91 / 152 / 57|0.009|

Among configurations with early stopping, the ESMA is first. The full-T run is 0.9 points higher but uses 16% more iterations.

## 4. Overall comparison and sensitivity on DENTEX (Section 4.2.4)

### Table 4.5 Standard SMA, ESMA-RC Variant, and ESMA

_n = 300 images × 20 runs_

|Rank|Configuration|Hit rate (%)|Mean gap|Mean iterations|ESMA better / tie / worse|p-value|
|---|---|---|---|---|---|---|
|**1**|**ESMA (all three objectives)**|**93.1**|**0.00004**|**83.6**|**–**|**–**|
|2|ESMA-RC (rank-based leaders, strict acceptance, CR/PD control)|82.8|0.00012|41.4|235 / 51 / 14|< 0.001|
|3|Standard SMA|1.5|0.00460|100.0|300 / 0 / 0|< 0.001|

### Table 4.6 Sensitivity of the ESMA to the Number of Leaders k

_n = 300 images × 20 runs; k = 5 is the ESMA setting_

|k|1|2|3|4|5|7|10|15|
|---|---|---|---|---|---|---|---|---|
|Hit rate (%)|88.4|90.6|91.3|92.2|**93.1**|94.0|95.2|95.6|
|Mean iterations|79.6|80.5|81.7|82.8|**83.6**|85.4|87.6|90.7|

### Table 4.7 Contribution of Each Component

_DENTEX, 300 images × 20 runs_

|Component|Effect on hit rate|Effect on iterations|Conclusion|
|---|---|---|---|
|Per-agent leader sampling (Obj. 1)|+4.7 points vs. single leader and averaged leaders|+4.0 to +6.0|Main source of the Objective 1 gain|
|Equal vs. rank-based probabilities (Obj. 1)|+1.1 points (p < 0.001)|+1.4|Small but significant gain|
|Ordered thresholds (Obj. 2)|+1.4 points (strict acceptance in both)|−0.2|Small gain|
|Equal-fitness moves (Obj. 2)|+3.4 points vs. strict improvement|+0.6|Main source of the Objective 2 gain|
|LHS vs. random initialization (Obj. 2)|−0.3 points (p = 0.249)|about 0|No measurable effect on final accuracy|
|Success rule vs. fixed a, same stopping (Obj. 3)|+1.4 points (p = 0.009)|+13.8|More accurate control|
|Kick before stopping (Obj. 3)|+4.1 points vs. no kick|+20.3|Essential for accuracy with early stopping|
|Early stopping with kick vs. full T (Obj. 3)|−0.9 points (p = 0.014)|−16.4 (−16%)|Main source of the speed gain|

## 5. Generic dataset: BSDS500 (Section 3.4.2 and 4.3)

To test the algorithm itself, apart from the dental application, the study uses the Berkeley Segmentation Dataset 500 (BSDS500) (Arbeláez et al., 2011), a public benchmark of 500 natural colour photographs widely used to evaluate image segmentation methods. Natural images have very different histograms from OPG images, so good results here show that the improvement comes from the algorithm and not from the dental images. BSDS500 was never used for tuning.

### Dataset setup

|Item|Setting|
|---|---|
|Images|First 20 images of the BSDS500 test set, in file-name order, 481 × 321 pixels|
|Versions|Each image in colour (JPG) and in grayscale (PNG), so both types carry equal weight|
|Colour handling|R, G, and B channels thresholded separately (Bei et al., 2024); the three channels are averaged into one case|
|Threshold levels|d = 2, 3, 4, and 5|
|Test cases|20 images × 2 versions × 4 levels = 160 cases|
|Runs|20 independent seeds per case, N = 30, T = 100|
|Budget|Same maximum of N × (T + 1) = 3,030 fitness evaluations for every algorithm|
|Reference|Exact Kapur optimum of every case computed by dynamic programming (Section 3.5); hit = within 10⁻⁶|
|Statistics|Friedman mean rank over the 160 cases; Wilcoxon signed-rank test, ESMA vs. each alternative, α = 0.05|

### The 20 BSDS500 test images (colour and grayscale versions)

_Figure in the PDF: a thumbnail grid of the 20 images (colour and grayscale), labelled 1. 10081 to 20. 112056, in the same order as the per-image table below. It is not reproduced here._

### Hit rate (%) per image, full-algorithm comparison

Each value averages the colour and grayscale versions, all four threshold levels, and 20 runs. Rank 1 on every image: ESMA.

|#|Image|ESMA|SMA-MLS|BWSMA|AGSMA|Standard SMA|QCMSMA|
|---|---|---|---|---|---|---|---|
|1|10081|81.9|60.6|59.2|30.4|19.6|16.7|
|2|100007|93.8|68.8|72.7|27.1|16.2|15.0|
|3|100039|98.5|72.7|82.3|29.0|14.8|17.1|
|4|100099|93.3|67.3|72.1|30.4|21.2|19.4|
|5|101027|91.7|71.7|74.8|29.4|11.2|12.5|
|6|103006|97.1|72.5|83.1|28.3|8.3|10.0|
|7|103029|91.7|69.4|75.4|29.4|15.4|16.0|
|8|104010|92.1|66.7|67.5|26.5|13.8|10.6|
|9|104055|98.5|74.6|83.8|32.7|18.5|23.3|
|10|105027|92.7|67.5|71.7|29.4|17.5|17.9|
|11|106005|93.8|69.8|79.6|29.0|18.3|14.4|
|12|106047|96.0|74.6|81.2|28.8|11.5|9.8|
|13|107014|86.5|62.9|66.2|24.0|14.6|14.2|
|14|107045|90.0|69.0|71.0|27.5|19.2|16.2|
|15|107072|87.3|67.5|71.9|27.7|10.2|14.2|
|16|108004|87.3|64.6|73.8|30.2|15.0|15.6|
|17|108036|94.2|69.2|73.1|29.0|11.5|12.5|
|18|108069|81.5|67.5|68.1|26.5|11.5|13.5|
|19|109055|86.2|65.6|77.5|29.6|10.4|9.6|
|20|112056|87.3|69.0|69.0|30.6|26.0|25.2|

The ESMA had the highest hit rate on all 20 images. Overall hit rates are in Table 4.11 (there, the three colour channels count as separate runs, so per-image values do not average to exactly the same figures).

## 6. Generic images: per-objective comparison (Section 4.3.1)

20 BSDS500 images in colour and grayscale, d = 2 to 5 (160 cases), 20 runs each; one ESMA component replaced by the matching component of a published SMA variant. Rank = position by Friedman mean rank.

### Table 4.8 Objective 1: Comparison of Leader Strategies

|Rank|Strategy|Hit rate (%)|Mean gap|Friedman rank|ESMA better / tie / worse|p-value|
|---|---|---|---|---|---|---|
|**2**|**ESMA: top-5, equal probability**|**91.2**|**0.00108**|**3.34**|**–**|**–**|
|4|Top-5, rank-based probabilities|90.3|0.00157|3.91|54 / 82 / 24|0.008|
|7|SMA: single best|86.7|0.00284|5.11|86 / 69 / 5|< 0.001|
|1|SMA-MLS: random from top 20%, best excluded|90.6|0.00119|3.27|38 / 80 / 42|0.499|
|5|BWSMA: random from top 3|89.3|0.00161|4.04|56 / 84 / 20|< 0.001|
|6|BWSMA / WLS: weighted average of top half|85.9|0.00208|4.55|66 / 79 / 15|< 0.001|
|3|EOSMA: pool of 4 best and their average|90.0|0.00142|3.78|46 / 86 / 28|0.043|

SMA-MLS and the ESMA are statistically tied (p = 0.499); the ESMA has the highest hit rate and the smaller gap.

### Table 4.9 Objective 2: Comparison of Population Handling Strategies

|Rank|Strategy|Hit rate (%)|Mean gap|Friedman rank|ESMA better / tie / worse|p-value|
|---|---|---|---|---|---|---|
|**1**|**ESMA: LHS + ordered thresholds + equal-fitness moves**|**91.2**|**0.00108**|**3.60**|**–**|**–**|
|2|LHS + ordered thresholds, strict improvement only|89.3|0.00112|4.26|59 / 86 / 15|< 0.001|
|8|SMA: random uniform|88.0|0.00147|4.93|68 / 72 / 20|< 0.001|
|5|SMA-MLS: Logistic-Tent map|88.6|0.00133|4.66|60 / 75 / 25|0.001|
|4|iSMA: Logistic map|88.7|0.00149|4.51|62 / 74 / 24|0.002|
|6|HKTSMA: scrambled Halton|88.2|0.00144|4.76|67 / 73 / 20|< 0.001|
|7|MDHSMA: chaotic bimodal mirrored LHS|88.7|0.00120|4.86|68 / 70 / 22|< 0.001|
|3|QCMSMA: Bloch sphere (best of 3)|89.0|0.00133|4.42|57 / 75 / 28|0.021|

### Table 4.10 Objective 3: Comparison of Parameter Control Strategies

|Rank|Control strategy|Hit rate (%)|Mean FEs|Friedman rank|ESMA better / tie / worse|p-value|
|---|---|---|---|---|---|---|
|**1**|**ESMA: success-rate control + early stopping with one kick**|**91.2**|**2,313**|**2.79**|**–**|**–**|
|2|Fixed a (full budget)|89.9|3,030|3.12|54 / 77 / 29|0.019|
|3|SMA: arctanh schedule (full budget)|88.3|3,030|3.34|56 / 73 / 31|0.053|
|4|BWSMA: stagnant replacement|87.5|3,317|3.60|71 / 67 / 22|< 0.001|
|5|MDHSMA: stagnation-triggered restart|87.8|3,048|3.80|74 / 69 / 17|< 0.001|
|6|CR/PD feedback rule + early stopping|84.3|1,271|4.35|84 / 63 / 13|< 0.001|

FEs = fitness evaluations; maximum budget N × (T + 1) = 3,030. BWSMA and MDHSMA use extra evaluations by design.

## 7. Generic images: full-algorithm comparison (Section 4.3.2)

### Table 4.11 Comparison of ESMA with Other SMA Variants

_BSDS500, 160 cases; maximum 3,030 fitness evaluations; Friedman ranks over six algorithms (sum = 21)_

|Rank|Algorithm|Hit rate (%)|Mean gap|Mean FEs|Runtime (ms)|Friedman rank|ESMA better / tie / worse|p-value|
|---|---|---|---|---|---|---|---|---|
|**1**|**ESMA**|**91.2**|**0.00108**|**2,313**|**14.7**|**1.50**|**–**|**–**|
|2|SMA-MLS (Bei et al., 2024)|68.6|0.00225|3,015|68.9|2.33|99 / 47 / 14|< 0.001|
|3|BWSMA (Li, T. et al., 2025)|74.4|0.00253|3,017|274.0|2.39|109 / 40 / 11|< 0.001|
|4|AGSMA (Deng & Liu, 2023)|29.0|0.00462|3,018|73.3|3.90|148 / 4 / 8|< 0.001|
|5|Standard SMA (Li et al., 2020)|15.5|0.00901|3,030|17.5|5.32|159 / 0 / 1|< 0.001|
|6|QCMSMA (Duan et al., 2025)|14.8|0.00899|3,019|47.6|5.55|160 / 0 / 0|< 0.001|

SMA-MLS ranks above BWSMA by Friedman although BWSMA has the higher hit rate, because Friedman counts per-case positions, not the size of the differences.

### Hit rate (%) by image type

_Same 160 cases split into grayscale (80) and colour (80)_

|Rank|Algorithm|Grayscale|Colour|All|
|---|---|---|---|---|
|**1**|**ESMA**|**90.8**|**91.4**|**91.2**|
|2|BWSMA|72.2|75.1|74.4|
|3|SMA-MLS|68.4|68.7|68.6|
|4|AGSMA|28.4|29.1|29.0|
|5|Standard SMA|14.7|15.8|15.5|
|6|QCMSMA|15.9|14.5|14.8|

Ranked by overall hit rate. The ESMA is first on both image types.

### Table 4.12 Hit Rate (%) by Number of Thresholds

BSDS500

|Algorithm|d = 2|d = 3|d = 4|d = 5|
|---|---|---|---|---|
|**ESMA**|**98.9**|**95.6**|**87.3**|**83.1**|
|BWSMA|97.1|92.6|67.2|40.8|
|SMA-MLS|98.7|94.3|62.1|19.4|
|AGSMA|89.6|23.2|2.5|0.4|
|Standard SMA|44.8|13.5|2.7|1.1|
|QCMSMA|42.0|14.3|2.2|0.9|

The ESMA is first at every threshold level, and its lead grows as the problem gets harder.

## 8. Supplementary analyses (Section 4.4)

### Table 4.13 DENTEX Classifier Performance by Segmentation Source

_5-fold cross-validation, n = 3,529 tooth crops_

|Metric|Standard SMA-derived features|ESMA-derived features|
|---|---|---|
|Accuracy|65.20% ± 1.86%|65.85% ± 2.63%|
|Macro F1|0.4557|0.4673|

Comparable: the difference is smaller than the fold-to-fold variation.

### Table 4.14 YOLO Detection Performance of the Two Deployed Detectors

|Detector|mAP50|Basis of the figure|
|---|---|---|
|Detector used with Standard SMA|0.479|Validation set of 125 images (649 annotated teeth)|
|Detector used with ESMA|0.461|Validation result at the best training epoch (epoch 25)|

Different validation sets, so no conclusion is drawn on the effect of ESMA preprocessing on detection.

---

_Conversion note: converted from `ESMA_Results_and_Rankings.pdf` (8 pages). The original PDF is unchanged next to this file. In the PDF the ESMA rows are shaded green; here they are bold._
