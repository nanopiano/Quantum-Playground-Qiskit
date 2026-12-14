# Grover's Search: Output Explanation

Notebook: [`grover_search.ipynb`](grover_search.ipynb) (all outputs are saved inside it)

## Printed results (1024 shots each)

```
N = 8, M = 1  ->  optimal iterations r = 2

Target |010>: 976 / 1024  = 95.312 %   (theory 94.531 %)
Target |011>: 973 / 1024  = 95.020 %   (theory 94.531 %)
```

| Target | Hits | Measured | Theory |
|---|---|---|---|
| `\|010⟩` | 976 | **95.31 %** | 94.53 % |
| `\|011⟩` | 973 | **95.02 %** | 94.53 % |

| Target `\|010⟩` | Target `\|011⟩` |
|---|---|
| ![](images/histogram_010.png) | ![](images/histogram_011.png) |

Raw counts for `|010⟩`: `{'010': 976, '111': 10, '101': 9, '100': 9, '110': 8, '000': 5, '011': 5, '001': 2}`. Raw counts for `|011⟩`: `{'011': 973, '101': 11, '110': 9, '001': 9, '111': 8, '000': 5, '010': 7, '100': 2}`.

## Interpreting the numbers

**It works.** A blind guess succeeds with probability 1/8 = 12.5 %. After two Grover iterations the target is found about 95 % of the time, roughly 7.6 times better.

**It matches theory.** With `θ = arcsin(√(1/8)) ≈ 0.3614`, the success probability after 2 iterations is `sin²(5θ) ≈ 94.53 %`. Measured values are 0.5–0.8 percentage points above this. With 1024 shots the standard error is about `√(0.945·0.055/1024) ≈ 0.7 %`, so the gap is ordinary sampling noise. Re-running gives slightly different numbers (the original homework runs gave about 94.3 % and 94.2 %).

**Why not 100 %?** The ideal iteration count is 2.22, not an integer. Two iterations stop slightly before the peak, leaving about 5.5 % spread over the other seven states, which is why each wrong state shows up around 5–11 times in 1024 shots.

## What the circuits show

Oracle for `|010⟩`: `X` on `q0` and `q2` (the zero bits), the `H · CCX · H` block, then the same `X` gates again.

![Oracle for 010](images/circuit_oracle_010.png)

After the first diffusion step (`H`, `X`, `H·CCX·H`, `X`, `H` on all qubits):

![Diffusion for 010](images/circuit_diffusion_010.png)

Full circuit for `|011⟩` (two iterations and measurement). Only the placement of the oracle's `X` gates differs from the `|010⟩` circuit:

![Final circuit for 011](images/circuit_final_011.png)

## Targets `010` vs `011`

| | `010` | `011` |
|---|---|---|
| Bits as `q2 q1 q0` | `0 1 0` | `0 1 1` |
| Qubits that are `0` | `q0`, `q2` | `q2` |
| `X` gates in the oracle | on `q0` and `q2` | on `q2` only |
| Result | 95.31 % | 95.02 % |

The two results are equal within sampling noise, confirming that the oracle construction works for any target.

## Bit-ordering note on the output

Histogram labels such as `010` follow Qiskit's `q2 q1 q0` order, which is the same order used to define the target, so the label and the target match directly.
