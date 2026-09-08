# Neurogenesis

Dosidicus does not grow neurons simply because an event happened or because a drive crossed an arbitrary threshold.

In v3.0, neurogenesis is **capability-driven**.

A new neuron appears when the existing network has a persistent functional deficiency that ordinary learning cannot resolve.

The division of responsibility is:

- `src/capability.py` — determines **whether the brain needs new structure**
- `src/neurogenesis.py` — determines **what structure to grow and how to wire it**

The fundamental question is:

> **What can the squid currently not represent, regulate, express or distinguish?**

A neuron is grown to remedy that limitation.

---

## Functional deficits

The capability monitor currently recognises six structural problems:

| Deficit | Meaning | Structural remedy |
|---|---|---|
| **Representation** | The network cannot distinguish a recurring situation | A neuron representing that situation |
| **Regulation** | A drive remains outside its comfortable range and is not recovering | A regulatory neuron |
| **Expression** | The squid has learned a cue → action → outcome relationship but has no useful pathway to express it | A relay neuron |
| **Differentiation** | A neuron is being driven by incompatible sources | A new differentiated representation |
| **Causal differentiation** | Two actions are permanently confounded and the network has nowhere to represent their distinction | An action-specific neuron |
| **Connectivity** | A neuron has no useful working connections | A connector neuron |

These are diagnosed from the live network rather than from event counters.

---

## Persistent deficiency

A diagnosis does not immediately produce a neuron.

A deficit must persist.

`CapabilityMonitor.actionable()` requires:

- a minimum number of observations;
- a minimum age;
- sufficient severity;
- and evidence that the deficit is **not already resolving**.

This prevents neurogenesis from competing with ordinary plasticity.

If existing learning is already reducing a deficiency, the brain does not need to grow additional structure merely because the problem has not disappeared yet.

---

## Perfectly confounded actions

Causal learning introduces an especially interesting case.

Suppose two actions always occur together:

> wiggling + fluttering → satisfaction

The squid cannot honestly determine which action caused the outcome.

The causal ledger therefore splits the credit rather than inventing a winner.

If the actions have never been observed separately, the causal system reports an **open question**.

Neurogenesis only intervenes if the network also lacks the ability to represent the distinction.

In that situation, a new neuron is created representing one of the actions.

It is:

- driven directly by the action;
- treated as externally driven;
- given a single outgoing connection to the disputed outcome;
- and that connection begins at **zero weight**.

The neuron does not encode a guessed causal relationship.

It provides somewhere for future evidence to go.

When the two actions eventually occur separately, ordinary plasticity and causal learning can determine which pathway deserves strengthening.

Neurogenesis therefore cannot manufacture evidence. It can only provide the structural capacity to represent evidence when the environment eventually supplies it.

---

## Growth pacing

Neurogenesis is also deliberately paced.

The brain must:

- have existed long enough to grow;
- remain below its maximum neuron count;
- satisfy the deficit persistence requirements;
- and respect the growth cooldown.

Acute deficits can shorten the cooldown, but growth is never allowed to happen as an instantaneous burst.

The engine uses a clock abstraction so the same timing rules work in both the GUI and the headless trainer.

---

## Deepening instead of duplicating

When a structural type has reached its cap, the engine does not simply create more copies.

It can **deepen existing neurons** by increasing their `strength_multiplier`.

The multiplier is capped at `4.0`.

This means a mature brain can become better at an existing capability without unlimited structural expansion.

---

## Every neuron has provenance

Every grown neuron has an originating deficit recorded in its provenance.

The record survives save/load.

The Brain Tool can therefore answer:

> **Why does this neuron exist?**

The answer comes from the actual diagnostic evidence that caused its creation rather than from the neuron's name or from a retrospective guess.

---

## Pruning

Structural growth is balanced by structural pruning.

`intelligent_pruning()` can remove low-utility grown neurons once they are old enough.

Utility considers factors including:

- activation recency;
- usefulness;
- uniqueness of specialisation;
- synaptic structure.

Connector neurons are protected.

Neuron removal is also recorded in the provenance ledger.

---

## The important principle

Neurogenesis is not an event-response system.

It is a form of **structural plasticity**:

> **experience exposes a persistent limitation → the network diagnoses the limitation → structural growth provides the missing capability.**