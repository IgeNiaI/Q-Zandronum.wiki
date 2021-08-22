## Introduction
As we all know, playing with or against other players is fun. But multiplayer also brings network related issues that you won't face when playing alone. Those issues are network latency (e.g. a time it takes for signal to go from server/client to client/server and back. This is also known as ping) and packet loss (e.g. when a command sent from server/client to client/server is lost). Luckily, there are ways to partially negate this issues and make multiplayer gameplay smoother.

## Client Prediction
First thing that should be solved when making a multiplayer game, is delayed movement. Imagine that you pressed a button to move forward. Your client will then send a command to the server, the server will calculate your movement, then send back a response, and only then your character will start moving on your screen. And the higher your ping is, the more delayed your movement will be.

Luckily, there is a solution to that called `Client Prediction`. Now imagine the same scenario as above. When you press a button, your client will send a command to the server, but it will also start moving your character immediately so that it doesn't feel delayed. It will also remember your input, the character state (whether it crouched or jumped or did something else) for each tick that the game run until it received a response from the server. It other words, it will try to predict your position, but will also remember your input to adjust your position if the prediction doesn't match what the server told.

Zandronum (and Q-Zandronum) already does client prediction, so nothing to worry about. However, if you want to implement custom movement features for your mod, you'll need to make it client predictable so that it feels lagless. But more on that later.

## Server Unlagged
Second thing is shooting with network latency. Imagine that you are about to shoot a moving target. You aim perfectly and shoot. But by the time your shooting command will reach the server, your target will already move from there. In fact, he is already not there, because information about his movement came to you with a delay. So you are shooting into the air.

But there is a solution to that as well, it is called "Unlagged". Since all damage calculation is done on server (or else it will be a huge security hole for cheaters to abuse), the server has to compensate for your ping. So it's done in a few simple steps. First the server will remember every player's position for last 70 ticks (2 seconds). Then, when someone shoots, it will look at that player's ping and move everyone except the shooter back to where they were according to the shooter's ping. Then the server will calculate the attack, damage the victims if needed and bring everyone back to their current position.

Zandronum (and Q-Zandronum) already supports this for hitscan attacks. However, unlagged projectiles were only introduced in Q-Zandronum 1.3, but more on that later.

## Q-Zandronum 1.3 changes
Before 1.3, most Decorate functions would not execute on client at all, or will only do some very basic stuff like play a sound and leave. In 1.3 most Decorate functions ([full list is here](https://github.com/IgeNiaI/Q-Zandronum/wiki/How-to-make-your-mod-feel-lagless-in-multiplayer#list-of-functions-that-are-can-now-execute-on-clients)) will execute on client, but with a limitation. The client is only allowed to do that if the functions is called by this client's player pawn, or if the calling actor is marked as clientside (e.g. belongs to that client and does not exit on the server and other clients).

This behaviour is disabled by default and has to be enabled via a `compat_allowmoreclientsidefunctions` cvar

## How Q-Zandronum 1.3 unlags projectiles


## Predictable Decorate functions


## UnlaggedActor


## Client predictable Action Assigned ACS scripts


## Client predictable map ACS scripts


## New flags and function parameters


## Synchronizing random


## Doom, Heretic, Hexen and Strife weapons are now unlagged!


## List of functions that are can now execute on clients