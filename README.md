# Stick Figure Fighting Game

A 2D browser-based pixel stick figure fighting game built with HTML5 Canvas.

## Features

- **8 playable characters** with unique stats and special moves:
  - 🥋 **Basic** — balanced all-rounder with fireball projectiles
  - 🥷 **Ninja** — fast and agile with teleport strikes
  - 🤼 **Bruiser** — slow tank with devastating power grabs
  - 🤸 **Acrobat** — aerial specialist with double jump
  - 💀 **Necromancer** — summons up to two skeleton minions that deal low damage
  - ⚔️ **Samurai** — precise lunging sword dash
  - 🤖 **Cyborg** — armored fighter with a ground-traveling shockwave
  - 🥋 **Monk** — fast strikes with a launching uppercut
- **4 selectable arenas**: Neon Dojo, Sunken Crypt, Neon City, and Sunset Arena
- **Skeleton minions** with 12 health; normal attacks defeat them in two hits
- **AI opponent** with randomized character selection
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
| `F` | Punch |
| `G` | Kick |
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
