# Accelerated Hypervelocity Overhaul

Reworks accelerated weapons into hypervelocity kinetics: extended range, higher armor penetration, and a devastating railgun sniper with a single-shot magazine. Makes accelerated research a meaningful alternative to lasers.

## Design Philosophy

Accelerated weapons push projectiles to extreme velocities. This gives them:
- **Superior range** over lasers (whose beams lose energy to atmosphere)
- **High armor penetration** (raw kinetic energy punches through armor on impact)
- **A railgun sniper** with a single devastating shot per magazine

Lasers remain better for CQB consistency (accuracy bonus for low-accuracy soldiers, armor destruction that strips armor for the whole squad). This creates a genuine choice: accelerated for open-field/anti-armor engagements, lasers for reliability and team synergy.

## Balance Changes

| Weapon | Key Changes |
|--------|-------------|
| Accelerated Rifle | AP 5 -> 8, LongRange 20 -> 24, ShortRangeBonus 0.02 -> 0.015 |
| Accelerated Sniper | Damage 46 -> 60, AP 12 -> 18, LongRange 26 -> 30, 1-shot magazine |
| Accelerated Machinegun | AP 5 -> 8, LongRange 20 -> 24, Suppression 20 -> 25 |
| Accelerated Pistol | AP 5 -> 8, LongRange 10 -> 14 |
| Accelerated Shotgun | AP 3 -> 5, LongRange 9 -> 12, ShortRange 9 -> 12 |
| Accelerated SMG | Damage 24 -> 28, AP 0 -> 5, LongRange 16 -> 20 |

## File Structure and Modding Lessons

```
accelerated_hypervelocity/
  manifest.json                           # Required mod metadata
  preview.png                             # Steam Workshop preview image
  data/
    groundcombat/enums/
      ammo_standards.json                 # [1] DLE override
  template/
    groundcombat/item/
      weapon/
        ballistic_rifle_v2.json           # [2] GC weapon override
        ballistic_sniper_v2.json          # [2] GC weapon override
        ballistic_lmg_v2.json             # [2] GC weapon override
        ballistic_pistol_v2.json          # [2] GC weapon override
        ballistic_shotgun_v2.json         # [2] GC weapon override
        ballistic_smg_v2.json             # [2] GC weapon override
      ammo/
        accelerated_sniper.json           # [3] New GC ammo type
    strategy/
      item/
        weapon/
          ballistic_sniper_v2.json        # [4] Strategy weapon override
        ammo/
          accelerated_sniper.json         # [5] New Strategy ammo type
      projects/research/
        alien_weapons_magnetic.json       # [6] Research project override
```

### [1] Registering a new AmmoStandard (DLE)

`AmmoStandard` is a **Data Loaded Enum** (DLE) -- its valid values are defined in a JSON array at `data/groundcombat/enums/ammo_standards.json`. If you introduce a new ammo type with a new `AmmoStandard` value (like `"accelerated_sniper"`), you **must** add it to this list or the game's `DataLoadedEnumValidator` will reject it. Since mods replace files wholesale, this file is a copy of the base game's list with our new entry appended.

### [2] Overriding existing weapons (GC templates)

Each weapon override uses the `xenonauts-:-` content pack prefix in its Parent reference to inherit from the **base game's** version of the same file:

```json
{
    "Parent": {
        "$content": "xenonauts-:-GC-::-item/weapon/ballistic_rifle_v2.json",
        "$t": "ar_Template"
    },
    "Name": "ballistic_rifle_v2",
    "_components": [
        // Only the components you want to change
    ]
}
```

**Key points:**
- The `xenonauts-:-` prefix tells the content manager to resolve the parent from the base game's content pack specifically, preventing infinite recursion (since your mod's file sits at the same path).
- Only include components you're changing. Everything else is inherited from the parent.
- The `Name` field must match the original template name exactly.
- Use the `$t` shorthand type keys (e.g. `"Damage"`, `"ArmourPenetration"`), not verbose `$type` strings. The shorthand keys are resolved by the game's type registry and are what the base game files use.

### [3] Creating a new ammo type (GC)

A new GC ammo template defines combat-layer properties: how many shots per magazine, what damage type, what AmmoStandard it belongs to. The railgun sniper's ammo has `Shots: 1` -- this is what creates the single-shot magazine mechanic. Parent it to the ammo master template (`GC-::-masters/item/ammo.json`).

The `RecoveredItems` component defines what strategy-layer item is recovered when this ammo is picked up from the battlefield. It contains an inline template reference pointing to the Strategy ammo template.

### [4] Overriding a Strategy weapon template

Weapons have **two templates**: Ground Combat (damage, fire modes, accuracy) and Strategy (economy, armoury display, default ammo). If you change which ammo a weapon uses, you need to update **both**:
- GC: `CompatibleAmmo` component (which ammo types the weapon accepts in combat)
- Strategy: `DefaultAmmo` component (which ammo the armoury auto-equips and displays)

Forgetting the Strategy override will cause the armoury to show the old ammo even though combat uses the new one.

### [5] Creating a new ammo type (Strategy)

The Strategy ammo template makes the ammo visible to the inventory/economy layer. It's a simple template with a Name and Description, parented to `ST-::-masters/items/ammo/ammo.json`.

### [6] Granting ammo through research

Players obtain ammo through research project completion effects. The base game's ballistic ammo is available from game start, but new ammo types must be explicitly granted. This mod overrides the `alien_weapons_magnetic` research project to grant infinite `accelerated_sniper` ammo when completed, using:
- `DeltaItemEffect` with `Quantity: Infinity` via an `AManyDelegateEffect` targeting all GeoBases -- adds the ammo to every base's stores.
- `AddItemToGeoBaseRequisitionEffect` via an `ADelegateEffect` targeting the campaign -- ensures newly built bases also receive the ammo.

This follows the same pattern used by `weapon_lasers.json` for laser ammo.

## Compatibility

This mod overrides the following base game files:
- `groundcombat/item/weapon/ballistic_*_v2.json` (all 6 accelerated weapons)
- `strategy/item/weapon/ballistic_sniper_v2.json` (sniper only)
- `strategy/projects/research/alien_weapons_magnetic.json`
- `data/groundcombat/enums/ammo_standards.json`

Any other mod that overrides the same files will conflict (first in load order wins).

## Credits

Developed by **Tiny Bit Experimental**.
