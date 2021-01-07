## General movement properties

Many new properties were added to better tweak movement mechanics

* To play footsteps sound you need to use a `*footstep` alias

| Decorate | ACS | Default | Description |
|---|---|---|---|
| Player.ForwardMove | - | 1,1,1,1 | `Walking`, `Running`, `Crouch walking`, `Crouch running` speed scale when moving forward and backward |
| Player.SideMove | - | 1,1,1,1 | `Walking`, `Running`, `Crouch walking`, `Crouch running` speed scale when strafing left and right |
| Player.CrouchScale | APROP_CrouchScale | 0.5 | Player crouch factor |
| Player.CrouchChangeSpeed | APROP_CrouchChangeSpeed | 0.08 | Speed at what the crouch factor changes |
| Player.FootstepInterval | APROP_FootstepInterval | 12 | Delay in tics between footsteps sound |
| Player.FootstepVolume | APROP_FootstepVolume | 1.0 | Footsteps sound volume |
| Player.AirAcceleration | APROP_AirAcceleration | 0.25 | Player acceleration while in the air |
| Player.VelocityCap | APROP_VelocityCap | 0 | Horizontal velocity cap |
| Player.MvType | APROP_MvType | 0 | Movement type. `0` for vanilla Doom, `1` for Quake, `2` for Quake CPM |

**Notes:**

* `Player.ForwardMove` and `Player.SideMove` that walking and crouch running speed is a half of running speed, and crouch walking is a quarter of running speed. So, for example, if you want the player to always walk at the same speed, you need to set this property to `2,1,2,4`.

* `Player.ForwardMove` is by default 25% higher than `Player.SideMove`. So, if you want the player to strafe as fast as moving forward, then use `Player.SideMove 1.25,1.25,1.25,1.25`

* `Player.VelocityCap` only affects velocity produced by player movement. External thrusts like jumppads or rocketboosts can still exceed this limit and it will remain until the player slows down due to ground friction or hits a wall.

***

## Jumping

Q-Zandronum has a concept called `Second jump`. To trigger second jump you need to first be in the air and then press the jump key. However, that is not available by default, because the `Player.SecondJumpAmount` property is 0. Increasing the value will essentially grant the player a double jump ability. You can also set the property to -1 for infinite jumps.

* To play second jump sound you need to use a `*secondjump` alias
* 

| Decorate | ACS | Default | Description |
|---|---|---|---|
| Player.JumpDelay | APROP_JumpDelay | 7 | Delay in tics between jumps |
| Player.SecondJumpZ | APROP_SecondJumpZ | 8 | Second jump vertical thrust |

***

## Wall climbing

* To enable wall climbing you need to use `+WALLCLIMB` flag
* To play wall climb sound you need to use a `*wallclimb` alias

| Decorate | ACS | Default | Description |
|---|---|---|---|
| Player.WallClimbMaxTics | APROP_JumpDelay | 70 | Maximum tics the player can climb without touching the ground |

***

## Quake movement properties
Unlike default Doom movement, where in order to go faster you need to strafe run, in Quake movement running diagonally does not increase speed at all. Instead you have to utilize a mechanic known as `Strafe Jumping` or `Bunny hopping`.

* To enable Quake movement you need to use `Player.MvType 1`. It is highly recommended to use `Player.JumpDelay 0` and `Player.SideMove 1.25,1.25,1.25,1.25` to achieve a more canon quake movement mechanic
* To enable crouch sliding you need to use a `+CROUCHSLIDE` flag
* To play crouch sliding sounds you need to use a `*slide` alias

Below values are only relevant to Quake movement type
| Decorate | ACS | Default | Description |
|---|---|---|---|
| Player.GroundAcceleration | APROP_GroundAcceleration | 10.0 | Acceleration when player is on ground |
| Player.GroundFriction | APROP_GroundFriction | 6.0 | Ground friction |
| Player.SlideAcceleration | APROP_SlideAcceleration | 10.0 | Player acceleration when crouch sliding |
| Player.SlideFriction | APROP_SlideFriction | 1.0 | Player friction when crouch sliding |
| Player.SlideMaxTics | APROP_SlideMaxTics | 70 | How long a player can crouch slide without resting |

## Quake CPM movement properties
Quake CPM aka Quake Challenge ProMod was a mod for Quake 3 that was so good that it became a canon. The main difference is that in CPM you have much better air control and can turn at a wide angle while in the air.

* To enable CPM movement you need to use `Player.MvType 2`

All Quake movement properties are relevant for CPM movement as well.
| Decorate | ACS | Default | Description |
|---|---|---|---|
| Player.CpmAirAcceleration |  | 17 | Air acceleration for CPM character |
| Player.CpmMaxForwardAngleRad |  | 0.122173 | Max angle (in radians) a player can immediately turn per tick without losing velocity |