# Dead Ground — Survive Together

A 3D zombie-apocalypse survival game for the browser. Online co-op with teammates, base building, defences and nightly horde raids. The whole game is in one file: `index.html`, using Three.js r160 from a CDN and Supabase Realtime for multiplayer.

**Play:** deploy the repo to Vercel as a static site (`vercel.json` proxies the MagicWinter account API). Sign-in uses MagicWinter accounts via `https://magicwinter.vercel.app/mw-account.js` — the username becomes the survivor name.

## World
One big island with an uneven coastline, sand beaches and an animated sea. Zones run from the centre outward:
- **City:** every building is generated with its own facade (brick, concrete, stucco, office glass or panels; window styles, shutters, arches) and its own storefront with a unique shop name and sign, some neon. Fire escapes and rooftop units.
- **Suburbs:** houses with their own siding, roof, door and shutter colours, porches, chimneys, garages, picket fences, driveways and mailboxes.
- **Rural:** farms with barns and silos, wheat, corn and ploughed fields, wooden fences, hay bales, forests and dirt roads.
- **Camp:** the open, hilly park in the middle where you build your base.
- **Parks:** some city and suburb blocks are parks with rolling hills, oak trees and benches. Players, zombies, crates and structures follow the terrain (`heightAt()`).
- **Grass:** dense, wind-swaying grass drawn around the camera (one instanced mesh moved by a shader). A mask texture keeps it off roads, buildings, fields and sand, and also stores the park heights.
- **Cars:** sedans, hatchbacks, SUVs, pickups, vans, police cars, taxis and burnt-out wrecks, parked at kerbs, abandoned in lanes, in driveways and at farms (merged meshes, each car with a collision box).

Characters use the same rigged human model as Frontlines (`models/survivor.glb` and `models/anim.glb`, with Idle, Walk and Run clips). Zombies get rotting skin, glowing eyes and torn, bloody clothes, reach toward you with both arms and fall over when killed. If the models can't load (for example when the file is opened from disk), the game falls back to block characters.

## Gameplay
- **Day (about 4 min):** scavenge supply crates around the ruined town for wood, scrap, ammo, food, medkits and new weapons (Rifle, Shotgun).
- **Night (about 2 min):** a horde raids your camp. It gets bigger every night and brings runners and brutes. Every 3rd night, armed bandits raid too.
- **Build (B):** Wood Wall, Metal Wall, Gate (survivors can walk through it, zombies can't), Spike Barricade (hurts attackers), Floor Spikes (trap that slows and damages), Auto Turret, and Campfire (heals you, respawn point).
- **Survive:** health, hunger and stamina. Eat (G), use a medkit (H) and repair walls (E).

## Controls
WASD move · Shift sprint · Space jump · LMB shoot · RMB aim · R reload · 1-4 / wheel weapons · B build mode (1-7 pick, Q rotate, LMB place, RMB demolish) · E search/repair · F flashlight · V 1st/3rd person · T chat · Tab scores

## Multiplayer architecture (for anyone editing the code)
- Players with the same **camp code** join the Supabase Realtime channel `deadground-<CODE>`. Only broadcast and presence are used, so there are **no database tables**.
- **Host election:** the presence member with the lowest join time (`t`) is host. If the host leaves, the next one takes over (`becomeHost()`).
- **The host is authoritative** for zombies, bandits, turrets, the day/night clock (`gt`), raids and structure HP. It broadcasts a snapshot `{k:'s'}` about 8 times a second: zombies `[id,x*10,z*10,ry*100,type,atk]`, tracers `tr`, player damage `dm`, structure HP `sh` and kill credits `kl`.
- **Clients** send `{k:'p'}` (their own state plus shot tracers, 10 times a second), `hit` (damage to zombie id → host), `build`, `sdel`, `rep` (repair), `loot` and `chat`.
- When a client joins, it sends `hello` after presence sync. The host replies `sync` with structures, the clock and crate cooldowns.
- The host saves the base to `localStorage` under `dg_base_<CODE>`.
- If Supabase can't be reached, the game runs solo with the local player as host.

## Code map (index.html)
CONFIG → renderer/scene → procedural textures → seeded world generation (buildings, roads, cars, trees, crates, collision grid) → collision/raycasts → human/zombie models → data tables (`WEAP`, `ZT`, `ST`) → state → audio (WebAudio synth) → FX → structures → zombie views → `hostUpdate()` → network → player/shooting → build/interact → HUD/minimap → environment (day/night) → input → start loop.
