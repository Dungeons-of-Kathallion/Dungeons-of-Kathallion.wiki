# So, you want to learn the secrets of Dungeons-of-Kathallion data files? Then come on in...

## Items
Open up the `items.yaml` file as an example. It contains a list of items that you could collect on your journey.
Here's an example:
```
Sword:
  type: "Weapon"
  damage: 5
  defend: 6
  description: "Your generic sword."
```
The first line, `Sword:` says the name of the item. The colon just says, "Here comes the data!" The next line says the type of item, which says what it is used for. The Sword is a "Weapon" which means it can be used in combat. The `damage` is the maximum damage value of the Weapon, and the `defend` is the maximum amount of damage that can be blocked. `description` is what it sounds like: stuff about this item. Just look around in the data file and try making your own weapon: a "Laser Gun".

**[Note: Healing Potion stuff is not tied to data files yet.]**

## Map
Now, let's let you pick up your "Laser Gun" on the map.
Here's an example from `map.yaml`:
```
point6:
  x: 1
  y: -1
  map zone: "Dungeon Entrance"
  item:
  - None
  enemy: 1
  blocked:
  - North
  - South
  - East
```
`point6` is the name of the location. Any new map points must be named `point<number>` so they work with the searching function.
The `x` and `y` are fairly simple: they say where this point is. Positive `x` is East, positive `y` is North. Don't make two points with the same coordinates.
`map_zone` is simply an area name. It's only purpose is for an extra thing the player will see. Set it to a string.
`item` is a list of the items at this point. If there are no items, write `None`. For adding your "Laser Gun", replace none with "Laser Gun" on any point.
`blocked` says the directions you **cannot** go.

Another important thing is at the top of the data file: `coordinate count: 7`. If you add any more points, add the number of points you added to the seven.

## Starts
One more data file: `start.txt`
This is an example save file for the game to use when creating a new save or when you die. I'll let you figure it out, as explaining it would tell you how to cheat.

### Publishing
Now that you have edited the data files, create a new GitHub repo and put the changed data files into that. Whenever you want to play, just replace the original data files with your new ones. Here is an example plugin for you to see: https://github.com/lumbar527/laser-guns-of-kathallion
**[Important: If you edit the data files, remember that they are licensed under the copyleft GPL-3.0-or-later license.]**