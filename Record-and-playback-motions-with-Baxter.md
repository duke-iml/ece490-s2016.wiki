Once you are familiar with [Baxter basics](https://github.com/duke-iml/ece490-s2016/wiki/Baxter-Basics), you can start having fun with it. First thing you might want to do is to record and playback some interesting motions.

### Turning on
Turn Baxter on by going behind it and hitting the large white power button once. Do not hold the button, very bad things may happen.

### Connecting
On the computer, connect to Baxter by opening the terminal and typing the following (note: you probably know this, but you don't type the `$`):
   
    $ cd ~/ros_ws
    $ . baxter.sh

###Starting motion server
Go to the common folder and start Motion Server by typing the following

    $ cd ~/ece490-s2016/common
    $ ./MotionServer_physical

This will start a server that can receive/send motion data from/to baxter.  

### Recording a motion
Open a new terminal and connect to baxter again. Type the following:

    $ cd ~/ece490-s2016/common
    $ python Testing/arm_motion_record.py commanded

Now you can move the arm around while grabbing the cuff as you did in the zero-gravity mode. Press "Ctrl+C" when you are done. The data for that motion will be saved to arm_motion.traj in common folder.

### Playing back
In the same terminal, just type

    $ python Testing/arm_motion_playback.py arm_motion.traj

The motion should play back. You can also try

    $ python Testing/arm_motion_playback.py arm_motion.traj scale

where "scale" should be a number. For example, if scale=2, the motion will be played with double speed. 


### Q&A
1. What if the robot doesn't playback motions?  
Check config.py in Motion folder. Make sure the mode is set to physical in the beginning. Restart MotionServer_physical and try again.

   
