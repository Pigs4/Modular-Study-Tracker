# Transient Conduction · Mass Diffusion · Convection: interactive simulators

Dark-mode, in-browser simulators for transport-phenomena Exam 2: Incropera *Fundamentals of Heat and Mass Transfer*, Chapters 5, 6, and 14.

**Live site:** https://pigs4.github.io/transient-conduction-diffusion-convection/

| # | Simulator | Topics |
|---|---|---|
| 1 | [Lumped capacitance](1_lumped_capacitance.html) | Bi check and L_c for walls, cylinders, spheres, cubes, and prisms; radiation, heater pads, generation, split surfaces, cladding; exact internal profile and one-term solution when Bi ≥ 0.1 |
| 2 | [Semi-infinite solid & transient diffusion](2_semi_infinite_and_transient_diffusion.html) | erf solutions for constant T_s, constant flux, convection, and h → ∞; carburizing with Arrhenius D; penetration depth; time-to-reach finder |
| 3 | [Steady mass diffusion](3_steady_diffusion.html) | Wall, cylinder, sphere, and tapered stopper; solubility, Henry's law, and gas-phase boundary values; two species at once; evaporation column (moving medium) |
| 4 | [Convection boundary layer](4_convection_boundary_layer.html) | h(x) and h̄ from a given T(x,y); τ_s, C_f, δ, δ_t, h_m; flat-plate laminar/turbulent trends |

Each page is a single self-contained HTML file. Equations are rendered with [KaTeX](https://katex.org) from a CDN, so they need an internet connection.

Arrows move in the direction of heat or species flux, with their speed and density scaled to its local magnitude. Color shows temperature, and dot density shows concentration.
