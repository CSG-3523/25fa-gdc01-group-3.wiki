# Project Concept

**Game Title**: Testing Grounds

**Genre**: Survival, Casual

**Core Objective**: Survive the wasteland that used to be earth, dodge enemies, collect biodata, solve puzzles with biodata inventory, etc   

**Theme/Goal**: Post apocalypse

**Main Gameplay Focus**:exploration 

---
# 1. Player Control

In this game, you control a human.  
- **Controller Type**: Keyboard & Mouse, Console Controller
- **Perspective**: Third-person/Isometric 
- **Basic Actions**: Walk, Run, Jump, Crouch(?), Attack
- **Special Interactions**: Environmental interactions (doors, pick up items, etc.), Talk to NPCs(?)

---
# 2. Game Mechanics

- **Core Mechanics**: Finding creatures, scanning creatures, avoiding hostile creatures, solving puzzles, using inventory to interact with world 
- **Resources**: inventory, bio-data, hp
- **Rules**:  
  - **Resource Usage**: health is drained by getting hit by hostiles, scan bio-life, bio life matter gives u boosts in inventory, use bio life to solve puzzles (insert like keys) 
  - **Action Limitations**: limited by strength level and what biodata u have, all stats subject to change via biodata buffs
  - **Penalties for Failure**: every death, randomly lose 2 biodata 
- **Conflict**: surviving hostile world, time limit
- **Boundaries**: cliffs, rocks, buildings, level boxes, border
- **Outcomes**:  
  - **Winning Conditions**: get to the pickup point by the end of the timer 
  - **Failure Conditions**: not at the pickup point at timer end 
  - **Rewards**: biodata buffs, unlocking new paths foward

---
# 3. Game Loop

## Introduction

- **Initial Action**: Start Game
- **Player Decision**: Speak to [whoever's in charge of the bunker]
- **Result**: Trigger Call To Action Tutorial
- **Feedback**: Enter cutscene tutorial - disabled controls, begin character dialogue
- **Repetition**: Explore bunker for lore (maybe some npcs or interactable objects)

**Call To Action Tutorial:** Player is given overall goal for the game. Upon completion, Player begins Basics Tutorial (optional).

**Basics Tutorial:** Player learns:
- UI (health, etc. see below)
- Movement using controller type (see above)
- Basic actions (again, see above)
- Combat tutorial??

Upon tutorial completion, Player begins Level 1.

## Level 1

- **Initial Action**: Explore area
- **Player Decision**: Enter combat
- **Result**: Unlock animal log? Receive whatever that animal drops
- **Feedback**: Combat SFX, health bar updates, notified by UI if item gained is new
- **Repetition**: Explore area
<br />

- **Initial Action**: Explore area
- **Player Decision**: Interact with a non-combat object that you can get resources from
- **Result**: Gain drops from object
- **Feedback**: Object changes to its "plundered" state or disappears, notified by UI if item gained is new
- **Repetition**: Explore area
<br />

- **Initial Action**: Explore area
- **Player Decision**: _______ (e.g., solve a puzzle, fight an enemy, explore)  
- **Result**: _______ (e.g., gain item, unlock area, lose health)  
- **Feedback**: _______ (e.g., visual cues, sound effects, score updates)  
- **Repetition**: _______ (e.g., continue to solve puzzles, fight enemies, explore more areas)
<br />

- **Initial Action**: _______ (e.g., start level, enter area, talk to NPC)  
- **Player Decision**: _______ (e.g., solve a puzzle, fight an enemy, explore)  
- **Result**: _______ (e.g., gain item, unlock area, lose health)  
- **Feedback**: _______ (e.g., visual cues, sound effects, score updates)  
- **Repetition**: _______ (e.g., continue to solve puzzles, fight enemies, explore more areas)

---
# 4. Sound & Effects

- **Action Sound Effects**: Crafting, Item Pick-Up, Walking  
- **Environmental Sounds**: Desert/Post-Apocalyptic ambiance and music, Damage taken SFX  
- **Visual Effects**: Confetti VFX when item crafted/delivered  

---
# 5. User Interface

- **Main UI Elements**: Inventory, Quest menu(?), Time Elapsedl, Health, Equipped Item  
- **Start Screen**: Title, Level 1 and Level 2 button, Exit Button
- **End Screen**: Completion Time, Congratulations, Exit and Restart Buttons

---
# 6. Other Features

- **Key Features**:  
  - **[Feature 1]**: _______ (e.g., relaxing gameplay, puzzle-solving elements)  
  - **[Feature 2]**: _______ (e.g., replayability, hidden objectives)  
  - **[Feature 3]**: _______ (e.g., accessibility features, multiplayer)
  ---