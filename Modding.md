# So, you want to learn the secrets of Dungeons-of-Kathallion data files? Then come on in...

## Items
Open up the `items.yaml` file as an example. It contains a list of items that you could collect on your journey.

All items contain a name, a description, and a type. The name is what you're calling the dictionary that stores the items; it will also be used in-game as the item name. The description is a string describing the weapon. The type is what the item is used as.

### Weapons
```
Sword:
  type: "Weapon"
  damage: 5
  defend: 6
  agility: .1
  description: "Your generic sword."
```
The **Sword** is the basic weapon you start out with. The first value it has is `damage`. Damage says how much health a target will lose when you hit it with the weapon. Simple enough.
`defend` is how much damage you block when you take the **[D]efend** action in combat.
`agility` is related to your chance of dodging the enemy's attack. The more agility you have, the more likely it is that you will dodge the attack.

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