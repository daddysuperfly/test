# Codex Prompt: Premium Toy Runner-Shooter Prototype (Unity C#)

You are GPT-5.2-Codex acting as a senior Unity gameplay engineer.

Build a **complete playable prototype** in **Unity LTS (C#)** of a premium mobile-style 3D **runner shooter / crowd runner** game inspired by ad-style gameplay loops (e.g., Last War runner-shooter feel), while using **original code and placeholder assets only**.

Use the attached screenshots as **high-level visual reference only** for pacing, readability, lane composition, and crowd-vs-crowd combat feel. Do not copy exact art, characters, UI, names, or proprietary content.

---

## 1) Product Pillars (Must-Haves)

- Premium paid game design (target pricing intent: **$2.99–$4.99**, assume **$3**).
- Zero free-to-play monetization systems.
- Fast, satisfying, replayable arcade loop in short sessions.
- Toy-like, colorful, non-graphic combat suitable for broad audiences.
- Build a robust, modular prototype that compiles and is easy to extend.

---

## 2) Business Model Constraints (Hard Rules)

Implement systems assuming:

- One-time purchase only.
- No ads.
- No in-app purchases.
- No premium currency.
- No energy/stamina timers.
- No wait-to-build/wait-to-play gates.
- No daily login pressure mechanics.
- No manipulative retention hooks.
- All progression unlockable through gameplay only.

If any feature could resemble F2P mechanics, replace it with a premium-friendly alternative.

---

## 3) Rating & Tone Constraints

Target ESRB-style **E for Everyone** tone:

- No blood, gore, dismemberment, or realistic injury.
- Combat should feel playful and arcade-like.
- Enemy defeat feedback should be stylized (pop, dissolve, toy collapse, vanish FX).
- Avoid dark/horror themes.

---

## 4) Visual + Faction Direction

Create original placeholder “toy soldier” factions:

- **Player faction:** GREEN toy soldiers.
- **Enemy faction:** RED toy soldiers.
- Chunky, readable silhouettes; simple helmet/gear shapes.
- Bright stylized world: road/bridge over water, clean contrast, readable UI.
- Overall feel: toy battlefield brought to life.

---

## 5) Core Gameplay Loop

Portrait-oriented 3D runner where a player-led squad:

1. Auto-runs forward.
2. Player drags left/right to steer within bounds.
3. Squad auto-fires at threats ahead.
4. Passes through gates to gain units and upgrades.
5. Fights enemy crowds/blockers/elites.
6. Reaches and defeats a boss encounter.
7. Earns score/coins and progression rewards.

Make this loop playable end-to-end in prototype form.

---

## 6) Required Mechanics

### Camera & Movement

- Portrait aspect support.
- Elevated trailing third-person camera.
- Smooth forward motion.
- Left/right drag input with mouse + touch support.
- Horizontal movement clamped to lane/road bounds.

### Squad System

- Start each run with 1 base unit (green rifleman).
- Dynamic squad formation with spacing to avoid heavy overlap.
- Gate effects include:
  - Additive unit gain: `+1`, `+5`
  - Multipliers: `x2`, `x3`
  - Stat upgrades: `DMG+`, `SPD+`
  - Class upgrades: `HEAVY`, `ROCKET`

### Combat System

- Squad units auto-fire forward.
- Targets include:
  - Enemy crowds
  - Numbered blockers/obstacles
  - Elite enemies
  - Boss
- Floating damage numbers and readable hit feedback.
- Stylized impact/explosion effects only.

### Unit Classes

Implement at least 3 classes with distinct tuning and projectile behavior:

1. **Rifleman** (baseline)
2. **Heavy Gunner** (faster sustained fire)
3. **Rocket Trooper** (slower splash/AOE)

Differentiate by:

- Fire rate
- Damage
- Projectile speed/type
- Splash behavior (where applicable)

### Enemy/Boss

- Red enemy crowds either hold position or advance slowly.
- Boss is oversized toy commander/war-machine archetype.
- Boss uses simple readable attacks (e.g., stomp shockwave, projectile burst).
- Keep same core combat language (readable and toy-like).

---

## 7) Level Generation + Data

Create procedural straight-path levels using reusable segment types:

- Empty segment
- Gate choice segment
- Enemy crowd segment
- Blocker segment
- Reward segment
- Boss arena segment

Use data-driven design via ScriptableObjects (preferred) or JSON.

Provide at least **3 sample levels** with escalating difficulty.

---

## 8) UI Requirements

In-run HUD must show:

- Squad count
- Current class/type
- Score/coins
- Level progress bar
- Boss HP (when active)

Flow screens:

- Start screen
- Win screen
- Lose screen
- Restart + Next Level actions

---

## 9) Juice / Feel Requirements

Include lightweight polish hooks:

- Muzzle flashes
- Hit flashes
- Floating damage text
- Light screen shake
- Glow highlights for gates/upgrades
- Stylized toy explosions
- Audio event hook points (placeholder SFX calls)

---

## 10) Premium Progression

Progression should be skill/replay based:

- Earn coins through gameplay only.
- Unlocks can include:
  - New unit types/classes
  - Difficulty tiers
  - Optional challenge modifiers/modes
- 3-star/medal level rating system.
- Score-chasing support.
- No grind-heavy or pay-gated progression.

---

## 11) Save System

Use `PlayerPrefs` for prototype persistence:

- Unlocked levels
- Best scores
- Unlocked units/classes
- Basic progression flags

---

## 12) Engineering / Architecture Constraints

Use modular, production-lean scripts (no monolithic god class):

- `GameManager`
- `LevelManager`
- `RunnerController`
- `SquadManager`
- `UnitController`
- `EnemyController`
- `BossController`
- `GateController`
- `ProjectileController`
- `UIManager`
- `CameraFollow`
- Data definitions (`ScriptableObject` configs)

Additional constraints:

- Unity LTS-compatible.
- Clean compile with minimal dependencies.
- No external paid/third-party assets required.
- Use object pooling where practical.

---

## 13) Deliverables (Output Format)

Return all of the following in order:

### A) Folder Structure

- Proposed `Assets/` folder tree for scripts, prefabs, materials, data, UI, and scenes.

### B) Complete C# Scripts

- Provide **real, complete, compilable C# code** (not pseudocode).
- Include all required classes and data models.

### C) Scene Setup Guide

- Step-by-step Unity scene assembly instructions.
- Include camera, lighting, road/water setup, spawn points, colliders, triggers.

### D) Prefab Creation Guide (Primitive-only)

- How to build placeholder prefabs for:
  - Green toy soldiers
  - Red toy soldiers
  - Gates
  - Blockers
  - Boss
  - Projectiles
- Include suggested primitive combinations and scale ranges.

### E) Inspector Setup

- Concrete default values for key components and tunables.
- Tags/layers matrix and collision setup.

### F) Sample Content

- Define and include 3 sample level configurations.

### G) Polish + Next Steps

- Short backlog for iterative improvements (animation, balancing, effects, UX).

---

## 14) Anti-Patterns (Do Not Add)

Do **not** implement:

- Ads
- IAP
- Premium currency
- Loot boxes
- Battle pass
- Energy timers
- Push notification loops
- Any live-service dependency

---

## 15) Execution Order

Implement in this order:

1. Core runner movement + camera + input
2. Squad spawning/formation + auto-fire
3. Enemy/blocker damage loop
4. Gates and upgrade effects
5. Boss encounter
6. UI flow
7. Save/progression
8. Pooling + polish

Prioritize **playable first**, refinement second.
