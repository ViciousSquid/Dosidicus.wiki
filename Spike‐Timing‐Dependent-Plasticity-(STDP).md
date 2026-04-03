### **Synaptic Plasticity and STDP**
The simulation supports continuous Hebbian dynamics by default, but it also features an implementation of S**pike-Timing-Dependent Plasticity (STDP)**, which can be explicitly enabled by the user. STDP is a** more granular and biologically accurate model** where the temporal relationship between the firing of pre-synaptic and post-synaptic neurons determines whether a connection is strengthened (long-term potentiation) or weakened (long-term depression).The logic for a neural "spike" within the engine is defined by a rigorous set of mathematical conditions. 

These spike events are stored in a history buffer, allowing the Hebbian algorithm to analyse recent activity and adjust the network's topology accordingly.

---------------------------------

- STDP is **disabled by default** - this means the squid **ALWAYS learns via pure Hebbian** unless STDP is explicitly enabled

- STDP can be enabled via the Plugin manager

-----------------------------------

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

This is fundamentally different from classical Hebbian learning exclusively (_default behaviour, STDP plugin disabled_) which only considers whether neurons are **simultaneously active**.

### Why STDP Matters for Dosidicus

The simulation involves **behavioural sequences**:

1. See food → Pursue food → Eat food → Feel satisfied
2. Feel anxious → Flee → Reach safety → Calm down
3. Get dirty → Feel uncomfortable → Get cleaned → Feel happy

With pure Hebbian learning, all neurons active during these sequences get connected bidirectionally. With STDP, the connections encode **direction**:

- `can_see_food` → `pursuing_food` (seeing food *causes* pursuit)
- `pursuing_food` → `satisfaction` (pursuit *leads to* satisfaction)

This creates a predictive network where early signals can anticipate later outcomes.


---------------------

## Implementation Components

### 1. SpikeTracker

Monitors neuron activations and detects "spikes" - moments when activation crosses a threshold.

```python
# A spike is detected when:
# 1. Activation crosses above spike_threshold (default: 60)
# 2. Activation was rising (not just staying high)  
# 3. Sufficient time since last spike (refractory period)

spike_tracker.record_activation("hunger", 75.0)
```

**Key Parameters:**
- `spike_threshold`: Activation level to trigger spike (default: 60)
- `spike_rising_threshold`: Minimum activation increase (default: 8)
- `refractory_period`: Minimum time between spikes (default: 0.08s)

### 2. STDPLearner

Computes weight changes based on spike timing.

```python
# If "hunger" spiked 100ms before "pursuing_food":
delta = stdp_learner.compute_stdp_delta("hunger", "pursuing_food")
# Returns positive value (LTP) - strengthen this connection

# If "satisfaction" spiked before "hunger":
delta = stdp_learner.compute_stdp_delta("satisfaction", "hunger")  
# Returns negative value (LTD) - weaken this connection
```

**The STDP Curve:**

```
Weight Change (Δw)
      ^
  LTP |    ****
      |   *    *
      |  *      *
------+--*--------*----------------→ Time Difference (Δt)
      | *          *
  LTD |*            *****
      |
      
      Pre fires    Post fires
      first        first
```

### 3. Combined Learning

STDP is integrated with existing Hebbian learning via a weighted combination:

```python
combined_delta = (1 - stdp_weight) * hebbian_delta + stdp_weight * stdp_delta
```

Default `stdp_weight = 0.4` means:
- 60% contribution from rate-based Hebbian
- 40% contribution from timing-based STDP

### 4. Eligibility Traces

For delayed reward learning (three-factor learning):

```python
# Squid sees food, pursues it, eats it...
# Connection spike timing is tracked as "eligibility"

# Later, when satisfaction increases:
brain_widget.apply_reward_signal(0.5)
# All recently-active connections with eligibility traces are modulated
```

This allows the squid to learn from outcomes that happen slightly after the causal actions.

### STDPConfig Parameters

| Parameter | Default | Description | Tuning Notes |
|-----------|---------|-------------|--------------|
| `tau_plus` | 0.15 | LTP time constant (seconds) | Larger = wider learning window |
| `tau_minus` | 0.15 | LTD time constant (seconds) | Usually same as tau_plus |
| `A_plus` | 0.08 | LTP amplitude | Larger = stronger potentiation |
| `A_minus` | 0.05 | LTD amplitude | Usually smaller than A_plus for stability |
| `time_window` | 0.5 | Max timing difference (seconds) | Game timescale, not biological |
| `spike_threshold` | 60.0 | Activation to trigger spike | Lower = more spikes, more learning |
| `stdp_weight` | 0.4 | STDP vs Hebbian balance | 0 = pure Hebbian, 1 = pure STDP |
| `burst_bonus` | 1.5 | Multiplier for burst activity | Rewards sustained activation |


### Tuning for Different Behaviours

**For faster learning (more responsive squid):**
```python
config.A_plus = 0.12
config.A_minus = 0.08
config.stdp_weight = 0.6
```

**For more stable learning (less volatile weights):**
```python
config.A_plus = 0.05
config.A_minus = 0.03
config.stdp_weight = 0.3
```

**For longer causal chains:**
```python
config.time_window = 1.0       # 1 second window
config.tau_plus = 0.3
config.tau_minus = 0.3
config.eligibility_window = 3.0  # 3 second trace
```

## Expected Behaviours

### STDP disabled (default behaviour)

Pure Hebbian learning:
- Neurons active together form bidirectional connections
- Network learns correlations, not causation
- Prediction is limited

### STDP enabled

- Connections encode temporal order (A→B vs B→A)
- Causal chains emerge (see food → pursue → eat → satisfy)
- Earlier neurons can "predict" later outcomes
- Stress neurons connect to anxiety in the right direction
- Reward neurons strengthen successful behaviour sequences

### Observable Changes

1. **Asymmetric weight development**: `hunger → pursuing_food` becomes stronger than `pursuing_food → hunger`

2. **Predictive activation**: Neurons earlier in behavioural chains will activate neurons later in the chain

3. **Directional animations**: Visual pulses travel in the learned direction during Hebbian learning cycles

4. The [**Learning tab**](https://github.com/ViciousSquid/Dosidicus/wiki/Learning-Tab) will show **LTP/LTD events** and directional arrows


