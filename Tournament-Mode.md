The console command `ars_tournament_start` will put the server into Tournament Mode. Activating Tournament Mode will put players into a SOAPDM-like deathmatch mode from which they can choose their classes, set their team names, ban classes, and ready up to begin the tournament.

To set **Arena: Respawn** back to public play mode, use the command `ars_tournament_stop`. To reset a tournament, use `ars_tournament_start` again. **Do not** use `mp_tournament_restart`; this will fail to put the server back into Pre-Tournament mode.

## Tournament commands
* `!ready` - Sets the team state to Ready.
* `!unready` - Sets the team state to Not Ready.
* `!class <class>` - Switches the player to the given class. Arena mode blocks class changes, so it is difficult to change class in the pre-round deathmatch mode.
* `!banclass <class>` - Bans the given class from play for the duration of the map. This is a requirement for **Arena: Respawn** tournaments.
* `!teamname <name>` - Sets the team's name to `<name>`. Team names can be up to 15 characters long.

## Tournament configuration
* [`cfg/sourcemod/respawn.pretournament.cfg`](cfg/sourcemod/respawn.pretournament.cfg)- Deathmatch mode settings. Deathmatch should have no map end conditions.
* [`cfg/sourcemod/respawn.tournament.cfg`](cfg/sourcemod/respawn.tournament.cfg) - Tournament settings. Set win conditions in this configuration file only.
* [`cfg/sourcemod/respawn.public.cfg`](cfg/sourcemod/respawn.public.cfg) - Public server settings. Executed upon exiting tournament mode with `ars_tournament_stop`.

## Known bugs
Tournament Mode is essentially one giant hack to restore tournament-like functionality into Arena mode. If and when TF2 officially supports tournament setup time in Arena mode, **Arena: Respawn** will happily switch over to the in-game tournament logic.

Tournament Mode functions well overall, but occasionally a round win will trigger during pre-round Deathmatch time. These win screens are harmless and the humiliation period is cut short to get both teams back into Deathmatch mode as quickly as possible. (Note: It is possible to overcome this limitation with SourceMod extensions, but this would add another dependency to solve what is effectively a cosmetic issue.)