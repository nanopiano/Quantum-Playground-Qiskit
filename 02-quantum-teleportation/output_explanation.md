# Quantum Teleportation: Output Explanation

Notebook: [`quantum_teleportation.ipynb`](quantum_teleportation.ipynb) (all outputs are saved inside it)

## Final results

| Sent | Bob measured | Shots | Match |
|---|---|---|---|
| `\|0⟩` | `0` | 1024 | ✔ |
| `\|1⟩` | `1` | 1024 | ✔ |

| Teleporting `\|0⟩` | Teleporting `\|1⟩` |
|---|---|
| ![](images/histogram_0.png) | ![](images/histogram_1.png) |

Each histogram has a single bar: Bob's qubit matched the original in **every one of 1024 shots**, even though Alice's two measurement bits vary from shot to shot. The code adds up the outcomes over Alice's bits and shows Bob's bit alone.

## Stage-by-stage circuits

After the Bell pair is created between Alice (`q1`) and Bob (`q2`):

![After entanglement](images/circuit_after_entanglement.png)

After the encoding step (`CNOT` Charlie → Alice, then `H` on Charlie):

![After encoding](images/circuit_after_encoding.png)

Final circuit for `|1⟩`. After the barrier, Alice's two measurements feed the two `If` boxes, which apply `X` and `Z` to Bob's qubit only when the corresponding classical bit is 1:

![Final circuit for |1⟩](images/circuit_final_1.png)

## Why every shot works: the algebra

Before Alice measures, regroup the three-qubit state by her outcomes `(c0 c1)`. For an input `α|0⟩ + β|1⟩` it equals

```
½ [ |00⟩(α|0⟩ + β|1⟩)
  + |01⟩(α|1⟩ + β|0⟩)
  + |10⟩(α|0⟩ − β|1⟩)
  + |11⟩(α|1⟩ − β|0⟩) ]
```

| Alice measures `(c0 c1)` | Bob holds | Correction | Result |
|---|---|---|---|
| `00` | `α\|0⟩ + β\|1⟩` | none | ✔ |
| `01` | `α\|1⟩ + β\|0⟩` | `X` | ✔ |
| `10` | `α\|0⟩ − β\|1⟩` | `Z` | ✔ |
| `11` | `α\|1⟩ − β\|0⟩` | `X` then `Z` | ✔ |

All four outcomes are equally likely, which is why Alice's bits look random while Bob always ends up correct.

For the two tested states:
- **`|0⟩`** (α=1, β=0): Bob ends with `|0⟩` and measures `0` every time.
- **`|1⟩`** (α=0, β=1): the Hadamard on Charlie gives `H|1⟩ = (|0⟩ − |1⟩)/√2`, which creates the sign differences between branches; the `Z` correction removes them, and Bob measures `1` every time.

## What the output does not prove

- Only `|0⟩` and `|1⟩` were teleported. Because the protocol is linear, success on both extends to superpositions in theory, but a superposition such as `|+⟩` was not measured here.
- Bob's measurement in the computational basis cannot see phase errors, so the `|0⟩` and `|1⟩` tests are weaker evidence for the `Z` correction than they would be for `|+⟩`.
- The simulation is noiseless, so 100 % is the expected ideal.

## Bit-ordering note on the output

Each raw result key reads `cb c1 c0`. The notebook keeps only the first field (Bob's bit) and sums over the others.
