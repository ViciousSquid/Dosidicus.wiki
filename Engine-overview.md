## `S`imulated `T`amagotchi `R`eactions via `I`nferencing and `N`eurogenesis `(STRINg)`

### simulation engine overview:


Small neural networks ([custom **json** format](https://github.com/ViciousSquid/Dosidicus/tree/2.6.1.2_tattoo/headless#brain-json-format)) with applied inputs, learning, memories and neuron growth 

* **No Tensorflow, No Pytorch**
* Rejects the standard "black box" approach in favour of transparent, biologically inspired learning.
* We **start with 8 neurons** ; the network can grow via **[neurogenesis](https://github.com/ViciousSquid/Dosidicus/wiki/Neurogenesis)** and self-train via **[Hebbian learning](https://github.com/ViciousSquid/Dosidicus/wiki/Hebbian-learning)**
* Randomly generate neural connections for each squid
* Automatic **pruning** of redundant neurons and weights (can be turned off)
* [Experience buffer](https://github.com/ViciousSquid/Dosidicus/wiki/Experience-Buffer) records and encodes learned experiences
* [decision_engine](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine) uses neural data to weigh decisions
* Beta (and completely optional) support for [AI accelerators via ONNX Runtime](https://github.com/ViciousSquid/Dosidicus/wiki/AI-accelerator-support)
* **Plugin system** create MODs using Python
* _Experimental and a work in progress_
* _Probably not the best way to do this!_ 😃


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