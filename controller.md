## Overview

The `src/astra_controller/astra_controller` directory contains the core logic for controlling the Astra robot. It includes Python modules that define ROS nodes and controllers for various robot components such as the arms, head, lift, and base. The primary module, `astra_controller.py`, acts as a high-level interface, aggregating sensor data and publishing commands to the individual component controllers. Other modules within this directory implement specific controllers and nodes that interface with hardware or simulation.

[[controller-experiments]]  
[[arm-controller]]

## Module Descriptions

* `astra_controller.py`: The central controller that initializes ROS, manages robot state (joint positions, camera images, odometry), and publishes commands to control the robot's various components. It subscribes to sensor data and command topics, and publishes joint commands, end-effector poses, and velocity commands.
* `arm_controller.py`: Low-level driver that communicates directly with the arm's hardware via a serial port, handling packet-based communication. It converts between raw sensor data and SI units, manages joint limits, and runs a background thread to process incoming data.
* `arm_node.py`: Bridges the `ArmController` with ROS. It translates the arm's state into ROS messages (`JointState`) and listens for commands from ROS topics (e.g., `joint_command`, `gripper_joint_command`).
* `base_controller.py`: Manages ODrive motor controllers over CAN, converting linear and angular velocities to wheel positions and providing feedback for odometry.
* `base_node.py`: Integrates with `BaseController` to control the robot's base, publishing odometry and TF transforms based on velocity commands received via ROS.
* `cam_node.py`: Captures video from a camera and publishes it as ROS Image messages, with configurable resolution and frame rate.
* `dry_run_node.py`: Simulates joint states for a robotic arm, gripper, and lift, useful for testing without hardware.
* `head_controller.py`: Controls the robotic head via serial communication, converting between raw encoder values and radians, and managing position and torque commands.
* `head_node.py`: Bridges the `HeadController` with ROS, publishing joint states and subscribing to position and torque commands for the head.
* `ik_node.py`: Computes inverse kinematics for a 6-DOF robot arm (including lift) using a URDF model, publishing joint commands to achieve desired end-effector poses.
* `lift_controller.py`: Controls the lift mechanism via serial communication, converting between pulse counts and meters, and managing position commands.
* `lift_node.py`: Bridges the `LiftController` with ROS, publishing lift joint states and subscribing to position commands.
* `moveit_relay_node.py`: Relays commands to MoveIt for motion planning and execution.
* `teleop_node.py`: Provides teleoperation functionality for the robot.
* `teleop_web_node.py`: Provides a web-based interface for teleoperating the robot.

## Data Flow