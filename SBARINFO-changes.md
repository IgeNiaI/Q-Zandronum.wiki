## New SBARINFO commands from Zandronum 3.1:
- `IfSpectator [not] [dead]` - executes the following sub block if the local player is (not) a spectator. For additional complexity, it's possible to check if the player is also a dead spectator.
- `IfSpying [not]` - executes the following sub block if the local player is (not) viewing another player's screen.
- Backported `GAMEMODE` lump improvements from Zandronum 3.1 and 3.2. For details go to [Zandronum wiki](https://wiki.zandronum.com/GAMEMODE).

## New properties for `DrawNumber` and `DrawBar`:
| Property | Description |
|---|---|
| lives | Remaining lives if limited. DrawNumber only! |
| jumptics | Remaining jump cooldown tics |
| secondjumptics | Remaining second jump cooldown tics |
| secondjumpsremaining | Remaining second jumps amount |
| crouchslidetics | Remaining crouch slide tics |
| wallclimbtics | Remaining wall climb tics |
| airwallruntics | Remaining air wall run tics |

## IfProperty
Q-Zandronum has a new SBARINFO function `IfProperty <property> [not] <value> [%]`. It acts similarly to [IfHealth from GZDoom](https://zdoom.org/wiki/IfHealth), but works with wider variety of player properties.

### Available properties

| Property | Description |
|---|---|
| health | The player's current health level |
| armor | The amount of armor the player is currently carrying |
| ammo1 | The amount of primary ammo for the current weapon |
| ammo2 | The amount of secondary ammo for the current weapon |
| ammo <AmmoType> | The amount of the specified ammo the player is holding |
| airtime | The player's remaining air supply (in seconds) when underwater |
| lives | Remaining lives if limited |
| savepercent | Indicates the percentage of damage absorbed by armor |
| secondjumptics | Remaining second jump cooldown tics |
| secondjumpsremaining | Remaining second jumps amount |
| crouchslidetics | Remaining crouch slide tics |
| wallclimbtics | Remaining wall climb tics |
| airwallruntics | Remaining air wall run tics |