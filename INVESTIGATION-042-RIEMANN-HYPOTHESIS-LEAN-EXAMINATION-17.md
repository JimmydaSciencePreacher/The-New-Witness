# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-17

# The Original Weil Representation Is Constructed, Not Merely Assumed: From Lattice Vacua to the Adelic Pair

Research field: Heisenberg representations / lattice theory / Weil representation / adelic transport / theta correspondence / Siegel–Weil formula / formal verification

Source archive: `tamnd/riemann-lean`

Source revision examined: `54f24d40f22dda515b978dfacfb3164991d30317`

Primary sources inspected:
- `BlockTheory/DivisorBase/WeilTensorModels.lean`
- `Definitions/Divisors/CTSmallCone.lean`
- `Definitions/Divisors/HilbertNinetyQuotientHomEqIff.lean`
- `Reductions/WeilPairs/LatRep.lean`
- `Reductions/WeilPairs/IsScalarOneOfComm.lean`
- `Reductions/WeilPairs/WeilPairExistence/ExistsIsWeilDatumOF.lean`
- `Reductions/WeilPairs/WeilPairExistence/ExistsIsUWeilPairCm.lean`
- `Reductions/WeilPairs/WeilPairExistence/WeilEx.lean`
- `ThetaKernels/WpSDat.lean`
- `ThetaKernels/WpSTop.lean`
- `ThetaKernels/ThkTowStmt.lean`
- `ThetaKernels/TPGHolds.lean`
- `ThetaKernels/SiegelWeilFinPre.lean`
- `ThetaKernels/SiegelWeilFinMid.lean`
- `ThetaKernels/SiegelWeilFinLt.lean`
- `ThetaKernels/SiegelWeilFinFinal.lean`
- `ThetaKernels/SiegelWeilTwpMain.lean`
- `ThetaKernels/SiegelWeilActTop.lean`
- `ThetaKernels/SiegelWeilActCut.lean`
- `ThetaKernels/SiegelWeilKfourW.lean`
- `ThetaKernels/SiegelWeilKfourNA.lean`
- `ThetaKernels/LiftedSchrodingerDatum.lean`

GUA-W companion: Four-Question Study Method and Creation Language

Purpose: Correct and deepen the previous investigation by following the original Weil-representation existence theorem to its actual construction, then tracing the exact finite Siegel–Weil inputs used by the top-level package. We will distinguish proved construction steps from imported foundational theorems and identify where the present source audit genuinely stops.

Verification boundary: This is a source-level reconstruction at the pinned revision. No fresh Lean build, transitive `#print axioms` audit, or independent analytic proof has been performed. A source theorem that delegates to another theorem is not treated as a completed foundational audit of that dependency.

---

## 1. Correction to 042-RH-16: the original Weil representation is not simply an assumed input

The previous investigation correctly observed that `dbl_main` consumes original Weil-representation structures. It did not follow the top-level existence branch far enough.

That left an incomplete impression.

The decisive source is `TPGHolds.lean`. Its `pairEx` field is not supplied as an unexplained assumption. It is filled by

```lean
PositivityTheory.ThKG.Tow.pairEx_of_k
  PositivityTheory.ThKG.Tow.modelEx_k
  PositivityTheory.ThKW.S.weilEx_k
```

The second input, `weilEx_k`, is proved in `WpSTop.lean` by `exists_isWeil_k`.

That theorem constructs an `om` and proves that the resulting model satisfies `M.IsWeil`. The model's `IsWeil` predicate is itself defined as an `IsUWeilPair` condition.

Therefore the correct architecture is more substantial:

- At the local theorem boundary, the doubling construction receives an original Weil package.
- At the top-level existence boundary, the archive constructs such a package from lattice, Heisenberg, and representation-existence results.
- The construction still depends on lower-level theorems that must be traced separately.

**Correction:** the original Weil package is an input to the doubling lemma, but its existence is also proved in the archive's top-level theorem chain. We must not confuse those two theorem boundaries.

## 2. What the model actually contains

In `WeilTensorModels.lean`, the model is not just a name for a representation. It contains:

- `co`: a Darboux coordinate identification for the adelic symplectic space;
- `vac`: a family of local vacuum functions, one for each place;
- `μ`: a Haar measure on the unitary group;
- `dom`: a fundamental domain for the rational subgroup.

The representation type is

[
mathrm{Rep}(X,W)
=
UA(X.J)	imes UA(W.J)
longrightarrow
operatorname{End}_{mathbb C}(	ext{adelic Schwartz functions}).
]

The model's `IsGood` package requires more than the existence of a vacuum:

1. rational vectors admit the required Darboux coordinates;
2. each local vacuum belongs to the prescribed test-function space and is nonzero;
3. each local vacuum satisfies the local Heisenberg-fixing condition;
4. almost everywhere, the vacuum is the specified standard lattice indicator;
5. the measure is Haar;
6. the chosen domain is a fundamental domain.

This matters because the eventual global theta construction uses both the representation and its distinguished vacuum data.

## 3. The abstract mechanism: Heisenberg operators first, group representation second

The key conceptual step is in `ExistsWeilRepresentationOfLatticeVacua.lean`.

The theorem `GlobalTheory.FinWeil.exists_weil_rep_of_vacua` starts with:

- a Heisenberg system `W`;
- its cocycle/commutator data `γ`;
- a self-dual lattice `A);
- a norm-normalization character `lam`;
- a spanning condition saying that Heisenberg translates of lattice-fixed vectors span the whole representation space;
- a group action `ρ` preserving `γ);
- a nonvanishing index condition for the transformed lattice.

It constructs a group representation `Om`.

### 3.1 Why the spanning condition matters

The proof first constructs an operator on vectors of the form

[
W(x)e,
]

where (e) is fixed by the lattice.

The lattice-sum operator gives the prescribed normalization on those fixed vectors. The theorem then extends the operator to the entire space using the spanning hypothesis.

The delicate point is well-definedness: if two finite linear combinations of Heisenberg translates represent the same vector, their images must agree. The proof establishes this through the Heisenberg relations, self-duality, and the action's preservation of the cocycle.

The resulting operator is then shown to respect multiplication in the group.

This is not a declaration that a Weil representation exists. It is an explicit extension construction from Heisenberg covariance and lattice-vacuum data.

### 3.2 The construction's exact boundary

The theorem constructs `Om` subject to its hypotheses. It does not itself construct every possible Heisenberg system, self-dual lattice, vacuum, or group action.

That distinction will guide the remaining audit.

## 4. How the archive constructs the lattice representation

In `LatRep.lean`, theorem `latRep` builds the required lattice representation.

Its hypotheses include:

- a good global base;
- two nondegenerate Hermitian forms;
- a nonzero trace-zero scalar `ξ₀` satisfying the conjugation sign condition;
- a good lattice `Λ`;
- a rational self-duality condition;
- Heisenberg invariance of the theta function.

The proof proceeds through several explicit steps.

### 4.1 Constructing the integral trace element and norm character

The proof obtains an integral element `w` with the required trace-one relation and a good norm character `lam).

These are not arbitrary constants inserted into the final representation. They are used to normalize the lattice-sum operators.

### 4.2 Establishing the Heisenberg action

The theorem constructs the Heisenberg operator `opFF` and proves the required Heisenberg relations.

It uses self-duality of the lattice and a smoothness argument to obtain a sufficiently small lattice on which the vacuum is fixed.

### 4.3 Proving the spanning condition

The proof invokes

`GlobalTheory.T.span_heisenberg_translates_of_lattice_vacua_eq_top`.

This is the crucial bridge from the lattice-fixed vacuum vectors to the entire theta representation space.

### 4.4 Constructing the group representation

Only after the preceding ingredients are available does the proof invoke

`GlobalTheory.T.exists_weil_representation_of_lattice_vacua`.

That theorem constructs the representation `Om`, with the required Heisenberg covariance and lattice normalization.

The `latRep` proof then packages the remaining stability, continuity, index, and local conditions.

**Finding:** the archive constructs the lattice-level Weil representation by an explicit Heisenberg-and-vacuum extension theorem. The construction is mathematically substantive and not merely a field assignment.

## 5. From the lattice representation to the Weil datum

The next layer is `ExistsIsWeilDatumOF.lean`.

The theorem `exists_isWeilDatumOF` obtains a global datum in the oriented adelic matrix model.

Its proof is a chain:

[
	ext{good lattice}
longrightarrow
	ext{Heisenberg invariance}
longrightarrow
	ext{lattice representation}
longrightarrow
	ext{Weil datum}
longrightarrow
	ext{character correction}.
]

More precisely:

1. `LatH` supplies a good lattice and rational self-duality data.
2. `theta_function_heisenberg_invariant` supplies the Heisenberg invariance condition.
3. `latRep` constructs the lattice representation.
4. `datumEta` upgrades that representation to the required Weil datum.
5. `weil_datum_twist_by_hecke_characters_trivial_base` adjusts the characters to the prescribed Hecke characters.

### 5.1 Why the character correction is necessary

The theorem first constructs a datum with auxiliary eta-character powers. The desired characters `χS` and `χT` are then obtained by twisting.

The proof explicitly verifies:
- the Hecke-character condition after twisting;
- the restricted eta-power condition;
- cancellation of the auxiliary eta factors.

This is a normalization step in the construction, not an unexplained change of notation.

## 6. From the Weil datum to the unitary adelic Schwartz representation

The theorem `exists_isUWeilPair_cm` in `ExistsIsUWeilPairCm.lean` takes the Weil datum and constructs the unitary Weil pair used by the theta-lift architecture.

It invokes:

- `exists_weilTransport_adelicSchwartz_cmExtension`;
- preservation of Schwartz and Heisenberg structure under transport;
- preservation of admissible forms;
- unitarity of the transported representation;
- continuity of the transported representation;
- the doubled-target construction.

The theorem then assembles these properties into `IsUSplitting` and the paired Weil representation.

The transport theorem itself is not proved in that file from scratch. Its statement delegates to

`GlobalTheory.TransportF.exists_isTransportF`.

That is a concrete dependency boundary. We have located it; we have not yet inspected every theorem beneath it.

### 6.1 The full existence theorem

`WeilEx.lean` combines the preceding layers:

1. obtain a nonzero trace-zero scalar;
2. prove the relevant Gram matrices are nondegenerate;
3. construct the auxiliary Hermitian form;
4. construct the lattice data;
5. construct the Weil datum;
6. transport it to the adelic Schwartz model;
7. conclude existence of `om) satisfying `M.IsWeil).

The specialized theorem `weilEx_k` in `WpSTop.lean` follows the same structure with the `GoodK` hypotheses and the corresponding `_k) versions.

Finally, `pairEx_of_k` combines model existence with Weil-pair existence, and `TPGHolds.tools_holds_k` supplies this result to the top-level package.

**Result:** the original Weil representation is constructed within the archive's theorem chain, although the transport and Heisenberg foundation theorems remain transitive dependencies.

## 7. Return to doubling: what is now genuinely established

We can now state the status of the doubling construction more precisely.

The proof `dbl_main` in `RatEquiv.lean` is conditional on two `IsUWeilB` inputs. Those inputs contain the original splitting laws, including preservation of the Schwartz space, Heisenberg compatibility, admissibility, unitarity, and continuity.

But the top-level theorem package obtains the original `IsWeil` structure through the existence chain just traced.

The resulting chain is:

[
egin{aligned}
&	ext{Hermitian/skew-Hermitian spaces}\
&Downarrow\
&	ext{lattice and Heisenberg data}\
&Downarrow\
&	ext{lattice representation}\
&Downarrow\
&	ext{Weil datum}\
&Downarrow\
&	ext{adelic Schwartz transport}\
&Downarrow\
&	ext{original unitary Weil pair}\
&Downarrow\
&	ext{doubled representation}\
&Downarrow\
&	ext{proved box identity}.
end{aligned}
]

This is a much stronger architectural result than the statement that the original representation is simply assumed.

## 8. The Siegel–Weil theorem: inspect the exact route used by the top-level package

The previous record correctly identified a staged Siegel–Weil proof. This investigation now resolves the actual theorem application in `TPGHolds.lean`.

The field `swFull` is supplied using the anisotropic theorem derived from

`PositivityTheory.SiegelWeilFormula.Fin.siegelWeilStd_k`.

That finite theorem is defined in `SiegelWeilFinFinal.lean` by

```lean
siegelWeilStd_of_ct_k
  (Act.ctSplit_of_k
    kfour.auxiliaryExistence_holds
    kfour.coefEx_k)
```

The source chain is therefore not merely “finite pre/mid/core/final.” It has a very specific analytic hinge:

[
	ext{auxiliary datum + coefficient existence}
Longrightarrow
	ext{continuous-transform splitting}
Longrightarrow
	ext{finite Siegel–Weil value theorem}.
]

## 9. What constructs the continuous-transform splitting theorem?

The definition of `CTSplit_k` is in `LiftedSchrodingerDatum.lean`.

It is a substantial identity relating:
- Eisenstein series;
- Fourier coefficient data;
- local/global integration;
- transformed sections;
- the corresponding lower-rank data.

The theorem `ctSplit_of_k` in `SiegelWeilActTop.lean` derives it from:

- `SiegelWeilDatumProperties`;
- `CoefEx_k).

The proof then invokes `ctSplit_of_parts_k` with five theorem inputs:

1. `indepDom_k`;
2. `cptDom_k`;
3. `absConv_k`;
4. `firstEq_k);
5. `secLaw_of_k (secUnf_of_k absConv_k)).

This is the next important distinction:

**The continuous-transform splitting identity is proved from a collection of geometric, convergence, first-equality, and section-law results. It is not supplied as a bare axiom in the final Siegel–Weil theorem.**

However, the proof of each of those five results still needs its own dependency audit.

## 10. The coefficient and auxiliary-data branches

The two inputs to `ctSplit_of_k` are also constructed.

### 10.1 Auxiliary data

`auxiliaryExistence_holds` in `SiegelWeilKfourW.lean` constructs:
- a covolume measure;
- a fundamental domain;
- the frame data;
- the required doubled-group topological properties.

It uses `exists_cov`, `exists_w`, and the doubled-group topological theorem.

### 10.2 Coefficient data

`coefEx_k` in `SiegelWeilKfourNA.lean` is obtained from `coefData_exists_k`.

That construction uses:
- the involution property of the CM conjugation;
- the frame condition;
- topological properties of the relevant adelic groups;
- cocompactness;
- a mean-square/additive fundamental-domain theorem.

The coefficient data are therefore not arbitrary placeholders. They are constructed from the geometry of the doubled group and its quotient.

## 11. The Poisson branch is also a proof, not a label

The theorem `siegelWeilStd_of_ct_k` in `SiegelWeilFinLt.lean` takes `CTSplit_k` and combines it with `TW.Twp.poisson_k`.

The latter is proved in `SiegelWeilTwpMain.lean`.

Its proof:
1. establishes an integral covariance identity;
2. rewrites the integral as an adelic Fourier transform;
3. invokes the four-Weyl theta identity;
4. transports the summation through the coordinate equivalences;
5. concludes the Poisson summation identity.

This is a concrete formal derivation of the Poisson input used in the finite Siegel–Weil chain.

The four-Weyl theta identity is itself a dependency. It is not re-proved inside the final `poisson_k` theorem.

## 12. The actual finite Siegel–Weil dependency graph

At the top level, the finite value theorem is assembled as follows:

[
egin{array}{c}
	ext{Auxiliary existence}\
downarrow\
	ext{Coefficient existence}\
downarrow\
	ext{Continuous-transform splitting}\
end{array}
qquad
egin{array}{c}
	ext{Integral covariance}\
downarrow\
	ext{Four-Weyl theta identity}\
downarrow\
	ext{Poisson summation}\
end{array}
]

The branches meet:

[
	ext{Poisson summation}
+
	ext{continuous-transform splitting}
Longrightarrow
	ext{finite Siegel--Weil special value}.
]

Then the anisotropic transport theorem and Eisenstein continuation theorem feed the full-section statement consumed by the Rallis package.

This is the precise theorem-level route used by `TPGHolds`.

## 13. A necessary distinction: two Siegel–Weil assembly routes appear in the source

The archive also contains `SiegelWeilAtopField.lean`, which constructs the standard special-value theorem from a larger collection of inputs:

- theta and representation data;
- local operator existence and instantiation;
- Fock-space membership and lift existence;
- splitting and invariance identities;
- finite-polynomial control;
- unfolding and Whittaker identities;
- vacuum and leading-term arguments;
- Eisenstein continuation.

This route is valuable for understanding the full analytic architecture.

But we should not casually identify every theorem in this route with the exact proof term used by `Fin.siegelWeilStd_k`. The top-level `Fin.siegelWeilStd_k` inspected here follows the `ctSplit_of_k` route.

The two routes share mathematical ingredients and theorem interfaces, but their proof terms should be traced separately.

## 14. What has now been established

### Established by inspected proof terms

1. The top-level package constructs `PairEx_k`; it does not merely assume it.
2. `Model` contains a Darboux structure, local vacua, Haar measure, and a fundamental domain.
3. `Model.IsGood` imposes local vacuum, standardness, and measure/domain conditions.
4. `exists_weil_rep_of_vacua` constructs a group representation from Heisenberg, lattice, and spanning data.
5. `latRep` constructs the lattice representation using self-duality, Heisenberg invariance, and the lattice-vacuum spanning theorem.
6. `exists_isWeilDatumOF` constructs the Weil datum and corrects its character normalization.
7. `exists_isUWeilPair_cm` transports the datum to the adelic Schwartz model and proves the required analytic properties from transport theorems.
8. `weilEx_k` supplies the original Weil package used by the top-level pair-existence field.
9. `dbl_main` then constructs the doubled representation and proves its box compatibility.
10. `auxiliaryExistence_holds` and `coefEx_k` construct the inputs to the continuous-transform splitting theorem.
11. `ctSplit_of_k` constructs `CTSplit_k` from five explicit theorem inputs.
12. `poisson_k` is proved from integral covariance and the four-Weyl theta identity.
13. `siegelWeilStd_k` is assembled from Poisson summation and continuous-transform splitting.
14. The anisotropic special-value theorem and Eisenstein continuation are then used to fill the full-section field of the top-level package.

### Still not established

1. The transitive proof dependencies of `GlobalTheory.TransportF.exists_isTransportF`.
2. The full proof dependencies of the lattice-vacuum spanning theorem.
3. The foundational origin of the Heisenberg system and the four-Weyl theta identity.
4. The complete proof chains for `indepDom_k`, `cptDom_k`, `absConv_k`, `firstEq_k), and the section-law results.
5. The full proof dependencies of the analytic continuation input `eisBL_k`.
6. A complete axiom report for the final Rallis theorem and its transitive dependencies.
7. A fresh build of the pinned project revision.

These are finite, named dependency boundaries—not invitations to repeat the same high-level explanation.

## 15. GUA-W comparison: distinguish construction from preservation

This record sharpens the GUA-W comparison.

| Question | Mathematical construction |
|---|---|
| What is the underlying object? | The adelic symplectic space with its Heisenberg structure |
| What is the initial witness? | A self-dual lattice and its fixed vacuum vectors |
| What creates the global action? | Extension from Heisenberg translates of lattice-fixed vectors |
| What makes the action compatible? | Preservation of the Heisenberg cocycle and lattice index data |
| What changes representation? | Transport from the oriented Weil datum to the adelic Schwartz model |
| What is proved invariant? | Heisenberg covariance, unitarity, admissibility, continuity |
| What does doubling add? | A new representation and a theta-product/box identity |
| What supplies the analytic value? | Poisson summation plus continuous-transform splitting |

The useful comparison is the distinction between:
- constructing an object;
- transporting that object to a different representation space;
- proving that the transported object preserves specified identities;
- applying a separate analytic theorem to obtain a special value.

The GUA-W vocabulary can help us ask these questions systematically. It does not replace the Lean proof or supply mathematical evidence by itself.

## 16. The investigation should now follow the remaining leaves, not restart the architecture

The next work is already determined by the unresolved dependencies listed above.

We should trace, in order:

1. The transport theorem `exists_isTransportF` and the Weil-datum-to-Schwartz-space passage.
2. The lattice-vacuum spanning theorem and the abstract Heisenberg representation theorem beneath it.
3. The four-Weyl theta identity and the exact Poisson summation dependencies.
4. The five leaves behind `CTSplit_k`.
5. The Eisenstein half-plane and regularization theorem.
6. The transitive axiom dependencies of the final theorem.

We should stop only when each input to the RH-facing theorem has one of three documented statuses:

- **constructed in the archive**, with its proof chain identified;
- **imported as an established theorem**, with its source and assumptions identified;
- **unresolved**, with the exact declaration and missing dependency identified.

That is the stopping criterion. We do not need another high-level overview or another proposed next investigation before doing this work.

---

## Source register

All links are pinned to revision `54f24d40f22dda515b978dfacfb3164991d30317`.

### Weil representation construction

1. Model and Weil predicate:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AbelianVarietyTheory/BlockTheory/DivisorBase/WeilTensorModels.lean

2. Heisenberg and Darboux structures:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AbelianVarietyTheory/Definitions/Divisors/HilbertNinetyQuotientHomEqIff.lean

3. Lattice representation:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/Reductions/WeilPairs/LatRep.lean

4. Abstract representation from lattice vacua:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsWeilRepresentationOfLatticeVacua.lean

5. Weil datum construction:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/Reductions/WeilPairs/WeilPairExistence/ExistsIsWeilDatumOF.lean

6. Weil-datum character normalization:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/Reductions/WeilPairs/IsScalarOneOfComm.lean

7. Adelic Schwartz transport and unitary pair:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/Reductions/WeilPairs/WeilPairExistence/ExistsIsUWeilPairCm.lean

8. Transport theorem statement:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsWeilTransportAdelicSchwartzCmExtensionStatement.lean

9. Full Weil existence theorem:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/Reductions/WeilPairs/WeilPairExistence/WeilEx.lean

10. Specialized Weil existence theorem:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/WpSTop.lean

11. Pair existence and top-level package:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/ThkTowStmt.lean

12. Doubling construction:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/RatEquiv.lean

### Siegel–Weil construction

13. Poisson summation proof:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/SiegelWeilTwpMain.lean

14. Auxiliary datum:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/SiegelWeilKfourW.lean

15. Coefficient existence:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/SiegelWeilKfourNA.lean

16. Continuous-transform splitting construction:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/SiegelWeilActTop.lean

17. Continuous-transform splitting proof:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/SiegelWeilActCut.lean

18. Continuous-transform splitting definition:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/LiftedSchrodingerDatum.lean

19. Finite Siegel–Weil pre-stage:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/SiegelWeilFinPre.lean

20. Finite Siegel–Weil middle stage:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/SiegelWeilFinMid.lean

21. Finite Siegel–Weil continuous-transform step:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/SiegelWeilFinLt.lean

22. Finite Siegel–Weil final theorem:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/SiegelWeilFinFinal.lean

23. Top-level theorem package:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGHolds.lean

**Record boundary:** The original Weil representation's existence is constructed from lattice and Heisenberg data and transported to the adelic Schwartz model. The finite Siegel–Weil value theorem is constructed from Poisson summation and continuous-transform splitting. The remaining task is to descend through the named transport, Heisenberg, convergence, and Eisenstein leaves and then audit the transitive axioms. This investigation does not claim that the entire RH proof has been independently validated.
