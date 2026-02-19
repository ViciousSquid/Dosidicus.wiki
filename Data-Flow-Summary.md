## Data Flow Summary

### Main Loop

**Game Loop** → `TamagotchiLogic` feeds stats → `BrainWidget.update_brain_state()`

---

### Central Hub: BrainWidget

| Component | Description |
|-----------|-------------|
| `state` dict | Neuron activations |
| `weights` dict | Connection strengths |
| Coordinates | All subsystems |

---

### Worker Threads

| Worker | Responsibility | Output |
|--------|----------------|--------|
| [**BrainWorker**](https://github.com/ViciousSquid/Dosidicus/wiki/brain_worker.py) | Hebbian learning, Neurogenesis | Signals → BrainWidget |
| [**BrainRenderWorker**](https://github.com/ViciousSquid/Dosidicus/wiki/brain_render_worker.py) | Offscreen painting | QImage → paintEvent |
| [**NeuronOutputMonitor**](https://github.com/ViciousSquid/Dosidicus/wiki/brain_neuron_outputs.py) | Threshold checks | Hooks → Squid behaviors |

---

### Signal Flow
```
BrainWorker ──────────┐
                      │
                      ▼
                 BrainWidget ──────▶ **Squid**
                      ▲
                      │
BrainRenderWorker ────┘
```

---

### Complete Pipeline

1. **Input Stage**
   - `BrainNeuronHooks` converts game events → neuron activations
   - Sensors: `can_see_food`, `plant_proximity`, `is_fleeing`, etc.

2. **Processing Stage**
   - `BrainWidget` updates state dictionary
   - `BrainWorker` performs Hebbian learning (weight updates)
   - `BrainWorker` checks neurogenesis triggers

3. **Output Stage**
   - `NeuronOutputMonitor` checks activation thresholds
   - Fires output hooks → game behaviors
   - Actions: `flee`, `seek_food`, `sleep`, `change_color`, etc.

4. **Rendering Stage**
   - `BrainRenderWorker` receives state snapshot
   - Renders to offscreen QImage
   - Main thread blits cached image

---

### Bidirectional Bridge

| Direction | System | Function |
|-----------|--------|----------|
| **Game → Brain** | `BrainNeuronHooks` | Sensory input |
| **Brain → Game** | `NeuronOutputMonitor` | Motor output |