

ESMA Pseudocode: Before and After the Panel Revision
An Enhancement of Slime Mould Algorithm Applied in Automated Dental Image Analysis System for Segmentation of Abnormalities in Orthopantomogram
Images · Figure 3.1 / Chapter 4 pseudocode tables
Before revision
Input: Grayscale OPG image I, population size N, max iterations T,
threshold levels d, number of leaders k,
CR window h, adaptation rates γ, δ,
amplitude bounds a_min, a_max, patience P
Output: Optimal threshold vector X*

Extract grayscale histogram H from image I
[OBJECTIVE 2 — Quasi-Uniform Initialization]
For j = 1 to d: random permutation π_j of {1..N}
For i = 1 to N, j = 1 to d:
X[i,j] = LB + ((π_j[i]−1)/N + rand/N)·(UB − LB)
For each agent i: sort X[i] ascending
Evaluate S(X_i) via Kapur's entropy for all i
Set bF ← best fitness; X* ← best agent; a(0) ← 1.0; CR_max ← 0

For t = 1 to T do:
[OBJECTIVE 1 — Fitness-Weighted Multi-Leader Guidance]
Rank population; select top-k leaders L = {L1..Lk}
Rank weights: w[j] = (k − j + 1) / Σ (5,4,3,2,1 / 15)
Update adaptive weight W[i] for each agent
For each agent X_i:
Sample one leader L_sel from L with probability w[j]
X_i(t+1) = L_sel + vb·(W·XA − XB),  vb ~ U(−a(t), a(t))
Sort X_i(t+1) ascending; evaluate S(X_i(t+1))
If S(X_i(t+1)) > S(X_i): accept X_i(t+1)
If best fitness in population > S(X*): update X*, bF
[OBJECTIVE 3 — Performance-Feedback Adaptive Control]
CR(t) = |bF(t) − bF(t−h)| / (|bF(t)| + ε); CR_norm = CR/CR_max
Compute PD(t) over the fitter half of the population
If CR(t) > 0: a(t+1) = clamp(a(t)·(1 − δ·CR_norm), a_min, a_max)
Else if CR(t) ≤ 10⁻⁶ and PD(t)/PD(0) < 0.10:
a(t+1) = clamp(a(t) + γ·(1 − CR_norm), a_min, a_max)
If S(X*) unimproved for P consecutive iterations:
break (early stopping)
## Return X*
After revision
Input: Grayscale OPG image I, population size N, max iterations T,
threshold levels d, number of leaders k,
amplitude bounds a_min, a_max, patience P
Output: Optimal threshold vector X*


Extract grayscale histogram H from image I
[OBJECTIVE 2 — Quasi-Uniform Initialization and Ordered Search]
For j = 1 to d: random permutation π_j of {1..N}
For i = 1 to N, j = 1 to d:
X[i,j] = LB + ((π_j[i]−1)/N + rand/N)·(UB − LB)
For each agent i: sort X[i] ascending
Evaluate S(X_i) via Kapur's entropy for all i
Set bF ← best fitness; X* ← best agent; a(0) ← 1.0; kick ← unused

For t = 1 to T do:
[OBJECTIVE 1 — Multi-Leader Guidance]
Rank population; select top-k leaders L = {L1..Lk}
Equal probability: w[j] = 1/k
Update adaptive weight W[i] for each agent
For each agent X_i:
Sample one leader L_sel from L with equal probability
X_i(t+1) = L_sel + vb·(W·XA − XB),  vb ~ U(−a(t), a(t))
## [OBJECTIVE 2]
Sort X_i(t+1) ascending; evaluate S(X_i(t+1))
If S(X_i(t+1)) ≥ S(X_i): accept X_i(t+1) (equal-fitness moves
allowed)
If best fitness in population > S(X*): update X*, bF
[OBJECTIVE 3 — Success-Rate Adaptive Control]
ps(t) = (number of agents whose new position was accepted) / N
a(t+1) = clamp(a(t) · exp((ps(t) − 0.2) / 0.8), a_min, a_max)
If S(X*) unimproved for P consecutive iterations:
If kick unused: a(t+1) ← a_max; reset stall count; kick ← used
Else: break (early stopping)
## Return X*
removed or replaced new or changed    Unmarked lines are the same in both versions. Settings: N = 30, T = 100, k = 5, a(0) = 1.0, a_min = 0.05, a_max = 3.0
## (before: 1.0), P = 20.

What changed, line by line
Each change was chosen on separate tuning images (scikit-image) and then tested on 20 BSDS500 images in colour and grayscale (Section 4.3).
ObjectiveBefore revisionAfter revisionWhy it changed
1 Multi-Leader
## Guidance
w[j] = (k − j + 1) / 15
leader 1: 33%, leader 5: 7%
w[j] = 1/k
each of the top 5: 20%
Rank weights still sent a third of the agents to the best
leader and only 7% to the fifth, a milder form of the
single-leader problem of SOP 1. Equal chance spreads
the agents over all five leaders and gave a higher hit
rate than rank weights (Table 4.10).
## 2 Quasi-
## Uniform
## Initialization
and Ordered
## Search
accept if S(new) > S(old)accept if S(new) ≥ S(old)
The panel said initialization alone does not guide the
agents after the start. Accepting moves that score the
same lets agents keep moving across positions that
give the same segmentation instead of freezing, so
coverage is kept during the search, not only at the
start (Table 4.11).
3 Success-Rate
## Adaptive
## Control
CR / PD feedback rule
needs h, γ, δ, CR_max, PD
ps = accepted / N
a ← a · exp((ps − 0.2)/0.8)
The CR/PD rule needed four extra settings and
widened the search only when progress and diversity
were both very low. The 1/5 success rule reacts every
iteration with one measured signal: more than one in
five agents improving makes the search wider, fewer
makes it finer (Table 4.12).
## 3 Early
stopping
stop after P = 20 stalled iterationsafter P stalled iterations: one kick
(a ← a_max, stall count reset), stop
only if it stalls again for P
iterations
Stopping at the first stall gave up accuracy. One kick
gives the search a second chance to escape before
stopping. On BSDS500 it matched the accuracy of
running all 100 iterations (91.2% vs 91.4% hit rate, p
= 0.50) while using 24% fewer fitness evaluations
(2,313 vs 3,030); without the kick the hit rate fell to
## 89.3%.
## Inputs
h, γ, δ, a_max = 1.0a_max = 3.0 (h, γ, δ removed)
The success rule does not use the CR window or the
adaptation rates. A larger upper bound lets the kick
and the success rule widen the search enough to leave
a stalled area.
Code: these are the same changes as the edits in PATCH_sma_algorithms.txt (defaults weight_mode="equal", accept_equal=True, adapt="success", a_max=3.0,
kicks=1). Setting weight_mode="rank", adapt="cr_pd", accept_equal=False, kicks=0 gives back the version before revision.
Status: final. Confirmed on 20 BSDS500 images (colour and grayscale, 160 cases): the revised ESMA reached the exact optimum in 91.2% of runs, ranked first among
six SMA algorithms (Friedman 1.74), and was the fastest (14.7 ms per run vs 17.5 ms for the standard SMA).