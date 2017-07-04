## Software Setup

Now moving on to getting LaDD's software up and running. Make sure you set enough time to complete this entire phase.

>? - Whenever I refer to "this repository", I am referring to the clone of this repository that you will have made.

### Step 1: Installing the Raspbian OS

For LaDD, we decided to use the Raspberry Pi Foundation's official OS, Raspbian, so the entire software setup phase is centered around this Linux distribution.

>! - You could use other Linux distributions built for the Raspberry Pi 3, but I cannot guarantee that you will be able to setup LaDD as it is currently meant to be setup, nor that LaDD with will as it is intended to (although there is a pretty good chance it could). Do **NOT** use the Windows 10 IOT Core "distribution," as this entire project is centered around Linux!

Depending on how you want to install Raspbian, there's the beginner friendly NOOBS installation image ([[https://www.raspberrypi.org/downloads/noobs/]]) and the plain Raspbian image ([[https://www.raspberrypi.org/downloads/raspbian/]]). For this project, I would highly recommend either the regular NOOBS image (which I believe is the same as the Raspbian PIXEL image) or the regular Raspbian PIXEL image itself, as they provide the complete Raspbian OS with plenty of both necessary and extra tools and software that should make setting up LaDD easier, without having to worry about installing them. I am unsure of what the Raspbian Lite image leaves out exactly, and the NOOBS Lite image makes it so you have to pull a Raspbian image from the Internet, as it does not come with one, making installation of Raspbian a bit more complicated.

Here is a helpful guide on preparing the SD card you have bought for LaDD for the installation process and how to install Raspbian on it ([[https://www.raspberrypi.org/learning/software-guide/quickstart/]]).

After you have completed the installation phase and you have booted onto the Raspbian desktop, I would highly suggest you update your Raspbian image. To do so, open a "Terminal" window and enter the following:

    sudo apt-get update && sudo apt-get upgrade -y

I would also, just in case it was not installed already, to install git and associated packages, which will allow you to clone this repository:

    sudo apt-get install git git-core git-man -y

I would then suggest afterwards to reboot the Raspberry Pi 3, which you can do while still in the Terminal by running the command `sudo reboot`.

Later on, after you have cloned this repository to your Raspberry Pi 3, if you want a script that automatically runs the `sudo apt-get update && sudo apt-get upgrade -y` command, located in this repository's "setup_files_for_LaDD" directory, there is an "update_everything.sh" script that you can execute in the terminal by either clicking on it and selecting "Execute in Terminal" (I recommend selecting this option instead of the "Execute" option), or by navigating to that directory in the Terminal and entering `./update_everything.sh`.

### Step 2: Cloning This Repository

This step downloads this entire repository to your Raspberry Pi 3 for you to use and allows for it later to be update.

To make this easy for those who are unfamiliar with GitHub, let us have the LaDD repository located in your home directory (/home/*whatever-your-user's-name-is*). Open up a Terminal window. By default, it is "pre-navigated" to your home directory, so no need to do navigating yourself. Then, run the following to clone LaDD to your Raspberry Pi 3:

    git clone https://github.com/TheUltraCode/LaDD.git

And that's it. Git will automatically create a directory named "LaDD" and populate it with the contents of this repository.

To update your clone, just navigate to the LaDD directory via the Terminal, and run:

    git pull master

### Step 3: Installing the Adafruit-Touchscreen-Compatible Kernel and Doing the Additional and Lengthy Yet Required Setup

#### Step 3A: Initial Setup Following an Adafruit Tutorial

>! - If you begin this step, make sure you complete it before doing anything else with your Raspberry Pi 3.

This step will allow for the Adafruit Touchscreen to work on the Raspberry Pi 3. Before you begin this step, shutdown the Raspberry Pi 3, disconnect it from all power, and attach the touchscreen to the Pi. Then, turn back on the Raspberry Pi and prepare for an in depth and complicated setup.

>! - Warning: to make this as painless as possible, do **NOT** restart the Raspberry Pi until I say so. Doing so may make this process a *bit* more difficult than it needs to be.

I will be pulling most of the steps provided below from this tutorial provided by Adafruit itself ([[https://learn.adafruit.com/adafruit-pitft-3-dot-5-touch-screen-for-raspberry-pi/detailed-install]]) (this website can also be navigated to by going over to the touchscreen's product page on Adafruit's website and clicking on that hyperlinked text that goes along the lines of "We've created a custom kernel package based...", and then, after navigating to that hyperlinked page, clicking on the "Detailed Installation" link on the side "list" of links). This link is where the beginning of the instructions to do the manual installation of the specialized kernel are located. In an effort to make this tutorial easier (in the sense of not having me refer you to look and their page, then back at this, and back at their's, etc.), I will copy much of what they have on their page that we will be using onto this page. I will refer to this page and the ones following it somewhat still, though, so open it up in a new tab to have it ready.

First, we are going to need to get access to Adafruit's special touchscreen kernel. Run the follow commands one after the other in a Terminal window:

    curl -SLs https://apt.adafruit.com/add-pin | sudo bash
    sudo apt-get install raspberrypi-bootloader

Next, we are going to edit Raspbian's "/boot/config.txt" file. Still in the Terminal, run the following to open the file:

    sudo leafpad /boot/config.txt

After opening "config.txt", scroll down to the bottom of the file, then enter the lines of text provided below:

    [pi1]
    device_tree=bcm2708-rpi-b-plus.dtb
    [pi2]
    device_tree=bcm2709-rpi-2-b.dtb
    [all]
    dtparam=spi=on
    dtparam=i2c1=on
    dtparam=i2c_arm=on
    dtoverlay=pitft35r,rotate=90,speed=42000000,fps=20

After finishing, save, then close the file by going under "File" then "Exit" instead of "X-iting" the window (this is, I would say, *the* proper way to close text and other files opened from the Terminal, especially ones requiring `sudo` permissions). For reference, I have provided the file that is on the original LaDD's Raspberry Pi 3 under the "example_files" directory in this repository ("config(boot).conf") that you have already cloned to your Pi. This next part is important: While the "speed" and "fps" options do not matter (they are of personal choice; whatever value you choose is up to you), the "rotate" option needs to be set to 270, as it is in our Pi's. If you want more info on the different options, refer to the Adafruit page.

Next, we are going to edit the "modules.conf" file in the "/etc/modules" directory. Still in the Terminal, open the file like before:

    sudo leafpad /etc/modules

Now, we are going to kill two birds with one stone: We are going to both add lines for the touchscreen *and* the Pi Camera. Refer to the "modules(etc).conf" file in this repository's "example_files" directory to see what you need to have in your "modules.conf" file. The "i2c-dev" line in mine I have no idea what that sets up, but if you do not have it already in your own file, I do not think it will hurt to put it in there after the lines that start with "#" (which designate "comments"). Next, you *must* add "bcm2835-v4l2" on the next line below it, which enables support for the Pi Camera at least with OpenCV, to my knowledge, and after that the "stmpe_ts" line for the touchscreen.

Next, we are going to need to place "99-calibration(etc).conf" file that is located in this repository's "example_files" directory that I have provided. In the Terminal, execute the following:

    sudo mkdir /etc/X11/xorg.conf.d

Then, copy the "99-calibration(etc).conf" into the "/etc/X11/xorg.conf.d" directory you just created (if it was not already created), and finally rename it to "99-calibration.conf".

>? - The "(...)" parts of all of those files in the "example_files" directory were added by me to designate under which root directory they are located in; in essence, they were to help me and you to correctly refer to each file, but interfere with the "function" of each file, so if you want to use any of the files under "example_files", remove the "(...)" part from their names. You may have already noticed too that I entered on the line that begins with "#Path: " in each of the files to designate where I have pulled them from the original LaDD's Pi).

>? - If you have looked at the "99-calibration(etc).conf" file I have provided and the one that the Adafruit tutorial wanted you to create, you may have noticed that the 'Option "Calibration"' are different, with the numbers 3800 and 3900 switched. The reason why they have switched places is to insure the proper setup of the touchscreen under the configuration that I am providing you with.

This next part is just to provide the tools if you want to calibrate the touchscreen personally later if the current calibration is not up to snuff with you. Skip all the way to the bottom of the Adafruit page and click the "Resistive Touchscreen Manual Install & Calibration" button or go to this link ([[https://learn.adafruit.com/adafruit-pitft-3-dot-5-touch-screen-for-raspberry-pi/touchscreen-install-and-calibrate]]). Go ahead and run in the Terminal the following:

    sudo apt-get install evtest tslib libts-bin

The rest of the page after the part that tells you to run the above line tells you how to use the provided tools.

>! - After running the tools, make sure that in the "99-calibration.conf" file from earlier, which is the file that the tools edit, that the numbers following 'Option "Calibration"' are in the following "AAAA BBB CCC DDDD" order (the letters just representing numbers; they are just for illustrative purposes; do not actually set "Option "Calibration" " to that!). If you do not, it could screw up the "rotation" of the touchscreen that we have previously set.

Okay, we are now done with Adafruit's tutorials, but we are not done yet! You can read the other parts of them if you want. Note, though, that that they were oddly enough meant for their other touchscreen's for the Raspberry Pi 1 (I think), and that they were doing them mostly remotely on a Windows computer via a "console cable connection" using PuTTY. In short, you can look at the tutorials, but most of the things they state to do are just not necessary in our instance. However, the "HELP! (FAQ)" page in the provided "list" of links is useful if you encounter problems with your touchscreen.

There are just three more things left to do (in regards to the touchscreen), so hang on!

#### Step 3B: Working with Important Files That Affect the Touchscreen

First, navigate to the "/usr/share/X11/xorg.conf.d/" directory in the file explorer on the Pi. There should be a "40-libinput.conf" file. Either rename it to "40-libinput.conf.old" (as I have as shown under "example_files") and, if you really want (I would suggest doing this *just* in case), move it to, say, your profile directory ("/home/*whatever-your-user's-name-is*/"), or, a more serious action to take (I would not suggest this), just delete the file. This file overrides other files that enables the touchscreen on boot time, so you *must* somehow disable or delete this file.

Second, navigate to the "/usr/share/X11/xorg.conf.d/" directory, if it exists (if not, navigate as far as you can, then create the next directory in the path until you reach "/xorg.conf.d"). There, copy into it "99-fbdev(usr).conf" from the "example_files" directory in this repository, and rename it to "99-fbdev.conf". This file gives you the ability to switch between having the Raspberry Pi 3 displaying, well, anything either on the display hooked up to its HDMI port, or on the Adafruit touchscreen. When the file exists as "99-fbdev.conf" when the Raspberry Pi 3 is booting, nothing is displayed on the touchscreen even as it still takes input and instead everything is displayed on the connected HDMI display, effectively making the touchscreen a touchpad. If "99-fbdev.conf" does not exist as "99-fbdev.conf" when the Pi is booting, then everything is displayed on the touchscreen, except only the booting screens being displayed on the HDMI display if there is one.

Third and finally, we are going to take advantage of that "99-fbdev.conf" file's properties with a simple script that I have already created. Copy "change_display.sh" from the "setup_files_for_LaDD" directory in this repository onto your desktop. What this script does is rename the "99-fbdev.conf" file to "99-fbdev.conf.old" if it is currently named "99-fbdev.conf", or rename it to "99-fbdev.conf" if it is currently named "99-fbdev.conf.old", and then displays a message in a Terminal window (if you choose to "Execute [It] in Terminal" when you double-click it) stating which display, upon reboot, that will display anything. Note that as of now, when you reboot the Pi for *all* of these changes (so many of them!) to take effect that you have just made, visual output is still routed to the connected HDMI port, so you do not need to run this file now (it might not even work; see below in the next paragraph for a possible explanation). Whenever you want to take the Pi and assemble and use LaDD with it, run this file beforehand, and vice-versa.

And ***NOW*** reboot the Pi. I believe everything should work as I expect to work, with the touchscreen kernel in place, and the touchscreen functioning. *However*, before doing anything, check one more thing. In the same folder as "99-calibration.conf" ("/etc/X11/xorg.conf.d/"), check to see if there is a file also named "99-fbdev.conf". Now, I believe this file takes over when the file also named "99-fbdev.conf" in "/usr/share/X11/xorg.conf.d/" is "disabled", telling the Pi to display things on the touchscreen. If there is no such file named "99-fbdev.conf" in "/etc/X11/xorg.conf.d/", then just copy "99-fbdev(etc).conf" from the "example_files" directory into that directory, rename it to remove the "(etc)" part (naturally), and finally reboot. From here on out, the touchscreen should be fully configured. To truly test the touchscreen, run "change_display.sh", reboot, and try using the touchscreen. If it is not working as expected, run "change_display.sh" *with your mouse*, reboot, and edit the "99-calibration.conf"'s 'Option "Calibration"' and "/boot/config.txt"'s "rotate" option until things work as expected, although, with what I have made you do, I hope you do not have to do this.

### Step 4: Downloading, Compiling, and Installing OpenCV

With the touchscreen behind us, we can move on to, as the name of this step says, "downloading" the source code, "compiling" it, and "installing OpenCV". I have tried to make this step as simple as possible. Go to the "setup_files_for_LaDD" directory in this repository and follow the instructions in the "SETUP_README.txt" file. I would *highly* suggest running the provided script files listed in the "SETUP_README.txt" file in Terminal *while in a Terminal*. Open a Terminal, navigate to the "setup..." directory, then run each file as shown earlier:

    ./*whatever-the-name-of-the-file-is*

This will allow you to see if there are any errors that result when you execute the files, which will then allow you to troubleshoot them. You can go ahead and open up the ".sh" files in a text editor of your choice to see what they are doing when you execute them.

>? - Note that the OpenCV source code is being pulled from its GitHub's master branch when "get_OpenCV_source_code.sh" is ran. If you later want to download an updated version of OpenCV's source code to re-compiled and installed, you can just run "update_OpenCV_source_code.sh" in the Terminal, then run "build_and_install_OpenCV.sh".

>? - When you get to running the file "build_and_install_OpenCV.sh", I have it run just the "make" command without the "-j 4" flag option, because when I tried to run "-j4" (that is exactly how I was told to type in according to a tutorial that I used to compile and install OpenCV on my Pi), it would produce errors, so instead of trying to leverage all four cores the Pi has to offer, I just ran "make" utilizing one of the Pi's core. I believe how you should type the flag option is "-j 4", not "-j4", but I have not tried it. If you want to try to speed up the build process of OpenCV from multiple hours using just the "make" command without the "-j" flag option to an hour or two, then open up the "build_and_install_OpenCV.sh" file and add " -j *number-of-cores-you-want-to-use-(e.g.-4)*" after "make" on the same line. Again, run this file in a Terminal window, so you can see any errors if they do arise.

The tutorials that I used to help me make these files are as follows:
* [[http://www.pyimagesearch.com/2016/04/18/install-guide-raspberry-pi-3-raspbian-jessie-opencv-3/]]
* [[http://pklab.net/index.php?lang=EN&id=392]]

The latter one mentions as a first step to remove the OpenCV libraries (version 2.4.X) that the Raspberry Pi 3 come with. You do not need to do this, as the OpenCV libraries that we are building (version 3.X.X-dev) are "found" by the Python3 interpreter, not the ones that are already come pre-installed. If you do want to get rid of them anyhow, just run the following:

    sudo apt-get remove libopencv*

and not the following:

    sudo apt-get autoremove

as the latter removes packages that the package manager "thinks" are not being used. I highly suggest just not running the `autoremove` one.

### Step 5: Installing Additional Packages

This step will make sure that other packages LaDD uses that were not already installed in the previous step are installed. First, we need to update the version of "pyserial". This is extremely crucial for the "obd" package that we are going to install soon to work. First, uninstall the apt-get repository's one by running the following:

    sudo apt-get purge python3-serial

Then, install the pip3 version:

    sudo pip3 install pyserial

Next, install "obd":

    sudo pip3 install obd

Moving onto the last package of importance: Pillow. It is a fork of the PIL (Python Image Library) that is constantly updated and is not depreciated. First, we need to uninstall the apt-get repository's one:

    sudo apt-get purge python3-pil

>! - Note: by doing this, the follow packages will have "no other option but to be removed" by apt-get, because they must be tied to the apt-get version of Pillow (python-sense-emu, python-sense-hat, python3-sense-emu, python3-sense-hat, sense-emu-tools, sense-hat). These however, will not be necessary to LaDD at all, although without these packages, I believe any "HAT" for the Raspberry Pi 3 will not work. Also note that if at any time python3-pil is reinstalled over pip3's Pillow, the latter will be in essence "overwritten", and whenever you "import" Pillow in Python3, you are using apt-get's version.

Finally, we install the pip3 version:

    sudo pip3 install Pillow

That's it. All packages used by LaDD have now been installed.

### Step 6: Place and Edit a Helpful, Provided Script to Run LaDD

This step will provide an easy way for you the user to run LaDD's software when you are using the touchscreen. I have provided an executable script named "run_LaDD.sh" in the "setup_files_for_LaDD" directory that, when ran, starts up LaDD's software (the code from this repository). Copy this file to the desktop, open it up in a text editor of your choice, and on the first line after "cd ", provide the path to the directory of this repository's "root" where "main.py" is located (i.e. "~/LaDD", if you did as I instructed). Save the file, then whenever you want to run LaDD, run it, but this time, I would suggest just clicking the "Execute" option, to not have that Terminal window popping up, as there is no need for it. Any thing that LaDD would want to tell you should be displayed by the user interface of LaDD, not via text printed to a Terminal.

### Step 7 (Bonus): Automatically Setting Num Lock on Your Keyboard When You Boot the Raspberry Pi 3

This step is unnecessary, but a nice feature to enable to have if you like to not have to hit the Num Lock button on your keypad on or not on your keyboard. You can find instructions on how to enable this feature in the "setting_up_numlock_at_boot.txt" file under "setup_files_for_LaDD".

>? - This feature was deemed necessary earlier in the PA Governors STEM Challenge (the competition that spawned LaDD) before regionals when we originally planned to use a USB keypad and a 20x4 Adafruit monochrome character LCD screen for the user-interface/user-input, but with the inclusion of the Adafruit touchscreen, those other parts were not required any more and this feature not required anymore.

And that is it for the "Software Setup" phase. Congratualtions for making it this far! There is one more phase before LaDD is complete and fully operationaly.

---

Previous: [Phase 2: Initial Assembly](https://github.com/TheUltraCode/LaDD/wiki/How-to-Assemble-LaDD:-Phase-2:-Initial-Assembly)

Next: [Phase 4: Final Assembly](https://github.com/TheUltraCode/LaDD/wiki/How-to-Assemble-LaDD:-Phase-4:-Final-Assembly)