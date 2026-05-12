#  Interactive Character Experience System (Unity Project)

##  Project Description
This Unity project is an interactive character-based experience where the player navigates a small gameplay environment, interacts with NPCs (Guard and Popstar), and follows a structured progression system leading to a final concert scene.

The system focuses on:
- Character interaction and animation control
- UI-based decision prompts (Y/N choices)
- Centralized game state management
- Audio-driven interaction sequences
- Scene transition system

---

## 🎮 Controls

### Movement
- W / A / S / D → Move player
- Mouse → Look around

### Interaction
- **Y** → Confirm interaction / Yes
- **N** → Decline interaction
- **1** → Trigger extra Popstar dance option
- **J** → End concert and return to menu

### Special
- Space → Jump
- H → Toggle dance mode

---

## System Architecture Overview

This project uses a **Central Control Architecture** built around a GameManager system.

### Core Systems:

#### 1. GameManager (Central Controller)
- Manages global game states:
  - Interaction state
  - Pause state
  - Dance state
- Controls player enable/disable logic
- Handles scene transitions

#### 2. Interaction System
- `Interactable.cs` handles NPC interactions
- `Interactions.cs` manages UI display
- Uses a shared panel system for all prompts

#### 3. Player System
- CharacterController-based movement
- Camera rotation system
- Animation blending based on movement
- Dance system with camera switching

#### 4. Popstar Event System
- Multi-stage interaction (song → dance → concert end)
- Audio-driven performance logic
- Player-triggered ending sequence (Press S)

---

## Gameplay Flow

1. Game starts → Objective message appears
2. Player goes to guard → receives instructions
3. Player proceeds to stage area
4. Popstar interaction begins
5. Player triggers events (dance, interaction, performance)
6. Player presses **J** → concert ends
7. Scene transitions back to Menu

---

##  Key Features

- Centralized game architecture
- NPC interaction system
- Real-time UI prompt system
- Animation-driven character system
- Audio interaction events
- Scene management system
- Clean separation of systems (Player / UI / Manager / NPC)

---

##  How to Run

1. Open project in Unity (recommended version: 2021+)
2. Open scene: `Menu.unity`
3. Press Play

---

##  Repository Notes

- Scripts are organized by system
- Scenes stored in `/Assets/Scenes`
- UI managed through reusable Interaction Panel
- GameManager controls global state flow

---

## 👨‍💻 Author
Wakhile Dlamini
