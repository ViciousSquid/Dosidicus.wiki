#### Responsibilities

* Builds the multi-tab window (Network, Learning, Memory, Decisions, Statistics, …).
* Hosts the BrainWidget (the canvas from file 1) in the “Network” tab.
* Exposes buttons, sliders, tables to stimulate neurons, export data, change learning rate, force a learning cycle, etc.
* Persists / loads the whole brain state (weights, positions, neurogenesis history) to JSON.
* Owns the BrainWorker thread instance (wraps the one inside BrainWidget) and restarts it if it crashes.
* Bridges between the pet logic (tamagotchi_logic) and the brain widget:


 – every few seconds it copies the pet’s current hunger, happiness, anxiety… into the widget’s state so the network mirrors the pet.

 – when the network learns new weights, the pet can query them for decision-making.



#### Key internal objects

* `self.brain_widget` – the canvas widget from file 1
* `self.tabs` – QTabWidget with all the inspector tabs
* `self.config_manager` – central place for thresholds, intervals, colours, etc.
* `self.tamagotchi_logic` – reference to the actual pet simulation (runs in the main game loop)