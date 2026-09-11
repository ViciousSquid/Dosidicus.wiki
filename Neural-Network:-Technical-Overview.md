Dosidicus uses a small, transparent neural architecture designed to make learning visible.

The network is a **small, sparsely connected directed graph of plastic neurons** that learns continuously while the squid lives. It does not use backpropagation, gradient descent, or a separate training phase. Instead, neural activity, synaptic plasticity, causal learning, sleep consolidation and structural growth all operate on the live organism.

The defining principle of version 3 is:

> **The squid does not merely change its weights. Its experiences can change how its brain processes information, how it behaves, what it remembers, and eventually what neural structure it possesses.**

Every neural mechanism has one authoritative implementation, and changes made to the brain are recorded with their cause.

---

## Architecture at a glance

```text
                         WORLD
                           │
                           ▼
                  BrainNeuronHooks
                           │
                           ▼
                    SENSOR STATE
                           │
             ┌─────────────┴─────────────┐
             │                           │
             ▼                           ▼
      FORWARD PROPAGATION          CORE DRIVES
             │                           │
             │                    hunger, happiness,
             │                    cleanliness, sleepiness,
             │                    satisfaction, anxiety,
             │                    curiosity
             │                           │
             └─────────────┬─────────────┘
                           ▼
                    NEURAL ACTIVITY
                           │
              ┌────────────┼────────────┐
              │            │            │
              ▼            ▼            ▼
           Hebbian        STDP       Causal
          plasticity                 learning
              │            │            │
              └────────────┼────────────┘
                           ▼
                    CHANGED SYNAPSES
                           │
                           ▼
                  CHANGED PROCESSING
                           │
                           ▼
                MODULATION / BEHAVIOUR
                           │
                           ▼
                       OUTCOME
                           │
                           ▼
                  NEW EXPERIENCE
                           │
                           ▼
                  SLEEP CONSOLIDATION
                           │
                           ▼
                    DURABLE MEMORY

             persistent capability deficit
                           │
                           ▼
                    CAPABILITY DIAGNOSIS
                           │
                           ▼
                      NEUROGENESIS
                           │
                           ▼
                    NEW NEURAL STRUCTURE

             Every neural change
                           │
                           ▼
                 NEURAL PROVENANCE
```

---

# 1. Core principles

The v3 neural architecture is built around several constraints.

### No training phase

The squid learns during simulation.

There is no dataset, offline optimisation phase, or backpropagation step. Neural changes arise from the squid's actual experiences.

### No hidden parallel brain

The game, headless trainer and tests use the same neural mechanisms. Learning is not duplicated in separate UI, worker or plugin implementations.

### No black-box learning

Neural changes are recorded with their mechanism and cause. The resulting brain can therefore be inspected as a history of experiences rather than merely as a collection of final weights.

### Learning can become structural

Ordinary experience changes synapses. Persistent inability to perform a useful neural function can eventually cause the brain to grow new structure.

---

# 2. Neural population

A newly hatched squid starts with **seven core drive neurons plus the mandatory `can_see_food` sensor**.

### Basic drives

- `hunger`
- `happiness`
- `cleanliness`
- `sleepiness`

### Complex internal states

- `satisfaction`
- `anxiety`
- `curiosity`

### Sensor

- `can_see_food`

Activations use a `0–100` range.

Synaptic weights use a `−1 … +1` range.

The important distinction is that an activation does not automatically represent its contribution to the rest of the network.

A drive normally rests around `50`, whereas a pure sensor rests at `0`.

`propagation.signal_of()` is the authoritative conversion between activation and neural contribution.

This prevents a sensor being interpreted as strongly negative merely because it is currently reporting nothing.

---

# 3. Neural roles

Every neuron has a defined source of authority.

| Role | Written by | Can receive synapses? |
|---|---|---|
| **Pure input** | The world through `BrainNeuronHooks` | No |
| **Core drive** | The squid model | Yes, through modulation |
| **Network-driven** | Neural propagation | Yes |
| **Externally driven** | The squid's current action | No |

Pure inputs and externally driven action representations are deliberately protected from ordinary propagation because their values are supplied externally.

A synapse pointing into such a neuron would have no useful control over its value.

---

# 4. Innate brain

Every squid begins with the same defined instinctive wiring.

The canonical connections are stored in:

```text
brain_constants.INNATE_CONNECTIONS
```

They are written through the same recorded neural write path used for later changes.

This gives a newborn brain an explicit, inspectable starting state.

It also means that two squids begin with the same innate architecture and can subsequently diverge because of their experiences.

---

# 5. Forward propagation

Forward propagation occurs once per simulation tick.

All network-driven neurons are calculated from a consistent snapshot so that neurons update together rather than accidentally seeing partially updated state from earlier neurons in the same tick.

Conceptually:

```text
target = 50
       + Σ((source_activation − 50)
           × weight
           × strength)

new = old + (target − old) × smoothing
```

The result is clamped to the valid `0–100` activation range.

Grown neurons can acquire a `strength` multiplier when the brain deepens existing structure rather than creating another neuron.

The multiplier is capped to prevent runaway amplification.

---

# 6. Learning and synaptic plasticity

Version 3 replaces the older snapshot-oriented learning model with a continuous learning process.

Neural activity is accumulated **every simulation tick**.

The major components are:

- Hebbian correlation learning
- STDP
- three-factor/action-outcome learning
- sleep consolidation

These mechanisms ultimately modify the same live synaptic structure.

## Hebbian learning

Hebbian learning measures how neurons vary together over a learning window.

The relationship is **signed**.

Therefore the network can learn both:

```text
positive association
A ↑  →  B ↑
```

and:

```text
negative association
A ↑  →  B ↓
```

This is important because learning is not limited to strengthening things that occur together.

The squid can also develop avoidance-like or opposing relationships.

## Continuous activity windows

Because activity is accumulated every tick, short-lived experiences can contribute to learning instead of being lost between periodic snapshots.

The resulting correlation is committed through the central plasticity system.

---

# 7. Spike-Timing Dependent Plasticity

STDP adds temporal information to correlation-based learning.

The system records when neurons spike and uses the relative timing of those spikes to determine whether a synapse should be potentiated or depressed.

Conceptually:

```text
pre before post
       ↓
   potentiation

post before pre
       ↓
    depression
```

STDP is integrated into the same plasticity architecture rather than existing as a separate competing learning implementation.

The `PlasticityEngine` observes spike timing continuously and contributes its result during the normal neural learning cycle.

---

# 8. One simulation clock

Version 3 uses a common clock abstraction for mechanisms that depend on elapsed time.

This includes:

- spike-timing windows;
- action/consequence observation windows;
- persistent capability deficits;
- neurogenesis pacing;
- other time-dependent behavioural experiments.

The normal game uses wall-clock time.

The headless trainer and test system can substitute simulated time.

This is important because a headless trainer may execute thousands of simulation ticks per real second. Without a simulation clock, every spike would appear to occur almost simultaneously and temporal mechanisms such as STDP would effectively stop working.

The same clock abstraction allows behavioural experiments to represent minutes or hours of simulated life without requiring the same amount of real time.

---

# 9. Sensory learning

Sensory neurons can participate as **sources of learning**.

This allows an experience originating in the external world to become associated with internal states and other neural activity.

For example:

```text
can_see_food
     │
     ▼
 neural activity
     │
     ▼
 learned association
     │
     ▼
 happiness / anxiety / other response
```

The sensor itself remains externally controlled.

What changes is the network structure around it.

This distinction is important: the world controls the sensory input, while the brain learns what that input means.

---

# 10. From synapse to behaviour

A learned synapse does not directly overwrite the squid's physiology.

Core drives remain owned by the squid model.

Instead, learned neural activity can **modulate** those drives.

For each drive, `compute_neural_modulation()` evaluates the contribution of learned source neurons and produces a small per-tick adjustment.

Conceptually:

```text
learned neural activity
          │
          ▼
    synaptic influence
          │
          ▼
      modulation
          │
          ▼
     internal state
          │
          ▼
       behaviour
```

For example, two squids may both learn an association involving `can_see_food`, but with opposite weights:

```text
can_see_food → happiness   +weight
```

versus:

```text
can_see_food → anxiety     +weight
```

The same stimulus can therefore produce different internal responses because the two brains have developed differently.

This is the critical path that makes learned neural structure behaviourally meaningful.

---

# 11. Action → consequence learning

Version 3 introduces explicit **causal learning**.

The squid's own actions are recorded together with their subsequent outcomes.

This allows the system to distinguish:

```text
"I saw X while Y happened"
```

from:

```text
"I did Y and X happened afterwards."
```

The causal learning system uses an action/outcome ledger to maintain evidence about these relationships.

The important addition is **temporal credit assignment**.

An outcome does not have to occur immediately after the action that caused it.

When an action occurs, the relevant neural activity leaves an eligibility trace.

If a consequence arrives later, the outcome can be assigned back to the neural structures that were active when the action was produced.

Conceptually:

```text
ACTION
  │
  ▼
neural activity
  │
  └──── eligibility trace ──────┐
                                │
                         later consequence
                                │
                                ▼
                         causal credit
                                │
                                ▼
                          synaptic change
```

This provides the third factor in learning:

```text
pre/post activity
       +
spike timing
       +
action consequence
       ↓
plasticity
```

The result is a route from **correlation toward causation**.

---

# 12. Sleep and memory consolidation

Waking experience produces relatively immediate neural changes.

Sleep provides a separate consolidation stage.

During consolidation, the system can replay significant neural co-activations and apply them through the same underlying neural change mechanisms.

Conceptually:

```text
WAKING EXPERIENCE
       │
       ▼
short-term neural changes
       │
       ▼
     SLEEP
       │
       ▼
 replay / consolidation
       │
       ▼
 durable synaptic structure
```

Sleep also participates in synaptic homeostasis.

Connections that remain weak can be pruned, while useful learned structure can survive consolidation.

This means memory is not simply an ever-growing collection of weights.

The brain continually balances:

- strengthening;
- weakening;
- consolidation;
- pruning.

---

# 13. Capability-driven neurogenesis

Neurogenesis is no longer simply an event-triggered reaction.

Version 3 introduces **capability diagnosis**.

The system asks whether the existing brain is actually capable of representing, regulating or expressing something useful.

The conceptual rule is:

> **If the existing network has a persistent functional deficiency that ordinary learning cannot resolve, new neural structure may be required.**

The capability monitor therefore operates on the state and behaviour of the existing network rather than merely counting events.

Neurogenesis is responsible for deciding what neural structure should be grown once a capability deficit has been identified.

The two responsibilities are deliberately separated:

```text
Capability diagnosis
        │
        │ "the brain cannot do X"
        ▼
   Neurogenesis
        │
        │ "grow structure capable of X"
        ▼
  new neuron + wiring
```

This makes neurogenesis a form of **structural plasticity** rather than an arbitrary reward for experiencing unusual events.

---

# 14. Structural growth and differentiation

A growing brain may require more than a simple additional relay.

Capability diagnosis can identify different classes of deficiency, including problems involving:

- representation;
- regulation;
- expression;
- differentiation;
- causal differentiation;
- connectivity.

The resulting neuron is wired according to the identified functional requirement.

A newly grown neuron therefore has an identifiable purpose rather than being merely another randomly connected node.

The network can also deepen existing structure when creating another neuron is inappropriate or a structural limit has been reached.

---

# 15. Connection pruning and homeostasis

Learning cannot be allowed to produce an infinitely dense network.

Weak connections can be removed when their absolute weight remains below the pruning threshold.

Some connections are protected, including appropriate connections belonging to young or structurally important neurons.

Sleep also provides a homeostatic opportunity to scale synaptic strength and remove associations that never became meaningful.

This gives the network a continual cycle:

```text
experience
    ↓
strengthening
    ↓
competition
    ↓
consolidation
    ↓
pruning
    ↓
more specialised network
```

---

# 16. Neuron pruning

Structural growth is bounded.

When the network approaches its neuron ceiling, the system can remove a low-utility grown neuron.

Utility considers properties such as:

- usefulness;
- recent activation;
- uniqueness of specialisation;
- synaptic contribution.

The objective is not simply to delete the oldest neuron.

A neuron that remains useful can survive longer than one that has become redundant.

Neuron removal is also recorded as a neural event.

---

# 17. Neural provenance

**Provenance is a core architectural feature of v3.**

Every mechanism that changes the brain records what it did and why.

The provenance system covers changes arising from:

- innate wiring;
- Hebbian plasticity;
- STDP;
- causal learning;
- sleep consolidation;
- neurogenesis;
- structural changes made through the Brain Designer;
- pruning.

The important rule is:

> **The explanation of a brain comes from the brain's own recorded history, not from reconstructing an explanation after the fact.**

The central recorded write path is provided by:

```text
neural_provenance.RecordedSynapses
```

This allows the GUI, headless trainer and tests to use the same mechanism for recording neural changes.

---

# 18. The brain as a persistent history

Provenance is saved with the squid.

Consequently, a save file does not merely contain the current neural graph.

It contains a record of how that graph came to exist.

This makes it possible to ask questions such as:

```python
brain_widget.explain_weight(
    ("can_see_food", "satisfaction")
)
```

or:

```python
brain_widget.explain_neuron(
    "anxiety_reduction"
)
```

and:

```python
brain_widget.what_do_you_know(
    "food"
)
```

The resulting information is used by the brain inspection interfaces, including:

- **Knowledge**
- **Learning**
- **Neuron Laboratory**

These tools read the recorded neural history rather than attempting to infer it from the final weights.

---

# 19. Headless training

The headless trainer uses the same neural modules as the GUI.

It does not maintain a simplified alternative learning implementation.

This means a brain trained headlessly can subsequently be loaded into the normal application without having been produced by a fundamentally different neural system.

The shared simulation clock also means that temporal mechanisms retain their intended meaning during accelerated training.

---

# 20. Version 3 neural lifecycle

The complete v3 learning cycle can be summarised as:

```text
                         EXPERIENCE
                              │
                              ▼
                       SENSOR / STATE
                              │
                              ▼
                      NEURAL ACTIVITY
                              │
                 ┌────────────┼────────────┐
                 │            │            │
                 ▼            ▼            ▼
              Hebbian       STDP       ACTION →
             correlation   timing      CONSEQUENCE
                 │            │            │
                 └────────────┼────────────┘
                              ▼
                         PLASTICITY
                              │
                              ▼
                       CHANGED SYNAPSES
                              │
                              ▼
                    NEURAL PROPAGATION
                              │
                              ▼
                   INTERNAL MODULATION
                              │
                              ▼
                          BEHAVIOUR
                              │
                              ▼
                         CONSEQUENCE
                              │
                              └──────────────┐
                                             │
                              ┌──────────────┘
                              ▼
                         NEW EXPERIENCE


                       SLEEP / REPLAY
                              │
                              ▼
                        CONSOLIDATION
                              │
                              ▼
                      DURABLE LEARNING


                PERSISTENT CAPABILITY DEFICIT
                              │
                              ▼
                     CAPABILITY DIAGNOSIS
                              │
                              ▼
                         NEUROGENESIS
                              │
                              ▼
                       NEW STRUCTURE
                              │
                              ▼
                    FURTHER LEARNING


                 EVERY NEURAL CHANGE
                              │
                              ▼
                     NEURAL PROVENANCE
```

---

# 21. The defining property of STRINg v3

The important distinction between a conventional small neural network and the Dosidicus architecture is not simply that Dosidicus has neurons that change.

It is that **multiple forms of learning operate together on the same persistent organism**:

```text
               ┌───────────────────────┐
               │       EXPERIENCE      │
               └───────────┬───────────┘
                           │
             ┌─────────────┼─────────────┐
             ▼             ▼             ▼
          Hebbian         STDP       Causal learning
             │             │             │
             └─────────────┼─────────────┘
                           ▼
                     SYNAPTIC CHANGE
                           │
                           ▼
                    BEHAVIOURAL EFFECT
                           │
                           ▼
                       EXPERIENCE
                           │
                           ▼
                    CONSOLIDATION
                           │
                           ▼
                    DURABLE MEMORY
                           │
                           ▼
                 CAPABILITY ASSESSMENT
                           │
                           ▼
                      NEUROGENESIS
                           │
                           ▼
                  STRUCTURAL CHANGE
                           │
                           ▼
                    NEW CAPABILITIES

        ─────────────────────────────────────
        All changes are recorded as provenance.
        ─────────────────────────────────────
```

The result is not a neural network that is trained and then deployed.

It is a **living neural system whose connectivity, processing, memory and structure are continuously shaped by its history**.