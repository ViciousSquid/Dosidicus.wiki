Responsibilities
* Owns the live neural-network data (neuron states, connection weights, positions).
* Paints the animated network every frame (neurons pulsing, links fading, travelling glows, etc.).
* Runs Hebbian learning every N seconds (strengthen/weaken synapses).
* Runs neurogenesis (birth of new neurons when thresholds are crossed).
* Accepts mouse clicks / drags to move neurons or open the per-neuron laboratory.
* Emits signals (neuronClicked, animationStyleChanged) so other widgets can react.
* Thread-safe: heavy math is handed off to a BrainWorker thread; results come back via Qt signals.

Key internal objects:
* `self.state` – current activation level of every neuron
* `self.weights` – dict (src, dst) → weight
* `self.neuron_positions` – where to draw each neuron
* `self.enhanced_neurogenesis` – algorithm that decides when/where to create new neurons
* `self.brain_worker` – QThread that does the CPU-intensive work without freezing the UI