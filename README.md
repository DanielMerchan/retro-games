# Retro games

Index of my homebrew games and experiments for classic consoles, grouped by console.
Each game lives in its own repository; the public ones are included here as git submodules.

The finished games are published as **RetroCodeCats**: downloads on [itch.io](https://retrocodecats.itch.io/), videos on [YouTube](https://www.youtube.com/@retrocodecats), the development diary on [Instagram](https://www.instagram.com/retrocodecats/), and every other link at [RetroCats Universe](https://linktr.ee/retrocatsuniverse).

```sh
git clone --recurse-submodules https://github.com/DanielMerchan/retro-games.git
```

## Sega

### Master System

| Project | Description | Folder |
|---|---|---|
| [sms-gridrider](https://github.com/DanielMerchan/sms-gridrider) | **Gridrider**: an isometric trail game in C with devkitSMS. Riders leave a trail behind them on a walled grid: a twelve-level campaign on scrolling arenas against five kinds of rival, and versus for two players or against the CPU; tested on a real Master System. Version 1.0 is out: [itch.io](https://retrocodecats.itch.io/gridrider), [download](https://github.com/DanielMerchan/sms-gridrider/releases/latest), [trailer](https://www.youtube.com/watch?v=5GurpgH-n3M) | `sega/master-system/sms-gridrider` |
| [sms-pacman](https://github.com/DanielMerchan/sms-pacman) | My first Master System game, built with devkitSMS | `sega/master-system/sms-pacman` |

### Saturn

| Project | Description | Folder |
|---|---|---|
| [saturn-sgl-tutorial](https://github.com/DanielMerchan/sega-saturn-sgl-tutorial) | Samples written while learning the Sega Graphics Library (SGL); builds on Windows and on macOS | `sega/saturn/saturn-sgl-tutorial` |
| saturn-nightwreck | **Nightwreck**: an original car-combat racing game in C with SGL. Twenty armed cars, eight places to race by night and by day (a city in the rain, a canyon, a frozen lake, a harbour, a volcano, a desert highway, a scrapyard, a swamp), a stadium for derbies, a crowd of pedestrians, damage by part, a championship. Built around the Saturn's two video chips and two processors; 30 frames a second on a real console. **Version 2.00 released on 2 January 2027**: the disc image is free on [itch.io](https://retrocodecats.itch.io/nightwreck) | private repository, not included here |
| saturn-dead-frequency | **Dead Frequency**: an original psychological survival-horror game by RetroCodeCats, in C with SGL. Hilversum, November 1997: a night-shift technician at an isolated television station receives a transmission showing his own control room. Fixed cinematic cameras, pre-rendered rooms, a real-time textured character. In pre-production: hardware experiments and a first grey-box room | private repository, not included here |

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

A private repository is listed in its console's table without a link or a
submodule: a clone of this index must work for everyone.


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
