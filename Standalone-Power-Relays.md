There are options to utilize products designed for IOT applications.  There are several open source home automation software programs out there, with [OpenHAB](OpenHAB) being one of them.

Homework will need to be prior to purchasing...

# Namuto
* [32 channel ethernet relay](https://numato.com/product/32-channel-ethernet-relay-module)
  * Programming examples in several languages.  Look through others as the python one seems lacking compared to others.
  * Has its own web interface with basic controls
* [Python scripts](https://github.com/madBeavis/PimpMyAtv/blob/master/numato/)  v1 is functional for what I need, i.e. controlling from command line, checking status of relay and cron jobs.  v2 is being developed to handle NO vs NC wiring and adjust accordingly, i.e. when you turn off an ATV, it handles it for you without you remembering whether the relay is set as NC or NO presuming you set the options properly in the file.  Be kind, python hates me as much as I hate it lol.

# DFRobot
* [8 Channel Ethernet Relay Controller](https://www.dfrobot.com/product-1218.html)
* [Wiki for relay](https://wiki.dfrobot.com/RLY-8-POE_Relay_Controller_DFR0289)
* [3rd party github for web interface](https://github.com/aattila/relay8)

# Hi-Link
* [Manual](http://tinkersphere.com/documents/HLK-SW16-UART-ETH-P2P.pdf)
* [Amazon - Hi-Link Ethernet 16 relays](https://www.amazon.com/HI-Link-HLK-SW16-Channel-Control-Network/dp/B07BDGC55Z/)
* [Bash scripts](https://github.com/rambkk/HLK-SW16)
* PurseChicken is using this item, below are some code related to it
  * [Repository](https://github.com/rambkk/HLK-SW16)
  * [RebootMadDevice](https://github.com/GhostTalker/RebootMadDevice) by GhostTalker

# Arduino
* [Build info](https://github.com/rgeyer/MapADroid/) by rjgeyer

# Voltage drop

One thing to consider when entering the realm of doing custom power options is to consider voltage drop.  Here is a handy [calculator](https://www.calculator.net/voltage-drop-calculator.html) to determine values for voltage drop.