# 042-RH-25 — The Dependency Graph Is Not Yet the Exact Proof Graph

**Investigation:** 042 — Riemann Hypothesis Lean examination  
**Research field:** Formal mathematics / proof verification  
**Controlling question:** Does the available dependency map record the dependencies of the elaborated Lean proof terms, or does it reconstruct dependencies from source text?  
**Status:** Source-level distinction established; exact graph extraction not yet run on a completed build.

## 1. Question

Investigation 042-RH-24 consolidated the route from the theorem `riemannHypothesis` to the universal Dirichlet L-function nonvanishing result. The next test is more precise:

**Is that route an exact account of the constants used by the elaborated proof terms, or is it a source-level reconstruction?**

These are not interchangeable. A dependency map can be useful and extensive without yet being the exact graph of the proof terms checked by Lean.

## 2. Evidence from the source repository

The inspected source is `tamnd/riemann-lean`, release tree identified in its README as the 2026-11-20 release. Its pinned Lean toolchain is `leanprover/lean4:v4.33.1`; its Mathlib dependency is pinned to `0df444a360eaa60ab8c11dca51a86af692955474`.

The repository's [STRUCTURE.md](https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/docs/STRUCTURE.md) reports:

- 175,187 Lean modules;
- about 17.4 million source lines;
- 1,061,531 declarations in the companion agent's source index;
- every module in the import closure of `Main`;
- a longest import chain from `Main` of 203 modules;
- 344 distinct Mathlib modules imported directly.

The same document says its figures are produced by a scan of the release using `rh index`. Its description of the proof's top-level route is therefore a source-architecture account, not itself a report from a completed Lean build.

The repository's [BUILD.md](https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/docs/BUILD.md) gives the build instructions:

```sh
cd lean
lake exe cache get
lake build
```

It estimates roughly 20–50 GB for `.lake`, 2–6 GB of memory per Lean process, and 5–10 hours on 64 cores (the time estimate is explicitly described as a guess). It states that standard GitHub runners cannot perform the full build; the repository's `build-small` workflow builds `Statements` only.

The README explicitly marks the full build, `#print axioms` for the main theorem, and second-kernel replay as not yet done. These remain open verification gates.

## 3. Two different graphs

The companion repository, [tamnd/riemann-agent](https://github.com/tamnd/riemann-agent), documents two levels of dependency analysis.

### A. The syntactic declaration graph

The command `rh index` reads Lean source files without invoking Lean. Its lexer/parser records imports, namespaces, declarations, and identifiers, then resolves identifiers into a declaration graph.

The implementation says this graph is not exact: because it does not elaborate the source, it cannot fully resolve dot notation or names introduced by macros. Its resolution code also records uncertain relationships as weak edges. The graph is explicitly labelled `syntactic`.

The agent's changelog reports that this process indexed 175,187 modules and 1,061,531 declarations in about six minutes. The graph tool can query direct uses, reverse uses, paths, and transitive closure. The reported spine sizes for `riemannHypothesis` are 156,339 declarations with named-result cut points and 769,260 without those cut points.

These are significant source-analysis results. They must not be described as an exact extraction of the elaborated proof terms.

Primary implementation evidence:
- [Lean source lexer](https://github.com/tamnd/riemann-agent/blob/c42d7f50a39ce61a6dc26dd579629f7438424692/lean/syntax/lex.go)
- [Declaration identifier resolver](https://github.com/tamnd/riemann-agent/blob/c42d7f50a39ce61a6dc26dd579629f7438424692/index/resolve.go)
- [Graph commands](https://github.com/tamnd/riemann-agent/blob/c42d7f50a39ce61a6dc26dd579629f7438424692/cmd/rh/graph.go)
- [Agent changelog](https://github.com/tamnd/riemann-agent/blob/c42d7f50a39ce61a6dc26dd579629f7438424692/CHANGELOG.md)

### B. The exact declaration graph

The agent also implements `rh extract`. Its documentation and source describe a different method:

1. Import `Main` into a built Lean environment.
2. Enumerate the constants in the environment for the release's modules.
3. For each constant, collect the constants used in its type and value.
4. Follow Lean-generated auxiliary constants—such as match helpers, proof helpers, structure projections, and recursors—back to source declarations.
5. Merge those results into the source index, replacing the syntactic edges for declarations that can be matched.

The extraction implementation explicitly explains why this matters: source-text scanning can miss uses introduced by elaboration, such as an instance or coercion, and can include a use that elaboration does not retain. The exact graph is derived from the constants in the elaborated environment, not merely from identifier spellings in source text.

The extraction report is designed to state:
- total environment constants;
- declarations matched to exact graph data;
- declarations left with only syntactic graph data;
- auxiliary constants;
- edges added and removed when replacing syntactic edges.

A declaration with no matched environment constant retains its syntactic graph. Therefore even a successful extraction must be read with its match and missing counts; the label “exact” must not be generalized to declarations that were not matched.

Primary implementation evidence:
- [Agent README and extraction instructions](https://github.com/tamnd/riemann-agent/blob/c42d7f50a39ce61a6dc26dd579629f7438424692/README.md)
- [Extraction command](https://github.com/tamnd/riemann-agent/blob/c42d7f50a39ce61a6dc26dd579629f7438424692/cmd/rh/extract.go)
- [Environment-term extraction and merge](https://github.com/tamnd/riemann-agent/blob/c42d7f50a39ce61a6dc26dd579629f7438424692/extract/extract.go)

## 4. What has and has not been established

| Claim | Evidence status |
|---|---|
| The source release has a large, indexed module/import architecture. | Reported by the source repository's structure document and the agent's index process. |
| The source-level declaration graph can trace dependencies and closures. | The agent's implementation and changelog document this capability and report index sizes. |
| The source-level graph is identical to the elaborated proof-term graph. | **Not established; the agent explicitly distinguishes the two.** |
| The exact-graph extraction mechanism exists. | Established by inspection of the agent's documented command and implementation. |
| The exact graph has been extracted for this release. | **Not established by the inspected records.** |
| The full pinned Lean build has completed. | The source repository says it has not. |
| The main theorem's transitive axiom report and independent replay have passed. | The source repository says they have not. |

No full build, exact extraction, axiom report, or kernel replay was run as part of this investigation. We have inspected the code and instructions for those operations; we have not produced their output.

## 5. The next test

The next valid test is operational, not interpretive:

1. Obtain the exact source release and pinned dependency/toolchain environment.
2. Complete `lake build` in an environment with sufficient resources.
3. Preserve the build log, source revision, toolchain, manifest, and exit status.
4. Run `rh extract` against that built environment and the source index.
5. Preserve `extract.json` and the constants output; inspect the matched/missing counts and added/removed edges.
6. Query the exact graph's closure from `riemannHypothesis`, then compare its route and closure with the source-level map in 042-RH-24.
7. Only after this graph audit, run the separate axiom and replay checks. An exact dependency graph does not by itself prove that all dependencies are axiomatically acceptable or that the project builds.

The command documented by the agent is:

```sh
rh extract -index work/index -lean ../riemann-lean/lean -out work/index-exact -keep work/constants.jsonl.gz
```

This command presupposes that the Lean project is built sufficiently for `lake env lean` to import `Main`. It is not a substitute for that build.

## 6. Finding

The current architecture map is useful, but its evidential category must be named correctly. The available source-level map is a syntactic reconstruction of declaration relationships. The agent contains a second-stage method designed to recover dependencies from the elaborated Lean environment. That second-stage result is the appropriate object for testing whether our reconstructed route matches the dependencies of the actual proof terms.

This is a refinement of the verification question, not a finding against the proof. The distinction prevents us from treating a sophisticated source map as though it were already a completed formal dependency audit.

**Current conclusion:** We understand how the project intends to move from a syntactic dependency graph to an exact declaration graph. We do not yet possess the extracted exact graph for this release, because the full build required to produce it is still an open gate.

**Next investigation:** Compare the extracted exact closure of `riemannHypothesis` with the source-level map, once the pinned build and extraction have actually run.
