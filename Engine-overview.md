## `S`imulated `T`amagotchi `R`eactions via `I`nferencing and `N`eurogenesis `(STRINg)`

### simulation engine overview:


Small neural networks ([custom **json** format](https://github.com/ViciousSquid/Dosidicus/tree/2.6.1.2_tattoo/headless#brain-json-format)) with applied inputs, learning, memories and neuron growth 

* Default networks are a single layer perceptron with **8 core neurons** (no hidden layers)
* rudimentary hidden layers can be created via the editor and appear to work ## _testing still in progress_

* **No Tensorflow, No Pytorch**
* Rejects the standard "black box" approach in favour of transparent, biologically inspired learning.
* [decision engine](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine) is **entirely neural network driven**

---------------------


1. From **8 core neurons**, randomly generate weights for each unique brain
2. Network grows via **[neurogenesis](https://github.com/ViciousSquid/Dosidicus/wiki/Neurogenesis)** and self-trains via **[Hebbian learning](https://github.com/ViciousSquid/Dosidicus/wiki/Hebbian-learning)**

3. Automatic **pruning** of redundant neurons and weights (can be turned off)
4. [Experience buffer](https://github.com/ViciousSquid/Dosidicus/wiki/Experience-Buffer) records and encodes learned experiences
5. [decision_engine](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine) uses neural data to weigh decisions


------------------

* Beta (and completely optional) support for [AI accelerators via ONNX Runtime](https://github.com/ViciousSquid/Dosidicus/wiki/AI-accelerator-support)
* **Plugin system** create MODs using Python
* _Experimental and a work in progress_
* _Probably not the best way to do this!_ 😃

---------------------------------

Everything's as modular as I could make it and in the [`/src`](https://github.com/ViciousSquid/Dosidicus/tree/2.6.1.2_LatestVersion/src) folder.


## Start here: [Data flow Summary](https://github.com/ViciousSquid/Dosidicus/wiki/Data-Flow-Summary) | [Main loop](https://github.com/ViciousSquid/Dosidicus/wiki/main.py)

#### Components:

- [Decision Engine](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine)
- [Brain Widget](https://github.com/ViciousSquid/Dosidicus/wiki/brain_widget.py)