# Foreword

MAD is capable of being run in multiple instances.  There may even be reasons that you would want to use multiple instances.  I run several instances, one for my main tasks in my local town, a second for leveling in NYC, a third custom instance and will be adding a fourth to cover another town.

Others often run a separate instance when they reach 50 or so devices they invariably encounter MITM problems, which is hard for me to say if it can be assigned to a weak VPS, db tuning, MAD issue, python isse and/or setup.  I run on actual hardware with no VM with a fast NVME ssd on a tuned db.  I would really like to see how many devices I could run, but good luck procuring devices and my internet is too weak.

# Setup

There is a variety of ways to setup a multiple instance.  You can run from the same directory with a different config file by specifying the config file from the command line.  You can run the same or different instance ID if you share the db.  You can run from a different MAD directory.  You can use the same or a different database.  Of course, don't forget your venv fun.

The following list outlines the above with benefits and detractions.  This is from my perspective, so may not apply to you.

* Same MAD directory and different config
  * `+` Easy setup
  * `+` or `-` No isolation of setups
  * `+` Same values in config
* Different MAD directory
  * `+` Can run different versions of MAD
  * `+` Update of one instance doesn't require restart of the other
  * `-` More space taken up by MAD
  * `-` More things to maintain
* Same database
  * `+` Can share fences, areas, etc if setup on same instance ID in MAD
  * `-` On maps, users can see other areas
* Different database
  * `+` Limit data you have to query for maps
  * `+` Completely isolated between instances
  * `-` More to maintain
  * `-` Can't share fences, areas, etc

# Leveling Instance

My first multiple instance of MAD was to create a leveling instance.  I utilized a different directory and separate database.  At one point, I had 60k+ stops as I was leveling in different areas, didn't make sense to clutter up my main instance with all those stops.  My users didn't need to know all the stops in Paris and London, nor did the db need to cull through all the extra stops to query my 600 local stops to present the data for a map.  I also didn't want to see all the areas from around the world when editing my local stuff on my main instance.

The enemy of fast leveling is backtracking.  It is faster to blow through the stops in order on the calculated route than to go back to pickup ones that were missed for whatever reason and waiting for cooldowns to spin stops that are spread out.  So it is up to us to just let the leveling instance do its own thing without being affected by your main instance.  Nor did I want my leveling instance to bother my main instance when I change walker settings.

# Custom instances

My custom instance is based off MAD code and db schema that is over a year old.  Obviously this requires a separate install directory and a different db.  It runs well enough and takes too much work to update, so I keep things as they are, why fix what isn't broke.  When I do update, it is only a snapshot in time, mainline MAD may evolve along with the db schema.

# Moving devices between instances

Obviously one needs to create the device in MAD and update pd/rgc on devices.  It is as simple as editing pd and rgc values.  But some like to do jobs, so find one [here](https://discord.com/channels/465247740553592832/590787129458688000/749764532586414090).