# Superdense Coding: Security Analysis

> The notebook is a noiseless simulation with no adversary. This document applies the results to a security setting; it goes beyond what the code itself tests.

## Setting

Alice and Bob share a Bell pair in advance. Alice encodes two bits on her half and sends that **one qubit** to Bob. An eavesdropper, Eve, can observe or tamper with the qubit in transit.

## 1. Confidentiality: what Eve learns from the transmitted qubit alone

For all four messages, the qubit Alice sends is in the **maximally mixed state** `I/2` when considered on its own. This is the same fact the empty Bloch spheres display in the notebook.

- If Eve captures only the in-flight qubit, her measurement result is uniformly random whatever the message was, so she learns **nothing** about the two bits.
- The message is stored in the **joint** state of both qubits (which Bell state it is), and only someone holding both halves can read it.

So, unlike a classical channel where intercepting the signal means reading the message, intercepting this qubit alone is useless.

## 2. Where it breaks

| Threat | Why it works | Defence |
|---|---|---|
| **Compromised entanglement distribution** | If Eve supplied the Bell pair, or holds Bob's half, she holds the other side of the joint state and can decode as Bob does | Authenticated, verified entanglement distribution (e.g. testing a sample of pairs with a Bell-type test); trusted source |
| **Man-in-the-middle** | Eve can intercept Alice's qubit and pass Bob a qubit she prepared | Authentication of the quantum and classical channels |
| **Undetected tampering (no integrity)** | The four Bell states are all valid code words. If Eve applies `X` or `Z` to the in-flight qubit, Bob decodes a different, valid-looking message with probability 1. An `X` changes the message's second bit; a `Z` changes the first | Add authentication on top (a MAC over the decoded bits, or quantum authentication codes from the research literature); do not treat the protocol as integrity-protected |
| **Intercept and measure** | Measuring the in-flight qubit gives Eve random output and destroys the entanglement, so Bob's decoding is random | Detectable only if the parties check for it (known test messages, error-rate monitoring) |

## 3. Why Eve cannot just copy the qubit

The **no-cloning theorem** forbids copying an unknown quantum state, so Eve cannot keep a copy of the qubit and forward the original undisturbed. Any interference leaves a trace, but only if the parties look for it.

## 4. Practical constraints

- **Pre-shared entanglement is the real cost.** Sending one qubit for two bits only works because a Bell pair was distributed earlier. The security of the protocol rests on how that pair was created, stored and verified.
- **Quantum memory.** Holding a half Bell pair until the message is ready needs coherence time; decoherence degrades the pair and the decoding.
- **Hardware.** The simulator gives 100 %; real devices will not.

## 5. Takeaways for a security reader

1. Superdense coding gives **confidentiality of the in-flight qubit** for free (it looks random on its own).
2. It gives **no integrity or authentication**. A single Pauli gate on the qubit changes the message.
3. Its security depends on **trusted, authenticated distribution of the Bell pair**.
4. It is a building block in quantum-networking research, not a standalone secure channel.
