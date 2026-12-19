# Stick Figure Fighting Game

A 2D browser-based pixel stick figure fighting game built with HTML5 Canvas.

## Features

- **11 playable characters** with unique stats, focuses, and special moves:
  - 🥋 **Basic** — all-rounder with fireball projectiles
  - 🥷 **Ninja** — rushdown fighter with teleport strikes
  - 🤼 **Bruiser** — tank with devastating power grabs
  - 🤸 **Acrobat** — aerial specialist with double jump
  - 💀 **Necromancer** — summoner with up to two skeleton minions
  - ⚔️ **Samurai** — melee swordsman with a lunging sword dash
  - 🤖 **Cyborg** — armored fighter with a ground-traveling shockwave
  - 🥋 **Monk** — rushdown specialist with a launching uppercut
  - 🔫 **Ranger** — ranged-only gunslinger with spread shots and a railgun
  - 🔥 **Pyromancer** — ranged-only zoner with fire bolts and meteors
  - 🩹 **Medic** — support fighter who heals itself and nearby minions
- **4 selectable arenas**: Neon Dojo, Sunken Crypt, Neon City, and Sunset Arena
- **Skeleton minions** with 12 health; normal attacks defeat them in two hits
- **AI opponent** with randomized character selection and archetype-aware attacks
- **Best of 3 rounds** with health bars and round timer
- **Procedural joint-based animation** for idle breathing, walking, jumping, crouching, attacks, hurt reactions, and special moves
- **Particle effects** for hits and special moves

## How to Play

Open `index.html` in any modern web browser. No server or build step required.

### Controls (Player 1)

| Key | Action |
|-----|--------|
| `A` / `D` | Move left / right |
| `W` | Jump |
| `S` | Crouch |
| `F` | Primary attack — melee or ranged depending on fighter |
| `G` | Secondary attack — melee or ranged depending on fighter |
| `H` | Special move |
| `ESC` | Return to character select |

### Game Flow

1. Select your fighter and arena on the character select screen
2. Fight the CPU in best-of-3 rounds
3. Reduce opponent's health to zero or have more health when the timer expires
4. First to win 2 rounds wins the match

## Tech

- Pure HTML5 Canvas + Vanilla JavaScript
- No external dependencies
