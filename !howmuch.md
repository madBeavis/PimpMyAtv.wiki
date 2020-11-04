WIP

# Foreward
People often ask how much area a worker can cover for various modes.  Due to the many factors, there is no definitive answer, but you can help determine if you are good enough with a little knowledge.  This guide will also assume you are not running the quest enhancer on pogodroid.  I will use freedom units instead of metric.  Basic grep commands are given, you can feel free to learn and expand upon them further yourself, I am only pointing you in a good direction to get started.

# Pokestops
For quests, assume 50-60 pokestops spun and subsequent quests obtained per hour per device.  A dense downtown area will have more quests obtained per hour than a sparse suburban to rural area due to higher proportion of transit times and subsequent cooldowns.

Starting with the low end of 50 quests per hour.  So if you have 600 quests, you will need roughly 12 questing hours to complete.  Say you want quests to start at 2am and finish by 4 - that is 2hrs time.  You will need roughly 6 questers.

# Raids / Invasions
You will have to experiment, but it will be likely on the order of many square miles.  Your mon scanners will likely be getting the eggs, raids and invasions before your raid worker gets them.  So observe your discord alerts and if you like the times, leave the area the same size.  If it is too slow, shrink the area and/or remove outlier gym(s) that cause higher wait time for data.

# Monsters
This quide considers mon_mitm mostly.  This will do the bulk of your iv work.  If you do iv_mitm, you will have to play them until you get the times from initial contact by mon_mitm worker that kicked an iv inspection to the iv_mitm list to when it is followed up by the iv_mitm worker getting ivs.

Mon areas that are not covered well can be changed by reducing area covered and/or adding more workers.  Also consider your shape when using PrioQ, as transit time for a half square mile area shaped like a square will be less than a half square mile area that is a long sliver.

For lap mode of mons, I consider it the mode where one prioritizes quantity of mons over quality, i.e. less mons with higher remaining times for spawns you get with PrioQ.  Basically you want your route to be completed in less than 30min, as that is the shortest spawn time.  You can find it by issuing the following command (or some variation there of) in the MAD/logs directory: `grep "reached the first spot again" LogFileName`.

For PrioQ, you will have to watch discord alerts for times and the logs for the data.  If you alert times aren't near 30 or 60 minutes, consider the prior methods of area and worker modification.  Instead of watching the log files, you can issue the following command (or a variant there of) `grep "AreaNameToQuery.*skipped" LogFileName`.