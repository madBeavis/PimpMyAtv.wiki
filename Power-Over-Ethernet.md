Another method to power devices would be to use power over ethernet (POE) switch.  The setup consists of a POE switch, compatible cables and active splitters.  Compared to the relay setup, this method does cost more, but is less of the DIY aspect compared to a relay setup.

You can setup [RebootMadDevice](https://github.com/GhostTalker/RebootMadDevice) or [RebootPoEDevice](https://github.com/muckelba/RebootPoEDevice) to power cycle devices when they lose their shit.  I run the old standalone RMD, as it was running and I have relays in the mix also.  For a new POE setup, I would look at RPD.

For my 3rd build, I went with the recommendation of folks on Discord and went with an used `SF300-48PP 48-Port 10/100 PoE+ Managed Switch` that I got off ebay for $67 shipped.  Powered it up, it worked great.  FYI, the default login credentials are "cisco"/"cisco".  You will have to source a reasonably priced one, but if you go with the one I purchased, it the research has been done in respect to integrating it with MAD.

For splitters, you have to use the active variety.  I got some from [Amazon](https://www.amazon.com/gp/product/B07BP7MB48/ref=ppx_yo_dt_b_asin_title_o09_s00?ie=UTF8&psc=1), as I didn't want to wait a long time to get parts from China via AliWhatever.  Do note that the 12v are cheaper than 5v versions.  Also verify you get the proper sized barrel connector to fit your atv or procure some adapters.

For cables, I got some from where else but [Amazon](https://www.amazon.com/gp/product/B08THY4RPN/ref=ppx_yo_dt_b_asin_title_o08_s00?ie=UTF8&psc=1].  Although probably not necessary, I used Cat8 cables due to larger guage wire compared to lower specification cables.

As with anything, do your research and verify parts are fit for purpose.

Example items are listed below:
* [POE switch](https://www.amazon.com/TP-Link-Compliant-Shielded-Optimization-TL-SG1005P/dp/B076HZFY3F/)
* [POE adapter 5v active- ebay](https://www.ebay.com/itm/5-5x2-1mm-DC-5V-2-4A-Active-PoE-Splitter-Power-Over-Ethernet-802-3af/193152006723?hash=item2cf8c1ba43:g:mWAAAOSwn5JdoABI)
* [POE adapter 5v active - aliexpress](https://www.aliexpress.com/item/4000207537568.html?spm=a2g0s.9042311.0.0.5c184c4dqJ3AYg)
* [POE adapter 5v active - amazon](https://www.amazon.com/DSLRKIT-Splitter-Ethernet-Compliant-IEEE802-3af/dp/B01DOSOCEE/)

My [third build](https://github.com/madBeavis/PimpMyAtv/wiki/%233-Build) is a POE build.  
