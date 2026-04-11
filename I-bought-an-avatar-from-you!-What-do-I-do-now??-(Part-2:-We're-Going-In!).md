## Wow that took forever sorry lmao

## You're in Unity!! Waow!!

Actually not really, not yet. We have to make sure everything is installed and good to go!

[Note - Now that I'm using Linux only I kinda don't have access to the VCC anymore. However, the similarities are hopefully enough that it won't hinder you, it's all the same here on out. But you will be only seeing ALCOM from now on. Hopefully this doesn't confuse anyone. >.>]

<img width="1775" height="500" alt="image" src="https://github.com/user-attachments/assets/3ade48d4-834c-45bf-94ea-bab2975275c1" />

This is an example of what you might see with a typical avatar. This is the default things I use for Mobu, my manta ray avatar base. I will be using that base for this example moving forward!

Heads up, if you see the version number and it's green with a green arrow next to it, that means it needs an update! Always back up your files if you need to update major things like the SDK. Just to be safe!

Once everything is installed by clicking the plus circle, or by check boxing all of the ones you need and clicking "install selected" or something like that at the top of the list, you are ready to click "Open Unity" at the top right! :D 

# Okay now we're in Unity. Finally.

So when you're first opening Unity. This thing takes forever. It's having to compile a bunch of file-trash and scripts you don't even see, let alone use.

### It might ask you if you want to enter safe mode at any time. Ignore that all the time.

Once it loads, you will be greeted by this empty af screen. On Linux (in my experiences), some files will show up with glitched thumbnails. It's not exactly caused any issues thus far so hopefully that stays benign.
<img width="2344" height="500" alt="image" src="https://github.com/user-attachments/assets/8f35746a-74fc-4e4c-ada5-d92e97899402" />

Now we must fill it. First and foremost, if you did not install vrcfury or your shader of choice with repository installation (like from part 1) you will need to add all those things in to let it install before you import the unitypackage.

Simply drag and drop each unitypackage in once downloaded into the darker gray Assets box at the lower quarter of the screen. One at a time, make sure you import everything you need! It will hitch, fuss, moan and complain while this happens, just let it do (especially big stuff like Poiyomi!)
<img width="1024" height="405" alt="image" src="https://github.com/user-attachments/assets/2bee8457-9027-42c6-a6fe-a024611ca1cc" />


Then, put your avatar's unitypackage in there! It will look something like this:
<img width="572" height="770" alt="image" src="https://github.com/user-attachments/assets/2428b48d-3e03-435b-b214-3681d15dfe4a" />

Once it's installed, you'll find a folder with your avatar and all its parts in it! Or a bunch of files strewn about thrown directly into your asset folder, I'm not judging.

For my avatars, all you have to do is open up the scene that has what you're looking for in it. It will look like this:
<img width="529" height="216" alt="image" src="https://github.com/user-attachments/assets/080ece2f-56c2-4e1a-9b17-96ce23c91400" />

For example, double clicking on the MainMobuScene file, it will bring up the avatar with most features, without face-tracking. We will talk about adding ft in a later part! ;) If something is missing, you will need to install it. Usually there is a link to what is required. If it isn't please contact me, I may be stupid! :3

Wow, look at this lil guy!
<img width="1625" height="673" alt="image" src="https://github.com/user-attachments/assets/92313774-7fb4-4829-93bc-5a9688a9d5b0" />

## To edit the textures only:

Using poiyomi, they have a choice between using UV sets. For my avatars, I use a collection of them to have a light atlas texture I make for all my bases, and allow for the existence of Substance Painter usable UVs and importable fbxs.

All my bases, UV0 is the SPP file UV set, UV1 is the atlas texture. It can be found here:
Click on the main material, or if you can't find it, click the avatar until it is a solid outline with no bones or contacts showing (for non-colorblind folks it is an orange outline) and you will see the material's name. **Find that in the assets and put it somewhere you can access it.** You'll need it.

## Keep this setting's location in mind when you add your Substance Painter textures, you will have to set it to UV0 to use them.

<img width="715" height="815" alt="image" src="https://github.com/user-attachments/assets/64985742-045e-4659-86a0-82a941bd8666" /> <img width="715" height="815" alt="image" src="https://github.com/user-attachments/assets/65111475-7f20-4caa-96de-ff5d8bc65d56" /> 
<img width="715" height="815" alt="image" src="https://github.com/user-attachments/assets/7f9be38c-21e7-4dce-b1ed-50a73a61de99" />

Now you can drag and drop your new texture into the little box next to the Albedo and TADAA!