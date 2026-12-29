# Local Structure and Self-Diffusion in a Lennard-Jones Fluid

**J. A. Asini Udara Perera — University of Colombo | Computational Physics laboratory research project**

## Research question

Can changes in local liquid structure, characterised by the radial distribution function (RDF), describe changes in the self-diffusion coefficient?

The investigation tests whether weaker pair correlations are associated with higher reduced diffusivity (H1), whether increasing temperature at fixed density enhances diffusion and weakens ordering (H2), and whether increasing density at fixed temperature produces the opposite trends (H3).

## Simulation design

- Seven reduced temperatures (0.80–1.04) at density 0.80; five reduced densities (0.700–0.840) at temperature 1.00.
- Five independent velocity seeds per state, giving 60 main simulations of 256 particles.
- FCC initialisation, periodic boundaries, minimum-image distances, potential-shifted LJ cutoff 2.5, buffered neighbour lists (skin 0.3), velocity Verlet timestep 0.005.
- Equilibration for 30 reduced time units with velocity rescaling every 50 steps; NVE production for 60 time units, saving every 10 steps.
- RDF, coordination number, two-body excess entropy and multiple-time-origin MSD using unwrapped positions; diffusion fit over reduced lag times 2–6.
- State means and 95% Student-t confidence intervals from independent runs; paired bootstrap and leave-one-state-out validation for entropy scaling.
- Five system sizes (108, 256, 500, 864, 1372) at the reference state; five additional liquid-argon runs. The five reference 256-particle runs are reused in the size study.

## Main findings

| Quantity | Result |
|---|---:|
| Diffusion change across temperature sweep | +46.1% |
| Diffusion change across density sweep | −53.7% |
| Common linear Rosenfeld-type scaling R² | 0.9937 |
| Leave-one-state-out RMSE (log reduced diffusivity) | 0.01995 |
| Infinite-size reduced diffusion estimate | 0.072665 |
| Argon diffusion at target 94.4 K | 2.440 × 10⁻⁹ m²/s |
| Argon 95% confidence interval | [2.369, 2.510] × 10⁻⁹ m²/s |

The common linear relationship is interpretable and performs comparably to a quadratic alternative (CV RMSE 0.01588; AICc difference 0.752). The association is not evidence of causality or universal scaling. The argon estimate is approximately 13.8% below the reported experimental benchmark; it is not full experimental validation.

## Selected results

![RDF confidence bands](Project03_Results/Figures/main_rdf_confidence_bands.png)

![MSD confidence bands](Project03_Results/Figures/main_msd_confidence_bands.png)

![Entropy scaling](Project03_Results/Figures/final_entropy_scaling.png)

![Finite-size analysis](Project03_Results/Figures/final_finite_size_analysis.png)

![Argon comparison](Project03_Results/Figures/final_argon_comparison.png)

## Repository and execution order

| Notebook | Purpose |
|---|---|
| [Part I](Project03_Structure_Diffusion.ipynb) | MD implementation, pilot validation and main simulations |
| [Part II](Project_03_Part_2.ipynb) | Statistical analysis, structural and dynamical trends, entropy scaling |
| [Part III](Project_03_Part_3.ipynb) | Numba acceleration, finite-size effects and argon benchmark |
| [Part IV](Project_03_Part_4_Visualisation.ipynb) | Optional animations using separate illustrative simulations |

The notebooks deliberately remain at the repository root, with their original filenames: Part III loads functions from Part I by filename and all notebooks use relative paths to `Project03_Results`. No numerical source code has been moved or modified.

`Project03_Results/Figures` contains plots; `Tables` contains CSV summaries and statistical analyses; `Data` contains pilot data and simulation checkpoints; `Animations` contains videos and their trajectory data. These saved outputs are intentionally tracked, including the scientific checkpoint files.

## Setup and reproduction

From the repository root, create a Python environment (Python 3.11 is a reasonable starting point, not a verified original environment):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m jupyter lab
```

On macOS/Linux use `source .venv/bin/activate` instead. Open notebooks from the repository root. Execute Parts I–III sequentially for a full reproduction, or inspect the supplied outputs and use Part II to analyse the saved main results. Part III uses the Part I source and saved results. Part IV is optional and uses CPU/Numba and FFmpeg; it does not supply the main statistical ensemble. Some notebook cells install dependencies; a kernel restart may be necessary after installation. Full simulation runs can be computationally expensive. Keep a backup of the supplied results before rerunning cells that overwrite files. Dependencies are listed without version pins because the original environment lockfile was not supplied.

## Animations

- [Temperature dependence](Project03_Results/Animations/01_Temperature_Dependence.mp4)
- [Density dependence](Project03_Results/Animations/02_Density_Dependence.mp4)

## References

- Allen & Tildesley, *Computer Simulation of Liquids*, 2nd ed. (2017).
- Frenkel & Smit, *Understanding Molecular Simulation*, 2nd ed. (2002).
- Rosenfeld, Phys. Rev. A 15, 2545 (1977), https://doi.org/10.1103/PhysRevA.15.2545
- Vrabec et al., Molecular Physics (2006), https://doi.org/10.1080/00268970600556774
- Yeh & Hummer, J. Phys. Chem. B (2004), https://doi.org/10.1021/jp0477147
- Rahman, Phys. Rev. 136, A405 (1964), https://doi.org/10.1103/PhysRev.136.A405

The original experimental argon citation still requires primary-source verification. The report will be added separately. No licence is assigned pending confirmation of permission to redistribute laboratory-derived code.
