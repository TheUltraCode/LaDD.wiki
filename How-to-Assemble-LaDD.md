## Required Hardware

LaDD was designed around a Raspberry Pi 3, so most of the parts listed below are thus for the Raspberry Pi 3. Here is a list of all of the parts that "make up" LaDD's hardware, as well as the *strongly* suggested accessories to use LaDD, with links to the product pages' URLs (if deemed necessary):
* Raspberry Pi 3 Model B
* Micro SD card (for the Raspberry Pi 3) (minimum requirement = ~8 GB; suggested maximum = 16 GB)
* Raspberry Pi Camera V2
* Adafruit Raspberry Pi Camera Board Case with 1/4" Tripod Mount ([[https://www.adafruit.com/product/3253]])
* Adafruit Flex Cable for Raspberry Pi Camera - 24" / 610mm (used to replace the smaller one that comes with the Raspberry Pi Camera V2) ([[https://www.adafruit.com/product/1731]])
* Adafruit PiTFT Plus Assembled 480x320 3.5" TFT + Touchscreen ([[https://www.adafruit.com/product/2441]])
* Piezo buzzer
* 2.5-4" Pair of electrical wires (plastic/rubber-insulated copper wire, etc.)
* A dedicated wire stripper (or something that will work just as well)
* A Soldering Kit
* SparkFun OBD-II UART ([[https://www.sparkfun.com/products/9555]])
* SparkFun FTDI Basic Breakout - 3.3 V ([[https://www.sparkfun.com/products/9873]])
* SparkFun OBD-II to DB9 Cable ([[https://www.sparkfun.com/products/10087]])
* RAMMount RAM Twist-Lock™ Suction Cup Mount with 1/4-20 Camera Threaded Adapter ([[http://www.rammount.com/part/RAM-B-224-1-366U]])
* (Potentially) Washers (Quantity: >=2)
* USB(Type A)-to-Micro-USB cable
* USB(Type A)-to-Mini-USB cable
* In-car 5 V cigarrette lighter USB (Type A) charger

Note: If the RAMMount mount above does not already come with one, you will need to get a 1/4"-to-1/4" screw. We borrowed one for the competition that did not come with one, so we had to by such a screw, which, because of its length, we also  put two washers onto the screw before we attached the Raspberry Pi Camera case (with the Raspberry Pi Camera V2 inside) to it so that the screw would not touch the camera board itself through the case. Although we did not use it ourselves, Adafruit sells such a screw as a "screw adapter":
* Adafruit 1/4" to 1/4" Screw Adapter ([[https://www.adafruit.com/product/2632]])

although on without a central "block" would probably be better if one could find one.

However, this list excludes all of the parts used on what was called the "extension board" (designed by fellow teammate John "Trey" Foreman and printed by OSH Park), which had three functions: one, take the power from a cigarrette-lighter barrel-jack charger and "clean it" for it to be used by the Raspberry Pi 3; two, provide a place for the Piezo buzzer; and three, act as a place to mount the Raspberry Pi 3 on top of it and the aforementioned SparkFun OBD-II UART Board with its SparkFunFTDI Basic Breakout mini-board below it. Such a list of those additional parts might be put up in this wiki at a latter date.

Also note that I am only listing parts LaDD as a whole uses *in-vehicle*, not just using the Raspberry Pi 3 alone. To use the Raspberry Pi 3 outside of a vehicle environment to get the whole thing set up, I would suggest these parts:
* Usual computer parts (Monitor, USB keyboard and mouse)
* Wall-outlet 5 V USB (Type A) charger
* M2.5 Male-Female Threaded Hex Standoff (Quantity: 4) ([[https://www.mcmaster.com/#93655A008]])
* M2.5 Steel Hex Nut (Quantity: 4) ([[https://www.mcmaster.com/#90592A006]])

Note: The last two parts in the list immediately above are used to keep the Raspberry Pi 3 above the surface it is on. We used them, in addition to the following:
* M2.5 18-8 Stainless Steel Phillips Rounded Head Screws ([[https://www.mcmaster.com/#92000A102]])

to assemble LaDD together, with the Raspberry Pi 3 screwed to the extension board, and the OBD-II UART board bolted to the extension board.

---
## Initial Assembly

With everything ready, it is now time to assemble the hardware of LaDD together.

### Step 1: Bolt Standoffs to Raspberry Pi 3

This step is relatively easy to do: at each of the four mounting holes on the Raspberry Pi 3's board, insert the standoff through with the threaded side facing upward, then screw on the nut tightly, and your done.

### Step 2: Attach Longer Ribbon Cable to Pi Camera and Raspberry Pi 3

Next, remove the standard-length cable from the Pi Camera V2 module if currently attached, and attach the longer Adafruit cable to it, then attach the cable to the Raspberry Pi 3's camera slot, which is the one between the audio jack and HDMI port.

### Step 3: Connect Piezo Buzzer to Adafruit PiTFT Touchscreen via Solder Connection

Links:
* Raspberry Pi Models A & B GPIO Setup [[https://www.raspberrypi.org/documentation/usage/gpio/]]
* Picture of the Bottom of Adafruit's PiTFT Touchscreen ([[https://www.adafruit.com/product/2441]])

**\*\*\* WARNING: THIS STEP REQUIRES THE USE OF A SOLDERING KIT, A POTENTIALLY HAZARDOUS PIECE OF EQUIPMENT THAT CAN CAUSE SEVERE BURNS AND DAMAGE THINGS WITH THE HOT SOLDER IT PRODUCES, SO TAKE THE PROPER PRECAUTIONS! I CANNOT SAY WHAT THOSE ARE EXACTLY, BUT THAT IS WHAT THE INTERNET IS FOR! \*\*\***

Okay, this step is the *most* intensive part of this hardware assembly phase of setting up LaDD. This gives LaDD the ability to provide (although limited) an audio warning to the driver using LaDD. You are going to need to break out that soldering kit and 2.5-4" pair of electrical wires.

Open the two links provided above. One is the official Raspberry Pi Foundation's page on the GPIO setup of the original Raspberry Pi 1 Models A and B (scroll down until you find the picture under the heading "Physical Numbering"). The other is Adafruit's PiTFT page, the same one as above. Find the image displaying the back of the PiTFT touchscreen with a quarter next to it, which is most likely the fifth one in the selection available, and then click on it. These two pictures will help you complete this step.

Okay, now that everything necessary is in reach, we can begin. First, take your PiTFT touchscreen you should have at hand and look at the naked 2X13 group of GPIO pins. As should be clearly seen in the image from the Adafruit page, there is a "1" in an obtuse triangle next to the #1 GPIO pin, which is located on the end of the 2X13 group next to the covered 2X20 group of GPIO pins. Locate that on your own touchscreen. Now that you have found it, refer to the Raspberry Pi Foundation's page and look at that "diagram" showing the "physical numbering" as well as the type of the GPIO pins of the 2X13 GPIO pin group. The pin denoted by the "1" next to the pin on the touchscreen is the "1" on the "diagram," the pin "above" of the # "1" pin on the touchscreen is the "2" pin, and so on. You should now be "oriented" with the layout of the GPIO pins on the touchscreen, as well as be able to find their "physical numbering" and their type (3.3/5 V, ground, or GPIO).

Now, for some soldering! Prepare the soldering kit by getting the needle warmed up and strip the pair of wires at both ends. With your materials ready, you need to find the GPIO pins to solder the wires to. Referencing the Raspberry Pi Foundation's page's "diagram," find the physical #"12" "yellow" "GPIO" pin, which, if you look at the other "diagram" based around GPIO numbers that you might have seen at the top of the page, is GPIO pin #18. Solder the end of one of the wires you have to *that* GPIO pin on the touchscreen **at an angle as close to 90 degrees perpendicular as possible** (so that you can attach the touchscreen completely to the Pi without having to deal with any additional "height" the wires might have "created"), being careful not to accidentally "link" that pin with any of the others with solder. Next, find the physical #"14" "black" "ground" pin, which is in fact just to the "right" of physical #"12", the one that you just soldered one of the wires to. Solder the end of the other electrical wire to *that* ground pin, again **at an angle as close to 90 degrees perpendicular as possible** and again being careful not to "link" pins with solder.

We are almost done with soldering! All that needs to be done now is to solder the other end of those wires to the Piezo buzzer. If I am correct, it does not matter which wire you attach to which "end" of the Piezo buzzer, just that each wire has its own end.

Once you have soldered the Piezo buzzer to the wires, and the wires to the touchscreen, you are done with soldering! I would not suggest putting the touchscreen onto the Raspberry Pi 3 yet, although I do not know of any possible problems it could cause while setting up the Pi. It's not necessary yet, so you do not need to do it yet. However, when you choose to attach the touchscreen, make sure to loop the wires and the Piezo buzzer out from under the touchscreen (with the wires going between the GPIO pin group and the USB ports on the Raspberry Pi 3, if the wires face inwards towards the center of the touchscreen, for example). Also, when you do attach the touchscreen, we recommend "putting" the ribbon cable for the Pi Camera between the USB + Ethernet ports on the Raspberry Pi 3 and the touchscreen, so that the cable seems as though it is "coming out" from above the USB + Ethernet ports.

### Step 4: Put Pi Camera into Its Case and Attach Case to the RAMMount Mount

This is another easy step, and the last of the "Initial Assembly" steps. First, if the RAMMount mount did not come with a 1/4"-threaded screw already, screw on the one you bought onto the RAMMount mount, then screw on the Pi Camera Case onto the mount's screw. If the screw comes all the way through the case's 1/4"-threaded hole, then remove the case from the screw and keep adding washers before the case until the mount's screw does not "enter" into the case after reattaching it. Once enough washers have been added, screw on the case tightly for the last time.

After that, place the Pi Camera board into the Adafruit Pi Camera Case and snap the halves of the case together. Obviously, make sure the lens side of the Pi Camera is facing the clear side of the case with the small hole meant for the Pi Camera lens and not the 1/4"-threaded-hole side.

And that's it for the "Initial Assembly" phase. Next is dealing with the software-side of LaDD, which is a *lot* more difficult and longer to complete than this phase. Get ready to spend a day or two on the next phase.

---
## Software Setup

Now moving on to getting LaDD's software up and running. Make sure you set enough time to complete this entire phase. Also, **if you begin this phase's Step 3, make sure you complete it before doing anything else with your Raspberry Pi 3**.

### Step 1: Installing the Raspbian OS

For LaDD, we decided to use the Raspberry Pi Foundation's official OS, so the entire software setup phase and use is centered around this Linux distribution. You could use other Linux distributions built for the Raspberry Pi 3, but I cannot guarantee that you will be able to setup LaDD as it is currently meant to be setup, nor that LaDD with will as it is intended to (although there is a pretty good chance it could). **Do not** use the Windows 10 IOT Core "distribution," as this entire project is centered around Linux!

Depending on how you want to install Raspbian, there's the beginner friendly NOOBS installation image ([[https://www.raspberrypi.org/downloads/noobs/]]) and the plain Raspbian image ([[https://www.raspberrypi.org/downloads/raspbian/]]). For this project, I would highly recommend either the regular NOOBS image (which I believe is the same as the Raspbian PIXEL image) or the regular Raspbian PIXEL image itself, as they provide the complete Raspbian OS with plenty of extra tools and software and should make setting up LaDD easier. I am unsure of what the Raspbian Lite image leaves out exactly, and the NOOBS Lite image makes it so you have to pull a Raspbian image from the Internet, as it does not come with one, making installation of Raspbian a bit more complicated.

Here is a helpful guide on preparing the SD card you have bought for LaDD for the installation process and how to install Raspbian on it ([[https://www.raspberrypi.org/learning/software-guide/quickstart/]]).

After you have completed the installation phase and you have booted onto the Raspbian desktop, I would highly suggest you update your Raspbian image. To do so, open a "Terminal" window and enter the following (ignoring the quotes): "sudo apt-get update && sudo apt-get upgrade -y". I would also, just in case it was not installed already, to install git, which will allow you to clone this repository. To do so, run "sudo apt-get install git git-core git-man -y" in the Terminal. I would then suggest afterwards to reboot the Raspberry Pi 3, which you can do while still in the Terminal by running the command "sudo reboot".

Later on, after you have cloned this repository to your Raspberry Pi 3, if you want a script that automatically runs the "sudo apt-get update && sudo apt-get upgrade -y" command, located in this repository's "setup_files_for_LaDD" directory, there is an "update_everything.sh" script that you can execute in the terminal by either clicking on it and selecting "Execute in Terminal" (I recommend selecting this option instead of the "Execute" option), or by navigating to that directory in the Terminal and entering "./update_everything.sh".

### Step 2: Cloning This Repository

This step downloads this entire repository to your Raspberry Pi 3 for you to use and allows for it later to be update. This should be self-explanatory.

Whenever I refer to "this repository" later on in this lengthy tutorial, I am referring to the clone of this repository that you have made.

### Step 3: Installing the Adafruit-Touchscreen-Compatible Kernel and Doing the Additional and Lengthy Yet Required Setup

This step will enable the ability for the Adafruit Touchscreen to work on the Raspberry Pi 3. Before you begin this step, shutdown the Raspberry Pi 3, disconnect it from all power, and attach the touchscreen to the Pi. Then, turn back on the Raspberry Pi and prepare for an in depth and complicated setup.

**Warning: to make this as painless as possible, do NOT restart the Raspberry Pi until I say so. Doing so may make this process a bit more difficult than it needs to be.**

First, head over to this link ([[https://learn.adafruit.com/adafruit-pitft-3-dot-5-touch-screen-for-raspberry-pi/detailed-install]]); this website can also be navigated to by going over to the touchscreen's product page on Adafruit's website and clicking on that hyperlinked text that goes along the lines of "We've created a custom kernel package based...", then clicking on the "Detailed Installation" link on the side "list" of links. This is where the instructions to do the manual installation of the specialized kernel are located. Go ahead and begin the tutorial, and work your way until you get to the editing of the "/boot/config.txt" file. I would suggest to type "leafpad" instead of "nano" for those unfamiliar to nano where it asks you to type into the terminal "sudo nano /boot/config.txt", as leafpad is like Notepad in Windows. After opening "config.txt", scroll down to the bottom of the file, then enter the lines of text they tell you to enter. After finishing, save, then close the file by going under "File" then "Exit" instead of "X-iting" the window (this is, I would say, *the* proper way to close text and other files opened from the terminal). For reference, I have provided the file that is on our original LaDD's Raspberry Pi 3 under the "example_files" directory in LaDD's repository ("config(boot).conf") that you have already cloned to your Pi. This next part is important: While the "speed" and "fps" options do not matter (they are of personal choice; whatever value you choose is up to you), the "rotate" option needs to be set to 270, as it is in our Pi's.

Next, the instructions say to shutdown or reboot the Pi. Like I said earlier, *DO NOT*! Instead, skip ahead to the part where they are editing the "modules.conf" file in the "/etc/modules" directory. Open that file (either with leafpad or nano). Now, we are going to kill two birds with one stone: We are going to both add lines for the touchscreen *and* the Pi Camera. Refer to the "modules(etc).conf" file in this repository's "example_files" directory to see what you need to have in your "modules.conf" file. The "i2c-dev" line in mine, I have no idea what that sets up, but if you do not have it already in your own file, I do not think it will hurt to put it in there after the lines that start with "#" (which designate "comments"). Next, you *must* add "bcm2835-v4l2" on the next line below it, which enables support for the Pi Camera at least with OpenCV, to my knowledge, and after that the "stmpe_ts" line for the touchscreen.

Skip ahead then to the part where they want you to create a "99-calibration.conf" file. Do go ahead with executing the command "sudo mkdir /etc/X11/xorg.conf.d" ***if*** the directory "/etc/X11/xorg.conf.d" does not already exist on your Pi. Then, instead of creating your own "99-calibration.conf" file, copy the "99-calibration(etc).conf" file from this repository's "example_files" directory, copy it into that directory, and finally rename it to "99-calibration.conf" (the "(...)" parts of all of those files in the "example_files" directory were added by me to designate under which root directory they are located in; in essence, they were to help me and you to correctly refer to each file, but interfere with the "function" of each file, so if you want to use any of the files under "example_files", remove the "(...)" part from their names. You may have already noticed too that I entered on the line that begins with "#Path: " in each of the files to designate where I have pulled them from our Pi). Note: the reason why the 3800 and the 3900 have switched places is to insure the proper setup of the touchscreen under the configuration that I am providing you with.

This next part is just to provide the tools if you want to calibrate the touchscreen personally later if the current calibration is not up to snuff with you. Skip all the way to the end of the tutorial on that page and click the "Resistive Touchscreen Manual Install & Calibration" button or go to this link ([[https://learn.adafruit.com/adafruit-pitft-3-dot-5-touch-screen-for-raspberry-pi/touchscreen-install-and-calibrate]]). Skip to the part where they want you to run the following in the terminal: "sudo apt-get install evtest tslib libts-bin". Go ahead and do it. The rest tells you how to use the provided tools. Note: after running the tools, make sure that in the "99-calibration.conf" file from earlier, which is the file that the tools edit, that for "Option "Calibration" " option, that you have numbers in the following "AAAA BBB CCC DDDD" order (the letters just representing numbers; they are just for illustrative purposes; do not actually set "Option "Calibration" " to that!). If you do not, it could screw up the "rotation" of the touchscreen that we have previously set.

Okay, we are now done with Adafruit's tutorial, but we are not done yet! You can read the other parts of it if you want. Note, though, that that tutorial was meant for I think their other touchscreen's for the Raspberry Pi 1, oddly enough, and doing that mostly remotely on a Windows computer (I think?). In short, you can look at the tutorial, but most of the things they state to do are just not necessary in our instance. However, the "HELP! (FAQ)" page is useful if you encounter problems with your touchscreen.

There are just three more things left to do (in regards to the touchscreen), so hang on!

First, navigate to the "/usr/share/X11/xorg.conf.d/" directory in the file explorer on the Pi. There should be a "40-libinput.conf" file. Either rename it to "40-libinput.conf.old" (as I have as shown under "example_files") and, if you want (I would suggest doing this *just* in case), move it to, say, your profile directory ("/home/*whatever-your-user's-name-is*/"), or, a more serious action to take (I would not suggest this), just delete the file. This file overrides other files that enables the touchscreen on boot time, so you *must* somehow disable or delete this file.

Second, navigate to the "/usr/share/X11/xorg.conf.d/" directory, if it exists (if not, navigate to "/usr/share/", then to "X11/" if that exists, and if "X11/" does not create it, then create inside of "/usr/share/X11/" the directory "xorg.conf.d"). There, copy into it "99-fbdev(usr).conf" from the "example_files" directory in this repository that you have cloned already, and rename it to "99-fbdev.conf". This file gives you the ability to switch between having the Raspberry Pi 3 displaying, well, anything either on the display hooked up to its HDMI port, or on the Adafruit touchscreen. When the file exists as "99-fbdev.conf" when the Raspberry Pi 3 is booting, nothing is displayed on the touchscreen even as it still takes input and instead everything is displayed on the connected HDMI display, effectively making the touchscreen a touchpad. If "99-fbdev.conf" does not exist as "99-fbdev.conf" when the Pi is booting, then everything is displayed on the touchscreen, except only the booting screens being displayed on the HDMI display.

Third and finally, we are going to take advantage of that "99-fbdev.conf" file's properties with a simple script that I have already created. Copy "change_display.sh" from the "setup_files_for_LaDD" directory in this repository onto your desktop. What this script does is rename the "99-fbdev.conf" file to "99-fbdev.conf.old" if it is currently named "99-fbdev.conf", or rename it to "99-fbdev.conf" if it is currently named "99-fbdev.conf.old", and then displays a message in a terminal window (if you choose to "Execute [It] in Terminal" when you double-click it) stating which display, upon reboot, that will display anything. Note that as of now, when you reboot the Pi for *all* of these changes (so many of them!) to take effect that you have just made, visual output is still routed to the connected HDMI port, so you do not need to run this file now (it might not even work; see below in the next paragraph for a possible explanation). Whenever you want to take the Pi and assemble and use LaDD with it, run this file beforehand, and vice-versa.

And ***NOW*** reboot the Pi. I believe everything should work as I expect to work, with the touchscreen kernel in place, and the touchscreen functioning. *However*, before doing anything, check one more thing. In the same folder as "99-calibration.conf" ("/etc/X11/xorg.conf.d/"), check to see if there is a file also named "99-fbdev.conf". Now, I believe this file takes over when the file also named "99-fbdev.conf" in "/usr/share/X11/xorg.conf.d/" is "disabled", telling the Pi to display things on the touchscreen. If there is no such file named "99-fbdev.conf" in "/etc/X11/xorg.conf.d/", then just copy "99-fbdev(etc).conf" from the "example_files" directory into that directory, rename it to remove the "(etc)" part (naturally), and finally reboot. From here on out, the touchscreen should be fully configured. To truly test the touchscreen, run "change_display.sh", reboot, and try using the touchscreen. If it is not working as expected, run "change_display.sh" *with your mouse*, reboot, and edit the "99-calibration.conf"'s "Option "Calibration" " and "/boot/config.txt"'s "rotate" option until things work as expected, although, with what I have made you do, I hope you do not have to do this.

### Step 4: Downloading, Compiling, and Installing OpenCV

With the touchscreen behind us, we can move on to, as the name of this step says, "downloading" the source code, "compiling" it, and "installing OpenCV". I have tried to make this step as simple as possible. Go to the "setup_files_for_LaDD" directory in this repository and follow the instructions in the "SETUP_README.txt" file. I would *highly* suggest running in terminal *while in a terminal*. Open a terminal, navigate to the "setup..." directory, then run each file by typing "./*whatever-the-name-of-the-file-is*". This will allow you to see if there are any errors that result when you execute the files, which will then allow you to troubleshoot them. You can go ahead and open up the ".sh" files in a text editor of your choice to see what they are doing when you execute them.

Note that the OpenCV source code is being pulled from its GitHub's master branch when "get_OpenCV_source_code.sh" is ran. If you later want to download an updated version of OpenCV's source code to re-compiled and installed, you can just run "update_OpenCV_source_code.sh" in the terminal, then run "build_and_install_OpenCV.sh".

When you get to running the file "build_and_install_OpenCV.sh", I have it run just the "make" command without the "-j 4" flag option, because when I tried to run "-j4" (that is exactly how I was told to type in according to a tutorial that I used to compile and install OpenCV on our Raspberry Pi 3), it would produce errors, so instead of trying to leverage all four cores the Pi has to offer, I just ran "make" utilizing one of the Pi's core. I believe how you should type the flag option is "-j 4", not "-j4", but I have not tried it. If you want to try to speed up the build process of OpenCV from multiple hours using just the "make" command without the "-j" flag option to an hour or two, then open up the "build_and_install_OpenCV.sh" file and add " -j *number-of-cores-you-want-to-use-(e.g.4)*" after "make". Again, run this file in terminal while in one, so you can see any errors if they do arise.

The tutorials that I used to help me make these files are as follows:
* [[http://www.pyimagesearch.com/2016/04/18/install-guide-raspberry-pi-3-raspbian-jessie-opencv-3/]]
* [[http://pklab.net/index.php?lang=EN&id=392]]

The latter one mentions as a first step to remove the OpenCV libraries (version 2.4.X) that the Raspberry Pi 3 come with. You do not need to do this, as the OpenCV libraries that we are building (version 3.X.X-dev) are "found", not the ones that are already come pre-installed. If you do want to get rid of them anyhow, just run the "sudo apt-get remove libopencv*" command, not the "autoremove" one, as that removes packages that the package manager "thinks" are being used. I highly suggest just not running the "autoremove" one.

### Step 5: Installing Additional Packages

This step will make sure that other packages LaDD uses that were not already installed in the previous step are installed. First, we need to update the version "pyserial". This is extremely crucial for the "obd" package that we are going to install soon to work. First, uninstall the apt-get repository's one by running the following:

    `sudo apt-get purge python3-serial`

Then, install the pip3 version:

    `sudo pip3 install pyserial`

Next, install "obd":

    `sudo pip3 install obd`

Moving onto the last package of importance: Pillow. It is a fork of the PIL (Python Image Library) that is constantly updated and is not depreciated. First, we need to uninstall the apt-get repository's one:

    `sudo apt-get purge python3-pil`

    ! Note: by doing this, the follow packages will have "no other option but to be removed" by apt-get, because they must be tied to the apt-get version of Pillow (python-sense-emu python-sense-hat python3-sense-emu python3-sense-hat sense-emu-tools sense-hat). These however, will not be necessary to LaDD at all, although without these packages, I believe any "HAT" for the Raspberry Pi 3 will not work. Also note that if 



### Step 6: Place and Edited a Helpful, Provided Script to Run LaDD

This step will provide an easy way for you the user to run LaDD's software when you are using the touchscreen. I have provided an executable script named "run_LaDD.sh" in the "setup_files_for_LaDD" directory that, when ran, starts up LaDD's software (the code from this repository you have downloaded). Copy this file to the desktop, open it up in a text editor of your choice, and on the first line after "cd", provide the path to the directory of this repository's "root" where "main.py" is located (e.g "~/LaDD"). Save the file, then whenever you want to run LaDD, run it, but this time, I would suggest just clicking the "Execute" option, to not have that terminal window popping up, as there is no need for it. Any thing that LaDD would want to tell you should be displayed by the user interface of LaDD, not via text printed to a terminal.

### Step 7 (Bonus): Automatically Setting Num Lock on Your Keyboard When You Boot the Raspberry Pi 3

This step is unnecessary, but a nice feature to enable to have if you like to not have to hit the Num Lock button on your keypad on or not on your keyboard. You can find instructions on how to enable this feature in the "setting_up_numlock_at_boot.txt" file under "setup_files_for_LaDD". This feature was deemed necessary when earlier in the PA Governors STEM Challenge (the competition that spawned LaDD) when we originally planned to use a USB keypad and a 20x4 Adafruit monochrome character LCD screen for the user-interface/user-input, but with the inclusion of the Adafruit touchscreen, those other parts were not required any more and this feature not required anymore.

And that is it for the "Software Setup" phase. Congratualtions for making it this far! There is one more phase before LaDD is complete and fully operationaly.

---
## Final Assembly

Finally, with both the software and hardware sides complete, it is time to assemble LaDD! First, shutdown the Pi and prevent any power from going to it, if that is not the case already. Second, remove the touchscreen, if it is not already removed. Third, attach the Pi Camera's ribbon cable to the Raspberry Pi, making sure that the cable is directed to "come away" from the Pi over the USB and Ethernet ports. Fourth, reattach the touchscreen, making sure that the Piezo buzzer is routed away from the bottom of it. Now, if you just want to work on the software of LaDD, you are ready! Just make sure to comment out all of the lines of code dealing with the OBD connection and the Pi camera after the tests in "main.py" (more on that later in "How to Use LaDD").

If you want to go ahead and put this into your vehicle and use it, it is going to be a bit more difficult, in a way that I cannot explain to you how to exactly do it. First, power on the Pi again and run "change_display.sh" so that the display output is routed to the touchscreen. Second, make sure you connect that SparkFun FTDI Basic Breakout mini-board to the prongs on the main SparkFun OBD-II UART board before going into your vehicle. Next, bring with you into your vehicle the SparkFun OBD-II to DB9 cable, the SparkFun boards that you have attached to each other, both USB-to-X cables, the USB cigarette charger, and LaDD itself (the Pi with the touchscreen and the attached Pi camera on the RAMMount). Now the best you are going to be able to do is set up LaDD and keep in, if you have such a place in your vehicle, your cup-holder/free-flat-space area between the driver seat and the front passenger seat. Hook up the OBD-II to DB9 cable's OBD-II end to your OBD port (you should have one if your car is from 1996 or on), and its other end to the serial port on that SparkFun combo board. Then connect that board to your Pi via the USB-to-Mini-USB cable. Attach the RAMMount right underneath your rear-view mirror, most preferably centering it as much as possible. **Warning: with the camera cord visably dangling from the RAMMount next to the rear-view mirror to below your dashboard, it *might potentially* violate some safe driving laws. I am not an expert in this field, so do some research into this matter, and try not to get into trouble doing this. I do *not* support unlawful actions, and it is not my fault for anything you do. (I know this is not exactly a truly legal statement, but please interpret this as such!).**

Finally the moment of truth. Connect the USB-to-Micro-USB to the Pi and to the USB cigarette charger. Turn on your vehicle, plug in the charger to a cigarette-lighter port in your vehicle, and wait for the Pi to boot. After booting, run the "run_LaDD.sh" script, wait for it to start up, and you will be met with the user interface of LaDD. Navigate to the "Camera" tab, click (or tap in this case) the combobox, which has the current value "Full Frame" selected, and select the "Region of Interest Frame". After doing this, you will see what the camera is seeing in the frame to the right. I would suggest driving to a relatively empty part of a flat and even parking lot to help you center both the RAMMount and the Pi camera (more on this in "How to Use LaDD"). After it is set up, begin driving with the help of LaDD! If you want a comprehensive look on how to use LaDD, go to the next page in this wiki, "How to Use LaDD".

---

Previous: [History of LaDD](https://github.com/TheUltraCode/LaDD/wiki/History-of-LaDD)

Next: [How to Use LaDD](https://github.com/TheUltraCode/LaDD/wiki/How-to-Use-LaDD)