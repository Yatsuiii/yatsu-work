# Yatsu (Raghav Sharma)

I'm Raghav, a Python engineer in Bengaluru, and I'm learning my way into AI, neuroscience and psychology to understand humans. I came at it through agent infrastructure: the protocols and runtimes agents run on (MCP, A2A, Google ADK) and the memory, signing and coordination around them. Now I'm going deeper, checking what brain models and agent memory get right and wrong about how people actually work. What's below is the trail so far: fixes upstream in agent infrastructure, my own agent projects, and evaluation work on brain models.

- GitHub: https://github.com/Yatsuiii
- Email: battyrises@gmail.com
- Stack: Python, Google ADK, A2A, MCP / JSON-RPC, Vertex AI Memory Bank, LangGraph, OpenAI Agents SDK, CrewAI, Rust, Go, TypeScript, Docker, GitHub Actions, PyTorch

## Open source

*17 PRs merged, plus 2 fixes landed in Google ADK*

Fixes and features merged into agent infrastructure other people run: Google's Agent Development Kit, the A2A protocol SDK, agentrust's confidential MCP gateway, and DataHub.

- **google/adk-python** [#6989 · commit 7099ce45](https://github.com/google/adk-python/commit/7099ce45): The A2A message and artifact converters dropped long-running tool ids, so a tool call waiting on human input looked finished. Landed on main through Google's internal merge.
- **google/adk-python** [#6947 · commit 3a37d7ac](https://github.com/google/adk-python/commit/3a37d7ac): VertexAiMemoryBankService.search_memory dropped custom_metadata on every read. Landed on main through Google's internal merge.
- **a2aproject/a2a-python** [#1366](https://github.com/a2aproject/a2a-python/pull/1366): When an agent's executor crashed, the client was still told the task was submitted. The server now records executor failures through the event consumer, so a failed task shows as failed. The in-memory store used in tests hid the race; the database store didn't.
- **agentrust-io/cmcp** [#779 · #768](https://github.com/agentrust-io/cmcp/pull/779): Opt-in sealed TRACE signing key on the TPM tier, and the operator token kept out of the gateway's attestation measurement.
- **agentrust-io/cmcp** [#544 · #556 · #561 · #570](https://github.com/agentrust-io/cmcp/pull/544): Hardened the JSON-RPC gate on both the gateway and the mock upstream, and capped string length in tool arguments.
- **agentrust-io/cmcp** [#574 · #606 · #634 · #661](https://github.com/agentrust-io/cmcp/pulls?q=is%3Apr+is%3Amerged+author%3AYatsuiii): Wrote the execution-correlation proposal and its first execution-state code, made sessions release their resources on every exit path, and wired session_state_path through config and startup.
- **datahub-project/datahub** [#18826 · #18900](https://github.com/datahub-project/datahub/pull/18826): Incident updates no longer wipe fields the caller didn't send, and raiseIncident can take a caller ID so retries are safe.
- **candelahq/candela** [#295](https://github.com/candelahq/candela/pull/295): Flags cost and latency spikes against a rolling baseline.
- **odysseus-dev/odysseus** [#669](https://github.com/odysseus-dev/odysseus/pull/669): Usernames are lowercased when the auth config loads.

[All my PRs](https://github.com/search?q=author%3AYatsuiii+is%3Apr+is%3Amerged&type=pullrequests) · [cMCP list](https://github.com/agentrust-io/cmcp/pulls?q=is%3Apr+is%3Amerged+author%3AYatsuiii)

Stack: Python · MCP / JSON-RPC · A2A · Google ADK · Vertex AI

## Agent projects

### Agent receipts

*Beats its baselines*

A Python SDK that only uses the standard library. It wraps an agent's tool calls and writes a signed, chained record of each one, so someone else can check later, offline, what the agent did. It has adapters for an MCP client, LangGraph, the OpenAI Agents SDK and CrewAI.

Frozen tampering cases caught, of 14:

- agent-receipts: 13 of 14
- unsigned hash chain: 5 of 14
- plain JSONL log: 1 of 14

**What it misses:** someone who holds the key and rewrites history. Anchoring to Rekor catches 10 of 11 frozen rewrite attacks (tested against a local stand-in for the log). It misses the one where every timestamp is moved and re-anchored. Catching that needs an online log search, which I haven't built. There is one live anchor so far, from a demo with a throwaway key: Rekor entry 4033359777. One of the hash chain's 5 catches comes from a flaw in my simulated attacker, so the fair count is 4.

[README and cases](https://github.com/Yatsuiii/reproduction-receipts/blob/main/agent-receipts/README.md)

Stack: Python · Ed25519 · Rekor

### Custody

*Fixture result*

Keeps track of where each agent memory came from, on Vertex AI Memory Bank. If a source turns out to be bad, you remove only the memories that came from it and keep the rest.

Incident demo:

- memories the bad source touched: 32 revoked
- unrelated memories: 575 kept

**Measured on a test setup I built, not a live system.** My fix to google/adk-python ([#6947](https://github.com/google/adk-python/pull/6947)) landed upstream through Google's internal merge.

[Custody](https://github.com/Yatsuiii/reproduction-receipts/tree/main/custody)

Stack: Python · Google ADK · Vertex AI

### Stalefence

*Better than no fencing, with a cost*

When several AI agents work in one repo, one of them can act on files another just changed. Stalefence logs what each agent read and blocks its push if the target branch changed any of it. I based it on real incidents, found by reading 300 random issues out of 20,675 candidates on GitHub.

Silently wrong actions in replay, all change rates pooled (lower is better):

- no fencing: 187
- with fencing: 0
- re-check everything read: 0, 1.84× the false aborts

**The cost:** in a replay of τ-bench retail conversations the problem is rare, about 1 in 4,200 actions at a realistic change rate, and fencing causes about 31 unneeded re-plans for each one it catches. Re-checking everything the agent read also gets to 0, but with 1.84× the false aborts.

[Stalefence](https://github.com/Yatsuiii/reproduction-receipts/tree/main/stalefence)

Stack: Python · git refs with compare-and-swap

### medgate

*A rule script won*

An agent (Nemotron 3 Super on Nebius Token Factory) reads a hospital unit's protocol and drafts FHIR orders, with citations, from each new lab result. Nothing is written until a clinician approves it. Synthetic data only.

Graded runs:

- agent correct: 23 of 27
- hand-coded rule script: more accurate

**A simple hand-written rule script is more accurate than the agent.**

[Repo](https://github.com/Yatsuiii/medgate)

Stack: Python · FHIR · Nemotron

## Evaluation and neuro

### StillHere

*Primary held, secondary failed*

Meta's TRIBE v2 predicts what a healthy listener's brain does during a story. I tested that prediction against real fMRI from people who heard the same story. About 20 tests, each one labelled preregistered, held out or exploratory.

Narratives notthefall · 22 real listeners:

- intact vs shuffled (primary): p = 0.00516
- coarser scramble (secondary): p = 0.0735, failed

**The second preregistered test failed.** Public data from healthy volunteers only. TRIBE v2 is CC BY-NC, so it isn't bundled, and StillHere is for research use only.

[Repo](https://github.com/Yatsuiii/stillhere) · [Result file](https://github.com/Yatsuiii/stillhere/blob/main/results/d20_notthefall.json) · [Protocol](https://github.com/Yatsuiii/stillhere/blob/main/PREREG.md)

Stack: Python · nilearn · TRIBE v2

### Reproduction receipts

*Partly reproduced*

I rerun other people's published code from a clean checkout and write down the commit, the commands, anything I had to change, and every run that failed. The first one was Pingouin's ANOVA example. A fresh GitHub Windows runner got F = 5.2436557497, p = 0.0232003262, and the CSV matched my local run byte for byte.

Journal replication packages, re-run unasked:

- REStud 2026, Tables 7 and 8: 16 of 16 cells match
- Econometrica 2020: byte-identical after one compile fix
- IJOC 2026: 3 of 6 scripts ran; all cells match
- JPE, Cattaneo et al.: 2 of 5 exact, 3 off by 1 or 2 in 1,000
- EctJ, Assemblage VAR: 89 of 1,267 differ

**Not everything matched.** Pingouin is a library example, not a paper. In one Econometrics Journal package 89 of 1,267 numbers differ, and one JPE rerun hasn't finished. No journal has paid me for a check.

[Pingouin receipt](https://github.com/Yatsuiii/reproduction-receipts/blob/main/pingouin/RECEIPT.md) · [CI run](https://github.com/Yatsuiii/reproduction-receipts/actions/runs/42859691077) · [REStud receipt](https://github.com/Yatsuiii/reproduction-receipts/blob/main/restud-renner-scheidegger/RECEIPT.md) · [Three more](https://github.com/Yatsuiii/reproduction-receipts/pull/18) · [IJOC](https://github.com/Yatsuiii/reproduction-receipts/pull/14) · [Check it yourself](https://github.com/Yatsuiii/reproduction-receipts/blob/main/INDEPENDENT_CHECK.md)

Stack: Python · R · gretl · GitHub Actions

      
## Achievements

      
1st place, Fine-Tuning Track, lablab.ai AMD Developer Hackathon 2026, with BrainConnect-ASD, a brain-connectivity fMRI model. [Repo](https://github.com/Yatsuiii/Brain-Connectivity-GCN). Later I tested it against logistic regression, which did just as well.

      
## Work

      
**Software Development Intern**, Devyutt Softeck Ltd., Jaipur · Mar–Jul 2025. Built FastAPI endpoints for a client reporting workflow, from schema design through deployment.

      
**Technical Team Lead** (student leadership), Manipal University Jaipur · Jun 2022–Aug 2023. Led 3+ student teams delivering college-level software projects.

      
## Education

      
**B.Tech, Computer Science and Engineering**, Manipal University Jaipur · 2021–2025.

      
## Certifications

      
AWS Academy Graduate: Cloud Foundations, and Cloud Security Foundations.

      
## Earlier work, before agents

      
**Traffic flow prediction.** A graph neural network in PyTorch (PyG-Temporal), benchmarked against HA, ARIMA, FC-LSTM and GCGRU at 15, 30 and 45 minutes ahead. Served with FastAPI and Docker.

    
---

About the brain: the opening one is FreeSurfer's fsaverage surface (Fischl et al., Human Brain Mapping 1999), loaded from TemplateFlow. The cerebellum, brainstem and the brain you ride through are the ICBM 2009a nonlinear symmetric template, an average of 152 adult MRI scans (© 1993-2009 Louis Collins, McConnell Brain Imaging Centre, Montreal Neurological Institute, McGill University; Fonov et al., NeuroImage 2011 and 2009), loaded with nilearn. I generated the arteries myself from a simplified circle of Willis, so they are not traced from real anatomy. The lights mark my projects, not brain activity.
