_"What if a Tamagotchi had a neural network and could learn stuff?"_  
— [Gigazine](https://gigazine.net/gsc_news/en/20250505-dosidicus-electronicae/)

<p align="left">
  <img src="https://img.shields.io/badge/AI-Neural_Network-9C27B0?style=flat&logo=mindmeister&logoColor=white" height="20" alt="AI">
  <img src="https://img.shields.io/badge/License-GPL_v2-blue.svg?style=flat" height="20" alt="GPL-2.0">
  <img src="https://img.shields.io/badge/Translations-7-228B22?style=flat&logo=google-translate&logoColor=white&labelColor=333333" height="20" alt="Translations">
  <a href="https://buymeacoffee.com/vicioussquid"><img src="https://img.shields.io/badge/Buy_Me_A_Coffee-FFDD00?style=flat&logo=buy-me-a-coffee&logoColor=black" height="20" alt="Buy Me A Coffee"></a>
</p>

🦑 *A transparent cognitive sandbox disguised as a digital pet squid with a neural network you can **see thinking**.*

- Ongoing synaptic plasticity driven by lived neural activity.
- Behaviour emerging from a visible, inspectable neural network.
- New actions discovered through experience and their consequences.
- New neurons grown when the existing network cannot adequately represent something it has learned.
- A persistent record of each squid's life and neural development.

<img src="https://raw.githubusercontent.com/ViciousSquid/Dosidicus/3.1.0.0/images/SQUID.gif" width="200">

### Scientific name: *Dosidicus electronicus*

A digital cephalopod exhibiting emergent behaviour through artificial neural plasticity.

### 📚 60 wiki pages documenting its anatomy, behaviour and neural architecture

---

## [Manifesto](https://github.com/ViciousSquid/Dosidicus/wiki/Cognitive-Sandbox-Manifesto-%7C-Artificial-Life-and-Transparent-Neural-Systems) | [Changelog](https://github.com/ViciousSquid/Dosidicus/wiki/changelog)

---

# Getting Started

New to Dosidicus? Start here to understand how to interact with your squid and how its life develops.

- **[Raising a Neural Network as a Pet](https://github.com/ViciousSquid/Dosidicus/wiki/Raising-a-Neural-Network-as-a-Pet)**
- **[Care Guide / Getting Started](https://github.com/ViciousSquid/Dosidicus/wiki/Care-Guide)** — looking after your squid and keeping it alive.
- **[Personalities](https://github.com/ViciousSquid/Dosidicus/wiki/Personality)** — how different squid types behave.
- **[Decoration Window](https://github.com/ViciousSquid/Dosidicus/wiki/Decoration-window)** — managing the squid's environment.
- **[Brain Designer](https://github.com/ViciousSquid/Dosidicus/wiki/Brain-Designer)** — wire your own squid brain, add or erase entire behaviours.

---

### Biological Autonomy

The squid's behaviour develops through its own neural activity, perception and experience.

#### Perception and Learning

- **[Vision System](https://github.com/ViciousSquid/Dosidicus/wiki/Vision-system)** — visual perception, food detection and environmental awareness.
- **[Hebbian Learning](https://github.com/ViciousSquid/Dosidicus/wiki/Hebbian-learning)** — how co-activation changes synaptic connections.
- **[Spike-Timing-Dependent Plasticity (STDP)](https://github.com/ViciousSquid/Dosidicus/wiki/Spike%E2%80%90Timing%E2%80%90Dependent-Plasticity-(STDP))** — how the relative timing of neural activity influences synaptic change.
- **[Causal Learning](https://github.com/ViciousSquid/Dosidicus/wiki/Causal-Learning)** — the squid learns what its own actions cause.
- **[Action Discovery](https://github.com/ViciousSquid/Dosidicus/wiki/Action-Discovery)** — how the squid discovers useful actions by learning from their observed outcomes.
- **[Experience Buffer](https://github.com/ViciousSquid/Dosidicus/wiki/Experience-Buffer)** — how recent experience is retained as evidence for learning.
- **[Neurogenesis](https://github.com/ViciousSquid/Dosidicus/wiki/Neurogenesis)** — how the squid can create new neurons when its existing network cannot adequately represent something it has learned.
- **[Decision Engine](https://github.com/ViciousSquid/Dosidicus/wiki/Decision-Engine)** — selecting behaviours using neural activity and the squid's current state.
- **[How Dosidicus Differs from Other Systems](https://github.com/ViciousSquid/Dosidicus/wiki/How-Dosidicus-differs-from-other-systems)** — the design principles behind its approach to artificial life and learning.

---

### `STRINg Engine` Architecture & Logic

**STRINg — Simulated Tamagotchi Reactions via Inferencing and Neurogenesis**

The simulation engine coordinates the squid, its environment, physiological needs, neural activity, learning systems and persistent life history.

#### Architecture

- **[Engine Overview](https://github.com/ViciousSquid/Dosidicus/wiki/Engine-overview)** — high-level system architecture.
- **[Neural Network: Technical Overview](https://github.com/ViciousSquid/Dosidicus/wiki/Neural-Network:-Technical-Overview)** — the underlying neural-network model.
- **[Data Flow Summary](https://github.com/ViciousSquid/Dosidicus/wiki/Data-Flow-Summary)** — how information moves through the simulation.
- **[Portable Brain Architecture](https://github.com/ViciousSquid/Dosidicus/wiki/Portable-Brain-Architecture)** — the shared cognitive architecture and separation between brain logic and presentation.

#### Core Simulation Components

- **[main.py](https://github.com/ViciousSquid/Dosidicus/wiki/main.py)** — application entry point, setup and shutdown.
- **[tamagotchi_logic.py](https://github.com/ViciousSquid/Dosidicus/wiki/tamagotchi_logic.py)** — simulation coordination, world updates, needs and save/load orchestration.
- **[squid.py](https://github.com/ViciousSquid/Dosidicus/wiki/squid.py)** — the individual squid and its body-facing behaviour.
- **[brain_tool.py](https://github.com/ViciousSquid/Dosidicus/wiki/brain_tool.py)** — the desktop brain tool.
- **[brain_widget.py](https://github.com/ViciousSquid/Dosidicus/wiki/brain_widget.py)** — live neural-network state and cognitive subsystem coordination.
- **[brain_worker.py](https://github.com/ViciousSquid/Dosidicus/wiki/brain_worker.py)** — worker lifecycle and compatibility.
- **[vision_worker.py](https://github.com/ViciousSquid/Dosidicus/wiki/vision_worker.py)** — visual perception processing.
- **[neurogenesis_show.py](https://github.com/ViciousSquid/Dosidicus/wiki/neurogenesis_show.py)** — visualisation of neural development.
- **[UUID](https://github.com/ViciousSquid/Dosidicus/wiki/uuid)** — squid identity and save association.

For the underlying memory concepts, see the [Memory System documentation](https://github.com/ViciousSquid/Dosidicus/blob/3.5.0/Docs/Memory%20System.md).

---

## Tools & Configuration

Fine-tune the simulation and monitor the squid's neural activity.

### [The Brain Tool](https://github.com/ViciousSquid/Dosidicus/wiki/Network-Tab)

- **[Network Tab](https://github.com/ViciousSquid/Dosidicus/wiki/Network-Tab)** | **[Learning Tab](https://github.com/ViciousSquid/Dosidicus/wiki/Learning-Tab)**
- **[Memory Tab](https://github.com/ViciousSquid/Dosidicus/wiki/Memory-tab)** | **[Decisions Tab](https://github.com/ViciousSquid/Dosidicus/wiki/Decisions-tab)**
- **[Knowledge Tab](https://github.com/ViciousSquid/Dosidicus/wiki/Knowledge-Tab)** | **[Personality Tab](https://github.com/ViciousSquid/Dosidicus/wiki/Personality-tab)**

### System Settings

- **[config.ini](https://github.com/ViciousSquid/Dosidicus/wiki/config.ini)** — adjusting simulation parameters.
- **[Save File Format](https://github.com/ViciousSquid/Dosidicus/wiki/Save-file-format)** — structure of persisted squid data.
- **[Life Timeline and Laboratory](https://github.com/ViciousSquid/Dosidicus/wiki/Life-Timeline)** — chronological history of a squid's life, neural development, structural changes and inheritance.
- **[Plugin System](https://github.com/ViciousSquid/Dosidicus/wiki/Plugin-system)** — extending the engine's capabilities.

---

## Multiplayer — Optional Social Life

Multiplayer allows squid in separate tanks to encounter one another through peer-to-peer networking.

It introduces social perception, encounter-driven learning, visits, fights and optional reproduction. These encounters can leave lasting changes in a squid's behaviour and life history.

**Multiplayer is optional. An offline squid can live a complete life.** It can hatch, learn, develop new behaviours and grow up without connecting to another tank. Enabling Multiplayer makes encounters possible; it does not command a squid to leave home. Its own neural activity determines whether it ventures out.

- **[Multiplayer](https://github.com/ViciousSquid/Dosidicus/wiki/Multiplayer)** — the complete guide to online and offline life, networking, visits, social learning, fights and reproduction.

### Multiplayer plugin documentation

For the implementation details in Dosidicus 3.5.0, see the source repository:

- [Multiplayer plugin README](https://github.com/ViciousSquid/Dosidicus/blob/3.5.0/plugins/multiplayer/README)
- [Documentation index](https://github.com/ViciousSquid/Dosidicus/blob/3.5.0/plugins/multiplayer/docs/README.md)
- [Life-cycle guide](https://github.com/ViciousSquid/Dosidicus/blob/3.5.0/plugins/multiplayer/docs/life-cycle.md)
- [Network protocol](https://github.com/ViciousSquid/Dosidicus/blob/3.5.0/plugins/multiplayer/docs/protocol.md)
- [Reproduction](https://github.com/ViciousSquid/Dosidicus/blob/3.5.0/plugins/multiplayer/docs/reproduction.md)
- [Social learning](https://github.com/ViciousSquid/Dosidicus/blob/3.5.0/plugins/multiplayer/docs/social-learning.md)
- [Social network](https://github.com/ViciousSquid/Dosidicus/blob/3.5.0/plugins/multiplayer/docs/social-network.md)
- [Fights](https://github.com/ViciousSquid/Dosidicus/blob/3.5.0/plugins/multiplayer/docs/fights.md)
- [Rocks and interactions](https://github.com/ViciousSquid/Dosidicus/blob/3.5.0/plugins/multiplayer/docs/rocks.md)
- [Reading the mind](https://github.com/ViciousSquid/Dosidicus/blob/3.5.0/plugins/multiplayer/docs/reading-the-mind.md)

---

### External links (Research and inspiration for this project)

- https://medium.com/@reutdayan1/hebbian-learning-biologically-plausible-alternative-to-backpropagation-6ee0a24deb00
- https://informatics.ed.ac.uk/sites/default/files/2024-03/Qiuye%20Zhang%20Lovelace%20Colloquium%20Poster.pdf
- https://en.wikipedia.org/wiki/Hebbian_theory
- https://www.youtube.com/watch?v=TvTQQO5yTa4
- https://pmc.ncbi.nlm.nih.gov/articles/PMC7781593/

---

🦑 *A digital squid whose brain grows, learns and rewires itself through experience.*