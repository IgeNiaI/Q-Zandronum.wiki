## Introduction
As we all know, playing with or against other players is fun. But multiplayer also brings network related issues that you won't face when playing alone. Those issues are `network latency` (e.g. a time it takes for signal to go from server/client to client/server and back, also known as `ping`) and `packet loss` (e.g. when a command sent from server/client to client/server is lost). Luckily, there are ways to partially negate these issues and make multiplayer gameplay smoother.

## Client Prediction
First thing that should be solved, when making a multiplayer game, is delayed movement. Imagine that you pressed a button to move forward. Your client will then send a command to the server, the server will calculate your movement, then send back a response, and only then your character will start moving on your screen. And the higher your ping is, the more delayed your movement will be.

There is a solution to that called `Client Prediction`. Now, imagine the same scenario as above. When you press a button, your client will send a command to the server, but it will also start moving your character immediately so that it doesn't feel delayed. It will also remember your input, the character state (whether it crouched or jumped or did something else) for each tick that the game run until it received a response from the server. It other words, it will try to predict your position, but will also remember your input to adjust your position if the prediction doesn't match what the server tells.

Zandronum (and Q-Zandronum) already does client prediction, so nothing to worry about. However, if you want to implement custom movement features for your mod, you'll need to make it client predictable so that it feels lagless. But more on that later.

## Server Unlagged
Second thing is shooting with network latency. Imagine that you are about to shoot a moving target. You see the enemy, move your cursor perfectly, and shoot. But by the time your shooting command will reach the server, your target will already move from there. In fact, he is already not there, because information about his movement came to you with a delay. So you are shooting into the air.

There is a solution to that as well, called `Unlagged`. Since all damage calculation is done on server (or else it will be a huge security hole for cheaters to abuse), the server has to compensate for your ping. It is done in a few simple steps. First the server will remember every player's position for last 70 ticks (2 seconds). Then, when someone shoots, it will look at that player's ping and move everyone except the shooter back to where they were according to the shooter's ping. Then the server will calculate the attack, damage the victims if needed and bring everyone back to their current position.

Zandronum (and Q-Zandronum) already supports this for hitscan attacks. However, unlagged projectiles were only introduced in Q-Zandronum 1.3.

## Q-Zandronum 1.3 changes
Before 1.3, most Decorate functions would not execute on client at all, or will only do some very basic stuff like play a sound and leave. In 1.3 most Decorate functions ([full list is here](https://github.com/IgeNiaI/Q-Zandronum/wiki/How-to-make-your-mod-feel-lagless-in-multiplayer#list-of-functions-that-are-can-now-execute-on-clients)) will execute on client, but with a limitation. The client is only allowed to do that if the functions is called by this client's player pawn, or if the calling actor is marked as `clientside` (e.g. belongs to that client and does not exist on the server and other clients).

This behaviour is disabled by default and has to be enabled via a `compat_allowmoreclientsidefunctions` cvar

## How Q-Zandronum 1.3 unlags projectiles
When the `compat_allowmoreclientsidefunctions` cvar is on, the `A_FireCustomMissile` and `A_SpawnItemEx` functions can be executed on client. That means that the client will spawn those actors before respected command reaches the server, and the server is supposed to consider that. In short - the solution is a combination of client prediction and server unlagged.

So, let's imagine that we are using the `A_FireCustomMissile` to shoot a rocket. The client will spawn the respected rocket and mark it as `clientside` (because the server hasn't spawned it yet). That rocket will go thru it's decorate states as normal and play respected animations. It can also explode if it hits a monster, a player or a wall just like you expect a rocket to do. However, it will not damage other players and monsters, because only the server has authority to do that. The only exception to that are actors marked as `clientside`, because they are handled by this client and don't exist for others.

After a while, the player attack signal will reach the server and it will call the `A_FireCustomMissile` function too and spawn the respected rocket. Then, it will look at player's ping and will start compensating it (see [Server Unlagged](https://github.com/IgeNiaI/Q-Zandronum/wiki/How-to-make-your-mod-feel-lagless-in-multiplayer#server-unlagged)). The projectile unlagged process, however, is a bit more complicated than unlagging hitscan attacks, because the rocket is not instant, but moves at a certain speed. So the server will move all other players back to where they were according to shooter's ping, and will see if the rocket hit anyone. But it won't restore everyone to their current positions yet. Instead it will move players and the rocket one tick further, and check if it hit anyone again. Then again, and again, until it reaches current tick, or until the rocket explodes.

If the rocket exploded during unlagged calculations, the server will send a signal about it to the clients so that they play the explosion animations. If the rocket is still active, the server will send a signal to clients to spawn that rocket on their end. Keep in mind that the rocket already moved forward on server during unlagged calculations, so the clients will spawn it already shifted. The shift distance depends on rocket speed and player's ping and can range from right where the shooter is up to meters away and it can look like it spawned in thin air. The server will send this signal to the shooter as well, and then the shooter will replace it's `clientside` rocket with the server one to stay in sync. That means that the rocket will no longer be marked as `clientside` and this client no longer has direct control over it.

| New flag name | Function | Effect |
|---|---|---|
| `FPF_NOUNLAGGED`<br>`SXF_NOUNLAGGED`<br>`CMF_NOUNLAGGED` | `A_FireCustomMissile`<br>`A_SpawnItemEx`<br>`A_CustomMissile` | The server will not run unlagged calculations for the spawned actor, so the actor will spawn with no latency compensation. |
| `FPF_SKIPOWNER`<br>`SXF_SKIPOWNER`<br>`CMF_SKIPOWNER` | `A_FireCustomMissile`<br>`A_SpawnItemEx`<br>`A_CustomMissile` | The server will not send data about the spawned actor to the shooter's client, so the client will still have it's `clientside` actor. Keep in mind that in this case the `clientside` actor will not be synched with the server. |
| `FPF_FORCESERVERSIDE`<br>`SXF_FORCESERVERSIDE`<br>`CMF_FORCESERVERSIDE` | `A_FireCustomMissile`<br>`A_SpawnItemEx`<br>`A_CustomMissile` | The actor will only spawn on the server and then replicate to clients. The shooter client will not try to predict spawn this actor at all. |

## Synchronizing random
There is one big problem that appears when a client tries to predict it's actions. That is `random`, or in particular random number generation on client not being in sync with the server. In case of client prediction that can result in clientside rocket spawning at a different angle than a serverside one, which can lead to a very non-smooth gameplay.

Luckily, there is a solution to that too. Q-Zandronum 1.3 introduces `random synchronization per actor`, or `actor random` in short, or `arandom` in very short. So the `random()`, `random2()` and `frandom()` Decorate functions now have synchronized counterparts called `arandom()`, `arandom2()` and `afrandom()` respectively.

From the modders perspective, everything is quite simple. Just replace the `random()` functions with `arandom()` where it makes sense, like this:
`A_FireCustomMissile("ExampleProjectile", arandom(-2, 2), true, 0, 0, 0, arandom(-2, 2))`.

## UnlaggedActor
The server unlagged feature is only applied to players. That is intentional for performance reasons, because doom maps can have thousands of monsters and hundreds of active projectiles. Q-Zandronum 1.3 introduces an `UnlaggedActor` for cases when you want non-player actors to be unlagged too. To use it, you need to make your actors inherit from `UnlaggedActor` like below:
```
ACTOR ExampleActor : UnlaggedActor
{
	...
}
```

With this the actor will be processed during server unlagged just like the players are. This feature is useful, for example, to make shootable projectiles that players can shoot no matter how bad their ping is.

Also, if an unlagged actor dies during unlagged calculations, it's position will not be restored to current position, so that it's death state is processed where it died. There is an additional related actor flag called `+NOUNLAGRESTOREONWOUND`. With this flag, the actor will not be restored to it's current position if it entered the `Wound` state.

## Client predictable Action Assigned ACS scripts
Please go to [Action assigned ACS scripts](https://github.com/IgeNiaI/Q-Zandronum/wiki/Action-assigned-ACS-scripts-(1.3)) page for details about what it is.

## Client predictable map ACS scripts
Some maps have ACS scripts that affect the player, like custom ACS jumppads or teleports. These scripts are not executed on client by default and because of that are affected by network latency. Q-Zandronum has a solution to that. If you call the function via `ACS_ExecuteWithResult`, it will execute on both server and client and even during client prediction. Starting with Q-Zandronum 1.3 that behaviour is disabled by default and has to be enabled via `compat_allowmoreclientsidefunctions` flag.

Just like the action assignable ACS script, the map ACS scripts should not use the `delay()` function, because it will move the function out of client prediction.

## New flags and function parameters
| Function | Function parameters | Description |
|---|---|---|
| `A_GiveInventory` and `A_GiveToTarget` | `(string type [, int amount [, pointer giveto [, int flags]]])` | Extra `int flags` parameter was added. |
| `A_PlaySound` | `[(sound whattoplay [, int slot [, double volume [, bool looping [, double attenuation [, bool local [, double pitch [, int ptr_activator]]]]]]])]` | Extra `int ptr_activator` parameter was added. It is used to specify which player is responsible for making this sound, so that the client will do prediction properly. |
| `A_StopSound` | `[(int slot) [, int ptr_activator]] ` | Extra `int ptr_activator` parameter was added. It is used to specify which player is responsible for stopping a sound, so that the client will do prediction properly. |

| New flag name | Function | Effect |
|---|---|---|
| `FPF_NOUNLAGGED`<br>`SXF_NOUNLAGGED`<br>`CMF_NOUNLAGGED` | `A_FireCustomMissile`<br>`A_SpawnItemEx`<br>`A_CustomMissile` | The server will not run unlagged calculations for the spawned actor, so the actor will spawn with no latency compensation. |
| `FPF_SKIPOWNER`<br>`SXF_SKIPOWNER`<br>`CMF_SKIPOWNER` | `A_FireCustomMissile`<br>`A_SpawnItemEx`<br>`A_CustomMissile` | The server will not send data about the spawned actor to the shooter's client, so the client will still have it's `clientside` actor. Keep in mind that in this case the `clientside` actor will not be synched with the server. |
| `RGF_DONTUPDATECLIENT`<br>`GIF_DONTUPDATECLIENT`<br>`TIF_DONTUPDATECLIENT` | <img width=1000/>`A_RadiusGive`<br>`A_GiveInventory` and `A_GiveToTarget`<br>`A_TakeInventory` and `A_TakeFromTarget`<br><img width=1000/> | The server will not send data about the spawned actor to the shooter's client, so the client will still have it's `clientside` actor. Keep in mind that in this case the `clientside` actor will not be synched with the server. |
| `FPF_FORCESERVERSIDE`<br>`SXF_FORCESERVERSIDE`<br>`CMF_FORCESERVERSIDE` | `A_FireCustomMissile`<br>`A_SpawnItemEx`<br>`A_CustomMissile` | The actor will only spawn on the server and then replicate to clients. The shooter client will not try to predict spawn this actor at all. |
| `RGF_FORCESERVERSIDE`<br>`GIF_FORCESERVERSIDE`<br>`TIF_FORCESERVERSIDE` | `A_RadiusGive`<br>`A_GiveInventory` and `A_GiveToTarget`<br>`A_TakeInventory` and `A_TakeFromTarget` | The item will only be spawned and put in the inventory on server and then replicated to client. The client will not try to predict spawn this item at all. |

| Actor flag | Description |
|---|---|
| `+NOUNLAGRESTOREONWOUND` | Please refer to [UnlaggedActor](https://github.com/IgeNiaI/Q-Zandronum/wiki/How-to-make-your-mod-feel-lagless-in-multiplayer#unlaggedactor) for details |

## Doom, Heretic, Hexen and Strife weapons are now unlagged!
It's as simple as the title says! Just set the `compat_allowmoreclientsidefunctions` to `true` and play!

## List of functions that are can now execute on clients
Please note that the below functions only execute on clients when the `compat_allowmoreclientsidefunctions` cvar is `ON`

`A_Jump`, `A_JumpIf`, `A_JumpIfTargetLOS`, `A_JumpIfHealthLower`, `A_JumpIfCloser`, `A_JumpIfInventory`, `A_JumpIfInTargetInventory`, `A_GiveInventory`, `A_GiveToTarget`, `A_TakeInventory`, `A_TakeFromTarget`, `A_DropInventory`, `A_RadiusGive`, `A_ChangeFlag`, `A_FireCustomMissile`, `A_CustomMissile`, `A_CustomMeleeAttack`, `A_CustomComboAttack`, `A_CustomRailgun`, `A_MonsterRail`, `A_RailAttack`, `A_CustomPunch`, `A_BulletAttack`, `A_CustomBulletAttack`, `A_MeleeAttack`, `A_MissileAttack`, `A_ComboAttack`, `A_BasicAttack`, `A_ThrowGrenade`, `A_Explode`, `A_RadiusThrust`, `A_Detonate`, `A_SpawnItem`, `A_SpawnItemEx`, `A_Teleport`, `A_ChangeVelocity`, `A_ScaleVelocity`, `A_SetScale`, `A_Countdown`, `A_PlaySound`, `A_PlaySoundEx`, `A_StopSound`, `A_StopSoundEx`, `A_FadeIn`, `A_FadeOut`, `A_FadeTo`, `A_SetBlend`, `A_Recoil`, `A_Unblock`, `ACS_NamedExecute`, `ACS_NamedLockedExecute`, `ACS_NamedLockedExecuteDoor`, `ACS_NamedExecuteWithResult`, `ACS_NamedExecuteAlways`, `A_Chase`, `A_FastChase`, `A_VileChase`, `A_ExtChase`, `A_FaceTarget`, `A_FaceMaster`, `A_FaceTracer`, `A_RaiseMaster`, `A_RaiseChildren`, `A_RaiseSiblings`, `A_Raise`, `A_Respawn`, `A_Wander`, `A_MonsterRefire`, `A_GetHurt`, `A_BossDeath`, `A_Warp`, `A_Tracer`, `A_Fire`, `A_Die`

## ACS Functions changes
When the `compat_allowmoreclientsidefunctions` cvar is ON, the ACS functions listed below are no longer automatically replicated from server to client. To fix this in your mod, you need to call it inside a `clientside` function as well as on the server.

`FadeTo`, `FadeRange`