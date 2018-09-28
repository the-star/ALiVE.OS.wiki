# Goal
# Modifying Ammo Count of Arty Module

By default, the round count of each ordnance is 30 rounds. To adjust number of rounds, you'll need the magazine class name of each ordnance.

Let's use the M4 Scorcher. We will want SMOKE to have 60 rounds and AT MINES to be be disabled; all other rounds will have 30 rounds each. This can be done using the following:
<pre>
[["6Rnd_155mm_Mo_smoke",60],["6Rnd_155mm_Mo_AT_mine",0]]
</pre>

The order of the rounds does not matter. So the following will have the same effect:
<pre>
[["6Rnd_155mm_Mo_AT_mine",0],["6Rnd_155mm_Mo_smoke",60]]
</pre>

Note how the display name of AT MINES will be unchanged. Be sure to put your text between quotes.

# Modifying Ammo of Synced Unit

# Changing Ammo Display Name
By default, the [displayName](https://community.bistudio.com/wiki/CfgMagazines_Config_Reference#displayName.3D.22.22) of the ordnance is shown in the player tablet for that ordnance.

Let's say you want the SMOKE rounds for the M4 Scorcher to display as "LIKE A NINJA":
<pre>
[["6Rnd_155mm_Mo_smoke",60,"LIKE A NINJA"],["6Rnd_155mm_Mo_AT_mine",0]]
</pre>

Note, the display name of AT MINE will be unchanged. Using this, you can emulate the old ordnance types of HE, SMOKE, SADRAM, etc.

# Code Snippets
## Grabbing artillery magazine classnames in game
Have your cursor pointed at the artillery vehicle and run the following in the admin debug console:
<pre>
_veh = cursorTarget;
_ammo = getArtilleryAmmo [_veh];
copyToClipboard str(_ammo);
</pre>

Now, you can paste <code>(Ctrl + V)</code> the data into a text file for easy editing.