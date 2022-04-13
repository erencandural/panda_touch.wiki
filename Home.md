# Introduction
This is a step-by-step guide of how I set up and configure my working environments for the time being. This wiki should allow you to get the working environment I'm working on so far.

# Guide
This guide should take you from installing every package to configuring the environments you'll be working on. While some steps are not explicitly mentioned here, the key steps are explained to the best of my abilities.
The system works on a Windows computer with a virtual machine (Oracle VM in this case) running the latest version of Ubuntu, which is 20.04.4 at the moment.

The tutorial on how to install Ubuntu on Oracle VM can be found [here](https://brb.nci.nih.gov/seqtools/installUbuntu.html). I've personally followed the tutorials explained on the [ROS# wiki](https://github.com/siemens/ros-sharp/wiki/User_Inst_UbuntuOnOracleVM) but then chosen to follow the [Unity Robotics Hub](https://github.com/Unity-Technologies/Unity-Robotics-Hub) examples because they have produced better results for me personally.

## Ubuntu Side Set-up
1. Install Ubuntu on Oracle VM as explained in the following link.
2. Install ROS on your current Ubuntu VM and follow [these tutorials](http://wiki.ros.org/ROS/Tutorials) to get acquainted with creating a workspace.

### MoveIt!
* The [MoveIt! tutorials](https://ros-planning.github.io/moveit_tutorials/) use Franka Emika Panda by default so we will be running the model in [this one](https://ros-planning.github.io/moveit_tutorials/doc/quickstart_in_rviz/quickstart_in_rviz_tutorial.html) to launch the visualization in RViz. It's also useful because the `demo.launch` file replaces the actual robot controls with the `joint_state_publisher`, which is what we want at this point.
* Following this tutorial also ensures that the important packages such as catkin and wstool that may have been skipped over in the ROS tutorials are installed.

## Establishing Connection Between Unity and ROS

# Scope
The aim of this thesis is to design a gripping feedback from the Franka Emika Panda robot to a multi-sensory feedback glove TouchDIVER, designed by Weart.