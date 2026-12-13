# Quantum Simulation of the Transverse-Field Ising Model: MPS/DMRG Representations and Observable Kernels

**Course:** Quantum Machine Learning (107228)  
**Program:** Master's Degree in Quantum Science and Technologies (QST · CSIC / UIMP) — Academic Year 2026–2027  
**Instructor:** Jara Juana Bermejo Vega  

---

## Abstract

This repository contains the computational scientific report and reproducible codebase for studying the one-dimensional Transverse-Field Ising Model (TFIM) through tensor networks and kernel methods. Using the two-site Density Matrix Renormalization Group (`DMRG2`) variational algorithm over Matrix Product States (MPS) implemented in `quimb`, we approximate the ground states of an open chain of $L = 12$ spins across three physical regimes: ferromagnetic ($b_x = 0.2$), critical ($b_x = 0.5$), and paramagnetic ($b_x = 0.8$), evaluating maximum bond dimensions $\chi \in \{4, 8\}$. From the energy per site $E/L$ and the central transverse magnetization $\langle X_{L/2}\rangle$, we construct the observable Gram matrix $K = FF^T$ and analyze its spectral and geometric properties against a classical Gaussian kernel defined over the transverse field ($\sigma = 0.3$). Finally, an optional extension at $L = 100$ characterizes the quantum phase transition near the thermodynamic limit, accompanied by a critical discussion on representational capacity, classical resource scaling, and quantum advantage criteria.

---

## Repository Structure

```text
.
├── README.md                          # Project overview, summary of results, and reproduction guide
├── requirements.txt                   # Exact Python environment dependencies
├── Quimb_DMRG_MPS_TFIM.ipynb          # Self-contained Jupyter notebook report (Tasks 1.1–6.2 & extension)
├── data/
│   ├── simulations.csv                # DMRG ground-state results (E/L, <X_{L/2}>, convergence) for A, B, and C
│   ├── features.csv                   # Extracted feature matrix F (3 x 2)
│   ├── kernel.csv                     # Observable Gram matrix K = F @ F.T (3 x 3)
│   └── classical_kernel.csv           # Classical Gaussian field kernel K_ref (3 x 3, sigma = 0.3)
└── figures/
    ├── bond_dimension.png             # Energy per site vs. maximum bond dimension chi for critical instance B
    ├── kernel.png                     # Heatmap of the unnormalized observable kernel K
    └── kernel_comparison.png          # Side-by-side comparison between normalized K and Gaussian K_ref
```

---

## Requirements and Reproduction Instructions

All numerical experiments are deterministic and reproducible on a standard workstation using the fixed random seed `q.seed_rand(42)`.

### 1. Software Environment
* **Python:** `3.12.16`
* **Core libraries:** `quimb==1.16.0`, `numpy==2.5.5`, `scipy==1.18.1`, `matplotlib==3.11.2`, `pandas==3.1.2`

### 2. Installation and Execution from Scratch

```bash
# 1. Clone the repository and enter the project directory
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_REPOSITORY_NAME>

# 2. Create and activate a clean virtual environment
python -m venv .venv
source .venv/bin/activate        # On Windows: .venv\Scripts\activate

# 3. Install required packages
pip install quimb numpy scipy matplotlib pandas jupyterlab ipykernel

# 4. Execute the entire notebook from top to bottom (regenerates data/ and figures/)
jupyter nbconvert --to notebook --execute --inplace Quimb_DMRG_MPS_TFIM.ipynb
```

*(Alternatively, open `Quimb_DMRG_MPS_TFIM.ipynb` in JupyterLab or VS Code and select **Restart Kernel & Run All**).*

---

## Summary of Methodology and Results (Tasks 1.1–6.2)

### 1. Physical Model and Quimb Convention (Sections 1.1–1.2)
The Hamiltonian constructor `qtn.MPO_ham_ising(L, j=1.0, bx=bx)` uses spin-$1/2$ operators ($S_i^\alpha = \frac{1}{2}\sigma_i^\alpha$) with open boundary conditions (OBC):

$$H_{\text{Quimb}} = -j \sum_{i=1}^{L-1} S_i^z S_{i+1}^z - b_x \sum_{i=1}^{L} S_i^x = -\frac{j}{4} \sum_{i=1}^{L-1} Z_i Z_{i+1} - \frac{b_x}{2} \sum_{i=1}^{L} X_i$$

Comparing this expression with the standard Pauli normalization ($H = -J\sum Z_i Z_{i+1} - b\sum X_i$), the dimensionless coupling ratio is $g = b/J = 2b_x/j$, placing the thermodynamic quantum critical point ($g_c = 1$) at $b_x^c = j/2 = 0.5$ for $j = 1.0$. The three benchmark instances ($L = 12, j = 1.0$) are:
* **Instance A ($b_x = 0.2$, $g = 0.4$):** Ordered ferromagnetic regime.
* **Instance B ($b_x = 0.5$, $g = 1.0$):** Quantum critical regime.
* **Instance C ($b_x = 0.8$, $g = 1.6$):** Disordered paramagnetic regime.

### 2. MPS Representation and DMRG Optimization (Sections 2.1–2.2)
An open Matrix Product State (MPS) with maximum bond dimension $\chi$ bounds the bipartite von Neumann entanglement entropy across any cut by $S_{\text{vN}}(\rho_A) \le \log_2 \chi$. Running `DMRG2` (`tol=1e-5`, `max_sweeps=10`) yields the numerical results stored in `data/simulations.csv`:

| Instance | $L$ | $j$ | Field $b_x$ | $\chi$ | Energy per site $E/L$ | Central magnetization $\langle X_{L/2} \rangle$ | Converged |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **A** | 12 | 1.0 | 0.2 | 8 | `-0.2409731231` | `0.2042696439` | `True` |
| **B** | 12 | 1.0 | 0.5 | 4 | `-0.3109572326` | `0.6773538906` | `True` |
| **B** | 12 | 1.0 | 0.5 | 8 | `-0.3109577303` | `0.6773567588` | `True` |
| **C** | 12 | 1.0 | 0.8 | 8 | `-0.4365834955` | `0.8937344173` | `True` |

For the critical instance **B**, doubling the bond dimension from $\chi = 4$ to $\chi = 8$ changes the energy per site by only $\Delta(E/L) = -4.98 \times 10^{-7}$ ($\Delta\langle X_{L/2}\rangle = +2.87 \times 10^{-6}$), demonstrating that for a short $L = 12$ chain the representational capacity required by the ground-state entanglement is already virtually saturated at $\chi = 4$.

![Energy per site vs. bond dimension](figures/bond_dimension.png)

### 3. Construction and Spectral Analysis of the Observable Kernel (Sections 3.1–4.2)
From the feature matrix $F \in \mathbb{R}^{3 \times 2}$ with rows $\phi(x_i) = (E_i/L, \langle X_{L/2}\rangle_i)$ at $\chi = 8$, we construct the linear Gram matrix $K = F F^T$:

$$K = \begin{pmatrix}
0.099794 & 0.213296 & 0.287768 \\
0.213296 & 0.555507 & 0.741136 \\
0.287768 & 0.741136 & 0.989366
\end{pmatrix}$$

* **Spectrum and positive semidefiniteness:** The eigenvalues of $K$ are $\lambda_1 = -9.10 \times 10^{-17} \approx 0$ (since $\operatorname{rank}(K) \le \min(3,2) = 2$, within floating-point tolerance $-10^{-10}\|K\|_2$), $\lambda_2 = 0.016076$, and $\lambda_3 = 1.628591$.
* **Feature scaling effect:** The off-diagonal ordering $K_{AB} (0.2133) < K_{AC} (0.2878) < K_{BC} (0.7411)$ is governed by the $3.15\times$ growth of the Euclidean feature norm $\|\phi(x)\|_2$ from $0.3159$ (A) to $0.9947$ (C), driven by the larger dynamic range of $\langle X_{L/2}\rangle$.

![Observable kernel heatmap](figures/kernel.png)

### 4. Validation against the Classical Gaussian Kernel (Sections 5.1–5.2)
Applying cosine normalization $\tilde{K}_{ij} = K_{ij}/\sqrt{K_{ii}K_{jj}}$ removes the norm-scaling bias and reveals strong collinearity between the critical and paramagnetic regimes ($\tilde{K}_{BC} = 0.999712$ vs. $\tilde{K}_{AB} = 0.905910$). In contrast, the stationary Gaussian kernel $K_{\text{ref}}(b_i, b_j) = \exp(-(b_i-b_j)^2/(2\sigma^2))$ ($\sigma = 0.3$) is strictly positive definite ($\lambda_{\min}^{\text{ref}} = 0.207239$) and translation-invariant in parameter space ($K_{\text{ref}, AB} = K_{\text{ref}, BC} = 0.606531$), making it agnostic to the underlying quantum phase structure.

![Kernel comparison](figures/kernel_comparison.png)

### 5. Critical Discussion and Computational Resources (Sections 6.1–6.2)
1. **Information loss from observable projection:** Compressing a $2^{12} = 4096$-dimensional quantum state into two local expectation values $(E/L, \langle X_{L/2}\rangle)$ caps the kernel rank at $2$ and discards longitudinal correlations $\langle Z_i Z_j \rangle$, entanglement entropy, and state-overlap fidelities $|\langle \psi(x)|\psi(x')\rangle|^2$.
2. **Classical scaling and quantum advantage:** The computational cost of `DMRG2` scales polynomially as $\mathcal{O}(L \chi^3)$ in time per sweep and $\mathcal{O}(L \chi^2)$ in memory. Because 1D ground states obey the entanglement area law, these simulations are classically tractable and do **not** constitute evidence of quantum advantage.

---

## Optional Extension: Quantum Phase Transition ($L = 100$)

The notebook also includes a 51-point transverse-field sweep over $b_x \in [0.0, 1.0]$ at system size $L = 100$ using progressive bond dimensions `bond_dims=[8, 16, 32, 64]` (`tol=1e-6`), tracking the central longitudinal magnetization $|\langle Z_{L/2}\rangle|$ and illustrating effective symmetry breaking in the ferromagnetic phase alongside finite-size rounding around $b_x^c = 0.5$.

---

## References

1. P. Pfeuty, *"The one-dimensional Ising model with a transverse field"*, Annals of Physics **57**, 79–90 (1970).
2. S. Sachdev, *Quantum Phase Transitions*, 2nd ed., Cambridge University Press (2011).
3. U. Schollwöck, *"The density-matrix renormalization group in the age of matrix product states"*, Annals of Physics **326**, 96–192 (2011).
4. S. R. White, *"Density matrix formulation for quantum renormalization groups"*, Physical Review Letters **69**, 2863 (1992).
5. J. Eisert, M. Cramer, and M. B. Plenio, *"Area laws for the entanglement entropy"*, Reviews of Modern Physics **82**, 277 (2010).
6. J. Gray, *"quimb: A python package for quantum information and many-body calculations"*, Journal of Open Source Software **3**(29), 819 (2018).
7. M. Schuld and N. Killoran, *"Quantum Machine Learning in Feature Hilbert Spaces"*, Physical Review Letters **122**, 040504 (2019).
