# Commands and Permissions

Seasons is quite an automated plugin that doesn't require command usage from players very often. However, a few quality-of-life commands and some server administrator commands are available.

As with most public plugins, Seasons uses **Bukkit permissions** as standard and will not make any attempts to interact with other permissions plugins.

_This guide will give a rundown of the Commands and Permissions for Seasons._

## Commands

**/seasons** - A command which provides information on Seasons to players
```
/seasons - Provides information on the current season, weather and day of the world. [No Permission Required]
/seasons effects - Provides information on the effects of the current weather. [No Permission Required]
/seasons import <world name> - Imports the given world into Seasons and loads the plugin on it. [Requires seasons.import]
/seasons reload - Reloads all configuration for the plugin. [Requires seasons.reload]
/seasons config - Shows your configuration settings. [Requires seasons.config]
/seasons list <option> - Shows all weathers and seasons that are available on the plugin [No Permission Required]
```

**/changeseason** - A command which changes the season for a world
```
[All Commands Require seasons.change.season]
/changeseason <season> - Changes the season in your world. 
/changeseason <season> <world> - Changes the season in the specified world. 
```

**/changeweather** - A command which changes the weather for a world
```
[All Commands Require seasons.change.weather]
/changeweather <weather> - Changes the weather in your world. 
/changeweather <weather> <world> - Changes the weather in the specified world. 
```

**/changeday** - A command which changes the day for a world
```
[All Commands Require seasons.change.day]
/changeday <day> - Changes the day in your world. 
/changeday <day> <world> - Changes the day in the specified world. 
```

## Permissions

This is the permissions section of the plugin.yml file from Seasons.
```
  seasons.*:
    description: Use all seasons commands (/seasons and any /change<something> command)
    default: op
    children:
      seasons.change.*: true
      seasons.reload: true
      seasons.import: true
  seasons.change.*:
    description: Use all the /change<something> commands
    default: op
    children:
      seasons.change.day: true
      seasons.change.weather: true
      seasons.change.season: true
  seasons.change.day:
    description: Allows you to use /changeday
    default: op
  seasons.change.weather:
    description: Allows you to use /changeweather
    default: op
  seasons.change.season:
    description: Allows you to use /changeseason
    default: op
  seasons.reload:
    description: Allows you to reload the configuration with /seasons reload
    default: op
  seasons.import:
    description: Allows you to import a world into seasons with /seasons import <world>
    default: op
  seasons.config:
    description: Allows you to see your configuration options in-game
    default: op
```