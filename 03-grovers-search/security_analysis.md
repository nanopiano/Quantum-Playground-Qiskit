# Grover's Search: Security Analysis

Grover's algorithm is the quantum algorithm with the most direct effect on **symmetric** cryptography. This notebook is a 3-qubit toy (8 states); this document explains what the same idea means for real key sizes.

## 1. The core result

| | Classical brute force | Grover |
|---|---|---|
| Search of `N` possibilities | `O(N)` (about `N/2` on average) | `O(√N)` |
| `n`-bit key (`N = 2ⁿ`) | `O(2ⁿ)` | `O(2^(n/2))` |

Quantum search provides a **quadratic** speedup, not an exponential one. That is the whole story for security: key strength is roughly **halved in bits**.

## 2. Effect on AES

| Cipher | Classical effort (average) | Grover effort | Effective quantum security |
|---|---|---|---|
| AES-128 | about 2¹²⁷ guesses | about 2⁶⁴ operations | about 64 bits |
| AES-256 | about 2²⁵⁵ guesses | about 2¹²⁸ operations | about 128 bits, still strong |

- **AES-128** drops to roughly 64-bit security against an idealised quantum attacker.
- **AES-256** keeps about 128 bits and remains comfortable.

## 3. How the toy relates to a real attack

| In this notebook | Against AES |
|---|---|
| `N = 8` states, `n = 3` qubits | `N = 2¹²⁸` (or `2²⁵⁶`) keys, `n` = key length |
| Oracle flags the bitstring equal to a known target | Oracle must run the **whole cipher** on a known plaintext/ciphertext pair in superposition and flag the key that reproduces the ciphertext |
| 2 iterations, about 95 % success | about `(π/4)·2⁶⁴` iterations for AES-128 |
| Circuit of a few gates | Very deep circuits of error-corrected logical qubits |

The structure of the code is the same (superposition, oracle, diffusion, measure); the cost of the oracle is what makes the real attack hard.

## 4. Why Grover is "partial" rather than catastrophic

- Grover **does not exploit any weakness in AES**. It speeds up exhaustive key search and nothing else.
- This differs from **Shor's algorithm**, which breaks RSA and elliptic-curve cryptography at the mathematical level and requires replacing those schemes entirely.
- Grover's threat is handled by **longer keys**: doubling the key length restores the original security level (AES-128 → AES-256).

## 5. Practical caveats

- **Grover is inherently sequential.** Splitting the work over `k` machines gives only about a `√k` speedup, not `k`, so parallelising an attack does not help as it does classically.
- **Deep circuits need fault tolerance.** Running about 2⁶⁴ sequential iterations of an AES circuit requires an enormous number of error-corrected logical operations, so the effective cost is much higher than the headline number suggests.
- **Standards bodies treat AES-128 as acceptable for now** for these reasons, while long-lived secrets are still best protected with AES-256.

## 6. Other targets of the same speedup

Grover also applies to any problem that can be framed as search with a checkable answer, for example:

- **Hash preimage search:** an `n`-bit hash preimage costs about `2^(n/2)` quantum operations.
- **Password or PIN search:** the quadratic gain also applies, and the number of candidate secrets matters most.

## 7. Recommendations

1. Use **AES-256** for data that must stay secret for many years.
2. Keep symmetric keys at least 256 bits and hash outputs long enough that half their length is still adequate.
3. Do not confuse the two threats: **Grover** (reduce key length impact, use longer keys) versus **Shor** (replace public-key cryptography with post-quantum schemes).

## 8. Takeaways for a security reader

1. Grover gives a **square-root** speedup on exhaustive search; the 3-qubit run (about 95 % vs 12.5 % for a blind guess) shows the amplitude-amplification effect at small scale.
2. Symmetric crypto is **weakened, not broken**, and the fix is a larger key.
3. Real attacks are limited by oracle depth, sequential execution and error correction.
