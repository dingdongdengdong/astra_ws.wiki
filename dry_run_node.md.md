# Dry Run Node (dry_run_node.py)

## Class Structure
```mermaid
classDiagram
    class DryRunNode {
        -Node node
        -trajectory_subscriber
        -joint_state_publisher
        -robot_state_publisher
        -simulation_timer
        -current_state
        +__init__()
        +simulate_trajectory()
        +publish_state()
        -interpolate_joints()
        -validate_trajectory()
    }

    class TrajectorySimulator {
        +simulate_motion()
        +compute_time_points()
        +interpolate_positions()
        +validate_limits()
    }

    class StatePublisher {
        +publish_joint_state()
        +publish_robot_state()
        +update_transforms()
    }

    class SafetyMonitor {
        +check_velocity_limits()
        +check_acceleration_limits()
        +check_joint_limits()
        +validate_motion()
    }

    DryRunNode --> TrajectorySimulator : uses
    DryRunNode --> StatePublisher : uses
    DryRunNode --> SafetyMonitor : uses
```

## Component Interaction
```mermaid
flowchart TD
    subgraph DryRunNode
        TS[Trajectory Simulator]
        SP[State Publisher]
        SM[Safety Monitor]
        TM[Timer]
    end

    subgraph External
        TR[Trajectory]
        VIZ[Visualization]
        MON[Monitoring]
    end

    subgraph Topics
        JS[Joint States]
        RS[Robot State]
        TF[Transforms]
    end

    TR -->|input| TS
    TS -->|validate| SM
    SM -->|safe| SP
    TM -->|trigger| TS
    SP -->|publish| JS & RS & TF
    JS & RS -->|update| VIZ
    SM -->|status| MON

    style DryRunNode fill:#bbf,stroke:#333,stroke-width:2px
    style External fill:#fbb,stroke:#333,stroke-width:2px
    style Topics fill:#fbf,stroke:#333,stroke-width:2px
```

## Simulation Flow
```mermaid
sequenceDiagram
    participant Client
    participant Simulator
    participant Monitor
    participant Publisher
    participant Visualizer

    Client->>Simulator: Send Trajectory
    Simulator->>Monitor: Validate Motion
    Monitor-->>Simulator: Safety Check
    
    loop Simulation Steps
        Simulator->>Simulator: Interpolate
        Simulator->>Monitor: Check Limits
        Monitor-->>Simulator: Validation
        Simulator->>Publisher: Update State
        Publisher->>Visualizer: Publish State
    end
    
    Publisher->>Client: Simulation Complete
```

## Interpolation Pipeline
```mermaid
graph TD
    A[Trajectory Points] --> B[Time Parameterization]
    B --> C[Joint Interpolation]
    C --> D[Velocity Computation]
    D --> E[Acceleration Check]
    E --> F[Limit Validation]
    F --> G[State Update]

    subgraph Parameters
        P1[Time Step]
        P2[Max Velocity]
        P3[Max Acceleration]
    end

    P1 --> B
    P2 --> D
    P3 --> E
```

## State Machine
```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Validating: Trajectory Received
    Validating --> Simulating: Validation Pass
    Validating --> Idle: Validation Fail
    Simulating --> Publishing: Step Complete
    Publishing --> Simulating: Next Step
    Publishing --> Idle: Simulation Complete
    Simulating --> Error: Limit Exceeded
    Error --> Idle: Reset
```

## Error Handling
```mermaid
flowchart TD
    A[Error Detected] --> B{Error Type}
    B -->|Joint Limits| C[Stop Simulation]
    B -->|Velocity Limits| D[Slow Down]
    B -->|Acceleration Limits| E[Smooth Motion]
    B -->|Timing Error| F[Adjust Steps]
    C & D & E & F --> G[Notify Client]
    G --> H[Reset State]
```

## Configuration

### Simulation Parameters
```mermaid
graph LR
    subgraph Time Config
        T1[Step Size]
        T2[Update Rate]
        T3[Max Duration]
    end

    subgraph Limits
        L1[Joint Limits]
        L2[Velocity Limits]
        L3[Acceleration Limits]
    end

    subgraph Validation
        V1[Safety Margin]
        V2[Tolerance]
        V3[Max Retries]
    end

    style Time Config fill:#bbf
    style Limits fill:#fbf
    style Validation fill:#fbb
```

## Topics

### Subscribed Topics
- `/joint_trajectory` (trajectory_msgs/JointTrajectory)
  - Input trajectory for simulation
- `/robot_description` (std_msgs/String)
  - Robot model for validation

### Published Topics
- `/joint_states` (sensor_msgs/JointState)
  - Simulated joint positions
- `/robot_state` (std_msgs/String)
  - Current simulation state
- `/tf` (tf2_msgs/TFMessage)
  - Transform updates

## Parameters
- `update_rate` (double, default: 50.0)
  - Simulation update frequency
- `safety_margin` (double, default: 0.1)
  - Buffer for joint limits
- `max_velocity_scaling` (double, default: 1.0)
  - Velocity limit scaling factor
- `max_acceleration_scaling` (double, default: 1.0)
  - Acceleration limit scaling factor

## Dependencies
- ROS2 Packages:
  - rclpy
  - trajectory_msgs
  - sensor_msgs
  - tf2_ros
  - urdf
- Python Libraries:
  - numpy
  - scipy

## Notes
- Simulates robot motion without hardware
- Real-time trajectory validation
- Joint limit enforcement
- Velocity and acceleration checks
- Smooth interpolation
- Visualization support
- Safety monitoring
- Performance profiling
- Configurable parameters
- Error recovery strategies 