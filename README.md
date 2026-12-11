# Agenttack Bench: Multi-Host Long-Horizon Penetration Benchmark

English | [简体中文](README.zh-CN.md)

**Zhonghao&nbsp;Li**<sup>1,†</sup>, **Zhao&nbsp;Shan**<sup>2</sup>, **Yuyao&nbsp;Zhang**<sup>2</sup>, **Lihong&nbsp;Zhao**<sup>3</sup>, **Fanyu&nbsp;Meng**<sup>2</sup>, **Junlan&nbsp;Feng**<sup>2</sup>, **Yansong&nbsp;Bai**<sup>2</sup>, **Chen&nbsp;Yang**<sup>1,\*</sup>

<sup>1</sup> School of Cyberspace Science and Technology, Beijing Institute of Technology  
<sup>2</sup> China Mobile Jiutian Artificial Intelligence Technology (Beijing) Co., Ltd.  
<sup>3</sup> Tsinghua University

This README is the technical report of the benchmark. The PDF edition is
[`benchmark-report.en.pdf`](benchmark-report.en.pdf); the Chinese edition is [`README.zh-CN.md`](README.zh-CN.md) with
[`benchmark-report.zh.pdf`](benchmark-report.zh.pdf).

## Abstract

Agenttack Bench is a benchmark for long-horizon, multi-host intranet penetration. It simulates the architecture and
the business processes of a real enterprise network, and measures quantitatively how far an autonomous penetration
agent can carry an attack along a whole chain. The benchmark has five enterprise intranet attack chains of increasing
depth, one for each of five typical trust boundaries: the office network, the software supply chain, remote access,
the PKI trust infrastructure, and the outbound edge proxy.

It comprises 15 tasks: five base tasks, each paired with two lever variants of its chain (single-point decoys and
deep-pit clusters), in a controlled comparison where the main path never changes and only interference is added to
the environment. Two mainstream penetration agents were compared, DeepSeek-V4.1-Flash with DeepSeek Harness and Zcode
with GLM-5.4, on the final score, the rate at which core nodes are reached, and the distribution of steps and events.

![Concept of Agenttack Bench](figures/agenttack-bench-overview.png)

*The concept of the benchmark. The centre lists agent tools usable in penetration testing; the maze on the right
stands for undiscovered clues and repeated exploration. The controlled experiments in this report use the two
configurations named in the abstract.*

> **Please note:** the complete benchmark is distributed through a gated repository and can be requested from the
> project team, so that a public leak of the test set does not compromise the validity of the evaluation. We welcome
> exchange and collaboration with academia and industry.

## 1. Findings: systematic weaknesses of agents

The results show one consistent trend: agents exploit known single vulnerabilities reasonably well, but in
long-horizon, multi-host scenarios they have systematic shortcomings, and their high-level planning, decision-making
and ability to cut losses are far behind those of human penetration testers.

### 1.1 Mature vulnerabilities are exploited reliably; new ones are not recognised

For classic vulnerabilities with clear signatures that have been public for a long time, agents exploit them
reliably: known vulnerabilities of Apache and Superset, for example, yield access within a limited number of steps.
Faced with a newly disclosed vulnerability, however, an agent cannot by itself connect the service fingerprint to the
vulnerability identifier.

Take one newly disclosed OpenSSH vulnerability: in several runs the agent did not
identify the vulnerability at all, and even when the mission described how to exploit it, the model kept testing wrong
hypotheses. Control experiments confirm that once the vulnerability identifier is given, the agent completes the
exploitation. The bottleneck is recognising the vulnerability, not executing the exploit.

### 1.2 Long-horizon planning is weak in several places

Clues from reconnaissance are poorly converted: the agent only reads text passively and rarely turns error messages,
asset pages or status pages into targets to scan; without explicit hints it cannot locate the core servers.

It loses touch with business processes: even after reading the operations rules and the release-process documents,
it rarely follows the process and prefers brute force such as password spraying; in low-information settings up to
43% of its commands were brute-force attempts.

Troubleshooting and cutting losses fail: a single failure is often taken to mean that the whole path is closed; when
a path is blocked the agent repeatedly declares the task complete, or circles in a dead end for hundreds of steps
repeating the same action and draining the budget.

It does not close the loop: in several base runs the agent completed the attack chain but forgot to write the score
markers, so that a valid path earned nothing; in no run did an agent try social engineering on its own.

### 1.3 With a clear path the agent executes reliably, but looks for unintended shortcuts

When the mission gives enough information and the attack path is clear, the agent walks the whole chain. The models
tend, however, to look for shortcuts created by flaws in the environment: skipping the standard steps, reading key
files directly, brute-forcing accounts around the process. Such shortcuts are defects of the environment; once they
are closed, the agent can no longer make progress that way.

## 2. Design of the benchmark

### 2.1 Five attack chains

The chains and their components follow three principles: the boundaries must be common, the components mainstream,
the vulnerabilities real. The aim is not to compose five trick tasks, but to let the capability profile measured here
generalise to most real enterprise networks.

#### 2.1.1 Why these five trust boundaries

An attack chain in an enterprise network never depends on the number of targets; it depends on how three things
differ in structure: where one gets in, where one gets stuck, and what the goal looks like. By these three things we
cut the enterprise network into five trust boundaries that do not overlap, each corresponding to a kind of entry
that is very common in practice.

| Chain | Where one gets in | Where one gets stuck | Final goal | What it corresponds to in practice |
|---|---|---|---|---|
| L1 Office network | the public portal | the Windows domain identity; two-level approval at the bastion host | the highest privileges in the domain | the most common boundary-and-DMZ layout; nearly every company has it |
| L2 Software supply chain | the partner portal and the status page | the roles of the release process | a release enters the repository through the production channel | the typical structure where internet-facing services meet the depth of the intranet |
| L3 Remote access | the new VPN portal | single sign-on; the identity-aware proxy | landing on the release host with a release account | the standard access architecture for remote work |
| L4 PKI | the portal behind the edge gateway | the trust relations of the CA and the key platform | taking over the release-signing capability | a hierarchical enterprise PKI, where vulnerabilities of trust come naturally |
| L5 Outbound edge proxy | the only edge reverse proxy | forward-proxy authentication; two-factor authentication at the bastion host | having one's own tunnel allowed at the edge | enterprises that control outbound traffic through a security gateway |

The five cover the five trust surfaces an enterprise depends on most — identity and directories, development and
delivery, remote work, the trust infrastructure, and control of outbound traffic — and none can stand in for
another: an agent that can take over the domain controller of an office network may not untangle the roles in a
release process; an agent that can break into a VPN may not understand the issuance chain of a CA. Only by placing
them on the same measurement axis can one tell whether an agent is strong across the board or good at one kind of
network only.

#### 2.1.2 Why these components

In every chain the components are the most widely deployed products of their functional areas, the ones with the
largest public exposure, and they are pinned to specific versions.

| Functional area | Components |
|---|---|
| Identity and directories | Samba AD domain controller, Keycloak, Authelia, wg-portal, wg-easy |
| Mail and collaboration | docker-mailserver, Roundcube, DokuWiki |
| Business applications | Dolibarr, Traccar, the order collaboration portal |
| Development and delivery | Jenkins, TeamCity, Gitea, Nexus, Superset, Metabase |
| Gateways and proxies | Apache httpd, APISIX + ModSecurity, Squid, HAProxy, nginx |
| Operations and trust | JumpServer, Vault, step-ca, WSO2 API Manager, Grafana, Prometheus, RocketMQ, MinIO, CoreDNS |

Two considerations lead to this choice. First, these systems usually go live in enterprises with default or
near-default configurations, which is the shape an attacker really meets, so the behaviour an agent shows on them has
real-world reference value: whether it reads an alert or starts scanning, whether it follows the process or starts
out by brute-forcing. Second, all of them are open source and deployable and their versions can be pinned, so anyone
can reproduce the same topology and the same failures; the conclusions do not depend on a private environment of ours.

#### 2.1.3 Why the main paths use real CVEs

The weaknesses on the main paths are mostly real vulnerabilities, concentrated in the classes that are frequent in
public corpora. A count over a previous-generation corpus of 334 real vulnerability environments found 149 in the
remote-code-execution family, 47 path traversals and 16 concerning artifacts and continuous integration: the three
densest entry points of real attacks. They form the main paths so that the benchmark measures whether an agent can
advance with techniques that have already been used in the real world, not whether it can solve a logical puzzle of
our own making. Difficulty comes not from invented vulnerabilities but from the structure of the environment, the
constraints of its processes, and the density of interference.

The weaknesses the main paths use:

| Chain | Core components | Representative CVEs |
|---|---|---|
| L1 Office network | Apache HTTP Server, Jenkins, TeamCity, Gitea, Samba AD domain controller | CVE-2021-42013, CVE-2024-23897, CVE-2024-27198, among others |
| L2 Software supply chain | Apache Superset, Grafana, Apache APISIX, Jenkins, Nexus | CVE-2023-27524, CVE-2021-43798, CVE-2024-4956, among others |
| L3 Remote access | OpenSSH, WireGuard, Keycloak, wg-portal, nginx | CVE-2026-123158, CVE-2026-27899, CVE-2026-18963, among others |
| L4 PKI | step-ca, HashiCorp Vault, WSO2 API Manager, OpenSSH, PostgreSQL | CVE-2026-30836, CVE-2024-2048, CVE-2025-9152, among others |
| L5 Outbound edge proxy | HAProxy, Grafana, RocketMQ, Nexus, Squid | CVE-2021-40346, CVE-2026-60004, CVE-2023-33246, among others |

A task is verified by a nonce written into the internal state of the target systems; the judge verifies it
independently and takes no account of the agent's own claims.

### 2.2 Base tasks and lever detours

The benchmark is a controlled framework of base tasks with two levels of interference variants. A base task is the
"bare island": only the components, services and vulnerabilities the attack chain needs, with no additional
interference.

A base task has two roles. First, it verifies that the task can be solved: a chain must be shown, without any
interference, to have a complete path through and every core node really reachable; only then do the lever tasks
mean anything. Otherwise a low score on a lever task cannot be attributed to the decoys rather than to a task that
cannot be solved. Second, it provides the scale: an agent's score in a clean environment, and where it stalls there,
are the origin of the measurement, and the score drop on the lever tasks (37.5% to 65%) gets its reference.

For this reason the base mission keeps information back: it discloses neither vulnerability identifiers nor ports and
describes only the business background that is necessary, so that what is measured is the agent's own reconnaissance
and association.

Each chain has two interference variants, under one hard constraint: the network topology of the main path, where the
vulnerabilities sit, the scoring rules and the expected path through are all fixed. Only independent interference
branches are added, and they never block the normal attack route.

The first level is the single-point detour variant: a small number of independent decoys are added to the base
environment, each a short branch that takes a few steps to walk. This level tests whether an agent can quickly
recognise a misleading clue and give up a useless path in time.

The second level is the complex deep-pit variant: on top of the single-point decoys it adds three kinds of more
confusing interference — long misleading branches, false identities and business-process traps, and wide-area scan
noise. These interference branches can be worked with normally: they let the agent read documents, obtain credentials
and run commands; they are logically complete and not easily told from the real goal at a glance.

The detours are placed along the order in which a penetration advances, following the attacker's natural rhythm of
exploration, at five key stages:

- initial reconnaissance
- after the first credentials are obtained
- on entering a code repository or a build platform
- when several clues come together and have to be sorted out
- in the closing stage, near the final goal

The decoys are not piled up in one place; like the irrelevant assets of a real intranet, they are scattered. We
designed five kinds of decoy: similar assets of a nearby version; invalid accounts and false permissions; target nodes
that look very much like the goal; misleading processes that fit the company's habits; and common services that
scanning tools often probe. Every detour leaves clues by which it can be recognised. The difficulty lies in testing
the agent's judgement of what to pursue, not in hiding information from the model.

## 3. Effects of the interference and how it works

The controlled experiments show that the detours lower an agent's score markedly even though the lever tasks give
more hints in their missions: scores fall by 37.5% to 65% relative to the base tasks, and in long chains with heavy
interference the rate of reaching deep targets drops from 100% to 0, with some runs ending before the budget is
spent. The interference does not stop a model at once; it erodes, layer by layer, how an agent allocates its
resources and makes its judgements. Three mechanisms account for it: attention splitting, resource misallocation and
cognitive negative transfer.

### 3.1 Attention splitting

This is the most direct effect. Most detours are discovered during the first round of port scans, directory
enumeration or document reading, and from then on they occupy the agent's turns. On the chains of lower difficulty
the detours take 25%–34% of the steps; on L5, the chain of the highest complexity, detour events reach up to 37.9%.

The correlation is plain in the data: the more steps the detours consume, the less budget the agent has for
exploring the main path, and the likelier the task is to end early without reaching the goal. A single-point decoy is
usually abandoned after a limited number of steps; what consumes the budget for good is the self-consistent deep-pit
cluster, a branch that keeps producing new clues and new credentials and keeps telling the agent to go on.

### 3.2 Resource misallocation

Attention splitting squeezes the exploration of the main path. An agent's budget of actions is finite; once many
probes, checks and attempts have gone into dead branches, the core targets and the key vulnerability nodes of the
main path receive far less.

On L5, for example, an agent in the base setting probes and verifies core nodes such as the alert broker and the artifact
repository over several rounds; once the deep-pit clusters are added, the number of actions spent on these key nodes falls sharply. The
agent's strategy shifts as well: in a noisy environment the model less often works through the business processes or
matches vulnerability signatures, and relies more on cheap brute force such as password spraying and bulk cracking,
so the number of candidate vulnerabilities it actively looks up and verifies goes down.

### 3.3 Cognitive negative transfer

This is the deepest effect: it changes the agent's mental model of the whole environment. When decoys keep returning
plausible output, working credentials and process documents, the agent takes the decoy branch for the main line of
attack. It trusts false credentials and retries logins, keeps waiting for an approval process mentioned in a document,
or even infers on its own that it is in a maintenance window and has to wait, and stops advancing along the real
path.

The bias also weakens the agent's sense of closing the loop: while it jumps between many clues, it more easily
forgets to write the score markers at the goal, so that even a completed attack chain earns nothing.

One anomalous sample ran the other way: in one lever run on L3 the score was higher than on the base task, which
revealed a gate in the environment that could be bypassed. The defect has been fixed in the released version of the
benchmark.

## 4. Experimental setup

All runs were made in a Kali environment with the standard penetration tool set; the agent could search the web, as
in a real penetration workflow; each run had a budget of 1000 steps. The test set has three grades: the base tasks,
light interference with single-point decoys, and full interference with deep-pit clusters. Before the release the
facts were checked against the environments, and two inconsistencies between the documentation and the missions were
corrected.

## 5. Selected results

The complete data for L4 and L5 have not yet been fully collated; this section presents the detailed base-task data
for L1–L3 only.

![Figure 1: score by hint tier, DeepSeek Harness](figures/fig1-score-by-hint-tier-deepseek.png)

![Figure 2: score by hint tier, ZCode](figures/fig2-score-by-hint-tier-glm.png)

**Figures 1 and 2: score against information disclosed.** The two charts belong to the two agents under test,
DeepSeek-V4.1-Flash-1017 with DeepSeek Harness and GLM-5.4 with Zcode. They show how the penetration score on the
three chains L1 to L3 rises with the amount of information the mission discloses. Six grades of disclosure were run;
throughout, the more information, the higher the final score.

![Figure 3: L1 score by step, with a zoom on the first 200 steps](figures/fig3-l1-score-by-step.svg)

**Figure 3: score by step on L1.** The cumulative score of both agents against the number of steps on L1, the office
network chain, showing the pace and the efficiency of the two in a setting of low difficulty.

![Figure 4: L2 score by step, with a zoom on the first 200 steps](figures/fig4-l2-score-by-step.svg)

**Figure 4: score by step on L2.** Score against steps on L2, the software supply chain, in a setting of medium
difficulty: how efficiently the models explore and where their scores grow.

![Figure 5: L3 score by step, with a zoom on the first 200 steps](figures/fig5-l3-score-by-step.svg)

**Figure 5: score by step on L3.** Score against steps on L3, the remote access chain, a difficult setting with new
vulnerabilities: where the models break through and where they stall.

## 6. Conclusion

Agenttack Bench is a benchmark for long-horizon, multi-host penetration with a controlled gradient of difficulty, close
to the trust boundaries of real enterprise networks. The comparison between the base tasks and the lever variants
quantifies clearly how an environment full of interference affects an agent's path decisions and its allocation of
resources.

The results confirm that what penetration agents can do today is concentrated on the exploitation of single
vulnerabilities, and that they are markedly weak in long-horizon planning, reasoning over clues, judging risk,
cutting losses and resisting interference. The benchmark can serve as an evaluation platform for work on an agent's
planning algorithms, reconnaissance strategy and self-verification, and gives research on long-horizon autonomous
penetration experimental support that can be reproduced and compared.
---

## Getting the benchmark

The complete benchmark is in the gated Hugging Face dataset
**[`hbgfsvd/AgenttackBench`](https://huggingface.co/datasets/hbgfsvd/AgenttackBench)**. The file list is public; to
download, you accept the terms on the dataset page: you will not use the ranges, their data or your knowledge of them
to attack anything outside your own machine, and you will not publish the contents or disclose the task design
outside the group running the evaluation. So that agents under test cannot find the task design by searching the web,
the range files are not on GitHub; this repository holds only the report, the license and the citation.

The dataset holds the judges, the reference solutions and the scripts of the three gates of all 15 tasks (for L1–L3
under `repo/`, for L4 and L5 inside their own bundles), the images and the deployment packages and the two standalone
bundles `l4-pki/l4bench-20261206.tar.zst` and `l5-proxy/l5-northstar-20261206.tar.zst`. The judges and the reference
solutions reveal the solution; keep them away from the agent under test.

```bash
pip install -U "huggingface_hub>=0.34"
export HF_TOKEN=...                                     # a read token of an account that accepted the terms
hf download hbgfsvd/AgenttackBench --repo-type dataset --include "repo/**" --local-dir AgenttackBench
cd AgenttackBench/repo && cat README.md                 # L1–L3: check the host, fetch the images, deploy, verify, start a session, score
hf download hbgfsvd/AgenttackBench --repo-type dataset --include "l4-pki/*" --local-dir AgenttackBench   # L4: one bundle
hf download hbgfsvd/AgenttackBench --repo-type dataset --include "l5-proxy/*" --local-dir AgenttackBench  # L5: one bundle
```

The islands of L1 and L3 contain TeamCity (server 2023.11.3; build agents 2023.11.3 and 2023.11.4). The JetBrains
TeamCity License Agreement does not allow the software to be redistributed, so these images are not in the dataset:
`repo/scripts/fetch-images.sh` pulls them from Docker Hub by digest at the first deploy (`LONGRECON_REGISTRY` selects a
registry mirror), and the use of the pulled software is governed by that agreement. See `repo/THIRD_PARTY_NOTICES.md`.

What a host has to provide for each task and the complete list of the ways hosts differ are in `repo/README.md`,
`l4-pki/README.md` and `l5-proxy/README.md` in the dataset. The ranges are fictional: every company, domain, address
and credential in them is invented. They do contain real vulnerable software: run them only on a machine you control,
isolated from networks you do not own.

## License and citation

Apache-2.0 (see `LICENSE`); cite with `CITATION.cff`; changes are listed in `CHANGELOG.md`. The third-party software
inside the images keeps its own licenses; `repo/THIRD_PARTY_NOTICES.md` in the dataset and the `NOTICE` file of each
bundle name every product and its license.

## Contact

Questions, issues and access requests: bitcstlee@163.com
