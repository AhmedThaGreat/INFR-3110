# Coin Collector – Final Course Project

- **Name:** Ahmed Mounib
- **Student ID:** 100791126
- **Course:** INFR 3110U – Game Engine Design & Implementation
- **Assignment:** Course Project – Final Submission
- **Engine:** Unity 6.5 (6000.5.8f1), URP, C# + a C++ native plugin (DLL)
- **Repository:** https://github.com/AhmedThaGreat/INFR-3110
- **Build (Windows 10+):** [Release v2.0-final](https://github.com/AhmedThaGreat/INFR-3110/releases/tag/v2.0-final): download `CoinCollector_v2.0.zip`
- **Presentation video (unlisted, captioned):** [Watch on YouTube](https://youtu.be/0bb5cA92qEo)
- **Earlier write-ups:** [Check-in](CHECKIN.md) · [Profiling lab](docs/lab-profiling/)
- - **Final Presentation video (unlisted):** [Watch on YouTube](https://youtu.be/0bb5cA92qEo)

## The game

Coin Collector is a cartoony pirate-island collect-a-thon. Run around the beach
collecting coins, gems and power-ups. Grab them quickly to build a combo of up to x5,
which is worked out by the C++ plugin. Cannons around the island aim and fire at you: keep
moving or lose a heart. Rum gives a 5-second speed boost. Collect **20 treasure** to unlock the chest, then reach it to
win. You have 3 hearts.

**Controls:** WASD move · Space jump · Right mouse look · Scroll zoom · F2 rebind jump · F3 show player state · R restart

## Design patterns at a glance

| Pattern | Where | What it does in the game |
| --- | --- | --- |
| **Object Pool** (optimization) | `Pooling/SimplePool.cs`, `ObjectSpawner.cs`, `PickUpFactory.cs` | One generic pool, reused for two jobs: the cannonballs (one pool per cannon) and every pickup (one pool per type). Objects are switched off and reused, never destroyed. |
| **Observer** | `Core/GameEvents.cs` + listeners | A static event hub. GameManager, pickups and cannons only *announce* events; the HUD, audio, achievements, chest and player state machine *react*. |
| **State** | `Player/PlayerStateMachine.cs`, `Player/States/PlayerStates.cs` | Idle, Run, Jump, Hurt, Death and Victory states, each with Enter / Tick / Exit; each plays the Animator clip with the same name. |
| Factory (from Assignment 1, upgraded) | `PickUpFactory.cs`, `World/PickupSpawner.cs` | Weighted random pickups (coin 55 / gem 15 / rum 30, set in the Inspector) taken from pools, so the island stays stocked. |
| Command (from Assignment 1, upgraded) | `Commands/` | Execute on key down, Undo on key up; F2 rebind; R restart. |
| Singleton (from Assignment 1) | `Singleton.cs` | One GameManager and one AudioManager. |
| C++ plugin / DLL | `Plugins/NativePlugin.dll`, `MyPlugin.cs` | The combo system: returns x1–x5 based on how fast pickups are grabbed. |

Diagrams (UML, flowcharts, sequence and state diagrams): **[DIAGRAMS.md](docs/final/DIAGRAMS.md)**

## Improvements since Assignment 1

| Area | Before (check-in) | Now (final) | Why |
| --- | --- | --- | --- |
| Factory | Spawned 4 pickups at fixed spots once | Weighted random types, pooled, respawning across the whole island through a spawner | TA feedback: the pattern should do real work, not spawn a few coins |
| Command | Move ran every frame | Execute on key down, Undo on key up; R restarts at any time | Feedback: "doing it every frame is a bit silly" |
| Hazards | Touching the spike = instant loss | 3 hearts, knockback, invincibility window; several pooled cannons that aim with projectile physics, plus a 3-second safe start | More forgiving and more interesting gameplay |
| UI | Score drawn with OnGUI by GameManager | Event-driven HUD (score, treasure, combo, hearts, toasts) | Observer: the UI updates only when something changes |
| Player | Capsule, world-relative movement | Animated pirate captain (Idle, Run, Jump, Hurt, Death, Victory) driven by a state machine; third-person camera; Earth-like jump and gravity | State pattern plus better game feel |
| Level | Flat placeholder ground, too big and empty | Smaller hand-sculpted beach island with palms, rocks, dock and spike traps; more pickups that respawn faster | Pirate theme, and keeps the player moving |
| Bugs | Floating crystal, "You Win" twice, and more | Fixed (see the change log) | Polish |

| Island overview | HUD + pickups | Observer: achievement toast |
| --- | --- | --- |
| ![](docs/final/screenshots_v2/01_island_overview_art.png) | ![](docs/final/screenshots_v2/02_gameplay_hud_captain.jpg) | ![](docs/final/screenshots/03_observer_achievement.jpg) |
| **State: Hurt (cannon hit)** | **State: Death** | **Pooled objects in the Hierarchy** |
| ![](docs/final/screenshots_v2/04_state_hurt_captain.jpg) | ![](docs/final/screenshots_v2/05_state_death_captain.jpg) | ![](docs/final/screenshots/06_pool_hierarchy.jpg) |
| **Spike traps** | **Cannon** | **Check-in version (before)** |
| ![](docs/final/screenshots_v2/06_spike_traps_captain.png) | ![](docs/final/screenshots_v2/07_asset_cannon.png) | ![](docs/final/screenshots/01_island_overview.jpg) |

## Profiling

Measured in the final island scene with the Unity Profiler: one cannon in **Stress Test** mode (400 cannonballs per second, 1.5 s lifetime), and the same scene run with **Use Pooling** off and then on.

| | Pooling off (before) | Pooling on (after) |
| --- | --- | --- |
| `Instantiate` calls in a frame | 1+ every frame | **none** |
| GC Alloc per frame | 96 B every frame, plus periodic GC spikes | **0 B**, flat graph |
| Cannonballs ever created | 13,086 (and still climbing) | **500** (then reused) |
| CPU time of the sampled frame | 0.68 ms | 0.50 ms |

![Profiler: pooling off](docs/final/screenshots/08_profiler_before_no_pool.jpg)
![Profiler: pooling on](docs/final/screenshots/09_profiler_after_pool.jpg)
![Stress test in game](docs/final/screenshots/07_stress_test_ingame.jpg)

Earlier result from the profiling lab (same cannon and settings):

| | Pooling off | Pooling on |
| --- | --- | --- |
| Objects created | 5,481 | 500 (reused) |
| CPU frame time | 3.37 ms | 1.80 ms |
| GC Alloc per frame | ~160 B | 0 B |
| Graph | many spikes | flat |

## Statement of contributions

| Team member | Student ID | Contribution |
| --- | --- | --- |
| Ahmed Mounib | 100791126 | **100%**: solo project. Game design, all 3D models and textures, level and terrain building in Unity, scene setup, testing and bug finding, profiling, report and presentation. Code was written with AI assistance (see below). |

## Acknowledgements: third-party assets, lab materials and generative AI

### Generative AI disclosure

I used **Claude (Anthropic)** as a coding and setup assistant throughout this project.
I am a 3D artist, not a strong programmer, so **most of the C# and C++ code was written
with Claude's help**, starting from my own flowchart plans of how each system should
behave. Claude also:

- helped tune gameplay values and track down bugs during play tests
- Helped me edit my README, and create it, such as Diagrams and tables.
- Helped me keep a scheduled plan for completing my tasks.
- Helped me break down issues, such as crashes and bug fixes in code.
- Helped me create Code, but left out the values for me to add in on my own.



### Lab and course materials

| Item | Source | How it is used |
| --- | --- | --- |
| `Singleton<T>`, `Pickup`, `Coin`, `PowerUp` base code | INFR 3110 lectures and labs | Extended with the combo score, Gem, pooling and events |
| Object pooling idea and Profiler workflow | INFR 3110 Week 9 pooling activity and Profiling lab | Generalised into `SimplePool<T>` and reused for pickups |
| Native plugin (DLL) setup | INFR 3110 DLL lecture and lab | Extended with the combo functions `RegisterCoin` / `ResetCombo` |

### Third-party assets

| Item | Source | Licence / notes |
| --- | --- | --- |
| Unity 6, URP, Terrain tools, built-in primitives and shaders | Unity Technologies | Used as provided |
| `LegacyRuntime.ttf` font (HUD) | Unity built-in | Used as provided |
| Skull coin, gem and treasure chest models and textures | **Original** (Ahmed Mounib) | Blender |
| Captain Barbarossa character and animations | Quaternius + [link](https://poly.pizza/m/sN18LyyHAU)**
| Environment models (palm tree, boulders, bushes, grass, starfish, cannons, cannonball, dock, rum bottle) | **Original**: (Ahmed Mounib) | Blender |
| Spike traps | **Original** (Ahmed Mounib) | Blender |
| Stylized sand, wet sand and grass textures | **Original** (Ahmed Mounib) | Substance Designer |
| Object Spawner.cs | https://www.youtube.com/watch?v=IvT8hjy6q4o + AI |
| Unity Manual and Scripting API | [docs.unity3d.com](https://docs.unity3d.com/) | Reference |

**Audio:** AudioManager is set up as a Singleton that listens to game events, but no audio clips are included in this current version.

## How to run

1. Download `CoinCollector_v2.0.zip` from [Release v2.0-final](https://github.com/AhmedThaGreat/INFR-3110/releases/tag/v2.0-final), unzip it, and run `Coin Collector.exe` (Windows 10 or later).
2. Or open the project in **Unity 6000.5.8f1** and play `Assets/Scenes/SampleScene`.
3. To profile, select a cannon (`Spawner`), set **Mode = Stress Test**, toggle **Use Pooling**, and open the Profiler (Ctrl+7).
4. To rebuild the plugin, open `NativePlugin/NativePlugin.sln` in Visual Studio, build Release / x64, close Unity, and copy `NativePlugin.dll` into `Assets/Plugins`.
