# Threat model

> **Status: planned.** This describes intent, not working features.

## Purpose and assumptions

The [Principle](../README.md#principle) says the system does not depend on the
model being right. This document extends that: the system does not depend on the
model resisting an attack either. An attack is treated as one more cause of errors.

- **The model can be manipulated, not only mistaken.** Any text it reads may try
  to steer it.
- **Controls are enforced in code.** A control that relies on the model obeying
  an instruction is not a control.
- **The aim is to minimise harm that reaches users**, not to prove the agent
  cannot be attacked.

Security is a concern across all four pillars, not a fifth pillar.

## Attack surfaces

Categories follow the OWASP Top 10 for LLM Applications (2025) where they fit.

| Surface | Threat (OWASP category) | Prevent | Contain | Detect | Recover |
|---|---|---|---|---|---|
| **User input** | Direct prompt injection; tricking the agent past identity checks (Prompt Injection) | Code fixes the order of steps: identity check first | Per-action permissions (Excessive Agency) | Policy checks on outputs | Human handoff |
| **Tool outputs and retrieved content** | Indirect prompt injection (Prompt Injection) | Track where data came from, so untrusted data cannot trigger privileged actions | Approval needed when a write depends on untrusted input | End-state checks | Undo the write |
| **Knowledge stores** (corpus, vector or graph index, agent memory) | Corpus, index or memory poisoning (Data and Model Poisoning; Vector and Embedding Weaknesses) | Integrity hash of each store in the release manifest | Retrieved content gets no privileges | Hash mismatch fails the gate; drift checks | Roll back to the last attested store |
| **Release artifacts** (prompt, policy, tool definitions, model snapshot) | Supply-chain tampering; unsafe tool descriptions (Supply Chain) | Immutable hashed manifest; reviewed PRs | Risk tier per change | Gate re-checks hashes at deploy | Automatic rollback |
| **Feedback loop** (golden set, judge, labels) | Poisoning what the system learns from (Data and Model Poisoning) | New golden cases reviewed in PRs | Judge calibrated against human labels | Labels that disagree get flagged | Revert the eval-set version |
| **Resources** | Cost exhaustion; endless loops (Unbounded Consumption) | Max turns and cost caps | Kill switch per action | Cost metrics | Kill switch, then review |

## How it fits each pillar

- **Live system:** permissions, data-origin tracking and guardrails, all in code.
- **Rollout:** the manifest hashes every artifact, including indexes and memory
  stores. An adversarial eval suite runs per action type next to the accuracy
  gate. It measures attack success on actions, not just on answers.
- **Feedback loop:** triage gets a fourth outcome, "the agent was attacked".
  Each confirmed attack becomes a regression case.
- **Progressive autonomy:** an action is promoted only if it passes the
  adversarial suite. A detected attack demotes it automatically.

## Core vs plugins

- `core/` defines a small `AttackScenario` interface: inject into a surface →
  run → score the action outcome.
- Specific attacks are plugins. They can be added without touching `core/`, and
  some can stay private.

## Out of scope and open questions

- **Adaptive attackers** who know about the defences come later.
- **Granularity of data-origin tracking** (per message, per field, per value)
  is still open.
