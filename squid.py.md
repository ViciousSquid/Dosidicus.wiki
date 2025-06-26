`squid.py` file defines the Squid class, integrating various functionalities to simulate a living creature. It handles its own visual rendering and animation, calculates its movement, makes decisions based on its internal states and personality, and interacts with objects like food and decorations.

### Core Attributes:
The squid's state and behavior are defined by several key attributes:

* `ui`: A reference to the main UserInterface component for graphical display.

* `tamagotchi_logic`: A reference to the core game logic, allowing the Squid to interact with the broader simulation environment.

* `memory_manager`: An instance of MemoryManager to handle short-term and long-term memories of events and interactions.

* `mental_state_manager`: Manages the squid's emotional and psychological states.

* `personality`: An Enum type (e.g., TIMID, GREEDY, STUBBORN) that influences various behaviors and reactions.

* Needs/Stats: Attributes like hunger, happiness, cleanliness, sleepiness, health, satisfaction, anxiety, and curiosity, all ranging from 0-100, which govern the squid's well-being and motivations. These attributes are implemented as properties with setters that trigger plugin hooks for state changes.

* `squid_x`, `squid_y`: Current position coordinates of the squid on the scene.

* `squid_direction`: The current direction of movement ("left", "right", "up", "down").

* `is_sleeping`, `is_sick`, `carrying_rock`, `pursuing_food`: Boolean flags indicating various temporary states.

### Key Features:
Movement and Navigation:

* `move_squid()`: This core method updates the squid's position based on its current direction and speed. It handles boundary checks, food pursuit (if visible food is present), and animation frame updates.

* `move_towards`(x, y) / `move_towards_position`(target_pos): Directs the squid to move towards a specific point or object in the environment.

* `change_direction`() / `move_randomly`(): Allows the squid to change its direction randomly when not pursuing a specific goal.

* Multiplayer Boundary Handling: Includes robust logic (`check_boundary_exit`, `_notify_boundary_exit`) for handling squid transitions between different user tanks in a multiplayer context, involving sending messages and updating the squid's visibility and movement status.

### Food Interactions:

* `get_visible_food`(): Identifies food items within the squid's vision cone, prioritizing sushi, and providing their positions for pursuit.

* `eat`(food_item): Processes food consumption, applying effects to hunger, happiness, and satisfaction. It triggers personality-specific reactions (e.g., `eat_greedily`, `react_stubborn_eating`), starts a poop timer, and records the event in memory.

* `create_poop`(): Spawns a poop item in the environment after a random delay following food consumption.

### Environment Interaction (Decorations & Objects):

* `push_decoration`(decoration, direction): Animates the pushing of decorative items, increasing happiness and curiosity.

* `organize_decorations`(): A personality-specific behaviour where greedy or stubborn squids may hoard or organize nearby decorations, boosting satisfaction.

* Rock and Poop Interaction: Delegates handling of picking up and throwing rocks and poop to RockInteractionManager and PoopInteractionManager respectively, with probabilities determined by config.

* `react_to_rock_throw`: Allows the squid to react to rocks thrown by other squids, increasing anxiety and potentially leading to being startled if targeted.

### State Management & Behaviour:

* `go_to_sleep`() / `wake_up`() / `startle_awake`(): Manages the squid's sleep state, including visual changes, attribute adjustments, and startle reactions from being woken up suddenly.

* `make_decision`(): Delegates decision-making to the DecisionEngine, allowing for emergent behaviours based on the squid's internal states and environment.

* `process_squid_detection`(): Handles reactions when another squid is detected in its vision, influencing curiosity and anxiety.

### Personality System:

The Personality enum (TIMID, GREEDY, STUBBORN) is assigned to the squid during initialization. This personality influences various actions, such as food preferences, hoarding behavior, and reactions to stimuli.

### Vision System:

* `is_in_vision_cone`(x, y): Determines if a given point is within the squid's 80-degree field of view, defined by `view_cone_angle` and `current_view_angle`.

* `toggle_view_cone`() / `update_view_cone`(): Allows for the visualization of the squid's vision cone in debug mode.

### Animation and Graphics:

* Image Loading: Loads and scales various squid sprites (left, right, up, sleep, startled) based on screen resolution using ImageCache.

* `current_image`(): Returns the appropriate QPixmap for the squid's current state and animation frame, applying an optional color tint to white parts of the image.

* `set_animation_speed`(speed): Adjusts the speed of the squid's movement and animation.

* Status Icons: Displays icons for states above the squid's head.

### Save/Load Functionality:

* `load_state`(state): Restores the squid's attributes (hunger, happiness, position, personality, etc.) from a saved state dictionary, including tint color.