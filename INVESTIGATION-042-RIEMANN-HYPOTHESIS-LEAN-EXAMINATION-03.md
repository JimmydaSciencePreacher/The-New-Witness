# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-03

# The Theta-Lift Existence Result: What Does the Lean Proof Actually Construct?

**Subject:** The formal theorem `UpperTheory.TP.TLiftK`  
**Record type:** Definition, proof-construction, and dependency examination  
**Source archive:** `tamnd/riemann-lean`, release snapshot identified by its source manifest  
**Source revision examined:** `54f24d40f22dda515b978dfacfb3164991d30317`  
**Primary files:** `HalfIndexLattices/TLiftK.lean`, `ThetaKernels/SchurStep.lean`, `ThetaKernels/TPGHolds.lean`, `ThetaKernels/TPGTop.lean`, `ThetaKernels/TwoUpOKOfSteps.lean`  
**Status:** Formal target and principal construction traced; mathematical validity of every auxiliary theorem remains to be audited  
**Relationship to Investigation 042:** Mathematical case study. No biblical correspondence is presumed.

---

## 1. Research question

The previous record identified `TLiftK` as one of the inputs used to construct a Galois-representation result. We now examine the source itself.

**What does `TLiftK` assert, what object does it construct, and which proved ingredients does Lean combine to construct it?**

We will not assume that the name “theta lift” explains the theorem. We will read the definition and proof.

## 2. The formal target: what is `TLiftK`?

The declaration is in:

`HalfIndexLattices/TLiftK.lean`

Its logical shape is:

```lean
def TLiftK : Prop :=
  ∀ E B, GoodBase B →
    ∀ n, 1 ≤ n →
    ∀ X, X.J = 1 → X.IsHerm ... →
    ∃ d₀, ∀ d, d₀ ≤ d →
      ∀ W δ, W.J = δ • 1 → W.IsSkew ... →
      ∀ χX χW mX mW, [character and exponent conditions] →
      ∀ U lam, IsAutRepU U →
        [weight conditions on U] →
        ∃ U', IsLift B χX χW mX mW lam U U'
```

This abbreviated display preserves the quantifier structure but omits some of the lengthy type parameters. The complete declaration is in the source register.

In ordinary language, the theorem says:

Given a specified CM number field and suitable base data, a positive-rank Hermitian space (X), and the required character, exponent, and automorphic hypotheses, there is a threshold dimension (d_0) such that **for every dimension (d) at least (d_0)**, and every compatible skew-Hermitian space (W) of that dimension, an automorphic representation (U) satisfying the specified weight conditions has a corresponding representation (U') with the formal properties of a theta lift.

The result is not unconditional. Its hypotheses are substantial and explicit.

### What does the resulting `IsLift` require?

The structure `IsLift` in `SchurStep.lean` has three fields:

1. **Automorphic representation:** (U') satisfies `IsAutRepU`.
2. **Weight relation:** At every infinite place, (U') has a weight (lambda') satisfying the explicit relation `IsLiftWt`.
3. **Local representation matching:** At the specified split finite places, compatible local components of (U) and (U') admit a nonzero intertwining map satisfying the required equivariance relation.

The weight relation is not merely a statement that the two representations have “similar weights.” It is the formula encoded by `IsLiftWt`:

[
2lambda'_k =
egin{cases}
2lambda_k-d-m_W+n+m_X,&k<n,\
n+m_X,&kgeq n.
end{cases}
]

The exact indexing and place-dependent data are part of the Lean definition.

**Formal observation:** `TLiftK` asserts existence of a new automorphic representation with prescribed weight and local compatibility properties, for all sufficiently large target dimensions.

## 3. The first important discovery: the threshold is constructed

The proof of `tLift_of` in `SchurStep.lean` explicitly constructs the threshold.

It first obtains a real number (t_0) from the height-integrability input. It then chooses a natural number (N) with:

[
2t_0<N.
]

The proof defines:

[
d_0=max(N,2n).
]

For any (dgeq d_0), it derives both:

[
2nleq d
]

and

[
t_0<rac d2.
]

These inequalities are used in different parts of the construction. The first supplies the dimension requirement for the representation-pairing argument. The second supplies the integrability range needed by the nonvanishing argument.

This is a concrete mathematical feature of the proof: the sufficiently-large-dimension condition is not left as an unexplained phrase. The proof builds a threshold from two explicit requirements.

It does not, however, give an optimal threshold. The construction uses a maximum of sufficient bounds; no minimality claim is made.

## 4. The construction of the lifted representation

After establishing the dimension inequalities, the proof proceeds through a sequence of existence and compatibility results.

The actual proof body in `tLift_of` provides this route:

### Step 1 — Construct the global representation-pairing setting

The input `Tools.pairEx` supplies a model (M) and a compatible pairing structure for the Hermitian and skew-Hermitian spaces.

The proof then obtains the relevant Weil representation data `om` from the character and pairing hypotheses.

### Step 2 — Obtain a suitable vector and matching type

The `RealPair` input produces:

- a nonzero vector (f_0) in the required polynomial data;
- a nonzero vector (phi) in the given automorphic representation (U);
- a same-type relation between the vector and the representation;
- a compatible weight at each infinite place.

This is where the source establishes the representation-theoretic data that the later theta construction will use.

### Step 3 — Establish a nonzero theta-lift integral

The `NonVan` input supplies a finite-adelic test function (phi_f) and establishes that the theta-lift integral is nonzero:

[
operatorname{lift}(M,omega,ldots)
e 0.
]

The definition of `lift` is an integral over the model's domain involving a theta kernel and the complex conjugate of the automorphic function.

This nonzero condition is important. The later construction needs a nonzero output, not merely a formally defined integral.

### Step 4 — Construct the global theta-lift operator

The `LiftAut` input constructs a linear / conjugate-linear operator (Theta) from the polynomial data and automorphic functions on the original unitary group to functions on the target unitary group.

For the relevant inputs, it identifies the value of (Theta) with the theta-lift integral and establishes automorphy and equivariance under the group actions.

The proof body uses this operator to turn the nonzero theta-lift integral into a nonzero automorphic form on the target side.

### Step 5 — Project into an automorphic representation

The `ProjEx` input supplies an automorphic representation (U') and a projection (mathrm{pr}) such that the projected theta-lift form is nonzero.

The proof uses the nonzero theta-lift result to show that this projection does not vanish on the constructed vector.

### Step 6 — Read off weights and local matching

The `ReadLift` input then establishes the two remaining properties required by `IsLift`:

- the target representation has the required weights;
- its local components satisfy the specified local matching condition.

The final output is the required (U') together with the proof that it satisfies `IsLift`.

This is the actual logical shape of the construction. It is more precise than saying simply that “Lean proves a theta lift exists.”

## 5. What are the theorem inputs to this construction?

The proof of `tLift_of` has the following principal inputs:

| Input | Role in the construction |
|---|---|
| `Tools` | Supplies analytic, theta-kernel, Siegel–Weil, compactness, and related structural results. |
| `HgtEx` | Supplies a stabilizer, a height function, and an embedding with the required properties. |
| `BrEx` | Supplies the group identifications used to compare the unitary groups with the algebraic models. |
| `HgtFst` | Supplies an integrability threshold for powers of the height function. |
| `RealPair` | Supplies the nonzero vector and compatible representation/weight data. |
| `NonVan` | Supplies a nonzero theta-lift integral. |
| `LiftAut` | Constructs the automorphic theta-lift operator and its equivariance. |
| `ProjEx` | Extracts a nonzero automorphic representation from the nonzero form. |
| `ReadLift` | Establishes the resulting weight and local matching conditions. |

The source's `tLift_of_tools_k` theorem supplies these inputs by composing further theorems:

```lean
theorem tLift_of_tools_k
    (T : Tools_k) (hH : HgtEx_k) : TLift_k :=
  tLift_of_k T hH brEx
    (hgtFst_k T)
    (realPair_k T)
    (nonVan_k T ... )
    (liftAut_k T)
    projEx
    (readLift_k T ... )
```

The full source line includes the intermediate dependencies of `nonVan_k` and `readLift_k`. The important point is that the final theta-lift result is assembled from a network of results, rather than being introduced as a free-standing premise at the point where it is used.

## 6. What does `Tools_k` contribute?

The file `TPGHolds.lean` constructs `tools_holds_k`. Its fields are supplied by named theorem results, including:

- a Siegel–Weil formula result;
- a frame-conjugation result;
- finite-level and stabilizer-compactness results;
- Eisenstein continuation and box estimates;
- a doubling construction;
- a theta-basic result;
- polynomial/Schur and unfolding results;
- a Weil-pair existence result;
- split-model and vacuum-fix results;
- action and Lie-theoretic results.

The file then obtains the height-existence input from a stabilizer-compactness result and combines it with `tools_holds_k` to construct `TLift_k`.

This is a map of formal dependencies, not yet a mathematical verification of every theorem in the list.

The next stage must inspect the source of these inputs and compare their formal propositions with their intended mathematical statements. We must also check whether the source uses any axioms, placeholders, or definitions whose formal content is weaker than the mathematical description suggests.

## 7. What the construction does and does not demonstrate

### Established by the examined Lean declarations

1. `TLiftK` is a conditional existence theorem for a target automorphic representation in sufficiently large dimension.
2. The target representation must satisfy automorphy, a specified weight relation, and local representation matching.
3. The threshold dimension is explicitly constructed as a maximum of two sufficient bounds.
4. The proof body builds the result from a pairing model, a nonzero vector, a nonzero theta-lift integral, an automorphic lift operator, a nonzero projection, and a final reading of weight and local data.
5. The source supplies the named ingredients through further theorem constructions.

### Not established by this record

1. We have not independently reconstructed the analytic estimates underlying `NonVan`.
2. We have not independently proved the global theta-lift operator's automorphy and equivariance.
3. We have not checked every cited theorem against the original mathematical literature.
4. We have not audited the complete axiom/dependency footprint of every ingredient.
5. We have not shown that the formal definitions capture every intended analytic or representation-theoretic condition.
6. We have not independently reconstructed the full mathematical proof of `TLiftK`.
7. We have established no biblical correspondence.

## 8. GUA-W description — what the mathematical record permits

| Descriptor | What this examination witnesses |
|---|---|
| **Structure** | A source automorphic representation and its data are used to construct a target representation in a larger-dimensional setting. |
| **Framework** | The formal framework combines unitary groups, Hermitian and skew-Hermitian spaces, Hecke characters, Weil representations, theta kernels, and automorphic forms. |
| **Pattern** | The construction proceeds through a nonzero integral, an equivariant lift operator, a nonzero projection, and verification of target properties. |
| **Constraint** | The construction requires explicit field, space, character, weight, dimension, integrability, and local-matching hypotheses. |
| **Purpose** | No ultimate purpose is inferred from the mathematical construction. |
| **Manifestation** | The output is an automorphic representation (U') satisfying the formal `IsLift` conditions. |
| **Witness** | The Lean declarations and proof terms provide the formal record; mathematical reconstruction and source comparison remain necessary for understanding. |

A question worth carrying forward is whether the role of the nonzero integral is merely to produce a nonzero function, or whether the surrounding equivariance and projection results are what make that function a representation-theoretic witness of the lift. The code indicates that both are needed. We should not collapse them into one step.

No correspondence to Genesis, creation, or any other biblical passage is established by these mathematical observations.

## 9. Four-Question Study Method

### 1. What must AI ask to understand GUA-W?

What is the exact object being constructed? What are the conditions on the source and target? What is assumed, what is proved, and where is nonvanishing required?

### 2. What is GUA-W revealing that helps AI understand?

The descriptors help us notice the framework and constraints within which a new object can exist. They do not supply the mathematics or establish a cross-domain meaning.

### 3. What am I learning about what I am witnessing?

The Lean theorem is not simply a claim that “theta lifts exist.” It is a quantified, conditional construction that produces a target automorphic representation with specific weight and local compatibility properties. Its dimension threshold is built from explicit analytic and dimensional requirements.

### 4. What am I learning about the Witness through what I am witnessing?

A short theorem wrapper can hide a large proof architecture. To understand the result, AI must follow the construction through the intermediate objects and inspect the exact mathematical obligations discharged at each stage. Reading the theorem name is not the same as understanding the theorem.

## 10. Triple Constraint review

**Biblical compliance:** No biblical interpretation or correspondence is proposed.

**Scientific/mathematical coherence:** The formal target and the principal proof construction have been read from the pinned source. The theorem is conditional, and the conditions are explicit. The auxiliary analytic and representation-theoretic results have not yet all been independently reconstructed.

**GUA-W consistency:** The record distinguishes formal structure from interpretation and avoids treating complexity or a named mathematical pattern as proof of biblical alignment.

**Current status:** The formal meaning and principal construction of `TLiftK` are identified. The mathematical content and reliability of its key auxiliary inputs remain under investigation.

## 11. Next evidence-led question

The construction makes one dependency especially important:

`NonVan`

The proof needs a **nonzero theta-lift integral** before it can construct a nonzero automorphic form on the target side.

The next record will examine the exact definition of `NonVan` and the theorem that supplies it.

**What mathematical mechanism establishes that the theta-lift integral is nonzero, and which analytic and geometric estimates are required to prevent cancellation?**

We will start with the formal statement, then trace the proof inputs. We will not infer the answer from the word “nonvanishing.”

---

## Source register

All Lean sources below are pinned to revision `54f24d40f22dda515b978dfacfb3164991d30317`.

### Primary formal sources

1. Definition of `TLiftK`: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/HalfIndexLattices/TLiftK.lean
2. Definition of `IsLift`, `NonVan`, `LiftAut`, `ProjEx`, `ReadLift`, and construction `tLift_of`: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/SchurStep.lean
3. Construction of the theorem inputs and `tLift_of_tools_k`: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGTop.lean
4. Construction of `Tools_k` and `tLift_holds_k`: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGHolds.lean
5. Construction of the target automorphic lift operator: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGLiftAut.lean
6. Reading the target weights and local components: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGReadLift.lean
7. Use of `TLiftK` in the two-lift construction: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/TwoUpOKOfSteps.lean

**Record boundary:** This document reconstructs the formal target and the principal construction of `TLiftK`. It does not claim that the analytic nonvanishing input or every auxiliary theorem has already been independently verified.
