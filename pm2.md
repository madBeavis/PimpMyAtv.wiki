WIP - Work in progress

# Foreward

Running MAD and its associated apps 24/7/365 is a challenge, so why not use some software to make your life easier.  You can run MAD as a service, but that seems overly complicated compared to alternatives.  I have to go through major hoops just to find and remember, let alone restart my daemon that runs my SSH tunnel.

I won't even touch Docker here.  I run it for Flo's TileServer on my VPS for Discord alerts.  Confounds me on many levels, I won't use unless I absolutely have to do it.

Your life will be easier with pm2 is the solution to what ails daemons and management of MAD and related programs.  As in the case of my daemon, the commands for pm2 processes are easy, i.e. "pm2 ls".

Advantages:
1. Easy to use
1. Easy to install
1. Easy to add programs to it
1. Programs can be setup to restart with the operating system
1. Updates to programs follow a familiar and simple workflow

Disadvantages:
1.  I often type pms instead of pm2.  As in real life, linux gets angry and spits back at me to express its displeasure with my insolence.

# Installation of pm2

Installation of pm2 is easy, done with the following [directions](https://www.npmjs.com/package/pm2).  I will assume that you have npm already, since it is required for programs associated with MAD.

# Setting up MAD

Switch to your MAD directory, usually "cd MAD" from your directory.  Go ahead a git pull and update requirements.  Add MAD to pm2 by issing the following command: `pm2 start start.py --name="mad" --interpreter="python3"`

# Various programs associated with MAD

The following are commands I used to add various programs I run under the management umbrella of pm2.  All programs are started from their appropriate directories.  The commands are as follows:
1. MAD
   1. pm2 start start.py --name="mad" --interpreter="python3"
1. Pokealarm
   1. pm2 start start_pokealarm.py --name="pa" --interpreter="python"
1. Pokealarm for PVP
   1. pm2 start start_pokealarm.py --name="pa-pvp" --interpreter="python"
1. RebootMadDevice
   1. pm2 start CheckMadDevices.py --name="rmd" --interpreter="python3"
1. A leveling instance of MAD
   1. pm2 start start.py --name="level" --interpreter="python3"
1. Stopwatcher
   1. pm2 start stop_watcher.py --interpreter="python3" --restart-delay=360000 --name "stopwatcher"
   2. restart delay makes it run once very 360000