# Gymnasiearbete

A 2D top-down action/RPG prototype built in C# with **MonoGame** and **MonoGame.Extended** as a Swedish *Gymnasiearbete* (upper secondary school graduation project) by Kevin, Lucas, and Viggo.

## Features

- **ECS Architecture**: Built with `MonoGame.Extended.ECS` (`WorldBuilder`) using dedicated systems for spawning, AI behaviors, player input, movement, tweening, multi-segment entities, collisions, health/lifecycle, and rendering.
- **Animated 2D Sprites**: `AnimatedSprite` / `SpriteSheet` animations for the player and enemies. Slimes are active in the demo, with skeletons, zombies, and multi-segment centipedes also prototyped in `EntityFactory`.
- **Tiled Map Rendering**: Renders `tileMapGyar.tmx` using `MonoGame.Extended.Tiled` with an orthographic camera and zoom controls.
- **Layered Collision Detection**: Quadtree-based collision layers (`MonoGame.Extended.Collisions`) separating player and enemy collision, hitbox, and hurtbox layers.
- **Enemy AI & Spawners**: Configurable AI behaviors (`BehaviorSystem`: `GoTowards`, `Avoid`, and `Circle` with idle/targeting transitions) paired with timed enemy spawners (`SpawnerSystem`).
- **Combat & Equipment Scaffolding**: Support for melee slash and ranged projectile attacks.
- **SQLite Save System**: Persistent saves managed by `SaveManager` (stored in `Saves/GameSaves.db`) supporting up to 3 save slots, play-time tracking, automatic saving when returning to the menu, and a **Continue** / **Load** menu flow.

## Tech Stack

| Component | Technology |
| --- | --- |
| Language / Runtime | C# / .NET 8 (`net8.0`) |
| Game Framework | MonoGame (`MonoGame.Framework.DesktopGL` `3.8.2.1105`) |
| Extensions & ECS | `MonoGame.Extended` `4.0.4` + Content Pipeline |
| UI | Custom UI (`Game/Custom/UI`) + `Gum.MonoGame` `2025.3.16.1` |
| Persistence | `System.Data.SQLite` `1.0.119` |
| Maps | Tiled (`.tmx` / `.tsx`) |

## Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

Local MonoGame Content Builder tools are defined in `Game/.config/dotnet-tools.json` and restored automatically during `dotnet restore`.

### Run the Game

```bash
git clone https://github.com/DustyKevin44/Gymnasiearbete.git
cd Gymnasiearbete
dotnet run --project Game/Game.csproj
```

You can also open `Gymnasiearbete.sln` in Visual Studio, Rider, or VS Code and run the `Game` project from there.

### First Launch

On first launch, select **Load** → **New Save** to create a save slot, then click the slot to start the game. Once a save exists, a **Continue** button appears on the main menu.

## Controls

| Input | Action |
| --- | --- |
| `W` / `A` / `S` / `D` | Move |
| `Space` | Dash |
| `Left Click` | Primary attack (when a weapon is equipped) |
| `1` / `2` | Zoom camera out / in |
| `Esc` | Save and return to the main menu |
| Gamepad `Back` | Exit game |

## Project Structure

```text
Gymnasiearbete/
├── Gymnasiearbete.sln
└── Game/
    ├── Game.csproj
    ├── Game1.cs
    ├── Global.cs
    ├── Content/              # Textures, spritesheets, fonts, audio, shaders, Tiled maps, Gum UI
    └── Custom/
        ├── Components/       # ECS data components
        │   └── Systems/      # ECS update/render systems
        ├── Debug/            # Debug console and helpers
        ├── Experimental/     # Multi-segment / chain prototypes
        ├── Factories/        # EntityFactory (player, enemies, weapons, projectiles)
        ├── GameStates/       # Menu, load menu, and main gameplay states
        ├── Graphics/         # Sprite and pixel helpers
        ├── Input/            # InputManager and keybind definitions
        ├── PathfindingFiles/ # Pathfinding experiments
        ├── Saving/           # SQLite SaveManager
        ├── Static/           # Melee and ranged attack logic
        ├── UI/               # Custom UI elements and buttons
        └── Utilities/        # Shared utility helpers
```

## Authors

- **Kevin**
- **Lucas**
- **Viggo**
