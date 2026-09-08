The **Plasticity Engine** is Dosidicus STRINg's central implementation of synaptic learning.

It is responsible for turning observed neural activity into changes in synaptic weights. Version 3 consolidates Hebbian plasticity and STDP into one authoritative learning system, operating on the live neural network rather than through separate plugin implementations.

The engine is deliberately designed around a simple principle:

> **Observe continuously, learn from the whole experience window, and commit interpretable changes to the live brain.**

There is no backpropagation, gradient descent, or offline training phase.

---

## 1. What the Plasticity Engine does

The engine performs four main jobs:

1. **Observe neural activity every simulation tick.**
2. **Accumulate evidence over a learning window.**
3. **Calculate a signed correlation between neurons.**
4. **Commit synaptic changes, incorporating STDP when spike timing provides evidence.**

The resulting process is:

```text
          SIMULATION TICK
                │
                ▼
        neural activity
                │
                ▼
       PlasticityEngine.observe()
                │
                ├───────────────┐
                │               │
                ▼               ▼
        correlation data     STDP state
                │               │
                └───────┬───────┘
                        ▼
                 LEARNING WINDOW
                        │
                        ▼
             PlasticityEngine.commit()
                        │
                 ┌──────┴──────┐
                 ▼             ▼
              Hebbian         STDP
             correlation     timing
                 │             │
                 └──────┬──────┘
                        ▼
                  weight update
                        │
                        ▼
                 live neural graph
```

The engine therefore separates **observation** from **learning**.

Activity is cheap to collect every tick; the more expensive synaptic update happens on a controlled commit cycle.

---

# 2. Why v3 needed a new plasticity engine

The previous learning implementation sampled the network periodically and attempted to learn from whatever activations happened to be visible at that instant.

That creates a serious problem for event-driven neurons.

For example, a sensor such as `can_see_food` may only be active for a small fraction of a learning interval.

A periodic snapshot can therefore completely miss the event.

The v3 engine instead accumulates evidence continuously:

```text
OLD

tick ────────────────────────────────┐
                                      │
                                      ▼
                              take one snapshot
                                      │
                                      ▼
                                  learn


V3

tick  tick  tick  tick  tick  tick  tick ...
 │     │     │     │     │     │     │
 └─────┴─────┴─────┴─────┴─────┴─────┘
                  │
                  ▼
          accumulate evidence
                  │
                  ▼
             commit window
```

The learning interval therefore becomes primarily a **pacing parameter**, rather than determining whether an experience was seen at all.

---

# 3. Per-tick observation

`PlasticityEngine.observe()` is called every simulation tick.

For each eligible neuron it records:

- activation sum;
- squared activation sum;
- sample count.

For each neuron pair it also records:

- the sum of pairwise activation products;
- the number of observations in which both neurons were available.

Activations are normalised to `0–1` before the statistics are accumulated.

This produces the information required to calculate correlation without retaining the entire history of every activation.

The observation path is therefore lightweight enough to run continuously.

---

# 4. Running statistics

The engine calculates correlation from running statistics rather than storing a complete activity matrix.

For neurons `A` and `B`, the relevant quantity is:

```text
cov(A,B) = E[AB] − E[A]E[B]
```

The engine additionally maintains the individual variance of each neuron so that covariance can be normalised into a Pearson correlation.

This produces a value in:

```text
−1 … +1
```

The sign is important.

---

# 5. Why correlation instead of raw activation products?

A simple Hebbian rule such as:

```text
Δw = learning_rate × A × B
```

can only produce positive changes.

It therefore cannot naturally learn an inhibitory relationship.

It also confuses **base activity** with **association**.

Consider a sensor that is normally OFF:

```text
can_see_food = 0
```

Most of the time.

If learning simply treats its distance from a fixed midpoint as meaningful activity, the absence of food becomes a persistent negative signal.

That does not represent an actual learned relationship.

The v3 engine instead asks:

> **Do these two neurons vary together over the experience window?**

This makes the learned weight represent a relationship rather than simply the magnitude of two activations.

---

# 6. Signed learning

Pearson correlation gives the Plasticity Engine three important outcomes.

### Positive correlation

```text
A ↑
B ↑

      ↓

positive correlation
      ↓
synapse strengthens
```

### Negative correlation

```text
A ↑
B ↓

      ↓

negative correlation
      ↓
synapse becomes more inhibitory
```

### No correlation

```text
A ↕
B ↕
unrelated

      ↓

correlation ≈ 0
      ↓
synapse decays toward zero
```

This means the network can learn both attraction and avoidance-like relationships.

A negative synaptic weight is therefore not a special hard-coded "avoid" connection.

It can emerge from experience.

---

# 7. The equilibrium property

The default engine uses matching values for:

```text
learning_rate = 0.04
weight_decay  = 0.04
```

The update is conceptually:

```text
new_weight =
    old_weight
    + learning_delta
    − decay
```

with:

```text
learning_delta = learning_rate × correlation
```

When learning rate and decay are equal, a stable relationship converges toward its measured correlation.

Therefore:

```text
correlation ≈ +1
        ↓
weight → +1


correlation ≈  0
        ↓
weight →  0


correlation ≈ −1
        ↓
weight → −1
```

This gives the weight an unusually useful interpretation:

> **The synaptic weight approximates the reliability and direction of the relationship learned from experience.**

Weights are therefore not arbitrary opaque parameters.

---

# 8. Constant neurons do not teach

Correlation requires variance.

If a neuron remains effectively constant throughout the learning window, there is no evidence from which to infer a relationship.

The engine therefore applies a minimum variance threshold.

Conceptually:

```text
constant neuron
      │
      ▼
no measurable variation
      │
      ▼
no correlation evidence
      │
      ▼
no learning
```

This prevents inactive or invariant neurons from generating artificial associations.

---

# 9. Learning sources and learning targets

A crucial v3 distinction is between **where learning can originate** and **where a learned synapse can terminate**.

Sensors are legitimate learning sources.

For example:

```text
can_see_food
      │
      ▼
learned relationship
      │
      ▼
happiness
```

But a learned synapse cannot usefully point **into** a sensor because the world controls that sensor's value.

The engine therefore permits sensors to participate as sources while preventing new synapses from targeting externally controlled neurons.

The same principle applies to externally driven action-representation neurons.

This distinction allows the brain to learn from its environment without allowing learning to fight the external systems that supply sensory or action state.

---

# 10. Synapse orientation

Learning observes pairs without initially assuming a direction.

When committing a new relationship, the engine determines which orientation is actually usable.

Existing synapses retain their existing direction.

For a new connection, the engine prefers an endpoint that can genuinely be influenced by neural propagation or modulation.

If neither direction would produce a meaningful neural effect, the pair is skipped.

This prevents the creation of technically valid but functionally inert synapses.

---

# 11. Pair selection

A growing brain can contain a large number of possible neuron pairs.

Updating every possible pair on every learning cycle would become increasingly expensive.

The engine therefore ranks candidate pairs by the strength of their evidence.

The strongest correlations are selected for the current commit cycle.

The default policy uses:

- a minimum number of pairs;
- a fraction of the candidate pool;
- a maximum number of pairs per cycle.

The engine also rotates recently committed pairs so that a large network does not permanently favour the same small collection of relationships.

The result is a balance between:

```text
strong evidence
      +
fair opportunity
      +
bounded computation
```

---

# 12. New neurons learn faster

Newly generated neurons receive a temporary learning-rate multiplier.

The default multiplier is:

```text
2.0×
```

This allows recently grown structure to establish useful relationships more quickly while it becomes integrated into the existing network.

This is not a separate learning algorithm.

It is a temporary adjustment to the same plasticity mechanism.

---

# 13. STDP integration

Version 3 integrates **Spike-Timing Dependent Plasticity** directly into the Plasticity Engine.

The engine's observation cycle records neural timing information through the STDP learner.

During commit, the engine asks STDP whether the specific synapse being updated has timing evidence.

The important point is that STDP is **directional**.

For a synapse:

```text
A → B
```

the engine evaluates the timing of:

```text
A → B
```

rather than taking the strongest timing relationship in either direction.

This allows:

```text
A fires before B
      ↓
LTP
      ↓
potentiation
```

and:

```text
B fires before A
      ↓
LTD
      ↓
depression
```

to affect the actual synaptic direction correctly.

---

# 14. Hebbian + STDP blending

Hebbian correlation remains the baseline learning signal.

STDP contributes when there is actual spike-timing evidence.

Conceptually:

```text
                 Hebbian
                correlation
                    │
                    ▼
                 baseline
                 learning
                    │
                    │
          ┌─────────┴─────────┐
          │                   │
          │       STDP        │
          │    has evidence?  │
          │         │         │
          │       yes         │
          │         ▼         │
          │    timing delta   │
          │         │         │
          └─────────┬─────────┘
                    ▼
                 blended
                  delta
                    │
                    ▼
                new weight
```

If STDP has no timing evidence for a pair, it remains silent and the normal correlation-based update is used.

This is important because a zero STDP contribution should not dilute an otherwise meaningful Hebbian estimate.

---

# 15. The complete weight update

For a synapse with current weight `w`, the engine conceptually performs:

```text
Hebbian delta
    =
learning_rate × correlation
```

If STDP has evidence:

```text
combined delta
    =
(1 − stdp_weight) × Hebbian delta
+
stdp_weight × STDP delta × learning_rate
```

The new weight then applies decay:

```text
new_weight
    =
old_weight
+
combined_delta
−
(old_weight × weight_decay)
```

Finally, the result is clamped to:

```text
min_weight … max_weight
```

with the default range:

```text
−1 … +1
```

The engine records the details of each update, including:

- old weight;
- new weight;
- correlation;
- Hebbian contribution;
- STDP contribution;
- STDP direction;
- number of samples;
- whether the connection was newly created.

---

# 16. Eligibility traces

STDP timing information also provides an eligibility mechanism for later causal learning.

During observation, the engine records which neurons were carrying signal.

These traces allow a later consequence to reach back toward the neural activity that preceded it.

This is important because an action and its consequence do not necessarily occur in the same tick.

The relationship is therefore:

```text
action
  │
  ▼
neural activity
  │
  ▼
eligibility trace
  │
  │       time passes
  │
  ▼
consequence
  │
  ▼
causal credit
  │
  ▼
plasticity
```

The Plasticity Engine therefore provides the low-level neural machinery that causal learning can use to assign delayed outcomes to the activity that produced the action.

---

# 17. Commit cycle

The engine separates learning into two phases.

### Phase 1 — observation

Every simulation tick:

```text
observe(state)
```

The engine accumulates neural statistics and updates timing information.

### Phase 2 — commit

At the configured learning interval:

```text
commit(weights, ...)
```

The engine:

1. identifies eligible neurons;
2. evaluates candidate pairs;
3. calculates their correlations;
4. ranks the evidence;
5. chooses pairs for the cycle;
6. determines valid synaptic orientation;
7. calculates Hebbian change;
8. incorporates STDP where applicable;
9. applies decay;
10. clamps the resulting weight;
11. records the update;
12. resets the accumulated learning window.

This gives the simulation a cheap per-tick observation path and a bounded learning commit path.

---

# 18. Learning is not the same as propagation

The Plasticity Engine **changes the network**.

It does not itself perform normal forward propagation.

The relationship is:

```text
Plasticity Engine
       │
       │ changes weights
       ▼
   neural graph
       │
       ▼
Forward propagation
       │
       ▼
changed neural activity
       │
       ▼
internal modulation
       │
       ▼
behaviour
```

This separation is important.

Plasticity answers:

> **How should the connection change?**

Propagation answers:

> **What does the current connection do?**

---

# 19. Provenance

Every committed neural change passes through the project's recorded neural write path.

The Plasticity Engine therefore does not merely produce a new number.

A learning event can be associated with information such as:

```text
source neuron
target neuron
old weight
new weight
correlation
Hebbian contribution
STDP contribution
learning mechanism
sample window
```

This information feeds the neural provenance system.

Consequently, the Knowledge and Learning tools can explain how a learned connection developed instead of simply displaying its current weight.

---

# 20. Configuration

The principal plasticity parameters are represented by `PlasticityConfig`.

Important defaults include:

| Parameter | Default | Purpose |
|---|---:|---|
| `learning_rate` | `0.04` | Hebbian learning rate |
| `weight_decay` | `0.04` | Pulls unused weights toward zero |
| `learning_interval_ms` | `20000` | Commit pacing |
| `min_weight` | `−1.0` | Lower weight bound |
| `max_weight` | `+1.0` | Upper weight bound |
| `min_variance` | `0.0004` | Rejects effectively constant neurons |
| `min_pairs_per_cycle` | `4` | Minimum learning updates |
| `pairs_fraction` | `0.5` | Fraction of candidate pairs considered |
| `max_pairs_per_cycle` | `64` | Upper computational bound |
| `new_neuron_lr_multiplier` | `2.0` | Faster learning for new neurons |
| `stdp_weight` | `0.4` | STDP contribution |
| `stdp_enabled` | `True` | Enables STDP |

The engine can also construct its configuration from the game's existing learning configuration, allowing `config.ini` settings to remain authoritative.

---

# 21. The v3 learning model

The Plasticity Engine can therefore be summarised as:

```text
                   EVERY TICK
                       │
                       ▼
              observe neural state
                       │
             ┌─────────┴─────────┐
             ▼                   ▼
       running statistics     spike timing
             │                   │
             └─────────┬─────────┘
                       ▼
                  LEARNING WINDOW
                       │
                       ▼
                     COMMIT
                       │
             ┌─────────┴─────────┐
             ▼                   ▼
        correlation             STDP
             │                   │
             └─────────┬─────────┘
                       ▼
                 weight update
                       │
                       ▼
                clamp + decay
                       │
                       ▼
                 neural graph
                       │
                       ▼
                  provenance
                       │
                       ▼
                  propagation
                       │
                       ▼
                  behaviour
```

---

# 22. Why this architecture matters

The Plasticity Engine is deliberately not a generic machine-learning optimiser.

It is a **continuous biological-style plasticity mechanism for a persistent simulated organism**.

Its design provides several properties that the previous learning system could not provide simultaneously:

- short-lived sensory events remain visible to learning;
- associations can become positive or negative;
- invariant neurons do not manufacture correlations;
- sensory neurons can participate as learning sources;
- STDP can distinguish causal from acausal spike ordering;
- new neurons can integrate rapidly into an existing brain;
- computation remains bounded as the network grows;
- causal learning can use eligibility traces for delayed outcomes;
- every neural change can be traced to its mechanism and evidence.

The resulting model is:

```text
experience
    ↓
activity
    ↓
plasticity
    ↓
changed synapses
    ↓
changed processing
    ↓
changed behaviour
    ↓
new experience
```

The Plasticity Engine is therefore the mechanism that closes the first half of STRINg's learning loop:

> **Experience changes the brain, and the changed brain changes what the squid experiences next.**