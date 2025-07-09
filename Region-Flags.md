skript-worldguard provides full control over WorldGuard's region flags with complete type support.

> [!NOTE]
> While skript-worldguard supports all vanilla region flags, it is possible that those added by other plugins may not work.

## Getting Region Flags

Getting the value of a flag is simple.
The syntax for doing so is:
```applescript
[the] [region] flag %string% of %worldguardregions%
```

> [!NOTE]
> If a flag is not explicitly set on a region, its default value will be returned instead.

Consider the following expressions:
```
the flag "greeting" of the regions at the player
the flag "feed-max-hunger" of the regions at the player
```
![image](https://github.com/user-attachments/assets/a83c47a2-627a-4c6f-ac68-545ee5c65079)

The returned values will be properly typed.
For example, you could perform arithmetic:
```applescript
set {_region} to the region "my_region" in world "my_world"
set {_number} to the flag "feed-max-hunger" of {_region}
send "The value of the flag 'feed-max-hunger' doubled is %{_number} * 2%"
```
![image](https://github.com/user-attachments/assets/e72a5b9d-776c-4f99-99d0-04070fbc1513)

### Region Group Flags

WorldGuard also supports specifying the type of players (groups) that a flag applies to ([click here to read more](https://worldguard.enginehub.org/en/latest/regions/flags/#region-groups)).

This feature is supported by modifying the group flag of a flag.
The syntax for doing so is:
```applescript
[the] [region] group flag of [the] flag %string% of %worldguardregions%
```

The value of a region group flag is always a text/string.

Considering one of our examples from above:
```
the group flag of the flag "greeting" of the regions at the player
```
![image](https://github.com/user-attachments/assets/c1062796-27e1-43de-9b3f-ac9bfcbbdf84)

In the screenshot above, the group flag for the `greeting` flag has not been set, so it returns the default value: `all` (meaning it applies to all players).
However, if I use the `region flag` command to set the value to something else, say `owners`, we can see this value reflected when evaluating the expression again:
![image](https://github.com/user-attachments/assets/ec74ddce-d855-4336-9098-2766085eab13)

## Changing Region Flags

### Setting

### Deleting/Resetting

### Adding/Removing