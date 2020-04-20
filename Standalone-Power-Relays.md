# Why use power relays?
To some, the whole idea of this seems complicated.  You don't need to know the inner workings or be super competent with electrical projects.

The reason to do use power relays is to provide unmatched reliability in your system - no more having ATVs that aren't doing something between jack and shit, just consuming electricity.  MAD will handle restarts when its criteria is satisfied, but we all know that doesn't resolve all issues with ATVs.  However, a power cycle will resolve the issue near 100% of the time, but it is time to work smarter not harder.

Get the setup done right and run GhostTalker's scripts, the system will handle the prior for you.  Ghosttalker's script gets the status from MAD and if it hasn't gotten data in the set time frame, it power cycles the device.  No more waking up to have ATVs that haven't done any work since 12:18 in the morning.  No more having to go home to power cycle devices.  No more getting off the couch to power cycle a device.  No more using phone control to force a reboot and hope it fixes the problem.

# Builds

Several example relay setups are outlined below.  Don't be afraid to ask questions.

Do your homework prior to purchasing as these are entering the realm of advanced setups and some of the hardware is not documented well, if at all.  Each type has detractions and benefits, but they also could also change depending on your circumstances.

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
* Verified working with [RebootMadDevice](https://github.com/GhostTalker/RebootMadDevice) by GhostTalker

# Hi-Link
* [Amazon - Hi-Link Ethernet 16 relays](https://www.amazon.com/HI-Link-HLK-SW16-Channel-Control-Network/dp/B07BDGC55Z/)
  * Operates via a http interface over TCP/IP
* [Manual](http://tinkersphere.com/documents/HLK-SW16-UART-ETH-P2P.pdf)
* [Bash scripts](https://github.com/rambkk/HLK-SW16)
* PurseChicken is using this item, below are some code related to it
  * [Repository](https://github.com/rambkk/HLK-SW16)
  * [RebootMadDevice](https://github.com/GhostTalker/RebootMadDevice) by GhostTalker

# Arduino based build
* [Build info](https://github.com/rgeyer/MapADroid/) by rjgeyer
  * Could do the build with a pi also, since it uses GPIO
  * Economical, the [relay](https://www.amazon.com/Organizer-16-Channel-Interface-Optocoupler-Arduino/dp/B07Y2X4F77) costs $12us for 16.
* Could replicate with a similar setup using Raspberry Pi