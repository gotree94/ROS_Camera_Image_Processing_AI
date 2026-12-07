# Day 2 — OpenCV 기초 심화: 기하 변환 · 비디오/웹캠 · 이벤트 · 산술연산/마스킹

> **1주차 2일차** | 총 학습시간 **11시간** (이론 5h / 실습 5h / 복습평가 1h)
> **핵심 목표**: "카메라 영상을 원하는 기하로 변환하고, 실시간으로 받아 처리하며, 마스크로 원하는 영역만 다룰 수 있다."
> **전제**: Day 1(환경 구축, ndarray, 이미지 I/O, 색공간, ROI, 채널) 완료

---

## 0. 오늘의 학습 목표

이 수업을 마치면 학습자는 다음을 할 수 있어야 한다.

1. 동차좌표와 변환행렬(이동·회전·스케일·전단)을 이용해 이미지를 기하 변환할 수 있다.
2. `warpAffine`(아핀)과 `warpPerspective`(원근)의 차이를 설명하고 각각 적용할 수 있다.
3. 보간법(Nearest/Bilinear/Cubic/Area/Lanczos)의 차이를 이해하고 용도에 맞게 선택할 수 있다.
4. `VideoCapture`로 웹캠/영상 파일을 프레임 단위로 처리하고 FPS를 측정할 수 있다.
5. `VideoWriter`로 처리 결과를 영상 파일로 저장할 수 있다.
6. 마우스 콜백과 트랙바로 상호작용하는 GUI 도구를 만들 수 있다.
7. 이미지 산술연산(`add`/`subtract`/`addWeighted`/`absdiff`)과 `uint8` 오버플로우 처리 차이를 설명할 수 있다.
8. 비트 연산(`bitwise_and/or/not/xor`)과 마스크를 이용해 HSV 색 검출 및 영역 합성을 수행할 수 있다.
9. 위 기능을 통합한 **실시간 카메라 HSV 필터 앱**을 완성할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–09:30 (0.5h) | 워밍업 | Day 1 복습 브리지 + 환경 점검 |
| 09:30–11:30 (2.0h) | 이론 | 기하 변환 원리(행렬·동차좌표·보간법) |
| 11:30–13:30 (2.0h) | 실습 | warpAffine/warpPerspective/회전/원근 보정 |
| 13:30–14:20 | 점심 | |
| 14:20–15:50 (1.5h) | 이론+실습 | 비디오/웹캠 캡처, FPS, 영상 저장 |
| 15:50–16:50 (1.0h) | 실습 | 마우스 이벤트·트랙바 GUI |
| 16:50–17:00 | 휴식 | |
| 17:00–18:30 (1.5h) | 이론+실습 | 이미지 산술연산·비트연산·마스킹·HSV 검출 |
| 18:30–20:00 (1.5h) | 실습 | 종합: 실시간 카메라 HSV 필터 앱 |
| 20:00–21:00 (1.0h) | 평가 | 당일 복습 퀴즈(10문항) + 정리 |

---

## 2. 워밍업 — Day 1 복습 브리지 (0.5h)

빠르게 손으로 확인한다(정답은 하단 퀴즈 참고).

```python
import cv2, numpy as np
img = np.zeros((100, 200, 3), np.uint8)   # 검은 100x200 컬러
print(img.shape)                 # (100, 200, 3)
print(img[50:70, 10:30].shape)   # ROI → (20, 20, 3)
print(img.dtype)                 # uint8
```
- 이미지 = `(H, W, C)` 배열임을 다시 확인
- 오늘은 이 배열을 **행렬로 변환(기하)** 하고, **실시간 스트림**으로 확장한다

---

## 3. 기하 변환 원리 (2.0h 이론)

### 3.1 왜 기하 변환이 필요한가 (산업 관점)
- **정렬(Alignment)**: 카메라가 비뚤게 설치돼도 부품을 수평으로 맞춤
- **원근 보정(Rectification)**: 비스듬히 찍힌 라벨/문서를 정면으로 펴기
- **데이터 증강(Augmentation)**: 회전/이동/스케일로 딥러닝 학습 데이터 늘리기
- **좌표 매핑**: 픽셀 좌표 → 로봇 좌표 변환의 기초(Day 5, 12에서 재등장)
- **ROI 정규화**: 서로 다른 크기 입력을 고정 크기로 맞추기

### 3.2 동차좌표(Homogeneous Coordinates)
2D 점 `(x, y)`를 `(x, y, 1)`로 표현하면 **이동까지 하나의 3×3 행렬**로 표현할 수 있다.

```
[x']   [a b tx] [x]
[y'] = [c d ty] [y]
[1 ]   [0 0 1 ] [1]
```
- `a,b,c,d`: 회전·스케일·전단(선형 변환)
- `tx, ty`: 이동(평행이동)
- 이 3×3 행렬을 **아핀 변환행렬(Affine, 2×3로도 저장)** 이라 한다(마지막 행이 `0 0 1`로 고정).

### 3.3 기본 변환행렬
| 변환 | 행렬 | 의미 |
|---|---|---|
| 이동(Translation) | `[[1,0,tx],[0,1,ty]]` | tx, ty만큼 평행이동 |
| 스케일(Scale) | `[[sx,0,0],[0,sy,0]]` | 가로 sx, 세로 sy 배 |
| 회전(Rotation) | `[[cosθ,-sinθ,0],[sinθ,cosθ,0]]` | 원점 기준 θ 회전 |
| 전단(Shear) | `[[1,shx,0],[shy,1,0]]` | 기울이기 |

합성은 **행렬 곱**으로 이루어진다(순서 중요: 오른쪽부터 적용).

### 3.4 아핀(Affine) vs 원근(Perspective)
| 구분 | 자유도 | 보존 성질 | 최소 대응점 | 함수 |
|---|---|---|---|---|
| 아핀(2D) | 6 | 평행선 유지, 직선 유지 | 3점 | `getAffineTransform`, `warpAffine` |
| 원근(3D→2D) | 8 | 직선만 유지(평행 불가) | 4점 | `getPerspectiveTransform`, `warpPerspective` |

- **아핀**: 회전·이동·스케일·전단 조합. 평행선이 평행하게 유지됨.
- **원근**: "비스듬히 본 사각형을 정면 사각형으로" 펴는 변환. 평행선이 소실점으로 모임.

### 3.5 보간법(Interpolation) — 화질과 속도를 좌우
회전/스케일 시 새 픽셀 값을 주변에서 계산한다. **목적에 따라 선택이 중요**.

| 보간법 | OpenCV 상수 | 특징 | 권장 용도 |
|---|---|---|---|
| 최근접 | `INTER_NEAREST` | 가장 빠름, 계단현상 | 라벨/마스크(값 보존 중요) |
| 쌍선형 | `INTER_LINEAR` | 빠르고 무난(기본값) | 일반 확대/축소 |
| 쌍삼차 | `INTER_CUBIC` | 부드럽고 고품질, 느림 | 확대, 고품질 표시 |
| 영역 | `INTER_AREA` | **축소 전용**, 앨리어싱 억제 | 다운샘플, 썸네일 |
| Lanczos | `INTER_LANCZOS4` | 최고 품질, 가장 느림 | 품질 우선 축소/확대 |

> 실무 규칙: **확대 = CUBIC/LINEAR, 축소 = AREA, 마스크/라벨 = NEAREST**. 위반하면 계측 오차/전경 오염이 생긴다.

### 3.6 변환 시 주의: 경계(border)와 출력 크기
- 회전하면 이미지가 잘리거나 검은 영역이 생김 → 출력 크기(`dsize`)를 미리 계산
- `warpAffine`의 `borderMode`/`borderValue`로 경계 처리 조정

### ▶ 개념 확인
1. 아핀 변환에 필요한 최소 대응점 수는? (3점)
2. 축소 시 어떤 보간법을 권장? (AREA)
3. 평행선 유지 여부로 아핀/원근을 어떻게 구분? (유지=아핀)

---

## 4. 기하 변환 실습 (2.0h)

### 4.1 이동(Translation)
```python
import cv2, numpy as np
img = cv2.imread("sample.jpg")
H, W = img.shape[:2]

tx, ty = 50, 30
M = np.float32([[1, 0, tx], [0, 1, ty]])       # 2x3 아핀행렬
moved = cv2.warpAffine(img, M, (W, H))
```

### 4.2 회전(Rotation)
```python
center = (W // 2, H // 2)
angle = 30          # 반시계 +, 시계 -
scale = 1.0
M = cv2.getRotationMatrix2D(center, angle, scale)  # 2x3 자동 생성
rotated = cv2.warpAffine(img, M, (W, H))

# 회전 후 전체가 보이도록 출력 크기 확장
cos, sin = abs(M[0,0]), abs(M[0,1])
new_W = int(H*sin + W*cos)
new_H = int(H*cos + W*sin)
M[0,2] += new_W/2 - center[0]
M[1,2] += new_H/2 - center[1]
rot_full = cv2.warpAffine(img, M, (new_W, new_H))
```

### 4.3 스케일 & 대칭(Flip)
```python
# 스케일 (W,H 순서!)
small = cv2.resize(img, None, fx=0.5, fy=0.5, interpolation=cv2.INTER_AREA)
big   = cv2.resize(img, None, fx=2.0, fy=2.0, interpolation=cv2.INTER_CUBIC)

# 대칭
flip_h = cv2.flip(img, 1)   # 좌우
flip_v = cv2.flip(img, 0)   # 상하
flip_b = cv2.flip(img, -1)  # 상하좌우
```

### 4.4 임의 아핀 (3점 대응)
```python
src = np.float32([[50, 50], [200, 50], [50, 200]])
dst = np.float32([[10, 100], [200, 50], [100, 250]])
M = cv2.getAffineTransform(src, dst)      # 3쌍으로 아핀행렬 계산
affine = cv2.warpAffine(img, M, (W, H))
```

### 4.5 원근 변환 (4점 대응) — "문서 스캐너" 만들기
비스듬히 찍힌 문서/라벨을 정면으로 펴는 대표 예제.
```python
# 원본에서 문서의 네 꼭짓점(좌상, 우상, 우하, 좌하 순)
src_pts = np.float32([[120, 80], [420, 100], [450, 380], [90, 350]])

# 결과 정면 사각형 크기 결정(문서 비율에 맞게)
w, h = 300, 400
dst_pts = np.float32([[0, 0], [w, 0], [w, h], [0, h]])

M = cv2.getPerspectiveTransform(src_pts, dst_pts)
warped = cv2.warpPerspective(img, M, (w, h))

# 원본에 꼭짓점 표시(디버깅)
dbg = img.copy()
for i, p in enumerate(src_pts):
    cv2.circle(dbg, tuple(p.astype(int)), 8, (0, 255, 0), -1)
    cv2.putText(dbg, str(i), (int(p[0])+8, int(p[1])), 
                cv2.FONT_HERSHEY_SIMPLEX, 0.8, (0, 0, 255), 2)
```

> 산업 응용: 컨베이어에 놓인 부품/라벨/QR을 **정면으로 정규화**한 뒤 인식하면 정확도가 크게 올라간다. (Day 8 OCR/QR에서 재사용)

### 4.6 보간법 비교 실험
```python
methods = {
    "NEAREST": cv2.INTER_NEAREST,
    "LINEAR":  cv2.INTER_LINEAR,
    "CUBIC":   cv2.INTER_CUBIC,
    "AREA":    cv2.INTER_AREA,
    "LANCZOS": cv2.INTER_LANCZOS4,
}
crop = img[200:400, 200:400]
for name, m in methods.items():
    # 4배 확대 후 원래 크기로 축소 → 차이 관찰
    up = cv2.resize(crop, None, fx=4, fy=4, interpolation=cv2.INTER_NEAREST)
    out = cv2.resize(up, (crop.shape[1], crop.shape[0]), interpolation=m)
    cv2.imwrite(f"interp_{name}.png", out)
```

### ▶ 실습 4 (30분, 제출)
1. 이미지를 30° 회전하되 **잘리지 않도록** 캔버스를 확장해 저장
2. 임의 3점 아핀으로 이미지를 기울여 저장
3. 4점 원근 변환으로 "비스듬한 사각형 → 정면" 변환 (샘플 문서/명함 사진 사용)
4. 같은 이미지를 NEAREST/LINEAR/CUBIC으로 4배 확대해 화질 차이를 비교 서술
5. 축소 시 AREA vs LINEAR 결과 차이를 비교 서술

---

## 5. 비디오 · 웹캠 처리 (1.5h)

### 5.1 카메라/영상 열기
```python
cap = cv2.VideoCapture(0)              # 0=기본 웹캠
# cap = cv2.VideoCapture("input.mp4")  # 파일
if not cap.isOpened():
    raise RuntimeError("카메라/영상 열기 실패")
```

### 5.2 프레임 루프 + FPS 측정
```python
import time

prev = time.time()
fps = 0.0
while True:
    ok, frame = cap.read()
    if not ok:
        break

    # FPS 계산(이동평균)
    now = time.time()
    dt = now - prev
    prev = now
    if dt > 0:
        fps = 0.9*fps + 0.1*(1.0/dt)   # 지수평활

    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    cv2.putText(gray, f"FPS: {fps:.1f}", (10, 30),
                cv2.FONT_HERSHEY_SIMPLEX, 1.0, (255), 2)
    cv2.imshow("camera", gray)

    if cv2.waitKey(1) & 0xFF == 27:    # ESC
        break

cap.release()
cv2.destroyAllWindows()
```

### 5.3 해상도/속성 설정
```python
cap.set(cv2.CAP_PROP_FRAME_WIDTH, 1280)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 720)
cap.set(cv2.CAP_PROP_FPS, 30)

w = cap.get(cv2.CAP_PROP_FRAME_WIDTH)
h = cap.get(cv2.CAP_PROP_FRAME_HEIGHT)
print(w, h)
```
> 카메라가 요청한 해상도를 지원하지 않으면 다른 값이 반환될 수 있으니 **set 후 get으로 확인**.

### 5.4 영상 저장 (VideoWriter)
```python
cap = cv2.VideoCapture(0)
w = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH))
h = int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT))
fps = 20.0
fourcc = cv2.VideoWriter_fourcc(*"mp4v")   # 또는 XVID(.avi)
writer = cv2.VideoWriter("out.mp4", fourcc, fps, (w, h))

while True:
    ok, frame = cap.read()
    if not ok: break
    writer.write(frame)
    cv2.imshow("rec", frame)
    if cv2.waitKey(1) & 0xFF == 27: break

cap.release()
writer.release()
cv2.destroyAllWindows()
```
> VideoWriter가 "열리지 않음" 이슈의 90%는 **코덱(fourcc)** 또는 **프레임 크기 불일치**. 프레임 크기를 `(w,h)`와 정확히 일치시킬 것.

### 5.5 프레임 스킵/다운스케일 (실시간 성능)
```python
# 처리 부하가 클 때: 다운스케일 후 처리, 결과만 원본크기로 표시
small = cv2.resize(frame, (640, 480), interpolation=cv2.INTER_AREA)
# ... small에서 처리 ...
```

### ▶ 실습 5 (25분)
1. 웹캠을 열고 FPS를 화면에 표시
2. `s` 키로 현재 프레임을 PNG 저장, `r` 키로 녹화 시작/종료 토글
3. 해상도를 1280×720으로 설정하고 실제 적용값 출력
4. 파일 영상(`input.mp4`)을 읽어 그레이스케일로 저장

---

## 6. 마우스 · 키보드 이벤트 · 트랙바 (1.0h)

### 6.1 마우스 콜백
```python
img = cv2.imread("sample.jpg")
pts = []

def on_mouse(event, x, y, flags, param):
    if event == cv2.EVENT_LBUTTONDOWN:
        pts.append((x, y))
        cv2.circle(img, (x, y), 5, (0, 0, 255), -1)
        if len(pts) == 2:
            cv2.line(img, pts[0], pts[-1], (0, 255, 0), 2)
        cv2.imshow("win", img)

cv2.imshow("win", img)
cv2.setMouseCallback("win", on_mouse)
cv2.waitKey(0)
cv2.destroyAllWindows()
```
> 응용: 클릭으로 **4점을 찍어 원근 변환**하면 인터랙티브 문서 스캐너가 된다.

### 6.2 트랙바 (파라미터 즉석 조절)
```python
def nothing(x): pass

cv2.namedWindow("track")
cv2.createTrackbar("lowH", "track", 0, 179, nothing)
cv2.createTrackbar("highH", "track", 179, 179, nothing)

cap = cv2.VideoCapture(0)
while True:
    ok, frame = cap.read()
    if not ok: break
    lo = cv2.getTrackbarPos("lowH", "track")
    hi = cv2.getTrackbarPos("highH", "track")
    hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
    mask = cv2.inRange(hsv, (lo, 50, 50), (hi, 255, 255))
    cv2.imshow("track", mask)
    if cv2.waitKey(1) & 0xFF == 27: break
cap.release(); cv2.destroyAllWindows()
```
> 트랙바로 HSV 임계값을 **실시간으로 튜닝**하면 색 검출 파라미터를 직관적으로 찾을 수 있다.

### ▶ 실습 6 (20분)
1. 이미지에 마우스로 사각형을 그리는 콜백 작성(드래그: 시작·끝점)
2. 웹캠에 H/S/V 각각 low/high 트랙바(총 6개)를 달아 색 분할 튜닝 도구 만들기

---

## 7. 이미지 산술연산 · 비트연산 · 마스킹 (1.5h)

### 7.1 덧셈: `+` (numpy) vs `cv2.add`
```python
import numpy as np, cv2
a = np.uint8([200, 200, 200])
b = np.uint8([100, 100, 100])

print(a + b)         # [300?] → numpy는 uint8 wrap → [44 44 44]
print(cv2.add(a, b)) # [255 255 255] → 포화(saturate) 연산
```
| 연산 | 동작 | 용도 |
|---|---|---|
| numpy `+` | 모듈로(overflow) | 의도적 wrap 필요 시만 |
| `cv2.add` | 포화(255 상한) | 밝기 증가 등 일반 |
> **규칙**: 영상 밝기/합성은 `cv2.add`, `cv2.subtract`, `cv2.addWeighted` 사용.

### 7.2 가중 합성(블렌딩)
```python
blend = cv2.addWeighted(img1, 0.7, img2, 0.3, 0)
```
`dst = α·img1 + β·img2 + γ` — 두 이미지를 자연스럽게 섞는다.

### 7.3 차이(변화 검출)
```python
diff = cv2.absdiff(frame1, frame2)   # 절댓값 차
gray = cv2.cvtColor(diff, cv2.COLOR_BGR2GRAY)
# 임계값 → 변화 영역 검출 (움직임/불량 검출 기초)
_, th = cv2.threshold(gray, 25, 255, cv2.THRESH_BINARY)
```
> **불량 검출 응용**: 정상 기준 이미지(golden sample)와 검사 이미지의 `absdiff` → 임계값 → 결함 후보. (Day 3에서 본격화)

### 7.4 비트 연산 & 마스크
```python
# 마스크: 관심 영역만 255, 나머지 0인 그레이 이미지
mask = np.zeros(img.shape[:2], np.uint8)
cv2.circle(mask, (320, 240), 100, 255, -1)

# 마스크 적용(관심 영역만 남김)
masked = cv2.bitwise_and(img, img, mask=mask)

# 마스크 반전
inv = cv2.bitwise_not(mask)
```
| 함수 | 의미 |
|---|---|
| `bitwise_and` | 교집합(마스크 적용 대표) |
| `bitwise_or` | 합집합 |
| `bitwise_xor` | 대칭차 |
| `bitwise_not` | 반전 |

### 7.5 HSV 색 검출 (inRange + 마스크)
```python
hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
lower = np.array([0, 120, 70])      # 빨강(예시)
upper = np.array([10, 255, 255])
mask = cv2.inRange(hsv, lower, upper)   # 조건 만족 픽셀=255

result = cv2.bitwise_and(img, img, mask=mask)
```
> **빨강은 HSV에서 두 구간**(0~10, 170~179)으로 나뉜다. 둘을 `bitwise_or`로 합쳐야 한다. 조명이 바뀌면 H보다 S/V를 완화하는 식으로 튜닝.

### ▶ 실습 7 (25분)
1. `+`와 `cv2.add` 결과 차이를 수치로 재현
2. 두 이미지를 `addWeighted`로 50:50 합성
3. 원형 마스크로 이미지 일부만 남기기(`bitwise_and`)
4. 웹캠/이미지에서 특정 색(예: 파랑 공)을 `inRange`로 검출하고 마스크·결과·원본 3분할 표시
5. 정상 대비 `absdiff`로 변화 영역을 이진화해 표시

---

## 8. 종합 실습 — 실시간 카메라 HSV 필터 앱 (1.5h)

**요구 기능**
1. 웹캠 실시간 표시 + FPS 오버레이
2. 트랙바 6개(H/S/V low·high)로 색 범위 조절
3. 마스크를 화면에 표시(좌), 색만 남긴 결과(우)를 **가로 결합**해 한 창에 표시
4. `s` 키: 현재 결과 저장, `ESC`: 종료
5. 트랙바 값과 검출 픽셀 수(면적)를 화면 표시

**참고 구현**
```python
import cv2, numpy as np, time

cap = cv2.VideoCapture(0)
cap.set(cv2.CAP_PROP_FRAME_WIDTH, 640)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 480)

def nothing(x): pass
cv2.namedWindow("app")
defaults = [("Hl",0,179),("Hh",179,179),("Sl",50,255),
            ("Sh",255,255),("Vl",50,255),("Vh",255,255)]
for name, val, mx in defaults:
    cv2.createTrackbar(name, "app", val, mx, nothing)

prev = time.time(); fps = 0.0
while True:
    ok, frame = cap.read()
    if not ok: break

    now = time.time(); dt = now - prev; prev = now
    if dt > 0: fps = 0.9*fps + 0.1*(1/dt)

    hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
    lo = (cv2.getTrackbarPos("Hl","app"), cv2.getTrackbarPos("Sl","app"),
          cv2.getTrackbarPos("Vl","app"))
    hi = (cv2.getTrackbarPos("Hh","app"), cv2.getTrackbarPos("Sh","app"),
          cv2.getTrackbarPos("Vh","app"))
    mask = cv2.inRange(hsv, lo, hi)
    result = cv2.bitwise_and(frame, frame, mask=mask)

    area = int(cv2.countNonZero(mask))
    cv2.putText(result, f"FPS {fps:.1f} area {area}", (10,30),
                cv2.FONT_HERSHEY_SIMPLEX, 0.8, (0,255,0), 2)

    mask_bgr = cv2.cvtColor(mask, cv2.COLOR_GRAY2BGR)
    combo = np.hstack([mask_bgr, result])
    cv2.imshow("app", combo)

    k = cv2.waitKey(1) & 0xFF
    if k == 27: break
    if k == ord('s'):
        cv2.imwrite(f"capture_{int(time.time())}.png", combo)

cap.release(); cv2.destroyAllWindows()
```

**채점 기준**
| 항목 | 배점 |
|---|---|
| 실시간 표시 + FPS 동작 | 2 |
| 트랙바로 색 분할 정상 동작 | 3 |
| 마스크/결과 이중 표시 | 2 |
| 저장(s)/종료(ESC) 동작 | 2 |
| 검출 면적 등 부가 표시 | 1 |

---

## 9. 데일리 복습 퀴즈 (10문항 · 당일 내용)

> 각 문항을 풀고, 하단 [정답 및 해설]로 자기 점검. 7/10 이상이면 합격 기준.

**Q1.** 아핀 변환행렬을 구하기 위해 최소 몇 쌍의 대응점이 필요한가?
**Q2.** 원근 변환(`getPerspectiveTransform`)에 필요한 최소 대응점 수와 함수는?
**Q3.** 이미지를 **축소**할 때 앨리어싱을 줄이는 데 가장 적합한 보간법은?
**Q4.** `warpAffine`으로 회전할 때 출력 크기를 확장하지 않으면 생기는 문제는?
**Q5.** `np.uint8` 배열에서 `a + b`(numpy)와 `cv2.add(a, b)`의 결과 차이는?
**Q6.** `mask`를 이용해 특정 영역만 남길 때 사용하는 대표 비트 연산 함수는?
**Q7.** 두 이미지의 변화(움직임/불량)를 검출할 때 프레임 차이에 쓰는 함수는?
**Q8.** HSV에서 "빨강"을 검출할 때 구간이 두 개로 나뉘는 이유와, 둘을 합치는 방법은?
**Q9.** 실시간 루프에서 FPS를 계산하는 대략의 원리는?
**Q10.** `VideoWriter`가 정상적으로 열리지 않는 흔한 두 가지 원인은?

### [정답 및 해설]
1. **3쌍**(6 자유도 = 2×3 행렬). → `getAffineTransform`
2. **4쌍**, `getPerspectiveTransform` (+ `warpPerspective`로 적용)
3. **`INTER_AREA`** (축소 전용, 다운샘플에 강함)
4. 회전 결과가 **잘리거나** 빈 영역이 생김 → 출력 크기/이동 재계산 필요
5. numpy `+`는 uint8 오버플로우로 **wrap**(예: 250+10=4), `cv2.add`는 **포화**(255)
6. **`cv2.bitwise_and`** (+ `mask=` 인자)
7. **`cv2.absdiff`** (절댓값 차)
8. 빨강의 Hue가 **0 부근과 179 부근에 걸쳐 있어서** → 두 마스크를 **`cv2.bitwise_or`**로 합침
9. 프레임 간 **시간 간격(dt)의 역수** `1/dt`를 (이동)평균해 근사
10. **코덱(fourcc) 미지원** 또는 **프레임 크기 불일치**(저장 해상도 ≠ 실제 프레임)

---

## 10. 정리 & 핵심 요약

- 기하 변환은 결국 **3×3(아핀은 2×3) 행렬**과 **보간법**의 문제
- **회전=잘림 주의**, **축소=AREA**, **라벨/마스크=NEAREST**
- **아핀 3점 / 원근 4점** — 원근은 "비스듬→정면" 정규화의 핵심
- 실시간은 **VideoCapture 루프 + waitKey(1) + FPS 관리**
- 산술은 **cv2.add(포화)** 를 습관화, 변화 검출은 **absdiff**
- 특정 영역/색 처리는 **마스크 + bitwise_and + inRange(HSV)**
- 다음 시간: **필터링·이진화·모폴로지**로 "결함 후보 검출 파이프라인" 구축

---

### 부록. 오늘의 치트시트
```python
# 기하
cv2.warpAffine(img, M, (W,H))
cv2.getRotationMatrix2D(center, angle, scale)
cv2.getAffineTransform(src3, dst3)
cv2.getPerspectiveTransform(src4, dst4)
cv2.warpPerspective(img, M, (W,H))
cv2.resize(img, (w,h), interpolation=cv2.INTER_AREA)
cv2.flip(img, 1)

# 비디오
cv2.VideoCapture(src) / cap.read() / cap.release()
cv2.VideoWriter(path, fourcc, fps, (w,h))

# 이벤트/UI
cv2.setMouseCallback(win, fn)
cv2.createTrackbar(name, win, val, max, fn)
cv2.getTrackbarPos(name, win)

# 산술/마스크
cv2.add / cv2.subtract / cv2.addWeighted / cv2.absdiff
cv2.bitwise_and / or / not / xor
cv2.inRange(hsv, lower, upper)
```

## 11. 심화 실습 — 인터랙티브 4점 문서 스캐너 (0.7h)

Day 2 앞부분에서 배운 원근 변환을 **마우스 클릭 4점**으로 직접 지정해 "실시간 문서 스캐너"를 만든다. 산업에서는 라벨/QR/부품을 정면화할 때 그대로 쓰인다.

```python
import cv2, numpy as np

img = cv2.imread("document.jpg")
canvas = img.copy()
pts = []

def order_points(p):
    # 좌상, 우상, 우하, 좌하 순서로 정렬
    p = np.array(p, dtype=np.float32)
    s = p.sum(axis=1)
    d = np.diff(p, axis=1).ravel()          # y - x
    tl = p[np.argmin(s)]
    br = p[np.argmax(s)]
    tr = p[np.argmin(d)]
    bl = p[np.argmax(d)]
    return np.array([tl, tr, br, bl], dtype=np.float32)

def on_mouse(event, x, y, flags, param):
    global canvas, pts
    if event == cv2.EVENT_LBUTTONDOWN and len(pts) < 4:
        pts.append((x, y))
        cv2.circle(canvas, (x, y), 6, (0, 0, 255), -1)
        cv2.putText(canvas, str(len(pts)), (x+8, y),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.8, (0, 255, 0), 2)
        if len(pts) == 4:
            src = order_points(pts)
            w = int(max(np.linalg.norm(src[1]-src[0]),
                        np.linalg.norm(src[2]-src[3])))
            h = int(max(np.linalg.norm(src[3]-src[0]),
                        np.linalg.norm(src[2]-src[1])))
            dst = np.float32([[0,0],[w,0],[w,h],[0,h]])
            M = cv2.getPerspectiveTransform(src, dst)
            warped = cv2.warpPerspective(img, M, (w, h))
            cv2.imshow("warped", warped)
            cv2.imwrite("scanned.png", warped)

cv2.imshow("pick 4 corners", canvas)
cv2.setMouseCallback("pick 4 corners", on_mouse)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

**동작 포인트**
- 클릭 순서와 무관하게 `order_points`로 좌상→우상→우하→좌하 정렬
- 출력 `w,h`는 변 길이로 자동 계산 → 찌그러짐 방지
- `r` 키로 리셋하도록 확장하면 실습 반복이 편리

### 확장 아이디어
1. 4점 설정 후 마우스 휠로 `warpPerspective` 결과를 확대/축소
2. 원본 위에 변환 경계 사각형을 초록색으로 미리 그려 미리보기
3. 스캔 결과를 그레이스케일 + adaptive threshold로 **문서 이진화**(Day 3 예고)

---

## 12. HSV 색상 범위 레퍼런스 & 마스크 정리

색 검출은 `inRange`의 범위 설정이 8할이다. 아래 레퍼런스는 **출발점**일 뿐, 조명/카메라에 따라 트랙바로 반드시 재튜닝한다.

| 색 | H(0~179) | S | V | 비고 |
|---|---|---|---|---|
| 빨강 | 0~10 **또는 170~179** | 120~255 | 70~255 | 두 구간 OR |
| 주황 | 11~22 | 120~255 | 100~255 | |
| 노랑 | 23~34 | 100~255 | 100~255 | |
| 초록 | 35~85 | 80~255 | 60~255 | |
| 파랑 | 90~130 | 100~255 | 60~255 | |
| 보라 | 131~160 | 80~255 | 50~255 | |
| 회색/무채색 | 0~179 | **0~40** | 50~220 | 채도 낮음 |

**빨강 두 구간 처리 코드**
```python
hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
m1 = cv2.inRange(hsv, (0,   120, 70), (10,  255, 255))
m2 = cv2.inRange(hsv, (170, 120, 70), (179, 255, 255))
mask = cv2.bitwise_or(m1, m2)
```

**검출 마스크 정리(모폴로지 예고)** — 점 노이즈 제거 + 구멍 메움
```python
k = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (5, 5))
mask = cv2.morphologyEx(mask, cv2.MORPH_OPEN,  k)   # 작은 점 제거
mask = cv2.morphologyEx(mask, cv2.MORPH_CLOSE, k)   # 구멍 메움
```

**검출 결과의 위치/크기 얻기** — Day 4 컨투어 예고
```python
cnts, _ = cv2.findContours(mask, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
if cnts:
    c = max(cnts, key=cv2.contourArea)
    x, y, w, h = cv2.boundingRect(c)
    cv2.rectangle(frame, (x, y), (x+w, y+h), (0, 255, 0), 2)
```
> 색 검출 → 마스크 정리 → 컨투어 → 바운딩박스가 **"색 기반 부품 추적"** 의 기본 골격이다.

---

## 13. 성능 프로파일링 & 실시간 최적화 팁

실시간 카메라 루프에서 프레임이 밀리면(끊기면) 체감 품질이 급락한다. 아래는 실무 최적화 순서다.

**① 병목 측정 (추측 금지)**
```python
import time
t0 = time.perf_counter()
frame = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)   # 측정 대상 블록
t1 = time.perf_counter()
print(f"convert: {(t1-t0)*1000:.2f} ms")
```

**② 자주 쓰는 최적화 기법**
| 기법 | 효과 |
|---|---|
| 다운스케일 후 처리 | 해상도↓ → 연산량 급감(면적비) |
| `INTER_AREA` 축소 | 품질+속도 균형 |
| 프레임 스킵(처리 n프레임당 1회) | 무거운 추론/검사에 유효 |
| 관심영역(ROI)만 처리 | 불필요 영역 연산 제거 |
| 그레이스케일 처리 | 채널 3→1 |
| `cv2.setNumThreads`, UMat | 하드웨어 가속(환경 의존) |
| 결과 캐싱 | 정적 배경/템플릿 재계산 방지 |

**③ 프레임 스킵 + 표시 패턴**
```python
process_every = 3
i = 0
last_result = frame.copy()
while True:
    ok, frame = cap.read()
    if not ok: break
    if i % process_every == 0:
        last_result = heavy_process(frame)   # 무거운 처리
    cv2.imshow("out", last_result)            # 매 프레임 표시
    i += 1
    if cv2.waitKey(1) & 0xFF == 27: break
```

**④ 해상도 vs 처리량 트레이드오프**
- 1920×1080은 640×480 대비 **약 6.75배** 픽셀 → 처리시간 약 6~7배
- 정밀 계측은 고해상도, 실시간 추적은 저해상도 + ROI가 정석

---

## 14. 트러블슈팅 (자주 만나는 문제)

| 증상 | 원인 | 해결 |
|---|---|---|
| `imshow` 창이 얼어붙음 | `waitKey` 미호출/과도 지연 | 매 프레임 `waitKey(1)` |
| 영상이 좌우 반전됨 | 웹캠 드라이버/플립 | `cv2.flip(frame, 1)` |
| 회전 후 잘림 | 출력 크기 미확장 | 캔버스 크기 재계산 |
| 저장 영상 재생 안 됨 | 코덱/프레임크기 불일치 | `mp4v`/`XVID`, 크기 일치 |
| 색 검출이 조명에 따라 널뜀 | RGB로 임계 | HSV + 트랙바 재튜닝 |
| 원근 보정이 뒤집힘 | 꼭짓점 순서 오류 | `order_points`로 정렬 |
| 마스크에 구멍/점 | 노이즈 | OPEN/CLOSE(모폴로지) |
| 깜빡임(깜박임) | FPS < 표시주기 | 다운스케일/프레임스킵 |

---

## 15. 도전 과제(심화, 선택)

1. **원근 보정 자동화**: `findContours`로 가장 큰 사각형(라벨)을 찾아 4점을 자동 추출 → 문서 스캐너를 클릭 없이 자동화
2. **색 기반 추적**: 특정 색 공의 바운딩박스 중심을 화면에 표시하고, 이동 궤적을 선으로 누적
3. **녹화 + 타임스탬프**: `VideoWriter`로 녹화하면서 화면에 초 단위 타임스탬프/프레임번호 오버레이
4. **듀얼 뷰**: 원본과 HSV 마스크를 `np.hstack`으로 결합하되, 해상도가 달라도 리사이즈로 정렬

---

## 16. 심화 복습 문제 (5문항 · 선택)

**S1.** 4점 원근 변환에서 꼭짓점 순서를 정렬하지 않으면 어떤 문제가 생기는가?
**S2.** 빨강 검출 시 두 개의 `inRange` 마스크를 합치는 함수는?
**S3.** 화면이 끊길 때 "해상도↓ / 프레임스킵 / ROI" 중 가장 먼저 시도할 일반적 최적화는?
**S4.** 1920×1080을 640×480으로 줄이면 픽셀 수는 대략 몇 배 감소하는가?
**S5.** 색 검출 마스크의 작은 점 노이즈를 없애는 모폴로지 연산은?

### [정답]
S1. **뒤틀리거나 상하/좌우가 뒤집힌(미러) 결과**가 나온다 → `order_points`로 정렬
S2. **`cv2.bitwise_or`**
S3. 대개 **다운스케일(해상도 축소)** 또는 **ROI 한정**이 효과/구현비용 면에서 우선
S4. 약 **6.75배**(207만 → 30.7만 픽셀)
S5. **Opening(`cv2.morphologyEx(..., cv2.MORPH_OPEN, ...)`)**

---

> **다음 예고 (Day 3)**: 컨볼루션 원리 → 블러/샤프닝 → 히스토그램 평활화 → 이진화(Global/Otsu/Adaptive) → 모폴로지(erode/dilate/open/close). 목표: **"노이즈 제거 → 이진화 → 결함 후보 추출"** 파이프라인 완성.
