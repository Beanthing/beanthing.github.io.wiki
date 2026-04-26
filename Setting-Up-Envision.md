To start, you will need to download the latest Envision Appimage from their [GitLab](https://gitlab.com/gabmus/envision)

Next install Monado through your system package manager. For Debian based systems, run the following commands.

<sudo apt update>

<sudo apt upgrade>

<sudo apt install monado-service>

Once the Monado service is installed and you have the Envision Appimage, run Envision.

<img width="744" height="643" alt="Using VRC on Linux_photo_2" src="https://github.com/user-attachments/assets/1db56559-c049-4c4a-bce0-9d492d89bd73" />
 
You will see a window similar to this. If you already have completed your Steam Room calibration, You will not see the warning about the missing SteamVR room configuration. 

First, you need to set your lighthouse driver up. 

You need developer mode enabled on envision. Click on the hamburger menu (three lines on top of each other) that is at the top right of the window. You will get a drop down menu, one of the options will be “Developer mode” 

Once you click on that option, you will see a new pane on the right side of the window as shown below. 

<img width="744" height="643" alt="9_Using VRC on Linux_photo_2" src="https://github.com/user-attachments/assets/a65bd0b5-b681-48af-86a1-89286272ef42" />

Next, click on the toggle at the bottom right of the screen. to enable usage of development profiles. You will see a new option appear at the bottom of the developer console. 

<img width="744" height="643" alt="8_Using VRC on Linux_photo_2" src="https://github.com/user-attachments/assets/14c4fe39-be7b-4f36-b192-0c6098fdc46f" />

This new drop down menu contains different tracker driver profiles. For this example, you will be setting up a Valve Index. Create a duplicate of the Lighthouse Driver so that it can be edited. To do this, click the the button with three dots beside the lighthouse driver profile. A context menu will appear with one of the options being “Duplicate Profile” click this. A popup will appear to edit the name of the new profile. The name is not important. Just make sure that you can remember it. 

Next, you are going to need to edit this new duplicate profile. Select the duplicate profile from the profiles menu, and then click on the same context menu that we used to duplicate the profile before. Select the “Edit Profile” option. 

You will see the following window appear. 

<img width="603" height="585" alt="1_Using VRC on Linux_photo_2" src="https://github.com/user-attachments/assets/f91c9070-ed37-49b1-a152-5cc46bef261a" />

You will only be editing one option in this profile. Scroll down until we reach the OpenVR Compatibility section shown below.

<img width="603" height="585" alt="7_Using VRC on Linux_photo_2" src="https://github.com/user-attachments/assets/63dea222-ba4d-4282-86ed-b4af0e7b2804" />

Then edit the OpenVR Module Type. Change this from xrizer to OpenComposite. The profile will fail to build if you use xrizer. 

<img width="603" height="585" alt="4_Using VRC on Linux_photo_2" src="https://github.com/user-attachments/assets/47876340-f290-4a77-8c73-003e3dea27b3" />

Once that is done, click save and the following message will appear.

<img width="738" height="628" alt="2_Using VRC on Linux_photo_2" src="https://github.com/user-attachments/assets/04db3aa6-4ea4-43be-8e90-def24fe384eb" />

Click yes to trigger a clean build. If this is the first time running Envision, we will most likely get this a message about missing dependencies. Copy the command that is provided in the popup into a terminal window and run it. That should install all missing dependencies. 

Once all the missing dependencies have been installed, click on the three dots at the top right of the window over the developer pane, and click either Build Profile, or Clean Build Profile. Once the build starts, you will see the following window. 

<img width="738" height="628" alt="10_Using VRC on Linux_photo_2" src="https://github.com/user-attachments/assets/386a7fa9-49f5-4eee-bbe1-71851ce01681" />

Let Envision run through the process of building Monado. This can take a few minutes. Once you reach the end, near the end of the build process, the following message will appear, asking if you want to Set Capabilities. 

<img width="738" height="628" alt="5_Using VRC on Linux_photo_2" src="https://github.com/user-attachments/assets/0cd2dfa1-bc02-4870-ad96-817410f870e4" />

Click yes and and let the process run until you see the following message. 

<img width="738" height="628" alt="6_Using VRC on Linux_photo_2" src="https://github.com/user-attachments/assets/07cb9ea5-d23e-40f9-b76d-e08aa659cb71" />

Once you see that the build is done, you can click the close button at the bottom and go back to the main Envision window. 