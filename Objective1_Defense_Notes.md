# Objective 1 (Multi-Leader Guidance): Why It Was Kept Despite a Rank of 2

Defense notes · Generic BSDS500 images only (20 images, colour and grayscale, d = 2 to 5, 160 cases, 20 runs each) · Source: Table 4.8 and the per-level results

## The result in one line

On the generic images, the ESMA leader strategy (one of the top 5 leaders, equal chance) ranked second by Friedman rank (3.34 vs. 3.27 for SMA-MLS), but the difference is not statistically significant (p = 0.499), and the ESMA strategy had the higher hit rate, the smaller gap, and fewer evaluations to reach the optimum.

### Table A. Objective 1 leader strategies on BSDS500

| Leader strategy | Hit rate (%) | Mean gap | FEs to reach optimum | Friedman rank | ESMA better / tie / worse | p-value |
|---|---|---|---|---|---|---|
| **ESMA: top 5, equal chance** | **91.2** | **0.00108** | **1,112** | **3.34** | – | – |
| SMA-MLS: random from top 20% | 90.6 | 0.00119 | 1,205 | 3.27 | 38 / 80 / 42 | 0.499 |
| EOSMA: pool of 4 best + average | 90.0 | 0.00142 | 1,041 | 3.78 | 46 / 86 / 28 | 0.043 |
| Top 5, rank-based chance | 90.3 | 0.00157 | 1,067 | 3.91 | 54 / 82 / 24 | 0.008 |
| BWSMA: random from top 3 | 89.3 | 0.00161 | 1,052 | 4.04 | 56 / 84 / 20 | < 0.001 |
| BWSMA / WLS: weighted average | 85.9 | 0.00208 | 971 | 4.55 | 66 / 79 / 15 | < 0.001 |
| Standard SMA: single best | 86.7 | 0.00284 | 999 | 5.11 | 86 / 69 / 5 | < 0.001 |

Lower Friedman rank is better. FEs to reach optimum: mean fitness evaluations used before the exact Kapur optimum was first reached, over runs that reached it. Wilcoxon signed-rank test, paired over the 160 cases.

### Table B. Hit rate (%) by number of thresholds

| Strategy | d = 2 | d = 3 | d = 4 | d = 5 |
|---|---|---|---|---|
| ESMA: top 5, equal chance | 98.9 | 95.6 | 87.3 | 83.1 |
| SMA-MLS: random from top 20% | 98.2 | 96.1 | 86.7 | 81.2 |

The ESMA was higher at d = 2, 4, and 5. SMA-MLS was higher only at d = 3.

### Table C. Friedman rank by image type

| Image type | ESMA | SMA-MLS | Rank of ESMA |
|---|---|---|---|
| Grayscale (80 cases) | 3.38 | 3.52 | 1st |
| Colour (80 cases) | 3.30 | 3.02 | 2nd |
| All (160 cases) | 3.34 | 3.27 | 2nd (p = 0.499) |

## Reasons for keeping this strategy

1. **It is a statistical tie.** The Friedman ranks differ by 0.07, p = 0.499, and the wins are nearly even (38 better, 80 tied, 42 worse). The ESMA strategy did not lose; the two performed the same.
2. **It is more accurate.** It reached the exact Kapur optimum more often (91.2% vs. 90.6%) and its mean gap to the optimum was smaller (0.00108 vs. 0.00119).
3. **Its advantage grows with problem difficulty.** At four and five thresholds, where the search space is largest, it had the higher hit rate (87.3% vs. 86.7% and 83.1% vs. 81.2%).
4. **It is more efficient.** It reached the optimum with about 8% fewer fitness evaluations (1,112 vs. 1,205) and used fewer evaluations in total (2,313 vs. 2,387).
5. **It ranked first on the grayscale images** (3.38 vs. 3.52); it ranked second only on the colour images.
6. **It beat every other leader strategy significantly:** single best, rank-based chance, both BWSMA strategies, and EOSMA (p ≤ 0.043).
7. **It works best inside the complete algorithm.** With Objectives 2 and 3, the full ESMA ranked first overall (Friedman 1.74 vs. 2.93 for SMA-MLS; hit rate 91.2% vs. 68.6%; Table 4.11).
8. **It is simple.** It has a single setting (k = 5, from Wang et al., 2023) and adds no fitness evaluations.

## Why SMA-MLS has the slightly better Friedman rank

The Friedman test ranks the strategies within each case, so it rewards small, consistent wins. SMA-MLS was slightly more consistent from run to run (standard deviation 0.00188 vs. 0.00242) and slightly better at three thresholds and on colour images. This gave it a marginally better average rank, even though it reached the exact optimum less often and needed more evaluations to get there.

## Sample answer

> "On the BSDS500 images, our leader strategy ranked second by Friedman rank, but the difference from SMA-MLS was not statistically significant (p = 0.499). We kept it because it reached the exact optimum more often, its advantage grew with problem difficulty (83.1% vs. 81.2% at five thresholds), it needed about 8% fewer fitness evaluations to reach the optimum, and it ranked first on the grayscale images. SMA-MLS ranked slightly better on average because it was slightly more consistent at three thresholds and on colour images. Like choosing Android over Apple, we did not pick the option that wins one ranking; we picked the one that is more accurate on harder problems, more efficient, and works best within the complete algorithm, which ranked first overall."

## Possible follow-up questions

**Why not just use the SMA-MLS leader strategy?**
The design was fixed on separate tuning images before the BSDS500 test. Changing it after seeing the test results would be tuning on the test set. On the test results themselves, SMA-MLS was not significantly better, and it was less accurate and less efficient.

**What makes the two strategies different?**
Both send each agent to one randomly chosen good agent. SMA-MLS picks from the top 20% of the population and excludes the best agent; the ESMA picks from the top five with equal chance. With N = 30 the pools are similar in size (6 vs. 5), which explains why the results are close.

**Is a rank of 2 a weakness of Objective 1?**
No. Objective 1 was significantly better than the single-leader guidance of the standard SMA (86.7% vs. 91.2%, p < 0.001), which is the limitation it was designed to address. The comparison with published variants shows it is on par with the best of them while being more accurate and efficient.

---

_Conversion note: converted from `Objective1_Defense_Notes.pdf` (2 pages). The original PDF is unchanged next to this file. The numbers are as in the PDF. Reason 7 gives Friedman 1.74 vs. 2.93 for Table 4.11, but `ESMA_Results_and_Rankings.md` (Table 4.11) and the Oct 23 thesis give 1.50 vs. 2.33; this PDF still shows the older values._
