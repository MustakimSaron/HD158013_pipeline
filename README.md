# HD 158013 TESS Dynamical-Tide & Bicoherence Pipeline

[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Data: TESS MAST](https://img.shields.io/badge/Data-TESS%20SPOC%20%7C%20Gaia%20DR3-orange.svg)](https://mast.stsci.edu/)

Official analysis code, derived data tables, and publication figures accompanying:

> **Secular Growth of Tidally Excited Oscillations and Bicoherence Diagnostics in the Eccentric Heartbeat Binary HD 158013 from Five Years of TESS Photometry**  
> *Md Mustakim Bin Alam* (Physics Faculty, Novosibirsk State University; Budker Institute of Nuclear Physics SB RAS)

---

## Overview

This repository provides a single, self-contained Python pipeline (`hd158013_pipeline.py`) that downloads all **27 two-minute cadence TESS SPOC sectors** ($N = 429\,018$ measurements across Cycles 2, 4, and 7; 2019–2024) and TIC v8 / Gaia DR3 stellar parameters for the bright eccentric heartbeat binary **HD 158013 (TIC 198418712)** from MAST, and reproduces every number, table, and 300-DPI figure in the manuscript.

### Key Scientific Findings
1. **Unbiased Orthogonal Orbital Solution:** Simultaneously fitting the analytical Kumar et al. (1995) $l = 2$ equilibrium tide with orthogonal high-order tidal harmonics ($n = 7, 9, 18$) eliminates harmonic collinearity and refines the orbital parameters to $P_{\mathrm{orb}} = 8.2161291 \pm 0.0000045\text{ d}$, $e = 0.34404 \pm 0.00033$, $i = 57.480 \pm 0.064^\circ$, and $\omega = -142.581 \pm 0.098^\circ$.
2. **Secular Growth of the Dominant $n = 9$ TEO ($+36.3\%$):** Tracking exact orbital harmonics across 6 multi-sector epochs and all 27 individual sectors reveals a monotonic amplitude surge of the $n = 9$ tidally excited oscillation ($f_9 = 1.095395\text{ d}^{-1}$) from $208.12 \pm 1.74\text{ ppm}$ (Cycle 2) to $283.61 \pm 2.10\text{ ppm}$ (Cycle 7) at $\dot{A}_9 = +14.01 \pm 0.43\text{ ppm yr}^{-1}$ ($+14.17 \pm 1.94\text{ ppm yr}^{-1}$, $7.3\sigma$ conservative across 27 sectors), accompanied by a coherent phase drift $\dot{\phi}_9 = -0.0132 \pm 0.0018\text{ rad yr}^{-1}$ and secondary growth of the $n = 7$ TEO ($\dot{A}_7 = +5.65 \pm 0.43\text{ ppm yr}^{-1}$).
3. **Resolving the Bicoherence False-Positive Trap:** 2D normalized bicoherence ($K = 20$ uniform segments, $N = 500$ phase-randomized surrogates) detects an isolated peak at $(9f_{\mathrm{orb}}, 9f_{\mathrm{orb}}) \to 18f_{\mathrm{orb}}$ ($b^2 = 0.830$, $p < 0.002$) with constant biphase $\beta = \phi_{18} - 2\phi_9 = -1.439 \pm 0.145\text{ rad}$. However, time-domain power-law scaling yields $A_{18}(t) \propto A_9(t)^{0.58 \pm 0.39}$, rejecting pure quadratic nonlinear self-coupling ($\gamma = 2$) at **$3.61\sigma$** and proving that independent linear TEOs phase-locked to the same periastron potential mimic nonlinear coupling in static bicoherence maps.
4. **Apsidal Precession & Circularization Constraints:** Cycle-by-cycle orthogonal fits place an upper bound $\vert{}\dot{\omega}\vert{} \lesssim 0.28^\circ\text{ yr}^{-1}$, consistent with GR + classical tidal theory ($+0.038^\circ\text{ yr}^{-1}$), while sub-threshold tidal dissipation ($Q'_1 \sim 10^7\text{--}10^8$) yields $\tau_{\mathrm{circ}} \sim 0.04\text{--}0.4\text{ Gyr}$, explaining the system's surviving eccentricity ($e = 0.344$).

---

## Repository Structure

```text
HD158013_pipeline/
├── hd158013_pipeline.py                  # Full end-to-end analysis & plotting pipeline
├── requirements.txt                      # Python package dependencies
├── CITATION.cff                          # Machine-readable citation metadata
├── LICENSE                               # MIT License
├── README.md                             # Project documentation
├── paper/
│   └── hd158013_mupb_final.tex           # LaTeX manuscript source
└── results/                              # Generated outputs (CSVs, JSON, Fig1–Fig5)
    ├── hd158013_sector_metadata.csv
    ├── hd158013_ortho_cycle_fits.csv
    ├── hd158013_extracted_modes.csv
    ├── hd158013_harmonic_6epochs.csv
    ├── hd158013_harmonic_27sectors.csv
    ├── hd158013_final_results.json
    ├── Fig1_HD158013_Equilibrium_Tide.{pdf,png}
    ├── Fig2_HD158013_TEO_Spectrum.{pdf,png}
    ├── Fig3_HD158013_Bicoherence.{pdf,png}
    ├── Fig4_HD158013_MultiYear_Evolution.{pdf,png}
    └── Fig5_HD158013_Nonlinear_Apsidal.{pdf,png}
