# Theory of Generated Space — Superconductivity closure

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19670557.svg)](https://doi.org/10.5281/zenodo.19670557)

This repository accompanies the preprint:

> **Superconductivity closure: a TGP-structured $T_c$ formula across five families**
> M. Serafin, 2026 (**version 2**, April 2026).
> Zenodo DOI [10.5281/zenodo.19670557](https://doi.org/10.5281/zenodo.19670557).

It is the superconductivity companion to the TGP core paper:

> **Theory of Generated Space: A minimal core of axioms, substrate, and effective field** —
> Zenodo DOI [10.5281/zenodo.19670324](https://doi.org/10.5281/zenodo.19670324),
> repository [Stefan13610/tgp-core-paper](https://github.com/Stefan13610/tgp-core-paper).

Starting from the substrate-field framework fixed by the core paper, we
derive a closed-form expression for $T_c$ calibrated on a five-d-metal
subset and extend it across cuprates, MgB$_2$, hydrides and A15.
The 31-material master fit yields $r(\log T_c) = 0.875$, RMS$_{\log} = 0.346$.

### Structural constants

**v1 (three universal constants, unchanged):**

- $\kappa_{\mathrm{TGP}} \approx 2.012$ (spin-fluctuation coupling)
- $\beta \approx 2.527$ (magnetic blocking)
- $\alpha_{\mathrm{PB}} \approx 0.2887\,\mu_B^{-2}$ (Abrikosov-Gorkov pair-breaking)

All are *inherited* from the core theory and not re-fitted here. A
cross-sector universal constant $c_{\mathrm{TGP}} = 1/(4\pi)$ reappears in
the liquid-viscosity sector (Kovtun-Son-Starinets-type bound), which is
documented in the second research folder.

**v2 (six structural refinement constants, §11 of the paper):**

- $\eta_f = -1.308$ — relativistic $Z$-dependence of the lanthanide orbital
  amplitude, $A_f(Z) = A_f\sqrt{1 + \eta_f Z^2/137^2}$ (P7.5a)
- $\eta_{6p} = +0.331$ — $6p$-SOC boost for heavy-$p$-block hydrides (P7.5b)
- $(\kappa_{7.11}, \mu_{7.11}) = (0.247, 5.00)$ — Stoner magnetic suppression (P7.11)
- $(\alpha_{7.12}, \beta_{7.12}) = (0.08, 2.30)$ — low-$N(E_F)$ stretched-exponential
  cutoff $g(x) = \exp[-\alpha(1/x - 1)^\beta]$ required to suppress the
  spurious $T_c \sim 7$–$60$ K predicted for Cu, Ag, Au, graphite, insulators (P7.12)
- $\Lambda_E^{\mathrm{Ni}} \approx \Lambda_E^{\mathrm{cup}}/3$ — class-indexed pairing
  scale for bilayer nickelates (P7C)

### Open subproblems explicitly flagged

**v1 originals:** Ce/Kondo regime (P7.3); cuprate $\sqrt{n}$ layer scaling (L1).

**v2 additions (L6–L10):** low-$N(E_F)$ cutoff is mandatory (L6); heavy-$Z$
lanthanide $A_f(Z)$ is a relativistic correction fitted on La/Yb/Lu/Th (L7);
$d$-class closure requires an empirical Matthias band-filling rule $f_v(v)$
plus a McMillan prefactor $\kappa_{\mathrm{ep}} = 11.5$, with Lu irreducible
outlier and W, Ir over-predicted (L8); $\Lambda_E$ is not universal across
classes (L9); **normal-state resistivity $\rho(T)$ is explicitly out of scope**
of the $T_c$ formula — class-specific slopes in $(\Theta_D, N(E_F), v)$ are
required on 37 pure metals + 13 alloys and do not reduce to the substrate
formula (L10, separate working note).

### What v2 does NOT change

- The core $T_c$ formula of Eq. (2), Def. 1
- The 31-material master fit ($r = 0.875$, RMS$_{\log} = 0.346$)
- The three universal constants $(\kappa_{\mathrm{TGP}}, \beta, \alpha_{\mathrm{PB}})$
- Any of the five named falsifiable predictions (LuH$_{10}$ @ 170 GPa ≈ 200–250 K,
  Hg1245/SrTiO$_3$ ≈ 178 K, FeSe/BaTiO$_3$ ≈ 47 K, YbH$_9$ @ 300 GPa ≈ 38 K,
  SmH$_9$ @ 150 GPa ≈ 100 K)

The v2 refinements are published as a new Zenodo version attached to the same
concept DOI as v1.

## Repository contents

```
paper/
  tgp_sc.tex                      — LaTeX source (v2: §11 added, §10 expanded L6–L10)
  tgp_sc.pdf                      — compiled preprint

research/                         — numerical support cited in the paper
  superconductivity_closure/      — Tc formula, candidate scans, P6/P7 validation
                                    (includes P7.5–P7.12 post-v1 refinement series,
                                     D_CLASS_SC_CLOSURE.md, P7.5_subproblems.md)
  liquid_viscosity/               — η/s bound (Kovtun-Son-Starinets floor)
```

Each `research/<folder>/` contains its own `README.md` / `SUMMARY.md`
describing the sub-problems, scripts and outcomes.

## Build

```
cd paper
pdflatex tgp_sc.tex
pdflatex tgp_sc.tex        # second pass for cross-references
```

Requirements: any modern LaTeX distribution with `amsmath`, `amssymb`,
`amsthm`, `mathtools`, `longtable`, `enumitem`, `hyperref`, `caption`.

## Reproducibility of the numerical support

All Python scripts under `research/` run standalone:

```
# v1 validation (unchanged, reproduces the 31-material master fit)
python research/superconductivity_closure/ps17_full_p6_validation.py
python research/superconductivity_closure/ps19_p7a_lambda_sf_first_principles.py
python research/superconductivity_closure/ps21_p7b_lanthanide_pair_breaking.py
python research/superconductivity_closure/ps22_open_candidates_predictions.py
python research/liquid_viscosity/ps02_trachenko_bound_TGP.py

# v2 refinements (§11)
python research/superconductivity_closure/ps25_eta_relativistic_correction.py   # A_f(Z), P7.5a
python research/superconductivity_closure/ps32_negative_validation.py           # low-N(E_F) cutoff, P7.12
python research/superconductivity_closure/ps41_d_class_closure.py               # Matthias band-filling, D-class
```

(and so on — each folder lists its scripts). Only `numpy`, `scipy` and
`matplotlib` are required.

## Relationship to the core paper and the full workshop

This repository is a deliberately narrow slice:

- The **core paper** (axioms, substrate, effective metric, PPN parameters,
  gravitational-wave propagation, 15 proofs + 10 open problems) lives at
  [Stefan13610/tgp-core-paper](https://github.com/Stefan13610/tgp-core-paper)
  and is cited here via its Zenodo DOI.
- The **full TGP research workshop** — long-form companion manuscript,
  QM-foundations studies, cosmology channels (Hubble, DESI, S8), additional
  sector-closure work, neutrino MSW, galaxy / mass scaling, UV completion
  — is kept separately at
  [Stefan13610/TGP](https://github.com/Stefan13610/TGP).

That is where development happens. This repository is the stable,
paper-aligned snapshot for the superconductivity closure only.

## Audit trail (post-Phase 3)

The deposit at DOI [10.5281/zenodo.19670557](https://doi.org/10.5281/zenodo.19670557)
is the immutable timestamped record (v2, April 2026). Subsequent in-repo audit material:

- [`research/POST_PHASE3_NOTE_2026-04-28.md`](research/POST_PHASE3_NOTE_2026-04-28.md)
  — 2026-04-28 deep-scan audit. **Verdict: clean — no impact.** The v2
  deposit already incorporated the L6–L10 refinements and is structurally
  orthogonal to the Phase 3 UV-completion synthesis matrix. The
  31-material master fit ($r = 0.875$, $\text{RMS}_{\log} = 0.346$),
  the three universal constants $(\kappa_\text{TGP}, \beta, \alpha_\text{PB})$,
  and the five named falsifiable $T_c$ predictions are unchanged.

## Falsification entry points

The full prediction registry — falsification target, experimental horizon,
DOI of the flask that pre-registered each prediction — lives in the workshop
master at
[`TGP_v1/PREDICTIONS_REGISTRY.md`](https://github.com/Stefan13610/TGP/blob/main/TGP_v1/PREDICTIONS_REGISTRY.md).

Quick pointer to the predictions sourced from this paper:

**Five named SC-family predictions** (high-pressure hydrides, cuprate-on-substrate, FeSe-on-substrate):

- **LuH₁₀** at 170 GPa: $T_c \approx$ 200–250 K
- **Hg1245 / SrTiO₃**: $T_c \approx$ 178 K
- **FeSe / BaTiO₃**: $T_c \approx$ 47 K
- **YbH₉** at 300 GPa: $T_c \approx$ 38 K
- **SmH₉** at 150 GPa: $T_c \approx$ 100 K

Each is falsifiable by direct synthesis-and-measurement; the formula that
generates them is calibrated only on the v1 31-material master fit, so any
material that lies outside the structural envelope is a clean falsification.

**v2 structural refinement constants** (§11): $\eta_f = -1.308$,
$\eta_{6p} = +0.331$, $(\kappa_{7.11}, \mu_{7.11}) = (0.247, 5.00)$,
$(\alpha_{7.12}, \beta_{7.12}) = (0.08, 2.30)$, $\Lambda_E^\text{Ni} \approx
\Lambda_E^\text{cup}/3$ — each is a structural lock falsifiable by the
material classes listed in §11.

**Out-of-scope** (L10, deferred): normal-state resistivity $\rho(T)$ slopes —
class-specific, not reducible to the substrate $T_c$ formula.

## Citation

Please cite both DOIs together:

- **This repository (SC closure):** [10.5281/zenodo.19670557](https://doi.org/10.5281/zenodo.19670557)
- **Core paper:** [10.5281/zenodo.19670324](https://doi.org/10.5281/zenodo.19670324)

BibTeX:

```bibtex
@misc{Serafin2026TGPSC,
  author       = {Serafin, Mateusz},
  title        = {{Superconductivity closure: a TGP-structured $T_c$
                   formula across five families}},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.19670557},
  url          = {https://doi.org/10.5281/zenodo.19670557},
}

@misc{Serafin2026TGPCore,
  author       = {Serafin, Mateusz},
  title        = {{Theory of Generated Space: A minimal core of axioms,
                   substrate, and effective field}},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.19670324},
  url          = {https://doi.org/10.5281/zenodo.19670324},
}
```

The `.zenodo.json` file contains the machine-readable metadata Zenodo
uses on each release.

## License

The paper text and the accompanying numerical code are released under
[CC BY 4.0](LICENSE).
