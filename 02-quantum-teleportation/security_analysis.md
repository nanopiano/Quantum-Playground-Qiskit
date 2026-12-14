# Quantum Teleportation: Security Analysis

> The notebook is a noiseless simulation with no adversary. This document applies the results to a security setting; it goes beyond what the code itself tests.

## Setting

Alice and Bob share a Bell pair. Alice wants Bob to receive an unknown qubit state. She measures, sends **two classical bits** to Bob, and he applies a correction. An eavesdropper, Eve, can listen to or tamper with the classical channel and may interfere with the entanglement distribution.

## 1. Confidentiality: what the channel carries

- The quantum state **never travels through the channel**. Only two classical bits do.
- Those bits are uniformly random for any input state (each of the four outcomes has probability ¼, as the algebra in the output explanation shows). Eve intercepting `c0, c1` learns **nothing** about `α` and `β`.
- Without Bob's half of the Bell pair, the classical bits alone cannot reconstruct the state.

## 2. Threats and defences

| Threat | Effect | Defence |
|---|---|---|
| **Tampering with the classical bits** | If Eve flips `c0` or `c1`, Bob applies the wrong correction and receives the state with an extra `Z` or `X`: a wrong state, with no error signal | **Authenticated classical channel** (e.g. message authentication codes) |
| **Dropping or delaying the bits** | Bob cannot finish; his qubit stays in a random-looking state | Reliable, authenticated delivery; timeouts |
| **Compromised Bell pair** | If Eve prepared the pair or is entangled with Bob's half, she can obtain information and Bob's fidelity drops | Verified entanglement distribution; entanglement purification and testing |
| **Man-in-the-middle on the pair** | Eve entangles separately with each party and relays | Authentication; checking entanglement quality before use |
| **Cloning the state in transit** | Not possible | The **no-cloning theorem** protects the state |

## 3. What the no-cloning theorem buys you

Teleportation moves a state rather than copying it. Alice's measurement destroys her copy while Bob's qubit is reconstructed, so there is never a moment with two copies. Nothing travels faster than light: Bob cannot decode until Alice's classical bits arrive, so the classical channel remains the bottleneck (and the attack surface).

## 4. The security-relevant role of teleportation

Teleportation is the basic operation behind **quantum repeaters and quantum networks**, where it carries quantum states over links that would otherwise lose them. Securing such a network depends on:

1. Authenticated classical communication between nodes
2. Verified, high-quality entanglement
3. Honest reporting of measurement results

## 5. Limits of this demonstration

- No adversary and no noise are modelled.
- Only `|0⟩` and `|1⟩` were tested, and every shot succeeded because the simulator is ideal.
- On real hardware, imperfect entanglement lowers fidelity, and parties need ways to tell noise from an attack.

## 6. Takeaways for a security reader

1. The two classical bits are random and leak nothing about the state.
2. The weak point is the **integrity of the classical channel**: a flipped bit gives Bob a wrong state silently.
3. Trust in the **entangled pair** is the other foundation.
4. No-cloning prevents an eavesdropper from keeping a copy of the state.
