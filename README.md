<p align="center"><img src="voidfall-logo.png" alt="VOIDFALL — Fractured V logo" width="420"></p>

# VOIDFALL: The Falling Civilizations

A story-first action space RPG (SRPG) in the browser, built by **Mohammad Ali** (ArcHorizon) — now rendering in **real WebGL 3D** (v5.3, PFC ALL FLEET upgrade). Formerly Star Shooter — "The Shattered Belt" remains the story arc name.

The Void Swarm is eating the Aegis Belt's stars one by one. You are the pilot of the ARC-1, last prototype interceptor of the ArcHorizon defence wing — fly 18 story missions across 3 acts, command the fleet, and face the STAR EATER.

**▶ Play it live:** https://alirender13.github.io (VoidFall is project P-10 — the game also runs standalone from `index.html` in this repo)

## The Story

- **Act I — First Contact:** defend the belt, first Swarm contact, duel the VOIDHEART
- **Act II — The Long Dark:** escort the colony ark, raid Swarm shipyards, and learn who really built the Swarm
- **Act III — Star Eater:** push into the Swarm core and kill the ship that eats stars

**The cast:** Commander Voss (your CO) · Mira Chen (chief engineer) · VOIDHEART (the Swarm's voice) · Kael (rival ace, your wingman) · Old Tam (Belt Miners) · Dr. Ilya Sen (he built the Swarm) · Sister Nyx (Void Cult) · Captain Juna (colony ark) · Rook (black market)

## Features (v5.3)

- **Real WebGL 3D** — the ARC-1, Swarm ships, bosses, capital ship, station, asteroids and planets are real 3D models with PBR materials, photogrammetry rock textures, directional sun + rim lighting, engine glow, explosion light flashes and ACES filmic tone mapping over per-act nebula skies
- **Phone-smooth** — ~2.7 MB total asset pack, Low/Medium/High quality setting with auto-detect, pixel-ratio and particle caps, classic 2D fallback if WebGL is unavailable
- **18 story missions** with dialogue briefings, choices that change rewards, mid-mission radio chatter and S/A/B/C ranked debriefs — destroy, defend, escort, survive, hunt and boss-duel objectives
- **Destination path tree** — 18 named colonies and planets connected by travel paths; invest in colonies for income and defence
- **Fleet Command (PFC)** — in the big missions you command squadrons, frigates and the capital ship AEGIS PRIDE: tap orders, focus fire, Barrage / Shield Wall / Repair abilities; v5.3 adds an ALL FLEET chip that orders the whole fleet in one tap
- **RPG systems** — pilot XP and levels 1–20, attributes (Gunnery, Piloting, Engineering, Command, Luck), class specializations (Ace / Engineer / Commander), faction reputation, quest log, crafting from salvage, loot rarity (common → legendary) with equipment slots, a levelling wingman, and a research tech tree
- **14 enemy types** incl. the cloaking Void Phantom, beam-charging Railgun Frigate and Swarm Drone; gold elites; bosses enrage at 33% HP
- **Economy** — 5 starships, ship upgrades Lv1–5, weapon mods, 12-node skill tree, 5 power-ups incl. the Nova Bomb
- **Recorded sound** — engine hum, cockpit ambience and capital-ship drone loops plus real laser/explosion samples; keyboard / mouse / touch; tap ▶ Resume pause for mobile
- **Endless Mode** side mode after Mission 6

## How to run

Open `index.html` in any modern browser — no build step, no server needed. Progression is session-based.

## Credits

- Game design & development: Mohammad Ali — ArcHorizon
- 3D models: Quaternius (CC0), KayKit by Kay Lousberg (CC0), Kenney Space Kit (CC0), J-Toastie asteroids (CC-BY 3.0), Jarlan Perez missile (CC-BY 3.0), Poly by Google (CC-BY 3.0)
- Textures & skies: Poly Haven (CC0 — Rob Tuytel, Amal Kumar et al.), ambientCG (CC0)
- Sound: vinish.dev Spaceships & Thrusters (CC BY 4.0), Kenney Sci-Fi Sounds (CC0); music "Orbital Colossus" by Matthew Pablo (CC BY 3.0), "Phantom from Space" by Kevin MacLeod (CC BY 4.0)
- Engine: Three.js (MIT)
