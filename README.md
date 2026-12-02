### liuhua

I formalize solved problems from the mathematical literature in Lean 4 and Mathlib, and I
write tooling for checking such formalizations on small machines.

#### Formalized mathematics in Lean 4

Each repository proves, verbatim, statements recorded in
[google-deepmind/formal-conjectures](https://github.com/google-deepmind/formal-conjectures):
`research solved` results and the lemmas that support them.
The proofs contain no `sorry`, use only the axioms `propext`, `Classical.choice` and
`Quot.sound`, and are accepted by three independent kernels (Lean, NanoDa and con-ron) through
`lake comparator`. They follow the [Palomar Registry](https://palomar-registry.org/)
Challenge/Solution format.

- [erdos-611-clique-transversal](https://github.com/liuhua3251/erdos-611-clique-transversal):
  Erdős Problem 611, graph theory. The Bollobás–Erdős theorem: if every maximal clique of an
  n-vertex graph has at least n + 3 − 2√n vertices, then one vertex lies in all of them. The
  threshold is sharp, as the complement of the corona of K_m shows.
- [erdos-531-folkman-lower-bound](https://github.com/liuhua3251/erdos-531-folkman-lower-bound):
  Erdős Problem 531, Ramsey theory and additive combinatorics. Folkman's theorem, and the
  Erdős–Spencer lower bound F(k) ≥ 2^(c·k²/log k) for the two-colour Folkman number.
- [erdos-623-erdos-hajnal](https://github.com/liuhua3251/erdos-623-erdos-hajnal):
  Erdős Problem 623, set theory. The Erdős–Hajnal set-mapping theorem: if ℵ₀ ≤ |X| < ℵ_ω, some
  map f from the finite subsets of X to X has f(A) ∉ A and no infinite independent set.
- [oeis-a000224-ordowski](https://github.com/liuhua3251/oeis-a000224-ordowski):
  OEIS A000224, number theory. Closed forms for the number a(n) of squares modulo n at prime
  powers, and Ordowski's conjecture (for n > 1, n² ≡ 1 mod a(n)(a(n) − 1) exactly when n is an
  odd prime) for even n, prime powers and products of two distinct primes. The two-prime case
  ends with a kernel-checked search over 1860 pairs.

#### Tooling

- [palomar-lean-kit](https://github.com/liuhua3251/palomar-lean-kit): a command-line tool and
  agent skill for preparing Lean 4 formalizations for the Palomar Registry. It scaffolds
  projects, runs the registry's checks locally one Lean process at a time (for 8 GB machines),
  writes `type_of%` transfer checks against formal-conjectures, and implements the registry's
  submission protocol. Python standard library only.

#### Upstream contributions to google-deepmind/formal-conjectures

- [#8743](https://github.com/google-deepmind/formal-conjectures/pull/8743): Erdős Problem 531,
  the two-colour Folkman number, with Folkman's theorem and the Erdős–Spencer and
  Balogh–Eberhard–Narayanan–Treglown–Wagner bounds as solved variants.
- [#8764](https://github.com/google-deepmind/formal-conjectures/pull/8764): Erdős Problem 623,
  recorded as independent of ZFC, with the Erdős–Hajnal theorem below ℵ_ω as a solved variant.
- [#8765](https://github.com/google-deepmind/formal-conjectures/pull/8765): Hadamard matrices,
  Williamson matrices and the Williamson conjecture, which fails at order 35.
- [#9006](https://github.com/google-deepmind/formal-conjectures/pull/9006): Green's Open
  Problem 11, on sets of integers with no 3-term progression whose common difference is a square
  minus one or a prime minus one, with the Altman–Sawhney and Tao–Teräväinen bounds as solved
  variants.
- Issues [#8744](https://github.com/google-deepmind/formal-conjectures/issues/8744) (WOWII
  conjectures 189 and 199: no counterexample on at most 11 vertices) and
  [#8766](https://github.com/google-deepmind/formal-conjectures/issues/8766) (OEIS/224,
  Ordowski's conjecture: proved cases and a search for squarefree n).
