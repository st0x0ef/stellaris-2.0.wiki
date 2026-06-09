In stellaris 2, you can create space stations. But maybe you want to add your space station ! 
It's possible and very easy !

## Creating the Datapack

First, you'll need to create the base of the datapack. The structure of the datapack should look something like this:

``` 
├─ data
│  └─ [namespace]
│     └─ space_stations
│         └─ my_station.json
│     └─ structure
│         └─ my_station_structure.nbt
└─ pack.mcmeta
```

## Configuring your Space Station

This is a simple space station configuration.

```json
{
  "items": [
    {
      "item": "stellaris:rocket",
      "count": 1
    }
  ],
  "location": "stellaris:space_station_small",
  "antenna_position": [
    19,
    28,
    18
  ]
}
```


- `items` : a list of item with the number of item needed to build the space station.
- `location` : the identifier of the structure nbt.
- `antenna_position` : the position offset of where the antenna should be placed. With stellaris space station, we automatically place an antenna under a launchpad to allow the player to return on his space station.