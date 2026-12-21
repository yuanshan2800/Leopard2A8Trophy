# Leopard 2A8 (Trophy Test)

Standalone Gunner, HEAT, PC! mod adding a Leopard 2A8 test vehicle built on the vanilla `LEO2A3` donor. Tested with GHPC `0.1.0-alpha+20261130.1` and MelonLoader `0.7.3+`.

- Unit key: `LEO2A8T`
- Display name: `Leopard 2A8 (Trophy Test)`
- DLL: `Mods/Leopard2A8Trophy.dll`
- Assets: `Mods/Leopard2A8Trophy/`

## Features

- Leopard 2A8 exterior model and textures, bundled with its interior X-ray data and CITV monitor asset.
- Trophy APS v0.1: hard-kill effect against enemy HEAT/missile/HE rounds within 45 m (never APFSDS); ring HUD at bottom right, toggle with Numpad 0.
- Enhanced lighting: long-range headlights, domed lamp lenses, front amber marker sleeves, brake/reverse/tail lamps and convoy marker.
- Commander independent thermal viewer with automatic sector scan and animated cover.
- LWR-style threat warning: enemy aim beeps, firing long tone, on-screen warning and threat-bearing diamond on the Trophy ring.
- Roof AA MG weapon station: only the roof MG is automated, engaging enemy infantry (anti-tank/ATGM operators first) out to 2 km when line of sight is clear.
- Stationary burst loading: five main-gun rounds at a fixed 5.2 s reload while stopped; the hull ready rack is exposed during that state and a hit that sets it on fire is very likely to cause a full vehicle cook-off.
- Tuning: heavier chassis and side grip, softer suspension, 70 km/h normal limit with a temporary 84 km/h overdrive and engine overheat failure, DM53/DM73 rounds.
- Main-gun smoke fix: post-shot Gunsmoke particles now leave from the A8 muzzle instead of the middle of the barrel.
- Flexible details: spring-driven whip antennas and mud flaps.

## Installation

Copy the `Mods` folder into the game's `Bin` directory (the folder containing `GHPC.exe`). The resulting layout is:

```text
Bin/
└── Mods/
    ├── Leopard2A8Trophy.dll
    └── Leopard2A8Trophy/
        ├── Leopard2A8.obj
        ├── Leopard2A8.mtl
        ├── Interior.obj
        ├── L2A8_data.txt
        ├── textures/
        └── CitvAssets/
```

Requirements: the matching GHPC build and MelonLoader 0.7.3+. No other mods are required. Do not load the older `Leopard2A8.dll` at the same time, because both mods install global Harmony patches and would conflict. The unit appears in the mission editor/custom missions as `Leopard 2A8 (Trophy Test)`; it does not replace the vanilla `LEO2A3`.

## Known issues / test status

- This is a test build. Several features (notably stationary burst loading and the rotating turret indicator on the Trophy ring) have not been fully re-verified in game by the author after their latest changes.
- Some sessions log `[L2A8][dm-modules] built 0 zone(s)`; the vehicle still uses the donor A7V-based systems, and the custom Interior.obj module zones may not be active in those sessions.
- Trophy APS v0.1 is an effect/interception simulation without launcher animation, radar, or real interceptor missiles.
- The roof AA MG automatic station and the 2 km range are game-balance features, not measured real-world performance.

## Credits and licenses

- Code is based on [rhino2024/GHPC-Leopard2A7V](https://github.com/rhino2024/GHPC-Leopard2A7V) (MIT); see `LICENSE`.
- A7V interior/texture/model assets originate from Gaijin Entertainment's *War Thunder*; not covered by the MIT license.
- Leopard 2A8 model: *Leopard 2A8 MBT* by **Jeyhun1985** on Sketchfab, CC-BY-4.0.
- CITV monitor asset is included from the A7V fork asset set.
- This mod is not affiliated with Gaijin Entertainment or the GHPC developers.
