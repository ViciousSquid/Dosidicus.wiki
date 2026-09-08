> *"Why did this weight change from 0.31 to 0.47?"*  
> *"Why does this neuron exist?"*  
> *"What does the squid know about food?"*

The **Knowledge tab** is the human-readable explanation of what the squid has learned, why its neural structure changed, and what its experience still cannot explain.

It does not contain a second model of the brain. It does not infer explanations by comparing old and new network snapshots. It is a **view over the organism's own recorded knowledge**.

The tab reads from three authoritative sources:

- the **neural provenance ledger** — why neural changes happened;
- the **capability monitor** — what the organism currently cannot do and why neurogenesis may be required;
- the **live neural network** — what the brain currently does with the knowledge it has accumulated.

This means that when the Knowledge tab says a connection strengthened because two events repeatedly occurred together, that explanation comes from the learning mechanism that made the change, rather than from the UI attempting to guess afterwards.

---

## The purpose of the Knowledge tab

A neural network normally exposes its internal state as numbers:

```text
Neuron 17
    activation: 73.4

Synapse 17 → 23
    weight: 0.47
```

Those numbers describe the brain, but they do not explain it.

The Knowledge tab translates the recorded history of the network into statements that can be understood in terms of the squid's experience:

```text
When the squid can see food, satisfaction tends to increase.

Confidence: 82%

Evidence:
    47 observations
    positive correlation
    31 recorded learning updates

Behavioural effect:
    satisfaction-related activity is now more strongly driven
    by the visual-food pathway.
```

The important distinction is:

> **The Knowledge tab explains recorded learning. It does not invent explanations for unexplained behaviour.**

---

# What the squid knows

The main Knowledge view contains a searchable collection of knowledge items.

Topics can be filtered using terms such as:

```text
food
anxiety
plant
eating
startled
```

Each knowledge item can contain the following information.

| Field | Meaning |
|---|---|
| **Statement** | A plain-English description of the learned relationship |
| **What experience caused it** | The observations or episode associated with the learning |
| **Which action was involved** | The squid's behaviour, when an action is implicated |
| **What consequence followed** | The resulting change in the organism's drives |
| **Why the connection changed** | The learning mechanism and evidence responsible |
| **Confidence** | A measure derived from magnitude, consistency and evidential support |
| **Effect on behaviour** | The measured behavioural influence of the learned connection |

This makes the Knowledge tab substantially different from a conventional neural-network visualiser.

The question is not simply:

> "What is this weight?"

It is:

> **"What does this weight mean to this organism, and why does the organism have it?"**

---

# Types of knowledge

The Knowledge tab represents several fundamentally different kinds of information.

## Association

An **association** describes a learned neural relationship.

For example:

```text
When can see food is high,
satisfaction strongly goes up.
```

The underlying evidence can include:

- the neurons involved;
- their observed correlation;
- the number of observations;
- Hebbian contribution;
- STDP contribution;
- subsequent weight changes;
- the resulting behavioural effect.

An association therefore connects the numerical state of a synapse to the experience that produced it.

---

## Cause and effect

A **cause-and-effect** item represents an observed relationship between an action and a subsequent consequence.

For example:

```text
Eating tends to increase satisfaction.
```

This is different from ordinary correlation.

The causal-learning system considers:

1. what the squid did;
2. what happened afterwards;
3. what changed in its internal state;
4. what happened during comparable periods without the action;
5. whether the observed consequence can reasonably be attributed to the action.

This allows the Knowledge tab to describe behavioural learning rather than merely reporting simultaneous neural activity.

---

## Open questions

An important property of the Knowledge tab is that it can explicitly represent **uncertainty and unresolved attribution**.

Suppose two behaviours have always occurred together:

```text
wiggling + fluttering
        ↓
satisfaction +5
```

If the squid has never experienced either behaviour independently, its experience cannot determine which behaviour caused the increase.

The Knowledge tab therefore does **not** manufacture two confident conclusions.

Instead it can report an open question such as:

```text
Something about wiggling and fluttering appears to
increase satisfaction by approximately 5 points.

However:

    observations together: 26
    observations apart:    0

The squid cannot currently determine which behaviour
is responsible.
```

This is a deliberate feature rather than a limitation of the UI.

> **A biologically plausible learner should represent what it cannot distinguish, not silently convert ambiguity into knowledge.**

---

## New structure

The Knowledge tab also explains neural structures that did not exist when the squid hatched.

For a grown neuron, the explanation includes:

- the capability deficiency that triggered growth;
- evidence that the deficiency persisted;
- why the existing network was insufficient;
- the functional role assigned to the new neuron;
- the connections created when it was born;
- the experience context surrounding its birth;
- how those connections subsequently changed.

This connects **neurogenesis** to the organism's history.

A neuron is therefore not merely:

```text
Neuron 31
```

It can be understood as:

```text
Neuron 31 exists because the organism repeatedly
failed to represent a particular capability.

It was generated to address that deficiency.

These were the conditions under which it was born.

These are the connections it acquired.

This is what it has subsequently learned.
```

---

# Narrated changes versus accounted changes

The neural system can make a very large number of small plasticity updates.

For example:

```text
+0.002
+0.001
+0.002
+0.003
...
```

Listing every one individually would make the Knowledge tab almost useless.

The v3 system therefore distinguishes between **accounting** and **narration**.

### Accounting

Every contribution remains represented in the underlying provenance record.

The total therefore remains exact.

If the weight eventually reaches:

```text
0.47
```

the recorded contributions still explain how it got there.

### Narration

The Knowledge tab groups high-frequency microscopic changes into meaningful explanations.

Instead of displaying hundreds of nearly identical entries, it can say:

```text
Correlation-based learning contributed +0.16 overall.

STDP contributed +0.04.

The remaining change came from decay and other recorded
updates.
```

Structural changes remain individually visible.

These include:

- neuron creation;
- synapse creation;
- synapse pruning;
- manual edits;
- changes that reverse a synapse's sign;
- other architecturally significant events.

The principle is:

> **Small changes are aggregated without losing accounting accuracy; important structural events are always narrated.**

---

# Why this weight?

Selecting a synapse opens its recorded history.

The Knowledge tab can show:

```text
WHY THIS WEIGHT?

can_see_food → happiness

Current weight:
    +0.47

Learning history:
    correlation learning: ...
    STDP: ...
    decay: ...
    
Evidence:
    observations: ...
    correlation: ...
    timing contribution: ...

Behavioural effect:
    ...
```

The history is based on the provenance recorded by the learning mechanisms themselves.

This is important because reconstructing learning from snapshots is unreliable.

A snapshot can tell us:

```text
0.31 → 0.47
```

but cannot necessarily tell us:

```text
why
```

The provenance system records that reason at the moment the change occurs.

---

# Why does this neuron exist?

Selecting a neuron provides an explanation of its origin.

Different neurons have different reasons for existing.

## Core drive

A core drive exists because it represents an intrinsic state of the organism.

Examples include:

```text
hunger
happiness
anxiety
```

These are part of the squid's initial biological architecture.

---

## Sense organ

A sensory neuron represents information supplied by the world.

The important direction is:

```text
WORLD
  ↓
SENSOR
  ↓
NEURAL NETWORK
```

The world writes the sensor state and the neural network reads it.

Sensors can therefore participate as **learning sources**, but they are not ordinary neural learning targets.

---

## Grown neuron

A grown neuron exists because the organism developed a persistent capability deficiency.

Its explanation includes:

```text
Capability deficiency
        ↓
Evidence of persistence
        ↓
Diagnosis
        ↓
Neurogenesis
        ↓
New neuron
        ↓
Initial wiring
        ↓
Subsequent learning
```

The Knowledge tab therefore exposes the complete developmental history of the neuron.

---

## Hand-wired neuron

A neuron added through the Brain Designer or loaded from a custom brain has a different origin.

Its existence is attributable to explicit external construction rather than biological neurogenesis.

The Knowledge tab preserves that distinction.

---

# What the squid can't do yet

The Knowledge tab does not only describe what has already been learned.

It also exposes the organism's **current capability deficits**.

The capability section shows:

- capabilities the network currently lacks;
- the severity of each deficiency;
- evidence supporting the diagnosis;
- what a new neuron could potentially contribute;
- whether the deficiency has persisted long enough to justify growth;
- growth decisions that were considered but rejected;
- structures that have already been grown.

This is the same capability state consulted by the neurogenesis system.

Therefore:

> **The Knowledge tab lets us watch the organism's developmental problem-solving process.**

It is not merely a historical report.

---

# Knowledge and the Neuron Laboratory

The Knowledge tab and the **Neuron Laboratory** use the same underlying knowledge representation.

Selecting a neuron in the Knowledge tab and inspecting the same neuron in the Laboratory should therefore produce the same explanation.

This avoids having separate interpretations of the brain in different parts of the Brain Tool.

There is one underlying account of what the organism knows.

The UI simply presents it at different levels:

```text
Brain Network
     │
     ├── Knowledge Tab
     │       └── organism-level explanation
     │
     └── Neuron Laboratory
             └── neuron-level explanation
```

---

# Knowledge and provenance

The Knowledge tab depends on **neural provenance**.

Provenance answers questions such as:

```text
What changed?
Why did it change?
Which learning mechanism changed it?
What evidence did that mechanism have?
What experience was associated with it?
What was the resulting behavioural effect?
```

The Knowledge tab turns those records into human-readable explanations.

This is why provenance is not merely debugging information.

It is part of the organism's explainability architecture.

---

# Knowledge is not the same as memory

The Knowledge tab should not be interpreted as a conventional memory store.

The squid does not carry around a database of sentences such as:

```text
"Food makes me happy."
```

Instead, its actual learned state exists in:

- neural weights;
- neural structure;
- causal associations;
- behavioural consequences;
- capability adaptations;
- recorded experience and provenance.

The Knowledge tab **interprets that state**.

The sentence:

```text
"When can see food is high, satisfaction tends to increase."
```

is therefore a human-readable description of distributed neural knowledge, not a literal sentence stored inside the squid's brain.

---

# Export

The **Export…** function writes the Knowledge tab's current knowledge representation to a text file.

The export includes both:

- what the squid currently knows;
- what the squid currently cannot explain or cannot yet do.

This makes the Knowledge system useful for:

- experiments;
- debugging;
- behavioural analysis;
- comparing individuals;
- documenting emergent behaviour;
- headless training analysis.

---

# Architectural principle

The Knowledge tab follows one fundamental rule:

> **The explanation must come from the mechanism that produced the knowledge.**

It must not infer learning by taking snapshots of the network and guessing what happened between them.

The architecture is therefore:

```text
                    EXPERIENCE
                        │
                        ▼
               LEARNING MECHANISM
                        │
                        ├──────────────┐
                        ▼              ▼
                NEURAL CHANGE      PROVENANCE
                        │              │
                        ▼              │
                 CURRENT BRAIN         │
                        │              │
                        └──────┬───────┘
                               ▼
                         KNOWLEDGE TAB
                               │
                               ▼
                     HUMAN-READABLE
                       EXPLANATION
```

For neurogenesis:

```text
CAPABILITY DEFICIENCY
        │
        ▼
    DIAGNOSIS
        │
        ▼
   NEUROGENESIS
        │
        ▼
  NEW STRUCTURE
        │
        ▼
   PROVENANCE
        │
        ▼
 KNOWLEDGE TAB
```

This creates a continuous chain from experience to explanation.

---

# The defining property

The Knowledge tab is the point where STRINg's otherwise numerical and distributed learning process becomes **inspectable as an individual organism's history**.

It can answer:

```text
What did I learn?

Why did I learn it?

What experience produced it?

What did I do?

What happened afterwards?

Why did this synapse change?

Why does this neuron exist?

How has this knowledge affected my behaviour?

What can I still not explain?

What can I still not do?
```

And, critically, it can distinguish between:

```text
WHAT IS KNOWN
WHAT IS UNCERTAIN
WHAT IS UNRESOLVED
WHAT HAS NOT YET BEEN LEARNED
```

That distinction is central to the v3 architecture.

The Knowledge tab is therefore not a neural-network statistics screen. **It is the organism's explainable account of its own learned history.**