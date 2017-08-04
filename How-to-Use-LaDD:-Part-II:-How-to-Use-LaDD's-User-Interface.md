## How to Use LaDD's Use Interface

Moving on, we will learn here how to navigate and use the user interface of LaDD through screenshots and accompanying explanations. Again, like in the previous part, I will not go in-depth on how each and everything works, but instead give a sense of how something works. If you want a more in-depth explanation, go to "A Technical Breakdown of LaDD" later on in this wiki.

>? - Note: whenever I use either "tab" or "page", they are mostly interchangeable. However, "tab" more so denotes the physical tab to select which "page" to display.

### The "Main" Page

When you run LaDD, you will first be greeted with the "Main" page of LaDD's user interface:

>![LaDD's User Interface: The "Main" Page](https://c1.staticflickr.com/5/4390/35550409423_6471e8e160_o.png)
>
>The "Main" Page.

Here, you can click on the respective buttons to read the about statement, the disclaimer for LaDD, to shutdown LaDD, or read some helpful statements regarding the "Camera" or "Set Config. Vars." tabs.

However, LaDD may also display some warnings to you after LaDD has booted up. For example, if there was some trouble accessing the "data" or "configuration variables" upon startup, the following windows will be displayed:

>![LaDD's User Interface: The "Main" Page: "Data Variables" Error Window](https://c1.staticflickr.com/5/4371/36222077581_3441ea78f4_o.png)
>
>"Data Variables" Error Window

>![LaDD's User Interface: The "Main" Page: "Configuration Variables" Error Window](https://c1.staticflickr.com/5/4385/36358823175_783fa15372_o.png)
>
>"Configuration Variables" Error Window

Or, if there were some troubles in establishing an OBD- or camera-connection, the following windows will be displayed:

>![LaDD's User Interface: The "Main" Page: "OBD Connection" Error Window](https://c1.staticflickr.com/5/4383/36222077741_e1c5174563_o.png)
>
>"OBD Connection" Error Window

>![LaDD's User Interface: The "Main" Page: "Camera Connection" Error Window](https://c1.staticflickr.com/5/4372/36222077321_c963ccb337_o.png)
>
>"Camera Connection" Error Window

If you want to shutdown LaDD, you have to click the "Shutdown" button on the "Main" page, because the "X" on LaDD's User Interface's window has been disabled.

>? - There were two reasons for disabling the "X-out" option: one, it protects against an accidental tab from shutting-down LaDD, and two, this more formal shutdown method makes sure that all of LaDD's multiple processes are stopped correctly and safely.

By clicking the "Shutdown" button, you are greeted with the following window:

>![LaDD's User Interface: The "Main" Page: "Shutdown" Dialog Window](https://c1.staticflickr.com/5/4335/36358823335_4371daacbf_o.png)
>
>"Shutdown" Dialog Window

By selecting "Yes", LaDD is closed. By selecting "No", LaDD is kept open. By doing nothing, within five seconds, the window will automatically close and keep LaDD running. Normally, the "detail" text below the main "question" header says "This message will automatically close in *5* seconds without shutting down.", but will continue to be updated to display the accurate amount of time left before the window automatically closes.

>? - You can with this window "X-out" of it and things will still work as expected, but is it not easier to hit the larger-sized "No" button?

### The "Camera" Page

By clicking the "Camera" tab, you will be redirected to the "Camera" page. This is where live camera footage (or test footage) is displayed, as well as the resulting images at different parts of the process where they are being "processed" into the final "Processed ROI (Region of Interest) Frame", which is used by LaDD's lane-detection software to determine whether or not you are in-lane, you crossed a lane, crossed a divider, or there is nothing being detected at all.

>![LaDD's User Interface: The "Camera" Page](https://c1.staticflickr.com/5/4421/36358822205_dd49905755_o.png)
>
>The "Camera" Page.

This is also where you can edit in real-time the "data variables" (being "binary threshold value (lower end)" and "first row for warping") that have been pulled from "data.csv" to affect the resulting images at different stages of the processing (more on that below). When LaDD is "shutdown", whatever values for the data variables that are currently in their respective spinboxes are "saved", written back to "data.csv" to be read latter on when LaDD is started-up again.

Okay, moving on to the different "frames" that can be selected from within the combobox labeled "Frame Type from Camera Feed:", the first one (which is the one displayed first upon start-up by default) is "Full Frame".

>![LaDD's User Interface: The "Camera" Page: "Full Frame" Selected](https://c1.staticflickr.com/5/4389/35523255784_4961a5d94b_o.png)
>
>"Full Frame" Selected

This displays the raw, full-resolution captured image from the footage source (whether that be from a camera or test footage). This is not that important of an image, but it is a nice to know where the camera pulling the image is facing!

The next frame option that can be selected is the "Region of Interest Frame". This frame is obtained by cutting out of the "Full Frame" the "region of interest", which is located in the center of "Full Frame". This "ROI" should mostly only show the road in front of the vehicle, with a sliver of the vehicle's hood or slivers of the side of the road acceptable. This image will undergo a series of transformations to obtain the "Processed ROI Frame".

>![LaDD's User Interface: The "Camera" Page: "Region of Interest Frame" Selected](https://c1.staticflickr.com/5/4368/35523256174_8e5199e747_o.png)
>
>"Region of Interest Frame" Selected

Look at this frame when you are positioning LaDD's camera in, I would suggest, an empty part of a parking lot. Make sure that the camera is as "level" as possible, that the camera is in the center of the car (equidistant from either sides of the car), and that is shows as little as "non-road" as possible.

There is an additional "feature" that is tied to this frame, though. You should see near the bottom-left of the page the "Show Both Rows for Warping" checkbox. By clicking it, a red line will appear on the image that shows which *two* rows are being designated to be warped into the "Warped ROI Frame".

>![LaDD's User Interface: The "Camera" Page: "Region of Interest Frame" Selected: "Show Both Rows for Warping" Selected](https://c1.staticflickr.com/5/4335/35523256334_3364efedde_o.png)
>
>"Show Both Rows for Warping" Selected

>? - The red lines are not applied to the *actual* "Region of Interest Frame" that resides in "camera.py", they are instead applied to a copy of the frame, and it is that copy is displayed.

These lines will move as the value in the "First Row for Warping"'s spinbox's value is changed, as demonstrated in the below picture. Notice the difference in location of the red lines between the above and below pictures because of the different values in the "First Row for Warping" spinbox.

>![LaDD's User Interface: The "Camera" Page: "Region of Interest Frame" Selected: "Show Both Rows for Warping" Selected with "First Row for Warping"'s Value Changed](https://c1.staticflickr.com/5/4364/35523256544_28823f940a_o.png)
>
>"Show Both Rows for Warping" Selected with "First Row for Warping"'s Value Changed

This feature is meant to illustrate to the user which two rows of the "Region of Interest Frame" are being used to create the "Warped ROI Frame".

>? - While the "height" of the "Region of Interest Frame" image is 60 pixels, the "First Row for Warping" spinbox has a max value of 59. Why is that? Well, the "First Row for Warping"'s value represents the lower-valued row, and then 1 is added to that value to get the other row. For example, if the "First Row for Warping" is set to 32, then a red line is drawn at row 32 *and* at row 33 (32+1).

Next up, the next frame available for selection is the "Warped ROI Frame". This is produced by gray-scaling the "Region of Interest Frame", applying a binary threshold to it, then taking those two rows denoted by those "Show Both Rows for Warping" red lines mentioned above and using them to perform a "warped perspective" transformation on them, in short. It is at this stage that the in-the-process-being-processed image has almost achieved "Processed ROI Frame" state, but is just two steps shy.

>![LaDD's User Interface: The "Camera" Page: "Warped ROI Frame" Selected](https://c1.staticflickr.com/5/4370/35550409293_7e0fc24376_o.png)
>
>"Warped ROI Frame" Selected

Just like you can control which rows are to be warped in the "Region of Interest Frame" with the "First Row for Warping" spinbox, you can also control the binary threshold applied to the "Warped ROI Frame" with the "Binrepresents theary Threshold Value (Lower End)". As the name suggests, the value is a gray-scale value between 0 and 255 that anything below it considered "black", and anything equal to or above is "white". By editing this value, you are changing the resulting image produced by the binary threshold step, resulting either in an image with more "white" or more "black".

This feature is most useful for adapting to the different brightness conditions on the road. If you notice that your "Warped ROI Frame" looks something like this:

>![LaDD's User Interface: The "Camera" Page: "Warped ROI Frame" Selected with "Binary Threshold Value (Lower End)"'s Value Changed](https://c1.staticflickr.com/5/4389/35523256634_fc6cb14555_o.png)
>
>"Warped ROI Frame" Selected with "Binary Threshold Value (Lower End)"'s Value Changed

where there is no discernible "lane lines", then it is most likely that your "Binary Threshold Value" is too low. Likewise, if your "Warped ROI Frame" is too black and also has no discernible lane lines, then it is most likely that your "Binary Threshold Value" is too high. You want to edit your "Binary Threshold Value" until lane lines are consistently discernible, "stable" in other words.

The final frame for selection is the "Processed ROI Frame", the final product of all the image processing steps that a raw frame undergoes. "Processed ROI Frame" is produced from "Warped ROI Frame" by apply Canny edge detection, then Probabilistic Hough Lines to detect the endpoints of those "lines" (i.e. the edges found from Canny edge detection), then all of that extensive set of logic and calculations to determine what lines are what and where the vehicle is in respect to them, and finally the results of all of those tests (i.e. what lines are regular lane lines, what form the divider, what would be the position of the car, etc.) are drawn onto the image that had Canny edge detection applied to it, with green lines represent bona fide lane lines, blue lines representing the lane lines that "form" the lane, orange lines the *entire* divider, and red lines the estimated sides of the vehicle.

>![LaDD's User Interface: The "Camera" Page: "Processed ROI Frame" Selected"](https://c1.staticflickr.com/5/4391/35523255894_1cd7020bd7_o.png)
>
>"Processed ROI Frame" Selected"

>? - Note that the orange lines are displayed when the *entire* divider is in view. If only parts of it are present, then only the green lines will be present.

Obviously, you want to see a resulting image such as the one above. However, if you see something like the one here below:

>![LaDD's User Interface: The "Camera" Page: "Processed ROI Frame" Selected" with "Binary Threshold Value (Lower End)"'s Value Changed](https://c1.staticflickr.com/5/4338/35523256064_ab9a993f25_o.png)
>
>"Processed ROI Frame" Selected" with "Binary Threshold Value (Lower End)"'s Value Changed

then check your data variables' values (i.e. "First Row for Warping" and "Binary Threshold Value") to make sure that they are optimal.

However, such poor "Processed ROI Frame" images, and for that matter "Warped ROI Frame" images, may be a result instead of things present in the camera's view, such as crosswalk lines, in-road concrete sections, or the road itself if it is curved significantly.

>! - In some of the test footage, you will notice such a screwed-up "Warped/Processed ROI Frame" when the test vehicle goes around the traffic circle. It is both the curved lines and the in-road sections of concrete that throw-off LaDD. Currently, this is one of the biggest limitations of LaDD's vision, and personally I have no idea how to overcome this.

That is all that the "Camera" page has to offer. It is the most powerful part of the user interface, and also the most important. When testing and using LaDD, you will use this page the most often.

### The "Set Config. Vars." Page

Finally, by clicking the "Set Config. Vars." ("Set Configuration Variables") tab, you will be redirected to the "Set Config. Vars." page, the last page that a user can access in the user interface. It is here that you find out the value of a "configuration variable" at startup time of LaDD, and change the value of those configuration variables.

>![LaDD's User Interface: The "Set Config. Vars." Page](https://c1.staticflickr.com/5/4377/36358823935_166d3c27a0_o.png)
>
>The "Set Config. Vars." Page

This page is very easy to use. You can select which configuration variable to deal with via the combobox. By hitting the enter key (⏎) (technically called a "carriage return" key) with the entry field empty, the value of the selected configuration variable being used that was read from "configure.csv" at startup time is displayed above the entry field.

>? - If you do change the value of a configuration variable in this page, the value being displayed via the method above will not be updated to the new value until LaDD is restarted. This allows you to revert to the original value if you mistakenly do change the value of one of the configuration variables. It is also meant to show that the value of the configuration variables loaded at the startup time of LaDD are used until LaDD is restarted, emphasizing the fact that these variables are not meant to be changed in-use of LaDD.

If you do enter something into the entry field using the number keys below it and hit the enter key, it will write the new value of the configuration variable to "configure.csv", but it will not change the value of that configuration variable inside LaDD. The values of the configuration variables are read from "configure.csv" by LaDD only at startup time, so it will not re-read "configure.csv" or just change the values of those configuration values inside LaDD while LaDD is running. There are three reasons for this. One, it is not safe if you accidentally mess with one of the variables to potentially render one of LaDD's features useless, whether that be the OBD connection or the part of the lane detection software that determines where your vehicle is within a lane. Two, it is not safe to try to input these values *while driving*; now, it is not that safe to change the values of the data variables in the "Camera" page either, but *I think* it is a little easier to change the values of the data variables in the "Camera" page than it is to enter new values for the configuration variables in the "Set Config. Vars." page. Three, as mentioned above in the "?" blockquote, if you do accidentally change the value of one the configuration variables, you can find out the original value and re-enter it to undo your mistake.

If you enter something that is considered "unacceptable", LaDD will tell you so with a little message above the entry field and *not* sumbit that new value to "configure.csv". Now, there are only two realistic "unacceptable" value that you can enter using LaDD *without* a keyboard attached to LaDD's Raspberry Pi. One, you can enter ".": Python cannot convert "." into a float or integer, so you are required to provide a number either before or after the ".". Two, you can enter multiple "."'s, which obviously numbers cannot have two decimal places, so one of the "." need to be removed. You can hit the "⌫" key to "backspace" whatever you have already inputted into the field.

However, if for some reason you are using a keyboard, the only "acceptable characters" are numerical characters "0"-"9" and ".". Anything else will raise an error as well.

### The "Warning" Bar

Besides the different "pages", there is one, separate part inside LaDD's user interface, which is the "Warning" bar. This sliver of a section of the user interface is used to display both warnings and messages that are of great importance to the user. It is made up of two parts: a place for displaying text, and a frame which changes color based on the warning trying to be conveyed. There are different warnings that the warning bar can display.

First, there is the "No Warning" state, which, as its name suggests, means that there is nothing to tell the user about:

>![LaDD's User Interface: The "Warning" Bar: No Warning](https://c1.staticflickr.com/5/4436/36358823515_7c074ee0a2_o.png)
>
>No Warning

Next, there is the "Nothing Detected" warning, characterized by the blue frame:

>![LaDD's User Interface: The "Warning" Bar: "Nothing Detected" Warning](https://c1.staticflickr.com/5/4418/36358823425_3bc306f0de_o.png)
>
>"Nothing Detected" Warning

Again, as the name suggests, means that *no* lines can be detected from the camera footage. This is not something to be too worried about, but just make sure that you as the driver are still on the road and/or are where you want to be.

The next two are both very important and share the red frame.

There is the "Crossed a Lane" warning, which means you have crossed a lane:

>![LaDD's User Interface: The "Warning" Bar: "Crossed a Lane" Warning](https://c1.staticflickr.com/5/4388/36358822085_1a35f228ec_o.png)
>
>"Crossed a Lane" Warning

and there is the "Crossed the Divider" warning:

>![LaDD's User Interface: The "Warning" Bar: "Crossed the Divider" Warning](https://c1.staticflickr.com/5/4399/36358822005_79a87590aa_o.png)
>
>"Crossed the Divider" Warning

These "visual" warnings that are part of the user interface are also accompanied by the same 3 short-beep warning from the Piezo buzzer control by "audio.py".

The final warning that can be displayed is the "Below 30 mph" warning:

>![LaDD's User Interface: The "Warning" Bar: "Below 30 mph" Warning](https://c1.staticflickr.com/5/4437/36358821895_1efb75e843_o.png)
>
>"Below 30 mph" Warning

This is also accompanied by a long 1 beep warning from the Piezo buzzer when this warning is made and when this is un-made.

>? - To allow LaDD to determine where your vehicle is in relation to a lane (if one is present) when is it most necessary (not, for example, in a parking lot), there exists 48 kph (≈30 mph) minimum speed limit to "activate" LaDD. Whenever you go below 48 kph, LaDD will warn you that you are below 48 kph using the above "Below 30 mph" warning and its accompanying audio warning, and therefore LaDD will wait to tell about its results, like whether you have crossed a lane, the divider, etc., until you again reach 48 kph or a faster speed. When you do reach a speed greater than or equal to 48 kph, LaDD will remove the warning above but still make that specific audio warning to tell you that LaDD has been "reactivated", and therefore will tell you its results.

Now that you are familiar with LaDD's user interface, you can now truly use LaDD! If you want a more in-depth explanation of each and every part of LaDD's software, then head over to the "A Technical Breakdown of LaDD" section latter in this wiki.

---

Previous: [Part I: How to "Use" LaDD's "main.py"](https://github.com/TheUltraCode/LaDD/wiki/How-to-Use-LaDD:-Part-I:-How-to-%22Use%22-LaDD's-%22main.py%22)

Next: [How to Use LaDD](https://github.com/TheUltraCode/LaDD/wiki/How-to-Use-LaDD)