# Spike-Timing-Dependent Plasticity

STDP is a core component of Dosidicus' synaptic learning system.

It is implemented in `src/stdp.py` and owned by the core `PlasticityEngine`.

The STDP plugin does not implement a second learning system. It provides controls and visualisation for the same engine used by the game and headless trainer.

---

## Spike timing

A spike is recorded when a neuron crosses its spike threshold on a rising edge, subject to its refractory period.

For a directed synapse:

```text
Δt = post spike time − pre spike time
```

### Pre before post

```text
Δt > 0
```

The presynaptic neuron fired before the postsynaptic neuron.

This produces **LTP**:

```text
positive weight change
```

### Post before pre

```text
Δt < 0
```

This produces **LTD**:

```text
negative weight change
```

### Same sample

If both neurons fire on the same simulation sample, there is no ordering information and STDP contributes nothing.

The ordinary correlation rule can already account for simultaneous activity.

---

## Timing is sample-based

Dosidicus' simulation speed can vary considerably.

The engine therefore measures timing in the cadence of the samples it actually receives rather than assuming a fixed wall-clock sampling interval.

This means:

> one simulation sample before

has the same meaning in the GUI and in headless training.

The headless trainer therefore receives genuine spike-timing learning rather than a different approximation.

---

## Directed STDP

STDP is calculated for the **specific synapse being updated**.

It does not calculate a symmetric pair score and then apply that score to whichever direction happens to exist.

This is essential because LTP and LTD depend on direction.

---

## Eligibility traces

STDP also contributes to the third-factor learning system through eligibility traces.

An eligibility trace records recent participation of a synapse.

Conceptually:

```text
activity
   ↓
eligibility
   ↓
later outcome
   ↓
reward modulation
   ↓
synaptic change
```

This allows a consequence that happens seconds after an action to influence the synapses that were active during the preceding behaviour.

Eligibility is laid down continuously rather than only when the slow Hebbian commit cycle runs.

---

## Causal reward

When the causal-learning system determines that an action produced a meaningful consequence, its valence is broadcast through the eligible synapses.

The resulting weight changes are recorded as:

```text
causal_reward
```

in the provenance ledger.

The reward is distributed according to the evidence represented by the eligibility traces rather than applying an identical fixed increment to every active synapse.

---

## Relationship with Hebbian learning

STDP is a component of a larger plasticity rule:

```text
correlation
     +
spike timing
     +
delayed outcome
     =
three-factor synaptic learning
```

STDP contributes only when spike timing provides information.

A zero STDP contribution is not treated as an opinion pulling the weight toward zero.

---

## Inspection

The Learning tab displays the timing contribution.

The STDP plugin's control panel exposes the actual engine configuration.

The Knowledge tab incorporates timing information into the plain-English explanation of learned associations.

The same system operates in GUI and headless modes.
