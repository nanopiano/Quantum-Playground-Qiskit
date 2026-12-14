# Quantum Protocols in Qiskit: Superdense Coding, Teleportation & Grover's Search

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)
[![Qiskit](https://img.shields.io/badge/Qiskit-2.x-6929C4)](https://qiskit.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Three foundational quantum algorithms, implemented from scratch in **Qiskit**, verified on the **Aer simulator**, and analysed step by step: circuit diagrams, state vectors in Dirac notation, Bloch-sphere views, measurement histograms, and the **cybersecurity implications** (Grover vs. AES).

Every notebook is committed **with its outputs**, so you can read the full results on GitHub without running anything.

> Built for *CSEC 559 – Quantum Computing for Cybersecurity* (RIT Dubai, Spring 2026), Group 3.

---

## Results at a glance

| # | Project | What it shows | Result (Aer simulator) |
|---|---|---|---|
| 01 | [Superdense Coding](01-superdense-coding/) | Send **2 classical bits with 1 qubit** using a shared Bell pair | All four messages `00`, `01`, `10`, `11` recovered in **1024/1024** shots |
| 02 | [Quantum Teleportation](02-quantum-teleportation/) | Move a qubit state using entanglement + 2 classical bits, with real mid-circuit classical control | `\|0⟩` and `\|1⟩` received correctly in **1024/1024** shots |
| 03 | [Grover's Search](03-grovers-search/) | Find 1 of 8 items in ~√N steps, then relate it to breaking AES | Target found **95.3 %** (`010`) and **95.0 %** (`011`) vs. **94.5 %** theory |

## Repository layout

```
quantum-protocols-qiskit/
├── README.md                          <- you are here (the only README)
├── 01-superdense-coding/
│   ├── superdense_coding.ipynb        code + saved outputs
│   ├── code_explanation.md            what each part of the code does
│   ├── output_explanation.md          what the results and figures mean
│   ├── security_analysis.md           security reading of the protocol
│   └── images/
├── 02-quantum-teleportation/          same four files + images/
├── 03-grovers-search/                 same four files + images/
├── requirements.txt
└── LICENSE
```

| Folder | Code explanation | Output explanation | Security analysis |
|---|---|---|---|
| **01 Superdense Coding** | [code](01-superdense-coding/code_explanation.md) | [output](01-superdense-coding/output_explanation.md) | [security](01-superdense-coding/security_analysis.md) |
| **02 Quantum Teleportation** | [code](02-quantum-teleportation/code_explanation.md) | [output](02-quantum-teleportation/output_explanation.md) | [security](02-quantum-teleportation/security_analysis.md) |
| **03 Grover's Search** | [code](03-grovers-search/code_explanation.md) | [output](03-grovers-search/output_explanation.md) | [security](03-grovers-search/security_analysis.md) |

## Security takeaways

| Protocol | Security-relevant finding |
|---|---|
| Superdense coding | The in-flight qubit looks random on its own (nothing leaks), but there is **no integrity**: one Pauli gate on the qubit silently changes the message. Trust rests on the pre-shared Bell pair. |
| Teleportation | The two classical bits are uniformly random and reveal nothing, but they must travel over an **authenticated channel**; a flipped bit gives Bob a wrong state with no warning. No-cloning protects the state in transit. |
| Grover's search | Quadratic speedup turns AES-128 into about 64-bit quantum security and AES-256 into about 128-bit. Symmetric crypto is **weakened, not broken**; use longer keys. |

## Skills demonstrated

- **Quantum circuit design** in Qiskit: Bell states, Bell-basis measurement, multi-controlled phase oracles, amplitude amplification
- **Dynamic circuits**: classically controlled gates with `if_test` (teleportation corrections)
- **Linear-algebra verification**: Dirac-notation derivations checked against simulated state vectors
- **Visualisation**: circuit drawings, Bloch spheres, measurement histograms
- **Result validation**: measured Grover success rate compared with the closed-form theory `sin²((2r+1)θ)`
- **Security reasoning**: Grover's quadratic speedup and what it means for AES-128 / AES-256

---

## The "bit flip" gotcha: Qiskit prints bits in reverse (little-endian)

The single most common source of "my circuit is wrong" in Qiskit is not a bug in the circuit; it is **bit ordering**. Qiskit is **little-endian**: **qubit 0 is the rightmost character** of every printed bitstring, ket and histogram label.

So if Alice's qubit is qubit 0 and she sends `10`, the raw printed result is **`01`**. The two characters look swapped, but the physics is right. Only the *display order* differs.

| Where it appears | What Qiskit does | How this repo handles it |
|---|---|---|
| **Superdense coding** | Alice = qubit 0 ends up on the *right* of the printed string, so sending `10` prints `01` | `qc.reverse_bits()` before running, so the histogram reads in message order (Alice's bit first) |
| **Teleportation** | Classical registers declared `c0, c1, cb` print as `cb c1 c0`; qubits print as `\|q2 q1 q0⟩` | Bob's result is read from the **first field** (`cb`) of each key |
| **Grover's search** | Bitstrings are `\|q2 q1 q0⟩`, so target `010` means q2=0, q1=1, q0=0 | The oracle X-flips the qubits whose **reversed** target bit is `0` (for `010`: q0 and q2) |

Why this matters: the symmetric messages `00` and `11` look right even if the order is wrong, so a test using only those can hide the problem. `01` and `10` expose it immediately. Always test with an asymmetric input.

---

## How to run

**Google Colab (easiest):** open any notebook → *Runtime → Run all*. The first cell installs Qiskit (about 30 s).

**Locally:**

```bash
git clone https://github.com/<your-username>/quantum-protocols-qiskit.git
cd quantum-protocols-qiskit
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

## Key takeaways

1. **Entanglement is a resource.** Superdense coding and teleportation both spend one shared Bell pair, and trade classical and quantum bits in opposite directions (1 qubit → 2 bits, versus 2 bits → 1 qubit).
2. **Phase carries information.** In superdense coding, the Z gate changes no measurement probability by itself, yet it encodes a bit that Bob's decoding turns into a definite outcome.
3. **Quantum speedups are quadratic, not magic.** Grover gives √N, which weakens but does not break symmetric crypto; doubling the key length restores the margin.
4. **Always check measurement conventions.** See the bit-ordering section above.

## Credits

Group 3, CSEC 559: Farida Emam, Lana Al Tajer, Nadeen Ahmad, Farkh Leka Hashimy, Sara Zako.
Repository maintained by **[Your Name]**. Licensed under the [MIT License](LICENSE).

## References

- IBM Quantum Learning, *Grover's algorithm*: https://quantum.cloud.ibm.com/learning/en/modules/computer-science/grovers
- N. Jadhav, *Understanding Superdense Coding*, Geek Culture, 2021.
- W. Almobaideen, *QC – Ch3*, lecture slides, RIT, Spring 2026.
