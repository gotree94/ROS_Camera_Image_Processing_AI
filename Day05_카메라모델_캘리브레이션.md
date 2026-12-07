# Day 5 — 카메라 모델 & 캘리브레이션

> **1주차 5일차** | 총 학습시간 **11시간** (이론 4.5h / 실습 5.5h / 복습·평가 1h)  
> **핵심 목표**: 카메라가 3D 세계를 2D 이미지로 맺는 원리를 이해하고, 체커보드 캘리브레이션으로 왜곡을 보정하여 **픽셀 단위를 실제 mm 단위로 연결**할 수 있다.  
> **전제**: Day 4 (컨투어/중심/크기 측정), Day 2 (원근 변환)

---

## 0. 오늘의 학습 목표

1. 핀홀 카메라 모델과 내부/외부 파라미터를 설명할 수 있다.
2. 렌즈 왜곡(방사/접선 왜곡)의 원인과 보정 원리를 설명할 수 있다.
3. 체커보드 캘리브레이션 절차를 이해하고 OpenCV로 수행할 수 있다.
4. `cameraMatrix`, `distCoeffs`, `rvec/tvec`, reprojection error를 해석할 수 있다.
5. `undistort`/`initUndistortRectifyMap`으로 왜곡 보정 이미지를 만들 수 있다.
6. 호모그래피 또는 스케일 캘리브레이션으로 픽셀→mm 측정을 수행할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–09:30 (0.5h) | 복습 | Day 4 형상 측정/좌표 복습 |
| 09:30–11:00 (1.5h) | 기초 이론 | 핀홀 카메라 모델, 좌표계, 내/외부 파라미터 |
| 11:00–12:10 (1.2h) | 기초 이론 | 렌즈 왜곡(방사/접선), 캘리브레이션 원리 |
| 12:10–13:00 (0.8h) | 기초 실습 | 체커보드 이미지 수집 가이드/촬영 |
| 13:00–13:50 | 점심 | |
| 13:50–15:20 (1.5h) | 기초 실습 | 코너 검출, calibrateCamera, 파라미터 저장 |
| 15:20–16:20 (1.0h) | 기초 실습 | 왜곡 보정(undistort/remap) 비교 |
| 16:20–16:30 | 휴식 | |
| 16:30–17:40 (1.2h) | 심화 이론+예제 | reprojection error, 픽셀-mm 변환, 호모그래피 측정 |
| 17:40–20:00 (2.3h) | 종합 실습 | 보정 + 실측(mm) + 측정 오차 평가 |
| 20:00–21:00 (1.0h) | 평가/정리 | 기초·심화·실무 문제 풀이 및 해설 |

---

## 2. 기초 이론

### 2.1 왜 캘리브레이션이 필요한가?

Day 4에서 픽셀 단위로 면적/길이를 측정했다. 하지만 실무 질문은 보통 이렇다.
- "이 부품의 실제 길이는 25.0mm인가?"
- "로봇이 이 좌표로 이동하려면 mm 단위가 얼마인가?"
- "이미지 가장자리에서 치수가 왜 더 크게/작게 보이는가?"

이를 해결하려면 카메라의 **투영 관계**와 **렌즈 왜곡**을 알아야 한다.

### 2.2 좌표계 3종

| 좌표계 | 의미 | 단위 |
|---|---|---|
| World 좌표계 (Xw,Yw,Zw) | 실제 세계 기준점 | mm, m |
| Camera 좌표계 (Xc,Yc,Zc) | 카메라 광학 중심 기준 | mm, m |
| Image/Pixel 좌표계 (u,v) | 이미지 픽셀 위치 | pixel |

변환 흐름:
```
World -> (외부 파라미터 R,t) -> Camera -> (내부 파라미터 K) -> Pixel
```

### 2.3 핀홀 카메라 모델

핀홀 모델은 3D 점이 작은 구멍(핀홀)을 통해 이미지 평면에 투영된다고 단순화한 모델이다.

#### 핵심 식
```
s * [u]   [fx  0  cx] [r11 r12 r13 tx] [Xw]
    [v] = [ 0 fy  cy] [r21 r22 r23 ty] [Yw]
    [1]   [ 0  0   1] [r31 r32 r33 tz] [Zw]
                                        [1 ]
```

- `K = [[fx,0,cx],[0,fy,cy],[0,0,1]]`: 내부 파라미터(Intrinsic)
- `[R|t]`: 외부 파라미터(Extrinsic)
- `fx, fy`: 초점 거리(픽셀 단위)
- `cx, cy`: 주점(principal point), 보통 이미지 중심 근처

#### 직관
- 물체가 멀어질수록(Zc 커질수록) 이미지에서 작아진다.
- `fx, fy`는 렌즈/센서 특성에 따라 픽셀 스케일을 결정한다.
- `cx, cy`는 광축이 센서와 만나는 점.

### 2.4 렌즈 왜곡

실제 렌즈는 핀홀 모델처럼 완벽하지 않다.

#### 2.4.1 방사 왜곡(Radial Distortion)
렌즈 중심에서 멀수록 휘어짐.
- Barrel distortion: 가운데가 볼록(통처럼 부풀음) — 광각 렌즈 흔함
- Pincushion distortion: 가운데가 오목

모델(대표):
```
x_dist = x(1 + k1*r^2 + k2*r^4 + k3*r^6)
y_dist = y(1 + k1*r^2 + k2*r^4 + k3*r^6)
```

#### 2.4.2 접선 왜곡(Tangential Distortion)
렌즈와 센서가 완벽히 평행하지 않을 때 발생.
```
x_dist = x + [2*p1*x*y + p2*(r^2 + 2*x^2)]
y_dist = y + [p1*(r^2 + 2*y^2) + 2*p2*x*y]
```

OpenCV 왜곡 계수:
```
distCoeffs = (k1, k2, p1, p2, k3)
```

### 2.5 캘리브레이션 원리

체커보드는 코너 위치를 정확히 알 수 있는 패턴이다.

- **월드 좌표**: 체커보드 코너의 실제 3D 점(예: (0,0,0), (25,0,0), ... mm). 평면이므로 Z=0으로 둠.
- **이미지 좌표**: 사진에서 검출된 코너 픽셀 좌표.

여러 장의 이미지에서 대응점들을 모아 `cv2.calibrateCamera()`로 K, distCoeffs, R/t를 추정한다.

#### 좋은 캘리브레이션 데이터의 조건
- 체커보드가 화면 여러 위치에 등장(중앙/모서리/가장자리)
- 다양한 거리/기울기/회전
- 흔들림 없는 선명한 이미지
- 너무 적은 장수는 불안정(보통 10~20장 이상 권장)

### 2.6 Reprojection Error

캘리브레이션 후 추정된 파라미터로 3D 점을 다시 이미지에 투영했을 때, 실제 검출 코너와의 오차.
- 단위: pixel
- 일반적으로 평균 0.5px 이하가 좋고, 1px 이하를 목표로 시작
- 작을수록 좋지만 데이터가 한쪽에 치우치면 "낮지만 나쁜" 보정이 될 수 있음

---

## 3. 기초 이론을 이해하기 위한 예제 및 실습

### 3.1 체커보드 코너 검출

#### 예제 3-1: 단일 이미지 코너 검출
```python
import cv2
import numpy as np

img = cv2.imread("checker.jpg")
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

pattern_size = (9, 6)  # 내부 코너 개수(가로, 세로)
ret, corners = cv2.findChessboardCorners(gray, pattern_size)

print("found:", ret)
if ret:
    criteria = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 30, 0.001)
    corners2 = cv2.cornerSubPix(gray, corners, (11,11), (-1,-1), criteria)
    vis = img.copy()
    cv2.drawChessboardCorners(vis, pattern_size, corners2, ret)
    cv2.imwrite("corners.png", vis)
```
**확인 포인트**: `pattern_size`는 "사각형 개수"가 아니라 **내부 코너 개수**.

#### 예제 3-2: 코너 검출 실패 시 체크리스트
- 흑백이 반전되지 않았는지
- pattern_size가 (cols, rows) 맞는지
- 이미지가 너무 어둡거나 블러인지
- 체커보드가 프레임 밖으로 잘리지 않았는지

---

### 3.2 캘리브레이션 수행

#### 예제 3-3: 여러 이미지로 캘리브레이션
```python
import cv2
import numpy as np
import glob

pattern_size = (9, 6)
square_size = 25.0  # mm

objp = np.zeros((pattern_size[0]*pattern_size[1], 3), np.float32)
objp[:, :2] = np.mgrid[0:pattern_size[0], 0:pattern_size[1]].T.reshape(-1, 2)
objp *= square_size

objpoints = []  # 3D
imgpoints = []  # 2D

images = glob.glob("calib_images/*.jpg")
print("images:", len(images))

for fname in images:
    img = cv2.imread(fname)
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    ret, corners = cv2.findChessboardCorners(gray, pattern_size)
    if not ret:
        continue
    criteria = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 30, 0.001)
    corners2 = cv2.cornerSubPix(gray, corners, (11,11), (-1,-1), criteria)
    objpoints.append(objp)
    imgpoints.append(corners2)

ret, K, dist, rvecs, tvecs = cv2.calibrateCamera(
    objpoints, imgpoints, gray.shape[::-1], None, None
)

print("RMS reprojection error:", ret)
print("K=\n", K)
print("dist=", dist.ravel())
```

#### 예제 3-4: 결과 저장
```python
import numpy as np
np.savez("calib.npz", K=K, dist=dist, rms=ret)
```

```python
# 불러오기
data = np.load("calib.npz")
K = data["K"]
dist = data["dist"]
```

---

### 3.3 왜곡 보정

#### 예제 3-5: undistort
```python
import cv2
import numpy as np

data = np.load("calib.npz")
K, dist = data["K"], data["dist"]

img = cv2.imread("test.jpg")
h, w = img.shape[:2]
newK, roi = cv2.getOptimalNewCameraMatrix(K, dist, (w,h), 1, (w,h))
undist = cv2.undistort(img, K, dist, None, newK)

x,y,rw,rh = roi
cropped = undist[y:y+rh, x:x+rw]
cv2.imwrite("undist.jpg", undist)
cv2.imwrite("undist_cropped.jpg", cropped)
```

#### 예제 3-6: remap(실시간 처리에 유리)
```python
import cv2
import numpy as np

data = np.load("calib.npz")
K, dist = data["K"], data["dist"]
img = cv2.imread("test.jpg")
h, w = img.shape[:2]
newK, roi = cv2.getOptimalNewCameraMatrix(K, dist, (w,h), 1, (w,h))

map1, map2 = cv2.initUndistortRectifyMap(K, dist, None, newK, (w,h), cv2.CV_16SC2)
undist = cv2.remap(img, map1, map2, cv2.INTER_LINEAR)
cv2.imwrite("undist_remap.jpg", undist)
```
**해설**: `map1,map2`를 한 번 계산해두면 매 프레임 `remap`만 호출하면 되어 빠르다.

---

### 3.4 픽셀 → mm 측정

#### 예제 3-7: 스케일 기반 측정(단순한 경우)
조건: 카메라가 대상 평면과 평행하고, 같은 높이/거리에서 촬영.
```python
# 기준 물체: 50mm가 250px로 측정됨
mm_per_px = 50.0 / 250.0
print(mm_per_px, "mm/px")

# 측정 대상: 180px
length_mm = 180 * mm_per_px
print(length_mm, "mm")
```
**주의**: 거리/각도가 바뀌면 스케일이 달라진다.

#### 예제 3-8: 호모그래피로 평면 측정
```python
import cv2
import numpy as np

# 기준 평면의 4점(pixel) -> 실제 좌표(mm)
src = np.float32([[100,100],[500,100],[500,400],[100,400]])
dst = np.float32([[0,0],[200,0],[200,150],[0,150]])  # 200mm x 150mm

Hmat = cv2.getPerspectiveTransform(src, dst)

def px_to_mm(px, py, H):
    p = np.array([px, py, 1.0], dtype=np.float32)
    q = H @ p
    q /= q[2]
    return q[0], q[1]

print(px_to_mm(300, 250, Hmat))
```
**해설**: Day 2 원근 변환을 "측정"에 사용하는 사례.

---

## 4. 심화 이론 및 예제

### 4.1 Reprojection Error 계산

#### 예제 4-1: 평균 오차 직접 계산
```python
import cv2
import numpy as np

# calibrateCamera 후 objpoints, imgpoints, rvecs, tvecs, K, dist 사용
total_error = 0
total_points = 0
for i in range(len(objpoints)):
    imgpoints2, _ = cv2.projectPoints(objpoints[i], rvecs[i], tvecs[i], K, dist)
    err = cv2.norm(imgpoints[i], imgpoints2, cv2.NORM_L2)
    n = len(imgpoints2)
    total_error += err*err
    total_points += n

rmse = np.sqrt(total_error/total_points)
print("RMSE(px):", rmse)
```
**해석**: 낮을수록 좋지만, 촬영 다양성이 부족하면 과신 금지.

### 4.2 캘리브레이션 품질을 높이는 실습 팁

- 이미지 수: 최소 10장, 가능하면 15~30장
- 체커보드가 화면 중앙만 있으면 가장자리 왜곡 추정이 약함
- 기울어진 각도 포함
- 모션 블러 금지(삼각대/정지 상태)
- 자동초점이 켜져 있으면 초점 변화로 내부 파라미터가 흔들릴 수 있음(고정 초점 권장)
- 렌즈 줌 렌즈는 줌 변경 시 다시 캘리브레이션

### 4.3 왜곡 보정 전/후 측정 비교

#### 예제 4-2: 직선성 비교
```python
import cv2
import numpy as np

# 체커보드 라인의 직선성을 비교하는 간단한 아이디어:
# 보정 전/후에서 코너 점들을 선으로 맞춰 잔차를 비교
```
실습에서는 같은 자( ruler ) 이미지를 왜곡 보정 전/후로 찍어 가장자리 직선이 펴지는지 시각적으로 비교한다.

### 4.4 픽셀 거리 vs 실제 거리

#### 예제 4-3: 두 점 사이 거리 측정
```python
import numpy as np

def px_distance(p1, p2):
    return np.linalg.norm(np.array(p1)-np.array(p2))

p1 = (100, 200)
p2 = (400, 260)
d_px = px_distance(p1, p2)
mm_per_px = 0.2
print(d_px, "px =", d_px*mm_per_px, "mm")
```

#### 예제 4-4: 측정 오차 평가
```python
# 실제 50mm 자를 10번 측정
measured = np.array([50.2, 49.8, 50.1, 50.0, 49.9, 50.3, 50.1, 49.7, 50.0, 50.2])
true = 50.0
error = measured - true
print("mean error:", error.mean())
print("std:", measured.std())
print("MAE:", np.abs(error).mean())
```
**해설**: 평균 오차(바이어스)와 표준편차(재현성)를 분리해 봐야 한다.

### 4.5 실무 관점: 언제 캘리브레이션이 필수인가?

| 상황 | 캘리브레이션 필요성 |
|---|---|
| 단순 존재 여부 검사(OK/NG) | 낮음 |
| 픽셀 기준 대략 위치 | 낮음~중간 |
| mm 단위 치수 측정 | **높음** |
| 카메라-로봇 좌표 변환 | **매우 높음** |
| 광각 렌즈 사용 | **높음** |
| 이미지 가장자리 정밀 측정 | **높음** |

---

## 5. 이해 확인을 위한 기초 문제

**Q1.** 핀홀 카메라 모델에서 내부 파라미터 행렬 K의 구성 요소 4개는?  
- 정답: `fx, fy, cx, cy` (행렬 형태는 `[[fx,0,cx],[0,fy,cy],[0,0,1]]`).

**Q2.** 왜곡 계수 `distCoeffs`에서 일반적으로 k와 p는 무엇을 의미하는가?  
- 정답: k는 방사 왜곡 계수, p는 접선 왜곡 계수.

**Q3.** 체커보드 캘리브레이션에서 `objpoints`와 `imgpoints`는 각각 무엇인가?  
- 정답: objpoints는 체커보드 코너의 실제 3D 기준 좌표, imgpoints는 이미지에서 검출된 2D 픽셀 좌표.

**Q4.** `cv2.findChessboardCorners`의 pattern_size는 무엇을 의미하는가?  
- 정답: 체커보드 내부 코너의 개수(가로, 세로).

**Q5.** reprojection error의 단위는 보통 무엇인가?  
- 정답: 픽셀(pixel).

**Q6.** `cv2.undistort`의 역할은?  
- 정답: 카메라 내부 파라미터와 왜곡 계수를 이용해 렌즈 왜곡을 보정한 이미지를 생성한다.

**Q7.** 픽셀 거리 100px가 0.2mm/px 스케일일 때 실제 길이는?  
- 정답: 20mm.

**Q8.** 외부 파라미터 R, t는 무엇을 의미하는가?  
- 정답: 월드 좌표계를 카메라 좌표계로 변환하는 회전(R)과 이동(t).

**Q9.** 광각 렌즈에서 흔한 방사 왜곡 형태는?  
- 정답: 배럴(barrel) 왜곡.

**Q10.** `getOptimalNewCameraMatrix`를 쓰는 이유는?  
- 정답: 왜곡 보정 후 유효 영역(ROI)과 새 카메라 행렬을 조정해 검은 테두리/시야 손실을 적절히 제어하기 위해.

---

## 6. 심화 이해를 확인하기 위한 문제

**Q1.** 캘리브레이션 RMS 오차가 낮아도 실제 측정이 부정확할 수 있는 이유는?  
- 정답: 캘리브레이션 이미지가 한 위치/거리/각도에 편중되면 그 조건에서만 잘 맞고 일반화가 안 될 수 있다. 또한 초점/줌 변경, 카메라 이동, 실제 측정 평면과 캘리브레이션 평면 불일치도 원인이다.

**Q2.** 자동초점(AF) 카메라로 캘리브레이션할 때 위험한 이유는?  
- 정답: 초점이 바뀌면 유효 초점거리/투영 특성이 달라져 내부 파라미터가 변할 수 있다. 캘리브레이션과 실제 사용 시 초점이 다르면 오차가 커진다.

**Q3.** `remap` 방식이 실시간 처리에서 유리한 이유는?  
- 정답: 왜곡 보정용 매핑(map1,map2)을 한 번만 계산해두고, 이후에는 매 프레임 remap만 수행하면 되기 때문이다.

**Q4.** 픽셀-mm 스케일 환산이 평면 전체에서 일정하다고 가정할 수 없는 경우는?  
- 정답: 카메라가 평면과 기울어져 있거나(원근), 렌즈 왜곡이 크거나, 대상 높이(Z)가 위치마다 다른 경우.

**Q5.** 체커보드 대신 다른 캘리브레이션 패턴(원형 그리드, ChArUco)을 쓰는 이유는?  
- 정답: 조명/노이즈/부분 가림/정밀도 요구에 따라 코너 검출 안정성과 정확도가 달라질 수 있다. ChArUco는 부분 가림에 강한 장점이 있다.

**Q6.** 왜곡 보정 후 이미지 가장자리가 검게 비는 이유는?  
- 정답: 왜곡을 펴는 과정에서 원본 픽셀의 위치가 재배치되며, 보정된 영상 경계 밖의 정보가 없기 때문이다.

**Q7.** 카메라를 공장 라인에 재설치했을 때 캘리브레이션을 다시 해야 하는 이유는?  
- 정답: 외부 파라미터(R,t)와 측정 평면과의 관계가 바뀌고, 초점/조리개/렌즈 상태도 달라질 수 있어 기존 파라미터가 더 이상 유효하지 않다.

**Q8.** 호모그래피 기반 측정의 한계는?  
- 정답: 하나의 평면(2D) 관계만 표현한다. 대상이 같은 평면에 없거나 높이가 달라지면 측정 오차가 커진다.

**Q9.** reprojection error를 줄이기 위한 데이터 수집 전략 2가지는?  
- 정답: (1) 체커보드를 화면 전역(중앙/가장자리/코너)에 분포시키기 (2) 다양한 기울기와 거리에서 선명한 이미지를 충분히 수집하기.

**Q10.** mm 측정 시스템에서 카메라 해상도와 정확도의 관계를 설명하시오.  
- 정답: 해상도가 높을수록 1픽셀이 나타내는 실제 길이(mm/px)가 작아져 잠재적 정밀도가 높아진다. 다만 렌즈 품질, 초점, 조명, 서브픽셀 처리, 캘리브레이션 품질도 함께 좌우한다.

---

## 7. 실무에서 많이 사용되는 문제들과 정답

### 7.1 캘리브레이션 실패/품질

**P1. 문제:** `findChessboardCorners`가 자꾸 실패한다.  
- **원인:** pattern_size 오류, 초점 불량, 반사광, 체커보드 일부 잘림.
- **해결:** 내부 코너 수 재확인, 조명 개선, 체커보드 평평하게, 이미지 크기/대비 개선.

**P2. 문제:** RMS error가 너무 크다.  
- **원인:** 블러 이미지 포함, 코너 검출 부정확, 데이터 편중.
- **해결:** 나쁜 이미지 제거, cornerSubPix 사용, 다양한 위치/각도 재촬영.

**P3. 문제:** 캘리브레이션은 성공했는데 실제 측정이 안 맞는다.  
- **원인:** 캘리브레이션 후 카메라 초점/위치 변경, 측정 평면 거리 다름.
- **해결:** 초점 고정, 설치 후 재캘리브레이션, 측정 조건 고정.

### 7.2 왜곡 보정

**P4. 문제:** undistort 후 영상이 너무 많이 잘린다.  
- **원인:** `getOptimalNewCameraMatrix` alpha/ROI 설정.
- **해결:** alpha 값을 조정(0~1), ROI 확인, 크롭 여부 선택.

**P5. 문제:** 실시간 영상에서 undistort가 느리다.  
- **원인:** 매 프레임 undistort 전체 계산.
- **해결:** `initUndistortRectifyMap` + `remap` 캐시 사용.

**P6. 문제:** 가장자리로 갈수록 측정 오차가 커진다.  
- **원인:** 왜곡 보정 부족, 캘리브레이션 데이터가 중앙에 편중.
- **해결:** 가장자리 포함 데이터 재수집, 보정 후 측정, 광각 왜곡 모델 확인.

### 7.3 측정

**P7. 문제:** 픽셀 길이는 맞는데 mm 길이가 틀리다.  
- **원인:** mm/px 스케일 잘못 계산, 카메라 거리 변경.
- **해결:** 기준 자로 스케일 재계산, 카메라-대상 거리 고정, 호모그래피 사용.

**P8. 문제:** 같은 물체인데 위치마다 mm 크기가 다르게 측정된다.  
- **원인:** 원근/기울기/높이 차이.
- **해결:** 카메라를 평면에 수직 정렬, Telecentric 렌즈 검토, 호모그래피/3D 보정 적용.

**P9. 문제:** 원근 보정 후 치수가 실제와 조금 다르다.  
- **원인:** 기준점 좌표 부정확, 실제 평면 비율과 dst 크기 불일치.
- **해결:** 기준점 정밀 지정, 실제 측정값 기반 dst 설정, 서브픽셀 코너 검출 사용.

**P10. 문제:** 측정값이 흔들린다.  
- **원인:** 조명/이진화 경계 흔들림, 손떨림, 자동노출.
- **해결:** 노출 고정, 조명 안정화, 서브픽셀/에지 기반 측정, 다중 프레임 평균.

---

## 8. 실습 과제 (당일 제출용)

### 과제 A (기초)
체커보드 이미지(또는 제공 데이터셋)로:
1. 코너 검출 성공 이미지 3장 저장
2. 카메라 행렬 K, distCoeffs 출력
3. RMS reprojection error 출력

### 과제 B (응용)
왜곡 보정 전/후 비교 이미지를 만들고, 가장자리 직선이 어떻게 개선되는지 설명하라.

### 과제 C (종합)
기준 길이(예: 50mm)를 이용해 mm/px를 계산하고, 다른 물체 3개의 길이를 mm로 측정하라.  
측정값/실제값/오차를 표로 제출.

---

## 9. 다음 시간 예고

**Day 6 — 특징점 검출·매칭**
- 코너/특징점의 의미와 좋은 특징점 조건
- Harris, SIFT/ORB 특징점
- 매칭, RANSAC, 호모그래피로 객체 위치 추정
- 템플릿 매칭과 특징점 매칭의 차이
