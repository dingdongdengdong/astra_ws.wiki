# Base Controller (base_controller.py)
## flow diagram
```mermaid
graph TD
    A[Start] --> B{Initialize ROS 2};
    B --> C[Create base_node];
    C --> D[Get Logger];
    D --> E[Declare Parameter device];
    E --> F[Get Parameter Value];
    F --> G[Instantiate BaseController];
    G --> H[Initialize Pose Variables];
    H --> I[Create Odometry Publisher];
    H --> J[Create TF Broadcaster];
    J --> K[Assign State Callback to BaseController];
    K --> L[Create cmd_vel Subscriber];
    L --> M[Create Debug Publishers];
    M --> N[Assign Debug Callback to BaseController];
    N --> O[rclpy.spin node];

    O --> P[State Callback Triggered by BaseController];
    P --> Q[Calculate Position Increments];
    Q --> R[Update Pose variables];
    R --> S[Convert Yaw to Quaternion];
    S --> T[Create and Populate Odometry Msg];
    T --> U[Publish Odometry Msg];
    U --> V[Create and Populate TF Transform Msg];
    V --> W[Broadcast TF Transform];
    W --> O;

    O --> X[cmd_vel Callback Triggered];
    X --> Y[Get Linear and Angular Velocity];
    Y --> Z[Call base_controller.set_vel];
    Z --> O;

    O --> AA[Debug Callback Triggered by BaseController];
    AA --> AB{Debug Topic Name Valid?};
    AB -- Yes --> AC[Create Float32 Msg];
    AC --> AD[Set Msg Data];
    AD --> AE[Publish Debug Msg];
    AE --> O;
    AB -- No --> O;


    O --> AF[Keyboard Interrupt];
    AF --> AG[Call base_controller.stop];
    AG --> AH[Raise KeyboardInterrupt];

    O --> AI[Node Shutdown];
    AI --> AJ[ROS 2 Shutdown];
    AJ --> AK[End];
```


## Class Structure
```mermaid
classDiagram
    class BaseController {
        -device_name: str
        -curpos: dict
        -setpos: dict
        -last_left_vel: float
        -last_right_vel: float
        +LEFT_NODE_ID: int
        +RIGHT_NODE_ID: int
        +WHEEL_BASE: float
        +WHEEL_D: float
        +__init__(name: str)
        +set_vel(linear_vel: float, angular_vel: float)
        +stop()
        -feedback_cb(msg, caller)
        -odrive_can_thread(node_id: int)
    }

    class ODriveCAN {
        +start()
        +clear_errors()
        +set_controller_mode()
        +set_input_pos()
        +get_encoder()
        +get_velocity()
    }

    BaseController --> ODriveCAN : uses
```

## Component Interaction
```mermaid
flowchart TD
    subgraph BaseController
        VH[Velocity Handler]
        KM[Kinematics Module]
        PH[Position Handler]
        FB[Feedback Handler]
    end

    subgraph ODrive
        LC[Left Controller]
        RC[Right Controller]
        LE[Left Encoder]
        RE[Right Encoder]
    end

    subgraph External
        VC[Velocity Commands]
        SF[State Feedback]
    end

    VC -->|cmd_vel| VH
    VH -->|compute| KM
    KM -->|wheel velocities| PH
    PH -->|position commands| LC & RC
    LE & RE -->|encoder data| FB
    FB -->|state| SF

    style BaseController fill:#bbf,stroke:#333,stroke-width:2px
    style ODrive fill:#fbf,stroke:#333,stroke-width:2px
    style External fill:#fbb,stroke:#333,stroke-width:2px
```

## Control Flow
```mermaid
sequenceDiagram
    participant App
    participant Controller
    participant Kinematics
    participant ODriveLeft
    participant ODriveRight

    App->>Controller: set_vel(linear, angular)
    Controller->>Kinematics: compute_wheel_velocities()
    Kinematics-->>Controller: left_vel, right_vel
    Controller->>ODriveLeft: set_input_pos()
    Controller->>ODriveRight: set_input_pos()
    
    loop Feedback
        ODriveLeft-->>Controller: encoder_feedback
        ODriveRight-->>Controller: encoder_feedback
        Controller->>App: state_callback
    end
```

## State Machine
```mermaid
stateDiagram-v2
    [*] --> Initializing
    Initializing --> ClearingErrors: Start
    ClearingErrors --> ConfiguringControllers: Errors Cleared
    ConfiguringControllers --> Ready: Configuration Complete
    Ready --> Moving: Velocity Command
    Moving --> Ready: Stop Command
    Ready --> [*]: Shutdown
    Moving --> ErrorState: Error Detected
    ErrorState --> ClearingErrors: Recovery
```

## Differential Drive Kinematics
```mermaid
graph LR
    subgraph Inputs
        LV[Linear Velocity]
        AV[Angular Velocity]
    end

    subgraph Parameters
        WB[Wheel Base]
        WD[Wheel Diameter]
    end

    subgraph Computation
        K[Kinematics]
    end

    subgraph Outputs
        LW[Left Wheel Velocity]
        RW[Right Wheel Velocity]
    end

    LV --> K
    AV --> K
    WB --> K
    WD --> K
    K --> LW
    K --> RW

    style Inputs fill:#bbf
    style Parameters fill:#fbf
    style Computation fill:#bfb
    style Outputs fill:#fbb
```

## Error Handling
```mermaid
flowchart TD
    A[Error Detected] --> B{Error Type}
    B -->|Communication| C[Reset CAN]
    B -->|Controller| D[Clear ODrive Error]
    B -->|Position| E[Reset Position]
    C & D & E --> F{Recovery Success?}
    F -->|Yes| G[Resume Operation]
    F -->|No| H[Emergency Stop]
```

## Thread Management
```mermaid
graph TD
    subgraph Main Thread
        A[Command Processing]
        B[State Management]
    end

    subgraph CAN Threads
        C[Left ODrive Thread]
        D[Right ODrive Thread]
    end

    subgraph Callback Thread
        E[Feedback Processing]
    end

    A -->|commands| C & D
    C & D -->|feedback| E
    E -->|updates| B

    style Main Thread fill:#bbf
    style CAN Threads fill:#fbf
    style Callback Thread fill:#bfb
```

## Configuration Parameters
- LEFT_NODE_ID: CAN ID for left motor
- RIGHT_NODE_ID: CAN ID for right motor
- WHEEL_BASE: Distance between wheels (m)
- WHEEL_D: Wheel diameter (m)
- Position gain: 20.0
- Velocity gains: [0.1, 0.0]
- Velocity limit: 20 turns/s
- Acceleration limit: 1 turn/s²

## Dependencies
- odrive_can: ODrive CAN interface
- threading: Thread management
- math: Mathematical computations
- time: Timing functions
- logging: Error and debug logging

## Notes
- Uses position control with trajectory for smooth motion
- Implements velocity commands through position integration
- Thread-safe velocity commands and state updates
- Automatic error recovery
- Real-time feedback processing
- Independent control threads per motor
- Position difference limiting for safety 