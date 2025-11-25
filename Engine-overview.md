## `S`imulated `T`amagotchi `R`eactions via `I`nferencing and `N`eurogenesis `(STRINg)`

### simulation engine overview:

<img width="577" height="357" alt="image" src="https://github.com/user-attachments/assets/8e9ef8fe-7911-42c0-a21a-ea3f98c23eca" />

#### Concept: ***everything*** is a string (_a sequence of characters_) and if it isn't it can be serialised into a string ;-)

Simulates a single layer perceptron network for **Dosidicus** - a digital pet squid with a neural network that can learn!

>  💽 💽 [Download Dosidicus for Windows](https://github.com/ViciousSquid/Dosidicus/releases/tag/v2.4.5.1)

* The network can grow via **neurogenesis** and self-train via **Hebbian learning**
* Simulates basic physiological needs, long/short term memories, personality, soothing/defensive mechanisms 
* Experience buffer records and encodes experiences into neurons
* Updates (main thread ticks) once per 1000ms (**1 FPS**)
* ***All data*** including learned experiences and full brain state are represented, manipulated and saved as text
* (Questionably) efficient and **threaded** - _get it? ;-)_
* Experimental and constantly a work in progress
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