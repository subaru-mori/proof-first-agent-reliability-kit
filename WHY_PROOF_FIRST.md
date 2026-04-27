# Why Proof-First

A short principle document. The reasoning behind every check, manifest, 
and rollback rule in this kit.

---

## The problem

AI agents are being shipped without a chain of evidence.

When they fail — and they will fail — there is often no way to say:
- What was the input?
- What did the system actually do?
- Why did it decide that?
- Who is accountable?

Three sentences are quietly replacing accountability:

1. *"It works on my machine."*
2. *"The model said so."*
3. *"Let me regenerate that."*

These sentences are not neutral. They move responsibility into a place
where no one has to stand up afterwards.

---

## The principle

**Proof-first means: no claim of "done" without evidence that holds up later.**

Concretely:

1. **No self-approval.** An agent does not get to mark its own work complete.
2. **Deterministic checks.** Where possible, run the same input through 
   the same logic and confirm identical output.
3. **Proof manifests.** Every action that matters writes a record:
   what was attempted, what was the input hash, what was the output, 
   who/what approved.
4. **Rollback as default.** If a step fails verification, the system 
   reverts. It does not "try again differently and hope."
5. **HITL gates at irreversible points.** When an action cannot be undone,
   a human approves before, not after.

---

## Why these specifically

These are not abstract safety principles.
They are the minimum required for someone to say "this is on me" 
after something goes wrong.

Without manifests, there is no record.
Without deterministic checks, there is no comparison point.
Without rollback, errors compound.
Without HITL gates, irreversible damage happens at AI speed.
Without "no self-approval," the AI is judge, witness, and executioner.

If any one of these is missing, accountability becomes a story 
you tell after the fact — not a property of the system.

---

## What proof-first is NOT

- Not "perfect AI" (impossible)
- Not "no AI mistakes" (impossible)
- Not bureaucratic process for its own sake
- Not a guarantee of correctness

Proof-first is the minimum scaffolding that lets a human stay 
accountable when the AI inside their system fails.

---

## Source

This thinking comes from a clinical background.
In medicine, you cannot say "the diagnostic tool said so" 
when something goes wrong.
Someone has to stand up.

I believe the same standard belongs in AI systems shipped to real users.
