# Climbey mods

Mods for the VR game [Climbey](https://store.steampowered.com/app/520010), which keep themselves up to date.

## Install

1. Close Climbey. In Steam, right-click Climbey, then **Manage**, then **Browse local files**. A folder with `Climbey.exe` opens.
2. Download [ClimbeyMods.zip](https://github.com/AIexadia/climbey-mods/raw/main/release/ClimbeyMods.zip), open it, and drag everything in it into that folder.
3. Start Climbey. The first start takes longer, because the mods are downloaded. A window on your desktop shows how far it is.

That is all. There is no program to run, and the mods update by themselves each time you start Climbey. The game tells you if that did not work.

If you installed the mods before with `ClimbeyModUpdater.exe`, you normally don't have to do anything: the old program goes away by itself. If your mods have stopped updating, do the steps above once.

### If it doesn't work

- **Nothing changed in the game:** `winhttp.dll` and the `BepInEx` folder must be right next to `Climbey.exe`, not in a folder of their own.
- **Your antivirus removed a file:** please don't switch it off. Send whoever gave you this link a picture of what it says. If it was only the updater, the mods still work. You can also install them without it: use [ClimbeyMods-without-updater.zip](https://github.com/AIexadia/climbey-mods/raw/main/release/ClimbeyMods-without-updater.zip) in the same way. It has everything except Block Looks and Characters, which are too big for it, and you update by unpacking a newer one.
- **"Smart App Control has blocked part of this app":** that part of Windows 11 can block all files without a paid certificate, so the mods don't work on that PC as it is set up.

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
| New Blocks | Always on | Twenty-two new blocks for the level editor, such as bounce pads, fans and snowball targets. Everyone who plays such a level needs it |
| Block Looks | On from the start | New textures and skies in three looks. Only you see it |
| Game Feel | On from the start | Wind and speed lines when you are fast, touches you can feel, and soft thuds and dust when you land |
| No Flicker | Always on | Stops the flickering where blocks of different kinds overlap |
| Force Shield | Mods page | Stops shots that stun and other players' snowballs, and sends them back. Press the walk and menu button of one hand together |
| Host Settings | Off until the host turns it on under Mods, Systems | Online: everyone in the lobby plays with the host's mod settings. Everyone needs it |
| Pitch Black | Off until the host turns it on under Mods, Systems | The whole level goes pitch black, and players find their way with headlamps. Works alone too. Everyone needs it |
| Water | Always on | Real water to swim in, in levels that have it. Open hands push the water, closed hands slip through |
| Characters | On from the start | Characters with speech boxes in levels, in place of signs. You can also throw them |
| Desktop Mode | Asks you when no headset is connected | Play with keyboard and mouse, also online with friends in VR. On a PC with a headset, write `-desktop` in Steam under Climbey > Properties > Launch options, and it starts that way every time. Without that, it does nothing when a headset is connected |
| Firm Grip | On from the start | Hands no longer let go while you are still holding on |
| Performance | On from the start | Smoother frames and faster level loading, with the same picture |
| Stream Camera | On from the start | Climbey's own camera for the desktop window now follows you like in a third-person game |
| Low Delay | **On from the start** | Less delay online, on a server in the USA (see below) |

The pages are on the tablet, which opens like Climbey's own menu. What is "on from the start" can be switched off on the Mods page. Each mod has a README file in the Climbey folder with the controls and settings.

### Low Delay: everyone you play with needs it

Climbey normally uses a server in Europe. Low Delay uses one in the USA, and players on different servers can't see or join each other's lobbies. To play with someone who doesn't have it, switch Low Delay off on the Mods page, or set its Server to Europe, and restart Climbey.

## Good to know

- New mods are added by themselves too. To remove a mod, write `no` behind it in `BepInEx\ClimbeyModUpdater\choose-mods.txt` and start Climbey.
- On slow internet, Climbey waits until the mods are there. The window on your desktop has a button to start without waiting.
- Your mod settings in `BepInEx\config` are never changed by updates.
- Without internet, Climbey starts with the mods you have.
- The updater only downloads from this repository, and checks every file before it changes anything.
- To remove everything, delete the `BepInEx` folder, the `DesktopMode` folder if there is one, `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version` and the `...-README.txt` files from the Climbey folder. Climbey's own files are not changed.

The mods load through [BepInEx](https://github.com/BepInEx/BepInEx) 5.4.23.5 (LGPL-2.1), which is included. This is a fan project and not connected to the makers of Climbey.
