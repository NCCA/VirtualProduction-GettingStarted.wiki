## Connecting Cortex data stream to Unreal
1. Open new blank Film project in UE4.25
2. Edit->Plugins. Enable "MAC Live Link". Restart UE.
3. Window->LiveLink. +Source->MAC LiveLink. Cortex IP address (broadcasting Mocap info) should be 20.0.0.1. Unreal IP (this machine) should be 20.0.0.2. These are static IP addresses. Connect. If Cortex is broadcasting you should see a number of "Subjects" in the lower panel, including the Cannon_LT.

![](https://github.com/NCCA/VirtualProduction-GettingStarted/blob/main/pics/unreal_livelink_receiving.png)

## Creating a Virtual Cinematic Camera
Note that instructions for creating a Virtual Camera are also provided in the "Motion Analysis Unreal Live Link Plugin" manual, but this does not support full lens property encoding. These instructions are for the creation of a cinematic camera which can represent physical lens properties.

1. Click "Add New->Blueprint Class" in the content browser. Under "All Classes" type "cinecameraactor" and create this. Give it a natty name (e.g. "VPCineCam"?).
2. Double click on this to open up the blue print editor.
