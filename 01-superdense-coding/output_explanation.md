# Superdense Coding: Output Explanation

Notebook: [`superdense_coding.ipynb`](superdense_coding.ipynb) (all outputs are saved inside it)

## Final results

| Sent | Received | Shots | Match |
|---|---|---|---|
| `00` | `00` | 1024 | ✔ |
| `01` | `01` | 1024 | ✔ |
| `10` | `10` | 1024 | ✔ |
| `11` | `11` | 1024 | ✔ |

Every message arrives in **all 1024 shots** (probability 1). There is only one bar in each histogram:

| `00` | `01` | `10` | `11` |
|---|---|---|---|
| ![](images/histogram_00.png) | ![](images/histogram_01.png) | ![](images/histogram_10.png) | ![](images/histogram_11.png) |

This is expected on an ideal simulator: the decoding circuit maps each Bell state to exactly one basis state, so there is no randomness left.

## What the state evolution shows

| Stage | State (Dirac notation) | What to look at |
|---|---|---|
| ψ0 initial | `\|00⟩` | Both Bloch arrows point up (`\|0⟩`) |
| ψ1 after entanglement | `(\|00⟩ + \|11⟩)/√2` | Both Bloch spheres are **empty** |
| ψ2 after Alice encodes | depends on message (table below) | Spheres still empty |
| ψ3 after Bob decodes | `\|message⟩` | Arrows reappear |

| Message | ψ2 after encoding |
|---|---|
| `00` | `(\|00⟩ + \|11⟩)/√2` |
| `01` | `(\|01⟩ + \|10⟩)/√2` |
| `10` | `(\|00⟩ − \|11⟩)/√2` |
| `11` | `(\|10⟩ − \|01⟩)/√2` (global phase aside) |

The four ψ2 states are the four orthogonal **Bell states**, which is why Bob can distinguish them with certainty.

Circuit after the entanglement step:

![Bell pair circuit](images/bell_pair_circuit.png)

### Reading the Bloch spheres

After entanglement, each qubit on its own is in a maximally mixed state, so its Bloch vector has length zero and no arrow is drawn. The empty spheres are not a plotting problem; they are the visual signature of entanglement. After decoding, the two qubits are in a product state again, so definite arrows return:

| After entanglement | After decoding message `11` (both qubits → `\|1⟩`) |
|---|---|
| ![](images/bloch_after_entanglement.png) | ![](images/bloch_after_decoding_11.png) |

### Why `Z` still carries a message

`Z` changes only the **sign** between `|00⟩` and `|11⟩`. Measurement probabilities stay ½ / ½ at that point, so the information sits in the relative phase. Bob's `CNOT` and `H` convert that phase difference into a bit you can measure. Worked example for message `10`:

```
Z⊗I on (|00⟩+|11⟩)/√2  →  (|00⟩ − |11⟩)/√2
CNOT                    →  (|00⟩ − |10⟩)/√2  =  |−⟩|0⟩
H on first qubit        →  |1⟩|0⟩  =  |10⟩   (probability 1)
```

## Final circuit (message `11`)

Bell pair → `Z`, `X` on Alice → `CNOT`, `H` on Bob's decoding step → measurement.

![Final circuit, message 11](images/circuit_11.png)

## Bit-ordering note on the output

The histograms read in message order (Alice's bit first) because the notebook reverses the bit order before measuring. The raw Qiskit order would show `01` and `10` swapped.

## Limits of these results

The simulation is noiseless, so a perfect 1024/1024 does not predict real-hardware accuracy, where gate and decoherence errors would add wrong outcomes.
