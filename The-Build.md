# Foreward
Due to work/life constraints, I travel for work so I needed a setup that was portable.  I also have horrible internet at the house, i.e. 3mbit DSL, no I don't live in the sticks but in an area where the internet providers have deemed it reasonable to not give a damn.  So the typical VPS solution that works for most would not work, as my internet would not be able to support many devices.  So given the prior, I decided to move the ATVs from their disorganized homes in toolboxes into a more workable solution.

# Android TV Devices
The first ATVs I bought were x96 minis.  I like them as I found a vendor that carries the correct version to be flashable, i.e. Q6X V2.3 18186.  So far I am gotten 100% (28/28 with 4 more boxed at the house to finish build )good devices from the vendor [Supvin on Amazon](https://www.amazon.com/gp/product/B07SQTNM3P/).  Before purchasing them, don't be afraid to ask the seller for the board version.

I did purchase some a95xf1 devices as I found them on a great deal on Amazon.  They seem fine, but I don't like the anesthetics of them housed in their case and their larger board form factor would not work nicely in this build.

Don't be afraid to try the x96 mini.  Do your homework with the vendor and you will be fine.

# Housing the setup
I needed a big case to house my setup.  I started looking for a [Cooler Master Storm Stryker](http://us.coolermaster.com/product/Detail/case/storm-case/stryker.html) as I have one for my home VR development machine.  It is a classy, large and well built case but is currently unavailable for new for reasonable sums of money.

After some googling, I found the [Rosewill Thor V2-W](https://www.rosewill.com/product/rosewill-thor-v2-gaming-atx-full-tower-computer-case-supports-up-to-e-atx-xl-atx-4-preinstalled-fans/) for $59.99 during the holiday sales season on [Amazon](https://www.amazon.com/gp/product/B005XUAAP2/r).  The build quality is not the same as my CM Stryker, but is quality enough for an ATV setup.

# Brains of it all
I got tired of getting up and going to my office to power cycle devices, so I knew that a means to control the power for ATVs was going to be a central part of the build.  I started looking at Hi-Link devices and had some reservations.  Given enough googling, I found the [Numato 32 Channel Ethernet Relay Module](https://numato.com/product/32-channel-ethernet-relay-module), did some more searching for acceptable control code examples and purchased a 12v one.

To begin with, I used Numato's Rhea software on both Windows and Linux.  It is very basic home control type software with basic on/off functionality.  I am currently beginning the process of writing some proper management software in Python to manage the devices in a manner more in line with the my vision.

