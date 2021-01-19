# Foreward

Due to work/life constraints, I travel for work so I needed a setup that was portable.  As most had done, I started with phones but moved to ATVs.  My setup involved two tool boxes that the ATVs used as a rather disorganized home. 
 Given the prior, I decided to move the ATVs from their disorganized homes in toolboxes into a more reliable and long term solution.

***

# Android TV Devices
The first ATVs I bought were x96 minis.  I got lucky and randomly picked a vendor that carries the correct version to be flashable, i.e. Q6X V2.3 18186.  So far I have had 100% (28/28 with 4 more boxed at the house to finish build)(32/32 as of Jan14,2020) good devices from the vendor [Supvin on Amazon](https://www.amazon.com/gp/product/B07SQTNM3P/).  In February of 2020, the vendor ran out of stock, unsure if it is a good source anymore.  Before purchasing them from any source, don't be afraid to ask the seller for the board version.

![x96mini](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/x96mini-stock.jpg)
<br>
[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/x96mini-stock.jpg)

I did purchase some a95xf1 devices as I found them on a great deal on Amazon.  They seem fine, but I don't like the anesthetics of them housed in their case and their larger board form factor would not work nicely in this build.

Don't be afraid to try the x96 mini.  Do your homework with the vendor and you will be fine.

***

# Housing the setup

I needed a big case to house my setup.  I started looking for a [Cooler Master Storm Stryker](http://us.coolermaster.com/product/Detail/case/storm-case/stryker.html) as I have one for my home VR development machine.  It is a classy, large and well built case but is currently unavailable new for reasonable sums of money.  It also has a handle, which is convenient for a system that is meant to be transported.  Considering the amount of gamers out there, it seems odd that there isn't more cases with handles for easy transport.

After some googling and browsing Newegg's website, I found the [Rosewill Thor V2-W](https://www.rosewill.com/product/rosewill-thor-v2-gaming-atx-full-tower-computer-case-supports-up-to-e-atx-xl-atx-4-preinstalled-fans/) for $59.99 during the holiday sales season on [Amazon](https://www.amazon.com/gp/product/B005XUAAP2/r).  The build quality is not the same as my CM Stryker and it has no handle, but it is spacious and the quality is enough for an ATV setup.

***

# Brains of it all

I got tired of getting up and going to my office to power cycle devices, so I knew that a means to control the power for ATVs was going to be a central part of the build.  A reboot through scrcpy or adb often works, but a power cycle is a more effective solution and that solution is using relays to control power devices.

If one is not familiar with relays, here is a few links that explain relays:
1. [Circuits Today](http://www.circuitstoday.com/working-of-relays)
1. [Explain That Stuff](https://www.explainthatstuff.com/howrelayswork.html)
1. [How Stuff Works](https://electronics.howstuffworks.com/relay.htm)

I started looking at Hi-Link devices and had some reservations.  There were some internet discussions about the boards regarding them having duplicate mac addresses, but another MAD user has confirmed this to not be accurate.  I also had more than 16 x96 minis, so I would require two of these to do the build.  Given that space was at a premier, I had to explore further.

Given enough googling, I found the [Numato 32 Channel Ethernet Relay Module](https://numato.com/product/32-channel-ethernet-relay-module).  I did some more searching for acceptable control code examples and found them, although it uses telnet over tcpip to interact with the board.  It comes in two options for voltage, 24v and 12v.  I purchased the 12v version as I could not find a reason to go 24v and it would require one less power supply or power adapter to run it.

The relay setup is standard.  Power is fed into the "C" connection.  There is a connection for "NC" (normally closed) which allows power to flow from "C" to "NC" when no voltage is applied to the relay.  The "NO" (normally open) provides power when the relay is energized.  I used the NO option for the build as I wanted the devices to default to the power off state.

To begin with, I used Numato's Rhea software on both Windows and Linux.  It is very basic home control type software with basic on/off functionality, but I can power cycle devices without getting off the couch and going to my office.  I am currently beginning the process of writing some proper management software in Python to manage the devices in a manner more in line with the my vision.

***

# Fitting it all into the case

I opened up the case to determine where things would be placed.  It was clear that the ATVs would end up where the motherboard would be mounted.  Luckily there was plenty of room for the Numato board and associated wiring to be placed on the backside of where motherboard would be mounted.  I had decided to provide fusing for all the devices individually, so I procured fuse blocks and they just happened to fit in the 3.5 inch drive bays on the caddies when alternating ones were removed.  The network switches fit nicely in the 5.25 inch drive bays.  The 5v 40amp (replaced with 60amp) power supply for the ATVs found a home at the bottom of the 5.25 inch drive bay.  In order to run standard computer fans and the Numato board, a 12v 10amp power supply found a home on the outside of the 3.5 inch drive bay.

***

# Numato Relay Board - Mounting

The Numato relay board found a home on the backside of where the motherboard would mount.  I basically just picked a convenient spot which allowed plenty of room for wire to be run on the outside of it.  Since mounting the board directly to the case would be a bad idea, I needed a solution to isolate the two from each other.  I could have done risers, but that sounded like little return on investment.

I had the epiphany of using one of those thin cutting boards while wandering around the kitchen section when I was drug to Kohls during post black friday sales and killing time while wife was shopping.  So I cut it to the size of the board and began drilling holes through the Numato board and into the cutting board.  I used the cutting board as a template and began drilling holes into the case - if i messed it up I had spares from the 3 pack I bought.  Once I was happy how things lined up, I secured it all with 4in zip ties.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/Numato-Plain.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/Numato-Plain.jpg)

***

# Power supplies

Power comes in from the wall via a [power strip from Amazon](https://www.amazon.com/gp/product/B07VVKSYCZ/).  The power supplies and the power plugs from the two switches plug in to it.

ATVs require 5v power.  I could have went with the USB power supplies that I had leftover from my toolbox mess I had prior, but they would not provide fusing and subsequent protection for devices.  One nice feature of these power supplies is that they can be adjusted to provide more voltage to compensate for voltage loss across cabling.

Given that I was going to do initial setup for 32 x96 minis and they each requires approximately 1 amp each, I initially went with a [40 amp power supply from Amazon](https://www.amazon.com/gp/product/B07TSKK4FR/), choosing one that had higher ratings.  I later decided to upgrade to a [60 amp power supply from Amazon](https://www.amazon.com/gp/product/B06XK3X3PW/) in order to give the setup some extra operational headroom instead of running at 80% of capacity.

For powering the Numato board and standard computer fans, I needed a 12v power supply.  I again purchased as [12v power supply from Amazon](https://www.amazon.com/gp/product/B01E6RMASC/) that had good ratings.

The 5v power supply has 3 positive and 3 negative outputs.  For the 5v power supply, each one of them feeds to one of the three 5v fuse blocks used for power distribution.  Only one 12v hookup is used as there is one 12v fuse block for power distribution to fans and Numato board.

Providing 120v power to the power supplies involved hooking up wires to the hot, neutral and ground to the power supplies.  I used a couple of old computer power plugs and googled how to hook things up properly.

Both power supplies are secured to the case by heavy duty velcro.

The following pictures show the power supplies in their location and power/ground wiring.  Since it is necessary, there is length to spare for all portions of wire that relate to fuse blocks, in case I need to access the fuse blocks.  I just cut the zip ties, do my work and then secure them again once work has been completed.

A few notes on the pictures are as follows:
* 12v fuse block is on the bottom
* 5v fuse blocks are the top ones
* The small connectors at the bottom are disconnects for the ATV enclosure fans
* The black braided wire running through the picture is used to connect the 4x side fans via the same blue connectors
* Picture 2 and 3 show the spot where the second bank of ATVs ended up.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/Power01.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/Power01.jpg)<br>

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/Power02.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/Power02.jpg)<br>

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/Power03.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/Power03.jpg)<br>

***

# Fusing

I went with an [12-way automotive fuse block from Amazon](https://www.amazon.com/gp/product/B07SQ13PD7/) for 5v and 12v power distribution.  12-way means that there is 12 hookups for positive and negative.  Each positive circuit is individually fused.  3x12 is 36 5v hookups, which worked out well for 32 ATVs.  These fuse blocks also have an LED indicator if there is an issue with the circuit.

This is a picture of a fuse block pulled out so that I could wire it up and snap a picture of it.  Why purple power wire?  I bought a [six pack of 18 gauge wire](https://www.amazon.com/gp/product/B07QK119BP/) to do the build and I didn't want to spend more money on over priced wire locally.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/PowerBlock01.jpg)
<br>[Fullsize Picture](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/fullsize/PowerBlock01.jpg)

The fuse blocks are secured to the 3.5" drive caddies with velcro.  I left extra wire so that they could be removed and worked on.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/PowerBlock-In35Bays.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/PowerBlock-In35Bays.jpg)

***

# General wiring

Having installed high-end stereos into multiple vehicles, I wanted something safe, organized and appealing to the eye.  

To surround most wiring, I went with a [wire sleeve from Amazon](https://www.amazon.com/gp/product/B07C3HM2PH/).  It comes in various sizes, I went with the 1/4" size.  It expands nicely up to over 1/2".  Simply cut to length and use a barbecue lighter to bind the ends together with heat.  Snaking wire through it does take some practice.  To further protect the ends, they were secured with [4in zip ties](https://www.amazon.com/gp/product/B01N6FU3IR/) to keep the ends from fraying and secure things into position.

In order to secure wires into place, I tried a couple of mounts.  The ones I ended up using were [cable tie mounts from Amazon](https://www.amazon.com/gp/product/B07NYNVHZY/).  Do note that they require zip ties to attach the wire, I used the 4in ones again.  Compared to the other products I bought, they had the best adhesive.  When removed, the adhesive did not leave residue but did require it to be rolled up into a ball to remove as it could not be simply pulled off.

For sanity's sake, I purchased some [wiring labels](https://www.amazon.com/3M-ScotchCode-Pre-Printed-Wire-Marker/dp/B00DDEID36/).  Some may think that it clutters the install, but knowing what hooks to where is priceless versus the crazy making process of repeatedly continuity checking the setup with a multi-meter.

The results of using these products can be seen in the below picture:

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/Numato-Finished.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/Numato-Finished.jpg)

***

# Power wiring - Power supplies to fuse blocks

For routing power from the power supplies to the fuse blocks, I used some [8 gauge power wire from Amazon](https://www.amazon.com/gp/product/B01MG20RSS/), which would typically be used in car stereo installations.  The connectors I used are from a generic multiple gauge [connector set on Amazon](https://www.amazon.com/gp/product/B01E5V5GMG/), again typically used to automotive applications.  The conductor portion of the wire did fit in to be crimped properly, but I did have to trim the insulation portion to fit into the connectors.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/PowerBlock01.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/PowerBlock01.jpg)

***

# Power wiring - Fuse block to Numato relays

I ran 18 gauge wire from the output of the fuse block to the Numato board in the wire sleeve.  For most of the runs, I used 3 wires in each sleeve, with one run of two wires.  These power wires are hooked into the center of the three connections on the relay, which is labeled "C".

# Power wiring - Relays to ATV

I had originally ordered these [connectors from Amazon](https://www.amazon.com/gp/product/B07LH2NZFY/).  This would allow me to run wire of my choice from into the ATV.  As the build came together, it became clear that the height of these coming out the top of the ATV would be problematic.  I considered some right angle connectors, but that would have caused different space problems and introduce another connection to go wrong.

I ended up using [right angle plugs from eBay](https://www.ebay.com/itm/10x-DC-5-5x2-1mm-Male-Plug-Right-Angle-22AWG-Power-Connector-Cord-Cable-1-5M-T2/153595284890).  I ran the wires together from the plug to just to the upper right of the relay board, where the power and ground wires were split to run in their respective direction.  They wires are then hooked into the "NO" connection on the respective relay.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/Numato-Finished.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/Numato-Finished.jpg)

***

# Ground wiring

I ran the ground wire from the plug alongside the power wire from the ATV to a location to the upper right of the relay board.  The wires then split, with the ground bundled into groups of 6 and run to the negative portion of the fuse blocks.  Refer to the picture prior, the grounds are the top two sets of wire bundles.

***

# Numato Relay Board - Order of Wiring

As broken out prior, I wired up the Numato board in stages.  I started out hooking up power feed wires at the right middle relays and working my way counter clockwise.  This yielded the below picture, consisting of all the power feed wires that are to be run on the top side of the board.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/Numato-PowerHalf.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/Numato-PowerHalf.jpg)

The next set of wires hooked up were the power feed wires for the lower and lower right relays.  I had to get a little creative in routing of the lower left portion due to cable feed through slots on the case.  This picture is all the power feed wires hooked up.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/Numato-PowerFull.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/Numato-PowerFull.jpg)

The next step was to begin wiring up the ATV feeds to the "NO" hookup on the relays.  The following picture is of the first two sets of four hooked up.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/Numato-AtvPartWired01.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/Numato-AtvPartWired01.jpg)

The following pic is 12 Atv power leads hooked up to the top row of relays and 8 on the bottom row.  It looks like wires all over the place but things are actually coming together.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/Numato-AtvPartWired02.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/Numato-AtvPartWired02.jpg)

The following two pictures of all the power wires and ground in their near final positions and a close up view of the board.  I may trim a few of the wires a few mm or so, but that will be at a later date.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/Numato-FinishedAlmost.jpg)
<br>[Fullsize Picture](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/fullsize/Numato-FinishedAlmost.jpg)

The completed picture of the wiring.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/Numato-Finished.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/Numato-Finished.jpg)

***

# ATV - heatsink

I knew that the x96 were to be air cooled, so to be effective heatsinks needed to be used.  The stock box / cooling solution is garbage in addition to not being reusable.

For the CPU, I started with a [14mm heatsink from Amazon](https://www.amazon.com/gp/product/B079FP1FWR/).  The heatsinks are just big enough to cover all of the CPU.  The main problem I had with them is that the adhesive tape wasn't very sticky, so with just a bit of shaking, the heatsink came off.  I never did get to the point of doing any temperature testing with these heatsinks.

Knowing this wasn't going to work and that there was room for a slightly larger heatsink I went with [20mm heatsink from Amazon](https://www.amazon.com/gp/product/B07PDPL371/) and attached them to the CPU with [thermal adhesive from Amazon](https://www.amazon.com/gp/product/B0009IQ1BU/).  The thermal adhesive has a 5 minute working time and mixed in equal portions.  I got a clean piece of paper and mixed portions the size of a small pea.  I found that I could responsibly do 4 heatsinks with each small batch of adhesive.

I had ordered some smaller [8.8mm heatsink from Amazon](https://www.amazon.com/gp/product/B079FQ22LK/) for the other chips.  Do they help?  I can't say, but more heatsinks do look cooler than the chips being naked.

The result of heatsinks applied to the x96 mini is shown in the below picture:

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/x96mini-heatsinks.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/x96mini-heatsinks.jpg)

***

# ATV - Storage

I couldn't just stack the ATVs in a solution that is suitable for static placement on a desk, closet or in a cabinet.  I wanted something that would provide more security and durability while providing capacity for cooling them responsibly.  I don't own a 3D printer, so that option was also off the table.

Knowing the general dimensions of the ATV and area I had to house them in the case, I started looking for storage organizers.  I did some casual browsing on websites, didn't find much.  I figured I would try local stores - Kohls, Bed Bath & Beyond, Walmart, Michaels, Hobby Lobby, etc yielded nothing that was remotely useful.  I spent a few hours looking on various websites and Amazon searching until I found the [plastic organizer on Amazon](https://www.amazon.com/gp/product/B078K1CZZS/) that I ended up using.  The dimensions worked for four ATV per comparment and would house 16 total ATV per organizer.

I ruined a couple of the organizers figuring out the final form.  I ordered an 1/8" by 12in long drill bit, but it was too cunty to get things lined up for a straight shot drilling through from end to end.  I got out the dremel and just started hacking up the middle dividers - it looked like crap and wouldn't secure the ATV except by the ends.

In the end, I ended up putting some risers on the x96 mini and using it as a template.  Found a sharpie in my stash that I keep from the kids and started marking where the riser meets the plastic and putting a dot.  On the ends, I just drilled a hole with a drill bit just bigger than a M2 riser.  In the middle dividers, for the center cut I used a small circular blade on the Dremel to cut horizontally.  For the outside holes I used a Dremel carbide bit to cut holes, coming from both sides of the divider.  To finish the center holes, I just used the same carbide bit to cut down.  A quick cleanup with a sharp knife was needed to clean up edges and knock off debris.

**A word of caution**:  Cutting plastic is messy, it melts and flies all over.  I would strongly suggest safety glasses.  Plastic pieces flying off at 30k+ rpms hurt.  Plastic builds up on the cutting tools, best to let them cool and break off pieces stuck to the tool as it will either fly or damage the plastic when it comes loose on its own.  Be very patient drilling large holes in the plastic, go too fast it will crack and/or break.

Before I put in the ATVs, I needed to install the fans.  The container was not big enough to hold standard sized 120mm computer fans, biggest ones that would fit were 100mm.  There aren't many options, so I settled on a [100mm fan from Amazon](https://www.amazon.com/gp/product/B0781Y87ZT) and also purchased [fan covers from Amazon](https://www.amazon.com/Silver-Metal-Cooling-Finger-Computer/dp/B00NQCNVU0/) to make it less likely other cables to get bound up in the fan.  Install was use the fan as a template, sharpie to mark where cuts were needed and doing the cuts with the Dremel.  I suppose one could try a hole saw, but hard to say how well one would work on plastic.  Fans were installed as seen below.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/AtvStorage-Fans.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/AtvStorage-Fans.jpg)

With all the fabrication work out of the way, I got to assembling the ATVs into their new home.  M2 risers are the size needed to stack the x96, so I ordered a [variety set from Amazon](https://www.amazon.com/HVAZI-240pcs-Standoffs-Assortment-Male-Female/dp/B07JYSFMRY/).  Playing around with the M2 items, I didn't like the phillips screws provided, as they always felt like they were going to strip, so I purchased some [M2 hex cap screws from Amazon](https://www.amazon.com/gp/product/B07197MQM4/).

It took some trial and error to get all the parts to fit nicely, but a 20mm riser was used between the ATVs.  Other risers came down to trial and error, sized to keep the ATV and heatsinks from contacting the container and providing room for air flow.  I started at one end and worked my way to the other end assembling pieces.  Once the ATVs were all installed in the middle, I secured it with the hex cap screws on the end.  For those of us with proper man sized hands (I wear XL gloves) extreme dexterity is required - might need someone else to help if hands too big or just to not nimble.

Do note that I only used the top two holes on the board.  I don't think I could have gotten the lower ones together in the same manner.  The bottom holes for each pair of x96 were connected with a 20mm M2 riser and used M2 screws to secure - not super tight but tight enough to stay together

As I was going to run 32 ATVs, I repeated the process for a second container.  The end product is shown from a few angles.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/AtvStorage01.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/AtvStorage01.jpg)
<br><br>
![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/AtvStorage02.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/AtvStorage02.jpg)
<br><br>
![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/AtvStorage03.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/AtvStorage03.jpg)
<br><br>
![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/AtvStorage04.jpg)
<br>[Fullsize Picture](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/fullsize/AtvStorage04.jpg)

***

ATV Enclosure Mounting

The enclosures were mounted to where the motherboard would be mounted in a normal computer build.  I utilized more heavy duty velcro on the back of the enclosures and secured them further using 6in zip ties.

***

Networking

My prior setup consisted of 2x [16 port switches from Amazon](https://www.amazon.com/gp/product/B003CFATTM/).  Since I was moving up to 32 devices plus the Numato board, I swapped out one the of 16 ports for a [24 port switch from Amazon](https://www.amazon.com/gp/product/B00GNUEBC4/).  A network cable was run from each of my switches port #1 to my router in order to keep from congesting the switches, as they are just 10/100.

I made sure everything was going to fit and then secured with some velcro strips on the bottom of the switches and zip tied them into place in the 5.25" drive bay.  One member was worried about heat, so I added a [120mm fan from Amazon](https://www.amazon.com/gp/product/B0026ZPFDE/) to blow across the switches and also help cool the 5v power supply.

For a router, I had a Nighthawk X6 laying around the house so I used it.  It was already flashed with Tomato.  As I brought more devices online, I began to have network issues.  I upgraded to an [Asus GT-AC3200](https://www.amazon.com/gp/product/B071DPCKQ6/) and most of the problems went away.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/525DriveBay.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/525DriveBay.jpg)

***

# Fan Cooling

The case comes stock with a generous amount of fans: 230mm bottom front, 230mm side, 230mm top and 140mm top back.  All the stock fans are unidentifiable models, so I have no clue on air flow ratings.  For effective cooling, air flow is king, so upgrades were made.

I added a [120mm fan from Amazon](https://www.amazon.com/gp/product/B0026ZPFDE/) to help cool the network switches.

Given the air flow path for the front fan, I didn't feel like spending extra money on a flow constricted fan that is in a tight space.

For the top, I decided to replace the top 230mm fan with 2x [140mm fans from Amazon](https://www.amazon.com/gp/product/B00VYEHUPE/) in order to increase air flow.  The same fan was used to replace the stock 140mm on the top back.  I added [covers from Amazon](https://www.amazon.com/gp/product/B0799SPTCF/) for safety.

For the side, I decided to replace the 230mm fan with 4x [120mm fans from Amazon](https://www.amazon.com/gp/product/B0026ZPFDE/) in order to increase air flow.  I later added [covers from Amazon](https://www.amazon.com/gp/product/B0043SIX4A/) for safety.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/CaseSide.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/CaseSide.jpg)

***

# Fan wiring

I went with non-PWM fans as I wasn't going to make use of that feature and they cost more.  All the fans have three wires: one positive, one one negative and one that reports the speed back to the computer.  None of the wires are marked, so I stripped off the ends and determine which wire does what by using a 9v battery and marking appropriately so that they can be connected properly in regards to polarity.

***

# ATV wiring

Once I secured the ATV enclosures into the case, I began wiring them up.  The power wires were fed through from the back of the case.  Network cables were run from the ATVs to the switches.

Network cables were all [flat cables from Amazon](https://www.amazon.com/gp/product/B06ZZ6F4Y8/), as they will yield a tighter install.  I used two lengths, 1ft and 1.5ft, both are obtainable from the prior link. 

Before installing the network cables, I tied them together 4in zip ties, as it was easier to do before installation than doing when hooked up.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/NetworkCables01.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/NetworkCables01.jpg)

The following picture shows what things look like once installed on the top bank of ATVs.  The 3x 140mm fans used as exhaust fans at the top and top back of the case can be observed.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/AtvWiring.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/AtvWiring01.jpg)

The following picture shows a portion of the network cables hooked into switches.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/Switches01.jpg)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/Switches01.jpg)

***

# Firing things up

As one can ascertain from the pictures, all the devices were flashed prior to installation.  When the build was done, it was required to use TWRP to flash NFS (not required anymore, can do NFS with job), so that was done prior also.  Word of caution, only use the version provided by the MAD ROM.  Later versions will lock your system down as read only!

Setting up the fixed IPs is a breeze with the relay board.  Turn on an ATV, let DHCP pick it up, assign a fixed IP to it and power down the ATV.  Rinse and repeat for all devices.  Give the router a reboot after all devices have been added to flush DHCP so that the ATVs get their correct IP address.

Random thoughts:
1. One can fix IPs on the ATVs, but having them in a central location just makes sense.
1. To access the ATVs for modification of PogoDroid and Remote GPS Controller, I use scrcpy.
1. Naming convention of ATVs is as follows:
  * The first ATV is called Atv001, second Atv002 and so on
  * I fixed the IP for Atv001 as 192.168.8.101, Atv002 as 192.168.8.102 and so on
  * Origins are the same as DHCP name

***

# Temperature test

One hope of this build is that thermals would be improved over stock ATV configuration in their stock enclosure.  Based of the [test results](https://github.com/madBeavis/PimpMyAtv/tree/master/TestResults), I think it has.  One can also see where the ATVs sit in the enclosure and the orientation of the board based off temperatures.  

The following is a picture to show the numbering of ATVs in the enclosure.  The top bank is 1-16 and the lower bank is 17-32.

![](https://github.com/madBeavis/PimpMyAtv/blob/master/Pictures/TheBuild/resized/AtvOrientation.png)
<br>[Fullsize Picture](https://raw.githubusercontent.com/madBeavis/PimpMyAtv/master/Pictures/TheBuild/fullsize/AtvOrientation.png)

***

# Tools List

The following list is a few that come to mind that will help facilitate a successful completion of the project.  I work on my house and work on my vehicles often, so I have collected many tools over several decades (wife would say too many, but she is wrong).  The only top of the line tool from the list I would suggest is the Dremel, the rest could be lesser equivalents.

* [Klein crimper](https://www.amazon.com/gp/product/B01E5V5GMG/) - I have several of these and they work exquisitely
* Craftsman wire strippers - a quality sharp tool is better than junk
* [Klein multi-meter](https://www.amazon.com/Multimeter-Auto-Ranging-Klein-Tools-MM400/)
* Various screw drivers of multiple sizes
* [Dremel 8300](https://www.amazon.com/Dremel-4300-5-Performance-Attachments-Accessories/dp/B01M1SJNVU/)
  * [Dremel 9901 carbide cutter](https://www.amazon.com/Dremel-9901-Tungsten-Carbide-Cutter/dp/B00004UDJJ/)
  * Some 20+ year old Dremel cutting wheel
  * Other random Dremel crap
* Cordless drill
* New set of drill bits - computer cases metal is tougher than one would imagine
* Small wire cutters for trimming zip ties