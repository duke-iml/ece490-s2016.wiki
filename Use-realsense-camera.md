To use realsense camera, you need two workstations: W1 running windows and W2 running Ubuntu. You need to plug the camera into USB 3.0 port(it has an extra "SS" label) on W1 and use it as a server to broadcast data, which can be received on W2. The reason for doing this is that the driver gives us a good match between RGB and depth data only works on windows.

Note: I was able to use workstation 1,2,3 and 5 as W1. Somehow the realsense camera doesn't work on workstation 4. But you can use any one as W2.  

On W1:
--------------------
1.There is a RealSenseService application on your desktop. Right click it and chose properties to check the IP setting, as shown below:

![](https://github.com/duke-iml/ece490-s2016/blob/master/figure/set_IP.png)

The structure is tcp://IPaddress:Port. Port can be set to any number you like, but we use 3457 as default. You can check your IP address by run "ipconfig" in a terminal (cmd on windows). It should be 10.236.XX.XXX.

2.After you check the IP setting, you can double click it. If you are lucky, you should see something like this:

![](https://github.com/duke-iml/ece490-s2016/blob/master/figure/working_demo.png)

This means everything is working. However, it is very likely(>50%) that you get some error like "Failed to locate any video stream". Somehow the USB connection is not very stable for realsense camera. The way to solve this is just unplug and plug the camera again, or use another USB 3.0 port, or switch to another workstation... Sometimes you just need to wait for a few minutes and it will just work. Be patient. 


On W2:
----------------