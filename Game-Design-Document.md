# 📜 Game Design Document

Welcome to the **Game Design Document (GDD)** for **Project D**

---

## 🎮 Game Overview

| Feature       | Description |
|--------------|-------------|
| **Genre**     | 2D Action Platformer |
| **Engine**    | Unity (Version: 2022.3.55f1) |
| **Perspective** | Side-scroller |
| **Target Platform** | Windows (mobile/console TBD) |
| **Input System** | Unity New Input System |
| **Art Style** | Retro pixel-art |
| **Theme** | Cyberpunk, Corporate Dystopia |

---

## 🧠 Narrative & Setting

> *"In a hyper-capitalist world, mind control is the currency of a certain group of beings..."*

You are a former employee turned vigilante in a megacorp high-rise, seeking revenge and redemption. Armed with a mysterious **Deneuralizer Gun** and Powerful **Weapons** found from destroying your enemies, you ascend floors to free—or eliminate—the brainwashed workforce.

- **Location**: Corporate skyscraper with diverse floors
- **Tone**: Dark, satirical, and mysterious
- **Story Arc**:
  - Level 1: Learn mechanics, rescue allies, fight a boss
  - Level 2: Start to learn more and more about the lore of the story, and decide to free or destroy the brainwashed NPC's. Fight a boss.
  - Level 3: TBC...

---

## 🧩 Core Gameplay Mechanics

### Movement
- Walk, run, jump, double-jump, Triple-jump
- Dash (tap Left Shift)
- Wall sliding & wall jumping

### Combat
- **Melee Weapons**: Close-range slashing
- **Ranged Weapons**: Projectile-based guns
- **Deneuralizer Gun**: Use to free NPC's from being brainwashed
- **Liberation vs. Elimination**: Enemies can be freed or killed

### Weapon System
- Pick up weapons (press **E**)
- Two types of weapons can be found: Melee Type and Long Range
- One active weapon at a time
- Players can mix between types of attacks to get maximum damage and efficiency

---

## 🔓 Liberation System

Players can **free** certain enemies using the Deneuralizer Gun instead of killing them.

| Action | Consequence |
|--------|-------------|
| Free Enemy | Gain loyalty, open blacksmiths, healers, and Upgrade shops |
| Eliminate Enemy | Lose potential upgrades and the mechanic itself, but clear the path |

---

## 📈 Progression

| Element       | Details |
|---------------|---------|
| **Levels**     | Floors of a tower; but stretched by the unknown beings to imitate a Never Ending Maze |
| **Checkpoints** | After every major section |
| **Upgrades**   | Buyable upgrades: health, dash cooldown, energy boost |
| **Currency**   | Dropped by enemies or found in safes |

---

## 🎨 Art & Assets

- **Style**: Pixel-art with cyberpunk themes
- **Asset Size**: 16x16, 32x32 standard tiles
- **Tools**: Aseprite, Unity Sprite Atlas
- **Visuals**:
  - Neon lights, reflective floors
  - Corrupt corporate signage
  - Flickering office lights

---

## 📊 UI & HUD

- Top-right: **Health Bar** (custom sprite/slider)
- Bottom-center: **Energy bar** for Deneuralizer
- Corner indicators: Weapon type and ammo
- Enemy status: Freed (🧠) or Dead (☠️)

---

## 🧠 AI & Enemies

| Type | Behavior |
|------|----------|
| Worker | Basic melee chaser |
| Engineer | Ranged with slow charge-up |
| Drone | Hovers and fires from above, uses an invisible ray to kill player |
| Robot | Uses futuristic plasma weapon, switches to melee when player is in close range |
| CEO (Boss) | Multi-phase, summoning minions |

---

## 🧱 Technical Systems

| System | Description |
|--------|-------------|
| **PlayerController** | Modular, split by movement, jump, input |
| **WeaponHandler** | Manages equipped weapon |
| **Damage System** | Shared interface `IDamageable` for both player/enemy |
| **Health System** | Abstract `Health` component (used in player & enemy) |
| **UI Sync** | Health bar sync via event-driven `OnHealthChanged` |
| **Scene Management** | Level transitions via `LevelManager` script |

---

## 🛠️ Development Practices

- Uses **SOLID** principles
- Event-based architecture (`Action` delegates)
- No monolithic “God” classes
- Modular folders: `Player/`, `Enemy/`, `Common/`, `UI/`, `Weapons/`
- ScriptableObjects for configurable data (WIP)

---

## 🚧 Current Features

| Feature | Status |
|---------|--------|
| Movement, Jump, Dash | ✅ Complete |
| Melee Weapon | ✅ Complete |
| Ranged Weapon | ✅ Complete |
| Pickup System | ✅ Complete |
| Enemy Damage & AI | ✅ Complete |
| Player Health System | ✅ Complete |
| UI Integration | ✅ Complete |
| Level Creation | 🔄 WIP |
| NPCs | 🔄 WIP |
| Liberation System | 🔄 WIP |
| Boss Fight | 🔲 Not Started |

---

## 🧪 Testing & Debugging

- All systems tested in Unity Play mode
- Debug Gizmos for melee range, firepoint
- Console logs for hit confirmations
- Health regeneration toggle for debug

---

## 🧾 Licensing & Credits

- MIT Licensed
- Open-source sprites credited in `Assets/Attributions.txt`
- Internal pixel-art by team

---

<div align="center">
  <strong>🚀 Ready to free some minds?</strong><br>
  <em>Thank you for reading our GDD.</em><br>
  — Team Koshto Studio
</div>
