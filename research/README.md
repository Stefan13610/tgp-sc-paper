# Numerical support for the TGP superconductivity-closure paper

This directory collects only the subset of TGP numerical work that is
directly referenced in `paper/tgp_sc.tex`. For the full, exploratory
research tree see the main workshop repository:
https://github.com/Stefan13610/TGP

The core-theory side (axioms, substrate, metric, PPN, closed-branch
negative checks such as muon $g-2$, Wiedemann-Franz in bad metals,
Casimir in MOFs) is in the separate core-paper repository:
https://github.com/Stefan13610/tgp-core-paper

## Index

| Folder | Supports which claim in the paper | Status |
|--------|------------------------------------|--------|
| [`superconductivity_closure/`](superconductivity_closure/) | The TGP-structured $T_c$ expression calibrated on a five-d-metal subset and extended to cuprates, MgB$_2$, hydrides and A15; structural coefficients $\kappa_{\mathrm{TGP}} \approx 2.012$, $\beta \approx 2.527$, $\alpha_{\mathrm{PB}} \approx 0.2887\,\mu_B^{-2}$; Hg1245 prediction with $\pm 25$ K envelope; P6/P7 validation scans. | Calibrated (C) / fitted (F) / derived (D) coefficient categories explicitly tagged in the paper. Ce/Kondo (P7.3) and $\sqrt{n}$ (L1) flagged open. |
| [`liquid_viscosity/`](liquid_viscosity/) | Cross-sector consistency check: the TGP kinetic prefactor recovers the Kovtun-Son-Starinets-type floor $\eta/s \geq 1/(4\pi)$, with the same universal constant $c_{\mathrm{TGP}} = 1/(4\pi)$ that appears in the superconducting sector. | Reproduces the known bound as a numerical identity across four test families (fragility, Trachenko, full $\eta(T)$ curves, ionic + metallic extension). |

## How to run

Each folder contains standalone Python scripts that run from the folder
root, e.g.:

```
cd superconductivity_closure
python ps17_full_p6_validation.py
python ps19_p7a_lambda_sf_first_principles.py
python ps21_p7b_lanthanide_pair_breaking.py
python ps22_open_candidates_predictions.py

cd ../liquid_viscosity
python ps02_trachenko_bound_TGP.py
python ps03_full_eta_curve_test.py
```

Dependencies: `numpy`, `scipy`, `matplotlib`.

## Relationship to the full workshop

The two folders here are a curated, paper-aligned subset. The broader
TGP research tree at https://github.com/Stefan13610/TGP includes:

- additional QM-foundations studies (Born rule, decoherence, measurement,
  spin, entanglement, superposition, statistics),
- cosmology channels (Hubble tension, DESI dark energy, S8 tension),
- additional sector-closure work (neutrino MSW, galaxy scaling, mass
  scaling, particle sector closure, UV completion),
- a long-form companion manuscript with the full set of appendices not
  reproduced here.

Those directories reflect work in progress and are not part of the
published record; they are provided for readers who want to see the
broader development of the theory.
