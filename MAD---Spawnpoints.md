# Foreward

Finding spawnpoints is a critical part of having a useful setup utilizing PrioQ monster scanning method.  This is written as a quick guide to help newer folks get up and running efficiently.  The guide assumes you know the basics of geofences, areas, devices and walkers.

# General Information

For normal day to day outside of events, spawnpoints are fixed.  Monsters will spawn at the place and at the same time all day and night.  If you find a monster at the corner down the street spawning at 15 minutes after the hour and lasting for 30 minutes, it will repeat that process each hour.

Spawnpoints are fairly static.  New pokestops will add spawnpoints, but it may take a while.  Some seem to be added on a random basis.  Community day will add new spawnpoints.  Certain events, like the feature hour, will add spawnpoints.  There was also the great spawn change that happened in late 2019.  Handling event spawns is up to your discretion, whether you delete event ones through sql , restore standard spawnpoints or retain/backup for later use.  Either way, it is recommended to make regular backups of normal spawnpoints.

Spawnpoints on the Madmin map are colored as follows:
1. Green - active spawnspoint with known end time
2. Blue - inactive spawnspoint with known end time
3. Red - spawnspoint without known end time

# Initialization Theory

Given that spawns last 30 and 60 minutes, a perfect initialization of an area would to have a worker at a spot at the top of the hour, 20 minutes of the hour and 40 minutes of the hour.  Since this is not possible, workable solutions need to be explored.

A separate instance might be too extreme, but efficient initializing can be done on you main instance if done with care.  What can mess up your initialization?  Anything that reloads settings, whether it be another init finishing, re-calculating a route, pressing the "Apply Settings" button or restarting MAD.

You begin with a geofence assigned to an area.  For smaller ones, say 1/4 square mile, I use one worker.  For larger ones, I use two workers to ensure good coverage.  If your init area seems surprisingly blank at the end, particularly if you know spawns should be there from real life visits, another worker may help.  The idea is to have it make several passes over spot in hopes that it gets a good sampling of times in regards to the minutes of the hour.  Basically, you don't want to have any gaps greater than 30 minutes.  I usually set 20 rounds and let it run over night.  When I wake up, it is done or completed well enough to move onto the next step.  I then setup the areas to narrow down spawnpoints.

Basically, there is no definative answer to how many rounds you need.  It will likely take more than you want or like.  Different areas require different amounts, such as an area with clustered spawns may get by with less than an area with well distributed spawns.  The former could work better as when you start the process to determine end times, the missed spawn points will be found as they are near ones MAD is already examining.  Well distributed spawns can't rely on nearby spawns that are known prior, so more rounds.

# Determining endtimes

 In lap mode, you will need end times to know how much is left when a worker happens upon spawns.  In order for PrioQ to work efficiently, MAD needs to find know when the spawnpoint becomes active.  In order to do this, it needs to know how long the spawnpoint is active and when it ends.  The endtime data is only available in the last 90 seconds of the spawn, often referred to as TTH (time till hidden).

After you have initialized an area and having "coords_spawns_known" set to false, MAD will make a route to determine end times.  As the account(s) move through the route, they get the pokemon proto data and hopefully get the end times as they travel through the route.

This is where having multiple accounts to throw at things help.  Think of it like a roulette wheel.  You pick a number and hope the ball lands on it.  Throw more accounts on it, you get more chances to get a ball on your number.

As the account(s) move through the area, they will eventually get the end times.  Monitor with the Madmin map.  When all the spawnpoints in a circle are blue or green, recalculate the route (your call on how many you let it get complete).  This will cut down on the points in the route, since you already have known data and don't need to waste time checking there.  Rinse and repeat until you get them all.

# Intializing and finding end points multiple areas with multiple workers

You can do multiple areas at once, one just has to be aware of the caveats.  I have initialized more than a handful at once.  Some would disagree it is a good idea, but it works for me.

I made the decision to dump and redo all the spawnspoints in town during early Februrary 2020.  Lets just say I did 5 areas at a time for the sake of easy math.  I used up to 16 workers, but will use 15 as an example.

Do note that quickest area to finish init will re-calc the route to one that finds end times, causing the longer ones to restart initialization.  Is it a big deal?  I am lazy, so I set init rounds to 20 and just let them run over night.

For initialization, I put all the areas into one walker and put the walker on 15 devices.  Each walker area had a max walker value of 3 (15/5=3).  I let them run over night, some had finished init, some had not.  Assuming there had been sufficient passes, I killed MAD and put it into configmode.  I took init off all the 5 areas and removed the max walker limit. I truncated trs_spawn table to clear their status and started up MAD again.

From here, the principles are outlined as above for narrowing down end times.  Once the first area is done, the workers just spill over and start working on the next.  Just keep re-calcing routes when end times are found until you are done.

# Directing workers

Sometimes spawnpoints will show up, they may have missed them on initialization or spawnpoints are added to the game.  Instead of redoing initialization, simply have a spare worker find the end times.  I will do this process whenever I can pull a worker off its normal route, such as going to bed.

On the madmin map, there is a little icon at the bottom right, click on it.  With the crosshairs, click on the spawnpoint that is red or center it on multiple ones.  A dialog will show, select a worker and set the time to 3600 seconds (1 hour).  This will move a worker there and sit it on the spot for an hour, which will find the end time for the spawnpoints.

Let things set for the hour.  Don't apply settings, as this seems to reset the worker and put it back to its original task.  If the spawnpoint in question turns blue or green, move it to the next red one.
This technique can also be used to speed up finding spawnpoints over multiple areas.  Say area A has 5 positions in the route trying to find end times.  If you have workers that have spilled over to other area B & C, you can take them and place on the positions, allowing you to find the spawn end times in just one hour versus who knows how long if left to their own devices.

How does one know that workers have been assigned properly?  Mad does not update location of the worker when they have assigned.  They are left at the spot along their original route and will not move.  You can also feel free to scrcpy into the device if you know what the location looks like.

# Scan modes

There are two modes for doing mon_mitm scanning.  Both involve having the area setting of "coords_spawns_known" set to true and "init" to false.  The following is a rudimentary explanation for beginners.

The first mode is what I would call laps or rounds. MAD generates a route to scan all the spawn points in an area and just follows it.  This is set by having "delay_after_prio_event" set to empty.   Assuming you have indeed found all the spawnpoints, I don't really see a point to this mode.  You will only get spawns as it passes, which yields less than optimal amounts of time to reach the spawn before they expire.  This mode will work if you don't have end times for all the spawns, it doesn't care, it will just make laps around the route.

The second is called PrioQ.  This MAD analyzes the spawn times in the area and makes a route to hit them just after the spawn starts.  You engage the PrioQ mode by setting "delay_after_prio_event" to say 30 seconds and "starve_route" to true.  In order for it to work properly, you should know a vast majority or all of the end times for spawns in the area.  The main benefit of this mode that it will yield much longer times for the spawns being active.  One downside that PrioQ has is that in the process of bouncing around you may need to have another worker in the area to ameliorate the errors that the MAD console will show when it can't reach a spawn within the given setup parameters.  The settings beyond the aforementioned ones are described below - if you don't know, accept the defaults.  First place is to watch the logs, if you get lots of yellow skipped warnings, you can change your values, adjust your fence or throw another worker at the existing area.

* delay_after_prio_event -- how long after the event, whether it is a raid hatch or monster spawn, that MAD sends a worker to collect the data.  This is in seconds.
* priority_queue_clustering_timedelta -- what time window will MAD use to cluster events.  Say a monster spawns at 00:001 and one right next to it at 00:04, you would have to have a cluster of ~180 seconds so that MAD will make just one trip to the spot to get both monster spawns at once instead of making two jumps to get the two spawns.