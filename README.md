# Quantum Simulation of the Transverse-Field Ising Model: MPS/DMRG Representations and Observable Kernels

**Course:** Quantum Machine Learning (`107228`)  
**Program:** Master's Degree in Quantum Science and Technologies (QST · CSIC / UIMP) — Academic Year 2026–2027  
**Instructor:** Prof. Jara Juana Bermejo Vega   
**Author:** Andrés Baños Quiroga   
**Reproducibility Seed:** `q.seed_rand(42)`

---

## Overview

This repository contains a computational scientific report (`report.ipynb`) studying the relationship between many-body quantum state representation capacity, classical tensor-network simulation resources, and kernel construction in Quantum Machine Learning (QML).

Using the one-dimensional **Transverse-Field Ising Model (TFIM)** with open boundary conditions (OBC) under `quimb`'s spin-1/2 convention,

$$H_{\mathrm{Quimb}} = +j \sum_{i=1}^{L-1} S_i^z S_{i+1}^z - b_x \sum_{i=1}^{L} S_i^x = +\frac{j}{4} \sum_{i=1}^{L-1} Z_i Z_{i+1} - \frac{b_x}{2} \sum_{i=1}^{L} X_i,$$

we compute variational ground-state approximations via the two-site Density Matrix Renormalization Group (`DMRG2`) over Matrix Product States (MPS) and analyze the resulting observable kernel against a classical Gaussian reference:

1. **Core Study (`Sections 1.1 – 6.2`, $L = 12$, $j = 1.0$):**
   * **Physical Model & Convention (`1.1 – 1.2`):** Analytical and numerical verification of `quimb`'s spin-1/2 normalization and bipartite gauge invariance on $L = 2$, together with benchmark instances **A** ($b_x = 0.2$, ferromagnetic), **B** ($b_x = 0.5$, quantum critical point $b_x^c = j/2$), and **C** ($b_x = 0.8$, paramagnetic).
   * **MPS/DMRG Optimization (`2.1 – 2.2`):** Ground-state energy density $E_0/L$ and central transverse magnetization $\langle X_{L/2} \rangle$ for $\chi \in \lbrace 4, 8 \rbrace$, distinguishing solver convergence from variational entanglement capacity ($S_{\mathrm{vN}} \le \log_2 \chi$).
   * **Observable & Reference Kernels (`3.1 – 5.2`):** Construction and spectral/geometric validation of the linear observable Gram matrix $K = F F^T$ and cosine-normalized kernel $\tilde{K}$ against a classical Gaussian field kernel $K_{\mathrm{ref}}(b_i, b_j) = \exp(-(b_i - b_j)^2 / (2\sigma^2))$ with $\sigma = 0.3$.
   * **Critical Discussion (`6.1 – 6.2`):** Finite-size effects, rank bounds from observable projection ($\mathrm{rank}(K) \le 2$), polynomial MPS resource scaling $O(L d^3 \chi^3)$, and classical simulability vs. quantum advantage criteria.
2. **Honours Extension (`Sections 7.1 – 7.2`, $L = 100$):**
   * **Thermodynamic Limit Sweep (`7.1`):** 51-point transverse-field sweep at $L = 100$ ($\chi_{\max} = 64$) compared against the exact Pfeuty–Onsager spontaneous magnetization $\vert{}m_z^{\mathrm{exact}}(b_x)\vert{} = [1 - (2b_x/j)^2]^{1/8}$.
   * **Conformal Entanglement Scaling (`7.2`):** Spatial von Neumann entropy profiles $S(\rho_l)$ at $L = 100$ verifying Hastings' 1D area law off-criticality and extracting the $(1+1)\mathrm{D}$ Ising CFT central charge $c = 0.5087$ (exact: $0.5000$) via the Calabrese–Cardy formula, alongside energy-vs.-entropy convergence across $\chi \in \lbrace 2, 4, 8, 16, 32 \rbrace$.

---

## Repository Structure

```text
├── .gitignore                                  # Ignores virtual environments, Jupyter/Python caches, and OS files
├── README.md                                   # Project documentation, structure, and reproduction instructions
├── requirements.txt                            # Pinned Python dependencies for reproducible execution
├── report.ipynb                                # Main scientific report (Sections 1.1–6.2, Section 7 Honours, Section 8 Refs)
├── data/
│   ├── simulations.csv                         # DMRG2 energies and <X_{L/2}> for instances A, B (chi=4, 8), and C
│   ├── features.csv                            # Extracted 3x2 observable feature matrix F (chi=8)
│   ├── kernel.csv                              # Linear observable Gram matrix K = F @ F.T (3x3)
│   ├── classical_kernel.csv                    # Classical Gaussian RBF reference kernel K_ref (sigma=0.3)
│   ├── honours_phase_transition_L100.csv       # 51-point L=100 DMRG2 sweep vs. exact Pfeuty-Onsager magnetization
│   └── honours_cft_entanglement.csv            # Critical energy vs. mid-chain entropy convergence with chi (L=100)
└── figures/
    ├── bond_dimension.png                      # Energy per site E_0/L vs. bond dimension chi in {4, 8} (Task 2.2)
    ├── kernel.png                              # Unnormalized observable kernel K heatmap (Task 4.2)
    ├── kernel_comparison.png                   # Cosine-normalized K_tilde vs. Gaussian K_ref heatmaps (Task 5.2)
    ├── honours_phase_transition_L100.png       # L=100 quantum phase transition and finite-size rounding (Section 7.1)
    └── honours_cft_entanglement.png            # Area law vs. CFT entanglement scaling and chi convergence (Section 7.2)
```

---

## Software Environment & Installation

All calculations were executed deterministically under **Python `3.12.16`** with the pinned dependencies listed in `requirements.txt`:

* `quimb==1.16.0`
* `numpy==2.5.4`
* `scipy==1.18.1`
* `matplotlib==3.11.2`
* `pandas==3.1.0`
* `jupyterlab` & `ipykernel`

### Option A: Standard Python Virtual Environment (`venv`)

```bash
git clone [https://github.com/andresb2002/QML_PROBLEM_1.git](https://github.com/andresb2002/QML_PROBLEM_1.git)
cd QML_PROBLEM_1

python -m venv .venv
# On Linux / macOS:
source .venv/bin/activate
# On Windows (PowerShell):
# .venv\Scripts\Activate.ps1

pip install --upgrade pip
pip install -r requirements.txt
```

### Option B: Conda Environment

```bash
conda create -n qml-ising python=3.12.16 -y
conda activate qml-ising
pip install -r requirements.txt
```

---

## Reproducing the Calculations

1. **Interactive execution (VS Code or JupyterLab):**
   Open `report.ipynb`, select the Python environment created above, and run **Restart Kernel and Run All Cells**.
2. **Command-line headless execution:**
   ```bash
   jupyter nbconvert --to notebook --execute --inplace report.ipynb
   ```

All random initializations are fixed via `q.seed_rand(42)`. Running the notebook from top to bottom automatically creates `data/` and `figures/` (if not already present) and regenerates every `.csv` table and `.png` figure in the repository.

---
### Note on AI assistance

Google Gemini was used as a support tool for English proofreading, LaTeX formatting checks, and minor code/plotting debugging, followed by a personal verification. 
