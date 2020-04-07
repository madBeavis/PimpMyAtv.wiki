Several example relay setups are outlined below.  Don't be afraid to ask questions.

Do your homework prior to purchasing as these are entering the realm of advanced setups and some of the hardware is not documented well, if at all.  Each type has detractions and benefits, but they also could also change depending on your circumstances.

# Namuto
* [32 channel ethernet relay](https://numato.com/product/32-channel-ethernet-relay-module)
  * The one I used operates through telnet over TCP/IP.
  * Programming examples in several languages.  Look through others as the python one seems lacking compared to others.
  * Numato has its own program that is a basic home control type one, called Rhea.  Basic on/off with an apparent lack of ability to query relay status.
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

# Arduino based
* [Build info](https://github.com/rgeyer/MapADroid/) by rjgeyer
  * Could do the build with a pi also, since it uses GPIO
  * Economical, the [relay](https://www.amazon.com/Organizer-16-Channel-Interface-Optocoupler-Arduino/dp/B07Y2X4F77) costs $12us for 16.