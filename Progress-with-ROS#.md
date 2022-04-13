ROS# is a set of libraries that enables the communication between ROS and Unity.

* Set-up
* Importing the URDF file
* Setting up object tracking

# Set-up
1. 

# Importing the URDF File
1. In Ubuntu, open up a terminal window and install the necessary packages by running the code `sudo apt install ros-noetic-libfranka ros-noetic-franka-ros`.
> The files in the repository are in the .urdf.xacro format and need to be converted into the .urdf format in order for the URDF importer in Unity to work.
2. In a terminal window, execute `rosrun xacro xacro $(rospack find franka_description)/robots/panda_arm.urdf.xacro gazebo:=true hand:=true> panda_arm.urdf` which should create the aforementioned .urdf file in the home directory of the Ubuntu VM.
3. Copy the **panda_arm.urdf** file from the home directory of the Ubuntu VM to Windows.
4. In the Windows environment, download the [**franka_ros** repository](https://github.com/frankaemika/franka_ros).
5. Open the Unity 3D project.
6. In the **Assets** folder of the Unity 3D project, create a new folder called **"URDF"**.
7. Move the **franka_description** folder located in `franka_ros` to the newly created **URDF** folder.
8. Move the **panda_arm.urdf** file from the wherever it is located to the **URDF** folder.
9. In the project window of Unit