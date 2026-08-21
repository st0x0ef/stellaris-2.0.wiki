Stellaris provides a custom wiki system accessible via the Wiki application on the tablet.

The tablet contains categories, called Entries, which contain pages, called Infos.

The default entries in Stellaris are:

- Items (`stellaris:items`)
- Mobs (`stellaris:mobs`)
- Rocket (`stellaris:rocket`)
- Machines (`stellaris:machines`)
- Planets (`stellaris:planets`)

Each Info in an Entry has the following ID format: `entry_namespace:entry_id/info_id`.

**Example:** For the Rocket item in the Rocket Entry, the ID would be `stellaris:rocket/rocket_item`.

## Creating the Datapack

Adding Infos to the wiki can be done via a datapack. Here is what the datapack structure should look like:

```
├─ data
│  └─ [namespace]
│     └─ wiki
│         └─ entries
│              └─ your_entry.json
│         └─ infos
│              └─ your_entry
│                    └─ your_info.md
└─ pack.mcmeta
``` 

We advise you to group your Infos into separate folders inside the `infos` folder.

**Example:** `infos/items` or `infos/rocket`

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

```md
---
title: Test Entry
entryId: stellaris:items
iconType: item
associatedBlocks: [stellaris:block,#stellaris:blocks]
---

This is a **test entry**

You can display __item__
[item=stellaris:tablet]

You can add link to other page [ref=stellaris:items/test2]Test2[ref]. 

You can even display entities
[entity=stellaris:lunar_parasite scale=50 width=150 rotation=(0,180,0)]

Or Images
[image=stellaris:textures/wiki/rendered_blocks/cable width=96 height=96]

```

For our wiki, we use our own format : Stellardown™!
It's like markdown, but better 😎.
There are two part in a stellardown file : the metadata and the content.

### Metadata
Here a list of metadata field : 
| Name| Description |
| :--- | :--- |
| title | The title of the entry
|entryId| The id of the entry 
|iconType| The type for the icon. If set to ITEM, it will take the first item displayed in the page. If it's ENTITY, it will take the first entity displayed.
|associatedBlocks | It's a list of blocks or tags that is used when the player right click on a block. It allows to open the page directly 

### Content
Here a list of basic tag you can use.

| Usage | Name | Description |
| :--- | :--- | :--- |
| `**My text**` | Bold | Make the text **bold** |
| `*My text*` | Italic | Make the text become *italic* |
| `~~My Text~~` | Strikethrough | ~~Cross~~ the text |
| `$$My Text$$` | Obfuscated Text | Make the text become non-sense and weird |
| `__Underline__` | Underline | __Underline__ the text |
| [color=blue]My Text[/color] | Color | Change the text color for the text between. All the colors can be found [here]() |
| [ref=namespace:my_entry/my_info2]Displayed text[ref] | Reference | Allow to navigate to an other page that is in the `namespace:my_entry` entry. |
| [tl=my.translatable.tooltip]Displayed text[tl] | Tooltip | Render a tooltip when the mouse hover the text. |

Now, let see the more complicated tags.

#### Item Tag
Minimal Usage : `[item=stellaris:item]`

Full Usage : `[item=stellaris:item scale=10 onlyIcon center]`

| Parameter | Description | Required |
| :--- | :--- | :--- | 
| scale | The size of the item scale=10 | false |
| onlyIcon| If this in the tag, the item won't be rendered and will be used for the icon of the page | false |
| center | If the tag should be centered on the `x` axis | false |

#### Entity Tag
Minimal Usage : `[entity=stellaris:entity]`

Full Usage : `[entity=stellaris:entity height=100 width=100 scale=10 rotation=(0,180,0) center]`

| Parameter | Description | Required |
| :--- | :--- | :--- | 
| scale | The size of the entity itself | false |
| rotation| A vector3 that allow to rotate the entity if needed | false |
| height | The height of the render windows of the entity | false |
| width| The width of the render windows of the entity | false |
| center | If the tag should be centered on the `x` axis | false |

#### Image Tag
Minimal Usage : `[image=stellaris:textures/my_image height=100 width=100]`

Full Usage : `[image=stellaris:textures/my_image height=100 width=100 center]`

| Parameter | Description | Required |
| :--- | :--- | :--- | 
| height | The height of the image | true|
| width| The width of the image | true|
| center | The width of the image | false|
| center | If the tag should be centered on the `x` axis | false |

