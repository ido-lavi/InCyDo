# InCyDo: Interacting Cytoskeletal Domains

Reproducibility code for **Collective Multicellular Patterns Arising from
Cadherin-Linked Cytoskeletal Domains** (X. Du, I. Lavi, M. J. Shelley, *PRX Life*
2026, [doi:10.1103/cmch-sy3s](https://doi.org/10.1103/cmch-sy3s)): FreeFem++
simulations.

## Requirements

- [FreeFem++](https://freefem.org/) built with **PETSc** and **MPI** (`ff-mpirun` / `FreeFem++-mpi`).
- One MPI rank per cell: **7** (heptahex), **16** (polyhex16), **32** (icosahedron).
- Run headless with `-nw` so the solver does not open plot windows.

## Reproduce a figure

Each run writes its data to the folder given by `-dir` (default `./data/<tile>/run/`).
Point `-dir` at a fresh per-panel folder. Parameters below are **reconstructed
from the published figure captions.**

| Panel | Command (from `solver/<tile>/`) | Data |
|---|---|---|
| Fig 2(b) — global polarity (heptahex) | `ff-mpirun -np 7 heptahex_start.edp -nw` *(defaults)* | `data/heptahex/` |
| Fig 2(c) — actin rings (heptahex) | `… heptahex_start.edp -nw -nu 0.3` | `data/heptahex/` |
| Fig 2(d) — traveling wave (heptahex) | `… heptahex_start.edp -nw -s 95 -nu 0.3`, then `heptahex_continue.edp` to extend | `data/heptahex/` |
| Fig 2(e)/(f) — 16-cell patterns | `ff-mpirun -np 16 polyhex16_start.edp -nw` *(defaults)* | `data/polyhex16/` |
| Fig 4(a) — cables (heptahex) | `… heptahex_start.edp -nw -r 16 -s 100 -s1 300 -nu 0.2 -kon 30 -koff 1 -lmax 0.5 -l0 0.2` | `data/heptahex/` |
| Fig 4(d) / Movie S12 — cables (soccer ball) | `icosahedron_mesh.edp` → `ff-mpirun -np 32 icosahedron_start.edp -nw` → `icosahedron_continue.edp` *(defaults)* | `data/icosahedron/` |
| Movie S11 — no global polarization (soccer ball) | icosahedron pipeline with `-s1 30 -s 100 -kon 80 -koff 10 -lmax 0.6 -l0 0.1` | `data/icosahedron/` |

The `*_continue` scripts inherit all
parameters from the run they load (`Params*.txt` / `face.txt`), so you only set
parameters on the `start`/`mesh` step.

## Layout

```
InCyDo/
├── solver/
│   ├── heptahex/       7-cell tile:   start + continue
│   ├── polyhex16/      16-cell tile:  start + continue
│   └── icosahedron/    soccer ball:   mesh + start + continue
├── data/
│   ├── heptahex/        one folder per run (named by the panel it produces)
│   ├── polyhex16/
│   └── icosahedron/
└── output/             exported figures / movies (git-ignored)
```

## Pipeline

1. **(icosahedron only)** run `icosahedron_mesh.edp` first to build and save the
   soccer-ball mesh and `face.txt` into `-dir`.
2. **start**: `*_start.edp` builds/loads the mesh, sets parameters, and evolves
   from the initial condition, writing fields and the `last_*` restart state to `-dir`.
3. **continue** (optional): `*_continue.edp` loads `-dirin` (default = the start
   run's `-dir`) and extends the simulation in place.

## Parameters

Code variable names differ from the paper's symbols:

| Code | Paper | Meaning |
|---|---|---|
| `r` | `L_s` | hexagon/cell side length |
| `s` | `s` | contractility strength |
| `s1` | `s_1` | steric coefficient |
| `gamma` | `γ` | substrate drag |
| `nu` | `ν` | actin nucleation rate |
| `kon` | `a` | total linker nucleation rate |
| `koff` | `λ_0` | linker unbinding rate |
| `De` | `D_e` | linker diffusivity |
| `mu0` | `μ_0` | linker–actin drag |
| `lmax` | `ℓ_M` | max linker extension (snapped to the grid; the snapped value is used) |
| `l0` | `ℓ_N` | nucleation extension width |

`D = b = η = ρ0 = k = 1` by the paper's non-dimensionalization.

### Initial conditions

The `start` scripts seed each cell with a single small Gaussian bump on top of the
uniform state `ρ = ν`. This reproduces the *regime* of each figure, not a specific
realization. The statistics in Fig 3 (and Figs S5–S6) used random initial
configurations (a sum of 20 randomly placed Gaussians per cell) rather than the
single-Gaussian seed used here.
