# 2D Geodesic Flow-Integral Transport Passage & Integral-Data X-Ray Tensor Tomography in Lean 4

Standalone Lean 4 (`v4.36.0`) + Mathlib formalization closing the geodesic flow-integral transport
passage and proving true integral-data geodesic X-ray injectivity for scalars, symmetric 2-tensors
(Pestov–Uhlmann 2005), and arbitrary-order symmetric $m$-tensors (Paternain–Salo–Uhlmann 2013) on
non-positively curved ($K \le 0$) conformal squares $([-L/2, L/2]^2, e^{2\mu(x,y)}(dx^2 + dy^2))$,
with zero `sorry` and strictly standard Lean axioms (`propext`, `Classical.choice`, `Quot.sound`).

## Main Theorems (`Palomar/Challenge.lean`)

1. `geodesic_flow_transport_solution_of_vanishing_xray` — Constructs a global $C^3$, $2\pi$-periodic, Pestov-admissible transport solution $u$ solving $X_\mu u = -F$ everywhere on $\mathbb{R}^3$ directly from vanishing geodesic line integrals $\int_{-T}^T F(\varphi_t(p))\,dt = 0$ (zero assumed transport solution, zero corner kinks).
2. `geodesic_xray_injective_integral_data_2D` — Scalar geodesic X-ray injectivity from vanishing geodesic integrals on non-positively curved ($K \le 0$) conformal squares.
3. `pestov_uhlmann_2tensor_xray_injective_integral_data_2D` — Pestov–Uhlmann (2005) symmetric 2-tensor solenoidal geodesic X-ray injectivity from vanishing geodesic integrals, recovering a $C^3$ potential 1-form $(w_0, w_1)$ vanishing on $\partial([-L/2, L/2]^2)$ with $f = d^s_\mu w$.
4. `paternain_salo_uhlmann_tensor_xray_integral_data_2D` — Paternain–Salo–Uhlmann (2013) arbitrary-order $m$-tensor geodesic X-ray Fourier-degree bound directly from vanishing geodesic integrals.
5. `flat_metric_satisfies_flow_hypotheses` — Explicit non-vacuity witness on the flat metric $\mu \equiv 0$ (escape time $T = 3L + 1$).
6. `hypConfFactor_satisfies_flow_hypotheses` — Explicit genuinely curved non-vacuity witness on $\mu_\varepsilon(x, y) = \varepsilon \log(1 + x^2 + y^2)$ ($0 < \varepsilon \le 1/4$), with everywhere strictly negative Gaussian curvature $K < 0$ on $[-L/2, L/2]^2$.

## Verification

```bash
python3 check.py
lake build Palomar.Challenge
```

## References

1. L. Pestov and G. Uhlmann, *Two dimensional compact simple Riemannian manifolds are boundary distance rigid*, Annals of Mathematics **161** (2005), no. 2, 1093–1110, [doi:10.4007/annals.2005.161.1093](https://doi.org/10.4007/annals.2005.161.1093).
2. G. P. Paternain, M. Salo, and G. Uhlmann, *Tensor tomography on surfaces*, Inventiones mathematicae **193** (2013), no. 1, 229–247, [doi:10.1007/s00222-012-0432-1](https://doi.org/10.1007/s00222-012-0432-1).

## License

Apache License 2.0 (see `LICENSE`, `NOTICE`, and `LICENSE.atlas`). Author: Skyler Niedzielski.
