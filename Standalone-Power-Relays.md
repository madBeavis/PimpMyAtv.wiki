There are options to utilize products designed for IOT applications.  There are several open source home automation software programs out there, with [OpenHAB](OpenHAB) being one of them.

Homework will need to be prior to purchasing...

Namuto
* [32 channel ethernet relay](https://numato.com/product/32-channel-ethernet-relay-module)
  * Programming examples in several languages.  Look through others as the python one seems lacking compared to others.
  * Has its own web interface with basic controls

Hi-Link
* [Amazon](https://www.amazon.com/HI-Link-HLK-SW16-Channel-Control-Network/dp/B07BDGC55Z)
* [Manual](http://tinkersphere.com/documents/HLK-SW16-UART-ETH-P2P.pdf)
* [Bash scripts](https://github.com/rambkk/HLK-SW16)

DFRobot
* [8 Channel Ethernet Relay Controller](https://www.dfrobot.com/product-1218.html)
* [Wiki for relay](https://wiki.dfrobot.com/RLY-8-POE_Relay_Controller_DFR0289)
* [3rd party github for web interface](https://github.com/aattila/relay8)

Random products
* [Ethernet 16 relays](https://www.amazon.com/gp/product/B07QM546BC/)
  * Looks promising, but there are caveats.  I bought before doing my homework...
  * Apparently only one of these can be on a network at a time due to products having same mac address, which would limit you to 16 ATVs
  * Must use their app
  * Non standard tcp/ip despite what the information led me to believe, although there is some data on how to send commands to it programatically