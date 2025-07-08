skript-worldguard provides multiple ways to access regions. On this page, we will cover each method.

## All Regions in a World

The first method is to obtain all of the regions in a world.
The syntax for doing so is:
```applescript
[all [[of] the]|the] [worldguard] regions [(in|of) %worlds%]
```

The `world` expression is optional, meaning it will use the default world available.
For a player executing a command, this is the world they are currently in.

This expression is useful for filtering for a specific kind of region.
Consider the following example to obtain all of the global regions on a server:

```applescript
all regions of all worlds where [input is a global region]
```
![image](https://github.com/user-attachments/assets/d23786a4-f26b-48ca-ac03-84d26170485f)

## Specific Region in a World

For more specific searches, the second method is to obtain a region with a specific name in a world.
The syntax for doing so is:
```applescript
[the] [worldguard] region[s] [named] %strings% [(in|of) %world%]
[the] [worldguard] region[s] with [the] (name[s]|id[s]) %strings% [(in|of) %world%]
```

Just like above, the `world` expression is optional, meaning it will use the default world available.

To provide an example, consider the following expression:
```applescript
the region named "heart" in the player's world
```
![image](https://github.com/user-attachments/assets/6b19dff8-bb3d-445d-ad77-733688f16455)

## Regions at a Location

Finally, the third method is to obtain all of the regions at a specific location.
The syntax for doing so is:
```applescript
[the] regions %direction% %locations%
```
It takes in both a direction and a location.

To provide some examples, consider the following expressions:
```applescript
# if the player is in any regions
the regions at the player

# if the player is standing directly on top of any regions (i.e., the block below their feet is in a region)
the regions below the player
```
![image](https://github.com/user-attachments/assets/51ff28c0-ec6c-497c-b5c3-1c1581c7674b)
![image](https://github.com/user-attachments/assets/b276c3e4-9b1e-4c20-a24a-a4d511a655a6)
