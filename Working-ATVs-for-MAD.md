# Foreward

The following is a best faith effort to keep track of ATVs that work with either 32 or 64 bit version of MADrom.  This list does not absolve you of doing your homework in Discord.  The landscape has changed drastically since the start of the 2020.  If there is an ATV that you know works or not, let me know by private message or tag in discord.

For any atv to be used with MAD, 2gb of ram is the minimum.  Do not buy the 1gb version of x96 mini or a95x f1 and expect it to run well, if at all.

As long as it runs, boxes with the same chip will perform in a manner that is indistinguishable from another box that has the same chip.  For example, we started with the tx9s 2/8 s912.  Another found some 3/16 s912 that worked.  I found another 3/16 that works well.  Then I found the ihomelife s912 2/8, which is a tx9s clone.  Moral of the story is to do some research, buy one box and test it.  I would propose a variant of the "he who smelt it, dealt it" principle: if you are willing to ask about one potentially working, you should be willing to try it.

# Regarding use in Atlas

MADrom is designed to provide an easy solution to flashing and setting up ATVs with MAD.  That being said, MADrom has some very specific requirements and works on a limited selection of hardware.  Being good mappers, we procured most of the useable stock of the below ATVs.  For Atlas, one can perhaps find some NOS (new old stock) of the below working ATVs or you will have to venture out on your own to root an ATV with Magisk and then get Atlas running on it.

# Known working for MAD

1. x96 mini+
   1. confirmed working for madrom july 2022.
   1. s905w4 is just a rebranded s905w, might even be slower
   1. unknown but hopefully free from the versioning issues with original x96 mini
1. Ihomelife HLQ Max
   1. appears to be a tx9s clone, only tested on 64bit madrom by myself.
   1. i am currently running 30+ of them, they work fine.
   1. some have had problems flashing, but it is likely too long of cable and/or user error
   1. limited supply, so order now! you can find them on alibaba.
1. tx3 mini
   1. there are a 4 versions now (2021-11-01), only s905w and s905x versions have been proven to work, so avoid the others (discussed below)
      1. s905w version works according to Mag3sticL on [discord](https://discord.com/channels/465247740553592832/590787129458688000/876083418134355989)
      1. StefNotThatSnop found one with s905x chip, posted his procedure on [discord](https://discord.com/channels/465247740553592832/590787129458688000/886230060787445811)
1. x96 mini
   1. Please see its own [page](https://github.com/madBeavis/PimpMyAtv/wiki/x96-mini).  Only specific versions work.
   1. s905w 2/16gb
   1. works on 32 and 64 bit
1. a95x f1
   1. s905w 2/16gb
   1. no known versions that are incompatible with MAD
   1. works on 32 and 64 bit
   1. has mac address issues, i.e. all have the same one.  search for 'unifykeys' in discord or figure out how to do it through MAD.
1. s10 mini
   1. essentially an a95x f1 in a different shell
   1. may be subject to the mac address issues of a95x f1
1. W95 s905w
   1. likely discontinued
   1. reported as working by TiMXL73 on [discord](https://discord.com/channels/465247740553592832/465247740553592835/927247374861078571) for 64 bit version of rom
1. tx9s
   1. s912 2/8gb
   1. works on 32 and 64 bit
1. u2c turbo x/z and r box pro
   1. s912 3/16gb
   1. a couple of us have run these in 32 and 64 bit
   1. rbox does not work with autoconfig, so manual setup on 32 or 64 bit
   1. impossible to find for both
1. X96 Max 4g/32gb s905x2
   1.  See pinned post in #ATV to download this file https://cdn.discordapp.com/attachments/590787129458688000/592783327996674068/howto_install_X96_MAX.pdf
1. a95x r2
   1. verified as working by [SkOODat](https://discord.com/channels/465247740553592832/590787129458688000/809231848815329300)

***

# Not working / partially working MAD

1. tx3 mini
   1. there are currently 2 versions that don't work, as of 2021-11-01
      1. s912 version appeared to work on 32bit for myself, but did not run well with 64bit
      1. apparently an allwinner h313 version [discord](https://discord.com/channels/465247740553592832/590787129458688000/904804396842516530)
1. w95
   1. s905w 2/16gb
   1. only confirmed to be working on 32bit [here](https://discord.com/channels/465247740553592832/590787129458688000/872133967275524116)
   1. could someone please try 64bit and let me know so i may update this information
1. T95
   1. a couple of folks have not had success with this box
   
***

# Exploring new boxes

1. 32bit version of MADrom has a better chance at working on random boxes as the drivers are more generic than 64 bit
1. success has only been had with ATVs that have AmLogic CPUs
1. no one has had luck with allwinner or rockchip based ATV.  there are custom roms, but some of the forums tend to be in russian, which is hard to translate on websites. hopefully someone gets lucky, as these boxes are cheaper than amlogic based ones and actually available.
1. if you want to try another ATV, here are some things to note:   
   1. start by googling `atvname custom rom`.  if no results show success, probably best to just avoid the box
   1. freaktab.com was a good place to begin, but it has close 2021-12-31.
   1. do know you have to pass safetynet, there are some magisk modules that can help, but would consider them untested for our purpose unless someone experience with MAD & ATVs reports back
      1. [link #1](https://forum.xda-developers.com/t/safety-net-fix-for-custom-roms.4255195/)
   1. most custom roms are 32bit, which is only as good as people with shit phones complain more than niantic wants folks to move over to 64bit
   1. 32bit madrom is based off ATV Experience
1. the 64bit roms came from khadas.com to start.  the s905d3 variant has not been explored, could work since it is a s905y3 variant.
1. building custom roms is not for the faint of heart, but there are guides on the internet on how to do such
1. good luck has been had with s912 2/8 and 3/16gb versions, can't say there has been one that has failed to take 32bit madrom and most can do 64bit madrom.  look for ones with android 7.1 version.

*** 

# Purchasing Warnings

If you do purchase from the Chinese auction sites, do make sure you get what you want.  For instance, I have found many ads for ihomelife, but upon closer inspection it is another atv, with the only evidence being the wrong specs for the ihomelife.  They will also try to substitute items, which is fine for 99.9% of atv end users, but we require very specific machines, so do not accept substitutes.