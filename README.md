# Climbey mods

Mods for the VR game [Climbey](https://store.steampowered.com/app/520010), and a small Windows program that installs them and keeps them up to date.

## Install

1. Close Climbey.
2. Download [ClimbeyModUpdater.exe](https://github.com/AIexadia/climbey-mods/raw/main/release/ClimbeyModUpdater.exe) and open it.
3. Untick any mod you don't want, then press **Install**.

That is all. After this, the mods update by themselves each time you start Climbey from Steam. You can delete the downloaded file.

Windows may say "Windows protected your PC", because the program is not signed with a paid certificate. If you got the link from someone you trust and want to continue, press **More info**, then **Run anyway**.

## The mods

| Mod | Where to turn it on | What it does |
| --- | --- | --- |
| Grab Throw | Mods page | Online: grab and throw other players who also have it on |
| Smooth Turning | Comfort page | Turn smoothly instead of in 45 degree steps |
| Snowball Launcher | Mods page | A launcher you take from behind your head with the walk button. Works alone, and in online rooms that allow snowballs |
| Web Slinging | Mods page | Shoot webs and swing, also from other players |
| Portal Gun | Mods page | Place two portals and go through them, also through your friends' portals. Behind your head too, with the walk button |
| Stamina Mode | Mods page | Holding on costs stamina, webs have charges, and you can place pitons to rest or as checkpoints |
| Tablet Menu | Always on | Replaces Climbey's own menu with a tablet, and the level select with a big Levels board. Everyone can vote on the next level |
| Wrist Menu | Always on | Look at the back of your wrist to switch tools on and off |
| Mic Memory | Always on | Your microphone stays muted in the next lobby if you had muted it |
| Rising Lava | Play page | An endless tower with lava coming up from below, alone or online. Everyone in the lobby needs it |
| Web Tag | On from the start. Start a round under Mods, Systems | Online: play tag with webs, portals and snowballs |
| Rope | Mods page | Online: tie yourself to another player, so one can hang on and swing or pull up the other. Both need it on |
| Ghost Races | On from the start | Race a see-through replay of your best run or a friend's, with split times at each checkpoint |
| Friend Finder | On from the start | Online: see where your friends are through walls, and how far ahead or behind |
| Keep Checkpoints | Always on | Online: after losing the connection, join the same lobby again and go on from your last checkpoint |
| New Blocks | Always on | Nine new blocks for the level editor, such as bounce pads, fans and snowball targets. Everyone who plays such a level needs it |
| Block Looks | On from the start | New textures and skies in three looks. Only you see it |
| Game Feel | On from the start | Wind and speed lines when you are fast, touches you can feel, and soft thuds and dust when you land |
| No Flicker | Always on | Stops the flickering where blocks of different kinds overlap |
| Low Delay | **On from the start** | Less delay online, on a server in the USA (see below) |

The pages are on the tablet, which opens like Climbey's own menu. What is "on from the start" can be switched off on the Mods page. Each mod has a README file in the Climbey folder with the controls and settings.

### Low Delay: everyone you play with needs it

Climbey normally uses a server in Europe. Low Delay uses one in the USA, and players on different servers can't see or join each other's lobbies. To play with someone who doesn't have it, switch Low Delay off on the Mods page, or set its Server to Europe, and restart Climbey.

## Good to know

- **Mods not updating?** At game start the updater has 25 seconds. If your internet is too slow for that, Climbey starts with the mods you had. Close Climbey, open `BepInEx\ClimbeyModUpdater\ClimbeyModUpdater.exe` in the Climbey folder and press **Install** there once. It has 5 minutes that way. The big one is Block Looks, about 22 MB.
- New mods are added by themselves too. Open the updater to untick the ones you don't want.
- Your mod settings in `BepInEx\config` are never changed by updates.
- To add or remove a mod later, close Climbey and open the updater again. A copy is in the Climbey folder, under `BepInEx\ClimbeyModUpdater`.
- Without internet, Climbey starts with the mods you have.
- The updater only downloads from this repository, and checks every file before it changes anything.
- To remove everything, delete the `BepInEx` folder, `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version` and the `...-README.txt` files from the Climbey folder. Climbey's own files are not changed.

The mods load through [BepInEx](https://github.com/BepInEx/BepInEx) 5.4.23.5 (LGPL-2.1), which is included. This is a fan project and not connected to the makers of Climbey.
