# Ari Simulation Setup

1. Run ROS and Ubuntu installation following this [tutorial](https://wiki.ros.org/Robots/ARI/Tutorials/Installation/InstallUbuntuAndROS) install the correct ubunto for noetic (Focal, Ubuntu 20.04)
-   For the step 2 ROS Packages Installation replace with this and then follow as usual
-   ```
  sudo apt-get update
  sudo apt-get install git python-rosinstall ros-noetic-desktop-full python-catkin-tools ros-noetic-joint-state-controller ros-noetic-twist-mux ros-noetic-ompl ros-noetic-controller-manager ros-noetic-moveit-core ros-noetic-moveit-ros-perception ros-noetic-moveit-ros-move-group ros-noetic-moveit-kinematics ros-noetic-moveit-ros-planning-interface ros-noetic-moveit-simple-controller-manager ros-noetic-moveit-planners-ompl ros-noetic-joy ros-noetic-joy-teleop ros-noetic-teleop-tools ros-noetic-control-toolbox ros-noetic-sound-play ros-noetic-navigation ros-noetic-depthimage-to-laserscan ros-noetic-moveit-commander
  ```