# Introduction
This is a step-by-step guide of how I set up and configure my working environments for the time being. This wiki should allow you to get the working environment I'm working on so far.

# Step-by-Step Guide
This guide should take you from installing every package to configuring the environments you'll be working on.

## Unity
* Install the latest version of Unity
* Create a new 3D project
* In the new project, go to `File > Build Settings ... > Player Settings... > Other Settings > Configuration` and change the `Api compatibility level` to `.NET 4.x`
* Clone the [ROS#](https://github.com/siemens/ros-sharp) repository to your computer and copy the `RosSharp` folder located under `ros-sharp > Unity3D > Assets` into your Unity project's folder.
You should now see the 'RosBridgeClient' option at the top of the window.

### Scope
The aim of this thesis is to design a gripping feedback from the Franka Emika Panda robot to a multi-sensory feedback glove TouchDIVER, designed by Weart.