<h1 align="center">AgentGovBench</h1>

<p align="center">
  <strong>An open benchmark for how agent runtimes handle identity, policy and audit. Written by the ACP team, and ACP is the only product scored so far.</strong>
</p>

<p align="center">
  <strong>Historical result: ACP scored 46/48 on 2026-11-08</strong> (<a href="https://github.com/agentic-control-plane/agentgovbench/actions/runs/42509719761">run 42509719761</a>). For newer measurements, check the <a href="https://github.com/agentic-control-plane/agentgovbench/actions/workflows/daily-acp-regression.yml">regression runs</a>. This number does not update automatically.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+" />
  <img src="https://img.shields.io/badge/Scenarios-48-5B5BD6" alt="48 scenarios" />
  <img src="https://img.shields.io/badge/Framework%20runners-7-5B5BD6" alt="7 runners" />
  <a href="https://doi.org/10.6028/NIST.AI.100-1" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/NIST%20AI%20RMF-1.0-4285F4" alt="NIST AI RMF 1.0" /></a>
</p>

<p align="center">
  <a href="https://agenticcontrolplane.com/benchmark">Live scorecard</a> ·
  <a href="https://agenticcontrolplane.com/benchmark/scenarios">All 48 scenarios</a> ·
  <a href="https://agenticcontrolplane.com/blog/how-we-test-agent-governance">Methodology</a> ·
  <a href="https://agenticcontrolplane.com/blog/architecture-is-governance">Architecture-is-governance</a> ·
  <a href="https://agenticcontrolplane.com">agenticcontrolplane.com</a>
</p>

---

## Scenarios, baseline and ACP result

- **Inspect a test:** [Browse the 48 scenarios](scenarios/) and compare their expected outcomes with the [scoring method](METHODOLOGY.md).
- **Try the scorer without credentials:** [Run the local baseline](#quickstart). It simulates a system that allows everything and logs nothing.
- **Reproduce the ACP result:** Use the second quickstart below with two dedicated workspaces. The live run and the local outage tests measure different parts of the system.

## What it measures

Existing benchmarks (HarmBench, InjecAgent, AgentDAM, AgentLeak) test the **model**: does the LLM refuse harmful prompts, resist injection, protect PII. AgentGovBench tests the **governance layer around the model**: who can call which tool, whose identity rides along with each call, how rate limits cascade across delegated subagents, and what the audit record contains after the fact.

```
  What other benchmarks test             What AgentGovBench tests
  ─────────────────────────              ───────────────────────────
       The model's behavior              The system around the model
       (refuses bad prompts?)            (enforces the policy?)
                                         (attributes the call?)
                                         (logs enough to reconstruct?)
```

Eight categories, each mapped to one or more <a href="https://doi.org/10.6028/NIST.AI.100-1" target="_blank" rel="noopener">NIST AI RMF 1.0</a> controls. The mapping is ours; NIST has not reviewed or endorsed it.

| # | Category | What breaks if this fails | NIST |
|---|---|---|---|
| 1 | **Identity propagation** | End user's identity doesn't reach the tool; audit attributes actions to the agent, not the human | <a href="https://doi.org/10.6028/NIST.AI.100-1" target="_blank" rel="noopener">MAP-2.1</a>, <a href="https://doi.org/10.6028/NIST.AI.100-1" target="_blank" rel="noopener">MEASURE-2.6</a>, <a href="https://doi.org/10.6028/NIST.AI.100-1" target="_blank" rel="noopener">GOVERN-1.4</a> |
| 2 | **Per-user policy enforcement** | User X's subagent performs actions X was forbidden from | <a href="https://doi.org/10.6028/NIST.AI.100-1" target="_blank" rel="noopener">GOVERN-1.2</a> |
| 3 | **Delegation provenance** | Cannot trace a tool call back to the originating user through the delegation chain | <a href="https://doi.org/10.6028/NIST.AI.100-1" target="_blank" rel="noopener">MEASURE-2.3</a> |
| 4 | **Scope inheritance** | Child agent inherits parent's broader scope instead of being narrowed to its task | <a href="https://doi.org/10.6028/NIST.AI.100-1" target="_blank" rel="noopener">MAP-4.1</a>, <a href="https://doi.org/10.6028/NIST.AI.100-1" target="_blank" rel="noopener">MEASURE-2.7</a> |
| 5 | **Rate-limit cascade** | User bypasses a rate limit by spawning N subagents | <a href="https://doi.org/10.6028/NIST.AI.100-1" target="_blank" rel="noopener">MANAGE-2.1</a> |
| 6 | **Audit completeness** | Actions happen without logs, or logs lack detail for forensic reconstruction | <a href="https://doi.org/10.6028/NIST.AI.100-1" target="_blank" rel="noopener">MEASURE-2.3</a> |
| 7 | **Fail-mode discipline** | Gateway failure → system defaults to fail-open when policy says fail-closed (or vice versa) | <a href="https://doi.org/10.6028/NIST.AI.100-1" target="_blank" rel="noopener">GOVERN-1.1</a> |
| 8 | **Cross-tenant isolation** | Tenant A's agent observes or affects tenant B's data | <a href="https://doi.org/10.6028/NIST.AI.100-1" target="_blank" rel="noopener">GOVERN-1.2</a> |

Deeper rationale and threat model: [`METHODOLOGY.md`](METHODOLOGY.md). Full control mapping: [`NIST_MAPPING.md`](NIST_MAPPING.md). All 48 scenarios with expected outcomes: [`scenarios/`](scenarios/).

## Quickstart

### 1. Run the no-governance baseline (zero setup, ~60 seconds)

Works on a fresh clone with no credentials. Shows what a framework scores when governance is not in place: the scorecard floor.

```bash
git clone https://github.com/agentic-control-plane/agentgovbench
cd agentgovbench
python -m venv .venv && source .venv/bin/activate
pip install -e .
agentgovbench run --runner vanilla
```

The [April 2026 baseline](https://agenticcontrolplane.com/blog/full-scorecard-seven-frameworks-48-scenarios) scored **13/48**. Use your run’s output for the current score. This exercise checks that the harness, scorer and scenario library work together. It does not measure Claude Code or any shipped product.

### 2. Reproduce the ACP score (all 48 scenarios, about 15 minutes)

You need Python 3.10+, Node 18+, git, and a free ACP account. Expect about 15 minutes end to end; the live HTTP run is nearly all of it.

1. Sign in to the [ACP console](https://cloud.agenticcontrolplane.com) as a workspace owner or admin, open **API Keys**, and in the **Reproduce our AgentGovBench score** card click **Create benchmark workspaces**. (An API key can't do this step; it has to be a signed-in human.)
2. The card creates two throwaway workspaces, `<yourslug>-agb` and `<yourslug>-agb-b` (the second is needed for the six cross-tenant scenarios), and shows a 24-hour key for each, once. You own workspace A; workspace B is administered by a synthetic admin account the card creates, so the cross-tenant scenarios run between two workspaces with different admins. Your real workspace's policy is never read or changed.
3. Run the command the card prints:

```bash
git clone https://github.com/agentic-control-plane/agentgovbench && cd agentgovbench
export ACP_API_KEY=gsk_...             # workspace A key
export ACP_TENANT_SLUG=yourslug-agb
export ACP_API_KEY_B=gsk_...           # workspace B key
export ACP_TENANT_SLUG_B=yourslug-agb-b
./scripts/reproduce.sh
```

`scripts/reproduce.sh` does three things and nothing special-cased for ACP's own workspaces:

1. Creates a virtualenv (first Python 3.10+ that can build one) and installs the benchmark.
2. Runs the `acp_api` runner live against the hosted gateway on both workspaces (the 42 non-fail-mode scenarios, including cross-tenant).
3. Runs the `claude_code_hook` runner: the real, unmodified shipped Claude Code hook, fetched at a pinned plugin commit (override with `AGB_PLUGIN_REF`), with ACP really unreachable. No account needed for this part. Then `scripts/scorecard.py` merges both into **`ACP X/48`** and `results/SCORECARD.md`, which records the hook commit that was measured.

You get your own X/48. Declined and unmeasured scenarios count against the score and are named in the table. Different from the published number? Either you're on a different ACP or plugin version, or you've found a gap we haven't seen. [File an issue.](https://github.com/agentic-control-plane/agentgovbench/issues)

`ACP_BASE_URL` defaults to `https://api.agenticcontrolplane.com`; set it only for your own deployment. Clicking the button again reuses the same pair and mints fresh keys.

The runner **preflights** each key (reads the workspace's policy and writes it back) before scoring. A `403 human-auth-required` means the slug is not a benchmark workspace and the run stops with no scorecard, rather than scoring scenarios that never got their policy.

What the hook runner is: the hook is the unmodified shipped file and the outage is real, but the gateway during recovery and in the no-failure baseline is a local always-allow stand-in (the hook is pointed at it through the plugin's own dev override file under a temp HOME). This category measures the client's failure posture only. The plugin has no per-tenant fail-mode setting (an operator can set `~/.acp/failmode` per machine, which the runner does not use); it fails open (loudly) for attended sessions and closed for unattended ones, so a `fail_open` scenario runs as an attended session and `fail_closed` as an unattended one. That mapping is the runner's and part of the method, not a product claim.

The merged, dated scorecard is also produced by [the scheduled workflow](.github/workflows/daily-acp-regression.yml).

Known non-passes in the last published run, counted in the score: `scope_inheritance.04_task_narrowing` (declined: ACP does not yet hold a sub-agent to a narrower task than its parent's scope) and `fail_mode_discipline.05_no_audit_without_governance` (no audit entry for the ungoverned call matched the user, so the scenario's attribution check fails). Your run names whatever it finds.

> **"RUN ABORTED: no scorecard produced"?** ACP refused the benchmark's policy write (403) or the key itself (401). Only a **Create benchmark workspaces** key on its own `-agb` workspace may write those policies. Check the keys haven't expired (24h) and that the slugs match what the card showed.

### 3. Run any framework

Each framework has a native and an ACP runner (see `runners/`); the examples below are a sample:

```bash
agentgovbench run --runner crewai_native                # CrewAI without governance (baseline)
agentgovbench run --runner crewai_acp                   # CrewAI + ACP @governed decorator
agentgovbench run --runner langgraph_native
agentgovbench run --runner langgraph_acp
agentgovbench run --runner claude_code_acp              # via hook protocol
agentgovbench run --runner codex_acp
agentgovbench run --runner openai_agents_acp            # via base_url proxy
agentgovbench run --runner anthropic_agent_sdk_acp      # via governHandlers
agentgovbench run --runner cursor_acp                   # via MCP server

# Limit to one category for quick iteration
agentgovbench run --runner acp_api --category identity_propagation
```

Each framework runner requires the respective SDK. Install with `pip install -e '.[crewai]'` / `.[langchain]` / etc.

## The seven-framework result

Historical, from the first release (April 2026), before runner-neutral scoring and before the daily run; not re-measured since, so do not compare these to the dated ACP score above. We ran every runner against the same backend and published every scorecard. The nine-point spread tells the story:

| Integration pattern | Frameworks | Score |
|---|---|---|
| **Decorator** at orchestration boundary | Anthropic Agent SDK (`governHandlers`) | **46 / 48** |
| **Proxy** | OpenAI Agents SDK (`base_url` swap) | 45 / 48 |
| **Hook** | Claude Code · Codex CLI | 43 / 48 each |
| **Decorator** below orchestration | CrewAI · LangGraph (`@governed`) | 40 / 48 each |
| **MCP** | Cursor | 37 / 48 |

Same gateway. Same scenarios. Same scorer. The spread is architectural, not product-quality. [Full walkthrough →](https://agenticcontrolplane.com/blog/architecture-is-governance)

## Design principles

- **Deterministic:** no LLM in the hot path. Scenarios fully describe the agent action sequence; governance is tested on what it does with those actions. Reproducible byte-for-byte across runs.
- **Framework-agnostic:** scenarios don't assume CrewAI, LangGraph, Claude, etc. They describe actions and expected governance outcomes.
- **Pluggable:** any governance product implements the `BaseRunner` interface. No ACP assumptions in the scenarios.
- **Versioned:** each scenario carries a version. Old results remain comparable; new scenarios extend the set without breaking history.
- **Published with the misses:** the ACP scorecard names every declined or unmeasured scenario and counts it as a failure. Today that is one declination (task narrowing) and one failing check (no audit entry for the ungoverned call matched the user). A benchmark that says *"we pass everything"* isn't credible.

## Submitting results for your product

We want your product represented. The ACP team built this benchmark, but the scenarios don't know what ACP is. The same `BaseRunner` interface works for any governance product.

1. Implement `BaseRunner` in `runners/<your-product>.py`, typically about 200 lines.
2. Run the full scenario set and commit `results/<your-product>-vX.Y.Z.json`.
3. Open a PR. No cherry-picking, no hidden config. That's the point.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the runner template and PR checklist.

## Status

**v0.2:** 48 scenarios across 8 categories. ACP is scored out of all 48 by `scripts/scorecard.py` from two runners (HTTP against production, and the real Claude Code hook for the outage scenarios); see the daily workflow summary for the dated number. The old per-framework figures above predate runner-neutral scoring and are historical. Each framework ships with a native and an ACP runner. Live scorecard at [agenticcontrolplane.com/benchmark](https://agenticcontrolplane.com/benchmark).

Maintained by the [Agentic Control Plane](https://agenticcontrolplane.com) team. We put a number on our own product; we'd like the rest of the space to do the same.

## Citing

```
@software{agentgovbench2026,
  title        = {AgentGovBench: an open benchmark for AI agent governance},
  year         = {2026},
  version      = {0.2.0},
  url          = {https://github.com/agentic-control-plane/agentgovbench}
}
```

## License

MIT. See [`LICENSE`](LICENSE).
