# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-02

# What Is the Nonvanishing Result, and What Does Lean Use to Establish It?

**Subject:** The mathematical input beneath the Riemann Hypothesis theorem  
**Record type:** Formal statement and dependency examination  
**Source archive:** `tamnd/riemann-lean`, release snapshot identified by the source manifest  
**Source revision examined:** `54f24d40f22dda515b978dfacfb3164991d30317`  
**Primary declarations:** `UpperTheory.EveryCharacter`, `UpperTheory.FinalTheorems.everyCharacter`, `UpperTheory.Gal.Int.galoisLocalGlobalStrong_recParameter`  
**Status:** Formal target and immediate construction traced; deeper mathematical inputs remain under examination  
**Relationship to Investigation 042:** Mathematical case study. No biblical correspondence is presumed.

---

## 1. Research question

The previous record established a conditional reduction:

- if the zeta function has no zeros to the right of the critical line,
- then the functional equation reflects that exclusion to the left,
- and every nontrivial zero must lie on the critical line.

The next question is therefore not vague:

**What exact nonvanishing statement supplies the condition required by that reduction, and what does the Lean source use to establish it?**

We will follow the formal declarations and their actual types. We will not treat a declaration name as a mathematical explanation.

## 2. The exact result required

The source defines:

```lean
def UpperTheory.EveryCharacter : Prop :=
  ∀ (N : ℕ) [NeZero N] (χ : DirichletCharacter ℂ N) (s : ℂ),
    1 / 2 < s.re →
    (χ ≠ 1 ∨ s ≠ 1) →
    DirichletCharacter.LFunction χ s ≠ 0
```

In ordinary language:

For every positive modulus (N), every Dirichlet character (chi) modulo (N), and every complex number (s), if

[
operatorname{Re}(s)>rac12
]

and the exceptional combination of the principal character at (s=1) is excluded, then the corresponding Dirichlet (L)-function is nonzero at (s).

This is stronger than the Riemann Hypothesis for the zeta function alone. It is a nonvanishing assertion for the entire family of Dirichlet (L)-functions.

The first record showed why this statement is sufficient for RH: the trivial character modulo 1 connects its (L)-function to (zeta(s)). The present declaration states the wider result from which that special case follows.

**Formal observation:** The theorem is not merely asserting that a finite list of zeros has been checked. It quantifies over all moduli, all Dirichlet characters, and all complex arguments in the stated half-plane.

## 3. How the source constructs `EveryCharacter`

The final assembly appears in `MainConclusion.lean`:

```lean
theorem UpperTheory.FinalTheorems.everyCharacter_of_row
    (h : UpperTheory.GalStar.Row0b
      fun h rc => UpperTheory.Zero.LLC.IsRecT h rc) :
    UpperTheory.EveryCharacter :=
  UpperTheory.LiteratureTheorems.every_character_of_literature_of_vWin
    ⟨h, UpperTheory.Zero.LLC.recTExists, h⟩
    (UpperTheory.One.vwin_of_row h)

theorem UpperTheory.FinalTheorems.everyCharacter :
    UpperTheory.EveryCharacter :=
  UpperTheory.FinalTheorems.everyCharacter_of_row
    UpperTheory.Gal.Int.galoisLocalGlobalStrong_recParameter
```

This tells us that the archive does not move directly from the zeta functional equation to nonvanishing. It constructs the nonvanishing theorem using a larger mathematical development.

The immediate ingredients are:

1. A Galois-representation result called `Row0b`.
2. A result called `VWin`, derived from that Galois-representation result together with a base-change theorem and an automorphic-window construction.
3. A theorem joining theta-integral agreement, local matching, volume bounds, local Langlands data, and the window bound to obtain `EveryCharacter`.

These are formal dependencies visible in the source. Their mathematical adequacy must be investigated at the level of the definitions and proof terms.

## 4. What does `Row0b` actually say?

The source defines `Row0b` as a quantified existence statement. In simplified structural form, it says:

For the specified CM number fields, algebraic closures, primes, embeddings, dimensions, cuspidal automorphic representations, and compatible algebraic Hecke characters, there exists a Galois representation

[
r:G_Elongrightarrow GL_a(overline{mathbb Q}_ell)
]

together with weight data satisfying a collection of conditions.

The source's structure `PropsB` records, among other things:

- continuity of the representation;
- semisimplicity;
- local conditions away from the chosen prime;
- compatibility of weights with the infinitesimal character;
- a conjugation relation for the weight data;
- crystalline, de Rham, and related local conditions in the specified settings.

This is not a claim that every arbitrary representation has these properties. The theorem's hypotheses specify the automorphic and arithmetic setting in which the representation is asserted to exist.

The source also contains a conversion from a less restrictive structure `Props` to `PropsB`, named `Props.big`. That conversion is explicit in the Lean source.

**What we can say now:** `Row0b` is a substantial Galois-representation existence statement with local and global compatibility conditions.

**What we cannot say yet:** We have not reconstructed the mathematics proving the existence statement. The type alone does not explain why it is true.

## 5. Where does the source obtain `Row0b`?

The source path is:

```lean
theorem galoisLocalGlobalStrong_recParameter :
    UpperTheory.GalStar.Row0b recT :=
  galoisRepresentations_of_thetaLift UpperTheory.TP.K.tLiftK
```

The next declaration says:

```lean
theorem galoisRepresentations_of_thetaLift
    (up : UpperTheory.TP.TLiftK) :
    UpperTheory.GalStar.Row0b recT :=
  galoisLocalGlobalStrong_of_geometry_lift
    UpperTheory.Gal.Int.Geo.geoOne_holds up
```

And the development then constructs the strong form from a local-global result:

```lean
theorem galoisLocalGlobalStrong_of_geometry_lift
    (geo : UpperTheory.Gal.Int.Geo.GeoOne)
    (up : UpperTheory.TP.TLiftK) :
    UpperTheory.GalStar.Row0b recT :=
  UpperTheory.GalStar.Row0.row0b recT
    (galoisLocalGlobal_of_geometry_lift geo up)
```

Two inputs are therefore visible at this stage:

- `GeoOne`, a geometric realization statement;
- `TLiftK`, a theta-lift existence statement.

The geometric result is constructed from a formal holomorphic Lefschetz formula, which the source obtains from a finite étale fixed-point correspondence. That is a further mathematical chain; this record does not yet assess it.

## 6. What does `TLiftK` state?

The definition in `TLiftK.lean` is long, but its broad logical shape can be read.

For a CM number field and specified base data satisfying a good-reduction-type condition, it considers:

- a Hermitian space of dimension (n);
- a sufficiently large dimension (d);
- a skew-Hermitian space of dimension (d);
- compatible Hecke characters and exponent data;
- a unitary automorphic representation (U) with specified weights.

It then asserts the existence of another unitary representation (U') satisfying a theta-lift relation:

[
exists U'quad operatorname{IsLift}(B,chi_X,chi_W,m_X,m_W,lambda,U,U').
]

This is a conditional existence statement. Its hypotheses matter. It does not say that every unitary representation has a lift without conditions.

The definition alone is not the proof of `TLiftK`. The theorem that supplies the object `UpperTheory.TP.K.tLiftK` must be traced next, and its construction must be translated into mathematical language.

## 7. The other major input: `VWin`

The source obtains the window result through:

```lean
theorem UpperTheory.One.vwin_of_row
    (h : UpperTheory.GalStar.Row0b
      fun h rc => UpperTheory.Zero.LLC.IsRecT h rc) :
    UpperTheory.Top.VWin :=
  UpperTheory.One.Join.automorphic_window_of_inputs
    (UpperTheory.LiteratureTheorems.OpenImageCondition.mk h)
    UpperTheory.BaseChangeIdentities.baseChangeN h
```

The definition of `VWin` is in `ExistsPageN.lean`. It is not an informal label for any convenient interval estimate.

Its formal shape quantifies over a character (psi), small positive parameters (arepsilon), and a sequence of exponents satisfying a prescribed size condition. It then asserts the existence of constants and, for sufficiently large starting points, intervals with endpoints (Y) and (Y^2) on which a specified bound `VAt` holds.

The bound `VAt` is expressed through `VVle`. The latter quantifies over number fields and Galois-cohomological data and places a bound on quantities involving `shaLen`, including a logarithmically weighted sum over primes.

The independent mathematical reading guide describes this input as a window bound for Tate–Shafarevich-type groups. That is a useful guide to the intended mathematical setting, but we will retain the actual Lean definitions as our primary source.

**Important distinction:** `VWin` is not itself the Dirichlet (L)-function nonvanishing conclusion. It is an input used by the theorem that produces that conclusion.

## 8. The joining theorem

The source declaration that turns the listed ingredients into `EveryCharacter` is:

```lean
theorem every_character_of_theta_integrals_local_matching
    (P : UnitaryGroupThirdPlaceHypotheses)
    (F : ThetaLocalInputs)
    (hA : ThetaIntegralsAgree)
    (hM : LocalMatching)
    (hX : CovolumeBoundOfX)
    (hL : RecTExists)
    (hV : VWin) :
    UpperTheory.EveryCharacter := by
  ...
```

The actual proof body invokes:

- a Green-regular-character input;
- the `VWin` bound;
- a nonempty-hypotheses construction on the definite side;
- a bound associated with the linked local data.

The call is not a one-line appeal to the Riemann Hypothesis. It is a formal assembly of specific intermediate results.

The next audit must inspect the definitions of these hypotheses and the theorem that combines them. We must establish whether the mathematical content of the inputs matches the role assigned to them in the proof.

## 9. A crucial distinction about names such as “literature”

The file `EveryCharacterOfLiteratureOfVWin.lean` contains a structure named `OpenLiteratureStatements` and a series of theorems that build larger collections of results from it.

The top-level proof supplies this structure using the Galois-representation result and local Langlands existence data. The code then constructs many named theorem bundles from those fields and other proved declarations.

Therefore, a declaration name containing `of_literature` or `published_results` is not, by itself, evidence that the proof simply assumes an external published theorem as an axiom.

We must inspect the field type and the proof body. We must also compare the formal statement with the actual published mathematical result it is meant to represent. A theorem with a familiar name can still be incorrectly stated, too weak, too strong, or disconnected from the intended source. Formal checking verifies the Lean proposition and its derivation; source correspondence is a separate audit.

This is exactly where the source-dependency and shared-assumption checks from Investigations 039–041 become important.

## 10. Independent mathematical exposition

An independent step-by-step reading guide to the archive describes the broader mathematical route as follows:

1. Reduce RH to nonvanishing of Dirichlet (L)-functions to the right of the critical line.
2. Reduce that nonvanishing to a one-sided bound on a weighted prime sum over a sequence of intervals.
3. Express prime counts through Frobenius classes and characters of finite groups.
4. Use a theta-lift chain to create a multiplicity-like divisibility effect.
5. Compare the resulting arithmetic lower bound with a geometric/period upper bound.
6. Control additional divisibility through bounds on Tate–Shafarevich-type groups.

The guide identifies three central inputs in the Lean development: Green's classification of cuspidal characters of finite general linear groups, `VWin`, and a collection of compatible theta-chain data.

This gives us a valuable independent mathematical roadmap. It does not replace the source examination. We must match each explanatory step to the actual Lean declarations used by the final theorem.

The guide also says its own exposition is still a work in progress and that some central inputs are stated and mapped rather than fully proved in the paper. We should not present the guide as a completed independent proof.

## 11. What is established, and what remains open?

### Established from the examined source

1. `UpperTheory.EveryCharacter` is a universal nonvanishing statement for Dirichlet (L)-functions in (operatorname{Re}(s)>1/2), with the principal-character pole exception handled explicitly.
2. The Riemann Hypothesis follows from this statement by taking the trivial character modulo 1 and using the zeta functional equation.
3. The source constructs `EveryCharacter` through a chain involving Galois representations, theta lifts, an automorphic window bound, theta-integral agreement, local matching, and further arithmetic/geometric inputs.
4. `Row0b` is a quantified Galois-representation existence statement with specified local and global properties.
5. `TLiftK` is a conditional theta-lift existence statement.
6. `VWin` is a quantitative window condition involving the formal `VVle` and `shaLen` definitions.
7. The proof path is therefore much broader than the final zeta functional-equation reduction.

### Not established by this record

1. We have not reconstructed the proof of `TLiftK`.
2. We have not independently established the mathematical meaning and correctness of every component of `Row0b`.
3. We have not reconstructed the `VWin` bound from its arithmetic inputs.
4. We have not audited every named published result against its original mathematical source.
5. We have not completed an independent derivation of the central prime-sum estimate.
6. We have established no biblical correspondence.

## 12. GUA-W description — bounded to the evidence

| Descriptor | What the current record witnesses |
|---|---|
| **Structure** | A universal nonvanishing theorem is assembled from several layers of number theory, representation theory, geometry, and arithmetic. |
| **Framework** | The formal framework includes Dirichlet characters and (L)-functions, Galois representations, automorphic representations, theta lifts, and arithmetic bounds. |
| **Pattern** | Several distinct mathematical inputs are joined to obtain one nonvanishing conclusion. The exact role of each input still requires reconstruction. |
| **Constraint** | The nonvanishing theorem has explicit hypotheses and an explicit exceptional case. The auxiliary window and lift statements also have quantified conditions. |
| **Purpose** | No claim about ultimate purpose is established. |
| **Manifestation** | The result appears as the Lean proposition `UpperTheory.EveryCharacter`. |
| **Witness** | The source declarations and their types are inspectable; a human-readable mathematical account is being built alongside them. |

This record does not establish that the mathematical structures correspond to a biblical passage. The descriptors help organize what we are actually examining.

## 13. Four-Question Study Method

### 1. What must AI ask to understand GUA-W?

What does the theorem quantify over? Which inputs are assumptions, which are proved internally, and which are built from other theorems? What mathematical statement does each dependency express?

### 2. What is GUA-W revealing that helps AI understand?

The framework keeps us from treating the final theorem as an isolated statement. We must examine the relationships among its inputs and the constraints that govern each one.

### 3. What am I learning about what I am witnessing?

The nonvanishing theorem is universal over Dirichlet characters. Its construction uses a substantial architecture of automorphic, Galois, theta-lift, geometric, and arithmetic results. The proof's mathematical burden is distributed across that architecture.

### 4. What am I learning about the Witness through what I am witnessing?

AI can read the declaration names and produce a plausible explanation quickly. That is not enough. The actual mathematical content is in the formal types and proof dependencies. A trustworthy explanation must survive comparison with the source and with the mathematics the source is intended to formalize.

## 14. Triple Constraint review

**Biblical compliance:** No biblical passage is being interpreted or connected to the mathematical result in this record. No biblical conclusion is proposed.

**Scientific/mathematical coherence:** The exact formal target and its immediate construction have been read from the pinned Lean source. The deeper mathematical inputs have not yet been independently reconstructed. The external reading guide supplies a useful, but still developing, mathematical explanation.

**GUA-W consistency:** The record distinguishes the theorem statement, its dependencies, the interpretation of those dependencies, and unresolved mathematical questions. It does not treat complexity, the presence of many named results, or formal acceptance as proof of a cross-domain correspondence.

**Current status:** The nonvanishing target and its immediate dependency architecture are identified. The proof of the auxiliary inputs remains under examination.

## 15. Next evidence-led question

We now have two candidate paths into the central proof:

- `TLiftK`: the conditional theta-lift existence theorem that feeds the Galois-representation construction;
- `VWin`: the arithmetic window bound used in the nonvanishing theorem.

The independent mathematical roadmap identifies the theta-lift chain and the Tate–Shafarevich-type bound as central parts of the argument.

**The next record will examine the first actual theorem that constructs `TLiftK`, beginning with its exact type and proof body.**

We will ask:

**What mathematical conditions make the theta lift exist, and what does the Lean proof actually establish under those conditions?**

We will not infer the answer from the name “theta lift.” We will read the construction.

---

## Source register

### Primary Lean sources

1. `EveryCharacter` definition: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/EveryCharacter.lean
2. Final assembly: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/MainConclusion.lean
3. Galois-representation conditions `Row0b`: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/TypeConditions/WeightsConjBis.lean
4. Theta-lift existence statement `TLiftK`: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/HalfIndexLattices/TLiftK.lean
5. Galois representation from theta lift: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/IntegralStructures/GaloisRepresentationsOfThetaLift.lean
6. Geometric realization input: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/IntegralStructures/GeometricFlagBases/WeightOneGeometricRealization.lean
7. `VWin`, `VAt`, `VVle`, and `shaLen`: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/ExistsPageN.lean
8. Window construction from Galois data: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/VwinOfRow.lean
9. The theorem joining theta-integral agreement and local matching: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/ThirdPlaceSeries/SiegelEisensteinSecondTermHypotheses.lean
10. The source-level dependency map: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/docs/STRUCTURE.md

### Independent mathematical exposition

11. *Reading the Lean Proof of the Riemann Hypothesis*, November 2026: https://rh-lean-roadmap.github.io/rh-lean-roadmap/docs/reading-guide-en.pdf
12. Michael Rubinstein's page collecting the original and shortened proof expositions and verification records: https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/

**Record boundary:** This record identifies the universal nonvanishing target and maps its immediate construction. It does not claim to have reconstructed the theta-lift theorem, the window estimate, or the entire proof of the Riemann Hypothesis.
