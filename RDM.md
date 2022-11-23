# Foreward

This document describes random and not so random musings and such involving RDM.   I also fracking despise doing route calculations, so I wanted automagically generated routes.  I can understand fetishes, but like feet, route generation is one that confounds me but I do respect folks predilections and idiosyncrasies in pursuit of odd things as long as one doesn't hurt others.

# Findy Pokemon

Findy pokemon is a mode that I wrote for RDM to find TTH of spawnpoints with minimal interaction.  You set it up with a geofence that you are interested in finding TTH for spawnpoints.  You then throw devices at it.  The code queries the database for your area for spawnpoints that have a null TTH.  It then makes a list, sending devices to the coordinates and when it runs out of coords it goes back to the start.  In a quick attempt to increase the chance of finding TTH for spawnpoints, it requeries the databaes every 5min, which will drop out spawnpoints with found TTH and also keeps devices working over the start of the list, instead of the whole list, which should maximize the chance of finding TTH as it iterates over points towards the front of the list.

You will have to initialized the geofence area prior to running findy.  A good initialization would be 4 passes across an area.  I typically points a pile of devices at an area and let it go overnight.  In practice 2 will work, assuming that spawnpoints are clustered.  If they are clustered, when findy goes to a spot and finds new spawnpoints, it will work them into the data list on the next requery.  If one did a quick initializations, do not be surprised if the amount of data points increase initially.

The following are some tuning points.  You need to find how many seconds it takes for the devices to get data from a point.  I use Atlas, so adb shell into it and cat /data/local/tmp/atlas.log and it will tell you the time.  My system is at 3 seconds per hop.  Knowing that TTH is only propogated in the last 90 seconds of a spawn, having one device one 30 points will find TTH in a rapid manner.  So for starting an area, I would assign enough devices to give 50 points per monsters if you are able to monitor and reassign devices for efficient use as the unknown TTH goes down.  If you are running findy over night, I would utilize a large area that won't run out of points to interrogate prior to you waking up.

The following are future considerations.  I am not a micro-optimization person, I seek maximum benefit from minimum work.
1. I could make the case for very rudimentary clustering.  I would take the point found on the query from the db.  From then, I would make circles 65m away from the point, with the first at noon, the second at 1:30, the third at 3:00 and so on.  Then run the points from the db and see which one covers the most points, then put that into the list that findy utilizes.
2. Limit the working list based off how many devices and spawns one has in the area.  For overnight, I would put my pile of devices onto once massive area.  Findy would still query the db to get the full list, but only put 50*device count into the working list.
3. Configuration options for tuning to your particular situation.  This doesn't seem to be a RDM paradigm, but I like to give folks choices to better suit their situation than my use case.  But with power to change values comes the responsibility to know ramifications of such changes.
4. Determine a way to integrate 60 minute timers.  In practice, I have observed them getting found with 35+ min timers.
5. Smarter determination of spawn times instead of just running over points over and over until TTH is found.  I could envision it where linked data in a list for minutes in the hour for each spawn is maintained.  When a device has visited the spot and not seen a monster there, it puts data into the linked list that it has visited that spot in that minute.  When the minute changes, it starts at the beginning of the list, checking each data point that has not been visited in that minute.  For this to work, I would have to utilize some swift caching code that can be serialized and/or put into db to persist across start/stops of RDM.

# Jumpy Pokemon

This mode was designed to yield 28+ minute timers if one has it setup properly and assigns enough devices.  I do not spoof, so I have to drive to spawns, therefore I require good timers.  Circle modes are good for some, such as those that are device poor (want more spawns per device) and don't mind 20min timers.

I layed out my setup as follows.  I layed out fences and fired up jumpy at it.  This will tell you how many spawns you have for the area.  Given that Atlas takes 3 seconds per hop for me, I can do 1200 an hour assuming they are perfectly spaced.  Since this is not necessarily true, I assign one device per 1k spawnpoints.  This will yield 28+ minute timers for 30 minute spawnpoints.  60 minute spawnpoints are not considered such, as I am not aware the RDM monitors or determines such.  Of course, do a good initialization for the area, as this mode will visit spots at specific times and may not randomly find TTH for points in the geofence that are missing TTH.

The following are future considerations.  I am not a micro-optimization person, I seek maximum benefit from minimum work.
1. Some basic form of clustering.  I rely on raw speed of Atlas and a simple list to cover more ground and collect more data than competitors.
2. Add capacity to RDM for 60 minute spawns.
3. Configuration options for tuning to your particular situation.  This doesn't seem to be a RDM paradigm, but I like to give folks choices to better suit their situation than my use case.  But with power to change values comes the responsibility to know ramifications of such changes.

# V2

Jumpy
1. add field to spawnpoint table to track more information, in this case it will be spawn time info so that rdm can determine which spawns are 30min and 60min.  this is not automatic nor would it work well using findy to determine, some would get done during init and remainders would be found using a route (so that visits to spawn would happen at various times through the hour).  the data size will be larger than i need to use for my purposes, so others can use it in the future.  simple bit field.
1. exclude fence.  as i don't believe the code for storing fences can store names, i will use the convention of fence 1 and include and fence 2 as exclude.
1. add config values:
   1. default lat/lon in case something gets wonky.  i would use coords of some piece of human garbage that i don't like, so it would look like they are the one scanning
   1. make it so query to get points uses last_seen field, will default to 7200min.  in case you have event points in db, they would not be included in the data for jumps
   1. set how often the db is requeried
   1. set minimum spawn time, will default to 25min.  anything less, i think you should use routes.
   1. set time on how close the algorithm will get to calculated spawn time, ie buffer time, defaults to 20sec.  this is to avoid overrunning spawn times
   1. set how long algorithm sleeps when it gets to close to the buffer time, defaults to 10sec.  if it gets close, the mode will sleep for that time to backoff overrunning the actual spawn time

Findy
1. a created field will be added to spawnpoints table, to use in findy and also help user know when spot was created
1. allow user to set how often to requery the db, defaults to 600sec
1. upon requery, findy will only add in spots that were created since the instance started.  this will hopefully lessen hammering of db and gc
1. tracks visits per minute for spot to not waste hops on visiting spawns it has already seen in that minute.  say a worker shows up between 0-1 min, it will store that so that it will not visit again.  and so on.  not planning on caching this value, so you restart the instance you lose such data
1. provide a method for user to sort data how they please, with it defaulting to random (aka shotgun).  the user can tune the way they want to sort the data to control how it works.  this will only be done for the first query upon instance startup.
   1. none - just take the data from db without any sorting.  the data should be in the order they were found, but could change after a re-index.  after indexing, i can't predict
   1. random - default method, ie shotgun blast.  the data will come from sql server in random order, so workers will hop all over the place and spread out the work and the geofence
   1. created - sort data by created
   1. lastSeen - sort data by lastSeen
   1. latitude, longitude, latlon, lonlat - self explanatory
   1. id - should be the same as created, just providing more options to sort
1. other config values
   1. requery frequency
   1. max query count - how many points you want db to feed the algorithm.  no point having 10k points if you have 1 worker.  for my 100 atv, they can see 30 spots in 90sec (tth window), so 3k/90sec for my 100atv.  so will default to 10k.