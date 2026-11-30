# 0.11.0: OpenVSP 3.57.1 audit and validation

Verified 2026-12-01 on Ubuntu 24.04 x86_64, Python 3.12.3 and MCP SDK 1.30.0. The
official [download page](https://openvsp.org/download.php) listed 3.57.1 (2026-11-23)
as current. The package was extracted into a separate directory; the system
installation and the active MCP runtime were not replaced.

## Native identity

| Artifact | SHA-256 |
| --- | --- |
| OpenVSP-3.57.1-Ubuntu-24.04_amd64.deb | `53845765d0c3dfc04c7dc10bb73b13374478385efdc4850a6a1cf9879f488773` |
| vspscript | `8da1c2e58ce7b4f54af51eb51d6909d4d6074d3bcbd73d6f2fc401e8430759ac` |
| vspaero | `7ac021db3505a8da72f3aa15e008f7ba57b323b60631420cb56086623477039f` |

All files match the package's own md5sums. Hashes identify the downloaded files; they
are not a publisher signature. `vspaero -version` still reports 7.2.2.

## Changes since 3.55.0

Upstream made 969 commits across 3.56.0, 3.57.0 and 3.57.1. The parts this package
uses were compared between the two tags and, for queries, between the two binaries:

- The VSPAERO solver source (`src/vsp_aero`) is identical in both tags. Only the
  geometry and API layers changed.
- `GetAnalysisDoc`/`GetAnalysisInputDoc` still return strings, so exactly
  `OpenVSP 3.57.1` joins the description allowlist. 3.56.0 and 3.57.0 were not
  examined and stay guarded. All inputs of all 22 analyses have a description.
- `VSPAEROSweep` inputs are unchanged. `VSPAEROComputeGeometry` gains
  `CleanIntersectionsFlag`, `CleanIntersectionsLenRatio` and
  `MergeDegenTriRegionsFlag`, all off/unused by default. This wrapper does not set them.
- `ExecAnalysis` now reports an error when an analysis looks up an input it does not
  define. The typed workflows here do not trigger it.
- `FindContainers` lists more containers (45 instead of 32 for the sample aircraft) and
  geometries report more parameters. Select containers by name and index, as before.
- Names that moved, relevant to callers' own scripts: group `CpSlice` is now
  `CpSlice_<n>`, parameter `TE_Trim_AbsRel` is now `TE_Flap_AbsRel`, and the
  `GrowthRatio` input of the two meshing analyses is now `GrowRatio`.
- Upstream lists geometry changes that can alter existing models: wing blending with
  non-zero inboard dihedral, reversed propellers and feather/fold order, chevron
  amplitudes, and landing-gear knee axes. Check such models before relying on results.

## Results

The generated simple aircraft (Mach 0.1, Re 2,900,000, Vinf 34.03, Sref 12, bref 10,
cref 1.2444444444, Xcg 3, thick set 3, thin set 4) gave, over repeated solves and with
one or four threads:

| Alpha (degrees) | CLtot | CDtot |
| --- | --- | --- |
| 0 | -0.009798494470 | 0.014713219576 |
| 3 | 0.239303963962 | 0.014654218723 |

These equal the audited 3.55.0 Ubuntu values to every recorded digit, and the solver
geometry (`.vspgeom`), solver input and polar files are identical. Each baseline is
still tied to both executable hashes; the `1e-8` tolerance is unchanged.

CompGeom on six private aircraft models gave the same results in both versions (five
exactly, one within 4e-16 relative). Those models are not published.

- 299 tests passed with native and CAD options set, none skipped. FreeCAD 1.1.4
  reopened the CAD exports. The suite also passed against 3.55.0.
- `run_smoke.py`, `batch_smoke.py` and `smoke_geometry.py` passed over MCP stdio with
  `DISPLAY` and `WAYLAND_DISPLAY` unset.
- The wheel was installed in a fresh environment outside the checkout; health reported
  `tested_native_build=true`.

[Compact results](benchmarks/0.11.0-ubuntu-3571.json).

## Fixed: precision of small numbers

`geometry_analysis` in 0.10.0 could reject a valid CompGeom run with "CSV numeric data
differs". Native JSON numbers were written with 17 fixed decimals, so quantities near
1e-7 or smaller lost digits and no longer matched the native CSV; small values returned by
`query` and `set_parameters` were rounded the same way. They are now written in scientific
notation with 17 decimals. The failure depended on the model, not on the OpenVSP version:
four of the six private models hit it in both versions, and all six now pass in both. The
CSV comparison tolerance is unchanged.

## Scope

This is workflow regression evidence, not aerodynamic accuracy. macOS, Windows, Ubuntu
26.04 and SSH transport were not run on 3.57.1; the earlier builds remain listed.
Existing batches must be resumed with their original package and native identities.
