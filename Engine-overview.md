# `S`imulated `T`amagotchi `R`eactions via `I`nferencing and `N`eurogenesis `(STRINg)`

```text
                    WORLD
                      │
                      ▼
             BrainNeuronHooks
                      │
                      ▼
               SENSOR STATE
                      │
          ┌───────────┴───────────┐
          ▼                       ▼
   PROPAGATION              CORE DRIVES
          │                       │
          └───────────┬───────────┘
                      ▼
              PLASTICITY ENGINE
              ┌───────┼────────┐
              │       │        │
           Hebbian   STDP   Eligibility
              │       │        │
              └───────┴────────┘
                      │
                      ▼
              CAUSAL LEARNING
                      │
                      ▼
                OUTCOME / REWARD
                      │
                      ▼
                PROVENANCE
                      │
        ┌─────────────┼──────────────┐
        ▼             ▼              ▼
   Learning       Knowledge       Laboratory
```

# STRINg Engine Overview

STRINg is the simulation engine underneath Dosidicus.

Its purpose is to simulate a small, inspectable adaptive neural organism rather than a conventional trained machine-learning model.

There is no backpropagation and no separate training phase.

The squid learns while it lives.

---

## Single-source architecture

Each major neural mechanism has one implementation.

| Mechanism | Core implementation |
|---|---|
| Forward propagation | `src/propagation.py` |
| Synaptic plasticity | `src/plasticity.py` |
| Spike timing | `src/stdp.py` |
| Causal learning | `src/causal_learning.py` |
| Sleep consolidation | `src/consolidation.py` / `src/sleep_consolidation.py` |
| Capability diagnosis | `src/capability.py` |
| Structural growth | `src/neurogenesis.py` |
| Provenance | `src/neural_provenance.py` |

The GUI and headless trainer use the same mechanisms.

Plugins are therefore control surfaces and inspectors rather than parallel implementations of the brain.

---

## Initial brain

A newborn squid contains seven core drives plus the mandatory food-visibility sensor:

- `hunger`
- `happiness`
- `cleanliness`
- `sleepiness`
- `satisfaction`
- `anxiety`
- `curiosity`
- `can_see_food`

The drives are physiological state.

The sensor is environmental input.

---

## Neuron roles

The engine distinguishes four important roles.

### Pure input

The world writes the value every tick.

Examples:

```text
can_see_food
```

Synapses should not target these neurons because propagation cannot meaningfully overwrite them.

### Core drive

The squid model owns the value.

Neural connections can influence drives through neural modulation rather than directly overwriting them.

### Network-driven

The value is produced by neural propagation.

This includes grown neurons, connector neurons and Designer-created neurons.

### Externally driven

The environment or an action currently being performed supplies the value.

Propagation does not overwrite these neurons.

---

## Propagation

Network-driven neurons are updated from a consistent snapshot.

Conceptually:

```text
target =
    50
    + Σ((source − 50) × weight × strength)

new =
    old + (target − old) × smoothing
```

Values are clamped to the valid activation range.

A grown neuron's `strength_multiplier` can increase when neurogenesis deepens an existing capability.

---

## Learning

Plasticity collects evidence continuously.

Hebbian learning measures signed correlation.

STDP contributes spike-order information.

Causal learning adds action → consequence information.

Eligibility traces connect delayed outcomes back to the neural activity that preceded them.

Sleep consolidation replays important associations and removes weak structure.

---

## Capability-driven growth

The brain is continuously monitored for persistent functional deficits.

A deficit may concern:

- representation;
- regulation;
- expression;
- differentiation;
- causal differentiation;
- connectivity.

Only persistent unresolved deficiencies can trigger structural growth.

---

## Provenance

Every important neural change is recorded.

The provenance ledger records:

- weight changes;
- neuron births;
- neuron origins;
- structural wiring;
- pruning;
- learning mechanisms;
- causal evidence.

The user-facing inspection tools read this record directly.

The result is that a save file is not merely a snapshot of the current brain.

It is a record of how that brain came to exist.

---

## Read Next

[Data Flow Summary](https://github.com/ViciousSquid/Dosidicus/wiki/Data-Flow-Summary)

### Further STRINg engine studies

- [Neural Network: Technical Overview](https://github.com/ViciousSquid/Dosidicus/wiki/Neural-Network:-Technical-Overview)
- [Brain Format (json)](https://github.com/ViciousSquid/Dosidicus/wiki/Brain-Format)
- [How Dosidicus differs from other systems](https://github.com/ViciousSquid/Dosidicus/wiki/How-Dosidicus-differs-from-other-systems)
- [Decision Engine](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine)
- [Brain Widget](https://github.com/ViciousSquid/Dosidicus/wiki/brain_widget.py)