## `S`imulated `T`amagotchi `R`eactions via `I`nferencing and `N`eurogenesis `(STRINg)`

### simulation engine overview:

<img width="760" height="357" alt="image" src="https://github.com/user-attachments/assets/81710633-c4c0-447a-8797-4dac00f08216" />



**A single layer perceptron network simulator** for **Dosidicus** - a digital pet squid with a neural network that can learn

>  💽 💽 [Download Dosidicus 2.4.5.1 for Windows](https://github.com/ViciousSquid/Dosidicus/releases/tag/v2.4.5.1)

* The network can grow via **neurogenesis** and self-train via **Hebbian learning**
* Simulates basic physiological needs, long/short term memories, personality, soothing/defensive mechanisms 
* Experience buffer records and encodes learned experiences into neurons
* Updates (main thread ticks) once per 1000ms (**1 FPS**)
* (Questionably) efficient (_decision_engine is 15KB_) and **threaded** - _get it? ;-)_
* Experimental and a constant work in progress
* Probably not the best way to do this! 😃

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