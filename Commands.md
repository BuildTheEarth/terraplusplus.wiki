# Commands
A list of commands and their functions. 

## General Commands
Permission: `terraplusplus.commands.terra`
* `/terra info` - Displays T++ Version
* `/terra where` - Displays command lat/long of player
* `/terra world` - Displays projection settings of current world
* `/terra osm` - Generates GMap and OSM links of your current location
* `/terra convert <x/lat> <z/lon>` - Converts coordinates in-game
* `/terra distortion` - Shows the distortion of the current world

## Terra Teleport (/tpll)
Permission: `terraplusplus.commands.tpll`
Admin Permission: `terraplusplus.admin` - Allows you to teleport other players
* `/tpll [target player] <latitude> <longitude> [altitude]`

The latitude and longitude field accepts many types of coordinates:
* DMS - 41°24'12.2"N 2°10'26.5"E
* DMM - 41 24.2028, 2 10.4418 (Can cause issues with altitude)
* DD - 41.40338, 2.17403