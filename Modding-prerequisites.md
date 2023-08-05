Q-Zandronum comes with many additions to movement mechanics, netcode improvement, Decorate and ACS stuff, be it a backport from Zandronum 3.1 / GZDoom or completely new.

Good news is that Decorate additions are available without any special actions from modders, but that can't be said about ACS. In order to use new ACS properties and functions you need to update the [zdefs.acs](https://github.com/IgeNiaI/Q-Zandronum/blob/master/wikifiles/zdefs.acs) and [zspecial.acs](https://github.com/IgeNiaI/Q-Zandronum/blob/master/wikifiles/zspecial.acs) files. Make sure to put them in your `acc` folder by overriding existing files.

If you are using `bcc`, then you will need the [zcommon.bcs](https://github.com/IgeNiaI/Q-Zandronum/blob/master/wikifiles/zcommon.bcs) file.

If you want to test the netcode improvements or to playtest your mod on high ping, then I recommend using a Windows tool named [Clumsy](https://jagt.github.io/clumsy/)