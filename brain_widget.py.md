View source file: [brain_widget.py](https://github.com/ViciousSquid/Dosidicus/blob/2.6.3.0_LatestVersion/src/brain_widget.py) _(version 2.6.2.0)_


Main neural network visualization and coordination hub. It serves as the central controller that owns the authoritative brain state, coordinates background worker threads, and integrates all the subsystems that make the neural network function. Everything flows through this widget—stat updates from the game, rendering requests, learning signals, and neurogenesis events all converge here before being dispatched to the appropriate handlers.

#### Core State Management:

* Maintains the authoritative `state` dictionary with all neuron activations (hunger, happiness, anxiety, etc.)
* Manages `weights` dictionary for connection strengths between neurons
* Tracks `neuron_positions` for [visualization](https://github.com/ViciousSquid/Dosidicus/wiki/Network-Tab) layout

#### Worker Coordination:

* Receives an external [`BrainWorker`](https://github.com/ViciousSquid/Dosidicus/wiki/brain_worker.py) via `set_brain_worker()` (avoids duplicate thread creation)
* Owns a [`BrainRenderWorker`](https://github.com/ViciousSquid/Dosidicus/wiki/brain_render_worker.py) for offscreen rendering
* Coordinates signal/slot connections between workers and UI

#### Subsystems Integrated:

* [`EnhancedNeurogenesis`](https://github.com/ViciousSquid/Dosidicus/wiki/Neurogenesis) for dynamic neuron creation
* [`ExperienceBuffer`](https://github.com/ViciousSquid/Dosidicus/wiki/Experience-Buffer) for tracking learning experiences
* `EnhancedBrainTooltips` for hover information
* Theming with animation styles (Vibrant, Subtle, etc.)
* Brain state bridge for [designer](https://github.com/ViciousSquid/Dosidicus/wiki/Brain-Designer) synchronization

#### Key Methods:

* `update_brain_state(stats_dict)` — main entry point for stat updates from the game
* `set_brain_worker()` — accepts external [worker](https://github.com/ViciousSquid/Dosidicus/wiki/brain_worker.py) instance
* `export_brain_state_for_designer()` — syncs state with the Brain Designer tool