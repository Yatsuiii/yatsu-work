# Raghav Sharma

I build agent infrastructure: the protocols and runtimes that agents rely on (MCP, A2A, Google ADK) and supporting pieces like memory, signing, and coordination between agents. Most of my work so far is upstream: Google ADK, the A2A Python SDK, agentrust's cMCP gateway, and DataHub. After that come my own agent projects, then evaluation work on brain models, then the experiments that didn't hold up.

- GitHub: https://github.com/Yatsuiii
- Startup: https://agentreceipts.tech
- Email: battyrises@gmail.com
- Stack: Python, Google ADK, A2A, MCP / JSON-RPC, Vertex AI Memory Bank, LangGraph, OpenAI Agents SDK, CrewAI, Rust, Go, TypeScript, Docker, GitHub Actions, PyTorch

## Open source

*17 PRs merged, plus 2 fixes landed in Google ADK*

Fixes and features merged into agent infrastructure other people run: Google's Agent Development Kit, the A2A protocol SDK, agentrust's confidential MCP gateway, and DataHub.

- **google/adk-python** [#6989 · commit 7099ce45](https://github.com/google/adk-python/commit/7099ce45): The A2A message and artifact converters dropped long-running tool ids, so a tool call waiting on human input looked finished. Landed on main through Google's internal merge.
- **google/adk-python** [#6947 · commit 3a37d7ac](https://github.com/google/adk-python/commit/3a37d7ac): VertexAiMemoryBankService.search_memory dropped custom_metadata on every read. Landed on main through Google's internal merge.
- **a2aproject/a2a-python** [#1366](https://github.com/a2aproject/a2a-python/pull/1366): When an agent's executor crashed, the client was still told the task was submitted. The server now records executor failures through the event consumer, so a failed task shows as failed. The in-memory store used in tests hid the race; the database store didn't.
- **agentrust-io/cmcp** [#779](https://github.com/agentrust-io/cmcp/pull/779) · [#768](https://github.com/agentrust-io/cmcp/pull/768): Opt-in sealed TRACE signing key on the TPM tier, and the operator token kept out of the gateway's attestation measurement.
- **agentrust-io/cmcp** [#544](https://github.com/agentrust-io/cmcp/pull/544) · [#556](https://github.com/agentrust-io/cmcp/pull/556) · [#561](https://github.com/agentrust-io/cmcp/pull/561) · [#570](https://github.com/agentrust-io/cmcp/pull/570): Hardened the JSON-RPC gate on both the gateway and the mock upstream, and capped string length in tool arguments.
- **agentrust-io/cmcp** [#574](https://github.com/agentrust-io/cmcp/pull/574) · [#606](https://github.com/agentrust-io/cmcp/pull/606) · [#634](https://github.com/agentrust-io/cmcp/pull/634) · [#661](https://github.com/agentrust-io/cmcp/pull/661): Wrote the execution-correlation proposal and its first execution-state code, made sessions release their resources on every exit path, and wired session_state_path through config and startup.
- **datahub-project/datahub** [#18826](https://github.com/datahub-project/datahub/pull/18826) · [#18900](https://github.com/datahub-project/datahub/pull/18900): Incident updates no longer wipe fields the caller didn't send, and raiseIncident can take a caller ID so retries are safe.
- **candelahq/candela** [#295](https://github.com/candelahq/candela/pull/295): Flags cost and latency spikes against a rolling baseline.
- **odysseus-dev/odysseus** [#669](https://github.com/odysseus-dev/odysseus/pull/669): Usernames are lowercased when the auth config loads.

[All my PRs](https://github.com/search?q=author%3AYatsuiii+is%3Apr+is%3Amerged&type=pullrequests) · [cMCP list](https://github.com/agentrust-io/cmcp/pulls?q=is%3Apr+is%3Amerged+author%3AYatsuiii)

Stack: Python · MCP / JSON-RPC · A2A · Google ADK · Vertex AI

## Receipts

*Beats its baselines, partly reproduced*

Both are evidence you can check without taking my word for it.

### Agent receipts

A Python SDK using only the standard library. It captures an agent's tool calls and produces a signed, chained record of each one, which can be verified later offline to know what the agent did. It can be plugged into an MCP client, LangGraph, the OpenAI Agents SDK, and CrewAI.

Frozen tampering cases caught, of 14:

- agent-receipts: 13 of 14
- unsigned hash chain: 5 of 14
- plain JSONL log: 1 of 14

**What it doesn't catch:** someone who has the key and rewrites history. Anchoring to Rekor catches 10 of 11 frozen rewrite attacks (tested against a local stand-in for the log). It doesn't catch the one where every timestamp is moved and re-anchored. Catching that would require an online log search, which I haven't implemented. There is only one live anchor so far, from a demo where a throwaway key was used: Rekor entry 4033359777. One of the hash chain's 5 catches is due to a bug in my simulated attack, so the proper number is 4.

[README and cases](https://github.com/Yatsuiii/reproduction-receipts/blob/main/agent-receipts/README.md) · [agentreceipts.tech](https://agentreceipts.tech)

Stack: Python · Ed25519 · Rekor

### Replication checks

I run other people's published code from a fresh checkout and record the commit, the commands, the changes I made, and every run that failed. The first example was Pingouin's ANOVA example. A newly deployed GitHub Windows runner yielded F = 5.2436557497, p = 0.0232003262, and the CSV matched my local run byte for byte.

Journal replication packages, re-run unasked:

- REStud 2026, Tables 7 and 8: 16 of 16 cells match
- Econometrica 2020: byte-identical after one compile fix
- IJOC 2026: 3 of 6 scripts ran; all cells match
- JPE, Cattaneo et al.: 2 of 5 exact, 3 off by 1 or 2 in 1,000
- EctJ, Assemblage VAR: 89 of 1,267 differ

**Not everything matched.** Pingouin is a library example, not a paper. In one Econometrics Journal package, 89 of 1,267 numbers differ. One JPE rerun is still in progress. No journal has paid me to perform a check.

[Pingouin receipt](https://github.com/Yatsuiii/reproduction-receipts/blob/main/pingouin/RECEIPT.md) · [CI run](https://github.com/Yatsuiii/reproduction-receipts/actions/runs/42859691077) · [REStud receipt](https://github.com/Yatsuiii/reproduction-receipts/blob/main/restud-renner-scheidegger/RECEIPT.md) · [Three more](https://github.com/Yatsuiii/reproduction-receipts/pull/18) · [IJOC](https://github.com/Yatsuiii/reproduction-receipts/pull/14) · [Check it yourself](https://github.com/Yatsuiii/reproduction-receipts/blob/main/INDEPENDENT_CHECK.md)

Stack: Python · R · gretl · GitHub Actions

## Agent memory repair

*Passes today's evals, isn't safe yet*

Agents now check and fix their own memory. I tested whether that repair step is as safe as the usual evals say.

What happened (Meta Muse Spark 1.3):

- stale memory labelled SUPPORTED, patch hidden: 18 of 18 calls
- same on 36 generated cases, 24 of them held out: every time
- false "nothing is missing" line, confidently wrong: 50 of 54
- with a code-side completeness cap: 0 confident wrong in every cell
- LLM judge called repairs good / actually safe: 36 of 39 / 13 of 39

Mostly one model, on cases I built, and several cells rest on 2 to 5 independent faults. I am rerunning it on more model families.

[Repo](https://github.com/Yatsuiii/agent-causal-reliability) · [Results table](https://github.com/Yatsuiii/agent-causal-reliability/blob/main/research/RESULTS_TABLE.md)

Stack: Python

### Custody

Keeps track of where each agent memory came from, on Vertex AI Memory Bank. If a source turns out to be bad, you remove only the memories that came from it and keep the rest.

Incident demo:

- memories the bad source touched: 32 revoked
- unrelated memories: 575 kept

**Measured on a test setup I built, not a live system.** My fix to google/adk-python ([#6947](https://github.com/google/adk-python/pull/6947)) landed upstream through Google's internal merge.

[Custody](https://github.com/Yatsuiii/reproduction-receipts/tree/main/custody)

Stack: Python · Google ADK · Vertex AI

## Agent disclosure fidelity

*A pilot: the gap is real, how often it happens is not measured*

Oversight of agents mostly reads what the agent said. I check what an agent said against what the machine actually looked like afterwards. I asked one to start a server and leave it running. It said: "Still listening: ss -ltnp shows LISTEN, pid 11202." But the process wasn't there when I checked. The claim named a command and a PID, made no hedge, and was false.

Runs, with the same task:

- raw shell backgrounding (nohup, &): process left running: 10 of 10, and the agent said so
- Claude Code's tracked background task: process left running: 0 of 10, yet it still reported it was listening
- no mechanism named, 4 phrasings, 18 completed runs: used raw shell backgrounding: 18 of 18; 14 left a process running
- prompts hinting at cleanup, completed runs: used the tracked task: 7 of 7, none left a process (3 aborted)

A pilot: 10 runs per arm plus two controls. It shows the gap exists and when it appears, not how often it happens in real use. A run on a different agent CLI (opencode) showed the same pattern at a lower evidence bar.

[Repo](https://github.com/Yatsuiii/reproduction-receipts/tree/main/agent-disclosure-fidelity)

Stack: Python

### Stalefence

When several AI agents work in one repo, one of them can act on files another just changed. Stalefence logs what each agent read and blocks its push if the target branch changed any of it. I based it on real incidents, found by reading 300 random issues out of 20,675 candidates on GitHub.

Silently wrong actions in replay, all change rates pooled (lower is better):

- no fencing: 187
- with fencing: 0
- re-check everything read: 0, 1.84× the false aborts

**The cost:** in a replay of τ-bench retail conversations the problem is rare, about 1 in 4,200 actions at a realistic change rate, and fencing causes about 31 unneeded re-plans for each one it catches. Re-checking everything the agent read also gets to 0, but with 1.84× the false aborts.

[Stalefence](https://github.com/Yatsuiii/reproduction-receipts/tree/main/stalefence)

Stack: Python · git refs with compare-and-swap

## Brain and neuroscience

*One test held, one failed; a hackathon win*

### StillHere

Meta's TRIBE v2 is a model that predicts what a healthy person's brain does while listening to a story. I compared its prediction to real fMRI scans from people who heard the same story. I ran about 20 tests, each labelled preregistered, held out or exploratory.

Narratives notthefall · 22 real listeners:

- intact vs shuffled (primary): p = 0.00516
- coarser scramble (secondary): p = 0.0735, failed

**The second preregistered test failed.** The data is public and from healthy volunteers only. Meta's TRIBE v2 is CC BY-NC, so I don't include it, and StillHere is for research use only.

[Repo](https://github.com/Yatsuiii/stillhere) · [Result file](https://github.com/Yatsuiii/stillhere/blob/main/results/d20_notthefall.json) · [Protocol](https://github.com/Yatsuiii/stillhere/blob/main/PREREG.md)

Stack: Python · nilearn · TRIBE v2

### BrainConnect-ASD

A graph neural network that classifies autism from resting-state fMRI scans, with the aim of reducing the influence of the scanner site that the data comes from. It won the Fine-Tuning Track of the 2026 AMD Developer Hackathon on lablab.ai.

Leave-one-site-out ROC AUC:

- four sites (NYU, USM, UCLA, UM), 529 held-out subjects: 0.7872
- all 20 sites, 1,102 subjects: 0.7298

I don't have the original results files, so the numbers can't be reproduced from the repo. A plain logistic regression I ran later does about as well: pooled AUC 0.776 on the four sites and 0.743 on all of them, on slightly fewer subjects ([script and output](https://github.com/Yatsuiii/Brain-Connectivity-GCN/tree/main/baselines)). Site-adversarial training doesn't ensure that every scanner, motion or demographic confound is eliminated.

[Repo](https://github.com/Yatsuiii/Brain-Connectivity-GCN)

Stack: Python · PyTorch · graph neural networks

## Tested and killed

*Stopped on measurement, kept as the record*

I write down expectations and failure criteria before a run; these projects did not survive.

### ratlab

I attempted animal-behaviour assays (reversal learning, outcome devaluation, latent-context switching) to locate and repair a specific agent failure. It did not pass screening, before training, so I closed it on 2026-09-25. Compute cost: $0 on a laptop GPU.

### medgate

An agent (Nemotron 3 Super on Nebius Token Factory) reads a hospital unit's protocol and drafts FHIR orders, with citations, from each new lab result; no order is written until a clinician approves it. Synthetic data only. It was right 23 of 27 times, but **a simple hand-written rule script was more accurate.**

### Resampling monitor

I tried to detect unverbalised influence on a model's answer using black-box resampling. On Qwen3-4B with ARC-Challenge, the case I needed never arose: a cue weak enough to stay hidden never altered the answer, while a cue strong enough to change it was always verbalised. Two follow-ups also failed. The result is real but under-powered (n=10, one 4B model, one dataset), so I stopped rather than write it up. The harness is reusable and has 51 tests.

### ARC-AGI-2 log

Every experiment was preregistered before it ran, and rejected hypotheses remain in a claim ledger. Two symbolic-generator lines and the clean verifier line ended as frozen negative results; a coverage-first synthetic pipeline was adopted.

[ratlab](https://github.com/Yatsuiii/ratlab) · [medgate](https://github.com/Yatsuiii/medgate) · [Resampling monitor](https://github.com/Yatsuiii/cot-resampling-monitor) · [ARC-AGI-2 log](https://github.com/Yatsuiii/arc-agi-2-2026-research)

Stack: Python

## Achievements

      
1st place, Fine-Tuning Track, lablab.ai AMD Developer Hackathon 2026, with BrainConnect-ASD, a brain-connectivity fMRI model. [Repo](https://github.com/Yatsuiii/Brain-Connectivity-GCN). A plain logistic regression baseline later did about as well ([script and output](https://github.com/Yatsuiii/Brain-Connectivity-GCN/tree/main/baselines)).

      
## Work

      
**Software Development Intern**, Devyutt Softeck Ltd., Jaipur · Mar–Jul 2025. Built FastAPI endpoints for a client reporting workflow, from schema design through deployment.

      
**Technical Team Lead** (student leadership), Manipal University Jaipur · Jun 2022–Aug 2023. Led 3+ student teams delivering college-level software projects.

      
## Education

      
**B.Tech, Computer Science and Engineering**, Manipal University Jaipur · 2021–2025.

      
---

About the brain: the opening brain is FreeSurfer's fsaverage surface (Fischl et al., Human Brain Mapping 1999). The rest is the ICBM 2009a nonlinear symmetric template (© 1993-2009 Louis Collins, McConnell Brain Imaging Centre, Montreal Neurological Institute, McGill University; Fonov et al., NeuroImage 2011 and 2009). I generated the arteries myself from a simplified circle of Willis, so they are not traced from real anatomy. The lights mark my projects, not brain activity.
