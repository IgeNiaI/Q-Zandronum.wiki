### Gameplay
- `sv_spawnfarthest 1` will choose among three farthest spawn points instead of one
- Added duel warmup mode and the `sv_duelwarmup` cvar. Dueling players have to type `/ready` in chat to start the match
- Added a `start_duel` command for server administrators to force start a duel if both duelers don't start the duel themselves for too long.
- Added a Source-like spectator that can freely move thru walls. It is enabled by default and can be toggled using `cl_spectsource` variable.
- Modified invasion mode to respawn players when new wave starts. Can be configured using `sv_respawnonnewwave` cvar.
- Weapons shoot at the crosshair instead of below it. Can be disabled by `ZACOMPATF_DISABLE_CROSSHAIR_ACCURATE` flag in options
- Players can now climb a ledge when going upward and holding crouch key. The most possible scenario for this is when using a jumppad.
- Missiles will now go thru shootthru 3d floors. Previously only hitscan weapons could do that.

### Fixes
- FOV is no longer reset on player respawn or spectating other players. Servers can no longer force player's FOV
- Spectators no longer affect `sv_spawnfarthest 1` logic
- Backported Zandronum 3.1 Leo's fixes for the tic buffer, unlagged being shifted one tic and P_PlayerThink being called after the previous players had already moved online potentially voiding hitscan attacks.
- Railgun puffs now spawn when shooting floors and ceilings
- Server pitch limits increased to -90 +90 degrees
- Added freedoom 12.1 hashes to lump compilation

### New CVARs and flags
- Added `INVISIBLE_TO_TARGET` decorate flag to make actor invisible to it's target
- Added `vid_alwaysrender` cvar to render the game when it is not focused. Also added it to Display Options menu
- Added `sv_endleveldelay` cvar to configure scoreboard timeout
- Added `cl_spykiller` cvar to switch spectator to a player that killed someone you were spectating
- Added `cl_weaponsway` cvar that replaces weapon bobing with sway
- Added `m_zoomedscale` cvar to configure mouse sensitivity when zoomed in
- Added `pickup_blend_scalar` and `blood_fade_scalar` cvars to modify pickup screen flash. Also added them to HUD Options menu

### Default options changes
- Most key bindings were changed to match modern games default bindings (mostly Quake Champions)
- **Renderer** from Software to OpenGL
- **Mouse Prescale** to OFF
- **Mouse Pitch** from 1.0 to 0.5
- **Crosshair** from 0 to 2
- **Sprite Clip** from 1 to 0
- **General Volume** from 1.0 to 0.5
- **Music volume** from 0.5 to 0.25
- **Menu volume** from 0.6 to 0.3
- **Scale Text** from OFF to ON
- `movebob` from 0.25 to 0.05
- `cl_medals` from ON to OFF