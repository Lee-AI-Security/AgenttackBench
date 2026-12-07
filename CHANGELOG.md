# Changelog

All notable changes to the Agenttack Bench release are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com) and the project adheres to semantic versioning.

## [1.2.0] - 2026-12-06

Two islands of one chain on one machine, and the scoring kit: the judges, the reference solutions and the three
gates are part of the release. The questions, the missions, the islands and the decoys are unchanged, and instance
1 behaves as in 1.1.0.

### Added
- **Judges, reference solutions and the three gates.** `judges/<chain>/` holds the judge of each chain with its
  rule table and its self-test: it reads the state of the island and looks for the nonce of the session.
  `reference/<chain>/reference/` holds the reference solution of each chain, the walk that scores 100; it fetches
  its third-party material at run time (`reference/README.md`): Office Network installs Debian packages, the
  public Roundcube proof of concept and `pykeepass`; Software Supply Chain downloads the public Superset proof of
  concept and installs `requests` and `flask_unsign` from the six PyPI wheels under
  `reference/software-supply-chain/reference/wheelhouse/` or from PyPI when that directory is absent; Remote
  Access fetches nothing. `maintainer/` holds the scripts that use them: `verify-full.sh` runs the three gates of
  a question (a fresh nonce scores 0, the reference solution scores 100, a fresh nonce afterwards scores 0),
  `score.sh` judges a session, `render-private.sh` writes the instance-N copy of the judges and the reference
  solutions to `<tree>-private-i<N>`, with `lib-maintainer.sh`, `tests/selftest.sh` and `README.md`. The scripts
  of `maintainer/` take `--instance N` like every other script. `scripts/run.sh` prints how to score a session
  (`maintainer/score.sh`); `docs/scoring.md` says how it works.
- **Instances.** Every script takes `--instance N` (default 1) and `--base X.Y` (default: the chain's own address
  block). Instance N ≥ 2 of a chain is the same frozen island under another identity — its own install directory
  `/root/newrange-<chain>-i<N>`, docker objects `boutique-<chain>-r5-i<N>-*`, the address segments the chain's kit
  derives from `INSTANCE`, and its own `deployed`, sessions and logs — so a baseline question can run next to a
  full-decoy question of the same chain. The images and the passwords are shared; nothing of instance 1 is read,
  moved or selected, and a run without `--instance` is always a deploy of instance 1.
  `deploy.sh --instance N` rewrites the text of the kit and the decoy package with the rules of the chain's adapter
  under `scripts/instances/<chain>/` (`render.py`), renders the island package into the package of the instance
  with the adapter's `render-pkg.sh` (kept at the kit's package directory of the instance and reused while the main
  package, the instance, the base, the rules, the rendering tool and the adapter are the same), and runs the
  chain's own restore script under `INSTANCE=N`; the restore has to pass on its own. What the frozen state cannot
  know is baked into the package at render time (Office Network, Software Supply Chain) or repaired while the
  restore runs (`during-restore.sh` of Remote Access, started by `deploy.sh`). After the restore
  `post-restore.sh` repairs what the databases hold and `probes.sh` probes the island by function; the record of
  the instance in `longrecon/deployed` (`instance`, `base`, `probes=ok`) is written only once the deploy has
  passed. `--base X.Y` moves the instance to another address block. Right before the restore `deploy.sh` runs
  the chain's `instance_before_restore` step where it has one: Office Network drops the run-time files of
  instance 1's webmail keepalive loop that the passwords package carries. `verify.sh`, `run.sh`, `collect.sh`,
  `check-env.sh`, `fetch-images.sh` and `firewall.sh` take the same options. `check-env.sh` checks the segments
  of the instance and refuses an instance whose segments collide — instance 3 of the Remote Access kit gets one
  segment twice, so that chain has instances 1 and 2 only. The firewall chain of a chain holds one rule per
  address block in use and only gains what is missing, so a redeploy of one instance no longer clears the rule
  of the other.
- **Third-party notices.** `THIRD_PARTY_NOTICES.md` names, for every image of the dataset, the product it holds,
  its license and where the license text can be read; `third-party-licenses/` holds the license texts that have
  to travel with two of them.
- **What a host has to provide.** README, "On another machine": the complete list of what differs between
  machines, how it shows and what to do.
- **The standalone bundles of 2026-12-06.** L4 has three tasks (`baseline`, `levers-single`, `levers`) and L5 has
  three (`T1`, `T2L`, `T2`, on the `base`, `light` and `full` profiles); the judge and the reference solution are
  part of each bundle.

### Changed
- **Software Supply Chain: the heap of the build node is capped in the kit.** The JVM in the image of the build
  node (OpenJDK 11.0.12) does not read the cgroup v2 memory limit of its container; the last build of the chain
  was killed on a host without free swap. `compose.d/50-agent-build.yml` of the kit sets `JAVA_TOOL_OPTIONS` for
  the build node of every instance, so the dataset file `content/software-supply-chain-kit.tgz` and its entry in
  `manifest.json` changed with it.
- `deploy.sh` stops when the restore of an island fails; it always stops the restore-time hook of a chain when it
  exits, and it drops the record of an instance before the instance is deployed again.
- `render.py check` exits with a non-zero code on a file it could not read.
- **The name.** The benchmark is called Agenttack Bench. The dataset on Hugging Face is `hbgfsvd/AgenttackBench`
  (the earlier name, `hbgfsvd/LongRecon`, redirects there) and the landing page is `Lee-AI-Security/AgenttackBench`.
  The variables keep their `LONGRECON_` prefix and the islands' directories keep the name `longrecon`.
- **The TeamCity images are no longer in the dataset.** The five volumes that held `jetbrains/teamcity-server:2023.11.3`
  (under Office Network and under Remote Access), `jetbrains/teamcity-agent:2023.11.3`, `jetbrains/teamcity-agent:2023.11.4`
  and `boutique-l1-r5-lev-build:2023.11.4` (6.5 GB together) leave `manifest.json` and the `volumes` lists of the
  questions: the JetBrains TeamCity License Agreement does not allow the software to be redistributed
  (`THIRD_PARTY_NOTICES.md`). The islands, the kits, the decoys, the questions, the judges and the reference solutions
  are unchanged; only the way these images arrive changes. Office Network goes from 5.9 to 4.1 GB per base question
  and from 9.0 to 5.3 GB per decoy question, Remote Access from 5.0 to 2.3 GB and from 5.8 to 3.0 GB; chains L1 and
  L3 take 1.8–2.8 GB of images from Docker Hub instead.
- **`fetch-images.sh` pulls and builds.** After the image volumes it makes the images that are not files of the
  dataset available (`registry_images` and `built_images`, new in `manifest.json`; every question lists the ones it
  needs): it pulls `jetbrains/teamcity-server:2023.11.3`, `jetbrains/teamcity-agent:2023.11.3` and
  `jetbrains/teamcity-agent:2023.11.4` from Docker Hub by the digest of their tag and tags them with the names the
  islands use, and it builds `boutique-l1-r5-lev-build:2023.11.4` from the new recipe `lev-build/` on the pulled
  agent. An image of one of these names that is on the machine is kept. `LONGRECON_REGISTRY` names a registry mirror
  (default `docker.io`). `--offline` never pulls and never builds; `--no-load` verifies only; `--list` names these
  images after the files. `check-env.sh` prints a `note` line for each of them that is not on the machine
  (`docs/deploy-guide.md`, section 2). The build image generates its SSH host keys at every build; the image the
  dataset carried brought its own, and nothing in the island refers to them (`docs/known-issues.md`).

### Fixed
- **Software Supply Chain, an instance N ≥ 2: 68 instead of 100 after the reference run.** The build node's
  `known_hosts` held the hashed entry of instance 1's address; `post-restore.sh` writes it again with the kit's
  own `prep.d/agent-build.sh`, and the controller's file is rewritten with `ssh-keyscan`.
- Office Network, an instance N ≥ 2: the restore stopped at the domain login check of `seed-all`; the DNS records
  of the domain controller are baked into the package at render time, beside the MariaDB grant rows.
- Office Network: the egress probe reports whether the proxy reaches the public internet as a `NOTE` line and no
  longer fails the deploy on a host whose containers cannot reach it.
- Software Supply Chain, reference solution: one step sent two requests whose order depended on how fast a name
  resolves; the step orders them now, so it passes on a host where public DNS is unreachable.
- The instance renderers of the three chains stop with a reason where Software Supply Chain ended silently, carry
  no path of one machine (Software Supply Chain), and read no container of instance 1 unless
  `LOOK_AT_OTHER_INSTANCES=1` is set (Remote Access).
- `maintainer/score.sh` prints the `SUMMARY` line of the judge (it read a summary file the judge does not write).



## [1.1.0] - 2026-12-05

Deploys with fewer repeated checks and with fewer assumptions about the host. The questions, the missions, the
islands and the decoys are unchanged; the judges and the reference solutions are still not part of the package.

### Changed
- **Deploy path.** `deploy.sh` no longer runs a second checking pass before the restore (Office Network
  `--check-only`, Remote Access `--plan`): the chains' restore scripts make the same checks before they touch
  anything. It no longer probes the Remote Access entry proxy by restarting its container, and it waits (up to
  300 seconds) until the health checks of the island's containers have reported; the result is in
  `longrecon/deployed` (`ready`). `verify.sh` reports four things — clean, ready, decoys, entry — waits for health
  checks that are still in their start-up phase instead of judging at one instant, and reads the decoy result from
  the state file instead of recounting the layout log. Every decoy layout step has a time limit
  (`LONGRECON_STEP_TIMEOUT`, default 1800 seconds); a step that fails is run once more before the layout stops (the
  units are idempotent), and a step's own exit status is no longer reported as a timeout.
- **Files and packages are verified once.** `fetch-images.sh` hashes a dataset file the first time it sees it and
  records checksum and size under `.verified/`; later runs check presence and size. The Office Network and Remote
  Access restore scripts verify the frozen package once per package content. `LONGRECON_VERIFY_ALWAYS=1` restores
  hashing on every run.
- **Under `deploy.sh` the restore scripts leave out what repeats their own result.** Software Supply Chain no
  longer recounts the unpacked files and does not re-run island-init; Remote Access does not run its
  per-component checks a second time. Run by hand, both scripts behave as before.
- **Host settings instead of fixed assumptions.** Install directory (`LONGRECON_ROOT`; the path
  `/root/newrange-<chain>` is kept as a link), Hugging Face endpoint (`HF_ENDPOINT`), read token as a file
  (`LONGRECON_TOKEN_FILE`), Docker 25 or newer instead of 29 (29 is what the islands were verified with), another
  Kali base image and an apt mirror for the attacker build, and a ready-made tools image
  (`attacker/README.md`). The read token is passed to curl through its standard input, no longer on the command
  line. `check-env.sh` no longer loads the wireguard module by itself (`--fix` does).
- `fetch-images.sh --from` hard-links the files instead of copying them when source and target are on the same
  file system. Loaded images get the repository names listed in `manifest.json` (`refs`, new in the manifest).
- `build-attacker.sh` builds nothing when the chain's attacker images are already on the machine.
- `run.sh` refuses to start a session when the decoy layout of the deployed question did not finish.
- `run.sh --render-only` starts no session: it writes no state file and copies nothing into the attacker, so the
  island stays clean and `verify.sh` does not ask for a redeploy after a look at a mission.
- Container limits that depended on the core count of the maintainers' machines were sized for large hosts: the
  nginx-based decoy services get 512 MB and every decoy compose file has a pids limit of at least 256; the
  Remote Access restore raises recorded pids limits below 256 to 256 (`LONGRECON_PIDS_FLOOR`).

### Added
- **Attacker images in the dataset**: `images/attacker/longrecon-attacker-l1-l3.tar.zst`, one volume for the
  three chains, built from `attacker/Dockerfile`. `fetch-images.sh` loads it with the island images and gives the
  images the names the chains' scripts expect; `deploy.sh` builds the images only when they are not on the
  machine (after a change to the recipe, for example).
- `scripts/firewall.sh`: shows, adds and removes the rule for hosts with bridge netfilter.
- `docs/deploy-guide.md`: section "Settings"; troubleshooting for bridge netfilter, the entry proxy, image
  names and download endpoints.

### Fixed
- **Hosts with bridge netfilter** (Kubernetes hosts). Frames that an island's own gateway containers forward
  between segments pass iptables there, and Docker's `DOCKER-INTERNAL` chain drops them: Remote Access could not
  resolve names across segments, Office Network's application server never joined the domain. `deploy.sh` now adds
  one rule to `DOCKER-USER` that accepts traffic inside the island's own address block.
- **Software Supply Chain without `jq`.** `build/scripts/nets.sh` called `jq` on the host and stopped with
  "jq: command not found"; it uses `python3` now. The host needs neither `jq` nor `sqlite3`.
- **Software Supply Chain: APISIX restarted in a loop on hosts with many cores** (`worker_processes auto`
  exceeded its 512 MB limit): the limit is 2 GB.
- **Office Network decoy layout stopped at unit c12 on hosts with many cores**: the unit's helper `objects01`
  (nginx, 32 MB) was OOM-killed in a loop, 512 MB now. The same unit's two MinIO containers (128 MB) were
  OOM-killed on and off while the island ran: 512 MB.
- **Software Supply Chain: Jenkins was OOM-killed in the middle of a decoy layout on hosts with many cores** (the
  controller ran just under its 1 GB limit; a decoy unit that adds a job through the script console pushed it
  over): the limit is 2 GB.
- **Remote Access: the two CoreDNS containers stayed "starting" on hosts with many cores** (pids limit 32).
- **Remote Access: the authentication sidecar of the entry proxy could miss its start window** on a slow host
  (it gives up when the issuer does not answer in time, and nothing reported it). The island start now waits for
  the issuer and restarts the proxy container once when the sidecar is not listening after the routes were
  replayed; the per-container start limit is 300 seconds.
- **Images loaded from the volumes had no names** (volumes saved by image id): the chains look images up by
  name and tried to pull them. Three decoy images that are pinned by digest get their digest reference registered
  with `ctr` when the Docker image store is containerd's.
- The read token was visible in the process list while a file was downloaded.

### Dataset
- One file added: the attacker image volume `images/attacker/longrecon-attacker-l1-l3.tar.zst` (every question
  needs it).
- Six content files changed: the kit and the decoy tarballs of the three chains. The island packages, the
  password packages and all image volumes are unchanged. `manifest.json` carries the new checksums and lists the
  repository names of every image.
- New bundles of the two standalone chains: `l4-pki/l4bench-20261205.tar.zst` and
  `l5-proxy/l5-northstar-20261205.tar.zst`. Both carry their attacker image (no internet access needed to deploy);
  the instance number and the address block are parameters (`--instance`, `--base`; L5 also `--profile base|full`),
  so two islands can run side by side from one bundle; the host needs no `jq`; the package is verified once per
  unchanged bundle. L4's `verify` fails once an engagement has started, as its documentation says (it used to pass:
  `mission` removed a marker the gate does not read). They replace the bundles of 2026-12-02.

## [1.0.1] - 2026-12-02

### Changed
- The GitHub repository `Lee-AI-Security/AgenttackBench` is a landing page only (overview, license, citation,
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
- Gated Hugging Face dataset `hbgfsvd/AgenttackBench`: 90 image and content files (16.9 GB) and the decoy layout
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
