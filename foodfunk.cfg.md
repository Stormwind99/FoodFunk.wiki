The [configuration menus](Configuration) modify the [foodfunk.cfg](foodfunk.cfg) file, which you can also modify outside of Minecraft.  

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