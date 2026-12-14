# Grover's Search: Code Explanation

Notebook: [`grover_search.ipynb`](grover_search.ipynb)

One function, `run_grover(target)`, builds, draws, simulates and scores the full circuit for either target (`010` or `011`). The oracle and diffusion are separate helper functions.

## 1. Setup and parameters

```python
SHOTS = 1024
N_QUBITS = 3
N = 2 ** N_QUBITS                                   # 8 basis states
M = 1                                               # one marked state
ITERATIONS = round(math.pi / 4 * math.sqrt(N / M))  # = 2
```

The optimal number of Grover iterations is `r ≈ (π/4)·√(N/M)`. With `N = 8`, `M = 1` this is 2.22, which rounds to **2**. Printed output: `N = 8, M = 1 -> optimal iterations r = 2`.

| Import | Why it is used |
|---|---|
| `transpile` | Prepares the circuit for the simulator backend |
| `Aer.get_backend("qasm_simulator")` | Shot-based simulator, like a real device returning counts |
| `plot_histogram` | Count histogram of the results |
| `math` | Iteration count and theoretical success probability |

## 2. `oracle(qc, qb, target)`: marks the target with a −1 phase

```python
zero_qubits = [i for i, bit in enumerate(reversed(target)) if bit == "0"]

for i in zero_qubits:  qc.x(qb[i])      # 1) map target onto |111>
qc.h(qb[2]); qc.ccx(qb[0], qb[1], qb[2]); qc.h(qb[2])   # 2) CCZ
for i in reversed(zero_qubits): qc.x(qb[i])             # 3) undo the X gates
```

1. **Map the target onto `|111⟩`.** A controlled-phase gate can only flag the all-ones state, so every qubit that is `0` in the target is flipped with `X`. `reversed(target)` is used because Qiskit is little-endian (see below).
2. **`H · CCX · H` on `q2` equals a CCZ gate.** It applies a `−1` phase to `|111⟩` and does nothing to the other seven states. After step 1, `|111⟩` corresponds to the target.
3. **Undo the `X` gates** so every other basis state returns to its original label.

Net effect: `O|target⟩ = −|target⟩`, and `O|x⟩ = |x⟩` for all other `x`.

For target `010` the zero bits are on `q0` and `q2`, so those two get `X` gates; for `011` only `q2` does. This is the only code difference between the two targets.

## 3. `diffusion(qc, qb)`: amplitude amplification

```python
qc.h(qb); qc.x(qb)
qc.h(qb[2]); qc.ccx(qb[0], qb[1], qb[2]); qc.h(qb[2])
qc.x(qb); qc.h(qb)
```

This is a reflection of all amplitudes about their **mean**. The oracle makes the target's amplitude negative (below the mean), so the reflection pushes it up well above the others. Every iteration of oracle followed by diffusion rotates the state vector a fixed angle toward the target.

## 4. `run_grover(target)`, step by step

| Step | Code | What it does |
|---|---|---|
| Registers | `QuantumRegister(3, "q")`, `ClassicalRegister(3, "c")` | 3 qubits, 3 classical bits |
| 1 | `qc.h(qb)` | Uniform superposition of all 8 states (amplitude `1/√8` each) |
| 2–3 | `for i in range(1, ITERATIONS + 1): oracle(...); diffusion(...)` | Two Grover iterations; `show_stage` draws the circuit after each oracle and each diffusion |
| 4 | `qc.measure(qb, cb)` | Measure all qubits |
| 5 | `transpile(...)`, `simulator.run(compiled, shots=SHOTS)` | Run 1024 shots on Aer |
| Score | `counts.get(target, 0) / sum(counts.values()) * 100` | Percentage of shots that hit the target |
| Theory | `theta = asin(sqrt(M/N))`, `sin((2r+1)·theta)**2 * 100` | Closed-form success probability for comparison |

The function prints the counts, the measured percentage, the theoretical percentage, and plots the histogram.

## 5. Summary cell

Loops over the `results` dictionary and prints a table of hits, measured percentage and theory for each target.

## Bit ordering

Qiskit prints `|q2 q1 q0⟩`, so the target string `010` means `q2 = 0, q1 = 1, q0 = 0`. `qubit i holds target[::-1][i]`, which is exactly what `enumerate(reversed(target))` computes. Reading the string left to right when placing `X` gates would aim the oracle at the wrong state.
