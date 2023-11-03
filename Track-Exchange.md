# Track Exchange
Track Exchange (or Track Stealing) is a feature which allows one to migrate tracks from one server/world to another via the use of `.zip` files.

⚠️ **It is important to note that TrackExchange is not a stable feature and should be used with caution.**

## Using TrackExchange
### Creating a TrackExchange Track (Export):
A TrackExchange Track can be created for export purposes. You should have a WorldEdit selection of the entire track and be standing in a position where the track will be pasted from before running the create command:

`/trackexchange copy <track>` OR `/trackexchange cut <track>` (COPY and CUT work similarly to WorldEdit schematics)

*It is not required to have a WorldEdit selection to create a TrackExchange track.*

After running the command, a .zip file will be created as `/plugins/timingsystem/tracks/<track>.zip`

### Creating a Track from TrackExchange (Import):
:warning: **Track Imports cannot be undone!**

Tracks can only be imported from a .zip file in the `/plugins/timingsystem/tracks/` directory. Running the following command will paste the track to your current location:

`/trackexchange paste <file> [newname]`

- The `<file>` argument is case sensitive and should be the name of the file (adding `.zip` to the end is optional).
- The `[newname]` argument is optional and will be the name of the track when it is pasted in.