# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The release notes are assembled from the upstream source repositories:
DDFacet's `CHANGES.md` and commit history, killMS's commit history, and
`meerkat_imaging`'s pin commits on `main`.

## [Unreleased]

## [0.3.43] - 2026-12-29

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.35` → `v0.16.35`.
- killMS `ghcr.io/tmolteno/killms:v3.15.43` → `v3.15.43`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.35`.

### killMS

- Unchanged at `v3.15.43`.

### Cab changes (meerkat_imaging)

meerkat_imaging `5d8fd6c` → `0daf46a`:

- DDFacet memory model refitted on sweep + pipeline rows (#78) (`2d1b4f3`)

### Packaging

- Package version bumped from `0.3.42` to `0.3.43`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.42] - 2026-12-22

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.34` → `v0.16.35`.
- killMS `ghcr.io/tmolteno/killms:v3.15.42` → `v3.15.43`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.35` (2026-12-22)
- pins: ddfacet-degrid =0.16.31 (published from tmolteno/ddfacet-degrid) (`efe882de`)
- Freq-DegridFallback error: suppress only for a model with no components (#198) (`a80776d1`)
- pins: ddfacet-degrid =0.16.34 again (reverts efe882de) (`9822e2ce`)
- pins: ddfacet-degrid =0.16.35 (published from tmolteno/ddfacet-degrid) (`f188e9a4`)

### killMS

#### `v3.15.43` (2026-12-22)
- PredictBasisPerChanFallback fires when there is no model basis (#78) (`a696947`)
- pins: ddfacet-degrid =0.16.35 (published from tmolteno/ddfacet-degrid) (`4d7dc60`)

### Cab changes (meerkat_imaging)

meerkat_imaging `41f1f89` → `5d8fd6c`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.41` to `0.3.42`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.41] - 2026-12-21

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.34` → `v0.16.34`.
- killMS `ghcr.io/tmolteno/killms:v3.15.42` → `v3.15.42`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.34`.

### killMS

- Unchanged at `v3.15.42`.

### Cab changes (meerkat_imaging)

meerkat_imaging `03e01ab` → `41f1f89`:

- #57: opt-in final source re-clean with the HMP island refit (IslandRefit 1, Damp 10, FitMask 3) on the no-peel route (`3211357`)

### Packaging

- Package version bumped from `0.3.40` to `0.3.41`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.40] - 2026-12-19

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.33` → `v0.16.34`.
- killMS `ghcr.io/tmolteno/killms:v3.15.41` → `v3.15.42`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.34` (2026-12-19)
- pins: ddfacet-degrid =0.16.31 (published from tmolteno/ddfacet-degrid) (`8a670c74`)
- HMP island refit: opt-in IslandRefitNegShrink and IslandRefitDamp regularisation, negative-flux report (`36ac5c0c`)
- HMP island refit: opt-in IslandRefitFitMask restricts the misfit to the island's own mask (`ff62e052`)
- pins: ddfacet-degrid =0.16.33 again (reverts 8a670c74) (`33564543`)
- CHANGES: the island-refit regularisation options (#197), defaults off (`174cd429`)
- pins: ddfacet-degrid =0.16.34 (published from tmolteno/ddfacet-degrid) (`c7150069`)

### killMS

#### `v3.15.42` (2026-12-19)
- pins: ddfacet-degrid =0.16.34 (published from tmolteno/ddfacet-degrid) (`86c163b`)

### Cab changes (meerkat_imaging)

meerkat_imaging `f5426ba` → `03e01ab`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.39` to `0.3.40`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.39] - 2026-12-18

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.33` → `v0.16.33`.
- killMS `ghcr.io/tmolteno/killms:v3.15.41` → `v3.15.41`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.33`.

### killMS

- Unchanged at `v3.15.41`.

### Cab changes (meerkat_imaging)

meerkat_imaging `291289c` → `f5426ba`:

- #78: ChanStep > 1 in the DDFacet memory planner is an explicit opt-in (`cb79b29`)
- #78: refit the DDFacet memory model on v0.16.33 (form E) (`6be4a78`)
- #78: low-memory planner options off by default in both planners (`f5426ba`)

### Packaging

- Package version bumped from `0.3.38` to `0.3.39`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.38] - 2026-12-16

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.32` → `v0.16.33`.
- killMS `ghcr.io/tmolteno/killms:v3.15.40` → `v3.15.41`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.33` (2026-12-16)
- pins: ddfacet-degrid =0.16.31 (published from tmolteno/ddfacet-degrid) (`a51ea98a`)
- pins: ddfacet-degrid back to =0.16.32 (reverts a51ea98a) (`a3bc3f97`)
- HMP: optional island refit after each minor cycle (meerkat_imaging#57) (`cf59a323`)
- CHANGES: the optional HMP island refit (#196) and the ddfacet-degrid pin fix (#195) (`1e7019ff`)
- pins: ddfacet-degrid =0.16.33 (published from tmolteno/ddfacet-degrid) (`6d215850`)

### killMS

#### `v3.15.41` (2026-12-16)
- Predict at the model's own degrid band count, not --NChanSols (meerkat_imaging#57) (`65c7fd7`)
- CHANGELOG: the predict uses the model's own degrid band count (#76) (`e7f803e`)
- pins: ddfacet-degrid =0.16.33 (published from tmolteno/ddfacet-degrid) (`3987ceb`)

### Cab changes (meerkat_imaging)

meerkat_imaging `59cb2cd` → `291289c`:

- fix: #73 mad-flag backend resolves when the plan is skipped; #72 auto-facet guards the catalogue's brightest source (`d047ea6`)

### Packaging

- Package version bumped from `0.3.37` to `0.3.38`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.37] - 2026-12-11

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.32` → `v0.16.32`.
- killMS `ghcr.io/tmolteno/killms:v3.15.40` → `v3.15.40`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.32`.

### killMS

- Unchanged at `v3.15.40`.

### Cab changes (meerkat_imaging)

meerkat_imaging `ddea599` → `59cb2cd`:

- phase E (57): DegridFallback and PredictBasisPerChanFallback in the cab schemas; the di1 (basis in the DI steps) and di0 (control) fast wrappers (`f31dbe9`)

### Packaging

- Package version bumped from `0.3.36` to `0.3.37`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.36] - 2026-12-10

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.31` → `v0.16.32`.
- killMS `ghcr.io/tmolteno/killms:v3.15.39` → `v3.15.40`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.32` (2026-12-10)
- Freq-DegridFallback: error makes a basis-predict fallback raise instead of logging; the degrid mode is logged when it changes (meerkat_imaging#57) (`97f3d1c9`)
- pins: ddfacet-degrid =0.16.32 (published from tmolteno/ddfacet-degrid) (`8f7d9c36`)

### killMS

#### `v3.15.40` (2026-12-10)
- PredictBasisPerChanFallback: error makes a per-channel basis fallback raise instead of logging (meerkat_imaging#57) (`0e6cae3`)
- test: the TestBasisGridParity fallback stub sets GD (`0e55865`)
- pins: ddfacet-degrid =0.16.32 (published from tmolteno/ddfacet-degrid) (`3a44502`)

### Cab changes (meerkat_imaging)

meerkat_imaging `334b0a1` → `ddea599`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.35` to `0.3.36`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.35] - 2026-12-09

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.30` → `v0.16.31`.
- killMS `ghcr.io/tmolteno/killms:v3.15.38` → `v3.15.39`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.31` (2026-12-09)
- rust/Cargo.lock: ddfacet-degrid 0.16.30 -- the release commit c892be82 missed the workspace lock (`64e9d417`)
- the degrid kernel crate lives in tmolteno/ddfacet-degrid now (`cff9afb0`)
- TestCrateVersion: the pin lag between invoke bump and invoke release is expected (`a43413d2`)
- the Python-free core moved to ddfacet-degrid; this tree keeps the pyo3 layer (v0.16.31) (`5de0f644`)
- documented: the v0.16.30 image's gridding output is not bit-identical to v0.16.29's at float32 epsilon; accepted, with the A/B evidence and the release-flow lesson (`b58a698f`)

### killMS

#### `v3.15.39` (2026-12-09)
- rust/native: the degrid kernel crate's home is tmolteno/ddfacet-degrid (public) (`8f431d0`)
- pins: ddfacet-degrid =0.16.31 -- the kernel must be the one the FROMed DDFacet shipped (`68e355b`)

### Cab changes (meerkat_imaging)

meerkat_imaging `fd4613a` → `334b0a1`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.34` to `0.3.35`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.34] - 2026-12-09

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.29` → `v0.16.30`.
- killMS `ghcr.io/tmolteno/killms:v3.15.37` → `v3.15.38`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.30` (2026-12-09)
- degrid: the kernel is the ddfacet-degrid crate; the C-ABI capsules are gone (#191) (`8ba00aea`)

### killMS

#### `v3.15.38` (2026-12-09)
- predict: the model kernel links ddfacet-degrid; the C-ABI capsules are gone (DDFacet#191) (`9627540`)
- tests: the TestBasisGridParity fixes stayed out of 9627540 -- needs_v3 leftover, and the per-band weights refusal rebuilt for the crate kernel (dropped rows, real slots, the kernel's 'channels' message) (`67201c0`)

### Cab changes (meerkat_imaging)

meerkat_imaging `6b771bd` → `fd4613a`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.33` to `0.3.34`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.33] - 2026-12-08

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.28` → `v0.16.29`.
- killMS `ghcr.io/tmolteno/killms:v3.15.36` → `v3.15.37`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.29` (2026-12-08)
- predict: per-channel spectral-basis degrid and beam frequency interpolation (meerkat_imaging#52 prototype) (`2660c9ff`)
- tests: _degrid_build / _modelGrid_for with a spectral-basis model (meerkat_imaging#52) (`a4767997`)

### killMS

#### `v3.15.37` (2026-12-08)
- predict: per-channel basis predict and beam frequency interpolation (meerkat_imaging#52 prototype) (`7f538f8`)
- rust: clippy fixes in the #52 prototype tests (useless_vec, manual_div_ceil; cargo clippy --all-targets -D warnings, rust 1.100) (`22e0394`)

### Cab changes (meerkat_imaging)

meerkat_imaging `c21ec15` → `6b771bd`:

- cabs: DDFacet Freq.DegridMode / Beam.FreqInterp and killMS PredictBasisPerChan / FreqInterp inputs (#52) (`2dac273`)

### Packaging

- Package version bumped from `0.3.32` to `0.3.33`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.32] - 2026-12-08

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.27` → `v0.16.28`.
- killMS `ghcr.io/tmolteno/killms:v3.15.35` → `v3.15.36`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.28` (2026-12-08)
- fix: HMP alpha-basis band response is the linear band mean (DDFacet#119); zero-weight bands no longer divide by zero (`611f552a`)
- tools: run_local_tests.sh must not shadow venv packages, and DDF_TEST_TMP falls back when ~/tmp is read-only (`8944ba5e`)
- remove: [Freq] FMinMHz/FMaxMHz -- the band override crashed on MS channels outside it (meerkat_imaging#47) (`ee817804`)
- deps: PyBDSF pin 45dd35ec -> a514760d (DDFacet#188); upstream PyBDSF#406 carries #187's fix, gausfit-edge patch dropped (`82077aad`)
- image: drop unused casacore measures data (DDFacet#168) -- keep TAI_UTC + Observatories (`981d0289`)
- docs: free-threaded CPython 3.14t dependency audit (DDFacet#117); CHANGES for #188/#168/#117 (`5b44857d`)
- docs: commit TODO.md -- the list the Dockerfile's TODO references point at (DDFacet#168) (`0c87b927`)
- test: re-record TestHMPFluxMeasure's aarch64 alpha-PI golden for DDFacet#119 (`de802a5c`)
- docs: CHANGES -- the release heading comes from invoke bump, not the #119 entry (the Unreleased section now holds #119, meerkat_imaging#47, #188, #168 and #117) (`2c3fd5e3`)
- image: drop DDFacet#40's area_polygon build check -- PyBDSF a514760d (DDFacet#188) removed it (`d951574d`)

### killMS

#### `v3.15.36` (2026-12-08)
- Rebuilt on DDFacet `v0.16.28`; no source changes.

### Cab changes (meerkat_imaging)

meerkat_imaging `07bda5c` → `c21ec15`:

- cabs: drop [Freq] FMinMHz/FMaxMHz from the ddfacet schema (meerkat_imaging#47); handover (`3bc6c52`)
- killMS#70 close-out: the basis solve charges one cube of predict residue, and the band-vs-basis whole-solve timing is measured (`4ad2207`)

### Packaging

- Package version bumped from `0.3.31` to `0.3.32`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.31] - 2026-12-03

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.26` → `v0.16.27`.
- killMS `ghcr.io/tmolteno/killms:v3.15.34` → `v3.15.35`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.27` (2026-12-03)
- lock: dask-ms-2 0.2.38 (uv lock --check green; full suite left to the release cadence) (`cb7d5e05`)
- fix: raw strings for regexes/docstrings (SyntaxWarning: invalid escape sequence) (`622f6e97`)
- lock: casacure 3.8.46 (uv lock --check green; suite left to release cadence) (`247598b0`)
- Spectral-basis facet grids: keep NB basis grids per flux facet instead of NDegridBand band grids (`6c30a4ef`)
- Spectral-basis grids: the model-grid worker keeps one FacetGrid writer; tests no longer depend on the numpy error state (`813a1fe5`)
- build: constrain scikit-build<1 for the PyBDSF build (1.0.0, 2026-12-02, leaves numpy's include directory off the f2py runtime: numpy/arrayobject.h not found) (`5915b5f4`)
- image: fetch EveryBeam's aocommon submodule from ASTRON's mirror (gitlab.com/aroffringa/aocommon no longer allows anonymous clones; the mirror holds the pinned commit 591854fc) (`d5ea43fc`)

### killMS

#### `v3.15.35` (2026-12-03)
- Compute CF.wmax from the unflagged baselines (killMS#69) (`056c8f3`)
- lock: casacure 3.8.46 (uv lock --check green) (`8f38420`)
- Keep NB spectral basis grids per flux facet instead of NDegridBand band grids; release empty facets' CFs before the cut (`e581622`)
- smoke_degrid_chunk: skip the spectral-basis parity check when DDFacet has no basis grids (setModelBasis / degrid_capi_v2), as LoadModel falls back; the gate builds FROM the released DDFacet (`69c5d5b`)

### Cab changes (meerkat_imaging)

meerkat_imaging `f313720` → `07bda5c`:

- killMS --wmax from the unflagged rows (#39); plan-uvmax charges the in-cut max |w| and scans instead of bisecting (`d10e39a`)
- killMS#70 memory plan: the model grids are NB spectral-basis planes per flux facet (NB from the DicoModel, as DDFacet's GiveModelBasis), the setup peak is the max of CF init (all CFs + band cube) and the solve (flux CFs + grids + rows), X2n fixed 1.0 + XC 8.5 B/padded px (hand-set, not refitted); PredictBasisGrids in the killMS schema, the plan, plan-uvmax and both solves. Needs killMS >= the #70 release: push only with its pins commit (`677db8e`)

### Packaging

- Package version bumped from `0.3.30` to `0.3.31`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.30] - 2026-11-28

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.25` → `v0.16.26`.
- killMS `ghcr.io/tmolteno/killms:v3.15.33` → `v3.15.34`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.26` (2026-11-27)
- image: patch PyBDSF's fit_island edge lookup (IndexError on an island-edge centroid) (#187) (`7023f20a`)

### killMS

#### `v3.15.34` (2026-11-27)
- Rebuilt on DDFacet `v0.16.26`; no source changes.

### Cab changes (meerkat_imaging)

meerkat_imaging `73c10db` → `f313720`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.29` to `0.3.30`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.29] - 2026-11-25

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.24` → `v0.16.25`.
- killMS `ghcr.io/tmolteno/killms:v3.15.32` → `v3.15.33`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.25` (2026-11-25)
- readWeights: flag autocorrelations so they do not enter the uv-density statistics (#174) (`5f919e6d`)
- TestPutVisColumn: give the readWeights stubs ANTENNA1/ANTENNA2 (#174) (`9861e12f`)
- SSD fitness: a band with a tiny (not only zero) variance is a missing band, relative threshold (#182) (`f74118db`)
- restored_mfs images: fill the shared float32 array in place, not rebind to the float64 sum (#176) (`389d532c`)

### killMS

#### `v3.15.33` (2026-11-25)
- Rebuilt on DDFacet `v0.16.25`; no source changes.

### Cab changes (meerkat_imaging)

meerkat_imaging `9b607f2` → `73c10db`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.28` to `0.3.29`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.28] - 2026-11-25

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.24` → `v0.16.24`.
- killMS `ghcr.io/tmolteno/killms:v3.15.31` → `v3.15.32`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.24`.

### killMS

#### `v3.15.32` (2026-11-25)
- Beam: expose RotationDirection (North2East/North2West) for FITS beams, as DDFacet's Beam-RotationDirection (`3925843`)

### Cab changes (meerkat_imaging)

meerkat_imaging `f051b4b` → `9b607f2`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.27` to `0.3.28`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.27] - 2026-11-24

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.23` → `v0.16.24`.
- killMS `ghcr.io/tmolteno/killms:v3.15.30` → `v3.15.31`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.24` (2026-11-24)
- ssd: a NaN fitness in the Python SSD fitness is -inf, not a NameError (#169) (`8ec13d2c`)
- gridder: evaluate the decorrelation factor at the BDA block's mean frequency, as the degridder does (#171) (`1e6d6fec`)
- Smooth beam: weight the stack by W*D^2 like the gridder's Jones norm (#172) (`684a85f7`)
- GiveBeam: evaluate only the killMS beam intervals the chunk uses (#173) (`4f9082a4`)
- GiveBeam: a chunk the solution file's BeamTimes do not cover samples the beam with DtBeamMin, not interval 0 (#180) (`b2d30166`)
- GiveBeam guard: rows within one end-interval width of the BeamTimes table are clamped to the end interval, not a reason to fall back (#180) (`1bbb7b66`)
- Cache keys: BDA mapping keyed on the field of view, killMS Jones on the solution files, BeamTimes_kMS stored with the Jones (`0cdbc8b4`)
- CHANGES: cache keys (#175) (`515760a6`)
- Keep the killMS Jones key's Facets section going through cache_key_section(self.GD, ...) (`ae68fcab`)
- JonesNorm_Beam key: add the solution files' stamps when there are killMS solutions (`7966da5f`)
- TestCacheKeys175: the old beam key strips the scheduling-only Facets options (`b9548524`)

### killMS

#### `v3.15.31` (2026-11-24)
- BeamTimes saved in a solutions file cover every data chunk, not only the last (#66) (`fda8a6e`)

### Cab changes (meerkat_imaging)

meerkat_imaging `0afeaca` → `f051b4b`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.26` to `0.3.27`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.26] - 2026-11-24

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.23` → `v0.16.23`.
- killMS `ghcr.io/tmolteno/killms:v3.15.29` → `v3.15.30`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.23`.

### killMS

#### `v3.15.30` (2026-11-24)
- IDiag KAFCA step is native and GIL-free: fused task, EKF-only call, tests (#56, step 4) (`7cde26e`)
- CHANGELOG: the native IDiag KAFCA step (#56, step 4) (`915f1ce`)
- IFull KAFCA step is native and GIL-free: fused task, EKF-only call, block evolve, tests (#56, step 5) (`cbfbeba`)
- CHANGELOG: the native IFull KAFCA step (#56, step 5) (`4a3c4d8`)
- IFull: R_flat, Rinv_flat and Weights_flat are laid out like data_flat, so each sample takes its own cell's weight (#64) (`bcb1ec5`)
- CHANGELOG: the IFull weight layout fix (#64) (`34f386b`)

### Cab changes (meerkat_imaging)

meerkat_imaging `e7af2a6` → `0afeaca`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.25` to `0.3.26`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.25] - 2026-11-21

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.22` → `v0.16.23`.
- killMS `ghcr.io/tmolteno/killms:v3.15.28` → `v3.15.29`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.23` (2026-11-21)
- pyFFT2Batch: detach the GIL around the batched FFT (#153) (`4a38f828`)
- pyFFT2Batch: release the GIL and take an optional nthreads (#153) (`6229be5d`)
- TestPyFFT2Batch: warm up before the GIL probe, fix the control and the fake-module expectation (`f083b3ca`)
- CHANGES: drop the extra heading under Unreleased (invoke bump adds the release heading) (`476d00fa`)
- Smooth-beam stack: a native row-sum kernel for the collapsed beam, bit-identical to numpy (#153) (`4cf3c8ac`)
- CHANGES: the smooth-beam stack kernel (#153) (`3b20c2fe`)
- Start a chunk's grid region without waiting for its smooth-beam stack (#153) (`a1adc316`)
- tools/measure153: per-facet model cut + FFT timing harness (#153 item 3, phase 1) (`b86ce178`)
- Degrid build: model cut + FFT as one GIL-free native call per facet (#153 item 3) (`83ffb353`)
- tools/measure153: imaging-weights phase harness (#153 item 4, phase 1) (`e4e1a775`)
- Imaging weights: accumulate and finalize as one native call per chunk (#153 item 4) (`1cd7b6ba`)
- tools/measure153: io-lane post-processing harness (#153 item 5, phase 1) (`1128f5d8`)
- io lane: flag/NaN pass, zero_flag pass and unique times as GIL-free native calls (#153 item 5) (`e9e251ee`)
- tools/measure153: bench_stitch.py, the per-cycle facet loops (mean residuals, stitch) at production shapes (#153 item 8 phase 1) (`df07229a`)
- facet mean residuals and the facet stitch as native calls with the GIL released (#153 item 8) (`f8121dab`)
- stitch kernels: clippy fixes (#153 item 8) (`b2f487c2`)

### killMS

#### `v3.15.29` (2026-11-21)
- TestFullPolSolve: end-to-end IDiag and IFull solves on a full-Jones fixture (#56) (`91b7fed`)
- Serial solver: compare to None with is not None (#60); test --Parallel=0 IDiag and IFull (`3b021bf`)
- Serial solver: reduce P and Q to their diagonals after every LMIter, as the in-process loop does (#60); serial IFull now recovers the planted gains (`3abe13a`)

### Cab changes (meerkat_imaging)

meerkat_imaging `6b4ec6b` → `e7af2a6`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.24` to `0.3.25`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.24] - 2026-11-20

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.21` → `v0.16.22`.
- killMS `ghcr.io/tmolteno/killms:v3.15.27` → `v3.15.28`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.22` (2026-11-20)
- Degrid batch telemetry: the range tail in wall time, not longest/mean CPU (#158) (`a42ab38d`)
- Degrid batch telemetry: log pool idle %, not the tail after the last start (#158) (`b2402afe`)

### killMS

#### `v3.15.28` (2026-11-20)
- Rebuilt on DDFacet `v0.16.22`; no source changes.

### Cab changes (meerkat_imaging)

meerkat_imaging `b58899c` → `6b4ec6b`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.23` to `0.3.24`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.23] - 2026-11-20

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.20` → `v0.16.21`.
- killMS `ghcr.io/tmolteno/killms:v3.15.26` → `v3.15.27`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.21` (2026-11-20)
- Degrid batch: a ranges override and per-range telemetry (#154 item 2, phase 1) (`f8413960`)
- Degrid batch: ranges cut at equal work, counted from the pool (#154 item 2, phase 2) (`b11d31e8`)

### killMS

#### `v3.15.27` (2026-11-20)
- uv: rebuild killMS when its Rust sources or commit change (`52f0593`)

### Cab changes (meerkat_imaging)

meerkat_imaging `9d4c9fb` → `b58899c`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.22` to `0.3.23`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.22] - 2026-11-19

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.19` → `v0.16.20`.
- killMS `ghcr.io/tmolteno/killms:v3.15.25` → `v3.15.26`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.20` (2026-11-19)
- Degrid batch: no per-row semaphore by default (#154) (`493d99b0`)
- Tests: the degrid-region fakes take lock_rows; pin its default and DDF_DEGRID_ROW_LOCKS (#154) (`29499e3d`)
- uv: rebuild the project wheel when its native sources or commit change (`79743c41`)

### killMS

#### `v3.15.26` (2026-11-19)
- Rebuilt on DDFacet `v0.16.20`; no source changes.

### Cab changes (meerkat_imaging)

meerkat_imaging `35e6f51` → `9d4c9fb`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.21` to `0.3.22`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.21] - 2026-11-18

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.19` → `v0.16.19`.
- killMS `ghcr.io/tmolteno/killms:v3.15.24` → `v3.15.25`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.19`.

### killMS

#### `v3.15.25` (2026-11-18)
- IntervalPredict: 256-row chunks by default, not 1024: the kernel build's last wave ran on half the cores (#54) (`e7dc22e`)

### Cab changes (meerkat_imaging)

meerkat_imaging `0d8deae` → `35e6f51`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.20` to `0.3.21`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.20] - 2026-11-18

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.19` → `v0.16.19`.
- killMS `ghcr.io/tmolteno/killms:v3.15.23` → `v3.15.24`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.19`.

### killMS

#### `v3.15.24` (2026-11-18)
- solver: dispatch the chansols of one LMIter as one batch, 9 barriers per interval instead of 180 (#54 item 1) (`07a66fc`)
- staging: one gather per interval cut, GlobalDataRms and chunk-load flag counts in fewer passes (#54 items 2, 4); bit-identical, KILLMS_STAGING_LEGACY=1 restores the old code (`83758a1`)
- TestStallWatchdog: the collector loop's bound is NTasksBatch now (#54) (`bc01a2b`)

### Cab changes (meerkat_imaging)

meerkat_imaging `6423a22` → `0d8deae`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.19` to `0.3.20`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.19] - 2026-11-18

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.19` → `v0.16.19`.
- killMS `ghcr.io/tmolteno/killms:v3.15.22` → `v3.15.23`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.19`.

### killMS

#### `v3.15.23` (2026-11-18)
- BDA degrid map: build with numpy and share one cache across predictors and threads (#52) (`245bd96`)
- Clear GLIBC_TUNABLES in the image: DDFacet#133's fixed mmap threshold stalls the in-process solve (#52) (`c69ba01`)
- Solver task: no flags_image on the native path, uvw finiteness once per interval, Evolve0 from the live arrays (#52) (`8ce21db`)
- One GIL-free native call for a Scalar KAFCA task: data, zero-kernel flagging, setDataAllFlagged and the EKF step (#52) (`dd1243c`)
- Stall watchdog that needs no GIL: faulthandler dump while the collector waits; the unbounded waits report (#52) (`eee2fc2`)
- IntervalPredict: predict each chunk straight into the interval kernel's row slice (#52) (`332ba0d`)
- IntervalPredict.fill_antenna: gather and conjugate in Rust with the GIL released (#52) (`66695c9`)
- FacetSet: cache the facet grid and CF pointers at construction instead of borrowing them per call (#52) (`8fa99eb`)
- TestNativeScalarKafcaTask: time the GIL-release check over back-to-back tasks (one task was 0.0498 s on spark, under the 0.05 s floor) (`6d706d1`)
- predictKernelImage: write the output without a rust-numpy borrow, so threads can fill different chunks of one K (#52) (`5740be2`)
- jacobian tests: size the rayon pool with with_pool_threads, not RAYON_NUM_THREADS (parallel tests raced on the variable) (`2809370`)

### Cab changes (meerkat_imaging)

meerkat_imaging `6204d3d` → `6423a22`:

- white-belt-4: always pass the planner's Prefetch/PSFPass to the DDF steps (`425ef57`)

### Packaging

- Package version bumped from `0.3.18` to `0.3.19`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.18] - 2026-11-17

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.18` → `v0.16.19`.
- killMS `ghcr.io/tmolteno/killms:v3.15.21` → `v3.15.22`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.19` (2026-11-17)
- lock: dask-ms-2 0.2.37 (FastUnitTests unchanged vs 0.2.36 — same 7 local-runner failures on both) (`eb26604d`)
- lock: security bump — certifi 2026.10.23 (Dependabot critical) (`a89ea848`)
- PSFPass separate: run the PSF pass with prefetch off, restore --Data-Prefetch for the dirty pass (#151) (`65c3bdac`)

### killMS

#### `v3.15.22` (2026-11-17)
- lock: security bump — certifi 2026.10.23 (Dependabot critical) (`e8b2460`)

### Cab changes (meerkat_imaging)

meerkat_imaging `7fb48f1` → `6204d3d`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.17` to `0.3.18`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.17] - 2026-11-17

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.18` → `v0.16.18`.
- killMS `ghcr.io/tmolteno/killms:v3.15.21` → `v3.15.21`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.18`.

### killMS

- Unchanged at `v3.15.21`.

### Cab changes (meerkat_imaging)

meerkat_imaging `9ed7781` → `7fb48f1`:

- memplan: PSF pass without prefetch (DDFacet#151 / PR #152), PLG refit to the v0.16.18 legs (`64f5c6d`)
- memplan: Prefetch 0 alone also takes P0F on the first pass (legs P0 / P, v0.16.18) (`7fb48f1`)

### Packaging

- Package version bumped from `0.3.16` to `0.3.17`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.16] - 2026-11-17

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.17` → `v0.16.18`.
- killMS `ghcr.io/tmolteno/killms:v3.15.20` → `v3.15.21`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.18` (2026-11-16)
- chunk-cache read: memory-map the .npy and copy in blocks, no full-size temporary (#147) (`90a4ac3e`)
- uv.lock: casacure 3.8.41 -> 3.8.44 (`1d1b6258`)

### killMS

#### `v3.15.21` (2026-11-16)
- uv.lock: casacure 3.8.41 -> 3.8.44 (`a823529`)

### Cab changes (meerkat_imaging)

meerkat_imaging `6915b44` → `9ed7781`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.15` to `0.3.16`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.15] - 2026-11-16

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.16` → `v0.16.17`.
- killMS `ghcr.io/tmolteno/killms:v3.15.19` → `v3.15.20`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.17` (2026-11-16)
- Facets-DegridGroup: degrid each chunk in groups of N facets, no model grid kept across chunks (`8b67ae0a`)
- Facets-DegridGroup: default 16 (no measurable wall cost on the NGC 7541 A/B, later-cycle peak -9.8 GB, products bit-identical) (`346f3bb3`)

### killMS

#### `v3.15.20` (2026-11-16)
- Rebuilt on DDFacet `v0.16.17`; no source changes.

### Cab changes (meerkat_imaging)

meerkat_imaging `8814c9e` → `6915b44`:

- memory planner: model --Facets-DegridGroup (DDFacet#148), gated on the image's own parset (`9bd1078`)

### Packaging

- Package version bumped from `0.3.14` to `0.3.15`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.14] - 2026-11-15

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.16` → `v0.16.16`.
- killMS `ghcr.io/tmolteno/killms:v3.15.19` → `v3.15.19`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.16`.

### killMS

- Unchanged at `v3.15.19`.

### Cab changes (meerkat_imaging)

meerkat_imaging `69692a9` → `8814c9e`:

- ddfacet cab schema: Data.Prefetch and Facets.PSFPass (DDFacet#145, #146); unset = no flag (`b2782ec`)
- memory planner: Prefetch 0 / PSFPass separate as opt-in options (AllowLowMemOptions, default off), model terms P0/PS absent until fitted (`6a9985e`)
- memory planner: fit P0/PS/PL from the NGC 7541 A/B, low-memory options on by default (`8814c9e`)

### Packaging

- Package version bumped from `0.3.13` to `0.3.14`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.13] - 2026-11-15

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.15` → `v0.16.16`.
- killMS `ghcr.io/tmolteno/killms:v3.15.18` → `v3.15.19`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.16` (2026-11-15)
- Smooth beam: station-independent FITS beam is stacked without the antenna axis (`6cdda96e`)
- Store the spatial weight (SW) as its bounding box, both facet machines (`6f268794`)
- Release the PSF machine's W planes once its grids are FFT'd (`717ebbf1`)
- CHANGES: CF audit, SW box, PSF W release (`8ea59db1`)
- Data.Prefetch: option to switch off chunk prefetch (one chunk's buffers less) (`5240a5dc`)
- Facets-PSFPass: grid the PSF in its own pass, before the dirty pass (`cbd857f0`)
- Facets-PSFPass separate: JonesNorm from the main machine, PSF cache after the dirty pass (`c4d2ca08`)

### killMS

#### `v3.15.19` (2026-11-15)
- Rebuilt on DDFacet `v0.16.16`; no source changes.

### Cab changes (meerkat_imaging)

meerkat_imaging `a49448a` → `69692a9`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.12` to `0.3.13`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.12] - 2026-11-14

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.14` → `v0.16.15`.
- killMS `ghcr.io/tmolteno/killms:v3.15.17` → `v3.15.18`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.15` (2026-11-14)
- Validate per-chunk caches against the MS and on load (#111) (`53a61fde`)
- ReadMSInfo reads the selected SPW's CHAN_FREQ/CHAN_WIDTH row, not the whole column; casacure >= 3.8.41 (`b613f43b`)
- alternate-data-backends: dask-ms[xarray] -> dask-ms-2[xarray] (#115) (`8f004b00`)
- Fix the zarr PutVisColumn dtype: complex visibilities lost their imaginary part (`d445bb42`)
- Fall back to an MS's only field when the --Selection-Field default has no rows (`13e4d9bb`)
- Krigging: interpolate the killMS solutions in Python, kernels see only Nearest (#128) (`7edc8b50`)

### killMS

#### `v3.15.18` (2026-11-14)
- Read the selected SPW's CHAN_FREQ/CHAN_WIDTH row, not the whole column; casacure >= 3.8.41 (`b7d7500`)

### Cab changes (meerkat_imaging)

meerkat_imaging `dd01095` → `a49448a`:

- memplan_lib, pick_reference_ant and its test: casacure instead of python-casacore (#24) (`a9db42a`)
- memplan_lib and tools: read CHAN_FREQ/CHAN_WIDTH per row (getcell), not whole-table getcol (#24) (`912cdfb`)

### Packaging

- Package version bumped from `0.3.11` to `0.3.12`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.11] - 2026-11-14

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.13` → `v0.16.14`.
- killMS `ghcr.io/tmolteno/killms:v3.15.16` → `v3.15.17`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.14` (2026-11-14)
- Stack the smooth beam a block of directions at a time (#131) (`7121e238`)
- CHANGES: stack the smooth beam a block of directions at a time (#131) (`8b3c1cd8`)
- rust: sum the degrid batch's channel frequencies with an iterator (clippy 1.100) (`f8520a0f`)
- Refuse an InitDicoModel whose HMP scale functions differ (#121) (`7a35783b`)
- Explain automasking refusals and empty WSCMS auto-masks (#103, #110) (`38cc3edb`)
- Refuse --DDESolutions-Type Krigging until #128 is fixed (`329555bf`)
- Image: fix glibc's mmap threshold at 4 MB (#133) (`ff999c74`)

### killMS

#### `v3.15.17` (2026-11-14)
- Skip a fully flagged interval of a 2-correlation MS instead of aborting the solve (#47) (`a27246d`)
- CHANGELOG: skip a fully flagged 2-correlation interval instead of aborting the solve (#47) (`3806330`)

### Cab changes (meerkat_imaging)

meerkat_imaging `24bce19` → `dd01095`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.10` to `0.3.11`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.10] - 2026-11-11

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.12` → `v0.16.13`.
- killMS `ghcr.io/tmolteno/killms:v3.15.15` → `v3.15.16`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.13` (2026-11-11)
- guard: reject AI-assistant attribution (script, commit-msg hook, CI workflow) (`1b1c8fc9`)
- Free the PSF machine's CFs and cache the model FFT, not the cut (#129) (`125467cf`)
- CHANGES: free the PSF machine's CFs, cache the model FFT (#129) (`98f55c08`)

### killMS

#### `v3.15.16` (2026-11-11)
- Release the CFs the solve never reads after PrepareGridMachinesMapping (`79d3a2d`)
- CHANGELOG: release the CFs the solve never reads (#48) (`c53c414`)

### Cab changes (meerkat_imaging)

meerkat_imaging `14c1ec3` → `24bce19`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.9` to `0.3.10`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.9] - 2026-11-11

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.12` → `v0.16.12`.
- killMS `ghcr.io/tmolteno/killms:v3.15.15` → `v3.15.15`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.12`.

### killMS

- Unchanged at `v3.15.15`.

### Cab changes (meerkat_imaging)

meerkat_imaging `342be50` → `14c1ec3`:

- memplan: kMS refit with the NGC 7541 NPix 3773 solve (14th point, 12.5) (`e5ab69a`)
- memplan: count kMS facets with flux as killMS does, refit kMS, stage-0 kMS at the TChunk floor (12.6) (`14c1ec3`)

### Packaging

- Package version bumped from `0.3.8` to `0.3.9`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.8] - 2026-11-10

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.12` → `v0.16.12`.
- killMS `ghcr.io/tmolteno/killms:v3.15.15` → `v3.15.15`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.12`.

### killMS

- Unchanged at `v3.15.15`.

### Cab changes (meerkat_imaging)

meerkat_imaging `1219df6` → `342be50`:

- memplan: kMS W-kernel term (XW) and the solve's own facet geometry (`342be50`)

### Packaging

- Package version bumped from `0.3.7` to `0.3.8`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.7] - 2026-11-10

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.12` → `v0.16.12`.
- killMS `ghcr.io/tmolteno/killms:v3.15.15` → `v3.15.15`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.12`.

### killMS

- Unchanged at `v3.15.15`.

### Cab changes (meerkat_imaging)

meerkat_imaging `c9e3ae7` → `1219df6`:

- memplan: kMS refit with the NGC 7541 512-channel solve (13th point) (`1219df6`)

### Packaging

- Package version bumped from `0.3.6` to `0.3.7`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.6] - 2026-11-09

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.12` → `v0.16.12`.
- killMS `ghcr.io/tmolteno/killms:v3.15.15` → `v3.15.15`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.12`.

### killMS

- Unchanged at `v3.15.15`.

### Cab changes (meerkat_imaging)

meerkat_imaging `e093f88` → `c9e3ae7`:

- memplan: kMS row term per TChunk chunk (killMS#46, killms v3.15.15) (`c9e3ae7`)

### Packaging

- Package version bumped from `0.3.5` to `0.3.6`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.5] - 2026-11-09

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.12` → `v0.16.12`.
- killMS `ghcr.io/tmolteno/killms:v3.15.14` → `v3.15.15`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.12`.

### killMS

#### `v3.15.15` (2026-11-09)
- guard: reject AI-assistant attribution (script, commit-msg hook, CI workflow) (`62e4ae0`)
- kMS.py memory follows TChunk: drop per-chunk index arrays and whole-MS weights (#46) (`dcf7a79`)

### Cab changes (meerkat_imaging)

meerkat_imaging `43c2c82` → `e093f88`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.4` to `0.3.5`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.4] - 2026-11-09

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.12` → `v0.16.12`.
- killMS `ghcr.io/tmolteno/killms:v3.15.14` → `v3.15.14`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.12`.

### killMS

- Unchanged at `v3.15.14`.

### Cab changes (meerkat_imaging)

meerkat_imaging `300b8b2` → `43c2c82`:

- pipeline: the final DD cleans (corrected-ddfacet, corrected-ddfacet-2) set HMP.FluxMeasure apparent and HMP.DivergenceAction quarantine, as every #17/#20 measurement of them was made (meerkat_imaging#16 E3+4b); cabs/ddfacet_stimela_inputs_schema.yml gains DDFacet v0.16.12's HMP keys (needs a dde-cargo release: 0.3.3 lacks them).  finalize-deconvolution stays at one major cycle: run to convergence (#20 B3ycq) it cleans target_1's src0 rings into the model and the DD solve then over-subtracts F2/F3/F4 (`d881319`)

### Packaging

- Package version bumped from `0.3.3` to `0.3.4`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.3] - 2026-11-08

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.12` → `v0.16.12`.
- killMS `ghcr.io/tmolteno/killms:v3.15.14` → `v3.15.14`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.12`.

### killMS

- Unchanged at `v3.15.14`.

### Cab changes (meerkat_imaging)

meerkat_imaging `9aa0506` → `300b8b2`:

- memplan cabs: ddfacet/killms/plan-uvmax rewritten around the calibrated models; MemWatermarkGB wiring dropped; second DDF plan after the ClusterCat; killMS plan reads the MS (`37b0431`)
- memplan: DDF model form D (X4b/X4c beam terms, target step, no dirty), joint spark+x86 fit with leave-one-configuration-out; cabs take Step target|initial|finalize|corrected|clustered (model json provisional) (`70749f8`)
- memplan: plan-uvmax leaves a slack (uvmax-slack, default 0.10) so the clustered DDF plan still fits at ChanStep 1; ddfacet-memory-plan warns when it picks ChanStep > 1 (#15) (`460f27a`)
- memplan cabs: self-contained, generated by tools/build-memplan-cabs.py (memplan_lib.py + model JSON inlined; no Lib/ModelFile host files); staleness test (`c635f98`)
- kMS memory model: facet-grid term (NChanSols x padded area of flux-bearing facets) + SSD NPix^2 term, calibrated on p3 (NPix 2450-5625, t0, SSD3); killms-memory-plan takes DicoFacet/DicoModel; research section 9 (`bf13170`)
- kMS refit on the parity harness (fresh MS, planned UVMinMax, af centres): model, cabs, tests, research section 10; fix section 9 auto-run units (`9190323`)
- plan-uvmax: also requires the killMS solve to fit (all-facet bound, NChanSols, SSD term); limiting step reported; stale NChanSols 'flat' text fixed (`09eb384`)
- kMS refit on killms v3.15.12 (casacure#22 fixed): model, cabs, tests; fit write_model keeps the other block (`94a0fb7`)
- kms-refit: phase 5 analysed, DDF block refitted (corrected step at large NPix, x86 points restored) (`c7c619f`)
- stage 0 picks stage 1's reference antenna: score = flagged fraction x distance from the array centre (`a4e94f6`)

### Packaging

- Package version bumped from `0.3.2` to `0.3.3`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.2] - 2026-11-03

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.11` → `v0.16.12`.
- killMS `ghcr.io/tmolteno/killms:v3.15.13` → `v3.15.14`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.12` (2026-11-03)
- HMP: HMP.FluxMeasure apparent -- take a component's sign and flux from the apparent mean, not the beam-weighted intrinsic mean (`f01969f1`)
- MSMF: HMP.DivergenceAction quarantine -- on a divergence-guard trip, mask the trip site for the rest of the minor cycle instead of ending the deconvolution (`ac3ca5c1`)
- CHANGES: HMP.FluxMeasure apparent and HMP.DivergenceAction quarantine (meerkat_imaging#16) (`7be68868`)
- MSMF/HMP: no divide-by-zero raise when the peak or the beam is zero (meerkat_imaging#16) (`c422da21`)
- Test: TestHMPFluxMeasure freezes the alpha-PI "main" case per architecture (arm64 gate) (`a05e1428`)

### killMS

#### `v3.15.14` (2026-11-03)
- Rebuilt on DDFacet `v0.16.12`; no source changes.

### Cab changes (meerkat_imaging)

meerkat_imaging `ef10081` → `9aa0506`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.1` to `0.3.2`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.1] - 2026-11-03

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.10` → `v0.16.11`.
- killMS `ghcr.io/tmolteno/killms:v3.15.12` → `v3.15.13`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.11` (2026-11-03)
- Fix the CF cache load under numpy 2: the getattr fallback was evaluated eagerly (#118) (`16755f92`)
- MSMF: a stuck pixel is left out of the minor cycle instead of ending the deconvolution (#120) (`c3a43a5f`)
- MSMF: a peak next to a stuck pixel gets a normal attempt instead of tripping the divergence guard (#120) (`fdec167a`)
- MSMF: in HMP weighted mode the divergence guard compares weighted peaks (`ef7a6b02`)
- HMP: natural-cubic-spline spectral basis, --HMP-SpectralBasis nspline (#122) (`e92fe17b`)
- HMP nspline: measure a solution's flux as its band-weighted mean, not its value at nu0 (#122) (`992b6f6d`)
- CHANGES: #122 solve uses the band-weighted flux measure (799bdf4a) (`910e5075`)
- HMP nspline: --HMP-SplineKnots weighted places each knot at the channel-weighted mean of ln(nu) (#122) (`644fa897`)
- HMP nspline: HMP.SplinePenalty defaults to 1 (#122) (`fdb18260`)
- HMP nspline: band_centre_knots rejects non-positive frequencies before the log (#122) (`22d9ab9b`)
- CHANGES: v0.16.11 records the #118 CF cache fix (`f0b71931`)

### killMS

#### `v3.15.13` (2026-11-03)
- Rebuilt on DDFacet `v0.16.11`; no source changes.

### Cab changes (meerkat_imaging)

meerkat_imaging `31f3f78` → `ef10081`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.3.0` to `0.3.1`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.3.0] - 2026-10-24

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.10` → `v0.16.10`.
- killMS `ghcr.io/tmolteno/killms:v3.15.12` → `v3.15.12`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.10`.

### killMS

- Unchanged at `v3.15.12`.

### Cab changes (meerkat_imaging)

- No cab changes since the last sync (meerkat_imaging `31f3f78`).

### Packaging

- Package version bumped from `0.2.3` to `0.3.0`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

### Added

- The `pick-reference-ant` cab, synced from meerkat_imaging
  (`cabs/pick-reference-ant.yml`, its commit `cfd23b8`): scores every antenna
  by cross-baseline flagged fraction and distance to the array centroid and
  picks stage 1's reference antenna; the per-antenna record goes to
  `score-json` and the chosen name is the `reference_ant` output.  Include it
  after `ddfacet.yml` (its image resolves `vars.tim-molteno.images`).

## [0.2.3] - 2026-10-22

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.10` → `v0.16.10`.
- killMS `ghcr.io/tmolteno/killms:v3.15.12` → `v3.15.12`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.10`.

### killMS

- Unchanged at `v3.15.12`.

### Cab changes (meerkat_imaging)

meerkat_imaging `48009e9` → `cacbad0`:

- kMS refit on the parity harness (fresh MS, planned UVMinMax, af centres): model, cabs, tests, research section 10; fix section 9 auto-run units (`08634eb`)
- plan-uvmax: also requires the killMS solve to fit (all-facet bound, NChanSols, SSD term); limiting step reported; stale NChanSols 'flat' text fixed (`b0957d0`)
- kMS refit on killms v3.15.12 (casacure#22 fixed): model, cabs, tests; fit write_model keeps the other block (`2702c4f`)
- kms-refit: phase 5 analysed, DDF block refitted (corrected step at large NPix, x86 points restored) (`98f9374`)

### Packaging

- Package version bumped from `0.2.2` to `0.2.3`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.2.2] - 2026-10-21

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.9` → `v0.16.10`.
- killMS `ghcr.io/tmolteno/killms:v3.15.11` → `v3.15.12`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.10` (2026-10-21)
- Require casacure >= 3.8.35: addcols extends the table in place (tmolteno/casacure#22) (`247862eb`)

### killMS

#### `v3.15.12` (2026-10-21)
- Require casacure >= 3.8.35: addcols extends the table in place (tmolteno/casacure#22) (`f3833e4`)

### Cab changes (meerkat_imaging)

meerkat_imaging `101e973` → `48009e9`:

- Image pin updates only.

### Packaging

- Package version bumped from `0.2.1` to `0.2.2`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.2.1] - 2026-10-20

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.9` → `v0.16.9`.
- killMS `ghcr.io/tmolteno/killms:v3.15.11` → `v3.15.11`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

- Unchanged at `v0.16.9`.

### killMS

- Unchanged at `v3.15.11`.

### Cab changes (meerkat_imaging)

meerkat_imaging `76ccf43` → `101e973`:

- kMS memory model: facet-grid term (NChanSols x padded area of flux-bearing facets) + SSD NPix^2 term, calibrated on p3 (NPix 2450-5625, t0, SSD3); killms-memory-plan takes DicoFacet/DicoModel; research section 9 (`af0bd1b`)

### Packaging

- Package version bumped from `0.2.0` to `0.2.1`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

## [0.2.0] - 2026-10-20

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.6` → `v0.16.9`.
- killMS `ghcr.io/tmolteno/killms:v3.15.8` → `v3.15.11`.
- Image pins are those of the cabs synced from meerkat_imaging, equal to the latest upstream tags.

### DDFacet

#### `v0.16.7` (2026-10-19)
- SSD fitness: an optional unified Chi2+MinFlux form for SSD2 and SSD3 (#63) (`cc2fdff7`)
- SSD fitness: unified is the default (#63) (`8e241d67`)
- Read a parset file's values with the default's declared type (#94) (`57bbbfca`)

#### `v0.16.8` (2026-10-20)
- Guard releaseCFs against interpreter shutdown (#96) (`f524d077`)
- Make --Output-Mode Predict work: uvw_only row flags, source-table put, io-lane handler (#78) (`58a607e6`)
- Pass the chunk index when --Weight-OutColName writes the weights (#95) (`f1ab39fd`)
- Fix --Weight-OutColName with a channel selection (#97) (`c24808e2`)
- Fix ClassDaskMS.PutVisColumn newcol being inverted (#98) (`75f04af9`)
- MFS band weights normalised per polarisation (#99, cyriltasse/DDFacet#919) (`51958570`)
- Briggs weighting: fail loudly on a zero-total-weight band (#101, cyriltasse/DDFacet#772) (`304ebe2f`)
- Frequency-machine polyfit: SVD pseudo-inverse fallback on singular matrix (#104, cyriltasse/DDFacet#695) (`940f4de4`)
- FITS beam: single-frequency beam sets, and print the derotation notice once (#106, #108; cyriltasse/DDFacet#846, #773) (`b96bbdc0`)
- Discard incompatible FFTW wisdom instead of aborting startup (#107, cyriltasse/DDFacet#848) (`95ea560b`)
- Honour Parallel.NCPU above numexpr's MAX_THREADS cap (#105, cyriltasse/DDFacet#887) (`ab6a9eb5`)
- WSCMS/WSCMS2: skip model components whose scale has no Scale_Info (#109, cyriltasse/DDFacet#850) (`2237c830`)
- Hogbom: stall and divergence stops in the minor cycle (#102, cyriltasse/DDFacet#855/#778/#674) (`ba78282d`)
- CHANGES.md entries for the #99-#116 upstream-triage batch (`763bb136`)
- CHANGES.md: #96/#78/#95/#97/#98 under [Unreleased] (they postdate v0.16.7; they had been appended to v0.16.7's Fixed) (`0168ca87`)
- Polyfit pseudo-inverse: detect a non-raising singular inverse (#104, arm64) (`cc386d7a`)

#### `v0.16.9` (2026-10-20)
- Test: Briggs zero-weight band raises, normal bands finite (Refs #101) (`d052773b`)
- Test: FITS beam single-frequency distance and once-only derotation notice (Refs #106, Refs #108) (`01a4f7d8`)
- Test: WSCMS/WSCMS2 GiveModelImage skips scales without Scale_Info (Refs #109) (`255ff0d5`)
- Test: importing DDFacet.DDF leaves numexpr MAX_THREADS raised (Refs #105) (`75d9c4c7`)
- Test: Hogbom Deconvolve stops a stalled or diverging minor cycle (Refs #102) (`3f103d35`)
- GiveMFSBandWeights: leave a zero-weight polarisation at zero instead of NaN (Refs #99) (`de2f2732`)
- ClassFITSBeam: MS coverage log label is MHz, not GHz (Refs #106) (`000c0263`)
- CHANGES: Unreleased entries for the band-weight and log-label fixes (Refs #99, Refs #106) (`cf0b903d`)
- Briggs zero-weight guard on the live ClassVisServer path (Fixes #101) (`cf387683`)
- Stokes I weight: harmonic mean of the parallel hands (#100) (`04c67c7c`)
- CHANGES: record the #100 A/B (schmalzburg fast t1) (`07ae2d9c`)

### killMS

#### `v3.15.9` (2026-10-19)
- Rebuilt on DDFacet `v0.16.7`; no source changes.

#### `v3.15.10` (2026-10-20)
- Rebuilt on DDFacet `v0.16.8`; no source changes.

#### `v3.15.11` (2026-10-20)
- Make the predict's channel selection the solve's own, not the model's (#45) (`660a089`)

### Cab changes (meerkat_imaging)

meerkat_imaging `529047a` → `76ccf43`:

- memplan cabs: ddfacet/killms/plan-uvmax rewritten around the calibrated models; MemWatermarkGB wiring dropped; second DDF plan after the ClusterCat; killMS plan reads the MS (`7bd95bc`)
- memplan: DDF model form D (X4b/X4c beam terms, target step, no dirty), joint spark+x86 fit with leave-one-configuration-out; cabs take Step target|initial|finalize|corrected|clustered (model json provisional) (`50ec98e`)
- memplan: plan-uvmax leaves a slack (uvmax-slack, default 0.10) so the clustered DDF plan still fits at ChanStep 1; ddfacet-memory-plan warns when it picks ChanStep > 1 (#15) (`9da85c1`)
- memplan cabs: self-contained, generated by tools/build-memplan-cabs.py (memplan_lib.py + model JSON inlined; no Lib/ModelFile host files); staleness test (`9d0a070`)

### Packaging

- Package version bumped from `0.1.1` to `0.2.0`.
- Cabs and schemas synced from `meerkat_imaging/cabs` (`invoke sync`).
- Changelog generated from the `../DDFacet` and `../killMS` commit history and meerkat_imaging's cab history.

### Changed

- The cab files are synced from `meerkat_imaging/cabs` (`invoke sync`, run first by
  `invoke release`; recorded in `dde_cargo/meerkat-sync.json`) instead of being
  copied by hand.  The release refuses when the synced cabs do not pin the latest
  DDFacet/killMS tags, and lists meerkat_imaging's cab commits in the changelog.
- **Memory-plan cabs replaced by the calibrated planners** (meerkat_imaging#15): new
  `Step`, `NDirections`, `Prefer`, `Mode` ... inputs and outputs, and a different
  model.  They are self-contained: the model code and coefficients are inlined, with
  no `Lib` / `ModelFile` host-file inputs (so they work from a pip install).  This is
  an interface change, hence the 0.2.0 (minor) release.

### Added

- `tasks.py`: invoke/plumbum release automation. It generates the changelog
  from the `../DDFacet` and `../killMS` commit history, bumps the package and
  image pins, runs the tests and build, pushes the tag that triggers the PyPI
  workflow, and creates the GitHub release with the built artifacts.
- `docs/cabs.md`: generated cab reference covering every packaged cab, its
  inputs, outputs, image and purpose, built from the YAMLs plus the curated
  `docs/cab_notes.yml`; `invoke docs` regenerates it and `invoke docs --check`
  verifies it is current.

## [0.1.1] - 2026-10-18

### Container images

- DDFacet `ghcr.io/tmolteno/ddfacet:v0.16.1` → `v0.16.6`, used by `ddfacet`,
  `ddfacet-memory-plan`, and the shared helper cabs (`ddf_makemodel`,
  `ddf_makemask`, `dilatemask`, `clustercat`, `ddfacet-get-npix`,
  `bdsf.catalog`, `modelcat`, `autofacet`, `snapnodes`).
- killMS `ghcr.io/tmolteno/killms:v3.15.3` → `v3.15.8`, used by `killms` and
  `killms-memory-plan`.
- Cabs re-copied verbatim from `meerkat_imaging` `main` (`68b7d55`). The
  upstream pin commits are `17ff66f` (v0.16.2/v3.15.4), `6d790e2`
  (v0.16.3/v3.15.5), `39dcdf0` (v0.16.4/v3.15.6), `f79a439`
  (v0.16.5/v3.15.7), and `529047a` (v0.16.6/v3.15.8). Cab bodies and schemas
  are unchanged; only the image pins differ.

### DDFacet v0.16.2

- **Dependencies removed:** numba, llvmlite and codex-africanus are gone. The
  WSCMS sub-minor-loop `substep` is numpy and the alpha-map fit is Rust;
  outputs are bit-identical. The deap subset DDFacet uses is vendored as
  `deaplite`.
- **Rust island GAs:** the SSD3 and SSD2 island GAs moved to GIL-free Rust
  (`ssd_ga.rs`), with per-island random streams. Seeded SSD2/SSD3 runs change
  bits; Python fallbacks remain for the uncovered paths.
- **Rust MultiSlice fit:** the SSD2/SSD3 MultiSlice spectral fit is a GIL-free
  port of SciPy's `trf` least squares. It changes SSD MultiSlice results at
  the 1e-12 (median) to 1e-7 (99th percentile) relative level and is much
  faster.
- **Fixes:** `--Deconv-Mode WSCMS` no longer crashes unpacking `NPSF` (#64);
  `--Deconv-Mode WSCMS2` is now selectable (#64); WSCMS no longer crashes when
  its last cleanable scale is retired (#65); `A_whereMax` now gives the same
  answer for every NCPU, including `NCPU=1` (#66).

### DDFacet v0.16.3

- **Result changes:** WSCMS/WSCMS2 scales are rounded to whole pixels (#77);
  the smooth beam is averaged with the imaging weights `W`, not `W²` (#69),
  changing `.int.*`, `.dirty.corr` and `SmoothNorm`; an explicit
  `PhaseCenterRADEC` within 1° of the equator keeps its declination sign
  (#73); SSD3's renormalisation threshold is relative to `MeanJonesNorm`
  (#71); the SSD GA move-pixel mutation pairs each spectral index with the
  correct flux (#70); the spectral fit uses each pixel's JonesNorm (#74a);
  the island GA PSF is scaled by the JonesNorm at the island (#72); SSD2
  Python-GA islands draw from per-island streams, making seeded runs
  reproducible (#79).
- **Fixes:** `ComputeDotUVW` skips single-row baselines instead of raising
  `IndexError` (#67); `ClusterCat.WriteTessel` skips degenerate Voronoi cells
  (#68); noise-map upsampling fills the correct final column and the FFTW
  wisdom directory no longer races (#74b,c); WSCMS2's frozen auto-mask now
  reaches its stopping checks (#75); WSCMS2 with `MaxMajorIter 1` no longer
  cleans nothing (#76).

### DDFacet v0.16.4

- **Threads:** the rayon global pool is sized from `Parallel.NCPU` instead of
  staying pinned at one thread (#80); `Parallel.MemWatermarkGB` is deprecated
  and documented as having no effect since v0.16.0 (#80).
- **Performance:** `ComputeDotUVW` is O(n log n) instead of
  O(baselines × rows); the FITS-beam Jones product is vectorised; BDA
  smear-mapping rows are grouped by antenna pair once; and the W-term
  convolution functions are computed in Rust without the GIL (#81). The
  W-term port is not bit-identical but agrees with the numpy path to better
  than 1e-5 of the plane maximum.

### DDFacet v0.16.5

- **Performance:** BDA smear mapping mode 1 (the default) is vectorised
  (#83), and the smooth beam is stacked for all directions in one pass (#84).
- **Fixes:** BDA mode 2 handles a single-row antenna pair as one time block
  (#82) and floors uv at 1e-10 like mode 1 (#85).

### DDFacet v0.16.6

- **Performance, bit-identical:** the logger only reads `/proc` when memory
  logging is on and caches the figures for 0.5 s (#86); each facet's W planes
  are unpacked once rather than per grid machine (#87); batch tasks pass the
  packed W planes instead of 2·Nw views (#88A); SSD3 and SSD2 HMP cache builds
  use every core (#89, #93); facet lookup uses a bounding-box prefilter and
  complete prefetch (#91); SSD3 island init renders each island model once
  for all three frequencies and skips zero slots (#92); facet- and
  chunk-invariant task setup is cached (#88B).

### killMS v3.15.4 – v3.15.8

- **v3.15.4:** rebuilt on DDFacet v0.16.2; no killMS code change.
- **v3.15.5:** rebuilt on DDFacet v0.16.3, with three fixes:
  - ResidAnt weights use each visibility channel's own Jones-channel
    statistics, and unsolved antennas get a neutral median weight (#42).
  - Input robustness: a single `--FlagAnts` name is no longer iterated
    character by character, KAFCA falls back to XX/YY noise when the cross-pols
    are unusable, and a singular Jones matrix raises instead of producing
    inf/NaN (#43).
  - A rephase target within 1° of the equator keeps its declination sign
    (#44).
- **v3.15.6 – v3.15.8:** rebuilt on DDFacet v0.16.4–v0.16.6; no changes to
  killMS code.

### Packaging

- Python 3.15 support: `requires-python` is now `>=3.10,<3.15`, with the
  matching `uv.lock` resolution.
- README image table updated and its documented Python window corrected to
  match `pyproject.toml`.

## [0.1.0] - 2026-10-14

### Added

- Initial release: stimela 2 cabs for DDFacet and killMS on amd64 and arm64,
  comprising `ddfacet.yml` (11 cabs) with its generated parameter schemas,
  plus the `ddfacet-memory-plan` and `killms-memory-plan` cabs.
- PyPI trusted publishing (OIDC) on `vX.Y.Z` tags.

[Unreleased]: https://github.com/tmolteno/dde-cargo/compare/v0.3.43...HEAD
[0.3.43]: https://github.com/tmolteno/dde-cargo/compare/v0.3.42...v0.3.43
[0.3.42]: https://github.com/tmolteno/dde-cargo/compare/v0.3.41...v0.3.42
[0.3.41]: https://github.com/tmolteno/dde-cargo/compare/v0.3.40...v0.3.41
[0.3.40]: https://github.com/tmolteno/dde-cargo/compare/v0.3.39...v0.3.40
[0.3.39]: https://github.com/tmolteno/dde-cargo/compare/v0.3.38...v0.3.39
[0.3.38]: https://github.com/tmolteno/dde-cargo/compare/v0.3.37...v0.3.38
[0.3.37]: https://github.com/tmolteno/dde-cargo/compare/v0.3.36...v0.3.37
[0.3.36]: https://github.com/tmolteno/dde-cargo/compare/v0.3.35...v0.3.36
[0.3.35]: https://github.com/tmolteno/dde-cargo/compare/v0.3.34...v0.3.35
[0.3.34]: https://github.com/tmolteno/dde-cargo/compare/v0.3.33...v0.3.34
[0.3.33]: https://github.com/tmolteno/dde-cargo/compare/v0.3.32...v0.3.33
[0.3.32]: https://github.com/tmolteno/dde-cargo/compare/v0.3.31...v0.3.32
[0.3.31]: https://github.com/tmolteno/dde-cargo/compare/v0.3.30...v0.3.31
[0.3.30]: https://github.com/tmolteno/dde-cargo/compare/v0.3.29...v0.3.30
[0.3.29]: https://github.com/tmolteno/dde-cargo/compare/v0.3.28...v0.3.29
[0.3.28]: https://github.com/tmolteno/dde-cargo/compare/v0.3.27...v0.3.28
[0.3.27]: https://github.com/tmolteno/dde-cargo/compare/v0.3.26...v0.3.27
[0.3.26]: https://github.com/tmolteno/dde-cargo/compare/v0.3.25...v0.3.26
[0.3.25]: https://github.com/tmolteno/dde-cargo/compare/v0.3.24...v0.3.25
[0.3.24]: https://github.com/tmolteno/dde-cargo/compare/v0.3.23...v0.3.24
[0.3.23]: https://github.com/tmolteno/dde-cargo/compare/v0.3.22...v0.3.23
[0.3.22]: https://github.com/tmolteno/dde-cargo/compare/v0.3.21...v0.3.22
[0.3.21]: https://github.com/tmolteno/dde-cargo/compare/v0.3.20...v0.3.21
[0.3.20]: https://github.com/tmolteno/dde-cargo/compare/v0.3.19...v0.3.20
[0.3.19]: https://github.com/tmolteno/dde-cargo/compare/v0.3.18...v0.3.19
[0.3.18]: https://github.com/tmolteno/dde-cargo/compare/v0.3.17...v0.3.18
[0.3.17]: https://github.com/tmolteno/dde-cargo/compare/v0.3.16...v0.3.17
[0.3.16]: https://github.com/tmolteno/dde-cargo/compare/v0.3.15...v0.3.16
[0.3.15]: https://github.com/tmolteno/dde-cargo/compare/v0.3.14...v0.3.15
[0.3.14]: https://github.com/tmolteno/dde-cargo/compare/v0.3.13...v0.3.14
[0.3.13]: https://github.com/tmolteno/dde-cargo/compare/v0.3.12...v0.3.13
[0.3.12]: https://github.com/tmolteno/dde-cargo/compare/v0.3.11...v0.3.12
[0.3.11]: https://github.com/tmolteno/dde-cargo/compare/v0.3.10...v0.3.11
[0.3.10]: https://github.com/tmolteno/dde-cargo/compare/v0.3.9...v0.3.10
[0.3.9]: https://github.com/tmolteno/dde-cargo/compare/v0.3.8...v0.3.9
[0.3.8]: https://github.com/tmolteno/dde-cargo/compare/v0.3.7...v0.3.8
[0.3.7]: https://github.com/tmolteno/dde-cargo/compare/v0.3.6...v0.3.7
[0.3.6]: https://github.com/tmolteno/dde-cargo/compare/v0.3.5...v0.3.6
[0.3.5]: https://github.com/tmolteno/dde-cargo/compare/v0.3.4...v0.3.5
[0.3.4]: https://github.com/tmolteno/dde-cargo/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/tmolteno/dde-cargo/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/tmolteno/dde-cargo/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/tmolteno/dde-cargo/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/tmolteno/dde-cargo/compare/v0.2.3...v0.3.0
[0.2.3]: https://github.com/tmolteno/dde-cargo/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/tmolteno/dde-cargo/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/tmolteno/dde-cargo/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/tmolteno/dde-cargo/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/tmolteno/dde-cargo/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/tmolteno/dde-cargo/releases/tag/v0.1.0
