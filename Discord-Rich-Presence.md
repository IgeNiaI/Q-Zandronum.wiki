# Introduction
Q-Zandronum 1.4.12 adds support for displaying the game status in Discord. It displays the name of the game, an icon, the gamemode and the map name. It multiplayer, it can also display the current and max players count.

![image](https://github.com/IgeNiaI/Q-Zandronum/assets/9607628/0a46f1b0-03d1-43ad-baaf-aa67cb0cf206)

Mods can override the default "Q-Zandronum" game name and icon with their own, and also add images displaying the currently played map.

![image](https://github.com/IgeNiaI/Q-Zandronum/assets/9607628/3c83360a-af75-42a1-88be-4fa30e35a1da)

# How to display your mod name instead of "Q-Zandronum"
1) Open the Discord Developer Portal website at https://discord.com/developers/applications
2) Click the `New Application` button, fill in the app name and icon.
3) Open the OAuth2 tab, add a Redirect and place `http://127.0.0.1` in there. This is needed for some Discord magic behind the scenes.
4) Go to Rich Presence tab, add your mod logo as `COVER IMAGE`.
5) Also add the mod logo to `Rich Presence Assets`. Make sure to call it `game-image`, because that's the image Q-Zandronum asks Discord to display.
6) Go to OAuth2 tab and copy the `CLIENT ID` number.
7) In your doom mod, add the `DiscordAppId = ""` line to GAMEINFO lump. Put the CLIENT ID from above step between the double quotes.
8) You are good to go. Launch the mod and it should appear in your Discord status. Make sure you enabled displaying current activity in Discord "Activity Privacy" settings. Note that it can take a while for Discord to cache the new images, so your status might appear without an image for some time.

# How to display current map instead of default logo
![image](https://github.com/IgeNiaI/Q-Zandronum/assets/9607628/8d0cad3b-7794-4c52-a114-81ee9cc966ff)

1) Upload your map images to `Rich Presence Assets`.
2) Make sure to name the images exactly the same as they are called in your mod. For example, the image for `MAP01` should be called `map01`. Don't worry about it being lowercase on Discord, Q-Zandronum handles that for you.
3) You are good to go. Note that it can take a while for Discord to cache the new images, so your status might appear without an image for some time.