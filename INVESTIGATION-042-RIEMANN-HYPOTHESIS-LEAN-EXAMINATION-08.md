# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-08

# Constructing the Doubling Package: Where Do the Representation and Functional Come From?

**Subject:** The implementation of \`DblX_k\`, the theorem \`dbl_main\`, the functional \`lD\`, and the positive Haar normalization  
**Record type:** Source-level dependency reconstruction  
**Source archive:** \`tamnd/riemann-lean\`  
**Source revision examined:** \`54f24d40f22dda515b978dfacfb3164991d30317\`  
**Primary files:** \`TPGHolds.lean\`, \`ThkBaseDblW.lean\`, \`WpSPair.lean\`, \`RatEquiv.lean\`, \`ThetaBox.lean\`, \`Hypotheses2.lean\`, \`WpSDblT.lean\`  
**Status:** The actual \`Tools_k.dbl\` implementation and its immediate construction chain have been traced. Deeper imported Weil-pair and doubled-target theorems remain separate audit targets.  
**Relationship to Investigation 042:** Mathematical case study. No biblical correspondence is presumed.

---

## 1. The question carried forward

Record 042-RH-07 identified the contract consumed by \`Datum_k\`: \`DblX_k\`.

That record deliberately stopped before claiming that the full package had been constructed.

This record follows the source chain:

\[
\texttt{Tools\_k.dbl}
\longrightarrow
\texttt{dblX\_k}
\longrightarrow
\texttt{dbl\_main}
\]

and separately follows the functional:

\[
\texttt{lD}
\longrightarrow
\texttt{lD\_haar}.
\]

The central question is:

**Does the source construct every field required by \`DblX_k\`, and where do the doubled representation, action, functional, and positive integral formula originate?**

The answer is more concrete than the interface alone suggested.

## 2. The first finding: \`Tools_k\` is assembled explicitly

In \`TPGHolds.lean\`, the theorem \`tools_holds_k\` constructs the structure \`Tools_k\` by filling its fields.

The doubling field is assigned directly:

\`\`\`lean
dbl := _root_.GlobalTheory.ThK.Dbl.dblX_k
\`\`\`

The proof does not leave \`Tools_k.dbl\` as an unexplained assumption at this point. It supplies the theorem \`GlobalTheory.ThK.Dbl.dblX_k\`.

The other fields are likewise filled by named results, including \`swFullX_of_k\`, \`boxSecX_of_k\`, \`stab2Cpt_k\`, the compactness and theta-basic results, polynomial-Schwartz and unfolding results, pair existence, splitting, vacuum-fixing, action, and Lie-theoretic results.

This establishes the assembly point. It does not independently certify every imported theorem used to fill the structure.

## 3. What \`dblX_k\` actually does

The proof is in \`ThkBaseDblW.lean\`.

It starts with the original paired Weil data:

\[
h:\operatorname{IsPair}_k(\cdots).
\]

From this it extracts the original Weil splitting, a second Darboux coordinate model \(d'\), transpose compatibility between the coordinate models, and the rational-coordinate and character data.

It then calls \`dbl_main\`.

The hypotheses passed to that construction include:

1. The additive character is standard.
2. The extension degree is two: \`Module.finrank F E = 2\`.
3. The direct-sum coordinate index has the required cardinality.
4. The determinant of the skew-space matrix is nonzero.
5. The determinant of the Hermitian-space matrix is nonzero.
6. The relevant character is continuous.
7. The original Darboux coordinates satisfy the rational-coordinate property.
8. The transpose-related Darboux coordinates agree as required.
9. The original paired Weil splitting.
10. The corresponding reversed paired Weil splitting.

The output is the doubled Darboux model \(dd\), the doubled representation \(\omega_2\), and the auxiliary action \(S\), together with the doubled Weil package, coordinate compatibility, and box-function action identities.

The remaining Haar-functional field is supplied by \`lD_haar\`.

The implementation therefore divides into two mathematical constructions:

- \`dbl_main\` builds the doubled representation and compatible actions;
- \`lD_haar\` supplies the functional's positive Haar-integral formula.

## 4. The doubled construction is not merely a second copy

The theorem \`dbl_main\` is in \`RatEquiv.lean\`.

It takes two compatible Weil representations, one for the original pair and one for the reversed pair. It constructs a doubled Darboux model and a representation on the direct-sum coordinate space.

A key algebraic construction is the diagonal embedding:

\[
g\longmapsto
\begin{pmatrix}
g&0\\
0&g
\end{pmatrix}.
\]

In Lean this is built by \`dgM\` and \`dgU\`.

The proof verifies that this block-diagonal matrix preserves the doubled Hermitian form. Its induced action on the two coordinate blocks is compatible with the original group action.

The auxiliary action \(S\) is defined using the reversed representation and a determinant-normalizing scalar:

\[
S(g)\Phi
=
\detInv(\chi')(g)\,
\omega'_d(\operatorname{dgU}(g))\Phi.
\]

The determinant factor is not ornamental. It cancels the character factor arising when the doubled functional is acted on by the diagonal subgroup. The source records this cancellation in the identity \`c1\`.

## 5. Why the dimension-two hypothesis enters

The theorem \`dbl_main\` uses:

\[
\operatorname{finrank}_F E=2.
\]

It also uses the coordinate-cardinality condition:

\[
|\kappa|=a\,b.
\]

The proof's theorem \`rat_equiv\` uses these conditions to construct a rational coordinate equivalence.

It compares two finite-dimensional \(F\)-linear subspaces:

- the image of the original matrix space under the adelic Darboux coordinate map;
- the image of the product of two \(F\)-valued coordinate spaces.

The rational-coordinate hypothesis gives one inclusion. Injectivity and equality of finite dimensions then give equality.

The result is an equivalence:

\[
E^{a\times b}
\cong
(\kappa\to F)\times(\kappa\to F),
\]

compatible with the adelic coordinate embedding.

This explains why the extension degree and coordinate-cardinality hypotheses are used. They are not merely ambient assumptions carried along unused.

## 6. The box-function action identity

The main output of \`dbl_main\` includes an identity of the form:

\[
\detInv(\chi)(g')\,
\omega_2(x)\operatorname{boxFun}(\phi,\phi')
=
\operatorname{boxFun}
\bigl(\omega(g,1)\phi,\omega(g',1)\phi'\bigr)
\]

for the specified embedded pair.

The proof uses several intermediate identities:

- \`dbl_box\`: the diagonal subgroup acts on the box function with its character factor;
- \`dbl_fix\`: the doubled functional is invariant under the diagonal subgroup after determinant normalization;
- \`dbl_emb\`: a general embedded pair is reduced to the diagonal action and a one-sided action;
- \`actB_dgU\`: the block-diagonal group action acts separately on the two coordinate blocks.

The source proves the box identity by comparing the two sides after applying the functional \(lD\). It uses injectivity of \(lD\) on the relevant Schwartz space, established by Fourier-transform arguments.

Thus the proof is not simply expanding the definition of \`boxFun\`. It depends on doubled Darboux-coordinate compatibility, Weil splitting, the diagonal embedding, and the functional's injectivity.

## 7. Where the functional \`lD\` comes from

The definition is in \`ThetaBox.lean\`.

The source first defines a functional on the Schwartz–Bruhat subspace by:

\[
\Phi\longmapsto
\widehat{\operatorname{sl}(0,\Phi)}(0),
\]

where the Fourier transform is the adelic Fourier transform and \`sl\` is the diagonal-slice operation.

It then extends this linear functional from the Schwartz–Bruhat subspace to the ambient function space using \`LinearMap.exists_extend\`.

The resulting functional is named \`lD\`.

For Schwartz–Bruhat functions, its value is characterized by:

\[
lD(\Phi)
=
\int_u \Phi(u,u)\,d\mu_{\mathrm{adelic}}(u).
\]

This is the key concrete interpretation. The functional is a diagonal integral on the doubled coordinate space. The Fourier-transform definition constructs it in a way compatible with the adelic representation theory; the integral identity exposes what it evaluates to on the functions used in the proof.

The extension outside the Schwartz–Bruhat subspace is not uniquely characterized by this formula alone. The proof uses the chosen extension and the properties established for it.

## 8. The annihilation property

The \`IsDbl\` structure requires the functional to be unchanged under a specified family of unipotent translations.

The source proves:

\[
lD\bigl(\rho_{\mathrm{dbl}}(z)\Phi\bigr)=lD(\Phi)
\]

for the relevant doubled translation.

The proof uses the explicit Schrödinger action, doubled coordinate compatibility, the standard additive-character formula, and the diagonal-integral description of \(lD\).

The two coordinate blocks are shifted in opposite directions. On the diagonal slice \(u\mapsto(u,u)\), those shifts cancel.

That is the structural reason for the invariance. It is not invariance under every arbitrary translation; it is invariance under the particular translation subspace specified by the doubled construction.

The cancellation is formalized in \`lD_kill\` and transported to the doubled Darboux model by \`dbl_kill\`.

## 9. The positive Haar normalization

The theorem \`lD_haar\` is also in \`ThetaBox.lean\`.

It states that for every additive Haar measure \(\nu\) on the adelic coordinate space, there is a real constant \(c>0\) such that:

\[
lD\bigl(\operatorname{boxFun}(\phi,\phi^\ast)\bigr)
=
c\int_u \phi(u)\overline{\phi(u)}\,d\nu(u).
\]

The proof uses uniqueness of additive Haar measure up to a positive scalar. It obtains the scalar through \`Measure.addHaarScalarFactor\`; the positivity theorem for that scalar supplies \(c>0\). It then rewrites the diagonal integral defining \(lD\) as the corresponding integral against the chosen Haar measure.

The constant is not asserted to equal one for every Haar measure. Its value depends on the normalization of the chosen measure relative to the fixed adelic Haar measure.

That distinction matters whenever the coefficient is recovered from the functional.

## 10. How \`dblX_k\` fills the complete contract

| Required field | Source construction |
|---|---|
| Doubled Darboux coordinates \(dd\) | \`dbl_main\`, using \`rat_equiv\` and the doubled coordinate construction |
| Doubled representation \(\omega_2\) | \`dbl_main\), using the reversed Weil representation and doubled splitting |
| Auxiliary action \(S\) | Block-diagonal action with determinant normalization |
| Rational-coordinate property | Coordinate equivalence constructed by \`rat_equiv\` |
| Doubled Weil splitting | Original and reversed Weil splitting data combined in \`dbl_main\` |
| Compatible original-group action | Diagonal embedding and block-action identities |
| Admissibility of \(lD\) | \`lD_adm\` |
| Translation annihilation | \`lD_kill\` and \`dbl_kill\` |
| Invariance under \(S\) | \`dbl_fix\` |
| Theta-summation identity | \`lD_theta\` |
| Box-function action identity | \`dbl_box\`, \`dbl_emb\`, and \`dbl_main\` |
| Coordinate compatibility with the original model | Transpose compatibility and \`IsDblCoordX\` construction |
| Positive Haar-integral identity | \`lD_haar\` |

The theorem \`dblX_k\` is therefore not an axiom-like black box in this source chain. Its proof assembles these named constructions and identities.

## 11. The theta-summation field

The \`IsDbl\` structure also requires the functional to turn a sum of translated doubled Schrödinger actions into the theta sum.

The source proves this in \`lD_theta\`.

It begins with the explicit Schrödinger formula for \(lD\). The standard additive character is represented by an adelic character associated with a nonzero scalar \(\xi\). The proof then makes an invertible change of variables in the rational summation indices.

The resulting sum is identified with the theta sum.

This is distinct from the Haar-integral identity:

- \`lD_haar\` evaluates a box function through an integral;
- \`lD_theta\` evaluates the relevant translated sum through theta summation.

Both are required, and they serve different roles.

## 12. The full dependency chain now visible

The representation branch is:

\[
\begin{aligned}
\text{Original paired Weil data}
&\longrightarrow
\text{two compatible Weil splittings}\\
&\longrightarrow
\text{doubled target and Darboux coordinates}\\
&\longrightarrow
\text{doubled Weil representation}\\
&\longrightarrow
\text{diagonal auxiliary action }S\\
&\longrightarrow
\text{box-function compatibility}.
\end{aligned}
\]

The functional branch is:

\[
\begin{aligned}
\text{Adelic Fourier transform}
&\longrightarrow
lD\\
&\longrightarrow
\text{diagonal integral formula}\\
&\longrightarrow
\text{translation annihilation}\\
&\longrightarrow
\text{theta-summation identity}\\
&\longrightarrow
\text{positive Haar normalization}.
\end{aligned}
\]

The two branches meet in \`dbl_main\` and \`dblX_k\`.

Finally, \`TPGHolds.tools_holds_k\` installs \`dblX_k\` as the \`dbl\` field of \`Tools_k\`, and \`TPGDatum.datum_k\` consumes that field.

## 13. What this examination establishes

### Established from the pinned Lean source

1. \`TPGHolds.tools_holds_k\` explicitly assigns \`GlobalTheory.ThK.Dbl.dblX_k\` to \`Tools_k.dbl\`.
2. \`ThkBaseDblW.dblX_k\` invokes \`dbl_main\) with the original and reversed paired Weil splitting data.
3. The dimension-two and coordinate-cardinality hypotheses are used by \`rat_equiv\` to construct a rational coordinate equivalence.
4. The doubled construction uses a block-diagonal group embedding.
5. The auxiliary action \(S\) includes a determinant-normalizing character factor.
6. The box-function action identity is proved using doubled coordinate compatibility, Weil splitting, and the functional's injectivity.
7. \`lD\` is constructed by extending a Fourier-evaluation functional from the Schwartz–Bruhat subspace.
8. On Schwartz–Bruhat functions, \`lD\` equals integration over the diagonal slice.
9. \`lD_kill\` proves invariance under the specified opposite-block translation.
10. \`lD_theta\` proves the theta-summation property.
11. \`lD_haar\` obtains a strictly positive scalar from uniqueness of additive Haar measure.
12. \`dblX_k\` combines these results to supply the contract required by \`DblX_k\`.
13. The theorem is installed in \`Tools_k\), which is the package consumed by \`Datum_k\).

### Not established by this record

1. We have not independently audited the construction of the original paired Weil representations.
2. We have not independently verified every hypothesis of the imported doubled-target theorem.
3. We have not fully audited \`doubled_weil_apply_boxFun_eq_boxFun_left\`.
4. We have not independently checked the foundational adelic Fourier-transform and Haar-measure results used by \`ThetaBox.lean\`.
5. We have not audited every analytic or measure-theoretic side condition in the theta-summation proof.
6. We have not established the full Siegel–Weil formula or analytic continuation from this record.
7. We have not established the Riemann Hypothesis by this examination.
8. No biblical correspondence is asserted.

## 14. GUA-W description — limited to the mathematical witness

| Descriptor | What the proof witnesses |
|---|---|
| **Structure** | The doubled package is assembled from two compatible Weil representations and a separately constructed diagonal functional. |
| **Framework** | The proof uses symplectic direct sums, Darboux coordinates, adelic Fourier analysis, Haar measure, and theta summation. |
| **Pattern** | The doubled action controls transformation; the diagonal functional evaluates box functions; the two are joined by explicit compatibility identities. |
| **Constraint** | The extension degree, coordinate dimensions, nondegenerate forms, rational-coordinate hypotheses, standard character, and paired Weil splittings constrain the construction. |
| **Purpose** | The mathematical purpose is to supply the doubled representation and functional package needed by the global coefficient argument. |
| **Manifestation** | The formal package satisfies the required action, annihilation, invariance, theta-summation, and positive-integral identities. |
| **Witness** | The Lean definitions and proof terms witness the construction chain; their adequacy depends on the imported foundational theorems still to be audited. |

These descriptors organize the observed proof. They do not imply that the same mechanism operates in another discipline.

## 15. Four-Question Study Method

### 1. What must AI ask to understand GUA-W?

Where is the interface implemented? Which theorem fills the interface field? What exact hypotheses are passed to the construction? How are the doubled coordinates obtained? How is the functional defined? Which identities prove admissibility, annihilation, invariance, theta summation, and positive normalization?

### 2. What is GUA-W revealing that helps AI understand?

The interface becomes understandable only after its fields are traced to their constructions. Here the doubled representation and the diagonal functional are separate mathematical branches that meet through the box-function identities.

### 3. What am I learning about what I am witnessing?

The functional is not an unexplained scalar device. It is built from adelic Fourier evaluation and becomes a diagonal integral on Schwartz–Bruhat functions. The positive Haar scalar is a measure-normalization fact, not an arbitrary positivity assumption.

### 4. What am I learning about the Witness through what I am witnessing?

The source exposes a boundary between constructed results and imported foundations. We can now identify which theorems are assembled locally and which foundational representation-theoretic results remain to be examined.

## 16. Triple Constraint review

**Biblical compliance:** No biblical interpretation or cross-domain correspondence is proposed.

**Mathematical coherence:** The record follows the implementation of \`Tools_k.dbl\`, the proof of \`dblX_k\`, the construction in \`dbl_main\`, and the functional and Haar results in \`ThetaBox.lean\`. It distinguishes source-level construction from imported theorems on which it depends.

**GUA-W consistency:** GUA-W organizes the observed mathematical structure without imposing a universal mechanism or treating analogy as proof.

**Current status:** The actual doubling package has been traced to its immediate construction. The doubled representation comes from compatible Weil data and a doubled target; the functional comes from adelic Fourier evaluation on the diagonal; the positive scalar comes from Haar-measure normalization. These pieces are assembled into \`DblX_k\` and installed in \`Tools_k\`.

## 17. Next evidence-led question

The next record should inspect the imported representation-theoretic bridge.

**What exactly is assumed and proved by the paired Weil-representation existence theorems, and does the doubled-target construction preserve the required splitting, unitarity, continuity, smoothness, and character data?**

The next audit should trace:

- \`exists_isUWeilPair_cm_k\`;
- \`exists_dbl_target_k\`;
- \`dblS_of_dblT_k\`;
- \`weil_representation_hermitian_pair\`;
- \`weil_representation_pair_continuous\`;
- \`weil_representation_pair_smooth\`;
- \`weil_representation_pair_unitary\`;
- \`weil_representation_pair_equivariant\`;
- \`splitting_character_restricted_eta\`;
- \`doubled_weil_apply_boxFun_eq_boxFun_left\`.

The question is not simply whether these declarations exist. We must inspect their hypotheses, construction dependencies, and the exact compatibility properties they deliver to \`dbl_main\`.

---

## Source register

All source links below are pinned to revision \`54f24d40f22dda515b978dfacfb3164991d30317\`.

1. Assembly of \`Tools_k\`: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGHolds.lean
2. Construction of \`DblX_k\`: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/ThkBaseDblW.lean
3. Paired Weil representation construction: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/WpSPair.lean
4. Doubled construction and box-function identities: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/RatEquiv.lean
5. Functional, diagonal integral, theta summation, and Haar normalization: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/ThetaBox.lean
6. Definition of the doubled package: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/Hypotheses2.lean
7. Doubled target and box-function action: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/WpSDblT.lean
8. Previous doubling-interface record: https://github.com/JimmydaSciencePreacher/The-New-Witness/blob/main/INVESTIGATION-042-RIEMANN-HYPOTHESIS-LEAN-EXAMINATION-07.md

**Record boundary:** This investigation traces the implementation of the doubling package through \`dblX_k\`, \`dbl_main\), and \`lD_haar\`. It does not independently certify the imported paired Weil-representation theorems, the full doubled-target theorem, or the foundational adelic Fourier analysis.
