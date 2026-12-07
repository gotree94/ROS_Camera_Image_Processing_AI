# Day 10 — ROS2 통신 심화: Service · Action · Parameter · Launch

> **2주차 2일차** | 총 학습시간 **11시간** (이론 4.5h / 실습 5.5h / 복습·평가 1h)  
> **핵심 목표**: ROS2의 3대 통신(Topic/Service/Action)과 Parameter, Launch를 실무 관점으로 구분해 사용하고, 작은 비전 시스템을 여러 노드로 구성할 수 있다.

---

## 0. 오늘의 학습 목표

1. Topic/Service/Action의 차이와 사용 기준을 설명할 수 있다.
2. Python(rclpy)으로 Service 서버/클라이언트를 구현할 수 있다.
3. Action의 구조(goal/feedback/result/cancel)를 설명하고 기본 서버/클라이언트를 구현할 수 있다.
4. ROS2 Parameter를 선언/조회/동적 변경하고 YAML로 관리할 수 있다.
5. Launch 파일로 여러 노드를 실행하고 파라미터/네임스페이스를 주입할 수 있다.
6. 커스텀 msg/srv/action 인터페이스의 역할과 기본 구조를 이해할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–09:30 (0.5h) | 복습 | Day 9 Node/Topic/Workspace |
| 09:30–10:50 (1.3h) | 기초 이론 | Service/Action 개념, Topic과 비교 |
| 10:50–12:20 (1.5h) | 기초 실습 | Service 서버/클라이언트 |
| 12:20–13:10 | 점심 | |
| 13:10–14:30 (1.3h) | 기초 실습 | Action 서버/클라이언트 |
| 14:30–15:40 (1.2h) | 기초 이론+실습 | Parameter 선언/조회/설정/YAML |
| 15:40–15:50 | 휴식 | |
| 15:50–17:20 (1.5h) | 심화 이론+예제 | Launch, 네임스페이스, remap, 커스텀 인터페이스 |
| 17:20–20:00 (2.7h) | 종합 실습 | 검사 요청 Service + 진행 Action + 파라미터/Launch 구성 |
| 20:00–21:00 (1.0h) | 평가/정리 | 기초·심화·실무 문제 풀이 및 해설 |

---

## 2. 기초 이론

### 2.1 통신 방식 선택 기준

| 방식 | 패턴 | 적합한 상황 | 예시 |
|---|---|---|---|
| Topic | Publish/Subscribe | 연속 스트림, 센서 데이터 | 카메라 이미지, 검출 결과 |
| Service | Request/Response | 짧은 요청-응답 | "한 장 캡처해", "검사 모드 바꿔" |
| Action | Goal/Feedback/Result | 오래 걸리는 작업, 취소/진행상태 필요 | 로봇 이동, 배치 검사 |

선택이 잘못되면 시스템이 불편해진다.
- 연속 영상을 Service로 만들면 비효율
- 10초 걸리는 작업을 Service로 만들면 클라이언트가 오래 블로킹
- 단순 설정 변경을 Topic으로만 만들면 요청 성공 여부 확인이 어려움

### 2.2 Service 개념

Service는 두 노드 사이의 동기적 요청/응답이다.
- Server: 요청을 받아 처리 후 응답
- Client: 요청을 보내고 응답을 받음

서비스 타입 예: `example_interfaces/srv/AddTwoInts`
```
int64 a
int64 b
---
int64 sum
```
`---` 위는 Request, 아래는 Response.

CLI:
```bash
ros2 service list
ros2 service type /add_two_ints
ros2 interface show example_interfaces/srv/AddTwoInts
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts "{a: 2, b: 3}"
```

### 2.3 Action 개념

Action은 긴 작업에 적합하다.
- Goal: 무엇을 해라
- Feedback: 지금 어디까지 했는지
- Result: 최종 결과
- Cancel: 중간 취소

예: `example_interfaces/action/Fibonacci`
```
int32 order
---
int32[] sequence
---
int32[] partial_sequence
```
위에서부터 Goal / Result / Feedback.

CLI:
```bash
ros2 action list
ros2 interface show example_interfaces/action/Fibonacci
ros2 action send_goal /fibonacci example_interfaces/action/Fibonacci "{order: 5}" --feedback
```

### 2.4 Parameter 개념

파라미터는 노드의 설정값이다.
- 예: 임계값, 카메라 이름, 모델 경로, 검사 모드
- 코드 하드코딩 대신 파라미터로 빼면 재빌드 없이 조정 가능

CLI:
```bash
ros2 param list
ros2 param get /node_name threshold
ros2 param set /node_name threshold 120
ros2 param dump /node_name
```

### 2.5 Launch 개념

Launch 파일은 여러 노드 실행을 자동화한다.
- 노드 여러 개 실행
- 파라미터 YAML 로드
- remap/namespace 설정
- 조건부 실행

실무에서 수동 `ros2 run`을 터미널 5개 열어 하는 방식은 실수하기 쉽다.

### 2.6 커스텀 인터페이스

표준 메시지(`sensor_msgs/Image`, `geometry_msgs/Pose` 등)로 안 되는 경우 커스텀 msg/srv/action을 만든다.

예: 검사 결과 메시지
```
string product_id
bool ok
float32 score
string reason
```

원칙: **표준 메시지가 있으면 표준 메시지를 먼저 사용**.

---

## 3. 기초 이론을 이해하기 위한 예제 및 실습

### 3.1 Service 서버/클라이언트

#### 예제 3-1: 서버
```python
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

class AddServer(Node):
    def __init__(self):
        super().__init__('add_server')
        self.srv = self.create_service(AddTwoInts, 'add_two_ints', self.callback)

    def callback(self, request, response):
        response.sum = request.a + request.b
        self.get_logger().info(f'{request.a} + {request.b} = {response.sum}')
        return response

def main(args=None):
    rclpy.init(args=args)
    node = AddServer()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()
```

#### 예제 3-2: 클라이언트
```python
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

class AddClient(Node):
    def __init__(self):
        super().__init__('add_client')
        self.cli = self.create_client(AddTwoInts, 'add_two_ints')
        while not self.cli.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('service not available...')
        self.req = AddTwoInts.Request()

    def send(self, a, b):
        self.req.a = a
        self.req.b = b
        return self.cli.call_async(self.req)

def main(args=None):
    rclpy.init(args=args)
    node = AddClient()
    future = node.send(2, 5)
    rclpy.spin_until_future_complete(node, future)
    node.get_logger().info(f'result: {future.result().sum}')
    node.destroy_node(); rclpy.shutdown()
```

### 3.2 Action 서버/클라이언트

#### 예제 3-3: Action 서버(개념형)
```python
import time
import rclpy
from rclpy.node import Node
from rclpy.action import ActionServer
from example_interfaces.action import Fibonacci

class FibServer(Node):
    def __init__(self):
        super().__init__('fib_server')
        self._server = ActionServer(self, Fibonacci, 'fibonacci', self.execute)

    def execute(self, goal_handle):
        order = goal_handle.request.order
        seq = [0, 1]
        for i in range(1, order):
            seq.append(seq[i] + seq[i-1])
            feedback = Fibonacci.Feedback()
            feedback.partial_sequence = seq
            goal_handle.publish_feedback(feedback)
            time.sleep(0.2)
        goal_handle.succeed()
        result = Fibonacci.Result()
        result.sequence = seq
        return result
```

#### 예제 3-4: Action 클라이언트
```python
import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient
from example_interfaces.action import Fibonacci

class FibClient(Node):
    def __init__(self):
        super().__init__('fib_client')
        self.client = ActionClient(self, Fibonacci, 'fibonacci')

    def send_goal(self, order):
        goal = Fibonacci.Goal()
        goal.order = order
        self.client.wait_for_server()
        return self.client.send_goal_async(goal)
```

### 3.3 Parameter

#### 예제 3-5: 파라미터 선언/사용
```python
import rclpy
from rclpy.node import Node

class InspectNode(Node):
    def __init__(self):
        super().__init__('inspect_node')
        self.declare_parameter('threshold', 128)
        self.declare_parameter('min_area', 200)
        self.timer = self.create_timer(1.0, self.tick)

    def tick(self):
        th = self.get_parameter('threshold').get_parameter_value().integer_value
        area = self.get_parameter('min_area').get_parameter_value().integer_value
        self.get_logger().info(f'th={th}, min_area={area}')
```

실행:
```bash
ros2 run vision_basic inspect_node --ros-args -p threshold:=150 -p min_area:=300
ros2 param get /inspect_node threshold
ros2 param set /inspect_node threshold 170
```

#### 예제 3-6: YAML
`config/inspect.yaml`
```yaml
inspect_node:
  ros__parameters:
    threshold: 150
    min_area: 300
```

### 3.4 Launch

#### 예제 3-7: Python launch
```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(package='vision_basic', executable='simple_publisher', name='pub1'),
        Node(package='vision_basic', executable='simple_subscriber', name='sub1'),
    ])
```

실행:
```bash
ros2 launch vision_basic demo.launch.py
```

---

## 4. 심화 이론 및 예제

### 4.1 커스텀 인터페이스 개념

`vision_interfaces` 패키지(ament_cmake) 예:
`msg/InspectionResult.msg`
```
std_msgs/Header header
string product_id
bool ok
float32 score
string reason
```

`CMakeLists.txt`/`package.xml`에 rosidl 설정 필요. 빌드 후:
```bash
ros2 interface show vision_interfaces/msg/InspectionResult
```

실무 팁: 메시지에 `header`를 넣으면 timestamp/frame_id를 표준적으로 담을 수 있다.

### 4.2 Service 설계 예: 검사 트리거

```
# TriggerInspection.srv
string product_id
---
bool success
string message
```
- 요청: 검사 시작
- 응답: 접수 성공 여부
- 실제 검사 진행 상태/결과는 Topic 또는 Action으로 분리 가능

### 4.3 Action 설계 예: 배치 검사

```
# RunBatchInspection.action
int32 count
---
int32 ok_count
int32 ng_count
---
int32 current
int32 ok_count
int32 ng_count
```
긴 작업이므로 Action이 적합.

### 4.4 파라미터 콜백(동적 변경)

```python
from rcl_interfaces.msg import SetParametersResult

self.add_on_set_parameters_callback(self.on_param)

def on_param(self, params):
    for p in params:
        if p.name == 'threshold' and p.value < 0:
            return SetParametersResult(successful=False)
    return SetParametersResult(successful=True)
```
잘못된 파라미터가 런타임에 들어오는 것을 막을 수 있다.

### 4.5 Launch에서 파라미터/리맵/네임스페이스

```python
Node(
    package='vision_basic', executable='inspect_node', name='inspect_node',
    namespace='line1',
    parameters=['config/inspect.yaml'],
    remappings=[('image_raw', '/camera1/image_raw')]
)
```
- namespace: 라인/카메라 분리
- remap: 코드 수정 없이 토픽 연결

### 4.6 실무 아키텍처 예

```
camera_node --/camera/image_raw--> detector_node --/vision/result--> plc_bridge_node
                                     ^
                                     |
                           service: /vision/set_mode
                           params: threshold, min_area
```

---

## 5. 이해 확인을 위한 기초 문제

**Q1.** Topic, Service, Action 중 "오래 걸리고 진행상태가 필요한 작업"에 가장 적합한 것은?  
- 정답: Action.

**Q2.** Service 정의에서 `---` 위/아래는 각각 무엇인가?  
- 정답: 위는 Request, 아래는 Response.

**Q3.** `ros2 service call` 명령의 용도는?  
- 정답: 실행 중인 서비스에 요청을 보내고 응답을 확인한다.

**Q4.** ROS2 Parameter의 장점 2가지는?  
- 정답: 코드 재빌드 없이 설정 변경 가능, 노드별 설정 분리 가능, launch/YAML 관리 가능.

**Q5.** `ros2 param set`은 무엇을 하는가?  
- 정답: 실행 중인 노드의 파라미터 값을 변경한다.

**Q6.** launch 파일을 쓰는 이유 2가지는?  
- 정답: 여러 노드를 한 번에 실행, 파라미터/remap/namespace 일관 관리.

**Q7.** Action의 3가지 주요 구성요소는?  
- 정답: Goal, Feedback, Result (취소/cancel도 중요).

**Q8.** 커스텀 메시지에 `std_msgs/Header`를 넣는 이유는?  
- 정답: timestamp와 frame_id를 표준 방식으로 포함하기 위해.

**Q9.** `remappings`의 용도는?  
- 정답: 노드 코드 수정 없이 토픽/서비스/액션 이름을 다른 이름으로 연결.

**Q10.** 연속 카메라 프레임 전달에 Service가 부적합한 이유는?  
- 정답: 요청/응답 오버헤드가 크고 스트리밍/다대다 전달에 비효율적이다.

---

## 6. 심화 이해를 확인하기 위한 문제

**Q1.** Service 콜백에서 오래 걸리는 영상 처리를 하면 어떤 문제가 생기는가?  
- 정답: 서비스 응답 지연, 클라이언트 타임아웃, 노드의 다른 콜백 처리 지연이 발생할 수 있다. 긴 작업은 Action 또는 비동기 구조로 분리.

**Q2.** Action을 취소 가능하게 설계해야 하는 산업 사례를 들고 이유를 설명하시오.  
- 정답: 로봇 이동/배치 검사. 비상정지, 제품 없음, 안전 조건 위반 시 작업을 즉시 중단해야 하기 때문.

**Q3.** 파라미터를 YAML로 관리할 때의 운영상 장점은?  
- 정답: 환경별 설정(dev/stage/prod/line1) 분리, 버전관리, 재현성, 배포 자동화가 쉬움.

**Q4.** namespace와 remap을 함께 쓰는 대표 사례는?  
- 정답: 카메라 2대를 동일 노드 코드로 띄울 때 `/cam1/image_raw`, `/cam2/image_raw`로 분리.

**Q5.** 커스텀 인터페이스를 남발하면 생기는 문제는?  
- 정답: 호환성 저하, 재사용성 감소, 다른 패키지와 연동 비용 증가. 표준 메시지 우선이 원칙.

**Q6.** Service 서버가 죽어 있을 때 클라이언트가 해야 할 올바른 동작은?  
- 정답: `wait_for_service()`로 대기하거나 타임아웃/에러 처리 후 재시도/알림.

**Q7.** 동적 파라미터 변경이 위험할 수 있는 이유와 방어 방법은?  
- 정답: 잘못된 값이 즉시 시스템 동작을 망칠 수 있음. 파라미터 콜백에서 범위 검증, 기본값/제한값 설정.

**Q8.** Action feedback이 없는 긴 작업의 단점은?  
- 정답: 사용자가 진행 상태를 몰라 장애/정상 지연을 구분하기 어렵고 운영성이 떨어짐.

**Q9.** Launch 파일에서 설정을 하드코딩하면 생기는 문제는?  
- 정답: 현장/라인/제품 변경 시 파일 수정이 많아지고 실수 위험 증가. YAML/argument 분리 필요.

**Q10.** 검사 결과를 Topic과 Service 중 어디로 내보낼지 판단 기준은?  
- 정답: 지속적으로 발생하는 결과 스트림이면 Topic, 특정 요청에 대한 1회 응답이면 Service.

---

## 7. 실무에서 많이 사용되는 문제들과 정답

### 7.1 Service/Action

**P1. 문제:** `ros2 service call`이 응답이 없다.  
- **원인:** 서버 미실행, 서비스명 불일치, 서버 콜백 블로킹.
- **해결:** `ros2 service list`, 서버 로그 확인, 콜백 내부 처리 점검.

**P2. 문제:** Action goal을 보냈는데 feedback이 안 온다.  
- **원인:** 서버가 feedback publish 안 함, 클라이언트 feedback callback 미등록.
- **해결:** 서버 `publish_feedback()` 및 클라이언트 callback 확인.

**P3. 문제:** Service로 긴 작업을 처리했더니 타임아웃이 난다.  
- **원인:** Service는 짧은 요청-응답에 적합.
- **해결:** Action으로 전환하고 feedback/result/cancel 설계.

### 7.2 Parameter/Launch

**P4. 문제:** 파라미터를 바꿨는데 노드 동작이 안 바뀐다.  
- **원인:** 코드에서 파라미터를 한 번만 읽고 갱신 안 함.
- **해결:** 타이머/콜백에서 재조회 또는 parameter callback 구현.

**P5. 문제:** launch로 실행하면 토픽이 엉뚱한 이름으로 연결된다.  
- **원인:** remap/namespace 설정 오류.
- **해결:** `ros2 node info`, `ros2 topic list`로 실제 이름 확인 후 launch 수정.

**P6. 문제:** 현장 PC에서만 launch가 실패한다.  
- **원인:** 경로/환경/패키지 설치 차이.
- **해결:** 상대경로/패키지 경로(`get_package_share_directory`) 사용, 의존성 점검.

### 7.3 인터페이스/운영

**P7. 문제:** 커스텀 메시지를 만들었는데 import가 안 된다.  
- **원인:** 빌드/설치 누락, package.xml/CMakeLists 의존성 누락.
- **해결:** 인터페이스 패키지 빌드 후 source, rosidl 설정 점검.

**P8. 문제:** 노드 수가 늘어 실행이 복잡하다.  
- **원인:** 수동 실행.
- **해결:** launch 파일 + YAML 설정으로 표준 실행.

**P9. 문제:** 두 카메라 노드 토픽이 충돌한다.  
- **원인:** 같은 이름 사용.
- **해결:** namespace/remap 적용.

**P10. 문제:** 파라미터 오입력으로 검사 기준이 망가졌다.  
- **원인:** 검증 없음.
- **해결:** 파라미터 범위 validation, 기본값, 설정 파일 버전관리.

---

## 8. 실습 과제 (당일 제출용)

### 과제 A (기초)
- `AddTwoInts` Service 서버/클라이언트를 만들고 실행 결과 캡처.

### 과제 B (응용)
- `inspect_node`에 `threshold`, `min_area` 파라미터를 만들고 launch/YAML로 실행.

### 과제 C (종합)
- "검사 시작 요청(Service)" + "검사 진행 상태(Action feedback)" 구조를 설계/구현(모의).
- 토픽/서비스/액션 이름과 메시지 필드를 표로 제출.

---

## 9. 다음 시간 예고

**Day 11 — 카메라 ROS2 통합**
- `sensor_msgs/Image`, `cv_bridge`, image_transport
- USB 카메라/RTSP/GStreamer 입력
- ROS2 비전 노드에서 OpenCV 처리 후 결과 토픽 발행
