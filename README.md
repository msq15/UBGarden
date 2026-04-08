# UBGarden 2025 - 2D Tile-Based Game (JavaFX)

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=java&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-17-4796E3?style=for-the-badge&logo=java&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-7.6-02303A?style=for-the-badge&logo=gradle&logoColor=white)

**UBGarden** is a 2D tile-based puzzle/action game developed as part of an 
Advanced Object-Oriented Programming academic project (L2 Informatique, 
2024/2025) at the University of Bordeaux.

![Gameplay](gameplay.png)

The game runs on a JavaFX game loop and features dynamic level transitions,
an energy/disease system, insecticide mechanics, and randomized enemy 
spawning. The player controls a gardener who must collect carrots to open 
doors, survive wasp and hornet attacks, and rescue a hidden hedgehog.

## Author
**Mohammed Squalli Houssaini**  
*L3 MIAGE — Université de Bordeaux*

## Gameplay Features
- **Game Loop**: 60 FPS JavaFX `AnimationTimer` handling rendering, 
  physics, and input processing.
- **Map Parsing & RLE Compression**: Levels parsed from `.properties` 
  files with a custom Run-Length Encoding decoder for compressed map strings.
- **Multi-Level Worlds**: Dynamic transitions between interconnected levels 
  via doors, unlocked by collecting all carrots in a garden.
- **Energy & Disease System**: Movement costs energy depending on terrain 
  type and active disease level (poisoned apples stack effects); idle 
  recovery mechanic included.
- **Enemy Spawning**: Wasp nests spawn one wasp every 5s; hornet nests 
  spawn one hornet every 10s — only when the gardener is in the garden.
- **Combat**: Insecticide bombs are consumed automatically on enemy 
  collision. Wasps die after one sting or one bomb; hornets require two.

## Software Architecture Highlights
- **Double Dispatch** for pickup resolution: bonuses expose a 
  `pickUpBy(Gardener)` method that delegates back to the typed 
  `pickUp(Apple)` / `pickUp(PoisonedApple)` methods on the gardener — 
  cleanly bypassing Java's lack of dynamic dispatch on method arguments.
- **Factory Pattern** (`SpriteFactory`, `ImageResourceFactory`) for 
  decoupled sprite and resource management.
- **Singleton Pattern** for game configuration and shared resources.
- **Interface-driven Design**: `Walkable`, `Pickupable`, and `Movable` 
  contracts define entity capabilities without inheritance coupling.
- **MVC Architecture**: strict separation between Game Logic (Model), 
  Engine (Controller), and JavaFX rendering (View).

## How to Run

### Prerequisites
- Java Development Kit (JDK) 17
- Gradle (or use the provided wrapper)

### Installation & Execution
```bash
git clone https://github.com/msq15/UBGarden-student-2025.git
cd UBGarden-student-2025
chmod +x gradlew        # Linux/macOS/WSL only
./gradlew run
```

### Controls
| Key | Action |
|-----|--------|
| `↑ ↓ ← →` | Move the gardener |
| `Esc` | Exit the game |

> Insecticides are consumed automatically on enemy collision 
> if available in inventory.

## Project Structure
```
src/main/java/fr/ubx/poo/ubgarden/
├── game/
│   ├── engine/        # Game loop, input handling, collision detection
│   ├── go/            # Game Objects
│   │   ├── bonus/     # Pickups: Apples, Carrots, Insecticides
│   │   ├── decor/     # Static elements: Grass, Trees, Doors, Nests
│   │   └── personage/ # Entities: Gardener, Wasps, Hornets
│   ├── launcher/      # Configuration & map parsing (.properties)
│   └── view/          # JavaFX rendering, Sprite and Image factories
└── Main.java
```
