In TimingSystem each track has a list of single character options that changes some behaviour.

Options can be added by `/t options <track> +/-flag(s)`. Real examples below.

```
/t options Newbie +b
/t options Newbie +bcir
/t options Newbie -bc.
```

***

List of track options and what they do.

#### General:

* c = When hitting a reset region during timetrial, you get placed at your last acquired checkpoint instead of resetting your run from the start. 
* p = Disallows the use of any potion while on the track. Mostly used in parkours to prevent potions from affecting the run.
* t = Disallows using Riptide with a trident. Mostly used to prevent the use of tridents to cheat during parkour or elytra maps.

#### Boat:

*  b = Makes the timer stop when leaving a vehicle during a timetrial. Option is default for all boat tracks. Used to avoid cheating by leaving boat and getting a new one.
*  r = Enables BoatUtils stepup function. Used to go up blocks without water elevators and is usually added to rally tracks.
*  i = Enables BoatUtils slippery function. Used to go on any block, just like it was ice.

#### Parkour:

*  e = Disallow the use of elytras. Used on parkour maps to prevent cheating.
*  s = Disallows the use of Soul Speed enchant on boots. Used to prevent cheating in parkours built with soul sand to slow you down.

#### Elytra:

* g = Forces a player to glide with an elytra. Landing or in any way stop gliding will invalidate your timetrial run. Used on elytra maps to make sure people don't put down their feet when it is not allowed.







