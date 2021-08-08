# Foreword

MAD is capable of being run in multiple instances.  There may even be reasons that you would want to use multiple instances.  I run several instances, one for my main tasks in my local town, a second for leveling in NYC, a third custom instance and will be adding a fourth to cover another town.

Others often run a separate instance when they reach 50 or so devices they invariably encounter MITM problems, which is hard for me to say if it can be assigned to a weak VPS, db tuning, MAD issue, python isse and/or setup.  I run on actual hardware with no VM with a fast NVME ssd on a tuned db.  I would really like to see how many devices I could run, but good luck procuring devices and my internet is too weak.

# Setup

There is a variety of ways to setup a multiple instance.  You can run a second from the same MAD directory and use the same config file.  You can run from the same directory with a different config file.  You can run from a different MAD directory.  You can use the same or a different database.  Of course, don't forget your venv fun.

The following list outlines the above with benefits and detractions.  This is from my perspective, so may not apply to you.

* Same MAD directory and same config
  * `+` Easy setup
  * `+` or `-` No isolation of setups
  * `-` Same values in config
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
  * `+` Can share fences, areas, etc
  * `-` On maps, users can see other areas
* Different database
  * `+` Limit data you have to query for maps
  * `+` Completely isolated between instances
  * `-` More to maintain
  * `-` Can't share fences, areas, etc

# Leveling Instance

My first multple instance of MAD was to create a leveling instance.  