# crx_holsteranims

A lightweight, unified FiveM weapon holster resource combining smooth law enforcement draw/holster animations, realistic holster audio effects, and automatic EUP holster drawable swaps into a single optimized script. Built with native auto-detection for **QBCore**, **Qbox (`qbx_core`)**, **ESX**, and **Standalone** servers, plus seamless **ox_inventory** and **qb-inventory** compatibility.

---

## Features

- **Unified Single-Folder Resource**: Combines holster animations, NUI sound playback, and EUP clothing swaps into one clean resource with a single `config.lua`.
- **Multi-Framework Support**: Automatically detects `qbx_core`, `qb-core`, `es_extended`, or runs `standalone` with zero extra configuration.
- **Job & Duty Restrictions**: Restrict custom holster animations, sounds, and EUP swaps to configured law enforcement jobs (with optional on-duty checks). Non-authorized players cleanly fall back to default GTA / inventory weapon draw behavior.
- **Inventory Compatibility**:
  - **ox_inventory**: Automatically toggles `disableWeaponAnims` per player job so police get the tactical holster draw while civilians keep `ox_inventory`'s default draw animations.
  - **qb-inventory**: Syncs cleanly with QBCore job, duty, and weapon selection events.
- **Dynamic EUP Holster Swaps**: Automatically swaps your holster drawable from full to empty when drawing and back to full when holstering (supports multiple hip and dropleg holsters).
- **Custom Holster Audio**: Built-in NUI audio player supporting `.ogg` sound effects for drawing, holstering, and direct weapon-to-weapon swaps with configurable volume levels.
- **Optimized Performance**: Runs at `0.00ms` idle when no weapon switch or animation is active.

---

## Folder Structure

```text
crx_holsteranims/
├── fxmanifest.lua
├── config.lua
├── client.lua
├── README.md
└── html/
    ├── ui.html
    ├── app.js
    └── sounds/
        ├── holster.ogg
        └── unholster.ogg
```

---

## Installation

1. Download or create the **`crx_holsteranims`** folder inside your server's `resources` directory.
2. Place your `holster.ogg` and `unholster.ogg` audio files inside `crx_holsteranims/html/sounds/`.
3. Remove any older holster animation or holster sound resources from your `server.cfg`.
4. Add the following line to your `server.cfg` (make sure it starts **after** your framework and inventory):
   ```cfg
   ensure crx_holsteranims
   ```
5. Configure your jobs, weapons, volumes, and EUP drawable IDs in `config.lua`.
6. Restart your server or run `refresh` and `ensure crx_holsteranims` in your server console.

---

## Configuration (`config.lua`)

### Framework & Inventory
Set `Config.Framework` and `Config.Inventory` to `'auto'` for automatic detection, or lock them manually:

```lua
Config.Framework = 'auto' -- Options: 'auto', 'qb', 'qbx', 'esx', 'standalone'
Config.Inventory = 'auto' -- Options: 'auto', 'ox', 'qb', 'none'
```

### Job & Duty Restrictions
Control which jobs trigger the holster animation, sound, and EUP swap:

```lua
Config.RestrictToJobs = true
Config.RequireOnDuty = false -- Set true if QBCore/Qbox officers must be clocked on duty

Config.AllowedJobs = {
    ['police']  = true,
    ['bcso']    = true,
    ['lssd']    = true,
    ['sasp']    = true,
    ['sast']    = true,
    ['sahp']    = true,
    ['fib']     = true,
    ['noose']   = true,
    ['sheriff'] = true,
}
```

### General & Audio Settings
Adjust cooldowns, vehicle restrictions, control locking, and `.ogg` sound volumes:

```lua
Config.Cooldown = 500           -- Cooldown in ms between draws/holsters (0 to disable)
Config.DisableInVehicles = true -- Prevent holster animations & sounds while inside a vehicle
Config.BlockControls = true     -- Temporarily block firing/aiming while drawing or holstering

Config.Sounds = {
    Enabled = true,
    UnholsterFile = 'unholster',
    UnholsterVolume = 0.25,     -- 0.0 to 1.0
    HolsterFile = 'holster',
    HolsterVolume = 0.25,       -- 0.0 to 1.0
    SwapVolume = 0.15           -- Volume when switching directly between two holstered weapons
}
```

### Supported Weapons
Add or remove weapon spawn names that should use the holster system:

```lua
Config.Weapons = {
    'WEAPON_COMBATPISTOL',
    'WEAPON_APPISTOL',
    'WEAPON_PISTOL',
    'WEAPON_PISTOL_MK2',
    'WEAPON_GLOCK',
    'WEAPON_STUNGUN'
}
```

### EUP / Clothing Holster Swaps
Map your full holster drawable/texture to its matching empty holster drawable/texture (Component `7` is Accessories / Chains / Holsters):

```lua
Config.EnableClothingSwap = true

Config.Holsters = {
    { component = 7, holstered = 7, holsterTex = 0, unholstered = 2, unholsterTex = 0 },
    { component = 7, holstered = 6, holsterTex = 0, unholstered = 5, unholsterTex = 0 },
}
```

---

## Troubleshooting

- **No sound when drawing or holstering**:
  - Verify `holster.ogg` and `unholster.ogg` are located inside `crx_holsteranims/html/sounds/` with exact lowercase filenames.
  - Ensure `Config.Sounds.Enabled` is set to `true` and your volume is above `0.0`.
- **Animation or sound does not play for police**:
  - Check that your exact job name (e.g., `police`, `bcso`, `sasp`) is listed in `Config.AllowedJobs`.
  - If `Config.RequireOnDuty = true`, make sure your character is clocked on duty.
- **Double draw animation with `ox_inventory`**:
  - Ensure `crx_holsteranims` starts **after** `ox_inventory` in your `server.cfg`.

---

## Credits

- **I_AM_FULLYCRX** — Unified rewrite, multi-framework & inventory integration, NUI audio fix
- **Stevie Wonder** — Original holster animation & sound concept
