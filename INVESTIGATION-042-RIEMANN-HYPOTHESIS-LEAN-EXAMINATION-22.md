# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-22

# The Outer Dependency Ledger: Geometric Realization, Crystalline Inputs, Local–Global Compatibility, and the Trust Boundary

Research field: arithmetic geometry / crystalline Galois representations / automorphic representation theory / local Langlands / formal verification

Source archive: `tamnd/riemann-lean`

Source revision examined: `54f24d40f22dda515b978dfacfb3164991d30317`

Primary sources inspected:
- `IntegralStructures/GeometricFlagBases/WeightOneGeometricRealization.lean`
- `IntegralStructures/Development.lean`
- `IntegralStructures/CrystallineInputs/InputsOf.lean`
- `IntegralStructures/CrystallineInputs/CoreAllOfRowStarCore.lean`
- `IntegralStructures/CrystallineInputs/CoreAllOfRowStarCoreInp.lean`
- `SphericalGaloisCompatibility/GaloisCompatUnlinkedSupportOfSpherical.lean`
- `SphericalGaloisCompatibility/PAdicSplitting/LocalGlobalCompatAtIwahoriFixedOfUnlinked.lean`
- `CharacterBoxes/MainConclusion.lean`
- `ThetaKernels/TPGHolds.lean`
- `README.md`
- `docs/BUILD.md`
- `docs/SCAN.md`

Purpose: Inspect the outermost named inputs of the RH-facing proof chain. Clarify which are constructed by explicit Lean proof terms, which are supplied by separate theorem packages, and which cannot be certified without the full build and axiom audit. This record consolidates the remaining trust boundary rather than opening another high-level branch.

Verification boundary: Source-level inspection at revision `54f24d40f22dda515b978dfacfb3164991d30317`. No full build, transitive axiom report, or independent kernel replay has been performed.

---

## 1. The outer dependency boundary is now visible

The previous records traced the route:

[
	ext{Rallis/theta lift}
	o
	ext{Galois row}
	o
	ext{automorphic window}
	o
	ext{zero-free family}
	o
	ext{EveryCharacter}
	o
	ext{RH}.
]

The remaining question is no longer how these theorem packages connect. We must determine what supports the final outer inputs:
- the geometric flag realization;
- the crystalline input package;
- the local-global compatibility theorems;
- the Green regular-character condition;
- the automorphic window's local and global inputs.

This record identifies their exact source-level construction points.

## 2. The geometric flag realization is a theorem application

In `WeightOneGeometricRealization.lean`, the source proves:

```lean
theorem weight_one_geometric_realization :
  LocalSmoothExtension.HolomorphicLefschetzFormula := by
  unfold LocalSmoothExtension.HolomorphicLefschetzFormula
  exact GlobalTheory.T.lefschetz_fixedPoint_finite_etale_correspondence

theorem geoOne_holds : GeoOne :=
  geometric_realization_of_weight_one
    weight_one_geometric_realization
```

This is a precise dependency.

The `GeoOne` input is not an unfilled hypothesis in the final Galois theorem. It is constructed from a weight-one geometric realization theorem, which itself applies the finite-etale Lefschetz fixed-point correspondence theorem.

The geometric realization is therefore internally assembled at this level. Its deepest named input is the finite-etale Lefschetz theorem.

That theorem and its hypotheses should be part of any mathematical review of the geometric branch.

## 3. The crystalline input package is also explicitly constructed

The file `InputsOf.lean` constructs the structure `Inp`.

Its fields are supplied by theorem declarations for:

- Jacquet–Shalika rigidity;
- Gelfand–Kazhdan duality;
- irreducible admissibility;
- finite length of standard functors;
- Langlands exhaustion;
- the Zelevinsky polynomial-ring property;
- the generic unitary dual;
- Arthur–Clozel strong transfer.

The final constructor is:

```lean
theorem inp_holds : Inp :=
  ⟨js, gk, adm, len, exh, zel, gen, ac, hk, alg, pst⟩
```

The source does not leave these fields as parameters of the RH theorem. It supplies theorem terms for them.

But this is a package boundary, not the end of the audit. Each theorem term has its own proof dependencies. For example, `zel` is derived from Bernstein–Zelevinsky finiteness, segment representation, and a Grothendieck-ring polynomial theorem. The generic unitary dual and Langlands exhaustion are supplied by other development modules.

The correct classification is:

**Constructed in the archive at the `Inp` package level; transitive mathematical provenance remains to be audited.**

## 4. How `CoreAll` is obtained from the core theorem

The source `CoreAllOfRowStarCore.lean` proves:

```lean
theorem coreAll_of_core :
  GlobalTheory.RoadU.Core → GlobalTheory.RoadU.CoreAll :=
  UpperTheory.Gal.Int.Inp.coreAll_of_core_inp
    UpperTheory.Gal.Int.Inp.inp_holds
```

The underlying theorem in `CoreAllOfRowStarCoreInp.lean` combines:
- the supplied `Inp` structure;
- the core theorem;
- automorphic-form finiteness;
- the relevant Satake/crystalline and Frobenius compatibility results.

The file contains explicit constructions of good unramified and de Rham conditions from conjugate-self-dual and crystalline conditions.

This is a substantial bridge from the theta-lift-derived core to the full package of local conditions needed by the Galois row theorem.

It is not merely a coercion or a type conversion.

## 5. The local-global compatibility branch is built in two parts

In `Development.lean`, the theorem `rest` combines:

1. `galoisCompat_unlinkedSupport_of_spherical`;
2. `localGlobalCompatAtIwahoriFixed_of_unlinked`.

The first is constructed in `GaloisCompatUnlinkedSupportOfSpherical.lean` from:
- `Inp`;
- a character-lifting prime theorem;
- the `CoreAll` package.

The second is constructed in `LocalGlobalCompatAtIwahoriFixedOfUnlinked.lean` from:
- mixed local compatibility;
- inertia/fixed-vector steps;
- local lifts;
- reciprocity-character data;
- the torus conversion theorem;
- de Rham descent;
- the `RecTExists` local Langlands/reciprocity input.

The source theorem is:

```lean
theorem localGlobalCompatAtIwahoriFixed_of_unlinked :
  GlobalTheory.DeRhamOfPlainTorus.R1 →
  LocalGlobalCompatAtIwahoriFixedPlaces :=
  r2g mixedOf toTor_holds drDesc
    UpperTheory.Zero.LLC.recTExists
```

This identifies the exact point where the local Langlands/reciprocity existence theorem enters this branch.

## 6. The Green condition is a separate finite-field theorem package

The Green condition is constructed from `Published.GreenRegularCharacters`.

The source theorem `green_of_regular` proves the required finite-field character property using:
- finite-field extension fields;
- primitive generators;
- roots of irreducible polynomials;
- Frobenius orbit calculations;
- the regular-character input.

This is an internal construction from the regular-character theorem.

The remaining boundary is the source and hypotheses of `GreenRegularCharacters`. It is not enough to observe that the theorem has a proof term; we must establish that its mathematical statement is the one required by the Green construction and audit its transitive dependencies.

## 7. The automorphic window's input package is broad, but not opaque

The source `TopMainZj.lean` constructs three packages:

- local inputs;
- automorphic inputs;
- CM/abelian inputs.

The local package includes representation-theoretic structure such as:
- Bernstein–Zelevinsky finiteness;
- irreducible unitary products;
- tempered and square-integrable segment data;
- local converse and Langlands exhaustion;
- depth-zero and Jacquet compatibility.

The automorphic package includes:
- cusp rapid decay;
- finite-dimensionality;
- Jacquet–Shalika;
- cuspidal spectrum;
- base change;
- Gelfand–Kazhdan duality;
- Galois row data;
- purity and cohomological conditions;
- global Artin reciprocity;
- ray-class and Hecke-character data.

The CM package includes:
- Grothendieck deformation;
- abelian de Rham data;
- period comparison;
- Gauss–Manin data;
- Serre–Tate good reduction;
- CM and class-field properties;
- Siegel–Klingen/Deligne–Ribet and functional equations.

The window theorem is therefore a synthesis of many independent arithmetic and automorphic inputs. Its proof term is explicit, but the imported and transitive foundations are correspondingly extensive.

## 8. A crucial distinction: theorem proof terms versus mathematical provenance

At this point, three categories must be kept separate.

### A. Constructed by inspected Lean proof terms

Examples:
- the original Weil representation from lattice-vacuum data;
- the doubled representation;
- the Poisson summation identity for adelic Schwartz–Bruhat functions;
- the continuous-transform splitting theorem;
- the finite Siegel–Weil special-value theorem;
- the Rallis nonvanishing mechanism;
- the theta-lift existence theorem;
- the Galois row theorem;
- the automorphic window;
- the universal character nonvanishing theorem;
- the final RH deduction.

### B. Supplied by other theorem packages

Examples:
- the finite-etale Lefschetz correspondence;
- local Langlands/reciprocity existence;
- Green regular-character input;
- theta-integral agreement and local matching;
- the local and global automorphic inputs;
- the one-variable factorization and Eisenstein half-plane theorems.

These are theorem terms in the source, not automatically axioms. Their own proof dependencies must be traced.

### C. Not yet established by the current investigation

- that every transitive dependency has only the expected foundational axioms;
- that every formal definition faithfully captures the intended mathematical theorem;
- that the exact pinned source tree builds;
- that the final declarations pass a transitive axiom report;
- that an independent kernel replay succeeds.

This is the boundary between a source-level architecture investigation and a completed proof verification.

## 9. The repository's own trust statement controls the final conclusion

At the inspected revision, the repository README reports:

| Check | Status |
|---|---|
| Source matches the identified release | Checked |
| Text scan for explicit escape hatches | No disallowed hits |
| Source reading of trunk theorem inputs | Reported as proved terms |
| Full build | Not done |
| `#print axioms riemannHypothesis` | Not done |
| Independent kernel replay | Not done |

The repository's build instructions specify the exact expected toolchain and Mathlib revision, and the exact declarations for which axioms should be printed.

The expected acceptable axiom set is:
- `propext`;
- `Classical.choice`;
- `Quot.sound`.

The source scan explicitly states that textual absence of `sorry` or `axiom` does not prove absence of transitive axioms.

Therefore the correct conclusion is not that the RH theorem has been verified. The correct conclusion is that the source-level proof architecture is extensively constructed, while the decisive machine trust checks remain outstanding.

## 10. The complete architecture now has a stable stopping map

The source-level chain is now sufficiently mapped to stop repeating high-level explanations:

[
egin{aligned}
&	ext{lattice/Heisenberg construction}\
&Downarrow\
&	ext{Weil representation and doubling}\
&Downarrow\
&	ext{Poisson + continuous-transform splitting}\
&Downarrow\
&	ext{Siegel--Weil special value}\
&Downarrow\
&	ext{Rallis identity and nonzero theta lift}\
&Downarrow\
&	exttt{TLiftK}\
&Downarrow\
&	ext{crystalline core and local-global compatibility}\
&Downarrow\
&	exttt{Row0b}\
&Downarrow\
&	ext{automorphic window + Green + definite-side family}\
&Downarrow\
&	exttt{ZeroFreeAll}\
&Downarrow\
&	exttt{EveryCharacter}\
&Downarrow\
&	ext{functional equation}\
&Downarrow\
&	exttt{RiemannHypothesis}.
end{aligned}
]

The mathematical architecture is no longer the unknown.

The unresolved work is now:
1. transitive dependency and axiom auditing;
2. mathematical review of the theorem statements and their hypotheses;
3. successful full build;
4. independent kernel replay.

These are verification tasks, not another invitation to redraw the same architecture.

## 11. GUA-W comparison: the complete witness chain and its limits

The GUA-W comparison can now be made at the level of the whole proof:

- a lattice/vacuum witness constructs the original representation;
- a theta-transform witness transports it;
- a box witness proves the doubling identity;
- Poisson and orbit witnesses establish the Siegel–Weil value;
- a Rallis witness establishes nonvanishing;
- a theta-lift witness supplies the automorphic representation;
- a crystalline/Galois witness supplies the row theorem;
- an automorphic-window witness supplies the family growth input;
- a zero-free witness supplies universal Dirichlet nonvanishing;
- the functional equation transfers the result to RH.

The comparison helps organize what each theorem establishes and what the next theorem consumes.

It does not establish the mathematical truth of any of those results independently.

## 12. Final investigation status

We have now traced the source-level theorem architecture from the doubling identity through the final RH declaration, including the principal representation-theoretic, analytic, arithmetic, and automorphic bridges.

That is enough to understand the claimed architecture.

It is not enough to certify the claim.

The next work should be a verification campaign against the pinned Lean environment, not another sequence of high-level narrative records. In particular, the full build and transitive axiom report are now the highest-value checks.

---

## Source register

All links are pinned to revision `54f24d40f22dda515b978dfacfb3164991d30317`.

1. Geometric flag realization:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/IntegralStructures/GeometricFlagBases/WeightOneGeometricRealization.lean

2. Crystalline input package:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/IntegralStructures/CrystallineInputs/InputsOf.lean

3. Core extension:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/IntegralStructures/CrystallineInputs/CoreAllOfRowStarCore.lean

4. Core input derivations:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/IntegralStructures/CrystallineInputs/CoreAllOfRowStarCoreInp.lean

5. Galois row assembly:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/IntegralStructures/Development.lean

6. Unlinked-support Galois compatibility:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/SphericalGaloisCompatibility/GaloisCompatUnlinkedSupportOfSpherical.lean

7. Iwahori-fixed local-global compatibility:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/SphericalGaloisCompatibility/PAdicSplitting/LocalGlobalCompatAtIwahoriFixedOfUnlinked.lean

8. Automorphic-window inputs:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/TopMainZj.lean

9. Green regular-character construction:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/SumRangeEqRoots.lean

10. Definite-side and theta/local matching:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/ThirdPlaceSeries/SiegelEisensteinSecondTermHypotheses.lean

11. Universal nonvanishing assembly:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/MainConclusion.lean

12. Repository trust status:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/README.md

13. Build and axiom instructions:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/docs/BUILD.md

14. Scan limitations:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/docs/SCAN.md

**Record boundary:** The principal source-level dependencies from the theta-lift construction to the final RH declaration are mapped. The repository itself reports that the full build, transitive axiom report, and independent kernel replay have not been completed. The proof architecture is understood at the theorem level; the claimed RH result remains unverified until those checks and the remaining mathematical statement reviews are complete.
