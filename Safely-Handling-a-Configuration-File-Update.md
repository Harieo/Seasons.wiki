# How to Safely Handle a Configuration Update

Occasionally, an update will occur to one of the Configuration Files that Seasons uses to add new features or repair old ones. If the update directs you to this page, it means that update applies to this guide.

This is a bit more complicated than the past guides (sorry). **If you don't care about copying values over**, you can just delete the lang.yml and/or config.yml to get a fresh update and skip the rest of the guide! 

_This guide will explain how to receive the new update while keeping your configuration_

## Step by Step

The process we'll use to do this is one you're probably already familiar with. Backing up and restoring!

1. Backup your config.yml and/or lang.yml by saving it under a different name.  
   For example, I may rename my `lang.yml` to `lang.yml.backup` in Linux or just save it to my computer!  
   **The important part is that no lang.yml or config.yml exists in the plugin folder**

2. Reload Seasons while it has no configuration files.  
   _This will regenerate those files for the new update (e.g you get freshly updated files)_

3. Open your backup configuration files (from Step 1) and the new configuration files (from Step 2)

4. Copy any parts of the backup file into the new file **which exist in the new file**  
   _Do NOT rename any parts of the new file or overwrite any parts of the new file which have changed since the backup_

## Example

This guide definitely needs an example of following the steps above. Let's follow the steps together.

1. I rename my `lang.yml` to `lang.yml.backup` so that there is no `lang.yml` for Seasons to use.  
   I want to copy over my weathers, which look like this in my backup:

   ```weathers:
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
   ```

2. I update my Seasons.jar plugin from the [Spigot Page](https://www.spigotmc.org/resources/seasons.39298/) then restart my server!

3. I now have a new `lang.yml` alongside my backup `lang.yml.backup`.  
   My new file looks like this:  
   ```weathers:
    lollipops-and-rainbows: "&dThe clouds have turned to candy floss... what is happening?"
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
   ```  

   **Note:** This update seems to have a new weather called `lollipops-and-rainbows` _which is important for Step 4_

4. I copy and paste my backup configuration into the new `lang.yml` **WITHOUT** editing the new weather from the update.  
   
   **Job done!** I know have all my configuration back and can edit the new weather without a problem!
