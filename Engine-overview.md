## `S`imulated `T`amagotchi `R`eactions via `I`nferencing and `N`eurogenesis `(STRINg)`

### simulation engine overview:


Small neural networks ([custom **json** format](https://github.com/ViciousSquid/Dosidicus/tree/2.6.1.2_tattoo/headless#brain-json-format)) with applied inputs, learning, memories and neuron growth 

* **No Tensorflow, No Pytorch**
* Rejects the standard "black box" approach in favour of transparent, biologically inspired learning.
* We **start with 8 neurons** ; the network can grow via **[neurogenesis](https://github.com/ViciousSquid/Dosidicus/wiki/Neurogenesis)** and self-train via **[Hebbian learning](https://github.com/ViciousSquid/Dosidicus/wiki/Hebbian-learning)**
* Automatically detects orphaned nodes and integrates them
* **Pruning** of redundant neurons and weights (toggle on/off)
* [Experience buffer](https://github.com/ViciousSquid/Dosidicus/wiki/Experience-Buffer) records and encodes learned experiences
* (Questionably) efficient (_[decision_engine](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine) is 15KB_) and **[threaded](https://github.com/ViciousSquid/Dosidicus/wiki/brain_worker.py)**
* Complete brain and state saved to **ZIP** for easy sharing/tweaking
* Beta (and completely optional) support for [AI accelerators via ONNX Runtime](https://github.com/ViciousSquid/Dosidicus/wiki/AI-accelerator-support)
* **Plugin system** using Python
* Experimental and a work in progress
* Probably not the best way to do this! 😃

## START HERE: [Data flow Summary](https://github.com/ViciousSquid/Dosidicus/wiki/Data-Flow-Summary)

#### Components:

- [main.py (Simulation loop)](https://github.com/ViciousSquid/Dosidicus/wiki/main.py)
- [Decision Engine](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine)
- [tamagotchi_logic.py](https://github.com/ViciousSquid/Dosidicus/wiki/tamagotchi_logic.py)
- [squid.py](https://github.com/ViciousSquid/Dosidicus/wiki/squid.py)
- [Save file format](https://github.com/ViciousSquid/Dosidicus/wiki/Save-file-format)
- [Personalities](https://github.com/ViciousSquid/Dosidicus/blob/main/Docs/Personalities.md)
- [Plugin system](https://github.com/ViciousSquid/Dosidicus/wiki/Plugin-system)
- [Memory system](https://github.com/ViciousSquid/Dosidicus/blob/main/Docs/Memory%20System.md)
- [config.ini](https://github.com/ViciousSquid/Dosidicus/wiki/config.ini)