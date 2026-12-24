# Climbey mods

Mods for the VR game [Climbey](https://store.steampowered.com/app/520010), and a small Windows program that installs them and keeps them up to date.

## Install

1. Close Climbey.
2. Download [ClimbeyModUpdater.exe](https://github.com/AIexadia/climbey-mods/releases/latest/download/ClimbeyModUpdater.exe) and open it.
3. Untick any mod you don't want, then press **Install**.

That is all. After this, the mods update by themselves each time you start Climbey from Steam. You can delete the downloaded file.

Windows may say "Windows protected your PC", because the program is not signed with a paid certificate. If you got the link from someone you trust and want to continue, press **More info**, then **Run anyway**.

## The mods

| Mod | Where to turn it on | What it does |
| --- | --- | --- |
| Grab Throw | Menu > Input | Grab and throw other players who also have it on |
| Smooth Turning | Menu > Comfort | Turn smoothly instead of in 45 degree steps |
| Snowball Launcher | Menu > Tools | Reach behind your head and pull the trigger to take it out |
| Web Slinging | Menu > Tools | Shoot webs with the triggers and swing |

Every mod is off until you turn it on in the menu. Each one has a README file in the Climbey folder with the controls.

## Good to know

- Your mod settings in `BepInEx\config` are never changed by updates.
- To add or remove a mod later, close Climbey and open the updater again. A copy is in the Climbey folder, under `BepInEx\ClimbeyModUpdater`.
- Without internet, Climbey starts with the mods you have.
- The updater only downloads from this repository, and checks every file before it changes anything.
- To remove everything, delete the `BepInEx` folder, `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version` and the `...-README.txt` files from the Climbey folder. Climbey's own files are not changed.

The mods load through [BepInEx](https://github.com/BepInEx/BepInEx) 5.4.23.5 (LGPL-2.1), which is included. This is a fan project and not connected to the makers of Climbey.
