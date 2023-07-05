> **When not specified**, every key specified in this section of the wiki is in the ``config.yml``

# Fallback
> This feature is only available on the proxy version of the plugin! All the config keys present in this paragraph are in the ``proxy.yml`` config

When the control ends, the suspect will be sent to another server. You can define fallback server ``fallback-server`` or set ``last-connected-
server`` to true. In this case, the player will be sent to the last server they were connected before the control.

If you want the staffer to be sent to another server and the end of the control, you can set ``fallback-staff`` to true.

# Proxy Mode
> This feature is only available on the spigot version of the plugin! All the config keys present in this paragraph are in the ``spigot.yml`` config

In this version of the plugin, you can choose whether to use the plugin in proxy mode or not. 

When ``proxy-mode`` is set to ``true`` in ``plugins/EnderSS/spigot.yml``, the plugin won't be able to start controls but only use the features in ``plugins/EnderSS/spigot.yml``. You have to install the plugin on the proxy in order to start controls.

When ``proxy-mode`` is set to ``false`` (default) in ``plugins/EnderSS/spigot.yml``, you will be able to start controls only using this plugin but only towards people connected to the same server where the plugin is installed.


# Reports

Reports are an easy way to comunicate to the staff of the server a player who is breaking the rules. The function is enabled by default but can be removed ``reports.enabled`` to false. A full restart is required for the changes to take effect.

When a report is sent, all the online staffers will receive a message and eventually, if enabled in the configiration, the custom buttons made by the user. You can create an infinite number of buttons (performance will suffer if you do so) by adding more objects under the ``reports.buttons.elements`` seciton. All the buttons specified under that category MUST have this structure:

```yaml
anyname:
   text: "[Some Clickable Text]" 
   command: "command without /" #Command executed by the player who clicked the button 
```

If you wish to not use the buttons, you can leave the category empty:

```yaml
# Rest of the config

buttons: {}

# Rest of the config

```


You can even specify a cooldown (``reports.cooldown``) for the command in order to avoid abuses. Remember that all the cooldowns will be removed only with a full restart of the server.

# PlaceholderAPI support
> This feature is only available on the spigot version of the plugin! All the config keys present in this paragraph are in the ``spigot.yml`` config

Available only on Spigot, EnderSS will automatically hook on PlaceholderAPI and make available its placeholder. A full list is present [here](https://github.com/Endxxr/EnderScreenShare/wiki/Placeholders).

The parse of the placeholder can be configured under the ``placeholder`` section.


# Ban on quit

If a players quit during the screenshare, the plugin will automatically execute a list of commands specified in the config (``ban-on-quit.commands``).

Because of some technical limitations, the plugin can't recognize if the player has left the server "normally" or for a ban from a staffer. For this reason, you can enable ``ban-on-quit.prevent-double-ban`` ONLY if you have LiteBans installed. When set to true, every time a controlled player left, the plugin "asks" to LiteBans if the player is banned. 

# Command Blocker

If ``command-blocker.enabled`` is set to true, every command that the controlled player execute will be blocked. Both the staffer and the player will be notified that the execution of the command has been blocked. 

You can specify a list of admitted (white-listed) commands that the player can execute even if controlled.

# Teleports
> This feature is only available on the spigot version of the plugin! All the config keys present in this paragraph are in the ``spigot.yml`` config

If enabled (``start.enabled`` and ``fallback.enabled``), the staffer and the player will be teleported to the location specified in the config. The start section contains the location where the players will be teleported at the start of the control, the fallback when the control ends.

You can easily set the spawns with the command [``/enderss setspawn``](https://github.com/Endxxr/EnderScreenShare/wiki/Commands)

If wished so, the ``teleport-on-start`` feature can be enabled and the staffer will be teleported to the suspect.

# Protections
> This feature is only available on the spigot version of the plugin! All the config keys present in this paragraph are in the ``spigot.yml`` config

You can enable a set of protections for the screenshare world or for the controlled player. This feature can replace WorldEdit or other protection plugins. 

If a player has the permission specified in ``protections.bypass-permissions``, the protections won't have effects on them. Same applies to ``staff-bypass``, except that the permission is ``enderss.staff``.

The protections are divided in 2 sections: world and player. World protections are always enabled and affects every player on that world. In the other hand player protections are enabled only when the player is controlled and doesn't affect the staffer.

The permissions to bypass these protection are ``enderss.protections.type.protectionName`` where ``type`` is ``world`` or ``player`` and ``protectionName`` is the name of the proteciton which is the string before the ``true`` or ``false``.

For instance, here the bypass permission would be ``enderss.protections.world.build-break``
```yaml
protections:
    world: #type
      build-break: true #protectionName
```

# Chat System

The staffer and the suspect will be able to comunicate privately during a control, unless the feature is disabled (``chat.enabled``)

If LuckPerms is present, the plugin will hook into it to get the prefix (usable with the ``%luckperms%`` placeholder).

The chat system is explained inside of the (``config.yml``)[https://github.com/Endxxr/EnderScreenShare/blob/master/lang/en/config.yml] under the ``chat`` section.
