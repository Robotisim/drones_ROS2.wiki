## Issue Link [#1](https://github.com/Robotisim/drones_ROS2/issues/1)

### Project Overview
The project also includes launch files for initializing a drone simulation in Gazebo and visualizing it using RViz. These files set up the simulation environment and visualization tool with configurations specific to the drone and the TurtleBot3.

### Install Dependencies
- Clone this robot simulation [repository](https://github.com/noshluk2/sjtu_drone/tree/4388fd30b4d055c0d95e88936fe91d84c1933b70)

### Running Project
- Clone the repository into your ROS2 workspace (if not done already) using:
    ```
    git clone -b running_projects https://github.com/Robotisim/drones_ROS2.git
    ```
- Build your workspace and source it ( assuming you are in worksapce root directory) , run the following command
    ```
    colcon build && source install/setup.bash
    ```
- Submodules Initialize
    ```
    git submodule init
    git submodule update
    ```
- Export turtlebot3 model
    ```
    export TURTLEBOT3_MODEL=waffle_pi
    ```
- Open a terminal and run the following command to launch Drone Following Tb3 Project
    ```
    ros2 launch drive_drone p1_b_tb3_drone_gazebo.launch.py
    ```

### Nodes
- **p1_a_drive_node.cpp**:
 This file contains the implementation of a node that drives the motion of the drone. Node is created which have basic functionality for controlling the drone's movements.

- **p1_b_tb3_follower.cpp**:
 This file contains the implementation of a node that enables a TurtleBot3 (tb3) to follow the drone. Node for coordinating the movements of the drone and the TurtleBot3.

### Launch Files
- **p1_a_drone_fly_gazebo_rviz.launch.py**:
 This file is used to launch the Gazebo simulation environment and the RViz visualization tool with configurations specific to a drone. This is part of the basic setup for drone simulation and visualization.

- **p1_b_tb3_drone_gazebo.launch.py**:
 This file is used to start the Gazebo simulation environment with a specific drone model, the TurtleBot3 (tb3). This is also part of the basic setup for drone simulation.


### Learning Outcomes
- Drone Controlling
- Image Processing with OpenCV
---