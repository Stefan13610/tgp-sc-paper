# Theory of Generated Space — Superconductivity closure

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19670557.svg)](https://doi.org/10.5281/zenodo.19670557)

This repository accompanies the preprint:

> **Superconductivity closure: a TGP-structured $T_c$ formula across five families**
> M. Serafin, 2026.
> Zenodo DOI [10.5281/zenodo.19670557](https://doi.org/10.5281/zenodo.19670557).

It is the superconductivity companion to the TGP core paper:

> **Theory of Generated Space: A minimal core of axioms, substrate, and effective field** —
> Zenodo DOI [10.5281/zenodo.19670324](https://doi.org/10.5281/zenodo.19670324),
> repository [Stefan13610/tgp-core-paper](https://github.com/Stefan13610/tgp-core-paper).

Starting from the substrate-field framework fixed by the core paper, we
derive a closed-form expression for $T_c$ calibrated on a five-d-metal
subset and extend it across cuprates, MgB$_2$, hydrides and A15.
Structural coefficients reported:

- $\kappa_{\mathrm{TGP}} \approx 2.012$ (spin-fluctuation coupling)
- $\beta \approx 2.527$ (magnetic blocking)
- $\alpha_{\mathrm{PB}} \approx 0.2887\,\mu_B^{-2}$ (Abrikosov-Gorkov pair-breaking)

All are *inherited* from the core theory and not re-fitted here. A
cross-sector universal constant $c_{\mathrm{TGP}} = 1/(4\pi)$ reappears in
the liquid-viscosity sector (Kovtun-Son-Starinets-type bound), which is
documented in the second research folder.

Explicitly flagged open sub-problems: (i) Ce/Kondo regime (P7.3) and
(ii) $\sqrt{n}$ scaling (L1).

## Repository contents

```
paper/
  tgp_sc.tex                      — LaTeX source
  tgp_sc.pdf                      — compiled preprint (11 pages)

research/                         — numerical support cited in the paper
  superconductivity_closure/      — Tc formula, candidate scans, P6/P7 validation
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
python research/superconductivity_closure/ps17_full_p6_validation.py
python research/superconductivity_closure/ps19_p7a_lambda_sf_first_principles.py
python research/superconductivity_closure/ps21_p7b_lanthanide_pair_breaking.py
python research/superconductivity_closure/ps22_open_candidates_predictions.py
python research/liquid_viscosity/ps02_trachenko_bound_TGP.py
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
