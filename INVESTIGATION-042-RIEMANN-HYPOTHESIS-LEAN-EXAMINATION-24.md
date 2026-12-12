# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-24

# The Complete Dependency Map: From Analytic Construction to the Riemann-Hypothesis Endpoint

Research field: analytic number theory / automorphic representation theory / theta correspondence / arithmetic geometry / Galois representations / formal verification

Source archive: `tamnd/riemann-lean`

Pinned source revision examined by the preceding records: `54f24d40f22dda515b978dfacfb3164991d30317`

Related records: 042-RH-01 through 042-RH-23.

Purpose: Consolidate the mathematical architecture already reconstructed in the preceding records into one dependency map. This record is a navigation and classification layer. It does not claim a new proof, a fresh Lean build, a transitive axiom result, or an independent kernel replay.

---

## 1. The question this map answers

The question is no longer merely, “Where is the theorem named `riemannHypothesis`?”

The question is:

**What chain of mathematical constructions and theorem packages does the formal development use to reach that declaration, what does each major branch contribute, and where does the available evidence stop?**

The map must preserve three different kinds of statement:

1. **Mathematical dependency:** a theorem or construction is used to establish another theorem.
2. **Source-level construction:** the inspected Lean files contain a proof term or explicit package construction for the stated result.
3. **Verification status:** the exact pinned project has or has not been compiled and checked by the prescribed trust procedures.

These are related, but none is a substitute for another.

## 2. The top-level route

The endpoint identified in 042-RH-19 is:

```
Main.riemannHypothesis
        ↑
      rhOfAll
        ↑
Formalism.VW.rh_of_every
        ↑
UpperTheory.EveryCharacter
```

The formalization does not attack the critical-line statement by a single isolated estimate. It first establishes right-half-plane nonvanishing for every Dirichlet character, with the stated exception for the trivial character at (s=1):

[
\forall N,\;\chi\;\;\forall s\in\mathbb C,\quad
\Re(s)>\tfrac12\;\land\;(\chi\ne 1\;\lor\;s\ne1)
\Longrightarrow L(\chi,s)\ne0.
]

The Riemann-hypothesis conclusion for the zeta function is then obtained by specialization and the functional equation. The final deduction is comparatively short; the central burden lies in the universal character nonvanishing theorem.

This is the first major architectural distinction: **the endpoint is reached through a stronger family of nonvanishing statements, not by treating the Riemann zeta function in isolation.**

## 3. The central bridge: from theta lift to every character

The records identify the following route:

```
Theta-lift existence (TLiftK)
          ↓
Galois representation row (Row0b)
          ↓
Automorphic window (VWin)
          ↓
EveryCharacter
          ↓
RiemannHypothesis
```

The exact theorem names and applications are recorded in 042-RH-19 and 042-RH-21.

### 3.1 The theta-lift branch

The theorem `galoisRepresentations_of_thetaLift` uses the theta-lift property together with the geometric realization input to construct the required Galois row.

The theta-lift property `TLiftK` is supplied by the construction culminating in `tLift_holds_k` and `tLift_of_tools_k`.

The target is not merely a nonzero function. The lift package asserts the existence of an automorphic representation on the target unitary group with the required automorphy, archimedean weight, and local compatibility properties.

### 3.2 The nonvanishing mechanism inside the lift

The source-level reconstruction in 042-RH-20 identifies the principal sequence:

1. Establish the dimension threshold from the height-integrability requirement and the geometric lower bound.
2. Construct the original Weil pair and select a nonzero matching archimedean vector.
3. Use the Rallis identity to relate a theta-lift pairing to a global integral.
4. Assume the lift vanishes and derive the corresponding vanishing integral.
5. Choose a finite set of places and construct local bump functions.
6. Use the coefficient datum to obtain a nonzero identity contribution and support control.
7. Use the tail estimate to make the contribution outside the selected integral region strictly smaller.
8. Apply the Schur-step identity and the Haar decomposition to obtain the contradiction.
9. Conclude that a suitable finite Schwartz function gives a nonzero theta lift.
10. Establish the remaining representation properties needed for the `TLiftK` package.

The important logical point is that nonvanishing is not inferred from the existence of a theta expression. It is obtained through a controlled contradiction using a nonzero local coefficient, support restrictions, a strict tail inequality, and the Rallis pairing.

## 4. The analytic and representation-theoretic foundation beneath the lift

The earlier records 042-RH-01 through 042-RH-18 examine the lower construction layers. Their findings can be grouped as follows.

### 4.1 Weil representation and model construction

The source records trace the construction of the original Weil representation from lattice-vacuum data, Heisenberg representation structure, and the required model identifications.

The representation is then transported to the adelic Schwartz model through an injective theta-transform identification and preservation of the relevant image space.

### 4.2 Doubling and coefficient construction

The doubling package constructs the auxiliary representation and diagonal functional used to recover the required global coefficient. The doubled Weil representation, box-section identity, stabilizer and compactness data, and coefficient transformation laws are part of this branch.

### 4.3 Fourier analysis and Poisson summation

The Poisson identity is developed through elementary archimedean and finite-adelic tensor components and then extended to the relevant Schwartz–Bruhat space. Coordinate identifications and integral covariance connect this identity to the theta and Siegel–Weil calculations.

### 4.4 Eisenstein and Siegel–Weil bridge

The analytic branch includes absolute convergence, domain independence, unfolding, continuation, special-value evaluation, and the finite Siegel–Weil identity used by the Rallis argument.

These are not decorative preliminaries. They supply the analytic equalities, convergence conditions, and normalization facts required for the nonvanishing argument.

The individual records should be consulted for the exact theorem names, source files, hypotheses, and proof steps. This summary is a dependency map, not a replacement for those source examinations.

## 5. The parallel arithmetic and geometric branch

The theta-lift theorem is not the only input needed by the Galois row.

042-RH-22 traces the outer inputs and distinguishes several packages.

### 5.1 Geometric realization

The geometric flag realization is constructed from a weight-one geometric realization theorem, which applies a finite-etale Lefschetz fixed-point correspondence theorem.

At the inspected package level, the geometric input is constructed by a Lean theorem application. Its deeper theorem dependencies still require their own transitive audit.

### 5.2 Crystalline and representation-theoretic inputs

The `Inp` package is explicitly assembled from theorem results covering representation-theoretic rigidity, duality, admissibility, finite-length properties, Langlands exhaustion, the Zelevinsky polynomial property, generic unitary dual data, and strong transfer.

The package is then used with the core theorem to produce the larger `CoreAll` condition needed by the Galois row.

The correct description is: **constructed at the inspected package level; its full transitive provenance is not thereby certified.**

### 5.3 Local-global compatibility

The local-global branch combines spherical/unlinked-support compatibility with local compatibility at Iwahori-fixed places. The source identifies local Langlands/reciprocity existence, local lifts, inertia and fixed-vector arguments, torus conversion, and de Rham descent as dependencies.

### 5.4 Finite-field and automorphic inputs

The Green regular-character condition is constructed from finite-field character theory and a regular-character theorem package.

The automorphic window assembles local representation-theoretic results, global automorphic inputs, Galois-row information, CM/abelian data, reciprocity, and related theorems.

The same caution applies throughout: an explicit Lean proof term at one package boundary does not by itself settle the provenance or axioms of every theorem below that boundary.

## 6. Dependency classification

The architecture should be read using the following classifications.

| Classification | Meaning | Example in this investigation |
|---|---|---|
| Constructed in inspected source | A named theorem or structure is explicitly built by a proof term at the inspected level | `Tools_k`, `TLiftK`, the theta nonvanishing argument, `Row0b` |
| Derived by theorem application | A result follows by applying an identified theorem to supplied inputs | Geometric realization from the finite-etale Lefschetz theorem |
| Supplied by a theorem package | A required result enters from another established package | Local Langlands/reciprocity and other outer inputs |
| Transitive provenance not closed | The package is identified, but its entire dependency/axiom ancestry has not been audited | The broad `Inp`, automorphic, and literature packages |
| Verification not established | The required execution or independent check has not been produced | Full build, axiom report, independent replay |

Do not collapse these categories into a binary “proved/not proved” label. They answer different questions.

## 7. The trust boundary remains a separate branch

042-RH-23 audited the verification gate and recorded three distinct requirements:

1. Full build using the pinned Lean toolchain and Mathlib revision.
2. Actual transitive axiom output for the RH theorem and the named intermediate declarations.
3. Independent kernel replay of the resulting proof artifacts.

The required order is:

```
Pinned full build
      ↓
Actual transitive axiom report
      ↓
Independent kernel replay
```

The previous source-level records do not supply these outputs. Successful source-manifest or text-scan workflows are narrower checks and must not be reported as a full theorem build.

**Current status carried forward:** the full build, the prescribed axiom report, and the independent kernel replay were not established by the evidence recorded in 042-RH-23. No later success is claimed in this record.

## 8. What the architecture map now establishes—and what it does not

### Established at the source-inspection level

- The formal RH endpoint is reached through universal Dirichlet L-function nonvanishing.
- The nonvanishing theorem is connected to an automorphic window and a Galois representation row.
- The Galois row uses both a theta-lift construction and a geometric realization branch.
- The theta-lift package contains a substantial Rallis-based nonvanishing mechanism.
- The lift depends on a large analytic and representation-theoretic foundation.
- Additional crystalline, local-global, finite-field, and automorphic theorem packages support the outer branch.
- The repository's own verification requirements remain distinct from source-level reconstruction.

### Not established by this map

- A successful full build of the pinned project.
- The actual transitive axiom set of `riemannHypothesis`.
- Independent kernel replay.
- That every external or imported theorem package has been independently re-proved in this archive.
- A new proof of the Riemann Hypothesis by this investigation.
- Any claim that GUA-W supplies a mathematical proof of the theorem.

## 9. The next work should be evidence-driven

The architecture is now sufficiently mapped to begin a disciplined cross-examination rather than another high-level retelling.

The next technical questions are:

1. Can each major theorem-package boundary be assigned a complete dependency manifest?
2. Which imported theorem packages have independently inspectable source and verification evidence?
3. Which theorem declarations are on the actual transitive dependency path to `riemannHypothesis`, rather than merely adjacent in the repository?
4. Can the exact dependency closure be generated and compared with the source-level map?
5. Can the pinned build, axiom report, and independent replay be obtained on an adequately provisioned environment?

A dependency should be called part of the proof path only when the source or build evidence establishes that relationship. Proximity in a directory or a shared topic is not enough.

## 10. Source register

The following records contain the detailed source inspections underlying this map:

- [042-RH-01](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-01.md) — RH statement and first reduction.
- [042-RH-02](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-02.md) — universal L-function nonvanishing and dependencies.
- [042-RH-03](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-03.md) — theta-lift existence target.
- [042-RH-04](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-04.md) — construction of the theta-lift theorem.
- [042-RH-05](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-05.md) — nonvanishing mechanism.
- [042-RH-06](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-06.md) — local bump functions and coefficient datum.
- [042-RH-07](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-07.md) — doubling method.
- [042-RH-08](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-08.md) — construction of the doubling package.
- [042-RH-09](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-09.md) — paired Weil representation.
- [042-RH-10](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-10.md) — overall RH formalization architecture.
- [042-RH-11](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-11.md) — Galois gateway and GUA-W comparison.
- [042-RH-12](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-12.md) — `IsLift`, theta integral, and dimension threshold.
- [042-RH-13](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-13.md) — nonzero theta transform.
- [042-RH-14](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-14.md) — Rallis bridge.
- [042-RH-15](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-15.md) — doubling identity.
- [042-RH-16](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-16.md) — hidden inputs behind doubling.
- [042-RH-17](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-17.md) — original Weil representation construction.
- [042-RH-18](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-18.md) — analytic leaves beneath Siegel–Weil.
- [042-RH-19](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-19.md) — actual RH endpoint.
- [042-RH-20](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-20.md) — complete theta-lift nonvanishing mechanism.
- [042-RH-21](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-21.md) — theta-lift/Galois/character bridge.
- [042-RH-22](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-22.md) — outer dependency ledger.
- [042-RH-23](INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-23.md) — full-build, axiom, and independent replay gate.

**Companion GUA-W investigation:** [Investigation 084 — Testing GUA-W Against a Formal Mathematical Proof Architecture](https://github.com/JimmydaSciencePreacher/GUA-W-Language-of-Creation/blob/main/investigations/084-TESTING-GUA-W-AGAINST-A-FORMAL-MATHEMATICAL-PROOF-ARCHITECTURE.md).

---

**Stopping rule:** This record maps the architecture already examined. It does not promote source-level understanding into formal verification. The next claim must be supported by a newly inspected dependency, an executed build/check, or an independently reviewable artifact.
