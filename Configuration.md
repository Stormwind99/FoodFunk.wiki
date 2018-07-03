The mod come pre-configured with default settings - so configuration is only needed if you want to customize a setting or to add support for another mod's items.

In addition to the [Esky](Esky) and [Freezer](Freezer), preserving container defaults are included for the following mods:
 * [Cooking for Blockheads](https://minecraft.curseforge.com/projects/cooking-for-blockheads)
 * [MrCrayfish's Furniture Mod](https://minecraft.curseforge.com/projects/mrcrayfish-furniture-mod)
 * If you find more mods with appropriate items, create an [issue](https://github.com/Stormwind99/FoodFunk/issues) with the item ids and I'll add them to the defaults. 

## Config menu

![Config menu](https://github.com/Stormwind99/FoodFunk/raw/master/src/resources/screenshots/config-top.png)

* "Enable item rot" - true enabled item rot, false disables rot
* "rotting" - configure item rot properties

## Rotting config

![Rotting config](https://github.com/Stormwind99/FoodFunk/raw/master/src/resources/screenshots/config-rotting.png)

* "days to rot" - set the number of days it takes for items to rot, or disable rot for items
* "rotten id" - configure into what an item rots.

## Days to Rot config

![Days to rot config](https://github.com/Stormwind99/FoodFunk/raw/master/src/resources/screenshots/config-days-to-rot.png)

* Left column - the [item id](https://minecraft.gamepedia.com/Java_Edition_data_values/Item_IDs) for the rot setting.  
   * The special `minecraft:food` entry will apply to all food (ItemFood instances) that aren't matched by another entry.
   * Metadata specifiers are supported.  For example, `minecraft:dye@4` matches Lapis Lazuli
   * Forge ore dictionary names are supported.  For example, `record` matches all music record items.
* Right column - The number of days the item takes to rot.  A value of `-1` disables rot for that item.

## Rotten id config

![Rotten id config](https://github.com/Stormwind99/FoodFunk/raw/master/src/resources/screenshots/config-rotten-id.png)

* Left column - the [item id](https://minecraft.gamepedia.com/Java_Edition_data_values/Item_IDs) for the rot setting.  
   * The special `minecraft:food` entry will apply to all food (ItemFood instances) that aren't matched by another entry.
   * Metadata specifiers are supported.  For example, `minecraft:dye@4` matches Lapis Lazuli.
   * Forge ore dictionary names are supported.  For example, `record` matches all music record items.
* Right column - the [item id](https://minecraft.gamepedia.com/Java_Edition_data_values/Item_IDs) into which to rot.
   * A blank string means the item will rot into nothing (assuming it is configured to rot in the Days to Rot config).
   * Metadata specifiers are supported.  For example, `minecraft:dye@4` matches Lapis Lazuli.
   * Forge ore dictionary names are supported.  A random item will be chosen for ore dictionary entries with multiple registrations.  For example, `record` will result in a random music record item.

## foodfunk.cfg

The above configuration menus modify the foodfunk.cfg file, which you can also modify outside of Minecraft.  

Since the mod injects any missing default configuration items in the Rotting config, don't delete any default entries - instead only change their values.

Due to a limitation in Forge's configuration GUI system, adding new entries requires editing the config file.  Add a new entry by adding an I (integer) entry to "days to rot" and an S (string) entry to "rotten id".

### Example config file

<pre> 
    ##########################################################################################################
    # rotting
    #--------------------------------------------------------------------------------------------------------#
    # Set rot days and id for items.
    ##########################################################################################################

    rotting {

        ##########################################################################################################
        # days to rot
        #--------------------------------------------------------------------------------------------------------#
        # Set this to -1 to disable rotting on this item.
        ##########################################################################################################

        "days to rot" {
            I:"foodfunk:rotten_food"=-1
            I:"minecraft:beef"=7
            I:"minecraft:chicken"=7
            I:"minecraft:cooked_beef"=7
            I:"minecraft:cooked_chicken"=7
            I:"minecraft:cooked_fish"=7
            I:"minecraft:cooked_porkchop"=7
            I:"minecraft:fermented_spider_eye"=7
            I:"minecraft:fish"=7
            I:"minecraft:food"=7
            I:"minecraft:milk_bucket"=7
            I:"minecraft:porkchop"=7
            I:"minecraft:rotten_flesh"=-1
            I:"minecraft:spider_eye"=7
        }

        ##########################################################################################################
        # rotten id
        #--------------------------------------------------------------------------------------------------------#
        # Set blank to rot into nothing
        ##########################################################################################################

        "rotten id" {
            S:"foodfunk:rotten_food"=
            S:"minecraft:beef"=minecraft:rotten_flesh
            S:"minecraft:chicken"=minecraft:rotten_flesh
            S:"minecraft:cooked_beef"=minecraft:rotten_flesh
            S:"minecraft:cooked_chicken"=minecraft:rotten_flesh
            S:"minecraft:cooked_fish"=minecraft:rotten_flesh
            S:"minecraft:cooked_porkchop"=minecraft:rotten_flesh
            S:"minecraft:fermented_spider_eye"=minecraft:rotten_flesh
            S:"minecraft:fish"=minecraft:rotten_flesh
            S:"minecraft:food"=foodfunk:rotten_food
            S:"minecraft:milk_bucket"=foodfunk:spoiled_milk
            S:"minecraft:porkchop"=minecraft:rotten_flesh
            S:"minecraft:rotten_flesh"=
            S:"minecraft:spider_eye"=minecraft:fermented_spider_eye
        }

    }
</pre>