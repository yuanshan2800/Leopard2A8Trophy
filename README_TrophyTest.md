# Leopard 2A8 (Trophy Test) — v0.1

Test copy of the Leopard 2A8 mod with Trophy APS v0.1.

- Unit key: `LEO2A8T`
- Display name: `Leopard 2A8 (Trophy Test)`
- DLL: `Mods\Leopard2A8Trophy.dll`
- Assets: `Mods\Leopard2A8Trophy\`
- Standalone: this package needs only the matching GHPC build and MelonLoader 0.7.3+; no other mods are required. Its model, textures, Interior.obj, data and CITV monitor asset are all included under `Mods\Leopard2A8Trophy\`, and the rig donor `LEO2A3` is a base-game unit. Do not load the old `Leopard2A8.dll` at the same time (it would install duplicate global patches).

Trophy v0.1:
- 4 hard-kill rounds per side (8 total); when one side is empty it reloads 4 rounds in 3 seconds, up to 5 reloads per side (24 rounds per side, 48 total).
- Intercepts enemy HEAT / missile / HE rounds only; never APFSDS.
- Interception occurs within 45 m; uses the game's original detonation effect/sound.
- Transparent minimal ring HUD at bottom-right: single ring with white RWR angle ticks, minimal center tank line art, 4 solid arc segments per side sized to 1 mm x 3 mm at 1080p (via Screen.dpi), no glow; green = unused, amber = firing flash, gray = spent/reloading.
- HUD toggle: press numeric keypad 0 (`KeyCode.Keypad0`) to show/hide the bottom-right Trophy ring; it only hides the HUD, never disables interception. Log: `[L2A8T][aps] HUD ON/OFF (Numpad 0)`.
- Log prefix: `[L2A8T][aps]`.
- Model: 162,868 faces; the 7 groups around the commander station (commander optic housing, turret shell/roof, gun mask, roof MG/mounts) are kept at full resolution; far big groups are decimated to 40,000 faces; 132 small groups (<2000 faces) are unchanged.

CITV (test copy):
- In CITV view (T): mouse look stays exactly like the original; the CITV head and thermal camera follow the main camera, no automatic scan.
- Outside CITV: the CITV head automatically sweeps the selected 90-degree sector (+/-45 deg sine, 8 s period, 54 deg/s max) on the turret; it only turns the model head, so it is visible from the commander first-person view.
- The Q context menu now has a `CITV/` submenu: `Front 90°`, `Left 90°`, `Right 90°`, `Rear 90°`; the active choice is prefixed with a check mark. Default is Front 90°.
- The CITV cover (`vehicle#ex_armor_01_121_0`) is now mounted on its own pivot under the CITV head and turns with it.
- `CITV/CITV On/Off` sequence: OFF first centers the CITV head at 0 deg (54 deg/s), waits 0.7 s after it is fully centered, then closes the cover from 0 to -90 deg over 2.0 s. ON opens the cover from -90 to 0 deg over 2.0 s, waits 0.7 s after fully open, then resumes scanning the selected sector. T is ignored during the off/transition states.
- FOV remains 15/10/4 deg; `[L2A8T][citv]` logs sector changes and On/Off state.
- Perimeter numpad cameras are not implemented yet.

Lights (test copy):
- Headlights: two warm-white lens glows (thin domed rounded-rectangle lenses, 22 segments, 6 mm forward bulge) plus two long-range spot beams (intensity 4.0, 120 m) on the native `HeadlightVisible` lamp type; toggle with the game's existing headlamp control in the Q menu.
- Tail: three-chamber light bar per side, from outer to inner = turn signal (amber), tail light (red, all on/off), brake light (bright red). A held/D held for left/right turn (using GHPC movement input); `Lights/Hazard On/Off` in the Q menu toggles persistent hazard flashing.
- Brake lamps light while the vehicle is moving and the driver presses the opposite drive input (S while rolling forward, W while rolling backward) and go out when speed reaches zero or the key is released.
- Reverse lamps: two thin domed white lenses (16 segments, 4 mm rear bulge) plus two short-range high-intensity beams (intensity 5.0, 28 m), automatic with reverse gear / negative forward speed.
- Tail/turn/brake lenses are also thin domed rounded-rectangle meshes (16 segments, 4.5 mm rear bulge) fitted to each lamp chamber instead of flat quads.
- Front skirt amber lamps: now a cylindrical emissive sleeve wrapping the orange lens itself (24 segments; centered x=±1.5584, z=3.4196; y=1.360 to 1.438; radius 0.0406 m at the bottom tapering to 0.0337 m at the top, 0.2–0.4 mm outside the lens), fully inside the guard cage instead of floating above the lamp. Q menu offers `Front Amber: Turn Sync`, `Always Blink`, `Off` (default Turn Sync).
- Convoy light: the white-cross panel `vehicle#ex_decor_08_80_0` glows when the native convoy light is on.
- The round red reflector is intentionally left as painted in the texture.
- Log prefix: `[L2A8T][lights]`.

Glass fix (test copy):
- The donor `fake glass` template is re-scanned on every conversion instead of trusting an old cached shader by name; the shared glass material is re-pointed to the live `Standard (FLIR)` shader and has its properties, keywords and render queue refreshed when needed, so a stale asset-bundle shader cannot turn the sight windows black/opaque.

Matte paint (test copy):
- The A8 `*_n_s.jpg` maps are grayscale gloss masks, while GHPC's `_Smoothness` texture is sampled from alpha. They are now packed into alpha in a low, compressed matte range (0.05 to 0.23) with RGB zero, so the hull, turret, gun and details read as matte military paint instead of glossy surfaces; original texture files are not changed.

Aim/fire threat warning (test copy):
- Enemy AI aiming at the player now makes the LWR-style alarm beep intermittently (short 1200 Hz beep every 0.45 s): detected from `UnitAI` targeting the player with the active weapon within 3 degrees, or a weapon FCS `AimPoint` within 8 m of the player, and only when `VisibilityManager.IsPositionVisible` confirms the enemy can actually see the player (terrain, vehicles, trees and smoke block the line of sight). AI units whose target is not the player and whose FCS is not laid on the player no longer beep just because the turret sweeps across the player.
- When an enemy actually fires while targeting/aiming at the player and has line of sight, a continuous 880 Hz long tone plays for 2.5 s; sustained automatic fire extends it, and short beeps are suppressed during the long tone.
- HUD title changes to `AIM WARNING` / `ENEMY FIRING`; the old actual-laser handler remains as a fallback. Log prefix: `[L2A8][lwr]`.
- The Trophy compass ring now shows a small diamond at the threat's relative bearing (top = front, right = right, bottom = rear, left = left). It is orange for an aiming source and red for a firing source, and follows the Numpad 0 HUD visibility toggle.
- The center tank icon is now two layers: the hull stays pointing at the top of the ring, while the turret and gun rotate around the icon center by the real relative turret angle. The angle comes from the main-gun muzzle direction (`MainGun.MuzzleIdentity`), falling back to `SlewableTurret.TurretIdentity` or the main-gun FCS reference transform; the coaxial gun and roof MG are not used. This lets the icon show where the gun is pointing relative to the (stationary) hull.
- Buzzer robustness: the persistent warning/audio object is re-ensured every frame from the mod update loop, aim polling runs there even if a scene load destroyed the old HUD object, the firing tone is allowed to finish even if the player unit is neutralized by the hit, and an enemy gun muzzle physically pointing at the player also counts as aiming.

Chassis feel (test copy):
- `LpVehicleTuning` adds weight to the A8 test copy: `Rigidbody.mass` x1.15 and every track wheel's `sFriction.forceCoefficient` x1.5, with the wheel controller's cached `rbMass` updated to match.
- This makes acceleration and turning inertia heavier and gives the tracks stronger side grip so low-speed turns skid sideways less. Tune with `LpConfig.VehicleMassScale` and `LpConfig.TrackSideGripScale`; log prefix `[L2A8T][tuning]`.
- Suspension is softer for a less harsh ride and more braking nose-dive: the front third of the axles get spring force x0.92, bump damping x0.65 and rebound damping x0.80; the other axles get x0.97 / x0.85 / x0.90 (constants in `LpConfig`).
- On flat paved road the normal governed speed is **70 km/h** via `NwhChassis._maxForwardSpeed`; `VehicleController.speedLimiter` is set to 0 (NWH's progressive power cut starts at 80% of that value and made 70→80 sluggish). The top gear is lengthened (5% headroom) for the overdrive target of **84 km/h**.
- **Temporary governor release:** in the player's own A8, quickly tap W four times (each press ≤0.28 s, whole sequence within 2 s), then within 0.8 s press and hold W for 0.35 s. Overdrive sets the speed target to 84 km/h and multiplies `engine.maxPower` by 1.5. Releasing W immediately ends overdrive, returns the limit to 70 km/h and restores the pre-overdrive engine power (unless the game changed it meanwhile, e.g. damage/repair). To engage again, repeat the 4-tap + hold.
- **Engine overheating:** after 180 s of continuous overdrive, `ENGINE OVERHEATING` is drawn at the bottom-left with an elapsed timer; at 300 s the game's `EngineHitZone` and `TransmissionHitZone` are set to 0 health, using GHPC's native engine/transmission-destroyed effect (power loss, stop for repairs). Repairing the engine/transmission (RepairKit) clears the overdrive-failed state. Log prefix `[L2A8T][overdrive]`.
- Current interpretation: releasing W ends overdrive and resets the heat timer. If heat should keep accumulating across W releases, that needs a small change.
- Log lines: `suspension: ...`, `front/rear wheel spring ...`, `speed: normal limit ... overdrive target ... top gear ...`, `[L2A8T][overdrive] engaged/disengaged/engine overheating warning/...`.

Stationary burst loading (test copy):
- When the player's A8 is stopped (horizontal/actual speed <= 0.15 m/s), its next five main-gun shots use a fixed 5.2 s reload (`BurstRounds`, `BurstReloadSeconds` in `LpConfig`). A reload already in progress is shortened to 5.2 s if longer. The burst ends after five shots, when the vehicle moves, if the loader is injured, if the hull ammo rack is on fire, or when leaving the vehicle; moving and stopping again refreshes the five-round burst. Original reload times are restored on ending (unless the game altered them itself, e.g. loader injury).
- While the burst is active the hull ready ammunition rack (the `hull spare rack`, which is the main gun's ready rack) is exposed. Any hit that sets it on fire has a 90% chance (`BurstHullRackCookoffChance`) to trigger a full vehicle cook-off: all crew are hurt/killed, hull ammo fire starts, and the native turret ammo detonation (`KillAmmo` + HardKill) plays the explosion effects. Log prefix `[L2A8][burst]`; a small bottom-left HUD shows `BURST LOAD n/5` and `HULL RACK EXPOSED`.

Roof MG auto weapon station (test copy):
- `LpRoofGunAuto` turns only the roof AA MG (WeaponSystemRole.RoofGun, its own FCS) into an automatic station; the coaxial MG and main gun are never changed.
- It runs only for the player's current A8 and yields immediately when the player selects the roof MG manually. Every 0.2 s it scans `SceneUnitsManager.AllUnitsInScene` for enemy `UnitType.Infantry` with line of sight (`VisibilityManager.IsPositionVisible`, trees/smoke/terrain blocking), within 2000 m. Anti-tank/ATGM infantry (AntiTankLauncher or IsAntiArmorWeapon, including anti-tank throwables) are prioritized over ordinary infantry; nearest is chosen within a priority.
- It computes range and ballistic drop with `BallisticComputerRepository` (`GetFlightTime`, `GetFallOfShot`), adds target-velocity lead minus own-vehicle velocity, drives the roof FCS with `SetAimWorldPosition` and updates `TargetRange`, then holds `WeaponSystem.Fire(target)` while the muzzle is within 0.35 deg of the aim point. It stops firing on target loss, scope change, pause, AAR or manual roof-gun selection. Tune `RoofGunAutoMaxRange`, `RoofGunAutoFireConeDegrees` and `RoofGunAutoScanInterval` in `LpConfig`. Log prefix `[L2A8][roof-gun-auto]`.

Flexible details (test copy):
- The four whip antennas and four mud flaps are now split out of the static Hull and Turret meshes. Antennas 01/02/03 ride the turret; antenna 04 rides the rear hull. (The three tall antennas use the turret material, so they had originally been grouped into the Turret mesh; excluding the detail parts only from Hull left the static originals in the Turret mesh, which is why two antennas showed while swaying. Both Hull and Turret now exclude them.) One `LpDetailMotion` component per A8 drives all eight pivots in a single LateUpdate with spring-damper sway driven by local acceleration, speed, bumps and a slight ambient wind, with no physics colliders and no per-frame allocations.
- Mud-flap swing is deliberately generous: front ±27 deg, rear ±32 deg, with low damping (3.4 / 3.0) so they visibly bounce and settle; antennas use two-axis pitch/roll with small wind sway. Eight extra renderers per A8 versus the old merged hull; mesh and material caches are shared.

The original Leopard 2A8 source and DLL are preserved separately; do not load
the original `Leopard2A8.dll` at the same time while testing this copy.
