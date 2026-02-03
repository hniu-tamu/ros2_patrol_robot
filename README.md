# Patrol robot based on ROS 2 and Navigation 2
## 1. Project introduction
This project is based on ROS 2 and Navigation 2 to build the simulation function for a patrol robot. 

The patrol robot needs to move around target points continuously. After reaching each target point, the patrol robot need to play the sound and record an image locally. 

Functions for each package:
- fishbot_description Robot description file, including simulation settings
- fishbot_navigation2 Robot navigation settings
- fishbot_application Robot navigation with Python
- autopatrol_interfaces Robot patrol related interfaces
- autopatrol_robot Robot patrol realization package
## 2. Methods for application
- System version: Ubuntu 22.04
- ROS version: ROS 2 Humble

### 2.1 Install dependencies
The project used slam-toolbox for mapping, navigation 2 for navigation, Gazebo for simulation, ros2-control for control, please install the following:
1. Install SLAM and Navigation 2
```
sudo apt install ros-$ROS_DISTRO-nav2-bringup ros-$ROS_DISTRO-slam-toolbox
```

2. Install simulation related packages
```
sudo apt install ros-$ROS_DISTRO-robot-state-publisher ros-$ROS_DISTRO-joint-state-publisher ros-$ROS_DISTRO-gazebo-ros-pkgs ros-$ROS_DISTRO-ros2-controllers ros-$ROS_DISTRO-xacro
```

3. Install voice and image related packages
```
sudo apt install python3-pip -y
sudo apt install espeak-ng -y
sudp pip3 install espeakng
sudp apt install ros-$ROS_DISTRO-tf-transformations
sudo pip3 install transforms3d
```

### 2.2 Run
After installation, use colcon to build and run
```
colcon build
```
Run simulation
```
source install/setup.bash
ros2 launch fishbot_description gazebo.launch.py
```
Run navigation
```
source install/setup.bash
ros2 launch fishbot_navigation2 navigation2.launch.py
```
Run patrol
```
source install/setup.bash
ros2 launch autopatrol_robot autopatrol.launch.py
```

## 3. Author

- [Haoyu Niu](https://github.com/hniu-tamu)
