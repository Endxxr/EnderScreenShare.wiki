# Commands
ss | screenshare | control | freeze
````
/ss <player> - enderss.ss + enderss.control - Start a control on a player
````
enderss | enderscreenshare | ssplugin | endersettings [all the commands on Spigot have an "s" prefix]
````
/enderss [alerts|help|reload|setspawm|version] - enderss.settings - Some useful commands, I think
````
clean | legit
````
/clean <player> - enderss.clean - Terminate the control on a player
````
Blatant
````
/blatant <player> - enderss.blatant - Directly ban a player for blatant cheating
````
Report
````
/report <player> <reason> - enderss.report - Report a player 
````

# Permissions

On spigot, giving the permission ``enderss.staff`` and ``enderss.admin`` will automatically give all the required permission to perform a screenshare and administrate the server and give them the role of staffer.

On the other platforms, in most cases, you will have to give all the permissions manually.

Remember that all staffers need the permission ``enderss.staff`` !

## Permission inherited from ``enderss.staff``
| Permission                                 |                              Description                               |
|:-------------------------------------------|:----------------------------------------------------------------------:|
| enderss.ss                                 |                      Start a control on a player                       |
| enderss.settings                           |           Access to /enderss command but not its subcommands           |
| enderss.settings.alerts                    |                 Toggle notifications regarding EnderSS                 |
| enderss.settings.help                      |       Access to the help subcommand, show all plugin's commands        |
| enderss.clean                              |                    Terminate a control on a player                     |
| enderss.blatant                            |                       Immediately bans a player                        |
## Permission inherited from ``enderss.admin``
| Permission                |                              Description                               |
|:--------------------------|:----------------------------------------------------------------------:|
| enderss.staff             | Gives automatically all the needed permission to perform a screenshare |
| enderss.control           |                   Permission to start a screenshare [Required]         |
| enderss.settings.reload   |                   Reload the plugin's configuration                    |
| enderss.settings.setspawn |                Set the spawn on the screenshare server                 |
| enderss.settings.version  |                       Show the plugin's version                        |
| enderss.protections       |                 Bypass all the protections of EnderSS                  |
| enderss.bybass            |                        Bypass being controlled                         |
## All Permissions
| Permission                                 |                              Description                               |
|:-------------------------------------------|:----------------------------------------------------------------------:|
| enderss.staff                              | Gives automatically all the needed permission to perform a screenshare |
| enderss.admin                              |  Gives automatically all needed permission to administrate the server  |
| enderss.ss                                 |                      Start a control on a player                       |
| enderss.settings                           |           Access to /enderss command but not its subcommands           |
| enderss.settings.alerts                    |                 Toggle notifications regarding EnderSS                 |
| enderss.settings.help                      |       Access to the help subcommand, show all plugin's commands        |
| enderss.settings.reload                    |                   Reload the plugin's configuration                    |
| enderss.settings.setspawm                  |                Set the spawn on the screenshare server                 |
| enderss.settings.version                   |                       Show the plugin's version                        |
| enderss.clean                              |                    Terminate a control on a player                     |
| enderss.blatant                            |                       Immediately bans a player                        |
| enderss.report                             |                            Report a player                             |
| enderss.protections                        |                 Bypass all the protections of EnderSS                  |
| enderss.protections.world                  |                 Bypass the world protection of EnderSS                 |
| enderss.protections.world.build-break      |           Bypass the build break world protection of EnderSS           |
| enderss.protections.world.pvp              |               Bypass the pvp world protection of EnderSS               |
| enderss.protections.world.invulnerability  |         Bypass the invulnerability world protection of EnderSS         |
| enderss.protections.world.hunger           |             Bypass the hunger world protection of EnderSS              |
| enderss.protections.world.void             |              Bypass the void world protection of EnderSS               |
| enderss.protections.player.pvp             |              Bypass the pvp player protection of EnderSS               |
| enderss.protections.player.pvp             |              Bypass the pvp player protection of EnderSS               |
| enderss.protections.player.build-break     |          Bypass the build break player protection of EnderSS           |
| enderss.protections.player.pick-drop-items |        Bypass the pick drop items player protection of EnderSS         |
| enderss.protections.player.hunger          |             Bypass the hunger player protection of EnderSS             |
| enderss.protections.player.damage          |             Bypass the damage player protection of EnderSS             |
| enderss.protections.player.remove-effects  |         Bypass the remove effects player protection of EnderSS         |
| enderss.protections.player.adventure-mode  |         Bypass the adventure mode player protection of EnderSS         |
