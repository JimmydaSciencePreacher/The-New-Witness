# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-05

# The Nonvanishing Mechanism: How Does the Theta-Lift Avoid Being Zero?

**Subject:** The proof of `UpperTheory.TP.nonVan_k`  
**Record type:** Source-level proof reconstruction and analytic dependency examination  
**Source archive:** `tamnd/riemann-lean`  
**Source revision examined:** `54f24d40f22dda515b978dfacfb3164991d30317`  
**Primary file:** `ThetaKernels/TPGNonVan.lean`  
**Supporting files:** `GalTPDefs.lean`, `MatrixCoefficientBoundedByValueAtOne.lean`, `ExistsFinitePlacesIntegralMemNhdsOne.lean`, `ExistsFiniteUnramifiedOutsideOfIsHecke.lean`, `UnitaryLocalGroupLeOffPlacesEmpty.lean`, `UnitaryAdelicMemOfLocalGroupsNearOne.lean`, `HaarMeasureTripleProductDecomposition.lean`, `TPGBumpAny.lean`, `TPGDatum.lean`, `TPGTail.lean`, `TPGRallis.lean`, `TPGSchurStep.lean`, `BlockDeterminants/AbsNe.lean`  
**Status:** Main proof body and central interfaces examined; several supporting theorems still require independent mathematical and literature-level audit  
**Relationship to Investigation 042:** Mathematical case study. No biblical correspondence is presumed.

---

## 1. Research question

Record 042-RH-04 traced the construction of the target theta-lift representation. It identified `NonVan_k` as a necessary intermediate result: before automorphy and projection can be used to produce the target representation, the theta-lift expression must be shown to be nonzero.

The present question is:

**What does the Lean proof actually do to establish that the theta-lift expression cannot be zero?**

The relevant theorem is proved in:

`lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGNonVan.lean`

We examine the theorem statement first, then follow the proof in its actual order. We distinguish:

- the result asserted by each dependency;
- the construction performed in `nonVan_k`;
- the analytic contradiction at the end;
- what has not yet been independently verified.

The source revision is pinned throughout so that the observations can be reproduced.

## 2. The exact nonvanishing target

In `GalTPDefs.lean`, `NonVan_k` has the following logical shape.

Under the hypotheses of a compatible Weil representation, positive source dimension, the required base-change identifications, and the dimension condition

[
2n le d,
]

together with a height function whose sufficiently large powers are integrable and the strict threshold

[
t_0 < d/2,
]

suppose we have:

- an automorphic representation (U);
- a nonzero polynomial datum (f_0);
- a nonzero automorphic vector (phi);
- the compatibility condition `SameType om e U f₀ φ`.

Then the theorem asserts the existence of a finite-place datum (phi_f) such that

[
operatorname{IsFin}(M,phi_f)
]

and

[
operatorname{lift}
igl(M,omega,operatorname{pure}(f_0,phi_f),
phicirc e^{-1}igr)
e 0.
]

This is not a statement that every possible Schwartz datum produces a nonzero lift. It is an existence result: the proof constructs a suitable finite-place datum from the supplied nonzero input data.

The distinction is important. The proof is allowed to choose local test functions, but it must prove that the resulting global datum has the required finiteness and nonvanishing properties.

## 3. The dependency contract

The theorem body receives eight principal inputs:

| Input | Role in the proof |
|---|---|
| `Tools_k` | Supplies compactness, theta-kernel, model, and structural results used by the construction. |
| `Rallis_k` | Gives integrability of the coefficient–matrix-coefficient product and says that a zero lift forces its integral to be zero. |
| `Decomp_k` | Supplies the adelic subgroup decomposition and compactness/closedness properties. |
| `BumpAny_k` | Produces local bump data supported in any prescribed identity neighborhood. |
| `Datum_k` | Controls the global coefficient: nonzero at identity, zero off the selected local subgroup, and a controlled transformation law. |
| `Tail_k` | Makes the height-weighted contribution outside the integral subgroup sufficiently small. |
| `AbsNe` | An abstract measure-theoretic nonvanishing principle combining the preceding estimates. |
| `SchurStep_k` | Supplies a nonzero scalar identity for an integral over the compact/infinite subgroup. |

These are not interchangeable labels for one theorem. Their types impose different mathematical responsibilities.

The proof of `nonVan_k` is therefore a synthesis theorem. It does not prove all eight ingredients from scratch inside one file. Their own proofs and dependencies remain part of the audit.

## 4. Step one — normalize and bound the matrix coefficient

The proof first transports the automorphic vector to the unitary group attached to the Hermitian space:

[
phi'=phicirc e^{-1}.
]

It establishes that (phi') is an automorphic function and remains nonzero.

It then invokes:

`UpperTheory.matrix_coefficient_bounded_by_value_at_one`

from `MatrixCoefficientBoundedByValueAtOne.lean`.

The result supplies a positive real number (r) such that

[
mc(M,phi')(1)=r
]

and

[
|mc(M,phi')(g)|le r
quad	ext{for every }g.
]

The supporting proof is worth noticing. It uses compactness of the relevant quotient/fundamental-domain setting to obtain boundedness of the automorphic function. It identifies the matrix coefficient at the identity with the integral of (|phi'|^2) over a fundamental domain. Since (phi'
e0), that integral is positive. A Cauchy–Schwarz estimate and invariance of the fundamental-domain integral then bound every translated matrix coefficient by its value at the identity.

**What this gives the nonvanishing proof:** a globally defined coefficient with a positive normalization at the identity and a uniform upper bound. Later, the proof will compare a positive contribution from an integral subgroup against a controlled tail outside it.

This is a concrete analytic input, not merely a formal assertion that the matrix coefficient is “well behaved.”

## 5. Step two — find an identity neighborhood on which the vector is fixed

The proof next uses the open stabilizer condition for the automorphic vector.

It obtains an open set (N) containing the identity such that elements of (N) that also lie in the specified subgroup away from no finite places fix (phi') under right translation:

[
phi'(yg)=phi'(y).
]

The relevant subgroup is denoted in the source by `gOff ... ∅`.

The proof then invokes:

`exists_finite_places_integral_mem_nhds_one`.

This result supplies a finite set of places (S_0) with the property that

[
gin gOff(S_0),quad IntAll(g)
quadLongrightarrowquad gin N.
]

The mechanism behind this lemma is not simply a compactness slogan. Its proof considers the compact set of integral adelic elements outside the interior of (N), and the decreasing family of off-place subgroups. If an element belonged to every such subgroup and were integral everywhere, its finite and infinite components would force it to be the identity. The compactness argument then shows that a sufficiently large finite set of places already excludes all the unwanted elements.

**Interpretation bounded to the source:** after excluding finitely many places, an integral element in the remaining off-place subgroup lies in the neighborhood that fixes the chosen automorphic vector.

This is one of the local-to-global transitions on which the proof depends.

## 6. Step three — enlarge the finite set for ramification and the tail estimate

The proof also obtains a finite set (R) outside which the Hecke character (chi_W) is unramified.

It then invokes `Tail_k`, starting from (S_0cup R), to obtain a larger finite set (S) such that:

1. (S_0cup Rsubseteq S);
2. the height-weighted measure of the non-integral part of (gOff(S)) is strictly smaller than the measure of its integral part.

In the source, the relevant inequality has the form

[
int_{{cin gOff(S):,
eg IntAll(c)}}
a(arepsilon(c,1))^{d/2},dmu_C
<
mu_C{cin gOff(S):IntAll(c)}.
]

The exponent (d/2) is not arbitrary. It is the exponent appearing in the coefficient bound supplied by the Datum and Schur-step inputs. The earlier height threshold (t_0<d/2) and integrability hypothesis make this use possible.

The proof also records that (chi_W) is unramified outside (S). This is needed by the local-to-global datum construction.

**What this step accomplishes:** it creates a finite exceptional set large enough to handle both the automorphic fixed-neighborhood condition and the character's ramification, while making the remaining non-integral tail quantitatively small.

## 7. Step four — construct local bump functions

For each place (vin S), the proof applies `BumpAny_k`.

The result gives a subgroup (H_v) and a local function (phi_v) with the required bump properties, with

[
H_vsubseteq N.
]

The global finite-place function is then defined by cases:

[
phi_f(v)=
egin{cases}
phi_v,&vin S,\
M.mathrm{vac}(v),&v
otin S.
end{cases}
]

The proof explicitly establishes `IsFin M φf`. The reason is visible in the construction: only finitely many places use the specially chosen bump functions; outside (S), the function is the prescribed vacuum vector.

A point worth preserving: the proof does not merely choose arbitrary compactly supported functions at finitely many places. The bump functions are selected so that their supporting subgroups lie inside the previously obtained neighborhood (N), and they also satisfy the local Weil-representation conditions required by the datum theorem.

The detailed construction of `BumpAny_k` is in `TPGBumpAny.lean`. Its proof invokes local representation and lattice-datum constructions. That file deserves a deeper examination of its own; this record does not claim to have reconstructed every local algebraic step in it.

## 8. Step five — obtain the global coefficient and its transformation law

Now the proof invokes `Datum_k` with the chosen finite set (S), local subgroups (H_v), and the function (phi_f).

This result supplies two especially important facts.

### 8.1 The coefficient is nonzero at the identity

[
operatorname{coef}(omega,
u,operatorname{pure}(f_0,phi_f))(1)
e0.
]

Call this coefficient (C(g)).

This is the nonzero quantity that the final contradiction will preserve.

### 8.2 The coefficient has controlled behavior on the three subgroup components

The decomposition theorem supplies subgroups written:

- (gInf): the infinite/integral component;
- (gAt(S)): the component controlled by the selected finite places;
- (gOff(S)): the off-place component.

For (xin gInf), (bin gAt(S)), and (cin gOff(S)), the Datum result gives:

- if (b) is outside the subgroup generated by the selected (H_v), then (C(xbc)=0);
- otherwise there is a scalar (s(c)) such that
  [
  |s(c)|=a(arepsilon(c,1))^{d/2};
  ]
- if (c) is integral everywhere, then (s(c)=1);
- for (b) in the selected local subgroup,
  [
  C(xbc)=s(c),C(x).
  ]

This is the central localization property.

The coefficient is concentrated in the chosen subgroup direction, and its change in the off-place direction is measured by the height function. On the integral part of the off-place subgroup, that change disappears: (s(c)=1).

The proof of `Datum_k` is in `TPGDatum.lean`. Its statement and proof use the adelic decomposition, local integrality conditions, and the local bump data. The exact construction of the coefficient and its transformation law should be checked there in a dedicated follow-up.

## 9. Step six — identify the three-factor adelic decomposition

The proof uses `Decomp_k` to obtain a topological group isomorphism of the form

[
gInf	imes gAt(S)	imes gOff(S)
;simeq;
UA.
]

The multiplication map is explicitly recorded:

[
(x,b,c)longmapsto xbc.
]

The decomposition result also supplies the topological properties needed for measure theory:

- the infinite component is compact;
- the two other components are closed;
- the relevant integral subgroup is compact and open;
- the subgroup factors commute in the required way;
- the decomposition is compatible with the local group constructions.

The proof equips the three factors with Haar measures and invokes the Haar-measure product decomposition theorem. This identifies integration on the full group with integration on the product of the three factors, up to a positive scalar normalization.

This matters because the final measure argument is formulated on a product space. The proof must justify that the product integral is genuinely the integral of the original function on the adelic group, up to the Haar normalization factor.

The supporting result is:

`UpperTheory.haarMeasure_triple_product_decomposition`.

It is a general theorem about Haar measures on closed subgroups whose multiplication map is a topological group isomorphism. The source proof uses uniqueness of Haar measure up to scalar.

## 10. Step seven — use the Schur-type identity

The proof now applies `SchurStep_k`.

It supplies a scalar

[
kappa
e0
]

such that, for every off-place element (c), the integral over the infinite component satisfies

[
int_{gInf}
C(x),
overline{mc(M,phi')(xc)}
,dmu_A(x)
=
kappa,C(1),
overline{mc(M,phi')(c)}.
]

The exact source uses the coefficient and matrix-coefficient notation shown in the Lean declaration. The displayed equation is a readable rendering of that declaration.

Why is this important?

The integral over (gInf) is no longer an uncontrolled expression. It has been reduced to:

- the nonzero scalar (kappa);
- the nonzero coefficient (C(1));
- the matrix coefficient evaluated at (c).

The Schur-type argument is grounded in an irreducible finite-dimensional representation and an invariant sesquilinear form. The proof constructs the relevant representation space from the automorphic vector and uses irreducibility to identify invariant forms up to scalar.

This is the point at which the representation-theoretic input enters the final analytic comparison.

The result is not merely called “Schur” because the name sounds appropriate. The source file `TPGSchurStep.lean` explicitly constructs an invariant sesquilinear form, invokes uniqueness of such a form in the irreducible setting, and obtains the scalar relation.

The full proof still deserves an independent check of its representation-space construction and all hypotheses passed to the irreducibility result.

## 11. Step eight — the abstract nonvanishing lemma

The final analytic ingredient is `AbsNe`, proved in:

`BlockDeterminants/AbsNe.lean`.

Its statement is abstract. It concerns a measurable product space (A	imes B	imes C), measurable subsets (Hsubseteq B) and (Ksubseteq C), and a complex-valued integrable function (f).

Its hypotheses encode the structure established in the previous steps:

1. On (H	imes C), the function has a product form involving (kappa), (s(c)), and (c_0(c)).
2. Outside (H), it vanishes.
3. On (K), the product (s(c)c_0(c)) is a fixed positive real number (r).
4. Outside (K), its size is bounded by a weight (w(c)) times (r).
5. The weighted integral outside (K) is strictly smaller than the measure of (K).
6. (kappa
e0), (r>0), and (H) has positive finite measure.

The lemma proves:

[
int_{A	imes B	imes C} f
e0.
]

The contradiction is a measure comparison.

If the total integral were zero, the integral over (K) would have to be canceled by the integral over its complement. But on (K), the integrand has a fixed positive magnitude (r). Outside (K), the absolute value is bounded by a weight whose total integral is strictly too small to cancel the contribution from (K).

The source makes this precise using integrability, Fubini/Tonelli-style product-integral manipulations, the norm bound for integrals, and the strict tail inequality.

This is the final analytic engine: a positive contribution on the integral region cannot be canceled by a tail whose total bound is smaller.

## 12. How the proof instantiates the abstract lemma

The final section of `nonVan_k` supplies the abstract variables with the concrete adelic data.

| Abstract role in `AbsNe` | Concrete object in `nonVan_k` |
|---|---|
| (A) | (gInf) |
| (B) | (gAt(S)) |
| (C) | (gOff(S)) |
| (H) | The subgroup generated by the local (H_v) inside (gAt(S)) |
| (K) | The integral elements in (gOff(S)) |
| (f) | The coefficient times the conjugated matrix coefficient on the three factors |
| (s(c)) | The scalar supplied by `Datum_k` |
| (c_0(c)) | The conjugated matrix coefficient ( overline{mc(M,phi')(c)} ) |
| (kappa) | The nonzero scalar supplied by `SchurStep_k` |
| (r) | The positive identity value of the matrix coefficient |
| (w(c)) | The height weight (a(arepsilon(c,1))^{d/2}) |

The proof checks the abstract hypotheses one by one:

- measurability and openness of the selected subgroup;
- positive measure of the local subgroup;
- finiteness of the relevant measures;
- nonzero product (kappa C(1));
- the Schur identity on the infinite component;
- the vanishing and transformation properties from `Datum_k`;
- the bound from the matrix coefficient;
- the strict tail estimate from `Tail_k).

The Haar decomposition transports the full-group integral to the three-factor product integral.

Consequently, the integral of the coefficient–matrix-coefficient product on the full unitary group is nonzero.

## 13. The final contradiction — why the lift cannot vanish

At the beginning of the proof, `Rallis_k` was supplied with the data and the integrability threshold.

It gives:

[
	ext{if the theta lift is zero, then the coefficient–matrix-coefficient integral is zero.}
]

The preceding construction establishes that this same integral is nonzero.

Assume, for contradiction, that

[
operatorname{lift}
igl(M,omega,operatorname{pure}(f_0,phi_f),phi'igr)=0.
]

Then the Rallis input forces the integral to be zero.

But the Schur identity, adelic decomposition, Datum properties, matrix-coefficient bound, and strict tail estimate—combined through `AbsNe`—force the integral to be nonzero.

Contradiction.

Therefore,

[
operatorname{lift}
igl(M,omega,operatorname{pure}(f_0,phi_f),phi'igr)
e0.
]

That is the conclusion required by `NonVan_k`.

Notice the logical shape: the proof does not directly estimate the theta lift at one point. It proves nonzero-ness of an auxiliary integral, then uses the Rallis implication to show that a zero lift would make that integral vanish.

## 14. What is established by this source examination?

### Established from the pinned Lean source

1. `NonVan_k` asserts existence of a finite-place datum (phi_f) for which the specified theta-lift expression is nonzero.
2. The proof obtains a positive identity value and a global bound for the matrix coefficient.
3. It constructs an identity neighborhood on which the automorphic vector is fixed by the relevant subgroup.
4. It enlarges a finite set of places to control ramification and the height-weighted tail.
5. It chooses local bump functions and combines them with vacuum data outside a finite set.
6. It invokes `Datum_k` to obtain a coefficient nonzero at identity with controlled support and transformation behavior.
7. It uses a three-factor adelic decomposition and a Haar-measure product formula.
8. It invokes `SchurStep_k` to reduce the infinite-component integral to a nonzero scalar multiple of the coefficient and matrix coefficient at the off-place element.
9. It applies `AbsNe` to prove that the full integral is nonzero.
10. It invokes `Rallis_k` to contradict the consequence that a zero lift would force that integral to vanish.

### Not established by this record

1. We have not independently reconstructed every local calculation in `TPGBumpAny.lean`.
2. We have not independently reconstructed the full coefficient construction in `TPGDatum.lean`.
3. We have not audited every estimate used to prove `Tail_k`.
4. We have not independently checked the entire Rallis identity proof against its mathematical source and normalization conventions.
5. We have not fully audited the representation-theoretic hypotheses and irreducibility construction in `TPGSchurStep.lean`.
6. We have not independently checked every foundational adelic decomposition and Haar-measure normalization against the relevant literature.
7. We have not completed the full dependency audit of `Tools_k`.
8. We have established no biblical correspondence.
9. We have not established the Riemann Hypothesis by this record alone. This is one component in a much larger formal dependency chain.

## 15. GUA-W description — limited to the mathematical witness

| Descriptor | What the proof witnesses |
|---|---|
| **Structure** | Nonvanishing is obtained by constructing a finite-place test datum and a global integral contradiction. |
| **Framework** | The proof combines automorphic functions, matrix coefficients, local Weil-representation data, adelic subgroups, Haar measures, and a height function. |
| **Pattern** | Local control is assembled into a global coefficient; the global integral is decomposed; a positive integral-region contribution is shown to exceed the controlled tail. |
| **Constraint** | Dimension, integrability, ramification, local support, compactness, measure finiteness, and representation-theoretic hypotheses govern the construction. |
| **Purpose** | No claim about ultimate purpose is established by this mathematical argument. |
| **Manifestation** | The selected theta-lift expression is proved nonzero. |
| **Witness** | The Lean proof term and the exact theorem interfaces witness the formal result; mathematical understanding requires auditing the auxiliary proofs and their assumptions. |

These descriptors organize the observed proof. They do not establish that the same mechanism operates in another discipline.

## 16. Four-Question Study Method

### 1. What must AI ask to understand GUA-W?

What exact object is required to be nonzero? What is the auxiliary integral? Which input makes it vanish if the lift is zero? Which construction makes it nonzero? Where does local information enter the global argument? What prevents the tail from canceling the integral-region contribution?

### 2. What is GUA-W revealing that helps AI understand?

The proof's parts have distinct responsibilities. Local bump functions create controlled support. The datum theorem controls the coefficient. The adelic decomposition makes the product integral available. The Schur step supplies a scalar identity. The tail estimate controls the complement. The abstract measure lemma converts these facts into nonvanishing.

### 3. What am I learning about what I am witnessing?

The nonzero lift is not obtained by assertion or by a single formal rewrite. It is obtained through a sequence of constructions and estimates. In particular, the proof separates the nonvanishing of an auxiliary integral from the implication that a zero theta lift would force that integral to vanish.

### 4. What am I learning about the Witness through what I am witnessing?

A theorem name such as “Rallis,” “Schur,” or “nonvanishing” is not a substitute for reading the type and proof. A reliable examination records the exact logical implication, the data passed to it, and the role it plays in the final contradiction.

## 17. Triple Constraint review

**Biblical compliance:** No biblical interpretation or cross-domain correspondence is proposed.

**Scientific/mathematical coherence:** The proof sequence is read from the pinned Lean source. The logical mechanism of the final contradiction is reconstructed from the theorem interfaces and proof body. Several auxiliary proofs and their external mathematical justifications remain open audit items.

**GUA-W consistency:** The record distinguishes the formal statement, local constructions, global assembly, analytic estimates, and final inference. It does not impose a correspondence.

**Current status:** The principal architecture of `NonVan_k` is now visible. The proof establishes nonvanishing by contradiction through an auxiliary integral whose nonzero value is forced by local-to-global control and a strict tail bound.

## 18. Next evidence-led question

We should now examine the local construction rather than immediately move to automorphy.

The next question is:

**How does `BumpAny_k` construct the local subgroup and bump function, and how does `Datum_k` turn those local choices into a global coefficient with the exact support and transformation properties used by nonvanishing?**

The next record should examine `TPGBumpAny.lean` and `TPGDatum.lean` directly, beginning with their theorem statements and then tracing the local Weil representation, lattice datum, and coefficient construction.

---

## Source register

All links below are pinned to the same source revision.

1. Exact nonvanishing proof: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGNonVan.lean
2. Definitions of `NonVan_k`, `Rallis_k`, `Decomp_k`, `BumpAny_k`, `Datum_k`, `Tail_k`, and `SchurStep_k`: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/GalTPDefs.lean
3. Matrix-coefficient bound: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/AdelicQuotients/MatrixCoefficientBoundedByValueAtOne.lean
4. Finite-place neighborhood lemma: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/ExistsFinitePlacesIntegralMemNhdsOne.lean
5. Finite unramified-place lemma: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/ExistsFiniteUnramifiedOutsideOfIsHecke.lean
6. Local subgroup inclusion in the off-place subgroup: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/AdelicQuotients/UnitaryLocalGroupLeOffPlacesEmpty.lean
7. Openness from local groups near identity: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/AdelicQuotients/UnitaryAdelicMemOfLocalGroupsNearOne.lean
8. Haar measure product decomposition: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/AdelicQuotients/HaarMeasureTripleProductDecomposition.lean
9. Local bump construction: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGBumpAny.lean
10. Global datum construction: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGDatum.lean
11. Tail estimate: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGTail.lean
12. Rallis input: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGRallis.lean
13. Schur-type identity: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGSchurStep.lean
14. Abstract measure nonvanishing lemma: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/BlockDeterminants/AbsNe.lean
15. Three-factor subgroup decomposition and properties: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGDecomp.lean

**Record boundary:** This record reconstructs the principal nonvanishing mechanism in `TPGNonVan.lean`. It does not claim that every supporting theorem has been independently verified against the mathematical literature, nor does it claim to complete the proof of the Riemann Hypothesis.
