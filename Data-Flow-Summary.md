## Data Flow Summary

### [Main Loop](https://github.com/ViciousSquid/Dosidicus/wiki/main.py)

**Game Loop** → [`TamagotchiLogic`](https://github.com/ViciousSquid/Dosidicus/wiki/tamagotchi_logic.py) feeds stats → `BrainWidget.update_brain_state()`

---

### Central Hub: [BrainWidget](https://github.com/ViciousSquid/Dosidicus/wiki/brain_widget.py)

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
                 BrainWidget ──────▶ Squid
                      ▲
                      │
BrainRenderWorker ────┘
```

---

### Complete Pipeline

1. **Input Stage**
   - [`BrainNeuronHooks`](https://github.com/ViciousSquid/Dosidicus/wiki/brain_neuron_hooks.py) converts game events → neuron activations
   - Sensors: `can_see_food`, `plant_proximity`, `is_fleeing`, etc.

2. **Processing Stage**
   - [`BrainWidget`](https://github.com/ViciousSquid/Dosidicus/wiki/brain_widget.py) updates state dictionary
   - [`BrainWorker`](https://github.com/ViciousSquid/Dosidicus/wiki/brain_worker.py) performs Hebbian learning (weight updates)
   - [`BrainWorker`](https://github.com/ViciousSquid/Dosidicus/wiki/brain_worker.py) checks [neurogenesis](https://github.com/ViciousSquid/Dosidicus/wiki/Neurogenesis) triggers

3. **Output Stage**
   - [`NeuronOutputMonitor`](https://github.com/ViciousSquid/Dosidicus/wiki/brain_neuron_outputs.py) checks activation thresholds
   - Fires output hooks → game behaviours
   - Actions: `flee`, `seek_food`, `sleep`, `change_colour`, etc.

4. **Rendering Stage**
   - [`BrainRenderWorker`](https://github.com/ViciousSquid/Dosidicus/wiki/brain_render_worker.py) receives state snapshot
   - Renders to offscreen QImage
   - Main thread blits cached image
