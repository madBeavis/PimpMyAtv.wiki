# a95f x1

Expl0dingBanana was kind enough to post a quick test with wall meter to determine current draw in this [post](https://discordapp.com/channels/465247740553592832/590787129458688000/658296513365147678).  A summary of it is below:

* A95xf1 Power Draw @ 120v:
  * Startup: 4.8w, 0.96A
  * PoGo: 4.2w, 0.84A

Isdor did some testing on 2x a95x f1, with one running raids and one mon_mitm, in the [post](https://discordapp.com/channels/465247740553592832/590787129458688000/699361261367853086).  The pair pulled 1.4 amps at a voltage of 5.1v.

StefNotThatSnop collected some data for current draw which was posted in [discord](https://discord.com/channels/465247740553592832/590787129458688000/849055707873673216)

***
# x96 mini

StefNotThatSnop collected some data for current draw which was posted in [discord](https://discord.com/channels/465247740553592832/590787129458688000/849049409164542002)

***
# Tannix tx9s

Expl0dingBanana did further tests on tx9s in this [post](https://discordapp.com/channels/465247740553592832/590787129458688000/718292145882267709).  Yielded the following information:

* Tx9s @ 120v
  * startup: 6.9W
  * running: 5.5 - 6.5W
  * Peaks: 7.5W

JabLuszko did a quick test on a tx9s utilizing a USB power meter in the [post](https://discordapp.com/channels/465247740553592832/590787129458688000/717383386775289987), showing it used 0.95A @ 4.9v.

StefNotThatSnop collected some data for current draw which was posted in discord for [5v](https://discord.com/channels/465247740553592832/590787129458688000/849050676448329838) and [12v](https://discord.com/channels/465247740553592832/590787129458688000/849040735894110268)

***

#Sizing a power supply

Another thing to consider is startup current.  As with Expl0dingBanana's values, startup may be higher than power draw once the device is running. Assuming that these cheap chinese power bricks are not 100% efficiency, it is safe to say that the devices themselves pull less than 1amp.

When picking your power solutions, whether it be usb or power supply, leave yourself some headroom.  Don't buy a power supply with a 40a rating, put 40 ATVs on it, power them all on at once and wonder why things aren't perfect.  Pick a power supply that can feed all your devices assuming they boot at the same time, as that is the worst case scenario.  Feel free to go cheap and do what you want, but for the 40 atv setup, I would go with a 50 amp power supply.