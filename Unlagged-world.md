- Teleports, Doors, Polyobj, Plats, Floors, Ceilings, Pillars, Elevators, Waggle and Animated Doors react to player's action immediately instead of waiting for server.
- Added an option to make ACS scripts predictable on clients. This is useful for custom teleports and jumppads. To use it you have to choose "ExecuteWithResult" when assigning an action to linedef or a thing.
- Added a "compat_nopredictionacs" compatibility flag for maps that don't support client predicted ACS

The example below was recorded with ping 800 to be more obvious:
![Example gif](https://github.com/IgeNiaI/Q-Zandronum/blob/master/wikifiles/Unlagged_World.gif)