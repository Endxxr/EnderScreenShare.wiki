### Proxy Mode


### Reports

Reports are an easy way to comunicate to the staff of the server a player who is breaking the rules. The function is enabled by default but can be removed in the ``config.yml``, setting ``enabled`` to ``false`` under the category ``reports``. A full restart is required for the changes to take effect.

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

### PlaceholderAPI support

Available only on Spigot, EnderSS will automatically hook on PlaceholderAPI and make available its placeholder. A full list is present [here](https://github.com/Endxxr/EnderScreenShare/wiki)

✓ Automatic ban on quit (with LiteBans support)

✓ Command Blocker when frozen 

✓ Automatic teleports at the start and end of the control

✓ Protections for the screenshare world and the player

✓ Private chat between the player and the staffer with LuckPerms support

✓ Available in both English and Italian language (check lang folder)