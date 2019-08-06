# Using Placeholders

In v2.2.0, support for [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) was implemented which allows you to retrieve certain aspects of Seasons for each world.

_This guide will explain how Seasons responds to placeholders_

## Placeholders

1. All Seasons placeholders must be prefixed with `seasons` to tell the API where to send the request.   
   You do this by adding it as the first part of your placeholder, like this: `%seasons_`

2. Next, you need to define what information you would like. The options are: `season, weather or day`.   
   For example, if we wanted the Season of our world, we'd use: `%seasons_season%`

   **If you do not use the next step, Seasons will take the world of the player using the Placeholder, which is your choice!**

3. If we want to define the world to get the information for, we will need to add that to our placeholder at the end.  
   For example, if I wanted the Season of a world called ExampleWorld, I would use the placeholder: `%seasons_season_ExampleWorld%`

## Examples

   Examples are one of the best ways to learn something so here are some that may help!

1. I want to get the day of the world I'm currently in. I'd use the placeholder: `%seasons_day%`
2. I want to get the weather of the world called 'world'. I'd use the placeholder: `%seasons_weather_world%`
3. I want to format a message telling the player the season of their world. I'd use this phrase to do it: "The season in your world is %seasons_season%!"
