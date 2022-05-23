- In Q-Zandronum `+speed` is always considered pressed when the player is walking and unpressed when the player is running, no matter whether he has `cl_run` ON or OFF and whether he presses the run button or not. That means that using `GetPlayerInput(-1, INPUT_BUTTONS) & BT_SPEED` will return `true` if the player is walking and `false` if he is running.

- Added `gl_show_hitbox` and `gl_hitbox_line_width` cvars to display actor hitboxes to simplify mod development. Also added a `HitboxColor` actor property to set different hitbox colors to different actors.

- Added a `sv_enableprojectilehitboxfix` flag that fixes projectile vertical hitbox offset. Keep in mind that this can break some mods. Also it is not recommended when playing vanilla Doom, Heretic, Hexen and Strife games.

- The clients no longer send their FOV to the server. That is to not kick players when `sv_limitcommands` is enabled and when players change their FOV in settings. Because of that mod developers have to send client FOV themselves if they want to know that value on server side.

- The servers will ignore modified TITLEMAP in wads, so they can be optional.

- Added a `noselect` flag for class definitions that prevents it from showing up in player menu.