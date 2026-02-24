"What if a Tamagotchi had a neural network and could learn stuff?"
— [Gigazine](https://gigazine.net/gsc_news/en/20250505-dosidicus-electronicae/) , [Hackaday](https://hackaday.com/2025/04/26/digital-squids-behavior-shaped-by-neural-network/)
# Dosidicus electronicus Wiki
Digital pet squid with a dynamic neural network.

<p align="left">
  ![Wiki Visitors](https://api.visitorbadge.io/api/VisitorHit?user=ViciousSquid&repo=Dosidicus-Wiki&countColor=%230077be&label=Wiki%20Reads&style=flat)
  <img src="https://img.shields.io/badge/License-GPL_v2-blue.svg?style=flat" height="20" alt="GPL-2.0">
  <img src="https://img.shields.io/badge/Languages-7-228B22?style=flat&logo=google-translate&logoColor=white&labelColor=333333" height="20" alt="Translations">
    <a href="https://buymeacoffee.com/vicioussquid"><img src="https://img.shields.io/badge/Buy_Me_A_Coffee-FFDD00?style=flat&logo=buy-me-a-coffee&logoColor=black" height="20" alt="Buy Me A Coffee"></a>
</p>

[Design your own squid brain](https://github.com/ViciousSquid/Dosidicus/wiki/Brain-Designer) with GUI tools and watch it evolve and learn!

_Created by ViciousSquid_ | Powered by `STRINg` | [Changelog](https://github.com/ViciousSquid/Dosidicus/wiki/changelog) | [Download latest version](https://github.com/ViciousSquid/Dosidicus/releases)



-------------------------

## [Care Guide / Getting Started](https://github.com/ViciousSquid/Dosidicus/wiki/Care-Guide)

 ### `STRINg` simulation engine:



- [Overview](https://github.com/ViciousSquid/Dosidicus/wiki/Engine-overview)
- [**Decision Engine**](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine)
- [Data Flow Summary](https://github.com/ViciousSquid/Dosidicus/wiki/Data-Flow-Summary)
- [brain_worker.py](https://github.com/ViciousSquid/Dosidicus/wiki/brain_worker.py)
- [tamagotchi_logic.py](https://github.com/ViciousSquid/Dosidicus/wiki/tamagotchi_logic.py)
- [squid.py](https://github.com/ViciousSquid/Dosidicus/wiki/squid.py)
- [Save file format](https://github.com/ViciousSquid/Dosidicus/wiki/Save-file-format)
- [Personalities](https://github.com/ViciousSquid/Dosidicus/wiki/Personality)
- [Plugin system](https://github.com/ViciousSquid/Dosidicus/wiki/Plugin-system)
- [Memory system](https://github.com/ViciousSquid/Dosidicus/blob/main/Docs/Memory%20System.md) | [memory_manager.py](https://github.com/ViciousSquid/Dosidicus/wiki/memory_manager.py)
- [config.ini](https://github.com/ViciousSquid/Dosidicus/wiki/config.ini)


 ### Brain Tool:
- [Network tab](https://github.com/ViciousSquid/Dosidicus/wiki/Network-Tab)
- [Learning tab](https://github.com/ViciousSquid/Dosidicus/wiki/Learning-Tab)
- [Memory tab](https://github.com/ViciousSquid/Dosidicus/wiki/Memory-tab)
- [Decisions tab](https://github.com/ViciousSquid/Dosidicus/wiki/Decisions-tab)
- [Personality tab](https://github.com/ViciousSquid/Dosidicus/wiki/Personality-tab)



### Other things: 
- [Decoration Window](https://github.com/ViciousSquid/Dosidicus/wiki/Decoration-window)
- [Neuron Laboratory](https://github.com/ViciousSquid/Dosidicus/wiki/Neuron-Laboratory)

------------------------------------
#

#### Autonomous Behaviour:
* The squid [makes autonomous decisions based on current state](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine) (hunger, sleepiness, etc.).
* Implements a [vision](https://github.com/ViciousSquid/Dosidicus/wiki/Vision-system) cone for food detection, simulating realistic foraging behavior.
* [Hebbian learning](https://github.com/ViciousSquid/Dosidicus/wiki/Hebbian-learning) algorithm runs every 30 seconds (configurable)
* [Experiences](https://github.com/ViciousSquid/Dosidicus/wiki/Experience-Buffer) from short-term and long-term [memory](https://github.com/ViciousSquid/Dosidicus/wiki/memory_manager.py) can influence [decision-making](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine)
* Squid can create new neurons in response to his environment ([Neurogenesis](https://github.com/ViciousSquid/Dosidicus/wiki/Neurogenesis))

#### Needs Management System:
* Tracks various needs like hunger, sleepiness, happiness, and cleanliness.
* Needs change over time and affect the pet's health and behaviour.
* The squid can become sick and die if his needs are neglected.
#### Personality system
* Seven different [personality types](https://github.com/ViciousSquid/Dosidicus/blob/main/Docs/Personalities.md) which influence behaviour

