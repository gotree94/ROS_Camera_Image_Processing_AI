# Day 12 — TF2 · 센서 시각화 · rosbag2 (모듈 B 종합)

> **2주차 4일차 (모듈 B 마무리)** | 총 학습시간 **11시간** (이론 3.5h / 실습 5.5h / 종합평가 2h)  
> **핵심 목표**: ROS2에서 좌표계(TF2)와 시간 동기화 개념을 이해하고, rosbag2로 데이터를 기록/재생하여 비전-로봇 통합의 기반을 완성한다.  
> **전제**: Day 9~11 (ROS2 기본, 통신, 카메라 토픽, cv_bridge)

---

## 0. 오늘의 학습 목표

1. TF2의 목적과 좌표 프레임(frame), transform, parent/child 관계를 설명할 수 있다.
2. `static_transform_publisher`와 TF 브로드캐스터를 사용해 좌표계를 연결할 수 있다.
3. `tf2_echo`, RViz2, `rqt_tf_tree`로 TF를 확인/디버깅할 수 있다.
4. 카메라 좌표계의 점을 기준 좌표계(base_link/world) 관점으로 해석하는 흐름을 이해할 수 있다.
5. rosbag2로 이미지/토픽을 기록하고 재생하여 디버깅/데이터셋 수집에 활용할 수 있다.
6. 모듈 B(ROS2 기초~카메라 통합~TF/rosbag) 내용을 종합적으로 점검할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–09:40 (0.7h) | 복습 | Day 9~11 핵심 요약 |
| 09:40–11:10 (1.5h) | 기초 이론 | TF2 개념, 좌표계 트리, stamp/frame_id |
| 11:10–12:30 (1.3h) | 기초 실습 | static TF publish, tf2_echo/RViz2 |
| 12:30–13:20 | 점심 | |
| 13:20–14:40 (1.3h) | 기초 이론+실습 | rosbag2 기록/재생/필터링 |
| 14:40–16:10 (1.5h) | 심화 이론+예제 | camera_link->base_link 변환, 시간 동기화, QoS/저장 전략 |
| 16:10–16:20 | 휴식 | |
| 16:20–18:20 (2.0h) | 평가 | **모듈 B 종합 시험(이론+실기+실무)** |
| 18:20–20:00 (1.7h) | 종합 실습 | 카메라+TF+bag 통합 파이프라인 |
| 20:00–21:00 (1.0h) | 해설/정리 | 오답 해설, 모듈 C 예고 |

---

## 2. 기초 이론

### 2.1 왜 TF2가 필요한가?

로봇/비전 시스템에는 좌표계가 많다.
- `world`: 작업장 기준
- `base_link`: 로봇 본체 기준
- `tool0`: 로봇 툴 끝
- `camera_link`: 카메라 기준
- `object_frame`: 검출된 물체 기준

카메라가 "물체가 카메라 기준으로 (X,Y,Z)"라고 알려줘도, 로봇은 "로봇 기준 좌표"가 필요하다.  
TF2는 이런 좌표계들 사이의 변환을 시간과 함께 관리한다.

### 2.2 TF 기본 개념

| 개념 | 의미 |
|---|---|
| Frame | 좌표계 이름 (`base_link`, `camera_link`) |
| Transform | 한 프레임에서 다른 프레임으로의 변환(이동+회전) |
| Parent/Child | 변환의 기준 관계. parent -> child |
| TF Tree | 프레임들이 연결된 트리 구조(루프가 없어야 함) |
| Static TF | 거의 변하지 않는 변환(카메라 고정 설치) |
| Dynamic TF | 시간에 따라 변하는 변환(로봇 관절 움직임) |

예:
```
world -> base_link -> tool0 -> camera_link
```

### 2.3 Transform의 구성

3D 변환은 보통 다음으로 표현:
- Translation: `(x, y, z)`
- Rotation: quaternion `(x, y, z, w)` 또는 roll/pitch/yaw

ROS2에서 quaternion을 많이 쓰는 이유: 짐벌락/보간/계산 안정성.

RPY(roll,pitch,yaw)는 직관적이지만 내부 계산/표현에는 quaternion 변환이 자주 필요.

### 2.4 TF2 메시지/도구

- 메시지: `tf2_msgs/msg/TFMessage` (`/tf`, `/tf_static`)
- 브로드캐스트: `TransformBroadcaster`, `StaticTransformBroadcaster`
- 조회: `Buffer` + `TransformListener`

CLI/도구:
```bash
ros2 run tf2_ros static_transform_publisher 0.1 0 0.2 0 0 0 base_link camera_link
ros2 run tf2_ros tf2_echo base_link camera_link
ros2 run rqt_tf_tree rqt_tf_tree
rviz2
```

### 2.5 frame_id와 stamp의 중요성

TF 조회는 "어떤 좌표계에서 어떤 좌표계로"뿐 아니라 "언제"가 중요하다.
- 카메라는 과거 시점 t1에 이미지를 찍음
- 로봇은 t2에 움직임
- t1의 좌표를 t2 TF로 바꾸면 오차 발생 가능

따라서 메시지 `header.stamp`와 `frame_id`를 정확히 유지해야 한다(Day 11 강조).

### 2.6 rosbag2란?

rosbag2는 ROS2 토픽 데이터를 파일로 기록/재생하는 도구다.

용도:
- 현장 데이터 수집
- 버그 재현(같은 센서 데이터 다시 재생)
- 알고리즘 성능 비교(동일 입력)
- 딥러닝 학습 데이터 수집

기본 명령:
```bash
ros2 bag record -a
ros2 bag record /image_raw /camera_info
ros2 bag info my_bag
ros2 bag play my_bag
```

---

## 3. 기초 이론을 이해하기 위한 예제 및 실습

### 3.1 Static TF 발행

#### 예제 3-1: static_transform_publisher
```bash
ros2 run tf2_ros static_transform_publisher \
  0.2 0.0 0.1 0 0 0 base_link camera_link
```
의미: base_link 기준 camera_link가 x=0.2m, y=0, z=0.1m 위치(회전 없음).

확인:
```bash
ros2 run tf2_ros tf2_echo base_link camera_link
ros2 topic echo /tf_static --once
```

#### 예제 3-2: RViz2에서 확인
```bash
rviz2
```
- Fixed Frame: `base_link`
- Add -> TF
- Add -> Axes

### 3.2 Python static broadcaster

#### 예제 3-3: static TF 노드
```python
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import TransformStamped
from tf2_ros import StaticTransformBroadcaster

class StaticTF(Node):
    def __init__(self):
        super().__init__('static_tf_pub')
        self.b = StaticTransformBroadcaster(self)
        t = TransformStamped()
        t.header.stamp = self.get_clock().now().to_msg()
        t.header.frame_id = 'base_link'
        t.child_frame_id = 'camera_link'
        t.transform.translation.x = 0.2
        t.transform.translation.y = 0.0
        t.transform.translation.z = 0.1
        t.transform.rotation.w = 1.0
        self.b.sendTransform(t)

def main():
    rclpy.init(); node = StaticTF(); rclpy.spin(node)
```

### 3.3 Dynamic TF

#### 예제 3-4: 움직이는 프레임
```python
import math, rclpy
from rclpy.node import Node
from geometry_msgs.msg import TransformStamped
from tf2_ros import TransformBroadcaster

class DynamicTF(Node):
    def __init__(self):
        super().__init__('dynamic_tf')
        self.br = TransformBroadcaster(self)
        self.t = 0.0
        self.timer = self.create_timer(0.1, self.tick)

    def tick(self):
        msg = TransformStamped()
        msg.header.stamp = self.get_clock().now().to_msg()
        msg.header.frame_id = 'world'
        msg.child_frame_id = 'base_link'
        msg.transform.translation.x = math.cos(self.t)
        msg.transform.translation.y = math.sin(self.t)
        msg.transform.rotation.w = 1.0
        self.br.sendTransform(msg)
        self.t += 0.05
```

### 3.4 TF 조회

#### 예제 3-5: lookup transform
```python
import rclpy
from rclpy.node import Node
from tf2_ros import Buffer, TransformListener

class TFListener(Node):
    def __init__(self):
        super().__init__('tf_listener')
        self.buffer = Buffer()
        self.listener = TransformListener(self.buffer, self)
        self.timer = self.create_timer(1.0, self.tick)

    def tick(self):
        try:
            tf = self.buffer.lookup_transform('base_link', 'camera_link', rclpy.time.Time())
            tr = tf.transform.translation
            self.get_logger().info(f'x={tr.x:.2f} y={tr.y:.2f} z={tr.z:.2f}')
        except Exception as e:
            self.get_logger().warn(str(e))
```

### 3.5 rosbag2 기록/재생

#### 예제 3-6: 기록
```bash
ros2 bag record -o cam_bag /image_raw /camera_info
```
재생:
```bash
ros2 bag info cam_bag
ros2 bag play cam_bag
```

#### 예제 3-7: 특정 시간/속도
```bash
ros2 bag play cam_bag --rate 0.5
ros2 bag play cam_bag --loop
```

---

## 4. 심화 이론 및 예제

### 4.1 카메라 좌표계 -> 로봇 좌표계

카메라가 물체 중심을 `camera_link` 기준 `(x,y,z)`로 추정했다고 하자.
로봇이 집으려면 `base_link` 또는 `world` 기준이 필요.

흐름:
1. 비전 노드가 객체 위치를 `PointStamped(frame_id='camera_link')`로 발행
2. TF2로 `base_link` 기준으로 transform
3. 로봇 제어 노드가 변환된 좌표 사용

#### 예제 4-1: PointStamped 변환 개념
```python
from geometry_msgs.msg import PointStamped
# point.header.frame_id = 'camera_link'
# point.point.x/y/z = ...
# transformed = tf_buffer.transform(point, 'base_link')
```

### 4.2 hand-eye calibration 개념(소개)

카메라를 로봇 손목에 달거나(eye-in-hand), 외부에 고정(eye-to-hand)하면 카메라-로봇 간 정확한 변환을 알아야 한다. 이를 hand-eye calibration이라 한다.
- Day 12에서는 개념만: "TF를 정확히 만드는 과정"
- 실무에서는 전용 패키지/절차 사용

### 4.3 rosbag2 고급

#### 예제 4-2: 필요한 토픽만 기록
```bash
ros2 bag record /camera/image_raw /camera/camera_info /tf /tf_static /vision/result
```

#### 예제 4-3: 저장 형식/압축(환경 지원 시)
```bash
ros2 bag record -s sqlite3 -o cam_bag /image_raw
```

### 4.4 데이터 수집 전략(딥러닝용)

- 원본 이미지 토픽과 camera_info 함께 저장
- 조명/거리/각도/불량 유형을 다양하게 수집
- bag에서 이미지 추출 후 라벨링
- 파일명에 시간/라인/제품ID 메타정보 부여

### 4.5 TF 디버깅 체크

문제가 생기면:
```bash
ros2 run tf2_tools view_frames
ros2 run tf2_ros tf2_echo base_link camera_link
ros2 topic echo /tf_static
```
확인사항:
- frame 이름 오타
- parent-child 루프
- stamp가 미래/과거로 어긋남
- static인데 dynamic으로 계속 바뀜(불필요한 노이즈)

---

## 5. 이해 확인을 위한 기초 문제

**Q1.** TF2의 목적은?  
- 정답: 여러 좌표계(frame) 사이의 변환 관계를 시간에 따라 관리하고 조회할 수 있게 한다.

**Q2.** `base_link -> camera_link`가 의미하는 것은?  
- 정답: base_link를 기준으로 camera_link의 위치/자세 변환을 표현한다.

**Q3.** static TF와 dynamic TF의 차이는?  
- 정답: static은 시간에 따라 거의 변하지 않는 고정 변환, dynamic은 움직임에 따라 변한다.

**Q4.** `tf2_echo` 명령의 용도는?  
- 정답: 두 프레임 간 현재 변환(translation/rotation)을 출력한다.

**Q5.** rosbag2의 주요 용도 2가지는?  
- 정답: 토픽 데이터 기록, 재생을 통한 디버깅/재현, 데이터셋 수집.

**Q6.** `ros2 bag record /image_raw /camera_info`는 무엇을 하는가?  
- 정답: 지정한 두 토픽을 bag 파일로 기록한다.

**Q7.** `frame_id`가 중요한 이유는?  
- 정답: 데이터가 어떤 좌표계 기준인지 알려주어 TF 변환과 시각화가 가능하게 한다.

**Q8.** quaternion을 쓰는 이유를 한 가지 쓰시오.  
- 정답: 3D 회전을 안정적으로 표현하고 보간/합성 계산에 유리하다.

**Q9.** RViz2에서 TF를 보려면 Fixed Frame을 왜 맞춰야 하는가?  
- 정답: 시각화 기준 좌표계를 정해야 다른 프레임들을 올바르게 표시할 수 있기 때문.

**Q10.** `ros2 bag play`가 유용한 이유는?  
- 정답: 실제 센서 없이 동일한 데이터 스트림을 재생해 알고리즘을 반복 테스트할 수 있다.

---

## 6. 심화 이해를 확인하기 위한 문제

**Q1.** TF 트리에 루프가 생기면 안 되는 이유는?  
- 정답: 좌표 변환의 부모-자식 관계가 모호해져 일관된 변환 계산이 불가능해진다.

**Q2.** 카메라가 검출한 물체 좌표를 로봇이 바로 사용할 수 없는 경우는?  
- 정답: 좌표계가 camera_link 기준인데 로봇은 base_link/world 기준 좌표가 필요할 때. TF 변환이 필요하다.

**Q3.** rosbag 재생 시 시간 관련 문제를 디버깅하려면 무엇을 확인해야 하는가?  
- 정답: header.stamp, use_sim_time/clock 사용 여부, bag play 옵션, TF timestamp 일치.

**Q4.** 이미지 bag 파일이 너무 큰데 줄이는 방법 3가지는?  
- 정답: 필요한 토픽만 기록, 해상도/FPS 낮춤, 압축 사용, 저장 구간 제한.

**Q5.** 카메라를 물리적으로 옮겼는데 TF를 업데이트하지 않으면 생기는 문제는?  
- 정답: 비전 좌표를 로봇 좌표로 변환할 때 위치 오차가 발생해 픽킹/검사 위치가 틀어진다.

**Q6.** `/tf_static`과 `/tf`의 차이는?  
- 정답: `/tf_static`은 고정 변환, `/tf`는 시간에 따라 변하는 변환을 전달한다.

**Q7.** PointStamped를 사용할 때 frame_id를 비워두면 생기는 문제는?  
- 정답: 어떤 좌표계의 점인지 알 수 없어 TF 변환이 불가능하거나 잘못된 해석이 생긴다.

**Q8.** rosbag로 데이터셋을 만들 때 raw image만 저장하면 부족할 수 있는 이유는?  
- 정답: CameraInfo, TF, 센서 설정, timestamp 등 후처리/3D 복원/동기화에 필요한 메타데이터가 없을 수 있다.

**Q9.** RViz2에서 Image는 보이는데 TF 경고가 뜨는 흔한 원인은?  
- 정답: Fixed Frame과 메시지 frame_id 불일치, TF 미발행, 시간 동기화 문제.

**Q10.** 실제 라인에서 TF를 문서화해야 하는 이유는?  
- 정답: 카메라/로봇 재설치, 유지보수, 좌표 오차 디버깅, 인수인계에 필수이기 때문이다.

---

## 7. 실무에서 많이 사용되는 문제들과 정답

### 7.1 TF

**P1. 문제:** `lookup_transform`이 실패한다.  
- **원인:** 프레임 이름 오타, TF 미발행, 시간 범위 불일치.
- **해결:** `ros2 run tf2_tools view_frames`, frame_id 확인, tf publisher 상태 확인.

**P2. 문제:** RViz2에서 카메라 위치가 이상하다.  
- **원인:** static TF translation/rotation 값 오류.
- **해결:** 실제 설치 위치 재측정, rpy/quaternion 변환 확인.

**P3. 문제:** 로봇이 항상 같은 방향으로 오프셋되게 집는다.  
- **원인:** hand-eye/TF 캘리브레이션 오차.
- **해결:** TF 재측정, 픽셀-mm/카메라-로봇 캘리브레이션 점검.

### 7.2 rosbag2

**P4. 문제:** bag 기록 시 디스크가 금방 찬다.  
- **원인:** raw 이미지 고용량.
- **해결:** 토픽 선택, 압축, 해상도/FPS 제한, 외장 SSD.

**P5. 문제:** bag play 했는데 노드가 반응하지 않는다.  
- **원인:** 토픽명 다름, QoS/시간 설정 문제.
- **해결:** `ros2 bag info`, 토픽 remap, QoS/clock 옵션 확인.

**P6. 문제:** 재생은 되는데 영상 처리가 느리다.  
- **원인:** 고해상도/고FPS 재생.
- **해결:** `--rate` 낮추기, 필요한 구간만 재생.

### 7.3 통합

**P7. 문제:** 카메라 영상과 TF 시간대가 안 맞는다.  
- **원인:** stamp 누락/덮어쓰기, 시스템 시간 불일치.
- **해결:** 센서 stamp 유지, NTP/시간 동기화.

**P8. 문제:** 다중 카메라 TF가 꼬인다.  
- **원인:** frame_id 충돌.
- **해결:** `cam1_link`, `cam2_link`처럼 고유 frame_id 부여.

**P9. 문제:** rosbag에는 영상 있는데 camera_info가 없다.  
- **원인:** 기록 토픽 누락.
- **해결:** image_raw와 camera_info를 함께 기록하는 기본 정책 수립.

**P10. 문제:** 좌표 변환 코드는 맞는데 실제 로봇은 반대로 움직인다.  
- **원인:** 축 방향/단위(mm/m) 규약 불일치.
- **해결:** 좌표계 축 시각화, 단위 점검, 테스트 포인트로 검증.

---

## 8. 모듈 B 종합 평가 (Day 9~12)

### 8.1 데일리 퀴즈 (Day 12, 10문항)

**D1.** TF2가 관리하는 것은? — 정답: 좌표계 간 변환(시간 포함).
**D2.** static transform publisher의 용도는? — 정답: 고정된 프레임 변환 발행.
**D3.** `ros2 bag record -a`의 의미는? — 정답: 모든 토픽 기록.
**D4.** `tf2_echo A B`가 보여주는 것은? — 정답: A에서 B로의 변환.
**D5.** camera_link의 frame_id가 중요한 이유는? — 정답: 영상/좌표의 기준 좌표계를 식별.
**D6.** rosbag play의 장점은? — 정답: 동일 데이터 재현 테스트.
**D7.** `/tf_static`은 어떤 변환용인가? — 정답: 고정 변환.
**D8.** PointStamped에 frame_id가 필요한 이유는? — 정답: 점의 기준 좌표계 지정.
**D9.** TF 트리에서 루프가 위험한 이유는? — 정답: 변환 관계 모순.
**D10.** bag 저장 용량을 줄이는 방법 하나는? — 정답: 필요한 토픽만 기록/압축/해상도 축소.

### 8.2 모듈 B 종합 이론 (20문항)

**B1.** ROS2 Node/Topic/Service/Action을 각각 한 줄로 설명하시오.  
- 정답: Node는 실행 단위, Topic은 비동기 스트림, Service는 요청-응답, Action은 긴 작업의 goal/feedback/result.

**B2.** ROS2가 ROS1 대비 개선한 점 2가지는?  
- 정답: DDS 기반 분산 통신, QoS, 멀티플랫폼, 보안 등.

**B3.** `colcon build` 후 `source install/setup.bash`가 필요한 이유는?  
- 정답: 빌드 산출물 환경을 현재 쉘에 등록.

**B4.** Publisher/Subscriber가 토픽은 맞는데 통신 안 되는 원인 2가지는?  
- 정답: QoS 불일치, 타입 불일치, 네트워크/도메인 문제.

**B5.** QoS reliability의 의미는?  
- 정답: 메시지 전달 보장 수준(신뢰성 우선 vs 최신성/성능 우선).

**B6.** Service와 Action 선택 기준은?  
- 정답: 짧은 요청-응답은 Service, 오래 걸리고 피드백/취소 필요하면 Action.

**B7.** Parameter를 사용하는 이유는?  
- 정답: 코드 수정 없이 런타임 설정 가능.

**B8.** launch 파일의 역할은?  
- 정답: 여러 노드 실행과 파라미터/remap/namespace 설정 자동화.

**B9.** `sensor_msgs/Image`의 encoding 필드 의미는?  
- 정답: 픽셀 데이터 포맷.

**B10.** `cv_bridge`가 필요한 이유는?  
- 정답: ROS Image와 OpenCV ndarray 간 변환.

**B11.** CameraInfo의 K, D는 무엇인가?  
- 정답: K는 내부 파라미터 행렬, D는 왜곡 계수.

**B12.** 이미지 처리 노드에서 header를 유지해야 하는 이유는?  
- 정답: timestamp/frame_id 보존.

**B13.** `ros2 topic hz`는 무엇을 확인하는가?  
- 정답: 토픽 발행 빈도.

**B14.** compressed image의 장단점은?  
- 정답: 대역폭 절감 vs CPU 부하/화질 손실 가능.

**B15.** TF frame_id 오타가 만들 수 있는 문제는?  
- 정답: TF lookup 실패, 좌표 변환 오류.

**B16.** rosbag2로 camera_info를 함께 기록해야 하는 이유는?  
- 정답: 후처리/캘리브레이션 기반 3D 복원에 필요.

**B17.** namespace를 사용하는 대표 사례는?  
- 정답: 다중 카메라/다중 로봇 이름 충돌 방지.

**B18.** callback에서 무거운 처리가 위험한 이유는?  
- 정답: 다른 콜백 지연/프레임 드랍/타임아웃.

**B19.** `rqt_tf_tree`/`view_frames` 용도는?  
- 정답: TF 트리 구조 확인.

**B20.** camera_link 좌표를 base_link로 바꾸는 과정의 핵심 요소 3가지는?  
- 정답: 올바른 frame_id, timestamp, TF(transform) 체인.

### 8.3 모듈 B 실기 평가 (60분)

1. 카메라(또는 bag)에서 이미지 구독
2. OpenCV 처리 후 `/vision/processed` 발행
3. static TF(`base_link`-`camera_link`) 발행
4. rosbag2로 `/image_raw`, `/camera_info`, `/tf_static` 기록
5. `ros2 topic hz`, `tf2_echo` 결과 제출

**채점(100점)**: 노드 동작 30 / TF 구성 20 / bag 기록 20 / 파라미터·QoS 적절성 15 / 디버깅 설명 15

### 8.4 모듈 B 실무형 문제

**M1.** 토픽은 보이는데 subscriber가 못 받음 → QoS/타입/이름 점검.
**M2.** bag 재생 시 영상은 나오는데 좌표 변환 실패 → TF/timestamp/frame_id 점검.
**M3.** 다중 카메라 충돌 → namespace/device/frame_id 분리.
**M4.** 현장 지연 증가 → 해상도, QoS depth, 처리시간, 압축, 네트워크 점검.
**M5.** 재설치 후 픽킹 오차 → static TF/hand-eye 재캘리브레이션.

---

## 9. 다음 시간 예고

**Day 13 — 딥러닝·PyTorch 기초**
- 인공신경망/손실함수/역전파/옵티마이저 개념
- Tensor, Dataset/DataLoader, 학습 루프
- 이미지 분류 실습으로 딥러닝 워크플로 입문
