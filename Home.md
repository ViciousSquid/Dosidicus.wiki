# Dosidicus Wiki 

| <img width="145" height="215" alt="Dosidicus Squid" src="https://github.com/user-attachments/assets/ecf3be94-3021-4112-a2e7-5a5631f9257c" /> | <br> ![Version](https://img.shields.io/badge/Version-2.6.1.2-0077be?style=for-the-badge) <br> Here [is changelog](https://github.com/ViciousSquid/Dosidicus/wiki/changelog) <br> Wiki still under construction <br><br> ![Wiki Visitors](https://api.visitorbadge.io/api/VisitorHit?user=ViciousSquid&repo=Dosidicus-Wiki&countColor=%230077be&label=Wiki%20Reads&style=flat) <a href="https://buymeacoffee.com/vicioussquid"><img src="https://img.shields.io/badge/Buy_Me_A_Coffee-FFDD00?style=flat&logo=buy-me-a-coffee&logoColor=black" height="20" alt="Buy Me A Coffee"></a> <br><br> |
| :--- | :--- |

### [Care Guide / Getting Started](https://github.com/ViciousSquid/Dosidicus/wiki/Care-Guide)
STRINg simulation engine:
* [Overview](https://github.com/ViciousSquid/Dosidicus/wiki/Engine-overview)
* [main.py (Simulation loop)](https://github.com/ViciousSquid/Dosidicus/wiki/main.py)
* [Decision Engine](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine)
* [tamagotchi_logic.py](https://github.com/ViciousSquid/Dosidicus/wiki/tamagotchi_logic.py)
* [squid.py](https://github.com/ViciousSquid/Dosidicus/wiki/squid.py)
* [Save file format](https://github.com/ViciousSquid/Dosidicus/wiki/Save-file-format)
* [Personalities](https://github.com/ViciousSquid/Dosidicus/wiki/Personality)
* [Plugin system](https://github.com/ViciousSquid/Dosidicus/wiki/Plugin-system)
* [Memory system](https://github.com/ViciousSquid/Dosidicus/blob/main/Docs/Memory%20System.md) | [memory_manager.py](https://github.com/ViciousSquid/Dosidicus/wiki/memory_manager.py)
* [config.ini](https://github.com/ViciousSquid/Dosidicus/wiki/config.ini)

Brain Tool:
* [Network tab](https://github.com/ViciousSquid/Dosidicus/wiki/Network-Tab)
* [Learning tab](https://github.com/ViciousSquid/Dosidicus/wiki/Learning-Tab)
* [Memory tab](https://github.com/ViciousSquid/Dosidicus/wiki/Memory-tab)
* [Decisions tab](https://github.com/ViciousSquid/Dosidicus/wiki/Decisions-tab)
* [Personality tab](https://github.com/ViciousSquid/Dosidicus/wiki/Personality-tab)

Environment:
* [Decoration Window](https://github.com/ViciousSquid/Dosidicus/wiki/Decoration-window)

------------------------------

Autonomous Behaviour:
* The squid makes autonomous decisions based on current state (hunger, sleepiness, etc.).
* Implements a [vision](https://github.com/ViciousSquid/Dosidicus/wiki/Vision-system) cone for food detection, simulating realistic foraging behaviour.
* [Hebbian learning](https://github.com/ViciousSquid/Dosidicus/wiki/Hebbian-learning) algorithm runs every 30 seconds (configurable)
* [Experiences](https://github.com/ViciousSquid/Dosidicus/wiki/Experience-Buffer) from short-term and long-term [memory](https://github.com/ViciousSquid/Dosidicus/wiki/memory_manager.py) can influence [decision-making](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine)
* Squid can create new neurons in response to his environment ([Neurogenesis](https://github.com/ViciousSquid/Dosidicus/wiki/Neurogenesis))

Needs Management System:
* Tracks various needs like hunger, sleepiness, happiness, and cleanliness.
* Needs change over time and affect the pet's health and behaviour.
* The squid can become sick and die if his needs are neglected.

Personality system
* Seven different [personality types](https://github.com/ViciousSquid/Dosidicus/blob/main/Docs/Personalities.md) which influence behaviour
