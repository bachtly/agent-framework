# agent-framework

A reusable framework for developing and operating LLM agents in production:
infra setup, dev loop, feedback loop, rollout and progressive autonomy.

> **Status: pre-alpha, under construction.** Nothing here is ready to use yet.
> Everything below describes intent and planned structure, not working features.

## What this is (and is not)

**This is not a library for building the agent loop.** It does not compete with
LangGraph, CrewAI or similar tools. It has no opinion on how an agent reasons or
calls tools.

**It is everything around the agent:** how it is permitted to act, how it is
observed, how it is evaluated, how changes are shipped, how it improves from its
failures, and how much autonomy it is trusted with.

## Goal

- A reusable framework to start any new agent without rebuilding the same
  production plumbing each time.
- An exhibition of how a company progressively adopts an AI agent: from tightly
  supervised to trusted for specific actions.
- It deliberately does **not** end at full autonomy.
- Cost-efficient, with good-enough accuracy.

## Principle

100% accuracy is not feasible. Even humans make mistakes.

So the system does not depend on the model being right. It compensates by
preventing errors or lowering their risk:

| Layer       | Question it answers                         |
|-------------|---------------------------------------------|
| **Prevent** | Can this mistake be made impossible?        |
| **Contain** | If it happens, how small is the damage?     |
| **Detect**  | How fast do we know it happened?            |
| **Recover** | How do we undo it and make the user whole?  |

The aim is to minimise harm that reaches users, not to chase a benchmark score.

## The four pillars

All capabilities below are **planned**.

### 1. Live system

Robust, with observability.

- **Per-action permissions enforced in code:** each action is `auto`, `log`,
  `approve` or `block`. Actions that need approval go to an approval queue.
- **Deterministic control around the LLM:** code enforces the order of steps
  (for example, verify identity before any write). The model does not decide that.
- **Retry-safe write tools:** idempotency keys, capped retries and timeouts.
- **Guardrails:** end-state checks that catch "false success", policy checks on
  outputs, max-turn limits, an audit log, a kill switch per action and cost caps.
  A human the customer can always reach.
- **Observability:** OpenTelemetry tracing (Langfuse or Phoenix). Live metrics
  such as verified resolution, wrong writes, latency and cost per successful task.

### 2. Feedback loop

How improvements happen.

- **Failure triage:** for each failure, decide whether the task was wrong, the
  grader was wrong, or the agent was wrong.
- **Error analysis:** label traces and group them into failure types.
- **Versioned golden set** that grows from real failures.
- **LLM judge** calibrated against human labels.
- **A written rule for when to act** on a failure type.

How problems are noticed in the first place will be designed in a later phase.

### 3. Rollout

Ship new agents and features with confidence.

- **Release manifest:** prompt, model snapshot, tools, policy, judge and eval set,
  versioned together as one immutable unit.
- **Risk tiers per change:** a typo fix and a new write tool do not go through
  the same process.
- **Offline eval gate per intent**, with repeated trials to account for
  non-determinism.
- **Shadow → canary → staged ramp**, controlled by flags.
- **Automatic rollback** and a regular rollback drill. Drift checks on pinned models.

### 4. Progressive autonomy

- **Autonomy is granted per action type, not per agent.** An agent can be trusted
  to look up an order long before it is trusted to issue a refund.
- **Promotion is slow** and needs evidence.
- **Demotion is fast** and automatic.
- **Deliberately capped:** money-moving and irreversible actions keep a human.

## Threat model

The system assumes the model can be manipulated, not only mistaken. An attack is
treated as one more cause of errors, handled by the same four layers and enforced
in code. Security is a concern across all four pillars, not a fifth pillar.
See [docs/threat-model.md](docs/threat-model.md) (planned).

## First reference agent

A customer-support agent for the retail domain of
[τ²-Bench-Verified](https://github.com/amazon-agi/tau2-bench-verified), which is
built on [τ²-Bench](https://github.com/sierra-research/tau2-bench).

- Its job is to prove the framework, not to be a product.
- τ² serves two roles: the **quality gate** and the **source of simulated traffic**.
- It uses only public or synthetic data.

## Planned structure

```
pyproject.toml            # uv workspace
core/                     # agent-agnostic: release, eval, gates, rollout, guardrails, autonomy, tracing, feedback
adapters/
  tau2/                   # τ²-Bench as eval gate and traffic simulator
  langfuse/               # tracing and eval backend
  phoenix/                # alternative tracing and eval backend
agents/retail-support/    # first reference agent
  agent/                  # the agent itself
  prompts/                # versioned prompts
  policies/               # per-action permissions and output policies
  tests/                  # unit and integration tests
  release.yaml            # release manifest
  evals/{golden/, datasets/, gate.yaml}   # golden set, eval data, gate thresholds
deploy/                   # deployment config
.github/workflows/        # reusable CI, called per agent
docs/new-agent.md         # how to add a new agent
docs/threat-model.md      # attack surfaces and the controls for each
AGENTS.md                 # instructions for coding agents working in this repo
```

### How reuse works

- One repo, with an installable `core` and agents next to it.
- `core/` stays small: interfaces plus gate, release and rollout logic.
- Each agent's prompts, golden set and gate settings live inside its own folder,
  so every change to them is reviewed in a pull request.
- A copyable template is extracted only when a second agent exists. Rule of three:
  avoid premature abstraction.

## Tech choices (planned)

| Area          | Choice                                                         |
|---------------|----------------------------------------------------------------|
| Language      | Python                                                         |
| LLM access    | A vendor LLM SDK used directly. No heavy agent framework.     |
| Tracing       | OpenTelemetry GenAI conventions behind one mapping layer, since the spec is not stable yet |
| Trace backend | Langfuse or Phoenix                                            |
| Gates         | pytest-based                                                   |
| Packaging     | uv workspace                                                   |

## Out of scope for now

- **Multi-party follow-ups**, for example coordinating with a courier or warehouse.
- **Full autonomy.** Permanently, by design.
- **A specific experiment budget.**
- **How problems are noticed.** This is the next phase.

## Research

<!-- Written by the author: findings with curated references. -->

## Roadmap

- [ ] Repo set up and τ² baseline running
- [ ] Live system components
- [ ] Eval gate and release manifest
- [ ] Feedback loop shown end to end once
- [ ] Threat model and adversarial eval suite
- [ ] Rollout, with a deliberate bad release caught and rolled back
- [ ] Autonomy levels
- [ ] Write-up

## License

MIT. See [LICENSE](LICENSE).
