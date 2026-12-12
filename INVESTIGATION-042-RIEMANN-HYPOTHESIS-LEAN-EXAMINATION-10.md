# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-10

# The Architecture of the Riemann Hypothesis Formalization: From the Final Zero Statement to the Global Automorphic Engine

**Research field:** Formalized mathematics / analytic number theory / automorphic forms  
**Source archive:** tamnd/riemann-lean  
**Source revision examined:** 54f24d40f22dda515b978dfacfb3164991d30317  
**Purpose:** Establish a global map of the proof architecture before continuing theorem-by-theorem audits.  
**Status:** Top-level dependency route reconstructed from source and repository documentation. Deep implementation audits remain in progress.  
**Important boundary:** This record maps a claimed formal proof. It does not certify the mathematical claim or the completed Lean build.

---

## 1. Why the investigation must change scale

The first nine supplemental records examined important local mechanisms: nonvanishing, local bump functions, doubling, the diagonal functional, paired Weil representations, and theta-transform transport.

Those investigations are useful, but they can leave us with a collection of disconnected mechanisms.

That is not our objective.

We need to understand the entire architecture:

- What exactly is the final theorem?
- What intermediate statement is sufficient to prove it?
- What theorem produces that intermediate statement?
- What arithmetic, representation-theoretic, geometric, and analytic constructions feed that theorem?
- Which dependencies are proved in this release?
- Which are imported from Mathlib?
- Which are represented by named theorem interfaces whose proof bodies still need examination?
- What has actually been built and checked?

The architecture must be reconstructed from the final theorem downward and from the deepest mathematical dependencies upward. We must then reconcile the two maps.

## 2. The final theorem is a short endpoint, not a short proof

At the pinned source revision, lean/src/Main.lean contains:

    theorem riemannHypothesis : RiemannHypothesis := rhOfAll

The file also exposes four companion results:

1. riemannZeta_eq_zero_re;
2. LFunction_ne_zero_of_half_lt_re;
3. LFunction_eq_zero_re;
4. LFunction_eq_zero_re_of_isPrimitive.

The Riemann Hypothesis itself is Mathlib's RiemannHypothesis definition. The companion Dirichlet L-function statements are defined in Statements.lean.

The endpoint is therefore simple at the top level. The work is hidden in the term rhOfAll.

The proof route documented in docs/STRUCTURE.md is:

    Main → rhOfAll → allChi → UpperTheory.EveryCharacter.

The critical intermediate theorem is not initially the RH statement. It is universal nonvanishing for Dirichlet L-functions in the right half-plane.

## 3. The central intermediate proposition: EveryCharacter

The definition in Development/AutomorphicArithmetic/CharacterBoxes/EveryCharacter.lean is:

    UpperTheory.EveryCharacter

It states:

    For every modulus N, Dirichlet character χ modulo N, and complex s,
    if 1/2 < Re(s) and (χ ≠ 1 or s ≠ 1), then L(s,χ) ≠ 0.

The exception is the trivial character at s = 1, where the Dirichlet L-function has its familiar pole rather than a nonzero finite value.

This proposition is the bridge between the large arithmetic/automorphic construction and the classical Riemann Hypothesis.

Take the trivial Dirichlet character modulo one. Its L-function is the Riemann zeta function. The universal statement therefore gives zeta nonvanishing to the right of the critical line, excluding the pole at one.

The functional equation of the completed zeta function reflects zeros across the line Re(s) = 1/2. The remaining analytic argument handles the gamma factor and the trivial zeros.

The source implements this passage in Formalism/GammaFactorNonvanishing/CritLine.lean and RhOfRight.lean.

Thus the architecture has a clear division:

- The difficult global theorem supplies EveryCharacter.
- The final RH reduction uses the trivial character and the zeta functional equation.

This distinction should remain visible in every later investigation.

## 4. The top-level theorem chain

The source gives the following chain.

### Stage A — Main theorem assembly

Main.lean imports Statements and Supplements.Kernels.MainTheoremsAll.

It defines the final theorem by assigning the already constructed term rhOfAll.

### Stage B — Universal L-function nonvanishing

Supplements/Kernels/MainTheorems.lean defines:

- allChi := UpperTheory.FinalTheorems.everyCharacter;
- rhOfAll := Formalism.VW.rh_of_every allChi.

It also derives the companion critical-line results.

### Stage C — Every character from a global row theorem

Development/AutomorphicArithmetic/CharacterBoxes/MainConclusion.lean defines:

UpperTheory.FinalTheorems.everyCharacter.

It obtains this from:

UpperTheory.FinalTheorems.everyCharacter_of_row

applied to:

UpperTheory.Gal.Int.galoisLocalGlobalStrong_recParameter.

The latter is not a small analytic lemma. Its source in Foundations/GaloisRepresentations/IntegralStructures/RowSrc.lean obtains the row result from:

galoisRepresentations_of_thetaLift UpperTheory.TP.K.tLiftK.

This exposes the central architectural role of the theta-lift theorem.

### Stage D — The literature/VWin bridge

everyCharacter_of_row combines:

1. a row/Galois representation input;
2. a recT existence result;
3. the VWin condition obtained from the row input.

It passes these into:

UpperTheory.LiteratureTheorems.every_character_of_literature_of_vWin.

The theorem in EveryCharacterOfLiteratureOfVWin.lean joins a large collection of arithmetic, geometric, representation-theoretic, and theta-integral results.

This is the principal junction where the local-to-global arithmetic and automorphic constructions meet the universal L-function conclusion.

## 5. The architecture as a dependency map

The following is the current high-level map. Arrows mean “is used to construct or derive,” not necessarily a direct import edge.

    Riemann Hypothesis
            |
            v
         rhOfAll
            |
            v
       EveryCharacter
            |
            v
    everyCharacter_of_row
            |
            +-------------------------------+
            |                               |
            v                               v
    Galois/reciprocity row input           VWin
            |                               |
            v                               v
    Galois representations              arithmetic/automorphic
    from theta lift                     window and threshold data
            |                               |
            +---------------+---------------+
                            |
                            v
         every_character_of_literature_of_vWin
                            |
                            v
            theta integrals / local matching
                            |
                            v
         global automorphic and arithmetic inputs
                            |
                            v
           theta-lift existence and nonvanishing
                            |
                            v
          automorphy / projection / local weights
                            |
                            v
             Galois representation conclusions
                            |
                            v
                  EveryCharacter

This diagram is a research map, not a substitute for the exact Lean dependency graph. The middle portion contains many branches and intermediate theorem families. We must replace each broad box with its actual theorem-level dependencies as we inspect it.

## 6. The mathematical layers that must be understood

The source organization and the top-level theorem chain point to several interacting layers.

### Layer 1 — Classical analytic number theory

This layer includes:

- the Riemann zeta function;
- Dirichlet L-functions;
- completed L-functions and gamma factors;
- Euler products and nonvanishing in a right half-plane;
- functional equations;
- reflection of zeros;
- the critical strip and critical line.

Its role is to translate universal L-function nonvanishing into the Riemann Hypothesis and companion zero-location statements.

### Layer 2 — Arithmetic input and character families

The proof treats all Dirichlet characters, not just the trivial character.

The character-box and arithmetic-window files build the uniform statement needed for every conductor and character. The primitive/imprimitive reduction is explicit: the imprimitive L-function is related to the primitive one by finitely many Euler factors, and the source proves those factors do not vanish in the relevant right half-plane.

This layer must be audited for the exact uniformity in conductor, character, and complex parameter.

### Layer 3 — Galois representations and reciprocity

The top-level row input is produced by a theta-lift route to Galois representations.

The named theorem galoisLocalGlobalStrong_recParameter is therefore a major gateway. It is not enough to see that it returns a structure called Row0b; we must inspect what that structure asserts and how the theta-lift theorem supplies it.

The local and global reciprocity results, local Langlands inputs, and integral structures must be followed as actual dependencies.

### Layer 4 — Automorphic representations and local/global compatibility

This layer concerns:

- automorphic representations;
- local components;
- Hecke characters and Hecke eigenvalues;
- local Langlands correspondences;
- global-to-local compatibility;
- cohomological and algebraic weights;
- cuspidality, unitarity, and admissibility.

Its role is to turn the arithmetic/Galois data into the automorphic objects required by the theta correspondence and the final character-family argument.

### Layer 5 — Theta correspondence and theta lifts

This is the central bridge in the current investigation.

The earlier records have examined parts of its construction:

- existence of compatible input data;
- dimension and integrability thresholds;
- local bump functions;
- nonvanishing;
- automorphy;
- projection to a target representation;
- infinite-place weights and finite-place compatibility;
- doubled Weil representations and the doubling method.

These mechanisms must now be assembled into one end-to-end account: what is lifted, between which groups, under what hypotheses, and what exact output is passed to the Galois-representation theorem?

### Layer 6 — Geometry, heights, lattices, and global interpolation

The library structure shows that the release is heavily concentrated in Development/AbelianVarietyTheory, Formalism, and GroundTheory.

The top-level VWin and global interpolation routes depend on arithmetic geometry, abelian varieties, heights, lattices, divisors, period comparisons, and related constructions.

These are not decorative background. They supply hypotheses and bridges used by the automorphic and theta-lift machinery.

We must determine which geometric statements are genuinely essential to the final dependency path and which are auxiliary ways of establishing a required interface.

### Layer 7 — Formal verification and trust

A mathematical architecture is not fully understood until its verification boundary is understood.

The repository's own README reports:

- the source tree matches the cited release;
- the text scan finds no listed proof escape hatches;
- a source reading reports that every input of the trunk theorem comes from a proved term;
- the full build with the pinned toolchain has not yet been completed;
- #print axioms riemannHypothesis has not yet been run on the built environment;
- replay in a second kernel has not yet been completed.

The repository explicitly says that the result should be treated as a claim until the build-dependent checks pass.

This is not a minor administrative note. It is part of the architecture's trust boundary.

A text scan is useful but cannot prove that the completed theorem has no additional axioms. The repository's own verification plan requires an actual build, an axiom report, and kernel replay.

## 7. The scale of the source and what it means

The pinned repository's structure report describes approximately:

- 175,187 Lean files;
- 17.4 million lines;
- 1.06 million declarations;
- 203 modules in the longest import chain from Main;
- 344 Mathlib modules imported directly.

The largest library is Development, with more than 141,000 files. Its largest component is AbelianVarietyTheory.

These numbers explain why reading isolated files cannot provide architectural understanding.

They also create a practical requirement: we need a dependency map that identifies the small number of trunk theorems and their critical branches, rather than attempting to read every file sequentially.

## 8. What we can say now — and what we cannot

### Established by the source and repository documentation examined here

1. The final RH theorem is assigned from rhOfAll.
2. rhOfAll follows from universal Dirichlet L-function nonvanishing to the right of the critical line.
3. The universal nonvanishing statement is called UpperTheory.EveryCharacter.
4. The RH reduction uses the trivial character modulo one and the functional equation of zeta.
5. The universal character theorem is obtained through everyCharacter_of_row.
6. The row input is obtained from a theta-lift-produced Galois representation theorem.
7. The VWin and literature-theorem bridge supplies a large portion of the intermediate global argument.
8. The repository contains extensive geometric, arithmetic, automorphic, and analytic libraries in the import closure of Main.
9. The repository reports that the full build, axiom printout, and second-kernel replay have not yet been completed.

### Not established by this architecture map

1. We have not independently verified every theorem in the theta-lift dependency chain.
2. We have not audited every field of OpenLiteratureStatements and its construction.
3. We have not independently checked the exact mathematical hypotheses and conclusions of every named published-result theorem.
4. We have not completed the dependency audit of the Galois representation construction.
5. We have not completed the analytic audit of all Dirichlet L-function nonvanishing arguments.
6. We have not built the full source at the pinned toolchain.
7. We have not run #print axioms riemannHypothesis on that build.
8. We have not replayed the result in a second kernel.
9. This record does not certify the Riemann Hypothesis.

## 9. A crucial distinction: a theorem can be proved in Lean while its mathematical architecture remains opaque to the reader

The formal kernel checks proof terms against their types. It does not automatically explain whether the chosen definitions capture the intended mathematical concepts, whether hypotheses are natural, or whether a long chain of intermediate constructions has been understood by a human auditor.

Our task is therefore twofold:

**Formal task:** trace every dependency to a kernel-checked proof or a documented foundational axiom.

**Mathematical task:** understand the definitions, hypotheses, constructions, and implications well enough to explain why the theorem follows.

Neither task replaces the other.

We must not confuse an enormous import closure with a proof explanation. Nor should we assume that a theorem named after a classical result has been established merely because its declaration exists. We must inspect its type, proof term, dependencies, and verification status.

## 10. The architecture audit plan

The next phase will proceed in connected passes.

### Pass A — The trunk

Reconstruct every theorem from Main.lean down to EveryCharacter, including all companion results and the exact role of the functional equation.

### Pass B — The central Galois/theta-lift gateway

Audit:

- UpperTheory.TP.K.tLiftK;
- galoisRepresentations_of_thetaLift;
- galoisLocalGlobalStrong_recParameter;
- everyCharacter_of_row.

Determine the exact input and output structures. Then trace the theta-lift theorem's hypotheses backward.

### Pass C — The universal character theorem

Audit:

- every_character_of_literature_of_vWin;
- OpenLiteratureStatements;
- VWin;
- everyCharacter_of_row;
- the primitive/imprimitive reduction.

Identify which fields are built by explicit proofs and which theorem families supply them.

### Pass D — The theta-lift engine

Integrate records 042-RH-03 through 042-RH-09 into one dependency tree.

Then continue below the wrapper layer, especially for:

- transport;
- nonvanishing;
- automorphy;
- projection;
- local/global compatibility;
- the representation-theoretic output.

### Pass E — The geometric and arithmetic foundations

Follow the essential dependencies into:

- heights and theta;
- abelian varieties;
- lattices and divisors;
- global interpolation;
- local Langlands;
- Galois representations;
- reciprocity and local/global compatibility.

Do not attempt to audit every imported theorem at once. Prioritize the dependencies that actually feed the trunk theorem.

### Pass F — Verification

Independently record:

- source-release identity;
- pinned Lean and Mathlib versions;
- full build result;
- #print axioms output;
- kernel replay result;
- any remaining trust assumptions.

A successful source scan is not a substitute for these checks.

## 11. GUA-W description — a framework for asking questions, not supplying answers

| Descriptor | Architectural question |
|---|---|
| Structure | What are the theorem layers and their dependency relationships? |
| Framework | Which mathematical theories and formal libraries provide the required language and results? |
| Pattern | How does the proof move from arithmetic and automorphic inputs to universal L-function nonvanishing? |
| Constraint | Which hypotheses, dimensions, local conditions, heights, and integrability bounds are indispensable? |
| Purpose | What exact intermediate theorem is needed to obtain the RH statement? |
| Manifestation | Which Lean definitions and proof terms exhibit each stage? |
| Witness | What source, build, axiom, and kernel evidence supports the claim? |

GUA-W does not establish the mathematics. It helps organize the questions. The definitions and proofs in the archive remain the controlling evidence.

## 12. Four-Question Study Method

### 1. What must AI ask to understand GUA-W?

What is the system under examination? What is the precise theorem? Which reference definitions govern its meaning? Which dependencies establish the required relationships? What evidence distinguishes a proved result from an unverified claim?

### 2. What is GUA-W revealing that helps AI understand?

The top-level theorem is the endpoint of a layered construction. The critical bridge is universal Dirichlet L-function nonvanishing. The route to that statement passes through Galois representations, theta lifts, automorphic theory, and arithmetic geometry.

### 3. What am I learning about what I am witnessing?

The architecture cannot be understood by studying the final theorem alone or by collecting isolated lemmas. The central challenge is reconstructing the dependency chain and understanding why each mathematical layer is needed.

### 4. What am I learning about the Witness through what I am witnessing?

A responsible mathematical witness must report both positive evidence and verification limits. It must not claim a completed proof audit when the full build, axiom inspection, and independent kernel replay remain outstanding.

## 13. The next investigation

**042-RH-11 — The Galois Representation Gateway: What Does the Theta-Lift Theorem Actually Produce?**

The next target is the exact theorem chain:

1. UpperTheory.TP.K.tLiftK;
2. galoisRepresentations_of_thetaLift;
3. galoisLocalGlobalStrong_recParameter;
4. everyCharacter_of_row.

We will identify the mathematical objects, hypotheses, and conclusions at each boundary.

The key question is:

**What precise Galois representation data does the theta lift produce, and how does that data become the row input required by the universal Dirichlet L-function nonvanishing theorem?**

This is the next major architectural junction. Understanding it will connect the theta-lift investigations to the actual trunk of the Riemann Hypothesis theorem.

---

## Source register

All source links below are pinned to tamnd/riemann-lean revision 54f24d40f22dda515b978dfacfb3164991d30317.

1. Repository README and trust status: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/README.md
2. Architecture report: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/docs/STRUCTURE.md
3. Build and axiom-check instructions: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/docs/BUILD.md
4. Text-scan report and its limitations: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/docs/SCAN.md
5. Final theorem declarations: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Main.lean
6. Main theorem assembly: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Supplements/Kernels/MainTheorems.lean
7. Formal statement definitions: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Statements.lean
8. Universal character nonvanishing: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/EveryCharacter.lean
9. RH from universal character nonvanishing: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/RiemannHypothesisOfEveryCharacter.lean
10. Final character theorem: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/MainConclusion.lean
11. Literature/VWin bridge: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/ThirdPlaceSeries/EveryCharacterOfLiteratureOfVWin.lean
12. Theta-lift Galois representation gateway: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/IntegralStructures/RowSrc.lean
13. VWin from row input: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/VwinOfRow.lean
14. Primitive/imprimitive reduction: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/Imprimitive.lean
15. Critical-strip and functional-equation reduction: https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Formalism/GammaFactorNonvanishing/CritLine.lean

**Record boundary:** This is the first global architecture map, not a completed audit of every dependency. Its most important contribution is identifying the trunk theorem, the universal character nonvanishing bridge, the theta-lift/Galois gateway, the VWin/literature junction, and the outstanding verification boundary. The next records must fill in those branches with exact theorem statements and proof dependencies.
