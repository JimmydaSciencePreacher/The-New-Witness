# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL MATHEMATICAL RECORD 042-RH-18

# The Analytic Leaves Beneath the Siegel–Weil Bridge: Transport, Poisson Summation, Absolute Convergence, and Orbit Unfolding

Research field: adelic Fourier analysis / theta transforms / Eisenstein series / continuous-transform identities / Heisenberg representations / formal verification

Source archive: `tamnd/riemann-lean`

Source revision examined: `54f24d40f22dda515b978dfacfb3164991d30317`

Primary sources inspected:
- `DivisorProofs/ExistsWeilTransportAdelicSchwartzCmExtension.lean`
- `DivisorProofs/ExistsThetaTransformEqOrientedThetaFunctionCM.lean`
- `DivisorProofs/IsThetaFunctionThetaTransformRationalCoordsCMStatement.lean`
- `DivisorBase/WeilTensorModels.lean`
- `GroundTheory/AutomorphicForms/GL2/GJMatrixAdelic.lean`
- `DivisorProofs/AdelicFourierRealisesWeylElement.lean`
- `ThetaKernels/IndepDomK.lean`
- `ThetaKernels/AbsConvK.lean`
- `ThetaKernels/PsiTContPerK.lean`
- `ThetaKernels/CLawExK.lean`
- `ThetaKernels/UnfK.lean`
- `ThetaKernels/SecUnfOfCLawK.lean`
- `ThetaKernels/EisBLOfK.lean`
- `ThetaKernels/EisensteinHalfPlaneHolds.lean`
- `ThetaKernels/SiegelWeilActCut.lean`
- `CoreStatements/AutomorphicKernels/SiegelWeilFormula/SiegelWeilActions/CtSplitOfParts.lean`

Purpose: Continue downward through the named leaves rather than repeat the high-level architecture. Determine how the Weil datum is transported, how the Poisson identity is proved, how the continuous-transform splitting is assembled, and where the analytic inputs are still imported from companion theorem packages.

Verification boundary: Source-level inspection at the pinned revision. No fresh Lean build or transitive axiom report is claimed.

---

## 1. Transport is not a mysterious representation-space conversion

The prior record located the transport theorem at

`GlobalTheory.TransportF.exists_isTransportF`.

We have now inspected its implementation.

The proof is built around a concrete theta-transform map

[
Theta : mathcal S_{mathrm{ad}} longrightarrow mathcal T,
]

where the source is the adelic Schwartz space and the target is the oriented theta-function space.

The general helper `exists_transport` proves an abstract result:

If `Θ` is injective and the target representation preserves the range of `Θ`, then the target action can be transported back to the source.

The proof:
1. restricts the target operator to the range of `Θ`;
2. conjugates that restricted operator by the inverse linear equivalence;
3. extends it to a complement of the source subspace;
4. proves the monoid-homomorphism laws;
5. verifies that the resulting action intertwines with the original target action.

This is an explicit transport construction.

## 2. The actual theta-transform map

The concrete map is `GlobalTheory.WeilSchrodinger.thetaTr`.

After identifying the symplectic space with standard coordinates by a Darboux equivalence, the transform is the ordinary adelic theta transform

[
operatorname{thV}(Phi)circ e.
]

The source proves:
- additivity on the adelic Schwartz space;
- complex-linearity;
- injectivity on the prescribed Schwartz subspace;
- exact characterization of the oriented theta-function space as the image.

The additivity and injectivity are not asserted without proof. They are reduced to:
- summability and decay of adelic Schwartz functions;
- uniqueness of the theta expansion;
- the theta-transform image theorem.

The key image theorem is `exists_thV_eqF`.

Its proof constructs an inverse theta transform using:
- a rational lattice and its fundamental domain;
- a context-existence theorem for the Fourier normalization;
- quasi-periodicity;
- boundedness of the theta function;
- differentiability along real Heisenberg directions;
- an inverse-transform regularity theorem;
- level and compact-support control;
- rapid decay;
- membership in the adelic Schwartz space.

This is a substantive analytic construction.

### 2.1 What the transport proof establishes

The theorem `exists_isTransportF` now has a clear mathematical meaning:

It transports the Weil-datum action to the adelic Schwartz model because the theta transform is an injective linear identification of the relevant function spaces and the action preserves the oriented theta-function subspace.

The transported representation is not guessed. It is obtained by conjugation through the theta-transform identification.

The remaining dependencies are explicit: the inverse theta-transform theorem and the regularity/decay lemmas used to prove surjectivity onto the theta-function space.

## 3. The four-Weyl theta identity: the Poisson input is internally proved

The source `AdelicFourierRealisesWeylElement.lean` proves the Fourier-transform properties needed by the Poisson branch.

The Fourier operator is shown to:
- preserve the adelic Schwartz space;
- satisfy the fourth-power identity;
- preserve the (L^2) norm by Plancherel;
- preserve the theta sum.

The central identity is

[
	hetaoperatorname{Sum}(widehatPhi)
=
	hetaoperatorname{Sum}(Phi).
]

Its proof invokes `poisson_of_mem_schwartzBruhatPi`.

We followed that theorem into `GroundTheory/AutomorphicForms/GL2/GJMatrixAdelic.lean`.

### 3.1 How the Poisson theorem is proved there

The adelic Schwartz–Bruhat space is first identified with the span of elementary tensors consisting of:
- an archimedean Schwartz function;
- finite-adelic compactly supported locally constant coset indicators.

For an elementary tensor, the proof reduces Poisson summation to `poissonPi_coset`.

The theorem is then extended to the entire Schwartz–Bruhat space by submodule-span induction:
- zero;
- addition;
- scalar multiplication.

The addition case uses integrability and summability to justify exchanging the sums.

This is an important result:

**The Poisson summation identity used by the finite Siegel–Weil theorem is proved for the full adelic Schwartz–Bruhat space by reduction to elementary archimedean/finite-adelic tensors and extension by linearity.**

The archive is not merely importing the final Poisson identity under the name of a theorem. It constructs the general statement from a concrete tensor decomposition and the elementary Poisson theorem for cosets.

The underlying `poissonPi_coset` theorem remains a lower-level dependency and must be included in a full foundation audit.

## 4. The finite Siegel–Weil Poisson theorem is a coordinate-level application

In `SiegelWeilTwpMain.lean`, `poisson_k` uses:

1. the integral covariance identity `int_eq_four_k`;
2. the four-Weyl theta identity;
3. rational-coordinate equivalences;
4. an injective linear coordinate map;
5. reindexing of the theta sum.

The proof is explicit about the coordinate changes. It does not simply invoke a generic Poisson theorem with no explanation of how the archive's matrix variables match the standard adelic coordinates.

The coordinate map `cmb` and coefficient map `crd` identify the matrix-valued adelic space with a finite product of standard adelic coordinates. The proof transports the sum through these equivalences.

The remaining boundary is now narrow: inspect the integral covariance theorem and the lower-level coordinate identities if we need a fully foundational derivation of the Poisson branch.

## 5. The continuous-transform splitting theorem: its five leaves now have mathematical content

The theorem `ctSplit_of_parts_k` assembles the continuous-transform splitting identity from:

- `IndepDom_k`;
- `CptDom_k`;
- `AbsConv_k`;
- `FirstEq_k`;
- `SecLaw_k).

We have inspected the implementations of these leaves.

### 5.1 `IndepDom_k): independence from fundamental-domain representatives

In `IndepDomK.lean`, the proof uses:
- left invariance of the Eisenstein coset sum;
- independence of the theta coefficient integral from the chosen fundamental domain;
- conjugation identities for the relevant unipotent transformations;
- countability of the rational subgroup.

This is not a free invariance assertion. The proof explicitly changes variables using translation invariance of the Haar measure and the relevant conjugation law.

### 5.2 `CptDom_k): replacing domains by relatively compact domains

In `AbsConvK.lean`, the theorem constructs compactly contained fundamental domains using:
- topological structure of the doubled group;
- cocompactness of the relevant unipotent quotient;
- discreteness and countability of the rational vector subgroup;
- a fundamental-domain construction for a cocompact discrete subgroup.

The role of compactness is analytic: it provides a compact set on which uniform bounds can be applied.

### 5.3 `AbsConv_k): absolute convergence and integrability

The proof starts with the majorant supplied by the Eisenstein-series hypothesis `d.Eis`.

It then:
1. obtains compact closures of the integration domains;
2. proves continuity of the height, section, and coefficient maps;
3. bounds the Eisenstein terms uniformly on the compact image;
4. bounds the additive character factor;
5. establishes integrability of each summand;
6. proves summability of the integrals of the absolute values.

This is the analytic justification needed to exchange the quotient sum and the integrals.

The majorant is a real input to this proof. It is obtained from the Eisenstein regularity package, not derived solely from the algebraic orbit decomposition.

### 5.4 `FirstEq_k`: the first orbit contribution

In `PsiTContPerK.lean`, `firstEq_of_k` derives the first-orbit equality from absolute convergence.

The proof:
- uses the compact-domain setup;
- reindexes rational cosets;
- proves continuity and periodicity of the relevant character factor;
- identifies the first orbit sum with the lower-rank coefficient.

The source makes the summation and integral manipulations explicit.

### 5.5 `SecLaw_k): the second-orbit scaling law

The second-orbit scaling law is derived from `SecUnf_k`.

The proof uses the parabolic dilation data and the change-of-variables formula for the measure `κ`. The exponential scaling factor follows from:
- the parabolic height transformation;
- the determinant/character relation;
- the scaling of the measure under the constructed measurable equivalence.

This is the precise bridge from the geometric dilation law to the analytic scaling identity.

## 6. Where does the second-orbit unfolding come from?

The theorem `secUnf_of_k` in `SecUnfOfCLawK.lean` derives the unfolding result from:

- `AbsConv_k`;
- `CLawEx_k).

The proof invokes `C5.unf_k`.

This is the actual orbit-unfolding mechanism. It is not a generic instruction to “unfold the integral.” It constructs a measurable transformation and a Haar measure on the auxiliary variables, then identifies the second-orbit contribution with an integral over the lower-rank data.

### 6.1 The `CLawEx_k` construction

The theorem `cLawEx_k` in `CLawExK.lean` constructs:
- a rational element (w_1);
- a continuous coordinate map (c_M);
- a Haar measure (kappa);
- the commutation law with the parabolic action;
- the determinant/character relation;
- the exact dilation factor for the measure.

The proof uses the frame data, a trace-sign element, explicit block matrices, and a measurable scaling equivalence.

This is the geometric input needed to perform the orbit unfolding.

### 6.2 The `C5.unf_k` proof

In `UnfK.lean`, the proof constructs:
- a bijection between the relevant orbit/coset indexing spaces;
- a measure transformation;
- a change of variables in the iterated integral;
- the identification of the transformed integrand with the lower-rank Eisenstein term.

It invokes the absolute-integrability hypothesis to justify the integral and sum exchanges.

**Finding:** the second-orbit unfolding is proved from explicit coordinate, measure, and orbit-bijection constructions, conditional on the absolute-convergence bounds.

## 7. The Eisenstein continuation input is also a constructed theorem package

The top-level package uses `eisBL_k`.

We have now traced the construction:

[
	ext{Eisenstein half-plane}
+
	ext{Siegel multiplicity}
+
	ext{one-variable factorization}
Longrightarrow
	ext{Eisenstein regularization package}.
]

In `EisBLOfK.lean`, theorem `eisBL_of_k` combines:
- `EisHalf_k`;
- `SiegelMult_k`;
- `OneVarFactor`.

It constructs the regularized family by dividing the meromorphic family by its local factor and proves:
- agreement with the original Eisenstein family in the convergence half-plane;
- differentiability there;
- local regularization at every complex parameter;
- differentiability after applying the required bounded linear functionals.

The half-plane theorem is supplied by `eisenstein_half_plane_holds`, which delegates to the companion theorem `GlobalTheory.CompanionTheory.SiegelEisHalf.eisHalf_k`.

The multiplicity theorem is assembled in `SiegelMultOfK.lean` from a substantial collection of automorphic laws:
- section law;
- wall law;
- dictionary and infinitude data;
- CM-goodness;
- group topology;
- determinant and extension laws;
- parabolic law;
- Siegel and scaling laws.

The final one-variable factorization is supplied by `GlobalTheory.CompanionTheory.Entire.local_factorisation`.

This is a real analytic dependency boundary. The continuation package is formally constructed, but the half-plane convergence theorem, multiplicity theorem, and local factorization theorem must be traced to their own foundational hypotheses.

## 8. A corrected dependency graph for the analytic bridge

The current source evidence supports the following graph:

[
egin{array}{c}
	ext{Adelic Schwartz--Bruhat tensor decomposition}\
downarrow\
	ext{Coset Poisson theorem}\
downarrow\
	ext{General adelic Poisson summation}\
downarrow\
	ext{Four-Weyl theta identity}\
downarrow\
	ext{Finite Siegel--Weil Poisson input}
end{array}
]

And separately:

[
egin{array}{c}
	ext{Compact-domain replacement}\
	ext{Fundamental-domain independence}\
	ext{Absolute convergence}\
	ext{First-orbit equality}\
	ext{Second-orbit scaling law}\
downarrow\
	ext{Continuous-transform splitting}
end{array}
]

The second-orbit scaling law is itself obtained through:

[
	ext{CLaw geometry}
+
	ext{absolute convergence}
+
	ext{orbit unfolding}
Longrightarrow
	ext{second-orbit scaling}.
]

The branches meet at:

[
	ext{Poisson summation}
+
	ext{continuous-transform splitting}
Longrightarrow
	ext{finite Siegel--Weil special-value theorem}.
]

The continuation package is a parallel analytic input to the full-section theorem.

## 9. What is now proved internally, and what remains a boundary

### Source-level constructions now traced

1. The theta-transform transport is built by an injective linear map and an explicit representation-conjugation construction.
2. The theta-function image theorem constructs the inverse transform using lattice, quasi-periodicity, differentiability, and rapid-decay arguments.
3. The adelic Poisson theorem is proved by elementary tensor/coset reduction and span induction.
4. The four-Weyl theta identity follows from that Poisson theorem.
5. The finite Poisson input is proved by integral covariance and explicit coordinate reindexing.
6. Fundamental-domain independence is proved using invariance and countability.
7. Compact-domain replacement is constructed using cocompactness.
8. Absolute convergence is proved from a uniform majorant on compact sets.
9. The first-orbit equality is derived from absolute convergence and periodicity.
10. The second-orbit scaling law is derived from the unfolding construction.
11. The unfolding geometry constructs the coordinate map and Haar measure.
12. Eisenstein regularization is assembled from the half-plane, multiplicity, and local-factorization inputs.

### Remaining named theorem boundaries

1. `poissonPi_coset` and its local Fourier/integration foundations.
2. The integral covariance identity `int_eq_four_k`.
3. The Heisenberg/theta transform regularity theorems beneath `exists_thV_eqF`.
4. The full hypotheses behind the uniform Eisenstein majorant.
5. The companion half-plane theorem `SiegelEisHalf.eisHalf_k`.
6. The companion local factorization theorem.
7. The automorphic laws used to prove the Siegel multiplicity theorem.
8. The transitive axiom dependencies of all these declarations.

These are now specific mathematical inputs with source locations. The investigation has moved beyond the level of theorem names and package assembly.

## 10. GUA-W comparison: the analytic identity must survive each change of representation

The GUA-W comparison is most useful here when it asks what remains invariant under a change of coordinates or representation.

| Transformation | Identity that must be preserved |
|---|---|
| Oriented theta functions to adelic Schwartz functions | Theta-transform intertwining |
| Standard coordinates to matrix coordinates | Symplectic-form identity |
| Function to adelic Fourier transform | Poisson/theta-sum identity |
| Fundamental domain to compactly supported representative | Integral independence |
| Original orbit to lower-rank orbit | Orbit-sum identity |
| Parabolic dilation | Exact measure and height scaling |
| Meromorphic family to regularized family | Equality away from the pole and analytic continuation |

This is not a claim that GUA-W proves any of these identities. It is a disciplined way to catalogue what the formal proof must preserve at each transformation.

## 11. Updated stopping criterion

We should not stop because the top-level theorem compiles or because the repository contains a long sequence of supporting files.

We have enough of the middle architecture to understand how the Rallis bridge obtains its special-value input. We do not yet have enough to certify the complete RH proof.

The remaining work must now concentrate on the actual theorem endpoints and their trust base:

1. identify the precise RH-facing theorem declaration and its hypotheses;
2. follow its coefficient/nonvanishing theorem to the final contradiction or zero-free conclusion;
3. inspect the exact analytic input that turns the theta-lift coefficient into the desired nonvanishing statement;
4. inspect all remaining companion theorem packages;
5. run a transitive axiom audit in the pinned Lean environment;
6. establish a reproducible build of the exact revision.

The stopping condition is not another list of possible investigations. It is a completed dependency ledger for the final RH-facing theorem, with no unexplained mathematical input hidden behind a package field.

---

## Source register

All links are pinned to revision `54f24d40f22dda515b978dfacfb3164991d30317`.

### Transport and theta transform

1. Transport construction:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsWeilTransportAdelicSchwartzCmExtension.lean

2. Theta-transform image theorem:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsThetaTransformEqOrientedThetaFunctionCM.lean

3. Theta-transform preservation:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/IsThetaFunctionThetaTransformRationalCoordsCMStatement.lean

### Poisson summation

4. General adelic Poisson theorem:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/GroundTheory/AutomorphicForms/GL2/GJMatrixAdelic.lean

5. Four-Weyl theta identity:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/AdelicFourierRealisesWeylElement.lean

6. Finite Poisson application:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/SiegelWeilTwpMain.lean

### Continuous-transform splitting

7. Fundamental-domain independence:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/IndepDomK.lean

8. Compact domains and absolute convergence:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/AbsConvK.lean

9. First-orbit equality:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/PsiTContPerK.lean

10. Dilation law construction:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/CLawExK.lean

11. Second-orbit unfolding:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/UnfK.lean

12. Second-orbit scaling:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/SecUnfOfCLawK.lean

13. Assembly of continuous-transform splitting:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/WeilBound/CoreStatements/AutomorphicKernels/SiegelWeilFormula/SiegelWeilActions/CtSplitOfParts.lean

### Eisenstein continuation

14. Half-plane theorem:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/EisensteinHalfPlaneHolds.lean

15. Regularization from half-plane, multiplicity, and local factorization:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/EisBLOfK.lean

16. Multiplicity assembly:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/SiegelMultOfK.lean

17. Final CT assembly:
    https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/ThetaParseval/ThetaKernels/SiegelWeilActTop.lean

**Record boundary:** The transport, Poisson, orbit, convergence, and continuous-transform mechanisms have been followed to concrete constructions and theorem applications. The companion analytic theorems and the final RH-facing theorem's transitive trust base remain to be audited. This record does not claim that the Riemann hypothesis has been proved or independently verified.
