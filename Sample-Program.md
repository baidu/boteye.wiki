In this section, we'll cover the sample program `app_tracking` to demonstrate the key features we provide.

# Features
* The basic feature that `app_tracking` provides is our SLAM algorithm. The program can draw the trajectory of the movement of the hardware based on the feature points the cameras captured, and can perform loop closure if it arrives at the starting location.
* `app_tracking` can also display the depth image of the scene.
* `app_tracking` also boasts auto gain, which adapts to environment by adjusting light exposure automatically
* `app_tracking` can save and load the trajectory map, which allows it to relocate itself upon reboot.
* Please refer to [this page](http://ai.baidu.com/docs#/Roboticvision_Sample-Program/6bfc33ac) at Baidu AI platform for details of how to do navigation with Boteye SDK.

# Examples
## Preparation
Each time when you want to execute `app_tracking`, please go to the root directory of the repo and run the following command:
```bash
source config_environment.sh
```
You need to run the above bash script once to setup environment variables for each new terminal opened.

## Basic SLAM tracking
* For basic SLAM tracking feature, execute the following command:
    ```bash
    ./app_tracking -sensor_type XP2 -calib_file xxxxx.yaml
    ```
  * `-sensor_type` indicates the hardware type, currently `XP2`.
  * `-calib_file` specifies the location and name of the calibration file to be used

  To see the complete list of options, use `-helpshort`.
* After the program is started, you should see two windows pop up, and you can now walk with the cameras *facing forward*. While the window on the left displays the trajectory in red line as seen from above, the right window displays what the left camera sees, and the colorful little circles indicate the feature points captured by the algorithm.
* With the built in auto gain feature, the program adapts to the environment and automatically adjusts brightness for optimal performance.
* If the calibration file is no longer valid, a warning message **BAD CALIBRATION** in red will show up on the left window. You should redo the calibration.  
![trajectory](images/sample_program_trajectory.png)
* If the hardware has traversed to its starting point again, the program will try to perform loop closure (it may take a few seconds), as is shown below:  
![trajectory](images/sample_program_loop_closure.png)

## Saving and Loading the Map
Another feature that `app_tracking` has is saving and loading the map as needed for relocation and providing guidance.   
* To save the map, use the following command:
    ```bash
    ./app_tracking -sensor_type XP2 -calib_file xxxxx.yaml -record_path /tmp/rec_data [-record_map_only]
    ```
  * `-sensor_type` indicates the hardware type, currently `XP2` (monochrome ver) or `XP3` (color ver)
  * `-calib_file` specifies the path of the calibration file to be used
  * `-record_path` specifies where to store the map and raw data
  * `-record_map_only` (optional) if provided, only the map will be saved as live.pb at record_path. Otherwise, both the map and raw data (images + IMUs) will be saved.

  To see the complete list of options, use `-helpshort`.
* Map is being recorded on the fly. Press `ESC` to quit the program when you are finished.

* To load the map, use the following command:
    ```bash
    ./app_tracking -sensor_type XP2 -calib_file xxxxx.yaml -pb_load /tmp/rec_data/live.pb
    ```
  * `-pb_load` specifies where to load the map
* The recorded trajectory is shown in blue line. Upon starting up, the program will try to relocalize, as shown below.
* When the relocalization is done, you should see a little red circle in the map, indicating the current location of the boteye sensor. If you move the cameras now, the symbol will move accordingly, but the new path will not be shown.   
![map](images/sample_program_map.png)

## Pre-Navigation
After recording a map, we can re-use it for navigation.
* The first step is to process the map to generate essential navigation information as follows,

  ```bash
  # In the example above, $record_path = /tmp/rec_data
  python ${MASTER_DIR}/bin/pre_navigation.py --record_path=$record_path
  ```
* There will be a `navigation` folder generated at the record_path, i.e., `/tmp/rec_data/navigation`

## Navigation
* See detailed instructions [here](http://ai.baidu.com/docs#/Roboticvision_Sample-Program/5f0d0a8e)
* To begin with, you need to record the map.
* If you need to mark some specific point of interests (POI) along the path, you can press `A`,`B`,`C`,`D`,`E`(up to 5 POIs, used as intermediate locations for guiding) at the corresponding locations. ~~If the same letter is pressed the second time, the program will assume that you have come to the same landmark again and try to perform loop closure. This will help the program to construct the map more accurately. (If you don't mark any locations, guiding will by default traverse the whole path)~~
* When you are done recording, press `ESC` to quit the `app_tracking`.  Wait until the loop closing (if any) as it takes a while to process.
* Generate the navigation folder as in the Pre-Navigation Step above.
* There are two ways to use the guidance:
  * Using `app_tracking` to directly control the movement of the robot.  An implementation of a virtual class `Actuator` is required for each different robot platform.  We provide an example actuator for Dilili robot desk (manufactured by Kinco).
  * Sending guiding messages from `app_tracking` via UDP protocol, and receiving and displaying using `guide_receiver` (deprecated soon).

### Using Kinco robot desk
Kinco dilili robot desk is a great experimental robot platform. Guiding and movement control of the robot desk has been integrated into our sample program.  Please refer to [here](http://ai.baidu.com/docs#/Roboticvision_Sample-Program/5f0d0a8e) for more details.
* Connect the robot desk to PC, change the mode using the following command:
    
    ```bash
    sudo chmod a+rw /dev/ttyUSB0
    ```
* Start `app_tracking` using the following command:
   
   ```bash
   # In the example above, $navigation_folder = /tmp/rec_data/navigation
   ./app_tracking -sensor_type XP2 -calib_file xxxxx.yaml --navigation_folder=$navigation_folder \
   --navi_config=${MASTER_DIR}/XP/config/navigation_param.yaml
   ```
* ~~After the program has started, if no landmarks was set during recording, it will first try to relocate itself, and start moving along the recorded path. If the recorded path was a loop, it will keep moving without stopping.~~
* ~~If you happen to set landmarks during map recording, after the program has been initiated, you need to first press the letter for the corresponding landmark for the robot desk to start moving. Upon arriving at the landmark, it would stop moving and wait for the next landmark keypress.~~
* ~~During the movement, the robot desk will stop if there's obstacle within 0.75 meter ahead to avoid collision. Feature tracking would also be halted to prevent drifting.~~

### Using `guide_receiver` **(DEPRECATED)**
* Open a new terminal, and run `guide_receiver`:
    ```bash
    ./guide_receiver
    ```
  * `guide_receiver` is the program to receive guiding message sent from app_tracking and display it on terminal.
  * The default port `guide_receiver` listens to is 8889, with no restrictions on source IP.
  * Guide message printed on the terminal has the following format:  
  `guide message from [IP]: [PORT] [A, B, C]`  
    * *A* indicates the distance from the current location to the next feature point.
    * *B* shows the proposed direction (ranging from -180 degrees to 180 degrees, left hand side negative and right hand side positive, with 0 degree meaing going straight).
    * *C* indiates the guiding status (0 meaning failure, 1 meaning in-process, 2 meaning stopped, 3 meaning guidance complete).
* Execute the following command to send guiding message:
    ```bash
    ./app_tracking -sensor_type XP2 -calib_file xxxxx.yaml -pb_load /tmp/rec_data/live.pb -path_follower walk -guide_port 8889 -guide_ip 127.0.0.1
    ```
    * After the program has been initiated, if no landmarks was set during recording, it will first try to relocate itself, and start sending guiding message based on the recorded path. If the recorded path was a loop, it will provide guidance endlessly.
    * If you happen to set landmarks during map recording, after the program has been initiated, you need to first press the letter for the corresponding landmark to start the guidance. Upon arriving at the landmark, it would stop sending guiding messages and wait for the next landmark keypress.

## Depth View and Obstacle Detection
Sample program `app_tracking` can also display depth view and enable obstacle detection.
* To enable depth mode, use the following command:
  ```bash
  ./app_tracking -sensor_type XP2 -calib_file xxxxx.yaml -show_depth
  ```
  `-show_depth` is a flag to turn on depth view and obstacle detection.

* When running in this mode, you'll see a window displaying depth view and if the hardware senses obstacle within 1 meter, a warning message will be output in the terminal with distance information.  
![depth](images/sample_program_depth.png)

## Recognition
Sample program `app_tracking` also boasts recognition features powered by Baidu Cloud(internet connection required) like OCR, object recognition, face attribute and face recognition, etc. To use these features, please go [here](https://console.bce.baidu.com) to register. Each API has quotas every day that you can try out for free.
* After registration, you will be given three keys that will be used for calling APIs:
  * id: your application id
  * ak: your API key
  * sk: your API secret key
* Create a file called `keys` under `~/XP_release`, and put the above keys inside:

  ```bash
  id=xxxx
  ak=yyyy
  sk=zzzz
  ```
* To run the program with recognition features enabled, run the following command:

  ```bash
  ./app_tracking -sensor_type XP2 -calib_file xxxxx.yaml –ocr –face_attribute –face_recognition
  ```
  * `-ocr` flag to enable optical character recognition
  * `-face_attribute` flag to enable face attributes
  * `-face_recognition` flag to enable 1:N face recognition

* You can enable the above recognition flags as needed. After the program starts, wait for a few seconds for initiation, then press `R` to activate enabled recognitions.
* Face attributes and face recognition results will be displayed in a new pop-up window, whereas OCR results will be shown in terminal. ***Each pressing of `R` key will only incur one HTTP request for each API enabled. And the results will be shown after all the responses are received.***
* Due to limited space in the window, sample program only displays partial results. To see the complete list of results and documentation for the API calls, please refer to the **Recognition** section in wiki. You can find sample usage of the above APIs in `app_tracking.cpp`.  
![recognition](images/sample_program_recognition.png)
