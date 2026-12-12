# THE NEW WITNESS

## INVESTIGATION 042 — SUPPLEMENTAL VERIFICATION RECORD 042-RH-23

# The Verification Gate: Full Build, Transitive Axioms, and Independent Kernel Replay

Scope restriction: This record addresses only the three outstanding verification checks named in the repository status. It does not extend the mathematical architecture investigation.

Repository under examination: `tamnd/riemann-lean`

Pinned source revision:
`54f24d40f22dda515b978dfacfb3164991d30317`

Repository commit date: 2026-11-25

Files inspected at the pinned revision:
- `README.md`
- `docs/BUILD.md`
- `docs/SCAN.md`
- `lean/lean-toolchain`
- `lean/lakefile.toml`
- `.github/workflows/build-small.yml`
- `.github/workflows/scan.yml`
- `.github/workflows/source.yml`
- `scripts/scan.sh`

GitHub evidence inspected:
- commit check-runs for the pinned SHA;
- workflow runs associated with the pinned SHA;
- repository Actions run history.

Verification boundary: This is a direct audit of the repository's published instructions and recorded CI evidence. No Lean build, axiom command, or independent kernel replay was executed in this investigation.

---

## 1. The repository's three outstanding checks are real and distinct

The README lists the following status:

| Check | Repository status |
|---|---|
| Full build with pinned toolchain | Not done |
| `#print axioms riemannHypothesis` | Not done |
| Replay in a second kernel | Not done |

The README explicitly says that until these checks pass, the result should be treated as a claim.

That statement controls this investigation. A source-level reading, a text scan, or a successful CI check of a different task cannot replace these three checks.

## 2. The exact full-build environment

The pinned source specifies:

- Lean: `leanprover/lean4:v4.33.1`;
- Mathlib revision: `0df444a360eaa60ab8c11dca51a86af692955474`;
- source directory: `lean/src`;
- project configuration: `lean/lakefile.toml`.

The documented sequence is:

```sh
cd lean
lake exe cache get
lake build Statements
lake build
```

The first two build commands are preparatory or partial checks. The final `lake build` is the full project build.

The repository estimates:
- approximately 17.4 million lines;
- 175,187 Lean files;
- 5–10 hours on 64 cores;
- 2–4 days on 8 cores;
- approximately 2–6 GB per Lean process;
- 20–50 GB for the `.lake` directory including Mathlib.

The repository labels these figures as estimates, not measured results.

## 3. What the existing GitHub workflows actually test

The workflow directory at the pinned revision contains three workflows.

### 3.1 `build-small.yml`

This workflow runs only:

```sh
lake exe cache get
lake build Statements
```

It has a 60-minute timeout on `ubuntu-latest`.

Its triggers are:
- manual `workflow_dispatch`;
- pull requests that change the Lake configuration, toolchain, or this workflow.

It does not run the full `lake build`.

The repository's own `docs/BUILD.md` says the standard GitHub runners cannot perform the full build.

### 3.2 `scan.yml`

This workflow runs:
- the escape-hatch text scan;
- a GitHub Actions workflow audit.

It does not compile the Lean project and does not print theorem axioms.

### 3.3 `source.yml`

This workflow checks:
- hashes of the files against the manifest;
- that the Lean tree contains exactly the manifested files;
- on scheduled/manual runs, that the upstream release is unchanged.

It verifies source identity, not mathematical proof compilation.

## 4. Recorded CI evidence at the pinned revision

The GitHub commit check-runs for SHA `54f24d40f22dda515b978dfacfb3164991d30317` include successful source-identity checks and the escape-hatch scan.

The corresponding recorded workflow runs include:
- `source`, successful;
- `scan`, successful.

The recorded run history inspected contains no `build-small` run for this revision and no full-build workflow.

The successful checks therefore establish useful but narrower facts:

1. The source tree matches its release manifest.
2. The scheduled upstream comparison succeeded.
3. The text scan succeeded.
4. The workflow audit succeeded.

They do not establish that Lean compiled the theorem declarations.

The source and scan workflow runs are available here:

- https://github.com/tamnd/riemann-lean/actions/runs/47748917132
- https://github.com/tamnd/riemann-lean/actions/runs/45568649875

The small-build workflow definition is here:

- https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/.github/workflows/build-small.yml

## 5. The axiom report must follow a successful full build

The repository's prescribed axiom script is:

```lean
import Main
#print axioms riemannHypothesis
#print axioms riemannZeta_eq_zero_re
#print axioms LFunction_ne_zero_of_half_lt_re
#print axioms LFunction_eq_zero_re
#print axioms LFunction_eq_zero_re_of_isPrimitive
```

It is run in the configured project environment with:

```sh
lake env lean /tmp/Axioms.lean
```

The repository identifies the expected foundational axiom set as:

- `propext`;
- `Classical.choice`;
- `Quot.sound`.

Any additional axiom, especially `sorryAx`, would be a failure of the stated trust criterion.

### Current result

**No axiom report has been produced.**

It would be incorrect to infer the expected axiom set from the text scan. The scan itself says that textual absence of escape-hatch patterns cannot establish absence of transitive axioms.

The transitive axiom report remains blocked until the pinned project has been built and the commands above have actually been run.

## 6. Independent kernel replay must follow the build and axiom report

The repository's `docs/SCAN.md` identifies a second-kernel replay, for example with `lean4checker`, as the other check needed to settle the trust question.

The purpose is different from the ordinary build:

- the ordinary Lean build checks the source in the configured Lean environment;
- `#print axioms` reports the transitive axioms used by the selected declarations;
- an independent checker replays the compiled proof objects in a separate kernel-checking process.

A successful ordinary build alone does not provide the independent replay result.

### Current result

**No independent replay has been performed or reported in the inspected repository status.**

No checker output, replay log, or independently verified artifact was found in the evidence inspected for this record.

## 7. The dependency order is strict

These are not three interchangeable boxes.

[
oxed{	ext{Pinned full build}}
quadLongrightarrowquad
oxed{	ext{Transitive axiom report}}
quadLongrightarrowquad
oxed{	ext{Independent kernel replay}}
]

The build must first produce the compiled environment. The axiom report must then inspect the actual declarations in that environment. The independent replay must then check the resulting proof artifacts.

A failed build stops the sequence. A successful build does not imply a clean axiom report. A clean axiom report does not imply that an independent replay has succeeded.

## 8. Verification ledger — no inferred passes

| Verification item | Evidence required | Status at this record |
|---|---|---|
| Exact source revision | SHA and source manifest | Checked |
| Pinned Lean toolchain | `lean/lean-toolchain` | Identified |
| Pinned Mathlib revision | `lean/lakefile.toml` | Identified |
| Mathlib cache acquisition | Successful `lake exe cache get` log | Not established |
| Statements build | Successful `lake build Statements` log | Not established |
| Full build | Successful complete `lake build` log | Not done/reported |
| RH transitive axioms | Actual output of all five `#print axioms` commands | Not done |
| Independent replay | Checker version, command, target artifacts, successful output | Not done |

No result is promoted from “not established” to “passed” merely because related CI checks succeeded.

## 9. Exact next action — and the boundary of this record

The next operation is to run the pinned full build on a machine with sufficient time, memory, disk, and the exact Lean/Mathlib revisions.

The output needed for the next verification step is:
1. the exact source SHA;
2. Lean version;
3. Mathlib revision;
4. complete build command;
5. exit status;
6. complete build log, including any warnings or errors.

Only after a successful full build should the prescribed five-theorem axiom script be run. Only after the axiom output is recorded should the independent kernel replay be attempted.

This record does not claim that these operations have been performed. It does not claim that the RH proof has passed them.

**Stopping point:** This investigation ends at the verification gate. It does not proceed to further theorem architecture, new mathematical analogies, or additional proof claims.

---

## Source register

All source links below are pinned to `54f24d40f22dda515b978dfacfb3164991d30317`.

1. Repository status and theorem entry points:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/README.md

2. Full build and axiom instructions:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/docs/BUILD.md

3. Scan limitations and independent replay requirement:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/docs/SCAN.md

4. Lean toolchain:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/lean-toolchain

5. Lake project and Mathlib pin:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/lean/lakefile.toml

6. Small-build workflow:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/.github/workflows/build-small.yml

7. Escape-hatch scan workflow:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/.github/workflows/scan.yml

8. Source-identity workflow:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/.github/workflows/source.yml

9. Source scan script:
   https://github.com/tamnd/riemann-lean/blob/54f24d40f22dda515b978dfacfb3164991d30317/scripts/scan.sh

10. Source identity and upstream comparison run:
    https://github.com/tamnd/riemann-lean/actions/runs/47748917132

11. Escape-hatch scan run:
    https://github.com/tamnd/riemann-lean/actions/runs/45568649875

**Final boundary:** The repository's source-integrity and text-scan checks have successful CI evidence. The full build, transitive axiom report, and independent kernel replay remain unperformed/unreported. No claim of completed RH verification is made.
