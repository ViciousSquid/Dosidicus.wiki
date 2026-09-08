# Causal Learning

Correlation tells the squid that two things occur together.

Causal learning asks a different question:

> **What did I do that caused this consequence?**

Dosidicus v3.0 introduces an explicit action → consequence learning system in `src/causal_learning.py`.

---

## Action episodes

When the squid commits to a behaviour, an action episode begins.

Examples include:

* eating;
* exploring;
* sleeping;
* fleeing;
* seeking food or plants;
* interacting with the environment.

The episode records the relevant context:

* active sensors;
* extreme drives;
* the action being performed.

Continuing the same behaviour belongs to the same episode until its outcome window closes.

---

## Measuring consequences

After an action has occurred, the engine observes how the squid's drives change.

The outcome is measured over a configurable time window.

The important quantity is not simply:

> hunger changed by 20

but:

> hunger changed by 20 **more than would normally have happened without this action**.

---

## Baseline drift

Drives naturally change over time.

If hunger normally increases while the squid is doing nothing, an observed decrease during eating is stronger evidence for causation than the raw change alone suggests.

The causal learner therefore estimates background drift from comparable windows where the action was not present.

This separates:

```text
normal physiological drift
```

from:

```text
action-specific consequence
```

---

## Competing actions

Several behaviours can overlap.

For example, the squid may be:

```text
exploring
+
seeing food
+
moving
```

at the same time.

The causal learner therefore settles overlapping actions together using shared prediction error.

If two actions always occur together and an outcome always follows, their credit is divided.

The system does not invent a causal winner without evidence.

---

## Perfect confounding

Suppose:

```text
wiggle + flutter → satisfaction
```

has occurred 26 times and neither action has ever occurred without the other.

The correct conclusion is:

> Something about wiggling and fluttering produces satisfaction, but the squid cannot currently distinguish which action is responsible.

This is represented as an **open question**, not two independent facts.

If the actions later occur separately, the estimates can change.

---

## Extinction

A null result is also evidence.

If the squid expects:

```text
action → happiness increase
```

but performs the action and happiness does not increase, that observation is used to reduce the causal belief.

This means causal learning can unlearn a coincidence.

---

## Prediction error

The causal learner uses the unexpected portion of an outcome.

If an outcome is already completely predicted, repeating it teaches little.

If the outcome is surprising, the prediction error provides stronger learning.

This prevents predictable background changes from continuously generating artificial reward.

---

## Temporal credit assignment

The consequence may occur several seconds after the action.

The causal learner therefore broadcasts the resulting valence through eligibility traces left by the synapses active during the preceding episode.

This creates the chain:

```text
action
  ↓
eligible neural activity
  ↓
delayed consequence
  ↓
prediction error
  ↓
eligibility-modulated plasticity
```

The resulting synaptic changes are recorded with their causal episode.

---

## What the squid can know

The Knowledge system can therefore produce statements such as:

> When the squid eats while food is visible, hunger decreases substantially. This has happened repeatedly and does not occur to the same extent during background activity.

This is different from simply observing:

> food visibility correlates with satisfaction.

The first is an action → consequence relationship.

The second is only an association.

---

## Persistence

Action episodes, learned contingencies and baseline information are saved with the squid.

A loaded squid therefore does not have to rediscover the same causal relationships from scratch.
