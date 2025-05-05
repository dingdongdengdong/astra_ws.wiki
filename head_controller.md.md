# Head Controller (head_controller.py)

## Class Structure
```mermaid
classDiagram
    class HeadController {
        -current_pan: float
        -current_tilt: float
        -target_pan: float
        -target_tilt: float
        -pan_limits: tuple
        -tilt_limits: tuple
        -motor_controller
        +__init__()
        +set_position(pan, tilt)
        +get_position()
        +home()
        +stop()
        -update_state()
        -check_limits()
    }

    class MotorController {
        +set_position()
        +get_position()
        +get_velocity()
        +enable()
        +disable()
    }

    class SafetyMonitor {
        +check_limits()
        +check_velocity()
        +check_acceleration()
    }

    HeadController --> MotorController : controls
    HeadController --> SafetyMonitor : uses
```

## Component Interaction
```mermaid
flowchart TD
    subgraph HeadController
        PC[Position Controller]
        SM[Safety Monitor]
        FB[Feedback Handler]
    end

    subgraph Motors
        PM[Pan Motor]
        TM[Tilt Motor]
    end

    subgraph External
        CMD[Commands]
        ST[State]
    end

    CMD -->|position| PC
    PC -->|check| SM
    SM -->|validated| PM & TM
    PM & TM -->|feedback| FB
    FB -->|state| ST

    style HeadController fill:#bbf,stroke:#333,stroke-width:2px
    style Motors fill:#fbf,stroke:#333,stroke-width:2px
    style External fill:#fbb,stroke:#333,stroke-width:2px
```

## Control Flow
```mermaid
sequenceDiagram
    participant External
    participant Controller
    participant Safety
    participant Motors
    participant Feedback

    External->>Controller: set_position(pan, tilt)
    Controller->>Safety: check_limits()
    Safety-->>Controller: validated positions
    Controller->>Motors: apply positions
    
    loop State Update
        Motors->>Feedback: motor_states
        Feedback->>External: head_state
    end
```

## State Machine
```mermaid
stateDiagram-v2
    [*] --> Initializing
    Initializing --> Homing: Start
    Homing --> Ready: Home Complete
    Ready --> Moving: Position Command
    Moving --> Ready: Motion Complete
    Ready --> [*]: Shutdown
    
    state Moving {
        [*] --> ValidatingCommand
        ValidatingCommand --> ExecutingMotion
        ExecutingMotion --> UpdateState
        UpdateState --> [*]
    }
```

## Motion Profiles
```mermaid
graph LR
    subgraph Position Profile
        P1[Current Position]
        P2[Target Position]
        P3[Interpolated Path]
    end

    subgraph Velocity Profile
        V1[Acceleration]
        V2[Constant Velocity]
        V3[Deceleration]
    end

    subgraph Limits
        L1[Position Limits]
        L2[Velocity Limits]
        L3[Acceleration Limits]
    end

    P1 --> P3
    P2 --> P3
    V1 & V2 & V3 --> P3
    L1 & L2 & L3 -->|constrain| P3

    style Position Profile fill:#bbf
    style Velocity Profile fill:#fbf
    style Limits fill:#fbb
```

## Error Handling
```mermaid
flowchart TD
    A[Error Detected] --> B{Error Type}
    B -->|Position Limit| C[Clip to Limit]
    B -->|Velocity Limit| D[Slow Down]
    B -->|Motor Error| E[Emergency Stop]
    C & D --> F[Resume Motion]
    E --> G[Safe Position]
    G --> H[Require Reset]
```

## Configuration

### Motor Parameters
```mermaid
graph LR
    subgraph Pan Motor
        P1[Position Range]
        P2[Max Velocity]
        P3[Max Acceleration]
    end

    subgraph Tilt Motor
        T1[Position Range]
        T2[Max Velocity]
        T3[Max Acceleration]
    end

    subgraph Control
        C1[PID Gains]
        C2[Deadband]
        C3[Smoothing]
    end

    style Pan Motor fill:#bbf
    style Tilt Motor fill:#fbf
    style Control fill:#fbb
```

## Dependencies
- ROS2 Packages:
  - rclpy
  - sensor_msgs
  - std_msgs
- Python Libraries:
  - numpy
  - math
  - time

## Topics

### Published Topics
- `/head/state` (sensor_msgs/JointState)
  - pan_joint position
  - tilt_joint position
  - velocities
  - efforts

### Subscribed Topics
- `/head/command` (sensor_msgs/JointState)
  - Target pan position
  - Target tilt position

## Notes
- Implements smooth position control
- Enforces joint limits
- Provides homing sequence
- Real-time state feedback
- Safety monitoring
- Configurable motion profiles
- Emergency stop support
- Independent pan/tilt control 