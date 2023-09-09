In TimingSystem, each track has a list of characters which changes its behaviour slighty.

Track options can be modified with `/track options <track> <+/-><flag>`, an example is shown below:

```
/track options Newbie +b
/track options Newbie +bc
/track options Newbie -c
```

## List of track options:
### General
- **c** : When reset by a ResetRegion during a time trail, you will be teleported to the previous checkpoint instead of the start.
- **p** : Prevents potion effects from being used on track.
- **t** : Prevents riptide tridents from being used on track.
### Boat Specific
- **b** : Stops the time trail timer when the player leaves the boat. This option is default on all new boat tracks.
### Parkour Specific
- **e** : Prevents elytras from being used on track.
- **s** : Prevents soul speed boots from being used on track.
### Elytra Specific
- **g** : Stops the time trail timer when the player stops gliding.