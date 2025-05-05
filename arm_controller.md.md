# Arm Controller (arm_controller.py)
## flow diagram
```mermaid
graph TD
    A[Instantiate ArmController] --> B[__init__ Method];
    B --> C[Log Device Name];
    C --> D[Initialize Callbacks and State Variables];
    D --> E[Open Serial Port];
    E --> F[Create Thread Locks];
    F --> G[Create Quit Event];
    G --> H[Create Receive Thread];
    H --> I[Start Receive Thread];
    I --> J[Receive Thread Runs];
    J --> K[Continuously Read Serial Data];
    K --> L{Is Header Byte?};
    L -- No --> M{Is Newline/Carriage Return?};
    M -- Yes --> N{Databuf Looks Like Debug?};
    N -- Yes --> O[Parse Debug Data];
    O --> P{Debug Callback Registered?};
    P -- Yes --> Q[Call Debug Callback];
    Q --> R[Reset Databuf];
    P -- No --> R;
    N -- No --> R;
    M -- No --> S[Append Data to Databuf];
    S --> T[Echo Data to Stdout];
    T --> K;
    R --> K;
    L -- Yes --> U[Read Remaining Packet Bytes];
    U --> V{Packet Length Correct?};
    V -- No --> K;
    V -- Yes --> W{Checksum Valid?};
    W -- No --> X[Log Checksum Error];
    X --> K;
    W -- Yes --> Y{Packet Type?};
    Y --> |COMM_TYPE_PONG| Z{Pong Callback Registered?};
    Z -- Yes --> AA[Call Pong Callback];
    AA --> K;
    Z -- No --> K;
    Y --> |COMM_TYPE_FEEDBACK| AB[Unpack Raw Feedback];
    AB --> AC[Convert Raw to SI Units];
    AC --> AD[Record Current Time];
    AD --> AE[Acquire State Lock];
    AE --> AF{First Update?};
    AF -- Yes --> AG[Initialize Last State and Time];
    AG --> AH[Release State Lock];
    AH --> AI{State Callback Registered?};
    AI -- Yes --> AJ[Call State Callback with State];
    AJ --> K;
    AI -- No --> K;
    AF -- No --> AK[Calculate Velocity and Effort];
    AK --> AL[Update Last State and Time];
    AL --> AH;
    Y --> |COMM_TYPE_CONFIG_FEEDBACK| AM{Config Callback Registered?};
    AM -- Yes --> AN[Call Config Callback with Data];
    AN --> K;
    AM -- No --> K;
    I --> BA[set_torque 1];
    BA --> BB[set_pid];
    BB --> BC[Wait for First Feedback];
    BC --> BD[Controller Ready];

    BD --> BE[Call set_pos method];
    BE --> BF{Position within Limits?};
    BF -- No --> BG[Log Limit Error];
    BG --> BH{Error Callback Registered?};
    BH -- Yes --> BI[Call Error Callback];
    BI --> BD;
    BH -- No --> BD;
    BF -- Yes --> BJ[Convert SI to Raw Position];
    BJ --> BK[Construct Control Packet];
    BK --> BL[Call write method];

    BD --> BM[Call set_torque method];
    BM --> BN[Construct Torque Packet];
    BN --> BL;

    BL --> BO[Acquire Write Lock];
    BO --> BP[Write Data to Serial];
    BP --> BQ[Release Write Lock];
    BQ --> BD;

    BD --> BR[Call stop method];
    BR --> BS[Set Quit Event];
    BS --> BT[Receive Thread Exits Loop];
    BT --> BU[Disable Torque];
    BU --> BV[Flush Serial Output];
    BV --> BW[Close Serial Port];
    BW --> BX[Controller Stopped];

    BY[Object Garbage Collected] --> BZ[__del__ Method];
    BZ --> BR;

    J -- Quit Event Set --> BT;
```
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