## Region Members/Owners

There is support for both obtaining and modifying a region's members and owners.
Members and owners may be players or strings/texts representing permission groups.
The syntax for working with region members/owners is:
```applescript
player (members|owners) of %worldguardregions%
%worldguardregions%'[s] player (members|owners)
(member|owner) groups of %worldguardregions%
%worldguardregions%'[s] (member|owner) groups
```
It supports adding, setting, removing, resetting, and deleting.

There is also a condition for checking membership:
```applescript
%offlineplayers/strings% (is|are) ([a] member|[the|an] owner) of %worldguardregions%
%offlineplayers/strings% (is not|isn't|are not|aren't) ([a] member|[the|an] owner) of %worldguardregions%
```

## Region Priority

Every region has a priority, which affects how overlapping regions interact.
For example, when considering whether a player can build at a location, only the regions with the highest priority are considered.

An expression is provided for obtaining and changing the priority of a region:
```applescript
[region] priority of %worldguardregions%
%worldguardregions%'[s] [region] priority
```
Since it is a numeric value, it supports adding, setting, removing, deleting, and resetting.

## Region Parent

Regions are also able to have a parent region. If a region has a parent, it inherits the parent's:
- members and owners
- flags

An expression is available for obtaining and changing the parent of a region:
```applescript
[region] parent[s] of %worldguardregions%
%worldguardregions%'[s] [region] parent[s]
```
It supports setting, deleting, and resetting.

---

To read more about overlapping regions and how that affects flags, membership, and more, review the WorldGuard Wiki: https://worldguard.enginehub.org/en/latest/regions/priorities/