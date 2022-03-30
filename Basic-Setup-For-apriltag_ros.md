Basic Setup of Apriltag_ros

# Resizing an individual tag to a desired dimension.
To be added

# Making sure [apriltag_ros](http://wiki.ros.org/apriltag_ros) returns tf 
Before jumping straight to roslaunch the continuous_detection from [apriltag_ros](http://wiki.ros.org/apriltag_ros). Please remember to calibrate your camera. See [here](http://wiki.ros.org/camera_calibration) for documentation on how to calibrate your camera.

Next, make sure that publish_tf under setting.yaml from the apriltag_ros package is set to true as shown below.
![](https://github.com/macs-lab/lab_doc/blob/master/pictures/Basic%20Setup%20For%20apriltag_ros/makesure_tf_true.png)
If either one mentioned above is not sufficed. It is expected to receive zeros for translation and orientation even tags are detected when you echo /tf as shown below.

![](https://github.com/macs-lab/lab_doc/blob/master/pictures/Basic%20Setup%20For%20apriltag_ros/apriltag_data.JPG)


If everything is set as instructed, tf should return relative data as expected. An example is shown below.
![](https://github.com/macs-lab/lab_doc/blob/master/pictures/Basic%20Setup%20For%20apriltag_ros/apriltag_zero.JPG)