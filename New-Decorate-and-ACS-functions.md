* Please make sure to read [Modding prerequisites](https://github.com/IgeNiaI/Q-Zandronum/wiki/Modding-prerequisites) page in order to use new ACS functions listed below
* For movement related stuff please visit [Movement changes](https://github.com/IgeNiaI/Q-Zandronum/wiki/Movement-changes) page

## Decorate ported from Zandronum 3.1
- `A_SetSpeed(float speed [, int pointer])` - Changes the calling actor's or the pointed to actor's speed

## New Decorate in Q-Zandronum
- `Weapon.SwaySpeed` to configure how fast a weapon sway and how fast it returns
- A lot of new movement flags, please  refer to https://github.com/IgeNiaI/Q-Zandronum/wiki/Movement-changes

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
- `bool InDemoMode()` to know if a demo is being played