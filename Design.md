# 🦇 Castlevania (1986) – Game Design Analysis

## 1. Narrative Structure

### Background Storyline

Castlevania (1986), developed by Konami for the Nintendo Entertainment System (NES), follows Simon Belmont, a vampire hunter from the Belmont clan. Every 100 years, Count Dracula resurrects and threatens humanity. Simon enters Dracula’s castle wielding the legendary whip "Vampire Killer" to defeat him.

The narrative structure is linear:

- Setup: Dracula has returned.
- Progression: Simon advances deeper into the castle.
- Climax: Final confrontation with Dracula.
- Resolution: Dracula is defeated and the castle collapses.

Storytelling relies on environmental design, enemy theming, and music rather than dialogue.

---

# 2. Level-by-Level Analysis

---

## Stage 1 – Castle Entrance

**Difficulty:** Low  
**Design Purpose:** Introduce movement, combat timing, and sub-weapons.

### Enemies

| Enemy      | Behavior                     | Design Function |
|------------|------------------------------|-----------------|
| Zombie     | Slow forward movement        | Teaches whip timing |
| Bat        | Erratic parabolic flight     | Disrupts jumping |
| Skeleton   | Throws bones in arc          | Controls space |

### Boss

| Boss      | Behavior                     | Difficulty Role |
|-----------|------------------------------|-----------------|
| Giant Bat | Large aerial movement pattern | First skill check |

### Items / Power-Ups

| Item        | Function |
|-------------|----------|
| Knife       | Straight projectile |
| Holy Water  | Area damage |
| Hearts      | Ammo resource |
| Hidden Meat | Health recovery |

### Collision Layout

- Flat terrain
- Basic stairs
- Simple platforming
- Introductory collision logic

### Stage Image

<p align="center">
<img src="https://github.com/buenozdiaz14/Proyecto1Castlevania/blob/Wiki/Wiki_Content/StageCastlevania/stage1.png?raw=true" width="600">
</p>

---

## Stage 2 – Interior Halls

**Difficulty:** Medium  

### Enemies

| Enemy        | Behavior | Design Function |
|--------------|----------|-----------------|
| Medusa Head  | Wave-like horizontal flight | Forces jump precision |
| Panther      | Fast leap attack | Punishes slow reaction |
| Skeleton     | Bone projectile | Adds ranged pressure |

### Boss

| Boss   | Behavior | Difficulty Role |
|--------|----------|-----------------|
| Medusa | Projectile attacks | Introduces complex patterns |

### Items

| Item      | Function |
|-----------|----------|
| Axe       | Arcing projectile |
| Cross     | Boomerang attack |
| Stopwatch | Freezes enemies |

### Collision Layout

- Narrow platforms
- Increased verticality
- More aerial collision risk

### Stage Image

<p align="center">
<img src="https://github.com/buenozdiaz14/Proyecto1Castlevania/blob/Wiki/Wiki_Content/StageCastlevania/stage2.png?raw=true" width="600">
</p>

---

## Stage 3 – Library

**Difficulty:** Medium-High  

### Enemies

| Enemy          | Behavior | Design Function |
|----------------|----------|-----------------|
| Flea Man       | Erratic bouncing | Breaks player rhythm |
| Ghost          | Floating approach | Persistent pressure |
| Armored Knight | High durability | Encourages sub-weapons |

### Boss

| Boss        | Behavior | Difficulty Role |
|-------------|----------|-----------------|
| The Mummies | Dual coordinated attacks | Divided attention challenge |

### Collision Layout

- Vertical drops
- Tight corridors
- Elevated enemy positions

### Stage Image

<p align="center">
<img src="https://github.com/buenozdiaz14/Proyecto1Castlevania/blob/Wiki/Wiki_Content/StageCastlevania/stage3.png?raw=true" width="600">
</p>

---

## Stage 4 – Catacombs

**Difficulty:** High  

### Enemies

| Enemy         | Behavior | Design Function |
|---------------|----------|-----------------|
| Bone Pillar   | Fire projectiles | Area denial |
| Knight        | Slow but durable | Damage sponge |
| Flying Demon  | Aerial dive | Forces spacing |

### Boss

| Boss                  | Behavior | Difficulty Role |
|-----------------------|----------|-----------------|
| Frankenstein & Igor   | Dual pressure fight | Multi-threat management |

### Collision Layout

- Confined spaces
- Layered platforms
- High enemy density

### Stage Image

<p align="center">
<img src="https://github.com/buenozdiaz14/Proyecto1Castlevania/blob/Wiki/Wiki_Content/StageCastlevania/stage4.png?raw=true" width="600">
</p>

---

## Stage 5 – Clock Tower

**Difficulty:** Very High  

### Enemies

| Enemy        | Behavior | Design Function |
|--------------|----------|-----------------|
| Medusa Head  | Constant wave motion | Jump disruption |
| Axe Knight   | High arc projectile | Forces positioning |

### Boss

| Boss  | Behavior | Difficulty Role |
|-------|----------|-----------------|
| Death | Multiple scythe projectiles | Precision mastery test |

### Collision Layout

- Moving gears (dynamic platforms)
- Narrow landing zones
- Heavy fall punishment

### Stage Image

<p align="center">
<img src="https://github.com/buenozdiaz14/Proyecto1Castlevania/blob/Wiki/Wiki_Content/StageCastlevania/stage5.png?raw=true" width="600">
</p>

---

## Stage 6 – Throne Room

**Difficulty:** Extreme  

### Enemies

| Enemy | Behavior | Design Function |
|-------|----------|-----------------|
| Mixed enemy reuse | Combined patterns | Final mastery test |

### Boss

| Boss     | Behavior | Difficulty Role |
|----------|----------|-----------------|
| Dracula  | Two-phase teleporting fight | Final mechanical test |

### Collision Layout

- Minimal space
- Boss teleport triggers
- High-risk knockback zones

### Stage Image

<p align="center">
<img src="https://github.com/buenozdiaz14/Proyecto1Castlevania/blob/Wiki/Wiki_Content/StageCastlevania/stage6.png?raw=true" width="600">
</p>

---

# 3. Gameplay

## Core Mechanics

- 2D side-scrolling platformer.
- Fixed jump arc (no air correction).
- Primary whip weapon.
- Sub-weapons consume hearts (ammo).
- Knockback when damaged.
- Lives and limited continues.
- Time limit per stage.

---

## Game Rules

| Rule | Effect |
|------|--------|
| Player health reaches zero | Lose one life |
| Player falls into pit | Instant death |
| Timer reaches zero | Instant death |
| Boss defeated | Orb spawns |
| Orb collected | Stage completed |

---

## Object Categories

### Player Character Object

| Property | Description |
|----------|------------|
| Position (X,Y) | Tile-based coordinates |
| Health | Damage capacity |
| Lives | Remaining attempts |
| Heart Count | Ammo resource |
| Equipped Sub-Weapon | Current special attack |
| Jump State | Grounded/Airborne |
| Attack State | Idle/Whip/Sub-weapon |

---

### Non-Player Characters (Enemies)

| Property | Description |
|----------|------------|
| Position | Spawn location |
| Movement Pattern | AI behavior |
| Damage Value | Player damage |
| Health Value | Enemy durability |
| Collision Box | Hit detection area |

---

### Room Objects

| Object Type | Function |
|------------|----------|
| Solid Tiles | Block movement |
| Platforms | Standable surfaces |
| Stairs | Special vertical movement |
| Moving Gears | Dynamic platforms |

---

### Scoring / Health Objects

| Object | Effect |
|--------|--------|
| Small Heart | +1 ammo |
| Large Heart | +5 ammo |
| Hidden Meat | Restore health |
| Money Bag | Increase score |
| Orb | End stage |

---

## Events and Triggered Actions

| Event | Triggered Action |
|-------|-----------------|
| Attack button pressed | Spawn whip hitbox |
| Sub-weapon button pressed | Consume heart, spawn projectile |
| Player hit by enemy | Reduce health, apply knockback |
| Player collects heart | Increase ammo |
| Boss HP = 0 | Spawn orb |
| Timer = 0 | Player death |

---

# 4. Controls

## NES Controller Mapping

| Button | Action |
|--------|--------|
| D-Pad Left/Right | Move |
| D-Pad Up | Climb stairs |
| D-Pad Down | Descend stairs |
| A Button | Jump |
| B Button | Attack |
| Start | Pause |

<p align="center">
<img src="https://github.com/buenozdiaz14/Proyecto1Castlevania/blob/Wiki/Wiki_Content/StageCastlevania/controls.jpeg?raw=true" width="600">
</p>
---

## Control Design Analysis

- Jump trajectory is fixed.
- Attacks briefly lock movement.
- Stairs override normal movement logic.
- Knockback can cause positional punishment.

The control rigidity reinforces precision-based difficulty and intentional design tension.

---

# Conclusion

Castlevania (1986) demonstrates:

- Structured linear progression
- Precision-based mechanical design
- Strategic enemy placement
- Gradual difficulty escalation
- Minimal narrative but strong thematic cohesion

It remains a foundational example of early action-platformer design.