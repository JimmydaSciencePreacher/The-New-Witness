# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-14

# The Rallis Bridge: From a Vanishing Theta Lift to a Vanishing Global Coefficient Integral

**Research field:** Theta correspondence / doubling integrals / holomorphic parameter families / automorphic representations / formalized mathematics  
**Source archive:** tamnd/riemann-lean  
**Source revision examined:** 54f24d40f22dda515b978dfacfb3164991d30317  
**Primary proof:** \`ThetaKernels/TPGRallis.lean\`  
**Supporting sources:** \`ThetaKernels/GalTPDefs.lean\`, \`ThetaKernels/ThkBaseKPair.lean\`, \`WeilBound/ThetaLifts/LatticeBasics/ContinuousFlat.lean\`, \`WeilBound/ThetaLifts/LatticeBasics/FarRight.lean\`, and \`GroundTheory/AutomorphicForms/GL2/InnerProductParamHolo.lean\`  
**GUA-W companion:** Four-Question Study Method and Creation Language  
**Purpose:** Reconstruct the precise analytic bridge used by \`Rallis_k\): the coefficient integral, its integrability, the holomorphic \(k\)-pair family, the right-half-plane unfolding identity, continuation to the distinguished parameter, and the zero-lift norm identity.  
**Status:** The main theorem body and the cited supporting source bodies were inspected at the pinned revision. This is a source-level reconstruction, not a fresh Lean build or an independent verification of every imported analytic theorem.  
**Verification boundary:** This record explains the formal implication stated by \`Rallis_k\). It does not establish the full theta-lift theorem, the downstream Galois-representation result, or the Riemann Hypothesis.

---

## 1. The exact proposition being proved

The definition of \`Rallis_k\` in \`GalTPDefs.lean\` is precise.

Under the hypotheses of the paired theta-representation setup, positive ranks \(1\le n\), \(1\le d\), a compact stabilizer subgroup \(K\), a height function \(a\), an embedding \(e\), and an integrability condition

\[
\forall t\ge t_0,\qquad
\int a(e(1,g))^t\,d\mu(g)<\infty,
\]

with

\[
t_0<d/2,
\]

the theorem asserts two conclusions for every admissible polynomial datum \(\Phi\) and automorphic function \(\varphi\):

1. The global coefficient pairing is integrable:
   \[
   g\longmapsto
   \operatorname{coef}(\omega,\nu,\Phi)(g)\,
   \overline{\operatorname{mc}(M,\varphi)(g)}
   \in L^1(G).
   \]

2. If the theta lift vanishes, then that pairing has zero integral:
   \[
   \operatorname{lift}(M,\omega,\Phi,\varphi)=0
   \quad\Longrightarrow\quad
   \int
   \operatorname{coef}(\omega,\nu,\Phi)(g)
   \overline{\operatorname{mc}(M,\varphi)(g)}
   \,d\mu(g)=0.
   \]

This is the exact role of the Rallis bridge in the preceding nonvanishing proof.

It is important not to overstate it. \`Rallis_k\` does not itself prove the theta lift is nonzero. It supplies the implication that allows the nonvanishing proof to argue by contradiction.

## 2. The proof has two analytic families

The key construction is a comparison between two functions of a complex parameter \(s\).

### Family A: the doubling or \(k\)-pair integral

The source defines

\[
\operatorname{kpair}(\chi,e,\mu,D,\widehat E_s,\varphi)
=
\int_{D\times D}
\widehat E_s(e(y_1,y_2))\,
\det^{-1}\chi(y_2)\,
\varphi(y_2)\overline{\varphi(y_1)}
\,d\mu_D(y_1)d\mu_D(y_2).
\]

Here:

- \(D\) is a fundamental domain for the rational unitary subgroup;
- \(\widehat E_s\) is the parameter-dependent kernel supplied by the doubling construction;
- \(\det^{-1}\chi\) is the character factor;
- \(\varphi(y_2)\overline{\varphi(y_1)}\) is the automorphic matrix-pairing factor.

This is a global integral over two copies of a fundamental domain.

### Family B: a height-weighted coefficient integral

The second family is

\[
I(s)=
\int_G
a(e(1,g))^{s-s_0}\,
\operatorname{coef}(\omega,\nu,\Phi)(g)\,
\overline{\operatorname{mc}(M,\varphi)(g)}
\,d\mu(g).
\]

The exponent is a complex power. The positive real height function \(a\) makes this well-defined using the complex power on positive reals.

The proof constructs the analytic comparison

\[
\operatorname{kpair}(s)
=
c\left(c'\,I(s)\right)
\]

in a sufficiently far-right half-plane.

The constants \(c\) and \(c'\) arise from measure normalization and the doubling identity. The proof establishes both are nonzero.

The distinguished parameter is

\[
\boxed{s_0=\frac{d-n}{2}.}
\]

At this point the height exponent \(s-s_0\) is zero, so

\[
I(s_0)=
\int_G
\operatorname{coef}(\omega,\nu,\Phi)(g)\,
\overline{\operatorname{mc}(M,\varphi)(g)}
\,d\mu(g).
\]

This is the desired coefficient integral.

## 3. Why the coefficient integral converges

The proof does not simply assume convergence at the distinguished point. It proves it.

The central estimate is

\[
\left\|
\operatorname{coef}(\omega,\nu,\Phi)(g)
\right\|
\le
C_1\,a(e(g,1))^{d/2}.
\]

The source obtains this from:

- the doubling section's transformation law;
- a compactness bound on the relevant stabilizer;
- the height function's Iwasawa-type transformation property;
- the character factor's norm behavior.

The automorphic matrix coefficient is bounded:

\[
\left|\operatorname{mc}(M,\varphi)(g)\right|\le C_2.
\]

The boundedness and conjugation properties are established in the helper theorem \`coef_facts_pk\` inside \`TPGRallis.lean\`, using the finite-measure fundamental domain and invariance under the rational subgroup.

Consequently,

\[
\left|
\operatorname{coef}(\omega,\nu,\Phi)(g)
\overline{\operatorname{mc}(M,\varphi)(g)}
\right|
\le
C\,a(e(g,1))^{d/2}.
\]

The hypothesis gives integrability of all height powers with exponent at least \(t_0\). Since

\[
t_0<d/2,
\]

the exponent \(d/2\) is in the integrable range.

Therefore the coefficient pairing is integrable.

This is the first conclusion of \`Rallis_k\`.

## 4. The Mellin-type family is holomorphic

The proof then needs more than convergence at \(s_0\). It needs holomorphic dependence on \(s\).

The helper theorem \`cpow_integral_pk\` constructs this.

Its abstract input is a positive measurable function \(A\), a measurable coefficient \(b\), a growth bound

\[
|b(x)|\le C A(x)^q,
\]

and integrability of sufficiently large real powers of \(A\).

It proves that

\[
s\longmapsto
\int A(x)^{s-s_0}b(x)\,d\mu(x)
\]

is differentiable on the half-plane where

\[
t_0<\operatorname{Re}(s)-\operatorname{Re}(s_0)+q.
\]

In the Rallis proof, the choices are:

\[
A(g)=a(e(1,g)),
\qquad
q=d/2,
\]

and

\[
b(g)=
\operatorname{coef}(\omega,\nu,\Phi)(g)
\overline{\operatorname{mc}(M,\varphi)(g)}.
\]

The growth estimate from the preceding section supplies the required bound.

Thus the Mellin-type family \(I(s)\) is holomorphic on the corresponding right half-plane.

### What the helper theorem actually does

It proves:

1. measurability of the complex-power integrand;
2. an integrable dominating bound on a neighborhood of each parameter;
3. differentiability of the integral by differentiation under the integral sign.

This is a genuine analytic step. The formal proof is not treating the parameter-dependent integral as automatically holomorphic.

## 5. The doubling family is also holomorphic

The second family is handled by \`kpair_cont_k\` in \`ThkBaseKPair.lean\`.

Its hypotheses include:

- the good base and hermitian/skew space conditions;
- a compact stabilizer;
- a height function and its continuity and positivity;
- the Hecke character;
- an embedding into the doubling group;
- the parameter-dependent Eisenstein section \`Ê\`;
- a fundamental domain;
- integrability of the required height powers.

The theorem proves that

\[
s\longmapsto
\operatorname{kpair}(\chi,e,\mu,D,\widehat E_s,\varphi)
\]

is differentiable on the open parameter domain \(U\), for every rapidly decreasing automorphic function \(\varphi\).

The proof uses the analytic properties of the section \`Ê\`, compactness bounds, and differentiation under the integral sign.

It also establishes a far-right unfolding identity:

\[
\operatorname{kpair}(s)
=
\int_G
\operatorname{flat}(a,f,s_0,s)(e(1,g))
\det^{-1}\chi(g)\,
\operatorname{pet}(\varphi(\,\cdot\,g),\varphi)
\,d\mu(g).
\]

The helper \`An.far_right\` is used to exchange the fundamental-domain integral and the group integral after proving boundedness and integrability.

The unfolding theorem \`unfold0_k\` supplies the actual identity behind this equality.

## 6. The coefficient identity in the right half-plane

The main theorem constructs a function \(f\) from the doubling section and the theta kernel:

\[
f(x)=\ell\bigl(\omega_2(x,\operatorname{boxFun}(\Phi,\Phi^\ast))\bigr).
\]

The exact definitions are those of the source; this notation only exposes the role of the objects.

The doubling theorem gives a nonzero real scalar \(c'\) and an identity relating \(f\) to the theta coefficient:

\[
f(e(1,g))\det^{-1}\chi_W(g)
=
c'\,\operatorname{coef}(\omega,\nu,\Phi)(g^{-1}).
\]

The proof also establishes the relation between the matrix coefficient and the period pairing:

\[
\operatorname{pet}(\varphi(\,\cdot\,g),\varphi)
=
\overline{\operatorname{mc}(M,\varphi)(g)}
\]

with the inverse and conjugation conventions handled by the source's matrix-coefficient identity.

Substituting these identities into the unfolded \(k\)-pair integral gives, for all \(s\) sufficiently far to the right,

\[
\boxed{
\operatorname{kpair}(s)=c\,c'\,I(s).
}
\]

This is the crucial comparison formula.

The two families are initially shown to agree only in a right half-plane, where the unfolding and integral manipulations are justified.

## 7. Why the identity reaches the distinguished parameter

The desired point \(s_0\) need not lie in the initial far-right half-plane.

This is where holomorphic continuation enters.

The source uses the helper \`zero_of_half_pk\`.

Its logic is the identity theorem for holomorphic functions:

- two functions are holomorphic on a common open connected domain;
- they agree on a nonempty right half-plane portion;
- therefore they agree throughout the connected domain.

The proof applies this to

\[
F(s)=
\operatorname{kpair}(s)-c\,c'I(s).
\]

The \(k\)-pair family is holomorphic by \`kpair_cont_k\`.

The coefficient family is holomorphic by \`cpow_integral_pk\`.

The far-right unfolding identity proves \(F(s)=0\) in the initial half-plane.

The helper then yields

\[
F(s_0)=0.
\]

Thus

\[
\boxed{
\operatorname{kpair}(s_0)=
c\,c'I(s_0).
}
\]

This is analytic continuation of an identity between two integral families.

**Important distinction:** the proof is not, at this step, analytically continuing the Riemann zeta function or a Dirichlet \(L\)-function. It is continuing the equality between a doubling \(k\)-pair integral and a height-weighted global coefficient integral.

## 8. What a zero theta lift does to the \(k\)-pair integral

Now comes the decisive geometric/inner-product step.

The proof uses \`An.at_value\` from \`FarRight.lean\`.

That theorem is a general identity for bounded continuous kernels on finite-measure spaces. It rewrites a double integral as an integral of squared absolute values.

In the Rallis proof, the theta kernel is

\[
\theta(g,h)=\Theta(\omega,\Phi;g,h),
\]

and the other function is the automorphic form \(\varphi\).

The theorem identifies the double integral with

\[
\int
\left|
\int_D
\varphi(h)\,
\overline{\theta(g,h)}
\,d\mu(h)
\right|^2
d\rho(g),
\]

up to the exact conjugation convention encoded by the source.

The inner integral is the theta lift evaluated at \(g\).

Suppose

\[
\operatorname{lift}(M,\omega,\Phi,\varphi)=0.
\]

By the definition of the lift, every value of that function is zero. Therefore the inner integral vanishes for every \(g\).

Its squared absolute value is zero, so the outer integral is zero.

The source also has an explicit formula for the \(k\)-pair value at \(s_0\):

\[
\operatorname{kpair}(s_0)
=
\left(\mathbf{1}_{n<d}+2\mathbf{1}_{n\ge d}\right)
\cdot \mu(D)^{-1}
\cdot
\text{(the double theta-kernel integral)}.
\]

More simply, the factor is \(1\) if \(n<d\), and \(2\) otherwise.

The zero-lift hypothesis makes the double theta-kernel integral zero. Hence

\[
\boxed{\operatorname{kpair}(s_0)=0.}
\]

The central insight is that the doubling integral at the distinguished parameter becomes a norm-square expression for the theta lift.

A zero lift forces that norm-square to vanish.

## 9. The final algebraic step

From holomorphic continuation,

\[
\operatorname{kpair}(s_0)=c\,c'I(s_0).
\]

From the zero-lift norm identity,

\[
\operatorname{kpair}(s_0)=0.
\]

Therefore

\[
c\,c'I(s_0)=0.
\]

The proof has already established

\[
c\ne0,\qquad c'\ne0.
\]

So

\[
I(s_0)=0.
\]

But \(I(s_0)\) is exactly

\[
\int_G
\operatorname{coef}(\omega,\nu,\Phi)(g)\,
\overline{\operatorname{mc}(M,\varphi)(g)}
\,d\mu(g).
\]

This proves the second conclusion of \`Rallis_k\`.

The proof has now supplied the exact contradiction bridge used by \`NonVan_k\`.

## 10. The complete Rallis mechanism

\[
\begin{array}{c}
\text{Height-growth bound on the coefficient}\\
\downarrow\\
\text{Integrability at exponent }d/2\\
\downarrow\\
\text{Holomorphic Mellin-type coefficient family }I(s)\\
\parallel\\
\text{Holomorphic doubling }k\text{-pair family}\\
\downarrow\\
\text{Unfolding identity in a far-right half-plane}\\
\downarrow\\
\text{Identity theorem on the connected parameter domain}\\
\downarrow\\
\operatorname{kpair}(s_0)=c\,c'I(s_0)\\
\downarrow\\
\text{At }s_0,\ k\text{-pair is a theta norm-square}\\
\downarrow\\
\text{Zero theta lift implies } \operatorname{kpair}(s_0)=0\\
\downarrow\\
c,c'\ne0\\
\downarrow\\
\boxed{I(s_0)=0}
\end{array}
\]

## 11. GUA-W comparison

| GUA-W lens | Mathematical witness in the Rallis bridge |
|---|---|
| Structure | Two parameter-dependent global integrals and the identity relating them |
| Framework | The doubling group, automorphic quotient, Haar measures, height function, and theta kernel |
| Pattern | Unfolding gives equality in a convergence region; holomorphy propagates that equality |
| Constraint | Height growth, integrability threshold, connected parameter domain, and nonzero normalization constants |
| Purpose | Convert vanishing of the theta lift into vanishing of the global coefficient pairing |
| Manifestation | The zero-integral implication in \`Rallis_k\` |
| Witness | The Lean proof terms in \`rallis_k\`, \`kpair_cont_k\`, \`cpow_integral_pk\`, \`zero_of_half_pk\`, and \`An.at_value\` |

### The pattern worth noticing

The proof has a two-stage architecture:

1. **Analytic comparison:** construct two holomorphic families and prove they agree where the integrals can be unfolded.
2. **Geometric evaluation:** evaluate the doubling family at a distinguished point where it becomes a norm-square of the theta lift.

The first stage transports an identity across the parameter domain. The second stage gives the identity its representation-theoretic meaning.

This is a more precise GUA-W observation than simply saying "local and global structures cooperate."

GUA-W is a descriptive lens here. The mathematical force comes from the analytic estimates, unfolding theorem, identity theorem, and norm identity.

## 12. The Four Questions

### Question 1 — What must AI ask to understand what it is witnessing?

- What is the exact global coefficient pairing?
- What growth estimate makes it integrable?
- What are the two holomorphic parameter families?
- On which domain is each family holomorphic?
- Where is their equality first proved?
- Which theorem transports that equality to \(s_0\)?
- What does the doubling integral become at \(s_0\)?
- Why does a zero theta lift force that value to vanish?
- Which constants must be shown nonzero before cancellation is legitimate?

### Question 2 — What does GUA-W reveal?

It identifies a recurring architecture of mathematical proof:

- construct two objects independently;
- establish a relation in a domain where the analytic operations are justified;
- use a structural theorem to extend the relation;
- evaluate at a point where one object has a more transparent interpretation.

This pattern appears well beyond theta correspondence. It is a useful way to organize proofs involving integral transforms and analytic continuation.

### Question 3 — What am I learning about what I am witnessing?

The Rallis bridge is not a single identity. It is a chain of distinct obligations:

1. coefficient growth;
2. absolute integrability;
3. holomorphic dependence;
4. unfolding;
5. identity continuation;
6. norm-square evaluation;
7. cancellation of nonzero constants.

If any link is missing, the final zero-integral implication is not justified.

### Question 4 — What am I learning about the Witness through what I am witnessing?

A mathematical Witness must distinguish:

- an equality established in a convergence region;
- an equality extended by holomorphic identity;
- an equality at a distinguished parameter;
- a vanishing statement derived from a zero norm;
- a final vanishing statement after cancelling nonzero constants.

These are different logical steps. The proof succeeds because it connects them explicitly.

## 13. What is directly established, and what remains to audit?

### Directly inspected in the pinned source

1. \`Rallis_k\` asks for integrability of the global coefficient pairing and its vanishing under a zero-lift hypothesis.
2. The coefficient has a height-growth bound with exponent \(d/2\).
3. The matrix coefficient is bounded.
4. \`cpow_integral_pk\` establishes integrability and holomorphy of the height-weighted coefficient family.
5. \`kpair_cont_k\` establishes holomorphy of the doubling family and a far-right unfolding formula.
6. The source proves the far-right equality between the two families using the doubling section identity and the unfolding theorem.
7. \`zero_of_half_pk\` extends the equality to \(s_0=(d-n)/2\).
8. \`An.at_value\` rewrites the double theta-kernel integral as a norm-square integral.
9. The zero-lift hypothesis makes that norm-square zero.
10. The constants \(c\) and \(c'\) are proved nonzero and are cancelled to obtain the coefficient-integral vanishing.

### Still requiring independent mathematical audit

1. The full definition and hypotheses of \`IsEisCont\` and its analytic continuation domain.
2. The construction of the doubling section \`Ê\`, including its parameter dependence and normalization.
3. The proof of \`unfold0_k\`, including all quotient and Haar-measure transformations.
4. The precise derivation of the doubling identity connecting the section to the theta coefficient.
5. The measure normalization that produces \(c\), \(c'\), and the factor \(1\) or \(2\) at \(s_0\).
6. The exact conventions for complex conjugation, inverse group elements, and the matrix coefficient.
7. The complete imported theorem and axiom dependencies.
8. A fresh Lean build at the pinned revision.

The source-level reconstruction is strong enough to explain the proof architecture. It is not a substitute for auditing the imported analytic theorems and their assumptions.

## 14. What this changes in our map of the theta-lift architecture

The previous investigation treated \`Rallis_k\` as a black-box contradiction bridge.

We can now replace that box with a detailed dependency graph:

\[
\begin{aligned}
&\text{Height estimate}\\
&\quad\downarrow\\
&\text{Coefficient integrability and holomorphy}\\
&\quad\downarrow\\
&\text{Doubling-family holomorphy}\\
&\quad\downarrow\\
&\text{Far-right unfolding identity}\\
&\quad\downarrow\\
&\text{Holomorphic continuation to }s_0\\
&\quad\downarrow\\
&\text{Theta norm-square at }s_0\\
&\quad\downarrow\\
&\text{Zero lift }\Rightarrow\text{ zero coefficient integral}.
\end{aligned}
\]

Now the two central halves of \`NonVan_k\` are much clearer:

- \`Rallis_k\` says a zero lift forces the global coefficient integral to vanish.
- \`AbsNe\` and the local-to-global construction say the chosen data make that same integral nonzero.

The contradiction is therefore structurally transparent:

\[
0=
\int_G C(g)\overline{mc(g)}\,d\mu(g)
\quad\text{and}\quad
\int_G C(g)\overline{mc(g)}\,d\mu(g)\ne0.
\]

That is the precise logical collision.

## 15. Next investigation: 042-RH-15

**The Doubling Identity Under the Microscope: Where Does the Theta Coefficient Come From?**

The next task is to open the remaining analytic black box inside the Rallis proof.

We should examine:

1. \`unfold0_k\`: the actual unfolding from the quotient/fundamental-domain expression to the group integral;
2. \`T.dbl\`: the doubling section and its relation to the theta representation;
3. \`T.boxSec\`: the section identity used to identify the coefficient;
4. \`T.swFull\`: the full-space or full-section construction;
5. the origin of the constants \(c\) and \(c'\);
6. the precise role of the Hecke character and determinant factor;
7. whether the proof uses an established classical doubling identity or proves a repository-specific version from lower-level constructions.

This is the next burden because holomorphic continuation only transports an identity. We must understand where the original identity comes from.

---

## Source register

All links are pinned to \`tamnd/riemann-lean\` revision \`54f24d40f22dda515b978dfacfb3164991d30317\`.

1. Main Rallis proof:  
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGRallis.lean

2. Definitions of \`Rallis_k\` and \`NonVan_k\`:  
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/GalTPDefs.lean

3. Holomorphic \(k\)-pair family and far-right unfolding:  
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/ThkBaseKPair.lean

4. \(k\)-pair definition and height transformation bounds:  
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/ContinuousFlat.lean

5. Mellin-family holomorphy and zero-extension helper:  
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGRallis.lean

6. Double-integral norm-square identity:  
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/ThetaLifts/LatticeBasics/FarRight.lean

7. Differentiation under the integral sign:  
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/GroundTheory/AutomorphicForms/GL2/InnerProductParamHolo.lean

**Record boundary:** This record reconstructs the Rallis implication from its inspected Lean proof. It does not assert that this implication alone proves the nonvanishing theorem, the Galois-representation construction, or the Riemann Hypothesis. The next record audits the doubling and unfolding identity on which this bridge rests.
