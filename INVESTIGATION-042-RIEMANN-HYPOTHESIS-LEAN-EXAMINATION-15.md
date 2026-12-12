# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-15

# The Doubling Identity Under the Microscope: Where Does the Theta Coefficient Come From?

Research field: Theta correspondence / doubling integrals / Eisenstein series / Weil representations / Haar measure normalization / formalized mathematics

Source archive: `tamnd/riemann-lean`

Source revision examined: `54f24d40f22dda515b978dfacfb3164991d30317`

Primary proof under examination: `ThetaKernels/TPGRallis.lean`

Primary supporting sources: `Unfold0K.lean`, `ThkBaseKPair.lean`, `ThkBaseDblW.lean`, `ThkBaseStmtX.lean`, `RatEquiv.lean`, `Unfold0.lean`, `UnfoldA.lean`, `ThetaBox.lean`, `BoxSecX.lean`, `BoxSec.lean`, `ThkBaseBoxSec.lean`, `ThkBaseEisCont.lean`, `ThkBaseNormZeta.lean`, and `TPGHolds.lean`.

GUA-W companion: Four-Question Study Method and Creation Language

Purpose: Trace the coefficient identity used by `rallis_k` down through the actual Lean constructions. Determine what `unfold0_k`, `T.dbl`, `T.boxSec`, and `T.swFull` establish; identify the origin of the theta coefficient and the constants; and distinguish proved constructions from hypotheses packaged into `Tools_k`.

Status: The relevant theorem statements and proof bodies were inspected at the pinned source revision. This is a source-level reconstruction, not a fresh Lean build or an independent analytic verification of every imported theorem.

Verification boundary: This investigation explains a formalized theta/doubling identity used inside the Rallis bridge. It does not establish the full theta-lift nonvanishing theorem, the downstream Galois-representation claims, or the Riemann Hypothesis.

---

## 1. The question carried forward from 042-RH-14

The previous investigation identified the far-right identity

\[
\operatorname{kpair}(s)
=
c\,c'\!
\int_G
a(e(g,1))^{s-s_0}
\operatorname{coef}(g)
\overline{\operatorname{mc}(g)}
\,d\mu(g),
\]

where the constants are nonzero and the equality is first justified in a right half-plane.

But that formula conceals two distinct questions:

1. How does the quotient/fundamental-domain expression unfold into a group integral?
2. Why does the particular function constructed from the doubled Weil representation equal the theta coefficient?

The source gives separate answers. The first is the job of `unfold0_k`. The second is built from `T.dbl`, the section construction, and the full-section value supplied by `T.swFull`.

The distinction matters. An unfolding theorem does not create the theta coefficient. It reorganizes a sum and integral after the relevant transformation law has been established.

## 2. First architectural finding: the four names are fields, not local discoveries

In `GalTPDefs.lean`, the structure `Tools_k` explicitly contains:

- `swFull : SWFullX_k`
- `boxSec : BoxSecX_k`
- `dbl : DblX_k`
- `unfold0 : Unfold0_k)

The theorem `rallis_k` receives `T : Tools_k). It then invokes these fields:

- `T.dbl` constructs the doubled data and the functional `l`;
- `T.boxSec` proves that the resulting function has the required section property;
- `T.swFull` supplies a holomorphic Eisenstein family with a prescribed value at the distinguished parameter;
- `unfold0_k` is used inside the far-right unfolding theorem.

This means that `rallis_k` does not independently derive all four ingredients. It consumes them through a packaged structure.

That observation alone does not mean the ingredients are axioms or unproved assumptions. We must follow the construction of `Tools_k` and the proof terms assigned to its fields. The source does exactly that in `TPGHolds.lean`.

## 3. What `unfold0_k` actually proves

The proposition `Unfold0_k` is stated in `ThkBaseStmt.lean`. In simplified notation, it says that under the stated hypotheses,

\[
\int_D
\widehat E(e(h,h'))\,
\det^{-1}\!\chi(h')\,
\varphi(h')\,d\mu(h')
=
\int_G
f(e(1,g))\,
\det^{-1}\!\chi(g)\,
\varphi(hg)\,d\mu(g).
\]

The hypotheses are important. They include:

- continuity of the seed function and Eisenstein sum;
- an actual summation identity for the Eisenstein series;
- the parabolic transformation law `Law`;
- a Hecke character;
- an embedding into the doubling group;
- a Haar measure and a fundamental domain;
- integrability of the function being unfolded;
- a rapidly decreasing test function.

### 3.1 The proof is present in the archive

`Unfold0K.lean` contains an explicit proof of `unfold0_k`. Its main steps are visible:

1. Establish anisotropy from the signature hypothesis and the zero-index condition.
2. Establish countability of the rational unitary subgroup.
3. Define an integrable function
   \[
   k(g)=f(e(1,g))\bigl(\det^{-1}\chi(g)\,\varphi(hg)\bigr).
   \]
4. Use boundedness of the rapidly decreasing test function and norm-one behavior of the determinant character to prove integrability.
5. Apply `An.unfold` to the fundamental domain.
6. Replace the Eisenstein sum by the sum over rational unitary elements using `Law.hasSum`.
7. Use `Law.diag`, the Hecke-character triviality on rational elements, and invariance of the test function to identify the summands.

So `unfold0_k` is not merely a name for an imported classical unfolding formula. Its proof term is in this repository.

### 3.2 The lower-level unfolding mechanism

The helper `An.unfold` is in `UnfoldA.lean`. It states, in essence,

\[
\int_D\sum_{\gamma\in\Gamma} f(\gamma x)\,d\mu(x)
=
\int_G f(x)\,d\mu(x),
\]

for a countable subgroup and a fundamental domain, assuming integrability.

Its proof invokes the fundamental-domain integral decomposition
`hD.integral_eq_tsum''` and justifies exchanging the sum and integral with `integral_tsum`.

This is a useful distinction:

- The repository proves the specialization `unfold0_k` from lower-level measure-theoretic unfolding machinery.
- The general fundamental-domain decomposition is itself used as an established theorem from the underlying measure-theory framework.
- The Eisenstein-series identity is separately supplied through the hypothesis `HasSum (eisTerm ...) Ê`; `unfold0_k` uses it rather than proving the analytic construction of the Eisenstein series.

**Finding:** the quotient-to-group unfolding step is proved in the archive, but it is conditional on the stated Eisenstein summation, transformation, and integrability hypotheses.

## 4. What `T.dbl` constructs

The field `T.dbl` has type `DblX_k`, defined in `ThkBaseStmtX.lean`.

For a paired theta-representation datum, it produces:

- a doubled Darboux datum `dd`;
- a doubled Weil representation `om₂`;
- an operator family `S`;
- a linear functional `l);
- an `IsDbl` structure;
- the theta-product identity;
- a coordinate compatibility statement;
- a positive normalization constant for `l`.

The central identity is expressed in the source through `thetaSum` and `boxFun`. In readable mathematical form, its content is:

\[
\det^{-1}\!\chi_W(g')\,
\theta\!\operatorname{Sum}
\bigl(\omega_2(x,S(h,\operatorname{boxFun}(\Phi_1,\Phi_2^*)))\bigr)
=
\theta(\omega,\Phi_1;g,h)\,
\overline{\theta(\omega,\Phi_2;g',h)}.
\]

There is also an operator-level identity identifying the doubled action on the box function with the two original actions on its factors.

### 4.1 This is constructed, not simply postulated as a black box

The proof is `dblX_k` in `ThkBaseDblW.lean`. It calls `dbl_main` in `RatEquiv.lean`.

The proof of `dbl_main` is substantial. At a high level it:

1. Starts with the two Weil-representation structures already present in the paired datum.
2. Constructs the doubled symplectic/Darboux data.
3. Constructs a doubled Weil representation.
4. Uses a block-diagonal embedding `dgU` to relate the original unitary action to the doubled action.
5. Builds the doubled operator `S` from the second representation and the determinant-character factor.
6. Establishes the required compatibility with the original representation.
7. Uses the functional `lD` and the theta-series identity `lD_theta` to obtain the theta-sum relation.

The decisive box calculation is `dbl_box`. It uses the Weil-representation splitting identities, the compatibility of the doubled Darboux data, and the invariance properties of the functional. The theta factorization is not simply asserted at the end.

The proof does, however, rely on the input `IsPair_k`, including the relevant original Weil representation and its splitting properties. The construction of the doubled object is therefore relative to those supplied structures; it does not construct the original Weil representation from nothing.

**Finding:** the archive proves a repository-specific doubling construction from lower-level representation-theoretic data. The Rallis theorem does not import one opaque theorem named “the doubling identity” and stop there.

## 5. Where the theta product itself comes from

The functional `lD` is defined in `ThetaBox.lean`. On Schwartz–Bruhat functions it is identified with an adelic integral:

\[
l_D(\Phi)
=
\int \Phi(u,u)\,du.
\]

The proof then establishes `lD_theta`: summing the values of this functional on the appropriate translated Schwartz functions gives the theta sum.

The box function is the tensor-like product construction `boxFun`. The source proves

\[
\theta\!\operatorname{Sum}
\bigl(\operatorname{boxFun}(\phi,\phi^*)\bigr)
=
\theta\!\operatorname{Sum}(\phi)\,
\overline{\theta\!\operatorname{Sum}(\phi^*)}.
\]

The proof uses:

- the conjugation identity for theta sums;
- summability of the Schwartz–Bruhat theta series;
- the product formula for two absolutely summable series;
- reindexing by the equivalence between functions on a disjoint sum and pairs of functions.

This is the mathematical heart of the “two copies become a product” step. The doubled space is not merely a notational duplication: its Schwartz function is arranged so that its theta sum factors into the original theta sum and its conjugate.

The source also proves the Haar normalization statement `lD_haar`:

\[
l_D(\operatorname{boxFun}(\phi,\phi^*))
=
c'\int \phi(u)\overline{\phi^*(u)}\,d\nu(u),
\qquad c'>0.
\]

The constant is the Haar scalar relating the chosen measure `ν` to the canonical adelic measure. It is not an unexplained theta coefficient inserted by `rallis_k`.

## 6. The origin of the two constants

The proof uses two different constants. They have different sources and must not be conflated.

### 6.1 The constant `c`: inversion of the automorphic Haar measure

In `TPGRallis.lean`, the line

`obtain ⟨c, c1, hc1⟩ := inv_scale M.μ`

produces a nonzero constant satisfying

\[
\int f(g^{-1})\,d\mu(g)
=
c\int f(g)\,d\mu(g).
\]

The helper `inv_scale` is in `NormZeta.lean`. It obtains the scalar from the Haar measure comparison between the inversion-pushforward measure and the original measure. The proof establishes that the scalar is nonzero.

This constant handles the inversion of the group variable that appears when the coefficient identity is substituted into the unfolded integral.

### 6.2 The constant `c'`: comparison of additive Haar measures

The constant `c'` comes from `T.dbl`'s final field, supplied by `lD_haar` in `ThetaBox.lean`.

It is positive, hence nonzero. It compares the functional `lD` with the chosen additive Haar measure on the Schwartz-function space.

### 6.3 Why the proof needs both

The Rallis proof converts the doubled functional into the theta coefficient using `c'), and changes the orientation of the group variable using `c).

The final scalar is therefore a product of two conceptually distinct normalizations:

\[
c\,c'\ne0.
\]

The proof can cancel this product only after both nonvanishing statements have been established.

## 7. What `T.boxSec` contributes—and what it does not

The field `T.boxSec` has type `BoxSecX_k`.

Its conclusion is that the function built from the doubled representation and the box function,

\[
x\longmapsto l\bigl(\omega_2(x,\operatorname{boxFun}(\Phi_1,\Phi_2^*))\bigr),
\]

is a section of the required type, with the prescribed character and parameter.

The construction is proved by `boxSecX_of_k` in `ThkBaseBoxSec.lean`. It uses the finite-level and compact-stabilizer hypotheses, together with `box_kfin_k), to obtain the finite-dimensionality condition required in `IsSec`.

This is not the same thing as the pointwise theta coefficient identity. Its role is to establish the transformation law and finite-dimensional section condition needed by the Eisenstein-family machinery.

That distinction matters because the next step, `T.swFull`, needs a legitimate section as input.

## 8. What `T.swFull` contributes at the distinguished parameter

The field `T.swFull` has type `SWFullX_k`. It supplies an Eisenstein family `Ê), holomorphic on a suitable domain, and gives its value at

\[
s_0=\frac{d-n}{2}.
\]

The defining value is

\[
\widehat E_{s_0}(x)
=
\left(\mathbf 1_{n<d}+2\mathbf 1_{n\ge d}\right)
\int_D
\theta\!\operatorname{Sum}
\bigl(\omega_2(x,S(h,\operatorname{boxFun}(\Phi,\Phi^*)))\bigr)
\,d\mu(h),
\]

where the source uses the normalized average over the fundamental domain.

Thus the factor is (1) when (n<d), and (2) when (n\ge d).

The proof `swFullX_of_k` in `ThkBaseNormZeta.lean` combines:

- `EisContinues_k`, which supplies the holomorphic Eisenstein family;
- `BoxSecX_k`, which supplies the section;
- `SWAnisoX_k`, which supplies the prescribed value at the distinguished point.

The continuation machinery is not proved inside `rallis_k`; it is supplied through the `Tools_k` package. The value formula is likewise a field-level result, not a fresh calculation inside the Rallis proof.

### 8.1 Why this value becomes a norm-square

The theta product identity from the doubled construction turns the theta sum of the box function into a product of a theta lift and its conjugate.

At the distinguished parameter, the `kpair` integral therefore becomes a double integral of the form

\[
\int
\left(\int_D
\varphi(h)\,
\overline{\theta(g,h)}\,d\mu(h)\right)
\overline{\left(\int_D
\varphi(h')\,
\overline{\theta(g',h')}\,d\mu(h')\right)}
\,d\rho(g,g').
\]

The helper `An.at_value` reorganizes this as an integral of squared absolute values. The inner integral is the theta lift.

This is the geometric meaning of the special value. It is not supplied by holomorphic continuation alone. It comes from the doubled theta-product construction and the value formula for the full Eisenstein section.

## 9. Reassembling the coefficient identity inside `rallis_k`

The crucial local definition in `TPGRallis.lean` is

\[
f(x)=l\bigl(\omega_2(x,\operatorname{boxFun}(\Phi,\Phi^*))\bigr).
\]

The proof then establishes the pointwise identity

\[
f(e(1,g))\det^{-1}\chi_W(g)
=
c'\,\operatorname{coef}(\omega,\nu,\Phi)(g^{-1}).
\]

The Lean proof names this `idf`.

Its construction is revealing:

1. Apply the diagonal transformation identity `Law.diag` to the section.
2. Use the doubled representation identity from `T.dbl`.
3. Specialize the box-function identity to the pair `(Φ, Φ)`.
4. Use the Weil splitting property to identify the resulting theta expression with the coefficient definition.
5. Use the functional/measure identity to expose the factor `c'`.

The inverse (g^{-1}) is not an accidental typographical choice. It is part of the group-variable convention in the diagonal identity. The later `inv_scale` step handles the corresponding inversion in the global integral.

The proof also establishes the relation between the period pairing and the matrix coefficient, including the conjugation convention. Substitution into the far-right unfolded integral then gives the comparison of the two holomorphic families.

**Finding:** the theta coefficient originates in the doubled Weil representation, the box-function factorization, and the functional `lD`. The unfolding step transports that already-identified coefficient into the global integral.

## 10. Is the doubling identity proved, or imported?

The answer requires a layered statement.

### Proved in the inspected source

- `unfold0_k` is proved in `Unfold0K.lean`.
- Its general measure-theoretic engine `An.unfold` is proved in `UnfoldA.lean`, using the fundamental-domain integral decomposition.
- `DblX_k` is proved by `dblX_k` in `ThkBaseDblW.lean`.
- `dblX_k` invokes the explicit construction `dbl_main` in `RatEquiv.lean`.
- The theta factorization for the box function is proved in `ThetaBox.lean`.
- The positive Haar scalar identity `lD_haar` is proved in the same file.
- `BoxSecX_k) is proved by `boxSecX_of_k` in `ThkBaseBoxSec.lean`.
- `SWFullX_k) is assembled by `swFullX_of_k` in `ThkBaseNormZeta.lean`.

### Supplied as inputs to those constructions

- The original paired Weil-representation data and its splitting properties.
- The finite-level and compact-stabilizer hypotheses used in the section construction.
- The Siegel–Weil/aniso input and Eisenstein-continuation input used to obtain the full section and its special value.
- The Haar measures, fundamental domains, and integrability assumptions required for unfolding.

### The important qualification

The archive does not prove every foundational representation-theoretic or analytic input from first principles in these files. The doubling construction is proved relative to the supplied Weil data and hypotheses. The Eisenstein family and its analytic continuation are also supplied through separate theorem packages.

So the accurate conclusion is neither “the doubling identity is merely imported” nor “the whole classical theory is rebuilt from elementary definitions here.”

The source proves a substantial repository-specific doubling identity from lower-level formalized constructions, while relying on separately established structural and analytic inputs. The next audit must identify the provenance and dependency status of those inputs.

## 11. The dependency chain now visible

\[
\begin{array}{c}
\text{Original paired Weil representation and splitting data}\\
\downarrow\\
\texttt{dbl\_main}:\text{ doubled Darboux/Weil data and box identity}\\
\downarrow\\
\texttt{lD\_theta}:\text{ functional produces the theta sum}\\
\downarrow\\
\texttt{lD\_haar}:\text{ positive additive-measure scalar }c'\\
\downarrow\\
\texttt{BoxSecX}:\text{ valid section with the required transformation law}\\
\downarrow\\
\texttt{SWFullX}:\text{ holomorphic family and its special value}\\
\downarrow\\
\texttt{unfold0\_k}:\text{ quotient integral becomes a group integral}\\
\downarrow\\
\texttt{idf}:\text{ doubled section becomes the theta coefficient}\\
\downarrow\\
\text{far-right identity between the two holomorphic families.}
\end{array}
\]

The Rallis proof then continues this equality to (s_0), evaluates the doubling family as a theta norm-square, and cancels the nonzero normalization constants.

## 12. GUA-W comparison

| GUA-W lens | Mathematical witness in this investigation |
|---|---|
| Structure | The original Weil representation, doubled representation, Schwartz box function, and global integrals |
| Framework | Symplectic/Darboux data, adelic measures, rational unitary subgroup, fundamental domain, and Eisenstein section |
| Pattern | Two representations combine into a doubled object; its theta sum factors into a product |
| Constraint | Weil splitting, transformation laws, summability, integrability, Haar normalization, and holomorphic continuation |
| Identity | The doubled theta sum equals the product of the two original theta sums |
| Manifestation | The global coefficient identity used in `rallis_k` |
| Witness | `dbl_main`, `lD_theta`, `lD_haar`, `unfold0_k`, and `idf` |

The representation changes, but the identity is not lost. The box function is the bridge that makes the product visible in the doubled space. The functional `lD` then converts that doubled object into the theta sum.

This is a precise example of representation change under controlled invariants. It is not evidence by analogy; the mathematical force lies in the formal identities and their hypotheses.

## 13. What is directly established, and what remains to audit?

### Directly inspected

1. `Tools_k` packages `swFull`, `boxSec`, `dbl`, and `unfold0` as explicit fields.
2. `TPGHolds.tools_holds_k` constructs the package and assigns concrete proof terms to those fields.
3. `unfold0_k` is proved by unfolding a fundamental-domain integral and using the Eisenstein summation and transformation laws.
4. `dblX_k` is proved by the explicit construction `dbl_main`.
5. The theta product identity for the box function is proved by a product-of-series argument.
6. The scalar (c') comes from comparison of additive Haar measures and is positive.
7. The scalar (c) comes from inversion of the automorphic Haar measure and is nonzero.
8. `boxSecX_of_k` establishes the required section property.
9. `swFullX_of_k` combines section, continuation, and special-value inputs.
10. The pointwise identity `idf` is assembled in `rallis_k` from the diagonal law, doubled box identity, and coefficient definition.

### Still requiring independent mathematical audit

1. The full construction and assumptions of the original Weil representations and their splitting data.
2. The detailed theorem dependencies behind `dbl_main`, especially the foundational Heisenberg/Weil representation identities it uses.
3. The exact proof provenance of `EisContinues_k` and its analytic continuation hypotheses.
4. The Siegel–Weil/aniso input used to prescribe the value of the Eisenstein family.
5. The normalization conventions for every Haar measure and the exact scalar relationship among the measures.
6. The full dependency and axiom audit of all imported theorems.
7. A fresh Lean build at the pinned revision.

This is a source-level result. We have not independently checked every theorem imported by the files, and we have not performed a fresh build.

## 14. What this changes in our map of the RH architecture

The Rallis bridge is no longer a single black box. Its coefficient identity now has an identifiable origin:

- a doubled representation is constructed;
- the box function converts two theta inputs into one doubled input;
- the theta sum of that box function factors into a product;
- the functional `lD` supplies the theta series and its measure normalization;
- the full Eisenstein section supplies the distinguished special value;
- unfolding converts the quotient integral into the global coefficient integral.

The critical conceptual separation is:

**The doubling construction creates the theta-product identity. The unfolding theorem changes the domain of integration. Holomorphic continuation transports the resulting equality to the distinguished parameter.**

Those are three different mathematical operations. Keeping them separate makes the proof auditable.

This investigation strengthens our understanding of the formal architecture. It does not by itself validate the global RH claim. That would require continuing through the complete dependency chain, checking every imported theorem and assumption, and verifying the full Lean project at the pinned revision.

## 15. Next investigation: 042-RH-16

**The Hidden Inputs Behind the Doubling Construction: What Does the Archive Assume About the Weil Representation and the Siegel–Weil Formula?**

The next task should follow the remaining inputs rather than simply move farther downstream.

We should inspect:

1. The exact content of `IsPair_k` and the Weil-splitting hypotheses it supplies.
2. The construction of the doubled representation in `dbl_main`, including the role of `IsUWeilB`, `IsUSplitting`, and the block-diagonal embedding.
3. The proof dependencies behind `SWAnisoX_k` and the finite-level section theorem.
4. The construction of `EisContinues_k`, including the Eisenstein-series continuation theorem it uses.
5. Whether the Siegel–Weil input is proved within the archive or supplied from a separate theorem package.
6. Which results are formalized from definitions, which are imported established theorems, and which are explicit hypotheses of the RH pipeline.

That is the next necessary step if the objective is to understand the entire architecture rather than only the final Lean theorem.

---

## Source register

All source links below are pinned to revision `54f24d40f22dda515b978dfacfb3164991d30317`.

1. Rallis proof:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGRallis.lean

2. Packaged theorem inputs:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/GalTPDefs.lean

3. Construction of the package:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGHolds.lean

4. Unfolding specialization:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/Unfold0K.lean

5. General fundamental-domain unfolding:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/UnfoldA.lean

6. Unfolding hypotheses and transformation law:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/Unfold0.lean

7. Doubling construction:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/ThkBaseDblW.lean

8. Core doubled representation construction:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/RatEquiv.lean

9. Theta functional and Haar normalization:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/ThetaBox.lean

10. Doubling identity statement:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/ThkBaseStmtX.lean

11. Section construction:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/ThkBaseBoxSec.lean

12. Full-section special value:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/BoxSecX.lean

13. Assembly of the holomorphic full section:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/ThkBaseNormZeta.lean

14. Haar inversion scalar:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/NormZeta.lean

**Record boundary:** This investigation establishes that the archive contains proofs of the specialized unfolding and doubled-representation identities from lower-level constructions, while also identifying the structural and analytic inputs those constructions require. It does not claim that every foundational input has been independently verified, nor that the RH has been proved.
