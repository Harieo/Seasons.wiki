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
// Decide whether to enable the Action Bar (a message above your hotbar telling you the season and weather)
ActionBar: true
// Choose whether to send title messages (on-screen messages) to players when the weather or season changes
TitleMessages:
    weather: false // Set to 'true' to send a message when the weather changes
    season: false // Set to 'true' to send a message when the season changes
// A list of worlds that Seasons will NOT run on (e.g the default is the nether and the end)
disabled-worlds:
- world_nether
- world_the_end
// A list of weathers that Seasons should not use (e.g 'rainy')
disabled-weathers: 
- rainy
// A list of effects that Seasons should not use (e.g 'devastation')
disabled-effects:
- devastation
```

**Lang.yml** - The Language File
```
// Set the name of weather and the messages that happen when the weather occurs in the world
weathers:
    name:
        beautiful: '&aBeautiful'
        breezy: '&7Breezy'
        chilly: '&9Chilly'
        rainy: '&9Rainy'
        scorching: '&eScorching'
        hot: '&eHot'
        warm: '&eWarm'
        cold: '&9Cold'
        stormy: '&cStormy'
        freezing: '&9Freezing'
        snowy: '&7Snowy'
        night: '&7Calm'
    on-trigger:
        beautiful: '&aThe sun is shining, the grass is green and the weather is %weather%'
        breezy: '&7A cool breeze touches your skin, it is going to be %weather%'
        chilly: '&3You shiver as frost glistens around you, it is very %weather%'
        rainy: '&3A loud rain falls and wets the ground, it is %weather%'
        scorching: '&eThe sun burns your skin and the ground hurts to touch, it is %weather%'
        hot: '&eIt is going to be very %weather% &etoday'
        warm: '&eA soothing warmth hugs you as you move, it is a %weather% &eday'
        cold: '&3The water is so very %weather% &3today'
        stormy: '&cA great %weather% &cbrews, the Gods are angry... Brace yourself!'
        freezing: '&3The water freezes with a sheet of ice and you feel a great cold, it is %weather%'
        snowy: '&7A great white blanket covers the world, it is %weather%'
        night: '&7The world rests with the sun and all is calm... Until the mobs come to eat you!'

// Change the name of the season and the message that happens when the season first occurs on your world
seasons:
    name:
        spring: '&eSpring'
        summer: '&6Summer'
        autumn: '&2Autumn'
        winter: '&9Winter'
    on-trigger:
        spring: 'The sun rises, the flowers smell fresh and there is a %season% in your step... literally!'
        summer: 'Today feels warmer than the others, maybe even too warm... %season% has arrived!'
        autumn: 'A cool breeze whispers to the leaves that fall from the trees, it is %season%!'
        winter: 'A few snowflakes fall and the world grows cold, time for %season% to make its mark...'

// Change the message given when effects are triggered for a player and when the effect is given or taken from a player
effects:
    on-trigger:
        devastation: '&cYour heart beats rapidly, your legs tremble and you find you cannot regenerate health until this Devastation passes!'
        feels-good: '&aThe breeze feels so good on your skin, armour would just ruin the effect...'
        fluffy-coat: '&aYour armour gives you a soothing warmth, making you resistant to the harsh cold!'
        frostbite: '&cThe world is freezing over and so will you if you fail to get armour on!'
        hold-onto-your-hat: '&7Be careful with your hat, the wind is getting up...'
        hot-sand: '&eWalking on sand in this heat must be painful!'
        icy: '&9A chill runs down your spine as water turns to ice!'
        primitive-heating: '&9A source of heat would be great to carry around in this cold!'
        revitalized: '&aThis weather is so revitalizing!'
        soldering-iron: '&eThe nearby iron starts to sizzle, better put it down for now...'
        strong-current: '&9The water flows with a strong current, it will be hard to wade through!'
        sweating: '&eThis is most definitely NOT the weather for full armour...'
        the-shivers: '&cThe water is near ice and dangerously cold to the touch...'
        wet-mud: '&7The dirt coats your boots and becomes hard to move through in this weather...'
        warming-stew: '&7Your stomach starts to grumble and you begin to crave some hearty soup...'
        wind-in-your-boots: '&7You feel the wind in your favour today!'
    on-give:
        feels-good: '&aThe sun on your skin without armour gives you energy, Feels Good!'
        fluffy-coat: '&aYour armour gives you a soothing warmth and makes you more Resistant to the world'
        hold-onto-your-hat: '&eYour hat just blew off, oh dear!'
        primitive-heating: '&aA hot item in your inventory warms your heart and makes you Resistant to the cold world'
        revitalized: '&aThe sun from this world is so &eRevitalising&a, it is Regenerating you!'
        icy: '&cThe water freezes in your bucket...'
        soldering-iron: '&cThe iron is soldering hot, try not to hold it for too long!'
        strong-current: '&cThe current crashes against you and your muscles cry in pain...'
        sweating: '&cSweat drips from your forehead, it is too Hot for armour today...'
        the-shivers: '&cThe freezing water is killing you, get out of it if you want to live!'
        warming-stew: '&aThat hit the spot, the delicious stew makes your wounds a little more bearable...'
        wet-mud: '&eThe mud sticks to your boots, slowing you down...'
        wind-in-your-boots: '&aYou feel a rush of Wind in your Boots and go hurtling forwards!'
    on-remove:
        feels-good: '&eAs you leave the world behind, the energising sunlight wears off...'
        fluffy-coat: '&cWithout armour, your body feels the cold once again and is no longer resistant to it'
        primitive-heating: '&eYour body is no longer warmed and its Resistance wears away...'
        revitalized: '&eAs the light of the world light leaves your skin, the &6Revitalising &eenergy leaves too...'
        strong-current: '&aThe waters die down and grow still...'
        sweating: '&aThe air turns cooler and you wipe the sweat from your forehead...'

// Change command messages for certain commands
command:
    effects-list-title: '&7For the weather &e%weather%, &7the effects are:'
    effects-list-element: '&6&l%effect%: &7%description%'
    season-info:
        - '%season-color%Your world is in %season%'
        - '&7The weather is currently &2%weather%'
        - '&eToday is Day %day% of %max-days%'
    season-info-footer: '&7To see the effects of this weather, use the command &e/seasons effects'
    list-help:
        - '&7You can currently list: %options%'
        - '&7Usage: &e/seasons list <option>'
    list-error: '&cThere are no lists of that type available!'
    permission-denied: '&cYou do not have permission to do that!'
    all-effects-disabled: '&cThe server administrator has disabled all effects!'
    barren-world: '&cThis world is barren and full of darkness... There are no seasons here.'
    force-day: '&7Time shatters before you and now it is &bDay %day%'
    force-weather: '&7The skies grow silent and with a great rumble, the weather is now %weather%'
    force-season: '&7The air around you changes mystically and becomes %season%'

// Some misc messages which aren't attached to specific functions
misc:
    prefix: '&e&lSeasons&7∙ &r'
    catastrophic-alert: '&c&lCATASTROPHIC WEATHER ALERT - Take care to plan your day'
    weather-change: '&7The weather has changed'
    season-change: '&7The season has changed'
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
