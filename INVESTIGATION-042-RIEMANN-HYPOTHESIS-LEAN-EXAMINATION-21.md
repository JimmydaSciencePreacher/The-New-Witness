# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-21

# The Remaining RH Bridge: What the Theta-Lift Supplies to Galois Theory, and What the Character-Zero-Free Argument Actually Uses

Research field: automorphy lifting / Galois representations / crystalline descent / local-global compatibility / automorphic windows / Dirichlet L-functions / formal verification

Source archive: `tamnd/riemann-lean`

Source revision examined: `54f24d40f22dda515b978dfacfb3164991d30317`

Primary sources inspected:
- `IntegralStructures/Development.lean`
- `IntegralStructures/CrystallineDescent/ToCoreK.lean`
- `IntegralStructures/CrystallineInputs/CoreAllOfRowStarCore.lean`
- `IntegralStructures/CrystallineInputs/CoreAllOfRowStarCoreInp.lean`
- `ThetaParseval/TwoUpOKOfSteps.lean`
- `ThetaKernels/GalTPDefs.lean`
- `ThirdPlaceSeries/TopPlug.lean`
- `ThirdPlaceSeries/TopShape.lean`
- `ThirdPlaceSeries/SiegelEisensteinSecondTermHypotheses.lean`
- `DenseThresholdCases/TopMainZj.lean`
- `DenseThresholdCases/VwinOfRow.lean`
- `CharacterBoxes/ZeroFreeAllOfTopG.lean`
- `CharacterBoxes/SupplyChi.lean`
- `CharacterBoxes/Imprimitive.lean`
- `InertiaEigenvalues/SumRangeEqRoots.lean`
- `README.md`
- `docs/BUILD.md`
- `docs/SCAN.md`

Purpose: Finish tracing the main post-theta-lift branches. Determine how the theta-lift theorem enters the crystalline/Galois row construction, how the automorphic window is produced, how the Green and definite-side conditions feed the zero-free theorem, and what remains before a responsible final assessment.

Verification boundary: Source-level inspection at the pinned revision. The full build, transitive axiom report, and independent kernel replay remain unperformed according to the repository status.

---

## 1. The two branches after the theta-lift theorem

The previous record established that `TLiftK` is constructed from the Rallis package and yields a nonzero automorphic theta lift with prescribed local and archimedean properties.

The next source, `IntegralStructures/Development.lean`, shows that this result enters a crystalline/Galois construction.

But there are two branches after the resulting Galois row theorem:

1. A representation-theoretic branch that produces the row property `Row0b recT`.
2. An automorphic-window branch that produces `VWin`.

The final universal character theorem uses both.

This distinction matters: the theta lift does not directly prove Dirichlet (L)-function nonvanishing. It supplies one of the major inputs to the arithmetic and automorphic machinery that produces the hypotheses for the zero-free theorem.

## 2. How `TLiftK` enters crystalline descent

In `ToCoreK.lean`, the theorem

```lean
toCoreK (hT : UpperTheory.TP.TLiftK) :
  ClosedPhi → DescOffT → LimFinOdd → RoadU.Core
```

is obtained by applying `toCore` to `twoUpOK_of_k hT`.

The theorem `twoUpOK_of_k` in `TwoUpOKOfSteps.lean` builds the required two-up compatibility from:
- the theta-lift theorem `TLiftK`;
- character-pair data;
- an auxiliary up-condition;
- base nondegeneracy.

The resulting `RoadU.Core` is then extended to `CoreAll` by `coreAll_of_core`.

The latter does not simply restate the core theorem. It combines the core data with the separately constructed input package `Inp`.

The dependency chain is:

[
	exttt{TLiftK}
Longrightarrow
	exttt{TwoUpOK}
Longrightarrow
	exttt{RoadU.Core}
Longrightarrow
	exttt{CoreAll}.
]

### 2.1 The exact arithmetic inputs

The source names the additional inputs:

- `ClosedPhi`: closedness/compatibility of the relevant crystalline period submodule;
- `DescOffT`: the descent condition away from the selected finite set;
- `LimFinOdd`: the finite odd-level limit condition;
- `SeedFinOdd`: the finite odd-level seed;
- `CongFinOdd`: the corresponding congruence condition.

The geometric theorem `seedFinOdd_of_geoOne` constructs the seed from the geometric realization theorem. The congruence theorem `congFinOdd_of_ex` supplies the finite-level congruence input.

The proof then obtains `CoreAll` and invokes the local-global compatibility theorem.

This is a real arithmetic bridge: the theta-lift existence theorem is used to establish the two-up compatibility required by the crystalline/Galois core.

## 3. From the crystalline core to the Galois row theorem

The theorem `rest` in `Development.lean` takes `CoreAll` and combines it with:

- spherical Galois compatibility away from the linked support;
- local-global compatibility at Iwahori-fixed places.

It concludes:

[
	exttt{UpperTheory.GalStar.Row0 recT}.
]

The stronger row statement `Row0b recT` is then obtained by the row conversion theorem.

The complete inspected chain is:

[
egin{aligned}
&	exttt{TLiftK}\
&Downarrow\
&	exttt{TwoUpOK}\
&Downarrow\
&	exttt{RoadU.Core}\
&Downarrow\
&	exttt{CoreAll}\
&Downarrow\
&	ext{local-global compatibility}\
&Downarrow\
&	exttt{Row0}\
&Downarrow\
&	exttt{Row0b}.
end{aligned}
]

The local-global compatibility theorem is a significant dependency, not a trivial final conversion. Its inputs are constructed from the spherical compatibility theorem and the Iwahori-fixed local-global theorem.

## 4. What the row theorem actually says

The definition of `Row0b` is a universal representation-theoretic statement over:
- CM number fields;
- algebraic closures;
- rational primes;
- embeddings into complex numbers;
- cuspidal representations;
- algebraic characters;
- regularity and polarization conditions.

Its conclusion is a Galois representation/reciprocity property with the prescribed local behavior.

This is the bridge by which automorphic representations arising from theta lifts are converted into Galois-theoretic data.

The theorem is much more substantial than a simple assertion that “a Galois representation exists.” It packages the required local and global compatibility conditions.

## 5. The automorphic-window branch

The theorem `vwin_of_row` in `VwinOfRow.lean` obtains `VWin` by applying:

`automorphic_window_of_inputs`

to:
- an open-image condition derived from the row theorem;
- a base-change theorem;
- the row theorem itself.

The implementation is in `TopMainZj.lean`.

It assembles:
- local representation-theoretic inputs;
- global automorphic inputs;
- a CM/abelian input package;
- a Galois row theorem.

The resulting theorem `v_window_of_depth_zero_residual_bc_cm` supplies the automorphic window.

### 5.1 The actual content of the automorphic inputs

The local input package contains:
- Bernstein–Zelevinsky finiteness;
- unitary product irreducibility;
- geometric and polynomial-ring properties;
- disjointness;
- Moy–Prasad/Jacquet compatibility;
- temperedness and square-integrability;
- Langlands multisegment and exhaustion data;
- standard cosocle and local converse data;
- depth-zero induction and related local results.

The global automorphic package contains:
- rapid decay of cusp forms;
- finite-dimensionality of automorphic forms;
- Jacquet–Shalika and cuspidal-spectrum inputs;
- base change;
- Gelfand–Kazhdan duality;
- Galois row data;
- purity and cohomological properties;
- global Artin reciprocity;
- ray class field and Hecke-character data;
- de Rham/potentially semistable properties.

The CM package contains:
- Grothendieck deformation;
- abelian de Rham properties;
- dual abelian schemes;
- period comparison;
- Gauss–Manin data;
- Serre–Tate good reduction;
- CM and class-field inputs;
- Siegel–Klingen/Deligne–Ribet and functional-equation results.

The source constructs this package from named theorem declarations. Those declarations still require transitive dependency inspection, but the contents are now visible.

## 6. The Green condition is constructed from regular characters

The theorem `green_of_regular` in `SumRangeEqRoots.lean` constructs the Green condition from `Published.GreenRegularCharacters`.

The proof is mathematically explicit:
- construct finite-field extensions;
- identify a generator of the multiplicative group;
- construct the associated character;
- prove the character has the required regularity;
- compare roots of irreducible polynomials with Frobenius orbits;
- use the regular-character input to produce the Green property.

This is a useful example of a theorem whose name refers to a published mathematical condition but whose Lean proof constructs the required finite-field representation from a supplied regular-character theorem.

The important boundary is the input `GreenRegularCharacters`. The construction of the Green property is internal to the inspected file; the provenance of the regular-character theorem is a separate dependency.

## 7. The definite-side hypotheses are constructed from theta-integral and local-matching data

The theorem `nonempty_hyps_definite_side_of_closed_bound` in `SiegelEisensteinSecondTermHypotheses.lean` constructs the nonempty definite-side hypothesis package.

Its inputs include:

- a third-place unitary-group hypothesis package;
- theta local inputs;
- `ThetaIntegralsAgree`;
- `LocalMatching`;
- a covolume bound;
- local Langlands/reciprocity existence;
- a linked two-three bound.

The proof then constructs:
- functionals-separate data from Howe duality and Siegel–Weil convergence;
- a rational row test;
- a Fourier-coefficient fit;
- an evaluation grid;
- open-parameter statements;
- linked bundle data;
- the final unramified-exponent hypotheses.

This is an important dependency junction.

The theta-integral agreement and local matching are not decorative assumptions. They are used to produce the Fourier-coefficient and evaluation-grid inputs that ultimately construct the definite-side family hypotheses.

## 8. How the definite-side and Green conditions produce zero-freeness

In `TopPlug.lean`, the theorem

`zero_free_all_of_green_v_win`

takes:
- `Green`;
- `VWin`;
- a nonempty definite-side family hypothesis.

It first constructs the global shape statement from Green. It then applies `zeroFreeAll_of_topG`.

The theorem `zeroFreeAll_of_topG` in `ZeroFreeAllOfTopG.lean` uses:
- a family-connectivity condition;
- scale comparison bounds;
- a form-B estimate;
- host-existence bounds for each primitive character.

It produces `ZeroFreeAll`.

The host-existence bounds are supplied by `supplyChi`, which converts the (VWin) estimate into the required host condition using the admissible-class theorem.

The proof therefore has a concrete sequence:

[
egin{aligned}
&	exttt{Green}\
&Downarrow\
&	ext{closed-family shape}\
&Downarrow\
&	ext{family connectivity and tied-window argument}\
&quad+ 	exttt{VWin}\
&Downarrow\
&	exttt{ZeroFreeAll}.
end{aligned}
]

This is the precise zero-free mechanism at the character-family level.

## 9. From primitive to imprimitive characters

The theorem `Imprimitive.imprimitive` extends `ZeroFreeAll` to all Dirichlet characters.

It uses the standard factorization:

[
L(s,chi)
=
L(s,chi^ast)
prod_{pmid N}
left(1-chi^ast(p)p^{-s}ight),
]

where (chi^ast) is the primitive character inducing (chi).

For (Re(s)>1/2), each finite Euler factor is nonzero because:

[
|chi^ast(p)p^{-s}|
le p^{-Re(s)}
<1.
]

Thus nonvanishing of the primitive (L)-function implies nonvanishing of the imprimitive (L)-function.

The source proves this factor-by-factor using the norm bound on a Dirichlet character and the strict inequality for the prime-power term.

This closes the route to `EveryCharacter`.

## 10. The combined top-level dependency ledger

The inspected source now supports the following map:

[
egin{array}{c}
	ext{Doubling + Siegel--Weil + Rallis}\
downarrow\
	exttt{TLiftK}\
downarrow\
	ext{crystalline two-up compatibility}\
downarrow\
	ext{Galois row theorem}\
end{array}
qquad
egin{array}{c}
	ext{Galois row + base change + local/global inputs}\
downarrow\
	exttt{VWin}\
end{array}
]

The two branches join with:

[
	ext{Green regular characters}
+
	ext{definite-side theta/local-matching hypotheses}
+
	exttt{VWin}
Longrightarrow
	exttt{ZeroFreeAll}.
]

Then:

[
	exttt{ZeroFreeAll}
Longrightarrow
	exttt{EveryCharacter}
Longrightarrow
	exttt{RiemannHypothesis}.
]

This is the end-to-end mathematical architecture at the theorem level.

## 11. What is now traced, and what remains

### Traced by inspected proof terms

1. The theta-lift theorem feeds the two-up compatibility construction.
2. The two-up compatibility feeds crystalline descent.
3. The crystalline core is extended to the full core package.
4. The core plus local-global compatibility yields the Galois row theorem.
5. The row theorem supplies the automorphic window.
6. The Green condition is constructed from regular-character data.
7. The definite-side hypotheses are assembled from theta-integral agreement, local matching, covolume, and linked-family inputs.
8. Green, the automorphic window, and definite-side hypotheses produce zero-freeness.
9. The primitive zero-free theorem extends to imprimitive characters by finite Euler factors.
10. The universal character theorem feeds the RH deduction.

### Still unresolved

1. The full transitive proof dependencies of the local-global compatibility theorem.
2. The full proof dependencies of the geometric flag realization theorem.
3. The foundations of the regular-character theorem.
4. The full derivation of the third-place unitary-group and theta-local input packages.
5. The proof and exact mathematical provenance of `ThetaIntegralsAgree` and `LocalMatching`.
6. The full dependency chain behind the automorphic-window construction.
7. The imported analytic and automorphic theorem dependencies throughout the complete graph.
8. The transitive axiom report for the final RH theorem.
9. The successful full build and independent kernel replay.

The remaining items are no longer hidden behind the Rallis package. They are now the actual outer dependencies of the RH proof.

## 12. GUA-W comparison: two independent witnesses must meet

The source architecture now shows two branches that must meet:

- the theta-lift/Galois branch;
- the automorphic-window/character-family branch.

The zero-free conclusion requires both.

This is a useful GUA-W observation: one mathematical object or theorem package does not supply every property needed by the final conclusion. The proof combines independent structures and checks that their constraints are compatible.

Again, GUA-W is a study framework, not a substitute for the formal mathematics.

## 13. Verification status and the actual stopping line

The repository README at the inspected revision says:
- source identity: checked;
- source scan: no explicit escape-hatch hits;
- trunk theorem inputs: source reading reports proved terms;
- full build: not done;
- `#print axioms riemannHypothesis`: not done;
- second-kernel replay: not done.

Therefore we have now traced the theorem architecture far enough to identify the central mathematical claims and their dependency junctions.

But the proof is not yet certified.

The remaining work is not another round of high-level summaries. It is a targeted audit of the named outer dependencies, followed by the build and trust checks.

The responsible final assessment must remain conditional until those checks are complete.

---

## Source register

All links are pinned to revision `54f24d40f22dda515b978dfacfb3164991d30317`.

### Galois/crystalline branch

1. Core and row assembly:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/IntegralStructures/Development.lean

2. Theta-lift to two-up compatibility:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/TwoUpOKOfSteps.lean

3. Crystalline core construction:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/IntegralStructures/CrystallineDescent/ToCoreK.lean

4. Core extension:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/IntegralStructures/CrystallineInputs/CoreAllOfRowStarCore.lean

### Automorphic window and character zero-freeness

5. Automorphic window construction:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/TopMainZj.lean

6. Row-to-window:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/VwinOfRow.lean

7. Green regular-character construction:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/SumRangeEqRoots.lean

8. Top shape from Green:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/ThirdPlaceSeries/TopShape.lean

9. Definite-side and theta/local matching hypotheses:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/ThirdPlaceSeries/SiegelEisensteinSecondTermHypotheses.lean

10. Zero-free theorem:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/ZeroFreeAllOfTopG.lean

11. Host/character supply:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/SupplyChi.lean

12. Primitive-to-imprimitive extension:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/Imprimitive.lean

### Trust status

13. Repository README:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/README.md

14. Build and axiom report instructions:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/docs/BUILD.md

15. Scan limitations:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/docs/SCAN.md

**Record boundary:** The post-theta-lift Galois and automorphic-window branches have been traced to their principal theorem junctions. The outer theorem packages and their transitive foundations remain to be audited. The repository's own verification status still lacks the full build, axiom report, and independent kernel replay. No claim of independent RH verification is made.
