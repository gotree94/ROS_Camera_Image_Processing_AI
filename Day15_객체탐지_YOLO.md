# Day 15 — 객체 탐지(Object Detection) & YOLO

> **3주차 3일차** | 총 학습시간 **11시간** (이론 4.5h / 실습 5.5h / 복습·평가 1h)  
> **핵심 목표**: 이미지 분류를 넘어 “어디에 무엇이 있는지” 찾는 객체 탐지(Object Detection)를 이해하고, YOLO를 이용해 데이터 준비-라벨링-학습-추론-평가까지 수행한다.

---

## 0. 오늘의 학습 목표

1. 분류(Classification), 탐지(Detection), 분할(Segmentation)의 차이를 설명할 수 있다.
2. Bounding Box, IoU, Precision/Recall, mAP의 의미를 설명할 수 있다.
3. YOLO의 기본 아이디어(한 번에 위치+클래스 예측)와 출력 구조를 설명할 수 있다.
4. YOLO 데이터셋 포맷(images/labels, yaml)을 준비할 수 있다.
5. Ultralytics YOLO로 학습/검증/추론을 수행할 수 있다.
6. 산업 현장에서 탐지 모델의 오탐/미탐 원인을 분석하고 개선 방향을 제시할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–09:30 (0.5h) | 복습 | Day 14 분류/전이학습/지표 |
| 09:30–11:10 (1.7h) | 기초 이론 | 탐지 개념, bbox/IoU/NMS/mAP |
| 11:10–12:30 (1.3h) | 기초 실습 | 라벨링 도구/YOLO 포맷/데이터셋 구성 |
| 12:30–13:20 | 점심 | |
| 13:20–15:00 (1.7h) | 기초 실습 | YOLO 추론, 결과 해석, 시각화 |
| 15:00–16:20 (1.3h) | 기초 실습 | YOLO 학습(소규모 데이터셋) |
| 16:20–16:30 | 휴식 | |
| 16:30–18:00 (1.5h) | 심화 이론+예제 | Anchor/Head 개념, 증강, 하이퍼파라미터, 평가 리포트 |
| 18:00–20:00 (2.0h) | 종합 실습 | 부품/결함 탐지 미니 프로젝트 |
| 20:00–21:00 (1.0h) | 평가/정리 | 기초·심화·실무 문제 풀이 및 해설 |

---

## 2. 기초 이론

### 2.1 분류 vs 탐지 vs 분할

| 작업 | 질문 | 출력 |
|---|---|---|
| Classification | 이 이미지에 뭐가 있나? | 클래스 |
| Object Detection | 어디에 뭐가 있나? | 클래스 + bbox |
| Segmentation | 어떤 픽셀이 무엇인가? | 픽셀 마스크 |

예:
- 분류: “이 제품은 NG다”
- 탐지: “이 위치에 스크래치가 있다”
- 분할: “이 픽셀 영역이 스크래치다”

산업에서 탐지는 “불량 종류 + 위치”가 동시에 필요할 때 유용하다.

### 2.2 Bounding Box

바운딩 박스는 객체를 감싸는 사각형.
표현 방식:
- `(x1, y1, x2, y2)` : 좌상단/우하단
- `(cx, cy, w, h)` : 중심, 너비, 높이

YOLO 라벨 포맷(정규화):
```
class_id cx cy w h
```
- `cx,cy,w,h`는 이미지 크기로 나눈 0~1 값
- 예: `0 0.512 0.433 0.120 0.204`

### 2.3 IoU (Intersection over Union)

IoU는 예측 박스와 정답 박스가 얼마나 겹치는지 측정한다.
```
IoU = 교집합 면적 / 합집합 면적
```

- IoU=1.0: 완벽히 일치
- IoU=0.0: 전혀 안 겹침
- 보통 IoU >= 0.5를 TP 후보 기준으로 사용(평가 방식에 따라 다름)

### 2.4 Precision / Recall / mAP

탐지에서는 클래스뿐 아니라 위치(IoU)도 맞아야 한다.

- **TP**: 올바른 클래스, IoU 충분
- **FP**: 잘못된 탐지(없는 것을 탐지, 위치/클래스 오류)
- **FN**: 실제 객체를 놓침

Precision = TP/(TP+FP)  
Recall = TP/(TP+FN)

#### mAP
mAP(mean Average Precision)는 클래스별 AP의 평균.
- `mAP@0.5`: IoU 0.5 기준
- `mAP@0.5:0.95`: IoU 0.5~0.95를 다양하게 평가(더 엄격)

실무 해석:
- Precision 낮음: 오탐 많음
- Recall 낮음: 미탐 많음

### 2.5 NMS (Non-Maximum Suppression)

모델이 같은 객체에 박스를 여러 개 예측할 수 있다. NMS는 겹치는 박스 중 점수가 가장 높은 것만 남긴다.

절차:
1. confidence 높은 박스 선택
2. 그 박스와 IoU가 큰 다른 박스 제거
3. 반복

NMS 임계값이 너무 낮으면 필요한 박스도 지워질 수 있고, 너무 높으면 중복 박스가 남는다.

### 2.6 YOLO의 기본 아이디어

YOLO(You Only Look Once)는 이미지를 한 번 보고 객체의 클래스와 위치를 동시에 예측하는 1-stage detector.

장점:
- 빠름(실시간에 유리)
- 엔드투엔드 사용 쉬움
- 생태계(라벨링, 학습, export) 성숙

산업 응용:
- 부품 탐지/개수
- 결함 위치 검출
- 작업자 안전장비 탐지
- 포장 불량 탐지

---

## 3. 기초 이론을 이해하기 위한 예제 및 실습

### 3.1 데이터셋 구조

#### 예제 3-1: YOLO 폴더 구조
```
dataset/
  images/
    train/
    val/
  labels/
    train/
    val/
data.yaml
```

`data.yaml`
```yaml
path: dataset
train: images/train
val: images/val
names:
  0: ok_part
  1: scratch
```

### 3.2 라벨링

#### 예제 3-2: 라벨 파일
`images/train/img001.jpg`에 대응하는 `labels/train/img001.txt`
```
1 0.514 0.402 0.183 0.095
0 0.300 0.700 0.200 0.150
```

라벨링 도구:
- LabelImg
- Roboflow
- CVAT
- Label Studio

실습 팁:
- 클래스 정의를 먼저 고정
- 애매한 경계 샘플 기준 문서화
- bbox를 객체에 너무 크게/작게 주지 않기

### 3.3 설치/추론

#### 예제 3-3: Ultralytics 설치
```bash
pip install ultralytics
```

#### 예제 3-4: 사전학습 모델 추론
```python
from ultralytics import YOLO

model = YOLO('yolov8n.pt')  # nano 모델
results = model('sample.jpg')
for r in results:
    r.show()
    r.save(filename='pred.jpg')
    print(r.boxes)
```

#### 예제 3-5: Python 결과 해석
```python
from ultralytics import YOLO
model = YOLO('yolov8n.pt')
r = model('sample.jpg')[0]
for box in r.boxes:
    cls = int(box.cls[0])
    conf = float(box.conf[0])
    x1,y1,x2,y2 = box.xyxy[0].tolist()
    print(cls, conf, x1,y1,x2,y2)
```

### 3.4 학습

#### 예제 3-6: 학습
```python
from ultralytics import YOLO

model = YOLO('yolov8n.pt')
model.train(
    data='data.yaml',
    epochs=50,
    imgsz=640,
    batch=16,
    device=0  # CPU면 'cpu'
)
```

#### 예제 3-7: 검증/예측
```python
from ultralytics import YOLO
model = YOLO('runs/detect/train/weights/best.pt')
model.val(data='data.yaml')
model.predict(source='dataset/images/val', save=True, conf=0.25)
```

### 3.5 웹캠 추론

#### 예제 3-8
```python
from ultralytics import YOLO
model = YOLO('yolov8n.pt')
model.predict(source=0, show=True, conf=0.4)
```

---

## 4. 심화 이론 및 예제

### 4.1 데이터 품질이 성능을 좌우한다

모델보다 데이터 문제가 더 큰 경우가 많다.
- 클래스 불균형
- 라벨 위치 부정확
- 클래스 정의 모호
- 학습/실사용 환경 차이

#### 예제 4-1: 라벨 점검
```python
from pathlib import Path

for p in Path('dataset/labels/train').glob('*.txt'):
    for line in p.read_text().strip().splitlines():
        cls, cx, cy, w, h = line.split()
        vals = list(map(float, [cx,cy,w,h]))
        assert all(0 <= v <= 1 for v in vals), (p, line)
```

### 4.2 하이퍼파라미터와 설정

| 항목 | 영향 |
|---|---|
| imgsz | 크면 작은 객체 유리, 느림 |
| batch | 학습 안정성/메모리 |
| epochs | 과소/과적합 |
| conf | 탐지 임계값 |
| iou | NMS 중복 제거 기준 |

작은 결함 탐지:
- imgsz 증가
- crop/타일링
- 고해상도 데이터
- 작은 객체 중심 증강

### 4.3 결과 분석

#### 예제 4-2: 오탐/미탐 확인
```python
from ultralytics import YOLO
model = YOLO('runs/detect/train/weights/best.pt')
metrics = model.val(data='data.yaml')
print(metrics.box.map50)
print(metrics.box.map)
```

오탐이 많으면:
- conf threshold 상향
- 배경/유사 패턴 negative 데이터 추가
- 라벨 기준 정리

미탐이 많으면:
- 데이터 추가
- imgsz 증가
- 학습 epoch/증강 조정
- 클래스 불균형 보정

### 4.4 산업 데이터셋 전략

- 정상만 많은 현장: 결함 합성/수집 전략 필요
- 제품별로 클래스/모델 분리 고려
- 학습 데이터는 라인/카메라/조명 조건 대표성 가져야 함
- test 셋은 실제 운영과 유사하게 분리

### 4.5 탐지 후 후처리

탐지 결과를 바로 쓰지 말고 업무 규칙을 적용할 수 있다.
- ROI 밖 박스 무시
- 최소 크기 이하 무시
- 특정 클래스만 알람
- 연속 프레임 다수 탐지 시 확정

```python
# 예: conf/면적 필터
for box in r.boxes:
    x1,y1,x2,y2 = box.xyxy[0].tolist()
    area = (x2-x1)*(y2-y1)
    conf = float(box.conf[0])
    if conf > 0.5 and area > 500:
        pass
```

### 4.6 분류 vs 탐지 선택

| 상황 | 선택 |
|---|---|
| 이미지 전체가 정상/불량 | 분류 |
| 결함 위치가 중요 | 탐지/분할 |
| 결함 개수 세기 | 탐지 |
| 픽셀 단위 면적 필요 | 분할 |

---

## 5. 이해 확인을 위한 기초 문제

**Q1.** 객체 탐지의 출력은 분류와 무엇이 다른가?  
- 정답: 탐지는 클래스뿐 아니라 객체 위치(bounding box)를 함께 출력한다.

**Q2.** IoU는 무엇을 의미하는가?  
- 정답: 예측 박스와 정답 박스의 교집합/합집합 비율.

**Q3.** YOLO 라벨 포맷의 5개 값은?  
- 정답: `class_id cx cy w h` (좌표/크기 정규화).

**Q4.** NMS의 목적은?  
- 정답: 같은 객체에 대한 중복 박스들을 제거하고 가장 적절한 박스를 남긴다.

**Q5.** mAP@0.5의 의미는?  
- 정답: IoU 0.5 기준으로 계산한 평균 정밀도.

**Q6.** Precision이 낮다는 것은 무엇을 의미하는가?  
- 정답: 탐지한 것 중 오탐(FP)이 많다.

**Q7.** Recall이 낮다는 것은 무엇을 의미하는가?  
- 정답: 실제 객체를 많이 놓쳤다(FN 많음).

**Q8.** `conf` 임계값을 높이면 보통 어떤 변화가 생기는가?  
- 정답: 오탐은 줄 수 있지만 미탐이 늘 수 있다.

**Q9.** YOLO 데이터셋에서 images와 labels 파일 이름이 중요한 이유는?  
- 정답: 이미지와 라벨이 파일명으로 매칭되기 때문.

**Q10.** 산업 검사에서 작은 결함 탐지가 어려운 이유 하나는?  
- 정답: 객체가 작아 특징이 약하고 다운샘플링 과정에서 정보가 손실되기 쉽다.

---

## 6. 심화 이해를 확인하기 위한 문제

**Q1.** mAP가 높아도 현장 성능이 낮을 수 있는 이유는?  
- 정답: 학습/평가 데이터가 현장 조명·배경·카메라·제품 변형을 충분히 반영하지 못했을 수 있다.

**Q2.** bbox 라벨이 일관되지 않게 크거나 작게 달리면 어떤 영향이 있는가?  
- 정답: 모델이 위치 기준을 혼란스럽게 학습해 IoU/mAP가 떨어지고 탐지 경계가 불안정해진다.

**Q3.** conf를 낮춰 recall을 올릴 때 반드시 함께 봐야 할 지표는?  
- 정답: precision/오탐률. 미탐은 줄지만 오탐이 급증할 수 있다.

**Q4.** 작은 객체 탐지 성능을 높이는 방법 3가지는?  
- 정답: imgsz 증가, 고해상도 crop/tiling, 작은 객체 데이터 보강, 적절한 augmentation, 작은 객체에 맞는 모델/설정.

**Q5.** data leakage가 탐지 데이터셋에서도 생길 수 있는가? 예를 들어 설명하시오.  
- 정답: 가능. 연속 프레임을 무작위로 train/val에 섞으면 거의 동일한 장면이 양쪽에 들어가 성능이 과대평가된다.

**Q6.** 클래스 정의를 "불량" 하나로 뭉뚱그릴 때의 장단점은?  
- 정답: 장점은 라벨링 단순. 단점은 불량 유형별 원인 분석/후처리/개선이 어렵고 성능 저하 가능.

**Q7.** NMS가 다중 객체가 밀집한 경우 문제를 일으킬 수 있는 이유는?  
- 정답: 가까운 객체 박스를 중복으로 보고 하나를 제거해 미탐이 발생할 수 있다.

**Q8.** YOLO를 ROS2 노드에 넣을 때 고려할 사항 2가지는?  
- 정답: 추론 지연(ms), GPU/CPU 자원, 입력 토픽 QoS, 결과 메시지 형식, frame_id/timestamp 유지.

**Q9.** 탐지 결과를 산업 제어에 바로 쓰면 위험한 이유는?  
- 정답: 일시적 오탐/미탐이 설비 오동작으로 이어질 수 있다. 신뢰도 임계값, 연속 프레임 확인, ROI 제한 필요.

**Q10.** 검출 박스가 맞는데 클래스가 자주 틀릴 때 우선 점검할 것은?  
- 정답: 클래스 정의 모호성, 라벨 오류, 클래스 불균형, 유사 클래스 간 데이터 부족.

---

## 7. 실무에서 많이 사용되는 문제들과 정답

### 7.1 데이터/라벨

**P1. 문제:** 모델이 배경의 반사광을 결함으로 탐지한다.  
- **원인:** 유사한 배경 negative 데이터 부족.
- **해결:** 반사광 샘플 추가, 조명 개선, conf 상향, hard negative mining.

**P2. 문제:** 라벨 형식 오류로 학습이 실패한다.  
- **원인:** 좌표 범위 초과/클래스 번호 오류/파일 매칭 오류.
- **해결:** 라벨 검증 스크립트 실행, 클래스 수와 yaml 일치 확인.

**P3. 문제:** 박스가 객체보다 너무 커서 위치가 부정확하다.  
- **원인:** 라벨 품질 문제.
- **해결:** 라벨링 가이드 재정의, 샘플 리뷰.

### 7.2 학습/추론

**P4. 문제:** mAP가 낮다.  
- **원인:** 데이터 부족, 라벨 노이즈, 모델/설정 부적합.
- **해결:** 데이터 품질 점검, epochs/imgsz 조정, 사전학습 모델 변경.

**P5. 문제:** GPU 메모리 부족.  
- **원인:** imgsz/batch 과다.
- **해결:** batch 축소, imgsz 축소, 작은 모델(yolov8n/s).

**P6. 문제:** 실시간 추론이 느리다.  
- **원인:** 큰 모델/큰 입력.
- **해결:** 경량 모델, TensorRT/ONNX, ROI, 프레임 스킵.

### 7.3 운영

**P7. 문제:** 학습 때는 잘 됐는데 현장에서 미탐이 많다.  
- **원인:** 도메인 차이.
- **해결:** 현장 데이터 추가, 조명 고정, 재학습.

**P8. 문제:** 같은 물체를 여러 개로 중복 탐지한다.  
- **원인:** NMS 설정/모델 출력 중복.
- **해결:** NMS IoU/conf 조정, 후처리 병합.

**P9. 문제:** 결함은 찾는데 위치가 흔들린다.  
- **원인:** 프레임별 노이즈.
- **해결:** tracking/temporal smoothing, 조명 안정화.

**P10. 문제:** 새 제품 추가 시 모델이 엉뚱하게 탐지한다.  
- **원인:** 학습 클래스 범위 밖.
- **해결:** 제품별 모델/데이터셋 분리 또는 클래스 확장 후 재학습.

---

## 8. 실습 과제 (당일 제출용)

### 과제 A (기초)
YOLO 사전학습 모델로 샘플 이미지 5장을 추론하고 결과를 저장하라.

### 과제 B (응용)
소규모 커스텀 데이터셋(2클래스 이상)으로 YOLO를 학습하고 `mAP@0.5`를 확인하라.

### 과제 C (종합)
오탐/미탐 사례를 각각 2개 이상 캡처하고 원인과 개선안(conf, 데이터, 라벨, 조명)을 보고서로 작성하라.

---

## 9. 다음 시간 예고

**Day 16 — 세그멘테이션·이상탐지·포즈(고급 비전)**
- Semantic/Instance segmentation
- 불량 영역 마스크와 픽셀 단위 평가
- 산업 이상탐지(Anomaly Detection) 개념
- 6D pose/로봇 픽킹 연결 개념
