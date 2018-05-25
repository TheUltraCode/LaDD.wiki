## Software Setup

>? - This part of the tutorial on "How to Assemble LaDD" has been updated following the release of Raspbian Stretch.

Now moving on to getting LaDD's software up and running. Make sure you set enough time to complete this entire phase.

>? - Whenever I refer to "this repository", I am referring to the clone of this repository that you will have made.

### Step 1: Installing the Raspbian OS

For LaDD, we decided to use the Raspberry Pi Foundation's official OS, Raspbian, so the entire software setup phase is centered around this Linux distribution.

>! - You could use other Linux distributions built for the Raspberry Pi 3, but I cannot guarantee that you will be able to setup LaDD as it is currently meant to be setup or get it to work as it is intended to. Do **NOT** use the Windows 10 IOT Core "distribution," as this entire project is centered around Linux!

Depending on how you want to install Raspbian, there's the beginner friendly NOOBS installation image ([[https://www.raspberrypi.org/downloads/noobs/]]) and the plain Raspbian image ([[https://www.raspberrypi.org/downloads/raspbian/]]). For this project, I would highly recommend either the regular NOOBS image (which I believe is the same as the Raspbian PIXEL image) or the regular Raspbian PIXEL image itself, as they provide the complete Raspbian OS with plenty of both necessary and extra tools and software that should make setting up LaDD easier, without having to worry about installing them. The Raspbian Lite image comes without a GUI, and the NOOBS Lite image makes it so you have to pull a Raspbian image from the Internet, as it does not come with one, making installation of Raspbian more complicated.

Here is a helpful guide on preparing the SD card you have bought to install Raspbian on ([[https://www.raspberrypi.org/learning/software-guide/quickstart/]]).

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

### Step 3: Setting up the Adafruit Touchscreen

>! - If you begin this step, make sure you complete it before doing anything else with your Raspberry Pi 3.

This step will allow for the Adafruit Touchscreen to work on the Raspberry Pi 3. Before you begin this step, shutdown the Raspberry Pi 3, disconnect it from all power, and attach the touchscreen to the Pi. Then, turn back on the Raspberry Pi and prepare for an in depth and complicated setup.

>! - Warning: to make this as painless as possible, do **NOT** restart the Raspberry Pi until I say so. Doing so may make this process a *bit* more difficult than it needs to be.

To set-up the Adafruit touchscreen, just follow the easy guide that they provide here ([[https://learn.adafruit.com/adafruit-pitft-3-dot-5-touch-screen-for-raspberry-pi/easy-install-2]]). I would just suggest setting up the "PiTFT as [an] HDMI Mirror" - I cannot tell any difference between that and setting up the "PiTFT as [a] Raw Framebuffer Device," though, so I guess it doesn't really matter; as long as you do not set up the "PiTFT as [a] Text Console," then you should be good.

If you wish to do further tweaking to the calibration of your touchscreen, you can follow instructions to do just that here ([[https://learn.adafruit.com/adafruit-pitft-3-dot-5-touch-screen-for-raspberry-pi/touchscreen-install-and-calibrate]]).

Next, we are going to edit the "modules" file in the "/etc/" directory. Open a Terminal and run the following:

    sudo leafpad /etc/modules

At the bottom of the file, add the following line if not already there:

    bcm2835-v4l2

"i2c-dev" deals with the workings of the touchscreen, while "bcm2835-v4l2" enables support for the Pi Camera. You may refer to the "modules(etc)" file in this repository's "example_files" directory to see if your "modules" file stacks up with mine.

>? - The "(...)" parts of all of those files in the "example_files" directory were added by me to designate under which root directory they are located in; in essence, they were to help me and you to correctly refer to each file, but interfere with the "function" of each file, so if you want to use any of the files under "example_files", remove the "(...)" part from their names. You may have already noticed too that I entered on the line that begins with "#Path: " in each of the files to designate where I have pulled them from the original LaDD's Pi).

### Step 4: Downloading, Compiling, and Installing OpenCV

With the touchscreen behind us, we can move on to, as the name of this step says, "downloading" the source code, "compiling" it, and "installing OpenCV". I have tried to make this step as simple as possible. Go to the "setup_files_for_LaDD" directory in this repository and follow the instructions in the "SETUP_README.txt" file. I would *highly* suggest running the provided script files listed in the "SETUP_README.txt" file in Terminal *while in a Terminal*. Open a Terminal, navigate to the "setup..." directory, then run each file as shown earlier:

    ./*whatever-the-name-of-the-file-is*

This will allow you to see if there are any errors that result when you execute the files, which will then allow you to troubleshoot them. You can go ahead and open up the ".sh" files in a text editor of your choice to see what they are doing when you execute them.

>! - **BEWARE! Before you run "build_and_install_OpenCV.sh", because of the line "make -j4" line in the file, do the following:**
>![Configure Your Swap Space Size Before Compiling to 1024MB](https://c1.staticflickr.com/1/882/42292278762_a7084a4f3a_o.png)
>
>**Then after you run "build_and_install_OpenCV.sh", do the opposite:**
>![Configure Your Swap Space Size After Compiling Back to 100MB](https://c2.staticflickr.com/2/1728/42292278712_4c22c5c083_o.png)
>
>*Screenshots taken from [[https://www.pyimagesearch.com/2017/09/04/raspbian-stretch-install-opencv-3-python-on-your-raspberry-pi/]]*.

>? - Note that the OpenCV source code is being pulled from its GitHub's master branch when "get_OpenCV_source_code.sh" is ran. If you later want to download an updated version of OpenCV's source code to re-compiled and installed, you can just run "update_OpenCV_source_code.sh" in the Terminal, then run "build_and_install_OpenCV.sh".

The tutorials that I used to help me make these files are as follows:
* [[https://www.pyimagesearch.com/2017/09/04/raspbian-stretch-install-opencv-3-python-on-your-raspberry-pi/]]
* [[http://pklab.net/index.php?lang=EN&id=392]]

The latter one mentions as a first step to remove the OpenCV libraries (version 2.4.X) that the Raspberry Pi 3 come with. You do not need to do this, as the OpenCV libraries that we are building (version 3.X.X-dev) are "found" by the Python3 interpreter, not the ones that are already come pre-installed. If you do want to get rid of them anyhow, just run the following:

    sudo apt-get remove libopencv*

and not the following:

    sudo apt-get autoremove

as the latter removes packages that the package manager "thinks" are not being used. I highly suggest just not running the `autoremove` one.

### Step 5: Installing Additional Packages

This step will make sure that other packages LaDD uses that were not already installed in the previous steps are installed. First, we need to update the version of `pyserial`. This is extremely crucial for the `obd` package that we are going to install soon to work. First, uninstall the apt-get repository's one by running the following:

    sudo apt-get purge python3-serial

Then, install the pip3 version:

    sudo pip3 install pyserial

Next, install `obd`:

    sudo pip3 install obd

Moving onto the last package of importance: `Pillow`. It is a fork of the `PIL` (Python Image Library) that is constantly updated and is not depreciated. First, we need to uninstall the apt-get repository's one:

    sudo apt-get purge python3-pil

>! - Note: by doing this, the follow packages will have "no other option but to be removed" by apt-get, because they must be tied to the apt-get version of `Pillow` (`python-sense-emu`, `python-sense-hat`, `python3-sense-emu`, `python3-sense-hat`, `sense-emu-tools`, `sense-hat`). These however, will not be necessary to LaDD at all, although without these packages, I believe any "HAT" for the Raspberry Pi 3 will not work. Also note that if at any time `python3-pil` is reinstalled over pip3's `Pillow`, the latter will be in essence "overwritten", and whenever you "import" `Pillow` in Python3, you are using apt-get's version.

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