## Action assigned ACS scripts

In Q-Zandronum it is possible to execute ACS scripts by pressing general action buttons like `Move forward`, `Jump` or `Fire`. These scripts will be executed every tic as long as the action button is pressed.

To do so you first need to create a script. We will be creating kind of a jetpack that thrusts the player upward if he holds the jump key:
```
Script "Example_Jetpack" (int predicting, int value1, int value2, int value3)
{
    ThrustThingZ(0, 10, 0, 1);
}
```

Then, we need to assign that script to the `jump` action:

In Decorate:
```
Player.ActionScript "jump" "Example_Jetpack"
```

Or in ACS:
```
// SetActionScript(int tid, str action_name, scr script_name)
SetActionScript(0, "jump", "Example_Jetpack");
```

And that's it!

All possible actions are below:

```
"attack"
"use"
"jump"
"crouch"
"turn180"
"altattack"
"reload"
"zoom"
"speed"
"strafe"
"moveright"
"moveleft"
"back"
"forward"
"right"
"left"
"lookup"
"lookdown"
"moveup"
"movedown"
"showscoresЭ
"user1"
"user2"
"user3"
"user4"
```

* **NOTE:** In Q-Zandronum using "speed" is always considered pressed when the player is walking and unpressed when the player is running, no matter whether he has cl_run ON or OFF and whether he presses the run button or not.

## Client predictable

