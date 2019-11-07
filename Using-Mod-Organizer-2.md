# Using Mod Organizer 2

You can use the VSCode Papyrus extension with Mod Organizer 2 to help keep your files more organized as you develop a mod. This is especially helpful for Skyrim development because Skyrim CK wants to throw all of your scripts into the same directory with the game's scripts.

MO2 will use user space virtual file system (usvfs) to capture the file creation and write calls from the creation kit and store the files to your own mod directory instead of the game's data directory. This makes things much easier if you want to use git for example to version your files.

## Setup

### 1
If you haven't already then [download and install Mod Organizer 2](https://www.nexusmods.com/skyrimspecialedition/mods/6194).

### 2
Launch Mod Organizer 2 if you haven't already.

### 3
Use the tool menu to **Create Empty Mod** as shown below:

![Create Empty Mod Menu Option](https://i.imgur.com/8DEETfj.jpg)

Name the mod whatever you want, but for the purposes of this guide we will assume that you named it **"Sample Project Mod"**. 

### 4
Select **Tools->Profiles...** and create yourself a profile dedicated to development of this particular mod (name it the same thing as the mod e.g. "Sample Project Mod").

![](https://i.imgur.com/xonXh3s.jpg)

Set this new profile to be active, then disable most of your mods except the ones you want to test with. Make sure to enable "Sample Project Mod". (The reason for having a separate profile per mod under development is that the tool launcher setting described below is profile-specific, so you can switch all your tools easily by changing profile.)

### 5
Select **Tools->Executables...** and set up (or edit if you already did) an executable for Creation Kit as shown below.

![Screenshot ModOrganizer_2019-11-07_15-28-40.jpg](https://i.imgur.com/qMjV7Ip.jpg)

Make sure to check the **Create Files in Mod instead of Overwrite** checkbox and select your new template mod ("Sample Project Mod") from the popup list. Then hit **Apply** and **OK**.

You might also want to set up other tools this way (such as xEdit). Notice that *this setting is profile-specific* so when you switch profile this will go back to default or switch to a different overwrite mod directory depending on how you configured this when each profile was active. Therefore you could be working on two new mods at once, and switching profile would switch all the tools to write to the other mod directory.

### 6

Now launch VSCode and install the papyrus-lang extension if you haven't already. Go into the configuration by clicking the little gear icon. Change the *Mod Directory Path** to match the path of the "mods" directory where MO2 stores your installed mods. It will look something like this:

![Screenshot Code_2019-10-12_07-35-06.jpg](https://i.imgur.com/7Os45fo.jpg)

### 7

Now, in VSCode, click the scroll (papyrus) icon and then click that little menu icon in the upper right of the project explorer. Select **Create ... Project Files** for the appropriate game. (If you disabled a game it won't show up in the menu.)

![Screenshot Code_2019-11-07_15-14-11.jpg](https://i.imgur.com/OJfaBtf.jpg)

This will open a **Select Folder** dialog window. Browse to where your **"Sample Project Mod"** (the empty mod you just created) is and select that as the folder. This will create some files in the directory.

### 8

Now, use **File->Open Workspace...** and browse to the "Sample Project Mod" directory, then select and open the file that ends with the **.code-workspace** extension. If you want, rename the Papyrus.code-workspace file to something else as long as it ends with the extension .code-workspace

### 9 

Launch the Creation Kit with Mod Organizer 2 (you must launch it with MO2 so it will use the usVFS and write to your new empty mod) and use it to create a new plugin ESP. The new ESP file will appear in your new mod directory as long as you did the **Tools->Executables...** configuration properly and launched CK using MO2. Do whatever, create some scripts etc and they will appear in Source\Scripts inside your new mod directory.

Always create new scripts inside Creation Kit because this is needed for usVFS to map the filename properly for CK. Otherwise CK won't "see" the new .psc and .pex files until you quit CK and relaunch it with MO2. You don't absolutely have to do this, but you'll have to quit and reload the creation kit to get it to see the new files so it's less trouble if you do.

### 10

Back in VSCode, open up the **.ppj** file and confirm that everything looks good. Now you can use the **Terminal->Run Task...** to build all of your scripts at once using **Pyro**.

## Questions

Please join us on [the Discord](https://discord.gg/upNN3TJ) if you have any questions.

## Known Issues
If you create a new script or compile the new script for the first time in VSCode, then Creation Kit won't see the files until you quit CK and relaunch it from MO2. This is because of how usVFS maps files (it doesn't watch for new ones created outside of the virtualized process). To work around this when you have CK running, create all new scripts in CK before editing and compiling in VSCode. As long as CK (the usVFS virtualized process) creates a file, it will get mapped. In any case if you forget to do this you can just quit CK and relaunch it to get it to "see" the new script(s) you added. (Make sure to compile them in VSCode before you do this so the new .pex file(s) will also be present on launch.)

**There is a usVFS bug in MO2 2.2.1 that can cause CK to fail to create/update/compile scripts.** (This is unrelated to VSCode and affects any running CK under MO2.) It should be fixed in 2.2.2 when it is released. **Until then ask on the [MO2 Discord](https://discord.gg/vfFd2Pg) for a patch or just download the alpha build of 2.2.2 using the link provided there.**
