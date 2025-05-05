```mermaid
graph TD
    A[Start] --> B{Initialize ROS 2};
    B --> C[Create moveit_relay_node];
    C --> D[Create Arm JointCommand Publisher];
    C --> E[Create Gripper JointCommand Publisher];
    C --> F[Create Lift JointCommand Publisher];
    D --> G[Initialize joint_pos Dictionary];
    E --> G;
    F --> G;
    G --> H[Create Arm FollowJointTrajectory Action Server];
    H --> I[Arm Action execute_callback triggered];
    I --> J[Log Executing Goal];
    J --> K[Update joint_pos with Arm and Lift Target Positions];
    K --> L[Create Arm JointCommand Msg];
    L --> M[Publish Arm JointCommand];
    M --> N[Create Lift JointCommand Msg];
    N --> O[Publish Lift JointCommand];
    O --> P[Succeed Arm Goal];
    P --> Q[Return Success Result];
    Q --> R[Create Gripper FollowJointTrajectory Action Server];
    R --> S[Gripper Action execute_callback triggered];
    S --> T[Log Executing Goal];
    T --> U[Update joint_pos with Gripper Target Position];
    U --> V[Create Gripper JointCommand Msg];
    V --> W[Publish Gripper JointCommand];
    W --> X[Succeed Gripper Goal];
    X --> Y[Return Success Result];
    Y --> Z[rclpy.spin node];
    Z --> AA[Node Shutdown];
    AA --> AB[ROS 2 Shutdown];
    AB --> AC[End];

    I --> Z;
    S --> Z;
```