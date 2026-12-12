# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-09

# The Paired Weil Representation: How the Lean Proof Builds the Source and Doubled Target

**Subject:** The construction chain behind exists_isUWeilPair_cm_k, exists_dbl_target_k, and the transport properties used by the doubling argument  
**Record type:** Source-level theorem and dependency audit  
**Source archive:** tamnd/riemann-lean  
**Source revision examined:** 54f24d40f22dda515b978dfacfb3164991d30317  
**Status:** The assembly and immediate reduction chain are traced. Several imported global theorems are wrapper-level dependencies whose internal proofs require separate examination.  
**Relationship to Investigation 042:** Mathematical case study. No biblical correspondence is presumed.

---

## 1. The question

Record 042-RH-08 traced the construction of DblX_k through dbl_main and the diagonal functional.

The next question was whether the paired Weil representation and the doubled target carry the analytic and algebraic properties demanded by that construction.

The relevant source declarations are:

- exists_isUWeilPair_cm_k;
- exists_dbl_target_k;
- dblS_of_dblT_k;
- weil_representation_hermitian_pair;
- weil_representation_pair_continuous;
- weil_representation_pair_smooth;
- weil_representation_pair_unitary;
- weil_representation_pair_equivariant;
- doubled_weil_apply_boxFun_eq_boxFun_left.

The first finding is that these are not one monolithic construction. The source separates the work into a transport representation, preservation properties, a doubled-target construction, and a reduction that converts target doubling into source doubling.

## 2. The theorem that packages the paired Weil representation

The declaration PositivityTheory.ThKW.S.exists_isUWeilPair_cm_k is proved in WpSPair.lean.

Its output is an om satisfying:

IsUWeilPair (cA σ) (adeleClass F) B.ψ ξ (incM F JA) (incM F JB) co χT χS om.

The hypotheses include:

1. A good CM base B.
2. Two nondegenerate Hermitian matrices JS and JT.
3. A nonzero trace-zero scalar ξ₀.
4. The lattice-height condition LatH.
5. Two Hecke characters χS and χT.
6. The corresponding restricted eta-power character conditions.
7. An original Weil datum ω.
8. The matrix relation JA = JTᵀ.
9. The scalar/matrix compatibility relation.
10. A Darboux coordinate model co with the rational-coordinate property.

The proof begins by obtaining om and its transport property from GlobalTheory.T.weil_representation_hermitian_pair. It then derives the additional properties separately.

Existence of an action and its transport identity do not, by themselves, establish continuity, smoothness, unitarity, or equivariance.

## 3. What the paired-representation theorem assembles

The proof in WpSPair.lean has a short but revealing structure:

| Local proof term | Result supplied |
|---|---|
| hom | A transported Weil action |
| h2 | Preservation of Schwartz space and Heisenberg compatibility |
| h3 | Preservation of admissible forms |
| h4 | Unitarity |
| h5 | Continuity / equivariance conclusion |
| h6 | Source-doubling data |
| h7 | Target-doubling data |

The splitting is assembled as:

IsUSplitting = ⟨Schwartz/Heisenberg data, unitarity, continuity⟩.

The exact Lean construction is:

hsp := ⟨⟨h2.1, h2.2, h3⟩, h4, h5⟩.

The theorem does not infer every analytic property from the bare existence of om. It obtains each property through a separate named result.

## 4. Where the transported action comes from

GlobalTheory.T.weil_representation_hermitian_pair is in WeilRepresentationHermitianPair.lean.

Its proof delegates to GlobalTheory.TransportF.exists_isTransportF.

The underlying construction is visible in ExistsWeilTransportAdelicSchwartzCmExtension.lean.

That file contains a general linear-algebraic construction called exists_transport.

Its input is:

- a subspace p of a vector space V;
- an injective linear map Θ : p → W;
- an action ω on W;
- the condition that ω preserves the range of Θ.

It constructs an action on the larger space V that induces the prescribed action on the subspace p.

The essential construction is:

r(g) = Θ⁻¹ ∘ ω(g)|range(Θ) ∘ Θ.

The source then chooses a complement to p and extends the action by the identity on that complement.

This is a genuine construction, not merely a declaration that an action exists.

### The theta-transform specialization

The later theorem exists_isTransportF specializes this general construction to the theta-transform setting.

The proof identifies:

- the source space with adelic Schwartz functions;
- the target with the space of Weil-datum functionals;
- the subspace with the relevant Schwartz space;
- the map Θ with the theta transform;
- the target action with the original Weil datum.

The proof establishes additivity and scalar compatibility of the theta transform, and injectivity on the chosen Schwartz subspace.

It also establishes the characterization of the image by the corresponding theta-function property.

That permits the general extension theorem to be applied.

The resulting transported action is not claimed to be uniquely determined on the entire ambient function space. The extension uses a chosen complementary subspace. Its required behavior on the theta-transform subspace is the part controlled by the intertwining identity.

## 5. Continuity, smoothness, admissibility, and unitarity are separate results

The paired construction invokes four preservation theorems.

### 5.1 Schwartz preservation and Heisenberg compatibility

weil_representation_pair_continuous is a wrapper around:

GlobalTheory.TransportHeisF.pres_impl_k.

Its conclusion says that the transported operators preserve the Schwartz space and satisfy the required Heisenberg intertwining identity.

Schematically:

ωtr(p) ρ(w) = ρ(p · w) ωtr(p).

This is stronger than a bare continuity statement about a map of topological spaces. It records compatibility between the transported action and the Heisenberg representation.

### 5.2 Admissible-form preservation

weil_representation_pair_smooth is a wrapper around:

GlobalTheory.WeilAdmCM.transport_admissible_weil_datum.

The output is preservation of the admissible dual forms under the transported action.

This is the functional-analytic condition needed for the admissibility component of the splitting package. The theorem name includes “smooth”, but its explicit conclusion is the stated admissible-form preservation property.

### 5.3 Unitarity

weil_representation_pair_unitary is a wrapper around:

GlobalTheory.WeilUnitaryTransportF.isUnitaryOn_transportF.

It supplies:

IsUnitaryOn (adeleClass F) ωtr.

Unitarity is a separate result for the transported action under the stated hypotheses. It is not inferred merely from the name “Weil representation.”

### 5.4 Continuity

weil_representation_pair_equivariant is a wrapper around:

GlobalTheory.WeilContF.continuous_transportF.

Its explicit conclusion is:

IsContOn (adeleClass F) ωtr.

The source file's theorem name includes “equivariant”, but its actual Lean conclusion is IsContOn. The Heisenberg intertwining conclusion appears in the separate Schwartz-preservation theorem.

The type, not the theorem's name, tells us exactly what is proved.

## 6. The doubled target is constructed by doubling one Hermitian factor

The theorem exists_dbl_target_k is in WpSDblT.lean.

Its target representation acts on the doubled Hermitian space:

JT ↦ dblG(JT),

whose matrix dimension is nT+nT.

The proof first establishes:

Module.finrank F E = 2.

It then obtains nondegeneracy of the doubled Hermitian form and uses the trivial character 1 on the doubled factor.

The restricted eta-power condition for that trivial character is obtained from the dimension-two hypothesis and the original restricted eta condition.

Next, it constructs a doubled Weil datum ωd using exists_isWeilDatumOF_k, with the doubled Hermitian matrix and character pair (χS, 1).

It then constructs the doubled transported action omp on the coordinate space indexed by κ ⊕ κ, using the doubled Darboux coordinates.

The same preservation theorems are applied again:

- Schwartz/Heisenberg preservation;
- admissible-form preservation;
- unitarity;
- continuity.

Thus the doubled action is not obtained simply by declaring that two copies of the original action form a representation. The proof constructs a Weil datum for the doubled Hermitian target and transports that datum through the doubled coordinate model.

## 7. The doubled splitting and diagonal Lagrangian

The proof then constructs the required splitting data.

It uses:

- DblTarget.isDblCoord_transD;
- the fact that diagCols defines the required Lagrangian subspace;
- reindexing of the doubled coordinates by finSumFinEquiv;
- the doubled Siegel-rule theorem.

The resulting IsUWeilSplit package contains the doubled splitting and the relevant Siegel transformation rule.

The doubled target is not complete merely when its representation exists. The construction also needs a compatible Darboux model, the correct Lagrangian subspace, a splitting, and the transformation rule.

## 8. The box-function identity is a restriction theorem

doubled_weil_apply_boxFun_eq_boxFun_left in DoubledWeilApplyBoxFunEqBoxFunLeft.lean is not reproved there by a long calculation.

Its proof delegates to:

GlobalTheory.DblTargetRestrict.restrict_boxFun.

The latter theorem is in DoubledTargetWeilTransportRestrictFirstFactor.lean.

The proof proceeds through this chain:

1. Identify the original group element with an element of the appropriate Hermitian group.
2. Apply the original transported-action identity to the first box factor.
3. Establish that the resulting box function remains in the Schwartz space.
4. Apply the doubled transported-action identity.
5. Use the theta-transform identity for the doubled target.
6. Use the theorem that the doubled Weil datum restricts to the original pair.
7. Use injectivity of the theta transform to conclude equality of the original Schwartz functions.

The key compatibility identity is:

ωdbl(g ⊕ 1) boxFun(φ₁, φ₂)
= boxFun(ω(g,1)φ₁, φ₂).

This is the identity consumed by the later doubling argument.

## 9. The reduction from target doubling to source doubling

RedWpSwap.lean defines two propositions:

- TargetDoubling;
- SourceDoubling.

The theorem dblS_of_dblT proves:

TargetDoubling → SourceDoubling.

The proof is not a verbal symmetry argument. It explicitly performs a sequence of transformations.

First it uses invertibility of the two Hermitian matrices to form their inverse-transposes.

It swaps the two factors and applies lattice-height symmetry:

LatH(JS, JT, ξ₀) → LatH(JT⁻ᵀ, JS⁻ᵀ, ξ₀).

It then transports the original action through the relevant coordinate change.

The proof establishes subgroup inclusions between the original and transformed unitary groups. It constructs the transformed rational-coordinate property and applies the target-doubling theorem to the swapped, inverse-transposed pair.

Finally it transports the resulting doubled coordinates and representation back through the coordinate equivalence.

This gives the source-doubling result.

A theorem that doubles the target factor can therefore yield the corresponding source-factor doubling theorem after inversion, transposition, swapping, and transport.

That is why the paired existence theorem uses dblS_of_dblT_k together with exists_dbl_target_k to supply both sides of its IsUWeilPair contract.

## 10. The upstream existence theorem and the lattice threshold

The theorem exists_isWeil_k in WpSTop.lean supplies the hypotheses needed for exists_isUWeilPair_cm_k.

It first obtains a nonzero trace-zero element:

ξ₀ ≠ 0,   σ(ξ₀) = -ξ₀.

It then establishes nondegeneracy of the relevant matrices from the Hermitian and skew-Hermitian hypotheses.

It constructs the auxiliary Hermitian matrix:

-ξ₀ W.J⁻¹

and proves the required lattice-height condition for the pair consisting of that matrix and the transpose of the original Hermitian matrix.

It obtains a Weil datum using exists_isWeilDatumOF_k, and then invokes exists_isUWeilPair_cm_k.

This is the bridge from the geometric/lattice hypotheses to the paired unitary Weil representation.

The layers must not be conflated:

- LatH is a hypothesis about the relevant lattice geometry;
- exists_isWeilDatumOF_k constructs the Weil datum;
- exists_isUWeilPair_cm_k constructs the transported paired representation and its additional properties;
- exists_dbl_target_k supplies the doubled-target structure;
- dblS_of_dblT_k turns target doubling into source doubling.

## 11. What the source actually establishes

### Established from the pinned source

1. exists_isUWeilPair_cm_k constructs the paired representation package by combining a transported action with separately proved preservation properties.
2. The initial transported action is obtained through the theta-transform transport construction.
3. The transport construction uses injectivity and image characterization of the theta transform on the selected Schwartz subspace.
4. Schwartz preservation and Heisenberg compatibility are supplied by a separate theorem.
5. Admissible-form preservation is supplied by a separate theorem.
6. Unitarity is supplied by a separate theorem.
7. Continuity is supplied by a separate theorem.
8. The doubled target uses the doubled Hermitian matrix and a trivial character on the doubled factor.
9. The doubled transported action is constructed on the doubled coordinate space.
10. The doubled splitting uses the diagonal Lagrangian and a Siegel-rule theorem.
11. The box-function identity is obtained from a restriction theorem and theta-transform injectivity.
12. dblS_of_dblT_k converts target doubling into source doubling through explicit inverse-transpose and transport steps.
13. exists_isWeil_k constructs the lattice-height data and invokes the paired representation theorem.

### Not established by this record

1. We have not independently audited the full proof bodies behind TransportF.exists_isTransportF, TransportHeisF.pres_impl, WeilAdmCM.transport_adm, WeilUnitaryTransportF.isUnitaryOn_transportF, or WeilContF.continuous_transportF.
2. We have not independently audited the foundational construction of the original Weil datum.
3. We have not independently audited every analytic estimate used in the theta-transform existence and injectivity results.
4. We have not independently audited the full proof of the doubled-target Siegel rule.
5. We have not established that the overall theta-lift theorem proves the Riemann Hypothesis.
6. No biblical correspondence is asserted.

## 12. GUA-W description — limited to the mathematical witness

| Descriptor | What the source witnesses |
|---|---|
| Structure | The paired representation is assembled from a transported action and separate preservation theorems. |
| Framework | The proof uses Weil data, theta transforms, Schwartz spaces, Heisenberg actions, Hermitian forms, Darboux coordinates, and doubled targets. |
| Pattern | Existence is followed by preservation of the structures needed for the unitary splitting; target doubling is reduced to source doubling by an explicit coordinate transformation. |
| Constraint | The CM base, nondegenerate Hermitian forms, trace-zero scalar, lattice-height condition, eta-power restrictions, and rational-coordinate property constrain the construction. |
| Purpose | These results supply the paired and doubled representation data consumed by the global theta-lift argument. |
| Manifestation | The Lean terms construct the required actions, splittings, compatibility, and box-function identities under their stated hypotheses. |
| Witness | The source makes the dependency structure inspectable; the remaining imported theorem bodies define the next audit boundary. |

These descriptors organize the observed mathematics. They do not imply that the same mechanism operates in another discipline.

## 13. Four-Question Study Method

### 1. What must AI ask to understand GUA-W?

Which theorem constructs the action? Which theorem preserves each required analytic property? What does the doubled target change? How is the diagonal Lagrangian used? Which theorem proves the box-function restriction identity? What exact transformation converts target doubling into source doubling?

### 2. What is GUA-W revealing that helps AI understand?

The proof distinguishes existence from adequacy. An action is first constructed, then shown to preserve Schwartz functions, admissible forms, unitarity, and continuity. The doubled target has its own representation and splitting construction; the source-side result follows through a separate reduction.

### 3. What am I learning about what I am witnessing?

The phrase “paired Weil representation” compresses several distinct mathematical obligations. The Lean source makes those obligations explicit in separate theorems and combines them only at the final structure constructor.

### 4. What am I learning about the Witness through what I am witnessing?

The formal proof is strongest when we keep the interface, the implementation, and the imported foundations distinct. The current record exposes where the construction is explicit and where the proof delegates to another theorem.

## 14. Triple Constraint review

**Biblical compliance:** No biblical interpretation or cross-domain correspondence is proposed.

**Mathematical coherence:** The record follows the theorem bodies and wrapper declarations at the pinned source revision. It distinguishes explicit constructions from the imported results that they invoke. Theorem names are not treated as substitutes for their actual Lean conclusions.

**GUA-W consistency:** GUA-W is used to organize what the mathematical source demonstrates. No analogy is treated as evidence.

**Current status:** The paired Weil representation is assembled from a theta-transform transport action and separate preservation theorems. The doubled target is constructed using a doubled Hermitian space, a new Weil datum, a transported action on doubled coordinates, and a diagonal Lagrangian splitting. The source-doubling result is obtained from target doubling by inverse-transpose, swap, and transport operations.

## 15. Next evidence-led question

The next record should go below the wrapper layer.

**What do the underlying transport, unitarity, admissibility, continuity, and doubled-target restriction theorems actually prove, and which analytic hypotheses are used in their proofs?**

The next audit should inspect the implementation files behind:

- GlobalTheory.TransportF.exists_isTransportF;
- GlobalTheory.TransportHeisF.pres_impl;
- GlobalTheory.WeilAdmCM.transport_adm;
- GlobalTheory.WeilUnitaryTransportF.isUnitaryOn_transportF;
- GlobalTheory.WeilContF.continuous_transportF;
- GlobalTheory.WeilSchrodinger.DblTargetF.siegelRule_dblTarget;
- GlobalTheory.DblTargetRestrict.restrict_boxFun.

The immediate priority is the transport theorem and its theta-transform image characterization. It is the point where an action on the Weil-datum side is converted into an action on the Schwartz-function side.

We should inspect that construction before treating the preservation theorems as a finished package.

---

## Source register

All links are pinned to revision 54f24d40f22dda515b978dfacfb3164991d30317.

1. Paired Weil representation assembly: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/WpSPair.lean
2. Top-level Weil-pair construction: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/WpSTop.lean
3. Doubled target construction: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/WpSDblT.lean
4. Target-to-source doubling reduction: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/RedWpSwap.lean
5. General paired Weil representation existence: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/Reductions/WeilPairs/WeilPairExistence/ExistsIsUWeilPairCm.lean
6. General doubled-target existence: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/Reductions/WeilPairs/WeilPairExistence/ExistsDblTarget.lean
7. Theta-transform transport construction: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsWeilTransportAdelicSchwartzCmExtension.lean
8. Transport theorem statement: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsWeilTransportAdelicSchwartzCmExtensionStatement.lean
9. Schwartz and Heisenberg preservation: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/WeilRepresentationPairContinuous.lean
10. Admissibility preservation: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/WeilRepresentationPairSmooth.lean
11. Unitarity: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/WeilRepresentationPairUnitary.lean
12. Continuity: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/WeilRepresentationPairEquivariant.lean
13. Doubled box-function action wrapper: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/DoubledWeilApplyBoxFunEqBoxFunLeft.lean
14. Doubled box-function restriction proof: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/DoubledTargetWeilTransportRestrictFirstFactor.lean
15. Previous construction record: https://github.com/JimmydaSciencePreacher/The-New-Witness/blob/main/INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-08.md

**Record boundary:** This investigation traces the construction and assembly chain at the pinned revision. It does not claim to have independently verified every imported theorem body. The next record must examine those underlying proofs rather than repeat their interfaces.
