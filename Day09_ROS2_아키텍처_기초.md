# Day 9 — ROS2 아키텍처 기초

> **2주차 1일차 (모듈 B 시작)** | 총 학습시간 **11시간** (이론 4.5h / 실습 5.5h / 복습·평가 1h)  
> **핵심 목표**: ROS2의 철학과 핵심 개념(Node/Topic/Message/Workspace)을 이해하고, 직접 패키지를 만들어 Publisher/Subscriber 노드를 실행할 수 있다.  
> **전제**: Python 기초, Linux 터미널 기초, Day 1~8 비전 파이프라인 경험

---

## 0. 오늘의 학습 목표

1. ROS/ROS2가 무엇이고 왜 산업/로봇 시스템에서 쓰이는지 설명할 수 있다.
2. Node, Topic, Message, Package, Workspace, DDS의 개념을 설명할 수 있다.
3. ROS2 Humble 작업공간(colcon workspace)을 만들고 빌드할 수 있다.
4. Python(rclpy) 기반 Publisher/Subscriber 노드를 작성·실행할 수 있다.
5. `ros2` CLI로 노드/토픽/메시지 상태를 확인하고 디버깅할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–09:40 (0.7h) | 복습/전환 | 모듈 A 요약, 모듈 B 목표 소개 |
| 09:40–11:20 (1.7h) | 기초 이론 | ROS2 개념, DDS, 노드/토픽/메시지, ROS1 vs ROS2 |
| 11:20–12:30 (1.2h) | 기초 실습 | ROS2 환경 설정, CLI 탐색 |
| 12:30–13:20 | 점심 | |
| 13:20–15:00 (1.7h) | 기초 실습 | 워크스페이스/패키지 생성, 첫 노드 실행 |
| 15:00–16:20 (1.3h) | 기초 실습 | Publisher/Subscriber 작성 |
| 16:20–16:30 | 휴식 | |
| 16:30–17:40 (1.2h) | 심화 이론+예제 | QoS 맛보기, 실행기(executor), 네임스페이스, launch 소개 |
| 17:40–20:00 (2.3h) | 종합 실습 | 카메라 프레임 수/상태 토픽 실습(모의) + 디버깅 |
| 20:00–21:00 (1.0h) | 평가/정리 | 기초·심화·실무 문제 풀이 및 해설 |

---

## 2. 기초 이론

### 2.1 ROS2란?

ROS(Robot Operating System)는 로봇 소프트웨어를 만들기 위한 **미들웨어/프레임워크/도구 모음**이다. 이름에 OS가 들어가지만, Linux/Windows 위에서 동작하는 운영체제 자체는 아니다.

ROS2가 제공하는 것:
- **통신**: 노드 간 메시지 전달(토픽/서비스/액션)
- **도구**: `ros2` CLI, RViz2, rqt, rosbag2
- **패키지 구조**: 코드/설정/런치/메시지 재사용
- **생태계**: 카메라 드라이버, 로봇 드라이버, Nav2, MoveIt 등

#### 왜 산업/로봇에서 쓰나?
비전, 로봇 제어, 센서, PLC 연동, 로깅을 하나의 거대한 프로그램으로 만들면 유지보수가 어렵다. ROS2는 이를 **작은 노드 단위**로 분리해 연결한다.

예:
```
[Camera Node] --/image_raw--> [Defect Detection Node] --/defect_result--> [Robot Control Node]
```

### 2.2 ROS1 vs ROS2 (핵심만)

| 항목 | ROS1 | ROS2 |
|---|---|---|
| 중앙 마스터 | `roscore` 필요 | 없음(분산 발견) |
| 통신 | TCPROS/UDPROS | **DDS** 기반 |
| 실시간/산업 | 제한적 | QoS/실시간 고려 강화 |
| 플랫폼 | 주로 Linux | Linux/Windows/macOS |
| 보안 | 기본 약함 | DDS-Security 가능 |
| 지원 상태 | Noetic EOL 이후 ROS2 중심 | Humble 등 활발 |

본 과정은 **ROS2 Humble** 기준.

### 2.3 핵심 개념

#### 2.3.1 Node
노드는 하나의 실행 단위(프로세스 수준의 역할)다. 하나의 책임을 갖게 만든다.
- 예: 카메라 노드, 객체검출 노드, 로봇제어 노드

좋은 설계:
- 한 노드는 한 역할
- 입출력(토픽/서비스)을 명확히
- 파라미터로 설정 변경 가능

#### 2.3.2 Topic
토픽은 노드들이 메시지를 주고받는 **이름 있는 채널**이다.
- Publisher: 발행
- Subscriber: 구독
- 비동기, 다대다 가능

예: `/camera/image_raw`, `/vision/defect`

#### 2.3.3 Message
메시지는 토픽으로 전달되는 데이터 구조.
- 예: `std_msgs/msg/String`, `sensor_msgs/msg/Image`
- 필드 타입이 정해져 있음

#### 2.3.4 Service
요청-응답 방식(동기적 성격). "지금 이거 해줘"에 적합.
- 예: 카메라 캡처 요청, 검사 시작/정지

#### 2.3.5 Action
오래 걸리는 작업에 사용. 목표 전송 + 중간 피드백 + 최종 결과.
- 예: 로봇 이동, 긴 검사 작업

> Day 9은 Node/Topic 중심. Service/Action은 Day 10.

### 2.4 DDS란?

DDS(Data Distribution Service)는 분산 시스템의 데이터 통신 표준이다. ROS2는 DDS를 통해 노드들이 서로를 발견(discovery)하고 메시지를 주고받는다.

장점:
- 중앙 마스터 없음
- QoS(Quality of Service) 설정 가능
- 다수 노드 분산 환경에 유리

실무에서 알아둘 점:
- 같은 네트워크/도메인에서 노드 발견
- DDS 구현체(Fast DDS, Cyclone DDS 등)에 따라 동작/성능 차이 가능
- 방화벽/네트워크 설정이 통신 문제의 흔한 원인

### 2.5 Workspace와 Package

#### Workspace(워크스페이스)
ROS2 개발 작업 공간.
```
ros2_ws/
  src/      # 소스 코드
  build/    # 빌드 산출물
  install/  # 설치 결과
  log/      # 로그
```

#### Package(패키지)
ROS2의 최소 배포/빌드 단위.
- Python 패키지: `ament_python`
- C++ 패키지: `ament_cmake`

패키지 안에는 코드, `package.xml`, `setup.py`/`CMakeLists.txt`, launch/config 등이 들어간다.

### 2.6 ROS2 CLI 기본

```bash
ros2 --help
ros2 node list
ros2 topic list
ros2 topic echo /topic_name
ros2 topic info /topic_name
ros2 interface show std_msgs/msg/String
ros2 run <package> <executable>
```

이 명령들은 현장에서 디버깅할 때 가장 자주 쓴다.

---

## 3. 기초 이론을 이해하기 위한 예제 및 실습

### 3.1 ROS2 환경 설정

#### 예제 3-1: 환경 source
```bash
source /opt/ros/humble/setup.bash
echo $ROS_DISTRO
```
예상 출력: `humble`

#### 예제 3-2: 간단한 데모 실행
터미널 1:
```bash
ros2 run demo_nodes_cpp talker
```
터미널 2:
```bash
ros2 run demo_nodes_cpp listener
```

확인:
```bash
ros2 node list
ros2 topic list
ros2 topic echo /chatter
```

**해설**: talker가 `/chatter` 토픽으로 String 메시지를 publish, listener가 subscribe.

### 3.2 워크스페이스 만들기

#### 예제 3-3: workspace 생성
```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
colcon build
source install/setup.bash
```

#### 예제 3-4: Python 패키지 생성
```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python vision_basic --dependencies rclpy std_msgs
```

구조 확인:
```bash
cd ~/ros2_ws/src/vision_basic
ls
```

### 3.3 Publisher 노드

#### 예제 3-5: 간단한 퍼블리셔
`vision_basic/vision_basic/simple_publisher.py`
```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String


class SimplePublisher(Node):
    def __init__(self):
        super().__init__('simple_publisher')
        self.publisher_ = self.create_publisher(String, 'chatter', 10)
        self.timer = self.create_timer(1.0, self.timer_callback)
        self.count = 0

    def timer_callback(self):
        msg = String()
        msg.data = f'hello vision {self.count}'
        self.publisher_.publish(msg)
        self.get_logger().info(f'Publishing: {msg.data}')
        self.count += 1


def main(args=None):
    rclpy.init(args=args)
    node = SimplePublisher()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.shutdown()
```

`setup.py`의 `entry_points`에 추가:
```python
entry_points={
    'console_scripts': [
        'simple_publisher = vision_basic.simple_publisher:main',
    ],
},
```

빌드/실행:
```bash
cd ~/ros2_ws
colcon build --packages-select vision_basic
source install/setup.bash
ros2 run vision_basic simple_publisher
```

### 3.4 Subscriber 노드

#### 예제 3-6: 구독자
`vision_basic/vision_basic/simple_subscriber.py`
```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String


class SimpleSubscriber(Node):
    def __init__(self):
        super().__init__('simple_subscriber')
        self.subscription = self.create_subscription(
            String,
            'chatter',
            self.listener_callback,
            10
        )

    def listener_callback(self, msg):
        self.get_logger().info(f'Received: {msg.data}')


def main(args=None):
    rclpy.init(args=args)
    node = SimpleSubscriber()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.shutdown()
```

`setup.py` 추가:
```python
'simple_subscriber = vision_basic.simple_subscriber:main',
```

실행:
```bash
ros2 run vision_basic simple_subscriber
```

### 3.5 CLI로 상태 확인

#### 예제 3-7: 디버깅 명령
```bash
ros2 node list
ros2 node info /simple_publisher
ros2 topic list
ros2 topic info /chatter
ros2 topic echo /chatter
ros2 interface show std_msgs/msg/String
```

**확인 포인트**: publisher/subscriber 수, 메시지 타입이 일치하는지 확인.

---

## 4. 심화 이론 및 예제

### 4.1 QoS 기초 (왜 중요한가)

QoS(Quality of Service)는 메시지를 "어떻게 전달할지" 정책이다.

자주 보는 항목:
| 정책 | 의미 | 예 |
|---|---|---|
| Reliability | 반드시 전달 vs 최신 우선 | 제어 명령은 reliable, 센서 스트림은 best effort 가능 |
| Durability | 나중 참여자에게 과거 메시지 전달 여부 | 설정값 공유 |
| History/Depth | 몇 개를 버퍼링할지 | 카메라 최신 프레임 1~10 |

카메라 영상에서는 "오래된 프레임을 꼭 다 받기"보다 "최신 프레임 받기"가 중요할 때가 많다.

#### 예제 4-1: QoS 설정
```python
from rclpy.qos import QoSProfile, ReliabilityPolicy, HistoryPolicy

qos = QoSProfile(
    reliability=ReliabilityPolicy.BEST_EFFORT,
    history=HistoryPolicy.KEEP_LAST,
    depth=1
)
self.publisher_ = self.create_publisher(String, 'status', qos)
```

### 4.2 Executor와 Callback

`rclpy.spin(node)`는 콜백(타이머, subscription callback 등)을 실행한다.
- 콜백 안에서 오래 걸리는 작업을 하면 다른 콜백이 지연됨
- 영상 처리 노드에서는 처리 시간 관리가 중요

#### 예제 4-2: 무거운 작업 주의
```python
def callback(self, msg):
    # 나쁜 예: 여기서 너무 오래 걸리는 처리
    # 좋은 예: 처리 시간 측정, 프레임 드랍 전략, 멀티스레드/프로세스 고려
    pass
```

### 4.3 네임스페이스와 이름

노드/토픽 이름 충돌을 피하기 위해 namespace를 사용한다.
```bash
ros2 run vision_basic simple_publisher --ros-args -r __ns:=/camera1
```
토픽 이름은 `/camera1/chatter`처럼 분리 가능.

### 4.4 파라미터 맛보기

```python
self.declare_parameter('threshold', 100)
th = self.get_parameter('threshold').value
self.get_logger().info(f'threshold={th}')
```

실행 시:
```bash
ros2 run vision_basic simple_publisher --ros-args -p threshold:=120
```

### 4.5 Launch 파일 맛보기

여러 노드를 한 번에 실행할 때 launch 사용.
```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(package='vision_basic', executable='simple_publisher'),
        Node(package='vision_basic', executable='simple_subscriber'),
    ])
```

### 4.6 비전 시스템을 ROS2로 나누는 예

```
/camera/image_raw        (sensor_msgs/Image)
/vision/annotated_image  (sensor_msgs/Image)
/vision/defect_result    (custom msg)
/robot/pick_pose         (geometry_msgs/PoseStamped)
```

모듈 A의 OpenCV 코드를 ROS2 노드로 감싸면 재사용 가능한 시스템이 된다.

---

## 5. 이해 확인을 위한 기초 문제

**Q1.** ROS2에서 Node의 역할은?  
- 정답: 하나의 독립 실행 단위로 특정 기능을 수행하며 토픽/서비스/액션 등으로 다른 노드와 통신한다.

**Q2.** Topic 통신의 특징을 2가지 쓰시오.  
- 정답: 비동기 통신, Publisher/Subscriber 구조, 다대다 연결 가능, 스트리밍 데이터에 적합.

**Q3.** `ros2 topic echo /chatter` 명령의 용도는?  
- 정답: `/chatter` 토픽으로 발행되는 메시지 내용을 실시간으로 확인한다.

**Q4.** ROS2 workspace의 대표 디렉터리 4개는?  
- 정답: `src`, `build`, `install`, `log`.

**Q5.** `colcon build`의 역할은?  
- 정답: 워크스페이스의 패키지를 빌드하여 실행 가능한 설치 결과를 생성한다.

**Q6.** `rclpy.init()`과 `rclpy.shutdown()`의 역할은?  
- 정답: init은 ROS2 Python 클라이언트 초기화, shutdown은 종료/정리.

**Q7.** Publisher를 만드는 rclpy API는?  
- 정답: `create_publisher(msg_type, topic_name, qos)`.

**Q8.** Subscriber 콜백 함수는 언제 호출되는가?  
- 정답: 구독한 토픽에 새 메시지가 도착했을 때.

**Q9.** ROS2가 DDS를 사용하는 장점 하나는?  
- 정답: 중앙 마스터 없이 분산 노드 발견/통신이 가능하고 QoS 제어가 가능하다.

**Q10.** `package.xml`의 역할은?  
- 정답: 패키지 이름/버전/의존성/메타정보를 정의한다.

---

## 6. 심화 이해를 확인하기 위한 문제

**Q1.** 카메라 영상 토픽에 QoS depth를 크게 주면 어떤 문제가 생길 수 있는가?  
- 정답: 오래된 프레임이 버퍼에 쌓여 지연(latency)이 커질 수 있다. 실시간 영상은 보통 최신 프레임 우선(depth 작게).

**Q2.** 콜백 함수 안에서 무거운 딥러닝 추론을 직접 실행할 때 위험은?  
- 정답: 콜백이 블로킹되어 다음 메시지 수신/타이머 처리 지연, 프레임 드랍, 시스템 반응성 저하가 발생할 수 있다.

**Q3.** 토픽 이름이 안 맞을 때(예: `/image` vs `/camera/image`) 발생 현상과 확인 방법은?  
- 정답: 통신이 안 됨. `ros2 topic list`, `ros2 node info`, `ros2 topic info`로 실제 이름 확인.

**Q4.** ROS2에서 namespace를 쓰는 이유는?  
- 정답: 다수 카메라/로봇/노드를 동시에 운영할 때 이름 충돌을 방지하고 구성을 명확히 하기 위해.

**Q5.** Service와 Topic의 사용 기준을 설명하시오.  
- 정답: 연속 데이터 스트림은 Topic, 특정 요청에 대한 즉시 응답은 Service, 오래 걸리고 피드백이 필요한 작업은 Action.

**Q6.** `colcon build` 후 `source install/setup.bash`를 해야 하는 이유는?  
- 정답: 빌드된 패키지의 실행 파일/환경 변수가 현재 쉘에 등록되어 `ros2 run` 등이 찾을 수 있게 된다.

**Q7.** 같은 메시지 타입인데 publisher/subscriber QoS가 맞지 않으면 어떻게 될 수 있는가?  
- 정답: 토픽은 보이지만 메시지가 수신되지 않거나 연결이 불안정할 수 있다.

**Q8.** 하나의 거대 노드보다 여러 노드로 분리하는 장점 2가지는?  
- 정답: 모듈 재사용/교체 용이, 장애 격리, 병렬 개발, 디버깅 용이.

**Q9.** ROS_DOMAIN_ID가 다른 두 노드가 통신되지 않는 이유는?  
- 정답: DDS 도메인 분리로 서로 다른 통신 영역에 있기 때문이다.

**Q10.** 비전 결과를 토픽으로 발행할 때 메시지 설계에서 고려할 점은?  
- 정답: 타임스탬프, frame_id, 좌표 단위, 신뢰도/점수, 결과 코드(OK/NG), 재사용 가능한 표준 메시지 우선.

---

## 7. 실무에서 많이 사용되는 문제들과 정답

### 7.1 빌드/환경

**P1. 문제:** `ros2` 명령이 없다고 나온다.  
- **원인:** ROS2 환경 source 안 함.
- **해결:** `source /opt/ros/humble/setup.bash` 후 확인. `.bashrc` 등록 여부 점검.

**P2. 문제:** 패키지를 빌드했는데 `ros2 run`에서 executable을 못 찾는다.  
- **원인:** install setup 미적용, entry_points 오타, 빌드 실패.
- **해결:** `source install/setup.bash`, `setup.py` entry_points 확인, `colcon build` 로그 확인.

**P3. 문제:** Python 파일 수정했는데 반영이 안 된다.  
- **원인:** 빌드/설치된 파일 실행 중.
- **해결:** 다시 `colcon build` 또는 개발 중 `--symlink-install` 사용.

### 7.2 통신

**P4. 문제:** publisher는 도는데 subscriber가 메시지를 못 받는다.  
- **원인:** 토픽명 불일치, 타입 불일치, QoS 불일치, namespace 다름.
- **해결:** `ros2 topic list/info`, `ros2 interface show`로 점검.

**P5. 문제:** 같은 네트워크인데 노드가 서로 안 보인다.  
- **원인:** ROS_DOMAIN_ID 다름, 방화벽, DDS 설정 문제.
- **해결:** DOMAIN_ID 확인, 네트워크/방화벽 점검, DDS 구현체 설정 확인.

**P6. 문제:** 영상 처리 후 토픽 지연이 커진다.  
- **원인:** 콜백 처리 과부하, 버퍼 과다.
- **해결:** 처리 시간 측정, 해상도 축소, QoS depth 축소, 비동기 처리.

### 7.3 운영/설계

**P7. 문제:** 노드 하나가 죽으면 전체 시스템이 멈춘다.  
- **원인:** 모놀리식 구조.
- **해결:** 기능별 노드 분리, 예외 처리, 재시작 정책(launch/시스템 서비스) 적용.

**P8. 문제:** 토픽 이름이 제각각이라 통합이 어렵다.  
- **원인:** 네이밍 규칙 부재.
- **해결:** `/sensor/...`, `/vision/...`, `/robot/...` 규칙 정의.

**P9. 문제:** 파라미터 변경하려고 코드 수정/재빌드를 반복한다.  
- **원인:** 하드코딩.
- **해결:** ROS2 parameter 사용, YAML/launch로 설정 분리.

**P10. 문제:** 로그가 없어 현장 오류 원인 파악이 안 된다.  
- **원인:** print 남용/로그 수준 미관리.
- **해결:** `get_logger().info/warn/error()` 사용, 중요 이벤트/예외 로깅.

---

## 8. 실습 과제 (당일 제출용)

### 과제 A (기초)
1. `vision_basic` 패키지를 만들고 publisher/subscriber를 실행하라.
2. `ros2 topic info/echo` 결과를 캡처하라.

### 과제 B (응용)
타이머 기반으로 "검사 카운트"를 publish하는 노드를 작성하라.  
- 토픽명: `/vision/inspection_count`
- 메시지: `std_msgs/msg/Int32`

### 과제 C (종합)
모의 카메라 상태 노드를 만들어라.
- 1초마다 frame id, fps(임의값) 문자열 publish
- subscriber는 이를 받아 로그 출력
- 노드/토픽 이름을 의미 있게 지정

---

## 9. 다음 시간 예고

**Day 10 — ROS2 통신 심화**
- Service/Action/Parameter/Launch 본격 실습
- 커스텀 인터페이스(msg/srv/action) 개념
- 여러 노드를 launch로 실행하고 파라미터를 YAML로 관리
