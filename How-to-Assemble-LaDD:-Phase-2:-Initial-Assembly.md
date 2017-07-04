## Initial Assembly

With everything ready, it is now time to assemble the hardware of LaDD together.

### Step 1: Bolt Standoffs to Raspberry Pi 3

This step is relatively easy to do: at each of the four mounting holes on the Raspberry Pi 3's board, insert the standoff through with the threaded side facing upward, then screw on the nut tightly, and your done.

### Step 2: Attach Longer Ribbon Cable to Pi Camera and Raspberry Pi 3

Next, remove the standard-length cable from the Pi Camera V2 module if currently attached, and attach the longer Adafruit cable to it, then attach the cable to the Raspberry Pi 3's camera slot, which is the one between the audio jack and HDMI port.

### Step 3: Connect Piezo Buzzer to Adafruit PiTFT Touchscreen via Solder Connection

**\*\*\* WARNING: THIS STEP REQUIRES THE USE OF A SOLDERING KIT, A POTENTIALLY HAZARDOUS PIECE OF EQUIPMENT THAT CAN CAUSE SEVERE BURNS AND DAMAGE THINGS WITH THE HOT SOLDER IT PRODUCES, SO TAKE THE PROPER PRECAUTIONS! I CANNOT SAY WHAT THOSE ARE EXACTLY, BUT THAT IS WHAT THE INTERNET IS FOR! \*\*\***

Okay, this step is the *most* intensive part of this hardware assembly phase of setting up LaDD. This gives LaDD the ability to provide (although limited) an audio warning to the driver using LaDD. You are going to need to break out that soldering kit and 2.5-4" pair of electrical wires. Refer to the images below to help you to assemble LaDD easily and effectively.

>![Models A+, B+, Raspberry Pi 2 B and Raspberry PI 3 B: GPIO Setup - Physical Numbering](https://c1.staticflickr.com/5/4021/35534483892_03a52d3126_b.jpg)
>Physical Numbering for the GPIO Pins on Models A+, B+, Raspberry Pi 2 B and Raspberry PI 3 B.
>
>Source: https://www.raspberrypi.org/documentation/usage/gpio-plus-and-raspi2/README.md

>![Models A+, B+, Raspberry Pi 2 B and Raspberry PI 3 B: GPIO Setup - GPIO Numbering](https://c1.staticflickr.com/5/4214/35316171720_e6efe717c2_b.jpg)
>GPIO Numbering for the GPIO Pins on Models A+, B+, Raspberry Pi 2 B and Raspberry PI 3 B.
>
>Source: https://www.raspberrypi.org/documentation/usage/gpio-plus-and-raspi2/README.md

>![Bottom of Adafruit's PiTFT Plus 480x320 3.5" TFT+Touchscreen for Raspberry Pi](https://cdn-shop.adafruit.com/970x728/2441-11.jpg)
>Bottom of Adafruit's PiTFT Plus 480x320 3.5" TFT+Touchscreen for Raspberry Pi
>
>Source: https://www.adafruit.com/product/2441

Okay, now that everything necessary is in reach, we can begin. First, take your PiTFT touchscreen you should have at hand and look at the naked 2X13 group of GPIO pins. As should be clearly seen in the image from the Adafruit page, there is a "1" in an obtuse triangle next to the #1 GPIO pin, which is located on the end of the 2X13 group next to the covered 2X20 group of GPIO pins. Locate that on your own touchscreen. Now that you have found it, refer to the Raspberry Pi Foundation's page and look at that "diagram" showing the "physical numbering" as well as the type of the GPIO pins of the 2X13 GPIO pin group. The pin denoted by the "1" next to the pin on the touchscreen is the "1" on the "diagram," the pin "above" of the # "1" pin on the touchscreen is the "2" pin, and so on. You should now be "oriented" with the layout of the GPIO pins on the touchscreen, as well as be able to find their "physical numbering" and their type (3.3/5 V, ground, or GPIO).

Now, for some soldering! Prepare the soldering kit by getting the needle warmed up and strip the pair of wires at both ends. With your materials ready, you need to find the GPIO pins to solder the wires to. Referencing the Raspberry Pi Foundation's page's "diagram," find the physical #"12" "yellow" "GPIO" pin, which, if you look at the other "diagram" based around GPIO numbers that you might have seen at the top of the page, is GPIO pin #18. Solder the end of one of the wires you have to *that* GPIO pin on the touchscreen **at an angle as close to 90 degrees perpendicular as possible** (so that you can attach the touchscreen completely to the Pi without having to deal with any additional "height" the wires might have "created"), being careful not to accidentally "link" that pin with any of the others with solder. Next, find the physical #"14" "black" "ground" pin, which is in fact just to the "right" of physical #"12", the one that you just soldered one of the wires to. Solder the end of the other electrical wire to *that* ground pin, again **at an angle as close to 90 degrees perpendicular as possible** and again being careful not to "link" pins with solder.

We are almost done with soldering! All that needs to be done now is to solder the other end of those wires to the Piezo buzzer. If I am correct, it does not matter which wire you attach to which "end" of the Piezo buzzer, just that each wire has its own end.

Once you have soldered the Piezo buzzer to the wires, and the wires to the touchscreen, you are done with soldering! I would not suggest putting the touchscreen onto the Raspberry Pi 3 yet, although I do not know of any possible problems it could cause while setting up the Pi. It's not necessary yet, so you do not need to do it yet. However, when you choose to attach the touchscreen, make sure to loop the wires and the Piezo buzzer out from under the touchscreen (with the wires going between the GPIO pin group and the USB ports on the Raspberry Pi 3, if the wires face inwards towards the center of the touchscreen, for example). Also, when you do attach the touchscreen, we recommend "putting" the ribbon cable for the Pi Camera between the USB + Ethernet ports on the Raspberry Pi 3 and the touchscreen, so that the cable seems as though it is "coming out" from above the USB + Ethernet ports.

### Step 4: Put Pi Camera into Its Case and Attach Case to the RAMMount Mount

This is another easy step, and the last of the "Initial Assembly" steps. First, if the RAMMount mount did not come with a 1/4"-threaded screw already, screw on the one you bought onto the RAMMount mount, then screw on the Pi Camera Case onto the mount's screw. If the screw comes all the way through the case's 1/4"-threaded hole, then remove the case from the screw and keep adding washers before the case until the mount's screw does not "enter" into the case after reattaching it. Once enough washers have been added, screw on the case tightly for the last time.

After that, place the Pi Camera board into the Adafruit Pi Camera Case and snap the halves of the case together. Obviously, make sure the lens side of the Pi Camera is facing the clear side of the case with the small hole meant for the Pi Camera lens and not the 1/4"-threaded-hole side.

And that's it for the "Initial Assembly" phase. Next is dealing with the software-side of LaDD, which is a *lot* more difficult and longer to complete than this phase. Get ready to spend a day or two on the next phase.

---

Previous: [Phase 1: Acquiring the Required Hardware](https://github.com/TheUltraCode/LaDD/wiki/How-to-Assemble-LaDD:-Phase-1:-Acquiring-the-Required-Hardware)

Next: [Phase 3: Software Setup](https://github.com/TheUltraCode/LaDD/wiki/How-to-Assemble-LaDD:-Phase-3:-Software-Setup)