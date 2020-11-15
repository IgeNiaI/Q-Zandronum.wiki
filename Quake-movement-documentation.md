- Added optional player movement system from Quake games

- Added double jump - enabled by DOUBLEJUMP flag
- Added wall jump - enabled by WALLJUMP flag
- Added wall climb - enabled by WALLCLIMB flag
- Added double tap dash - enabled by DASH flag
- Added crouch sliding - enabled by CROUCHSLIDE flag

- Jumping overrides vertical velocity instead of adding to it. This can be disabled by RAMPJUMP flag.
- Partially fixed jerky movement when spectating someone else
- Removed cl_ticsperupdate and cl_connectiontype from cvar and options
- Made screen bobbing configurable when spectating

- Added decorate flags:
Player.CrouchScale 0.5 - to configure crouch factor
Player.CrouchChangeSpeed 0.08 - to configure speed at what the crouch factor changes
Player.MvType 0 - to select movement type. 0 for vanilla Doom, 1 for Quake, 2 for quake CMP
Player.JumpDelay 7 - to configure delay (in tics) between jumps
Player.SecondJumpZ 8 - to configure doublejump and walljump height
Player.MaxWallClimbTics 70 - to configure maximum tics the player can climb
Player.WallFrictionEnabled 1 - to enable or disable vanilla wall friction
Player.CrouchSpeedFactor 0.5 - to configure speed change when player is crouched
Player.WalkSpeedFactor 0.75 - to configure speed change when player is walking
Player.AirAcceleration 0.25 - to configure player acceleration while in the air. This works completely different in Doom and Quake movements
Player.DashForce 10.0 - to configure the force that is applied to a dashing player
Player.DashDelay 35 - to configure delay (in tics) between player dashes
Player.GroundAcceleration 10.0 - to configure acceleration when player is on ground. Available in Quake movement only.
Player.GroundFriction 6.0 - to configure ground friction. Available in Quake movement only.
Player.SlideAcceleration 10.0 - to configure player acceleration when sliding. Available in Quake movement only.
Player.SlideFriction 1.0 - to configure player friction when sliding. Available in Quake movement only.
Player.SlideMaxTics 70 - to configure how long a player can slide. Available in Quake movement only.
Player.CpmAirAcceleration 17 - to configure air acceleration for CPM character. Available in Quake CPM movement only.
Player.CpmMaxForwardAngleRad 0.122173 - to define max angle (in radians) a player can immediately turn per tick without losing velocity when holding forward button only. Available in Quake CPM movement only.

- Added sound aliases:
*footstep - when the player runs or lands with little velocity
*walljump - when the player jumps from a wall
*doublejump - when the player does a second jump in the air
*slide - when the player is sliding
*wallclimb - when the player is climbing a wall
*dash - when the player dashes