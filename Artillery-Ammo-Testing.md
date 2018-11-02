## Expected behavior
1. Ordnance shows up on CS tablet
1. CS artillery module no longer shows ordnance types (HE, SMOKE, ILLUM, etc)
1. Mission maker can change round count for CS artillery module and synced assets
    1. [Ordnance information](https://github.com/the-star/ALiVE.OS/wiki/Artillery-Ammo-Revamp#ordnance-information)
1. Mission maker can change ordnance display name
1. Round count is reflected in "CS_ArtyOrdnanceRoundcount" variable for battery
    1. [CS_ArtyOrdnanceRoundCount](https://github.com/the-star/ALiVE.OS/wiki/Artillery-Ammo-Revamp#grabbing-battery-round-count-ingame)
1. Round count is decremented when battery is given fire mission
    1. This is done whether the battery actually fires or not
1. Round count is reset to original values if battery is respawned
    1. Original values = what was set in module/sync
1. Custom display names were retained on battery respawn

## Phase 1 Testing
1. Was it straightforward to setup the ordnance information?
    1. Did you run into any issues?
    1. Did you try with both the artillery module and synced units?
1. How did you find the ordnance classnames?
1. Do you like being able to change the ordnance display name?
    1. Would you like a way to change the ordnance display name once the asset is spawned (ingame)?
1. Each ordnance defaults to 30 rounds, would you like a way to modify the default number?
1. Did you try loading up an old mission with the old artillery module?
    1. Was the round count of each ordnance set to 30?

## Phase 2 Testing
1. Setup battery through arty module or synced unit
1. Order fire mission (any parameter should be fine)
    1. No need to try all ordnance
1. Observe if some assets in battery actually fire
    1. If there are rounds going downrange, consider it a success and free feel to move onto the next asset
    1. If the entire battery does not fire, try a few more times
        1. If still no success, follow the steps below

If the entire battery fails to fire after repeated attempts, try to answer the following questions:
1. Classname (or display name) of the arty asset used
1. Classname (or display name) of the ordnance used
1. Was this asset spawned through the CS arty module or was it a synced unit?
1. Did this asset fire in vanilla ALiVE/phase 1?
1. Did you notice if the arty's turret rotated to the front of the vehicle?
1. Did you notice if any crew members were outside the arty asset?

## Misc
1. What assets have you tried with this fork?
1. Did you encounter any script/UI errors?
1. Anything else?