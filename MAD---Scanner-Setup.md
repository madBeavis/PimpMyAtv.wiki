WORK-IN-PROGRESS

# Foreward

Initial setup for how to get things running in MAD can be a bit overwhelming for those that are not experienced.  This quick write up is meant to be an easy to follow and implement way to get things running.  There are a multitude of options, but as this is designed to get you running fast and simple, not all options/settings will be discussed.  It assumes that you have ports/address/origin setup properly on one device with sane startup times for pd & rgc greater than 60 seconds.

# Geofences

Geofences define an area, with the corner points being setup by you.  I prefer to create and edit geofences by using the tools at [geo.jasparke.net](http://geo.jasparke.net/) site.  Some may bemoan the centering of it over the Vancouver area of Canada, but it's benefits far outway that insignificant detraction.
1. Navigate the map to your area of interest.
1. Click on the create button, a dialog pops up.  Put a name in it.
1. Start clicking where you want the corner points.  Close the area by clicking on your start point.  I would keep things simple, say use an area of less than one square mile.  A park, downtown, your house - it is up to you.
1. You can edit the geofence by clicking on the checkbox just to the right of the geofence name.
1. Once ready to get it into MAD, click on the exp button for the area.  Copy the lat long list from the dialog.
1. Go into MADmin settings
   1. Click on geofence
   1. Create a new one, name it "test1" or whatever you want
   1. Paste in lat long values from the dialog
   1. Move the coords down one line
   1. Name the fence for display in MADmin maps by having the first line in the format of "[test1]"
1. You now have a geofence that is ready to use in an area

# Areas

Areas in MAD define the area for a worker to work in and what mode they will be in for that area.  For the first one ever, I would go with just plain raid scanning.

1. Get into MADmin settings, click on area at the top.
1. Create a new area, choosing raids_mitm as mode.
1. Name the area, you will find you own convention over time, but for now "test1-raids"
1. Pick the geofence to use, i.e. the one you just made
1. Since you have no data, you need to set init=true with just one round.  More rounds are only necessary for mon-mitm, not pokestop or raid modes.

# Walker

Walker's define how a worker operates.  Best to treat them like your semi-retarded cousin that has difficulty following directions.

1. In MADmin settings, click on walker at the top
1. Create a new walker, calling it "walkertest1"
1. Although not particularly realistic, but merely used as an illustration, we want this walker to just do raid scanning 24/7
   1. Add a new walker area to the walker
   1. Pick the area you just made, i.e. "test1-raids"
   1. Choose coords
   1. Set the walker value to "00:00-23:59" for 24 hour operation.  If you do times across midnite, I won't help you!

# Device

Devices are self explanatory, whether they be ATVs or phones.  It is necessary to restart MAD after adding devices.

1. In MADmin settings, click on devices
1. Create a new one
1. Name it appropriately
1. Set the origin to the same value you set in pd/rgc during device setup
1. Assign the walker you just created
1. Apply settings
1. Restart MAD

# What to expect from MAD

Assuming you setup your device up and followed the directions, you should have a setup that will run.  This will guide you though what to expect and some common errors.

1. Start MAD with the device powered off
   1.  MAD will run through its startup sequence
   1.  You should see something about your area and it being initialized
1. Turn on the device