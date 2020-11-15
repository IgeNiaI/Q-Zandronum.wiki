### New CVARs
- Added `pickup_blend_scalar` and `blood_fade_scalar` cvars to modify pickup screen flash. Also added them to HUD Options menu
- Added `vid_alwaysrender` cvar to render the game when it is not focused. Also added it to Display Options menu

### Fixes
- FOV is no longer reset on player respawn or spectating other players. Servers can no longer force player's FOV
- Spectators no longer affect `sv_spawnfarthest 1` logic

### Default options changes
- **Renderer** from Software to OpenGL
- **Mouse Prescale** to OFF
- **Mouse Pitch** from 1.0 to 0.5
