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


## Unity-side Set-up
1. Install the latest version of Unity.
2. Create a new 3D project.
3. In the new project, go to `File > Build Settings ... > Player Settings... > Other Settings > Configuration` and change the `Api compatibility level` to `.NET 4.x`
4. In the top menu bar, navigate to `Edit > Project Settings > Physics` and make sure that the `Solver Type` is set to `Temporal Gauss Seidel`.
> [This prevents erratic behavior in the joints that may be caused by the default solver.](https://github.com/Unity-Technologies/Unity-Robotics-Hub/blob/main/tutorials/pick_and_place/1_urdf.md#setting-up-the-robot)
5. Open `Window > Package Manager`.
6. In the Package Manager window, find and click the `+` button in the upper left-hand corner of the window. Select `Add package from git URL...`.
7. There are two packages that need to be imported:  
    i. [ROS-TCP-Connector](https://github.com/Unity-Technologies/ROS-TCP-Connector): `https://github.com/Unity-Technologies/ROS-TCP-Connector.git?path=/com.unity.robotics.ros-tcp-connector`  
    ii. [URDF Importer](https://github.com/Unity-Technologies/URDF-Importer): `https://github.com/Unity-Technologies/URDF-Importer.git?path=/com.unity.robotics.urdf-importer`

### Importing the URDF File
1. In Ubuntu, open up a terminal window and install the necessary packages by running the code `sudo apt install ros-noetic-libfranka ros-noetic-franka-ros`.
> The files in the repository are in the .urdf.xacro format and need to be converted into the .urdf format in order for the URDF importer in Unity to work.
2. In a terminal window, execute `rosrun xacro xacro $(rospack find franka_description)/robots/panda_arm.urdf.xacro gazebo:=true hand:=true> panda_arm.urdf` which should create the aforementioned .urdf file in the home directory of the Ubuntu VM.
3. Copy the **panda_arm.urdf** file from the home directory of the Ubuntu VM to Windows.
4. In the Windows environment, download the [**franka_ros** repository](https://github.com/frankaemika/franka_ros).
5. Open the Unity 3D project.
6. In the **Assets** folder of the Unity 3D project, create a new folder called **"URDF"**.
7. Move the **franka_description** folder located in `franka_ros` to the newly created **URDF** folder.
8. Move the **panda_arm.urdf** file from the wherever it is located to the **URDF** folder.
9. In the project window of Unity, find the **panda_arm.urdf** file located under `Assets > URDF`, right click the file and click `Import Robot from URDF`
> If everything is executed correctly, you should now end up with the Franka Emika Panda imported into the Unity scene. The following steps configure the Unity scene and the robot model in order to have a fully functional basic simulation of the robot.
***
Too tired for now, check out [this link](https://github.com/Unity-Technologies/Unity-Robotics-Hub/blob/main/tutorials/pick_and_place/1_urdf.md#setting-up-the-robot) for a detailed description of the following steps.
***
10. Add a plane
11. Adjust the camera
12. change the stiffness/damping/etc. values
13. Make the base link immovable
14. Press play and try moving the joints individually.

## Establishing Connection Between Unity and ROS

# Scope
The aim of this thesis is to design a gripping feedback from the Franka Emika Panda robot to a multi-sensory feedback glove TouchDIVER, designed by Weart.