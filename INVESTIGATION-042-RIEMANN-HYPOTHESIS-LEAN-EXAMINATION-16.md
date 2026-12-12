# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-16

# The Hidden Inputs Behind the Doubling Construction: What Does the Archive Assume About the Weil Representation and the Siegel–Weil Formula?

Research field: Weil representations / symplectic geometry / theta correspondence / Siegel–Weil formula / Eisenstein series / formal verification

Source archive: `tamnd/riemann-lean`

Source revision examined: `54f24d40f22dda515b978dfacfb3164991d30317`

Primary sources inspected:
- `ThetaKernels/ThetaBasicK.lean`
- `WeilBound/ThetaLifts/LatticeBasics/RatEquiv.lean`
- `WeilBound/ThetaLifts/LatticeBasics/SiegelWeilAnisoOf.lean`
- `WeilBound/ThetaLifts/LatticeBasics/HypothesesS.lean`
- `WeilBound/ThetaLifts/LatticeBasics/HypothesesE.lean`
- `WeilBound/ThetaLifts/LatticeBasics/EisCont.lean`
- `ThetaKernels/ThkBaseEisCont.lean`
- `ThetaKernels/SiegelWeilFinPre.lean`
- `ThetaKernels/SiegelWeilFinMid.lean`
- `ThetaKernels/SiegelWeilFinCore.lean`
- `ThetaKernels/SiegelWeilFinFinal.lean`
- `ThetaKernels/TPGHolds.lean`
- `WeilBound/ThetaLifts/SphericalLattices/SphericalClosure/CloseSph.lean`

GUA-W companion: Four-Question Study Method and Creation Language

Purpose: Identify the actual hypotheses beneath the doubling construction and determine whether the Siegel–Weil special-value identity is an imported black box or a theorem constructed by the archive. Separate the input data for the original Weil representation from the theorem-level analytic inputs.

Verification boundary: This is a source-level reconstruction at the pinned revision. No fresh Lean build, `#print axioms` audit, or independent analytic proof has been performed in this investigation. The conclusions below describe what the inspected declarations and proof terms establish, not an external validation of every mathematical theorem in the dependency graph.

---

## 1. The question from 042-RH-15

The preceding investigation established that `T.dbl` is constructed through `dbl_main`, and that the theta-product identity is proved using the doubled Weil representation and the box function.

But that construction begins with data. It does not manufacture the original Weil representation, its character, or its splitting law from nothing.

The next question is therefore:

**What exactly is already present when the archive begins the doubling construction, and how far down does the archive prove the Siegel–Weil identity used to prescribe the Eisenstein value?**

Two dependency layers must be separated:

1. The representation-theoretic input: the original paired Weil representation and its compatibility conditions.
2. The global analytic input: the Siegel–Weil special-value theorem and Eisenstein continuation.

The source reveals that both are formalized in detail, but they enter the Rallis bridge at different levels.

## 2. What `IsPair_k` actually assumes

In `ThetaBasicK.lean`, the structure `IsPair_k` is defined with the following fields:

- `base`: a good global base datum;
- `herm`: the first space has the required Hermitian signature;
- `skew`: the second space has the required skew-Hermitian signature;
- `good`: the model satisfies the required good-model condition;
- `hX`, `hW`: the two characters satisfy their Hecke conditions;
- `resX`, `resW`: the characters satisfy the specified restriction/exponent conditions;
- `weil`: the model is equipped with the required Weil-representation structure.

This is a genuine package of mathematical structure. The `weil` field is not a cosmetic label: it supplies the representation-theoretic laws that the doubling proof subsequently uses.

### 2.1 What the doubling proof extracts

In `RatEquiv.lean`, the proof of `dbl_main` receives two `IsUWeilB` structures, one for each orientation of the two Hermitian spaces.

It extracts from them:

- the original splitting data;
- the original Darboux coordinate data;
- the original Weil actions;
- the compatibility of the chosen characters;
- the preservation and continuity properties needed to define the new action.

The theorem then constructs the doubled Darboux datum, the doubled Weil action, and the operator family.

This is the important boundary:

**The doubling theorem proves a new representation from existing Weil-representation data. It does not prove the existence of the original Weil representation for arbitrary input data.**

The original representation is part of the hypotheses.

## 3. What the Weil-splitting package contributes

The source uses `IsUWeilB` and `IsUSplitting` as structured conditions on the representation.

The splitting package provides the laws needed to control the action on Schwartz functions. In the inspected proof, these include:

- preservation of the Schwartz space;
- the Heisenberg compatibility law;
- admissibility of the relevant linear functionals;
- the unitary/invariance identity;
- continuity of the action.

The doubled construction cannot simply declare that its new action behaves correctly. It must prove that the new action satisfies the corresponding conditions.

### 3.1 The block-diagonal embedding

The first explicit construction in `RatEquiv.lean` is

```lean
def dgM : Matrix β β A →* Matrix (β ⊕ β) (β ⊕ β) A
```

It sends a matrix to the block-diagonal matrix with two copies of that matrix.

The associated map

```lean
def dgU (J : Matrix β β A) : UG c J →* UG c (dbl J)
```

embeds the original unitary group into the unitary group of the doubled form.

The proof `actB_dgU` verifies how this embedding acts on the two blocks. This is not a generic slogan about doubling: the matrix identity is proved explicitly.

### 3.2 The new functional and the character correction

The doubled operator family is constructed using the second Weil representation and a determinant-character correction. In `dbl_main`, the operator has the form

[
S(g)=det^{-1}(chi')(g),omega'(dgU(g)).
]

The proof establishes the homomorphism law and the continuity and admissibility properties needed for the new action.

The determinant correction is essential: the raw doubled action has a character factor, and the correction aligns it with the required doubled representation.

### 3.3 The box identity is proved from the old splitting laws

The key lemma `dbl_box` establishes

[
omega_d(dgU(g)),
operatorname{boxFun}(phi,phi')
=
chi(det g),
operatorname{boxFun}(omega(g)phi,omega(g)phi').
]

Its proof uses the old splitting law, the doubled coordinate identity, and injectivity of the functional `lD` on the relevant Schwartz space.

The later lemma `dbl_emb` extends the calculation to the paired embedding used by the doubling construction.

**Finding:** the new doubled Weil action is constructed and its box compatibility is proved. The proof is conditional on the original Weil structures and their splitting properties. It is not a proof of the original Weil representation's existence from elementary data.

## 4. A correction to the phrase “the archive assumes the Weil representation”

That phrase is too broad unless we specify which part is assumed.

The archive does not merely assume an arbitrary linear action and then call it a Weil representation. The input `M.IsWeil` carries a structured package of compatibility conditions. The proof of `dbl_main` uses those conditions.

At the same time, the Rallis bridge does not reconstruct the original Weil representation from the symplectic form, additive character, and Schwartz space in this file. It consumes the supplied package.

A careful statement is therefore:

- The existence and compatibility data of the original Weil representation are inputs to `IsPair_k`.
- The doubled representation is constructed from those inputs.
- The identities needed for the doubled box function are proved from the original splitting laws.
- The provenance of the original Weil package must be audited separately if we want to claim that the entire representation-theoretic foundation has been derived internally.

This distinction prevents us from confusing a theorem about a construction with a theorem about existence of the objects used in that construction.

## 5. The Siegel–Weil value is not an unlabelled hypothesis

The next important discovery is in `HypothesesS.lean`.

The proposition `SiegelWeilStd` is a precise special-value statement. Under the stated hypotheses, it asserts that the Eisenstein family associated with the section

[
xlongmapsto l(omega(x,Phi))
]

has at the distinguished point

[
s_0=rac{m-n}{2}
]

the value

[
left( mathbf 1_{n<m}+2mathbf 1_{nge m}ight)
int_D
	hetaoperatorname{Sum}(omega(x,S(g)Phi)),dg,
]

with the source expressing the integral as a normalized fundamental-domain average.

This is the standard Siegel–Weil type identity needed by the later construction.

The proposition is not itself an axiom declaration. It is a theorem-shaped property: a statement that can be proved and then supplied as a term.

The key question is where the archive obtains that term.

## 6. The theorem-level proof of the Siegel–Weil identity

The source chain is unusually informative.

### 6.1 The finite theorem is built in stages

The file `SiegelWeilFinFinal.lean` defines

```lean
theorem siegelWeilStd_k :
  GlobalTheory.ThK.Dbl.SiegelWeilStd_k
```

by applying `siegelWeilStd_of_ct_k`.

That theorem, in `SiegelWeilFinLt.lean`, obtains the result from the continuous-transform splitting theorem `ctSplit_of_k`, together with the auxiliary datum and coefficient-existence constructions.

The earlier stages are visible:

- `SiegelWeilFinPre.lean` constructs the Weyl/theta package from the Poisson input and the theta-Weyl identities.
- `SiegelWeilFinMid.lean` assembles the middle stage from the Weyl package, finite-polynomial control, local instantiation, and continuous-transform splitting.
- `SiegelWeilFinCore.lean` proves the central Siegel–Weil identity from the assembled data.
- `SiegelWeilFinFinal.lean` closes the chain.

This is a theorem construction spread across files, not a single opaque invocation of a theorem named “Siegel–Weil.”

### 6.2 The central assembly

In `SiegelWeilFinCore.lean`, the theorem `siegelWeilStd_of_k` assembles the required ingredients. Its proof constructs or obtains:

- the auxiliary Siegel–Weil datum;
- Fock-space membership;
- local operator existence;
- the splitting identity;
- vacuum control;
- Whittaker identities;
- the main analytic equality;
- the leading-term and field arguments.

The theorem then invokes `Atop.siegelWeilStd_of_k` from `SiegelWeilAtopField.lean`.

That final assembly itself is explicit. It constructs the intermediate statements and concludes with `Atop.fieldOf_k`.

This is a substantial internal proof architecture.

### 6.3 What remains as lower-level input

The finite theorem is not proved without hypotheses. Its chain uses a Poisson input and a continuous-transform splitting input, among others.

The final theorem in `SiegelWeilFinFinal.lean` is concise because the earlier files have already assembled the necessary ingredients. Its proof term is still a chain of theorem applications, not an axiom introduced at that final line.

The correct conclusion is:

**The archive proves its Siegel–Weil special-value theorem through a multi-stage formal development, while depending on lower-level analytic, Fourier/Poisson, representation-theoretic, and continuous-transform inputs.**

We must not shorten this to “Siegel–Weil is assumed,” but we must also not say “every ingredient of Siegel–Weil is derived from elementary foundations” without completing the lower-level dependency audit.

## 7. How the special-value theorem feeds the anisotropic statement

The file `SiegelWeilAnisoOf.lean` defines and proves

```lean
siegelWeilAniso_of
  (h1 : SiegelWeilStd)
  (h2 : FrameConj)
  (hL : FinLevel)
  (hC : Stab2Cpt) :
  SiegelWeilAniso
```

The proof has two branches, corresponding to the two orientations of the Hermitian/skew-Hermitian pair.

The key helper is `sw_transl`.

It starts with the standard Siegel–Weil value theorem and transports the result to the subgroup and height function required by the target statement. The proof uses:

- conjugation of the stabilizer into a standard frame;
- a parabolic element and a height rescaling;
- finite-level control;
- compactness of the relevant stabilizer;
- finite-dimensionality of the section orbit;
- the original doubled representation and its theta identity.

The resulting theorem supplies both `SWAniso` and `SWAnisoX`.

The second branch, `SWAnisoX`, is the one consumed by the Rallis full-section construction in the preceding investigation.

This reveals an important architectural fact: the anisotropic special-value input used by the Rallis bridge is itself derived from the standard Siegel–Weil value theorem plus geometric and finite-level transport results.

## 8. Eisenstein continuation: what is proved and what is supplied

The continuation side is separately organized.

In `HypothesesE.lean`, `EisBL` states that the Eisenstein series has:

1. a half-plane of convergence, represented by a HasSum identity;
2. differentiability of the resulting Eisenstein family there;
3. a local regularization condition near every complex parameter, expressed through a power ((s-s_0)^k);
4. differentiability of suitable bounded linear functionals applied to the regularized family.

The theorem `eisContinues_of` in `EisCont.lean` combines `EisBL` with `FrameConj` to prove `EisContinues`.

The proof is constructive:

- conjugate the subgroup into a standard frame;
- transport the section and height function;
- apply the half-plane Eisenstein input;
- multiply by the appropriate height-scaling factor;
- use the regularized family to establish the analytic continuation properties.

The specialization `eisContinues_of_k` in `ThkBaseEisCont.lean` does the same for the `_k` version.

### 8.1 What is the status of `EisBL_k`?

The structure is not the continuation theorem itself. It is the half-plane and regularization input from which continuation is proved.

The repository's `TPGHolds.lean` supplies it through

`PositivityTheory.RgEis.Hd.eisBL_k`.

That is a concrete theorem reference in the archive, not a field left unfilled in `Tools_k`.

However, this investigation has not yet followed `RgEis.Hd.eisBL_k` to every analytic estimate and imported theorem beneath it. That remains a required dependency audit.

**Finding:** the continuation theorem is proved from the stated Eisenstein half-plane/regularization input and frame-conjugacy machinery. The half-plane input itself is supplied by a separate theorem package and requires its own audit.

## 9. The decisive assembly: `TPGHolds.tools_holds_k`

The file `TPGHolds.lean` is the most revealing checkpoint because it constructs the complete `Tools_k` structure.

Its proof begins by constructing:

[
p_1 :=
operatorname{siegelWeilAniso_of_k}
(operatorname{Fin.siegelWeilStd_k})
(operatorname{frameConj_k})
(operatorname{finLevel_k})
(operatorname{stab2Cpt_k}).
]

Then it constructs the section property:

[
l_1 := operatorname{boxSecX_of_k}
(operatorname{finLevel_k})
(operatorname{stab2Cpt_k}).
]

It fills the four fields central to our previous investigation as follows:

- `swFull`: from the anisotropic special-value theorem, Eisenstein continuation, and box-section theorem;
- `boxSec`: from finite-level and compact-stabilizer results;
- `dbl`: from `dblX_k`;
- `unfold0`: from `unfold0_k`.

This is direct evidence that the package fields are assigned concrete proof terms.

The crucial upstream source is not hidden in a parameter of `rallis_k`: the repository provides a theorem constructing the package.

## 10. A dependency map of the hidden inputs

The chain can now be represented more accurately:

[
egin{array}{c}
	ext{Original Weil package } M.\text{IsWeil}\
downarrow\
	ext{Paired input }\texttt{IsPair\_k}\
downarrow\
	ext{Doubled representation }\texttt{dbl\_main}\
downarrow\
	ext{Box identity and doubled theta product}
end{array}
]

Separately:

[
egin{array}{c}
\text{Poisson/Fourier and theta-Weyl inputs}\
downarrow\
\text{Finite Siegel--Weil construction}\
\texttt{Fin.siegelWeilStd\_k}\
downarrow\
\text{Frame conjugacy + finite level + compactness}\
\downarrow\
\texttt{SiegelWeilAniso\_k}\
\downarrow\
\text{Eisenstein half-plane/regularization input}\
\downarrow\
\texttt{EisContinues\_k}\
\downarrow\
\text{Box section + special-value theorem}\
\downarrow\
\texttt{SWFullX\_k}\
end{array}
]

The two branches meet in `Tools_k`, and the Rallis bridge consumes that package.

## 11. What the source proves—and what it does not yet prove for us

### Directly verified at the inspected revision

1. `IsPair_k` explicitly contains the original Weil-representation package.
2. `dbl_main` extracts the original Weil-splitting structures and constructs the doubled representation.
3. The block-diagonal embedding `dgU` and its action on the doubled space are proved.
4. The doubled box identity `dbl_box` is proved using the original splitting laws.
5. `SiegelWeilStd` is a precise theorem-shaped special-value statement.
6. The archive constructs `Fin.siegelWeilStd_k` through the finite Siegel–Weil development.
7. `siegelWeilAniso_of` derives the anisotropic special-value statements from the standard value theorem and geometric/finite-level inputs.
8. `eisContinues_of_k` derives continuation from `EisBL_k) and frame conjugacy.
9. `TPGHolds.tools_holds_k` fills the relevant `Tools_k` fields with concrete theorem terms.

### Not established by this investigation

1. That the original Weil representation package is constructed from the most elementary definitions without any external assumptions.
2. That every local/global Fourier and Poisson input in the finite Siegel–Weil proof has been independently audited.
3. That every analytic estimate underlying `EisBL_k` has been independently reconstructed.
4. That all imported library theorems are free of additional axioms or trust assumptions.
5. That the complete Lean project builds at this revision in a fresh environment.
6. That the downstream RH theorem is mathematically correct.

A proof term in Lean establishes its conclusion relative to the environment's imported declarations and axioms. Source inspection tells us which theorem terms are used; a full trust audit requires inspecting the transitive dependency graph and running an axiom report on the relevant declarations.

## 12. GUA-W comparison: a useful boundary between structure and witness

This investigation gives us a sharper comparison than the previous one.

| GUA-W question | Mathematical witness |
|---|---|
| What is the structure? | The original paired Weil representation, its symplectic data, characters, and Schwartz spaces |
| What is the framework? | The adelic setting, Hermitian/skew-Hermitian spaces, Haar measures, and automorphic groups |
| What pattern is constructed? | The doubled representation and the factorization of the box theta sum |
| What constrains the construction? | Weil splitting, determinant characters, coordinate compatibility, and the Heisenberg action |
| What is the independent analytic witness? | The Siegel–Weil special-value identity and Eisenstein continuation |
| What is the manifestation? | The full Eisenstein section and the Rallis coefficient identity |

The important lesson is not that the GUA-W vocabulary proves a theorem. It does not.

The comparison is useful because it forces us to keep distinct:
- an object supplied as input;
- a transformation constructed from that object;
- an identity proved to be preserved by the transformation;
- an analytic theorem that supplies a value at a distinguished parameter.

That separation is exactly what makes a large formal proof auditable.

## 13. The next investigation should descend one more level

The most important remaining questions are now sharply defined.

### 042-RH-17 — The Original Weil Representation: Construction, Axioms, and Local-to-Global Assembly

We should inspect:

1. The definition of `M.IsWeil` and the precise content of `IsUWeilB`.
2. The construction of the original local Weil representations.
3. How local splittings are assembled into the global adelic representation.
4. The role of the additive character `ψ`, its standardness condition, and the character normalization.
5. Whether any existence theorem is supplied as a hypothesis or obtained by an explicit construction.
6. The transitive axiom dependencies of the original Weil-representation declarations.

### 042-RH-18 — The Siegel–Weil Proof's Analytic Leaves

After that, follow the finite Siegel–Weil theorem's lower-level inputs:

1. The Poisson summation input.
2. The theta-Weyl identities.
3. The continuous-transform splitting theorem.
4. The Fock/vacuum construction.
5. The Whittaker coefficient identities.
6. The Eisenstein regularization and leading-term argument.

The goal is to distinguish each theorem proved inside the archive from each theorem imported from Mathlib or another project module.

---

## Source register

All links below are pinned to revision `54f24d40f22dda515b978dfacfb3164991d30317`.

1. Paired Weil-representation input:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/ThetaBasicK.lean

2. Doubled representation construction:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/RatEquiv.lean

3. Doubling specialization:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/ThkBaseDblW.lean

4. Standard Siegel–Weil value statement:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/HypothesesS.lean

5. Anisotropic special-value statement:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/HypothesesX.lean

6. Standard-to-anisotropic derivation:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/SiegelWeilAnisoOf.lean

7. Eisenstein half-plane and regularization hypotheses:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/HypothesesE.lean

8. General continuation proof:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/EisCont.lean

9. Specialized continuation proof:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/ThkBaseEisCont.lean

10. Finite Siegel–Weil construction, pre-stage:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/SiegelWeilFinPre.lean

11. Finite Siegel–Weil construction, middle stage:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/SiegelWeilFinMid.lean

12. Finite Siegel–Weil core:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/SiegelWeilFinCore.lean

13. Finite Siegel–Weil final theorem:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/SiegelWeilFinFinal.lean

14. Full theorem-package construction:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGHolds.lean

15. Top-level spherical closure and supplied theorem inputs:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/SphericalLattices/SphericalClosure/CloseSph.lean

**Record boundary:** This investigation establishes that the doubling construction is proved relative to an explicitly structured original Weil-representation input, and that the Siegel–Weil special-value theorem is itself assembled through a substantial formal development. It does not claim that every foundational representation-theoretic or analytic input has been independently derived or axiom-audited. The RH conclusion remains outside the scope of this record.
