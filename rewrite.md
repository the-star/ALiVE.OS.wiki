# Goal
# Ordnance Information
By default, the round count of each ordnance is 30 rounds. To adjust the number of rounds, you'll need the asset's [magazine classnames](#get_magazine_classnames). The ordnance information is the same for [artillery module](#roundcount_module) and [synced units](#roundcount_synced).

Let's use the M4 Scorcher. We will want SMOKE to have 60 rounds and AT MINES to be be disabled; all other ordnance will have 30 rounds each. The ordnance information will be:
<pre>
[["6Rnd_155mm_Mo_smoke",60],["6Rnd_155mm_Mo_AT_mine",0]]
</pre>

The order of the ordnance does not matter. So the following ordnance information will have the same effect
<pre>
[["6Rnd_155mm_Mo_AT_mine",0],["6Rnd_155mm_Mo_smoke",60]]
</pre>

Note, put the magazine classname between quotes.

## Single ordnance
Even if you only change one ordnance, the ordnance information is enclosed in braces
<pre>
[["6Rnd_155mm_Mo_smoke",60]]
</pre>

## Changing ordnance display name
By default, the [displayName](https://community.bistudio.com/wiki/CfgMagazines_Config_Reference#displayName.3D.22.22) of the ordnance is shown in the player tablet for that ordnance.

Let's say you want the SMOKE rounds for the M4 Scorcher to display as "LIKE A NINJA"
<pre>
[["6Rnd_155mm_Mo_smoke",60,"LIKE A NINJA"],["6Rnd_155mm_Mo_AT_mine",0]]
</pre>

Note, the display name of AT MINE will be unchanged. Using this, you can emulate the old ordnance types of HE, SMOKE, SADRAM, etc.

<a name="roundcount_module"></a>
# Setting Round Count in Artillery Module
Put the ordnance information into the <code>Artillery Ammo</code> parameter in the artillery module.

<TODO NEED A SCREENSHOT OF MODULE HERE>

<a name="roundcount_synced"></a>
# Setting Round Count for synced unit
You'll need to set <code>"CS_ARTILLERY_AMMO"</code> to store the ordnance information to the asset.

For example,
<pre>
this setVariable ["CS_TYPE", "ARTY"];
this setVariable ["CS_ARTILLERY_AMMO", [["6Rnd_155mm_Mo_AT_mine",0],["6Rnd_155mm_Mo_smoke",60]]];
</pre>

This is similar to how the CALLSIGN of an asset is set.

# Code Snippets
<a name="get_magazine_classnames"></a>
## Grabbing artillery magazine classnames
You can find the classnames ingame or by consulting online documentation. I suggest using the ingame method as it's more straightforward.

### Ingame
Have your cursor pointed at the artillery vehicle and run the following in the admin debug console
<pre>
_veh = cursorTarget;
_ammo = getArtilleryAmmo [_veh];
copyToClipboard str(_ammo);
</pre>

Now, you can paste <code>Ctrl + V</code> the data into a text file for easy editing.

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
</pr>