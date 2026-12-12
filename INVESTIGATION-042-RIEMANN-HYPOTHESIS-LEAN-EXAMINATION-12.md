# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-12

# What Is the Lift Itself? Unpacking IsLift, the Theta Integral, and the Dimension Threshold

**Research field:** Formalized mathematics / automorphic representations / theta correspondence / local representation theory  
**Source archive:** tamnd/riemann-lean  
**Source revision examined:** 54f24d40f22dda515b978dfacfb3164991d30317  
**GUA-W companion:** GUA-W-Language-of-Creation, especially the Four-Question Study Method and Creation Language  
**Purpose:** Inspect the actual predicate returned by TLiftK, the integral called lift, and the proof assembly that produces the dimension threshold.  
**Status:** The definitions of lift, IsLift, TLift_k, and the constructor tLift_of_k have been read directly. The individual proofs of all major input packages have not yet been independently audited.  
**Verification boundary:** This is a source-level mathematical examination, not a certification of the complete repository build, axiom footprint, or RH.

---

## 1. The correction that changes the investigation

The name IsLift can tempt us to imagine that the Lean theorem merely constructs a new automorphic representation and calls it a lift.

That is not what the definition says.

At the pinned source revision, UpperTheory.TP.IsLift is a three-part structure:

1. aut: the target submodule is an automorphic representation;
2. wt: it has specified infinite-place weights related to the source weights and character exponents;
3. loc: its local components are connected to the source local components by a nonzero intertwining map with a prescribed character twist.

This is the actual output contract.

The lift is therefore not just a function, not just a nonzero theta integral, and not just an abstract representation on a larger group. The predicate requires a target automorphic representation with weight and local compatibility data.

That is the first central result of this record.

## 2. The groups and representation spaces

The source definition uses two unitary adelic groups:

- GlobalTheory.UnitaryBC.UA E n, the source group;
- GlobalTheory.UnitaryBC.UA E d, the target group.

The source datum is a complex submodule

\[
U\subseteq \{\,\varphi:
\operatorname{UA}(E,n)\to\mathbb C\,\},
\]

and the target is a complex submodule

\[
U'\subseteq \{\,\psi:
\operatorname{UA}(E,d)\to\mathbb C\,\}.
\]

The source theorem assumes IsAutRepU U. The output structure requires IsAutRepU U'.

The ambient groups are not interchangeable. The construction begins with automorphic data on the rank-n unitary group and produces data on the rank-d unitary group.

The source file also introduces topological group equivalences e and e' between these unitary groups and unitary groups attached to the Hermitian and skew-Hermitian spaces X and W. The IsBr hypotheses record compatibility of these identifications with rational, infinite, finite, and local subgroups, as well as the relevant embeddings.

This matters because the theta integral is written using the geometric groups attached to X and W, while the theorem's input and output submodules are written using UA E n and UA E d.

The bridge data makes those descriptions compatible.

## 3. The actual theta-lift expression

In ThetaParseval/SchurStep.lean, the source defines:

    def lift (M : Model σ X W) (om : Rep σ X W)
        (Φ : Fn F n d) (φ : UA σ X.J → ℂ)
        (h : UA σ W.J) : ℂ :=
      ∫ g in M.dom,
        theta om Φ g h * star (φ g) ∂M.μ

In mathematical notation:

\[
\operatorname{lift}(M,\omega,\Phi,\varphi)(h)
=
\int_{g\in M.\mathrm{dom}}
\theta_{\omega}(\Phi,g,h)\,
\overline{\varphi(g)}\,d\mu(g).
\]

Here:

- M is the model containing the integration domain and measure;
- ω is the representation datum used in the theta kernel;
- Φ is the input function in the relevant Schwartz-type function space;
- φ is a source automorphic function;
- h is a target-group variable;
- θω(Φ,g,h) is the theta expression.

This is the concrete analytic operation that sits beneath the name "lift."

The formula is an integral pairing of a theta kernel with the complex conjugate of a source automorphic function.

### What this formula does not establish by itself

The existence of the displayed integral does not prove that it is nonzero.

It does not prove that the resulting function is automorphic.

It does not prove that it lies in a desired irreducible representation.

It does not prove the local compatibility statement.

Those are separate proof obligations. The architecture separates them instead of treating the integral formula as if it automatically supplied every desired property.

## 4. The exact IsLift contract

The source definition is:

    structure IsLift {n d : ℕ}
        (B : Base ...)
        (χX χW : Chr ...)
        (mX mW : InfinitePlace ... → ℤ)
        (lam : InfinitePlace ... → DomWeight n)
        (U : Submodule ℂ (...UA E n → ℂ))
        (U' : Submodule ℂ (...UA E d → ℂ)) : Prop where
      aut : IsAutRepU U'
      wt : ∀ w, ∃ lam' : DomWeight d,
        HasWeightAt U' (B.emb w).1 lam' ∧
        IsLiftWt (lam w) (mX w) (mW w) lam'
      loc : ∀ v t τ τ',
        CompAt U (splitPrime t) τ →
        CompAt U' (splitPrime t) τ' →
        LocPair t χX χW τ τ'

Let us examine the three fields individually.

### 4.1 aut: the target really is automorphic

The target submodule U' must satisfy:

\[
\operatorname{IsAutRepU}(U').
\]

This is a substantive requirement. The theta integral is not allowed to remain merely an arbitrary complex-valued function on the target group.

The output must be a submodule with the repository's automorphic-representation predicate.

### 4.2 wt: the target has a controlled weight

For every infinite place w, there must exist a target weight λ' such that:

\[
\operatorname{HasWeightAt}(U',w,\lambda')
\]

and

\[
\operatorname{IsLiftWt}
(\lambda(w),m_X(w),m_W(w),\lambda').
\]

The source defines IsLiftWt by the coordinate formula:

\[
2\lambda'.w(k)
=
\begin{cases}
2\lambda.w(k)-d-m_W+n+m_X,
& k<n,\\
n+m_X,
& k\ge n,
\end{cases}
\]

where the displayed expression is interpreted at the given infinite place, with the source's exact indexing and coercions.

More precisely, the Lean definition is:

    ∀ k : Fin d,
      2 * lam'.w k =
        (if h : (k : ℕ) < n then
          2 * lam.w ⟨k, h⟩ - d - mW
        else 0) + n + mX

This is a particularly revealing feature.

The first n coordinates of the target weight are related to the original source weight. The additional coordinates, those with index at least n, are governed by the new dimension and the source-character exponent.

The target weight is not arbitrary. It is constrained by an explicit coordinate relation.

We should be careful not to attach a representation-theoretic interpretation to every coordinate beyond what the definitions and surrounding theorems justify. But the formula itself is unambiguous.

### 4.3 loc: the local representations are linked

The third field requires:

\[
\operatorname{LocPair}(t,\chi_X,\chi_W,\tau,\tau').
\]

The source definition of LocPair asserts the existence of a nonzero semilinear map

\[
\beta:
\mathcal S(\operatorname{Mat}_{n\times d}(F_v))
\times V_\tau
\longrightarrow V_{\tau'}
\]

with an equivariance identity.

In the exact Lean structure, β is a map from the relevant Schwartz space to semilinear maps between the representation spaces. It must be nonzero and satisfy the prescribed relation for the source and target group actions, with the character twist involving χX and χW.

This is not merely equality of local parameters written informally. It is a specific nonzero intertwining construction.

The local field is obtained from a place v of the maximal real subfield and an embedding t of E into its completion. The source and target local irreducible smooth representations are τ and τ'.

The CompAt hypotheses connect those local representations to the source and target automorphic submodules.

Thus the local field statement is conditional on the local components actually being present in the two global representations.

This is the local compatibility bridge required by IsLift.

## 5. The role of the characters and exponents

The construction carries two Hecke characters:

- χX, associated with the source-side Hermitian datum;
- χW, associated with the target-side skew-Hermitian datum.

It also carries two infinite-place integer-valued exponent functions:

\[
m_X(w),\qquad m_W(w).
\]

The hypotheses require the characters to satisfy the stated Hecke conditions, the ResEtaPow conditions at ranks n and d, and the HasExp conditions for the exponents.

These are not decorative parameters.

They enter the weight formula and the local intertwining relation.

The local pairing includes the character twist in the action identity. The infinite-place weight formula includes mX and mW.

Consequently, the global and local parts of the lift are constrained by the same character data.

That is one of the recurring structural features worth tracking in the GUA-W comparison: a datum introduced among the inputs reappears in multiple output conditions.

## 6. Why the dimension threshold appears

The definition of TLift_k begins with fixed source data:

- a CM field E;
- a base B;
- a positive source rank n;
- a Hermitian space X with the specified identity condition.

It then asserts the existence of a natural number d₀ such that the lift construction works for every target dimension d satisfying:

\[
d_0\le d.
\]

The theorem does not claim the construction for every d.

The proof of tLift_of_k reveals the exact threshold selected by this formal argument.

It first obtains a real integrability threshold t₀ from HgtFst_k:

\[
t\ge t_0
\quad\Longrightarrow\quad
a(\epsilon(g,1))^t
\text{ is integrable with respect to the specified Haar measure.}
\]

It then chooses a natural number N satisfying:

\[
N>2t_0.
\]

Finally it defines:

\[
\boxed{d_0=\max(N,2n).}
\]

Therefore every d≥d₀ satisfies both:

\[
2n\le d
\]

and

\[
t_0<\frac d2.
\]

These are exactly the two inequalities needed later:

- 2*n ≤ d is used by the nonvanishing theorem;
- t₀ < d/2 is used with the integrability estimate in that theorem.

This is a key architectural discovery.

The dimension threshold is not an unexplained constant inserted into the theorem. The proof constructs it to satisfy two distinct downstream constraints: a rank inequality and an analytic integrability inequality.

The threshold is a bridge between the analytic estimate and the representation-theoretic construction.

## 7. Reconstructing the constructor tLift_of_k

The theorem in GalTPDefs.lean is the central assembly point.

It assumes the following major inputs:

1. HgtEx;
2. BrEx;
3. HgtFst_k;
4. RealPair_k;
5. NonVan_k;
6. LiftAut_k;
7. ProjEx;
8. ReadLift_k.

The Tools_k package itself contains a further list of theta, doubling, compactness, splitting, vacuum-fixing, action, and Lie-theoretic inputs.

The constructor proceeds in the following order.

### Stage A — Obtain height and integrability control

HgtEx supplies the relevant stabilizer, height function, and embedding data.

HgtFst_k then supplies a threshold t₀ beyond which the relevant powers are integrable.

### Stage B — Choose the target dimension threshold

The proof chooses N>2t₀ and sets:

\[
d_0=\max(N,2n).
\]

It derives the two inequalities required by the next stages.

### Stage C — Build the global model and representation datum

Tools_k.pairEx supplies the model M and a homomorphism from which the representation datum ω is obtained using the two Hecke characters and their hypotheses.

This is the point where the abstract compatible input data becomes the specific model used in the theta integral.

### Stage D — Identify the unitary groups

BrEx supplies the equivalences e and e' and their bridge properties.

These identify the unitary groups attached to X and W with the groups used by the automorphic submodules.

### Stage E — Choose a nonzero source vector and compatible finite data

RealPair_k supplies:

- a nonzero polynomial datum f₀;
- a nonzero source function φ∈U;
- a SameType relation between them;
- the infinite-place branching and weight information.

This is not yet the target lift. It is carefully prepared input for the theta construction.

### Stage F — Prove the theta integral is nonzero

NonVan_k supplies a finite datum φf for which:

\[
\operatorname{lift}
\bigl(M,\omega,\operatorname{pure}(f_0,\varphi_f),
\varphi\circ e^{-1}\bigr)
\ne0.
\]

This is the nonvanishing step examined in the earlier investigation.

The finite datum is required to satisfy IsFin.

### Stage G — Construct an automorphic theta-transform operator

LiftAut_k supplies an operator Θ whose value on the polynomial datum and source automorphic form is the theta integral, transported to the target group.

It also proves that the resulting function is automorphic and satisfies the required equivariance under the source and target group actions.

### Stage H — Project to a target automorphic representation

ProjEx supplies a target automorphic-representation submodule U' and an equivariant linear projection pr.

The projection is required not to annihilate the constructed theta transform.

This nonzero projection condition is essential. It prevents the argument from constructing a nonzero automorphic form and then projecting it to zero.

### Stage I — Read off weights and local compatibility

ReadLift_k uses the nonzero projected theta transform to establish:

- the target infinite-place weight conditions;
- the local LocPair conditions.

Together with the automorphy of U', these are precisely the three fields required by IsLift.

The proof then returns:

\[
\exists U',\quad \operatorname{IsLift}(\cdots,U,U').
\]

This reconstruction shows how the individual analytic, algebraic, automorphic, and local components are assembled.

## 8. The architecture in one diagram

\[
\begin{array}{c}
\text{Compatible source data }(E,B,n,X,U,\lambda)\\
\downarrow\\
\text{Height and integrability threshold }t_0\\
\downarrow\\
d_0=\max(N,2n),\quad N>2t_0\\
\downarrow\\
\text{Model }M\text{ and representation datum }\omega\\
\downarrow\\
\text{Nonzero source data }(f_0,\varphi,\varphi_f)\\
\downarrow\\
\text{Nonzero theta integral}\\
\downarrow\\
\text{Automorphic theta transform }\Theta\\
\downarrow\\
\text{Nonzero equivariant projection into }U'\\
\downarrow\\
\boxed{
\begin{array}{c}
\text{Aut}(U')\\
+\ \text{weight compatibility}\\
+\ \text{local intertwining compatibility}
\end{array}}
\end{array}
\]

The output box corresponds directly to the three constructors aut, wt, and loc in the Lean structure IsLift.

## 9. The GUA-W comparison: structure, constraint, manifestation, witness

Now apply the GUA-W vocabulary without replacing the mathematics.

| GUA-W lens | What it directs us to inspect | What the Lean source shows |
|---|---|---|
| Structure | What components are joined? | Source and target automorphic submodules, the theta kernel, the integral, and the local representation maps |
| Framework | What supports the construction? | CM field, Hermitian/skew-Hermitian spaces, unitary groups, base datum, model, and Haar measure |
| Pattern | What relationship recurs? | The source-to-target passage appears in the integral, automorphic equivariance, weight relation, and local intertwining |
| Constraint | What limits admissible cases? | Hecke-character hypotheses, weight inequalities, d₀, integrability, and local compatibility assumptions |
| Purpose | What role does each stage play in the proof? | Nonvanishing supplies a nonzero form; projection places it in an automorphic representation; ReadLift extracts weights and local data |
| Manifestation | What is actually produced? | A target submodule U' satisfying all three IsLift fields |
| Witness | What records and checks the result? | The definition, proof term, imports, build, kernel check, and independent mathematical audit |

The most useful GUA-W observation here is that the same source-to-target relationship appears in several different mathematical forms:

- as an integral transform;
- as an automorphic equivariance identity;
- as a weight transformation;
- as a local intertwining map.

These are not four names for one theorem. They are four distinct requirements coordinated by the IsLift contract.

GUA-W helps us notice the recurring relationship. The Lean definitions tell us exactly what each occurrence means.

## 10. The Four Questions applied to this construction

### Question 1 — What must AI ask to understand what it is witnessing?

AI must ask:

- What are the source and target spaces?
- What is the actual operation?
- What is assumed before the operation?
- What does the output predicate require?
- Which theorem supplies each output field?
- Which conditions are local, which are global, and which are infinite-place conditions?
- What is not asserted?

This prevents the word "lift" from hiding the actual theorem.

### Question 2 — What is GUA-W revealing that helps AI understand?

GUA-W directs attention to the relationships between:

- the source representation;
- the target representation;
- the data used to construct the transform;
- the conditions that constrain the transform;
- the outputs that must be manifested;
- the evidence that verifies those outputs.

It also makes us look for recurring structure without assuming identical mechanisms.

### Question 3 — What am I learning about what I am witnessing?

The theta lift is an integral construction whose desired target is constrained in three separate ways:

1. automorphy;
2. infinite-place weight compatibility;
3. local representation compatibility.

The nonzero integral is necessary to the construction, but it is not the whole lift theorem.

The threshold d₀ coordinates two independent inequalities: d≥2n and d/2>t₀.

### Question 4 — What am I learning about the Witness through what I am witnessing?

The source teaches us not to confuse a named object with its complete mathematical specification.

A responsible Witness does not say "the lift exists" and stop. It reports what the lift must satisfy, how it is built, where nonvanishing enters, and what remains unverified.

That is the standard we should apply to every major declaration in the RH architecture.

## 11. Important distinction: the theorem's output is not automatically an irreducible target representation

The IsLift structure requires U' to satisfy IsAutRepU.

The later projection theorem constructs a submodule and an equivariant projection. The source does not make the IsLift structure itself say that U' is irreducible.

We must not silently strengthen the conclusion.

If a later theorem needs irreducibility or a particular constituent, that requirement must be located in the relevant downstream definition and proved there.

This is a useful example of why reading the exact predicate matters.

## 12. What has now been established from the source

### Directly inspected

1. lift is defined as an integral of the theta expression against the conjugate of the source function.
2. IsLift has exactly three fields: aut, wt, and loc.
3. aut requires the target submodule to be an automorphic representation.
4. wt requires a target weight at every infinite place satisfying the explicit IsLiftWt formula.
5. loc requires a nonzero local intertwining map satisfying the character-twisted equivariance relation.
6. TLift_k quantifies over all target dimensions above a threshold.
7. tLift_of_k chooses the threshold d₀=max(N,2n), with N>2t₀.
8. The proof uses 2n≤d for NonVan_k and t₀<d/2 for its integrability hypothesis.
9. The constructor assembles model data, bridge equivalences, a nonzero theta integral, an automorphic transform, a nonzero projection, and the weight/local conclusions.
10. The final output is exactly an object satisfying the three-field IsLift predicate.

### Still requiring deeper proof audit

1. The proof of NonVan_k and its matrix-coefficient, bump-function, Haar-integration, and Schur-type infrastructure.
2. The proof of LiftAut_k, including the theta-transform automorphy and equivariance.
3. The proof of ProjEx, including the exact role of the projection.
4. The proof of ReadLift_k, including the extraction of weights and local LocPair.
5. The mathematical content of RealPair_k and SameType.
6. The precise global-to-local passage that turns the local pairing into the Row0b compatibility later used by the Galois gateway.
7. The full Lean build and axiom audit at the pinned revision.

The source-level architecture is clearer, but the individual theorem proofs still need to be examined.

## 13. The next investigation

**042-RH-13 — The Nonzero Theta Transform: How NonVan_k Uses the Integral to Force a Nonzero Output.**

We should now return to the most delicate analytic stage in the constructor.

The exact target is:

\[
\exists \varphi_f,\quad
\operatorname{IsFin}(M,\varphi_f)
\quad\land\quad
\operatorname{lift}
\bigl(M,\omega,\operatorname{pure}(f_0,\varphi_f),
\varphi\circ e^{-1}\bigr)\ne0.
\]

We will trace the proof dependencies:

- SameType;
- SchurStep_k;
- Datum_k;
- Tail_k;
- AbsNe;
- the matrix-coefficient estimates;
- the local bump functions;
- the Haar integrations.

The central question:

**How does the proof prevent cancellation in the global theta integral and establish that at least one admissible finite datum produces a nonzero lift?**

This is where the analytic mechanism must be explained in full.

---

## Source register

All tamnd/riemann-lean links below are pinned to revision 54f24d40f22dda515b978dfacfb3164991d30317.

1. IsLift, lift, IsLiftWt, LocPair, NonVan, LiftAut, ProjEx, ReadLift, and tLift_of:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/SchurStep.lean

2. TLift_k, the input packages, and the threshold constructor tLift_of_k:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/GalTPDefs.lean

3. TLiftK proposition:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/HalfIndexLattices/TLiftK.lean

4. tLift_holds_k wrapper:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGHolds.lean

5. CompAt, LocPair, and local Satake compatibility consumer:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/SatakeLifts/CompUnit.lean

**Record boundary:** This record explains the formal output contract and the visible assembly of the theta-lift existence theorem. It does not independently prove the analytic estimates or certify the full RH argument. The next record returns to the nonvanishing mechanism.
