This part of the wiki is devoted to understanding how to use LaDD for both testing and using purposes.

Some things to watch out for:

>? - Whenever a message appears in a blockquote such as this with a "?" at the beginning, it is supposed to act as an explanation for something described in this tutorial.

>! - Whenever a message appears in a blockquote such as this with a "!" at the beginning, it is supposed to act as a warning for something described in this tutorial.

---

* Part I: [How to "Use" LaDD's "main.py"](https://github.com/TheUltraCode/LaDD/wiki/How-to-Use-LaDD:-Part-I:-How-to-%22Use%22-LaDD's-%22main.py%22)
* Part II: [How to Use LaDD's User Interface](https://github.com/TheUltraCode/LaDD/wiki/How-to-Use-LaDD:-Part-II:-How-to-Use-LaDD's-User-Interface)

---

### How to "Use" LaDD's "main.py"

While it is important to learn how to use LaDD's user interface to both successfully and effectively use LaDD, it is also important to learn about the software "heart" of LaDD, "main.py". It is this file where crucial start-up tests are done, important variables are collected, and each of the individual processes that constitute LaDD are ran. Here is the important "meat" of LaDD for reference (this excludes the GNU GPL3 License and some constants):

    import multiprocessing as mp
    from interfaces import *

    def begin_process(obj):
        """
        "begin_process" Function:
        
        Actions:
         * Initiates a separate process using what was passed as arguments to a mp.Process when the "start" method of that mp.Process is called.
        
        Arguments:
         * obj [multiple types] -> An object of interfaces.user_interface.User_interface, interfaces.camera.Camera, interfaces.audio.Audio, or interfaces.OBD.OBD.
        """
        
        obj.begin()
    
    if __name__ == '__main__':
        manager_obj = mp.Manager()
        shared_dict = manager_obj.dict({'vehicle_width':0,'baud_rate':0,'first_row_for_warping':0,'binary_threshold_value_lower_end':0,'turn_off_LaDD':False, 'below_48kph':False, 'crossed_48kph_threshold':False,'result':'',
    'crossed_lane':False,'crossed_divider':False,'nothing_detected':False,'full_frame':[],'ROI_frame':[],'warped_ROI_frame':[],'show_both_rows_for_warping':False,'processed_ROI_frame':[],'result':''})
        
        data_vars = user_interface.User_Interface.get_data_vars()
        shared_dict['binary_threshold_value_lower_end'] = data_vars[1]['binary_threshold_value_lower_end']
        shared_dict['first_row_for_warping'] = data_vars[1]['first_row_for_warping']
        
        config_vars = user_interface.User_Interface.get_config_vars()
        shared_dict['vehicle_width'] = config_vars[1]['vehicle_width']
        shared_dict['baud_rate'] = config_vars[1]['baud_rate']
        
        if not config_vars[0]:
            shared_dict['turn_off_LaDD'] = True
        
        OBD_connected = OBD.OBD.test_OBD_connection(shared_dict['baud_rate'])
        camera_connected = camera.Camera.test_camera_connection()
        #The two lines below are for testing purposes.
        #OBD_connected = True
        #camera_connected = True
        if not OBD_connected or not camera_connected:
            shared_dict['turn_off_LaDD'] = True
            
        #For the purpose of testing individual "interfaces," you can comment out each line of code pertaining to the creation of one of the "X_obj" objects, their passing through their respective "X_process" mp.Process, etc.
        
        user_interface_obj = user_interface.User_Interface(shared_dict,not data_vars[0],not config_vars[0],OBD_connected,camera_connected)
        camera_obj = camera.Camera(shared_dict,camera_resolution)
        audio_obj = audio.Audio(shared_dict)
        OBD_obj = OBD.OBD(shared_dict,OBD_connected)
        
        user_interface_process = mp.Process(target=begin_process, args=(user_interface_obj,))
        camera_process = mp.Process(target=begin_process, args=(camera_obj,))
        audio_process = mp.Process(target=begin_process, args=(audio_obj,))
        OBD_process = mp.Process(target=begin_process, args=(OBD_obj,))
        
        user_interface_process.start()
        camera_process.start()
        audio_process.start()
        OBD_process.start()
        
        user_interface_process.join()
        camera_process.join()
        audio_process.join()
        OBD_process.join()

I will not go in-depth necessarily into what each part does and how they exactly work here (I will do that in "A Technical Breakdown of LaDD" later), but I give you a sense of what somethings do and how to control and inspect LaDD by editing some parts of "main.py".

#### Data and Configuration Variables

First, let's look at the `data_vars` part:

    data_vars = user_interface.User_Interface.get_data_vars()
    shared_dict['binary_threshold_value_lower_end'] = data_vars[1]['binary_threshold_value_lower_end']
    shared_dict['first_row_for_warping'] = data_vars[1]['first_row_for_warping']

`user_interface.User_Interface.get_data_vars()` pulls the "data variables" from "data.csv" in the form of the following list: `[True,{'binary_threshold_value_lower_end':*value*,'first_row_for_warping':*value*}]`. If the list's first index's value is "False", that means that either the second value after the comma on each row in "data.csv" was an invalid argument or that there was no value entered in the first place. By checking this value, you can find out whether or not there was an "error" in retrieving a "variable".

Also, if you want to "permanently" set the value of one of the data variables, regardless of whatever is or is not in "data.csv", just set `shared_dict['binary_threshold_value_lower_end']` or `shared_dict['first_row_for_warping']` to that value. Just make sure to comment-out whatever is currently after the `=` if you want to change your mind!

These same rules apply to the following `config_vars` part:

    config_vars = user_interface.User_Interface.get_config_vars()
    shared_dict['vehicle_width'] = config_vars[1]['vehicle_width']
    shared_dict['baud_rate'] = config_vars[1]['baud_rate']

The last two lines of this part test to make sure the first index of `config_vars` is "True", or else it prevents everything but the user interface from working:

    if not config_vars[0]:
        shared_dict['turn_off_LaDD'] = True

Again, you can comment this out if you do not want to worry about such a "kill-switch".

#### OBD- and Camera-Check

Next, let us look at the OBD- and camera-check part:

    OBD_connected = OBD.OBD.test_OBD_connection(shared_dict['baud_rate'])
    camera_connected = camera.Camera.test_camera_connection()
    #The two lines below are for testing purposes.
    #OBD_connected = True
    #camera_connected = True
    if not OBD_connected or not camera_connected:
        shared_dict['turn_off_LaDD'] = True

First, the first line:

    OBD_connected = OBD.OBD.test_OBD_connection(shared_dict['baud_rate'])

The `'baud_rate'` configuration variable that was found in the last section is passed through to the `OBD.OBD.test_OBD_connection` to test whether or not an OBD connection can be established, and returns a boolean as a result. The same is true for `camera.Camera.test_camera_connection()`, which tests whether or not a camera connection can be established.

If you want to "negate" these tests easily so that you can test LaDD without having LaDD being "killed" by the following:

    if not OBD_connected or not camera_connected:
        shared_dict['turn_off_LaDD'] = True

you can comment out the follow lines:

    #OBD_connected = True
    #camera_connected = True

The tests would still run, but the results they return would not be counted. You can comment out the lines where the tests are ran to save you the time from having to run them pointlessly to get to the user interface of LaDD. Just remember to un-comment them when you want to use LaDD, not test it.

#### LaDD's Multiprocessing

This is the final and most important part of LaDD's "main.py": the part where the multiple processes of LaDD are primed and initiated to run next to and with each other:

    #For the purpose of testing individual "interfaces," you can comment out each line of code pertaining to the creation of one of the "X_obj" objects, their passing through their respective "X_process" mp.Process, etc.
    
    user_interface_obj = user_interface.User_Interface(shared_dict,not data_vars[0],not config_vars[0],OBD_connected,camera_connected)
    camera_obj = camera.Camera(shared_dict,camera_resolution)
    audio_obj = audio.Audio(shared_dict)
    OBD_obj = OBD.OBD(shared_dict,OBD_connected)
    
    user_interface_process = mp.Process(target=begin_process, args=(user_interface_obj,))
    camera_process = mp.Process(target=begin_process, args=(camera_obj,))
    audio_process = mp.Process(target=begin_process, args=(audio_obj,))
    OBD_process = mp.Process(target=begin_process, args=(OBD_obj,))
    
    user_interface_process.start()
    camera_process.start()
    audio_process.start()
    OBD_process.start()
    
    user_interface_process.join()
    camera_process.join()
    audio_process.join()
    OBD_process.join()

The first "quartet" of code creates the instances of each of LaDD's "interfaces" (camera, audio, OBD, and user interface). The second one creates a mp.Process instance for each of those objects; each Process initialization points to "begin_process". The third quartet then starts each process, and finally the fourth one "joins" them. Go to the following link on the "multiprocessing" package in the Python3 online documentation to learn more about multiprocessing ([[https://docs.python.org/3/library/multiprocessing.html?highlight=multiprocessing#module-multiprocessing]]).

As mentioned in the provided comment in this section, you can "disable" different interfaces of LaDD by commenting-out each line in each quartet that pertains to a specific interface. For example, the following setup is a common one that I use for testing LaDD without the Piezo buzzer, camera, and OBD connection, which thus disables the camera, audio, and OBD interfaces:

    user_interface_obj = user_interface.User_Interface(shared_dict,not data_vars[0],not config_vars[0],OBD_connected,camera_connected)
    camera_obj = camera.Camera(shared_dict,camera_resolution)
    #audio_obj = audio.Audio(shared_dict)
    #OBD_obj = OBD.OBD(shared_dict,OBD_connected)
    
    user_interface_process = mp.Process(target=begin_process, args=(user_interface_obj,))
    camera_process = mp.Process(target=begin_process, args=(camera_obj,))
    #audio_process = mp.Process(target=begin_process, args=(audio_obj,))
    #OBD_process = mp.Process(target=begin_process, args=(OBD_obj,))
    
    user_interface_process.start()
    camera_process.start()
    #audio_process.start()
    #OBD_process.start()
    
    user_interface_process.join()
    camera_process.join()
    #audio_process.join()
    #OBD_process.join()

>? - You may have noticed though that I have left the "camera" lines un-commented. That is because I am using test footage, and to run that test footage, I need to use the camera interface, because that is where all of the code that processes camera input is located. In order to accomplish this task, I first head over to "interfaces/camera.py", and go to the top of the "begin" method:
>
>     def begin(self):
>         """
>         Runs the main camera loop that captures footage, processes it, and makes the decisions off of it of whether to warn the user and if so what for ("in_lane","out_lane","over_divider","no_lane").
>         """
>        
>        cap = cv2.VideoCapture(0)
>        #If you want to pull frames from an actual camera feed, pass 0 as an argument in the above "cv2.VideoCapture" object constructor. Ex: cv2.VideoCapture(0)
>        #If you want to use the provided test footage in the "test_footage" directory, pass the string "test_footage/" plus the file name of the test footage. Ex: cv2.VideoCapture("test_footage/WTSB_West-video2.avi")
>        #Note: "WTSB_East-video3.avi" is very glitchy, as well as "WTSB_West-video1.avi."
>
>There, I change the following line:
>
>     cap = cv2.VideoCapture(0)
>
>to, say, this:
>
>     cap = cv2.VideoCapture("test_footage/WTSB_West-video2.avi")
>
>as given as an example in the comment following this line. This "runs through" the test footage located in the file "WTSB_West-video2.avi", which in turn is located in "test_footage" directory located in this repository.

Again, to reiterate, you can disable whichever "interface" of LaDD of you want in "main.py" by commenting-out the lines in the "quartet of quartets" that correspond to that particular interface.

Now that you know how to control LaDD via "main.py", it is now time to learn how to actually use LaDD's user interface.

### How to Use LaDD's User Interface

---

Previous: [How to Assemble LaDD](https://github.com/TheUltraCode/LaDD/wiki/How-to-Assemble-LaDD)

Next: [A Technical Breakdown of LaDD](https://github.com/TheUltraCode/LaDD/wiki/A-Technical-Breakdown-of-LaDD)