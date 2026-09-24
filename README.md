# Andy's Dungeon

[![Project Status: Concept – Minimal or no implementation has been done yet, or the repository is only intended to be a limited example, demo, or proof-of-concept.](https://www.repostatus.org/badges/latest/concept.svg)](https://www.repostatus.org/#concept)
[![Documentation](https://img.shields.io/badge/contents-game%20design%20document-526CFE.svg)](#interactive-playable-cv--technical-showcase)
[![Unity](https://img.shields.io/badge/engine-Unity-000000.svg?logo=unity&logoColor=white)](https://unity.com/)
[![C#](https://img.shields.io/badge/C%23-239120.svg?logo=csharp&logoColor=white)](https://learn.microsoft.com/dotnet/csharp/)
[![URP](https://img.shields.io/badge/rendering-URP-1A6DD4.svg)](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@latest)
[![WebGL](https://img.shields.io/badge/target-WebGL-654FF0.svg?logo=webgl&logoColor=white)](https://webgl.org/)
[![Bilingual](https://img.shields.io/badge/languages-en--US%20%C2%B7%20pt--BR-0A9EDC.svg)](#supported-languages)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

> **Status:** this repository holds the design document, not a build. The
> sections below describe the game as designed; nothing has been implemented
> yet.


## Interactive Playable CV & Technical Showcase

**Andy's Dungeon** is a first-person interactive portfolio built in Unity WebGL.

The project works as a playable CV where recruiters, studios, collaborators, and technical leads can explore Anderson Filho's technical background through a dungeon-themed arcade environment.

The experience presents:

- Gameplay programming projects
- Full stack development experience
- Software engineering background
- AI and procedural generation research
- Unity learning projects
- Playable minigames
- Video showcases
- Technical demonstrations
- External project links

---

## Vision

Andy's Dungeon is not a traditional portfolio website.

It is a playable technical showcase where the player explores a dungeon-like environment and discovers different areas related to professional experience, game projects, technical skills, research interests, and playable prototypes.

The project acts as:

- Interactive CV
- Playable portfolio
- Technical showcase
- Gameplay programming showcase
- Systems engineering showcase
- Unity WebGL demonstration

---

## Core Concept

The player starts inside a dark dungeon.

As the player begins walking, the environment gradually lights up.

Torches, candles, runes, terminals, arcade machines, and holographic screens turn on in sequence, guiding the player through the portfolio.

The main scene is a dungeon-themed first-person hub with stone brick walls, red carpet paths, stairs, torch lighting, dungeon corridors, arcade machines, technical terminals, project screens, and holographic panels.

The main portfolio area combines:

- Dark fantasy dungeon
- Arcane technology
- Arcade machines
- Technical museum
- Gameplay engineering showcase

---

## Project Identity

| Field | Value |
|---|---|
| **Name** | Andy's Dungeon |
| **Subtitle** | Interactive Playable CV & Technical Showcase |
| **Genre** | First-person interactive portfolio / technical showcase / arcade museum |
| **Author** | Anderson Gonçalves Alves Cunha Filho |
| **Engine** | Unity (C#) |
| **Rendering** | URP |
| **Target Platform** | WebGL (browser, no install required) |

---

## Platform Strategy

### Release Phases

```
Phase 1 → Flat-screen WebGL first-person portfolio   ← MVP TARGET
Phase 2 → Windows standalone build → optional Steam release (free-to-play)
Phase 3 → Optional VR adaptation
```

Flat-screen WebGL is the first release target because:

- Recruiters can open it directly in the browser
- No headset or installation required
- Smaller development scope
- WebGL deployment itself demonstrates Unity optimization
- Faster time to ship

### Steam (Optional — Phase 2)

The same Unity project can generate a Windows standalone build with no code changes — just switching Build Target in Build Settings.

| Step | Detail |
|---|---|
| Build Target | Switch from WebGL → Windows in Build Settings |
| Code changes | None required — WebGL is the most restrictive target |
| Steam Direct fee | $100 one-time registration fee |
| Distribution | Free-to-play, no price required |
| Extra work | Store page, screenshots, trailer, basic Windows testing |

> **Recommended order:** Ship on Itch.io first. Once the project is polished and has a trailer ready, the Windows build + Steam page is a low-effort expansion with high visibility upside.

---

## Technical Stack

| Layer | Technology |
|---|---|
| Engine | Unity |
| Language | C# |
| Rendering | URP |
| Input | Unity Input System |
| Localization | Unity Localization Package |
| UI | UGUI or UI Toolkit |
| Version Control | Git / GitHub |
| Deployment | Itch.io (primary), GitHub Pages (optional) |

---

## Supported Languages

- English (`en-US`)
- Portuguese (`pt-BR`)

Localization covers: main menu, settings, dialogue, interaction prompts, project descriptions, feature lists, skills, experience descriptions, arcade machine UI, and the contact section.

---

## Main Structure

```
Scene_PortfolioDungeon (single scene)
 │
 ├── Main Menu Overlay (visible on load, player disabled)
 │    ├── Play              → fades out overlay, enables player, starts lighting sequence
 │    ├── Settings          → opens settings panel inside overlay (no scene change)
 │    ├── Language          → opens language panel inside overlay
 │    └── Credits           → opens credits panel inside overlay
 │
 └── Andy's Dungeon Hub (active behind overlay from frame one)
      ├── Spawn Chamber                    ← MVP
      ├── Bio Corridor                     ← MVP
      ├── Full Stack Engineering Room
      ├── Skills Chamber
      ├── Research Laboratory
      ├── Arcade Hall            ← MVP
      ├── Unity Learning Lab Wing
      ├── Ashvault Generation Chamber      ← MVP (dedicated room, holographic table)
      └── Contact Sanctuary
```

> **MVP rooms are marked above.** Ship those first; expand from there.

---

## Main Menu

The main menu is an overlay rendered directly inside `Scene_PortfolioDungeon`. The dungeon is visible and atmospheric from the first frame — torches, fog, ambient audio all active behind the UI.

The player controller is disabled until Play is clicked.

| Option | Behaviour |
|---|---|
| **Play** | Fades out the overlay, enables the player controller, triggers the lighting progression sequence |
| **Settings** | Opens the settings panel inside the overlay — no scene change |
| **Language** | Opens the language selection panel inside the overlay |
| **Credits** | Opens the credits panel inside the overlay |

Settings contains:

```
Settings
 ├── Language          → English / Portuguese
 ├── Audio
 │    ├── Master Volume
 │    ├── Music Volume
 │    └── SFX Volume
 ├── Display
 │    ├── Fullscreen
 │    └── Graphics Quality
 └── Navigation
      ├── Auto-Walk Speed     [Slow · Normal · Fast]
      └── Guide Trail Style   [Runas · Partículas · Carpet]
```

Credits contains: engine, tools, libraries, music, SFX, asset attribution.

### Menu Flow

```
Scene_PortfolioDungeon loads
↓
Player controller disabled
↓
Main Menu overlay appears over dark dungeon
↓
Player clicks Settings / Language / Credits → panel opens inside overlay
Player clicks Play
↓
Overlay fades out
↓
Player controller enables
↓
Lighting progression begins
```

---

## First-Person Gameplay

### Perspective

First-person, raycast-based interaction.

### Controls

```
WASD        → Move
Mouse       → Look
Shift       → Sprint (optional)
E           → Interact
Space       → Continue dialogue
ESC         → Close UI / Pause
```

### Interaction Prompts

```
[E] Inspect Arcade Machine
[E] Open Terminal
[E] Read Bio
[E] View Architecture
[E] Generate Dungeon
[E] Open Contact Panel
```

---

## Lighting Progression System

The dungeon starts mostly dark. As the player moves, lights activate sequentially.

### Activation Flow

```
Player spawns in dark chamber
↓
First movement ignites initial torches
↓
Corridor lights activate in order
↓
Red carpet path becomes illuminated
↓
Stair lights activate on approach
↓
Arcade machines power on when nearby
↓
Each room reveals itself progressively
```

### Rules

- Lights activate via trigger zones or proximity — never all at once
- Torches, candles, runes, terminals, and arcade screens have independent timing
- Main path lighting guides navigation
- Interactive objects become visually highlighted when active

### Implementation

Trigger volumes along the dungeon path each activate a `LightSequenceController` responsible for:

- Light intensity fade-in
- Emissive material activation
- Torch particle effects
- Arcade screen / hologram activation
- Audio cues
- Interaction prompt activation

### Example Sequence

```
Spawn Chamber Trigger
 ├── Ignite first torches
 ├── Fade in ambient light
 └── Reveal Bio Corridor entrance

Main Corridor Trigger
 ├── Activate red carpet side lights
 ├── Ignite wall torches in order
 └── Turn on directional signs

Arcade Hall Trigger
 ├── Power on arcade machines
 ├── Start attract screens
 ├── Activate neon signs
 └── Enable machine interaction
```

---

## Dungeon Areas

### 1. Spawn Chamber `MVP`

Entry point. Establishes atmosphere, introduces controls, triggers the first lighting sequence.

Elements: dark room, first torches, red carpet entrance, intro title, first interaction prompt.

---

### 2. Bio Corridor `MVP`

Introduces Anderson Filho via dialogue screen, floating text panel, or optional NPC avatar.

Example dialogue:
```
Hi, I'm Anderson Filho.

I'm a gameplay programmer and software engineer focused on
game systems, AI behaviors, and scalable architecture.
```

Communicates: professional direction, game development focus, software engineering background, AI and systems research interest.

---

### 3. Full Stack Engineering Room

A futuristic software operations center inside the dungeon — server-like magical pillars, holographic architecture diagrams, API flow screens, database visualizations, DevOps terminals.

**Interactive Terminals:**

| Terminal | Content |
|---|---|
| Backend | FastAPI architecture, request flow, auth pipeline, queues, SSE |
| Frontend | Angular architecture, component structure, state management |
| DevOps | Docker, deployment flow, infrastructure, observability |
| Architecture Wall | DDD layers, Hexagonal Architecture, service boundaries, multi-tenant flow |

**Technologies covered:**

- Backend: FastAPI, Python, REST, JWT, RBAC, RabbitMQ, Redis, PostgreSQL, MongoDB
- Frontend: Angular, TypeScript, SSR, hydration, UI architecture
- DevOps: Docker, CI/CD, Terraform, structured logging
- Enterprise: ESG platforms, MTR systems, TOTVS integrations

---

### 4. Skills Chamber

Categorized technical skills displayed via skill pillars, plaques, and floating panels.

| Category | Skills |
|---|---|
| Gameplay Programming | Unity, C#, Unreal Engine, C++, GAS, State Machines, Combat, AI, UI systems |
| Software Engineering | FastAPI, Angular, PostgreSQL, Docker, Redis, RabbitMQ, Terraform, DDD, Hexagonal Architecture |
| AI & Research | Reinforcement Learning, GOAP, HTN, Procedural Generation, NPC systems, Planning |

---

### 5. Research Laboratory

Connects academic direction (MSc at UFRGS) with game development through AI diagrams, behavior trees, planning graphs, simulation screens, and runtime procedural demos.

Topics: Reinforcement Learning, Multi-Agent Systems, HTN, GOAP, Procedural Generation, Dungeon Generation, AI Planning.

---

## Arcade Hall `MVP`

The main project showcase. Each arcade machine represents a game, prototype, or technical showcase.

### Arcade Machine Structure

```
Arcade Machine
 ├── Game logo
 ├── Game title
 ├── Animated attract screen
 ├── Technical description panel
 ├── Feature list
 ├── Tech stack
 ├── Play Demo button
 ├── Watch Video button
 ├── Open Itch.io button
 ├── Open GitHub button
 └── Open Project Page button
```

### Interaction Flow

```
Player approaches arcade machine
↓
Interaction prompt appears
↓
Player presses [E]
↓
Project panel opens
↓
Player reads info / plays demo / watches video / opens external link
↓
Player exits back to arcade hall
```

> **Important:** External games and pages open via `Application.OpenURL(url)`. Do not embed external websites inside the Unity WebGL canvas.

---

## Featured Projects

### The Invasion: Reforged `MVP — First Playable Demo`

| Field        | Detail                                                   |
|--------------|----------------------------------------------------------|
| Type         | Playable Unity minigame                                  |
| Format       | Local Unity WebGL demo + optional Itch.io / GitHub links |
| Stack        | Unity, C#                                                |
| Arcade Theme | Sci-fi combat cabinet                                    |

Features: combat systems, enemy spawning, wave systems, progression systems, ScriptableObjects, modular gameplay architecture.

---

### The Invasion — Unity Recreation

| Field              | Detail                                                                         |
|--------------------|--------------------------------------------------------------------------------|
| Type               | Unity recreation of the original C/C++ arcade game                             |
| Format             | Playable Unity WebGL demo                                                      |
| Stack              | Unity, C#                                                                      |
| Original           | C / C++, Allegro — built from scratch without a commercial engine              |
| Itch.io (original) | [vertex-shift.itch.io/the-invasion](https://vertex-shift.itch.io/the-invasion) |
| Arcade Theme       | Retro arcade cabinet                                                           |

The original game was built entirely in C/C++ with Allegro — custom game loop, 2D rendering pipeline, collision detection, custom physics, and input handling — as a demonstration of engine-level thinking and low-level programming.

The Unity recreation exists purely for showcase purposes inside Andy's Dungeon, allowing recruiters to play it directly in the browser. The arcade machine panel highlights the contrast between the original low-level implementation and the Unity version, demonstrating both ends of the technical spectrum.

**Arcade machine panels:**

```
Arcade Machine — The Invasion
 ├── Playable Unity WebGL demo
 ├── "Original version" panel — C/C++ architecture breakdown
 ├── Low-level systems description (game loop, rendering, physics)
 ├── GitHub link (original C/C++ version)
 └── Itch.io link (original version)
```

---

### Vampires Don't Bite Me

| Field        | Detail                                         |
|--------------|------------------------------------------------|
| Type         | Playable stealth showcase or video             |
| Format       | Short playable minigame + video + Itch.io link |
| Arcade Theme | Gothic horror arcade cabinet                   |

Features: stealth gameplay, mask durability, inventory, NPC detection, survival objective. Global Game Jam prototype context.

---

### Enhanced Shots

| Field        | Detail                                                                             |
|--------------|------------------------------------------------------------------------------------|
| Type         | Playable FPS prototype                                                             |
| Format       | Play in browser (WebGL) + video showcase                                           |
| Stack        | Unity, C#                                                                          |
| Itch.io      | [vertex-shift.itch.io/enhanced-shots](https://vertex-shift.itch.io/enhanced-shots) |
| Arcade Theme | Combat simulator machine                                                           |

Features: FPS combat, weapon interaction, card-based modifier systems, game feel, fast combat loop.

---

### Ashvault `MVP`

| Field        | Detail                                                      |
|--------------|-------------------------------------------------------------|
| Type         | Procedural generation and systems showcase                  |
| Format       | Dedicated room with central holographic table + wall panels |
| Arcade Theme | Mystical dungeon chamber                                    |

Ashvault is the largest project in the portfolio and the only one with a **dedicated room** rather than a single arcade machine. See [Ashvault Generation Chamber](#ashvault-generation-chamber-mvp) for the full room design.

Features: runtime dungeon generation, room graph generation, procedural corridors, spawn point display, seed generation, AI architecture visualization, skill tree concept, pantheon system concept.

---

## Ashvault Generation Chamber `MVP`

Ashvault is the largest and most ambitious project in the portfolio. It earns a **dedicated room** — not just an arcade machine.

The chamber is a standalone dungeon area accessible from the Arcade Hall or a dedicated corridor. It is the most visually impressive space in the portfolio.

### Room Design

```
Ashvault Generation Chamber
 │
 ├── Entrance corridor — stone walls, glowing runes, arcane symbols
 ├── Central holographic table           ← main interaction point
 ├── Wall panels — AI architecture diagrams
 ├── Wall panels — Skill tree concept
 ├── Wall panels — Pantheon system concept
 ├── Wall panels — Tech stack breakdown
 └── Ambient: dungeon atmosphere, arcane particles, ambient music
```

### Central Holographic Table

The centerpiece of the room. A large holographic table sits in the middle of the chamber.

When the player approaches and presses `[E]`, the dungeon generation sequence begins on the table surface.

```
Player presses [E] — Generate
↓
Table surface activates with arcane light
↓
Room nodes appear one by one
↓
Rooms connect dynamically via corridors
↓
Corridors are generated between nodes
↓
Spawn points appear across the layout
↓
Seed value is displayed on the table edge
↓
Player can press [E] again — Regenerate
↓
New dungeon layout replaces the previous one
↓
Infinitely regenerable
```

### Wall Panels

Each wall of the chamber presents a different aspect of the Ashvault system:

| Panel           | Content                                                       |
|-----------------|---------------------------------------------------------------|
| AI Architecture | NPC behavior system design, GOAP / HTN planning diagrams      |
| Skill Tree      | Progression system concept, node graph layout                 |
| Pantheon System | God/deity system concept, gameplay influence mechanics        |
| Dungeon Systems | Room graph generation, procedural corridor logic, seed system |
| Tech Stack      | Unity, C#, procedural algorithms, system architecture         |

### Arcade Machine (Secondary)

A secondary arcade cabinet near the entrance handles external links:

```
Ashvault Arcade Machine
 ├── Project description
 ├── Feature list
 ├── Watch Video button
 ├── Open GitHub button
 └── Open Project Page button
```

### Future VR Potential

In a VR version, the holographic table becomes a physical 3D dungeon model the player can walk around, reach into, rotate, and regenerate with hand gestures.

---

### LabTime — Interaction Module (Unreal Engine 5)

| Field        | Detail                                            |
|--------------|---------------------------------------------------|
| Type         | Professional project showcase                     |
| Format       | Gameplay footage + architecture breakdown         |
| Stack        | Unreal Engine 5, C++, GAS                         |
| Context      | Educational / entertainment title — LabTime / UFG |
| Arcade Theme | UE5 engineering terminal                          |

This machine showcases the interaction module built during professional UE5 development at LabTime.

**What it demonstrates:**

- Raycast-based interactable detection
- Input handling and interaction range logic
- State management — what's interactable, when, and under what conditions
- UI feedback — prompts, highlights, response animations
- GAS integration across interactive objects and NPCs
- Edge case handling — overlapping interactables, priority, interaction locking

**Arcade machine panels:**

```
Arcade Machine — LabTime Interaction Module
 ├── Gameplay footage (video from ex-boss, if available)
 ├── Architecture breakdown panel
 ├── Interaction flow diagram
 ├── GAS integration notes
 └── Tech stack display
```

> **Note:** Request gameplay footage from LabTime. Even a 30-second raw recording of the interaction system in action is enough. If footage is unavailable due to NDA, use architecture diagrams and a technical breakdown panel instead.

---

### Unreal Engine Projects (General)

Unreal projects cannot be reliably embedded inside a Unity WebGL canvas. They are presented via:

- Showcase videos
- Architecture breakdowns
- External playable builds
- GitHub links
- Technical diagrams / GAS demonstrations

---

## Unity Learning Lab

Presents Unity course projects and gameplay studies as technical prototypes rather than tutorial exercises.

### Structure

```
Unity Learning Lab
 ├── Solar System Simulation        ← Live on Itch.io (Play in browser)
 ├── 2D Shooter Prototype
 ├── 2D Platformer Prototype
 ├── 3D Shooter Prototype
 ├── 3D Platformer Prototype
 ├── AI Prototype
 ├── Inventory Prototype
 ├── UI Prototype
 └── Physics Sandbox
```

Each project includes: title, description, feature list, lessons learned, optional playable demo, optional video, optional GitHub link.

### Solar System Simulation — Coursera Course Project

| Field   | Detail                                                                                                         |
|---------|----------------------------------------------------------------------------------------------------------------|
| Type    | Coursera Unity / Game Design & Development course project                                                      |
| Format  | Play in browser (WebGL)                                                                                        |
| Stack   | Unity, C#                                                                                                      |
| Itch.io | [vertex-shift.itch.io/solar-system-coursera-course](https://vertex-shift.itch.io/solar-system-coursera-course) |

Features: planet tracking, orbital mechanics, real-time comets, 3D camera controls. Demonstrates Unity 3D, physics-based simulation, and real-time systems thinking as part of structured coursework.

---

## Contact Sanctuary

Final room. Interactive terminal with:

- LinkedIn link
- GitHub link
- Email
- Portfolio website link

---

## Scene Architecture

### Persistent Scene

```
Scene_PortfolioDungeon
```

The main menu overlay is part of this scene — there is no separate `Scene_MainMenu`. The dungeon loads once and stays loaded for the entire session.

### Additive Demo Scenes

```
Scene_Demo_TheInvasion    ← Unity recreation of original C/C++ game
Scene_Demo_Reforged
Scene_Demo_Vampires
Scene_Demo_EnhancedShots
Scene_Demo_Ashvault
Scene_Demo_LabTime        ← video + architecture panels, no embedded UE5 build
```

### Additive Loading Flow

```
Dungeon hub remains loaded
↓
Demo scene loads additively
↓
Player plays demo
↓
Player exits demo
↓
Demo scene unloads
↓
Player returns to dungeon hub
```

---

## Core Systems

### Required Managers

```
GameManager
DemoSceneLoader         ← additive loading for demo scenes only
LocalizationManager
AudioManager
UIManager               ← handles menu overlay + in-game panels
InputManager
SaveSettingsManager
LightingSequenceManager
MenuOverlayController   ← enables/disables overlay, triggers Play flow
TabletController        ← opens/closes tablet, manages tab state
NavigationSystem        ← pathfinding, trail rendering, auto-walk
```

### Interaction System

Responsibilities: detect interactables, show prompt, open UI panels, trigger dialogue, launch demos, open external links.

### Dialogue System

Features: localized dialogue, speaker names, animated typing, skip/continue support, keyboard interaction.

### Lighting Sequence System

Features: trigger-based activation, sequential torches, emissive material control, arcade machine activation, audio cues, particle activation.

---

## Tablet System

The player carries a tablet/grimoire accessible at any time during exploration. It acts as a persistent interactive CV — always available regardless of which room the player is in.

### Open / Close

```
Tab or T → opens tablet
Tab or T / ESC → closes tablet
```

The game does not pause when the tablet is open. The dungeon remains visible and active in the background.

### Tablet Sections

```
Tablet
 ├── Profile      → bio, photo, contact info
 ├── Experience   → professional timeline
 ├── Skills       → skills by category
 ├── Projects     → all projects with links
 ├── Research     → MSc, UFRGS, research topics
 └── Contact      → LinkedIn, GitHub, email, Itch.io
```

### Navigation from the Tablet

Each section in the tablet has a **Navigate** button that lets the player go directly to the corresponding dungeon room.

```
Tablet → selects destination (e.g. Full Stack Engineering Room)
↓
┌─────────────────────────────────┐
│  How do you want to get there?  │
│                                 │
│  [Guide Me]   [Take Me There]   │
└─────────────────────────────────┘
```

| Button            | Behaviour                                                                                                 |
|-------------------|-----------------------------------------------------------------------------------------------------------|
| **Guide Me**      | Tablet closes. A trail appears on the floor guiding the player to the destination. Player walks manually. |
| **Take Me There** | Tablet closes. Player is moved automatically along the NavMesh path to the destination.                   |

### Guide Me — Trail System

```
Player selects Guide Me
↓
Tablet closes
↓
Trail activates on the floor from player position to destination
↓
Player walks manually following the trail
↓
Trail disappears on arrival
```

Trail style is configurable in Settings:

| Style          | Visual                                                         |
|----------------|----------------------------------------------------------------|
| **Runas**      | Arcane rune symbols ignite in sequence along the red carpet    |
| **Partículas** | Small golden particles float at eye level along the path       |
| **Carpet**     | The red carpet itself pulses with light toward the destination |

### Take Me There — Auto-Walk System

```
Player selects Take Me There
↓
Tablet closes
↓
Player controller handed to NavigationSystem
↓
Character walks smoothly along NavMesh path
↓
Camera follows normally — player sees the dungeon during travel
↓
Lighting progression activates normally along the route
↓
On arrival, control returns to player
↓
Room interaction activates normally
```

Auto-walk speed is configurable in Settings: **Slow · Normal · Fast**.

At any point during auto-walk, pressing `ESC` cancels and returns control immediately to the player.

### Visual Theme

The tablet should reflect the dungeon's aesthetic:

- Grimoire / arcane book exterior
- Holographic interface inside the pages
- Rune accents and arcane typography
- Consistent with the dark fantasy + arcane tech visual direction

---

## Data Architecture

### ProjectData ScriptableObject

```csharp
[CreateAssetMenu(menuName = "Portfolio/Project Data")]
public class ProjectData : ScriptableObject
{
    public string projectId;
    public Sprite logo;

    public string localizedTitleKey;
    public string localizedDescriptionKey;

    public string[] featureKeys;
    public string[] techStack;

    public string demoSceneName;
    public string videoUrl;
    public string githubUrl;
    public string itchUrl;
    public string projectPageUrl;

    public bool hasPlayableDemo;
    public bool hasVideo;
    public bool hasExternalBuild;
}
```

### ArcadeMachine Component

```csharp
public class ArcadeMachine : MonoBehaviour
{
    [SerializeField] private ProjectData projectData;
    public ProjectData ProjectData => projectData;

    public void Inspect()
    {
        // Open project panel using projectData
    }
}
```

### External Link Handler

```csharp
public class ExternalLinkButton : MonoBehaviour
{
    [SerializeField] private string url;

    public void OpenLink()
    {
        Application.OpenURL(url);
    }
}
```

---

## Audio

### Music Direction

Royalty-free or game-licensed music only. Tracks must be verified for:

- Game / interactive media use
- WebGL build redistribution
- Public web deployment
- Commercial / professional portfolio pages

### Recommended Music Usage

- Ambient dungeon soundtrack
- Low-volume arcade atmosphere
- Tension layers for darker areas
- Short loops per arcade machine
- Light stingers for UI transitions

### SFX

Arcade machine hum, UI sounds, interaction sounds, dialogue sounds, torch ignition, door/stair/dungeon ambience, terminal and hologram activation.

### Audio Credits

Maintain a `CREDITS.md` with: track name, artist, source URL, license type, attribution text, download date, usage location.

---

## Visual Style

**Direction:** Stylized low-poly dark fantasy dungeon.

**Mood:** Mystical, technical, atmospheric, exploratory — like a magical engineering facility.

**Environment elements:** Stone brick walls, red carpet, stairs, torches, candles, Gothic arches, corridors, arcade cabinets, arcane terminals, holographic screens, glowing runes, neon accents.

---

## WebGL Constraints

| Requirement     | Constraint                                    |
|-----------------|-----------------------------------------------|
| Assets          | Lightweight, optimized textures               |
| Audio           | Compressed                                    |
| Lighting        | Baked where possible, limited realtime lights |
| Geometry        | Low-poly or stylized                          |
| Demos           | Short, scoped                                 |
| Post-processing | Minimal                                       |

Avoid: large video files, heavy physics simulations, complex shaders unsupported by WebGL, excessive memory spikes.

---

## VR Expansion Vision

VR is not part of the MVP but the architecture should support it.

**Concept:** A virtual dungeon arcade and engineering museum where recruiters can physically walk through, approach machines, interact with holograms, and manipulate procedural generation visualizations.

**Target platforms:** Meta Quest, PCVR  
**Stack:** XR Interaction Toolkit, OpenXR  
**Constraints:** teleport locomotion optional, stable framerate, readable UI panels, no aggressive camera movement.

---

## MVP Scope

> Ship this first. Everything else expands from here.

```
✅ Main menu
✅ Flat-screen first-person WebGL build
✅ Dungeon hub blockout
✅ Stone brick environment + red carpet + stairs
✅ Progressive lighting system
✅ Localization EN / PT-BR
✅ Spawn Chamber
✅ Bio Corridor with dialogue
✅ Arcade Hall
✅ Reusable arcade machine system
✅ The Invasion: Reforged — first playable minigame
✅ Ashvault Generation Chamber — holographic table + wall panels
✅ Tablet / grimoire system — persistent CV with navigation
✅ Guide Me — NavMesh trail navigation
✅ Take Me There — auto-walk navigation
✅ Navigation settings — auto-walk speed + trail style
✅ Contact terminal
✅ WebGL deployment to Itch.io
```

Post-MVP expansions: Full Stack Engineering Room, Skills Chamber, Research Laboratory, Unity Learning Lab, additional playable demos, Unreal showcase machines, polish pass, VR adaptation.

---

## Development Milestones

### Milestone 1 — Foundation `MVP`
Unity project setup, URP, Input System, folder structure, WebGL build settings, Git repository.

### Milestone 2 — Core Systems `MVP`
Menu overlay system, `MenuOverlayController`, settings/language/credits panels (including navigation settings), localization, audio manager, save settings manager. No separate menu scene — everything runs inside `Scene_PortfolioDungeon`.

### Milestone 3 — Dungeon Hub `MVP`
Blockout dungeon, stone brick walls, red carpet, stairs, lighting placeholders, first-person controller, interaction raycast.

### Milestone 4 — Lighting Progression `MVP`
Trigger zones, `LightSequenceController`, torch activation, emissive materials, arcade power-up sequence, SFX.

### Milestone 5 — Arcade Hall `MVP`
Reusable arcade machine prefab, `ProjectData` ScriptableObject, project panels, logos, feature lists, tech stacks, external links.

### Milestone 6 — Tablet + Navigation System `MVP`
`TabletController`, tablet UI sections (Profile, Experience, Skills, Projects, Research, Contact), `NavigationSystem`, NavMesh baking, Guide Me trail rendering (all three styles), Take Me There auto-walk, speed setting integration.

### Milestone 7 — First Demo + Ashvault `MVP`
Additive scene loading, The Invasion: Reforged minigame, Ashvault holographic table + wall panels, video support, return-to-hub flow.

### Milestone 8 — Dungeon Rooms
Bio Corridor, Full Stack Engineering Room, Skills Chamber, Research Laboratory, Contact Sanctuary.

### Milestone 9 — Unity Learning Lab
Coursera-inspired Unity prototypes, arcade stations, descriptions, videos or playable demos, technical notes.

### Milestone 10 — Polish
Lighting improvements, audio, UI animations, tablet polish, trail visual polish, environmental polish, WebGL optimization, browser testing.

### Milestone 11 — Deployment
Itch.io WebGL deploy, GitHub repository, README, `CREDITS.md`, portfolio link, cross-browser testing.

### Milestone 12 — Steam (Optional)
Switch Build Target to Windows, test standalone build, create Steamworks account ($100 fee), store page with screenshots and trailer, submit for review, publish as free-to-play.

---

## Project Positioning

> A playable Unity WebGL portfolio that combines dungeon exploration, arcade-style project showcases, full stack engineering demonstrations, and gameplay programming prototypes into a single interactive CV experience.

This is a polished, scoped, interactive technical showcase designed to communicate:

- What I have built
- What I can build
- How I think about systems
- How I approach gameplay engineering
- How my software engineering background supports game development

---

## Links

|          |                                                                    |
|----------|--------------------------------------------------------------------|
| Itch.io  | [vertex-shift.itch.io](https://vertex-shift.itch.io)               |
| Steam    | *(optional — Phase 2)*                                             |
| GitHub   | [github.com/AndersonGACFilho](https://github.com/AndersonGACFilho) |
| LinkedIn | [linkedin.com/in/agacf](https://linkedin.com/in/agacf)             |
