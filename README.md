### liuhua

I formalize problems from the mathematical literature in Lean 4 and Mathlib, and I write tooling
for checking such formalizations on small machines.

#### Formalized mathematics in Lean 4

Each repository proves, verbatim, statements recorded in
[google-deepmind/formal-conjectures](https://github.com/google-deepmind/formal-conjectures) or
prepared for it: `research solved` results and the lemmas that support them.
The proofs contain no `sorry`, use only the axioms `propext`, `Classical.choice` and
`Quot.sound`, and are accepted by three independent kernels (Lean, NanoDa and con-ron) through
`lake comparator`. They follow the [Palomar Registry](https://palomar-registry.org/)
Challenge/Solution format.

- [green-8-fox-tower](https://github.com/liuhua3251/green-8-fox-tower):
  Ben Green's Open Problem 8 (Fox's linear-height tower bound for Schur's removal problem on
  {1, …, N}, combining Fox's entropy-increment tripartite triangle removal lemma with the
  Král'–Serra–Vena Cayley graph reduction). Registered as
  [PALOMAR-2027-01-02-000076](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-02-000076&version=1).
- [green-90-construction](https://github.com/liuhua3251/green-90-construction):
  Ben Green's Open Problem 90 (constructive direction, Proposition 3.1 of Ma–Tang–Xu,
  arXiv:2605.13454): every positive integer cutoff K(p) = o(log p) admits subsets Aₚ ⊆ ℤ/pℤ with
  asymptotic density 1/2 and uniformly vanishing normalized affine symmetric-difference error.
  Registered as
  [PALOMAR-2027-01-02-000041](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-02-000041&version=1).
- [green-90-obstruction](https://github.com/liuhua3251/green-90-obstruction):
  Ben Green's Open Problem 90 (obstruction, Proposition 2.1 of Ma–Tang–Xu, arXiv:2605.13454):
  for every fixed c > 0 there exists ε > 0 such that for all sufficiently large primes p, every
  cutoff K ≥ c log p and every subset A ⊆ ℤ/pℤ with ||A|/p − 1/2| ≤ ε has normalized maximum
  affine symmetric-difference error strictly exceeding ε. Registered as
  [PALOMAR-2027-01-02-000027](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-02-000027&version=1).
- [green-89-majority-lower-bound](https://github.com/liuhua3251/green-89-majority-lower-bound):
  Ben Green's Open Problem 89 variant (Iyer–Whitmeyer, Lemma 4.11): for c = 1/100 and arbitrarily
  small tolerances ε > 0, the strict majority set in an odd-dimensional binary cube forces every
  ε-codimension-1-stable linear subspace to have codimension at least c / ε. Registered as
  [PALOMAR-2027-01-02-000026](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-02-000026&version=1).
- [diophantine-1-3-8-unique](https://github.com/liuhua3251/diophantine-1-3-8-unique):
  Baker–Davenport (1969) theorem: the Diophantine triple {1, 3, 8} admits no positive integer d
  other than d = 120 making {1, 3, 8, d} a D(1)-quadruple (every pairwise product plus 1 is a
  perfect square). Registered as
  [PALOMAR-2027-01-01-000158](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-01-000158&version=1).
- [descartes-cubefree-lt-seven](https://github.com/liuhua3251/descartes-cubefree-lt-seven):
  Banks–Güloğlu–Nevans–Saidak (2008) theorem: Descartes's spoof odd perfect number
  198585576189 = 3² · 7² · 11² · 13² · 22021 is the unique cube-free Descartes number with fewer
  than seven distinct prime factors. Registered as
  [PALOMAR-2027-01-01-000157](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-01-000157&version=1).
- [erdos-348-complete-deletion](https://github.com/liuhua3251/erdos-348-complete-deletion):
  Erdős Problem 348. For 0 ≤ m < n, a nondecreasing sequence can remain additively complete
  after any m deletions and become incomplete after any n deletions exactly when m ≤ 1.
  Registered as [PALOMAR-2027-01-01-000045](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-01-000045&version=1).
- [erdos-346-graham-fibonacci](https://github.com/liuhua3251/erdos-346-graham-fibonacci):
  Graham's 1964 theorem, a variant of Erdős Problem 346. In every tail of the sequence
  Fₙ − (−1)ⁿ, every sufficiently large integer is a sum of distinct values from that tail.
  Registered as [PALOMAR-2027-01-01-000036](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-01-000036&version=1).
- [mersenne-rotkiewicz-wieferich](https://github.com/liuhua3251/mersenne-rotkiewicz-wieferich):
  Rotkiewicz's 1965 theorem. If infinitely many Mersenne numbers are squarefree,
  then there are infinitely many non-Wieferich primes. Registered as
  [PALOMAR-2027-01-01-000006](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-01-000006&version=1).
- [erdos-834-hypergraph-critical](https://github.com/liuhua3251/erdos-834-hypergraph-critical):
  Erdős Problem 834, Part (ii), hypergraph coloring and combinatorics. Explicit 3-uniform
  hypergraph on 9 vertices with 22 edges, chromatic number 3, edge- and vertex-criticality for
  2-colorability, and minimum vertex degree 7 (Lean 4 / Mathlib `v4.36.0`, accepted by Lean,
  NanoDa and con-ron kernels). Registered as
  [PALOMAR-2026-12-25-000235](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-25-000235&version=1).
- [erdos-902-schutte-tournaments](https://github.com/liuhua3251/erdos-902-schutte-tournaments):
  Erdős Problem 902, graph theory and combinatorics. Erdős's inductive lower bound
  $2^{n+1} - 1 \le f(n)$ for Schütte's tournament property $S_n$, existence of an
  $S_n$-tournament for every $n$ via finite double counting, and the exact value $f(2) = 7$
  witnessed by the Paley tournament on 7 vertices (Lean 4 / Mathlib `v4.36.0`, accepted by
  Lean, NanoDa and con-ron kernels). Registered as
  [PALOMAR-2026-12-25-000197](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-25-000197&version=1).
- [erdos-1090-monochromatic-lines](https://github.com/liuhua3251/erdos-1090-monochromatic-lines):
  Erdős Problem 1090, Ramsey theory and discrete geometry. Every 2-coloring of a sufficiently
  large finite planar point set contains a monochromatic collinear k-set with no extra points of
  the set on its line, proved via Hales–Jewett and an explicit ternary-exponent moment projection
  (Lean 4 / Mathlib `v4.36.0`, accepted by Lean, NanoDa and con-ron kernels). Registered as
  [PALOMAR-2026-12-25-000175](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-25-000175&version=1).
- [erdos-1125-kemperman-monotonicity](https://github.com/liuhua3251/erdos-1125-kemperman-monotonicity):
  Erdős Problem 1125, real analysis and functional inequalities. Kemperman's monotonicity theorem
  for midpoint-convex / Jensen-type inequalities (Lean 4 / Mathlib `v4.36.0`, accepted by Lean,
  NanoDa and con-ron kernels). Registered as
  [PALOMAR-2026-12-25-000171](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-25-000171&version=1).
- [erdos-1127-davies](https://github.com/liuhua3251/erdos-1127-davies):
  Erdős Problem 1127, set theory and discrete geometry. Davies's theorem (1972): assuming the
  continuum hypothesis (𝔠 = ℵ₁), the Euclidean plane ℝ² can be partitioned into countably many
  sets each having pairwise distinct distances, proved via an ω₁-filtration of countable
  square-root-closed subfields without algebraic closures. Registered as
  [PALOMAR-2026-12-20-000011](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-20-000011&version=1).
- [erdos-44-sidon-lower-bound](https://github.com/liuhua3251/erdos-44-sidon-lower-bound):
  Erdős Problem 44, additive combinatorics. Standalone Lean 4 proof of the Bose–Chowla and
  Bertrand-postulate lower bound $f(N) \ge \lfloor \sqrt{N/2} \rfloor$ for Sidon sets,
  linked from [google-deepmind/formal-conjectures#9819](https://github.com/google-deepmind/formal-conjectures/pull/9819).
- [erdos-611-clique-transversal](https://github.com/liuhua3251/erdos-611-clique-transversal):
  Erdős Problem 611, graph theory. The Bollobás–Erdős theorem: if every maximal clique of an
  n-vertex graph has at least n + 3 − 2√n vertices, then one vertex lies in all of them. The
  threshold is sharp, as the complement of the corona of K_m shows. Registered as
  [PALOMAR-2026-12-07-000033](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-07-000033&version=1).
- [erdos-531-folkman-lower-bound](https://github.com/liuhua3251/erdos-531-folkman-lower-bound):
  Erdős Problem 531, Ramsey theory and additive combinatorics. Folkman's theorem, and the
  Erdős–Spencer lower bound F(k) ≥ 2^(c·k²/log k) for the two-colour Folkman number. Registered as
  [PALOMAR-2026-12-03-000031](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000031&version=1).
- [erdos-623-erdos-hajnal](https://github.com/liuhua3251/erdos-623-erdos-hajnal):
  Erdős Problem 623, set theory. The Erdős–Hajnal set-mapping theorem: if ℵ₀ ≤ |X| < ℵ_ω, some
  map f from the finite subsets of X to X has f(A) ∉ A and no infinite independent set. Registered as
  [PALOMAR-2026-12-08-000007](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-08-000007&version=1).
- [oeis-a000224-ordowski](https://github.com/liuhua3251/oeis-a000224-ordowski):
  OEIS A000224, number theory. Closed forms for the number a(n) of squares modulo n at prime
  powers, and Ordowski's conjecture (for n > 1, n² ≡ 1 mod a(n)(a(n) − 1) exactly when n is an
  odd prime) for even n, prime powers and products of two distinct primes. The two-prime case
  ends with a kernel-checked search over 1860 pairs. Registered as
  [PALOMAR-2026-12-08-000056](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-08-000056&version=1).
- [oeis-a080795-minimax-trees](https://github.com/liuhua3251/oeis-a080795-minimax-trees):
  OEIS A080795, enumerative combinatorics. Conjecture 85 of Ralf Stephan's list (2004): the number
  of minimax trees on 2n nodes is 2ⁿ times the number of ordered partitions of a 2n-set into odd
  parts (A006154). Both sequences are defined by the objects that they count; their recurrences and
  generating functions are theorems. As of December 2026 the identity is still listed as a
  conjecture in the paper and in the OEIS; the repository lists two earlier Lean proofs, which take
  the sequences as given by formulas. Registered as
  [PALOMAR-2026-12-07-000032](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-07-000032&version=1).
- [oeis-a091468-alternating-octopi](https://github.com/liuhua3251/oeis-a091468-alternating-octopi):
  OEIS A091468, enumerative combinatorics. Conjecture 86 of Ralf Stephan's list (2004): the number
  of unlabeled alternating octopuses with n black and n white nodes is three times the number of
  necklaces with n black and n white beads, minus two. Octopuses are defined as cycles of tentacles
  and, equivalently, as isomorphism classes of functional digraphs; the proof goes from the objects
  through closed walks and Burnside's lemma, and also gives the whole table A091467 and its
  generating function. The OEIS has listed the formula as proved since August 2026 (Y. Xu, from
  the generating function). Registered as
  [PALOMAR-2026-12-08-000055](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-08-000055&version=1).

#### Tooling

- [palomar-lean-kit](https://github.com/liuhua3251/palomar-lean-kit) (`v0.4.0`): a command-line
  tool, composite GitHub Action, and agent skill for preparing Lean 4 formalizations for the
  Palomar Registry. It scaffolds projects, extracts statements from `formal-conjectures`
  (`extract-fc`), runs serial low-memory checks (`check --full`, `ci-check`), writes `type_of%`
  transfer checks, and implements the registry's submission protocol. Python standard library only.
- [lean-conjecture-radar](https://github.com/liuhua3251/lean-conjecture-radar) (`v0.3.0`): a
  zero-dependency CLI, composite GitHub Action, and single-file searchable HTML dashboard that
  indexes a `formal-conjectures` checkout, ranks Palomar readiness (`readiness`), and cross-checks
  open issues against GitHub PRs, the Palomar Registry and public proof aggregators.
- [lean-dep-lens](https://github.com/liuhua3251/lean-dep-lens) (`v0.1.0`): a zero-dependency
  Lean 4 / Mathlib import graph, cycle (Tarjan), umbrella-import, and transitive proof-taint
  analyzer with Mermaid/DOT/ASCII output, serial build-order planner, and composite GitHub Action.
- [lean-proof-bench](https://github.com/liuhua3251/lean-proof-bench) (`v0.1.0`): a zero-dependency
  Lean 4 build-time, peak RSS memory (macOS & Linux), and multi-kernel `lake comparator`
  benchmarking CLI with regression thresholds, SVG bar charts, and composite GitHub Action.
- [lean-fc-sync](https://github.com/liuhua3251/lean-fc-sync) (`v0.1.0`): a zero-dependency CLI
  and composite GitHub Action to diff, annotate (`@[formal_proof]`), and track multi-repo drift
  between standalone Palomar repositories and `google-deepmind/formal-conjectures`.
- [lean-sorry-tracker](https://github.com/liuhua3251/lean-sorry-tracker) (`v0.1.0`): a
  zero-dependency Lean 4 proof-completion tracker with git-history burndown SVG charts, PR delta
  checks, Shields.io endpoint JSON/SVG badges, and composite GitHub Action.
- [lean-mathlib-audit](https://github.com/liuhua3251/lean-mathlib-audit) (`v0.1.0`): a
  zero-dependency Lean 4.33↔4.36 / Mathlib deprecation & Palomar portability linter (21 rules),
  safe autofixer (`--dry-run`/`--apply`), and composite GitHub Action.
- [lean-ci-matrix](https://github.com/liuhua3251/lean-ci-matrix) (`v0.1.0`): a zero-dependency
  Lean 4 / Palomar GitHub Actions workflow generator, SHA-pin checker, and CI-trap auditor (zero
  PyYAML) with composite GitHub Action.
- [lean-axiom-guard](https://github.com/liuhua3251/lean-axiom-guard) (`v0.1.0`): a
  zero-dependency Lean 4 axiom and trust-escape auditor (`sorry`/`admit`/`native_decide`/custom
  axioms/`unsafe`/`implemented_by`/`extern`/`partial`), `#print axioms` log parser, Palomar
  `comparator.json` validator, baseline differ, SARIF reporter, and composite GitHub Action.
- [lean-doc-coverage](https://github.com/liuhua3251/lean-doc-coverage) (`v0.1.0`): a
  zero-dependency Lean 4 documentation, module-header, Apache-2.0 header, and `@[category]`/`@[AMS]`
  tag coverage tool with broken-reference checks, SVG badge generator, and composite GitHub Action.
- [lean-lakefile-lint](https://github.com/liuhua3251/lean-lakefile-lint) (`v0.1.0`): a
  zero-dependency Lean 4 Lake configuration linter (`lakefile.toml`, `lakefile.lean`,
  `lean-toolchain`, `lake-manifest.json`, Palomar profile, Python 3.9+ TOML subset fallback) with
  SARIF output and composite GitHub Action.
- [lean-toolchain-diff](https://github.com/liuhua3251/lean-toolchain-diff) (`v0.1.0`): a
  zero-dependency Lean 4 toolchain and `lake-manifest.json` (v7–v10) differ, rebuild-impact
  estimator, and Lean `v4.33`–`v4.36` / Mathlib migration scanner with composite GitHub Action.
- [lean-palomar-badge](https://github.com/liuhua3251/lean-palomar-badge) (`v0.1.0`): a
  zero-dependency Palomar Registry verification badge, Shields.io endpoint JSON, light/dark SVG
  summary card, and portfolio table generator (custom YAML subset parser) with composite GitHub Action.
- [lean-proof-stats](https://github.com/liuhua3251/lean-proof-stats) (`v0.1.0`): a
  zero-dependency Lean 4 / Mathlib code, declaration, tactic-histogram, and proof-hotspot analyzer
  with SVG badges and composite GitHub Action.

#### Upstream contributions to google-deepmind/formal-conjectures

- [#8743](https://github.com/google-deepmind/formal-conjectures/pull/8743) *(merged)*: Erdős Problem
  531, the two-colour Folkman number, with Folkman's theorem and the Erdős–Spencer and
  Balogh–Eberhard–Narayanan–Treglown–Wagner bounds as solved variants.
- [#8764](https://github.com/google-deepmind/formal-conjectures/pull/8764): Erdős Problem 623,
  recorded as open and independent of ZFC, with the Erdős–Hajnal theorem below ℵ_ω linked as a
  solved variant via [PALOMAR-2026-12-08-000007](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-08-000007&version=1).
- [#8765](https://github.com/google-deepmind/formal-conjectures/pull/8765): Hadamard matrices,
  Williamson matrices and the Williamson conjecture, which fails at order 35.
- [#9006](https://github.com/google-deepmind/formal-conjectures/pull/9006): Green's Open
  Problem 11, on sets of integers with no 3-term progression whose common difference is a square
  minus one or a prime minus one, with the Altman–Sawhney and Tao–Teräväinen bounds as solved
  variants.
- [#9025](https://github.com/google-deepmind/formal-conjectures/pull/9025): Stephan's conjecture
  on minimax trees (OEIS A080795 and A006154), defined combinatorially with proved small-case
  enumerations (closed under upstream OEIS policy `#9132`; full proof registered as
  [PALOMAR-2026-12-07-000032](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-07-000032&version=1)).
- [#9054](https://github.com/google-deepmind/formal-conjectures/pull/9054) *(merged)*: Joel David
  Hamkins's superstable-pattern question for Conway's Game of Life (MathOverflow 132687), with
  kernel-checked finite-board transitions showing the 2×2 block is not superstable.
- [#9055](https://github.com/google-deepmind/formal-conjectures/pull/9055): proof of the
  four-cycle branch of Written on the Wall II Conjecture 133 and sharpness on the Petersen graph,
  accompanied by an exhaustive census of all 143,128 connected C₄-free graphs up to order 12.
- [#9122](https://github.com/google-deepmind/formal-conjectures/pull/9122): Stephan's conjecture
  on unlabeled alternating octopuses (OEIS A091467 and A091468), defined combinatorially with
  kernel-checked small-case enumerations (closed under upstream OEIS policy `#9132`; full proof
  registered as [PALOMAR-2026-12-08-000055](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-08-000055&version=1)).
- [#9129](https://github.com/google-deepmind/formal-conjectures/pull/9129): Stephan's conjecture
  on flip edges between zonotopal tilings of the unary zonotope of codimension three (OEIS
  A060621), with kernel-checked tilings and flip counts up to dimension two.
- [#9164](https://github.com/google-deepmind/formal-conjectures/pull/9164): Green's Open
  Problem 8, on quantitative bounds for the arithmetic removal lemma for sum-free sets, with
  Green's qualitative lemma, the Fox / Král'–Serra–Vena tower bound and the Behrend-type lower
  bound as solved variants.
- [#9170](https://github.com/google-deepmind/formal-conjectures/pull/9170): Green's Open
  Problem 20, on finite-logarithmic density bounds for multidimensional Szemerédi configurations
  (squares in finite vector spaces and integer grids, and 3D corners), deriving the qualitative
  integer-grid bound from Erdős Problem 658 alongside the Jaber–Liu–Lovett–Ostuni–Sawhney and
  Peluse bounds.
- [#9165](https://github.com/google-deepmind/formal-conjectures/pull/9165) *(merged)*: Green's Open
  Problem 67, on Waring's problem for polynomials over finite fields, recording Sawin's uniform
  linear bound together with the Liu–Wooley and Hase-Liu bounds and the prime-field question for
  k < p < 2k.
- [#9176](https://github.com/google-deepmind/formal-conjectures/pull/9176): Green's Open
  Problem 79, on O(n log n) total-variation mixing of random walks on random generators of the
  alternating group A_n, with Dixon's random generation theorem and a proved finite counting lower
  bound.
- [#9171](https://github.com/google-deepmind/formal-conjectures/pull/9171): Green's Open
  Problem 80, formalizing computable bounds in the Breuillard–Green–Tao structure theorem for
  approximate groups alongside the qualitative theorem and the K = 1 subgroup case.
- [#9177](https://github.com/google-deepmind/formal-conjectures/pull/9177): Green's Open
  Problem 83, formalizing the inverse Littlewood problem via Bloom–Green Conjecture 6.1 on signed
  sums of arithmetic progressions, alongside the McGehee–Pigno–Smith / Konyagin lower bound and
  interval asymptotics.
- [#9169](https://github.com/google-deepmind/formal-conjectures/pull/9169): Green's Open
  Problem 89, on subspace density stability in binary vector spaces across codimension-one
  subspaces, with Manners' exponential bound and the Iyer–Whitmeyer majority lower bound as solved
  variants.
- [#9166](https://github.com/google-deepmind/formal-conjectures/pull/9166): Green's Open
  Problem 90, formalizing the Ma–Tang–Xu o(log p) threshold for almost affine invariant subsets of
  prime fields of asymptotic density 1/2.
- [#9192](https://github.com/google-deepmind/formal-conjectures/pull/9192) *(merged)*: Kourovka
  Notebook Problem 1.20, on groups whose lattice of normal subgroups is first-order definable in
  the lattice of all subgroups, with Dedekind groups, simple groups and groups of order pq settled
  and S₃ shown not to be such a group.
- [#9701](https://github.com/google-deepmind/formal-conjectures/pull/9701) *(merged)*: finiteness
  of minimal primes in every base via Higman's lemma (`Wikipedia/MinimalPrime`).
- [#9690](https://github.com/google-deepmind/formal-conjectures/pull/9690): Vitushkin's
  conjecture on analytic capacity, Favard length and pure unrectifiability, recording the
  Mattila–Melnikov–Verdera, David, Tolsa and Jones–Murai results alongside the remaining open
  positive-Favard-length direction.
- [#9691](https://github.com/google-deepmind/formal-conjectures/pull/9691): Open Quantum Problem
  39, on whether POVMs lower the steering threshold below projective measurements for two-qubit
  and higher-dimensional Werner states.
- [#9692](https://github.com/google-deepmind/formal-conjectures/pull/9692): Open Quantum Problem
  26, on pure-qubit projective vs. general quantum bounds (Vértesi–Pál and Masanes) and proper
  tight Bell inequalities without quantum violation (Almeida et al. GYNI and the bipartite open case).
- [#9693](https://github.com/google-deepmind/formal-conjectures/pull/9693): Open Quantum Problem
  24, on secret-key distillation from entangled states and PPT bound entanglement via LOCC and
  private states.
- [#9818](https://github.com/google-deepmind/formal-conjectures/pull/9818): Erdős Problem 712,
  Katona–Nemetz–Simonovits averaging and convergence proof for the hypergraph Turán density
  limit.
- [#9819](https://github.com/google-deepmind/formal-conjectures/pull/9819): Erdős Problem 44,
  linking the Sidon set lower bound in
  [erdos-44-sidon-lower-bound](https://github.com/liuhua3251/erdos-44-sidon-lower-bound).
- Issues [#8744](https://github.com/google-deepmind/formal-conjectures/issues/8744) (WOWII
  conjectures 189 and 199: no counterexample on at most 11 vertices) and
  [#8766](https://github.com/google-deepmind/formal-conjectures/issues/8766) (OEIS/224,
  Ordowski's conjecture: proved cases and a search for squarefree n).
