# Foreward

Scrcpy is a program used to monitor and interact with ATVs.

# Get the program

The program can be found at their [github](https://github.com/Genymobile/scrcpy).  Scroll down and find the appropriate version for your computer OS, i.e. windows, mac or linux.  You may or may not have to install adb depending on your OS.

# Usage

The most basic usage is one ATV at a time.  For that I use batch files on my windows laptop and bash files on the mint laptop i run MAD on.  FYI, the program doesn't run well without any options.

You can monitor multiple ATVs at once, but that is a more advanced subject and won't be covered here.

You will need to use adb to connect to the ATV.  The roms come configured, so you just need to issue the appropriate command.

There are various options, but just a few for getting going:
1. `-m1024` sets the max resolution.  I use '-m512' once i get them setup and interact minimally.
2. `-b4m` sets the bit rate
3. `--window-title atv056` sets the window title so you can know which ATV you are using
4. `--render-driver=opengl` sets the render driver to opengl, seems more stable on my windows laptop, default on mint

An example commands is as follows: `scrcpy -b4M -m1024 --window-title atv003  --render-driver=opengl`

# Batch file

The link to one of my batch files is [here](https://github.com/madBeavis/PimpMyAtv/blob/master/scripts/simple/Windows/scrcpy_startup.bat).  A more basic bash file is [here](https://github.com/madBeavis/PimpMyAtv/blob/master/scripts/simple/Linux/scrcpy_startup.sh).

# Problems

ATVs aren't exactly highend devices, particularly the s905w based ones.  You will have disconnects.  A device may struggle with scrcpy after flashing, but should clear up in time.

If things get particularly wonky, don't be afraid to do the command `adb kill-server` to restart adb on your computer.
