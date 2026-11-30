# Independent project maintenance

Rhyne maintains development, issue tracking and releases at
[rhyne1012/openvsp-mcp](https://github.com/rhyne1012/openvsp-mcp).
The project originated from Three Little Birds' OpenVSP MCP implementation;
its Git history and MIT copyright/license notice are preserved. Subsequent
contributions carry an additional Rhyne copyright notice.

Repository ownership and maintenance are distinct from GitHub's fork-network
relationship. Before changing that relationship, retain a verified Git mirror
and bundle, release notes and assets, and exported GitHub metadata. An exported
PR or issue record is a historical archive; it does not recreate GitHub IDs,
stars, subscriptions or original review links. GitHub does not expose stored
secret values for backup.

Historical release notes below describe the repository at the time of each
change. Existing version tags and release assets remain immutable. Documentation
and maintainer metadata changes do not replace an installed MCP runtime.

---

# OpenVSP 3.57.1 compatibility (0.11.0)

- Enable analysis descriptions for exactly 3.57.1 and add its Ubuntu 24.04 build and
  coefficient baseline. Earlier builds, tolerance, tools and schemas are unchanged.
- Write native numbers in scientific notation, fixing lost digits and false
  "CSV numeric data differs" failures for small values.
- Installing a different package changes its fingerprint: finish or resume existing
  batches with their original runtime. This source update does not switch an active
  runtime, edit client registration, or create a GitHub Release.

See [audit and validation](validation-0.11.md).

---

# OpenVSP 3.55.0 compatibility and MCP health (0.9.0)

- Audit the tagged native API and enable analysis descriptions for exactly 3.55.0.
- Add a separately validated Ubuntu 24.04 build and coefficient baseline without
  changing the existing 1e-8 absolute regression tolerance.
- Apply shared CPU admission and bounded queue waits to native metadata/health
  probes; leave capability cache hits free of native resource acquisition.
- Include device and change time in capability cache identity; derive supported
  version pairs from the build registry to prevent matrix drift.
- Preserve the 16 public tools, schema contracts and supported REST dependencies.
  Modernize MIT license packaging metadata to eliminate the deprecated TOML table.

See [source/API audit](api-audit-0.9.md) and [validation](validation-0.9.md).
Installing a different package changes its fingerprint: finish or resume existing
batches with their original runtime. This source update does not switch an active
runtime, edit MCP client registration, delete old releases, or create a GitHub Release.

---

# Tool metadata and schema documentation (0.7.0)

- Expand descriptions for the existing 16 tools with selection guidance, side
  effects, artifacts and sibling boundaries. Document the existing nested request
  fields, units, defaults and limits; retain every validation and serialization rule.
- Add MCP annotations based on actual script, process, file and job-state effects.
  Add descriptions to already typed response fields without tightening dynamic outputs.
- Preserve native commands, geometry/result handling, CPU/timeout/retry behavior,
  dependencies, tool names and count. The existing package-identity check remains:
  use the original runtime to resume batches created before this update.

See [metadata details and verification](metadata-0.7.md). This source version update
does not itself switch any installed MCP runtime or create a GitHub Release.

---

# Multi-case analysis and CPU allocation (0.6.0)

- Add five batch tools for submit, status, cancel, explicit resume and CSV/JSON
  export; preserve the 11 existing tools and sequential sweep.
- Isolate each case's typed parameter edits and flight/solver settings; share a
  process-local CPU budget across batch and direct native operations.
- Persist atomic manifests, OS runner ownership, attempt history and original
  successful artifacts. Resume verifies source/snapshot, configuration, package,
  executable identities and saved successful output hashes.
- Support stop/continue on case failure, selected-case cancellation and normal
  server-shutdown cleanup. No automatic retry after restart or disconnection.
- Include two public native smoke models and a reproducible 1×4/2×2/4×1
  throughput/RSS comparison with coefficient agreement and thread-count checks.

See the [batch guide](batch-0.6.md). `OPENVSP_CPU_BUDGET` is a new per-process
admission limit; oversized native requests now fail with configuration guidance.
Sensitivity/control-effectiveness calculations remain a separately validated
follow-up. This change does not publish a Release or update an active runtime.

---

# API and connection improvements (0.5.0)

- Correct native input limits; add FixedWakeFlag and GMRES mapping; explicitly
  select geometry sets and steady mode; verify the written solver inputs.
- Add native capability/analysis/parameter queries, typed parameter edits, and
  bounded saved-result/log reads through MCP, Python and REST.
- Keep MCP responsive with bounded worker execution and POSIX cancellation cleanup.
- Reject malformed polar/history data; preserve requested versus effective values.
- Cache immutable identity and empty-model capabilities; record phase timings.

See [the pinned API audit](api-audit-0.5.md) and [runtime notes](runtime-0.5.md).
Existing interfaces remain; formerly accepted out-of-range inputs now fail early.
Expanded batch execution follows in 0.6.0; aerodynamic derivatives remain a
separate follow-up. Merging this version did not deploy an active runtime or
create a tag/Release.

---

# Workflow and health improvements (0.4.0)

Baseline: fork main `f46a872a0d59b8d56cc6756323acc9074b1583af` (0.3.0).

## Changes

- Real health probes replace path-only readiness. CLI, REST and MCP expose package,
  MCP SDK, binary versions and a deterministic package-content fingerprint. MCP
  initialization reports the package version instead of the SDK version.
- Creation no longer requires a preexisting model. The bundled template recreates
  the four-component regression aircraft; custom creation accepts trusted scripts.
- Preview exports persistent SVG/STL from a copy. Preflight checks the actual loaded
  model's thick/thin sets, including empty sets and overlapping members. Runs use
  preflight before the Analysis API. Unit references and missing unit conventions
  are reported explicitly without changing values.
- Sequential sweeps accept 1–25 explicit conditions, share one source snapshot,
  have a total time budget and preserve partial results on later failure.
- History diagnostics expose last-step coefficient changes and trailing ranges.
  They always distinguish completed execution from unassessed convergence; there
  is no automatic mesh-convergence or aerodynamic-accuracy PASS.
- The optional POSIX installer stages and probes a new environment before switching
  a symlink. Failed installs/probes leave the previous selection intact. No Codex
  configuration or cloud housekeeping is performed.

## Compatibility notes

Existing inspect/modify/single-run calls remain available. New preflight rejects
identical, missing, empty or overlapping selected sets that were previously passed
through to the solver. `length_unit` documents units only and performs no conversion.
Sweep `conditions` are independent complete settings; the single-run `analysis`
and `run_vspaero` fields are not accepted at the batch level.

HTTP MCP now defaults to `127.0.0.1`. REST `/health` returns 503 when the executable
or API probes fail. Neither interface adds authentication.

VSPAERO 7.2.2 prints its valid `-version` response with exit code 1 on the verified
installation. Only the exact version-only stdout with empty stderr permits that
exit status in the health probe. Formal analysis execution still requires exit 0,
API success, the unique completion marker and all original artifact/polar checks.

## Verification (2026-09-19)

- 59 automated tests pass locally; Ruff passes. Tests include actual MCP transport,
  structured output, readiness failures, invalid sets, incomplete previews,
  source preservation, sweep partial results and failed-install rollback.
- macOS Apple Silicon, Python 3.13.5, MCP SDK 1.30.0, OpenVSP 3.51.3 and VSPAERO
  7.2.2: all eight MCP tools exercised through real stdio. Invalid geometry sets
  (absent, empty, overlapping) were rejected before solver artifacts were created.
- The wheel was installed into an independent staged environment. Its package
  fingerprint matched the tested source, and the full native smoke passed again
  from outside the checkout with Python isolated mode. A real failed candidate
  install left the previously selected environment unchanged.
- A single alpha 3 solve and alpha 0/3 sweep produced these repeatable values:

| Alpha (deg) | CLtot | CDtot |
| --- | --- | --- |
| 0 | -0.015953738891 | 0.009436764098 |
| 3 | 0.233342828966 | 0.009594823037 |

The alpha 3 result matches the 0.3.0 regression. The history contains 30 iterations;
its diagnostic reports are not a convergence or physical-accuracy assessment.
The full smoke saves local model, preview, request, log and coefficient evidence.
Native solver evidence is not uploaded automatically to GitHub.

## Remaining work

Windows/Linux native integration, additional OpenVSP version pairs, intersection
and mesh-quality checks, and user-defined mesh/wake convergence studies remain
separate tasks. Source preservation does not constrain arbitrary trusted script I/O.

---

# First maintenance pass (0.3.0)

Baseline: upstream commit `0982c71cb196611da3dd01cad43950469106b2bf`.

## Problems fixed

1. **Successful scripts reported as failures.** On the tested macOS installation,
   `void main()` produced varying nonzero process statuses on successful scripts.
   Generated scripts now use `int main()` and explicit returns. No arbitrary
   nonzero exit codes are allowlisted. API errors and a per-run completion marker
   are checked in addition to the process status.
2. **Incorrect solver invocation.** The old wrapper passed a `.vsp3` directly to
   the VSPAERO executable. The new path calls `VSPAEROComputeGeometry`, followed by
   `VSPAEROSweep`, and uses explicit single-point inputs for both analyses.
3. **Returned paths disappeared.** Scripts formerly lived in a deleted temporary
   directory. Persistent, unique run directories now preserve input snapshots,
   scripts, models, logs, solver files and a status manifest.
4. **Inspection saved the source.** The old inspect path reused the modification
   script. Inspection now reads XML directly and counts only `Vehicle/Geom`
   components, avoiding nested internal `Geom` nodes.
5. **Unverifiable success.** Missing/empty files, missing completion markers,
   invalid polar rows, mismatched conditions, and API failures are rejected.
   Failed edits leave the original input intact. A concurrent source change is
   detected before a successful edit replaces the original.
6. **MCP dependency drift.** Retain the pre-existing local `mcp<2` adjustment;
   FastMCP 2.x migration is a separate task. Generated egg-info and build products
   are excluded from version control.

## Migration from 0.2.0

- `openvsp.modify` retains in-place semantics after validation.
- `openvsp.run_vspaero` now preserves its source. Use the returned `geometry_path`
  for the edited analysis model, or call modify first to update your source.
- Solver output is in a unique run directory, rather than a guessed relative
  `case.adb` path. Use the returned paths.
- `case_name` is now a short name, not a filesystem path. Use `output_dir` to choose
  the destination. Unknown request/analysis fields and non-finite inputs fail
  validation instead of silently falling back to defaults.
- Analysis defaults are documented in README; users should set model-specific
  reference area, span, chord, center of gravity and geometry sets explicitly.
- OpenVSP 3.51.3 / VSPAERO 7.2.2 is the verified target for this maintenance pass.
  Older analysis schemas need explicit compatibility work.

## Regression evidence

Verified on 2026-09-19 using macOS Apple Silicon, Python 3.12 and MCP SDK 1.30.0.
All 37 automated tests and `ruff check .` passed locally. GitHub Actions is enabled
for ongoing pull-request checks. The real MCP stdio smoke exercised all three
tools and the API-error path:

| Condition/result | Value |
| --- | --- |
| Mach / alpha / beta | 0.1 / 3 degrees / 0 degrees |
| Sref / bref / cref | 12 / 10 / 1.2444444444 |
| Reynolds number | 2,900,000 |
| CLtot | 0.233342828966 |
| CDtot | 0.009594823037 |

These numbers are a workflow regression only. No aerodynamic convergence or
accuracy claim is made. Tests also cover missing artifacts, stale external files,
nonzero exit codes, missing binaries, invalid inputs and timeout termination.

## Follow-up status after 0.4.0

Model creation, multi-condition sweeps, geometric-set checks and preview generation
are implemented in 0.4.0 above. Native compatibility beyond the tested Mac/version
pair and mesh/wake convergence studies remain open.

For each issue, record the OpenVSP/VSPAERO versions, a minimal model or build
script, the MCP request, expected behavior, and the run manifest/logs. Review
machine-specific paths and model contents before posting run artifacts publicly.
