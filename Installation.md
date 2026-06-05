[If you do not have Quintessential installed, please carry out those steps first.](https://github.com/QuintessentialOM/Quintessential/wiki/How-to-mod-the-game)

Then you can download [the original versions of Quintessential, should you need them](https://github.com/QuintessentialOM/Quintessential/releases)  
or [the latest release version of Quintessential](https://github.com/ErikHaag/Quintessential/releases)

# Windows

Open up file explorer, then navigate to the Opus Magnum Directory, Replace the existing Quintessential.dll with the new one you installed.

![](https://i.imgur.com/BDmr7eT.png)

While this is open, copy the address of this folder into your clipboard

![](https://i.imgur.com/xk0Tnry.png)

Next open your terminal, this is usually Powershell (PS), but if Command Prompt (CP) pops up that's also fine.

![](https://i.imgur.com/IrkOt9W.png)

In the terminal, navigate to the folder using the `cd` command (Change Directory)

- PS: `cd "<CTRL+V>"`
- CP: `cd <CTRL+V>`

After you hit enter, you should see the text before the `>` character change, next run the following:

- PS `.\OpusMutatum.exe merge`
- CP `OpusMutatum.exe merge`

A bunch of text will fly past your screen over the course of a few seconds, if you see the line `done.` hit enter, and close your terminal.
Open up ModdedLightning.exe that got generated, and enjoy the new features.

# Linux

After you download quintessential.dll, overwrite your new quintessential with the one in the Opus Magnum directory  
next open your terminal and navigate to the Opus Magnum directory

Bash: `mono OpusMutatum.exe merge`

A bunch of text will fly past your screen over the course of a few seconds, if you see the line `done.` hit enter, and close your terminal.
Open up ModdedLightning.bin.[processor architecture] that got generated, and enjoy the new features.