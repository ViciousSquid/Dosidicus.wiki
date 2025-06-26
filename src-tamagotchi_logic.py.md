`TamagotchiLogic.py` is a god-object serving as the central game logic controller. Its primary purpose is to manage the core simulation loop, handle the squid's behaviour and needs, facilitate interactions with the environment, and integrate various game systems, including the neural network, memory, and save/load functionalities.

### Key Features and Purpose:
* Squid State Management: It continuously updates the squid's core attributes such as hunger, happiness, cleanliness, sleepiness, health, satisfaction, anxiety, and curiosity. These attributes change over time and influence the squid's behavior and well-being.

* Simulation Loop (update_simulation): This is the heart of the game, responsible for advancing the simulation. It orchestrates object movement (food, poop), updates the squid's position and state, manages mental states (e.g., startling, curiosity), tracks neurogenesis triggers, and updates the brain's state.

* Brain Integration (update_squid_brain): It collects comprehensive data about the squid's current state, including its attributes, position, direction, and personality, and forwards this information to the SquidBrainWindow for visualization and neural network processing. The get_decision_data method specifically packages information for the brain's decision-making visualization.

### Environmental Interactions:

* Feeding: Manages spawning and movement of food items (sushi and cheese). The squid interacts with food items it collides with.

* Cleaning: Initiates a cleaning process that removes poop and food items from the environment, improving the squid's cleanliness and happiness.

* Decorations: Interacts with ResizablePixmapItem objects (decorations) in the scene. It tracks nearby decorations, applies their stat-modifying effects to the squid, and can even move them. It leverages RockInteractionManager and PoopInteractionManager for specialized interactions with rocks and poop.

* Mental State Management: Implements systems for the squid to experience and react to mental states like being startled or curious. It includes cooldowns to prevent rapid state changes and integrates with the MentalStateManager.

* Neurogenesis Tracking: Monitors and updates counters for triggers that can lead to neurogenesis (creation of new neurons) in the squid's brain, such as novelty exposure, sustained stress, and positive outcomes.

* Save/Load Functionality: Integrates with the SaveManager to save and load the entire game state, including squid attributes, brain state, and decorations, ensuring persistence across game sessions. It also supports an autosave feature.

* Simulation Control: Allows adjustment of the simulation speed (0x for paused, up to 4x) and updates all game timers accordingly.

* UI Interaction: Displays messages to the user and handles window resizing events to adjust UI elements appropriately. It also communicates with the StatisticsWindow to update displayed stats.

* Plugin Integration: It uses a PluginManager to trigger various hooks (on_feed, on_clean, on_medicine, pre_update, post_update, on_speed_change, on_message_display, on_save_game, on_load_game, on_squid_state_change) that allow external plugins (like multiplayer or auto-care) to extend or modify game behavior.

### Technical Details:
* Timers: TamagotchiLogic extensively uses QTimer instances for recurring events like simulation updates, score updates, brain updates, and autosaving. These timers are adjusted based on the current simulation speed to control the pace of the game.

* Object References: It maintains crucial references to the Ui (user interface), Squid (the pet), and SquidBrainWindow (the neural network visualization tool) classes to coordinate their functionalities.

* Mental State Cooldowns: Implements specific cooldowns (e.g., startle_cooldown, curious_cooldown) to prevent the squid from rapidly cycling through certain mental states, contributing to more natural behavior.

* Neurogenesis Trigger Management: It tracks novel_objects, high_stress_cycles, and positive_outcomes counters that feed into the neurogenesis system in the brain, influencing when new neurons are created based on the squid's experiences.

* Memory Integration: It uses the MemoryManager to record and retrieve short-term and long-term memories, which can influence the squid's decision-making. Important memories can be transferred to long-term storage based on frequency and impact.

* Configurability: Leverages ConfigManager to load game parameters from config.ini, allowing for easy modification of game behaviors like rock interaction probabilities and neurogenesis thresholds without altering the source code.

* Health and Sickness: Tracks the squid's health, which can decrease due to low happiness or cleanliness. It also manages a "sick" state, requiring medicine to cure.

* Game Over and Reset: Implements a "game over" condition if the squid's health reaches zero, followed by an option to reset the game to its initial state.