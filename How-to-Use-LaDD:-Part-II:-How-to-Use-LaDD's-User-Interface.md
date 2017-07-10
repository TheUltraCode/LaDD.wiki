## How to Use LaDD's Use Interface

Moving on, we will learn here how to navigate and use the user interface of LaDD through screenshots and accompanying explanations.

>? - Note: whenever I use either "tab" or "page", they are mostly interchangeable. However, "tab" more so denotes the physical tab to select which "page" to display.

### The "Main" Page

When you run LaDD, you will first be greeted with the "Main" page of LaDD's user interface:

>![LaDD's User Interface: The "Main" Page](https://c1.staticflickr.com/5/4171/35442224262_c4b741e1c2_o.png)
>
>The "Main" Page.

Here, you can click on the respective buttons to read the about statement, the disclaimer for LaDD, to shutdown LaDD, or read some helpful statements regarding the "Camera" or "Set Config. Vars." tabs.

However, LaDD may also display some warnings to you after LaDD has booted up. For example, if there was some trouble accessing the "data" or "configuration variables" upon startup, the following windows will be displayed:

>![LaDD's User Interface: The "Main" Page: "Data Variables" Error Window](https://c1.staticflickr.com/5/4208/34777023134_bf03be47b4_o.png)
>
>"Data Variables" Error Window

>![LaDD's User Interface: The "Main" Page: "Configuration Variables" Error Window](https://c1.staticflickr.com/5/4151/34777023184_11c59bac7a_o.png)
>
>"Configuration Variables" Error Window

Or, if there were some troubles in establishing an OBD- or camera-connection, the following windows will be displayed:

>![LaDD's User Interface: The "Main" Page: "OBD Connection" Error Window](https://c1.staticflickr.com/5/4255/35618198685_8bb3ba5f9f_o.png)
>
>"OBD Connection" Error Window

>![LaDD's User Interface: The "Main" Page: "Camera Connection" Error Window](https://c1.staticflickr.com/5/4034/34777023374_b6c020a2ff_o.png)
>
>"Camera Connection" Error Window

If you want to shutdown LaDD, you have to click the "Shutdown" button on the "Main" page, because the "X" on LaDD's User Interface's window has been disabled.

>? - There were two reasons for disabling the "X-out" option: one, it protects against an accidental tab from shutting-down LaDD, and two, this more formal shutdown method makes sure that all of LaDD's multiple processes are stopped correctly and safely.

By clicking the "Shutdown" button, you are greeted with the following window:

>![LaDD's User Interface: The "Main" Page: "Shutdown" Dialog Window](https://c1.staticflickr.com/5/4192/35442223682_b292c8099c_o.png)
>
>"Shutdown" Dialog Window

By selecting "Yes", LaDD is closed. By selecting "No", LaDD is kept open. By doing nothing, within five seconds, the window will automatically close and keep LaDD running. Normally, the "detail" text below the main "question" header says "This message will automatically close in *5* seconds without shutting down.", but will continue to be updated to display the accurate amount of time left before the window automatically closes.

### The "Camera" Page

>![LaDD's User Interface: The "Camera" Page](https://c1.staticflickr.com/5/4157/35442225892_aa63c0bfb0_o.png)
>
>The "Camera" Page.



>![LaDD's User Interface: The "Camera" Page: "Full Frame" Selected](https://c1.staticflickr.com/5/4180/35223810200_4d50c8bddd_o.png)
>
>"Full Frame" Selected



>![LaDD's User Interface: The "Camera" Page: "Region of Interest Frame" Selected](https://c1.staticflickr.com/5/4277/35610363765_cd507edf85_o.png)
>
>"Region of Interest Frame" Selected



>![LaDD's User Interface: The "Camera" Page: "Region of Interest Frame" Selected: "Show Both Rows for Warping" Selected](https://c1.staticflickr.com/5/4231/35442224992_4743a4a09f_o.png)
>
>"Show Both Rows for Warping" Selected



>![LaDD's User Interface: The "Camera" Page: "Region of Interest Frame" Selected: "Show Both Rows for Warping" Selected with "First Row for Warping"'s Value Changed](https://c1.staticflickr.com/5/4045/35610363605_de7c2c5949_o.png)
>
>"Show Both Rows for Warping" Selected with "First Row for Warping"'s Value Changed



>![LaDD's User Interface: The "Camera" Page: "Warped ROI Frame" Selected](https://c1.staticflickr.com/5/4165/35442224562_f4c4317059_o.png)
>
>"Warped ROI Frame" Selected



>![LaDD's User Interface: The "Camera" Page: "Warped ROI Frame" Selected with "Binary Threshold Value (Lower End)"'s Value Changed](https://c1.staticflickr.com/5/4140/35442224422_0e89ba51ba_o.png)
>
>"Warped ROI Frame" Selected with "Binary Threshold Value (Lower End)"'s Value Changed



>![LaDD's User Interface: The "Camera" Page: "Processed ROI Frame" Selected"](https://c1.staticflickr.com/5/4188/35610363985_f8e7d2c76e_o.png)
>
>"Processed ROI Frame" Selected"



>![LaDD's User Interface: The "Camera" Page: "Processed ROI Frame" Selected" with "Binary Threshold Value (Lower End)"'s Value Changed](https://c1.staticflickr.com/5/4002/35442225282_30deccf5cc_o.png)
>
>"Processed ROI Frame" Selected" with "Binary Threshold Value (Lower End)"'s Value Changed

### The "Set Config. Vars." Page

>![LaDD's User Interface: The "Set Config. Vars." Page](https://c1.staticflickr.com/5/4271/35223809160_d826be1021_o.png)
>
>The "Set Config. Vars." Page

### The "Warning" Bar

>![LaDD's User Interface: The "Warning" Bar: No Warning](https://c1.staticflickr.com/5/4170/35442223482_3f3f98af8d_o.png)
>
>No Warning



>![LaDD's User Interface: The "Warning" Bar: "Nothing Detected" Warning](https://c1.staticflickr.com/5/4183/35442223552_d279d73ae8_o.png)
>
>"Nothing Detected" Warning



>![LaDD's User Interface: The "Warning" Bar: "Crossed a Lane" Warning](https://c1.staticflickr.com/5/4281/35223810370_41756926ea_o.png)
>
>"Crossed a Lane" Warning



>![LaDD's User Interface: The "Warning" Bar: "Crossed the Divider" Warning](https://c1.staticflickr.com/5/4065/35223810460_d5de7e11a2_o.png)
>
>"Crossed the Divider" Warning



>![LaDD's User Interface: The "Warning" Bar: "Below 30 mph" Warning](https://c1.staticflickr.com/5/4258/35442226602_36baa60afa_o.png)
>
>"Below 30 mph" Warning

---

Previous: [Part I: How to "Use" LaDD's "main.py"](https://github.com/TheUltraCode/LaDD/wiki/How-to-Use-LaDD:-Part-I:-How-to-%22Use%22-LaDD's-%22main.py%22)

Next: [How to Use LaDD](https://github.com/TheUltraCode/LaDD/wiki/How-to-Use-LaDD)