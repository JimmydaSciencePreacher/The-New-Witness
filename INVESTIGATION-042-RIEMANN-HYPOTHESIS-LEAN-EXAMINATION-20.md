# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-20

# The Rallis Bridge Actually Produces a Nonzero Theta Lift: The Complete Mechanism Inside TLiftK

Research field: theta correspondence / Rallis inner product formula / automorphic representation theory / matrix coefficients / Haar integration / nonvanishing / formal verification

Source archive: `tamnd/riemann-lean`

Source revision examined: `54f24d40f22dda515b978dfacfb3164991d30317`

Primary sources inspected:
- `ThetaKernels/TPGTop.lean`
- `ThetaKernels/GalTPDefs.lean`
- `ThetaKernels/TPGNonVan.lean`
- `ThetaKernels/TPGRallis.lean`
- `ThetaKernels/TPGDecomp.lean`
- `ThetaKernels/TPGBumpAny.lean`
- `ThetaKernels/TPGDatum.lean`
- `ThetaKernels/TPGTail.lean`
- `ThetaKernels/TPGSchurStep.lean`
- `ThetaKernels/TPGLiftAut.lean`
- `ThetaKernels/TPGReadLift.lean`
- `ThetaKernels/TPGHolds.lean`
- `CharacterBoxes/TopPlug.lean`
- `CharacterBoxes/ZeroFreeAllOfTopG.lean`
- `CharacterBoxes/SupplyChi.lean`
- `CharacterBoxes/Imprimitive.lean`

Purpose: Follow the actual proof of `TLiftK` rather than merely naming the Rallis theorem. Identify the logical role of each intermediate theorem, reconstruct the nonvanishing argument, and determine exactly what mathematical statement is delivered to the Galois/automorphic row theorem.

Verification boundary: Source-level reconstruction at the pinned revision. No fresh build, axiom report, or independent kernel replay is claimed.

---

## 1. The central theorem is now open

The previous investigation located the chain

[
	exttt{Tools_k}
Longrightarrow
	exttt{TLift_k}
Longrightarrow
	exttt{Row0b}
Longrightarrow
	exttt{EveryCharacter}
Longrightarrow
	exttt{RiemannHypothesis}.
]

The theorem that actually turns the Rallis package into a theta-lift existence statement is `tLift_of_tools_k` in `TPGTop.lean`.

It delegates to `tLift_of_k`, supplying the following theorem packages:

- `BrEx`;
- `HgtFst_k`;
- `RealPair_k`;
- `NonVan_k`;
- `LiftAut_k`;
- `ProjEx`;
- `ReadLift_k).

The most important of these is `NonVan_k`, because it turns the Rallis identity into an actual nonzero theta lift.

We have now inspected that proof.

## 2. What the target theorem `TLift_k` promises

For a CM field (E), a suitable base (B), a positive Hermitian space (X), and a skew-Hermitian space (W), the theorem begins with compatible:
- Hecke characters;
- eta-power restrictions;
- archimedean exponents;
- an automorphic representation (U) of the first unitary group;
- local weight data satisfying the prescribed inequality.

It produces, in sufficiently large dimension (d), an automorphic representation (U') of the second unitary group with the required lifted type and local compatibility.

This is not merely the existence of a nonzero Schwartz function. The output is a representation-theoretic object satisfying:
- automorphy;
- prescribed archimedean weights;
- the expected local theta-correspondence type;
- compatibility with the chosen local components.

The proof must therefore establish both nonvanishing and the representation properties of the resulting lift.

## 3. The dimension bound is chosen before the lift is constructed

The proof of `tLift_of_k` begins by obtaining from `HgtEx_k`:
- a compact stabilizer (K);
- a height function (a);
- a doubling embedding (arepsilon);
- the height comparison law.

It then applies `HgtFst_k` to obtain a threshold (t_0) such that

[
a(arepsilon(g,1))^t
]

is integrable for every (tge t_0).

The proof chooses an integer (N>2t_0), and sets the final dimension threshold to

[
d_0=max(N,2n).
]

For every (dge d_0), it follows that:

[
2nle d
qquad	ext{and}qquad
t_0<d/2.
]

These are exactly the two inequalities required by the nonvanishing theorem.

This is a meaningful structural point: the stable-range dimension is not selected arbitrarily. It is chosen to satisfy both the geometric doubling requirement and the analytic integrability threshold.

## 4. The proof first constructs the original Weil pair

The theorem invokes `T.pairEx` to construct:
- a good model (M);
- the original Weil representation (omega);
- the paired Weil structure `IsPair_k).

It then obtains the required unitary identifications of the rational unitary groups with the chosen real/adelic models.

This connects directly to 042-RH-17: the pair-existence field is filled by the lattice-vacuum and adelic-transport construction.

## 5. The real-pair theorem supplies a nonzero matching vector

The theorem `RealPair_k` constructs:
- a nonzero polynomial/vector (f_0);
- a nonzero vector (phiin U);
- a same-type relation between the original Weil representation and the automorphic representation (U);
- the archimedean lift-weight data.

The nonzero vector (phi) is important. The Rallis calculation will compare the theta-lift coefficient against a matrix coefficient built from (phi).

The proof does not attempt to prove nonvanishing for an arbitrary vector with no compatibility properties. It first chooses a vector with the required representation type.

## 6. The Rallis identity supplies an integral whose vanishing is impossible

The theorem `rallis_k` is the analytic heart of the construction.

It proves:
- integrability of the relevant coefficient times matrix coefficient;
- if the theta lift vanishes, then the integral is zero.

The proof uses the tools:
- compactness and finite volume;
- the doubled Weil representation;
- the box-section identity;
- the full Siegel–Weil value theorem;
- the Eisenstein continuation package;
- the unfolding identity;
- the height integrability estimate.

The special-value calculation identifies the Rallis pairing with a nonzero scalar times the theta pairing.

The proof then uses the theta pairing's positivity/inner-product structure to show that the zero-lift assumption would force a nonzero quantity to vanish.

The source makes the key constants explicit:
- the Haar normalization constant (c);
- the additive measure comparison constant (c').

Both are proved nonzero before cancellation.

Thus the Rallis theorem is not merely cited as a black-box label in the top-level theta-lift theorem. Its proof uses the doubling and Siegel–Weil machinery traced in the earlier records.

## 7. The nonvanishing theorem is a separate and substantial argument

The theorem `nonVan_k` in `TPGNonVan.lean` combines:

- `Tools_k`;
- `Rallis_k`;
- `Decomp_k`;
- `BumpAny_k`;
- `Datum_k`;
- `Tail_k`;
- `AbsNe`;
- `SchurStep_k).

Its conclusion is that there exists a finite Schwartz function (phi_f) such that

[
operatorname{lift}
igl(M,omega,operatorname{pure}(f_0,phi_f),phiigr)

e 0.
]

The proof is worth reconstructing carefully.

### 7.1 Bound the matrix coefficient by its value at the identity

The theorem first uses the compactness of the unitary quotient and the unitary representation structure to obtain a bound for the matrix coefficient.

It constructs a neighborhood (N) of the identity on which the original automorphic vector (phi) is fixed by the relevant compact-open subgroup.

### 7.2 Choose a finite set of places

The decomposition theorem `Decomp_k` provides:
- an Iwasawa-type product decomposition;
- compactness of the integral subgroup;
- closedness of the local and off-place factors;
- a compactness statement for the integral points.

The proof then chooses a finite set (S_0) so that the off-place subgroup is contained in the neighborhood (N).

A second finite set is chosen to contain the ramified places of the character.

### 7.3 Use the tail estimate

The theorem `Tail_k` enlarges the finite set to (S) so that the integral of the height function over the nonintegral off-place region is strictly smaller than the measure of the integral region.

This strict inequality is essential.

It ensures that the contribution from the nonintegral region cannot cancel the positive contribution from the integral region.

### 7.4 Construct local bump functions

For every (vin S), `BumpAny_k` constructs:
- a compact-open subgroup (H_v);
- a local bump function;
- support sufficiently close to the identity.

The finite Schwartz function (phi_f) is defined by using these bump functions at places in (S), and the standard vacuum outside (S).

The proof verifies that this function is finite/admissible in the required sense.

### 7.5 Apply the local coefficient datum

The theorem `Datum_k` establishes:
- a nonzero coefficient at the identity;
- vanishing away from the selected local subgroup;
- a precise transformation law under the relevant compact/off-place decomposition.

This is where the finite local test function is matched to the global coefficient.

### 7.6 Apply the Schur-step identity

The theorem `SchurStep_k` gives a nonzero scalar (kappa) relating the integrated matrix coefficient to the coefficient at the identity.

The proof then applies the Haar triple-product decomposition.

The final contradiction uses:
- the nonzero coefficient at the identity;
- the nonzero Schur scalar;
- the strict tail inequality;
- the fact that the off-place subgroup acts trivially on the selected vector near the identity.

If the theta lift were zero, the Rallis identity would force the integrated expression to vanish. The Haar decomposition and tail estimate show that it cannot vanish.

Therefore the theta lift is nonzero.

**This is the actual nonvanishing mechanism.** It is not a bare invocation of the phrase “Rallis inner product formula.”

## 8. The nonzero lift is converted into an automorphic representation

After `NonVan_k` supplies a nonzero lift, the proof invokes `LiftAut_k`.

This constructs an automorphic representation-valued lift operator and proves:
- equivariance under the two unitary groups;
- preservation of the automorphic-form space;
- compatibility of the lift with the group actions.

The theorem `ProjEx` then constructs a projection/retraction onto the required automorphic representation subspace.

Finally, `ReadLift_k` reads the nonzero lifted vector through that projection and extracts:
- the archimedean weight condition;
- the local correspondence condition.

This completes the proof of `TLift_k`.

## 9. The full logical sequence inside `tLift_of_k`

The proof can now be summarized without omitting its essential mathematical stages:

[
egin{aligned}
&	ext{height and compact stabilizer}\
&Downarrow\
&	ext{stable-range dimension}\
&Downarrow\
&	ext{original Weil pair}\
&Downarrow\
&	ext{nonzero matching automorphic vector}\
&Downarrow\
&	ext{Rallis integral identity}\
&Downarrow\
&	ext{finite-place test function}\
&Downarrow\
&	ext{nonzero theta lift}\
&Downarrow\
&	ext{automorphic lift representation}\
&Downarrow\
&	ext{projected nonzero vector}\
&Downarrow\
&	ext{archimedean weights and local correspondence}\
&Downarrow\
&	exttt{TLift_k}.
end{aligned}
]

This establishes exactly how the fields in `Tools_k` are used. They are not a disconnected collection of convenient hypotheses. They are the inputs needed to construct a nonzero global theta lift with the required automorphic properties.

## 10. How this feeds the Galois representation theorem

The theorem `galoisRepresentations_of_thetaLift` uses `TLiftK` together with the geometric flag realization theorem.

The proof in `Development.lean` proceeds through:
- a finite odd-level seed;
- a congruence theorem;
- a crystalline/core theorem;
- local-global compatibility;
- the spherical Galois compatibility theorem.

The result is `Row0b recT`.

This is the bridge from automorphic theta lifts to the Galois representation statement used by the final character nonvanishing theorem.

The precise role of `TLiftK` is therefore now clear: it supplies the automorphic representation needed by the arithmetic/Galois construction, not the final (L)-function nonvanishing statement directly.

## 11. The character nonvanishing branch has its own independent analytic structure

The final nonvanishing theorem does not simply call `TLiftK` and conclude.

It also constructs an automorphic window `VWin` from the same row theorem.

Then:
1. `TopPlug.zero_free_all_of_green_v_win` constructs `ZeroFreeAll`;
2. `ZeroFreeAllOfTopG.zeroFreeAll_of_topG` obtains zero-freeness from the family growth/shape hypotheses;
3. `SupplyChi.supplyChi` converts the (VWin) estimate into the required host-existence input;
4. `Imprimitive.imprimitive` extends primitive-character zero-freeness to all Dirichlet characters;
5. `EveryCharacter` is obtained.

The primitive-to-imprimitive step is explicit: it factors the imprimitive (L)-function into the primitive (L)-function and finitely many Euler factors. In the half-plane (Re(s)>1/2), each extra Euler factor is nonzero because its local term has absolute value strictly less than one.

This gives the precise bridge:

[
	exttt{Row0b}
Longrightarrow
	exttt{VWin}+	exttt{Green}+	exttt{DefiniteSideCondition}
Longrightarrow
	exttt{ZeroFreeAll}
Longrightarrow
	exttt{EveryCharacter}.
]

## 12. What is established, and what remains open

### Established by inspected source

1. `tLift_of_tools_k` constructs the theta-lift theorem from named component theorems.
2. The dimension threshold is chosen to satisfy both the stable-range and integrability requirements.
3. The original Weil pair is constructed through `pairEx`.
4. The matching automorphic vector is constructed through `RealPair_k`.
5. The Rallis integral identity is proved using the doubled theta product, the full Siegel–Weil value, and the unfolding/height machinery.
6. The finite-place test function is constructed from bump functions and standard vacua.
7. The tail theorem provides a strict measure inequality.
8. The Schur-step and Haar triple-product decomposition convert the assumed zero lift into a contradiction.
9. The lift is made automorphic and projected to the required representation.
10. The resulting `TLiftK` feeds the Galois row theorem.
11. The row theorem also produces the automorphic window.
12. The window and Green/shape hypotheses produce zero-freeness for primitive characters.
13. The Euler-factor argument extends the result to imprimitive characters.
14. The universal nonvanishing theorem feeds the final RH deduction.

### Still unresolved

1. The foundational dependencies of the tail theorem `Tail_k`.
2. The full proof of the local bump theorem `BumpAny_k`.
3. The lower-level proof of the coefficient datum `Datum_k`.
4. The exact imported foundations of the Schur-step theorem.
5. The geometric flag realization theorem and its arithmetic hypotheses.
6. The complete derivation of the Green and definite-side hypotheses.
7. The complete derivation of the automorphic window.
8. The transitive axiom dependencies of the final RH theorem.
9. A successful full build and independent kernel replay.

These are now the remaining mathematical branches. We have not merely renamed the original Rallis package.

## 13. GUA-W comparison: the proof's nonvanishing is a controlled separation of contributions

The nonvanishing proof offers a particularly useful comparison with the GUA-W study method.

The construction separates:
- the local contribution near the identity;
- the finite set of exceptional places;
- the off-place contribution;
- the tail outside the integral region.

The strict tail inequality prevents the nonintegral contribution from cancelling the positive identity contribution.

This is a concrete mathematical mechanism, not an analogy used in place of proof.

The useful GUA-W question is:

**Which part of the total object is guaranteed to remain nonzero after all other contributions have been controlled?**

Here the answer is the identity-region contribution, protected by the local bump construction, coefficient normalization, and strict tail bound.

That is the witness behind the nonvanishing step.

## 14. The investigation is now at the final mathematical bottlenecks

We have enough to stop repeating the doubling and Siegel–Weil overview.

The remaining work should now focus on:
- the tail and bump estimates;
- the geometric/Galois row theorem;
- the Green and automorphic-window inputs;
- the final trust audit.

The stopping criterion remains a complete dependency ledger plus a successful build, axiom report, and kernel replay.

---

## Source register

All source links are pinned to revision `54f24d40f22dda515b978dfacfb3164991d30317`.

1. Theta-lift construction from tools:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGTop.lean

2. Definition of all theta-lift component properties:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/GalTPDefs.lean

3. Rallis identity and analytic continuation argument:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGRallis.lean

4. Nonzero theta-lift construction:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGNonVan.lean

5. Top-level theta-lift package:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGHolds.lean

6. Galois row construction:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/IntegralStructures/Development.lean

7. Zero-free theorem from automorphic window and Green condition:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/ThirdPlaceSeries/TopPlug.lean

8. Zero-free family construction:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/ZeroFreeAllOfTopG.lean

9. Character supply:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/SupplyChi.lean

10. Imprimitive-character extension:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/Imprimitive.lean

**Record boundary:** The Rallis-to-nonzero-theta-lift mechanism has now been reconstructed from the source. The theta-lift-to-Galois-row and row-to-character-nonvanishing bridges are identified. The remaining unresolved inputs are the geometric and analytic leaves listed above, together with the mandatory build, axiom, and kernel-replay checks. No claim is made here that the Riemann hypothesis has been independently verified.
