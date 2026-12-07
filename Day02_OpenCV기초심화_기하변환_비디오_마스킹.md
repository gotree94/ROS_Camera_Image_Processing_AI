# Day 2 — OpenCV 기초 심화: 기하 변환 · 비디오/웹캠 · 이벤트 · 산술연산/마스킹

> **1주차 2일차** | 총 학습시간 **11시간** (이론 4.5h / 실습 5.5h / 복습·평가 1h)  
> **핵심 목표**: 이미지를 원하는 위치/시점으로 변환하고, 실시간 카메라 영상을 다루며, 마스크로 필요한 영역만 추출할 수 있다.  
> **전제**: Day 1 (ndarray, shape/dtype, BGR/HSV, ROI, 기본 I/O)

---

## 0. 오늘의 학습 목표

1. 2D 기하 변환(이동/회전/스케일/전단/아핀/원근)의 수학적 의미를 설명할 수 있다.
2. `warpAffine`과 `warpPerspective`의 차이, 필요한 대응점 수, 사용 상황을 구분할 수 있다.
3. 보간법(Nearest/Linear/Area/Cubic/Lanczos)의 원리와 선택 기준을 설명할 수 있다.
4. `VideoCapture`/`VideoWriter`로 실시간 카메라/영상 파일을 처리하고 FPS를 측정할 수 있다.
5. 마우스/트랙바 이벤트로 인터랙티브 비전 도구를 만들 수 있다.
6. 이미지 산술(`cv2.add/subtract/addWeighted/absdiff`)과 NumPy 연산의 차이를 설명할 수 있다.
7. 마스크/비트 연산/HSV `inRange`로 특정 색상/영역을 안정적으로 추출할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–09:30 (0.5h) | 복습 | Day 1 핵심 확인(좌표계/BGR/uint8) |
| 09:30–11:00 (1.5h) | 기초 이론 | 기하 변환 수학(행렬, 동차좌표, 아핀/원근) |
| 11:00–12:30 (1.5h) | 기초 실습 | 이동/회전/크기조절/뒤집기/아핀 |
| 12:30–13:20 | 점심 | |
| 13:20–14:30 (1.2h) | 기초 이론+실습 | 원근 변환, 보간법, 비디오 캡처 |
| 14:30–15:30 (1.0h) | 실습 | 웹캠/FPS/영상 저장/키 입력 |
| 15:30–16:30 (1.0h) | 기초 실습 | 마우스 이벤트/트랙바 |
| 16:30–16:40 | 휴식 | |
| 16:40–18:10 (1.5h) | 심화 이론+예제 | 산술연산/오버플로우/블렌딩/마스크/HSV/성능 |
| 18:10–20:00 (1.8h) | 종합 실습 | 실시간 HSV 필터 앱 + 문서 원근 보정 |
| 20:00–21:00 (1.0h) | 평가/정리 | 기초·심화·실무 문제 풀이 및 해설 |

---

## 2. 기초 이론

### 2.1 기하 변환이란

기하 변환(Geometric Transform)은 이미지의 **픽셀 위치(좌표)** 를 바꾸는 연산이다. 밝기값 자체를 바꾸는 점 연산(밝기/대비)과 구분된다.

#### 왜 필요한가?
- **카메라 설치 오차 보정**: 기울어진 카메라 영상 수평 맞춤
- **ROI 정규화**: 검사 대상 크기/위치를 통일
- **원근 보정**: 비스듬히 찍힌 라벨/명판을 정면으로 펼침
- **데이터 증강**: 딥러닝 학습용 회전/이동/스케일 이미지 생성
- **좌표 정렬**: 카메라 좌표와 로봇/기준 좌표를 맞춤(후속 Day 5, 12와 연결)

### 2.2 2D 좌표와 행렬

2D 점 `(x, y)`를 이동/회전/확대하려면 행렬 연산이 편하다.  
문제는 "이동(translation)"은 단순 2x2 행렬 곱만으로 표현이 안 된다는 점이다. 이를 해결하기 위해 **동차좌표(homogeneous coordinates)** 를 쓴다.

#### 동차좌표
점 `(x, y)`를 `(x, y, 1)`로 확장한다. 그러면 이동까지 하나의 행렬로 표현 가능.

```
[x']   [a  b  tx] [x]
[y'] = [c  d  ty] [y]
[1 ]   [0  0   1] [1]
```

- `tx, ty`: 이동
- `a,b,c,d`: 회전/스케일/전단(선형 변환)
- OpenCV의 `warpAffine`은 위 3x3 중 상위 2행(2x3)만 사용한다.

### 2.3 기본 변환 종류

| 변환 | 의미 | 보존 성질 | 필요 정보 |
|---|---|---|---|
| Translation(이동) | 위치 이동 | 형태/크기/각도 보존 | tx, ty |
| Scale(크기) | 확대/축소 | 비율(균등 시) 보존 | sx, sy |
| Rotation(회전) | 기준점 중심 회전 | 크기/형태 보존 | center, angle |
| Shear(전단) | 한 축으로 기울임 | 평행선 보존 | shear factor |
| Affine(아핀) | 위 변환의 선형 결합 | **평행선 보존** | 대응점 3쌍 |
| Perspective(원근) | 원근 투영 | **직선만 보존**(평행선 X) | 대응점 4쌍 |

### 2.4 아핀 변환 (Affine)

아핀 변환은 2x3 행렬:
```
M = [[a, b, tx],
     [c, d, ty]]
```
점 `(x,y)`는 다음으로 이동:
```
x' = a*x + b*y + tx
y' = c*x + d*y + ty
```

- 미지수 6개(a,b,c,d,tx,ty) → 식 6개 필요 → **점 3쌍**이면 결정.
- OpenCV: `M = cv2.getAffineTransform(srcTri, dstTri)`

### 2.5 원근 변환 (Perspective)

원근 변환은 3x3 호모그래피 행렬 `H`를 사용한다.
```
[x']   [h11 h12 h13] [x]
[y'] ~ [h21 h22 h23] [y]   (스케일까지 포함되는 동차좌표)
[w']   [h31 h32  h33] [1]

실제 좌표 = (x'/w', y'/w')
```

- 미지수 8개(스케일 자유도 제외) → **점 4쌍** 필요.
- OpenCV: `H = cv2.getPerspectiveTransform(srcQuad, dstQuad)`

#### 언제 아핀/원근을 쓰나?
- **아핀**: 평행한 문서 가장자리가 영상에서도 평행하게 보일 때(약한 기울임/회전/스케일)
- **원근**: 카메라를 비스듬히 봐서 사각형이 사다리꼴처럼 보일 때(원근 왜곡)

### 2.6 보간법(Interpolation)

변환 후 목적지 픽셀 위치가 원본에서 정수 좌표에 딱 맞지 않을 수 있다. 이때 주변 픽셀로 값을 추정하는 것이 보간법이다.

| 방법 | 원리 | 속도 | 품질/특성 | 추천 |
|---|---|---|---|---|
| INTER_NEAREST | 가장 가까운 픽셀 1개 | 가장 빠름 | 계단 현상, 값 보존 | 마스크/라벨 |
| INTER_LINEAR | 주변 4개 선형 보간 | 빠름 | 무난 | 일반 영상(기본) |
| INTER_AREA | 영역 평균 | 보통 | 축소 시 aliasing 감소 | **축소** |
| INTER_CUBIC | 주변 16개 3차 보간 | 느림 | 선명/부드러움 | 확대 |
| INTER_LANCZOS4 | 더 넓은 영역 | 가장 느림 | 고품질 | 고품질 확대/축소 |

**실무 규칙**
- 라벨/세그멘테이션 마스크를 리사이즈할 때는 **NEAREST** (클래스 값이 섞이면 안 됨)
- 일반 이미지 축소는 **AREA**
- 일반 이미지 확대는 **LINEAR/CUBIC**

### 2.7 비디오의 기초

비디오는 시간축으로 연속된 이미지 프레임의 집합이다.

- **FPS (Frames Per Second)**: 초당 프레임 수. 30fps면 1프레임 약 33ms.
- **해상도**: 프레임 크기(WxH)
- **코덱/컨테이너**: mp4/avi 등. `VideoWriter`의 fourcc로 지정.
- 실시간 처리에서는 `처리시간 < 1/FPS` 이어야 프레임 드랍이 없다.

### 2.8 이미지 산술과 마스크의 원리

#### 산술 연산
- 밝기 조절: `I' = I + b`
- 대비 조절: `I' = a*I + b`
- 두 영상 합성: `I' = alpha*I1 + beta*I2 + gamma`
- 차분: `I' = |I1 - I2|` (변화 감지)

#### uint8 주의
- NumPy 덧셈: wrap 가능
- OpenCV `add/subtract`: saturation(0~255 클램프)

#### 마스크(mask)
마스크는 "어디를 처리할지"를 지정하는 이진/그레이 이미지다.
- 흰색(255): 관심 영역
- 검정(0): 비관심 영역

`bitwise_and(src, src, mask=mask)`는 mask가 255인 픽셀만 남긴다.

#### HSV 기반 색 분리
RGB/BGR는 조명 변화에 민감하다. HSV는 H(색상)로 색을 분리하기 쉬워서 색 검출에 자주 사용한다.
```python
mask = cv2.inRange(hsv, lower, upper)
```
주의: 빨강은 H 범위가 0 근처와 179 근처로 나뉜다(두 마스크 OR 필요).

---

## 3. 기초 이론을 이해하기 위한 예제 및 실습

### 3.1 이동(Translation)

#### 예제 3-1: 기본 이동
```python
import cv2
import numpy as np

img = cv2.imread("sample.jpg")
h, w = img.shape[:2]

M = np.float32([[1, 0, 100],   # x로 +100
                [0, 1, 50]])   # y로 +50
shifted = cv2.warpAffine(img, M, (w, h))

cv2.imwrite("shifted.png", shifted)
```
**확인 포인트**: 이미지가 오른쪽으로 100, 아래로 50 이동. 빈 공간은 검정(기본).

#### 예제 3-2: 이동 + borderValue
```python
shifted2 = cv2.warpAffine(img, M, (w, h), borderValue=(255,255,255))
```
**해설**: 빈 영역을 흰색으로 채움. 산업 영상에서 배경색을 맞출 때 유용.

---

### 3.2 회전(Rotation)

#### 예제 3-3: 중심 회전
```python
import cv2

img = cv2.imread("sample.jpg")
h, w = img.shape[:2]
center = (w//2, h//2)

M = cv2.getRotationMatrix2D(center, angle=30, scale=1.0)
rot = cv2.warpAffine(img, M, (w, h))
cv2.imwrite("rot30.png", rot)
```
**확인 포인트**: 양수 angle은 반시계 방향(OpenCV 기준). 모서리가 잘릴 수 있다.

#### 예제 3-4: 잘림 방지 회전
```python
import cv2
import numpy as np

img = cv2.imread("sample.jpg")
h, w = img.shape[:2]
center = (w/2, h/2)
angle = 30

M = cv2.getRotationMatrix2D(center, angle, 1.0)
cos = abs(M[0,0]); sin = abs(M[0,1])
new_w = int((h*sin) + (w*cos))
new_h = int((h*cos) + (w*sin))
M[0,2] += (new_w/2) - center[0]
M[1,2] += (new_h/2) - center[1]

rot = cv2.warpAffine(img, M, (new_w, new_h), borderValue=(0,0,0))
cv2.imwrite("rot_full.png", rot)
```
**해설**: 회전 후 바운딩 박스를 다시 계산해 캔버스를 키운다.

---

### 3.3 크기 조절(Resize)과 뒤집기

#### 예제 3-5: resize
```python
import cv2

img = cv2.imread("sample.jpg")
small = cv2.resize(img, (320, 240), interpolation=cv2.INTER_AREA)
big   = cv2.resize(img, None, fx=1.5, fy=1.5, interpolation=cv2.INTER_CUBIC)
cv2.imwrite("small.jpg", small)
cv2.imwrite("big.jpg", big)
```
**확인 포인트**: `resize`는 `(width, height)` 순서.

#### 예제 3-6: flip
```python
flip_h = cv2.flip(img, 1)   # 좌우
flip_v = cv2.flip(img, 0)   # 상하
flip_b = cv2.flip(img, -1)  # 둘 다
```

---

### 3.4 아핀 변환

#### 예제 3-7: 3점 대응 아핀
```python
import cv2
import numpy as np

img = cv2.imread("sample.jpg")
h, w = img.shape[:2]

src = np.float32([[50,50], [200,50], [50,200]])
dst = np.float32([[10,100], [200,50], [100,250]])

M = cv2.getAffineTransform(src, dst)
out = cv2.warpAffine(img, M, (w, h))

# 시각화용 점 표시
vis = img.copy()
for p in src:
    cv2.circle(vis, tuple(p.astype(int)), 5, (0,0,255), -1)
cv2.imwrite("affine_out.png", out)
cv2.imwrite("affine_src.png", vis)
```
**해설**: 3점이 어디로 이동하는지 지정하면 나머지 전체 픽셀의 이동이 선형으로 결정된다.

---

### 3.5 원근 변환

#### 예제 3-8: 문서/명판 정면화
```python
import cv2
import numpy as np

img = cv2.imread("doc.jpg")
# 원본의 4개 꼭짓점 (좌상, 우상, 우하, 좌하) - 직접 좌표 확인 필요
src = np.float32([[120, 80], [420, 100], [450, 380], [90, 350]])

width, height = 400, 250
dst = np.float32([[0,0], [width-1,0], [width-1,height-1], [0,height-1]])

Hmat = cv2.getPerspectiveTransform(src, dst)
warp = cv2.warpPerspective(img, Hmat, (width, height))
cv2.imwrite("warped_doc.png", warp)
```
**확인 포인트**: src 점 순서와 dst 점 순서가 반드시 대응해야 한다.

#### 예제 3-9: 점 순서 자동 정렬(실무에서 중요)
```python
import numpy as np

def order_points(pts):
    pts = np.array(pts, dtype=np.float32)
    s = pts.sum(axis=1)
    diff = np.diff(pts, axis=1)
    tl = pts[np.argmin(s)]
    br = pts[np.argmax(s)]
    tr = pts[np.argmin(diff)]
    bl = pts[np.argmax(diff)]
    return np.array([tl, tr, br, bl], dtype=np.float32)
```
**해설**: 클릭 순서가 뒤죽박죽이어도 좌상-우상-우하-좌하로 정렬.

---

### 3.6 비디오/웹캠

#### 예제 3-10: 웹캠 프레임 읽기 + FPS
```python
import cv2
import time

cap = cv2.VideoCapture(0)
if not cap.isOpened():
    raise RuntimeError("카메라 열기 실패")

prev = time.time()
while True:
    ret, frame = cap.read()
    if not ret:
        break

    now = time.time()
    fps = 1 / (now - prev + 1e-6)
    prev = now

    cv2.putText(frame, f"FPS: {fps:.1f}", (10, 30),
                cv2.FONT_HERSHEY_SIMPLEX, 1, (0,255,0), 2)
    cv2.imshow("cam", frame)

    key = cv2.waitKey(1) & 0xFF
    if key == 27:  # ESC
        break

cap.release()
cv2.destroyAllWindows()
```

#### 예제 3-11: 영상 저장
```python
import cv2

cap = cv2.VideoCapture(0)
w = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH))
h = int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT))
fps = 20.0

fourcc = cv2.VideoWriter_fourcc(*'mp4v')
out = cv2.VideoWriter("output.mp4", fourcc, fps, (w, h))

while cap.isOpened():
    ret, frame = cap.read()
    if not ret: break
    out.write(frame)
    cv2.imshow("rec", frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release(); out.release(); cv2.destroyAllWindows()
```
**주의**: `out.write()` 프레임 크기는 VideoWriter 설정 `(w,h)`와 같아야 한다.

---

### 3.7 마우스 이벤트 / 트랙바

#### 예제 3-12: 마우스로 점 찍기
```python
import cv2
import numpy as np

img = cv2.imread("sample.jpg")
pts = []

def on_mouse(event, x, y, flags, param):
    if event == cv2.EVENT_LBUTTONDOWN:
        pts.append((x,y))
        cv2.circle(img, (x,y), 5, (0,0,255), -1)
        cv2.imshow("img", img)
        print("clicked:", x, y)

cv2.imshow("img", img)
cv2.setMouseCallback("img", on_mouse)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

#### 예제 3-13: 트랙바로 임계값 조절
```python
import cv2

img = cv2.imread("sample.jpg", cv2.IMREAD_GRAYSCALE)

def nothing(x):
    pass

cv2.namedWindow("th")
cv2.createTrackbar("T", "th", 127, 255, nothing)

while True:
    t = cv2.getTrackbarPos("T", "th")
    _, bin_img = cv2.threshold(img, t, 255, cv2.THRESH_BINARY)
    cv2.imshow("th", bin_img)
    if cv2.waitKey(1) & 0xFF == 27:
        break
cv2.destroyAllWindows()
```
**해설**: 실무에서 파라미터 튜닝할 때 트랙바는 매우 유용하다.

---

### 3.8 산술 연산과 마스크

#### 예제 3-14: 밝기/대비
```python
import cv2
import numpy as np

img = cv2.imread("sample.jpg")

bright = cv2.add(img, 50)
dark   = cv2.subtract(img, 50)
contrast = cv2.convertScaleAbs(img, alpha=1.5, beta=0)  # alpha=대비, beta=밝기

cv2.imwrite("bright.png", bright)
cv2.imwrite("dark.png", dark)
cv2.imwrite("contrast.png", contrast)
```

#### 예제 3-15: 합성(addWeighted)
```python
import cv2
img1 = cv2.imread("img1.jpg")
img2 = cv2.imread("img2.jpg")
img2 = cv2.resize(img2, (img1.shape[1], img1.shape[0]))
blend = cv2.addWeighted(img1, 0.7, img2, 0.3, 0)
cv2.imwrite("blend.jpg", blend)
```

#### 예제 3-16: 차분(absdiff)
```python
import cv2
img1 = cv2.imread("before.jpg")
img2 = cv2.imread("after.jpg")
img2 = cv2.resize(img2, (img1.shape[1], img1.shape[0]))
diff = cv2.absdiff(img1, img2)
gray = cv2.cvtColor(diff, cv2.COLOR_BGR2GRAY)
_, mask = cv2.threshold(gray, 30, 255, cv2.THRESH_BINARY)
cv2.imwrite("diff_mask.png", mask)
```
**해설**: 정적인 배경에서 변화 영역 검출의 기본.

#### 예제 3-17: 비트연산 마스크
```python
import cv2
import numpy as np

img = cv2.imread("sample.jpg")
h, w = img.shape[:2]
mask = np.zeros((h,w), dtype=np.uint8)
cv2.circle(mask, (w//2, h//2), min(h,w)//4, 255, -1)

roi = cv2.bitwise_and(img, img, mask=mask)
cv2.imwrite("masked_roi.png", roi)
```

#### 예제 3-18: HSV 색 검출
```python
import cv2
import numpy as np

img = cv2.imread("sample.jpg")
hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)

# 예: 녹색 범위(환경에 따라 조정)
lower = np.array([35, 70, 70])
upper = np.array([85, 255, 255])
mask = cv2.inRange(hsv, lower, upper)
result = cv2.bitwise_and(img, img, mask=mask)

cv2.imwrite("green_mask.png", mask)
cv2.imwrite("green_only.png", result)
```

---

## 4. 심화 이론 및 예제

### 4.1 변환 행렬을 직접 해석하기

#### 예제 4-1: 이동 행렬 분해
```python
import cv2
import numpy as np

M = np.float32([[1, 0, 100],
                [0, 1,  50]])
# x' = 1*x + 0*y + 100
# y' = 0*x + 1*y + 50
print(M)
```
의미: x는 그대로, y도 그대로, 대신 x에 100, y에 50 평행이동.

#### 예제 4-2: 회전 행렬 값 확인
```python
M = cv2.getRotationMatrix2D((0,0), 90, 1.0)
print(M)
# 대략 [[0,1,0],[-1,0,0]] 형태에 가까운 값(부동소수)
```
90도 회전 시 좌표가 어떻게 바뀌는지 수치로 확인.

### 4.2 원근 변환의 실무 함정

#### 예제 4-3: 대응점 순서가 틀렸을 때
```python
# 일부러 순서를 섞음
src = np.float32([[120,80],[450,380],[420,100],[90,350]])  # 순서 엉망
dst = np.float32([[0,0],[400,0],[400,250],[0,250]])
Hmat = cv2.getPerspectiveTransform(src, dst)
# 결과가 꼬여서 나옴 -> 순서 일치가 핵심
```
**교훈**: 원근 변환 품질 문제의 상당수는 "좌표 순서 불일치".

#### 예제 4-4: 자동 문서 스캐너(클릭 4점)
```python
import cv2
import numpy as np

img = cv2.imread("doc.jpg")
orig = img.copy()
pts = []

def order_points(pts):
    pts = np.array(pts, dtype=np.float32)
    s = pts.sum(axis=1)
    diff = np.diff(pts, axis=1)
    return np.array([pts[np.argmin(s)], pts[np.argmin(diff)],
                     pts[np.argmax(s)], pts[np.argmax(diff)]], dtype=np.float32)

def on_mouse(event, x, y, flags, param):
    global pts, img
    if event == cv2.EVENT_LBUTTONDOWN and len(pts) < 4:
        pts.append([x,y])
        cv2.circle(img, (x,y), 5, (0,0,255), -1)
        cv2.imshow("pick4", img)
        if len(pts) == 4:
            src = order_points(pts)
            w, h = 400, 250
            dst = np.float32([[0,0],[w-1,0],[w-1,h-1],[0,h-1]])
            Hm = cv2.getPerspectiveTransform(src, dst)
            warped = cv2.warpPerspective(orig, Hm, (w,h))
            cv2.imshow("warped", warped)

cv2.imshow("pick4", img)
cv2.setMouseCallback("pick4", on_mouse)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

### 4.3 보간법 차이 실험

#### 예제 4-5: 확대 시 보간 비교
```python
import cv2
import numpy as np

img = np.zeros((50,50,3), dtype=np.uint8)
cv2.circle(img, (25,25), 15, (255,255,255), 1)
cv2.line(img, (0,25), (49,25), (0,255,0), 1)

nearest = cv2.resize(img, (300,300), interpolation=cv2.INTER_NEAREST)
linear  = cv2.resize(img, (300,300), interpolation=cv2.INTER_LINEAR)
cubic   = cv2.resize(img, (300,300), interpolation=cv2.INTER_CUBIC)

cv2.imwrite("z_nearest.png", nearest)
cv2.imwrite("z_linear.png", linear)
cv2.imwrite("z_cubic.png", cubic)
```
**관찰**: nearest는 계단, linear는 부드럽지만 약간 흐림, cubic은 더 자연스러움.

#### 예제 4-6: 마스크는 반드시 NEAREST
```python
import cv2
import numpy as np

mask = np.zeros((100,100), dtype=np.uint8)
mask[20:80, 20:80] = 255  # 클래스 255

bad = cv2.resize(mask, (50,50), interpolation=cv2.INTER_LINEAR)
good = cv2.resize(mask, (50,50), interpolation=cv2.INTER_NEAREST)

print("linear unique:", np.unique(bad)[:10])   # 중간값 생김
print("nearest unique:", np.unique(good))      # 0,255만 유지
```
**핵심**: 분할 마스크를 linear로 줄이면 경계에 127 같은 이상한 값이 생겨 라벨이 깨진다.

### 4.4 실시간 처리 성능 감각

#### 예제 4-7: 처리 시간 측정
```python
import cv2, time

cap = cv2.VideoCapture(0)
while True:
    ret, frame = cap.read()
    if not ret: break

    t0 = time.perf_counter()
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    blur = cv2.GaussianBlur(gray, (5,5), 0)
    edges = cv2.Canny(blur, 50, 150)
    t1 = time.perf_counter()

    ms = (t1-t0)*1000
    cv2.putText(frame, f"{ms:.2f} ms", (10,30),
                cv2.FONT_HERSHEY_SIMPLEX, 1, (0,255,0), 2)
    cv2.imshow("frame", frame)
    cv2.imshow("edges", edges)
    if cv2.waitKey(1) & 0xFF == 27: break
cap.release(); cv2.destroyAllWindows()
```
**해설**: `ms`가 33ms(30fps 기준)를 넘는지 확인하는 습관이 중요.

### 4.5 HSV 마스크의 실무형 구현

#### 예제 4-8: 빨강은 두 구간
```python
import cv2
import numpy as np

img = cv2.imread("sample.jpg")
hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)

lower1 = np.array([0, 100, 100]); upper1 = np.array([10, 255, 255])
lower2 = np.array([160,100, 100]); upper2 = np.array([179,255,255])

mask1 = cv2.inRange(hsv, lower1, upper1)
mask2 = cv2.inRange(hsv, lower2, upper2)
mask = cv2.bitwise_or(mask1, mask2)

result = cv2.bitwise_and(img, img, mask=mask)
```

#### 예제 4-9: 마스크 노이즈 정리(모폴로지 맛보기)
```python
import cv2
import numpy as np

kernel = np.ones((5,5), np.uint8)
mask_clean = cv2.morphologyEx(mask, cv2.MORPH_OPEN, kernel)   # 작은 점 제거
mask_clean = cv2.morphologyEx(mask_clean, cv2.MORPH_CLOSE, kernel) # 구멍 메움
```
**해설**: Day 3에서 자세히 배우지만, 실무에서는 색 마스크 후 노이즈 정리가 거의 필수.

### 4.6 배경 차분의 개념

#### 예제 4-10: 단순 배경 차분
```python
import cv2

cap = cv2.VideoCapture(0)
ret, bg = cap.read()
bg_gray = cv2.cvtColor(bg, cv2.COLOR_BGR2GRAY)
bg_gray = cv2.GaussianBlur(bg_gray, (5,5), 0)

while True:
    ret, frame = cap.read()
    if not ret: break
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    gray = cv2.GaussianBlur(gray, (5,5), 0)

    diff = cv2.absdiff(bg_gray, gray)
    _, th = cv2.threshold(diff, 30, 255, cv2.THRESH_BINARY)

    cv2.imshow("diff", th)
    if cv2.waitKey(1) & 0xFF == 27: break

cap.release(); cv2.destroyAllWindows()
```
**해설**: 고정 카메라에서 움직임/이물 검출의 가장 기초적인 형태. 조명 변화에 약하다는 한계가 있다.

---

## 5. 이해 확인을 위한 기초 문제

**Q1.** 이동 변환을 나타내는 2x3 아핀 행렬의 일반 형태를 쓰시오.  
- 정답: `[[1,0,tx],[0,1,ty]]`

**Q2.** `cv2.getRotationMatrix2D(center, angle, scale)`에서 angle의 양수 방향은?  
- 정답: 반시계 방향(counter-clockwise).

**Q3.** 아핀 변환과 원근 변환에 필요한 최소 대응점 수는 각각 몇 개인가?  
- 정답: 아핀 3쌍, 원근 4쌍.

**Q4.** `cv2.resize`의 크기 인자는 `(height, width)`인가 `(width, height)`인가?  
- 정답: `(width, height)`.

**Q5.** 축소 시 일반적으로 권장되는 보간법은?  
- 정답: `cv2.INTER_AREA`.

**Q6.** `cv2.VideoCapture(0)`에서 0의 의미는?  
- 정답: 기본 카메라(첫 번째 카메라 장치) 인덱스.

**Q7.** `cv2.waitKey(1)`의 역할은?  
- 정답: 1ms 동안 키 입력을 기다리며, 영상 창 갱신/이벤트 처리를 위해 필요하다.

**Q8.** `cv2.add()`와 NumPy `+`의 차이는?  
- 정답: `cv2.add()`는 0~255 포화(saturation), NumPy `+`는 uint8에서 wrap-around 가능.

**Q9.** 마스크 기반으로 관심 영역만 남기는 대표 함수 호출 형태는?  
- 정답: `cv2.bitwise_and(src, src, mask=mask)`.

**Q10.** HSV에서 OpenCV의 H 범위는?  
- 정답: 0~179.

---

## 6. 심화 이해를 확인하기 위한 문제

**Q1.** 원근 변환에서 대응점 순서가 틀리면 결과가 어떻게 되는가? 예방 방법은?  
- 정답: 영상이 꼬이거나 접힌 것처럼 왜곡된다. `order_points`로 좌상/우상/우하/좌하를 정렬해 src-dst 순서를 일치시킨다.

**Q2.** 분할 마스크를 확대할 때 `INTER_LINEAR`를 쓰면 안 되는 이유는?  
- 정답: 클래스 경계에 0과 255 사이 중간값이 생겨 라벨이 오염된다. 마스크는 `INTER_NEAREST`를 사용해야 한다.

**Q3.** 회전 후 영상이 잘리는 이유와 해결 방법을 설명하시오.  
- 정답: 출력 캔버스 크기가 원본과 같기 때문이다. 회전된 코너 좌표를 기준으로 새 캔버스 크기를 계산하고, 변환행렬의 이동 성분을 보정한다.

**Q4.** 실시간 처리에서 FPS가 목표보다 낮을 때 점검할 항목 3가지를 쓰시오.  
- 정답: (1) 입력 해상도 과다 (2) 프레임마다 불필요한 복사/연산 (3) 무거운 알고리즘(큰 커널, 반복 연산) 또는 디스크 I/O 병목. 해상도 축소, ROI 처리, 벡터화, 단계별 시간 측정을 적용.

**Q5.** 빨간색 검출에서 HSV 마스크를 하나만 쓰면 놓치는 이유는?  
- 정답: 빨강의 Hue가 0 근처와 179 근처로 양 끝에 걸쳐 분포한다. 두 범위를 각각 `inRange`로 만들고 `bitwise_or`로 합쳐야 한다.

**Q6.** `absdiff` 기반 변화 검출이 조명 변화에 약한 이유는?  
- 정답: 조명 변화도 픽셀 값 차이를 만들기 때문에 실제 물체 변화와 구분되지 않는다. 배경 모델링/조명 정규화/임계값 전략이 필요하다.

**Q7.** `warpAffine`과 `warpPerspective`의 기하학적 차이를 "평행선" 관점에서 설명하시오.  
- 정답: 아핀은 평행선을 보존하지만, 원근은 평행선이 소실점으로 수렴할 수 있어 보존되지 않는다(직선성은 보존).

**Q8.** `cv2.convertScaleAbs`는 어떤 상황에서 유용한가?  
- 정답: 대비(alpha)와 밝기(beta)를 동시에 조절하면서 결과를 uint8로 안전하게(절대값+포화) 변환할 때 유용하다.

**Q9.** 동차좌표를 쓰는 이유를 한 문장으로 설명하시오.  
- 정답: 이동을 포함한 변환을 하나의 행렬 곱으로 통일해 표현/합성하기 위해서다.

**Q10.** 카메라 영상에서 ROI를 먼저 자르고 처리하면 얻는 이점 2가지는?  
- 정답: (1) 연산량 감소로 속도 향상 (2) 배경 노이즈 제거로 검출 안정성 향상.

---

## 7. 실무에서 많이 사용되는 문제들과 정답

### 7.1 기하 변환

**P1. 문제:** 회전했더니 모서리가 잘린다.  
- **원인:** 출력 캔버스가 원본 크기.
- **해결:** 회전 후 바운딩 크기 계산 + 이동 보정(예제 3-4).

**P2. 문제:** 원근 보정 결과가 찌그러진다.  
- **원인:** src/dst 점 대응 순서 오류, 점 좌표 부정확.
- **해결:** 4점을 시각적으로 찍어 확인, `order_points()` 적용, dst 크기를 실제 비율에 맞게 설정.

**P3. 문제:** 리사이즈 후 엣지가 깨진다.  
- **원인:** 보간법 부적절.
- **해결:** 축소 `INTER_AREA`, 확대 `INTER_CUBIC/LINEAR`, 마스크 `INTER_NEAREST`.

**P4. 문제:** 라벨 마스크를 리사이즈했더니 클래스 값이 0/255 외에 생겼다.  
- **원인:** 선형 보간이 경계 값을 섞음.
- **해결:** `INTER_NEAREST` 사용.

### 7.2 비디오/카메라

**P5. 문제:** `VideoCapture(0)`가 열리지 않는다.  
- **원인:** 카메라 없음/권한/다른 앱 점유/인덱스 다름.
- **해결:** 인덱스 1,2 시도, OS 카메라 권한 확인, 다른 앱 종료, `cap.isOpened()` 체크.

**P6. 문제:** 영상은 나오는데 너무 느리다.  
- **원인:** 고해상도, 무거운 처리, 매 프레임 디스크 저장.
- **해결:** 해상도 낮추기(`CAP_PROP_FRAME_WIDTH/HEIGHT`), ROI 처리, 프레임 스킵, 처리 시간 측정.

**P7. 문제:** 저장된 동영상이 재생되지 않거나 길이가 0이다.  
- **원인:** 코덱 미지원, 프레임 크기 불일치, `release()` 누락.
- **해결:** `mp4v`/`XVID` 시도, writer 크기와 frame 크기 일치 확인, 종료 시 `out.release()`.

**P8. 문제:** `imshow` 창이 멈춘다.  
- **원인:** `waitKey()` 미호출.
- **해결:** 루프 안에 `cv2.waitKey(1)` 필수.

### 7.3 마스크/색상

**P9. 문제:** HSV 색 검출이 조명에 따라 잘 안 된다.  
- **원인:** 고정 임계값, 조명 변화, 그림자.
- **해결:** 트랙바로 범위 튜닝, S/V 범위 여유, 조명 고정, morphological 정리, LAB/CLAHE 전처리 검토.

**P10. 문제:** 마스크에 작은 점 노이즈가 많다.  
- **원인:** 배경/조명 노이즈.
- **해결:** 블러 후 임계값, `MORPH_OPEN`으로 작은 점 제거, `MORPH_CLOSE`로 구멍 메움, contour 면적 필터.

### 7.4 현장 체크리스트
- [ ] 변환 전/후 좌표 순서와 shape 확인
- [ ] 마스크 리사이즈는 NEAREST인가
- [ ] VideoWriter 프레임 크기 일치하는가
- [ ] FPS/처리시간(ms) 측정했는가
- [ ] HSV 범위는 실제 샘플로 튜닝했는가
- [ ] uint8 연산에서 overflow 가능성 점검했는가

---

## 8. 실습 과제 (당일 제출용)

### 과제 A (기초)
1. 샘플 이미지를 45도 회전(잘림 방지 버전)하여 저장
2. 같은 이미지를 0.5배/1.5배로 리사이즈(적절한 보간법 선택)
3. 아핀 변환 1개, 원근 변환 1개 결과 저장

### 과제 B (응용)
웹캠(또는 동영상 파일)으로 다음을 구현:
- 실시간 FPS 표시
- `g` 키: grayscale 토글
- `s` 키: 현재 프레임 저장
- `q` 키: 종료

### 과제 C (종합)
HSV 트랙바를 이용해 특정 색 물체를 검출하고, 마스크와 결과 영상을 나란히 표시하라.  
추가 점수: 검출 영역의 bounding box를 원본에 그리기.

---

## 9. 다음 시간 예고

**Day 3 — 이미지 처리 기초: 컨볼루션 · 필터링 · 히스토그램 · 이진화 · 모폴로지**
- 컨볼루션(커널) 원리부터 이해
- 블러/샤프닝/엣지 보존 필터 비교
- 히스토그램/CLAHE로 대비 개선
- 이진화와 모폴로지로 결함 후보 추출 파이프라인 완성
