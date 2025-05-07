```mermaid
graph TD
    subgraph User_Input ["User Input"]
        direction LR
        UI["Web Browser UI / Local Camera"] --> CamInput{"Camera Feed + User Actions"};
    end

    subgraph Non_ROS_Vision_Processing ["Non-ROS Vision Processing"]
        direction LR
        CamInput --> ATeleopProc["astra_teleop/process.py - ArUco Detection and Pose Estimation"];
        ATeleopProc --> ProcessedVisionData{"Processed Vision Data (Marker Poses)"};

        subgraph Web_Interface ["non_ros_src/astra_teleop_web"]
            direction LR
            CamInputWeb["Web Client (index.html, index.js, opencv.js)"] -->|Marker Data, Pedal via WebRTC| WebServer["webserver.py"];
            WebServer --> Teleoperator["teleoprator.py"];
            Teleoperator -->|Uses| ATeleopProc;
            Teleoperator --> WebArmGoal{"Arm Goal Pose (Tsgoal)"};
        end
    end

    subgraph ROS2_System ["ROS2 System (ros_src)"]
        direction TB

        subgraph ROS_Input_Nodes ["ROS Input Nodes"]
            direction LR
            ProcessedVisionData --> TeleopNode["astra_controller/teleop_node.py"];
            WebArmGoal --> TeleopWebNode["astra_controller/teleop_web_node.py"];
        end

        subgraph ROS_Controllers ["ROS Controllers"]
            direction LR
            TeleopNode -->|Target Pose| AstraCtrl["astra_controller/astra_controller.py"];
            TeleopWebNode -->|Target Pose| AstraCtrl;
            AstraCtrl --> ArmCtrl["astra_controller/arm_controller.py"];
            AstraCtrl --> OtherCtrls["(Head, Gripper, Base Ctrls)"];
            ArmCtrl -->|Joint Commands| SimOrHW{"Simulated/Real Robot"};
            OtherCtrls -->|Joint Commands| SimOrHW;
        end

        subgraph Simulation_Setup ["Simulation - MoveIt povr Gazebo/RViz"]
            direction TB
            LaunchSim["astra_moveit_config/launch/demo.launch.py"] --> RVizGazebo["RViz / Gazebo"];
            RobotModel["astra_description (URDF)"] --> RVizGazebo;
            ROS2CtrlCfgs["astra_moveit_config/config/ros2_controllers.yaml"] --> SimCtrlManager["Simulated Controller Manager (e.g., FakeControllerManager or Gazebo Controllers)"];
            SimCtrlManager --> SimOrHW;
        end

        subgraph Main_Launch_File ["Main Launch"]
             StartLaunch["astra_controller/launch/start.launch.py"] --> AstraCtrl;
             StartLaunch --> TeleopNode;
             StartLaunch --> TeleopWebNode;
             StartLaunch -->|Can Include| LaunchSim;
        end
    end

    style User_Input fill:#E6E6FA,stroke:#333,stroke-width:2px
    style CamInput fill:#ADD8E6,stroke:#333,stroke-width:1px
    style Non_ROS_Vision_Processing fill:#FFFACD,stroke:#333,stroke-width:2px
    style ATeleopProc fill:#FAFAD2,stroke:#333,stroke-width:1px
    style ProcessedVisionData fill:#FFEFD5,stroke:#333,stroke-width:1px
    style Web Trinface fill:#F0FFF0,stroke:#333,stroke-width:1.5px
    style CamInputWeb fill:#98FB98,stroke:#333,stroke-width:1px
    style WebServer fill:#AFEEEE,stroke:#333,stroke-width:1px
    style Teleoperator fill:#AFEEEE,stroke:#333,stroke-width:1px
    style WebArmGoal fill:#FFE4E1,stroke:#333,stroke-width:1px
    style ROS2_System fill:#D3D3D3,stroke:#000,stroke-width:2px
    style ROS_Input_Nodes fill:#F5DEB3,stroke:#333,stroke-width:1.5px
    style TeleopNode fill:#FFEBCD,stroke:#333,stroke-width:1px
    style TeleopWebNode fill:#FFEBCD,stroke:#333,stroke-width:1px
    style ROS_Controllers fill:#E0FFFF,stroke:#333,stroke-width:1.5px
    style AstraCtrl fill:#B0E0E6,stroke:#333,stroke-width:1px
    style ArmCtrl fill:#B0E0E6,stroke:#333,stroke-width:1px
    style OtherCtrls fill:#B0E0E6,stroke:#333,stroke-width:1px
    style SimOrHW fill:#FFDAB9,stroke:#333,stroke-width:1px
    style Simulation_Setup fill:#F0E68C,stroke:#333,stroke-width:1.5px
    style LaunchSim fill:#FFF8DC,stroke:#333,stroke-width:1px
    style RVizGazebo fill:#F5F5DC,stroke:#333,stroke-width:1px
    style RobotModel fill:#F5F5DC,stroke:#333,stroke-width:1px
    style ROS2CtrlCfgs fill:#F5F5DC,stroke:#333,stroke-width:1px
    style SimCtrlManager fill:#F5F5DC,stroke:#333,stroke-width:1px
    style Main_Launch_File fill:#FFE4B5,stroke:#333,stroke-width:1.5px
    style StartLaunch fill:#FFDEAD,stroke:#333,stroke-width:1px
```