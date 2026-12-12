# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-04

# How the Lean Archive Constructs the Theta-Lift Existence Theorem

**Subject:** The construction of `UpperTheory.TP.TLift_k`  
**Record type:** Proof-dependency and theorem-construction examination  
**Source archive:** `tamnd/riemann-lean`  
**Source revision examined:** `54f24d40f22dda515b978dfacfb3164991d30317`  
**Primary files:** `ThetaKernels/GalTPDefs.lean`, `ThetaKernels/TPGTop.lean`, `ThetaKernels/TPGHolds.lean`, `ThetaKernels/TPGNonVan.lean`, `ThetaKernels/TPGLiftAut.lean`, `ThetaKernels/TPGReadLift.lean`  
**Status:** The theorem assembly and its principal inputs traced; individual analytic and representation-theoretic foundations remain under examination  
**Relationship to Investigation 042:** Mathematical case study. No biblical correspondence is presumed.

---

## 1. Research question

The preceding record identified `TLift_k` as a conditional existence statement: for sufficiently large target dimension, and under specified number-field, Hermitian-space, character, weight, and automorphic-representation hypotheses, the source asserts the existence of a target representation related by `IsLift`.

The next question is:

**How does the Lean proof construct the target representation, and which distinct mathematical requirements must be met before the source can assert that it exists?**

We will read the theorem assembly in `GalTPDefs.lean`, then trace the named inputs to the files that prove them.

## 2. First, the exact target statement

The definition `TLift_k` in `HalfIndexLattices/TLiftK.lean` has the following logical shape.

Given:

- a CM number field (E), with maximal real subfield;
- base data (B) satisfying `GoodK`;
- a positive dimension (n);
- a Hermitian space (X) of dimension (n), with the specified standard determinant condition;
- a target dimension (d) sufficiently large;
- a skew-Hermitian space (W) of dimension (d), with the specified scalar determinant condition;
- Hecke characters (chi_X,chi_W) and exponent data (m_X,m_W);
- the required restriction and exponent hypotheses;
- an automorphic representation (U) with specified weights (lambda);
- the stated weight inequality;

the theorem asserts that there exists a target subspace (U') of automorphic functions on the target unitary group such that:

[
operatorname{IsLift}(B,chi_X,chi_W,m_X,m_W,lambda,U,U').
]

This is a conditional theorem. The dimension threshold is part of the conclusion: the source first produces (d_0), then proves the result for every (dge d_0).

We must not shorten this to “every representation has a theta lift.” The quantified hypotheses and dimension bound are essential parts of the statement.

## 3. The construction theorem: `tLift_of_k`

The main assembly is in `ThetaKernels/GalTPDefs.lean`.

Its theorem signature takes eight ingredients:

1. `Tools_k`
2. `HgtEx_k`
3. `BrEx`
4. `HgtFst_k`
5. `RealPair_k`
6. `NonVan_k`
7. `LiftAut_k)
8. `ProjEx`
9. `ReadLift_k)

The source signature actually lists `Tools_k`, `HgtEx_k`, `BrEx`, `HgtFst_k`, `RealPair_k`, `NonVan_k`, `LiftAut_k`, `ProjEx`, and `ReadLift_k): nine inputs, not eight. The theorem constructs `TLift_k`.

That count is worth stating accurately because the theorem is a composition of separately established results, not a single unexplained step.

The proof proceeds by introducing the full target data and then extracting the required intermediate objects.

## 4. Step one — establish a height function and a dimension threshold

The proof first uses `HgtEx_k` to obtain:

- a compact stabilizer subgroup (K);
- a height function (a);
- a continuous group embedding (arepsilon) into the relevant doubling group;
- the positivity and compatibility properties required by the height framework.

It then applies `HgtFst_k` to obtain a real threshold (t_0) such that sufficiently large powers of the height function are integrable with respect to the relevant Haar measures.

The code then chooses a natural number (N) with:

[
2t_0<N
]

and sets the eventual dimension threshold to:

[
d_0=max(N,2n).
]

For any (dge d_0), the proof obtains both:

[
2nle d
]

and

[
t_0<rac d2.
]

This is not decorative bookkeeping. These two inequalities are later passed to the nonvanishing argument.

**What the source establishes here:** the target dimension can be chosen large enough to satisfy both the representation-dimension requirement and the analytic integrability threshold.

## 5. Step two — produce the input automorphic data

The theorem applies `Tools_k.pairEx` to obtain a suitable model (M) and a compatible Weil representation (omega).

It then uses the supplied base-change identifications to obtain maps (e) and (e') relating the relevant unitary groups to the groups attached to the Hermitian and skew-Hermitian spaces.

The `RealPair_k` result supplies:

- a nonzero algebraic or polynomial datum (f_0);
- a nonzero vector (phi) in the original automorphic representation (U);
- a compatibility condition called `SameType`;
- the required weight-type data at the infinite places.

This is the source's way of selecting compatible input data before constructing the target lift.

The theorem does not simply take an arbitrary vector and announce that its lift is nonzero. It first obtains a vector and polynomial datum satisfying the compatibility hypotheses required by the later arguments.

## 6. Step three — establish that the lift is nonzero

This is a central step.

The theorem invokes `NonVan_k`, supplying:

- the chosen automorphic representation (U);
- the nonzero datum (f_0);
- the nonzero vector (phi);
- the `SameType` relation;
- the dimension inequality (2nle d);
- the height and integrability conditions.

The result supplies a finite-place datum (phi_f) and proves:

[
operatorname{lift}
left(M,omega,operatorname{pure}(f_0,phi_f),
phicirc e^{-1}ight)
e 0.
]

The code also establishes that (phi_f) satisfies the required finiteness condition.

This is the nonvanishing assertion required by the subsequent automorphy construction.

The proof of `NonVan_k` is not a trivial appeal to the desired theorem. The source file `TPGNonVan.lean` shows a long argument involving matrix-coefficient bounds, compactness, finite sets of places, local subgroups, bump functions, a decomposition of the adelic unitary group, and a Schur-type step.

That source is the next important object for a deeper examination. The current record identifies its role; it does not independently reconstruct every estimate in its proof.

## 7. Step four — establish that the lift belongs to an automorphic representation

The proof next applies `LiftAut_k`.

The source file `TPGLiftAut.lean` constructs an operator (Theta) whose value on the chosen data is the theta-lift expression. It proves that this output is an automorphic form and that the operator is compatible with the relevant group actions.

The proof uses several ingredients:

- continuity of the theta lift;
- invariance under the rational subgroup;
- an open stabilizer condition;
- finite-dimensionality of the relevant orbit.

The continuity theorem `continuous_thetaLift_of_definite` uses the theta-kernel continuity and growth bounds together with compactness and dominated convergence. The finite-dimensionality argument uses a finite-dimensional Weil orbit and linearity of the lift in the Schwartz-function input.

The source therefore addresses more than nonvanishing. It constructs the lift as an automorphic form in the target setting.

**Distinction:** Nonzero is not the same as automorphic. The theorem uses separate formal results for these two requirements.

## 8. Step five — pass to the required target representation

The next ingredient is `ProjEx`.

The theorem applies it to the nonzero automorphic form obtained from the lift. It obtains a target automorphic representation (U') and a projection map (mathrm{pr}) such that the projected lift remains nonzero and the projection has the required representation compatibility.

This step matters because the target in `TLift_k` is not merely an automorphic function. It is a subrepresentation with the required structure.

The exact scope of `ProjEx` and the construction of the projection deserve a separate source-level examination. This record records only what the assembly theorem uses it to provide.

## 9. Step six — read off weights and local compatibility

Finally, `ReadLift_k` is applied to the nonzero projected lift.

The result supplies two kinds of information:

1. The target representation (U') has the required weights at the infinite places.
2. At the specified finite places, when the original and target representations have the required local components, those components satisfy the local-pairing relation `LocPair`.

The theorem combines this with the weight-type data supplied earlier by `RealPair_k).

This completes the construction of the target (U') satisfying the formal `IsLift` relation.

The exact definition of `IsLift` and the detailed local correspondence still require their own examination. We will not substitute a verbal summary for those definitions.

## 10. A correction about the theta-integral formula

The previous conversational explanation displayed a schematic expression:

[
operatorname{Lift}(phi)(h)
=
int 	heta(g,h),overline{phi(g)},dg.
]

That is a familiar way to describe a theta-lift construction at a conceptual level, but it should not be treated as a verbatim transcription of the exact Lean definition without first opening the declaration that defines `lift` and checking its measure, domain, integrand, and normalization.

The source files examined in this record show the operator `lift M om Φ φ` being used, show continuity and equivariance properties being proved for it, and show the nonvanishing theorem applied to it. They do not, by themselves, justify every detail of the schematic formula above.

**Correction recorded:** The displayed integral is an explanatory schematic, not yet an independently verified exact transcription of the Lean definition. The exact definition remains a source-reading task.

This is precisely why we follow definitions rather than allow familiar terminology to fill in unseen details.

## 11. What the top-level construction actually uses

The file `TPGHolds.lean` constructs `Tools_k` by assembling its fields from other results.

The structure `Tools_k` contains:

- a full Siegel–Weil statement;
- a box-section result;
- a doubling identity;
- compactness of specified stabilizers;
- compactness properties;
- theta-kernel basic properties;
- polynomial-Schwartz stability;
- an unfolding result;
- existence of paired models;
- a splitting result;
- vacuum-vector fixing;
- existence of actions;
- first- and second-order Lie-theoretic results.

The theorem `tools_holds_k` fills these fields with named theorems from the archive. The theorem `tLift_holds_k` then invokes `tLift_of_tools_k` with `tools_holds_k` and the height-existence theorem.

This exposes an important feature of the proof architecture:

**The existence of the theta lift is assembled from analytic, algebraic, geometric, representation-theoretic, and Lie-theoretic results.**

The presence of those names does not itself validate their mathematical content. Each result must be checked against its formal definition and, where it represents an established mathematical theorem, against the corresponding mathematical source.

## 12. What is established by this record?

### Established from the Lean source

1. `TLift_k` is a conditional theorem with an explicit sufficiently-large-dimension threshold.
2. The construction theorem chooses (d_0=max(N,2n)), where (N) is chosen above twice the analytic threshold.
3. The proof obtains compatible input data using `RealPair_k`.
4. It invokes `NonVan_k` to obtain a finite-place datum for which the theta-lift expression is nonzero.
5. It invokes `LiftAut_k` to establish that the lift is an automorphic form and to obtain an equivariant lift operator.
6. It invokes `ProjEx` to pass to a target automorphic representation while preserving nonvanishing.
7. It invokes `ReadLift_k` to establish the required target weight and local-pairing information.
8. `Tools_k` is itself assembled from several named analytic and representation-theoretic results in `TPGHolds.lean`.

### Not established by this record

1. We have not independently reconstructed the proof of `NonVan_k`.
2. We have not independently verified every analytic estimate used by the nonvanishing proof.
3. We have not fully audited the definition of `IsLift`.
4. We have not reconstructed the exact integral definition and normalization of `lift`.
5. We have not independently checked every theorem bundled into `Tools_k` against its original mathematical literature.
6. We have established no biblical correspondence.

## 13. GUA-W description — bounded to the observed construction

| Descriptor | What this record actually witnesses |
|---|---|
| **Structure** | A target automorphic representation is constructed through a sequence of existence, nonvanishing, automorphy, projection, and compatibility results. |
| **Framework** | The formal setting includes CM fields, Hermitian and skew-Hermitian spaces, unitary groups, Hecke characters, Weil representations, theta kernels, and automorphic representations. |
| **Pattern** | The proof separates the tasks of choosing compatible data, proving nonvanishing, proving automorphy, projecting to a representation, and reading off weights and local information. |
| **Constraint** | The dimension threshold, weight inequalities, character hypotheses, finiteness conditions, and local hypotheses constrain when the construction applies. |
| **Purpose** | No claim about ultimate purpose is established by this mathematical construction. |
| **Manifestation** | The result is a target subrepresentation (U') satisfying the formal `IsLift` relation. |
| **Witness** | The Lean proof terms, declarations, and dependency chain provide the formal witness; mathematical understanding requires reconstruction of the underlying arguments. |

These descriptions organize the evidence. They do not establish a biblical parallel.

## 14. Four-Question Study Method

### 1. What must AI ask to understand GUA-W?

What exactly is the target object? Which hypotheses are necessary? What proves nonvanishing? What proves automorphy? What turns an automorphic form into a representation? Which conclusions concern infinite-place weights and which concern finite-place local components?

### 2. What is GUA-W revealing that helps AI understand?

The framework encourages us to distinguish the different constraints and relationships within the construction. It prevents us from compressing nonvanishing, automorphy, and local compatibility into one vague phrase such as “the lift works.”

### 3. What am I learning about what I am witnessing?

The target lift is obtained only after several separate requirements are met. The source explicitly chooses a dimension large enough for both the dimension inequality and the analytic threshold, constructs compatible input data, proves a lift nonzero, establishes automorphy, projects to a representation, and then derives weight and local information.

### 4. What am I learning about the Witness through what I am witnessing?

A reader can mistake a long chain of theorem names for a mathematical explanation. The reliable witness must show what each theorem's type asserts, what its proof uses, and whether its mathematical interpretation matches the name and role assigned to it.

## 15. Triple Constraint review

**Biblical compliance:** No biblical interpretation or cross-domain correspondence is proposed in this record.

**Scientific/mathematical coherence:** The construction sequence and its explicit inequalities are read from the pinned Lean source. The proof of each auxiliary result has not yet been independently reconstructed.

**GUA-W consistency:** The record separates the target statement, the ingredients used to construct it, the mathematical interpretation of those ingredients, and the questions that remain unresolved. No correspondence is imposed.

**Current status:** The assembly of `TLift_k` is traced. The nonvanishing theorem is the most consequential next subproof to examine because it supplies the nonzero lift required before the automorphy and representation steps can proceed.

## 16. Next evidence-led question

The next examination should move into `NonVan_k`, not skip to a larger conclusion.

The source proof begins by obtaining a matrix-coefficient bound, then constructs a suitable neighborhood of the identity, chooses a finite set of places, uses local bump functions, and assembles a global finite-place test function. It then invokes the Rallis, decomposition, datum, tail, absolute-nonzero, and Schur-step inputs.

The next question is:

**What mathematical mechanism makes the theta-lift integral nonzero, and which exact estimates and local-to-global steps are required to prove that nonvanishing?**

We will begin with the formal statement of `NonVan_k`, then read the proof in `TPGNonVan.lean` one logical block at a time.

---

## Source register

All source links below are pinned to the same commit so that the examined source is reproducible.

1. `TLift_k` target definition: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/HalfIndexLattices/TLiftK.lean
2. `Tools_k`, `NonVan_k`, `LiftAut_k`, `ReadLift_k`, and `tLift_of_k`: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/GalTPDefs.lean
3. Main assembly of `tLift_of_tools_k`: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGTop.lean
4. Construction of `Tools_k` and `tLift_holds_k`: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGHolds.lean
5. Nonvanishing proof: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGNonVan.lean
6. Automorphy of the lift: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGLiftAut.lean
7. Reading weights and local pairs from the lift: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGReadLift.lean
8. Continuity of the definite theta lift: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/ContinuousThetaLiftOfDefinite.lean
9. Equivariance calculation for the theta lift: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/AdelicQuotients/ThetaLiftEquivariant.lean

**Record boundary:** This record reconstructs the architecture of the `TLift_k` proof. It does not establish every auxiliary theorem independently and does not claim to have completed the mathematical proof of the Riemann Hypothesis.
