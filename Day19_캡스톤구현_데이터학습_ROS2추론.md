# Day 19 — 캡스톤 구현: 데이터 수집 → 학습 → ROS2 추론

> **4주차 2일차** | 총 학습시간 **11시간** (이론 2.5h / 실습 7.5h / 복습·평가 1h)  
> **핵심 목표**: Day 1~18에서 배운 내용을 통합하여, 실제(또는 모사) 공정 데이터를 수집·라벨링·학습하고 ROS2 노드로 추론·판정·시각화·로깅까지 end-to-end 파이프라인을 완성한다.

---

## 0. 오늘의 학습 목표

1. 데이터 수집 계획을 세우고 일관된 라벨링/분할(trian/val/test)을 수행할 수 있다.
2. 학습-평가 파이프라인을 스크립트화하고 실험을 재현할 수 있다.
3. 학습한 모델을 ROS2 추론 노드에 통합할 수 있다.
4. 추론 결과를 시각화(bbox/mask)하고 판정 로직으로 OK/NG/REVIEW를 출력할 수 있다.
5. 결과/이미지/지연을 로깅하고 성능을 측정할 수 있다.
6. 캡스톤 결과를 보고서로 정리할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–09:30 (0.5h) | 복습 | Day 18 설계서 확인, 캡스톤 목표 정렬 |
| 09:30–11:00 (1.5h) | 실습 | 데이터 수집/정리/라벨링/분할 |
| 11:00–12:30 (1.5h) | 실습 | 학습 스크립트 작성/실행(또는 기존 모델 준비) |
| 12:30–13:20 | 점심 | |
| 13:20–14:40 (1.3h) | 실습 | 평가(지표/혼동행렬/오분류 분석) |
| 14:40–16:10 (1.5h) | 실습 | ROS2 추론 노드 작성/연결 |
| 16:10–16:20 | 휴식 | |
| 16:20–18:20 (2.0h) | 실습 | 판정 로직 + 시각화 + 로깅 + 측정 |
| 18:20–20:00 (1.7h) | 실습 | 통합 테스트 및 문제 수정 |
| 20:00–21:00 (1.0h) | 정리 | 결과 보고서 작성, 질의응답 |

---

## 2. 기초 이론

### 2.1 캡스톤 목표 정의

오늘의 결과물(Definition of Done):
- [ ] 데이터셋(또는 대체 데이터) 준비 및 분할 완료
- [ ] 모델 학습 및 평가 지표 산출
- [ ] ROS2 추론 노드 동작
- [ ] 시각화 결과 이미지
- [ ] 판정 로직(OK/NG/REVIEW) 동작
- [ ] 로그(이미지/결과/지연)
- [ ] 결과 보고서

### 2.2 데이터 수집/라벨링 원칙

- 클래스 정의 고정, 애매한 케이스 기준 문서화
- train/val/test는 제품/세션 단위로 분리(프레임 단위 누출 방지)
- 현장 조건(조명/각도/거리) 반영
- 결함 최소 크기가 충분한 픽셀로 보이도록 촬영

### 2.3 학습 재현성

- random seed 고정
- 하이퍼파라미터 기록(config)
- 데이터 분할 목록 저장
- 모델/전처리/클래스 맵 함께 저장

### 2.4 ROS2 통합 구조

```
[bag 또는 실제 카메라]
   -> camera_node(/image_raw)
   -> inference_node(전처리/모델/후처리)
   -> judge_node(판정 규칙)
   -> publish(/vision/result)
   -> logger_node(rosbag/CSV/이미지 저장)
```

### 2.5 판정 로직 설계

```text
if confidence < low_th: REVIEW
elif confidence >= high_th and rule_ok: NG or OK
else: REVIEW
```
+ ROI/면적/개수/연속 프레임 조건 추가.

### 2.6 성능 측정

- end-to-end latency
- 추론 latency
- FPS
- 오탐/미탐 수(샘플 기준)

---

## 3. 기초 이론을 이해하기 위한 예제 및 실습

### 3.1 데이터 분할 스크립트

#### 예제 3-1
```python
import random, shutil
from pathlib import Path

random.seed(42)
src = Path('raw/images')
all_imgs = sorted(src.glob('*.jpg'))
random.shuffle(all_imgs)

n = len(all_imgs)
train = all_imgs[:int(n*0.7)]
val = all_imgs[int(n*0.7):int(n*0.85)]
test = all_imgs[int(n*0.85):]

for name, files in [('train',train),('val',val),('test',test)]:
    out = Path('dataset/images')/name
    out.mkdir(parents=True, exist_ok=True)
    for f in files:
        shutil.copy(f, out/f.name)
print(len(train), len(val), len(test))
```

### 3.2 학습 설정 저장

#### 예제 3-2: config 저장
```python
import json
config = {
    'seed': 42,
    'model': 'resnet18',
    'epochs': 30,
    'lr': 1e-4,
    'batch': 16,
    'imgsz': 224,
    'classes': ['ok','ng']
}
with open('config.json','w',encoding='utf-8') as f:
    json.dump(config, f, ensure_ascii=False, indent=2)
```

### 3.3 ROS2 추론 노드(분류 예시)

#### 예제 3-3: inference_node.py
```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from std_msgs.msg import Float32MultiArray
from cv_bridge import CvBridge
import cv2, torch, torch.nn as nn
import numpy as np
from torchvision import transforms, models

class InferenceNode(Node):
    def __init__(self):
        super().__init__('inference_node')
        self.bridge = CvBridge()
        self.device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

        self.model = models.resnet18(weights=None)
        self.model.fc = nn.Linear(self.model.fc.in_features, 2)
        self.model.load_state_dict(torch.load('model.pth', map_location=self.device))
        self.model.to(self.device).eval()

        self.tf = transforms.Compose([
            transforms.ToPILImage(),
            transforms.Resize((224,224)),
            transforms.ToTensor(),
            transforms.Normalize([0.485,0.456,0.406],[0.229,0.224,0.225])
        ])

        self.sub = self.create_subscription(Image, '/camera/image_raw', self.cb, 10)
        self.pub = self.create_publisher(Float32MultiArray, '/vision/result', 10)
        self.get_logger().info('inference node ready')

    def cb(self, msg):
        img = self.bridge.imgmsg_to_cv2(msg, 'bgr8')
        rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
        x = self.tf(rgb).unsqueeze(0).to(self.device)
        with torch.no_grad():
            prob = torch.softmax(self.model(x), 1)[0]
        out = Float32MultiArray()
        out.data = [float(prob[0]), float(prob[1])]
        self.pub.publish(out)

def main():
    rclpy.init()
    node = InferenceNode()
    rclpy.spin(node)

if __name__ == '__main__':
    main()
```

### 3.4 판정 노드

#### 예제 3-4: judge_node.py
```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import Float32MultiArray, String

class JudgeNode(Node):
    def __init__(self):
        super().__init__('judge_node')
        self.sub = self.create_subscription(Float32MultiArray, '/vision/result', self.cb, 10)
        self.pub = self.create_publisher(String, '/vision/final', 10)
        self.low, self.high = 0.6, 0.85

    def cb(self, msg):
        p_ok, p_ng = msg.data
        if p_ng >= self.high:
            res = 'NG'
        elif p_ng < self.low:
            res = 'OK'
        else:
            res = 'REVIEW'
        self.pub.publish(String(data=res))

def main():
    rclpy.init(); node = JudgeNode(); rclpy.spin(node)
```

### 3.5 시각화 + 저장

#### 예제 3-5: 결과 오버레이
```python
import cv2
def draw_result(img, label, score):
    color = (0,0,255) if label=='NG' else (0,200,0)
    cv2.putText(img, f'{label} {score:.2f}', (20,40),
                cv2.FONT_HERSHEY_SIMPLEX, 1.0, color, 2)
    return img
```

---

## 4. 심화 이론 및 예제

### 4.1 end-to-end 지연 측정

#### 예제 4-1: 노드에서 latency 로깅
```python
import time
t0 = time.time()
# preprocess + infer + postprocess
latency = (time.time()-t0)*1000
self.get_logger().info(f'latency={latency:.1f}ms')
```

전체 지연은 노드 밖(획득~PLC)까지 합산해야 실제 takt time을 알 수 있다.

### 4.2 CSV 로깅

#### 예제 4-2
```python
import csv, os
def log_row(path, row, header=None):
    new = not os.path.exists(path)
    with open(path, 'a', newline='', encoding='utf-8') as f:
        w = csv.writer(f)
        if new and header:
            w.writerow(header)
        w.writerow(row)

log_row('results.csv', ['2026-04-20 10:00:01','p001','NG',0.93,42.1],
        header=['time','product','result','score','latency_ms'])
```

### 4.3 rosbag로 재현 데이터 저장

```bash
ros2 bag record /camera/image_raw /camera/camera_info /vision/result /vision/final
```

### 4.4 통합 테스트 시나리오

1. 정상 이미지 연속 -> OK
2. 불량 이미지 -> NG
3. 애매한 이미지 -> REVIEW
4. 카메라 끊김 -> 노드 에러/알람
5. 고부하 FPS -> latency 측정

### 4.5 캡스톤 보고서 구성

```
1. 문제 정의/공정 개요
2. 요구사항/KPI
3. 데이터 수집/라벨링
4. 모델/학습 설정
5. 평가 결과(혼동행렬/F1/latency)
6. ROS2 아키텍처/인터페이스
7. 판정 로직/시각화/로깅
8. 한계/개선 계획
9. 데모 방법
```

---

## 5. 이해 확인을 위한 기초 문제

**Q1.** train/val/test를 프레임 단위로 무작위 분할하면 안 되는 이유는?  
- 정답: 거의 같은 장면이 여러 셋에 들어가 data leakage로 성능이 과대평가될 수 있다.

**Q2.** 추론 노드에서 반드시 호출해야 하는 모드/컨텍스트는?  
- 정답: `model.eval()`, `torch.no_grad()`.

**Q3.** 판정에서 REVIEW 등급의 역할은?  
- 정답: 애매한 결과를 사람/재검으로 보내 오탐/미탐 리스크를 줄인다.

**Q4.** 로깅에 product_id, model_version, latency를 남기는 이유는?  
- 정답: 추적성/재현성/성능 분석/모델 책임 범위 확인.

**Q5.** end-to-end latency에 포함되는 요소는?  
- 정답: 획득, 전처리, 추론, 후처리, 통신, 판정/출력.

**Q6.** 학습 config를 저장하는 이유는?  
- 정답: 실험 재현성과 결과 해석/비교를 위해.

**Q7.** `/vision/result`와 `/vision/final`을 분리하는 장점은?  
- 정답: 원시 점수와 판정 결과를 분리해 디버깅/모니터링/정책 변경이 쉽다.

**Q8.** 모델 파일과 함께 저장해야 하는 것은?  
- 정답: 전처리 설정, 클래스 맵, 입력 크기, 정규화, 버전/메타데이터.

**Q9.** 오분류 분석은 왜 필요한가?  
- 정답: 라벨 오류/도메인 문제/모델 한계를 찾아 개선하기 위해.

**Q10.** 캡스톤에서 데모를 준비해야 하는 이유는?  
- 정답: 실제 동작을 보여주고 요구사항 충족 여부를 검증하기 위해.

---

## 6. 심화 이해를 확인하기 위한 문제

**Q1.** 학습 데이터는 충분한데 현장에서 성능이 낮다면 무엇부터 의심해야 하는가?  
- 정답: 학습/현장 도메인 차이(조명, 카메라, 거리, 배경, 제품 변형), 전처리 불일치.

**Q2.** 판정 로직을 모델 내부가 아니라 별도 노드로 두는 이유는?  
- 정답: 정책 변경/임계값 조정/재검 로직을 모델 재학습 없이 적용하고 책임을 분리하기 위해.

**Q3.** 추론 노드가 프레임을 놓치기 시작했을 때 점검할 것 3가지는?  
- 정답: 콜백 처리 시간, 큐/QoS, 전처리/추론 성능, GPU/CPU 자원, 로그 IO.

**Q4.** 오탐이 특정 제품에서만 발생한다. 접근 방법은?  
- 정답: 해당 제품 데이터 수집/분석, 제품별 임계값/모델 분리, 원인 패턴(반사/문자/형상) 제거.

**Q5.** 캡스톤에서 측정한 latency가 실제 라인과 다를 수 있는 이유는?  
- 정답: 카메라/통신/PLC/네트워크/부하 등 테스트 환경과 실제 환경 차이.

**Q6.** 모델 버전을 올렸는데 REVIEW가 급증했다. 무엇을 확인해야 하는가?  
- 정답: score 분포 변화, 전처리/클래스맵, 임계값, 학습 데이터/도메인 차이.

**Q7.** 배포 파이프라인에서 실패 시 안전한 동작을 설계하는 예를 제시하시오.  
- 정답: 카메라/추론 실패 시 라인 정지 또는 REVIEW/보류, 알람, 마지막 정상 상태 유지 등.

**Q8.** 작은 불량을 놓치는 문제를 데이터/모델/후처리 관점에서 각각 한 가지씩 제안하시오.  
- 정답: 데이터: 작은 결함 샘플/고해상도 crop 보강. 모델: 입력 해상도↑/경량 고해상도 모델. 후처리: 저임계 재검/면적 규칙.

**Q9.** 프로젝트 결과를 "재현 가능"하게 만들려면 무엇을 남겨야 하는가?  
- 정답: 데이터 분할 목록, config, seed, 코드 버전, 환경/라이브러리 버전, 모델/전처리 메타.

**Q10.** 캡스톤 결과를 현장 적용으로 확장할 때 가장 큰 추가 작업은?  
- 정답: 현장 데이터 수집/검증, 안전/통신 통합, 운영 모니터링/유지보수 체계, 문서화/교육.

---

## 7. 실무에서 많이 사용되는 문제들과 정답

### 7.1 데이터/학습

**P1. 문제:** 클래스별 데이터 수가 크게 다르다.  
- **원인:** 불량이 원래 적음.
- **해결:** class weight/재샘플링/데이터 보강, 지표는 recall/F1 중심.

**P2. 문제:** 학습이 재현되지 않는다(매번 결과 다름).  
- **원인:** seed/버전/분할 미고정.
- **해결:** seed/config/데이터 분할/환경 저장.

**P3. 문제:** 테스트 성능이 갑자기 너무 좋다.  
- **원인:** data leakage.
- **해결:** 분할 기준 재점검(제품/세션 단위).

### 7.2 ROS2 통합

**P4. 문제:** 노드는 뜨는데 결과가 안 나온다.  
- **원인:** 토픽명/타입/QoS 불일치, 모델 경로 오류.
- **해결:** `ros2 topic list/info`, 로그 확인, 경로/디바이스 점검.

**P5. 문제:** 영상 표시가 버벅인다.  
- **원인:** 디버그 imshow/저장이 메인 루프 방해.
- **해결:** 표시/저장 분리, 조건부 저장, 비동기/스레드.

**P6. 문제:** 메모리가 계속 증가한다.  
- **원인:** 이미지 버퍼/로그 누적.
- **해결:** 큐 제한, 주기적 정리, 저장 정책.

### 7.3 운영/보고

**P7. 문제:** 결과 보고서에 성능 근거가 부족하다.  
- **원인:** 지표/샘플/속도 기록 누락.
- **해결:** 혼동행렬/F1/latency/실패사례 포함.

**P8. 문제:** 데모에서만 잘 되고 반복 실행 시 실패한다.  
- **원인:** 환경 의존/초기화 문제.
- **해결:** 시작 절차 표준화, 헬스체크, 재연결 로직.

**P9. 문제:** 담당자가 바뀌면 운영이 어렵다.  
- **원인:** 문서/설정 관리 부재.
- **해결:** README/아키텍처/설정/트러블슈팅 문서화.

**P10. 문제:** 결과가 맞는지 확인할 방법이 없다.  
- **원인:** 검증/모니터링 부재.
- **해결:** golden test, 샘플 재검, 로그 대시보드.

---

## 8. 실습 과제 (당일 제출용)

### 과제 A (기초)
데이터 분할 스크립트를 실행하고 train/val/test 수량을 보고하라.

### 과제 B (응용)
학습 config와 모델/클래스맵/전처리 정보를 저장하는 패키징을 구현하라.

### 과제 C (종합)
ROS2 추론+판정+시각화+로깅 파이프라인을 완성하고, 샘플 20개에 대한 결과표와 latency를 제출하라.

---

## 9. 다음 시간 예고

**Day 20 — 최종 발표 · 전체 과정 종합 평가 (모듈 D 및 20일 최종)**
- 캡스톤 발표/데모
- 모듈 D 종합평가 + 20일 전체 최종 종합평가
- 취업/현장 적용 로드맵
