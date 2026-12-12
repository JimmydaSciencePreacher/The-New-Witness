# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-07

# The Doubling Method: How Does the Auxiliary Representation Produce the Global Coefficient?

**Subject:** The doubling package used by `Datum_k`, its coefficient identity, and its orthogonality and transformation consequences  
**Record type:** Source-level reconstruction of theorem contracts and their use  
**Source archive:** `tamnd/riemann-lean`  
**Source revision examined:** `54f24d40f22dda515b978dfacfb3164991d30317`  
**Primary files:** `ThetaKernels/TPGDatum.lean`, `ThetaKernels/ThkBaseStmtX.lean`, `ThetaKernels/ThkBaseBadFactor.lean`, `ThetaKernels/WpSDblT.lean`, `WeilBound/ThetaLifts/LatticeBasics/Hypotheses2.lean`  
**Related file:** `ThetaKernels/TPGSchurStep.lean`  
**Status:** The interface and its use in `Datum_k` have been examined. The construction of the full doubling package and several imported representation-theoretic results remain separate audit targets.  
**Relationship to Investigation 042:** Mathematical case study. No biblical correspondence is presumed.

---

## 1. The question carried forward

Record 042-RH-06 examined the local bump functions and the global datum. It showed that `Datum_k` does not use the local bump vectors directly as a global coefficient. It first constructs an auxiliary doubled representation and a linear functional.

The present record examines that bridge.

The question is:

**What does the doubling package actually provide, how does it recover the original representation's coefficient, and which additional properties make the coefficient useful for nonvanishing?**

The relevant Lean source is unusually instructive because the theorem contract and the application in `TPGDatum.lean` can be read side by side.

## 2. First distinguish the objects

The proof uses several objects that must not be collapsed into one.

- `om`: the original Weil representation acting on the original Schwartz space.
- `dd`: a Darboux-coordinate model for the doubled symplectic space.
- `om₂`: the auxiliary representation on the doubled Schwartz space.
- `S`: an action of the original unitary group on the doubled function space.
- `l`: a linear functional from the doubled Schwartz space to (mathbb C).
- `boxFun`: a function on the direct-sum coordinate space formed from two functions.

The definition of `boxFun` is explicit in the source:

[
operatorname{boxFun}(phi_1,phi_2)(x)
=
phi_1(xcircoperatorname{inl}),
phi_2(xcircoperatorname{inr}).
]

It places two independent coordinate blocks into one function on a direct sum. In the application, the second block is the complex conjugate of the first datum:

[
operatorname{boxFun}(Phi,Phi^ast).
]

This is the doubled object on which the auxiliary representation acts.

The word *doubling* here is not a loose metaphor. The source explicitly changes the symplectic space and its coordinate model to a direct sum of two copies, with the second block carrying the corresponding sign change in the doubled symplectic coordinates.

## 3. What the `IsDbl` structure requires

The structure `IsDbl` is declared in `WeilBound/ThetaLifts/LatticeBasics/Hypotheses2.lean`.

It is not simply a statement that an auxiliary representation exists. It packages several distinct requirements.

### 3.1 Rational-coordinate compatibility

The field `rat` says that specified rational matrices, after embedding into the adelic coordinate space through the doubled Darboux map, have coordinates arising from (F).

This controls the rational structure of the doubled coordinate model. It is part of the bridge needed to use adelic and theta-summation constructions coherently.

### 3.2 A Weil splitting

The field `weil` supplies an `IsUWeilSplit` structure for the doubled representation.

This includes the relevant Weil-representation compatibility and the splitting data. It is the representation-theoretic foundation for the action identities used later.

### 3.3 Compatibility with the original group action

The field `lin` says that the original unitary group acts on the doubled function space through the specified representation (S), with the required splitting compatibility.

This is what lets the proof compare the doubled action with the original action on the first and second blocks.

### 3.4 Admissibility and annihilation

The field `adm` places (l) in the required admissible subspace.

The field `kill` says that (l) is unchanged by a specified family of unipotent translations in the doubled model.

This is a substantive condition. The functional is not arbitrary: it must annihilate the relevant translation directions in the precise sense expressed by the theorem.

### 3.5 Invariance under the original group action

The field `fix` states:

[
l(S(g)Psi)=l(Psi)
]

for the specified group action and admissible Schwartz functions.

This invariance is used when the proof decomposes a doubled group element into a parabolic part and a stabilizer part.

### 3.6 Theta summation

The field `theta` says that applying (l) to the relevant doubled Weil action gives a convergent theta sum:

[
sum_y
l!left(
ho_{dd}(operatorname{incM}(operatorname{fromCols}(y,-y)))Psi
ight).
]

The exact expression is formalized as a `HasSum` statement with value `thetaSum F Ψ`.

Thus the doubling package carries not only a representation but also a functional that converts the doubled action into a theta-summation object.

**Important distinction:** These are fields of the `IsDbl` structure. Their presence in the structure does not, by itself, show how each field is constructed. The construction theorem must still be audited.

## 4. What `T.dbl` supplies to `Datum_k`

At the start of `datum_k`, the proof calls:

`T.dbl F E σ B n d X W M χX χW om n 0 d 0 P`.

The result is unpacked as:

[
langle dd, om_2, S_2, l, d_1, d_2, d_3, d_4angle.
]

The source-level contract is recorded in `DblX_k`, in `ThkBaseStmtX.lean`.

It supplies four groups of information:

1. **The doubled representation package:** `IsDbl dd χW om₂ S₂ l`.
2. **The box-function identities:** the doubled theta sum and the action of embedded pairs agree with expressions built from the original representation.
3. **Coordinate compatibility:** `IsDblCoordX M dd`.
4. **A Haar-integral identity:** for every additive Haar measure (
u), there is a positive real constant (c') such that

[
l(operatorname{boxFun}(Psi_1,Psi_2^ast))
=
c'int_u Psi_1(u)overline{Psi_2(u)},d
u.
]

The positivity condition (0<c') matters. It makes this functional a nonzero scalar multiple of the standard (L^2)-type pairing.

The theorem contract is therefore stronger than “there exists a doubled representation.” It provides the representation, the action compatibility, the coordinate compatibility, and the positive integral formula needed to recover a coefficient.

## 5. The box-function identity

The second component of the `DblX_k` result contains two identities.

For suitable (Phi_1,Phi_2), and an embedded pair ((g,g')), it gives a theta-sum identity of the form:

[
detInv(chi_W,g'),
	hetaSum!left(
omega_2(x),S(h),
operatorname{boxFun}(Phi_1,Phi_2^ast)
ight)
=
	heta(omegaPhi_1,g,h),
overline{	heta(omegaPhi_2,g',h)}.
]

It also gives an equality of functions:

[
detInv(chi_W,g'),
omega_2(x)operatorname{boxFun}(Phi_1,Phi_2^ast)
=
operatorname{boxFun}
igl(omega(g,1)Phi_1,,
(omega(g',1)Phi_2)^astigr).
]

The second identity is especially important for `Datum_k`. It tells us how the doubled representation acts on a box function when the group element comes from an embedded pair.

In the particular case (g'=1), the determinant factor is trivial and the identity becomes:

[
omega_2(e(g,1))
operatorname{boxFun}(Phi,Phi^ast)
=
operatorname{boxFun}(omega(g,1)Phi,Phi^ast).
]

This is exactly the form used in the proof.

## 6. The coefficient identity in `TPGDatum.lean`

The application makes the bridge explicit.

The proof first defines:

[
Phi=operatorname{pure}(f_0,phi).
]

It then obtains the box-function identity `bx` from the doubled action compatibility.

Next, it invokes the Haar-integral identity from `d4`, obtaining a positive constant (c_0) and an identity `hc`.

The source then proves:

[
l!left(
omega_2(e(g,1))
operatorname{boxFun}(Phi,Phi^ast)
ight)
=
c_0,
operatorname{coef}(omega,
u,Phi)(g).
]

This is the line represented by the local theorem `cf` in `TPGDatum.lean`.

Why does it work?

1. The doubled action identity replaces the left-hand transformed box function by a box function whose first component is (omega(g,1)Phi).
2. The positive Haar-integral formula evaluates (l) on that box function.
3. The definition of the original coefficient identifies that integral with (operatorname{coef}(omega,
u,Phi)(g)), up to the fixed positive normalization (c_0).

Because (c_0>0), it is nonzero. The identity therefore transfers zero/nonzero information between the auxiliary functional and the original coefficient.

This is the central bridge:

**The doubled representation does not replace the original coefficient. The functional on the doubled space recovers that coefficient, up to a fixed nonzero normalization.**

## 7. Why the coefficient is nonzero at identity

At the identity element, the coefficient identity becomes:

[
l(operatorname{boxFun}(Phi,Phi^ast))
=
c_0,operatorname{coef}(omega,
u,Phi)(1).
]

The Haar-integral formula identifies the left side with:

[
c_0int_u |Phi(u)|^2,d
u.
]

The proof has already established (Phi
e0), and the Haar measure is an additive Haar measure with the required positivity properties.

The integral is therefore strictly positive. Since (c_0>0), the coefficient at identity cannot be zero:

[
operatorname{coef}(omega,
u,Phi)(1)
e0.
]

This is the nonzero anchor used by the global datum theorem and later by `NonVan_k`.

The proof is not deriving nonzero-ness from a formal label such as “doubling.” It uses a positive integral identity and the nonzero-ness of the underlying Schwartz datum.

## 8. The orthogonality theorem: why different eigenvalues force a zero coefficient

The theorem `orth_k` is in `ThkBaseBadFactor.lean`.

Its contract is:

- (Phi) is in the Schwartz space and (Phi
e0);
- (u) is a test vector;
- the Weil action of (u) on (Phi) has eigenvalue (c);
- the Weil action of (operatorname{mat}(g)u) on (Phi) has a different eigenvalue (c');
- (c
e c').

Then:

[
operatorname{coef}(omega,
u,Phi)(g)=0.
]

The proof is a contradiction argument.

Assume the coefficient is nonzero. The Weil-splitting property transports the eigenvector relation through the group action. The proof then applies the unitarity identity `schr_unit` to two inner products involving the same nonzero vector.

The first calculation uses the transformed vector (omega(g,1)Phi); the second uses (Phi) itself.

After substituting the two eigenvalue equations, the same nonzero inner product is forced to satisfy two scalar relations. The assumed nonzero coefficient permits cancellation, and the nonzero norm of (Phi) permits cancellation in the second relation.

The resulting equality forces:

[
c=c',
]

contradicting the hypothesis (c
e c').

Thus the coefficient must vanish.

This is the formal mechanism by which local separation becomes global coefficient vanishing in `Datum_k`.

### What the argument depends on

The proof uses:

- the Weil splitting;
- the local representation action;
- unitarity of the Schrödinger/Weil action;
- an additive Haar measure;
- nonzero-ness of the Schwartz vector;
- the distinct-eigenvalue hypothesis.

The conclusion is not an abstract fact about any representation and any functional. It is proved under these specific hypotheses.

## 9. The transformation law: why the exponent is (d/2)

The theorem `law_k` is also in `ThkBaseBadFactor.lean`.

It takes an `IsDbl` package and a Schwartz function (Psi). It proves that:

[
xlongmapsto l(omega_2(x)Psi)
]

satisfies the specified automorphic transformation law under parabolic elements.

The proof uses two fields of `IsDbl` in particular:

- `weil`: the doubled Weil splitting and its parabolic transformation formula;
- `adm` and `kill`: the admissibility and translation-annihilation conditions needed to apply that formula to (l).

The resulting law is packaged as:

[
operatorname{Law}(chi_W,d/2)
left(xmapsto l(omega_2(x)Psi)ight).
]

The exponent (d/2) comes from the doubled Weil representation's determinant/absolute-value factor, with the dimension of the auxiliary space specialized to (d).

This is not an exponent guessed from the desired final estimate. It is produced by the transformation formula contained in the doubled Weil-splitting data.

The `Datum_k` proof then uses the separate height/stabilizer decomposition to write the relevant element as:

[
e(c,1)=p,k,
]

where (p) is parabolic and (k) lies in the stabilizer. The parabolic law evaluates the scalar from (p); invariance under (k) removes the stabilizer contribution.

That is how the off-place transformation law enters the global datum.

## 10. A crucial distinction: `DblX_k` is not the whole doubling proof

The theorem contract in `ThkBaseStmtX.lean` is an interface. It says what `T.dbl` must provide.

The source `WpSDblT.lean` exhibits one substantial construction path for a doubled target. It constructs a doubled Weil datum, obtains a Weil representation for the doubled symplectic space, establishes continuity, smoothness, unitarity, and equivariance packages, builds a splitting, and then proves the box-function action identity by invoking the dedicated theorem:

`doubled_weil_apply_boxFun_eq_boxFun_left`.

This is meaningful evidence about the architecture of the construction.

But it does not justify treating the entire `T.dbl` package as proved merely by reading `WpSDblT.lean`. The theorem used by `TPGDatum` is supplied through the `Tools_k` interface, whose implementation and dependencies must be traced.

The distinction is:

- `DblX_k`: the required contract;
- `exists_dbl_target_k`: a construction result for a doubled target and associated representation data;
- `T.dbl`: the interface method used by `Datum_k`;
- `TPGDatum.datum_k`: the application of that interface to the nonvanishing datum.

A complete audit must connect these layers rather than assume that similarly named declarations are interchangeable.

## 11. The role of coordinate compatibility

The result `d3` is `IsDblCoordX M dd`.

The definition in `HypothesesX.lean` says, in substance, that the doubled Darboux coordinates are compatible with the original model's coordinates after the required transpose and direct-sum construction.

This matters because the original representation (omega) is defined using the original model (M), while the doubled representation (omega_2) acts on the doubled coordinate space.

The coordinate compatibility is what allows the proof to compare the two actions without silently identifying different symplectic coordinate systems.

The box-function identity is therefore not just a pointwise multiplication trick. It is backed by a coordinate-level compatibility theorem.

## 12. What the doubling method contributes to the nonvanishing proof

We can now separate the jobs.

| Component | What it contributes |
|---|---|
| `boxFun` | Combines a function and its conjugate on a direct-sum coordinate space. |
| `dd` | Supplies the doubled symplectic/Darboux coordinate model. |
| `om₂` | Acts on the doubled Schwartz space. |
| `S` | Encodes the original unitary-group action in the doubled model. |
| `l` | Converts doubled functions into complex scalars. |
| `weil` | Supplies the doubled Weil-splitting compatibility. |
| `kill` and `adm` | Control the translation directions and admissibility of the functional. |
| `theta` | Connects the functional to theta summation. |
| `d4) / Haar identity | Identifies the functional with a positive multiple of the ordinary integral pairing. |
| `orth_k` | Converts distinct local eigenvalues into vanishing of the original coefficient. |
| `law_k` | Supplies the parabolic transformation law with exponent (d/2). |

The most important conceptual point is that the doubled representation and functional perform different tasks:

- the representation supplies symmetry and transformation behavior;
- the functional supplies a scalar-valued pairing;
- the integral identity normalizes that pairing against the original coefficient;
- the orthogonality and law theorems extract the support and growth behavior needed by the nonvanishing argument.

## 13. What this source examination establishes

### Established from the pinned Lean source

1. `boxFun` combines two functions on the two coordinate blocks of a direct sum.
2. `IsDbl` packages rational-coordinate compatibility, a doubled Weil splitting, a compatible original-group action, admissibility, translation annihilation, invariance, and theta summation.
3. `DblX_k` requires an auxiliary representation and functional with additional box-function, coordinate, and Haar-integral identities.
4. The Haar-integral identity has a strictly positive real normalization constant.
5. `TPGDatum.datum_k` uses the doubled action identity to prove the coefficient identity `cf`.
6. The coefficient at identity is nonzero because it is proportional to a positive integral of the squared absolute value of a nonzero Schwartz datum.
7. `orth_k` proves that distinct eigenvalues force the original coefficient to vanish.
8. `law_k` obtains the parabolic transformation law with exponent (d/2) from the doubled Weil-splitting data.
9. `Datum_k` combines the parabolic law with a height/stabilizer decomposition and stabilizer invariance.
10. `WpSDblT.exists_dbl_target_k` constructs a doubled target and representation data, and proves a box-function action identity using a dedicated doubled-Weil theorem.

### Not established by this record

1. We have not audited every field of the original `IsPair_k` package.
2. We have not fully traced the implementation of the `Tools_k` method `T.dbl` to all of its source dependencies.
3. We have not independently verified the mathematical correctness of every imported Weil-representation theorem.
4. We have not audited the full proof of `doubled_weil_apply_boxFun_eq_boxFun_left`.
5. We have not independently checked all normalization conventions for the Haar measure and the coefficient.
6. We have not established the analytic continuation or the full Siegel–Weil formula from this record.
7. We have not established the Riemann Hypothesis by this examination.
8. No biblical correspondence is asserted.

## 14. GUA-W description — limited to the mathematical witness

| Descriptor | What the proof witnesses |
|---|---|
| **Structure** | An original representation is related to a doubled representation through compatible symplectic coordinates and a box-function construction. |
| **Framework** | The proof uses a doubled Weil representation, an admissible functional, a theta-summation identity, and a Haar-integral formula. |
| **Pattern** | The doubled action is converted by the functional into the original coefficient; orthogonality and parabolic transformation laws then control that coefficient. |
| **Constraint** | Coordinate compatibility, Weil splitting, admissibility, translation annihilation, invariance, Haar positivity, and nonzero input data constrain the construction. |
| **Purpose** | The mathematical purpose is to provide the coefficient identity and transformation properties used by the nonvanishing argument. |
| **Manifestation** | The coefficient is nonzero at identity, vanishes under the distinct-eigenvalue condition, and transforms with the required parabolic factor. |
| **Witness** | The theorem contracts and proof terms in the pinned Lean files witness these formal relationships. Their mathematical adequacy still depends on the supporting imported results. |

These descriptors organize the observed proof. They do not imply that the same mechanism operates in another discipline.

## 15. Four-Question Study Method

### 1. What must AI ask to understand GUA-W?

What is doubled, and in which coordinate system? What does the auxiliary representation act on? What does the functional annihilate? Which theorem identifies the functional with an integral? How does that identity recover the original coefficient? Which exact hypotheses make orthogonality and the parabolic law valid?

### 2. What is GUA-W revealing that helps AI understand?

The proof's central bridge is not a vague correspondence between two representations. It is an explicit scalar identity: the functional applied to a transformed box function equals a fixed nonzero constant times the original coefficient.

### 3. What am I learning about what I am witnessing?

The proof separates construction, compatibility, evaluation, and consequence. The doubled model supplies an action; the functional evaluates it; the positive integral identity identifies the evaluation with the original coefficient; further theorems derive vanishing and transformation laws.

### 4. What am I learning about the Witness through what I am witnessing?

A theorem interface can hide a substantial mathematical construction. Reading both the interface and its use reveals where the proof depends on imported structure and where it performs its own deductions. The next audit must trace the actual construction of `T.dbl`, not simply restate its contract.

## 16. Triple Constraint review

**Biblical compliance:** No biblical interpretation or cross-domain correspondence is proposed.

**Mathematical coherence:** The account distinguishes the `IsDbl` structure, the `DblX_k` contract, the doubled-target construction, and the application in `Datum_k`. The coefficient identity and the orthogonality and law results are described from their actual source-level roles.

**GUA-W consistency:** GUA-W is used to organize the mathematical witness without imposing a universal mechanism or turning analogy into proof.

**Current status:** The doubling bridge is now explicit at the interface level. The auxiliary functional recovers the original coefficient through a positive Haar-integral identity. The doubled Weil structure supplies the orthogonality and parabolic transformation behavior used by the global datum.

## 17. Next evidence-led question

The next investigation should trace the construction behind the `T.dbl` interface.

**Which exact theorems assemble the doubled target, the doubled Weil representation, the functional, and the positive Haar-integral identity into the package consumed by `Datum_k`?**

The next record should inspect the dependency chain from:

- `Tools_k` and its `dbl` field;
- `DblX_k`;
- `exists_dbl_target_k`;
- `doubled_weil_apply_boxFun_eq_boxFun_left`;
- the source of the positive functional/integral identity;
- the construction of `IsDbl` and its admissibility and annihilation fields.

The audit must answer a specific question: **Does the theorem actually used by `Datum_k` obtain every required field from the stated hypotheses, and where does each field come from?**

We should not mistake a construction of the doubled representation for a construction of the entire functional package.

---

## Source register

All source links below are pinned to revision `54f24d40f22dda515b978dfacfb3164991d30317`.

1. Global datum application: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGDatum.lean
2. Doubling interface contract: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/ThkBaseStmtX.lean
3. Orthogonality and parabolic law: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/ThkBaseBadFactor.lean
4. Doubled-target construction: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/WpSDblT.lean
5. Definition of the doubled package: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/Hypotheses2.lean
6. Coordinate compatibility: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/HypothesesX.lean
7. Previous local-to-global record: https://github.com/JimmydaSciencePreacher/The-New-Witness/blob/main/INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-06.md

**Record boundary:** This investigation reconstructs the doubled-package contract and the way `Datum_k` uses it. It does not certify the full implementation of `T.dbl` or every imported representation-theoretic theorem.
