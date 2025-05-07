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

### 1주차 프로젝트 개요 및 구현 흐름 (재작성)

**목표:** 카메라 비전 처리(`non_ros_src/astra_teleop` 로직)를 통해 얻은 로봇 팔 움직임 데이터를 `teleop_node`로 전달하고, 이 데이터를 기반으로 MoveIt 시뮬레이션 환경의 Astra 로봇 팔을 움직이는 기본 시스템을 구축합니다. 동시에 페달 입력을 받아 하부 움직임 및 그리퍼 제어를 위한 파이프라인을 연결합니다.

**핵심 기술:** ROS2 노드 통신 (Topics), MoveIt 시뮬레이션 환경 구성, Python 기반 ROS2 노드 수정 및 개발, Launch 파일 활용, 비전 처리 연동

**구현 흐름도 (재작성):**

```mermaid
graph LR
    A[Camera Input] --> B[Vision Processing\nnon_ros_src/astra_teleop logic]
    I[Pedal Input] --> J[Pedal Input Node]

    subgraph astra_controller
        C[teleop_node]
        D[moveit_relay_node]
        K[Base/Lift/Gripper Nodes]
    end

    B -->|Processed Arm Movement Data| C
    J -->|Pedal Data| C
    C -->|Arm Commands\nsensor_msgs/msg/JointState| D
    C -->|Base/Gripper Commands| K
    D -->|/joint_trajectory_controller/joint_trajectory| E[MoveIt / ros2_control\nSimulated Arm]
    K -->|Commands| F[ros2_control\nSimulated Base/Gripper]
    E -->|/joint_states Arm| G[Robot State Publisher\nJoint State Publisher]
    F -->|/joint_states Base/Gripper| G
    G --> H[RViz\nVisualization]
    E -->|/joint_states Feedback| C
    F -->|/joint_states Feedback| C
```

**기술 설명 (재작성):**

* **Camera Input:** 로봇에 장착된 카메라로부터 입력 영상을 획득합니다.
* **Vision Processing (non_ros_src/astra_teleop logic):** 획득한 카메라 영상을 분석하여 손의 위치, 제스처 등을 인식하고, 이를 로봇 팔 제어를 위한 **로봇 팔 움직임 데이터** (예: 목표 조인트 각도, 목표 엔드이펙터 자세 등)로 변환하는 비전 처리 로직입니다. 이 로직은 `non_ros_src/astra_teleop` 폴더의 코드에 포함되어 있습니다. 이 **처리된 움직임 데이터**가 `teleop_node`의 주 입력이 됩니다.
* **Pedal Input Node:** 물리적인 페달 장치로부터 입력을 읽어오는 노드입니다. 이 입력은 로봇의 하부 움직임이나 그리퍼 제어에 사용되며, `teleop_node`로 전달됩니다. (시스템 구성에 따라 `teleop_node` 내부에 통합될 수도 있습니다.)
* **teleop_node (src/astra_controller):** `rclpy.node.Node("teleop_node")`로 정의되는 이 노드는 텔레오퍼레이션 시스템의 핵심 노드입니다. **카메라 비전 처리 결과에서 얻은 로봇 팔 움직임 데이터**와 **페달 입력**을 수신합니다. 수신된 로봇 팔 움직임 데이터를 `moveit_relay_node`가 기대하는 `sensor_msgs/msg/JointState` 타입의 ROS2 명령 메시지로 변환하여 `/leader_arm/commands` 토픽에 발행합니다. 페달 입력은 하부 움직임 및 그리퍼 제어를 위한 명령으로 변환하여 해당 노드(예: `base_node`, `lift_node`, 그리퍼 노드)가 기대하는 메시지 타입으로 발행합니다.
* **moveit_relay_node (src/astra_controller):** `/leader_arm/commands` 토픽을 구독하여 텔레오퍼레이션 로봇 팔 명령(`sensor_msgs/msg/JointState`)을 수신합니다. 이 노드는 수신된 `JointState` 메시지를 MoveIt 시뮬레이션 환경의 로봇 컨트롤러 인터페이스(`/joint_trajectory_controller/joint_trajectory`)로 전달하여 시뮬레이션 로봇 팔이 움직이도록 합니다.
* **Base/Lift/Gripper Nodes (src/astra_controller):** 페달 입력으로부터 변환된 명령을 수신하여 로봇의 하부 움직임 및 그리퍼를 제어하는 노드들입니다. 이 노드들은 시뮬레이션 환경의 `ros2_control` 인터페이스와 상호작용합니다.
* **MoveIt / ros2_control (Simulated Robot):** MoveIt은 로봇 팔의 모델, 조인트 상태 등을 관리하고 `ros2_control`의 `FakeSystem` 인터페이스를 통해 로봇의 움직임을 시뮬레이션합니다. `ros2_control` 컨트롤러는 명령 토픽에서 명령을 받아 시뮬레이션 로봇의 조인트 상태를 업데이트하고, `/joint_states` 토픽으로 현재 상태를 발행합니다.
* **Robot State Publisher & Joint State Publisher:** `/joint_states` 토픽을 구독하고 로봇 모델 정의(URDF/XACRO)를 사용하여 로봇의 3D 자세(tf 변환)를 계산하고 발행합니다.
* **RViz (Visualization):** `/joint_states` 및 tf 데이터를 구독하여 로봇 모델의 현재 자세를 3D 환경에 시각화합니다.

### 1주차 과제 상세 해결 가이드 (재작성)

**과제 1.1: MoveIt 시뮬레이션 환경 실행 및 검증**

목표: 제공된 `astra_moveit_config` 패키지를 사용하여 MoveIt 시뮬레이션 환경 (로봇 팔, 하부, 그리퍼 포함)을 성공적으로 실행하고 RViz에서 Astra 로봇 모델을 확인합니다.

* **기술 설명:** `astra_moveit_config` 패키지에는 Astra 로봇의 전체 URDF/XACRO 모델, SRDF, MoveIt 설정 파일, 그리고 시뮬레이션 및 RViz 실행을 위한 Launch 파일들이 포함됩니다. `demo.launch.py` 파일은 이 모든 컴포넌트 (로봇 상태 발행, 조인트 상태 발행, MoveIt 노드들, RViz)를 시작합니다. 하부와 그리퍼가 URDF에 포함되어 있고 MoveIt/ros2_control 설정에 반영되어 있다면, RViz에서 전체 로봇 모델을 확인할 수 있습니다.
* **실행 단계:** (이전 가이드와 동일)
    1.  터미널을 열고 ROS2 작업 공간의 src 폴더로 이동합니다.
    2.  `astra_moveit_config` 패키지가 있는지 확인합니다.
    3.  작업 공간 루트 폴더(예: `colcon_ws`)로 이동합니다.
    4.  `colcon build --packages-select astra_moveit_config` 빌드합니다.
    5.  `source install/setup.bash` 환경 설정을 적용합니다.
    6.  `ros2 launch astra_moveit_config demo.launch.py` 명령어로 MoveIt 시뮬레이션 환경을 시작합니다.
    7.  RViz 창이 나타나면 **전체 Astra 로봇 모델**이 표시되는지 확인합니다.
    8.  RViz 좌측 Displays 패널에서 RobotModel 항목 상태를 확인합니다.
    9.  MoveIt MotionPlanning 플러그인을 사용하여 로봇 팔 및 가능한 경우 하부/그리퍼의 계획 및 실행이 정상적인지 확인합니다. 이 과정이 성공하면 시뮬레이션 환경이 준비된 것입니다.
* **핵심 파일/개념:** `astra_moveit_config/launch/demo.launch.py`, URDF/SRDF, `robot_state_publisher`, `joint_state_publisher`, `move_group` node, RViz.
* **예상 결과:** RViz에 Astra 로봇 모델 전체가 정상적으로 표시되고, MoveIt Planning 기능을 통해 로봇의 각 부분을 움직일 수 있습니다.
* **문제 해결 팁:** 터미널 로그 확인, `rqt_graph` 사용, `ros2 topic list`, `ros2 node list` 활용.

**과제 1.2: 비전 처리, 텔레오퍼레이션, MoveIt Relay 노드 분석**

목표: `non_ros_src/astra_teleop`의 비전 처리 로직, `src/astra_controller/teleop_node.py`, `src/astra_controller/moveit_relay_node.py`, 그리고 하부/그리퍼 관련 노드 코드를 분석하여 각각의 역할과 노드 간 통신 인터페이스, **특히 비전 처리 결과가 `teleop_node`로 전달되는 방식**을 파악합니다.

* **기술 설명:** 이 과제에서는 시스템의 핵심 데이터 흐름, 특히 비전 처리 결과인 **로봇 팔 움직임 데이터**가 `teleop_node`로 들어와 ROS2 명령으로 변환되는 과정을 이해하는 것이 중요합니다. `moveit_relay_node` 및 하부/그리퍼 제어 노드들이 어떤 메시지를 기대하는지도 파악해야 합니다.
* **실행 단계:**
    1.  `non_ros_src/astra_teleop/` 폴더 내의 Python 파일들 (예: `cam.py`, `process.py` 등)을 텍스트 편집기나 IDE로 엽니다. 카메라 영상 획득 및 처리 로직을 분석하고, 로봇 팔 제어를 위한 **어떤 종류의 로봇 팔 움직임 데이터**가 생성되는지, 그리고 이 데이터가 **어떤 방식으로 외부(특히 `teleop_node`)로 전달되는지** 파악합니다 (예: 파일, 네트워크, 직접 함수 호출 등).
    2.  `src/astra_controller/teleop_node.py` 파일을 엽니다.
        * `rclpy.create_node()` 부분을 찾아 노드 이름을 확인합니다 ("teleop_node").
        * 이 노드가 **비전 처리 결과인 로봇 팔 움직임 데이터**와 페달 입력을 어떻게 수신하는지 로직을 분석합니다. 이는 1단계에서 파악한 비전 처리 결과 전달 방식과 연관됩니다.
        * `self.create_publisher()` 부분을 찾아 로봇 팔 제어 명령이 어떤 토픽과 메시지 타입으로 발행되는지 확인합니다. (`/leader_arm/commands` 토픽과 `sensor_msgs/msg/JointState` 메시지 발행을 목표로 수정해야 합니다.)
        * 하부 움직임 및 그리퍼 제어 명령이 어떤 토픽과 메시지 타입으로 발행되는지 파악합니다.
        * 수신된 비전 데이터(움직임 데이터) 및 페달 입력이 어떻게 로봇 명령으로 변환되는지 현재 로직을 분석합니다.
    3.  `src/astra_controller/moveit_relay_node.py` 파일을 엽니다.
        * 노드 이름과 `self.create_subscription()` 부분을 찾아 이 노드가 `/leader_arm/commands` 토픽과 `sensor_msgs/msg/JointState` 메시지를 구독하도록 설계되어 있는지 확인합니다.
        * 수신된 `JointState` 메시지가 MoveIt의 `/joint_trajectory_controller/joint_trajectory` 토픽으로 어떻게 전달되는지 분석합니다. `JointState`의 어떤 필드(`position`, `velocity`, `effort`)를 사용하는지 확인합니다.
    4.  `src/astra_controller/base_node.py` 및 `src/astra_controller/lift_node.py` 파일들을 엽니다.
        * 각 노드의 역할(하부 구동, 리프트/그리퍼 제어)을 파악합니다.
        * 각 노드가 어떤 토픽을 구독하고 어떤 메시지 타입(예: `geometry_msgs/msg/Twist` for base, `std_msgs/msg/Float64` for lift/gripper)을 기대하는지 확인합니다.
* **핵심 파일/개념:** `non_ros_src/astra_teleop/` (비전 처리), `src/astra_controller/teleop_node.py` (핵심 텔레오퍼레이션 노드), `src/astra_controller/moveit_relay_node.py` (MoveIt 중계), `src/astra_controller/base_node.py`, `lift_node.py`, `sensor_msgs/msg/JointState`, `geometry_msgs/msg/Twist`, Topics.
* **예상 결과:** 비전 처리 결과로 **어떤 형태의 로봇 팔 움직임 데이터**가 생성되고 `teleop_node`로 전달되는지, `teleop_node`가 이 데이터를 어떻게 받고 로봇 팔 및 하부/그리퍼 제어 명령 메시지(`JointState` 등)로 변환하여 발행하는지에 대한 기본적인 이해를 얻습니다.
* **문제 해결 팁:** 비전 처리 코드와 `teleop_node` 간의 데이터 전달 방식(파일, 네트워크, 메시지 큐 등)을 명확히 파악하는 것이 중요합니다. 코드를 따라가거나 주석을 활용하여 데이터 흐름을 추적합니다.

**과제 1.3: 비전 데이터 기반 로봇 팔 명령 발행 노드 구현 및 페달 제어 연결**

목표: `src/astra_controller/teleop_node.py`를 수정하여 **카메라 비전 처리에서 얻은 로봇 팔 움직임 데이터**를 수신하고, 이를 `sensor_msgs/msg/JointState` 메시지 타입으로 변환하여 `/leader_arm/commands` 토픽에 발행하도록 구현합니다. 또한 페달 입력을 수신하여 하부 및 그리퍼 제어 노드가 기대하는 메시지를 발행하도록 연결합니다. 초기에는 비전 데이터로부터 로봇 팔의 특정 조인트 하나만 제어하는 기능을 구현합니다.

* **기술 설명:** 이 과제의 핵심은 비전 처리 결과인 로봇 팔 움직임 데이터와 페달 입력을 `teleop_node`에서 받아, 이를 ROS2 표준 메시지로 변환하여 각 제어 노드가 구독하는 토픽에 발행하는 것입니다. 로봇 팔 제어를 위해 비전 데이터를 `JointState` 메시지의 `position` 또는 `velocity` 필드로 변환해야 합니다. 페달 입력은 하부(`Twist` 메시지) 및 그리퍼(해당 메시지 타입) 제어로 매핑됩니다.
* **실행 단계:**
    1.  `src/astra_controller/teleop_node.py` 파일을 엽니다.
    2.  필요한 메시지 타입을 임포트합니다: `from sensor_msgs.msg import JointState`, `from geometry_msgs.msg import Twist`, `from std_msgs.msg import Float64` 등.
    3.  **비전 처리 결과인 로봇 팔 움직임 데이터**와 페달 입력을 수신하기 위한 로직을 구현합니다 (과제 1.2 분석 결과 활용). 이 수신 방식에 따라 구독자(`self.create_subscription`)를 만들거나, 파일을 읽거나, 네트워크 연결을 구현하는 등의 코드가 필요합니다.
    4.  로봇 팔 제어 Publish 부분을 구현합니다.
        * `self.create_publisher()`를 사용하여 `/leader_arm/commands` 토픽으로 `sensor_msgs/msg/JointState` 메시지를 발행하도록 설정합니다. (예: `self.arm_publisher_ = self.create_publisher(JointState, '/leader_arm/commands', 10)`)
        * 수신된 **로봇 팔 움직임 데이터**(비전 처리 결과) 중 특정 정보(예: 손의 높이 변화)를 로봇 팔의 특정 조인트(예: `joint1`)의 목표 '위치' 또는 '속도'로 변환하는 로직을 구현합니다. 간단하게는 비전 데이터 값을 조인트 목표 값으로 직접 매핑합니다.
        * `sensor_msgs/msg/JointState` 메시지 객체를 생성하고, `header.stamp`, `name` (제어할 조인트 이름 리스트, 초기에는 하나), `position` 또는 `velocity` 필드에 변환된 목표 값을 채웁니다.
        * `self.arm_publisher_.publish(joint_state_msg)`로 메시지를 발행합니다.
    5.  하부 및 그리퍼 제어 Publish 부분을 구현합니다.
        * `self.create_publisher()`를 사용하여 하부 및 그리퍼 제어 노드가 기대하는 토픽과 메시지 타입으로 발행하도록 설정합니다. (예: `self.base_publisher_ = self.create_publisher(Twist, '/cmd_vel', 10)`, `self.gripper_publisher_ = self.create_publisher(Float64, '/gripper_command', 10)`)
        * 페달 입력을 하부의 선형 속도 및 각속도, 그리퍼 열림/닫힘 명령으로 변환하는 로직을 구현합니다.
        * 해당 메시지 객체를 생성하고 값을 채운 뒤 발행합니다.
    6.  노드의 실행 주기(`self.create_timer()`)를 설정하여 일정 주기로 비전 데이터 및 페달 입력을 확인하고 로봇 명령 메시지를 발행하도록 합니다.
    7.  코드를 저장하고 빌드합니다: `colcon build --packages-select astra_controller`.
* **핵심 파일/개념:** `src/astra_controller/teleop_node.py` (수정 대상), 비전 처리 결과 수신 로직, 페달 입력 수신 로직, `sensor_msgs/msg/JointState`, 하부/그리퍼 명령 메시지 타입, `/leader_arm/commands`, 하부/그ripper 명령 토픽, ROS2 Publisher, Subscriber, Timer.
* **예상 결과:** 수정된 `teleop_node`가 비전 처리 결과(로봇 팔 움직임 데이터) 및 페달 입력을 받아 `/leader_arm/commands` 토픽에 `JointState` 메시지를 발행하고, 하부 및 그리퍼 제어 토픽에도 해당 메시지를 발행합니다. `ros2 topic echo` 명령어로 발행되는 메시지 내용을 확인할 수 있습니다.
* **문제 해결 팁:** 비전 처리 결과의 형식이 `teleop_node`에서 기대하는 형식과 일치해야 합니다. 데이터 수신 및 변환 로직을 꼼꼼히 확인합니다. 토픽 이름 및 메시지 타입이 정확한지 다시 확인합니다. 초기에는 간단한 매핑으로 시작하여 기능 검증 후 복잡도를 높입니다.

**과제 1.4: 모든 구성 요소 통합 실행 및 기본 동작 확인**

목표: 카메라 드라이버, 비전 처리 모듈, 페달 입력 노드, 수정된 `teleop_node`, `moveit_relay_node`, 하부/그리퍼 제어 노드들, 그리고 MoveIt 시뮬레이션 환경을 하나의 Launch 파일을 통해 함께 실행하고, **카메라 비전 입력과 페달 조작에 따라** RViz 상의 로봇이 움직이는지 확인합니다.

* **技術説明 (Technical Explanation):** ROS2 Launch 시스템을 사용하여 필요한 모든 노드와 MoveIt 시뮬레이션 Launch 파일을 동시에 시작하고 관리합니다. 카메라 드라이버 노드(예: `usb_cam`), 비전 처리 관련 노드(별도인 경우), 페달 입력 노드(별도인 경우)도 Launch 파일에 포함시켜야 합니다. `teleop_node`는 비전 및 페달 입력을 받아 명령을 생성하고, `moveit_relay_node`는 팔 명령을 MoveIt으로 중계하며, 하부/그리퍼 제어 노드들은 페달 명령을 받아 시뮬레이션 로봇을 움직입니다.
* **実行手順 (Execution Steps):**
    1.  `astra_controller` 패키지의 `launch` 폴더에 새로운 Python Launch 파일을 생성합니다. (예: `teleop_vision_sim.launch.py`)
    2.  파일 상단에 필요한 모듈을 임포트합니다.
        ```python
        import os
        from ament_index_python.packages import get_package_share_directory
        from launch import LaunchDescription
        from launch_ros.actions import Node
        from launch.actions import IncludeLaunchDescription
        from launch.launch_description_sources import PythonLaunchDescriptionSource
        ```
    3.  `generate_launch_description()` 함수를 정의하고 `LaunchDescription()` 객체를 생성합니다.
    4.  카메라 드라이버 노드 정의를 추가합니다 (예: `usb_cam` 노드).
        ```python
        camera_node = Node(
            package='usb_cam', # Or your camera driver package
            executable='usb_cam_node', # Or your camera driver node executable
            name='camera_driver',
            output='screen',
            # Add parameters and remappings as needed for camera setup
        )
        ```
    5.  비전 처리 모듈이 별도의 ROS 노드인 경우, 해당 노드 정의를 추가합니다. (`teleop_node`에 통합되었다면 건너뜁니다.)
    6.  페달 입력 노드가 별도의 ROS 노드인 경우, 해당 노드 정의를 추가합니다. (`teleop_node`에 통합되었다면 건너뜁니다.)
    7.  수정된 `teleop_node.py`를 실행하는 정의를 추가합니다.
        ```python
        teleop_node = Node(
            package='astra_controller',
            executable='teleop_node', # The executable name defined in setup.py
            name='teleop_main',
            output='screen',
            # Add parameters if your teleop node uses them
        )
        ```
    8.  `moveit_relay_node.py`를 실행하는 정의를 추가합니다. `joint_names` 파라미터에 Astra 로봇 팔의 모든 조인트 이름을 정확하게 나열해야 합니다.
        ```python
        moveit_relay_node = Node(
            package='astra_controller',
            executable='moveit_relay_node',
            name='moveit_relay',
            output='screen',
            parameters=[{
                'command_topic_name': '/leader_arm/commands',
                'controller_topic_name': '/joint_trajectory_controller/joint_trajectory',
                'joint_names': ['joint1', 'joint2', 'joint3', 'joint4', 'joint5', 'joint6'], # Add all arm joint names
                # Add other parameters
            }],
        )
        ```
    9.  하부 및 그리퍼 제어 노드 정의를 추가합니다 (예: `base_node.py`, `lift_node.py`).
        ```python
        base_node = Node(
            package='astra_controller', executable='base_node', name='base_controller', output='screen', # Add parameters
        )
        lift_node = Node(
            package='astra_controller', executable='lift_node', name='lift_controller', output='screen', # Add parameters
        )
        # Add gripper node if applicable
        ```
    10. MoveIt 시뮬레이션 환경을 시작하는 `demo.launch.py` 파일을 `IncludeLaunchDescription`으로 포함시킵니다.
        ```python
        moveit_launch_file = os.path.join(
            get_package_share_directory('astra_moveit_config'),
            'launch',
            'demo.launch.py'
        )
        moveit_launch = IncludeLaunchDescription(
            PythonLaunchDescriptionSource(moveit_launch_file),
            launch_arguments={'use_sim_time': 'true'}.items() # Often needed for MoveIt sim
        )
        ```
    11. 생성한 노드 및 포함된 Launch 액션을 `LaunchDescription` 객체에 추가합니다.
        ```python
        ld = LaunchDescription([
            camera_node,
            # Add vision processing and pedal input nodes if separate
            teleop_node,
            moveit_relay_node,
            base_node,
            lift_node,
            # Add gripper node
            moveit_launch,
        ])
        return ld
        ```
    12. Launch 파일을 저장하고, `astra_controller` 패키지의 `setup.py` 파일에서 해당 Launch 파일이 설치되도록 `data_files`에 추가합니다.
    13. 작업 공간을 빌드합니다: `colcon build --packages-select astra_controller astra_moveit_config usb_cam # Add other relevant packages`.
    14. 환경 설정을 소스합니다: `source install/setup.bash`.
    15. 작성한 Launch 파일을 실행합니다: `ros2 launch astra_controller teleop_vision_sim.launch.py`.
    16. RViz가 뜨고 모든 노드가 실행되면 **카메라 비전 입력과 페달을 사용**하여 RViz 상의 로봇이 움직이는지 확인합니다.
* **핵심 파일/개념:** `astra_controller/launch/teleop_vision_sim.launch.py` (새 Launch 파일), `launch_ros.actions.Node`, `launch.actions.IncludeLaunchDescription`, 카메라 드라이버 노드, 비전 처리 노드(if separate), 페달 입력 노드(if separate), `teleop_node`, `moveit_relay_node`, 하부/그리퍼 제어 노드들, `astra_moveit_config/launch/demo.launch.py`.
* **예상 결과:** 단일 Launch 파일 실행으로 로봇 텔레오퍼레이션 시스템의 모든 구성 요소와 MoveIt 시뮬레이션 환경이 시작됩니다. 카메라 비전 입력(로봇 팔 움직임 데이터)과 페달 조작에 따라 RViz 상의 Astra 로봇이 반응하여 움직입니다.
* **問題解決チップ (Troubleshooting Tips):** Launch 파일 실행 로그 확인, `rqt_graph` 사용, `ros2 topic echo` 명령어로 각 노드의 입력/출력 메시지 확인, 카메라 입력이 정상적인지 별도 확인, 비전 처리 결과가 `teleop_node`로 제대로 전달되는지 확인.

이것으로 1주차 Robopilot 구현 프로젝트 과제 상세 설명을 마칩니다. 카메라 비전 처리 결과에서 얻은 로봇 팔 움직임 데이터와 페달 입력을 MoveIt 시뮬레이션의 로봇 움직임으로 연결하는 기본 파이프라인을 구축하는 것이 이번 주의 핵심 목표입니다.

이 과정에서 궁금한 점이나 어려운 부분은 언제든지 저에게 문의해주세요. 프로젝트 목표를 달성할 수 있도록 최선을 다해 지원하겠습니다. 1주차 과제 완수를 응원합니다!