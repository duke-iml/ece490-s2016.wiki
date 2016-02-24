Kinect

1. To start using kinect, open a terminal and run  

      $ roslaunch kinect2_bridge kinect2_bridge.launch
    
This will let ROS system start getting data from kinect. You should see the system starts and stops with "waiting for clients to connect".

2. Open a new terminal. Run 

    $ rosrun kinect2_viewer kinect2_viewer sd cloud

And you will see a new window pop up with a point cloud view. Here's link explaining the parameters for kinect2_viewer function: https://github.com/code-iai/iai_kinect2/tree/master/kinect2_viewer

