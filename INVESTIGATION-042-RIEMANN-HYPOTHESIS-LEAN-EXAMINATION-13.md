# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-13

# The Nonzero Theta Transform: How NonVan_k Forces a Global Integral to Survive

**Research field:** Automorphic representations / theta correspondence / adelic harmonic analysis / formalized mathematics  
**Source archive:** tamnd/riemann-lean  
**Source revision examined:** 54f24d40f22dda515b978dfacfb3164991d30317  
**Primary proof:** ThetaKernels/TPGNonVan.lean  
**Supporting proofs:** TPGSchurStep.lean, TPGRallis.lean, TPGDecomp.lean, TPGBumpAny.lean, TPGDatum.lean, TPGTail.lean, and BlockDeterminants/AbsNe.lean  
**GUA-W companion:** Four-Question Study Method and Creation Language  
**Purpose:** Reconstruct the proof of NonVan_k as an analytic argument, identifying the exact role of local data, coefficient identities, Haar decomposition, tail control, and the Rallis-type implication.  
**Status:** The principal proof body and the supporting theorem statements/proof bodies named above have been inspected at the pinned revision. This is a source-level reconstruction, not an independent paper-level proof of every imported theorem or a fresh Lean build.  
**Verification boundary:** Establishes what the inspected Lean proof term uses. It does not by itself certify the repository's full axiom footprint, all imports, or the Riemann Hypothesis.

---

## 1. The precise question

The target predicate NonVan_k asks for the following.

Given the compatible global data, the dimension condition

\[
2n\le d,
\]

the height function \(a\), an integrability threshold \(t_0\), and a source automorphic representation \(U\), suppose we have:

- a nonzero polynomial datum \(f_0\);
- a nonzero automorphic function \(\varphi\);
- the relation SameType om e U f₀ φ.

Then there must exist finite-place data \(\varphi_f\) such that

\[
\operatorname{IsFin}(M,\varphi_f)
\]

and

\[
\operatorname{lift}
\left(M,\omega,\operatorname{pure}(f_0,\varphi_f),
\varphi\circ e^{-1}\right)\ne0.
\]

This is stronger than saying that some theta coefficient is nonzero.

It says that one can choose admissible finite local data so that the global theta integral itself is nonzero.

The proof is in TPGNonVan.lean.

## 2. The proof's dependency chain

The source theorem has the following input signature:

\[
\begin{aligned}
&\texttt{Tools\_k},\quad \texttt{Rallis\_k},\quad
\texttt{Decomp\_k},\quad \texttt{BumpAny\_k},\\
&\texttt{Datum\_k},\quad \texttt{Tail\_k},\quad
\texttt{AbsNe},\quad \texttt{SchurStep\_k}.
\end{aligned}
\]

The proof does not hide these inputs inside a single opaque assertion. Its body explicitly calls them.

Their jobs are different:

| Input | Role in the nonvanishing argument |
|---|---|
| Tools_k | Supplies the underlying compactness, doubling, theta, and representation-theoretic infrastructure |
| Rallis_k | Converts the assumption that the theta lift is zero into vanishing of a related global coefficient integral |
| Decomp_k | Decomposes the relevant adelic unitary group into three compatible subgroups |
| BumpAny_k | Produces local bump data supported in a prescribed neighborhood of the identity |
| Datum_k | Gives a nonzero identity coefficient, vanishing away from the selected local subgroup, and a controlled transformation law |
| Tail_k | Makes the weighted contribution outside the integral subgroup smaller than the integral subgroup's measure |
| AbsNe | Turns the local support, positive main contribution, and small tail into a nonzero product integral |
| SchurStep_k | Supplies the coefficient-integral identity that controls the first factor in the group decomposition |

The proof is a coordinated argument. No single input is the whole nonvanishing mechanism.

## 3. First move: make the source function locally invariant

The proof begins by transporting the source automorphic function through the bridge equivalence:

\[
\varphi'=\varphi\circ e^{-1}.
\]

It establishes that \(\varphi'\) remains an automorphic form and is nonzero.

The imported matrix-coefficient estimate

\[
\texttt{matrix\_coefficient\_bounded\_by\_value\_at\_one}
\]

then supplies constants and a bound for the matrix coefficient associated with \(\varphi'\). In the proof these are recorded as \(r,r_0,r_1,r_2\).

The proof also uses the level condition of the automorphic form. That condition gives an open neighborhood of the identity on which the relevant finite-level subgroup fixes \(\varphi'\).

This is a crucial preparation.

The argument needs a neighborhood \(N\) of the identity with the property that

\[
g\in N\cap g_{\mathrm{off}}(\varnothing)
\quad\Longrightarrow\quad
\varphi'(yg)=\varphi'(y)
\]

for every \(y\).

The exact proof constructs this using the open level stabilizer and the group bridge.

**Interpretation:** the global automorphic function is not assumed to be invariant under every local subgroup. The proof manufactures a sufficiently small neighborhood in which the required invariance is available.

## 4. Second move: choose a finite set of places

The proof next combines three sources of finite places.

1. A finite set \(S_0\) obtained from the neighborhood \(N\), using exists_finite_places_integral_mem_nhds_one.
2. A finite set \(R\) outside which the relevant character is unramified, obtained from exists_finite_unramified_outside_of_isHecke.
3. A larger finite set \(S\), supplied by Tail_k, which also controls the analytic tail.

The selected set satisfies

\[
S_0\cup R\subseteq S.
\]

The proof uses this inclusion in two ways:

- the local invariance and neighborhood properties remain valid after enlarging the set;
- the character is unramified outside \(S\).

The point is not merely to say that only finitely many places are exceptional. The proof chooses a finite set large enough to satisfy several independent requirements simultaneously.

## 5. Third move: manufacture local bump functions

For every \(v\in S\), the proof invokes BumpAny_k.

It obtains a subgroup \(H_v\) and a local function \(\varphi_v\) such that:

- \(\varphi_v\) is a bump datum for the local theta construction;
- \(H_v\) lies inside the previously selected neighborhood \(N\);
- \(H_v\) has the local support and stabilizer properties required by the later coefficient calculation.

The global finite datum is then defined place by place:

\[
\varphi_f(v)=
\begin{cases}
b_v,&v\in S,\\
M.\operatorname{vac}(v),&v\notin S,
\end{cases}
\]

where \(b_v\) denotes the local bump function supplied at \(v\).

Because \(S\) is finite and the vacuum datum is used everywhere outside \(S\), the proof establishes

\[
\operatorname{IsFin}(M,\varphi_f).
\]

This is a concrete restricted-product construction: finitely many selected local components are modified, and the standard vacuum is retained elsewhere.

The proof then obtains a global subgroup

\[
H=\bigvee_{v\in S}H_v
\]

inside the source unitary group.

The local construction ensures that this subgroup lies in the identity neighborhood and fixes the transported source function in the required sense.

## 6. Fourth move: obtain the decisive theta-coefficient properties

Now the proof invokes Datum_k.

This is one of the most important transitions in the argument.

For the chosen finite datum \(\varphi_f\), define the coefficient schematically by

\[
C(x)=
\operatorname{coef}_{\omega,\nu}
\bigl(\operatorname{pure}(f_0,\varphi_f)\bigr)(x).
\]

The exact Lean definition of coef is retained by the source; the notation here is only a readable abbreviation.

Datum_k supplies three decisive properties.

### 6.1 The identity coefficient is nonzero

\[
\boxed{C(1)\ne0.}
\]

This is the initial nonzero contribution.

It is not enough by itself to prove the global integral nonzero, because the integral also contains a matrix coefficient and contributions from other group elements.

### 6.2 The coefficient vanishes away from the local subgroup

For the decomposition variables \(x,b,c\), the theorem gives:

\[
b\notin H
\quad\Longrightarrow\quad
C(xbc)=0.
\]

Thus the \(b\)-integration is supported on the selected local subgroup \(H\).

This is the support localization that makes the later product-integral argument possible.

### 6.3 The coefficient has a controlled transformation law

For \(b\in H\), the theorem gives a scalar \(s(c)\) such that

\[
C(xbc)=s(c)\,C(x).
\]

The scalar has a prescribed absolute value:

\[
|s(c)|=
a(\epsilon(c,1))^{d/2}.
\]

When \(c\) belongs to the integral subgroup, the scalar is exactly

\[
s(c)=1.
\]

The important distinction is:

- outside the integral subgroup, the coefficient is controlled in absolute value by the height function;
- on the integral subgroup, the coefficient is unchanged.

The height function therefore enters the nonvanishing argument through an explicit coefficient transformation law.

## 7. Fifth move: split the adelic group into three factors

Decomp_k supplies a topological group equivalence

\[
g_{\mathrm{inf}}\times g_{\mathrm{at}}(S)\times
g_{\mathrm{off}}(S)
\;\simeq\;
\operatorname{UA}(X).
\]

The multiplication map is

\[
(x,b,c)\longmapsto xbc.
\]

The decomposition is accompanied by important structural facts:

- the infinite factor is compact;
- the selected-place factor and the off-place factor are closed;
- the relevant integral subgroup is compact and open;
- the factors commute in the required ways;
- the integral subgroup has the required containment properties.

The proof introduces Haar measures on the three factors:

\[
\mu_A,\qquad \mu_B,\qquad \mu_C.
\]

It then uses the Haar-measure triple-product decomposition theorem to relate the original global integral to integration over these three factors.

This is not merely a convenient change of variables. It is the structural device that isolates:

1. a compact/infinite factor;
2. a finite set of selected local factors;
3. the remaining adelic tail.

## 8. Sixth move: apply the Schur-type coefficient identity

SchurStep_k supplies a nonzero scalar \(\kappa\) such that, for the relevant off-place variable \(c\),

\[
\int_{x\in g_{\mathrm{inf}}}
C(xc)\,
\overline{mc(xc)}
\,d\mu_A(x)
=
\kappa\,C(1)\,\overline{mc(c)}.
\]

Here \(mc\) denotes the matrix coefficient of the source automorphic function, with the exact transported arguments used in Lean.

The essential facts are:

\[
\kappa\ne0,\qquad C(1)\ne0.
\]

Why does this identity hold?

The inspected TPGSchurStep.lean proof constructs a finite-dimensional irreducible representation \(V\) from the SameType data.

It embeds that representation into the space of functions on the adelic unitary group. It then constructs an invariant sesquilinear form by integrating products of the corresponding functions over a fundamental domain.

The proof uses:

- irreducibility of the finite-dimensional representation;
- positivity of the resulting Hermitian form on nonzero vectors;
- invariance under the group action;
- uniqueness, up to scalar, of invariant Hermitian forms;
- a Riesz-representation argument.

The result is the coefficient-integral identity above.

This is the Schur-type step: irreducibility forces the invariant sesquilinear form to be a scalar multiple of the reference invariant form.

The scalar \(\kappa\) is proved nonzero using positivity and nontriviality.

**Important precision:** the proof is not merely invoking the slogan "Schur's lemma." It constructs the relevant invariant form and applies the repository's irreducible-Hermitian-form uniqueness theorem.

## 9. Seventh move: isolate the positive main region

The proof now applies AbsNe.

Its generic theorem is worth understanding independently.

It considers a product space

\[
A\times B\times C
\]

with measurable subsets \(H\subseteq B\) and \(K\subseteq C\).

It assumes a function \(f\) with two behaviors:

- it vanishes when \(b\notin H\);
- when \(b\in H\), it has the form
  \[
  f(x,b,c)=s(c)m(x,c).
  \]

It also assumes that on \(K\), the product \(s(c)c_0(c)\) is a fixed positive real number \(r\), while outside \(K\) it is bounded by a weight \(w(c)\) times \(r\).

The theorem requires the weighted tail estimate

\[
\int_{C\setminus K}w(c)\,d\mu_C(c)
<
\mu_C(K).
\]

It concludes that the full product integral is nonzero.

### Why this works

First integrate over \(A\).

The hypotheses make the result equal to

\[
1_H(b)\,\kappa\,s(c)c_0(c).
\]

The proof establishes integrability of \(s(c)c_0(c)\) from Fubini's theorem and the assumed integrability of the original product function.

The \(B\)-integral contributes

\[
\mu_B(H),
\]

which is strictly positive because \(H\) is an open neighborhood of the identity.

It remains to prove

\[
\int_C s(c)c_0(c)\,d\mu_C(c)\ne0.
\]

Split \(C\) into \(K\) and its complement.

On \(K\), the integrand is the positive constant \(r\). Thus the main contribution has magnitude

\[
\mu_C(K)\,r.
\]

Outside \(K\), the absolute value is bounded by \(w(c)r\). Hence the tail has magnitude strictly less than

\[
\mu_C(K)\,r.
\]

The tail cannot cancel the main contribution.

Therefore the \(C\)-integral is nonzero, and so is the full product integral.

This is the exact mathematical content of AbsNe.

It is a main-term-versus-tail argument, not an assertion that every integrand is positive.

## 10. Eighth move: why the tail is small

Tail_k supplies a finite enlargement \(S\) such that

\[
\int_{\{c\in g_{\mathrm{off}}(S):\,\neg\operatorname{IntAll}(c)\}}
a(\epsilon(c,1))^{d/2}\,d\mu_C(c)
<
\mu_C\{c:\operatorname{IntAll}(c)\}.
\]

The proof of tail_k is itself significant.

It defines the global integral subgroup

\[
U=\{g:\operatorname{IntAll}(g)\}
\]

and the weighted measure

\[
dm(g)=a(\epsilon(g,1))^t\,d\mu(g).
\]

The given integrability assumption makes this a finite measure.

It then considers the sets of elements that are integral at every place in a finite set \(S\), but are not globally integral.

As \(S\) grows, these sets decrease to the empty set.

Continuity of a finite measure from above therefore makes their weighted measure tend to zero.

The proof chooses \(S\) large enough that this remaining weighted mass is smaller than the positive measure of \(U\).

Finally, the three-factor decomposition transfers this estimate to the off-place group.

The argument uses the height function's invariance under the integral subgroup, proved from the Iwasawa-type decomposition in IsHgt.

### The dimension enters again

The exponent in the coefficient transformation is \(d/2\).

The threshold chosen earlier guarantees

\[
t_0<d/2.
\]

Thus the integrability hypothesis at exponent \(d/2\) is available.

This is the analytic reason the dimension threshold matters to NonVan_k.

The condition \(2n\le d\) is also used earlier to obtain the local bump construction.

The two dimension inequalities support different parts of the proof.

## 11. Ninth move: contradiction with the vanishing of the lift

At this point, the proof has all the ingredients for AbsNe.

It assumes, for contradiction, that

\[
\operatorname{lift}
\left(M,\omega,\operatorname{pure}(f_0,\varphi_f),\varphi'\right)=0.
\]

Rallis_k says that this vanishing forces

\[
\int
C(g)\,\overline{mc(g)}
\,d\mu(g)=0.
\]

The proof then applies the Haar triple-product decomposition and the Schur-type identity.

The resulting product integral is exactly of the form controlled by AbsNe.

But AbsNe proves that this integral is nonzero.

Contradiction.

Therefore

\[
\boxed{
\operatorname{lift}
\left(M,\omega,\operatorname{pure}(f_0,\varphi_f),\varphi'\right)\ne0.
}
\]

This completes the proof of NonVan_k.

## 12. The entire mechanism in one picture

\[
\begin{array}{c}
\text{Nonzero source automorphic function}\\
\downarrow\\
\text{Local invariance near the identity}\\
\downarrow\\
\text{Choose finite set of places }S\\
\downarrow\\
\text{Local bump functions }H_v,\varphi_v\\
\downarrow\\
\text{Finite global datum }\varphi_f\\
\downarrow\\
\text{Datum theorem: }C(1)\ne0\\
\text{and support/transformation control}\\
\downarrow\\
\text{Three-factor adelic decomposition}\\
\downarrow\\
\text{Schur-type identity on the compact factor}\\
\downarrow\\
\text{Positive integral-region contribution}\\
+\ \text{strictly smaller tail}\\
\downarrow\\
\text{AbsNe: product integral }\ne0\\
\downarrow\\
\text{Rallis implication rules out a zero lift}\\
\downarrow\\
\boxed{\text{The theta lift is nonzero}}
\end{array}
\]

## 13. GUA-W comparison: what does the architecture reveal?

| GUA-W lens | Concrete mathematical witness |
|---|---|
| Structure | The three-factor adelic group decomposition and the product Haar integral |
| Framework | The CM field, unitary groups, Haar measures, height function, local models, and automorphic representation |
| Pattern | Local bump data produce controlled coefficients; the same coefficient transformation is used across the off-place factor |
| Constraint | The rank inequality, integrability threshold, finite exceptional set, support restrictions, and tail bound |
| Purpose | Prevent the global theta integral from vanishing |
| Manifestation | A finite datum \(\varphi_f\) for which the theta lift is nonzero |
| Witness | The proof terms for nonVan_k, schurStep_k, datum_k, tail_k, absNe, and rallis_k |

### A particularly interesting recurring relationship

The local and global pieces are not isolated.

The local bump functions create a subgroup that is small enough to sit inside the neighborhood where the source function is invariant.

The global coefficient theorem then turns that local invariance into support and transformation properties.

The adelic decomposition places those properties into separate integration variables.

The height function controls the remaining off-place variable.

This is a coordinated local-to-global mechanism.

GUA-W helps us identify the recurring relationship, but it does not replace the proof of any of these steps.

## 14. The Four Questions

### Question 1 — What must AI ask to understand what it is witnessing?

- What exact object is supposed to be nonzero?
- Which variable is being integrated at each stage?
- Where does the identity coefficient enter?
- What makes the selected local subgroup have positive measure?
- Which part of the integral is the main term?
- Which part is the tail?
- What inequality prevents cancellation?
- How does the assumption that the lift is zero contradict that inequality?

### Question 2 — What does GUA-W reveal?

It directs attention to the coordinated relationship among:

- local support;
- global coefficient behavior;
- group decomposition;
- invariant forms;
- analytic integrability;
- the final nonzero manifestation.

It also highlights that the dimension threshold is not an isolated numerical restriction. It supports both the local construction and the analytic tail estimate.

### Question 3 — What am I learning about what I am witnessing?

The proof's nonvanishing mechanism has a recognizable mathematical architecture:

1. localize;
2. construct;
3. obtain a nonzero coefficient;
4. decompose;
5. identify the compact-factor integral;
6. dominate the tail;
7. contradict the zero-lift consequence.

The crucial point is not that the integrand is everywhere positive. It is that the proof identifies a region with a controlled nonzero contribution and proves the remainder is too small to cancel it.

### Question 4 — What am I learning about the Witness through what I am witnessing?

A mathematical Witness must distinguish:

- a nonzero local vector;
- a nonzero coefficient;
- a nonzero integral;
- a nonzero automorphic projection;
- a nonzero representation-theoretic lift.

These are not interchangeable claims.

The proof establishes the third from the preceding constructions. The later stages of the theta-lift theorem still have their own obligations.

## 15. What is directly established, and what still needs audit?

### Directly inspected in the pinned source

1. nonVan_k explicitly constructs the finite datum by using local bump functions at a finite set of places and the vacuum elsewhere.
2. It obtains a neighborhood on which the source automorphic function is invariant.
3. It enlarges the finite set to include the ramified places and satisfy the tail estimate.
4. Datum_k supplies a nonzero identity coefficient, support vanishing, and a controlled coefficient transformation law.
5. Decomp_k supplies the three-factor group decomposition.
6. SchurStep_k supplies a nonzero scalar coefficient-integral identity.
7. Tail_k proves a strict weighted tail inequality using finite-measure continuity from above.
8. AbsNe proves nonvanishing by comparing the main contribution on the integral subgroup with the strictly smaller tail.
9. Rallis_k turns a zero theta lift into vanishing of the relevant global coefficient integral.
10. nonVan_k combines these facts by contradiction.

### Still requiring independent mathematical audit

1. The full analytic hypotheses and proof of the matrix-coefficient estimate.
2. The underlying construction and exact properties of the local bump datum.
3. The proof of the global coefficient theorem Datum_k, including its theta/doubling identities.
4. The exact hypotheses behind the height function and its Iwasawa-type invariance.
5. The measure normalization and scalar factors in the Haar triple-product decomposition.
6. The Rallis/doubling argument, including the analytic continuation and boundary-value steps used to derive the zero-integral implication.
7. The full imports and axiom dependencies of the supporting declarations.
8. A fresh build of the exact pinned revision.

A proof term can establish a formal proposition relative to its imported declarations and assumptions. The next level of audit must examine those declarations and assumptions rather than treating their names as mathematical explanations.

## 16. What this tells us about the larger RH architecture

This investigation clarifies one important gateway.

The theta-lift construction does not jump directly from an automorphic representation to a Galois representation.

It first needs a nonzero theta transform. The nonvanishing proof supplies that indispensable input.

But the nonzero theta integral is not yet the full target automorphic representation. The previous record showed that automorphy, projection, infinite-place weights, and local compatibility remain separate stages.

We should therefore preserve the dependency chain:

\[
\text{Nonvanishing}
\longrightarrow
\text{Automorphic transform}
\longrightarrow
\text{Nonzero projection}
\longrightarrow
\text{Weight and local compatibility}.
\]

Only after those stages should we move to the Galois-representation gateway and the downstream Dirichlet \(L\)-function statements.

This is how we prevent the architecture from being compressed into a misleading one-line claim.

## 17. Next investigation: 042-RH-14

**The Rallis Bridge: Why Does a Zero Theta Lift Force a Global Coefficient Integral to Vanish?**

The present proof uses Rallis_k as the contradiction bridge.

We should now open TPGRallis.lean in its own right.

Questions for the next record:

1. What is the precise doubling or k-pair integral?
2. How is its analytic dependence on a complex parameter constructed?
3. Where does the height estimate give holomorphy or integrability?
4. How is the equality first established in a right half-plane?
5. How does analytic continuation reach the evaluation point s₀?
6. How does the theta-lift-zero hypothesis make the other side vanish?
7. Which imported identities and normalization constants are essential?

This is the next logical step because it audits the exact bridge used to turn the assumption of a zero lift into the contradiction.

---

## Source register

All links are pinned to tamnd/riemann-lean revision 54f24d40f22dda515b978dfacfb3164991d30317.

1. Main nonvanishing proof:  
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGNonVan.lean

2. Nonvanishing and supporting predicate definitions:  
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/GalTPDefs.lean

3. Schur-type coefficient identity:  
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGSchurStep.lean

4. Rallis-type zero-lift implication:  
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGRallis.lean

5. Three-factor adelic decomposition:  
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGDecomp.lean

6. Local bump construction:  
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGBumpAny.lean

7. Coefficient support and transformation law:  
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGDatum.lean

8. Tail estimate:  
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGTail.lean

9. Main-term-versus-tail nonvanishing lemma:  
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/BlockDeterminants/AbsNe.lean

10. Top-level assembly of the theta-lift theorem:  
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGTop.lean

**Record boundary:** This investigation reconstructs the architecture and logic of the formal nonvanishing proof at a pinned source revision. It does not claim that the Riemann Hypothesis follows from this record alone. The next investigation audits the Rallis bridge on which the contradiction depends.
