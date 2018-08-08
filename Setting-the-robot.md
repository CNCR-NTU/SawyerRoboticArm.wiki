# Setting the robot

In this page, we will see how to connect the robot to your computer and get everything ready for the next step.

This is very straightforward, as there are only a few simple steps to set everything. Follow these little checklist : 

## Build the robot

If you just received the robot from Rethink Robotics or elsewhere, you might have to assemble the robot yourself. If you are looking for Git repositories on Sawyer, I believe that it has been done, but here is the link of the official manual just in case :
* http://mfg.rethinkrobotics.com/mfg-mediawiki-1.22.2/images/1/1a/Sawyer_User_Guide_3.3.pdf

The project's team didn't went through the assembling/basic setting of the robot (as far as I know) so we can't really help on this step. Just be very careful and thorough, install the emergency stop correctly and hopefully everything will work out !

## Getting Sawyer's last update

A issue encountered was that the Intera software loaded in the robot wasn't the same version of the one distributed for the computer. These issue can be solved very easily by following the official tutorial (again) : 
* http://sdk.rethinkrobotics.com/intera/Software_Update

The file you have to download is a bit hidden. The link in the tutorial sends you to an outdated version (oopsie) of the Intera software. The good one is here : 
* https://rethinkrobotics.interaforum.com/files/file/37-intera-52232-software-update/

You only need to have a Rethink Robotics account to download. It's perfectly free and even if your account demand must be validated by the team, you will most likely receive a confirmation in one or two days.

## Connecting the robot to your workstation

As simple as it can be : you just need to connect the Ethernet port of Sawyer (located at the bottom of a side of its computer case) to an Ethernet router. Then, connect your PC directly to the same router via another Ethernet cable. And that's it. We will check if the connection is working fine in the **Installing the software** page.

## Turn on the robot

Turning on the robot will allow you to check if the robot is working fine and is running on the right mode. It is supposed to : 
* Show its "face" on the screen (two eyes on a white background)
* Take an awful lot of time loading
* Finally print "Preparing to boot in Intera mode..." in red on top of the face
* Move a tiny bit randomly as it is starting and show a Intera SDK background image of its screen

If it doesn't after 10 minutes, it is a bad sign. You may have booted in Intera mode either than in Intera SDK mode. Look again in the **Getting Sawyer's last update** section. The tutorial shows you how to change the booting mode of Sawyer.

And normally it's done ! Let's go directly to **Installing the software and setting your workstation** to configure your PC.