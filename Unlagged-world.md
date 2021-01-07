- Teleports, Doors, Polyobj, Plats, Floors, Ceilings, Pillars, Elevators, Waggle and Animated Doors react to player's action immediately instead of waiting for server.
- Custom ACS scripts for teleports or jumppads can be unlagged too. For that to work you have to choose `ExecuteWithResult` when assigning an action to a linedef or a thing.
- The above can break some maps that don't use "ExecuteWithResult" for their teleport/jumppad scripts, so there is a `compat_nopredictionacs` compatibility flag that disables unlagged ACS scripts.

The example below was recorded with ping 800 to be more obvious:
![Example gif](https://github.com/IgeNiaI/Q-Zandronum/blob/master/wikifiles/Unlagged_World.gif)