# MoveIt Relay Node (moveit_relay_node.py)

## Class Structure
```mermaid
classDiagram
    class MoveItRelayNode {
        -Node node
        -move_group_interface
        -planning_scene_interface
        -joint_state_subscriber
        -trajectory_publisher
        -planning_service
        +__init__()
        +plan_motion()
        +execute_trajectory()
        -update_planning_scene()
        -handle_planning_request()
    }

    class PlanningInterface {
        +compute_cartesian_path()
        +compute_joint_path()
        +validate_plan()
        +optimize_trajectory()
    }

    class CollisionChecker {
        +check_self_collision()
        +check_environment_collision()
        +get_allowed_collision_matrix()
    }

    class TrajectoryProcessor {
        +process_trajectory()
        +time_parameterize()
        +validate_constraints()
    }

    MoveItRelayNode --> PlanningInterface : uses
    MoveItRelayNode --> CollisionChecker : uses
    MoveItRelayNode --> TrajectoryProcessor : uses
```

## Component Interaction
```mermaid
flowchart TD
    subgraph MoveItRelayNode
        MGI[MoveGroup Interface]
        PSI[Planning Scene]
        TP[Trajectory Processor]
        CC[Collision Checker]
    end

    subgraph External
        MI[MoveIt]
        RC[Robot Controller]
        WS[World State]
    end

    subgraph Services
        PS[Planning Service]
        ES[Execution Service]
        SS[Scene Service]
    end

    PS -->|request| MGI
    MGI -->|plan| MI
    MI -->|trajectory| TP
    WS -->|update| PSI
    PSI -->|check| CC
    TP -->|execute| RC
    CC -->|validate| TP

    style MoveItRelayNode fill:#bbf,stroke:#333,stroke-width:2px
    style External fill:#fbb,stroke:#333,stroke-width:2px
    style Services fill:#fbf,stroke:#333,stroke-width:2px
```

## Planning Pipeline
```mermaid
sequenceDiagram
    participant Client
    participant Service
    participant Planner
    participant Checker
    participant Executor

    Client->>Service: Planning Request
    Service->>Planner: Generate Plan
    Planner->>Checker: Validate Plan
    Checker-->>Planner: Validation Result
    Planner->>Service: Return Plan
    Service->>Executor: Execute Trajectory
    Executor-->>Client: Execution Result

    loop Scene Update
        Client->>Service: Scene Update
        Service->>Checker: Update Collision Scene
    end
```

## State Machine
```mermaid
stateDiagram-v2
    [*] --> Initializing
    Initializing --> Ready: MoveIt Connected
    Ready --> Planning: Plan Request
    Planning --> Validating: Plan Generated
    Validating --> Executing: Plan Valid
    Validating --> Ready: Plan Invalid
    Executing --> Ready: Motion Complete
    Ready --> [*]: Shutdown

    state Planning {
        [*] --> ComputingPath
        ComputingPath --> OptimizingTrajectory
        OptimizingTrajectory --> ValidatingConstraints
        ValidatingConstraints --> [*]
    }
```

## Scene Management
```mermaid
graph TD
    subgraph World Scene
        RS[Robot State]
        CO[Collision Objects]
        AC[Allowed Collisions]
    end

    subgraph Updates
        JS[Joint States]
        TO[Transform Updates]
        OD[Object Detection]
    end

    subgraph Planning
        PS[Planning Scene]
        CM[Collision Matrix]
        CS[Constraint Set]
    end

    JS & TO --> RS
    OD --> CO
    RS & CO --> PS
    AC --> CM
    CM & PS --> CS

    style World Scene fill:#bbf
    style Updates fill:#fbf
    style Planning fill:#fbb
```

## Error Handling
```mermaid
flowchart TD
    A[Error Detected] --> B{Error Type}
    B -->|Planning Failed| C[Try Alternative]
    B -->|Collision| D[Update Scene]
    B -->|Execution| E[Stop Motion]
    B -->|Scene| F[Reset Scene]
    C --> G[Retry Planning]
    D --> G
    E --> H[Recovery Mode]
    F --> I[Reinitialize]
```

## Configuration

### Planning Parameters
```mermaid
graph LR
    subgraph Planner Config
        P1[Planning Time]
        P2[Attempts]
        P3[Jump Threshold]
    end

    subgraph Constraints
        C1[Joint Limits]
        C2[Position Constraints]
        C3[Orientation Constraints]
    end

    subgraph Optimization
        O1[Path Length]
        O2[Execution Time]
        O3[Clearance]
    end

    style Planner Config fill:#bbf
    style Constraints fill:#fbf
    style Optimization fill:#fbb
```

## Services

### Planning Service
- Name: `/plan_motion`
- Type: Custom service
  - Request:
    - goal_pose: geometry_msgs/PoseStamped
    - start_state: sensor_msgs/JointState
    - planning_options: PlanningOptions
  - Response:
    - success: bool
    - trajectory: moveit_msgs/RobotTrajectory
    - planning_time: float64

### Scene Service
- Name: `/update_scene`
- Type: Custom service
  - Request:
    - operation: uint8
    - object: moveit_msgs/CollisionObject
  - Response:
    - success: bool

## Dependencies
- ROS2 Packages:
  - rclpy
  - moveit_msgs
  - moveit_ros_planning
  - tf2_ros
  - geometry_msgs
- Python Libraries:
  - numpy
  - transforms3d

## Notes
- Integrates with MoveIt motion planning
- Handles complex trajectory planning
- Collision-aware motion planning
- Real-time scene updates
- Multiple planning algorithms
- Constraint-aware planning
- Trajectory optimization
- Scene object management
- Recovery behaviors
- Performance monitoring 