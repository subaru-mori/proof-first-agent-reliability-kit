# Deterministic Evaluation Flow

How to test an AI agent without trusting it.

---

## The principle

You cannot ask the agent if it did the right thing.
You must verify independently, with logic the agent did not write.

---

## The flow

Input → [Agent] → Output → [Hash] → [Verifier] → Pass / Fail → Manifest

The Verifier uses independent logic that the agent did not write.

---

## Step 1: Define determinism boundaries

Not every part of an AI system needs to be deterministic.
But the verifier must be.

Mark each component:
- **D**: Deterministic (same input → same output, always)
- **N**: Non-deterministic (model calls, sampling, external state)

Verifier components must be **D**.
If the verifier uses an LLM call, it is not a verifier.

---

## Step 2: Hash before and after

```python
input_hash = sha256(canonical_form(input))
output_hash = sha256(canonical_form(output))
```

`canonical_form` matters: whitespace, key ordering, line endings 
must be normalized. Otherwise hashes drift for cosmetic reasons.

---

## Step 3: Run the verifier

The verifier asks one question, in deterministic logic:

> Given this input, does this output satisfy the contract?

Examples of contracts:
- "Output is valid JSON matching schema X"
- "Output contains exactly N records"
- "Output preserves all unique IDs from input"
- "Output's sum equals input's sum"

Contracts are domain-specific. The verifier runs them as plain code,
not as another AI prompt.

---

## Step 4: Write the manifest

Every run, regardless of pass/fail:

```json
{
  "run_id": "2026-04-27T10:15:00Z-abc123",
  "input_hash": "sha256:...",
  "output_hash": "sha256:...",
  "agent_version": "v1.2.3",
  "verifier_version": "v0.4.1",
  "verifier_result": "pass",
  "verifier_checks": [
    {"check": "schema_valid", "result": "pass"},
    {"check": "id_preservation", "result": "pass"}
  ],
  "approved_by": null,
  "human_review_required": false
}
```

If `verifier_result == "fail"`: rollback is triggered.
If `human_review_required == true`: HITL gate fires before action.

---

## Step 5: Reproducibility test

Periodically, replay past inputs through the current agent.
If the verifier passes for the same inputs, determinism boundary holds.
If it fails, something drifted: model version, prompt, dependency.

This is the equivalent of regression tests for AI systems.

---

## What this catches

- Silent output schema breakage
- Drift after model upgrades
- Prompt edits that nobody documented
- "Looks fine" outputs that violate contracts

## What this does NOT catch

- Outputs that pass the contract but are still wrong in spirit
- Issues outside the verifier's domain
- Adversarial inputs designed to satisfy the verifier and fail in practice

For those: human review, red-teaming, post-deployment monitoring.
