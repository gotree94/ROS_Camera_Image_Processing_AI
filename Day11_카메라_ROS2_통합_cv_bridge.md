# Day 11 — 카메라 ROS2 통합: sensor_msgs/Image · cv_bridge · image_transport

> **2주차 3일차** | 총 학습시간 **11시간** (이론 4.5h / 실습 5.5h / 복습·평가 1h)  
> **핵심 목표**: 카메라 영상을 ROS2 토픽으로 받아 OpenCV로 처리하고, 처리 결과를 다시 ROS2 토픽으로 발행하는 **실시간 비전 노드**를 구현한다.  
> **전제**: Day 9~10(ROS2 기본/통신), Day 1~8(OpenCV 처리)

---

## 0. 오늘의 학습 목표

1. `sensor_msgs/msg/Image`와 `sensor_msgs/msg/CameraInfo`의 구조를 설명할 수 있다.
2. `cv_bridge`로 ROS Image 메시지와 OpenCV 이미지(ndarray)를 상호 변환할 수 있다.
3. USB 카메라를 ROS2에서 실행하고 `/image_raw` 토픽을 확인할 수 있다.
4. 이미지 구독 → OpenCV 처리 → 결과 발행 노드를 작성할 수 있다.
5. 이미지 토픽의 QoS, 인코딩, frame_id, timestamp 이슈를 디버깅할 수 있다.
6. 카메라 캘리브레이션 정보(CameraInfo)와 비전 노드를 연결하는 흐름을 이해할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–09:30 (0.5h) | 복습 | Day 9~10 ROS2 통신/파라미터/launch |
| 09:30–11:00 (1.5h) | 기초 이론 | Image/CameraInfo 메시지, encoding, frame_id, cv_bridge |
| 11:00–12:30 (1.5h) | 기초 실습 | usb_cam 실행, rqt_image_view, 토픽 확인 |
| 12:30–13:20 | 점심 | |
| 13:20–15:00 (1.7h) | 기초 실습 | cv_bridge 변환, 구독-처리-발행 노드 |
| 15:00–16:10 (1.2h) | 심화 이론 | image_transport, compressed image, QoS, 지연/성능 |
| 16:10–16:20 | 휴식 | |
| 16:20–17:30 (1.2h) | 심화 실습 | Canny/결함마스크 노드, 파라미터/launch 적용 |
| 17:30–20:00 (2.5h) | 종합 실습 | 카메라+검출+결과 토픽 통합 |
| 20:00–21:00 (1.0h) | 평가/정리 | 기초·심화·실무 문제 풀이 및 해설 |

---

## 2. 기초 이론

### 2.1 ROS2에서 카메라 영상이 흐르는 방식

기본 구조:
```
[Camera Driver Node]
   ├─ publishes /camera/image_raw      (sensor_msgs/Image)
   ├─ publishes /camera/camera_info   (sensor_msgs/CameraInfo)
   └─ (optional) compressed topics

[Vision Processing Node]
   ├─ subscribes /camera/image_raw
   ├─ converts ROS Image -> OpenCV Mat
   ├─ runs OpenCV/AI
   └─ publishes /vision/result_image, /vision/defect
```

핵심: 카메라 드라이버는 "영상 공급", 비전 노드는 "영상 처리"로 분리한다.

### 2.2 sensor_msgs/msg/Image

`ros2 interface show sensor_msgs/msg/Image`로 구조 확인 가능.

중요 필드:
| 필드 | 의미 |
|---|---|
| `header.stamp` | 메시지 생성 시간 |
| `header.frame_id` | 좌표계 이름(camera_link 등) |
| `height`, `width` | 이미지 크기 |
| `encoding` | 픽셀 인코딩(`bgr8`, `rgb8`, `mono8` 등) |
| `is_bigendian` | 바이트 순서 |
| `step` | 한 row의 바이트 크기 |
| `data` | 실제 픽셀 데이터 |

#### encoding 주의
- OpenCV는 보통 **BGR**을 사용
- ROS 이미지가 `rgb8`이면 변환 필요
- 흑백은 `mono8`
- depth는 `16UC1`, `32FC1` 등이 흔함

잘못된 encoding 해석은 색상 반전/깨짐의 원인.

### 2.3 sensor_msgs/msg/CameraInfo

카메라 내부 파라미터/왜곡 계수/정렬 정보.
- `k`: 3x3 intrinsic matrix
- `d`: distortion coefficients
- `r`: rectification matrix
- `p`: projection matrix
- `distortion_model`: plumb_bob 등

Day 5 캘리브레이션 결과가 ROS2에서는 CameraInfo로 연결된다.

### 2.4 cv_bridge

`cv_bridge`는 ROS Image 메시지와 OpenCV 이미지를 변환한다.

```python
from cv_bridge import CvBridge
bridge = CvBridge()

cv_img = bridge.imgmsg_to_cv2(msg, desired_encoding='bgr8')
msg2 = bridge.cv2_to_imgmsg(cv_img, encoding='bgr8')
```

왜 필요한가?
- ROS 메시지는 네트워크/토픽 전달용
- OpenCV 함수는 ndarray 입력이 필요
- 두 세계를 연결하는 어댑터

### 2.5 카메라 드라이버

USB 카메라: 보통 `usb_cam`, `v4l2_camera` 패키지 사용.
RTSP/IP 카메라: GStreamer 기반 파이프라인 또는 전용 드라이버 사용.

ROS2 패키지 설치 예(환경에 따라):
```bash
sudo apt install ros-humble-usb-cam
```

실행 예:
```bash
ros2 run usb_cam usb_cam_node_exe
```

토픽 확인:
```bash
ros2 topic list
ros2 topic echo /camera_info --once
ros2 topic hz /image_raw
```

### 2.6 시각화 도구

- `rqt_image_view`: 이미지 토픽 보기 쉬움
- RViz2: Image 디스플레이 추가
- `ros2 topic hz`: 프레임레이트 확인

---

## 3. 기초 이론을 이해하기 위한 예제 및 실습

### 3.1 카메라 노드 실행

#### 예제 3-1: usb_cam 실행
```bash
source /opt/ros/humble/setup.bash
ros2 run usb_cam usb_cam_node_exe
```

다른 터미널:
```bash
ros2 topic list
ros2 topic info /image_raw
ros2 topic hz /image_raw
```

#### 예제 3-2: 이미지 보기
```bash
ros2 run rqt_image_view rqt_image_view
```
또는
```bash
rviz2
```

### 3.2 Image 구독 노드

#### 예제 3-3: 단순 구독
```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge

class ImageSub(Node):
    def __init__(self):
        super().__init__('image_sub')
        self.bridge = CvBridge()
        self.sub = self.create_subscription(Image, '/image_raw', self.cb, 10)

    def cb(self, msg):
        frame = self.bridge.imgmsg_to_cv2(msg, desired_encoding='bgr8')
        h, w = frame.shape[:2]
        self.get_logger().info(f'frame {w}x{h} encoding={msg.encoding}')

def main():
    rclpy.init(); node = ImageSub(); rclpy.spin(node)
    node.destroy_node(); rclpy.shutdown()
```

### 3.3 처리 후 재발행

#### 예제 3-4: Canny edge 노드
```python
import rclpy
import cv2
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge

class EdgeNode(Node):
    def __init__(self):
        super().__init__('edge_node')
        self.bridge = CvBridge()
        self.sub = self.create_subscription(Image, '/image_raw', self.cb, 10)
        self.pub = self.create_publisher(Image, '/vision/edge', 10)

    def cb(self, msg):
        frame = self.bridge.imgmsg_to_cv2(msg, desired_encoding='bgr8')
        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
        edges = cv2.Canny(gray, 50, 150)
        edge_bgr = cv2.cvtColor(edges, cv2.COLOR_GRAY2BGR)
        out = self.bridge.cv2_to_imgmsg(edge_bgr, encoding='bgr8')
        out.header = msg.header  # timestamp/frame_id 유지
        self.pub.publish(out)

def main():
    rclpy.init(); node = EdgeNode(); rclpy.spin(node)
    node.destroy_node(); rclpy.shutdown()
```

**확인 포인트**: `out.header = msg.header`로 시간/프레임 정보 유지.

### 3.4 파라미터 적용

#### 예제 3-5: threshold 파라미터
```python
self.declare_parameter('canny_low', 50)
self.declare_parameter('canny_high', 150)
low = self.get_parameter('canny_low').value
high = self.get_parameter('canny_high').value
edges = cv2.Canny(gray, int(low), int(high))
```

---

## 4. 심화 이론 및 예제

### 4.1 image_transport / compressed image

원본 이미지는 용량이 크다.
- 640x480 RGB = 약 0.9MB/프레임
- 30fps면 약 27MB/s (압축 전)

`image_transport`는 raw/compressed/theora 등 전송 플러그인을 추상화한다.
압축 토픽 예: `/image_raw/compressed`

실무 팁:
- 로봇 내부 고속 연결: raw 가능
- 네트워크 대역폭 제한: compressed 사용
- 비전 알고리즘 정확도에 영향 줄 수 있으므로 검사 전 압축은 신중히

### 4.2 QoS 이슈

카메라 노드와 구독 노드 QoS가 맞지 않으면 영상이 안 들어올 수 있다.
증상:
- `ros2 topic list`에는 보임
- `ros2 topic hz`는 보임
- 내 노드는 콜백이 안 됨

해결: publisher/subscriber QoS 호환성 확인. `sensor_data_qos`를 사용하는 경우가 많다.

#### 예제 4-1: sensor data QoS
```python
from rclpy.qos import qos_profile_sensor_data
self.sub = self.create_subscription(Image, '/image_raw', self.cb, qos_profile_sensor_data)
```

### 4.3 frame_id와 timestamp

- `frame_id`: 이미지가 어떤 카메라 좌표계에 속하는지
- `stamp`: 언제 찍혔는지

중요한 이유:
- 로봇 좌표 변환(TF)에서 시간 정합 필요
- 지연 분석 가능
- 여러 센서 동기화 기반

#### 예제 4-2: 지연 측정
```python
from rclpy.time import Time

def cb(self, msg):
    now = self.get_clock().now()
    msg_time = Time.from_msg(msg.header.stamp)
    latency_ms = (now - msg_time).nanoseconds / 1e6
    self.get_logger().info(f'latency={latency_ms:.1f} ms')
```

### 4.4 CameraInfo 활용

비전 노드에서 픽셀->실좌표 변환, undistort, 3D 처리 시 CameraInfo가 필요.
```python
self.create_subscription(CameraInfo, '/camera/camera_info', self.info_cb, 10)
```
`K`, `D`를 받아 OpenCV undistort에 사용 가능.

### 4.5 성능 고려

| 병목 | 증상 | 대응 |
|---|---|---|
| 큰 해상도 | FPS 저하 | resize/ROI |
| 복사 과다 | CPU 사용률 증가 | 불필요한 copy 제거 |
| 무거운 모델 | 지연 누적 | GPU/TensorRT, 프레임 스킵 |
| Python 콜백 과부하 | 큐 밀림 | QoS depth 1, 처리 분리 |
| 디스크 저장 | 프레임 드랍 | 비동기 저장, SSD, rosbag 설정 |

### 4.6 다중 카메라

```bash
ros2 run usb_cam usb_cam_node_exe --ros-args -r __ns:=/cam1
ros2 run usb_cam usb_cam_node_exe --ros-args -r __ns:=/cam2
```
토픽: `/cam1/image_raw`, `/cam2/image_raw`
주의: device path(`/dev/video0`)도 다르게 지정해야 함.

---

## 5. 이해 확인을 위한 기초 문제

**Q1.** `cv_bridge.imgmsg_to_cv2()`의 역할은?  
- 정답: ROS Image 메시지를 OpenCV가 처리할 수 있는 ndarray(OpenCV 이미지)로 변환한다.

**Q2.** ROS Image 메시지의 `encoding`이 의미하는 것은?  
- 정답: 픽셀 데이터의 채널/비트 형식(예: bgr8, rgb8, mono8).

**Q3.** OpenCV 기본 컬러 순서와 ROS에서 흔한 RGB 표현의 차이는?  
- 정답: OpenCV는 BGR, RGB는 채널 순서가 반대다. encoding 확인/변환이 필요하다.

**Q4.** `header.frame_id`는 무엇을 나타내는가?  
- 정답: 해당 센서 데이터가 기준하는 좌표계 이름.

**Q5.** `ros2 topic hz /image_raw`로 확인할 수 있는 것은?  
- 정답: 해당 토픽의 메시지 발행 주기(대략 FPS).

**Q6.** 카메라 드라이버 노드의 역할은?  
- 정답: 카메라 하드웨어에서 프레임을 읽어 ROS2 토픽으로 발행한다.

**Q7.** 처리된 이미지를 다시 발행할 때 header를 유지하는 이유는?  
- 정답: 원본 촬영 시각과 좌표계 정보를 보존해 동기화/TF/디버깅에 활용하기 위해.

**Q8.** `rqt_image_view`의 용도는?  
- 정답: 이미지 토픽을 GUI로 확인.

**Q9.** CameraInfo의 K 행렬에는 어떤 정보가 들어있는가?  
- 정답: 카메라 내부 파라미터(fx, fy, cx, cy).

**Q10.** 이미지 구독 콜백에서 OpenCV 처리 후 publish하는 구조를 무엇이라 볼 수 있는가?  
- 정답: 영상 처리 파이프라인 노드(구독-변환-처리-발행).

---

## 6. 심화 이해를 확인하기 위한 문제

**Q1.** 이미지 토픽이 보이는데 내 노드 콜백이 호출되지 않는 대표 원인은?  
- 정답: QoS 비호환, 토픽명/타입 불일치, executor 미동작, 콜백 예외 등. 특히 sensor QoS 불일치가 흔하다.

**Q2.** `depth` 이미지를 `bgr8`로 변환하려고 하면 왜 문제가 되는가?  
- 정답: depth는 보통 16UC1/32FC1 단일 채널 수치 데이터이며 컬러 8비트 BGR과 표현 방식이 다르다. 적절한 encoding으로 처리해야 한다.

**Q3.** 압축 이미지 전송의 장단점은?  
- 정답: 장점은 대역폭 절감. 단점은 CPU 사용 증가, 압축 손실로 검사 정확도 영향 가능, 지연 특성 변화.

**Q4.** 카메라 latency를 줄이기 위한 방법 3가지는?  
- 정답: 해상도 축소, QoS depth 1, 처리 최적화/GPU, 불필요 복사 제거, 네트워크 대역폭 확보.

**Q5.** `frame_id`가 잘못되면 어떤 문제가 생기는가?  
- 정답: TF 변환이 잘못되어 로봇 좌표계 정합, 시각화, 3D 위치 계산이 틀어질 수 있다.

**Q6.** 다중 카메라를 같은 노드 코드로 운영할 때 필요한 ROS2 기능은?  
- 정답: namespace, remap, parameter(디바이스 경로/토픽명 분리).

**Q7.** 고해상도 이미지를 그대로 딥러닝 노드에 전달할 때 고려할 점은?  
- 정답: 추론 시간, GPU 메모리, 전송 대역폭, 필요 시 resize/ROI, 비동기 파이프라인.

**Q8.** CameraInfo 없이도 가능한 비전 작업과 불가능/어려운 작업을 구분하시오.  
- 정답: 가능: 단순 색검출/라벨 유무/2D 픽셀 카운팅. 어려움: 왜곡 보정 정밀측정, 픽셀-실좌표 변환, 3D 위치 추정.

**Q9.** `msg.header.stamp`를 현재 시간으로 덮어쓰면 안 되는 이유는?  
- 정답: 실제 촬영 시각 정보가 사라져 센서 동기화/지연 계산/TF 조회가 부정확해진다.

**Q10.** 실시간 검사에서 프레임을 모두 처리하지 않고 드랍하는 전략이 합리적인 경우는?  
- 정답: 처리 속도가 카메라 FPS를 못 따라가고 최신 프레임 판단이 더 중요한 경우. 단, 누락 허용 여부는 검사 정책에 따라 결정.

---

## 7. 실무에서 많이 사용되는 문제들과 정답

### 7.1 카메라 연결

**P1. 문제:** `/image_raw` 토픽이 안 보인다.  
- **원인:** 카메라 드라이버 미실행, 장치 인식 실패.
- **해결:** `ls /dev/video*`, 드라이버 노드 실행, 권한/케이블 확인.

**P2. 문제:** 카메라는 열리는데 영상이 검게 나온다.  
- **원인:** 노출/렌즈 캡/조명 문제.
- **해결:** 카메라 설정, 렌즈 캡/초점 확인, 조명 확인.

**P3. 문제:** 여러 카메라 중 엉뚱한 카메라가 열린다.  
- **원인:** `/dev/video0` 인덱스 고정 가정.
- **해결:** 고정 device path/by-id 사용, 파라미터화.

### 7.2 변환/색상

**P4. 문제:** 영상 색이 파랗다.  
- **원인:** RGB/BGR 인코딩 해석 오류.
- **해결:** `desired_encoding='bgr8'` 또는 변환 확인.

**P5. 문제:** `cv_bridge` 변환 예외가 발생한다.  
- **원인:** encoding mismatch.
- **해결:** `msg.encoding` 로그 출력, 맞는 encoding 지정.

**P6. 문제:** depth 시각화가 이상하다.  
- **원인:** 16UC1을 컬러처럼 처리.
- **해결:** dtype/encoding 확인, normalize 후 시각화 전용 변환.

### 7.3 성능/운영

**P7. 문제:** FPS가 점점 떨어진다.  
- **원인:** 처리 지연 누적, 로그/저장 과다.
- **해결:** 처리 시간 측정, 큐 depth 축소, 저장 비동기화.

**P8. 문제:** rqt에서는 보이는데 내 노드는 못 받는다.  
- **원인:** QoS 불일치.
- **해결:** `qos_profile_sensor_data` 적용.

**P9. 문제:** 네트워크 원격에서 영상이 끊긴다.  
- **원인:** 대역폭 부족.
- **해결:** compressed 전송, 해상도/FPS 조정.

**P10. 문제:** 결과 영상은 나오는데 로봇 좌표 변환이 틀린다.  
- **원인:** frame_id/timestamp/CameraInfo 미사용.
- **해결:** header 유지, TF/CameraInfo 연계.

---

## 8. 실습 과제 (당일 제출용)

### 과제 A (기초)
`/image_raw`를 구독해 grayscale 변환 후 `/vision/gray`로 publish하는 노드 작성.

### 과제 B (응용)
Canny 또는 threshold 노드를 만들고 `low/high/threshold`를 ROS2 파라미터로 조절 가능하게 하라.

### 과제 C (종합)
카메라 입력을 받아 결함 마스크(또는 색상 마스크)를 생성하고, 원본/마스크/오버레이를 각각 토픽으로 publish하라. `ros2 topic hz`와 처리 지연(ms)을 기록하라.

---

## 9. 다음 시간 예고

**Day 12 — TF2 · 센서 시각화 · rosbag2 (모듈 B 종합)**
- 좌표계 변환(TF2) 기초
- camera_link/base_link/world 개념
- rosbag2로 데이터 기록/재생
- **모듈 B 종합 평가**
