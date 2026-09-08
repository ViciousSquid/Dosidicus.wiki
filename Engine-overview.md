## `S`imulated `T`amagotchi `R`eactions via `I`nferencing and `N`eurogenesis `(STRINg)`

```
                    WORLD
                      │
                      ▼
             BrainNeuronHooks
                      │
                      ▼
               SENSOR STATE
                      │
          ┌───────────┴───────────┐
          ▼                       ▼
   PROPAGATION              CORE DRIVES
          │                       │
          └───────────┬───────────┘
                      ▼
              PLASTICITY ENGINE
              ┌───────┼────────┐
              │       │        │
           Hebbian   STDP   Eligibility
              │       │        │
              └───────┴────────┘
                      │
                      ▼
              CAUSAL LEARNING
                      │
                      ▼
             OUTCOME / REWARD
                      │
                      ▼
                PROVENANCE
                      │
        ┌─────────────┼──────────────┐
        ▼             ▼              ▼
   Learning       Knowledge       Laboratory
```


- Neurons are **dynamically [created](https://github.com/ViciousSquid/Dosidicus/wiki/Neurogenesis) and removed** based on experience patterns - this allows the network to dynamically reshape itself over time.

- Neurons are labelled by function such as `novelty`, `stress`, and `reward` <br> **neural growth reflects the type of experience that produced them.**

### simulation engine overview:

A "Bottom-Up" sensory system where raw environmental data is distilled into neural inputs, which are then filtered through the squid's [Decision engine](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine) and [personality](https://github.com/ViciousSquid/Dosidicus/wiki/Personality) to produce behaviour.

Built from scratch using NumPy.

- No TensorFlow.
- No PyTorch.

### Core properties:
* Explicit neuron-level simulation
* Hebbian plasticity
* Structural growth (neurogenesis)
* Dual memory system (short-term and long-term)
* Headless training capability
* Plugin extensibility
* Optimised for interpretability not scale.

Treats neural networks not as static architectures, but as evolving structures.

---------------------


- Network grows via **[neurogenesis](https://github.com/ViciousSquid/Dosidicus/wiki/Neurogenesis)** and self-trains via **[Hebbian learning](https://github.com/ViciousSquid/Dosidicus/wiki/Hebbian-learning)**

- Built-in support for **Spike‐Timing‐Dependent Plasticity** ([STDP](https://github.com/ViciousSquid/Dosidicus/wiki/Spike%E2%80%90Timing%E2%80%90Dependent-Plasticity-(STDP)))
- Automatic **pruning** of redundant neurons and weights (can be turned off)
- [Experience buffer](https://github.com/ViciousSquid/Dosidicus/wiki/Experience-Buffer) records and encodes learned experiences
- [decision_engine](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine) uses neural data to make decisions


------------------

* Beta (and optional) support for [AI accelerators via ONNX Runtime](https://github.com/ViciousSquid/Dosidicus/wiki/AI-accelerator-support)
* _Experimental and a work in progress_
* _Probably not the best way to do this!_ 😃

---------------------------------




## Read Next: [Data flow Summary](https://github.com/ViciousSquid/Dosidicus/wiki/Data-Flow-Summary) overview

#### Further STRINg engine studies:

- [Neural Network: Technical Overview](https://github.com/ViciousSquid/Dosidicus/wiki/Neural-Network:-Technical-Overview)
- [Brain Format (json)](https://github.com/ViciousSquid/Dosidicus/wiki/Brain-Format)
- [How Dosidicus differs from other systems](https://github.com/ViciousSquid/Dosidicus/wiki/How-Dosidicus-differs-from-other-systems)
- [Decision Engine](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine)
- [Brain Widget](https://github.com/ViciousSquid/Dosidicus/wiki/brain_widget.py)

----------------------

