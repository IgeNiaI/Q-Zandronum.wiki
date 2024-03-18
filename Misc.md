**NOTE: Keep in mind that below changes are relative to Zandronum 3.0**

- The engine will correctly detect main monitor and it's resolution on first launch.
- Game now keeps rendering when it's not in focus. This can be controlled via `vid_activeinbackground` cvar.
- Changed skirmish skill level numbers to their text equivalents.
- Vertical mouse sensitivity is no longer twice as strong as horizontal one.
- Added a `randomclass` cmd to pick a random class once.
- Added a `m_zoomedscale` cvar to configure mouse sensitivity when zoomed.
- Added a `vid_maxfps` cvar.
- Added a `cl_fovchangespeed` cvar to configure how fast player FOV changes.
- Added a `sv_fulltranslatesaturation` cvar to disable lowering enemy color override saturation.
- Replaced `crosshairscale` bool cvar with `crosshairscalef` floar cvar that makes crosshair scale more configurable.
- The game will display a "lagging" icon in scoreboard for lagging players.
- The game will display an "in menu" icon above the player and in scoreboard when the player is in menu.
- The clients no longer send their FOV to the server. That is to not kick players when `sv_limitcommands` is enabled and when players change their FOV in settings. Because of that mod developers have to send client FOV themselves if they want to know that value on server side.
- Added `movesway` cvar to sway the weapon when turning or jumping. By default it is set to `0` aka it is disabled.
- Weapon bob, sway and Decorate `offset` now smoothly interpolate when rendering above 35 fps.
- When joining a server with incompatible WADs, the game will tell what wads are incompatible.
- Backported new color definitions from Zandronum 3.1
- `wait 0` is now acceptable and will properly wait one tic. This is because the wait CCMD was always off by one tic, meaning that `wait` or `wait 1` actually delayed a command by 2 tics.