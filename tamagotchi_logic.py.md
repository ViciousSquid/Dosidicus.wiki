`TamagotchiLogic.py` is a god-object serving as the central game logic controller. Its primary purpose is to manage the core simulation loop, handle the squid's behaviour and needs, facilitate interactions with the environment, and integrate various game systems, including the neural network, memory, and save/load functionalities.


#### Responsibilities
* Owns the live pet simulation loop (hunger, happiness, sickness, sleep, etc.).
* Spawns and manages world objects: food, poop, decorations, rocks.
* Runs every-frame update (movement, collisions, timers, cooldowns).
* Handles user actions: feed, clean, medicine, speed changes, window resize.
* Coordinates save / load of the entire game state (squid, memories, decorations, brain).
* Hosts the plugin system (achievements, multiplayer, etc.) and fires hooks.
* Owns statistics & scoring (distance swam, food eaten, startles, ink clouds…).
* Bridges pet ← → brain:
1. – copies squid stats into the neural network so the network mirrors the pet.
2. – reads learned weights back from the network to influence future decisions.


#### Key internal objects
* `self.squid` – the pet instance (`squid.py`)
* `self.brain_window` – the debug UI (`brain_tool.py`)
* `self.food_items` / `poop_items` / `rock_items` – lists of QGraphicsItems
* `self.neurogenesis_triggers` – counters that tell the brain when to grow new neurons
* `self.plugin_manager` – loads & runs plugins (multiplayer, achievements, …)