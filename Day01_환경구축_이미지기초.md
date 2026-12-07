# Day 1 — 오리엔테이션 · 개발환경 구축 · 이미지 기초

> **과정**: ROS·산업 자동화 특화 카메라 영상처리 & AI 실무 (20일 / 140시간)  
> **1주차 1일차** | 총 학습시간 **11시간** (이론 4.5h / 실습 5.5h / 복습·평가 1h)  
> **핵심 목표**: "이미지는 숫자 배열(ndarray)이다"를 정확히 이해하고, 이후 20일 실습을 지탱할 개발환경을 완성한다.

---

## 0. 오늘의 학습 목표

이 수업을 마치면 학습자는 다음을 할 수 있어야 한다.

1. 산업 비전(Machine Vision)의 4대 기능(검사/측정/인식/위치결정)과 시스템 구성 요소를 설명할 수 있다.
2. 재현 가능한 개발환경(Docker 또는 venv)을 구축하고 버전/동작을 검증할 수 있다.
3. 디지털 이미지가 **샘플링·양자화**를 거쳐 픽셀 배열로 표현되는 원리를 설명할 수 있다.
4. 이미지의 좌표계(x,y)와 배열 인덱스(row,col), shape `(H, W, C)`, dtype, bit depth를 구분할 수 있다.
5. BGR/RGB/Gray/HSV/LAB 색공간의 목적과 차이를 설명하고 OpenCV로 변환할 수 있다.
6. NumPy의 인덱싱/슬라이싱/브로드캐스팅/벡터화로 이미지 픽셀을 다룰 수 있다.
7. `uint8` 오버플로우를 재현하고 `cv2.add`/clip/casting으로 올바르게 처리할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–10:30 (1.5h) | 이론 | 오리엔테이션, 산업 비전 개요, 시스템 구성 |
| 10:30–10:40 | 휴식 | |
| 10:40–13:10 (2.5h) | 실습 | 개발환경 구축(Docker/venv) + 검증 |
| 13:10–14:00 | 점심 | |
| 14:00–15:30 (1.5h) | 기초 이론 | 디지털 이미지 원리(샘플링/양자화/좌표/채널/색공간) |
| 15:30–17:00 (1.5h) | 기초 실습 | NumPy 핵심 + 이미지 I/O/시각화 |
| 17:00–17:10 | 휴식 | |
| 17:10–18:10 (1.0h) | 기초 실습 | ROI/채널/색공간/그리기 실습 |
| 18:10–19:10 (1.0h) | 심화 이론+예제 | dtype/오버플로우, 메모리/복사, 포맷, 성능 |
| 19:10–20:00 (0.8h) | 실습 | 종합 미니 실습 "이미지 탐색기" |
| 20:00–21:00 (1.0h) | 평가/정리 | 기초문제·심화문제·실무문제 풀이 및 해설 |

---

## 2. 기초 이론

### 2.1 산업 비전(Machine Vision) 개요

#### 2.1.1 정의
머신비전은 사람의 눈(센서)과 뇌(판단)를 기계로 대체하여, 카메라로 획득한 이미지를 분석해 **자동으로 판단·측정·제어**하는 기술이다. 공장 자동화에서 품질 안정화, 검사 속도 향상, 인건비/불량 비용 절감의 핵심 수단이다.

#### 2.1.2 4대 기능
| 기능 | 영문 | 설명 | 산업 예시 |
|---|---|---|---|
| 검사 | Inspection | 결함/이물/스크래치/누락 여부 판정 | PCB 납땜 불량, 디스플레이 얼룩 |
| 측정 | Measurement | 길이/각도/면적/위치 수치 계측 | 부품 치수 검사, 갭/높이 측정 |
| 인식 | Identification | 문자/코드/라벨/형상 식별 | QR/바코드/OCR, 부품 분류 |
| 위치결정 | Guidance | 대상의 위치/자세를 찾아 로봇에 전달 | 픽앤플레이스, 정렬, 빈피킹 |

> 실무 포인트: 한 시스템이 여러 기능을 겸한다. 예) "QR 인식(인식) + 위치(위치결정) + 스크래치 검사(검사)".

#### 2.1.3 머신비전 시스템 구성
```
[조명] → [렌즈] → [카메라] → [인터페이스/프레임그래버] → [연산(PC/Edge)] → [판정/통신(PLC·로봇·MES)]
```

| 구성요소 | 역할 | 핵심 파라미터 |
|---|---|---|
| 조명 | 결함/특징이 드러나도록 대비 생성 | 색(R/G/B/W/IR), 형태(링/바/돔/백라이트), 각도 |
| 렌즈 | 대상을 센서에 결상 | 초점거리, 화각, 왜곡, 작업거리(WD) |
| 카메라 | 빛을 전기신호/디지털 값으로 변환 | 해상도, fps, 셔터(global/rolling), 센서 크기 |
| 인터페이스 | 영상 데이터 전송 | USB3, GigE, Camera Link, MIPI |
| 연산 장치 | 알고리즘 실행 | CPU/GPU/NPU, 지연시간, 처리량 |
| 통신/제어 | 결과 전달 | Digital I/O, Modbus, EtherNet/IP, ROS2 |

#### 2.1.4 전통 비전 vs 딥러닝 비전
| 구분 | 전통 비전(OpenCV 규칙 기반) | 딥러닝 비전 |
|---|---|---|
| 원리 | 사람이 특징/규칙 설계 | 데이터로 특징 학습 |
| 강점 | 빠름, 설명 가능, 소량 데이터 | 복잡한 패턴/비정형 결함에 강함 |
| 약점 | 조명/변형에 민감, 규칙 설계 어려움 | 데이터/학습비용 필요, 설명성 낮음 |
| 대표 | 임계값, 엣지, 블롭, 템플릿매칭 | 분류/탐지/세그멘테이션 |

> 실무 원칙: **전통 비전으로 되는 문제는 전통 비전으로**. 어려운 비정형 문제에 딥러닝을 쓴다. 둘을 혼합(하이브리드)하는 경우가 가장 많다.

#### 2.1.5 이 과정의 전체 로드맵
- Day 1~8: 영상처리 기초·머신비전(전통)
- Day 9~12: ROS2 실무(카메라/좌표/통신)
- Day 13~17: 딥러닝 비전(분류/탐지/세그/배포)
- Day 18~20: 산업 통합 프로젝트

---

### 2.2 개발환경의 기본 개념

#### 2.2.1 왜 환경 재현성이 중요한가
- "내 PC에서는 되는데..." 문제를 막기 위해 **동일한 OS/라이브러리 버전**을 맞춘다.
- 교육/현장/배포 환경이 달라지면 OpenCV, CUDA, PyTorch 버전 충돌이 자주 발생한다.

#### 2.2.2 Docker vs venv
| 방식 | 격리 수준 | 장점 | 단점 |
|---|---|---|---|
| Python venv | Python 패키지 수준 | 가볍고 간단 | OS/시스템 라이브러리 차이는 남음 |
| Docker | OS/시스템 수준 | 재현성 높음, 배포 용이 | 학습 비용, GUI/카메라 설정 필요 |

> 본 과정 권장: **Docker(기본) + venv(백업)**. 교육장 PC 제약 시 venv로 진행.

#### 2.2.3 오늘 사용할 스택
| 구성 | 버전(권장) | 용도 |
|---|---|---|
| Ubuntu | 22.04 | 기본 OS |
| Python | 3.10 | 실습 언어 |
| NumPy | 1.24+ | 배열 연산 |
| OpenCV | 4.x | 영상 처리 |
| PyTorch | 2.x (CPU 가능) | 딥러닝(후반) |

---

### 2.3 디지털 이미지의 원리

#### 2.3.1 아날로그 장면 → 디지털 이미지
카메라는 현실의 연속적인 빛(아날로그)을 디지털 숫자로 바꾼다.

1. **샘플링(Sampling)**: 공간을 격자(픽셀)로 나눈다. → 해상도 결정
2. **양자화(Quantization)**: 밝기를 정수 단계로 나눈다. → bit depth 결정

```
현실(연속) --샘플링--> 격자(픽셀 위치) --양자화--> 정수값(0~255 등)
```

#### 2.3.2 픽셀(Pixel)과 해상도
- **픽셀**: 이미지의 최소 단위. 하나의 밝기값(또는 색상값)을 가진다.
- **해상도**: `가로(W) × 세로(H)` 픽셀 개수.
  - 예: `640×480` = 307,200 픽셀, `1920×1080` = 2,073,600 픽셀
- 해상도가 높을수록 세밀하지만, 연산량/메모리/전송량이 커진다.

#### 2.3.3 Bit Depth(비트 깊이)
| Bit depth | 표현 범위 | dtype | 용도 |
|---|---|---|---|
| 8-bit | 0 ~ 255 (256단계) | `uint8` | 일반 영상/웹캠 |
| 10/12-bit | 0 ~ 1023 / 4095 | `uint16`에 저장 | 산업용 카메라, HDR |
| 16-bit | 0 ~ 65535 | `uint16` | 의료/정밀 계측 |
| 32-bit float | 실수 | `float32` | 딥러닝/연산 중간값 |

> 실무 팁: 일반 OpenCV 실습은 `uint8`이 기본이지만, 산업 카메라는 12-bit가 흔하다. 나중에 딥러닝 입력은 보통 `float32`로 정규화한다.

#### 2.3.4 좌표계: (x, y) vs (row, col)
이 부분은 초보자가 가장 많이 헷갈린다.

- **이미지 좌표 관례**: 원점은 **좌상단**. x는 오른쪽(+), y는 아래쪽(+).
- **NumPy 배열 인덱스**: `img[row, col]` = `img[y, x]`
- **OpenCV 함수 인자**: 많은 함수가 `(x, y)` 또는 `(width, height)` 순서를 사용

```python
# 예: 높이 100, 너비 200 이미지
img.shape        # (100, 200, 3)  -> (H, W, C) = (rows, cols, channels)
pixel = img[30, 50]   # row=30(y), col=50(x)
cv2.circle(img, (50, 30), 5, (0,255,0), -1)  # (x, y) 순서!
cv2.resize(img, (200, 100))                    # (width, height) 순서!
```

> 규칙: **배열은 (row,col)=(y,x), OpenCV 좌표 인자는 (x,y)**. 이 한 줄을 외우면 버그 절반이 줄어든다.

#### 2.3.5 채널(Channel)과 색공간
| 종류 | shape | 채널 의미 |
|---|---|---|
| Grayscale | `(H, W)` | 밝기 1개 |
| BGR (OpenCV 기본) | `(H, W, 3)` | Blue, Green, Red |
| RGB | `(H, W, 3)` | Red, Green, Blue |
| HSV | `(H, W, 3)` | Hue(색상), Saturation(채도), Value(명도) |
| LAB | `(H, W, 3)` | L(밝기), A(녹-적), B(청-황) |
| BGRA | `(H, W, 4)` | B,G,R + Alpha(투명도) |

**왜 OpenCV는 BGR인가?** 역사적으로 카메라/영상 장비에서 BGR 순서가 많이 쓰였고 OpenCV가 이를 계승했다. matplotlib/PIL/대부분의 딥러닝 라이브러리는 RGB를 쓴다. 따라서 **표시/저장/모델입력 시 변환 확인이 필수**.

#### 2.3.6 색공간을 언제 쓰는가
| 목적 | 권장 색공간 | 이유 |
|---|---|---|
| 일반 표시/저장 | BGR(OpenCV), RGB(웹) | 라이브러리 관례 |
| 밝기/형태 분석 | Gray | 연산량 감소, 조명/형상 중심 |
| 특정 색 검출 | **HSV** | H로 색상 분리가 직관적 |
| 조명 변화에 강한 처리 | LAB/YCbCr | 밝기(L/Y)와 색 분리 가능 |
| 딥러닝 입력 | RGB (+ 정규화) | 사전학습 모델 관례 |

---

### 2.4 NumPy 핵심 이론 (영상 처리 관점)

#### 2.4.1 ndarray란
NumPy의 `ndarray`는 **같은 dtype을 가진 다차원 배열**이다. 이미지는 2D(흑백) 또는 3D(컬러) ndarray다.

핵심 속성:
```python
import numpy as np
img = np.zeros((480, 640, 3), dtype=np.uint8)
img.ndim    # 3
img.shape   # (480, 640, 3)
img.dtype   # uint8
img.size    # 921600 (전체 원소 수)
img.nbytes  # 921600 bytes
```

#### 2.4.2 shape와 축(axis)
- shape `(H, W, C)`에서 axis 0=행(H), axis 1=열(W), axis 2=채널(C)
- `sum(axis=0)`는 행 방향으로 합침(결과는 열 기준), `axis=1`은 열 방향으로 합침

#### 2.4.3 인덱싱/슬라이싱
```python
a = np.arange(12).reshape(3, 4)
# [[ 0  1  2  3]
#  [ 4  5  6  7]
#  [ 8  9 10 11]]
a[0, 1]      # 1
a[1, :]      # [4 5 6 7]
a[:, 2]      # [2 6 10]
a[0:2, 1:3]  # [[1 2],[5 6]]
```

**핵심**: 슬라이싱은 기본적으로 **뷰(view)** 일 수 있다(복사 아님). 뷰를 수정하면 원본도 바뀐다.
```python
b = a[0:2, 0:2]
b[:] = 999
print(a[0,0])   # 999 (원본도 변경!)
```
원본을 보호하려면 `copy()` 사용: `b = a[0:2, 0:2].copy()`

#### 2.4.4 브로드캐스팅
크기가 다른 배열끼리 연산할 때 NumPy가 자동으로 차원을 맞춰 계산한다.
```python
img = np.zeros((2, 3), dtype=np.uint8)
img + 10          # 스칼라 브로드캐스트
img + np.array([1,2,3])  # (2,3) + (3,) -> 각 행에 적용
```
장점: 빠르고 간결. 주의: 의도치 않은 shape 매칭으로 버그가 날 수 있으므로 `shape`를 항상 확인.

#### 2.4.5 벡터화(Vectorization)
파이썬 `for` 루프 대신 NumPy 연산을 쓰면 C로 구현된 내부 루프가 돌아 **훨씬 빠르다**.
- 100만 픽셀을 for문으로 처리하면 느림
- `img = img + 10` 같은 벡터화는 빠름

#### 2.4.6 dtype과 오버플로우 (매우 중요)
`uint8`은 0~255만 표현 가능.
```python
x = np.uint8(250)
print(x + 10)  # uint8 연산 문맥에서 4가 될 수 있음 (wrap-around)
```
- 밝기 증가/블렌딩/감산에서 자주 사고가 난다.
- 안전한 방법: `astype(np.int16/float32)`로 변환 후 연산 → `np.clip(...,0,255)` → `astype(np.uint8)`

OpenCV 함수(`cv2.add`, `cv2.subtract`)는 **포화(saturation)** 연산을 한다: 255를 넘으면 255로 고정.

---

### 2.5 OpenCV 기초 이론

#### 2.5.1 OpenCV란
Open Source Computer Vision Library. 이미지/영상 처리, 특징 추출, 객체 검출, 카메라 캘리브레이션 등 컴퓨터 비전 기능을 제공하는 라이브러리.

#### 2.5.2 이미지 읽기 옵션
```python
cv2.imread(path, flag)
```
| flag | 의미 |
|---|---|
| `cv2.IMREAD_COLOR` (기본, 1) | BGR 3채널 |
| `cv2.IMREAD_GRAYSCALE` (0) | 1채널 그레이 |
| `cv2.IMREAD_UNCHANGED` (-1) | 알파 포함 원본 그대로 |

#### 2.5.3 이미지 좌표와 그리기
- `cv2.rectangle(img, (x1,y1), (x2,y2), color, thickness)`
- `cv2.circle(img, (cx,cy), radius, color, thickness)`
- `color`는 BGR 튜플. 두께 `-1`이면 채움.

#### 2.5.4 matplotlib 표시 주의
matplotlib은 RGB로 해석한다. OpenCV 이미지를 그대로 `plt.imshow()`하면 파란색/빨간색이 뒤바뀐다.
```python
plt.imshow(cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB))
```

---

## 3. 기초 이론을 이해하기 위한 예제 및 실습

> 아래 실습은 **순서대로 따라 하면 개념이 연결**되도록 구성했다. 각 실습 후 "확인 포인트"를 반드시 점검한다.

### 3.1 실습 환경 구축

#### 3.1.1 작업 폴더
```bash
mkdir -p ~/vision_course/day01
cd ~/vision_course/day01
```

#### 3.1.2 (옵션 A) Docker
`Dockerfile`:
```dockerfile
FROM ubuntu:22.04
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y \
    python3 python3-pip python3-venv \
    libopencv-dev libgl1 libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*
RUN pip3 install --upgrade pip && pip3 install \
    numpy opencv-python opencv-contrib-python matplotlib scikit-image jupyter
RUN pip3 install torch torchvision --index-url https://download.pytorch.org/whl/cpu
WORKDIR /workspace
CMD ["bash"]
```
```bash
docker build -t vision-course:day1 .
docker run -it --rm -v ${PWD}:/workspace vision-course:day1
```

#### 3.1.3 (옵션 B) venv
```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install --upgrade pip
pip install numpy opencv-python opencv-contrib-python matplotlib scikit-image jupyter
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
```

#### 3.1.4 환경 검증
`check_env.py`:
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

a = np.arange(12).reshape(3, 4)
print("array:\n", a)

img = np.zeros((100, 200, 3), dtype=np.uint8)
cv2.circle(img, (100, 50), 30, (0, 255, 0), -1)
print("img shape:", img.shape, "dtype:", img.dtype)
```
**확인 포인트**: 버전 출력, shape `(100,200,3)`, dtype `uint8`.

---

### 3.2 NumPy 배열 = 이미지 감각 익히기

#### 예제 2-1: 배열의 기본 속성
```python
import numpy as np

a = np.array([[1, 2, 3], [4, 5, 6]], dtype=np.uint8)
print(a)
print("ndim:", a.ndim)
print("shape:", a.shape)   # (2, 3)
print("dtype:", a.dtype)
print("size:", a.size)
```
**해설**: shape `(2,3)`은 2행 3열. 이미지라면 높이 2, 너비 3인 그레이 이미지에 해당.

#### 예제 2-2: 검은 화면/흰 화면/컬러 화면 만들기
```python
import numpy as np
import cv2

black = np.zeros((100, 200), dtype=np.uint8)        # H=100,W=200 그레이
white = np.full((100, 200), 255, dtype=np.uint8)
blue  = np.zeros((100, 200, 3), dtype=np.uint8)
blue[:, :] = (255, 0, 0)   # BGR: 파랑

cv2.imwrite("black.png", black)
cv2.imwrite("white.png", white)
cv2.imwrite("blue.png", blue)
```
**확인 포인트**: `black`은 `(100,200)`, `blue`는 `(100,200,3)`. 채널 순서가 BGR임을 기억.

#### 예제 2-3: 인덱싱/슬라이싱 = ROI
```python
img = np.zeros((100, 200, 3), dtype=np.uint8)
img[20:60, 50:120] = (0, 255, 0)  # 초록 사각형 ROI
print(img[30, 60])                # [  0 255   0]
```
**해설**: `img[y1:y2, x1:x2]`가 ROI. 값은 BGR.

#### 예제 2-4: 뷰(view)와 복사(copy)
```python
a = np.arange(12).reshape(3, 4)
b = a[:, :2]       # view
b[:] = 0
print(a[0])        # [0 0 2 3] -> 원본 변경됨

c = a[:, :2].copy() # copy
c[:] = 9
print(a[0])        # [0 0 2 3] -> 원본 유지
```
**확인 포인트**: ROI를 수정했는데 원본이 바뀌는 버그는 실무에서 매우 흔하다.

---

### 3.3 이미지 읽기/보기/저장

#### 예제 2-5: imread/imwrite 기본
```python
import cv2

img = cv2.imread("sample.jpg", cv2.IMREAD_COLOR)
if img is None:
    raise FileNotFoundError("이미지 경로 확인")

print("shape:", img.shape)
print("dtype:", img.dtype)
print("pixel(0,0) BGR:", img[0, 0])

gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
cv2.imwrite("sample_gray.png", gray)
```
**확인 포인트**: `imread` 실패 시 `None` 반환(예외가 아님). 항상 확인.

#### 예제 2-6: matplotlib으로 올바르게 표시
```python
import cv2
import matplotlib.pyplot as plt

img = cv2.imread("sample.jpg")
rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

plt.figure(figsize=(10,4))
plt.subplot(1,2,1); plt.imshow(rgb);  plt.title("RGB");  plt.axis("off")
plt.subplot(1,2,2); plt.imshow(gray, cmap="gray"); plt.title("Gray"); plt.axis("off")
plt.tight_layout()
plt.show()
```
**확인 포인트**: BGR를 그대로 imshow하면 피부/하늘 색이 이상하게 보인다.

---

### 3.4 색공간 변환과 채널

#### 예제 2-7: BGR 채널 분리
```python
import cv2
import matplotlib.pyplot as plt

img = cv2.imread("sample.jpg")
b, g, r = cv2.split(img)

plt.figure(figsize=(12,3))
for i, (ch, name) in enumerate([(r,'R'),(g,'G'),(b,'B')]):
    plt.subplot(1,3,i+1); plt.imshow(ch, cmap='gray'); plt.title(name); plt.axis('off')
plt.tight_layout(); plt.show()
```
**해설**: 빨간 물체는 R 채널에서 밝고 B 채널에서 어둡게 보이는 경향.

#### 예제 2-8: HSV로 특정 색 관찰
```python
import cv2
import matplotlib.pyplot as plt

img = cv2.imread("sample.jpg")
hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
h, s, v = cv2.split(hsv)

plt.figure(figsize=(12,3))
for i, (ch, name) in enumerate([(h,'H'),(s,'S'),(v,'V')]):
    plt.subplot(1,3,i+1); plt.imshow(ch, cmap='gray'); plt.title(name); plt.axis('off')
plt.tight_layout(); plt.show()
```
**해설**: H 채널은 "색 종류"를 나타내므로 색 분할의 기준으로 쓰기 좋다.

---

### 3.5 도형 그리기 (시각화/디버깅)

#### 예제 2-9: 박스/원/텍스트
```python
import cv2
import numpy as np

img = np.full((300, 500, 3), 255, dtype=np.uint8)
cv2.rectangle(img, (50, 50), (200, 200), (0, 255, 0), 2)    # 녹색 박스
cv2.circle(img, (350, 150), 60, (255, 0, 0), -1)             # 파란 원(채움)
cv2.line(img, (0, 0), (499, 299), (0, 0, 255), 2)            # 빨간 선
cv2.putText(img, "OpenCV", (50, 280), cv2.FONT_HERSHEY_SIMPLEX, 1.0, (0,0,0), 2)
cv2.imwrite("draw.png", img)
```
**확인 포인트**: OpenCV color는 BGR. `(255,0,0)`은 파랑.

---

### 3.6 종합 실습 (기초)

#### 실습 A: 이미지 정보 출력기
요구: 파일 경로를 받아 `(H,W,C)`, dtype, 최소/최대/평균 밝기(그레이)를 출력.

```python
import cv2
import numpy as np

def info(path):
    img = cv2.imread(path)
    if img is None:
        print("로드 실패:", path)
        return
    h, w, c = img.shape
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    print(f"path={path}")
    print(f"shape={img.shape}, dtype={img.dtype}")
    print(f"gray min={gray.min()}, max={gray.max()}, mean={gray.mean():.2f}")

info("sample.jpg")
```

#### 실습 B: ROI 크롭 + 주석 저장
```python
import cv2

img = cv2.imread("sample.jpg")
x, y, w, h = 100, 80, 200, 150
roi = img[y:y+h, x:x+w].copy()      # copy로 원본 보호
cv2.imwrite("roi.png", roi)

annot = img.copy()
cv2.rectangle(annot, (x,y), (x+w, y+h), (0,0,255), 2)
cv2.putText(annot, "ROI", (x, y-10), cv2.FONT_HERSHEY_SIMPLEX, 0.8, (0,0,255), 2)
cv2.imwrite("annot.png", annot)
```

#### 실습 C: 색공간 4분할 대시보드 저장
```python
import cv2
import numpy as np

img = cv2.imread("sample.jpg")
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
hsv  = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
rgb  = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

gray3 = cv2.cvtColor(gray, cv2.COLOR_GRAY2BGR)
hsv_show = cv2.cvtColor(hsv, cv2.COLOR_BGR2RGB)  # 시각화용(정확한 색 의미는 H/S/V 분리로 봐야 함)
top = np.hstack([cv2.resize(rgb,(320,240)), cv2.resize(gray3,(320,240))])
bot = np.hstack([cv2.resize(hsv_show,(320,240)), cv2.resize(img,(320,240))])
dash = np.vstack([top, bot])
cv2.imwrite("dashboard.png", cv2.cvtColor(dash, cv2.COLOR_RGB2BGR))
```
**주의**: HSV를 그대로 RGB처럼 보여주는 것은 "채널 구조 확인" 목적이다. 정확한 H/S/V 분석은 채널 분리로 한다.

---

## 4. 심화 이론 및 예제

### 4.1 uint8 오버플로우와 포화 연산

#### 이론
- `uint8` 범위: 0~255
- NumPy 산술(배열+배열/배열+스칼라)에서 uint8은 **모듈로 256**처럼 wrap될 수 있다.
- `cv2.add`는 **포화(saturation)**: 255 초과는 255, 0 미만은 0.

#### 예제 4-1: wrap vs saturation
```python
import numpy as np
import cv2

a = np.array([250], dtype=np.uint8)
b = np.array([10], dtype=np.uint8)

print("numpy a+b:", a + b)          # [4]  (wrap)
print("cv2.add:", cv2.add(a, b))    # [[255]] (saturate)

x = np.array([10], dtype=np.uint8)
y = np.array([20], dtype=np.uint8)
print("numpy x-y:", x - y)          # [246] (wrap)
print("cv2.subtract:", cv2.subtract(x, y))  # [[0]]
```

#### 예제 4-2: 안전한 밝기 조절
```python
import numpy as np
import cv2

img = cv2.imread("sample.jpg", cv2.IMREAD_GRAYSCALE)

# 나쁜 예(overflow 위험)
bad = img + 30

# 좋은 예 1: cv2.add
good1 = cv2.add(img, 30)

# 좋은 예 2: float/clip
good2 = np.clip(img.astype(np.int16) + 30, 0, 255).astype(np.uint8)

print((bad == good1).all())
```
**실무 포인트**: 검사 이미지 밝기 보정에서 wrap이 생기면 밝은 영역이 검게 뒤집혀 오검이 발생한다.

---

### 4.2 뷰/복사와 메모리

#### 예제 4-3: 슬라이스는 뷰
```python
import numpy as np

img = np.zeros((5,5), dtype=np.uint8)
roi = img[1:4, 1:4]
roi[:] = 255
print(img)  # 중앙이 255로 바뀜
```

#### 예제 4-4: 안전한 복사
```python
roi2 = img[1:4, 1:4].copy()
roi2[:] = 0
# img는 영향 없음
```
**실무 포인트**: 원본 보존이 필요한 검사 파이프라인에서는 `copy()`를 명시적으로 쓴다.

---

### 4.3 색공간 변환의 정확한 이해

#### 예제 4-5: BGR↔RGB 왕복
```python
import cv2

img = cv2.imread("sample.jpg")          # BGR
rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
bgr_back = cv2.cvtColor(rgb, cv2.COLOR_RGB2BGR)
print((img == bgr_back).all())           # True
```

#### 예제 4-6: HSV 값 범위(OpenCV 규칙)
```python
import cv2
import numpy as np

# 순수 빨강(BGR)
red = np.uint8([[[0,0,255]]])
hsv = cv2.cvtColor(red, cv2.COLOR_BGR2HSV)
print(hsv)  # [[[  0 255 255]]]  -> H=0, S=255, V=255
```
**주의**: OpenCV HSV 범위는 `H: 0~179`, `S: 0~255`, `V: 0~255` (일반적인 0~360,0~100,0~100과 다름).

---

### 4.4 이미지 파일 포맷과 실무 선택

| 포맷 | 압축 | 특징 | 권장 상황 |
|---|---|---|---|
| BMP | 무압축 | 크기 큼, 손실 없음 | 단순 저장 |
| PNG | 무손실 | 손실 없음, 알파 지원 | **검사 원본/라벨 마스크/스크린샷** |
| JPG/JPEG | 손실 | 작음, 블록 아티팩트 | 사진 배포(원본 비권장) |
| TIFF | 무손실/옵션 | 16-bit 지원 가능 | 산업/의료 원본 |
| WebP | 손실/무손실 | 효율적 | 웹 |

#### 예제 4-7: JPG 재저장 품질 저하 확인(개념 실습)
```python
import cv2

img = cv2.imread("sample.jpg")
for i in range(20):
    cv2.imwrite("tmp.jpg", img, [int(cv2.IMWRITE_JPEG_QUALITY), 50])
    img = cv2.imread("tmp.jpg")
cv2.imwrite("jpg_degraded.png", img)
```
**관찰**: 반복 저장 시 블록 노이즈/번짐이 누적된다. 검사 데이터셋 원본은 PNG/TIFF 권장.

---

### 4.5 해상도와 연산량

#### 예제 4-8: 크기별 처리 시간 감각
```python
import numpy as np
import time

for h,w in [(480,640), (1080,1920), (2160,3840)]:
    img = np.random.randint(0,256,(h,w),dtype=np.uint8)
    t0 = time.perf_counter()
    for _ in range(30):
        _ = img.astype(np.float32) * 1.1
    t1 = time.perf_counter()
    print(h,w, ":", round((t1-t0)*1000/30,2), "ms/frame")
```
**해설**: 픽셀 수가 4배(FullHD→4K)면 단순 연산도 대략 4배 가까이 늘어난다. 실시간 시스템에서 해상도 선택은 핵심 설계 결정.

---

### 4.6 실무에서 자주 쓰는 유틸 패턴

#### 예제 4-9: 안전한 이미지 로드(한글 경로 대응)
```python
import cv2
import numpy as np
from pathlib import Path

def imread_safe(path, flags=cv2.IMREAD_COLOR):
    path = str(path)
    img = cv2.imread(path, flags)
    if img is not None:
        return img
    # 한글/특수문자 경로 대응
    data = np.fromfile(path, dtype=np.uint8)
    img = cv2.imdecode(data, flags)
    return img

img = imread_safe("샘플_이미지.png")
print(None if img is None else img.shape)
```

#### 예제 4-10: 이미지/마스크 안전 저장
```python
import cv2
import numpy as np
from pathlib import Path

def imwrite_safe(path, img):
    path = str(path)
    ext = Path(path).suffix
    ok, buf = cv2.imencode(ext, img)
    if not ok:
        return False
    buf.tofile(path)
    return True
```

---

## 5. 이해 확인을 위한 기초 문제

> 답은 각 문항 바로 아래에 적혀 있다. 먼저 풀어보고 확인하라.

**Q1.** 디지털 이미지에서 샘플링과 양자화는 각각 무엇을 결정하는가?  
- 정답: 샘플링은 공간 해상도(픽셀 개수), 양자화는 밝기 단계(bit depth/값 범위)를 결정한다.

**Q2.** shape가 `(480, 640, 3)`인 이미지에서 높이, 너비, 채널 수는?  
- 정답: 높이(H)=480, 너비(W)=640, 채널(C)=3.

**Q3.** OpenCV에서 `imread`의 기본 색상 순서는?  
- 정답: BGR.

**Q4.** NumPy에서 `img[100, 200]`의 의미는? (x,y 관점으로도 설명)  
- 정답: row=100, col=200 픽셀. 이미지 좌표로는 x=200, y=100.

**Q5.** `uint8`이 표현할 수 있는 정수 범위는?  
- 정답: 0~255.

**Q6.** 검정색 100x200 그레이 이미지를 NumPy로 만드는 코드는?  
- 정답: `np.zeros((100, 200), dtype=np.uint8)`

**Q7.** matplotlib로 OpenCV 이미지를 올바르게 표시하려면 어떤 변환이 필요한가?  
- 정답: `cv2.cvtColor(img, cv2.COLOR_BGR2RGB)` 후 `plt.imshow`.

**Q8.** HSV에서 H, S, V는 각각 무엇을 의미하는가?  
- 정답: Hue(색상), Saturation(채도), Value(명도/밝기).

**Q9.** `cv2.rectangle(img, (50,30), (200,150), (0,255,0), 2)`에서 좌표 순서 의미는?  
- 정답: (x1,y1)=(50,30), (x2,y2)=(200,150). OpenCV 좌표는 (x,y) 순서.

**Q10.** 산업 비전의 4대 기능을 쓰시오.  
- 정답: 검사(Inspection), 측정(Measurement), 인식(Identification), 위치결정(Guidance).

---

## 6. 심화 이해를 확인하기 위한 문제

**Q1.** `np.uint8(250) + np.uint8(10)` 결과가 255가 아닐 수 있는 이유를 설명하시오.  
- 정답: uint8 산술은 256 모듈로 wrap될 수 있어 260이 아니라 4가 된다. 포화가 필요하면 `cv2.add` 또는 clip을 사용해야 한다.

**Q2.** `roi = img[0:100, 0:100]` 후 `roi[:] = 0`을 하면 원본이 바뀌는가? 이유는?  
- 정답: 바뀐다. 기본 슬라이싱은 뷰(view)일 수 있어 같은 메모리를 공유한다. 원본 보호는 `copy()`.

**Q3.** OpenCV에서 `(x,y)`와 NumPy의 `(row,col)`를 혼동하면 어떤 버그가 생기는가? 예를 들어 설명하시오.  
- 정답: 점을 찍을 위치가 전치되어 나타난다. 예를 들어 `img[y,x]`에 접근해야 할 것을 `img[x,y]`로 쓰면 세로/가로가 바뀌고, 범위를 벗어나 에러가 나거나 잘못된 픽셀을 수정한다.

**Q4.** JPG를 검사 원본으로 반복 저장하면 안 되는 이유를 기술하시오.  
- 정답: JPG는 손실 압축이라 저장할 때마다 블록 아티팩트/세부 손실이 누적된다. 치수/결함 판정에 오차를 유발할 수 있어 PNG/TIFF 등 무손실 포맷이 권장된다.

**Q5.** 흰색 배경의 검은 결함을 찾을 때 Grayscale이 RGB보다 유리한 이유는?  
- 정답: 밝기 정보만으로 충분하며 채널이 1개라 연산량이 줄고 임계값 처리 로직이 단순해진다.

**Q6.** HSV가 RGB보다 색상 분할에 유리한 이유를 H/S/V 분리 관점에서 설명하시오.  
- 정답: HSV는 색상(H)이 채도(S), 명도(V)와 분리되어 있어 목표 색의 H 범위를 지정하기 쉽다. RGB는 조명 변화 시 세 채널이 함께 흔들려 임계값 지정이 어렵다.

**Q7.** `cv2.imread()`가 `None`을 반환했을 때 흔한 원인 3가지는?  
- 정답: (1) 경로 오타/파일 없음 (2) 확장자/파일 손상 (3) 한글 경로 이슈 또는 권한 문제.

**Q8.** `dtype`을 `uint8`에서 `float32`로 바꿔 연산하는 이유 2가지를 쓰시오.  
- 정답: (1) 오버플로우/언더플로우 방지 (2) 소수점 연산/정규화/딥러닝 입력 등 정밀 연산 가능.

**Q9.** 1920x1080 컬러(uint8) 이미지의 대략적인 메모리 크기는?  
- 정답: 1920*1080*3 = 6,220,800 bytes ≈ 약 5.93 MB (순수 픽셀 데이터 기준).

**Q10.** `cv2.add(img, 30)`와 `np.clip(img.astype(np.int16)+30,0,255).astype(np.uint8)`는 결과가 같은가? 어떤 상황에서 후자가 필요한가?  
- 정답: 이 경우 결과는 같다. 후자는 여러 단계의 복합 수식(가중합, 감산, 스케일링 등)을 직접 제어해야 할 때 필요하다.

---

## 7. 실무에서 많이 사용되는 문제들과 정답

### 7.1 환경/입출력

**P1. 문제:** `cv2.imread()`가 계속 `None`을 반환한다.  
- **원인:** 경로 오류, 한글 경로, 파일 손상, 작업 디렉터리 불일치.
- **해결:** `os.path.exists(path)` 확인, 절대경로 사용, `np.fromfile`+`cv2.imdecode` 사용, 현재 작업 디렉터리 출력(`os.getcwd()`).

**P2. 문제:** `cv2.imshow()`가 오류를 내거나 창이 안 뜬다(서버/도커).  
- **원인:** GUI 백엔드 없음(헤드리스).
- **해결:** `matplotlib`로 표시하거나 결과를 `cv2.imwrite()`로 저장. Docker면 X11/WSLg 설정 필요.

**P3. 문제:** matplotlib에서 이미지 색이 파랗게/붉게 이상하다.  
- **원인:** BGR 이미지를 RGB로 착각.
- **해결:** `plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))`.

**P4. 문제:** 저장한 PNG는 괜찮은데 JPG는 품질이 나빠진다.  
- **원인:** JPG 손실 압축.
- **해결:** 검사/라벨/중간 결과는 PNG/TIFF. JPG는 배포용에만 사용.

### 7.2 픽셀/배열

**P5. 문제:** 밝기를 더했더니 흰 부분이 검게 변했다.  
- **원인:** uint8 wrap-around.
- **해결:** `cv2.add(img, value)` 또는 `np.clip(img.astype(np.int16)+value, 0, 255).astype(np.uint8)`.

**P6. 문제:** ROI를 수정했는데 원본 이미지도 같이 바뀌었다.  
- **원인:** NumPy 슬라이스가 뷰(view).
- **해결:** `roi = img[y:y+h, x:x+w].copy()`.

**P7. 문제:** `cv2.circle` 좌표를 넣었는데 위치가 이상하다.  
- **원인:** `(x,y)`와 `(row,col)` 혼동.
- **해결:** 배열 접근은 `img[y, x]`, OpenCV 그리기는 `(x, y)`.

### 7.3 색공간/실무

**P8. 문제:** RGB에서 빨간색을 임계값으로 잡았는데 조명에 너무 민감하다.  
- **원인:** RGB는 밝기 변화에 취약.
- **해결:** HSV로 변환 후 H/S/V 범위를 분리해 `cv2.inRange()` 적용. 조명 고정도 병행.

**P9. 문제:** 그레이 변환 후 저장했더니 3채널로 바뀌어 보이거나 반대로 에러가 난다.  
- **원인:** 저장/표시 함수가 기대하는 채널 수 차이.
- **해결:** `img.shape`와 `ndim` 확인. 필요 시 `cv2.cvtColor(gray, cv2.COLOR_GRAY2BGR)`.

**P10. 문제:** 대용량 이미지 처리 시 FPS가 너무 낮다.  
- **원인:** 해상도 과다, 불필요한 복사, Python 루프 사용.
- **해결:** 해상도 축소/ROI 제한, NumPy 벡터화, 필요한 dtype만 사용, 파이프라인 단계별 시간 측정.

### 7.4 현장 체크리스트 (요약)
- [ ] 입력 이미지 `None` 체크 했는가
- [ ] `shape/dtype` 출력해 확인했는가
- [ ] BGR/RGB 혼동 없는가
- [ ] uint8 오버플로우 가능성 없는가
- [ ] ROI가 view인지 copy인지 의도대로인가
- [ ] 원본 데이터는 무손실 포맷으로 저장하는가
- [ ] 처리 시간(ms/frame) 측정했는가

---

## 8. 실습 과제 (당일 제출용)

### 과제 A (기초)
샘플 이미지 1장을 골라 다음을 수행하라.
1. 원본 shape/dtype/min/max/mean 출력
2. Gray, HSV, RGB 버전 저장
3. 중앙 200x200 ROI를 잘라 저장
4. 원본에 ROI 사각형과 텍스트를 표시해 저장

### 과제 B (응용)
밝기 +50 보정을 `numpy +`, `cv2.add`, `clip 방식` 세 가지로 만들고 결과를 비교하라.  
- 어떤 방식에서 깨짐이 생기는지 캡처/설명 포함.

### 과제 C (실무 감각)
검사 원본을 JPG로 30회 반복 저장했을 때와 PNG로 30회 반복 저장했을 때의 차이를 비교하라.  
- 파일 크기, 육안 품질, 왜 원본 포맷이 중요한지 5줄 이내로 정리.

---

## 9. 다음 시간 예고

**Day 2 — OpenCV 기초 심화: 기하 변환 · 비디오/웹캠 · 이벤트 · 산술연산/마스킹**
- 아핀/원근 변환의 수학적 의미를 먼저 이해
- 실환경(문서 스캔, 카메라 시점 보정) 예제로 연결
- 실시간 비디오 처리와 FPS 측정
- 마우스/트랙바로 인터랙티브 비전 도구 만들기
