## New SBARINFO commands from Zandronum 3.1:
- `IfSpectator [not] [dead]` - executes the following sub block if the local player is (not) a spectator. For additional complexity, it's possible to check if the player is also a dead spectator.
- `IfSpying [not]` - executes the following sub block if the local player is (not) viewing another player's screen.
- Backported `GAMEMODE` lump improvements from Zandronum 3.1 and 3.2. For details go to [Zandronum wiki](https://wiki.zandronum.com/GAMEMODE).

## New properties for `DrawNumber` and `DrawBar`:
| Property | Description |
|---|---|
| jumptics | Remaining jump cooldown tics |
| secondjumptics | Remaining second jump cooldown tics |
| secondjumpsremaining | Remaining second jumps amount |
| crouchslidetics | Remaining crouch slide tics |
| wallclimbtics | Remaining wall climb tics |
| airwallruntics | Remaining air wall run tics |