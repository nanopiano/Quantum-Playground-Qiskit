# Quantum Teleportation: Code Explanation

Notebook: [`quantum_teleportation.ipynb`](quantum_teleportation.ipynb)

The notebook defines **one function, `run_teleportation(state)`**, and runs it for `|0⟩` and `|1⟩`. The only difference between the two runs is the state-preparation step.

## 1. Setup

```python
from qiskit import QuantumCircuit, QuantumRegister, ClassicalRegister
from qiskit.quantum_info import Statevector
from qiskit.visualization import plot_histogram
from qiskit_aer import AerSimulator

SHOTS = 1024
```

| Import | Why it is used |
|---|---|
| `QuantumRegister`, `ClassicalRegister` | Separate named registers for each person's qubit and each classical bit |
| `Statevector` | Exact state snapshots in Dirac notation (before any measurement) |
| `AerSimulator` | Needed instead of a plain sampler because the circuit has **mid-circuit measurement and classically controlled gates** |

## 2. Registers

```python
char_q  = QuantumRegister(1, "q0")   # Charlie: the state to teleport
alice_q = QuantumRegister(1, "q1")   # Alice: sender
bob_q   = QuantumRegister(1, "q2")   # Bob: receiver
c0 = ClassicalRegister(1, "c0")      # Alice's measurement of q0
c1 = ClassicalRegister(1, "c1")      # Alice's measurement of q1
cb = ClassicalRegister(1, "cb")      # Bob's final measurement
```

Giving each classical bit its **own register** is what allows `if_test` to condition a gate on exactly one bit.

## 3. `show_stage(title, qc)`

Draws the circuit so far and prints `Statevector.from_instruction(qc)` in Dirac notation. It is used after each unitary step to show the state evolving.

## 4. `run_teleportation(state)`, step by step

| Step | Code | What it does |
|---|---|---|
| **A** Prepare | `if state == 1: qc.x(char_q[0])` | `\|0⟩` is the default; `\|1⟩ = X\|0⟩` |
| **B** Entangle | `qc.h(alice_q[0])`, `qc.cx(alice_q[0], bob_q[0])` | Creates the Bell pair shared by Alice and Bob |
| **C** Encode | `qc.cx(char_q[0], alice_q[0])`, `qc.h(char_q[0])` | Bell-basis rotation on Charlie's qubit and Alice's half |
| **D** Alice measures | `qc.measure(char_q[0], c0[0])`, `qc.measure(alice_q[0], c1[0])` | Produces two classical bits; barriers separate the stages in the drawing |
| **E** Bob corrects | `with qc.if_test((c1[0], 1)): qc.x(bob_q[0])` then `with qc.if_test((c0[0], 1)): qc.z(bob_q[0])` | **Dynamic circuit**: the gate runs only if the stored classical bit equals 1 |
| Bob measures | `qc.measure(bob_q[0], cb[0])` | Reads out the teleported state |

### Correction rule

| Alice's bit | Bob's correction |
|---|---|
| `c1 = 1` | `X` |
| `c0 = 1` | `Z` |

`X` is applied first, then `Z`, which matches the derivation in the output explanation.

## 5. Running and post-processing

```python
sim = AerSimulator()
result = sim.run(qc, shots=SHOTS).result()
counts = result.get_counts(qc)
```

Result keys have the form `'cb c1 c0'` (one field per register, space separated). Alice's two bits are random; only Bob's bit matters, so the code merges counts over her bits:

```python
bob_only = {}
for bitstring, v in counts.items():
    cb_bit = bitstring.split()[0]          # first field = cb
    bob_only[cb_bit] = bob_only.get(cb_bit, 0) + v
```

The function returns `bob_only`, which the summary cell compares against the state that was sent.

## Bit ordering

Qiskit prints classical registers in reverse declaration order, so with `c0, c1, cb` declared in that order, each key reads `cb c1 c0`. That is why Bob's result is the **first** field. Quantum states are likewise printed as `|q2 q1 q0⟩` (Bob, Alice, Charlie).
