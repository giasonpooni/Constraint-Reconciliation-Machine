# Constraint Reconciliation Machine

**Reconcile a candidate estimate against declared exact affine constraints, retaining the original state and correction diagnostics.**

[Run](#run) · [Contract](docs/AFFINE_EXACT.md) · [Limits](#scope-and-mandate) · [Research profile](#research-profile)

## Organization

**Notation Systems Inc** is the parent organization: a scientific computing and systems engineering company developing computational instruments, software and interactive environments for understanding and building physical and virtual systems.

The company's development direction connects measurement, state estimation and sensor fusion, scientific modelling, simulation and execution, from materials and machines to interactive worlds.

| Division | Focus |
| --- | --- |
| **Notations Gaming** | Games, graphics, world building, interactive environments and gameplay simulation. |
| **Notations Manufacturing** | Design, machinery integration, process development, fabrication and production systems. |
| **Notations Laboratories** | Research and experimental validation in scientific computing, measurement, physics and chemistry modelling, materials and simulation. |

**Repository role:** Constraint Based State Reconciliation contributes a bounded affine constraint reconciliation instrument to **Notations Laboratories**. It supports broader modelling and state estimation development by retaining corrections, uncertainty and diagnostics. Declared constraints need supporting evidence; a reconciled state does not establish physical validity or authorize execution.

## Instrument role

**Frontier Tooling and Instrumentation for Digital Futures.** We develop computational instruments and operational tooling connecting scientific methods, specialized computation and human expertise.

[Notations Systems Terminal](https://github.com/atomtrapping/Notations-Systems-Terminal) composes supported investigations without absorbing this kernel. State estimation, constraint declaration, evidence admission and verification remain separate responsibilities. Notations Gaming develops interactive worlds, simulation technology and digital IP with separate creative state and approval. [Current organization](#organization).

## Current status

One executable bounded reference operation: **`cbsr.affine-exact.v1`**. A standard-library Python kernel reconciles a supplied estimate and full covariance against explicitly declared exact linear equalities. Its replayable receipt retains correction, pre/post residuals and covariance, feasibility, conditioning and a declared normalized-residual hold policy. It is not a general fusion engine, arbitrary compiler or plant model.

## Reconciliation workflow

```mermaid
flowchart TD
    Candidate["Candidate state and full P"] --> Kernel["Exact-affine reconciliation"]
    Law["Declared exact C x = d"] --> Kernel
    Policy["Explicit hold threshold"] --> Kernel
    Candidate --> Retained["Original candidate retained"]
    Kernel --> Accepted["Accepted: corrected state and P"]
    Kernel --> Held["Held or refused: no correction"]
    Accepted --> Receipt["Replayable receipt"]
    Held --> Receipt
    Retained --> Receipt
```

Solid arrows show the local operation. An accepted receipt does not prove the law physically true. The original candidate remains visible; execution, numerical result and output state have distinct identities.

## Run

```sh
python -m pip install -e '.[test]'
python -m cbsr < examples/affine_exact.json
python -m pytest -q
```

The fixture reconciles `[62, 41]` kg with covariance `diag(4, 4)` against `x_1 + x_2 = 100` kg. It returns `[60.5, 39.5]`, covariance `[[2, -2], [-2, 2]]`, correction `[-1.5, -1.5]` and normalized residual `1.125`.

Exit codes: `0` accepted; `3` held/refused with a stdout receipt; `2` malformed contract with a stderr error. Consumers must inspect status.

```python
from cbsr import reconcile_affine_exact

receipt = reconcile_affine_exact(request)  # examples/affine_exact.json
if receipt["status"] == "accepted":
    estimate = receipt["reconciled"]["estimate"]
```

See [the operation contract](docs/AFFINE_EXACT.md) for exact arithmetic versus encoded-output guarantees.

## Scope and mandate

> projection enforces declared constraints. it does not invent them.

A constraint declaration remains distinguishable from evidence supporting it. Satisfaction alone establishes neither physical validity, measurement accuracy nor stability.

Only exact affine declarations are implemented. Uncertain coefficients/right-hand sides, inequalities, nonlinear reconciliation, automatic constraint discovery, clock/frame conversion, acquisition, admission and stability certification are unsupported. Unknown cross-covariance is refused; a complete matrix and explicit policy are required.

The kernel uses exact rational arithmetic over strictly typed finite binary64 inputs, limited to 16 state coordinates and 16 constraint rows. It does not coerce booleans/strings, symmetrize covariance, clip eigenvalues, add jitter or infer independence. Nonzero uncertainty lost during float output encoding is refused. Exact nullspaces remain distinct from numerical underflow.

`affine-uncertain-reconciliation` and `nonlinear-local-reconciliation` are proposed names, not executable operations.

## Relationship to the instrumentation stack

Data Intake retains source material. GSIE supplies candidate estimates. CBSR applies declared reconciliation. Compute Runtime and NET coordinate supported execution/inspection; SET owns separate evaluation; ESM/State Ledger governs evidence admission; visualization projects supplied state.

A caller can supply an upstream ID and SHA-256. Retaining that claim does not authenticate unseen source bytes. Replay/admission verification remains with the caller and evidence system. These role boundaries do not establish live adapters.

## Identity and compatibility

Current repository: `Notations-State-Recompiler`. Former names include `Constraint-Based-State-Reconciliation` and `Lattice-Calibration-Module`. Existing `cbsr`, `invariant-corpus-v1`, `lattice.constraints`, `var.local-estimate`, corpus citation, NET / `net` / `ciw` and historical pins remain intact.

## Research profile

**Question:** when does enforcing a declared constraint improve an estimate, and when must correction be held? The exact-affine specimen makes covariance effects, residuals, singular directions and representation limits explicit.

Compare reference behavior and counterexamples before performance. An affine tangent constraint must not silently become a global nonlinear constraint. Test reductions and compositions against the same law, covariance, boundary conditions and acceptance rule. Cross-provider agreement does not establish that the physical law is appropriate.

[Historical research protocol](https://github.com/atomtrapping/Notations-Systems-Terminal/blob/b41b84922d4963a9206202029afd1e78b9451f9c/RESEARCH_PROGRAMME.md). New language/CUDA backends and automated telemetry require separate implementation. This documentation changes no runtime, tests, licence, permissions or release state and reports no new qualification.

## Repository contents

- [Executable contract](docs/AFFINE_EXACT.md)
- [Runnable fixture](examples/affine_exact.json)
- [Pinned validation sources](validation/cross-instrument-pins.json)
- [Invariant corpus](validation/invariant-corpus-v1.json)
- [Corpus interpretation](docs/invariant-corpus-cite-v1.md)
- [License](LICENSE)

## Cross-instrument validation

The suite compares pinned FSRT mass-balance and camera/gauge kernels on the same declared affine systems. It also compares a tangent law with GTE's Jacobian at an on-circle basepoint, checking that the tangent line is not promoted to a global circle constraint.

```sh
CBSR_FSRT_REPO=/absolute/path/to/pinned-fsrt \
CBSR_GTE_REPO=/absolute/path/to/pinned-gte \
python -m pytest -q
```

The four comparisons skip without paths. When supplied, wrong revisions, tracked modifications or fixture hashes fail. Existing hosted CI checks out both pins; this does not claim either provider's full suite is green. Implementations are not copied into this package.
