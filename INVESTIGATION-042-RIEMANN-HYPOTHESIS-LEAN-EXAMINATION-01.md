# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-01

# The First Reduction in the Lean Proof of the Riemann Hypothesis

**Subject:** The mathematical structure of Alpöge's Lean formalization  
**Record type:** Source examination and mathematical reconstruction  
**Source archive:** `tamnd/riemann-lean`, a public mirror identifying its contents as the 20 November 2026 release  
**Source revision examined:** `54f24d40f22dda515b978dfacfb3164991d30317`  
**Primary files:** `Main.lean`, `Supplements/Kernels/MainTheorems.lean`, `Formalism/GammaFactorNonvanishing/CritLine.lean`, `Formalism/GammaFactorNonvanishing/RhOfRight.lean`  
**Status:** First reduction examined; central nonvanishing theorem not yet examined  
**Relationship to Investigation 042:** Mathematical case study. No biblical correspondence is presumed.

---

## 1. Research question

**What is the first mathematical reduction beneath the Lean theorem labelled `riemannHypothesis`, and what does that reduction actually establish?**

We are not beginning by asking whether the proof resembles GUA-W. We are beginning by reading the theorem, following its dependencies, and translating one proved result into ordinary mathematical language.

The governing rule remains:

**The Map must record what the evidence actually witnesses, not what AI expects a connection to mean.**

## 2. Source record

The examined source files are part of the public mirror `tamnd/riemann-lean`. Its README identifies the Lean source as the original 20 November 2026 release, unchanged, and provides source hashes and a file manifest. The repository's `docs/STRUCTURE.md` gives the top-level dependency route.

The relevant source declarations are:

- `lean/src/Main.lean`
- `lean/src/Supplements/Kernels/MainTheorems.lean`
- `lean/src/Formalism/GammaFactorNonvanishing/CritLine.lean`
- `lean/src/Formalism/GammaFactorNonvanishing/RhOfRight.lean`

The mathematical definition of `RiemannHypothesis` is in Mathlib, not invented in the Alpöge source file. The pinned Mathlib source examined here is:

`Mathlib/NumberTheory/LSeries/RiemannZeta.lean`, revision `6b0789bdeca4439e9192d3df66ab39fc02d7494d`.

This distinction matters: the theorem's name is not our evidence for what it proves. Its formal type is.

## 3. What the formal statement says

Mathlib defines the Riemann Hypothesis as:

```lean
def RiemannHypothesis : Prop :=
  ∀ (s : ℂ) (_ : riemannZeta s = 0)
    (_ : ¬∃ n : ℕ, s = -2 * (n + 1))
    (_ : s ≠ 1), s.re = 1 / 2
```

In mathematical language:

For every complex number (s), if:

1. the Riemann zeta function is zero at (s);
2. (s) is not one of the trivial zeros at the negative even integers; and
3. (s) is not equal to 1;

then the real part of (s) is exactly (1/2).

The formal statement therefore concerns the location of the nontrivial zeros of the zeta function in the complex plane.

**Textual/formal observation:** This is the definition to which the Lean theorem is required to provide a proof. It is not a paraphrase supplied by an AI explanation.

## 4. The first reduction: prove nonvanishing to the right

The source declaration is:

```lean
theorem Formalism.VW.rh_of_right
  (hz : ∀ s : ℂ,
    1 / 2 < s.re → s ≠ 1 → riemannZeta s ≠ 0) :
  RiemannHypothesis := by
  unfold RiemannHypothesis
  intro s hs htriv hs1
  rcases lt_trichotomy s.re (1 / 2) with hlt | heq | hgt
  ...
```

This theorem does **not** prove the required nonvanishing premise. It assumes it as `hz`.

Its result is a reduction:

**If the zeta function has no zeros to the right of the critical line, apart from the separately excluded point (s=1), then every nontrivial zero in the critical strip must lie on the critical line.**

The proof divides the possible real parts into three exhaustive cases.

### Case A — The zero is on the critical line

If (operatorname{Re}(s)=1/2), the required conclusion is already satisfied.

### Case B — The zero is to the right

If (1/2<operatorname{Re}(s)), the assumed nonvanishing statement `hz` directly contradicts the premise that (zeta(s)=0).

This case uses the zero-free half-plane assumption.

### Case C — The zero is to the left

If (operatorname{Re}(s)<1/2), then:

[
operatorname{Re}(1-s)=1-operatorname{Re}(s)>1/2.
]

The functional equation relates (zeta(s)) and (zeta(1-s)). In the form used by the pinned Mathlib source:

[
zeta(1-s)
=
2(2pi)^{-s}Gamma(s)
cosleft(rac{pi s}{2}ight)zeta(s).
]

The Lean proof checks that the factors multiplying (zeta(s)) are nonzero for the candidate under examination. The exclusions in the formal statement matter here: the proof uses them to rule out the exceptional cases associated with the pole and the trivial zeros.

If (zeta(s)=0), the functional equation then gives (zeta(1-s)=0). But (1-s) lies to the right of the critical line, where `hz` says the zeta function cannot vanish. Contradiction.

Therefore a nontrivial zero cannot lie to the left either.

**Result of this reduction:** Under the right-half-plane nonvanishing assumption, every nontrivial zero has real part (1/2).

This is a mathematically meaningful reduction. It is not yet the difficult nonvanishing result on which the reduction depends.

## 5. How this reduction connects to the headline theorem

The next source declaration is:

```lean
theorem Formalism.VW.rh_of_every
  (h : UpperTheory.EveryCharacter) : RiemannHypothesis :=
  Formalism.VW.rh_of_right fun s hs hs1 => by
    have := h 1 (1 : DirichletCharacter ℂ 1) s hs (Or.inr hs1)
    rwa [LFunction_modOne_eq] at this
```

The code takes the general statement about Dirichlet characters and applies it to the trivial character modulo 1. It then uses the identity connecting that character's (L)-function to the Riemann zeta function.

The top-level theorem is assembled as follows:

```lean
theorem allChi : UpperTheory.EveryCharacter :=
  UpperTheory.FinalTheorems.everyCharacter

theorem rhOfAll : RiemannHypothesis :=
  Formalism.VW.rh_of_every allChi

theorem riemannHypothesis : RiemannHypothesis := rhOfAll
```

The chain therefore exposes the central task that remains for the next record:

**Establish `UpperTheory.EveryCharacter`: nonvanishing for the relevant Dirichlet (L)-functions in the half-plane (operatorname{Re}(s)>1/2), with the stated exception.**

The source map says this result is assembled through the automorphic-arithmetic and theta-correspondence portions of the archive. We have not yet traced those declarations or independently reconstructed their mathematics. We must not skip ahead and pretend that this first reduction explains the central argument.

## 6. What is established by this first examination?

### Established from the source and formal statement

1. Mathlib's formal statement of RH requires every nontrivial zero of (zeta(s)) to have real part (1/2).
2. The Lean source proves a conditional reduction from right-half-plane nonvanishing to RH.
3. The reduction uses the trichotomy of the real part of a complex number.
4. The left-half-plane case is reflected to the right by the zeta functional equation.
5. The top-level RH theorem obtains the required zeta nonvanishing by specializing the Dirichlet (L)-function statement to the trivial character modulo 1.
6. The difficult remaining input at this point is `UpperTheory.EveryCharacter`.

### Not established by this record

1. This record does not prove `UpperTheory.EveryCharacter`.
2. It does not reconstruct the theta-lift, automorphic, Galois-representation, or arithmetic arguments.
3. It does not independently rebuild or re-run the complete Lean archive.
4. It does not establish that every mathematical idea suggested by a declaration's name is the actual mathematical role of that declaration.
5. It establishes no biblical correspondence.

## 7. GUA-W description — only where the descriptors clarify the mathematics

These descriptors are being used as investigative questions. They do not turn the mathematical proof into a biblical claim.

| Descriptor | What the present mathematical record permits us to say |
|---|---|
| **Structure** | The zeros are points in the complex plane, classified by their real parts. |
| **Framework** | The complex plane, the zeta function, its functional equation, and the formal definitions in Mathlib provide the mathematical setting. |
| **Pattern** | The functional equation relates values at (s) and (1-s), reflecting the real part across (1/2). |
| **Constraint** | The nonvanishing condition to the right of (1/2), together with the exclusions in the RH statement, constrains where nontrivial zeros can occur. |
| **Purpose** | No claim about ultimate purpose is required or established by this mathematical reduction. |
| **Manifestation** | The theorem expresses the consequence as the equality (operatorname{Re}(s)=1/2). |
| **Witness** | The Lean source supplies a formal proof term; the Lean kernel and other checkers address formal validity. Human mathematical reconstruction addresses understanding of the argument. |

A useful distinction has emerged: **the functional equation supplies symmetry; the zero-free result supplies the exclusion.** Symmetry alone does not establish RH. The zero-free half-plane premise is essential to this reduction.

## 8. Four-Question Study Method

### Question 1 — What must AI ask to understand GUA-W?

What is the exact formal statement? What is assumed and what is proved? Which parts of the argument are mathematical identities, and which parts are substantive hypotheses? Where does the proof's central burden actually reside?

### Question 2 — What is GUA-W revealing that helps AI understand?

The descriptors help identify structure, framework, pattern, and constraint without changing the mathematics. Here the observed symmetry is not itself the conclusion. The constraint that excludes zeros on one side is also required.

### Question 3 — What am I learning about what I am witnessing?

The first reduction is conditional and rigorous: right-side nonvanishing plus the functional equation excludes nontrivial zeros on both sides of the critical line except on the line itself. The source explicitly delegates the nonvanishing premise to `UpperTheory.EveryCharacter`.

### Question 4 — What am I learning about the Witness through what I am witnessing?

A short, readable top-level theorem can conceal a very large dependency chain. Declaration names and comments are navigation aids, not proof of mathematical meaning. AI must trace the actual types, assumptions, and proof terms before explaining what a result establishes.

## 9. Verification, interpretation, and a live audit question

The Lean FRO and Mathlib Initiative reported that the original archive compiled, that its headline statement matched Mathlib's RH statement, and that the exported proof was accepted by Lean's kernel and several independently implemented checkers. Those are important formal-verification findings.

They do not remove the separate task of understanding the mathematics represented by the intermediate constructions.

A December 2026 dependency audit by Eryk Schiller discusses a criticism concerning a geometric predicate that is defined as constantly true. Schiller's audit reports that this predicate is reached in the dependency graph but that the nontrivial predicate `geoOf` is not; the audit does not establish that the geometric certificate is removable and does not identify the archive's mathematical mechanism. This is a specific unresolved interpretive/audit issue, not evidence in this record that the final theorem fails to type-check.

We must keep three questions separate:

1. Does the formal derivation type-check against the intended theorem?
2. What mathematical content does each intermediate construction contribute?
3. Can the complete argument be reconstructed and understood in ordinary mathematical language?

A positive answer to the first does not automatically answer the second and third. A weakness in the explanation of an intermediate construction does not, by itself, demonstrate that the formal theorem is false.

## 10. Triple Constraint review

**Biblical compliance:** No biblical claim or correspondence is proposed in this record. No biblical conclusion is drawn.

**Scientific/mathematical coherence:** The reduction is consistent with the formal definition and functional equation in the pinned Mathlib source. Its premise is explicit: nonvanishing to the right of the critical line. The premise is not proved here.

**GUA-W consistency:** The descriptors are used to clarify the mathematical evidence, not to impose a biblical meaning. No mechanism or correspondence is inferred across domains.

**Current status:** The mathematical reduction is established from the examined source. The central nonvanishing result remains to be investigated. Biblical correspondence remains unproposed and unresolved.

## 11. Next evidence-led question

**What exactly is `UpperTheory.EveryCharacter`, and what is the first proved mathematical result that supplies it?**

The next examination must begin with the declaration's formal type, then trace the immediate theorem that constructs it. We will record one result at a time, identifying its hypotheses, mathematical content, source dependencies, and what it actually contributes to the final nonvanishing statement.

We will not begin with the most impressive-sounding name in the archive. We will begin with the first dependency that the proof actually uses.

---

## Source register

### Primary formal sources

1. Original-release source mirror, README and provenance: https://github.com/tamnd/riemann-lean
2. Top-level theorem: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Main.lean
3. Main theorem assembly: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Supplements/Kernels/MainTheorems.lean
4. Reduction using the trivial character: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Formalism/GammaFactorNonvanishing/CritLine.lean
5. Right-half-plane reduction: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Formalism/GammaFactorNonvanishing/RhOfRight.lean
6. Mathlib definition of RH and zeta functional equation: https://github.com/leanprover-community/mathlib4/blob/6b0789bdeca4439e9192d3df66ab39fc02d7494d/Mathlib/NumberTheory/LSeries/RiemannZeta.lean
7. Original archive dependency map: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/docs/STRUCTURE.md

### Verification and audit sources

8. Lean FRO and Mathlib Initiative joint statement: https://leanprover-community.github.io/blog/posts/riemann-hypothesis/
9. Eryk Schiller, *Does a Trivially True Predicate Invalidate a Kernel-Checked Proof? An Independent Build and Dependency Audit of the Alpöge Lean Archive for the Riemann Hypothesis*, arXiv:2611.37492: https://arxiv.org/abs/2611.37492
10. Reading guide to the original archive: https://rh-lean-roadmap.github.io/rh-lean-roadmap/

**Record boundary:** This document records one reduction only. It is not a complete reconstruction of the RH proof and does not claim to settle the ongoing human mathematical examination.


---

## 12. Audit note — a specific criticism of the formalization

A separate critique has questioned whether some geometric constructions in the archive carry the mathematical content their names suggest. This criticism must be examined rather than dismissed.

Eryk Schiller's 27 November 2026 preprint reports an independent build and dependency audit. It confirms that a constant-True geometry predicate is reached in the dependency graph, while the nontrivial predicate `geoOf` is not; the geometric certificate is constructed and transported, but the audit did not detect an explicit elimination of it. Schiller expressly does **not** establish that the certificate is removable, does **not** identify the archive's mathematical mechanism, and does **not** certify the claimed proof. The preprint is not peer reviewed.

This finding has a limited logical implication. A trivial intermediate proposition does not, by itself, invalidate a closed theorem accepted by a sound kernel. But the existence of a kernel-checked theorem does not answer whether the surrounding construction is mathematically explanatory, faithful to its intended interpretation, or a meaningful route to the result.

We therefore record two distinct questions:

- **Formal validity:** Does the trusted kernel accept a proof term of the intended RH proposition under the declared axioms?
- **Mathematical adequacy and understanding:** Do the intermediate definitions and constructions do the mathematical work their names and explanations imply, and can the argument be reconstructed and scrutinized?

The present record addresses the reduction from right-half-plane nonvanishing to RH. It does not resolve the broader criticism or replace a complete mathematical audit.

**Source added:** Eryk Schiller, arXiv:2611.37492, 27 November 2026, https://arxiv.org/abs/2611.37492 (preprint; not peer reviewed).
