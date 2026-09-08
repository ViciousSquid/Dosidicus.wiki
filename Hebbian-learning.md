Dosidicus does not use backpropagation.

Its ordinary synaptic plasticity is a biologically-inspired correlation rule implemented by the core `PlasticityEngine`.

There is one learning implementation shared by:

- the GUI;
- the headless trainer;
- tests;
- and the other learning mechanisms.

The brain therefore does not learn differently depending on which interface is running it.

---

## Evidence is collected every tick

The network is observed on every simulation tick.

The learner accumulates statistics continuously and commits synaptic changes on its configured learning interval.

This distinction matters.

The learning interval controls **when learning is committed**, not when evidence is collected.

Fast event neurons such as `can_see_food` can therefore participate in learning even though slow physiological drives may change over tens of seconds.

---

## Correlation

The Hebbian component is based on the Pearson correlation between the activity of two neurons over the observation window.

Conceptually:

```text
positive correlation → strengthen
negative correlation → weaken / inhibit
no correlation       → decay toward zero
```

The correlation is calculated relative to each neuron's own observed mean.

This means that a neuron does not need to sit around an arbitrary midpoint to be learnable.

---

## Signed weights

Synaptic weights range from:

```text
-1.0 ... +1.0
```

Positive weights are excitatory.

Negative weights are inhibitory.

This is important because avoidance can now be learned as genuine inhibitory structure.

For example:

```text
food → happiness
```

and:

```text
food → anxiety
```

can both be learned from different experiences.

Two squids exposed to the same stimulus can therefore develop opposite associations.

---

## Convergence

With the configured learning rate and weight decay aligned, a synapse converges toward the measured correlation between its endpoints.

The weight therefore has an interpretable meaning:

> **the strength and direction of the observed relationship between these two signals.**

The network is not learning an opaque numerical representation.

---

## Spike timing

Hebbian correlation is combined with STDP when spike timing contains additional information.

STDP does not replace the correlation rule.

It contributes where it has an actual timing signal.

See [**Spike-Timing-Dependent Plasticity**](https://github.com/ViciousSquid/Dosidicus/wiki/Spike%E2%80%90Timing%E2%80%90Dependent-Plasticity-(STDP)) for details.

---

## Coverage

The learner does not permanently restrict itself to two synapses per cycle.

Candidate pairs are ranked by evidence and the number committed per cycle scales with the available candidate pool, subject to a safety cap.

This prevents a growing brain from becoming progressively slower to learn simply because it has acquired more neurons.

---

## Sensors

Sensors can be **sources** of learning.

They cannot be targets because the world overwrites their activation each tick.

For example:

```text
can_see_food → satisfaction
```

is valid.

The reverse direction into `can_see_food` is not useful because the environment owns that value.

---

## Other mechanisms that can change weights

Synaptic changes can originate from several mechanisms:

| Mechanism | Meaning |
|---|---|
| `hebbian` | Correlated activity |
| `stdp` | Spike timing |
| `causal_reward` | An action produced a consequence worth learning from |
| `consolidation` | Sleep replay |
| `neurogenesis` | Structural wiring |
| `reflex` | Innate behaviour |
| `designer` | User-created connection |
| `prune` | Removal of an obsolete connection |

All changes pass through the common provenance path.

---

## Transparency

The Learning tab does not reconstruct learning by comparing cached weights.

The mechanism that changes the synapse records what it did and why.

This allows Dosidicus to answer:

> Why did this weight change?

with the actual mechanism, evidence and experience responsible.