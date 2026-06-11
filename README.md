# Classical vs. Quantum Ising Transitions: CMC and VMC

Monte Carlo study of the Ising universality class from both sides of the Suzuki–Trotter mapping.

- **Part 1 — Canonical Monte Carlo (CMC)** of the *anisotropic* 2D classical Ising model (Jx = 1.0, Jy = 0.1, 32×32, PBC). The simulated specific-heat peak lands at T ≈ 0.900, matching the exact anisotropic Onsager result **Tc = 0.906** to within the grid resolution — far below the isotropic Tc ≈ 2.269.
- **Parts 2–3 — Variational Monte Carlo (VMC)** for the 1D quantum transverse-field Ising model (N = 64, PBC) with a two-parameter trial wavefunction Ψ(S) = exp[α Σ sᵢsᵢ₊₁ + β Σ sᵢ]. Grid + refine optimisation reproduces the exact ground-state energy at hx = 0.5 (**−1.0635 vs −1.0635 exact**) and captures the zero-temperature quantum phase transition near hx = J = 1.0 via the collapse of β* and ⟨|mz|⟩.
- **Part 4 — Discussion** of how a sampler whose distribution |Ψ(S)|² is formally a *classical* 1D Ising Boltzmann weight still captures quantum fluctuations: the off-diagonal σˣ physics enters through wavefunction-amplitude ratios in the local energy.

This repository contains the complete numerical implementation, optimized simulation routines, and visualization scripts for both models.

## Key Results & Visualizations

### 1. Classical Monte Carlo (CMC) Anisotropic Specific Heat
The specific-heat peak clearly lands at $T \approx 0.900$, closely capturing the exact analytic Onsager solution ($T_c = 0.906$) for the highly directional grid ($J_x = 1.0, J_y = 0.1$).

![Specific Heat vs Temperature](outputs/plots/part1_cv_vs_temperature.png)

### 2. Variational Monte Carlo (VMC) Quantum Phase Transition
As the transverse magnetic field $h_x$ sweeps past the critical threshold $h_x = J = 1.0$, we observe the sharp collapse of the ground-state order parameters, signaling the expected zero-temperature quantum phase transition.

![Magnetization vs Transverse Field](outputs/plots/part3_magnetization_vs_hx.png)

## Repository contents

| File | Description |
|---|---|
| `ising_model_simulation.ipynb` | Full simulation notebook (CMC + VMC), numba-accelerated, with saved outputs |
| `outputs/plots/` | Generated figures (specific heat, mz vs hx, diagnostic panel) |

## How to run

```bash
pip install -r requirements.txt
jupyter notebook ising_model_simulation.ipynb
```

Set `QUICK = True` in the parameter cells for a fast (~minutes) run; `QUICK = False` reproduces the report-quality results (10 000 equilibration + 50 000 production sweeps per temperature for CMC; 115 VMC optimisation runs per field value). The inner Monte Carlo loops are `@numba.njit`-compiled (~50× speed-up over pure-Python loops).

## Reproducibility

The notebook in this repository fixes the random seed (`SEED = 42`), added **after** the exam submission so that results can be reproduced exactly. The report figures were generated without a fixed seed (as stated in its Table 6), so individual values differ slightly between the PDF and the seeded notebook run — e.g. the specific-heat peak *height* (1.20 in the report vs 1.27 seeded) — while every conclusion (peak location, optimised parameters, energies, transition point) is unchanged. Set `SEED = None` for independent runs. Note that bitwise-identical floats are not guaranteed across machines or numba versions (`fastmath=True` permits reordering of floating-point operations); reproducibility here means identical sampling sequences on the same setup and statistically identical results everywhere.

## Performance Optimization

The underlying spin-lattice configurations and deep Metropolis loops scale rapidly with time. To circumvent native Python loop bottlenecks, this framework implements **Numba Just-In-Time (`@numba.njit`) compilation** utilizing `fastmath=True`. This translates loop processing directly to optimized C-level execution, yielding a **~50× runtime acceleration** over standard interpreted structures.

## License

MIT — see [LICENSE](LICENSE).
