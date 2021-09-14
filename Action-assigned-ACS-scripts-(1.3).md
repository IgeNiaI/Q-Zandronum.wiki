* Please make sure to read [Modding prerequisites](https://github.com/IgeNiaI/Q-Zandronum/wiki/Modding-prerequisites) page in order to use new ACS properties listed below

## Action assigned ACS scripts

In Q-Zandronum it is possible to execute ACS scripts by pressing general action buttons like `Move forward`, `Jump` or `Fire`. These scripts will be executed every tic as long as the action button is pressed.

To do so you first need to create a script. We will be creating kind of a jetpack that thrusts the player upward if he holds the jump key:
```
Script "Example_Jetpack" (int predicting, int justPressed, int justReleased, int buttons)
{
    // The script also executes when the button was released.
    // For this example, we don't want to do anything when the button is not pressed.
    if (!justReleased)
    {
        // Thrust the player upward
        ThrustThingZ(0, 10, 0, 1);
    }
}
```

Then, we need to assign that script to the `jump` action:

In Decorate:
```
Player.ActionScript "jump" "Example_Jetpack"
```

Or in ACS:
```
// SetActionScript(int tid, int action_button, scr script_name)
SetActionScript(0, BT_JUMP, "Example_Jetpack");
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
"showscores"
"user1"
"user2"
"user3"
"user4"
```

* **NOTE:** In Q-Zandronum `speed` is always considered pressed when the player is walking and unpressed when the player is running, no matter whether he has `cl_run` ON or OFF and whether he presses the run button or not.

* **NOTE:** Make sure to execute the ACS scripts on both server and client side. Also make sure to not mark it as `NET` script, cause that doesn't work well.

## Client predictable

The main reason the above exists is to give modders a way to create **unlagged** custom movement, i.e. movement that doesn't depend on player's ping. You might have noticed the `(int predicting, int value1, int value2, int value3)` parameters in the script example. We'll get to that later, but first we need to explain how does the engine compensate ping for built-in movement.

Zandronum (and Q-Zandronum) has a feature called `client prediction`. When you press the movement button, the client will send that to the server, but it will also immediately move the player on client side without waiting for server response. The engine will also remember player's input and, when the server response arrives, it will take player's movement for each tic that passed since the command was sent and will recalculate that movement to compensate for ping.

Client predictable action assigned ACS scripts bring that to ACS. Now, let's say that we want our jetpack to consume fuel and, if the fuel is out, it will not work.

First, we want to refill our jetpack, for example, by picking up an item, and the jetpack can work for up to 5 seconds, e.g. for 175 tics. And we also want the engine to remember the fuel amount and tell us how much fuel is left during client prediction.

We will need these two functions:

`SetPredictableValue(int tid, int val_index, int value)` - set a value for client prediction

`GetPredictableValue(int tid, int val_index)` - read the client predictable value

So we need to execute this function on item pickup:
```
// This will tell the engine to write 175 into predictable variable 1 for the activator (tid 0)
SetPredictableValue(0, 1, 175);
```

* **NOTE:** Due to ACS limitation you can only have up to three predictable values for all scripts, so the only possible `val_index` are `1`, `2` and `3`

Now we need to update our jetpack script to use our fuel. The engine also tells us whether it is currently predicting or not. When it is predicting we only need to thrust the player, otherwise we need to thrust and lower fuel amount:
```
Script "Example_Jetpack" (int predicting, int justPressed, int justReleased, int buttons)
{
    // Our fuel amount is passed to us as the "value1" variable
    // This value can be different from what GetPredictableValue() gives because of client prediction
    // so make sure to consider it for actual movement calculation
    // and only use GetPredictableValue() when not predicting
    // The script also executes when the button was released.
    // For this example, we don't want to do anything when the button is not pressed.
    if (value1 > 0 && !justReleased)
    {
        // Thrust the player upward
        ThrustThingZ(0, 10, 0, 1);

        // "predicting" variable is 0 when not predicting and 1 when predicting
        if (predicting == 0)
        {
            // Read the amount of fuel we currently have
            int fuel = GetPredictableValue(0, 1);

            // Reduce the fuel amount by 1 and write it back
            SetPredictableValue(0, 1, fuel - 1);
        }
    }
}
```

And now you have a jetpack script that doesn't lag and doesn't cause jitter in multiplayer!

## Limitations

Avoid using the `delay()` function inside the predictable part of the script. The reason is that when you use the `delay()` function, the engine will pause it and put it in queue for future ticks. This will take the script out of client prediction.