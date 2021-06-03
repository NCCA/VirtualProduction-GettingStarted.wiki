Make sure the motion capture cameras are switched on before executing Cortex.

## Starting the Live Capture Session
On the Motion Capture machine:
1. Run "Cortex-64 8.1.0.2017" as administrator.
2. Resume the last project.

![Cortex Startup Screen](https://github.com/NCCA/VirtualProduction-GettingStarted/blob/main/pics/cortex_startup.png)

3. If the cameras are switched on, Cortex should find them on startup, e.g. 

![Cameras found on startup.](https://github.com/NCCA/VirtualProduction-GettingStarted/blob/main/pics/cortex_camerasfound.png)

4. The capture may start automatically, or you might need to click "Connect to Cameras" and then hit the blue "play" button. Cortex will now be broadcasting the motion capture information.

![](https://github.com/NCCA/VirtualProduction-GettingStarted/blob/main/pics/cortex_startcapture.png)

5. You might want to convince yourself that this is working - move around the camera to check the frustrum is moving in the 3D viewer. Also adjust the lens focal length (W/T) and the frustrum should adapt. 

![The 3D Viewer window in Cortex](https://github.com/NCCA/VirtualProduction-GettingStarted/blob/main/pics/cortex_viewer.png)

## Troubleshooting
1. To change the broadcast IP address click on the 3D viewer window, click "Additional 3D settings" and change the "NIC address". This is not recommended unless you know what you're doing.

![](https://github.com/NCCA/VirtualProduction-GettingStarted/blob/main/pics/cortex_settings.png)

2. Latency can be a serious problem in Virtual Production - you should be aiming for <6ms. You can improve this by increasing the frame rate of the cameras at the cost of accuracy. This can be done in the panel below. Raptors can be increased to 150fps before issues arise with accuracy. Kestrels can go higher than this (exact figure needed). An FPS of 240-300 seems to provide a good compromise between accuracy and latency when using our legacy system. A higher FPS should be supported when using our newer HD Kestrel system installed in PGB Sound Stage.

![](https://github.com/NCCA/VirtualProduction-GettingStarted/blob/main/pics/cortex_cameras.png)

3. I will need to create a separate Wiki to explain how to create props.
4. *If you bump or reposition a mocap camera the entire system will need to be recalibrated, a process which can take hours. Also changing the lens will mean lens encoding will need to be recalibrated. Please don't bump the cameras!*