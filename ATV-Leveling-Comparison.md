# Foreward

Not much hard data exists to quantify how well ATVs perform against each other, so I decided to at least make an attempt to quantify it.  For the comparison, I have the following ATVs:

1. x96 mini
   1. s905w cpu
   1. 2gb/16gb
   1. residing in my computer case build but disabled relay control
2. Tannix tx9s
   1. s912 cpu
   1. 2gb/8gb
   1. in case, set vertically on the top of my computer case build to provide airflow to reduce cpu temps
3. U2C
   1. s912 cpu
   1. 3gb/16gb
   1. in case, set on top of computer case build

***

# Leveling area

I was needing to make some new accounts for new devices, so I figured why not test them leveling up.  Hard to compare devices in much other than stability when they reside in the suburban hell that mine spend most of their time.

So I setup 1x U2C and 3x tx9s to leveling in some of the well known leveling cities.  I only run calculated route runs in London, Tokyo, Paris and New York. After a day, I checked on their progress and to my surprise, the tx9s in NYC was already about level 27.5.  An event was on, so lucky eggs lasted for 1 hour each and you can actually stack them.  I loaded up all the eggs and let them run until they reached 30.

***

# MAD setup

I run a seperate instance of MAD for leveling with a separate database.  Instances of MAD are run locally on an i7-8750h laptop with 16gb ram and 500gb WB Black NVME ssd.  ATV rom 1.2.7 with current PD and RGC.  MAD was git pulled prior to start of the run and not started.  My intention was to not stop MAD during the runs or do anything that would slow things down.

Walker setup was fairly standard.  It only takes 5 areas to reach 30 on my NYC setup.  Only change I made from normal was setting the walkerarea to rounds of 1.  I wanted to minimize backtracking for any missed stops.

***

# Comparison of the s912

The second and third rounds were comparing actual device to device.  I create the exact same walkers for NYC for the 4 devices and fired them off.  The first round was won by the U2C and second round was won by the tx9s.  No decisive wins, less than a hundred stops difference.

***

# s912 vs s905w

For the next test, I wanted to see how the standard and recommended s905w based x96 mini compared to the s912 variants.  I created several more walkers for NYC, this time I was running 1x x96mini, 1x U2C and 6x tx9s.  My other U2C hadn't arrived yet and I didn't to pull any more x96 mini off their normal jobs.  For these runs, I didn't pop any eggs to keep things cleaner.

I fired things up and let them run.  The following is tables for various times during the run.  I was coming off working nights, so sleep made more sense than times of even intervals, so it is what it is at this point.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/LevelingRace/0325.jpg)

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/LevelingRace/1200.jpg)

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/LevelingRace/1700.jpg)

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/LevelingRace/2850.jpg)

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/LevelingRace/3650.jpg)

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/LevelingRace/4600.jpg)

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/LevelingRace/4700.jpg)

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/LevelingRace/4800.jpg)

