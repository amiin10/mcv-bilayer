# mcv-bilayer

**Companion code for the paper**

> Contact resistance and wave damping limit thermal-wave impedance matching in layered Maxwell–Cattaneo–Vernotte conductors

Seyed Mohammad Amin Hosseini & Alireza Mashayekh  
Department of Mechanical Engineering, Amirkabir University of Technology (Tehran Polytechnic)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)

*(Replace the Zenodo badge with the real DOI after the first release.)*

---

## Overview

This repository contains a single Python file, `mcv_bilayer.py`, that implements **every** calculation, figure, table and self-test reported in the paper.

It solves the one-dimensional Maxwell–Cattaneo–Vernotte (MCV) equations in a layered slab with optional Kapitza (contact) resistance at each interface:

```text
ρc ∂T/∂t + ∂q/∂x = 0
τ  ∂q/∂t + q + k ∂T/∂x = 0
```

Boundary conditions:

- Front face (`x = 0`): temperature step `T = T₀ + ΔT H(t)`
- Back face (`x = L`): insulated (`q = 0`)
- Interfaces: continuous flux and temperature jump `T⁻ − T⁺ = R_c q`

Two independent solution methods are provided:

1. **Laplace-domain analytic solution**
   - Closed-form expressions for two layers
   - Numerically stable reflection recursion (Parratt-style) for an arbitrary number of layers
   - Exact ray-tracing of every wavefront (arrival time + jump amplitude)
   - Jump-subtracted Fourier–Euler inversion that removes Gibbs ringing

2. **Finite-volume solver**
   - MUSCL reconstruction of the characteristic variables *inside each layer only*
   - Exact interface Riemann solver that includes contact resistance
   - Exponential time-stepping (ETD2RK) that integrates the relaxation term exactly
   - Optional limiters (minmod / MC / superbee)

All manuscript figures, LaTeX tables and numerical checks are generated from this single file.

---

## Requirements

| Package      | Version   | Required?                          |
|--------------|-----------|------------------------------------|
| Python       | ≥ 3.8     | yes                                |
| NumPy        | any recent| yes                                |
| Matplotlib   | ≥ 3.7     | yes                                |
| mpmath       | any       | optional (high-precision checks)   |

Install the minimal set with:

```bash
pip install numpy matplotlib
```

---

## Quick start

```bash
# run the full self-test suite
python mcv_bilayer.py test

# generate every figure and table (takes a few minutes)
python mcv_bilayer.py all --out-dir ./output

# produce only one figure
python mcv_bilayer.py figure --id 14 --out-dir ./output

# produce only the LaTeX tables
python mcv_bilayer.py tables --out-dir ./output
```

### Additional diagnostic commands

| Command         | Purpose                                              |
|-----------------|------------------------------------------------------|
| `convergence`   | Grid-convergence study of the finite-volume solver   |
| `stability`     | Plain transfer-matrix product vs. stable recursion   |
| `inversion`     | Error tables for Talbot / Fourier–Euler inversion    |
| `sensitivity`   | Monte-Carlo & derivative analysis (Au/sapphire)      |

---

## Figure & table mapping

Script identifiers map onto the published article as follows:

| Script ID | Article figure / table          |
|-----------|---------------------------------|
| 5         | Fig. 2                          |
| 12        | Fig. 3                          |
| 13        | Fig. 4                          |
| 14        | Fig. 5 (validation)             |
| 15        | Fig. 6 (MCV vs two-temperature) |
| 11        | Supplementary Fig. S1           |
| table8    | Supplementary Table S1          |
| table7    | Supplementary Table S2          |
| table4    | Supplementary Table S3          |
| table5    | Supplementary Table S4          |

---

## Repository layout

```text
.
├── mcv_bilayer.py      # complete companion code (single file)
├── README.md           # this file
├── LICENSE             # MIT
├── CITATION.cff        # machine-readable citation metadata
└── output/             # created on first run (figures + .tex tables)
```

---

## Reproducibility notes

- All random numbers (Monte-Carlo study) use a fixed seed; results are deterministic.
- Self-tests (`python mcv_bilayer.py test`) compare the analytic solution against:
  - the finite-volume solver,
  - the classical Bessel-integral solution for a uniform medium,
  - known Laplace-transform pairs,
  - the closed-form two-layer solution versus the N-layer recursion.
- High-precision reference values appear only when `mpmath` is installed.
- Material data and the literature ranges of interface conductance are hard-coded at the top of the file and documented in the manuscript Methods section.

---

## Citation

If you use this code, please cite both the paper and the software release:

**Paper**  
Hosseini, S. M. A. & Mashayekh, A. Contact resistance and wave damping limit thermal-wave impedance matching in layered Maxwell–Cattaneo–Vernotte conductors. *(journal, year, DOI once available)*.

**Software**  
Hosseini, S. M. A. & Mashayekh, A. (2025). mcv-bilayer: Companion code for layered MCV conduction with Kapitza resistance (Version 5.2.0). Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX

A ready-to-use `CITATION.cff` file is included in the repository.

---

## Licence

MIT License – see the file [`LICENSE`](LICENSE).

---

## Authors

- **Seyed Mohammad Amin Hosseini** – conceptualization, methodology, software, formal analysis, investigation, visualization, original draft  
- **Alireza Mashayekh** – supervision, conceptualization, review & editing  

Both authors reviewed the manuscript and the code.

---

## Acknowledgements / AI use statement

The authors used ChatGPT to improve the language of the original manuscript and GitHub Copilot to help write plotting code. During revision they used Claude (Anthropic) to edit the text, to correct and extend the finite-volume solver and the figure code, to help derive equations (12)–(14), and to find and check references. The authors checked the equations, code, numbers and references and take full responsibility for the content.

---

## Contact

Corresponding author: Alireza Mashayekh – A.mashayekh@aut.ac.ir
