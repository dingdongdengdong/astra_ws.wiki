##Description
---
The `src/astra_controller/astra_controller/experiments` # directory contains experimental ROS 2 nodes and related code for teleoperating the Astra robot. These nodes are not part of the core controller functionality but provide ways to test and explore different teleoperation methods. The directory includes implementations for controlling the robot using a SpaceMouse and a leader arm.  
  

##content
---
teleop_spacemouse_node.py: A ROS 2 node that allows teleoperation of the robot using a SpaceMouse. It reads SpaceMouse input and publishes goal poses and gripper commands for the robot arms.  

spacemouse_agent.py: A class that acts as an agent to interface with the SpaceMouse expert.  

spacemouse_expert.py: A class that provides an interface to the SpaceMouse device, reading its state and providing actions and button states.  

teleop_leader_arm_node.py: A ROS 2 node that enables teleoperation of the robot by mimicking the movements of a leader arm. It reads the leader arm's joint states and gripper state, then publishes corresponding goal poses and gripper commands for the robot.  

leader_arm_controller.py: A class to interface with the leader arm device.  

