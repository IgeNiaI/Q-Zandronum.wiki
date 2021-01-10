* Please make sure to read [Modding prerequisites](https://github.com/IgeNiaI/Q-Zandronum/wiki/Modding-prerequisites) page in order to use new ACS functions listed below
* For movement related stuff please visit [Movement changes](https://github.com/IgeNiaI/Q-Zandronum/wiki/Movement-changes) page


## New Flags in Q-Zandronum
- Added `+INVISIBLE_TO_TARGET` flag to make actor invisible to it's target
- Added `+SXF_TRANSFERSPRITE` flag to transfer player's sprite to an item he spawned. The flag is used in `A_SpawnItemEx`
- Added `+NOPRIMAUTOFIRE` and `+NOALTAUTOFIRE` flags. They act the same as `+NOAUTOFIRE`, but only affect primary or secondary fire respectively
- Added `+XF_QROCKETJUMP` decorate flag so that exploded missiles will thrust the player like in Quake games


## Decorate ported from Zandronum 3.1 or GZDoom
- `A_SetSpeed(float speed [, int pointer])` - Changes the calling actor's or the pointed to actor's speed
- Added a second parameter to the `Player_SetTeam` line special to enable/disable the broadcast message. By default, the message is still printed to the console. (Ported from Zandronum 3.1)
- Backported `+FPF_TRANSFERTRANSLATION` flag from GZDoom
- Backported `+FPF_NOAUTOAIM` flag from GZDoom


## New Decorate in Q-Zandronum
- Added `Weapon.SwaySpeed` property to configure how far and how fast a weapon will sway when `cl_weaponsway` is enabled.
- Using `SIXF_TRANSFERPITCH` flag in `A_SpawnItemEx` now properly updates over the network
- Using `SIXF_TRANSFERSTENCILCOL` flag in `A_SpawnItemEx` now properly updates over the network
- A lot of new movement properties and flags, please refer to [Movement changes](https://github.com/IgeNiaI/Q-Zandronum/wiki/Movement-changes) page for details


## ACS ported from Zandronum 3.1
- `bool SetCurrentGamemode(str gamemode, bool reset)` to switch gamemodes during a game
- `str GetCurrentGamemode()` to get the gamemode being played
- `void SetGamemodeLimits(int limit, int value)` to change gamemode limits
- `bool SetPlayerClass(int player, str class, bool respawn)` to allow changing of a player's class
- `bool SetPlayerChasecam(int player, bool enable)` to enable or disable the built-in chasecam for the player
- `bool GetPlayerChasecam(int player)` to get chasecam type for the player
- `bool SetPlayerScore(int player, int type, int value)` to set the player's score. The type can be either frags, points, wins, deaths, kills, or the item and secret counts.
- `int GetPlayerScore(int player, int type)`  to get the player's score


## New ACS in Q-Zandronum
- Using `GetPlayerInput() & BT_SPEED` now always returns `false` when the player is running and `true` when the player is walking, no matter whether he has `cl_run` ON or OFF and whether he presses the run button or not.
- `bool InDemoMode()` - to know if a demo is being played
- `SetPredictableValue(int tid, int val_index, int value)` - set a value for client prediction. For details please read [Client predictable action assigned ACS scripts](https://github.com/IgeNiaI/Q-Zandronum/wiki/Client-predictable-action-assigned-ACS-scripts) page
- `GetPredictableValue(int tid, int val_index)` - read the client predictable value. For details please read [Client predictable action assigned ACS scripts](https://github.com/IgeNiaI/Q-Zandronum/wiki/Client-predictable-action-assigned-ACS-scripts) page