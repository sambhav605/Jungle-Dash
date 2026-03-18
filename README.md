# 🌿 Jungle Dash

A 2D side-scrolling platformer game built with Python and Pygame, created as a project for the subject **Computer Graphics and Visualization**.

![Jungle Dash Banner](app.png)

---

## 🎮 About the Game

Jungle Dash is a classic tile-based platformer where the player navigates through jungle-themed levels, collecting diamonds, avoiding enemies, and reaching the exit to advance. The game features multiple levels, a built-in level editor, animated sprites, sound effects, and dynamic backgrounds.

---

## ✨ Features

- Multiple handcrafted levels loaded from data files
- Collectible diamonds with score tracking
- Enemy sprites with patrol/movement logic
- Hazards: water, lava, and forest obstacles
- Moving platforms and bridges
- Dynamic background switching between levels
- Main menu, game over, and level-won screens
- Custom level editor (`level_editor.py`)
- Sound effects on collectible pickup

---

## 🗂️ Project Structure

```
Jungle-Dash/
│
├── main.py              # Main game loop and state management
├── objects.py           # Game object classes (World, Player, Button, etc.)
├── level_editor.py      # Tool to create and edit levels
│
├── assets/              # Images: backgrounds, icons, UI elements
├── levels/              # Level data files
├── player/              # Player sprite sheets
├── tiles/               # Tile sprite images
├── sounds/              # Audio files
│
└── app.png              # Application screenshot / banner
```

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Core programming language |
| Pygame | 2D rendering, input, audio, sprite management |
| OS / Random | File handling and randomization |

---

## 🚀 Getting Started

### Prerequisites

Make sure you have Python 3 and Pygame installed:

```bash
pip install pygame
```

### Run the Game

```bash
python main.py
```

### Run the Level Editor

```bash
python level_editor.py
```

---

## 🕹️ Controls

| Key | Action |
|---|---|
| ← / → Arrow Keys | Move left / right |
| ↑ Arrow Key / Space | Jump |
| Mouse Click | UI button interaction |

---

## 🗺️ How to Play

1. Launch the game and click **Play** on the main menu.
2. Navigate the jungle, collect **diamonds** to increase your score.
3. Avoid **water**, **lava**, and **enemies** — they trigger game over.
4. Reach the **exit** to advance to the next level.
5. Complete all levels to win the game!

---

## 🧩 Level Format

Levels are stored as data files in the `levels/` folder. Each file (`level1_data`, `level2_data`, ...) contains a grid-based map where each number represents a specific tile type (e.g., ground, water, lava, diamond, enemy, exit).

The **level editor** (`level_editor.py`) provides a graphical tool to design and save these levels.

---

## 📸 Screenshot

![Game Screenshot](app.png)

---

## 👨‍💻 Authors

Developed by [sambhav605](https://github.com/sambhav605) as part of the **Computer Graphics and Visualization** course project.

---

## 📄 License

This project is for academic/educational purposes.