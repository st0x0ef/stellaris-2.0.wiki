Stellaris provides a custom wiki system accessible via the Wiki application on the tablet.

The tablet contains categories, called Entries, which contain pages, called Infos.

The default entries in Stellaris are:

- Items (`stellaris:items`)
- Mobs (`stellaris:mobs`)
- Rocket (`stellaris:rocket`)
- Machines (`stellaris:machines`)

Each Info in an Entry has the following ID format: `entry_namespace:entry_id/info_id`.

Example: For the Rocket item in the Rocket Entry, the ID would be `stellaris:rocket/rocket_item`.

## Creating the Datapack

Adding Infos to the wiki can be done via a datapack. Here is what the datapack should look like:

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

We advise you to group your Infos in separate folders inside the `infos` folder.

Example: `infos/items` or `infos/rocket`

## Creating an Entry

In the `entries` folder, create a file that looks like this:

```json
{
  "description": "Your Entry Description",
  "hoverIcon": "your_namespace:textures/gui/tablet/entry_page_hover.png",
  "icon": "your_namespace:textures/gui/tablet/entry_page.png",
  "id": "your_namespace:your_info"
}
```

## Creating an info

As mentioned before, Infos need to be placed in the `data/[namespace]/wiki/infos` folder. However, it is better to create folders inside the infos folder so that all Infos are not stored in the same place.

Here is what an Info file looks like:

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

- **id** : The identifier of the info.
- **entryId** : The identifier of the entry where the info is.
- **title** : The title of the info.
- **iconType** : This is the icon we can see on the Entry page. If the `iconType` is `"item"`, the icon will be one of the item showed in an item component. If it's `entity`, it will be one of the entity rendered in an entity component. 
- **components** : Components are the content of the info. Let's see which components you can use !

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
This component is the only one that works differently. You need to use it like this:
```
{
      "type": "text",
      "text": "Your text"
},
```
We use a custom language to render our text. It works like custom Markdown!

| Usage | Name | Description |
| :--- | :--- | :--- |
| `**My text**` | Bold | Make the text **bold** |
| `*My text*` | Italic | Make the text become *italic* |
| `~~My Text~~` | Strikethrough | ~~Cross~~ the text |
| `$$My Text$$` | Obfuscated Text | Make the text become non-sense and weird |
| `__Underline__` | Underline | __Underline__ the text |
| [color=blue]My Text[/color] | Color | Change the text color for the text between. All the colors can be found [here]() |
| [ref=namespace:my_entry/my_info2 | Reference | Allow to navigate to an other page that is in the `namespace:my_entry` entry. |

#### Image component
This component allows you to render an image.

```json
{
      "type": "image",
      "image": {
        "location": "namespace:textures/wiki/my_image_whitout_extension",
        "width": 96,
        "height": 96,
        "legend": "My Image"
      }
    },
```

#### Item Component
```json
{
      "type": "item",
      "item": {
        "stack": {
          "count": 1,
          "id": "stellaris:fluid_tank_t1"
        },
        "onlyIcon": true
      }
    }
```
Here, the `stack` field is a Minecraft field. This means that you can add components, enchant the item, and more!

If `onlyIcon `is set to true, the item will not be rendered and will only be used as the icon.

#### Entity Component
```json
{
      "type": "entity",
      "entity": {
        "id": "stellaris:parasite_affected_villager_evolved",
        "scale": 25
      }
},
```

⚠️: This components only works with living entities !