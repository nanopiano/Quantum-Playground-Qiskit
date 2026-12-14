# Superdense Coding: Code Explanation

Notebook: [`superdense_coding.ipynb`](superdense_coding.ipynb)

The notebook defines **one function, `run_superdense(message)`**, and calls it four times (`00`, `01`, `10`, `11`). Only Alice's encoding gate(s) change between runs.

## 1. Setup

```python
from qiskit import QuantumCircuit, QuantumRegister
from qiskit.quantum_info import Statevector
from qiskit.visualization import plot_bloch_multivector, plot_histogram
from qiskit.primitives import StatevectorSampler

SHOTS = 1024
```

| Import | Why it is used |
|---|---|
| `QuantumCircuit`, `QuantumRegister` | Build the 2-qubit circuit and name the qubits `Alice` and `Bob` |
| `Statevector` | Take exact snapshots of the quantum state after each step (Dirac notation) |
| `plot_bloch_multivector`, `plot_histogram` | Bloch spheres per qubit and the final measurement histogram |
| `StatevectorSampler` | Runs the circuit `SHOTS` times and returns counts |

## 2. Encoding table

```python
ENCODING = {
    "00": [],            # identity: no gate
    "01": ["x"],
    "10": ["z"],
    "11": ["z", "x"],    # Z first, then X
}
```

This dictionary is the whole "message → gate" mapping. Each value is a list of gate names applied in order to Alice's qubit. Using a dictionary means the protocol code never needs an `if` for each message.

## 3. `show_stage(title, qc, psi)`

A display helper. At each protocol step it shows the circuit so far, the state vector in LaTeX Dirac notation (`psi.draw(output="latex")`) and one Bloch sphere per qubit. It makes the notebook readable as a step-by-step derivation.

## 4. `run_superdense(message)`, step by step

| Step | Code | What it does |
|---|---|---|
| Registers | `alice = QuantumRegister(1, "Alice")`, `bob = QuantumRegister(1, "Bob")` | Two qubits, both start in `\|0⟩`; naming them labels the circuit drawing |
| **A** Initial | `psi0 = Statevector(qc)` | Snapshot of `\|00⟩` before any gate |
| **B** Entangle | `qc.h(0)`, `qc.cx(0, 1)` | Hadamard puts Alice's qubit in superposition; CNOT copies the correlation to Bob, giving `(\|00⟩ + \|11⟩)/√2` |
| **C** Encode | `for gate in ENCODING[message]: getattr(qc, gate)(0)` | Looks up the gates for the message and applies them to qubit 0 (Alice) only; `getattr(qc, "x")` is the same as `qc.x` |
| **D** Decode | `qc.cx(0, 1)`, `qc.h(0)` | Bob undoes the entangling step in reverse order; this turns each Bell state into one computational-basis state |
| **E** Measure | `qc.measure_all()` | Adds a classical register `meas` and measures both qubits |
| Reorder | `readable_circuit = qc.reverse_bits()` | See the bit-ordering note below |
| Run | `StatevectorSampler().run([readable_circuit], shots=SHOTS)` | Executes 1024 shots |
| Read | `result[0].data.meas.get_counts()` | Dictionary such as `{'10': 1024}` |

The function returns `counts`, which the next cell collects into a `results` dictionary.

## 5. Summary cell

```python
received = max(counts, key=counts.get)
```

For each message it picks the most frequent outcome as "received", prints it next to the sent message, and marks ✔ if they match.

## Bit ordering

Qiskit is little-endian: qubit 0 (Alice) prints on the **right**. `reverse_bits()` flips both the qubit and the classical-bit order, so the printed string reads in message order. Without it, sending `10` would print `01` and vice versa; `00` and `11` would look fine either way.
