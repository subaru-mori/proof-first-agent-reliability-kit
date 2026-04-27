# Agent Audit Checklist

A pre-deployment checklist for AI agents.
Use this before shipping. Use this when reviewing someone else's agent.

Each item is binary: yes or no. No "partial."
If unsure, the answer is no.

---

## Inputs

- [ ] Every input the agent acts on is logged with a hash
- [ ] Inputs from untrusted sources are explicitly tagged as untrusted
- [ ] Maximum input size is bounded (no infinite context)
- [ ] Input language / format is validated before processing

## Decisions

- [ ] Every action the agent takes is preceded by a decision record
- [ ] Decision records include: trigger, options considered, choice, reason
- [ ] No action is taken on the basis of "the model decided to"
   without that record existing

## Outputs

- [ ] Output is hashed before being delivered
- [ ] Identical inputs through identical logic produce identical hashes 
   (where determinism is required)
- [ ] Non-deterministic outputs are flagged as non-deterministic

## Approval

- [ ] No agent approves its own work as "complete"
- [ ] Either: a separate verifier checks, OR a human approves
- [ ] The approval mechanism cannot be bypassed by the agent itself

## Irreversibility

- [ ] Every irreversible action has a human-in-the-loop gate before execution
- [ ] "Irreversible" includes: external API calls, payments, emails sent, 
   files deleted, database writes that affect production
- [ ] HITL gates have timeout behavior defined (default: do not proceed)

## Rollback

- [ ] Every state change is recorded with enough information to reverse it
- [ ] Rollback can be triggered by a single command or condition
- [ ] Rollback is tested, not just designed

## Failure modes

- [ ] Top 3 likely failure modes are written down
- [ ] For each, the detection mechanism is specified
- [ ] For each, the response is specified (rollback / alert / halt)

## Post-incident

- [ ] When something fails, there is enough evidence to answer:
   what happened, what the agent saw, what it decided, who approved
- [ ] A single human can be identified as accountable for the system
- [ ] That human can read the logs without needing the agent's cooperation

---

## Scoring

- 0-10 yes: Do not ship
- 11-18 yes: Ship to internal users only
- 19-23 yes: Ship to limited external users
- 24+ yes: You have proof-first scaffolding

---

## Notes

This is not exhaustive.
This is the minimum.
A real audit looks at how each "yes" was actually implemented.
