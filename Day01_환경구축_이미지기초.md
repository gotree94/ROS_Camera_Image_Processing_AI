# Day 1 — 오리엔테이션 · 개발환경 구축 · 이미지 기초

> **과정**: ROS·산업 자동화 특화 카메라 영상처리 & AI 실무 (20일 / 140시간)
> **1주차 1일차** | 총 학습시간 **11시간** (이론 4.5h / 실습 5.5h / 정리·평가 1h)
> **핵심 목표**: "이미지는 숫자 배열(ndarray)이다"를 몸으로 이해하고, 이후 모든 실습이 가능한 개발환경을 완성한다.

---

## 0. 오늘의 학습 목표 (Learning Objectives)

이 수업을 마치면 학습자는 다음을 할 수 있어야 한다.

1. 산업 비전(Machine Vision)이 공장 자동화에서 어떤 역할을 하는지 사례를 들어 설명할 수 있다.
2. Ubuntu/Docker 기반으로 Python + OpenCV + PyTorch가 동작하는 재현 가능한 개발환경을 구축할 수 있다.
3. NumPy 배열의 shape/dtype/인덱싱/슬라이싱/브로드캐스팅을 활용해 배열 연산 코드를 작성할 수 있다.
4. 이미지를 픽셀·채널·해상도·색공간 관점에서 설명하고, OpenCV로 읽고/보고/저장할 수 있다.
5. BGR과 RGB의 차이를 이해하고 색공간 변환을 수행할 수 있다.
6. ROI(관심영역)를 슬라이싱으로 추출하고 채널을 분리/병합할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 | 비고 |
|---|---|---|---|
| 09:00–10:30 (1.5h) | 이론 | 과정 오리엔테이션 & 산업 비전 개요 | |
| 10:30–10:40 | 휴식 | | |
| 10:40–13:10 (2.5h) | 실습 | 개발환경 구축 (Docker/Ubuntu/Python/OpenCV/PyTorch) | 점심 전 완료 목표 |
| 13:10–14:00 | 점심 | | |
| 14:00–16:30 (2.5h) | 이론+실습 | Python·NumPy 핵심 | 라이브 코딩 |
| 16:30–16:40 | 휴식 | | |
| 16:40–18:10 (1.5h) | 이론 | 이미지의 디지털 표현 (픽셀/채널/색공간) | |
| 18:10–19:40 (1.5h) | 실습 | OpenCV 입문 (I/O, 색공간, ROI, 채널) | |
| 19:40–20:40 (1.0h) | 실습 | 종합 미니 실습 + 과제 브리핑 | |
| 20:40–21:00 (0.5h) | 평가 | 데일리 정리 & 형성평가 퀴즈 | |

> 운영 메모: 점심/저녁 시간은 기관에 맞게 조정하되 **순수 학습 11시간**을 확보한다. 환경 구축에서 막히는 인원을 위해 강사 1명 + 조교 1명 배치를 권장.

---

## 2. 과정 오리엔테이션 & 산업 비전 개요 (1.5h)

### 2.1 과정 소개
- **20일 / 140시간** 로드맵: 영상처리 기초(1–8) → ROS2 실무(9–12) → 딥러닝 비전(13–17) → 통합 프로젝트(18–20)
- **최종 목표 산출물**: 실시간 비전 검사 시스템 또는 비전 기반 로봇 픽앤플레이스 데모
- **평가 방식**: 일일 실습 30% + 모듈 평가 30% + 최종 프로젝트 40%
- **수업 규칙**: 매일 실습 코드 커밋, 질문은 즉시, 하드웨어는 조별 공유

### 2.2 머신비전(Machine Vision)이란?
사람의 눈+뇌를 기계로 대체하여 **검사(Inspection)·측정(Measurement)·인식(Identification)·위치결정(Guidance)** 을 자동 수행하는 기술.

| 기능 | 설명 | 산업 예시 |
|---|---|---|
| 검사 | 결함·이물·스크래치 검출 | 반도체 웨이퍼, 디스플레이 패널 |
| 측정 | 치수·각도·체적 계측 | 정밀 가공 부품 |
| 인식 | OCR/QR/바코드/라벨 판독 | 물류, 이력 추적 |
| 위치결정 | 로봇 가이던스, 정렬 | 픽앤플레이스, 조립 |

### 2.3 산업 비전 시스템의 일반 구성
```
[조명] → [카메라/렌즈] → [프레임그래버/인터페이스] → [연산 유닛(PC/Edge)] → [결과 → PLC/로봇]
```
- **조명**: 명암 대비를 만드는 핵심. 백라이트/링/바/동축 조명
- **카메라**: Area scan vs Line scan, 해상도·프레임레이트·인터페이스(USB3, GigE)
- **연산**: 전통 알고리즘(OpenCV) vs 딥러닝
- **통신**: PLC(Modbus/EtherNet-IP), 로봇(EtherCAT/ROS), MES

### 2.4 왜 ROS2 + 딥러닝인가?
- 센서·로봇·연산 모듈을 **분산 컴포넌트**로 느슨하게 연결 → 확장·유지보수 용이
- ROS2는 산업용 통신(QoS), 실시간성, 표준 메시지(센서/이미지) 생태계 제공
- 딥러닝은 조명/규칙 기반 알고리즘이 어려운 **비정형 결함·복잡 형상**에 강함
- 실무에서는 **전통 비전 + 딥러닝 하이브리드**가 가장 흔함

### 2.5 성공적인 수강을 위한 마인드셋
- 비전 문제의 80%는 **데이터와 조명**에서 결정된다. "모델보다 데이터"
- 항상 **베이스라인(전통 알고리즘) → 딥러닝** 순으로 접근
- 결과는 반드시 **정량 지표(mAP, 정확도, 처리속도, 불량 검출률/오검률)** 로 평가

### ▶ 확인 질문
1. 산업 비전의 4대 기능은?
2. 픽앤플레이스에서 비전의 역할은 어느 기능에 해당하는가?

---

## 3. 개발환경 구축 (2.5h)

> **목표**: 어떤 PC에서든 동일하게 동작하는 환경을 만든다. 로컬 설치보다 **Docker**를 권장(충돌·버전 문제 최소화). Docker가 어려운 교육장은 네이티브 설치 절차를 병행 안내.

### 3.1 전체 스택 확정
| 구성 | 버전 |
|---|---|
| OS | Ubuntu 22.04 LTS |
| Python | 3.10 |
| OpenCV | 4.x (`opencv-python`) |
| NumPy | 1.24+ |
| PyTorch | 2.x (CUDA 11.8/12.1) |
| ROS2 | Humble Hawksbill |
| 기타 | Jupyter, matplotlib, scikit-image |

### 3.2 옵션 A — Docker로 구축 (권장)

**① Docker Desktop(Windows/Mac) 또는 Docker Engine(Linux) 설치**

**② 작업 폴더 생성**
```bash
mkdir -p ~/vision_course && cd ~/vision_course
```

**③ `Dockerfile` 작성**
```dockerfile
FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV LANG=C.UTF-8

RUN apt-get update && apt-get install -y \
    python3 python3-pip python3-venv \
    build-essential cmake git curl wget \
    libopencv-dev \
    libgl1 libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

RUN pip3 install --upgrade pip && pip3 install \
    numpy opencv-python opencv-contrib-python \
    matplotlib scikit-image jupyter

# PyTorch (CPU 기본; GPU는 아래 주석 참고)
RUN pip3 install torch torchvision --index-url https://download.pytorch.org/whl/cpu
# GPU 예시: pip3 install torch torchvision --index-url https://download.pytorch.org/whl/cu121

WORKDIR /workspace
CMD ["bash"]
```

**④ 빌드 & 실행**
```bash
docker build -t vision-course:day1 .
docker run -it --rm -v ${PWD}:/workspace vision-course:day1
```

> Windows PowerShell에서는 `${PWD}` 대신 `"$((Get-Location).Path)"` 또는 절대경로를 사용.

### 3.3 옵션 B — 로컬(네이티브) 설치 (Ubuntu 22.04)
```bash
sudo apt update
sudo apt install -y python3-pip python3-venv libgl1 libglib2.0-0
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install numpy opencv-python opencv-contrib-python matplotlib scikit-image jupyter
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
```

### 3.4 환경 검증 스크립트
`check_env.py` 를 만들어 실행한다.
```python
import sys, platform
import numpy as np
import cv2
import torch

print("Python :", sys.version.split()[0])
print("OS     :", platform.platform())
print("NumPy  :", np.__version__)
print("OpenCV :", cv2.__version__)
print("PyTorch:", torch.__version__)
print("CUDA   :", torch.cuda.is_available())

# NumPy 동작 확인
a = np.arange(12).reshape(3, 4)
print("ndarray demo:\n", a)

# OpenCV 동작 확인 (빈 이미지 생성)
img = np.zeros((100, 100, 3), dtype=np.uint8)
cv2.circle(img, (50, 50), 30, (0, 255, 0), -1)
print("OpenCV image shape:", img.shape, "dtype:", img.dtype)
print("환경 검증 완료 ✅")
```

**예상 출력**
```
Python : 3.10.x
NumPy  : 1.24.x
OpenCV : 4.x.x
PyTorch: 2.x.x
CUDA   : False
OpenCV image shape: (100, 100, 3) dtype: uint8
환경 검증 완료 ✅
```

### 3.5 Jupyter Lab 실행
```bash
jupyter lab --ip=0.0.0.0 --no-browser --allow-root
```

### ▶ 실습 체크(환경)
- [ ] `check_env.py` 정상 출력
- [ ] Jupyter Lab 접속 성공
- [ ] 샘플 이미지 1장 읽어서 shape·dtype 출력

### ▶ 트러블슈팅
| 증상 | 원인 | 해결 |
|---|---|---|
| `cv2.imshow` 창 안 뜸 | GUI 없는 환경 | Jupyter에선 matplotlib로 표시 |
| `libGL.so` 오류 | GL 라이브러리 누락 | `apt install libgl1 libglib2.0-0` |
| CUDA False | CPU 전용 휠 설치 | 추론 실습엔 무방, 학습은 GPU 권장 |
| 한글 경로 오류 | cv2는 한글 경로 취약 | 경로 영문 사용 또는 `np.fromfile`+`imdecode` |

---

## 4. Python · NumPy 핵심 (2.5h)

> **목표**: 영상 처리의 모든 연산은 NumPy 배열 연산이다. 배열을 자유자재로 다룰 수 있어야 이후 속도/정확도 문제를 해결할 수 있다.

### 4.1 Python 최소 복습 (30분)
```python
# 변수와 자료형
a = 10            # int
b = 3.14          # float
s = "vision"      # str
flag = True       # bool
nums = [1, 2, 3]  # list
point = (10, 20)  # tuple
d = {"x": 1, "y": 2}  # dict

# 함수
def add(x, y=0):
    return x + y
print(add(2, 3))  # 5

# 클래스
class Camera:
    def __init__(self, name):
        self.name = name
    def hello(self):
        return f"Camera: {self.name}"

cam = Camera("front")
print(cam.hello())

# 컴프리헨션
squares = [x * x for x in range(5)]   # [0,1,4,9,16]
```

### 4.2 NumPy 배열의 탄생
```python
import numpy as np

# 리스트 → 배열
arr = np.array([1, 2, 3, 4])
print(arr, arr.dtype)          # [1 2 3 4] int64

# 2차원
m = np.array([[1, 2], [3, 4]])
print(m.shape)                 # (2, 2)

# 생성 함수
z = np.zeros((2, 3))           # 0으로 채움
o = np.ones((2, 3))
r = np.arange(0, 10, 2)        # [0 2 4 6 8]
l = np.linspace(0, 1, 5)       # [0. 0.25 0.5 0.75 1.]
e = np.eye(3)                  # 단위행렬
```

### 4.3 shape / reshape
```python
a = np.arange(12)              # shape (12,)
b = a.reshape(3, 4)            # (3,4)
c = a.reshape(2, -1)           # (2,6)  -1은 자동 계산
print(b.shape, c.shape)
```
> 이미지도 `(H, W, C)` 형태의 3차원 배열로 다룬다.

### 4.4 인덱싱 / 슬라이싱 (이미지 ROI의 기초!)
```python
img = np.arange(25).reshape(5, 5)
print(img[0, 0])       # 단일 원소
print(img[1:3, 2:4])   # 행 1~2, 열 2~3 부분행렬
print(img[:, 0])       # 0번 열 전체
print(img[::-1])       # 행 순서 뒤집기(상하 반전)
```
3차원에서 ROI 추출:
```python
# img3: (H, W, 3) 가정
roi = img3[100:300, 200:400]   # y:100~299, x:200~399
```

### 4.5 브로드캐스팅 & 벡터화
```python
a = np.array([[1, 2, 3], [4, 5, 6]])
# 스칼라 브로드캐스팅
print(a + 10)
# 행 브로드캐스팅
row = np.array([10, 20, 30])
print(a + row)          # 각 행에 row 더함
```
**벡터화가 중요한 이유**: 파이썬 `for`문 대비 수십~수백 배 빠르다. 영상(수백만 픽셀)처리에서 필수.
```python
import time
n = 1_000_000
a = np.random.rand(n)

# 느린 방식
t0 = time.time()
s1 = 0.0
for v in a:
    s1 += v
t1 = time.time()

# 빠른 방식(벡터화)
t2 = time.time()
s2 = a.sum()
t3 = time.time()

print(f"loop: {t1-t0:.4f}s, numpy: {t3-t2:.4f}s")
```

### 4.6 유용한 연산
```python
a = np.array([[1, 2, 3], [4, 5, 6]])

print(a.sum())          # 전체 합
print(a.sum(axis=0))    # 열 방향 합  -> [5 7 9]
print(a.sum(axis=1))    # 행 방향 합  -> [6 15]
print(a.mean(), a.max(), a.min())
print(a.T)              # 전치
print(np.clip(a, 2, 5)) # 2~5로 제한
print((a > 3).astype(np.uint8))  # 조건 → 0/1
```

### 4.7 dtype와 오버플로우 (매우 중요)
```python
# uint8: 0~255. 넘치면 wrap-around!
x = np.array([250], dtype=np.uint8)
print(x + 10)          # 4  (255 넘어 0으로 순환) ← 버그 원인!

# 해결: float 또는 uint16/int32로 캐스팅 후 연산
y = x.astype(np.int32) + 10
print(y, y.clip(0, 255).astype(np.uint8))  # [255]
```
> 영상 처리에서 밝기 더하기/빼기 시 **오버플로우**로 검은/흰 점이 튀는 대표 버그를 예방.

### ▶ 실습 4 (25분)
1. `(3,4)` 난수 배열을 만들고 각 행 합·각 열 평균을 출력하시오.
2. `np.arange(100).reshape(10,10)`에서 중앙 `4x4` 영역을 슬라이싱하시오.
3. `uint8` 배열에 10을 더할 때 발생하는 오버플로우를 재현하고, clip으로 해결하시오.
4. `for`문과 벡터화의 속도를 비교 측정하시오.

---

## 5. 이미지의 디지털 표현 (1.5h)

### 5.1 픽셀과 해상도
- **픽셀(Pixel)**: 화면을 구성하는 최소 단위. 각 픽셀은 밝기(그레이) 또는 색(RGB) 값.
- **해상도**: `가로 W × 세로 H` 픽셀 수. 예) 1920×1080 (Full HD) = 약 207만 픽셀
- **비트 뎁스(Bit depth)**:
  - 8bit: 채널당 0~255 (가장 일반적, `uint8`)
  - 12/16bit: 산업용 고정밀 카메라(HDR, 정밀 계측)
  - float32: 연산/딥러닝 내부

### 5.2 채널
| 유형 | shape | 설명 |
|---|---|---|
| 그레이스케일 | `(H, W)` | 픽셀당 1값 |
| 컬러(BGR/RGB) | `(H, W, 3)` | 채널 3개 |
| 알파 포함 | `(H, W, 4)` | BGRA/RGBA |

### 5.3 색공간(Color Space)
- **RGB/BGR**: 색 표현. OpenCV는 **BGR 순서**를 기본으로 사용(주의!)
- **Grayscale**: 밝기만. 연산량 적고 형상 분석에 유리
- **HSV**: 색상(Hue)·채도(Saturation)·명도(Value). **색 검출/분할에 매우 강함**
- **HSL, LAB, YCrCb**: 용도별(조명 변화에 강인한 LAB 등)

> 실무 팁: "빨간 부품 분리" 같은 문제는 RGB에서 임계값 잡기 어렵지만, **HSV의 H 채널 임계값**으로 훨씬 안정적으로 분리된다.

### 5.4 이미지 파일과 배열의 대응
```
[BMP/PNG/JPG 파일] --imread--> [H×W×3 uint8 ndarray] --imshow--> [화면]
```
- JPG는 손실 압축 → 반복 저장 시 화질 열화. **측정/검사 원본은 PNG/BMP/TIFF 권장**
- EXIF 회전 정보 때문에 `cv2.imread`가 예상과 다르게 로드될 수 있음

### ▶ 확인 질문
1. `(480, 640, 3)`의 의미는?
2. HSV가 사각형 색 검출에 유리한 이유는?

---

## 6. OpenCV 입문 (1.5h 실습)

### 6.1 기본 I/O
```python
import cv2
import numpy as np

# 읽기 (경로는 영문 권장)
img = cv2.imread("sample.jpg")   # 기본: BGR, 3채널
print(img.shape, img.dtype)      # (H, W, 3) uint8

gray = cv2.imread("sample.jpg", cv2.IMREAD_GRAYSCALE)  # 그레이로 로드

# 저장
cv2.imwrite("output.png", img)

# 창 표시 (로컬 GUI 환경; Jupyter에선 아래 matplotlib 사용)
cv2.imshow("window", img)
cv2.waitKey(0)          # 키 입력 대기 (0=무한)
cv2.destroyAllWindows()
```

**Jupyter/헤드리스 환경에서 표시** (BGR→RGB 변환 필수):
```python
import matplotlib.pyplot as plt

img_bgr = cv2.imread("sample.jpg")
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)
plt.imshow(img_rgb)
plt.axis("off")
plt.show()
```

> 한글 경로 대응:
> ```python
> img = cv2.imdecode(np.fromfile("한글경로.jpg", np.uint8), cv2.IMREAD_COLOR)
> ```

### 6.2 색공간 변환
```python
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
rgb  = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
hsv  = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
lab  = cv2.cvtColor(img, cv2.COLOR_BGR2LAB)
```

### 6.3 채널 분리 / 병합
```python
b, g, r = cv2.split(img)        # 각 채널 (H,W)
merged = cv2.merge([b, g, r])   # 다시 3채널

# 특정 채널만 0으로 (파란 채널 제거 효과)
img_no_blue = img.copy()
img_no_blue[:, :, 0] = 0        # OpenCV 인덱스 0 = Blue
```

### 6.4 ROI & 리사이즈
```python
roi = img[100:300, 200:400]          # y1:y2, x1:x2
resized = cv2.resize(roi, (128, 128))  # (width, height) 주의!

# 비율 유지 리사이즈
h, w = img.shape[:2]
scale = 0.5
small = cv2.resize(img, (int(w*scale), int(h*scale)))
```

### 6.5 도형 그리기 (디버깅/시각화 필수)
```python
canvas = img.copy()
cv2.rectangle(canvas, (200, 100), (400, 300), (0, 255, 0), 2)  # (x1,y1),(x2,y2)
cv2.circle(canvas, (300, 200), 50, (0, 0, 255), -1)            # 중심, 반지름, 채움(-1)
cv2.line(canvas, (0, 0), (640, 480), (255, 0, 0), 3)
cv2.putText(canvas, "DEFECT", (210, 90), cv2.FONT_HERSHEY_SIMPLEX,
            1.0, (0, 255, 255), 2)
```

### ▶ 실습 6 (40분)
1. 샘플 이미지를 BGR로 읽고 `(H, W, C)`를 출력하시오.
2. Grayscale/HSV로 변환해 나란히 시각화하시오(matplotlib subplot).
3. 이미지 중앙에서 `ROI 200×200`을 추출해 별도 저장하시오.
4. ROI를 원본에 빨간 사각형으로 표시하고 "ROI" 텍스트를 넣으시오.
5. B/G/R 채널을 각각 그레이스케일로 시각화하고 차이를 관찰하시오.

---

## 7. 종합 미니 실습 (1h)

**과제: "이미지 탐색기" 콘솔/노트북 앱**
- 입력: 이미지 파일 경로
- 출력물:
  1. 원본 정보(H, W, C, dtype) 콘솔 출력
  2. 원본 / 그레이 / HSV / 채널별 시각화 (한 figure, subplot)
  3. 사용자가 지정한 좌표·크기로 ROI 크롭 후 파일 저장
  4. ROI에 사각형 표시한 "annotated.png" 저장

**채점 기준**
| 항목 | 배점 |
|---|---|
| 정상 로드/정보 출력 | 2 |
| 4종 시각화 정확성 | 3 |
| ROI 크롭/저장 정상 동작 | 3 |
| 주석(사각형/텍스트) 표시 | 2 |

**참고 정답 코드**
```python
import cv2, numpy as np, matplotlib.pyplot as plt

def inspect_image(path, roi=None, out_prefix="out"):
    img = cv2.imread(path)
    assert img is not None, "이미지 로드 실패(경로 확인)"
    H, W, C = img.shape
    print(f"[INFO] {path} -> H={H}, W={W}, C={C}, dtype={img.dtype}")

    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    hsv  = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
    rgb  = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

    fig, ax = plt.subplots(1, 4, figsize=(16, 4))
    ax[0].imshow(rgb);      ax[0].set_title("RGB")
    ax[1].imshow(gray, cmap="gray"); ax[1].set_title("Gray")
    ax[2].imshow(hsv);      ax[2].set_title("HSV (as-is)")
    b, g, r = cv2.split(img)
    ax[3].imshow(r, cmap="gray"); ax[3].set_title("Red channel")
    for a in ax: a.axis("off")
    plt.tight_layout(); plt.savefig(f"{out_prefix}_views.png"); plt.close()

    if roi:
        x, y, w, h = roi
        crop = img[y:y+h, x:x+w]
        cv2.imwrite(f"{out_prefix}_roi.png", crop)
        annotated = img.copy()
        cv2.rectangle(annotated, (x, y), (x+w, y+h), (0, 255, 0), 2)
        cv2.putText(annotated, "ROI", (x, max(y-10, 20)),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.9, (0, 255, 0), 2)
        cv2.imwrite(f"{out_prefix}_annotated.png", annotated)
    print("[INFO] 저장 완료")

inspect_image("sample.jpg", roi=(200, 100, 200, 200))
```

---

## 8. 정리 & 형성평가 (0.5h)

### 8.1 핵심 요약
- 이미지 = **`(H, W, C)` uint8 ndarray**, 모든 처리는 **NumPy 연산**
- OpenCV는 **BGR** 기본, 표시/저장 시 색공간 변환 주의
- ROI = **배열 슬라이싱** `img[y1:y2, x1:x2]`
- HSV는 **색 기반 분할**에 강함
- `uint8` **오버플로우**를 항상 경계

### 8.2 데일리 형성평가 (10문항, 정답은 강사 확인)
1. OpenCV에서 `imread` 기본 색 순서는? (BGR/RGB)
2. `(1080, 1920, 3)` 이미지의 총 픽셀 수(채널 제외)는?
3. ROI `x=100, y=50, w=200, h=150` 영역을 슬라이싱하는 코드는?
4. BGR 이미지를 matplotlib로 올바르게 표시하려면?
5. HSV의 세 채널 이름은?
6. `uint8` 값 250에 10을 더하면 왜 4가 되는가?
7. 이미지 `(H, W, 3)`에서 Blue 채널의 인덱스는?
8. 그레이스케일 이미지의 shape는?
9. `cv2.resize`에서 사이즈 튜플 순서는? (W,H)/(H,W)
10. JPG 대신 PNG를 권장하는 주된 이유는?

### 8.3 과제(다음 시간 전)
- **A.** 좋아하는 산업 제품 사진 3장을 구해 각각 원본/그레이/HSV/채널 subplot을 저장하고, 결함이 있을 만한 영역 ROI를 1개씩 주석 표시해 제출
- **B.** 오늘 구축한 환경에서 `check_env.py` 출력 스크린샷 제출
- **C.** 오버플로우 버그 사례 1개를 재현/해결한 노트북 제출

> 제출물은 `day01_이름.zip`으로. 다음วัน(Day 2) OpenCV 기초 실습에서 즉시 활용된다.

---

### 부록 A. 자주 쓰는 OpenCV 상수/함수 치트시트
```python
cv2.IMREAD_COLOR / cv2.IMREAD_GRAYSCALE
cv2.COLOR_BGR2RGB / cv2.COLOR_BGR2GRAY / cv2.COLOR_BGR2HSV
cv2.resize(img, (w,h), interpolation=cv2.INTER_LINEAR)   # INTER_NEAREST, INTER_CUBIC, INTER_AREA(축소)
cv2.split / cv2.merge
cv2.rectangle / cv2.circle / cv2.line / cv2.putText
```

### 부록 B. 권장 샘플 데이터
- OpenCV 공식 샘플: `lena.jpg`, `sudoku.png`
- 산업: 부품/PCB/라벨/QR 이미지(교육장 제공), 공개 데이터셋(추후 Day 14 사용)

---

> **다음 예고 (Day 2)**: OpenCV 기초 심화 — 기하 변환(회전/원근), 비디오/웹캠 스트림, 그리기/마우스 이벤트, 이미지 산술연산·마스킹·합성.
