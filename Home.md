| <img width="145" height="215" alt="Dosidicus Squid" src="https://github.com/user-attachments/assets/ecf3be94-3021-4112-a2e7-5a5631f9257c" /> | <br> ![Version](https://img.shields.io/badge/Version-2.6.1.2-0077be?style=for-the-badge) <br> Here [is changelog](https://github.com/ViciousSquid/Dosidicus/wiki/changelog) <br> Wiki still under construction <br><br>  <a href="https://buymeacoffee.com/vicioussquid"><img src="https://img.shields.io/badge/Buy_Me_A_Coffee-FFDD00?style=flat&logo=buy-me-a-coffee&logoColor=black" height="20" alt="Buy Me A Coffee"></a> <br><br> |
| :--- | :--- |

## 🚀 Getting Started
New to Dosidicus? Start here to understand how to interact with your squid.
* **[Care Guide / Getting Started](https://github.com/ViciousSquid/Dosidicus/wiki/Care-Guide)**
* **[Personalities](https://github.com/ViciousSquid/Dosidicus/wiki/Personality)** — How different squid types behave.
* **[Decoration Window](https://github.com/ViciousSquid/Dosidicus/wiki/Decoration-window)** — Managing the squid's environment.

---

## 🧠 The STRINg Simulation Engine
The core logic that powers the autonomous life-form.

### 🧬 Biological Autonomy
* **[Vision System](https://github.com/ViciousSquid/Dosidicus/wiki/Vision-system)** — Realistic foraging and food detection.
* **[Hebbian Learning](https://github.com/ViciousSquid/Dosidicus/wiki/Hebbian-learning)** — The algorithm behind 30-second learning cycles.
* **[Neurogenesis](https://github.com/ViciousSquid/Dosidicus/wiki/Neurogenesis)** — How the squid creates new neurons based on environment.
* **[Decision Engine](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine)** — Making choices based on hunger, sleep, and memory.

### 💾 Architecture & Logic
* **[Engine Overview](https://github.com/ViciousSquid/Dosidicus/wiki/Engine-overview)** — High-level system architecture.
* **[main.py](https://github.com/ViciousSquid/Dosidicus/wiki/main.py)** — The main simulation loop.
* **[tamagotchi_logic.py](https://github.com/ViciousSquid/Dosidicus/wiki/tamagotchi_logic.py)** — Core needs and health management.
* **[squid.py](https://github.com/ViciousSquid/Dosidicus/wiki/squid.py)** — The physical squid class.
* **[Memory System](https://github.com/ViciousSquid/Dosidicus/blob/main/Docs/Memory%20System.md)** & **[memory_manager.py](https://github.com/ViciousSquid/Dosidicus/wiki/memory_manager.py)** — Managing experiences.

---

## 🛠️ Tools & Configuration
Fine-tune the simulation and monitor the squid's neural activity.

### [The Brain Tool](https://github.com/ViciousSquid/Dosidicus/wiki/Network-Tab)
* **[Network Tab](https://github.com/ViciousSquid/Dosidicus/wiki/Network-Tab)** | **[Learning Tab](https://github.com/ViciousSquid/Dosidicus/wiki/Learning-Tab)**
* **[Memory Tab](https://github.com/ViciousSquid/Dosidicus/wiki/Memory-tab)** | **[Decisions Tab](https://github.com/ViciousSquid/Dosidicus/wiki/Decisions-tab)**
* **[Personality Tab](https://github.com/ViciousSquid/Dosidicus/wiki/Personality-tab)**

### System Settings
* **[config.ini](https://github.com/ViciousSquid/Dosidicus/wiki/config.ini)** — Adjusting simulation parameters.
* **[Save File Format](https://github.com/ViciousSquid/Dosidicus/wiki/Save-file-format)** — Structure of persisted data.
* **[Plugin System](https://github.com/ViciousSquid/Dosidicus/wiki/Plugin-system)** — Extending the engine's capabilities.

---

## 🌊 Behavioural Features
> Dosidicus is an autonomous agent that evolves based on its surroundings.

* **Need Tracking:** Real-time monitoring of hunger, sleepiness, happiness, and cleanliness.
* **Morbidity:** Neglect can lead to sickness and permanent death.
* **Experience Buffers:** Short-term and long-term [memory](https://github.com/ViciousSquid/Dosidicus/wiki/memory_manager.py) directly influence current decision-making.
* **Personality Matrix:** Seven distinct [personality types](https://github.com/ViciousSquid/Dosidicus/blob/main/Docs/Personalities.md) that dictate behavioral bias.