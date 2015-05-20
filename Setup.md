## Prerequisites
1. A dedicated server running Team Fortress 2. ([Installation guide](https://wiki.teamfortress.com/wiki/Dedicated_server_configuration))
2. MetaMod/SourceMod. ([Installation guide](https://wiki.alliedmods.net/Installing_SourceMod_(simple)))

Currently, specific versions of MetaMod and SourceMod are required to run the A:R Plugin properly:

* A [snapshot build](http://metamodsource.net/snapshots) of MetaMod 1.10.5 (the latest available is usually a good bet, 1.10.5-git926 is the version running on the official servers)
* A [snapshot build](http://www.sourcemod.net/smdrop/1.6/) of SourceMod 1.6.4 (official servers are running 1.6.4-git4624-linux)

It is possible (and indeed probable) that the A:R Plugin will work on newer versions of SourceMod, but the above versions are the ones known to work. If you require more recent versions for other plugins, be aware that A:R may not function properly.

Once SourceMod is installed, you're good to go. **SourceMod is the only MetaMod requirement to run Arena: Respawn.**

## Installation

This plugin will function on all official Arena maps and most community-made Arena maps. It contains the vanilla gamemode itself and nothing extra, although you can add some extra stuff if you want later. **[Download the plugin here](https://github.com/Xerol/arena-respawn/blob/master/addons/sourcemod/plugins/arena_respawn.smx?raw=1)** (wgettable link) and drop it in your `addons/sourcemod/plugins` folder.

That's it! **Arena: Respawn** will automatically replace Arena mode. If you're interested in extra configuration or other cool stuff, read on.

Now that you have the plugin installed, make sure to try it out to ensure it installed correctly. You will need at least 2 players on the server to test this out (4 or more is recommended), and should be on an arena_ map (a stock valve arena map, like offblast or ravine, is recommended). There should be some custom HUD elements showing "RED Health" and "BLU Health" somewhere on the bottom left of the screen. And if you have at least two players per team, capturing the point should respawn any dead players on that team.

## Stripper:Source - Expanding A:R into more maps

### Custom map fixes

Not all Arena maps are entirely plug-and-play. Some custom maps have made design decisions based on the rules of standard Arena that just don't work in **Arena: Respawn**, such as the train arriving late in Ferrous, the spawn doors shutting in Hardhat, or the point exploding and killing everyone in Blackwood Valley.

Fortunately, the excellent [Stripper: Source](http://www.bailopan.net/stripper/) tool allows you to apply on-the-fly custom map fixes as the map loads. Install Stripper: Source and copy the [appropriate files](https://github.com/Xerol/arena-respawn/blob/master/addons/stripper/maps) into your `addons/stripper/maps` directory.

The custom fixes provided here will fix map design issues like those described above as well as making certain maps more playable. Most stock arena maps include little to no health, and although the A:R plugin can automatically upgrade a few health packs, it cannot automatically place new ones. These custom configs add a few extra pickups to certain maps (like freight) which should make them a bit more playable in both a public and competitive setting.

**Note:** You will need to download a [recent snapshot](http://www.bailopan.net/stripper/snapshots/1.2/) that works with recent versions of SourceMod. The official servers run version 1.2.2-git105.

**Note:** Special, per-map cases have been deliberately **not** written into the plugin (and will not accept merge requests that do so) for the following reasons:
- While all per-map problems can be eventually be solved by SourceMod, this often involves tearing out elements of the map to do so. The Stripper: Source configuration files leave the map alone and modify its *functionality* instead of playing butcher to the hard work of a mapper.
- Stripper syntax is closely related to entity keyvalue data, which most mappers are familiar with. This allows a mapper to write their own **Arena: Respawn** modifications without having to learn an extra tool in the process.
- Large amounts of special case code are not just bad practice, but downright nightmarish to maintain.

### Using King of the Hill maps as Arena maps

**Arena: Respawn** is also designed to function on King of the Hill maps, but additional Stripper configuration is required to do so.

If you would like to run a King of the Hill map, copy or symlink [koth.cfg](https://github.com/Xerol/arena-respawn/blob/master/addons/stripper/maps/koth.cfg) to a filename corresponding with the map you wish to use. For example, on a \*nix system, `ln -s koth.cfg koth_king.cfg` would create a symlink at `koth_king.cfg`, loading the special KOTH Stripper rules the next time `koth_king` is played. You will need to do this for each KOTH map you wish to play.

**Note:** If you wish to create a custom config for a KOTH map (such as adding or changing pickups), there should only be one .cfg file for the map, and it should include everything in [koth.cfg](https://github.com/Xerol/arena-respawn/blob/master/addons/stripper/maps/koth.cfg) as well as the custom changes you are adding. This is required for the A:R plugin to function on KOTH maps, as it replaces the KOTH game logic with Arena game logic.

Aside from this slightly manual configuration, everything else about the KOTH conversion is handled inside the plugin, including a full conversion of each spawn area to an Arena-style spawn.

### Creating New Stripper Configs

Familiarity with source engine entities is highly recommended before starting to create new stripper configs. The [Stripper: Source](http://www.bailopan.net/stripper/) page has basic information on how to create stripper configs.

The best advice I can give at this time, besides being familiar with entities, is to run the map (normally) and then run the stripper_dump console command (through rcon if necessary). This will place a dump of all entities on the map in `/addons/stripper/dumps` which you can then open in a text editor to find entities to replace or to find a location to place new entities. Note that the stripper configuration is only run when the map is loaded on the server, so trial-and-error entity placement can take a long time, since it requires the server to reload the level for each change.

## Other Supported Types

### 5CP Maps
There is some sort of support for 5CP maps in the plugin, but is not currently enabled. 5CP maps will play as normal even with the plugin installed; no special configuration is required to turn A:R "off" for 5CP maps.

### Payload and Attack/Defend Maps
These are completely unsupported by the A:R plugin, and will function as normal.

### CTF Maps (aka "The Heist")
The plugin also contains support for CTF maps in a special mode known as "The Heist". In this mode, a single flag (placed via Stripper) can be picked up by either team after a short setup time. Picking up the flag will respawn any dead players on the team that captured the flag, and the flag carrier will automatically drop the flag after 10 seconds. Once dropped, only the other team can pick up the flag for the next 45 seconds (and if the other team picks it up, *they* respawn.) Defending the flag for 45 seconds respawns **both** teams and resets the flag to the original position, and scores a point for the defending team. Victory in this mode is obtained by either killing all players on the opposing team or scoring 3 points (or whatever the ctf win value is set to).

### Domination Maps
The A:R Plugin contains rudimentary support for play on Domination-style maps. These *should* "just work" with the A:R Plugin, but I have not done much testing with them since taking over development. When in this mode, the point to capture will be selected at random from all available points, and the point will move to another random point after it is captured. Standing on a captured point in this mode does not mark players for death.

## Next Steps

Now that you're up and running, it's time to [[add some maps|Maps]] and [[configure A:R to your every whim|Configuration]]. And let us know that you're out there by joining and posting to the [A:R Server Admins Mailing List](https://groups.google.com/d/forum/arena-respawn-servers)!