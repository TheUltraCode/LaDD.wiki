This part of the wiki is devoted to understanding how to use LaDD for both testing and using purposes.

Some things to watch out for:

>? - Whenever a message appears in a blockquote such as this with a "?" at the beginning, it is supposed to act as an explanation for something described in this tutorial.

>! - Whenever a message appears in a blockquote such as this with a "!" at the beginning, it is supposed to act as a warning for something described in this tutorial.

---

### How to "Use" LaDD's "main.py"

While it is important to learn how to use LaDD's user interface to both successfully and effectively use LaDD, it is also important to learn about the software "heart" of LaDD, "main.py". It is this file where crucial start-up tests are done, important variables are collected, and each of the individual processes that constitute LaDD are ran. Here is the important "meat" of LaDD for reference (this excludes the GNU GPL3 License, some constants, and a pretty self-explantory necessary one-line function):

    import multiprocessing as mp
    from interfaces import *
    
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

### How to Use LaDD's User Interface

---

Previous: [How to Assemble LaDD](https://github.com/TheUltraCode/LaDD/wiki/How-to-Assemble-LaDD)

Next: [A Technical Breakdown of LaDD](https://github.com/TheUltraCode/LaDD/wiki/A-Technical-Breakdown-of-LaDD)