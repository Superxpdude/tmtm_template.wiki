The template contains a powerful loadout system, commonly referred to as "XPTLoadouts". This system defines loadouts in the mission in a config file, and ensures that players *always* receive the correct gear for their role, especially in cases where there are multiple player units in the same role.

### Enabling XPT Loadouts
To enable XPT Loadouts for your mission, you will need to uncomment the line in `description.ext` that contains the following text:
```sqf
#define XPT_DEFINE_CUSTOMLOADOUTS 1
```
This will configure the loadout system to run automatically on mission start, and on player respawn.

**Note**: When the loadout system is enabled, **ALL** player roles (excluding Zeus and spectators) **must** have a loadout defined in `XPTLoadouts.hpp`. Errors will be displayed for player units without a configured loadout.

### Exporting loadouts
The loadout system includes an automatic export function, to aid in exporting loadouts from the 3DEN editor to the `XPTLoadouts.hpp` config file. To use this export function, execute the following code in the debug console (from either the 3DEN editor, or while previewing the mission):
```sqf
[] call XPT_fnc_exportInventory
```

This function has the following behaviour:
 - When called from the 3DEN editor, the function will export loadouts for all playable units in the mission, and copy the results to your clipboard. To avoid errors however, this function will ignore any duplicate classnames in the playable units list.  
To work around this, and ensure that you are exporting loadouts from the correct units, this function will export loadouts for the currently selected units if you have units selected when running the command. This can be used to ensure that you are exporting loadouts for a specific set of units if you have already placed all of your player units.
 - When called in a mission, the function will export the loadout only for the player unit.

**LIMITATION:** Due to how the loadouts would be set up, when called from the 3DEN editor this function cannot detect custom loadout classes set through the unit's init field. You will need to export these loadouts individually, and change the loadout classname afterwards.

If you want to export loadouts from *specific* units, you can use the following alternative syntax:
```sqf
[unit1, unit2, ...] call XPT_fnc_exportInventory
```
This alternative syntax will export loadouts only from the units passed to the function.

