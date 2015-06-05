**Arena: Respawn** comes with a bunch of configuration variables that you can set in your server's `server.cfg`. They're automatically set to sensible defaults, so you don't have to set these unless you want something other than the gamemode's default behavior.

## General ConVars

### `ars_loaded`
A simple variable that returns `1` if the plugin has been loaded, regardless of whether or not it is active. Meant for server scripting.

### `ars_enable`
**Default value:** `1`

Turns **Arena: Respawn** on or off. It's recommended to unload the plugin manually instead of using this variable.

## Gameplay ConVars

These ConVars change how A:R plays in various ways. The default values are automatically implemented without any need to add them to a configuration file.

You can enable different behaviors for public and tournament modes by setting these to different values in `respawn.public.cfg` and `respawn.tournament.cfg` in the `cfg/sourcemod/` folder.

### `ars_cap_time`
**Default value:** `1.0`  
**Recommended tournament value:** `1.25`

Approximate amount of time (in seconds) that it takes for a point to be captured. This value is multiplied by the number of control points present on a map squared.

### `ars_doublecap_time`
**Default value (Public):** `51`  
**Default value (Tournament):** `31`
 
Controls the amount of time between a point being captured and the point becoming available to double cap (for an instant win). 

### `ars_invuln_time`
**Default value:** `3.0`  
**Recommended tournament value:** `1.0`

How long to flash Uber on a newly respawned player.

### `ars_first_blood_threshold`
**Default value:** `14`  
**Recommended tournament value:** `-1`

Number of active players required to enable First Blood (5 second critboost on the first kill in the round). Set to `0` to always enable First Blood or `-1` to always disable it.

### `ars_lms_critboost`
**Default value:** `8.0`  
**Recommended tournament value:** `-1`

For the Last Man Standing, a death on the opposing team will result in a critboost for this many seconds. Set to 8 seconds by default to match a Kritz charge. A value of `-1` will disable this feature.

### `ars_lms_minicrits`  
**Default value:** `0`  
**Recommended tournament value:** `0`

If set to `1`, replaces the Last Man Standing critboost with a minicrit boost. Has no effect if `ars_lms_critboost` is set to `-1`

## Tournament Mode ConVars

These only have an effect when in [[Tournament Mode]].

### `ars_tournament_blindbans`
**Default value:** `0`

This feature is experimental. Set to `1` to enable. Bans now display as "HIDDEN" when made, and neither team can ready until both teams have set a ban. Duplicate bans are allowed, leaving 8 out of the 9 classes available for play in that match.

### `ars_tournament_medicbans`
**Default value:** `1`

This feature is experimental. Set to `0` to disallow medic from being banned by teams.

### `ars_tournament_banlocks`
**Default value:** `0`

This feature is experimental. Set to `1` to automatically lock in a team's ban once entered. Admins can clear a team's ban with the `ars_bluban_clear` and `ars_redban_clear` commands, and set a team's ban with `ars_bluban_set [class]` and `ars_redban_set [class]`. (For additional utility, you can use either `blu` or `blue` in those commands.)

### `ars_tournament_adminstart`
**Default value:** `0`

This feature is experimental. Set to `1` if an admin is required to start the tournament round. The plugin will simply wait once both teams are ready, remaining in pre-tournament mode until an admin executes the `ars_tournament_begin` command.

The `ars_tournament_begin` command will fail if either team has not set a ban. Admins can use the ban set commands (detailed in the section on ban locks) to force a ban on teams that have not chosen a class to ban.

The command will also fail if any player on either team is playing a banned or duplicate class. At this time there is no way (through this plugin) to force players to change class, although other plugins may provide that functionality. A planned future feature is to optionally enable forcing such players onto non-prohibited classes automatically.

