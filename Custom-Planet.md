With Stellaris, you can add your own planets only using a datapack! Following this walkthrough will teach you the fundamentals on creating a custom planet for your world.

## Creating the Datapack

First, you'll need to create the base of the datapack. The structure of the datapack should look something like this:

``` 
├─ data
│  └─ [namespace]
│     └─ planets
│         └─ planet1.json
└─ pack.mcmeta
```

## Configuring your Planet

Here the earth planet configuration file from Stellaris

```json
{
  "translation_key": "planet.stellaris.earth",
  "dimension": "minecraft:overworld",
  "gravity": 9.81,
  "has_oxygen": true
  "allow_space_stations": true
}
``` 

Let's breaking down theses fields : 

- `translation_key` : the translation for your planet's name
- `dimension` : the associated dimension
- `gravity` : the planet gravity in m/s²
- `has_oxygen`: if the planet contains oxygen
- `allow_space_stations` : if true, players will be allowed to construct space stations. This is very useful for orbit planets

⚠️ : Stellaris is still in alpha and new settings will certainly be added. 

Now you, have your first planet ! You can go in game and it will appear in the launch application on the tablet !

## Custom Sky

To customize the planet sky, we use our library called [Sky Aesthetics](https://modrinth.com/mod/sky-aesthetics/versions). We advise you to check the [wiki](https://github.com/TathanDev/SkyAesthetics/wiki)!