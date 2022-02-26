* Please make sure to read [Modding prerequisites](https://github.com/IgeNiaI/Q-Zandronum/wiki/Modding-prerequisites) page in order to use new ACS functions listed below
* For movement related stuff please visit [Movement changes](https://github.com/IgeNiaI/Q-Zandronum/wiki/Movement-changes) page


## New Flags in Q-Zandronum
- Added `+INVISIBLE_TO_TARGET` flag to make actor invisible to it's target
- Added `+SXF_TRANSFERSPRITE` flag to transfer player's sprite to an item he spawned. The flag is used in `A_SpawnItemEx`


## Decorate ported from Zandronum 3.1 or GZDoom
- `A_SetSpeed(float speed [, int pointer])` - Changes the calling actor's or the pointed to actor's speed
- Added a second parameter to the `Player_SetTeam` line special to enable/disable the broadcast message. By default, the message is still printed to the console. (Ported from Zandronum 3.1)
- Backported `+FPF_TRANSFERTRANSLATION` flag from GZDoom
- The `A_SetScale` function now has the `pointer` and `usezero` parameters like in GZDoom
- The `A_SetAngle` function now has the `pointer` parameter like in GZDoom
- The `A_SetPitch` function now has the `pointer` parameter like in GZDoom
- The `A_ChangeVelocity` function now has the `pointer` parameter like in GZDoom
- The `A_ScaleVelocity` function now has the `pointer` parameter like in GZDoom
- The `A_Teleport` function now has the `pointer` parameter like in GZDoom


## New Decorate in Q-Zandronum
- Using `SIXF_TRANSFERPITCH` flag in `A_SpawnItemEx` now properly updates over the network
- Using `SIXF_TRANSFERSTENCILCOL` flag in `A_SpawnItemEx` now properly updates over the network
- A lot of new movement properties and flags, please refer to [Movement changes](https://github.com/IgeNiaI/Q-Zandronum/wiki/Movement-changes) page for details
- A lot of new weapon properties and flags, please refer to [Weapons changes](https://github.com/IgeNiaI/Q-Zandronum/wiki/Weapons-changes) page for details


## ACS ported from Zandronum 3.1 or GZDoom
- Backported the `bool local` argument for `PlaySound()` from GZDoom. Using it will make the sound only play for players that watch the game from specified actor's eyes.
- `bool SetCurrentGamemode(str gamemode, bool reset)` to switch gamemodes during a game
- `str GetCurrentGamemode()` to get the gamemode being played
- `void SetGamemodeLimits(int limit, int value)` to change gamemode limits
- `bool SetPlayerClass(int player, str class, bool respawn)` to allow changing of a player's class
- `bool SetPlayerChasecam(int player, bool enable)` to enable or disable the built-in chasecam for the player
- `bool GetPlayerChasecam(int player)` to get chasecam type for the player
- `bool SetPlayerScore(int player, int type, int value)` to set the player's score. The type can be either frags, points, wins, deaths, kills, or the item and secret counts.
- `int GetPlayerScore(int player, int type)`  to get the player's score
- `bool ExecuteClientScript(int script, int player, [int arg0, int arg1, int arg2, int arg3])` to execute a CLIENTSIDE script on the server's end, but only for the specified _player_ as opposed to all of them.
- `bool NamedExecuteClientScript(str script, int player, [int arg0, int arg1, int arg2, int arg3])` works the same as `ExecuteClientScript`, but used specifically for named scripts.
- `bool SendNetworkString(int script, str message, [int client])` to send strings from the server to the client(s), and vice versa. If _client_ is -1 or unspecified, the string is sent to all clients. Otherwise, using a valid player number sends the string only to that player.
- `bool NamedSendNetworkString(str script, str message, [int client])` works the same as `SendNetworkString`, but used specifically for named scripts.

**NOTE:** If using `SendNetworkString` and `NamedSendNetworkString` to send strings from the **client** to the **server**, just like with `RequestScriptPuke` and `NamedRequestScriptPuke`, there is no guarantee that the server will receive the string from the client. If the packet containing the string is lost, the server will not receive it at all. Modders should anticipate the possibility that a string might not get sent properly to the server, and if necessary, try to rectify the problem (e.g. have the server execute a CLIENTSIDE script telling the client to resend the string if it expects to receive it, but doesn't).

## New ACS in Q-Zandronum
- Using `GetPlayerInput() & BT_SPEED` now always returns `false` when the player is running and `true` when the player is walking, no matter whether he has `cl_run` ON or OFF and whether he presses the run button or not.
- The `PlaySound()` and `PlayActorSound()` functions don't play sound for the player that called this function, if it is executed on server side. That was done to make it possible to implement unlagged scripts and not play the sound twice. If you need to play the sound on activator's client, then either call this function on both server and client sides, or use the new new `bool playclientside` argument. It comes right after the backported `bool local`. Setting this argument to `true` will make the sound play for the activator player as well.
- `bool InDemoMode()` - to know if a demo is being played
- `SetPredictableValue(int tid, int val_index, int value)` - set a value for client prediction. For details please read [Client predictable action assigned ACS scripts](https://github.com/IgeNiaI/Q-Zandronum/wiki/Client-predictable-action-assigned-ACS-scripts) page
- `GetPredictableValue(int tid, int val_index)` - read the client predictable value. For details please read [Client predictable action assigned ACS scripts](https://github.com/IgeNiaI/Q-Zandronum/wiki/Client-predictable-action-assigned-ACS-scripts) page
- `CheckSolidFooting(int tid, int threshold)` - tells if an actor is on ground, on another actor or in the air. The return values can be either `0 aka CSF_INAIR`, `1 aka CSF_SOLIDGROUND` or `2 aka CSF_SOLIDACTORS`.

## New SBARINFO commands from Zandronum 3.1:
- `IfSpectator [not] [dead]` - executes the following sub block if the local player is (not) a spectator. For additional complexity, it's possible to check if the player is also a dead spectator.
- `IfSpying [not]` - executes the following sub block if the local player is (not) viewing another player's screen.