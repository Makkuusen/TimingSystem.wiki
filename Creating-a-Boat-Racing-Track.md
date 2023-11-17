# Creating a track
To create a track, you must use the track create command.

`/track create BOAT [TRACK NAME]`

When running this command, your current position and rotation is set as the track spawn, and the item you are currently holding is set as the TT menu item. **If you are not holding an item, you will receive an error.** Both of these can be changed later on.

# Creating regions
After a track is created, you should start creating regions for it. Tracks in TimingSystem are built from different types of regions, and any mistake could lead to a poor driving experience. A track must consist of at least one start region and at least one checkpoint

## Making a selection
TimingSystem utilises WorldEdit selections to make it easier to set regions up. Simply do `//wand` and select a cuboid region with left/right click on the region corners. Poly selections are also supported.

⚠️**Ensure that your selection is always one block deep into the ground and at least one block above the ground to reduce the risk of players missing regions.**

⚠️**Small regions can potentially be passed before the server recognises that a player has entered it. You should make large regions to avoid this, especially on high speed staights**

Below is an example of a region selection:

![Region Selection](https://camo.githubusercontent.com/0f111f18785d05c056dc674d3d82e5366777b402f4a50bf30e32864389b92905/68747470733a2f2f692e696d6775722e636f6d2f483343546b6d572e706e67)

## Regions
The following regions are created using WorldEdit selections. Regions here marked with an asterisk (*) are required for tracks to work.

Regions have an [INDEX] argument, that means that there can be multiple of the region. Including an index is optional for creating a region. You can remove a region by adding a `-` infront of the index number (eg. `-2` to remove the second region, `-all` to remove all of a specific region type).

When a region is created, you can enable particles via `/track edit [TRACK]` to help you visualise the regions. Do `/track edit` to stop the particles from spawning.
## Start Region *
A StartRegion defines where a player's timer should start on a track. If no [EndRegion](#end-region) is defined, the StartRegion will also end the player's time. The position and rotation you are in when entering this command is saved as a player can be teleported there if they miss a checkpoint.

`/track set startregion [TRACK] [INDEX]`
## Checkpoint Region *
A player must pass all checkpoints of a track before they can finish. Checkpoints are used to prevent players from skipping parts of a track as well as for calculating time deltas for time trails and races. The position and rotation you are in when entering this command is saved as a player can be teleported there if they miss a checkpoint.

`/track set checkpoint [TRACK] [INDEX]`
## End Region
An EndRegion is used to finish a player's time on a track.

`/track set endregion [TRACK] [INDEX]`

⚠️ If the track is a circuit (it starts and ends in the same location) then an EndRegion must not be set.

## Pit Region
A PitRegion defines where the player must drive to add a pit.

`/track set pitregion [TRACK] [INDEX]`
## InPit Region
An InPitRegion is used to notify the race scoreboard that a player is currently in a pit.

`/track set inpit [TRACK] [INDEX]`
### Reset Region
A ResetRegion will teleport a player to their last checkpoint during a race, or the spawn location during a time trail. This is most useful for parts of a track that one could fall off of.

`/track set resetregion [TRACK] [INDEX]`
## LagStart & LagEnd Regions
The LagStart and LagEnd regions work together to reduce the risk of lagged times from being counted as a real time. Even though these are not required, it is recommended to set these up where possible. 

They should be set up so that a driver passes through the LagStart region and passes through the LagEnd region a tick (0.05s) after.

`/track set lagstart [TRACK] [INDEX]`
`/track set lagend [TRACK] [INDEX]`

***

⚠️ After setting up regions, be sure to [open](#track-open-state) the track when you're ready.

# Track Locations
When setting a track location, the track location takes your current position and rotation. These are visible under `/track edit [TRACK]`.
## Track Spawn
This is the location you teleport to after doing `/tt [TRACK]`. 

`/track set spawn [TRACK]`
## Leaderboard
This is the location of the leaderboard. Multiple leaderboards can be set up by changing the index, but this may cause performance issues if overused.

`/track set leaderboard [TRACK] [INDEX]`
## Grid 
This is the location of grid spots, where players teleport to when a heat is loaded. 

`/track set grid [TRACK] [INDEX]`
## Qualification Grid
These are optional, but if used, players will be teleported to one when a qualification heat is loaded.

`/track set qualygrid [TRACK] [INDEX]`

# Track Settings
## Track Name
The name of the track is used in the `/tt` menu and `/tt [TRACK]`.

`/track set name [OLDNAME] [NEWNAME]` 
## Track Owners
The owners of a track will have their name displayed with the track in the track menus. 

`/track set owner [TRACK] [PLAYER]` 
## Track Contributors
Track contributors can have their name added to the track. No special permissions are granted to them. There may be multiple contributors per track.

`/track set contributors add [TRACK] [PLAYER]`
`/track set contributors remove [TRACK] [PLAYER]`
## Track Open State
If a track is open, any player can teleport and drive on it, otherwise only admins can teleport to it. Admins can use `/track override` to drive on closed tracks with a timer.

`/track set open [true|false] [TRACK]` *Default Value = false*
## Track Mode
A track will either be in the `timetrial` or `race` mode. By default, a track is set to timetrail mode. Switching it to race mode will disallow players' timers from starting during timetrails

`/track set mode [timetrail|race] [TRACK]` *Default Value = timetrail*

## OpenBoatUtils Mode
A track can be set to have a boatutils mode. If the driver has the [OpenBoatUtils](https://github.com/o7Moon/OpenBoatUtils) mod, they will receive a new mode set by the track.

`/track set boatutils [MODE] [TRACK]` *Default Value = vanilla*
## Finish Tp
When a driver has finished a finals heat, they will be teleported to a finish tp location.

To set a specific position teleport (eg. Podium): `/track set finishtp <position>`

To set a teleport for non specific finishers (eg. Non-Podium): `/track set finishtp`
## GUI Item
In the `/tt` menu, each track has an associated item. When changing this, you must hold the item in your hand which you want to set the gui item as.

`/track set gui [TRACK]`
## Track Weight
Tracks with higher weights will appear at the start of the tt menu. 

`/track set weight [TRACK] [WEIGHT]` *Default Value = 100*

## Track Tags
Tags are used by the Track Menu to filter tracks.

`/track set tag [TRACK] [+|-] [TAG]`

## Track Options
Learn about track options [here](https://github.com/Makkuusen/TimingSystem/wiki/Track-Options)

***

> This is a slightly outdated [video](https://youtu.be/FAjePtiJvEM) if you need some help. Otherwise you can ask for [support](https://discord.boatlabs.net/) in the BoatLabs discord server.