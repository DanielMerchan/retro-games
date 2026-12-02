# Retro games

Index of my homebrew games and experiments for classic consoles, grouped by console.
Each game lives in its own repository and is included here as a git submodule.

```sh
git clone --recurse-submodules https://github.com/DanielMerchan/retro-games.git
```

## Sega

### Master System

| Project | Description | Folder |
|---|---|---|
| [sms-gridrider](https://github.com/DanielMerchan/sms-gridrider) | Gridrider: an isometric trail game for the Sega Master System | `sega/master-system/sms-gridrider` |
| [sms-pacman](https://github.com/DanielMerchan/sms-pacman) | My first Master System game, built with devkitSMS | `sega/master-system/sms-pacman` |

### Saturn

| Project | Description | Folder |
|---|---|---|
| [saturn-sgl-tutorial](https://github.com/DanielMerchan/sega-saturn-sgl-tutorial) | Samples written while learning the Sega Graphics Library (SGL) | `sega/saturn/saturn-sgl-tutorial` |

## Nintendo

### NES

| Project | Description | Folder |
|---|---|---|
| [nes-hello-world](https://github.com/DanielMerchan/nes-hello-world) | Hello-world project for an 8-bit NES game | `nintendo/nes/nes-hello-world` |

## Toolchains

Linked only, not included as submodules.

| Console | Repository |
|---|---|
| Master System | [devkitSMS](https://github.com/DanielMerchan/devkitSMS) (fork): libraries and tools for C development with SDCC |
| Master System | [sms-game-template](https://github.com/DanielMerchan/sms-game-template) (private): starter project that new Master System games are created from |
| Saturn | [joengine workspace](https://github.com/DanielMerchan/sega-saturn-joengine-workspace) (fork): Jo Engine demos and tests |

## Conventions

| Console | Repo prefix | Topics | Folder here |
|---|---|---|---|
| Sega Master System | `sms-` | `sega-master-system` `sms` `devkitsms` `homebrew` `retro-games` | `sega/master-system/` |
| Sega Saturn | `saturn-` | `sega-saturn` `homebrew` `retro-games` | `sega/saturn/` |
| NES | `nes-` | `nes` `homebrew` `retro-games` | `nintendo/nes/` |

Browse one console on GitHub with a topic filter, for example
[`topic:sega-master-system`](https://github.com/DanielMerchan?tab=repositories&q=topic%3Asega-master-system).

### Adding a game

1. Create the repository as `<prefix><game-name>` and add the console topics.
   Master System games start from `sms-game-template`.
2. Add it here and list it in the table above:

   ```sh
   git submodule add https://github.com/DanielMerchan/<repo>.git <vendor>/<console>/<repo>
   git commit -am "Add <repo>"
   ```

### Updating to the latest commits

```sh
git submodule update --remote
git commit -am "Bump games"
```
