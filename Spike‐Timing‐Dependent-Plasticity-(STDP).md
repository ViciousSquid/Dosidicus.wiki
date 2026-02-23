# ToDo: STDP Implementation

```
NOTE: As of v2.6.1.2 STDP is NOT currently implemented due to being beyond the (current) needs for this project
Here's a guide for forkers/cloners/contributors anyway x
```
## Overview

This document describes Spike-Timing-Dependent Plasticity (STDP) implementation which will add **temporal causality** to learning, enabling the squid to learn cause-and-effect relationships rather than just correlations.

## What is STDP?

In biological neurons, the timing of action potentials (spikes) relative to each other determines whether synaptic connections strengthen or weaken:

```
Pre-synaptic neuron fires BEFORE post-synaptic neuron
→ Connection STRENGTHENS (Long-Term Potentiation / LTP)
→ "This input helped cause the output"

Post-synaptic neuron fires BEFORE pre-synaptic neuron  
→ Connection WEAKENS (Long-Term Depression / LTD)
→ "Correlation without causation"
```

This is fundamentally different from classical Hebbian learning ("neurons that fire together wire together"), which only considers whether neurons are simultaneously active.

### Why STDP Matters for Dosidicus-2

Your squid simulation involves **behavioral sequences**:

1. See food → Pursue food → Eat food → Feel satisfied
2. Feel anxious → Flee → Reach safety → Calm down
3. Get dirty → Feel uncomfortable → Get cleaned → Feel happy

With pure Hebbian learning, all neurons active during these sequences get connected bidirectionally. With STDP, the connections encode **direction**:

- `can_see_food` → `pursuing_food` (seeing food *causes* pursuit)
- `pursuing_food` → `satisfaction` (pursuit *leads to* satisfaction)

This creates a predictive network where early signals can anticipate later outcomes.


------------------------

The file `STDP.zip` contains everything needed to implement Spike-Timing-Dependent Plasticity