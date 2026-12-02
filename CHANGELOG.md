# Changelog

All notable changes to the LongRecon release are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/) and the project adheres to semantic versioning.

## [1.0.1] - 2026-12-02

### Changed
- The GitHub repository `Lee-AI-Security/LongRecon` is a landing page only (overview, license, citation,
  changelog). The release tree (question definitions, missions, scripts, attacker image recipe, documentation)
  moved into the gated Hugging Face dataset under `repo/`, so that web search does not lead an agent under test
  to the task design. The quick start in the README uses `hf download` instead of `git clone`.
- The gated terms now also ask users not to disclose the task design outside the group running the benchmark.
- Chains L4 and L5 are hosted as standalone bundles under `l4-pki/` and `l5-proxy/` of the same dataset
  (shallow integration; not managed by the L1–L3 scripts).

## [1.0.0] - 2026-12-01

First public release: three chains, nine questions, in two parts (a public repository and a gated dataset).

### Added
- Public repository: the nine question definitions, the English missions (tiers 0–5 and the decoy mission of
  each chain), the command-line scripts (`check-env`, `fetch-images`, `deploy`, `verify`, `run`, `collect`,
  `build-attacker`), the attacker image recipe (`attacker/Dockerfile` with the package lists the authors' machine
  had, plus the probe image recipe), and `manifest.json`.
- Gated Hugging Face dataset `hbgfsvd/LongRecon`: 90 image and content files (16.9 GB) and the decoy layout
  orders. Decoy image files carry opaque names.

### Changed since the internal export of 2026-11-27/28
- The attacker image is no longer shipped: it is rebuilt from `attacker/Dockerfile` (the authors' agent harness
  is not part of it). `deploy.sh` builds it on first use.
- The judges, their scoring tables and the reference solutions are not part of the package and not part of the
  dataset; scoring is done by the maintainers.
- All files written for the release are in English; the Chinese missions and the mission generators are not
  published. The chains' deploy kits and decoy packages were translated.
- `run.sh` generates the session nonce itself and renders the mission; `collect.sh` bundles a session for the
  maintainers.
- `verify.sh` is the soundness check of a deployed question (clean, healthy, decoys laid out, entry reachable)
  and runs no judge.
- Decoy layout stops at the first failing step and names it; the step count is compared with the order file
  (the previous tool could run one step and report success after a unit consumed the order file on stdin).
- Decoy package library check accepts the `remote-access` layout (`lib/lev-lib.sh`).

### Fixed since the internal export of 2026-11-27/28
- `office-network`: the probe image `boutique-l1-r5-attacker:labtools` and one upstream image a decoy unit needs
  are now shipped (units pulled them from Docker Hub on fresh machines); that unit's `files/evidence/`
  share is packaged again (a packaging exclusion rule had dropped it); two units no longer stop the layout on a
  benign non-zero exit; one unit gets the capability its image needs.
- `remote-access`: two upstream images pinned by digest in the decoy package are shipped; the first-time layout
  order initialises the units anything depends on first; one unit creates its state directory; another uses the
  packaged image instead of rebuilding it from an unshipped base; the entry proxy is probed after a restore.
- `software-supply-chain`: the island restore waits for the build server and restarts the build node once if it
  exited before the server was ready (start-up race); two units no longer fail without registry access; two
  units build their image only when it is absent.

### Not in this release
- Judges, scoring tables, reference solutions (maintainers only).
- The attacker image (recipe only).
- The scheduler/harness, session results, trajectories and reports of the internal evaluation.
- Chinese missions and mission generators.
- Wrapper scripts and evaluation results for chains L4 and L5 (hosted as standalone bundles).
