## `S`imulated `T`amagotchi `R`eactions via `I`nferencing and `N`eurogenesis `(STRINg)`

### simulation engine overview:

<img width="760" height="357" alt="image" src="https://github.com/user-attachments/assets/00791470-c5aa-41f1-9058-e042decfce4a" />

A unique, single-layer, fully-connected network architecture that dynamically grows through a process of neurogenesis.

* The network can grow via **[neurogenesis](https://github.com/ViciousSquid/Dosidicus/wiki/Neurogenesis)** and self-train via **[Hebbian learning](https://github.com/ViciousSquid/Dosidicus/wiki/Hebbian-learning)**
* Simulates basic physiological needs, long/short term memories, personality, soothing/defensive mechanisms 
* Experience buffer records and encodes learned experiences
* Updates (main thread ticks) once per 1000ms (**1 FPS**)
* (Questionably) efficient (_[decision_engine](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine) is 15KB_) and **[threaded](https://github.com/ViciousSquid/Dosidicus/wiki/brain_worker.py)**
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