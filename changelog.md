### version 3.0.0 (Milestone 5) *LATEST RELEASE*

* **Learning and plasticity:**
   * **Hebbian learning is now continuous-window based**: neural activity is accumulated every simulation tick rather than learned from periodic snapshots.
   * **Correlation-based learning** now measures how neurons vary together over the learning window, allowing both positive and negative associations to emerge.
   * **Sensory neurons can now act as learning sources**, allowing experiences originating in the world to form persistent neural associations.
   * **Learned synaptic changes now feed through neural propagation and modulation into the squid's internal state and behaviour.**
   * **STDP is now integrated into the core plasticity system**, including directed potentiation and depression based on spike timing.
   * Added **tests** covering positive/negative associations, sensory learning, STDP, consolidation, and the effect of different experiences on the resulting network.
   * Removed the previous **parallel plugin implementations of core learning algorithms**, leaving the core engine as the authoritative implementation.

* **Causal learning and temporal credit assignment:**
   * Added **action → consequence learning**, allowing the squid to associate its own actions with their subsequent outcomes.
   * Added **delayed-outcome credit assignment**, so consequences arriving after an action can still modify the neural structures responsible for producing it.
   * Added an **Action/Outcome Ledger** that records actions, outcomes, evidence and causal relationships.
   * Causal learning now distinguishes genuine consequences from background changes rather than treating every simultaneous change as an association.

* **Sleep and memory consolidation:**
   * Added **sleep-time neural consolidation**, allowing waking experiences to be replayed and strengthened into more durable associations.
   * Strong experiences can be preferentially consolidated rather than treating all neural activity equally.
   * Consolidation is integrated with the same underlying plasticity/provenance system rather than maintaining a separate learning implementation.

* **Capability-driven neurogenesis:**
   * Neurogenesis is now driven by **capability deficits and unmet functional requirements**, rather than relying solely on simple stress/novelty triggers.
   * Added capability monitoring to determine what the squid's existing brain is unable to accomplish.
   * New neural structure can therefore be grown in response to a **persistent functional deficit**.
   * Newly generated neurons receive appropriate learning/plasticity treatment as they become part of the network.

* **Neural provenance and transparency:**
   * Added a **neural provenance system** that records why neural changes occurred and the experience/evidence responsible for them.
   * Plasticity, STDP, causal learning, consolidation, neurogenesis and the Brain Designer can now contribute to the same provenance record.
   * Provenance is **saved with the squid**, allowing learned structure to remain explainable across sessions.
   * The brain's inspection tools can read the organism's recorded history rather than reconstructing an approximation from current weights.

* **Brain inspection and knowledge tools:**
   * Added the **Knowledge** view for inspecting what the squid has learned and why.
   * Learning and neuron inspection tools now expose the recorded evidence behind neural changes.
   * Improved transparency of neural activity, learned connections, causal relationships and structural changes.

* **Multiplayer and social learning:**
   * Added **consent-based multiplayer visits**, allowing squid to enter other tanks while respecting host admission policy, capacity and identity.
   * Added **persistent squid identity**, allowing encounters to be associated with the same individual across separate visits rather than treating every visitor as an anonymous conspecific.
   * Added **remote-mind encounters**, allowing a squid's real STRINg brain to remain active while its body is represented in another tank.
   * Multiplayer communication now exchanges **observable actions, perceptions and consequences** rather than exposing or synchronising a squid's private neural state.
   * Added **social perception channels** for conspecific presence, proximity, relative direction, approach/recession, familiarity, recalled positive/negative encounters and active contests.
   * Social perception is registered through the normal sensor system, allowing multiplayer experiences to enter the neural architecture as **ordinary sensory evidence** rather than special-case cognitive state.
   * Added **Encounter Sessions** that record the actual interaction between individuals, including actions, observed peer actions, drive changes, outcomes, item interactions, proximity and whether the encounter is a first meeting.
   * Encounter outcomes are derived from **measured changes in the squid's own internal drives**, rather than predefined move-pair outcome tables.
   * Multiplayer encounters can now become **persistent, individual-specific memories**, allowing a squid to respond differently to a familiar individual based on what previously happened with that individual.
   * Added **social consequence attribution**, ensuring that gains, losses and contest outcomes are attributed to the actor that actually caused them rather than incorrectly assigning a visitor's actions to the resident squid.
   * Multiplayer experiences now feed into the existing **plasticity, causal learning, memory and provenance systems**, closing the loop between social experience and lasting neural change.
   * Added **visitor lifecycle handling** for entry, encounter tracking, departure, ejection and network disconnection, ensuring incomplete encounters are closed rather than left as orphaned state.
   * Added **expiring action intents** so stale network commands cannot remain active indefinitely after communication failure.
   * Added **automatic recovery from network loss**, including returning visiting squid to its home environment when the host disappears.
   * Added **network discovery watchdog and validation**, improving recovery when multicast discovery fails and preventing malformed network messages from corrupting multiplayer state.
   * Added **secure remote asset resolution**, including path-traversal and symlink-escape protection when handling network-supplied asset names.
   * Added multiplayer **privacy protections**, preventing private neural/cognitive state from being exposed through network messages.
   * Added multiplayer diagnostics including **visitor notifications, encounter indicators, network health monitoring and traffic counters**.
   * Added comprehensive tests covering **discovery, consent, identity, remote encounters, perception, actions, consequences, contests, social memory, learning, privacy and malformed network input**.
   * The multiplayer system remains **optional and disabled by default**.

* **Core architecture:**
   * Consolidated neural learning into the core STRINg engine, removing competing plugin implementations of mechanisms that must operate on the same live neural state.
   * Plasticity, causal learning, consolidation, neurogenesis, provenance and **social/conspecific experience** now operate as interconnected parts of the organism rather than isolated parallel systems.
   * Added broader **organism-level tests** covering perception, propagation, action/consequence learning, social encounters, plasticity, neurogenesis, persistence, behaviour and provenance.

### Learning loop

```text
                         EXPERIENCE
                             ↓
                  ┌──────────┴──────────┐
                  ↓                     ↓
             WORLD / BODY         OTHER SQUIDS
                  ↓                     ↓
             Sensory input       Social perception
                  │                     │
                  └──────────┬──────────┘
                             ↓
                       Neural activity
                             ↓
                  ┌──────────┴──────────┐
                  ↓                     ↓
             Plasticity          Causal learning
           Hebbian / STDP        Action → outcome
                  ↓                     ↓
                  └──────────┬──────────┘
                             ↓
                      Changed synapses
                             ↓
                    Neural propagation
                             ↓
                  Internal state / action
                             ↓
                       New experience
                             ↓
                  ┌─────────────────────┐
                  │ Sleep / replay      │
                  │ consolidation       │
                  └──────────┬──────────┘
                             ↓
                      Durable learning


       MULTIPLAYER ENCOUNTER

       Individual A                         Individual B
            │                                    │
       STRINg brain                         STRINg brain
            │                                    │
            ├──── action_intent ────────────────►│
            │                                    │
            │◄──── perception_frame ────────────┤
            │                                    │
            │◄──── consequence ─────────────────┤
            │                                    │
            ↓                                    ↓
       Encounter evidence                  Encounter evidence
            │                                    │
            ↓                                    ↓
       Peer-specific memory               Peer-specific memory
            │                                    │
            └─────────────┬──────────────────────┘
                          ↓
                 Future social perception
                          ↓
                 Different response to
                    THAT individual


       Persistent capability deficit
                    ↓
              Neurogenesis
                    ↓
              New structure
                    ↓
             Further learning

       Every neural change
                    ↓
             Neural provenance
```

---

### version 2.6.5.0 (Milestone 4)
`24 July 2026`

* **Bug Fixes**

  - Corrected boolean value handling across neural and tool interfaces.
  - Improved decoration-based vision input and external-state rendering updates.
  - Fixed tooltip binary-neuron detection and connection effect application.
* NEW: [sleep_replay plugin](https://github.com/ViciousSquid/Dosidicus/wiki/Sleep-Replay-&-Consolidation) - memories are replayed/consolidated and weights updated during sleep
* STDP is now enabled by default
* Optimised hot-paths
* Redesigned Decisions tab with confidence gauges, action rankings, drive meters and live thought narration.
* Working macOS and Android debug APK builds (_need testers_)

----------------------------

### version 2.6.3.0
`28 March 2026`

*
* NEW: [Squid Breeder tool](https://github.com/ViciousSquid/Dosidicus/wiki/SquidBreeder.html)
* No changes to any code _(version still reports as 2.6.2)_


----------------------------


### version 2.6.2.0 (Milestone 3)
`7 Mar 2026` `11 Mar 2026`

*
* Adjusted `base_learning_rate` from `0.1` to `0.12`
* Improved tutorial animations
* `sleepiness` now increases more slowly 
* Added an extra digit to score counter
* Fixes throughout the UI for high DPI displays
* NEW: Debug > export neurons and weights
* Added **new system hooks** and [whitelist](https://github.com/ViciousSquid/Dosidicus/blob/2.6.2.0_LatestVersion/plugins/whitelist.txt) to **plugin_manager**
* NEW: [STDP](https://github.com/ViciousSquid/Dosidicus/wiki/Spike%E2%80%90Timing%E2%80%90Dependent-Plasticity-(STDP)) plugin ([m3](https://github.com/ViciousSquid/Dosidicus/milestone/3))
* Learning tab is now STDP aware
* Nuitka binaries for Windows, Linux and MacOS
* Added docker support [ pull #[32](https://github.com/ViciousSquid/Dosidicus/pull/32) ] (_thanks_ **oxyec**)
* Updated [Save Viewer](https://github.com/ViciousSquid/Dosidicus/wiki/SaveViewer.html)

----------------------

### version 2.6.1.2 
`05 Mar 2026`

* 
* Added [Cognitive Sandbox Manifesto](https://github.com/ViciousSquid/Dosidicus/wiki/Cognitive-Sandbox-Manifesto-%7C-Artificial-Life-and-Transparent-Neural-Systems)
* Optional [hardware AI accelerator support via ONNX Runtime](https://github.com/ViciousSquid/Dosidicus/wiki/AI-accelerator-support) - 🔵 _Experimental, disabled by default_
* NEW: [brain_2_keras.py](https://github.com/ViciousSquid/Dosidicus/blob/2.6.3.0_LatestVersion/extras/brain_2_keras.py) in the `extras` folder - _convert a brain.json to Keras v3 _(_ 🔵 _experimental )_
* Improved Brain Tool short-term and long-term memory tabs: **more varied and verbose memories**
* FIXED: BrainTool Hebbian timers weren't in sync [(20)](https://github.com/ViciousSquid/Dosidicus/issues/20)
* FIXED a bug that prevented squid from sleeping sometimes when sleepiness was high _(see below)_
* NEW BUG: sleepiness increases too fast - squid goes to sleep quickly _(see above)_
* NEW: Squid-related educational facts in UI (can be disabled via settings)
* Cleaned up [Wiki](https://github.com/ViciousSquid/Dosidicus/wiki), added `Docs` folder

-------------------------


### version 2.6.1.1
`20 Feb 2026`  [[2.6.1.1__b1220_(milestone-2)]](https://github.com/ViciousSquid/Dosidicus/tree/2.6.1.1__b1220_(milestone-2)) branch

*
* Added `linux_setup.sh`
* Code optimisations & bug fixes

-------------------------

### version 2.6.1.0

`21 Jan 2026`

#### build 1219

*
* Translations for `English`, `French`, `Spanish`, `German`, `Chinese`, `Japanese` and `Millennial`
* _Change language from the Preferences window_

`18 Dec 2025`

#### build 1218 

*
* Integrated Designer into Brain Tool
* Added ability to create custom neurons
* NEW: [Headless brain trainer](https://github.com/ViciousSquid/Dosidicus/tree/2.6.2.0_LatestVersion/headless)
* NEW: Global preferences window
* Added an additional 4 custom brains
* French and Spanish Translations (_does not currently include Designer_)

-------------------

### version 2.6.0.3
`11 Dec 2025`

*
* Added FEED, CLEAN, MEDICINE buttons to UI
* Added 5 example [custom brains](https://github.com/ViciousSquid/Dosidicus/tree/2.6.0.2_latest_release/custom_brains)
* Neuron/font sizes and other UI elements now configurable via config.ini
* FIXED: missing `update_score` method in `StatisticsWindow`
* [Brain Designer](https://github.com/ViciousSquid/Dosidicus/wiki/Brain-Designer) can now import current running brain from Brain Tool
* NEW: Neuron output bindings can be used to create simple IF THEN behaviours for the squid

-------------------

### version 2.6.0.2
`8 Dec 2025`

*
* NEW: [Brain Designer](https://github.com/ViciousSquid/Dosidicus/wiki/Brain-Designer) - create your own custom squid brains!
* NEW: 5 custom brain templates that can be edited however you like [[dir](https://github.com/ViciousSquid/Dosidicus/tree/2.6.0.1_latest_release/custom_brains)]
* NEW: [Example squid](https://github.com/ViciousSquid/Dosidicus/wiki/Example-squids) **Miroslav**

-------------------

### version 2.5.0.0
`3 Dec 2025`

*
* New [Save Viewer](https://github.com/ViciousSquid/Dosidicus/wiki/SaveViewer.html)
* Added 8 additional plant decorations & associated stats
* Brain Network tab now has buttons for Experience Buffer and Neuron Laboratory
* Fixed a bug where the brain state was not being restored properly from save
* Added [showman wrapper](https://github.com/ViciousSquid/Dosidicus/wiki/neurogenesis_show.py) for Neurogenesis
* Code refactoring and removal of legacy cruft (pre version 2.4.X)
* Feature-complete stable code-base 

-------------------

### version 2.4.5.1 _patch_
`25 Nov 2025`

*
* [Engine](https://github.com/ViciousSquid/Dosidicus/wiki/Engine-overview) update - Neurogenesis and hebbian calculations now in own thread so UI remains responsive
* **New**: Improved [multiplayer](https://github.com/ViciousSquid/Dosidicus/wiki/Multiplayer) plugin!!
* **New**: [Achievements](https://github.com/ViciousSquid/Dosidicus/wiki/Achievements) (50 to collect)
* **New**: Full interactive tutorial when starting a new game
* Every squid is born with a `uuid` that stays with him his entire life
* Added [Neuron Laboratory](https://github.com/ViciousSquid/Dosidicus/wiki/Neuron-Laboratory) via the View menu or by double clicking any neuron



-------------------

### version 2.4.5.0
`15 Nov 2025`

*
* Improved [plugin manager](https://github.com/ViciousSquid/Dosidicus/wiki/Plugin-system)
* Massively overhauled and [improved](https://github.com/ViciousSquid/Dosidicus/wiki/neurogenesis_show.py) neurogenesis
* Track statistics such as squid age, distance travelled, total foods eaten, etc
* Improved load/save mechanism (backward compatible with v2.3 saves and earlier)
* Hebbian now trains on 2 active neuron pairs at once
* Redesigned Brain Tool [learning tab](https://github.com/ViciousSquid/Dosidicus/wiki/Learning-Tab)
* Global counters now respect game speed
* Arcade-style (High-Score) system
* Animations throughout the UI


-------------------

### version 2.4.4.1
`04 Sept 2025`

*
* Code cleanup and stability improvements
* WIP: Track statistics such as squid age, distance travelled, total foods eaten, etc
* ADDED: Small chance of squid creating an ink cloud when startled
* ADDED: Experimental [multiplayer](https://github.com/ViciousSquid/Dosidicus/wiki/Multiplayer) plugin

-------------------

### version 2.4.3.0

`June 2024`  [[2.4.3.0__legacy_(milestone-1)]](https://github.com/ViciousSquid/Dosidicus/tree/2.4.3.0__legacy_(milestone-1)) branch

Milestone 1

**Initial public release**

---------------------

### **AUTHOR GOT A TATTOO** to celebrate 1 year of this project!

<img src="https://github.com/user-attachments/assets/fe50e8d8-cb76-4b20-830a-ea6af28bb608" width="250">

  <a href="https://www.buymeacoffee.com/vicioussquid" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/default-orange.png" alt="Buy Me A Coffee" height="41" width="174"></a>