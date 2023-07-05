### Spigot (Backend)
 
In this version of the plugin, you can choose whether to use the plugin in proxy mode or not. 

When ``proxy-mode`` is set to ``true`` in ``plugins/EnderSS/spigot.yml``, the plugin won't be able to start controls but only use the features in ``plugins/EnderSS/spigot.yml``. You have to install the plugin on the proxy in order to start controls.

When ``proxy-mode`` is set to ``false`` (default) in ``plugins/EnderSS/spigot.yml``, you will be able to start controls only using this plugin but only towards people connected to the same server where the plugin is installed.

#### Requirements

- Java 11 or higher
- Spigot 1.8.8 or higher

#### Installation
- Download the plugin from Spigot or GitHub releases 
- Put the ```.jar``` file in the plugin folder of your Spigot server 
- Start or restart your server to generate the plugin's folder
- Configure the ``config.yml`` of the ``spigot.yml``
- Reload the plugin or eventually restart the server
- Enjoy!

### Bungeecord / Velocity (Proxy)

You can pair this plugin with its Spigot version to have a complete experience.

#### Requirements

- Java 11 or higher
- Velocity 3.x.x or any recent Bungeecord version
- 2 or more Spigot server connected to the proxy

#### Installation
- Download the plugin from Spigot or GitHub releases 
- Put the ```.jar``` file in the plugin folder of your Proxy server 
- Start or restart the proxy to generate the plugin's folder
- Configure the ``config.yml`` of the ``proxy.yml``
- Set a ss-server and a fallback-server in the ``proxy.yml``
- Restart the proxy
- Enjoy!