# Foreward

Walkers are the orders you give a device on how to operate.  They can do many things over the course of a day.  But they can be easily messed up, so I have written a quick tutorial on setting them up.  Treat them like your stupidest cousin when setting out their day, keep it simple and explicit.

# Things to avoid

There are a few things that trip up people repeatedly and generally should be avoided, although some have had no issues.

1. Do not cross midnite, such as have a period of 23:00-01:00.  This is one things that many people having issues with walkers insist on doing.  Just like chubby chasers, you have a friend that chooses to do it, even though it flies in the face of reason and common sense.  They only make good wingmen, don't be that guy.
2. Start your walker at 00:00
3. End you walker at 23:59

# An example walker scenario

It is probably easiest to start with an example from one of my quest scanning walkers.  I run 8 walkers to scan quests, starting with suburb areas for an hour starting at 1am, move to inner areas until quests starting at 2am and monsters the rest of the day.

Workers:
1. I run 8 workers for quests

Areas:
1. Suburb 1, 2, 3 & 4 - S1 to S4
2. Inner 1, 2, 3, 4 & 5 - I1 to I5

The general entries and rational are as follows:

1.  00:00-01:00  I stage up my workers with a dummy stop area that has one coord to get them near the area they will scan from 1-2am.  Make an area, calc a route and just delete all but one of the coords.  They don't do crap other than sit there, his is so I minimize transit time and subsequent cooldown time when worker should be scanning quests.
2.  01:00-02:00  Workers 1 & 2 are assigned to area S1 and the others are assigned in similar manner.  They scan quests in outer areas for this time period.  As they are outer areas, I don't care about redundancy.
3.  02:00-18:00  Workers are spread out, with 3 areas getting two workers and two getting one.  First things you notice is the time range, this does cause a slowdown if restarting mad and the quests get checked again, but also allows me to just clear trs_quest table and do quick rescans at 2pm for events.
4.  02:00-18:00  Repeat x4 for all inner areas.  This adds redundancy, i.e. if i lose a device, the others will eventually get to it and eventually cover it.
5.  03:00-23:59  Once quests have all finished for inner areas, the walker will go to scan monsters until midnite.

Specific walkers:
* Walker #1
  * 00:00-01:00  Area S1 dummy staging
  * 01:00-02:00  Area S1 doing quests
  * 02:00-18:00  Area I1 doing quests
  * 02:00-18:00  Area I2 doing quests
  * 02:00-18:00  Area I3 doing quests
  * 02:00-18:00  Area I4 doing quests
  * 02:00-18:00  Area I5 doing quests
  * 03:00-23:59  Scanning mons
* Walker #2
  * 00:00-01:00  Area S1 dummy staging
  * 01:00-02:00  Area S1 doing quests
  * 02:00-18:00  Area I1 doing quests
  * 02:00-18:00  Area I2 doing quests
  * 02:00-18:00  Area I3 doing quests
  * 02:00-18:00  Area I4 doing quests
  * 02:00-18:00  Area I5 doing quests
  * 03:00-23:59  Scanning mons
* Walker #3
  * 00:00-01:00  Area S2 dummy staging
  * 01:00-02:00  Area S2 doing quests
  * 02:00-18:00  Area I2 doing quests
  * 02:00-18:00  Area I3 doing quests
  * 02:00-18:00  Area I4 doing quests
  * 02:00-18:00  Area I5 doing quests
  * 02:00-18:00  Area I1 doing quests
  * 03:00-23:59  Scanning mons
* Walker #4
  * 00:00-01:00  Area S2 dummy staging
  * 01:00-02:00  Area S2 doing quests
  * 02:00-18:00  Area I2 doing quests
  * 02:00-18:00  Area I3 doing quests
  * 02:00-18:00  Area I4 doing quests
  * 02:00-18:00  Area I5 doing quests
  * 02:00-18:00  Area I1 doing quests
  * 03:00-23:59  Scanning mons
* Walker #5
  * 00:00-01:00  Area S3 dummy staging
  * 01:00-02:00  Area S3 doing quests
  * 02:00-18:00  Area I3 doing quests
  * 02:00-18:00  Area I4 doing quests
  * 02:00-18:00  Area I5 doing quests
  * 02:00-18:00  Area I1 doing quests
  * 02:00-18:00  Area I2 doing quests
  * 03:00-23:59  Scanning mons
* Walker #6
  * 00:00-01:00  Area S3 dummy staging
  * 01:00-02:00  Area S3 doing quests
  * 02:00-18:00  Area I3 doing quests
  * 02:00-18:00  Area I4 doing quests
  * 02:00-18:00  Area I5 doing quests
  * 02:00-18:00  Area I1 doing quests
  * 02:00-18:00  Area I2 doing quests
  * 03:00-23:59  Scanning mons
* Walker #7
  * 00:00-01:00  Area S4 dummy staging
  * 01:00-02:00  Area S4 doing quests
  * 02:00-18:00  Area I4 doing quests
  * 02:00-18:00  Area I5 doing quests
  * 02:00-18:00  Area I1 doing quests
  * 02:00-18:00  Area I2 doing quests
  * 02:00-18:00  Area I3 doing quests
  * 03:00-23:59  Scanning mons
* Walker #8
  * 00:00-01:00  Area S4 dummy staging
  * 01:00-02:00  Area S4 doing quests
  * 02:00-18:00  Area I5 doing quests
  * 02:00-18:00  Area I1 doing quests
  * 02:00-18:00  Area I2 doing quests
  * 02:00-18:00  Area I3 doing quests
  * 02:00-18:00  Area I4 doing quests
  * 03:00-23:59  Scanning mons