# Configuring the Plugin

Seasons has multiple sources of configuration that handle both internal (the code side) and external (your side) configuration of the plugin.

_If you're not a developer or don't have experience with systems, only the external configuration is needed to understand the plugin._ The internal configuration section is just for those who like to know how things work!

**If you find any issues with configuring Seasons**, you can receive support via the [Issues Tab](https://github.com/Harieo/Seasons/issues)

## External Configuration

_This guide will assist you with configuring the simple part, the external configuration._

All assistance is marked with Java commenting `//` inside the examples to allow you to understand what the configuration does!

**Config.yml** - Configuring the Mechanics
```
// How many days per season
DaysPerSeason: 30
// The delay between damage dealt by effects (e.g here 1 damage is dealt per 3 seconds)
SecondsOfDamage: 3
// Decide whether to enable weathers and their effects as a whole (set to false if you just want the RP)
CustomWeathers: true
// The amount of blocks which should be scanned above a player to determine if they are indoors
RoofHeight: 10
// Decide whether to enable the Action Bar (a message abover your hotbar telling you the season and weather)
ActionBar: true
// A list of worlds that Seasons will NOT run on (e.g the default is the nether and the end)
disabled-worlds:
- world_nether
- world_the_end
// A list of weathers that Seasons should not use (e.g 'rainy')
disabled-weathers: 
- rainy
```

**Lang.yml** - The Language File
```
// These messages happen on each new day when the weather is changed
weathers:
    beautiful: "&aThe sun is shining, the grass is green and the weather is &eBeautiful"
    breezy: "&7A cool breeze touches your skin, it's going to be &2Breezy"
    chilly: "&3You shiver as frost glistens around you, it's very &9Chilly"
    rainy: "&3A loud rain falls and wets the ground, it's &9Rainy"
    scorching: "&eThe sun burns your skin and the ground hurts to touch, it's &6Scorching"
    hot: "&eIt's going to be very &6Hot &etoday"
    warm: "&eA soothing warmth hugs you as you move, it's a &6Warm &eday"
    cold: "&3The water is so very &9Cold &3today"
    stormy: "&cA great &4Storm &cbrews, the Gods are angry... Brace yourself!"
    freezing: "&3The water freezes with a sheet of ice and you feel a great cold, it's &9Freezing"
    snowy: "&7A great white blanket covers the world, it's &fSnowy"
    night: "&7The world rests with the sun and all is calm... Until the mobs come to eat you!"

// These messages happen when the season changes to one of these 4 options (there are only 4 options)
seasons:
    spring: "The sun rises, the flowers smell fresh and there is a Spring in your step... literally!"
    summer: "Today feels warmer than the others, maybe even too warm... Summer has arrived!"
    autumn: "A cool breeze whispers to the leaves that fall from the trees, \"it's Autumn!\""
    winter: "A few snowflakes fall and the world grows cold, time for Winter to make it's mark..."

// These messages trigger when weather, which uses one of these, comes into effect (e.g Beautiful weather uses Revitalized)
effects:
    on-trigger:
        devastation: "&cYour hearts beats rapidly, yours legs tremble and you find you cannot regenerate health until this Devastation passes!"
        feels-good: "&aThe breeze feels so good on your skin, armour would just ruin the effect..."
        fluffy-coat: "&aYour armour gives you a soothing warmth, making you resistant to the harsh cold!"
        frostbite: "&cThe world is freezing over and so will you if you don't get armour on!"
        hold-onto-your-hat: "&7Be careful with your hat, the wind is getting up..."
        hot-sand: "&eWalking on sand in this heat must be painful!"
        icy: "&9A chill runs down your spine as water turns to ice!"
        primitive-heating: "&9A source of heat would be great to carry around in this cold!"
        revitalized: "&aThis weather is so revitalizing!"
        soldering-iron: "&eThe nearby iron starts to sizzle, better put it down for now..."
        strong-current: "&9The water flows with a strong current, it'll be hard to wade through!"
        sweating: "&eThis is most definitely NOT the weather for full armour..."
        the-shivers: "&cThe water is near ice and dangerously cold to the touch..."
        wet-mud: "&7The dirt coats your boots and becomes hard to move through in this weather..."
        warming-stew: "&7Your stomach starts to grumble and you begin to crave some hearty soup..."
        wind-in-your-boots: "&7You feel the wind in your favour today!"

// These are responses to the /seasons command
// These are the applicable placeholders: %weather% for the weather, %effect% the name of the effect,
// %description% describes the effect, %season-color% uses the provided color for the season (optional),
// %season% shows the current season, %day% shows the current day and %max-days% shows the maximum amount of days
// per season.
command:
    effects-list-title: "&7For the weather &e%weather%, &7the effects are:"
    effects-list-element: "&6&l%effect%: &7%description%"
    season-info:
        - "%season-color%Your world is in %season%"
        - "&7The weather is currently &2%weather%"
        - "&eToday is Day %day% of %max-days%"
    season-info-footer: "&7To see the effects of this weather, use the command &e/seasons effects"

// This allows you to set the prefix before messages (set to '' for no prefix)
misc:
    prefix: "&e&lSeasons&7∙ &r"
```

## Internal Configuration (for Developers)

_This part of the guide will briefly explain how one aspect of internal configuration works, which is world data files._

All world data is saved in JSON format for easier manipulation and implementation with the plugin. YML files have proven to be unstable with Seasons and, while they are useful, I (Harieo) believe that JSON is a superior format for this function.

All data files are formatted as `<world name>.json` in the child directory `/worlds` of the Seasons plugin folder `/plugins/Seasons`.

**Example**
```
{
"worldName":"world", // Shows the name of the world
"day":5, // Shows the day that this world was saved on
"season":"Autumn", // Shows the season that this world was saved on
"weather":"Stormy" // Shows the weather that this world was saved on
}
```

If you have any knowledge of JSON format, you can manually edit the world data files to change one of these settings but it is not recommended. It is recommended that you use the proper commands from Seasons (e.g `/changeweather <weather>`).
