# Setting up an event

## General Event Flow

1. Create an event.
1. Set track for the event.
1. Create rounds. (e.g. Qualification round, Final round)
1. Start the event.
1. For each round.
    1. create heats.
    1. setup heats.
    1. For each heat.
        1. load heat. (Wait for the scoreboard to disappear before loading new heats)
        1. start heat.
        1. if heat is not automatically finished, finish heat.
    1. When all heats are finished, finish round.
1. When all rounds are finished, finish event.

## Event commands
* Create an event /event create <name>
* Set a track /event set track <track>
* Select an event /event select
* Spectate an event /event spectate <event>
* Start an event /event start

## Rounds commands
* Create a round /round create <round type>
* Finish round /round finish
* Get round results /round results <round>
* Get round list /round

## Heats
* Create a heat /heat create <heat type>
* Heat settings:
    * Set laps /heat set laps <laps> <heat>
    * Set pits /heat set pits <pits> <heat>
    * Set start delay /heat set startdelay <delay h/m/s> <heat>
    * Set time limit /heat set timelimit <time h/m/s> <heat>
    * Set max drivers /heat set maxdrivers <num> <heat>
    * Set driver pos /heat set driverposition <driver> <pos> <heat>
* Add drivers /heat add <player> <heat>
* Load heat (setup grid) /heat load <heat>
* Start heat /heat start <heat>
*  Reset heat grid /heat reset <heat>
*  Disqualify/remove a driver /heat delete driver <driver> <heat>
*  Self disqualify /heat quit
*  Finish heat (not always necessary) /heat finish <heat>
*  Get heat results /heat results <heat>
*  Get list of heats /heat list


## Example event

This is how you would create and event with a round of qualification and a final heat.

/event create <name>

/event set track <trackname>

/round create QUALIFYING

/round create FINAL

/event start

/heat create R1-QUALIFYING

/heat create R2-FINAL

(Set the qualifying heat to last 2 minutes)

/heat set timelimit 2m R1Q1

Repeat this for all drivers you want to add.

/heat add <driver> R1Q1

/heat load R1Q1

If you for any reason need to cancel the heat when it is either loaded or started, do /heat reset. Then you can do /heat load again.

/heat start R1Q1

Wait for everyone to finish or do /heat finish R1Q1 to force finish the heat.

/round finish

Set laps to 10 and pits to 1.

/heat set laps 10 R2F1

/heat set pits 1 R2F1

/heat load R2F1

/heat start R2F1r

Wait for everyone to finish or do /heat finish R2F1 to force finish the heat.

/round finish

/event finish








