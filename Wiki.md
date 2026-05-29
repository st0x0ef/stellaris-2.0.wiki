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

```java
//TODO to finish
``` 