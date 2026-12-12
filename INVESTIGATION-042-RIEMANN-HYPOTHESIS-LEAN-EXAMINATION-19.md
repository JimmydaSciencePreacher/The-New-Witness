# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-19

# The Actual RH Endpoint: From the Rallis Theta-Lift Package to Nonvanishing of Every Dirichlet L-Function

Research field: Riemann hypothesis / Dirichlet L-functions / automorphic representations / theta correspondence / formal proof architecture / Lean trust verification

Source archive: `tamnd/riemann-lean`

Source revision examined: `54f24d40f22dda515b978dfacfb3164991d30317`

Primary sources inspected:
- `Main.lean`
- `Supplements/Kernels/MainTheorems.lean`
- `Statements.lean`
- `docs/STRUCTURE.md`
- `docs/BUILD.md`
- `docs/SCAN.md`
- `CharacterBoxes/EveryCharacter.lean`
- `CharacterBoxes/MainConclusion.lean`
- `CharacterBoxes/RiemannHypothesisOfEveryCharacter.lean`
- `GammaFactorNonvanishing/CritLine.lean`
- `GammaFactorNonvanishing/RhOfRight.lean`
- `IntegralStructures/RowSrc.lean`
- `IntegralStructures/GaloisRepresentationsOfThetaLift.lean`
- `IntegralStructures/Development.lean`
- `ThetaKernels/TLiftK.lean`
- `ThetaKernels/TPGHolds.lean`
- `HalfIndexLattices/TLiftK.lean`
- `ThirdPlaceSeries/EveryCharacterOfLiteratureOfVWin.lean`
- `ThirdPlaceSeries/SiegelEisensteinSecondTermHypotheses.lean`
- `DenseThresholdCases/VwinOfRow.lean`

Purpose: Stop treating the Rallis bridge as though it were the RH theorem itself. Identify the actual theorem chain from the theta-lift package to the final RH declaration, determine what statement the large automorphic development is required to prove, and record the repository's own current verification status.

Verification boundary: Source-level inspection at the pinned revision. The full Lean build, final axiom report, and independent kernel replay have not been run in this investigation.

---

## 1. The first correction: the Rallis identity is not the final RH statement

The previous investigations followed the doubling and Siegel–Weil machinery into the Rallis-facing package.

That work is necessary, but the actual endpoint is different.

The main theorem is not directly a statement about the theta coefficient or the doubling integral. The top-level chain first proves a much stronger-looking family of nonvanishing statements:

[
orall chi,quad
L(chi,s)
e0
qquad
left(Re(s)>rac12ight),
]

with the stated trivial-character exception at (s=1).

The Riemann hypothesis is then obtained from this right-half-plane nonvanishing result and the functional equation.

This is the central architecture we must keep in view.

## 2. The exact top-level theorem chain

The file `Main.lean` declares:

```lean
theorem riemannHypothesis : RiemannHypothesis := rhOfAll
theorem riemannZeta_eq_zero_re : RiemannZetaZerosOnLine := rhOfAll
theorem LFunction_ne_zero_of_half_lt_re :
  DirichletLNonvanishingRightOfHalf := allChi
```

The source chain for the first theorem is:

[
	exttt{Main.riemannHypothesis}
longleftarrow
	exttt{rhOfAll}
longleftarrow
	exttt{Formalism.VW.rh_of_every}
longleftarrow
	exttt{UpperTheory.EveryCharacter}.
]

In `Supplements/Kernels/MainTheorems.lean`:

```lean
theorem allChi : UpperTheory.EveryCharacter :=
  UpperTheory.FinalTheorems.everyCharacter

theorem rhOfAll : RiemannHypothesis :=
  Formalism.VW.rh_of_every allChi
```

The entire RH-facing automorphic development is therefore required to establish `UpperTheory.EveryCharacter`.

## 3. What exactly is `UpperTheory.EveryCharacter`?

The definition in `CharacterBoxes/EveryCharacter.lean` is:

```lean
def UpperTheory.EveryCharacter : Prop :=
  ∀ (N : ℕ) [NeZero N] (χ : DirichletCharacter ℂ N) (s : ℂ),
    1 / 2 < s.re →
    (χ ≠ 1 ∨ s ≠ 1) →
    DirichletCharacter.LFunction χ s ≠ 0
```

This is a right-half-plane nonvanishing theorem for every Dirichlet character.

The exception is precisely the trivial character at (s=1), where the corresponding Dirichlet (L)-function has its pole rather than a zero.

This theorem is stronger in scope than the Riemann hypothesis for the Riemann zeta function: it covers all moduli and all Dirichlet characters.

The proof architecture therefore has two logically distinct tasks:

1. Establish right-half-plane nonvanishing for every Dirichlet (L)-function.
2. Specialize to the trivial character modulo one and use the functional equation to control the left half of the critical strip.

## 4. The final RH deduction is short and mathematically transparent

In `CritLine.lean`, the theorem `rh_of_every` specializes `EveryCharacter` to:

[
N=1,qquad chi=1.
]

The identity

[
L(1,s)=zeta(s)
]

then supplies nonvanishing for (Re(s)>1/2), except at (s=1).

The theorem `rh_of_right` in `RhOfRight.lean` proves the RH statement from that right-half-plane result.

Its proof divides into three cases:

- (Re(s)<1/2): use the functional equation relating (s) and (1-s), together with nonvanishing of the gamma and trigonometric factors;
- (Re(s)=1/2): this is the desired conclusion;
- (Re(s)>1/2): contradict the assumed right-half-plane nonvanishing if (zeta(s)=0).

The final implication is therefore not the difficult part of the architecture.

**The central mathematical burden is `UpperTheory.EveryCharacter`.**

## 5. Where does `EveryCharacter` come from?

In `CharacterBoxes/MainConclusion.lean`:

```lean
theorem everyCharacter_of_row
  (h : UpperTheory.GalStar.Row0b ...) :
  UpperTheory.EveryCharacter :=
  UpperTheory.LiteratureTheorems.every_character_of_literature_of_vWin
    ⟨h, UpperTheory.Zero.LLC.recTExists, h⟩
    (UpperTheory.One.vwin_of_row h)

theorem everyCharacter : UpperTheory.EveryCharacter :=
  everyCharacter_of_row
    UpperTheory.Gal.Int.galoisLocalGlobalStrong_recParameter
```

This exposes the actual central bridge:

[
	ext{Galois representation / theta-lift row theorem}
Longrightarrow
	ext{automorphic window}
Longrightarrow
	ext{EveryCharacter}.
]

The row theorem is not a small auxiliary lemma. It is the point where the large geometric, representation-theoretic, and automorphic development is converted into the nonvanishing statement.

## 6. The row theorem comes from the theta-lift theorem

In `IntegralStructures/RowSrc.lean`:

```lean
theorem galoisLocalGlobalStrong_recParameter :
  UpperTheory.GalStar.Row0b recT :=
  galoisRepresentations_of_thetaLift UpperTheory.TP.K.tLiftK
```

In `GaloisRepresentationsOfThetaLift.lean`:

```lean
theorem galoisRepresentations_of_thetaLift
  (up : UpperTheory.TP.TLiftK) :
  UpperTheory.GalStar.Row0b recT :=
  galoisLocalGlobalStrong_of_geometry_lift
    UpperTheory.Gal.Int.Geo.geoOne_holds up
```

The row theorem therefore rests on two substantial inputs:

- the geometric flag realization theorem `geoOne_holds`;
- the theta-lift property `TLiftK`.

This is the first important connection to the earlier investigations.

The theta-lift property is where the Rallis, doubling, Siegel–Weil, and local representation-theoretic machinery enters the final RH chain.

## 7. What does `TLiftK` assert?

The definition in `HalfIndexLattices/TLiftK.lean` is a universal theta-lift existence statement.

For a CM field and a suitable good base, it starts with:
- a positive Hermitian space (X);
- a skew-Hermitian space (W);
- compatible Hecke characters;
- their eta-power restrictions;
- archimedean weight data;
- an automorphic representation (U) of the first unitary group;
- specified weight bounds.

It asserts that, once the dimension of (W) is sufficiently large, there exists an automorphic representation (U') of the second unitary group satisfying the required lift relation.

In the source this is the proposition `IsLift B χX χW mX mW lam U U'`.

Thus the Rallis-facing package is not an isolated theorem. It supplies the theta-lift existence mechanism needed by the global representation-theoretic argument.

## 8. The actual construction of `TLiftK`

The theorem in `ThetaKernels/TLiftK.lean` is:

```lean
theorem UpperTheory.TP.K.tLiftK : UpperTheory.TP.TLiftK :=
  UpperTheory.TP.tLift_holds_k
```

In `TPGHolds.lean`:

```lean
theorem tLift_holds_k : UpperTheory.TP.TLift_k :=
  UpperTheory.TP.tLift_of_tools_k
    UpperTheory.TP.tools_holds_k
    (GlobalTheory.ThK.Dbl.hgtEx_of_k
      GlobalTheory.ThK.Dbl.stab2Cpt_k)
```

The `tools_holds_k` construction explicitly fills the theorem package.

Its fields include:
- `swFull`;
- `boxSec`;
- `dbl`;
- `stab2`;
- `cpt`;
- `basic`;
- `polSch`;
- `unfold0`;
- `pairEx`;
- `split`;
- `vacFix`;
- `acts`;
- `lie1`;
- `lie2`.

The preceding investigations have traced major parts of these fields:
- `dbl`: the doubled Weil representation and its box identity;
- `unfold0`: the fundamental-domain unfolding identity;
- `swFull`: the anisotropic Siegel–Weil value and Eisenstein continuation;
- `pairEx`: the original Weil-pair and model-existence construction.

This establishes the actual connection between the theta-lift theorem and the mathematical machinery investigated in 042-RH-14 through 042-RH-18.

## 9. The other branch: the automorphic window

The theorem `vwin_of_row` in `DenseThresholdCases/VwinOfRow.lean` constructs:

`UpperTheory.Top.VWin`

from the same row theorem, using:
- an open-image condition;
- base-change input;
- an automorphic-window theorem.

The final nonvanishing theorem uses both:
- the row theorem and its local-global representation-theoretic content;
- the automorphic window.

The `EveryCharacter` theorem is then assembled in `EveryCharacterOfLiteratureOfVWin.lean` and `SiegelEisensteinSecondTermHypotheses.lean`.

The latter invokes:
- a third-place unitary-group hypothesis package;
- theta local inputs;
- theta-integral agreement;
- local matching;
- a covolume bound;
- a local Langlands/reciprocity existence statement;
- the automorphic window.

This is the point at which the theta-integral and local matching statements become the bridge to universal Dirichlet (L)-function nonvanishing.

## 10. The word “literature” does not mean the Lean theorem is an axiom

The source's names include declarations such as:
- `published_results_eigen`;
- `published_results_first`;
- `local_langlands_gl_recT_exists_of_literature`;
- `theta_integrals_agree_and_local_matching_of_literature`.

The repository's `docs/STRUCTURE.md` explicitly notes that these are theorem declarations with proof terms in the release, rather than unfilled axiom fields.

That distinction is important.

A theorem can be proved in Lean from other theorem declarations, even when its mathematical content is associated with a published result. The relevant audit question is not whether the name contains “published” or “literature.”

The relevant questions are:

1. What are the theorem's exact hypotheses?
2. Where is its proof term constructed?
3. Which imported declarations does it depend on?
4. What axioms occur in its transitive dependency graph?
5. Does the statement actually match the mathematical theorem it is intended to formalize?

A theorem name is not evidence of an axiom, and a theorem proof term is not by itself evidence that the mathematical formalization is correct.

## 11. A major result of the investigation: the proof's mathematical bottleneck is now identified

The top-level architecture can now be written without ambiguity:

[
egin{aligned}
&	ext{Rallis / doubling / Siegel--Weil package}\
&Downarrow\
&	exttt{TLiftK}\
&Downarrow\
&	ext{Galois representation row theorem}\
&Downarrow\
&	ext{automorphic window and local matching}\
&Downarrow\
&	exttt{EveryCharacter}\
&Downarrow\
&	ext{right-half-plane nonvanishing of all Dirichlet }L	ext{-functions}\
&Downarrow\
&	ext{functional equation}\
&Downarrow\
&	exttt{riemannHypothesis}.
end{aligned}
]

This is the first complete top-level map connecting the Rallis-facing investigation to the final RH declaration.

It also tells us where not to waste time: repeating the final functional-equation deduction will not advance the core audit.

The essential work is now the proof of `TLiftK` and, above it, the derivation of `EveryCharacter`.

## 12. The repository's own verification status is decisive

We must distinguish source architecture from verified proof status.

At the inspected revision, `README.md` reports:

| Check | Repository status |
|---|---|
| Source matches the identified release | Yes |
| Text scan for `sorry`, `admit`, `axiom`, and escape hatches | No disallowed hits |
| Source reading: trunk theorem inputs come from proved terms | Reported yes |
| Full build with pinned toolchain | **Not done** |
| `#print axioms riemannHypothesis` | **Not done** |
| Replay in a second kernel | **Not done** |

The repository's `docs/BUILD.md` specifies the intended build and axiom-audit procedure.

It says the expected acceptable axiom list is:

- `propext`;
- `Classical.choice`;
- `Quot.sound`.

Any additional axiom, especially `sorryAx`, would mean the proof is incomplete under that trust criterion.

The repository's `docs/SCAN.md` is equally explicit: a text scan cannot establish that a theorem has no axiomatic dependency. Only a build followed by the axiom report and kernel replay can settle that question.

### 12.1 Why this changes our conclusion

We can now say that the source has a detailed proof architecture and that the repository's source-level audit reports no obvious escape hatches.

We cannot yet say that the RH theorem has passed Lean's complete build and transitive axiom checks.

This is not a minor administrative detail. It is part of the mathematical verification.

A proof that has not been built and axiom-audited in its pinned environment remains an unverified proof claim, even when its source contains extensive proof terms.

## 13. What this means for the larger investigation

We now have enough source evidence to distinguish three different questions.

### Question A — Is there a coherent formal dependency chain?

The source inspection identifies one:

[
	exttt{Main}
	o
	exttt{EveryCharacter}
	o
	exttt{Row0b}
	o
	exttt{TLiftK}
	o
	exttt{Tools_k}.
]

The Rallis, doubling, and Siegel–Weil work supplies major fields in `Tools_k`.

### Question B — Does the Lean source contain proof terms for the declared results?

The repository's source scan and source reading report that it does, with no textual `sorry` or explicit `axiom` declarations found.

But this is not a substitute for the complete build and axiom report.

### Question C — Has the Riemann hypothesis been independently verified?

Not by the evidence gathered here.

That requires:
- a successful full build at the pinned toolchain and Mathlib revision;
- transitive axiom reports for the final declarations;
- kernel replay;
- mathematical review of the formal statements and their correspondence to the intended analytic and automorphic results.

These questions must never be collapsed into one another.

## 14. GUA-W comparison: the whole architecture has a chain of witnesses

The GUA-W comparison now has a more useful role.

The proof architecture contains a sequence of witnesses:
- lattice/vacuum witness for the original Weil representation;
- theta-transform witness for representation transport;
- box identity witness for doubling;
- Poisson and continuous-transform witnesses for the Siegel–Weil value;
- full-section witness for the Rallis coefficient;
- theta-lift witness for `TLiftK`;
- Galois/automorphic witness for `EveryCharacter`;
- functional-equation witness for the final RH implication.

The point is not that these labels prove the theorem. The point is that they force us to identify the exact statement that each construction produces and the next theorem that consumes it.

That is the architecture-level understanding we wanted.

## 15. Stopping criterion: what is enough?

We now have enough to stop writing repeated high-level investigations about the same Rallis package.

We do **not** have enough to certify the RH proof.

The remaining audit should be driven by the actual top-level bottlenecks:

1. Fully trace `tLift_of_tools_k` and every field of `Tools_k` to its lowest nontrivial theorem dependencies.
2. Trace the construction of `EveryCharacter`, especially the theta-integral agreement and local matching theorem.
3. Trace the Galois representation row theorem to its geometric and arithmetic hypotheses.
4. Inspect the exact imported Mathlib and companion-theory foundations used in those chains.
5. Build the exact pinned source tree.
6. Run `#print axioms` on all five declarations in `Main.lean`.
7. Replay the compiled environment in an independent kernel.

When these are complete, we will have enough evidence to make a responsible judgment about the claimed RH architecture.

Until then, the accurate conclusion is:

**The source contains a highly structured proposed proof whose RH endpoint is reduced to universal right-half-plane nonvanishing for Dirichlet (L)-functions. The source-level dependency chain is identifiable, but the repository itself reports that the full build, axiom report, and independent kernel replay have not yet been completed.**

---

## Source register

All source links are pinned to revision `54f24d40f22dda515b978dfacfb3164991d30317`.

### Final RH theorem

1. Main theorem declarations:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Main.lean

2. Top-level theorem assembly:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Supplements/Kernels/MainTheorems.lean

3. Universal Dirichlet nonvanishing statement:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/EveryCharacter.lean

4. RH deduction from every-character nonvanishing:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Formalism/GammaFactorNonvanishing/CritLine.lean

5. Functional-equation deduction:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Formalism/GammaFactorNonvanishing/RhOfRight.lean

### Theta-lift and Galois bridge

6. Theta-lift property:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/HalfIndexLattices/TLiftK.lean

7. Rallis/theta-lift package:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TPGHolds.lean

8. Specialized theta-lift theorem:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/TLiftK.lean

9. Galois representation from theta lift:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/IntegralStructures/GaloisRepresentationsOfThetaLift.lean

10. Row theorem:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/IntegralStructures/RowSrc.lean

11. Geometric/Galois assembly:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/IntegralStructures/Development.lean

### Universal nonvanishing assembly

12. Main conclusion:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/CharacterBoxes/MainConclusion.lean

13. Literature/theorem package assembly:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/ThirdPlaceSeries/EveryCharacterOfLiteratureOfVWin.lean

14. Theta-integral/local-matching route:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/ThirdPlaceSeries/SiegelEisensteinSecondTermHypotheses.lean

15. Automorphic window:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/VwinOfRow.lean

### Trust and verification status

16. Repository structure and top-level proof map:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/docs/STRUCTURE.md

17. Build and axiom-audit instructions:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/docs/BUILD.md

18. Source scan and its limitations:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/docs/SCAN.md

19. Repository status:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/README.md

**Record boundary:** The top-level RH deduction and its dependence on universal Dirichlet (L)-function nonvanishing have been traced. The theta-lift/Rallis package is connected to the Galois row theorem. The remaining mathematical audit lies in the complete construction of `TLiftK`, the theta-integral/local-matching bridge to `EveryCharacter`, and the foundational dependencies of the Galois/automorphic row theorem. The full build, transitive axiom report, and independent kernel replay remain uncompleted in the repository status inspected here.
