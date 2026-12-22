# Pattern Recognition in Discrete Twisted Lattices: A Descriptive Study of Scaling Behavior and Finite-Size Effects

**Author:** Katharina Jacoby
**Date:** Updated: December 22, 2026

> **⚠️ Note on Versions**
> This document supersedes the revision of April 18, 2026; that revision is kept in `research-journey/`.
>
> **Two changes are made in this revision.**
>
> 1. *Interpretation of Section 3.4.* The sensitivity analysis was read, in April, as a **falsification** of the ⌊L/2⌋ scaling law. Re-examination of the scripts in `v3_sensitivity/` shows that the smooth-twist tests did not test the scaling law: the negative value of `min_rho` at K = 0 is an arithmetic property of sign-mixed twist tables. The claim is withdrawn and the analysis of Section 3.4 is rewritten.
> 2. *Terminology and register.* The earlier versions described the model as a "discrete photonic lattice" with "anti-periodic boundary conditions", and spoke of a "stable phase", a "transition from static to oscillatory" and "topological configurations". The publicly archived scripts contain no dynamics, no wavefunction and no boundary condition; they evaluate a closed-form distance kernel and read off the first zero crossing of a diagnostic. The present version describes the work in that register throughout. The empirical content of Sections 3.1–3.3 is unchanged and is confirmed at 10⁻⁸.

---

## Abstract

This manuscript documents the numerical evaluation of a scaling behaviour in a discrete distance kernel on a square torus, together with the analytical derivation that replaces the earlier interpretation of the sensitivity tests.

Three successive corrections to the original March 2026 study are recorded:

1. **Grid artifacts.** The "perfect" constants α ≈ 0.1909859317 and 0.1279637733 were artifacts of coarse linear scanning. High-resolution binary search (tolerance 10⁻⁸) shifted them.
2. **Metric artifacts.** The reported √2 ratio between the two twist tables was an artifact of mixing metrics (Manhattan for the single-twist grid, Euclidean for the double-twist grid). Under a harmonized Euclidean metric both converge to the same scaling product P ≈ 1.1107207.
3. **The scaling law, derived.** The observed step-wise dependence on ⌊L/2⌋ is not an artifact of the hard twist. For the kernel used here, the shell-averaged correlation is proportional to cos(K·D) times the shell average of the twist weight, so the first sign change occurs at K_c = π/(2·D_max), where D_max is the largest torus distance on the grid — √2⌊L/2⌋ (Euclidean) or 2⌊L/2⌋ (Manhattan). This reproduces every row of the high-resolution data for both twist tables and both metrics to eight significant figures. The constants are P_Euclid = π/(2√2) = 1.1107207 and P_Manhattan = π/4 = 0.7853982.

A statement made in the April revision is withdrawn: the smooth-twist results do not show that the ⌊L/2⌋ pattern is conditional on a hard discontinuity. Section 3.4 explains why those tests could not have detected the law, and Section 3.6 lists the implementation issues found during the re-examination.

---

## 1. Introduction

A distance kernel on a discrete grid assigns to each pair of sites a weight built from the distance between them. If that weight contains an oscillatory factor such as cos(K·D), the kernel changes sign as the parameter K is increased. It is of interest to record, for a square grid of side L with periodic identification (a torus) and a twist weight table, at which value of K the kernel first becomes negative, and how that value depends on L.

This study asks: **how does the first sign change of the kernel, K_c, behave numerically as the number of sites N = L² increases, and is it governed by the lattice dimension L or by a derived quantity?**

The question is purely descriptive, and it is answered by the data: K_c is governed by a derived quantity, ⌊L/2⌋, and Section 3.5 shows why — K_c = π/(2·D_max), where D_max is the largest distance between two sites on the torus.

The manuscript is also a record of the verification process: initial observations prompted re-examination of the search algorithm and of metric consistency; that led to the identification of grid artifacts, the correction of a spurious ratio, a sensitivity study, and finally to the closed-form derivation reported in Section 3.5.

---

## 2. Methodology

### 2.1 Kernel and Grid

- **Grid:** L × L sites, coordinates (x, y) ∈ {0, …, L − 1}², N = L².
- **Distances:** for each pair i, j,
  - dx_direct = |x_i − x_j|, dy_direct = |y_i − y_j|;
  - wrapped dx = min(dx_direct, L − dx_direct), dy likewise;
  - D_ij = sqrt(dx² + dy²) (Euclidean) or dx + dy (Manhattan).
- **Twist weight:** a real table `Twist_ij` assigned per pair. Two variants are archived:
  - *single twist* ("Twisted Torus"): `Twist = +1` if dx_direct ≤ L/2, else −1;
  - *double twist* ("Klein Bottle"): the corresponding table in the second direction.
- **Kernel:**
  - C_ij = cos(K·D_ij) · exp(−D_ij / 10) · Twist_ij (+ 0.1 on the diagonal);
  - C_norm = C / sqrt(diag C_i · diag C_j).

### 2.2 Numerical Precision and Metric Harmonization

1. **Initial scan:** linear scans with coarse steps produced values that matched "perfect" rational constants.
2. **Re-evaluation:** a two-stage binary search with tolerance 10⁻⁸ was used; the "perfect" constants did not survive.
3. **Metric harmonization:** the single-twist grid was re-run with the Euclidean metric, matching the double-twist grid, to remove the mixed-metric comparison.
4. **Sensitivity test (April 18, 2026):** the hard twist table was replaced by smooth alternatives (linear ramp, weak cosine, smooth cosine). The re-interpretation of these results is given in Section 3.4.

### 2.3 Quantities

- **min_rho(K):** the minimum over distance shells r > 0 of the mean of `C_norm` over pairs with D = r.
- **K_c:** the first K in [0, 2] at which min_rho(K) < 0 (the first zero crossing).
- **Target:** K_target = 4π/L.
- **Correction factor:** α = K_c / K_target.
- **Scaling product:** P = K_c · ⌊L/2⌋.

---

## 3. Observations

### 3.1 The ⌊L/2⌋ Dependence (Hard Twist)

| L | ⌊L/2⌋ | K_c (double twist) | K_c (single twist) |
|---|---|---|---|
| 2 | 1 | 1.1107207 | 1.1107207 |
| 3 | 1 | 1.1107207 | 1.1107207 |
| 4 | 2 | 0.5553604 | 0.5553604 |
| 5 | 2 | 0.5553604 | 0.5553604 |
| 6 | 3 | 0.3702402 | 0.3702402 |
| 8 | 4 | 0.2776802 | 0.2776802 |
| 10 | 5 | 0.2221441 | 0.2221441 |
| 16 | 8 | 0.1388401 | 0.1388401 |
| 32 | 16 | 0.0694200 | 0.0694200 |

Adjacent grid sizes sharing ⌊L/2⌋ give identical K_c to 10⁻⁸; the two twist tables give identical K_c in every row, while their `Min_Rho` values differ (Section 3.5).

### 3.2 Product Stability and Metric Dependence

| Twist table | Metric | P = K_c·⌊L/2⌋ | Observation |
|---|---|---|---|
| double twist | Euclidean | 1.1107207 | constant over L = 2…32 |
| single twist | Euclidean | 1.1107207 | identical to double twist |
| single twist | Manhattan | 0.7853982 | π/4 |

### 3.3 The √2 Ratio Re-evaluated

P_double,Eucl / P_single,Eucl ≈ 1.0000; P_double,Eucl / P_single,Manh ≈ 1.4142 ≈ √2. The √2 ratio is not an invariant of the twist tables; it disappears under a harmonized metric. (Section 3.5 shows that the two constants differ only through D_max: √2⌊L/2⌋ versus 2⌊L/2⌋, a ratio of √2.)

### 3.4 The Sensitivity Test — Re-examined

The April 2026 revision reported that the smooth-twist variants gave min_rho < 0 at K = 0 for all L, so that no K_c could be defined, and concluded that the ⌊L/2⌋ scaling was an artifact of the hard discontinuity. That conclusion is withdrawn.

**What the numbers show.** In the hard twist, Twist = +1 for dx_direct ≤ L/2, and pairs at small dx_direct greatly outnumber pairs at dx_direct = L − r, so the mean of Twist in every distance shell is positive. In the linear, weak-cosine and smooth-cosine variants, Twist takes both signs **within a single distance shell**; the shell mean is then negative already at K = 0, before the cosine factor has done anything. The scan therefore records a crossing at the first sample, and no zero crossing of the shell mean exists to bracket.

**Therefore:**
- `min_rho(0) < 0` for the smooth variants is an arithmetic property of the twist table, not evidence of instability or of a missing regime;
- the test as constructed cannot discriminate between hard and smooth twist tables, because the twist table enters the shell average as a multiplicative weight whose sign content is not controlled.

**What follows.** The withdrawal of the scaling law in the previous revision was not warranted. Section 3.5 derives the law directly from the kernel, and it holds whatever the twist table is, provided the shell mean of Twist is positive.

### 3.5 The Scaling Law — Derivation

Within a distance shell, D is fixed. Hence exp(−D/10) is constant on the shell and

  mean_shell C_norm(K) = exp(−D/10) · cos(K·D) · mean_shell(Twist) / norm.

Provided mean_shell(Twist) > 0, the shell mean first becomes negative when K·D = π/2 for the largest accessible D:

  **K_c = π / (2 · D_max)**.

On an L × L torus the largest wrapped distance from a site is ⌊L/2⌋ steps in each direction, so

| metric | D_max | K_c | K_c · ⌊L/2⌋ |
|---|---|---|---|
| Euclidean | √2 · ⌊L/2⌋ | π / (2√2 · ⌊L/2⌋) | π/(2√2) = 1.1107207 |
| Manhattan | 2 · ⌊L/2⌋ | π / (4 · ⌊L/2⌋) | π/4 = 0.7853982 |

**The floor is geometry.** The farthest point from a site lies ⌊L/2⌋ steps away; L = 3 has the same D_max as L = 2, L = 5 as L = 4. This is the origin of the pairing observed in Section 3.1.

**Verification.** The formula reproduces all nine rows of `scaling_results_torus_highres.csv`, of `scaling_results_torus_highres_manhattan.csv`, and of `scaling_results_klein_bottle_highres.csv`, to eight significant figures (Table 3.1 and Section 3.2).

**Why the twist table does not enter K_c.** The two twist tables share the same D_max, so they share K_c. What differs is the twist table, and therefore the value of min_rho at the crossing: for L = 3 the single twist gives Min_Rho = −0.6786 and the double twist −0.2714, while both give K_c = 1.1107207; for L = 4, −0.7126 versus −0.4072, both K_c = 0.5553604. The magnitude of the correlation changes; the location of the zero crossing does not.

**On α.** With K_target = 4π/L, α = K_c/K_target = L/(8√2⌊L/2⌋) (Euclidean). This equals 1/(4√2) = 0.176777 for even L but 0.265165 at L = 3 and 0.220971 at L = 5 — as seen in the `Alpha` column of the CSVs. The floor makes 4π/L the wrong normaliser for odd L; P = K_c·⌊L/2⌋ is the appropriate quantity.

### 3.6 Implementation Notes

1. **Twist vs. wrapped distance.** `Twist` is computed from the unwrapped `dx_direct`, while `D` uses the wrapped `dx`. Pairs at dx_direct = r and dx_direct = L − r therefore share a shell but receive different twist values — the twist is not a function on the torus. Computing it from the wrapped distance would make the kernel symmetric under the torus identification.
2. **Linear ramp overshoot.** `val = −1 + 4·(dx_direct − L/2)/(L/2)` reaches +3 at dx_direct = L (up to 2 on a discrete grid) instead of returning to +1; the factor should be 2 for a bounded ramp.
3. **Sign_Flips column.** The column is reproduced as recorded in the CSVs (0 for L = 2, 3; 2 for L = 4, 5; then increasing with L). Its definition is not documented in the public scripts and is not interpreted here.
4. **Double-twist definition.** The double-twist script is not among the publicly archived files; the description in Section 2.1 should be verified against it. The identical K_c obtained for both twist tables indicates that both share the same D_max.

---

## 4. Discussion

### 4.1 The Nature of the "Perfect" Constants
The March 2026 constants were an instance of grid quantization: the coarse scan aligned with the true zero crossing. This is the same lesson that recurs in Section 3.5 — a value can be exact for a structural reason (the zero of a cosine at the largest grid distance) or exact only because the search grid happened to land on it.

### 4.2 What ⌊L/2⌋ Measures
The scaling law is a statement about the diameter of a discrete torus, not about the twist tables. It requires only that the shell mean of the twist weight be positive; the specific twist table changes min_rho but not K_c.

### 4.3 Metric Dependence
Both constants are the same formula with different D_max. Neither is an invariant of the twist tables. The Euclidean/Manhattan ratio √2 = 1.4142 matches the ratio of the recorded constants 0.1767767/0.125.

### 4.4 Limitations and Open Questions
- **Double-twist derivation.** The derivation has been verified for the single-twist grid (Euclidean and Manhattan). Its extension to the double-twist grid rests on the observed identity of the K_c values and on sharing D_max; the double-twist script should be checked directly.
- **A meaningful smooth-twist test.** A comparison of hard and smooth twist tables requires tables that are bounded, single-signed per shell, or consistently defined with respect to the wrapped distance.
- **Scope.** The archived scripts evaluate a closed-form distance kernel; no dynamics are modelled. Any interpretation of K_c as a physical threshold would require a separate dynamical model, which is outside the scope of this study.

---

## 5. Conclusion

1. **Grid artifacts (March 2026):** the "perfect" constants were a low-resolution scanning artifact.
2. **Metric artifacts:** the √2 ratio came from mixed metrics and disappears when the metric is harmonized.
3. **The scaling law, derived:** for the kernel used here, K_c = π/(2·D_max) exactly, with D_max = √2⌊L/2⌋ (Euclidean) or 2⌊L/2⌋ (Manhattan). All high-resolution data for two twist tables and two metrics agree to 10⁻⁸.
4. **Withdrawal:** the April 2026 claim that the ⌊L/2⌋ pattern is conditional on a hard discontinuity is retracted. The smooth-twist comparison did not test the law; its negative min_rho at K = 0 is a sign-mixed shell average.

The "robustness" of a pattern in a discrete simulation does not guarantee universality — but neither does the failure of one variant to reproduce it. What distinguishes the two is a derivation of the kind given in Section 3.5, which yields a closed form that can be checked against every row of data.

---

## Appendix: Data Availability

Raw simulation data is available in the repository:

- `data/v1_coarse/` — original data (March 2026).
- `v2_highres/` — high-resolution data (April 10, 2026).
- `v3_sensitivity/` — sensitivity analysis data and scripts (April 18, 2026).
- `v3_sensitivity/smooth_twist_test.py`, `v3_sensitivity/smooth_twist_sensitivity_test.py` — the scripts used for Section 3.4.

Data is in standard CSV format for independent verification. Core simulation scripts (`scaling_results_torus_high_resolution.py`, `scaling_results_klein_bottle_highres.py`) are available on request.
