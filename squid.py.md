`squid.py` file defines the Squid class, integrating various functionalities to simulate a living creature. It handles its own visual rendering and animation, calculates its movement, makes decisions based on its internal states and personality, and interacts with objects like food and decorations.

#### Responsibilities
* Stores all pet stats (hunger, happiness, anxiety, curiosity, satisfaction …).
* Paints the animated sprite on the main game scene (left/right/up/down/sleep/startled).
* Provides property setters that fire plugin hooks whenever a stat changes.
* Implements personality quirks (greedy eats faster, stubborn ignores cheese, timid hides near plants).
* Owns vision cone (can “see” food, plants, rocks, other squids).
* Runs decision engine (what to do next: eat, sleep, flee, investigate, throw rock, etc.).
* Handles rock & poop interactions (pick-up, carry, throw physics).
* Manages mental states (startled, curious, sick) and memory (short-term + long-term).
* Exports / imports its own slice of save data.

#### Key internal objects:
* `self.mental_state_manager` – boolean flags + cooldowns
* `self.memory_manager` – short-term & long-term memory lists
* `self._decision_engine` – Q-learning / weight-based action picker
* `self.statistics` – personal lifetime counters (age, food eaten, rocks thrown…)