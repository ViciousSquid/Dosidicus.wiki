## `S`imulated `T`amagotchi `R`eactions via `I`nferencing and `N`eurogenesis `(STRINg)`

### simulation engine overview:

**brains**: small neural networks ([custom **json** format](https://github.com/ViciousSquid/Dosidicus/tree/2.6.1.2_tattoo/headless#brain-json-format)) with **applied inputs**, **learning**, **memories** and **neuron growth**.  

* Default networks are random single layers with **8 core neurons**

### * **No Tensorflow, No Pytorch**
* Rejects the standard "black box" approach in favour of transparent, biologically inspired learning.
* [decision engine](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine) is **entirely neural network driven**

---------------------


1. From **8 core neurons**, randomly generate weights for each unique brain
2. Network grows via **[neurogenesis](https://github.com/ViciousSquid/Dosidicus/wiki/Neurogenesis)** and self-trains via **[Hebbian learning](https://github.com/ViciousSquid/Dosidicus/wiki/Hebbian-learning)**

3. Automatic **pruning** of redundant neurons and weights (can be turned off)
4. [Experience buffer](https://github.com/ViciousSquid/Dosidicus/wiki/Experience-Buffer) records and encodes learned experiences
5. [decision_engine](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine) uses neural data to make decisions


------------------

* Beta (and optional) support for [AI accelerators via ONNX Runtime](https://github.com/ViciousSquid/Dosidicus/wiki/AI-accelerator-support)
* **Plugin system** create MODs using Python - 50 achievements included
* _Experimental and a work in progress_
* _Probably not the best way to do this!_ 😃

---------------------------------

### Architecture Diagram

                               ┌───────────────────────┐
                               │       main.py         │
                               │  Application Entry    │
                               └────────────┬──────────┘
                                            │
                                            ▼
                      ┌─────────────────────────────────────┐
                      │           Engine Core / Loop        │
                      │                                     │
                      │  • Game update tick (frame loop)    │
                      │  • Calls Decision Engine            │
                      │  • Processes actions & state changes│
                      └──────────────────────┬──────────────┘
                                                │
       ┌────────────────────────────────────────┼────────────────────────────────────────┐
       │                                        │                                        │
       ▼                                        ▼                                        ▼
    ┌────────────┐                     ┌──────────────────┐                     ┌───────────────────┐
    │  Squid     │                     │ Decision Engine  │                     │ Needs & Stats     │
    │  Agent     │                     │ (AI Behaviour)   │                     │ Management        │
    │ (State)    │                     │                  │                     │                   │
    │ • Stats    │                     │ • Gathers state  │                     │ • Hunger          │
    │ • Memory   │                     │ • Computes urges │                     │ • Happiness       │
    │ • Traits   │                     │ • Neural mods    │                     │ • Cleanliness     │
    └─────┬──────┘                     └────────────┬─────┘                     └───────────┬───-───┘
          │                                        │                                        │
          ▼                                        ▼                                        ▼
    ┌──────────────┐                    ┌──────────────────────┐               ┌─────────────────────────┐
    │ Neural Brain │                    │ Learning Algorithms  │               │ Environment / Sensory   │
    │ (Network)    │                    │                      │               │ Inputs (Vision Cone)    │
    │ • Neurons    │                    │ • Hebbian learning   │               │ • Food detected         │
    │ • Weights    │                    │ • Weight updates     │               │ • Objects nearby        │
    └──────────────┘                    └────────────┬─────────┘               └─-───────────────────────┘
                                                │
                                                ▼
                                      ┌─────────────────────────┐
                                      │ Memory System           │
                                      │ (Short & Long Term)     │
                                      └─────────────────────────┘

------------------------------------------------------------------------



## Read Next: [Data flow Summary](https://github.com/ViciousSquid/Dosidicus/wiki/Data-Flow-Summary) overview

#### Further engine studies:

- [Decision Engine](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine)
- [Brain Widget](https://github.com/ViciousSquid/Dosidicus/wiki/brain_widget.py)