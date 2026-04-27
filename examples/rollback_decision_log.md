# Rollback Decision Log

When and how to roll back an AI agent's action.

---

## The principle

Rollback is the default response to verification failure.
Not "try again." Not "ask the user." Rollback first, decide next.

---

## Rollback levels

| Level | Scope | Trigger | Approval |
|-------|-------|---------|----------|
| L1 | Single action | Verifier fails | Automatic |
| L2 | Session / task | Multiple L1 in one task | Automatic |
| L3 | Component / agent | Repeated L2, or post-incident | Human |
| L4 | System-wide | Critical failure | Human + log |

---

## L1: Action rollback

The most common case.
An agent attempted an action, the verifier said no, undo.

Requirements:
- The action's effect must be reversible (or staged)
- The undo must complete within a defined timeout
- The manifest records: attempted action, failure reason, undo result

If the action is not reversible: it should not have been L1 in the first place.
That action requires HITL gate, not just rollback.

---

## L2: Task rollback

Multiple L1 failures within a single task indicate a deeper issue.
Roll back the entire task, not just the last action.

Triggers (any of):
- 3 consecutive L1 failures
- L1 failures exceeding 30% of actions in the task
- Verifier reports inconsistent state

Action: revert all task-level state changes, log task as failed,
do not retry without human input.

---

## L3: Component rollback

Used after deployment of a new agent version, or after a series of L2.

Triggers:
- L2 rate exceeds baseline by defined threshold
- Post-incident review reveals systemic issue
- Manual decision after audit

Action: route traffic to previous known-good version, 
freeze current version, investigate.

---

## L4: System-wide rollback

Reserved for situations where the entire system's reliability is in doubt.

Triggers:
- Data integrity compromised
- Multiple components showing L3 patterns
- External report of harm

Action: halt agent operations, preserve state for forensics, 
escalate to designated human, communicate to affected users.

---

## What goes in the log

For every rollback, regardless of level:

timestamp:
level: L1 / L2 / L3 / L4
trigger: (verifier failure / threshold breach / human decision)
scope: (action_id / task_id / component_id / system)
state_before: (hash or snapshot reference)
state_after: (hash or snapshot reference)
human_involved: (none / approver_id)
follow_up_required: (yes / no)
notes: (free text)

This log is the evidence chain.
If someone asks "why did the system roll back?" — this is the answer.

---

## Anti-patterns

- "Rollback didn't fire because we thought it might be a false positive"
  → Verifier should be tuned, not bypassed
- "We disabled rollback to ship faster"
  → You shipped a system that cannot recover
- "Rollback was triggered but we manually reverted the rollback"
  → The log no longer reflects reality

If any of these appear, the proof chain is broken.
The system is no longer proof-first, regardless of what the docs say.
