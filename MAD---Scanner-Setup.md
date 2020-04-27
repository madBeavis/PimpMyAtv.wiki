# Foreward

Initial setup for how to get things running in MAD can be a bit overwhelming for those that are not experienced.  This quick write up is meant to be an easy to follow and implement way to get things running.

# Geofences

Geofences define an area, with the corner points being setup by you.  I prefer to create and edit geofences by using the tools at [geo.jasparke.net](http://geo.jasparke.net/) site.  Some may bemoan the centering of it over the Vancouver area of Canada, but it's benefits far outway that insignificant detraction.
1. Navigate the map to your area of interest.
1. Click on the create button, a dialog pops up.  Put a name in it.
1. Start clicking where you want the corner points.  Close the area by clicking on your start point.
1. You can edit the geofence by clicking on the checkbox just to the right of the geofence name.
1. Once ready to get it into MAD, click on the exp button for the area.  Copy the lat long list from the dialog.
1. Go into MADmin settings
   1. Click on geofence
   1. Create a new one, name it "test1" or whatever you want
   1. Paste in lat long values from the dialog
   1. Move the coords down one line
   1. Name the fence for display in MADmin maps by having the first line in the format of "[test1]"