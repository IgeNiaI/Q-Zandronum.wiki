* Please make sure to read [Modding prerequisites](https://github.com/IgeNiaI/Q-Zandronum/wiki/Modding-prerequisites) page in order to use new ACS properties listed below

## Effect Actors
Q-Zandronum 1.3 introduced a way to spawn actors when a certain movement action like jumping, landing or crouch sliding is performed. Originally this was intended for purely cosmetic purposes, but can also be used to spawn actors that can affect gameplay. The actors will spawn 

 To use this feature you first need to create an actor you want to spawn, then provide it's class name to the action.

| Decorate | ACS | Default | Description |
|---|---|---|---|
| Player.JumpEffectActor | APPROP_JumpEffectActor | - | The actor will spawn on every jump. This is the same time when `*jump` sound is played. |
| Player.SecondJumpEffectActor | APPROP_SecondJumpEffectActor | - | The actor will spawn on every second jump (double jump, wall jump). Please read [Movement changes](https://github.com/IgeNiaI/Q-Zandronum/wiki/Movement-changes) for what Second Jump feature is. This is the same time when `*secondjump` sound is played. |
| Player.LandEffectActor | APPROP_LandEffectActor | - | The actor will spawn on every land. This is the same time when `*land` sound is played. |
| Player.GruntEffectActor | APPROP_GruntEffectActor | - | The actor will spawn on every grunt. This is the same time when `*grunt` sound is played. |
| Player.FootstepEffectActor | APPROP_FootstepEffectActor | - | The actor will spawn on every step. This is the same time when `*footstep` sound is played aka it's bound to `Player.FootstepInterval` property. |
| Player.FootstepInterval | APPROP_FootstepInterval | 12 | Configures how often the `*footstep` sound is played and the `Player.WallClimbEffectActor` actor is spawned. |
| Player.CrouchSlideEffectActor | APPROP_CrouchSlideEffectActor | - | The actor will spawn periodically when the player is crouch sliding. Since the `*slide` sound is looped, the Effect Actor's spawn interval is configured by `Player.CrouchSlideEffectInterval` property. |
| Player.CrouchSlideEffectInterval | APPROP_CrouchSlideEffectInterval | 12 | Configures how often the `Player.CrouchSlideEffectActor` actor is spawned. |
| Player.WallClimbEffectActor | APPROP_WallClimbEffectActor | - | The actor will spawn periodically when the player is wall climbing. Since the `*wallclimb` sound is looped, the Effect Actor's spawn interval is configured by `Player.WallClimbEffectInterval` property. |
| Player.WallClimbEffectInterval | APPROP_WallClimbEffectInterval | 12 | Configures how often the `Player.WallClimbEffectActor` actor is spawned. |