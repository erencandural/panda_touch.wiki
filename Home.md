# Introduction
This is a step-by-step guide of how I set up and configure my working environments for the time being. This wiki should allow you to get the working environment I'm working on so far.

# Step-by-Step Guide
This guide should take you from installing every package to configuring the environments you'll be working on. The system works on a Windows computer with a virtual machine (Oracle VM in this case) running the latest version of Ubuntu, which is 20.04.4 at the moment.

## Unity-side Set-up
* Install the latest version of Unity
* Create a new 3D project
* In the new project, go to `File > Build Settings ... > Player Settings... > Other Settings > Configuration` and change the `Api compatibility level` to `.NET 4.x`
* Clone the [ROS#](https://github.com/siemens/ros-sharp) repository to your computer and copy the `RosSharp` folder located under `ros-sharp > Unity3D > Assets` into your Unity project's folder.
You should now see the 'RosBridgeClient' option at the top of the window.

### Establishing Connection Between Unity and Ubuntu
* Open up the terminal in Ubuntu, type `hostname -I` and copy the IP address of the virtual machine.
* On Unity, in the game objects pane, right-click and select `Create Empty` to create an empty game object.
* In the inspector pane, click `Add Component` and type `ROS Connector`.
* After the ROS connector component has been added, modify it so that its `Protocol` reads `Web Socket NET` (which is the option for anything above Windows 8) and change the `Ros Bridge Server Url` to include the IP address of the virtual machine so that it reads `ws://IP-address-of-the-VM:9090`.

### Scope
The aim of this thesis is to design a gripping feedback from the Franka Emika Panda robot to a multi-sensory feedback glove TouchDIVER, designed by Weart.