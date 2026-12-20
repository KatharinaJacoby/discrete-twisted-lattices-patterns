# Pattern Recognition in Discrete Twisted Lattices

> [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20522335.svg)](https://doi.org/10.5281/zenodo.20522335)

> **Author:** Katharina Jacoby
> **Date:** Updated: December 2026

---

## 🤝 A Note on Collaboration & Transparency

Welcome. This repository documents an iterative journey into the scaling behaviour of discrete lattices on a torus, with the full dataset, simulation code and logs archived on Zenodo.

The goal here is **descriptive**: to record numerical observations precisely, to document how our understanding evolved, and to share data others may find useful.

Science thrives on open dialogue. If you spot inconsistencies, have alternative interpretations, or wish to discuss the underlying model, please reach out.

> **Note on Methodology and Tools**
> This work was assisted by Large Language Models (LLMs), used for drafting text, formatting, literature search and code scaffolding. All conceptual framing and editorial decisions are my own. As always-they love to implement smooth convincing sentences which are totally hallucinated-  it requires constant human intervention. I did my best, let me know if something slipped by.

---

## 📉 The Evolution of Our Understanding

### Phase 1: The Initial Illusion
Early coarse-resolution linear scans suggested "perfect" constants for the correction factor α:
*   **Klein Bottle:** α ≈ 0.1909859317
*   **Twisted Torus:** α ≈ 0.1279637733

### Phase 2: The Re-evaluation (Grid Artifacts)
High-resolution binary search (tolerance 10⁻⁸) showed these values shift slightly, revealing small but consistent drifts.
*   **Conclusion:** the initial values were numerical artifacts — the coarse search grid aligning with specific data points.

### Phase 3: Metric Harmonization
Re-running the Twisted Torus with the **Euclidean** metric (previously Manhattan) made the hypothesised √2 ratio between topologies **disappear**: both converged to the same scaling product.
*   **Takeaway:** the ratio was an artifact of comparing different distance metrics.

### Phase 4: Sensitivity Analysis — the "Smooth Twist" Tests
Three alternatives to the hard twist were tried: a smooth cosine, a linear ramp, and a weak cosine (0.5×).

| Twist Type | N=4 (L=2) | N=16 (L=4) | N=64 (L=8) | System State at K=0 |
| :--- | :--- | :--- | :--- | :--- |
| **Hard (baseline)** | ρ > 0 | ρ > 0 | ρ > 0 | positive |
| **Linear Ramp** | −0.789 | −0.685 | −0.516 | negative |
| **Weak Cosine (0.5×)** | −0.395 | −0.343 | −0.258 | negative |

*   **Observation:** at K = 0 the minimum shell mean ρ is already negative for every smooth variant, so no K_c can be bracketed.
*   **What this does and does not show:** the negative value is an arithmetic property of the twist table. All three smooth variants mix positive and negative twist values **within a single distance shell**, so the shell average can be negative before any K-dependence enters. It is not evidence of oscillation, instability, or a missing phase.
*   With the hard twist, Twist = +1 for dx_direct ≤ L/2, and the many small-dx pairs dominate the shell average, so the mean stays positive until the cosine changes sign.

### Phase 5: Extended Scale (L = 128)
High-resolution runs for the Twisted Torus (Euclidean) up to L = 128 (N = 16,384), compared with the extended Klein Bottle data.
*   **Consistency:** the scaling product P = K_c × ⌊L/2⌋ remains 1.11072 for both topologies to the maximum tested scale.
*   **Persistence:** the ⌊L/2⌋ dependence holds to 10⁻⁸ across the extended range; no deviation observed.

---

## 🔍 Current Observations (High-Resolution Data, Hard Twist)

### 1. The ⌊L/2⌋ Scaling Law — Exact and Explained

The critical value is

> **K_c = π / (2 · D_max)**

where D_max is the largest torus distance on the grid:

| metric | D_max | K_c | K_c × ⌊L/2⌋ |
|---|---|---|---|
| Euclidean | √2 · ⌊L/2⌋ | π / (2√2 · ⌊L/2⌋) | 1.1107207 |
| Manhattan | 2 · ⌊L/2⌋ | π / (4 · ⌊L/2⌋) | 0.7853982 (π/4) |

**Derivation.** Within one distance shell D is constant, so exp(−D/ξ) is a common factor and the shell mean is proportional to cos(K·D) times the shell mean of Twist. The hard twist has positive shell means, and the shell whose cosine is about to change sign first is the one at the largest D. The kernel first turns negative exactly when K·D_max = π/2.

**Verification** — every row of `v2_highres/scaling_results_torus_highres.csv` and `..._manhattan.csv`:

| L | ⌊L/2⌋ | K_c Eucl. measured | formula | K_c Manh. measured | formula |
|---|---|---|---|---|---|
| 2 | 1 | 1.110721 | 1.110721 | 0.785398 | 0.785398 |
| 3 | 1 | 1.110721 | 1.110721 | 0.785398 | 0.785398 |
| 4 | 2 | 0.555360 | 0.555360 | 0.392699 | 0.392699 |
| 5 | 2 | 0.555360 | 0.555360 | 0.392699 | 0.392699 |
| 6 | 3 | 0.370240 | 0.370240 | 0.261799 | 0.261799 |
| 8 | 4 | 0.277680 | 0.277680 | 0.196350 | 0.196350 |
| 10 | 5 | 0.222144 | 0.222144 | 0.157080 | 0.157080 |
| 16 | 8 | 0.138840 | 0.138840 | 0.098175 | 0.098175 |
| 32 | 16 | 0.069420 | 0.069420 | 0.049087 | 0.049087 |

**The floor comes from geometry.** The farthest point from a site on a torus of side L lies ⌊L/2⌋ steps away, so L = 3 has the same D_max as L = 2, and L = 5 the same as L = 4 — which is why the paired values are identical.

### 2. Metric-Dependent Constants

Both constants are the same formula with a different D_max: √2⌊L/2⌋ (Euclidean) versus 2⌊L/2⌋ (Manhattan). Their ratio is √2 = 1.4142, matching 0.1767767 / 0.125 in the CSV's `Alpha` column (Alpha = K_c/(4π/L) equals 1/(4√2) for even L under Euclidean, 1/8 under Manhattan).

### 3. What the Model Is

For every pair of sites on an L × L grid:

*   `dx_direct = |x_i − x_j|`, wrapped `dx = min(dx_direct, L − dx_direct)`
*   `D_ij = sqrt(dx² + dy²)` (Euclidean) or `dx + dy` (Manhattan)
*   `C_ij = cos(K·D_ij) · exp(−D_ij / 10) · Twist_ij` (+ 0.1 on the diagonal)
*   `C_norm` normalised by `sqrt(diag C_i · diag C_j)`
*   `min_rho(K)` = minimum over distance shells r > 0 of the mean of `C_norm` at that shell
*   `K_c` = first K in [0, 2] with `min_rho(K) < 0`

There is no Hamiltonian, wavefunction, boundary condition or dynamics in the model: it is a distance kernel evaluated on a torus.

### 4. Known Issues in the Current Implementation

1.  **Twist uses the unwrapped distance.** `Twist` depends on `dx_direct` while `D` uses the wrapped `dx`, so pairs at `dx_direct = r` and `dx_direct = L − r` share a shell but receive different twist values — the twist is not a function on the torus. Computing it from the wrapped distance removes the mismatch.
2.  **The linear ramp overshoots.** `val = −1 + 4·(dx_direct − L/2)/(L/2)` reaches +3 (up to 2 on a discrete grid) instead of returning to +1; the factor should be 2.
3.  **Terminology.** "Phase transition", "oscillation", "stability" and "topological constraint" suggest physics the model does not contain. `K_c` is the zero of a cosine kernel at the largest grid distance.

---

## 📂 Data Availability

All raw simulation data is available in the `/data` directory.

*   `v1_coarse/` — original data (contains grid artifacts; historical context).
*   `v2_highres/` — binary-search estimates (10⁻⁸):
    *   `scaling_results_klein_bottle_highres.csv`
    *   `scaling_results_klein_bottle_extended_highres.csv` (to L = 128)
    *   `scaling_results_torus_euclidean_highres.csv` — recommended for direct comparison
    *   `scaling_results_torus_extended_highres.csv` (to L = 128)
    *   `scaling_results_torus_manhattan_highres.csv` — metric sensitivity
*   `v3_sensitivity/` — smooth-twist tests (April 18, 2026):
    *   `scaling_results_torus_smooth_euclidean.csv`
    *   `sensitivity_test_terminal_output.txt`
    *   `smooth_twist_test.py`, `smooth_twist_sensitivity_test.py`

Core simulation scripts (`scaling_results_torus.py`, `scaling_results_klein_bottle.py`, `scaling_results_torus_high_resolution.py`, `scaling_results_klein_bottle_highres.py`) are available on request: k.jacoby at posteo.de.

---

## 📄 Read the Full Story

*   **[Pattern Recognition in Discrete Twisted Lattices.md](./Pattern%20Recognition%20in%20Discrete%20Twisted%20Lattices.md)** — formal manuscript
*   **[Non-Tech Companion Guide](./Non-Tech%20Companion%20Guide%20Understanding%20the%20Grid%20the%20Glitch%20and%20the%20Geometry.md)** — accessible version
*   **[HISTORY.md](./history.md)** — timeline of the research journey

---

## 🌱 Let's Talk!

**Resolved question.** The ⌊L/2⌋ scaling is not conditional on the hard boundary: it is K_c = π/(2·D_max) with D_max = √2⌊L/2⌋ (Euclidean) or 2⌊L/2⌋ (Manhattan), and follows from the cosine zero at the largest grid distance. The smooth-twist tests do not contradict this — those twist tables are sign-mixed within a shell, so their shell mean is negative at K = 0 by construction.

**Open questions that remain:**
*   Does the same closed form hold for the Klein Bottle geometry, where D_max is defined differently? The measured P ≈ 1.11072 to L = 128 suggests so, but the derivation has not been checked there.
*   How should a smooth twist be defined so the comparison is meaningful (bounded, single-signed per shell, consistent with the wrapped distance)?
*   Is there a physically motivated kernel in which a hard twist is a genuine boundary condition rather than a weight table — and does the same scaling survive there?



## 📧 Contact & Collaboration
Please open an issue, use the discussion section, or email k.jacoby at posteo.de.

