# Builds

Several example relay setups are outlined below.  Don't be afraid to ask questions.

Do your homework prior to purchasing as these are entering the realm of advanced setups and some of the hardware is not documented well, if at all.  Each type has detractions and benefits, but they also could also change depending on your circumstances, i.e. money available vs time to tinker.

# Namuto
* Build outline [here](https://github.com/madBeavis/PimpMyAtv/wiki/The-Build)
* [32 channel ethernet relay](https://numato.com/product/32-channel-ethernet-relay-module)
  * The one I used operates through telnet over TCP/IP
  * Programming examples in several languages.  Look through others as the python one seems lacking compared to others.
  * Numato has its own program that is a basic home control type one, called Rhea, basic on/off functionality.
* [Python scripts](https://github.com/madBeavis/PimpMyAtv/blob/master/numato/)
  * v1 is functional for what I need, i.e. controlling from command line, checking status of relay and cron jobs.
  * v2 is being designed to handle NO vs NC wiring and adjust accordingly, i.e. when you turn off an ATV, it handles it for you without you remembering whether the relay is set as NC or NO presuming you set the options properly in the file.
  * Be kind, python hates me as much as I hate it.
* Verified working with [RebootMadDevice](https://github.com/GhostTalker/RebootMadDevice) by GhostTalker on my setup

# Hi-Link
* [Amazon - Hi-Link Ethernet 16 relays](https://www.amazon.com/HI-Link-HLK-SW16-Channel-Control-Network/dp/B07BDGC55Z/)
  * Operates via a http interface over TCP/IP
* [Manual](http://tinkersphere.com/documents/HLK-SW16-UART-ETH-P2P.pdf)
* [Bash scripts](https://github.com/rambkk/HLK-SW16)
* PurseChicken is using this item and has been kind enough to share his work
  * [Repository](https://github.com/rambkk/HLK-SW16)
  * [RebootMadDevice](https://github.com/GhostTalker/RebootMadDevice) by GhostTalker

# Arduino based build
* [Build info](https://github.com/rgeyer/MapADroid/) by rjgeyer
  * Could do the build with a pi also, since it uses GPIO
  * Economical, the [relay](https://www.amazon.com/Organizer-16-Channel-Interface-Optocoupler-Arduino/dp/B07Y2X4F77) costs $12us for 16.
* Could replicate with a similar setup using Raspberry Pi

# Raspberry Pi
* Using GPIO - Not an ATV example, but one could easily adapt [this](https://www.electronicshub.org/control-a-relay-using-raspberry-pi/) to work for ATV
* Plenty of other examples found via googling.  Seems like a lot of tinkering from my perspective compared to near plug and play you get from the Numato and Hi-Link setups, but if that is your thing I can't stop you.
* Expansion beyond standard GPIO count for Pi, things get more complicated.  One can do 100+ ATV setup off of a Hi-Link or Numato setup, things would get interesting fast on a Pi setup.

***

# Why use power relays?
To some, the whole idea of this seems complicated.  You don't need to know the inner workings of relays or be super competent with electrical projects.  There are no step by step ATV instructions or videos to watch, but there is people around to guide you through the process from design to implementation, you just have to do the work.

The reason to do use power relays is to provide unmatched reliability in your system - no more having ATVs that aren't doing something between jack and shit, just consuming electricity.  MAD will handle restarts when its criteria is satisfied, but we all know that reboots don't resolve all issues with ATVs.  However, a power cycle will resolve the issue near 100% of the time (excluding google issues), but it is time to work smarter not harder.

Get the setup done right and run GhostTalker's scripts, the system will handle the prior for you.  The script gets the device's status from MAD and if the ATV hasn't sent data to MAD in the set time frame, it power cycles the device.  No more waking up to have ATVs that haven't done any work since 12:18 in the morning.  No more having to go home to power cycle devices.  No more getting off the couch to power cycle a device.  No more using phone control to force a reboot and hope it fixes the problem.  And most importantly, no more asking the spouse to pull plug #6 in your setup.  It is as close to fire up and forget as you can get with MAD and ATVs.

# Which one is right for you?
I don't know all the details of your setups or your desires.  All I can do is explain why I chose the Numato board for my setup.  What puts the Numato in the plus column for me could put it in the negative column for you.

I run my system locally with a laptop running MAD.  I tried the VPS based solution, but my internet is too crappy for it to work right.  Therefore, I am able to run the Numato or Hi-Link boards without the requirement of other hardware as it runs on my MAD laptop.  If I wanted to run the Pi based, that would be another piece of equipment to purchase and rely upon.  Had I used a VPS based solution, I would have probably ran a Pi to control the Numato.  I knew that I wanted more ATVs that a stock Pi based system offered and I hate soldering, a Pi based relay was not an option.

Time is money.  I wanted the simplest solution, so that is worth paying a higher dollar amount for a straightforward solution.  One board, one answer, simple as that.  The Numato baord is $180 for 32 relays.  The Hi-Link is $60 for 16 relays, so $120 for 32.  Given the space constraints (I couldn't stack or layout 2x Hi-Link) for my build and time is money, it was an easy choice.

For those of you that run a VPS solution and house ATVs at other locations, the Pi based solution could make sense.  For me, I would probably still run a Numato or Hi-Link on a Pi vs Pi/GPIO setup).  If I was to do such a thing, I would have 8-16 ATVs setup in a computer case, so the recipient just has to plug in power and hook a RJ-45 into their home network.  Inside the case I would have a cheap router and a switch, too hookup and fix ip addresses.  There would be a Raspberry Pi to run GhostTalker's scripts and relays.  A couple of power supplies (12v and 5v) plus power blocks to distribute and protect devices with fuses.