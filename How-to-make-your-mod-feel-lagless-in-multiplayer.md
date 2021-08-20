## Introduction
As we all know, playing with or against other players is fun. But multiplayer also brings network related issues that you won't face when playing alone. Those issues are network latency (e.g. a time it takes for signal to go from server/client to client/server and back. This is also known as ping) and packet loss (e.g. when a command sent from server/client to client/server is lost). Luckily, there are ways to partially negate this issues and make multiplayer gameplay smoother.

## Client Prediction
First thing that should be solved when making a multiplayer game, is delayed movement. Imagine that you pressed a button to move forward. Your client will then send a command to the server, the server will calculate your movement, then send back a response, and only then your character will start moving on your screen. And the higher your ping is, the more delayed your movement will be.

Luckily, there is a solution to that called `Client Prediction`. Now imagine the same scenario as above. When you press a button, your client will send a command to the server, but it will also start moving your character immediately so that it doesn't feel delayed. It will also remember your input, the character state (whether it crouched or jumped or did something else) for each tick that the game run until it received a response from the server. It other words, it will try to predict your position, but will also remember your input to adjust your position if the prediction doesn't match what the server told.

## Server Unlagged


## Q-Zandronum 1.3 changes


## What to consider when making a mod


## Client predictable Action Assigned ACS scripts


## Client predictable map ACS scripts


## New flags and function parameters


## UnlaggedActor


## Synchronizing random


## Doom, Heretic, Hexen and Strife weapons are now unlagged!


## List of functions that are can now execute on clients