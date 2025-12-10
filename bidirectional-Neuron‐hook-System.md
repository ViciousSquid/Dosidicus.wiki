This system transforms the squid's internal "thoughts" (neural activity) into actual behaviours within the game simulation.

1. System Overview: How It Works

Input (Sensors): The game world sends data (like "Food Nearby" or "Health Low") into the brain's Input Neurons.

Processing (The Brain): The neural network processes these signals. Neurons fire, weights shift, and signals propagate through the layers.

Output (Actuators): The Output Binding System functions as a monitor for specific neurons. When a neuron activates strongly enough, the monitor compels squid to trigger an action.

The Process:

Monitor: Every "tick" of the simulation, the NeuronOutputMonitor looks at the activation level of bound neurons.

Threshold Check: It compares the current activation against the defined Threshold (e.g., "Is activation > 80%?").

Trigger: If the condition is met (and the cooldown has passed), it fires the Plugin ID (Hook).

Action: The game engine receives the hook command and executes the behaviour (e.g., the squid speeds up to flee).

2. The Plugin IDs (Output Hooks)
These are the internal command codes the system uses to drive behaviours. You do not need to memorize them if you use the UI dropdown, but here is the raw list for reference.

Movement
neuron_output_flee: Triggers fleeing behaviour (doubles speed, changes mental state).

neuron_output_seek_food: Drives the squid toward the nearest visible food source.

neuron_output_seek_plant: Moves the squid toward the nearest plant decoration.

neuron_output_approach_rock: Approaches the nearest rock.

neuron_output_wander: Initiates random exploration movement.

Actions
neuron_output_ink_cloud: Releases a defensive ink cloud.

neuron_output_eat: Consumes nearby food.

neuron_output_pick_up_rock: Picks up a rock if one is close.

neuron_output_throw_rock: Throws a held rock in a random direction.

State Changes
neuron_output_startle: Triggers a "startled" mental state.

neuron_output_calm: Reduces anxiety and clears fleeing/startled states.

neuron_output_sleep: Forces the squid into a sleep state.

neuron_output_wake: Wakes the squid from sleep.

Stat Modification
neuron_output_boost_happiness: Directly increases the Happiness stat.

neuron_output_reduce_anxiety: Directly decreases the Anxiety stat.

neuron_output_boost_curiosity: Directly increases the Curiosity stat.

3. Real Use-Case Scenarios
Scenario A: The "Panic Button" (Defensive Reflex)

Goal: When the squid gets too scared, it should release ink.

Setup: Create a neuron named "Fear_Center". Connect your "Visual_Predator" sensors to it.

Binding: Bind "Fear_Center" to neuron_output_ink_cloud.

Configuration: Set Threshold to 85%. Set Trigger Mode to Rising Edge (so it only inks once when it becomes scared, not continuously).

Scenario B: The Nap Timer (Energy Management)

Goal: When squid is very tired, he should go to sleep.

Setup: Use the "Energy_Low" sensor connected to a "Sleepy" neuron.

Binding: Bind "Sleepy" to neuron_output_sleep.

Configuration: Set Threshold to 90%. Set Trigger Mode to While Above (continuously enforce sleep while energy is critically low).

Scenario C: The Playful Toss (Interaction)

Goal: If the squid is holding a rock and feels "Playful", it throws the rock.

Setup: Connect "Curiosity" sensors to a "Play" neuron.

Binding: Bind "Play" to neuron_output_throw_rock.

Configuration: Set Threshold to 70%. Set Cooldown to 5.0 seconds (so it doesn't spam the throw command instantly after picking it up).

4. Step-by-Step Guide
Select Your Neuron: In the main canvas, click on the neuron you want to act as the trigger (e.g., "Anxiety" or "Satisfaction").

Open Output Panel: Click the Outputs tab on the right-hand sidebar of the application.

Add Binding: Click the ➕ Add Binding button. A dialog box will appear.

Select Behavior (Trigger): Click the "Trigger" dropdown. You will see categories like "Movement" or "Action". Select the behavior you want (e.g., "Release defensive ink cloud").

Configure Sensitivity:

Threshold: Set the percentage (0-100) the neuron must reach to fire. Default is often 70%.

Mode: Choose how it fires.

Rising Edge: Fires once when the line is crossed (good for Ink).

While Above: Fires constantly while hot (good for Fleeing).

Cooldown: Set how many seconds must pass before it can fire again (e.g., 1.0s).

Save: Click OK. The binding will appear in the list with a checkmark indicating it is active.

5. The Outcome
When you run this brain in the simulation:

The NeuronOutputMonitor will watch your specific neuron every frame.

As inputs (sensors) drive the activation of your neuron up, nothing happens initially.

The moment the activation value crosses your Threshold (e.g., 70.0), the Binding "fires".

Immediate Result: The specific function associated with that ID (like _handle_ink_cloud) executes immediately.

Visual Result: You will see the squid perform the action (ink appears, or it speeds away) in the game window.