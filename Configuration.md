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

* Left column - the item id for the rot setting.   The special "minecraft:food" entry will apply to all food (ItemFood instances) that aren't matched by another entry.
* Right column - The number of days the item takes to rot.  A value of -1 disables rot for that item.

## Rotten id config

![Rotten id config](https://github.com/Stormwind99/FoodFunk/raw/master/src/resources/screenshots/config-rotten-id.png)

* Left column - the item id for the rot setting.   The special "minecraft:food" entry will apply to all food (ItemFood instances) that aren't matched by another entry.
* Right column - the item id into which to rot.  A blank string means the item will rot into nothing (assuming it is configured to rot in the Days to Rot config).