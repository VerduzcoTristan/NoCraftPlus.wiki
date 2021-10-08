# Installation
Plugin installation is extremely simple, just drag the jar file into your plugins folder and run the server to generate the configuration files.

This plugin requires a minimum of Java 16

# Setup
The config.yml file contains all of the plugin settings and the lang.yml file contains all of the plugin messages. 

_To disable all, turn off the blacklist and set "disabled items: []"_

## config.yml

```yaml
#Material names can be found here:
#https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html
#CaSe SeNsItIvE
disabled_items:
  - HOPPER
  - TNT
#Enable blacklist mode (false = whitelist)
blacklist: true
#Send a message when a player attempts to craft a blocked item
enable_alert: true
#Whether or not you want the plugin to
#Tell you on login when there is an update available
check_for_updates: true
#Whether or not you want the plugin to send bStats info.
#Please consider leaving this true!
enable_metrics: true
#Do not change
config_version: 7
```

## lang.yml

```yaml
title: '&3&lNCP » '
plugin-info: '&8Currently running &cNoCraftPlus v%ver%&8.'
crafting-disabled: '&8You are not allowed to craft &c%item%&8.'
get-help: '&8Use &c/ncp help &8to view available commands.'
update-ready: '&8NoCraftPlus update available.'
filter-added: '&8Successfully added an item filter for: &c%item%&8.'
filter-removed: '&8Successfully removed item filter for: &c%item%&8.'
no-filters: '&8No filters detected.'
current-filters: '&8Current filters: &c%filters%'
filters-reloaded: '&8Successfully reloaded filters.'
blacklist-toggle: '&c%mode% &8mode enabled.'
filter-exists: '&cThat item already has a filter set.'
invalid-filter: '&cThat item does not have a filter.'
invalid-item: '&cThat item does not exist.'
no-permission: '&cYou do not have permission to use this feature.'
invalid-subcommand: '&cInvalid subcommand.'
usage: '&8Usage: &c%cmd%'
```



