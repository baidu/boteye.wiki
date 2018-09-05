Sensor calibration is a crucial step to guarantee the good performance of the algorithm. Each sample hardware we provide has been installed and fixed in our metal box and has been calibrated before sending out. Under normal condition, the calibration file should be valid for a long perioud of time. But in case of dropping or bumping during the use, you may want to redo the calibration if the performance has gone bad.

# Preparation
Each time when you want to execute `xp_sensor_logger`, please go to the root directory of the repo and run the following command:
```bash
source config_environment.sh
```
You need to run the above bash script once to setup environment variables for each new terminal opened.

# Data Collection
The first step of calibration is data collection. As the quality of the data collected determines the outcome of the calibration, please follow the instruction closely.  

* Connect the hardware to PC, and go to the build folder to execute the following command to start the data collection:
    ```bash
    ./xp_sensor_logger -record_path /tmp/record1 -sensor_type XP2 -calib_mode
    ```
    `xp_sensor_logger` is the program for data collection and verification:
  * `-record_path` indicates the location to store the data to be collected.
  * `-sensor_type` indicates the hardware type, currently `XP2`.
  * `-calib_mode` specifies that under this mode, for each pressing of the spacebar key, one set of pictures will be saved.   

  To see the complete list of options, use `-helpshort`.
* Find the AprilTag image under root directory named `AprilTag5x7.png` and print it on a A4/letter paper. Measure the side length of one QR code and lay it on a **flat surface**. (Depending on the size of the paper, the length may vary, please measure it to the proximity of millimeters and jot it down. It should be around 3cm.）
* Take the sensor and collect data as follows(each pressing of spacebar collects one set of pictures):
    * In addition to the two windows showing image streams both cameras captured, you should see two more windows showing red grids after collecting several images. The area marked by those red grids typically means insufficient coverage. You should keep taking pictures in these areas until all the grids dissappear in both windows.
 ![grid](images/calibration_grid.png)
    * **Class A**: All the QR codes are captivated in both left and right camera views. Please take at least 20 class A images.   
 ![Class A](images/calibration_class_A.png)
    * **Class B**: Some of the QR codes are outside the view of each cameras while some are within. This is to make sure that all the corners and margin of each camera view has been covered several times by some QR code. Please take at least 40 class B images.  
 ![Class B](images/calibration_class_B.jpg)
* *Please take enough pictures to ensure that all the areas of each camera view has been covered several times. It it generally advised that the total number of pictures be around 60.*
* In case some margin area cannot be covered due to FOV limit, you can add parameter `-valid_radius xxx` to decrease the valid radius that is used to calculate coverage. The default value is 360.
* **Attention: Be careful not to include monitor/screen in the camera view, as the QR codes may appear twice, which would cause the calibration to fail.**
* After data collection, press `ESC` to quit the program.

# Coverage Preview
After data collection, we need to preview to see if we have enough coverage.  
* To see the coverage, execute:
    ```bash
    ./cam_calibration -folder_path /tmp/record1/ -square_size X -show_coverage
    ```
    `cam_calibration` is the program to view coverage and generate calibration file.
    * `-folder_path` corresponds to the path where the collected data is stored.
    * `-square_size` specifies the length of the QR code you measured during data collection, in **meter**, e.g. 0.032.
    * `-show_coverage` is a flag to tell the program to display coverage.

  To see the complete list of options, use `-helpshort`.

* The program should load the collected data and generate two coverage images for each camera as follows(the left camera coverage would be displayed first, then press any key to show the right one):  
![Coverage](images/calibration_coverage.png)
* Notice the coverage of the dots indicates whether the corresponding area has been covered by QR code during data collection. *You should see the dots spread densely and evenly across all over both camera views.*
* **In case the dots in some area is not dense enough, you would see ***red square*** on that area. Now you should take 1-2 more pictures targeting that area(don't need to delete the entire folder and start over), until you see no more red squares.**
* In case some margin area cannot be covered due to FOV limit, you can add parameter `-valid_radius xxx` to decrease the valid radius that is used to calculate coverage. The default value is 360.
* Press any key to quit the program.

# Calibration
Once we have decent coverage, we can proceed to calibration.
* To calibrate, execute the following command:
    ```bash
    ./cam_calibration -folder_path /tmp/record1/ -square_size X -save_calib_yaml /tmp/calib.yaml -show_reproj
    ```
   `cam_calibration` is the program we use to generate a calibration file.
   * `-folder_path` corresponds to the path where the collected data is stored.
   * `-square_size` specifies the length of the QR code you measured during data collection, in **meter**, e.g. 0.032.
   * `-save_calib_yaml` specifies the location and name of the calibration file to be generated
   * `-show_reporj` is a flag to display a set of images to show the quality of the calibration

  To see the complete list of options, use `-helpshort`.
* Depending on the quantity of the data collected, it takes around 3-20 minutes for the program to finish. You should be able to see the coverage dots as follows.
  * **GREEN** dots are good ones, **YELLOW** dots are not so good ones and **RED** dots are poor ones. If you see lots of yellow or red ones it means the images captured are of low quality(generally because of blurring or being too dark). In such case, please delete the original folder and redo data collection.
  * Besides the color of the dots, you would also want to see the coverage of the dots. You should expect to see dots spread densely and evenly across both canvas.  
 ![reproj](images/calibration_reproj.png)
* **If you used parameter `-valid_radius xxx` in previous steps to decrease the valid radius that is used to calculate coverage, make sure to include it here too.**
* Press `ESC` to quit the program after it's completed.

# Verification
After the calibration file has been generated, you need to verify if it's valid.
* To verify the calibration file, execute the following command:
    ```bash
    ./xp_sensor_logger -calib_verify -calib_yaml ./tmp/calib.yaml -sensor_type XP2
    ```
    `xp_sensor_logger` is the program for data collection and verification:
    * `-calib_verify` is a flag to turn on the verify mode
    * `-calib_yaml` specifies the calibration file to be verified
    * `-sensor_type` indicates the hardware type, currently `XP2`.  

  To see the complete list of options, use `-helpshort`.

* Take the hardware and point to the QR code paper. You should see a `score` on the top left corner of the window.
    * Score ranges from 0 to 100.
    * When the paper is at the center of the view, the score should be 100. If not, start over the whole calibration process.
    * When the paper is at the margin/edge of the view, the score may be lower. But if the score is lower than 60 for most of the area, you should also redo the calibration.
    ![score](images/calibration_score.png)
* If the score is acceptable, open the calibration file(/tmp/calib.yaml in the above example), copy the section starting from `"Camera":`(below `angv_noise_var`) till the end of the file, and paste it to overwrite the corresponding section of the original calibration file. **Note: yaml files are strict in formatting. Make sure to align the content as it was.**  
![yaml](images/calibration_yaml.png)
* Congratulations! Now you are all done for the calibration process. If the hardware is dropped or bumped and the performance is poor in the future, please redo the calibration.

# Video
We also provide several videos that record all the process of stereo camera calibration, it's available both on youku and QIY(coming soon)

* [video 1, youku](https://v.youku.com/v_show/id_XMzgwMDg1NDU5Mg==.html?spm=a2h0k.11417342.soresults.dtitle)
* [video 2, QIY](http://www.iqiyi.com/w_19s0u7se2l.html)
* [video 3, youtube](https://www.youtube.com/watch?v=D7NpVjIGN7A&feature=youtu.be)
* [video 4, youku](https://v.youku.com/v_show/id_XMzgwNDM5NDY4NA==.html?spm=a2h3j.8428770.3416059.1)
* [video 5, youtube](https://youtu.be/FHK03kxSZfM)
