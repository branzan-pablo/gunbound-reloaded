# Gunbound Reloaded

An original, copyright-safe browser homage to classic turn-based artillery games (GunBound, Worms, Scorched Earth). Built with Three.js, 100% procedural assets, zero build step — one `index.html` is the whole game.

---

## 1. Run & deploy

**Locally:** open `index.html` in any modern desktop browser (Chrome, Edge, Firefox, Safari). No server needed. The only network requests are the Three.js CDN script and two Google Fonts (the game still works if fonts fail — it falls back to system fonts).

**On kimi.page (or any static host):**
1. Create a new page/site.
2. Upload or paste the full contents of `index.html` as the page's HTML (it is fully self-contained).
3. Publish. That's it — no backend, no build, no env vars.

The same file works verbatim on GitHub Pages, Netlify Drop, Vercel, itch.io (HTML upload), or any static file server (`npx serve .`).

---

## 2. Controls

| Input | Action |
|---|---|
| ← → (or A/D) | Move vehicle (consumes fuel; blocked on steep walls) |
| ↑ ↓ (or W/S) | Adjust cannon angle (3°–88°) |
| **Space (hold)** | Charge shot power — **release to fire** (auto-fires at 100%) |
| 1 / 2 / 3 | Select Primary / Secondary / Special (special has a cooldown) |
| Mouse wheel | Zoom camera |
| Right-drag | Orbit camera |
| Tab (hold) | Player list |
| Esc | Pause menu |

Rules: wind re-rolls every turn; terrain is destructible; falling into water/lava/the void eliminates you; last surviving pilot wins. Frozen vehicles can't move for a turn; burning vehicles take damage at the start of their turns.

---

## 3. Architecture overview

Everything lives in `index.html`, but the script is organized into banner-commented "modules" that map 1:1 to the folder layout below. If you outgrow one file, cut along the banners into ES modules — each section only talks to the others through a small surface (`Game`, `UI`, `FX`, `AudioSys`, `Cam`).

```
/src
  /utils      U          rand, lerp, clamp, layered value-noise
  /audio      AudioSys   fully synthesized Web Audio (no files)
  /vehicles   VEHICLES   10 mobile definitions (stats + 3 weapons each)
              buildVehicleMesh()  procedural low-poly bodies per shape
  /terrain    THEMES     7 map themes (palette, hazard, gravity, wind mul)
              Terrain    destructible heightfield -> extruded mesh
  /physics    simulateShot()  shared integrator (game + bot AI use the SAME one)
              Projectile      live projectile with trail/homing/pierce
  /effects    FX         pooled particle bursts, shock rings, lightning, damage text
  /camera     Cam        cinematic follow / projectile chase / impact zoom /
                         shake / orbit / intro fly-through / winner orbit
  /render/post Post      custom bloom + warm grade + vignette composer
  /render/env  Env       living background: waves, foam, birds, butterflies,
                         airships, leaves & snow, windmill blades
  /render/decals Decals  persistent scorch marks on crater faces
  /game       Game       turn state machine: aim -> firing -> resolve -> aim|over
              Bot        grid-search AI over simulateShot with difficulty error
  /ui         UI, Setup  menus, lobby, HUD, keyboard input, pause, end screen
  /main       loop()     requestAnimationFrame; dt-clamped update
```

**Separation for future online multiplayer:** every state change funnels through three `Game` methods — `beginTurn()`, `fire()` (deterministic given angle/power/weapon/wind), and `explode()`. A networking layer only needs to serialize those three as messages:

1. Replace the local `beginTurn()` call with a server-authoritative `TURN_START {playerId, wind}` message.
2. On a local fire, send `FIRE {angle, power, weaponIndex}` instead of calling `Game.fire()` directly; all clients call `Game.fire()` on receipt. Physics is deterministic (fixed-step in `simulateShot`, dt-driven live), so clients stay in sync; for safety the server can broadcast the authoritative `IMPACT {x, y, hp[]}` result.
3. Keep `UI`/`Cam`/`FX`/`AudioSys` untouched — they are pure presentation and never mutate game state.

Local hot-seat already works: set any lobby slot to **Human**.

---

## 4. Adding a new vehicle

Append an object to `VEHICLES`:

```js
{id:'myveh', name:'My Mobile', color:0x336699, accent:0xffcc00, shape:'tank',
 desc:'One-line flavor text shown in the lobby.',
 hp:1000, atk:75, def:40, move:60, radius:50, weight:55,
 weapons:[
  {name:'Shot',  dmg:190, radius:8,  count:1, spread:0, speed:1.0, windMul:1, gravMul:1, fx:'none'},
  {name:'Alt',   dmg:110, radius:6,  count:2, spread:5, speed:1.0, windMul:1, gravMul:1, fx:'none'},
  {name:'ULTRA', dmg:280, radius:13, count:1, spread:0, speed:1.0, windMul:1, gravMul:1, fx:'quake', cd:3}]}
```

- `shape` picks a procedural body: `tank | sniper | rocket | orb | walker | dome | artillery | spider`. Add a new `case` in `buildVehicleMesh()` for a custom silhouette.
- `fx` hooks into combat: `none | homing | pierce | chain | bigchain | freeze | burn | dig | quake`. New effects go in `Projectile.step()` (flight behavior) or `Game.explode()` (on-impact behavior).
- It appears automatically in the lobby dropdown and stat preview.

## 5. Adding a new map

Append to `THEMES`:

```js
{id:'swamp', name:'Murk Swamp', sky:0x4a5d3a, fog:0x6a7d4a, dirt:0x3a2f1f,
 top:0x556b2f, water:0x2f4f2f, hazard:'swamp water', sun:0xddeebb, amb:0.6,
 rough:1.2, hills:0x2f3f25, cloud:0xbBccaa, grav:1, windMul:0.8,
 css:'linear-gradient(#4a5d3a,#556b2f)'}
```

- `rough` scales terrain noise amplitude; `grav`/`windMul` change the feel (see Moon Base: `grav:0.5, windMul:0.35`); `stars:true` adds a starfield; the special island-gap generation keys off `id:'sky'` in `Terrain.generate()` — copy that pattern for custom terrain shapes.
- The lobby map card (color swatch from `css`) is generated automatically.

## 6. Replacing placeholder assets

Everything is procedural by design, so swaps are localized:

- **Vehicle models:** load a glTF (`GLTFLoader`) inside `buildVehicleMesh()` and return that group instead — keep the `pivot` child (the cannon shoulder) so aiming still works, and keep total size ≈ 5×4 world units.
- **Terrain textures:** replace the `MeshLambertMaterial` colors in `Terrain` with textured materials; the geometry provides positions/normals already.
- **Audio:** replace any `AudioSys.*` method body with `new Audio('file.ogg').play()` or decoded buffers — the call sites don't change.
- **Skybox:** set `scene.background` to a `CubeTexture` in `buildEnvironment()`.

If you add external assets, use only free/open-licensed ones and list URL + license here.

## 7. Performance notes

Targets 60 FPS on desktop: bloom runs at half resolution and can be disabled in Settings, geometry counts are tiny (terrain ≈ 500 tris, rebuilt only on explosions), particles are pooled `THREE.Points`, shadows can be disabled in Settings, pixel ratio is capped at 2, and the whole sim is dt-clamped so slow frames never explode the physics.

## 8. License / credits

Original code, art, names, and synthesized audio — free to modify. Three.js is MIT-licensed. Not affiliated with or endorsed by Softnyx; inspired by the *gameplay ideas* of the artillery genre only.
