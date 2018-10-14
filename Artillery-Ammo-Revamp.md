# Goal
This project aims to allow for better mod support of artillery assets in ALiVE. Specifically how artillery ammo is retrieved.

<a name="ordnance_info"></a>
# Ordnance Information
By default, the round count of each ordnance is 30 rounds. To adjust the number of rounds, you'll need the asset's [magazine classnames](#get_magazine_classnames).

Let's use the M4 Scorcher. We want SMOKE to have 60 rounds and AT MINES to be be disabled; all other ordnance will have 30 rounds each. The ordnance information will be:
<pre>
[["6Rnd_155mm_Mo_smoke",60],["6Rnd_155mm_Mo_AT_mine",0]]
</pre>

The order of the ordnance does not matter. So the following ordnance information will have the same effect
<pre>
[["6Rnd_155mm_Mo_AT_mine",0],["6Rnd_155mm_Mo_smoke",60]]
</pre>

Note, put the magazine classname between quotes. Also, the magazine classname is case-sensitive.

## Single ordnance
Even if you only want to change one ordnance, the ordnance information must be enclosed in braces
<pre>
[["6Rnd_155mm_Mo_smoke",60]]
</pre>

## Changing ordnance display name
By default, the [displayName](https://community.bistudio.com/wiki/CfgMagazines_Config_Reference#displayName.3D.22.22) of the ordnance is shown in the player tablet for that ordnance.

Let's say you want the SMOKE rounds for the M4 Scorcher to display as "LIKE A NINJA"
<pre>
[["6Rnd_155mm_Mo_smoke",60,"LIKE A NINJA"],["6Rnd_155mm_Mo_AT_mine",0]]
</pre>

Note, the display name of AT MINE will be unchanged.

You can use this to emulate the old ordnance types: HE, SMOKE, SADRAM, etc.

<a name="roundcount_module"></a>
# Setting Ordnance Info in Artillery Module
Put the [ordnance information](#ordnance_info) into the <code>Artillery Ammo</code> parameter in the artillery module.

[[images/arty_module.jpg]]

<a name="roundcount_synced"></a>
# Setting Ordnance Info for Synced Unit
You'll need to set <code>"CS_ARTILLERY_AMMO"</code> to store the [ordnance information](#ordnance_info) to the asset.

For example,
<pre>
this setVariable ["CS_TYPE", "ARTY"];
this setVariable ["CS_ARTILLERY_AMMO", [["6Rnd_155mm_Mo_AT_mine",0],["6Rnd_155mm_Mo_smoke",60]]];
</pre>

This is similar to how the CALLSIGN of an asset is set.

[[images/arty_sync.jpg]]

# Code Snippets
<a name="get_magazine_classnames"></a>
## Grabbing artillery magazine classnames
You can find the classnames ingame or by consulting online documentation. I suggest using the ingame method as it's more straightforward.

### Ingame
Have your cursor pointed at the artillery asset and run the following in the admin debug console
<pre>
_veh = vehicle cursorTarget;
_ammo = getArtilleryAmmo [_veh];
copyToClipboard str(_ammo);
</pre>

Now, you can paste <code>Ctrl + V</code> the data into a text file for easy editing.

Note, make sure to point at the vehicle/static object and not the man.

### Online documentation
For vanilla units, consult [CfgVehicles WEST](https://community.bistudio.com/wiki/Arma_3_CfgVehicles_WEST), [CfgVehicles EAST](https://community.bistudio.com/wiki/Arma_3_CfgVehicles_EAST), and [CfgVehicles GUER](https://community.bistudio.com/wiki/Arma_3_CfgVehicles_GUER).

The magazines for the M4 Scorcher are
<pre>
1x 32Rnd_155mm_Mo_shells
1x 4Rnd_155mm_Mo_guided
1x 6Rnd_155mm_Mo_mine
1x 2Rnd_155mm_Mo_Cluster
1x 6Rnd_155mm_Mo_smoke
1x 2Rnd_155mm_Mo_LG
1x 6Rnd_155mm_Mo_AT_mine
1x 96Rnd_40mm_G_belt
2x 200Rnd_127x99_mag_Tracer_Red
1x SmokeLauncherMag
</pre>

You only need to be concerned with artillery ordnance. Also, the magazine counts 1x, 2x, etc are unneeded
<pre>
32Rnd_155mm_Mo_shells
4Rnd_155mm_Mo_guided
6Rnd_155mm_Mo_mine
2Rnd_155mm_Mo_Cluster
6Rnd_155mm_Mo_smoke
2Rnd_155mm_Mo_LG
6Rnd_155mm_Mo_AT_mine
</pre>

<a name="get_battery_roundcount"></a>
## Grabbing battery round count (ingame)
To get the number of rounds remaining for the battery, use the following code with your cursor pointed at the artillery asset.
<pre>
_battery = leader cursorTarget;
_roundcount = _battery getVariable ["CS_ArtyOrdnanceRoundcount", []];
hint format ["%1: %2", _battery, _roundcount];
</pre>

The format for roundcount is the same as getArtilleryAmmo for the asset.

An example roundcount for the M4 Scorcher is
<pre>
[0,30,60,90,999,2,5]
</pre>

which correlates to

|Magazine classname|Roundcount|
|-|-|
|32Rnd_155mm_Mo_shells|0|
|4Rnd_155mm_Mo_guided|30|
|6Rnd_155mm_Mo_mine|60|
|2Rnd_155mm_Mo_Cluster|90|
|6Rnd_155mm_Mo_smoke|999|
|2Rnd_155mm_Mo_LG|2|
|6Rnd_155mm_Mo_AT_mine|5|

<a name="set_battery_roundcount_ingame"></a>
## Setting battery round count (ingame)
If the artillery asset has already been spawned, you can still modify their roundcount. 

Using the M4 Scorcher as an example, use the following code with your cursor pointed at it
<pre>
_roundcount = [100,30,60,90,99,0,5];
_battery = leader cursorTarget;
_battery setVariable ["CS_ArtyOrdnanceRoundcount", _roundcount, true];
</pre>

Note the <code>true</code> in setVariable, this is important as this updated information needs to be broadcasted to all clients and the server.

So, in the example above, <code>_roundcount</code> translates to

|Magazine classname|Roundcount|
|-|-|
|32Rnd_155mm_Mo_shells|100|
|4Rnd_155mm_Mo_guided|30|
|6Rnd_155mm_Mo_mine|60|
|2Rnd_155mm_Mo_Cluster|90|
|6Rnd_155mm_Mo_smoke|99|
|2Rnd_155mm_Mo_LG|0|
|6Rnd_155mm_Mo_AT_mine|5|

Note, you must enter a round count for each ordnance unlike ordnance information; there is no default round count here.

The format is the same as getArtilleyAmmo and discussed more in [getting round count](#get_battery_roundcount).

# Technical Details
This project uses [getArtilleryAmmo](https://community.bistudio.com/wiki/getArtilleryAmmo) and removes the strict [ordnance type mapping](https://github.com/ALiVEOS/ALiVE.OS/blob/master/addons/x_lib/functions/config/fnc_getArtyRounds.sqf).

This approach is similar to [how CAS ammo is grabbed](https://github.com/ALiVEOS/ALiVE.OS/blob/master/addons/sup_combatsupport/scripts/NEO_radio/functions/ui/cas/fn_casTaskLbSelChanged.sqf#L83-L88).