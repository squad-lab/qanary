## Qanary Changelog

<!-- version list -->

## v0.13.2 (2026-11-30)

### Bug Fixes

- **ci**: Publish only the current version's release notes
  ([`8d8d8c2`](https://gitlab.com/squad-lab/qanary/-/commit/8d8d8c2b94a1953c52a7ef6c5412c04449407dee))

- **deps**: Require Qimchi-Connect 0.4.2
  ([`ab8999a`](https://gitlab.com/squad-lab/qanary/-/commit/ab8999a9fce569a942b5b6ec001e929bf14d6dc6))

- **measure**: Auto-select available ports for simultaneous measurements
  ([`d37682d`](https://gitlab.com/squad-lab/qanary/-/commit/d37682d8b7a3485abe7fbc42f5c97b294fc9a429))


## v0.13.1 (2026-11-18)

### Bug Fixes

- **measure**: Record timezone-aware start timestamps
  ([`6f61ad5`](https://gitlab.com/squad-lab/qanary/-/commit/6f61ad5f1ce543a3ba3de128cc55fbeb5ea1f676))


## v0.13.0 (2026-11-10)

### Continuous Integration

- Migrate Zenodo archiving to the records API
  ([`b49b521`](https://gitlab.com/squad-lab/qanary/-/commit/b49b5219344e346ebd4cac9945a144a1023dea2c))

### Documentation

- Add a legal notice to the documentation site
  ([`4b205c8`](https://gitlab.com/squad-lab/qanary/-/commit/4b205c8fd3a333cafe36d1a40fc8bca1ec5a71d2))

- Add page descriptions and limit generated summaries
  ([`b8bdd5f`](https://gitlab.com/squad-lab/qanary/-/commit/b8bdd5f9e3a5900ef3070a071ab6653d40e5a75d))

- Add the Zenodo DOI and Vincent Mourik to project metadata
  ([`bd526bf`](https://gitlab.com/squad-lab/qanary/-/commit/bd526bfb527aa3a152e205c3f32cd417b6be729d))

- Tighten prose in docs, comments and docstrings
  ([`d44f1ea`](https://gitlab.com/squad-lab/qanary/-/commit/d44f1eae1a984fa02ce1c73d203f318523cdcfa0))

### Features

- Make instrument drivers optional
  ([`b822374`](https://gitlab.com/squad-lab/qanary/-/commit/b82237429f2f137bd0686da81232b8d142470d3c))

- **runtime**: Support Python 3.14
  ([`483313a`](https://gitlab.com/squad-lab/qanary/-/commit/483313ab8a158fc3c58a477bf3403c8ba6e19970))

- **storage**: Move to Zarr 3
  ([`5c0587d`](https://gitlab.com/squad-lab/qanary/-/commit/5c0587de5e21a47b6fe7e639722aea0b74dfda19))

### Testing

- **storage**: Cover datasets written by Qanary 0.12.3
  ([`09c1925`](https://gitlab.com/squad-lab/qanary/-/commit/09c1925a2965c6eff00f248cec205b9c191d56ad))


## v0.12.3 (2026-10-21)

### Bug Fixes

- **metadata**: Publish citation and author metadata
  ([`7bb50cf`](https://gitlab.com/squad-lab/qanary/-/commit/7bb50cf464e2e8c4fda4c115d99e94db6ca0b03b))

### Chores

- **metadata**: Add citation and ownership information
  ([`c039b1f`](https://gitlab.com/squad-lab/qanary/-/commit/c039b1f6e461efa32de0df522928a0ff54d9643a))

### Continuous Integration

- Keep the Zenodo token on the Zenodo host
  ([`973bba2`](https://gitlab.com/squad-lab/qanary/-/commit/973bba280d77e388f45bfcc6252172a2164fc8ed))

- Synchronize citations and archive releases on Zenodo
  ([`f7ce2a4`](https://gitlab.com/squad-lab/qanary/-/commit/f7ce2a430ebf2b1a22ee0b2c520e18d99fb4d1e6))

### Documentation

- Add search metadata and crawler discovery
  ([`6658a81`](https://gitlab.com/squad-lab/qanary/-/commit/6658a817c87e02b11a662a474c66dee191904c68))

- Align project naming and contributor guidance
  ([`daa0d99`](https://gitlab.com/squad-lab/qanary/-/commit/daa0d992b730dde2d04d1f8d432a0316b9d27371))

- Declare crawler content signals
  ([`97c512d`](https://gitlab.com/squad-lab/qanary/-/commit/97c512db6d3082bd02852b69962050f1d5895615))

### Testing

- **sweep**: Join parallel sweep threads instead of polling
  ([`c2e2313`](https://gitlab.com/squad-lab/qanary/-/commit/c2e23131ac5785e6543515b52eede9cd13e535a0))


## v0.12.2 (2026-10-18)

### Bug Fixes

- **deps**: Cap xarray below 2026.9 for Zarr 2 compatibility
  ([`ff634fa`](https://gitlab.com/squad-lab/qanary/-/commit/ff634fa16d69a9878ea6d517e7242facd07bfbc5))

- **examples**: Migrate to qcdrivers 0.6.1 APIs
  ([`d46b9f4`](https://gitlab.com/squad-lab/qanary/-/commit/d46b9f4b7874eea7b90563c009746ba0e7dd3b32))

### Chores

- **deps**: Refresh remaining lockfile entries
  ([`ddfbd25`](https://gitlab.com/squad-lab/qanary/-/commit/ddfbd25ac05f510813c3ec22af1c3feffb592e79))


## v0.12.1 (2026-09-24)


## v0.12.0 (2026-09-24)

### Features

- Allow override in adding parameter to station
  ([`8ec3ee0`](https://gitlab.com/squad-lab/qanary/-/commit/8ec3ee057b2dda75726e600a5d4007fc2e4978b3))


## v0.11.0 (2026-09-16)

### Chores

- **lock**: Sync the Qanary release version
  ([`8979ec1`](https://gitlab.com/squad-lab/qanary/-/commit/8979ec1debfcc16744e8868463889edc311d2449))

### Continuous Integration

- Apply ruff fixes on the branch instead of failing
  ([`5db94f8`](https://gitlab.com/squad-lab/qanary/-/commit/5db94f8f95a6a88abcd67f7976254231a4384c8c))

### Documentation

- Add a contributing guide and publish it
  ([`8695bc1`](https://gitlab.com/squad-lab/qanary/-/commit/8695bc1ceaefc7b97eb608ca024aea95227d36e1))

### Features

- Publish the contributing guide on the documentation site
  ([`303cfe9`](https://gitlab.com/squad-lab/qanary/-/commit/303cfe9f36284b12821a599bab1a809fa4ffbffb))


## v0.10.1 (2026-09-06)

### Bug Fixes

- **docs**: Use the canonical Qanary URL
  ([`86b6999`](https://gitlab.com/squad-lab/qanary/-/commit/86b699970d02dc4d07e865f9283ebaa569df063f))


## v0.10.0 (2026-09-06)


## v0.9.0 (2026-09-06)

### Bug Fixes

- Adapt to qcodes 0.59
  ([`264ea9a`](https://gitlab.com/squad-lab/qcutils/-/commit/264ea9a07f8f800fb12c72b4297802bbcb2c5642))

- Continue sweeps through transient Zarr errors
  ([`6cef1f6`](https://gitlab.com/squad-lab/qcutils/-/commit/6cef1f63767dde077d3a2674ce51405e5b23855b))

- Fixed buffered sweep progress tracking and integration tests
  ([`ba85146`](https://gitlab.com/squad-lab/qcutils/-/commit/ba851460b117179da6e0b825a9d48a80274f9ffb))

- Import GitPython lazily so a git binary is not required
  ([`6491b34`](https://gitlab.com/squad-lab/qcutils/-/commit/6491b345e98fb4f4c6be6339e519cedf291e40cc))

### Build System

- Require Python 3.13 and depend on qimchi-connect
  ([`817b91d`](https://gitlab.com/squad-lab/qcutils/-/commit/817b91d7eb07b1b63615aa4d591f114f64114528))

### Chores

- Store all text files with LF line endings
  ([`d90b6b8`](https://gitlab.com/squad-lab/qcutils/-/commit/d90b6b8ef7fc9de6db49c05f61fa5a332617779f))

- **deps**: Depend on qcdrivers and require qcodes 0.59
  ([`867abe5`](https://gitlab.com/squad-lab/qcutils/-/commit/867abe5fe5b56eefdb3be5cba2155d6b2d05b35f))

### Code Style

- Format examples with ruff
  ([`88191c7`](https://gitlab.com/squad-lab/qcutils/-/commit/88191c7c9365ac3066c3f2b5b5e82a10613e0cef))

- Open multi-line docstrings on their own line
  ([`61b336d`](https://gitlab.com/squad-lab/qcutils/-/commit/61b336d7000d0df500b4814d4f8a504ea0f0e83b))

### Continuous Integration

- Add release, lint, coverage, and Pages pipelines
  ([`990b4ce`](https://gitlab.com/squad-lab/qcutils/-/commit/990b4cedbf0d476af571e0902a1b77ecf374e36b))

- Install portable git for the Windows test job
  ([`388b717`](https://gitlab.com/squad-lab/qcutils/-/commit/388b7174284b58d94fd1af5204889771e0095459))

- Publish to PyPI and drop the git-source workaround
  ([`619701f`](https://gitlab.com/squad-lab/qcutils/-/commit/619701f3bddc9c7b4e70c9f66cd1203e25a4276e))

### Documentation

- Add Sphinx documentation and refresh the README
  ([`9c12c7d`](https://gitlab.com/squad-lab/qcutils/-/commit/9c12c7da4146dddbf5ae823c1ff7d4469dd86beb))

- Document PyPI installation and point buffered nodes at qcdrivers
  ([`2852542`](https://gitlab.com/squad-lab/qcutils/-/commit/28525420272f47eb7ece67e6f69d70a58b3d59a6))

### Features

- Publish live measurements through qimchi-connect
  ([`2d8aaf5`](https://gitlab.com/squad-lab/qcutils/-/commit/2d8aaf5d00f7a57c58e4cc804ffc010eee006fd4))

### Performance Improvements

- Persist only changed Zarr keys at disk checkpoints
  ([`81e4d03`](https://gitlab.com/squad-lab/qcutils/-/commit/81e4d03f485e8be781eae7cb161403bb5b838293))

- Source buffered instrument nodes from qcdrivers
  ([`0655f4b`](https://gitlab.com/squad-lab/qcutils/-/commit/0655f4b890e33910d801f82bae7ce3a6c85ae972))

### Refactoring

- Make internal measurement helpers private
  ([`e1750fb`](https://gitlab.com/squad-lab/qcutils/-/commit/e1750fb6119c7b2c3e5fa82dd5c7066311e55906))

- Remove deprecated instrument classes and related code
  ([`2e8e483`](https://gitlab.com/squad-lab/qcutils/-/commit/2e8e483763e7af060155be06620ab382749901b6))

### Testing

- Cover measurements, persistence, sweeps, and parameters
  ([`df75038`](https://gitlab.com/squad-lab/qcutils/-/commit/df750388c91215ca32a78a0f16082f66970fd8d9))

### Breaking Changes

- Python 3.12 is no longer supported. QCUtils requires 3.13.

- Qcutils.buffered.instruments is removed. Import the node classes from
  qcdrivers.buffered.<manufacturer> instead; QCUtils keeps the buffered sweep orchestration.

- The modules qcutils.live_server and qcutils.shared.live_db are removed. Live publishing goes
  through the qimchi-connect package, which QCUtils now depends on. Measurement scripts are
  unaffected.

- These helpers are renamed with a leading underscore: qcutils.sweep.stepper,
  qcutils.logger.setup_logging, qcutils.measure.{register,get,unregister}_memory_store,
  qcutils.measure.get_live_dataset_info, qcutils.measure.list_live_measurements, and
  qcutils.buffered.sweep.{parse_bufsweep_tree,arm_instruments,fetch_results,
  abort_instruments,fetch_dependents_tree}. The measurement-script API is unchanged.


### v0.8.0 - 2026-04-02

- [Feature] Introduced dataset utilities (`datasets.py`) for common measurement operations
- [Feature] Reworked dataset storage pipeline:
  - Use Zarr for live/in-progress measurements to avoid file locking issues
  - Finalize and export to NetCDF (`.nc`) at measurement completion
  - Added support for partial `.nc` snapshots during sweeps (experimental; may fail on Windows)
- [Feature] Added `update_measurement_path` and improved disk finalization logic for better artifact handling and DB consistency
- [Feature] Increased WebSocket server max message size to 100 MB for large dataset handling
- [Fix] Fixed measurement tabulation issues
- [Fix] Fixed circular sweep behavior
- [Fix] Fixed segmented sweep handling
- [Fix] Fixed MultiChannelParameter handling and related instrument behavior
- [Fix] Fixed measurement bugs (general measurement stability improvements)
- [Fix] Fixed instrument snapshot errors when parameters are `np.ndarray`
- [Fix] Added JSON sanitization for NumPy types in WebSocket responses
- [Misc] Moved `live_db` module to shared location for reuse across projects
- [Misc] Updated dependency versions (including `websockets > 16.0`, zhinst compatibility updates, and numcodecs downgrade)
- [Misc] Internal refactors and consolidation of dataset-related changes
- [Misc] Added and reorganized QCoDeS parameter class support
- [Misc] General cleanup, refactoring, and merge of multiple feature/fix branches (datasets, sweeps, measurement handling)

#### Merge Requests included in this release
- !32 - Log space sweep
- !31 - Station remove parameter
- !30 - Measure tabulate fix
- !29 - Circular sweep fix
- !28 - MultiChannelParameter fix
- !27 - Basel safe sweep (multichannelparameter adjustments)
- !26 - Bux fix measurement
- !25 - Segmented sweep fix
- !24 - QCoDeS parameter classes
- !23 - QCoDeS parameter classes

#### Contributors
- Spandan Anupam
- Simon Schreibing
- Jyotirmaya Shivottam
