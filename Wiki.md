Stellaris provides a custom wiki system accessible via the Wiki Application on the tablet.

The tablet contains category (named Entry) which contains pages (named Info).

The default entries in stellaris are :

- Items (stellaris:items)
- Mobs (stellaris:mobs)
- Rocket (stellaris:rocket)
- Machines (stellaris:machines)

Each infos in an entry has for id `entry_namespace:entry_id/info_id`. (Ex: For the rocket item in the Rocket entry, it will be `stellaris:rocket/rocket_item`.

## Creating the datapack

Adding info the wiki can be done via datapack. Here what the datapack should looks like.

```
├─ data
│  └─ [namespace]
│     └─ wiki
│         └─ entries
│              └─ your_entry.json
│         └─ infos
│              └─ your_info.json
└─ pack.mcmeta
``` 

We advise you to groups your infos in separate folders inside the infos one. (Ex: `infos/items` or `infos/rocket`)

## Creating a entry

In the entries folder, create a file that looks like this :

```json
{
  "description": "Your Entry Description",
  "hoverIcon": "your_namespace:textures/gui/tablet/entry_page_hover.png",
  "icon": "your_namespace:textures/gui/tablet/entry_page.png",
  "id": "your_namespace:your_info"
}
``` 

## Creating an info

Like we say before, the infos need to be placed in the `data/[namespace]/infos` folder. But it's better to create folders inside the infos folder to don't put all the infos in the same place.

Here what a info file looks like

```json
{
  "components": [
    {
      "type": "text",
      "text": "This is a test [color=yellow]Info file[color]."
    },
    {
      "type": "image",
      "image": {
        "location": "stellaris:textures/wiki/rendered_blocks/vacuumator",
        "width": 96,
        "height": 96,
        "legend": "my info"
      }
    },
    {
      "type": "entity",
      "entity": {
        "id": "stellaris:parasite_affected_villager_evolved",
        "scale": 25
      }
    },
    {
      "type": "item",
      "item": {
        "stack": {
          "count": 1,
          "id": "stellaris:antenna"
        },
        "onlyIcon": true
      }
    }
  ],
  "iconType": "item", //Or "entity"
  "id": "namespace:my_info",
  "entryId": "namespace:my_entry", //or stellaris one like stellaris:mobs
  "title": "My Info"
}
``` 


Okay let's see what's in it !

- **id** : this is the identifier of the info.
- **entryId** : the identifier of the entry where the info is.
- **title** : the title of the info.
- **iconType** : this is the icon we can see on the entry page. If the iconType is "item", the icon will be one of the item showed in an item component. If it's entity, it will be one of the entity rendered in an entity component. 
- **components** : Components are the content of the info. Let's which component can you use !

### Components

A component object looks like this :

```json
{
      "type": "component_name",
      "component_name" : {
        //Component config
       }
}
```

#### Text Component
This component his the only one who works differently. You need to use like this :
```
{
      "type": "text",
      "text": "Your text"
},
```
We use a custom language for the rendering of our text. It's like a custom markdown !

| Usage | Name | Description |
| :--- | :--- | :--- |
| `**My text**` | Bold | Make the text **bold** |
| `*My text*` | Italic | Make the text become *italic* |
| `~~My Text~~` | Strikethrough | ~~Cross~~ the text |
| `$$My Text$$` | Obfuscated Text | Make the text become non-sense and weird |
| `__Underline__` | Underline | __Underline__ the text |
| [color=blue]My Text[/color] | Color | Change the text color for the text between. All the colors can be found [here]() |
| [ref=namespace:my_entry/my_info2 | Reference | Allow to navigate to an other page that is in the `namespace:my_entry` entry. |


