# Arm Controller (arm_controller.py)

## Class Structure
```mermaid
classDiagram
    class ArmController {
        -joint_states: dict
        -joint_commands: dict
        -joint_limits: dict
        -kinematics_chain
        +__init__()
        +set_joint_position(positions)
        +set_cartesian_position(pose)
        +get_joint_state()
        +get_cartesian_state()
        -update_state()
        -check_limits()
        -compute_ik()
        -compute_fk()
    }

    class KinematicsChain {
        +forward_kinematics()
        +inverse_kinematics()
        +jacobian()
        +check_singularity()
    }

    class JointController {
        +set_position()
        +get_position()
        +get_velocity()
        +enable()
        +disable()
    }

    ArmController --> KinematicsChain : uses
    ArmController --> JointController : controls
```

## Component Interaction
```mermaid
flowchart TD
    subgraph ArmController
        JH[Joint Handler]
        CH[Cartesian Handler]
        IK[IK Solver]
        FK[FK Computer]
        LC[Limits Checker]
        SC[State Controller]
    end

    subgraph Hardware
        J1[Joint 1]
        J2[Joint 2]
        J3[Joint 3]
        J4[Joint 4]
        J5[Joint 5]
        J6[Joint 6]
    end

    subgraph External
        JP[Joint Position Commands]
        CP[Cartesian Position Commands]
        FB[Feedback]
    end

    JP -->|commands| JH
    CP -->|commands| CH
    CH -->|compute| IK
    IK -->|joint targets| JH
    JH -->|positions| LC
    LC -->|validated| SC
    SC -->|commands| J1 & J2 & J3 & J4 & J5 & J6
    J1 & J2 & J3 & J4 & J5 & J6 -->|state| FK
    FK -->|pose| FB

    style ArmController fill:#bbf,stroke:#333,stroke-width:2px
    style Hardware fill:#fbf,stroke:#333,stroke-width:2px
    style External fill:#fbb,stroke:#333,stroke-width:2px
```

## Control Flow
```mermaid
sequenceDiagram
    participant External
    participant Controller
    participant IK
    participant Limits
    participant Joints
    participant FK

    alt Joint Control
        External->>Controller: set_joint_position()
        Controller->>Limits: check_limits()
        Limits-->>Controller: validated positions
        Controller->>Joints: apply positions
    else Cartesian Control
        External->>Controller: set_cartesian_position()
        Controller->>IK: compute_ik()
        IK-->>Controller: joint positions
        Controller->>Limits: check_limits()
        Limits-->>Controller: validated positions
        Controller->>Joints: apply positions
    end

    loop State Update
        Joints->>Controller: joint_states
        Controller->>FK: compute_fk()
        FK-->>External: cartesian_state
    end
```

## Kinematics Chain
```mermaid
graph TD
    subgraph Forward Kinematics
        J1[Joint 1] -->|T1| J2[Joint 2]
        J2 -->|T2| J3[Joint 3]
        J3 -->|T3| J4[Joint 4]
        J4 -->|T4| J5[Joint 5]
        J5 -->|T5| J6[Joint 6]
        J6 -->|T6| EE[End Effector]
    end

    subgraph DH Parameters
        DH[DH Table]
    end

    DH -->|parameters| J1 & J2 & J3 & J4 & J5 & J6

    style Forward Kinematics fill:#bbf
    style DH Parameters fill:#fbf
```

## State Machine
```mermaid
stateDiagram-v2
    [*] --> Initializing
    Initializing --> Calibrating: Power On
    Calibrating --> Ready: Calibration Complete
    Ready --> JointMotion: Joint Command
    Ready --> CartesianMotion: Cartesian Command
    JointMotion --> Ready: Motion Complete
    CartesianMotion --> Ready: Motion Complete
    Ready --> [*]: Shutdown
    
    state CartesianMotion {
        [*] --> ComputingIK
        ComputingIK --> ValidatingLimits
        ValidatingLimits --> ExecutingMotion
        ExecutingMotion --> [*]
    }
```

## Error Handling
```mermaid
flowchart TD
    A[Error Detected] --> B{Error Type}
    B -->|Joint Limits| C[Clip to Limits]
    B -->|Singularity| D[Avoid Singularity]
    B -->|IK Failed| E[Use Previous Solution]
    B -->|Hardware| F[Emergency Stop]
    C & D & E --> G[Resume Motion]
    F --> H[Safe State]
    H --> I[Require Reset]
```

## Configuration

### Joint Configuration
```mermaid
graph LR
    subgraph Joint Parameters
        L[Limits]
        V[Velocities]
        A[Accelerations]
    end

    subgraph Control Parameters
        P[Position PID]
        D[Damping]
        S[Stiffness]
    end

    subgraph Safety
        M[Max Force]
        T[Timeout]
    end

    style Joint Parameters fill:#bbf
    style Control Parameters fill:#fbf
    style Safety fill:#fbb
```

## Dependencies
- ROS2 Packages:
  - rclpy
  - sensor_msgs
  - geometry_msgs
  - trajectory_msgs
- Python Libraries:
  - numpy
  - transforms3d
  - modern_robotics

## Notes
- Implements both joint and Cartesian space control
- Full forward and inverse kinematics
- Joint limit enforcement
- Singularity handling
- Real-time state feedback
- Smooth trajectory generation
- Emergency stop functionality
- Configurable control parameters 