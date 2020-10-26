# Foreward

Walkers are the orders you give a device on how to operate.  They can do many things over the course of a day.  But they can be easily messed up, so I have written up a quick guide on how I setup my walkers that are involved in questing.  The remainder of devices on main instance are mon-mitm from 00:00-23:59 on coords using PrioQ.

Ever see the movie 50 First Dates?  As much as I hate to admit watching a chickflick, I liked it.  Walkers are best to be treated like someone with zero recall of what happened the day prior once they go to sleep.  If you haven't seen the movie, treat them like your stupidest cousin when setting out their day, keep the orders simple, in order of time, concise and explicit.

There are probably other ways to accomplish what I have set forth here.  I like the KISS principle to get data obtained I want/need with the least amount of work on my end.  My thinking may evolve over time and I will keep things up to date.

# Things to avoid

There are a few things that trip up people repeatedly and generally should be avoided.  Some have no problems, they are the exception.

1. Do not cross midnite, such as have a period of 23:00-01:00.  This is one things that many people having issues with walkers insist on doing.  Just like chubby chasers, you have a friend that chooses to do it, even though it flies in the face of reason and common sense.  They only make good wingmen, don't be that guy.
1. A busy worker is a happy worker, make sure they always have something to do
1. Start your walker's day at 00:00
1. End you walker's day at 23:59
1. Avoid the explicit idle mode, historically sometimes it works, sometimes it doesn't.  Better to just have them do invasions or mons.
1. Basically, treat them like your retarded cousin.  Outsmarting him doesn't work, so keep things simple.
1. I don't repeat areas in walker areas.  I make up dummy ones that are exact copies for areas if you need to do such.

# An example walker scenario

It is probably easiest to start with an example from my quest scanning walkers.  Let's just say I run 8 walkers to scan quests, starting with suburb/outer areas for an hour starting at 1am, move to inner areas until quests starting at 2am and monsters the remainder of the day.

Workers:
1. 8 workers for quests

Areas:
1. Suburb 1, 2, 3 & 4 - S1 to S4
1. Inner areas (main parts of town proper) 1, 2, 3, 4 & 5 - I1 to I5

Walker areas:
1. All set to coords

The general entries and rational are as follows:

1. 00:00-01:00  I stage up my workers with a raid/invasion area in the suburb that they will scan stops in the next walkerarea.
   1. I was having trouble with quests not getting done before 2am when starting transitting to area at 1am.  I determined from watching the worker that they were wasting much time with cooldowns (wait time before interaction to spin stop) when going to the area.
   1. I don't give two shits about the data coming from this entry and the cooldown must be respected, so I choose to waste the time doing nothing that harms the data procurement.
   1. Set them to raid mode with stops to just collect invasion info
1. 01:00-02:00  Workers 1 & 2 are assigned to area S1, workers 3 & 4 are assigned to area S2 and the others are assigned in similar manner.
   1. They scan quests in outer areas for this time period.  As they are outer areas, I don't care about redundancy nor would it work well for transitting and subsequent cooldowns, one set of work by two workers in each area is enough to satisfy my requirements.
   2. I also do the outer areas first so that quests that I care less about end up at the top of the Discord channel.
2. 01:20-02:00  Return workers to main town, set to raid/invasion in order to keep them busy and chew up cooldowns so they can start quests at 2am sharp
3. 02:00-18:00  Workers are spread out, with 3 areas getting two workers and two getting one
   1. First things you notice is the time range, this does cause a slowdown if restarting mad and the quest completion get checked again, but also allows me to just stop MAD, empty trs_quest table, empty trs_status and restart MAD to do quick rescan of quests whenever events switch.
4. 02:00-18:00  Repeat x4 for all inner areas
   1. See below for a more visual representation
   1. This adds redundancy, i.e. if i lose a device, the others will eventually get to it and cover it
   1. If there is a problem with a stop (like when we first got invasions) another worker will hopefully pass over it later and have no issue
5. 03:00-23:59  Once quests have all finished for inner areas, the walker will go to scan monsters until the end of the day at 23:59

Specific walkers:
* Walker #1
  * 00:00-01:00  Area S1 dummy staging
  * 01:00-02:00  Area S1 doing quests
  * 01:20-02:00  Area I1-5 doing raids/invasions
  * 02:00-18:00  Area I1 doing quests
  * 02:00-18:00  Area I2 doing quests
  * 02:00-18:00  Area I3 doing quests
  * 02:00-18:00  Area I4 doing quests
  * 02:00-18:00  Area I5 doing quests
  * 03:00-23:59  Scanning mons
* Walker #2
  * 00:00-01:00  Area S1 dummy staging
  * 01:00-02:00  Area S1 doing quests
  * 01:20-02:00  Area I1-5 doing raids/invasions
  * 02:00-18:00  Area I1 doing quests
  * 02:00-18:00  Area I2 doing quests
  * 02:00-18:00  Area I3 doing quests
  * 02:00-18:00  Area I4 doing quests
  * 02:00-18:00  Area I5 doing quests
  * 03:00-23:59  Scanning mons
* Walker #3
  * 00:00-01:00  Area S2 dummy staging
  * 01:00-02:00  Area S2 doing quests
  * 01:20-02:00  Area I1-5 doing raids/invasions
  * 02:00-18:00  Area I2 doing quests
  * 02:00-18:00  Area I3 doing quests
  * 02:00-18:00  Area I4 doing quests
  * 02:00-18:00  Area I5 doing quests
  * 02:00-18:00  Area I1 doing quests
  * 03:00-23:59  Scanning mons
* Walker #4
  * 00:00-01:00  Area S2 dummy staging
  * 01:00-02:00  Area S2 doing quests
  * 01:20-02:00  Area I1-5 doing raids/invasions
  * 02:00-18:00  Area I2 doing quests
  * 02:00-18:00  Area I3 doing quests
  * 02:00-18:00  Area I4 doing quests
  * 02:00-18:00  Area I5 doing quests
  * 02:00-18:00  Area I1 doing quests
  * 03:00-23:59  Scanning mons
* Walker #5
  * 00:00-01:00  Area S3 dummy staging
  * 01:00-02:00  Area S3 doing quests
  * 01:20-02:00  Area I1-5 doing raids/invasions
  * 02:00-18:00  Area I3 doing quests
  * 02:00-18:00  Area I4 doing quests
  * 02:00-18:00  Area I5 doing quests
  * 02:00-18:00  Area I1 doing quests
  * 02:00-18:00  Area I2 doing quests
  * 03:00-23:59  Scanning mons
* Walker #6
  * 00:00-01:00  Area S3 dummy staging
  * 01:00-02:00  Area S3 doing quests
  * 01:20-02:00  Area I1-5 doing raids/invasions
  * 02:00-18:00  Area I3 doing quests
  * 02:00-18:00  Area I4 doing quests
  * 02:00-18:00  Area I5 doing quests
  * 02:00-18:00  Area I1 doing quests
  * 02:00-18:00  Area I2 doing quests
  * 03:00-23:59  Scanning mons
* Walker #7
  * 00:00-01:00  Area S4 dummy staging
  * 01:00-02:00  Area S4 doing quests
  * 01:20-02:00  Area I1-5 doing raids/invasions
  * 02:00-18:00  Area I4 doing quests
  * 02:00-18:00  Area I5 doing quests
  * 02:00-18:00  Area I1 doing quests
  * 02:00-18:00  Area I2 doing quests
  * 02:00-18:00  Area I3 doing quests
  * 03:00-23:59  Scanning mons
* Walker #8
  * 00:00-01:00  Area S4 dummy staging
  * 01:00-02:00  Area S4 doing quests
  * 01:20-02:00  Area I1-5 doing raids/invasions
  * 02:00-18:00  Area I5 doing quests
  * 02:00-18:00  Area I1 doing quests
  * 02:00-18:00  Area I2 doing quests
  * 02:00-18:00  Area I3 doing quests
  * 02:00-18:00  Area I4 doing quests
  * 03:00-23:59  Scanning mons