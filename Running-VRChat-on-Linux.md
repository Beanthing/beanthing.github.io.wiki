VRChat will run just fine on Linux through Proton. However, there are some issues with some of VRC's systems, such as in world Video and Audio streaming. This will affect things such as rave worlds or in world video players. Luckily there is a pretty easy way to fix this. 

All you will need to do is download the .tar.gz package of the latest version of Proton GloriousEggroll from [here](https://github.com/GloriousEggroll/proton-ge-custom/releases). Then simply extract the package into the steamcompatibilitytools.d folder found here at the following file path with your username in place of <user>:

/home/<user>/.steam/steam/compatibilitytools.d/ 

A note about this file path. Pop\_OS Cosmic seems to have a strange issue with this directory. And will redirect you to /home/kea/.steam/debian-installation. From experience, extracting the Proton-GE package to this directory does not seem to install it properly. 

If you are experiencing this issue when trying to install using your GUI based file browser, you might need to do this extraction using the terminal. 

A final note about using VRC on Linux. If you previously were using OVR Advanced Settings, this will not work on Linux. There is an alternative that is both free and equivalent to use called WayVR. This will be covered in the following section. 