# Day 7 — 3D 비전 기초: 스테레오 · 깊이 · 포인트 클라우드

> **1주차 7일차** | 총 학습시간 **11시간** (이론 4.5h / 실습 5.5h / 복습·평가 1h)  
> **핵심 목표**: 2D 이미지에서 한 단계 나아가 깊이(depth)와 3D 좌표를 이해한다. 스테레오 비전과 RGB-D 카메라(RealSense 계열)의 원리를 배우고, 포인트 클라우드를 생성/시각화/필터링한다.  
> **전제**: Day 5(카메라 모델/캘리브레이션), Day 6(특징점/매칭)

---

## 0. 오늘의 학습 목표

1. 2D 픽셀 좌표와 3D 카메라 좌표의 관계를 설명할 수 있다.
2. 스테레오 비전의 원리(기준선, disparity, triangulation)를 설명할 수 있다.
3. disparity map과 depth map의 차이를 이해하고 변환 관계를 설명할 수 있다.
4. RGB-D 카메라(RealSense 등)의 컬러/깊이/정렬(alignment) 개념을 설명할 수 있다.
5. 포인트 클라우드의 구조(x,y,z, color)와 기본 처리(시각화, 다운샘플, 노이즈 제거)를 수행할 수 있다.
6. 산업 현장에서 2D 비전과 3D 비전의 선택 기준을 설명할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–09:30 (0.5h) | 복습 | Day 5 카메라 모델/캘리브레이션 핵심 |
| 09:30–11:00 (1.5h) | 기초 이론 | 깊이란 무엇인가, 핀홀/삼각측량, 스테레오 기하 |
| 11:00–12:30 (1.5h) | 기초 실습 | 스테레오 이미지 disparity 계산(OpenCV) |
| 12:30–13:20 | 점심 | |
| 13:20–14:30 (1.2h) | 기초 이론 | RGB-D 센서 구조, depth map, intrinsics로 3D 복원 |
| 14:30–16:00 (1.5h) | 기초 실습 | depth 이미지 처리, 3D 점 계산, RealSense/샘플 데이터 |
| 16:00–16:10 | 휴식 | |
| 16:10–17:30 (1.3h) | 심화 이론+예제 | 포인트클라우드(Open3D), 필터링, 정합 개념 |
| 17:30–20:00 (2.5h) | 종합 실습 | depth->point cloud 생성/시각화/거리 측정 |
| 20:00–21:00 (1.0h) | 평가/정리 | 기초·심화·실무 문제 풀이 및 해설 |

---

## 2. 기초 이론

### 2.1 왜 3D 비전이 필요한가?

2D 이미지는 3D 세계를 평면으로 투영한 결과라서 깊이 정보가 손실된다.
- 같은 픽셀 크기의 물체라도 가까우면 크게, 멀면 작게 보임
- 물체의 실제 높이/부피/거리/기울기를 알기 어려움

산업 현장 예:
- 박스 높이 측정, 적재량 확인
- 로봇이 물체를 집기 위한 3D 위치 파악
- 평면이 아닌 표면의 굴곡/변형 검사
- 빈피킹(bin picking): 섞인 부품의 위치/자세 추정

### 2.2 깊이(Depth)의 의미

깊이는 보통 **카메라 좌표계 기준 Z 값**(카메라에서 물체까지의 거리)을 의미한다.
- 단위: mm, m, 또는 센서 스케일(예: depth pixel 값 1000 = 1m)
- depth image의 각 픽셀은 "해당 픽셀 방향에 있는 물체까지의 거리"를 담는다.

### 2.3 2D 픽셀에서 3D로 (역투영)

Day 5의 핀홀 모델:
```
u = fx * X / Z + cx
v = fy * Y / Z + cy
```

Z(depth)를 알면 역으로 X,Y를 구할 수 있다.
```
X = (u - cx) * Z / fx
Y = (v - cy) * Z / fy
Z = depth(u,v)
```

이것이 RGB-D 카메라가 강력한 이유다. depth만 알면 픽셀을 3D 점으로 바꿀 수 있다.

### 2.4 스테레오 비전 원리

사람의 두 눈처럼, **서로 조금 떨어진 두 카메라**로 같은 장면을 본다.

#### 핵심 용어
| 용어 | 의미 |
|---|---|
| Baseline (B) | 두 카메라 중심 사이 거리 |
| Disparity (d) | 같은 점이 좌/우 이미지에서 보이는 x 위치 차이 |
| Focal length (f) | 초점 거리(픽셀 단위) |
| Depth (Z) | 거리 |

#### 기본 식(정렬된 스테레오)
```
Z = f * B / d
```

- disparity `d`가 크다 = 가까운 물체
- disparity `d`가 작다 = 먼 물체
- `d = 0`에 가까우면 매우 먼 거리(또는 계산 불가)

#### 직관
가까운 물체는 왼쪽 눈/오른쪽 눈에서 위치 차이가 크게 보인다. 먼 물체는 차이가 작다.

### 2.5 스테레오 처리 흐름

```
Left/Right 이미지
 -> Calibration(내부/외부)
 -> Rectification(좌우 이미지 행 정렬)
 -> Stereo Matching(대응점 찾기)
 -> Disparity map
 -> Depth map / Point cloud
```

#### Rectification
두 이미지를 같은 평면상에서 행(row)이 맞도록 정렬한다. 그러면 대응점을 같은 행에서 좌우로만 찾으면 된다(탐색이 2D -> 1D로 줄어듦).

### 2.6 스테레오 매칭 알고리즘

| 알고리즘 | 특징 |
|---|---|
| StereoBM | 빠름, 단순, 텍스처 필요 |
| StereoSGBM | BM보다 정밀한 편, 많이 사용 |
| Deep learning stereo | 성능 우수, 연산 비용 큼 |

OpenCV:
```python
stereo = cv2.StereoSGBM_create(...)
disparity = stereo.compute(left_gray, right_gray)
```

### 2.7 RGB-D 카메라

RGB-D 카메라는 색상(RGB)과 깊이(Depth)를 함께 제공한다.

예: Intel RealSense D400 계열, Kinect 계열, Orbbec 등

#### 일반 구성
- RGB 카메라
- Depth 센서(스테레오 IR, Structured Light, ToF 방식 등)
- IR projector(패턴을 비춰 텍스처 없는 표면도 매칭 도움)

#### 장점
- depth를 직접 제공(스테레오 계산 부담 감소)
- 실시간 3D 응용에 편리

#### 주의
- 검은색/반사/투명 물체에서 depth 손실 가능
- 야외 햇빛(IR 간섭) 영향
- 유효 거리 범위 존재

### 2.8 포인트 클라우드(Point Cloud)

포인트 클라우드는 3D 점들의 집합이다.
- 각 점: `(X, Y, Z)` 또는 `(X, Y, Z, R, G, B)`
- 형식: PCD, PLY, XYZ 등

#### 용도
- 3D 시각화
- 물체 크기/위치 추정
- 평면 검출(바닥/테이블 제거)
- 물체 분할(clustering)
- 로봇 픽킹

### 2.9 Open3D 기초

Open3D는 포인트 클라우드/메쉬/3D 시각화에 널리 쓰이는 Python 라이브러리.

주요 기능:
- point cloud 생성/시각화
- voxel downsampling
- outlier 제거
- plane segmentation(RANSAC)
- ICP 정합

---

## 3. 기초 이론을 이해하기 위한 예제 및 실습

### 3.1 disparity 계산 (스테레오 이미지)

#### 예제 3-1: StereoBM
```python
import cv2
import numpy as np

left = cv2.imread('left.png', cv2.IMREAD_GRAYSCALE)
right = cv2.imread('right.png', cv2.IMREAD_GRAYSCALE)

stereo = cv2.StereoBM_create(numDisparities=16*6, blockSize=15)
disp = stereo.compute(left, right).astype(np.float32) / 16.0

disp_vis = cv2.normalize(disp, None, 0, 255, cv2.NORM_MINMAX)
disp_vis = np.uint8(disp_vis)
cv2.imwrite('disparity_bm.png', disp_vis)
print('disp min/max:', disp.min(), disp.max())
```
**확인 포인트**: 가까운 물체가 더 밝거나(시각화 설정에 따라) disparity 값이 큰지 확인.

#### 예제 3-2: StereoSGBM
```python
import cv2
import numpy as np

left = cv2.imread('left.png', 0)
right = cv2.imread('right.png', 0)

window_size = 5
min_disp = 0
num_disp = 16*6  # 16의 배수

stereo = cv2.StereoSGBM_create(
    minDisparity=min_disp,
    numDisparities=num_disp,
    blockSize=5,
    P1=8*3*window_size**2,
    P2=32*3*window_size**2,
    disp12MaxDiff=1,
    uniquenessRatio=10,
    speckleWindowSize=100,
    speckleRange=32
)

disp = stereo.compute(left, right).astype(np.float32) / 16.0
disp_vis = cv2.normalize(disp, None, 0, 255, cv2.NORM_MINMAX).astype(np.uint8)
cv2.imwrite('disparity_sgbm.png', disp_vis)
```

### 3.2 depth 계산

#### 예제 3-3: disparity -> depth
```python
import numpy as np

f = 700.0      # pixels
B = 0.12       # meters (baseline)
disp = np.array([35.0, 70.0, 140.0], dtype=np.float32)

Z = f * B / disp
print(Z)  # disparity가 클수록 depth가 작음
```

### 3.3 RGB-D depth 이미지 다루기

#### 예제 3-4: depth png 읽기
```python
import cv2
import numpy as np

# depth 이미지는 보통 uint16 (mm 단위 저장 사례 많음)
depth = cv2.imread('depth.png', cv2.IMREAD_UNCHANGED)
print(depth.shape, depth.dtype)
print('min/max:', depth.min(), depth.max())

# 시각화용 정규화
depth_vis = cv2.normalize(depth, None, 0, 255, cv2.NORM_MINMAX)
depth_vis = depth_vis.astype(np.uint8)
cv2.imwrite('depth_vis.png', depth_vis)
```

#### 예제 3-5: 특정 픽셀의 거리 읽기
```python
u, v = 320, 240
z = depth[v, u]
print('depth at center (raw):', z)
# z가 mm 단위라면
print('meters:', z / 1000.0)
```

### 3.4 픽셀 -> 3D 포인트

#### 예제 3-6: 역투영
```python
import numpy as np

fx, fy = 615.0, 615.0
cx, cy = 320.0, 240.0

def pixel_to_3d(u, v, depth_value_m):
    Z = depth_value_m
    X = (u - cx) * Z / fx
    Y = (v - cy) * Z / fy
    return X, Y, Z

print(pixel_to_3d(320, 240, 1.5))  # 중앙은 대략 (0,0,Z)
```

### 3.5 Open3D 포인트 클라우드

#### 예제 3-7: numpy -> point cloud
```python
import numpy as np
import open3d as o3d

# 샘플 점 1000개
pts = np.random.rand(1000, 3)
pcd = o3d.geometry.PointCloud()
pcd.points = o3d.utility.Vector3dVector(pts)

o3d.io.write_point_cloud("sample.ply", pcd)
# o3d.visualization.draw_geometries([pcd])  # GUI 환경에서
```

#### 예제 3-8: depth + color로 point cloud 생성
```python
import cv2
import numpy as np
import open3d as o3d

color = cv2.imread('color.png')
depth = cv2.imread('depth.png', cv2.IMREAD_UNCHANGED)

color_rgb = cv2.cvtColor(color, cv2.COLOR_BGR2RGB)
h, w = depth.shape
fx, fy = 615.0, 615.0
cx, cy = w/2, h/2

points = []
colors = []
for v in range(0, h, 2):
    for u in range(0, w, 2):
        z = depth[v, u] / 1000.0  # mm -> m
        if z <= 0:
            continue
        x = (u - cx) * z / fx
        y = (v - cy) * z / fy
        points.append([x, y, z])
        colors.append(color_rgb[v, u] / 255.0)

pcd = o3d.geometry.PointCloud()
pcd.points = o3d.utility.Vector3dVector(np.array(points))
pcd.colors = o3d.utility.Vector3dVector(np.array(colors))
o3d.io.write_point_cloud('scene.ply', pcd)
print('points:', len(points))
```
**주의**: 위 이중 for문은 이해용이다. 실제로는 numpy 벡터화나 Open3D의 RGBD 함수가 훨씬 빠르다.

---

## 4. 심화 이론 및 예제

### 4.1 Depth 품질 문제

| 문제 | 원인 | 영향 |
|---|---|---|
| 구멍(hole) | 반사, 투명, 검은 물체, 가림 | depth 0 또는 무효 |
| 노이즈 | 센서 한계, 멀리 있는 영역 | 표면 울퉁불퉁 |
| 비행 픽셀(flying pixels) | 경계에서 깊이 섞임 | 엉뚱한 3D 점 |
| 범위 제한 | 센서 사양 | 너무 가까움/멀면 무효 |

### 4.2 Depth 필터링

#### 예제 4-1: 유효 범위 필터
```python
import numpy as np

depth_m = depth.astype(np.float32) / 1000.0
valid = (depth_m > 0.2) & (depth_m < 2.0)
filtered = np.where(valid, depth_m, 0)
```

#### 예제 4-2: Open3D voxel downsample / outlier 제거
```python
import open3d as o3d

pcd = o3d.io.read_point_cloud('scene.ply')
print('before:', len(pcd.points))

pcd_down = pcd.voxel_down_sample(voxel_size=0.01)  # 1cm
print('down:', len(pcd_down.points))

pcd_clean, ind = pcd_down.remove_statistical_outlier(nb_neighbors=20, std_ratio=2.0)
print('clean:', len(pcd_clean.points))
o3d.io.write_point_cloud('scene_clean.ply', pcd_clean)
```

### 4.3 RGB-Depth 정렬(Alignment)

RGB 카메라와 Depth 센서의 위치/시야가 다를 수 있다. 그래서 "depth 픽셀"이 "color 픽셀"과 같은 지점을 가리키게 맞추는 과정이 필요하다.
- RealSense SDK는 align 기능 제공
- 산업 응용에서 색상+깊이를 같이 쓰려면 정렬이 중요

### 4.4 평면 분할(Plane Segmentation)

테이블/바닥 평면을 제거하면 물체만 남기기 쉽다.

#### 예제 4-3: RANSAC plane
```python
import open3d as o3d

pcd = o3d.io.read_point_cloud('scene_clean.ply')
plane_model, inliers = pcd.segment_plane(distance_threshold=0.01,
                                         ransac_n=3,
                                         num_iterations=1000)
[a,b,c,d] = plane_model
print(f"Plane: {a:.3f}x + {b:.3f}y + {c:.3f}z + {d:.3f} = 0")

plane = pcd.select_by_index(inliers)
objects = pcd.select_by_index(inliers, invert=True)
o3d.io.write_point_cloud('plane.ply', plane)
o3d.io.write_point_cloud('objects.ply', objects)
```

### 4.5 2D vs 3D 선택 기준

| 문제 | 2D로 충분 | 3D 권장 |
|---|---|---|
| 라벨 OCR/QR | O |  |
| 평면 표면 스크래치 | O |  |
| 부품 높이/부피 |  | O |
| 로봇 픽킹 높이(Z) | 제한적 | O |
| 박스 적재/겹침 | 제한적 | O |
| 평면 치수 측정 | O(캘리브레이션 시) | 경우에 따라 |

### 4.6 산업 팁

- 깊이가 꼭 필요하지 않으면 2D가 더 싸고 빠르고 안정적이다.
- 3D는 조명보다 센서 특성/재질/거리/반사 특성 영향을 크게 받는다.
- 금속 반사, 검정 고무, 투명 플라스틱은 depth가 잘 안 나올 수 있다.

---

## 5. 이해 확인을 위한 기초 문제

**Q1.** 스테레오 비전에서 disparity가 커질수록 물체 거리는 일반적으로 어떻게 되는가?  
- 정답: 가까워진다(거리 Z는 대략 `f*B/d`로 disparity에 반비례).

**Q2.** 식 `Z = f*B/d`에서 각 기호의 의미는?  
- 정답: Z는 깊이(거리), f는 초점거리(픽셀), B는 baseline(두 카메라 간 거리), d는 disparity.

**Q3.** RGB-D 카메라가 제공하는 두 가지 핵심 데이터는?  
- 정답: RGB(컬러) 영상과 Depth(깊이) 영상.

**Q4.** depth 이미지의 픽셀 값이 1500이고 단위가 mm라면 실제 거리는?  
- 정답: 1.5m.

**Q5.** 픽셀 `(u,v)`와 depth `Z`를 알 때 3D X 좌표를 구하는 식은?  
- 정답: `X = (u-cx) * Z / fx`.

**Q6.** 포인트 클라우드의 각 점이 최소한 가져야 하는 정보는?  
- 정답: 3D 좌표 `(X,Y,Z)`.

**Q7.** Open3D에서 voxel downsampling의 목적은?  
- 정답: 점 개수를 줄여 연산량을 낮추고 데이터를 정리한다.

**Q8.** 스테레오 정렬(rectification)을 하는 이유는?  
- 정답: 대응점 탐색을 같은 행(1차원)으로 제한해 매칭을 단순하고 안정적으로 만들기 위해.

**Q9.** depth가 0으로 나오는 경우의 가능한 원인 하나는?  
- 정답: 센서가 유효 깊이를 측정하지 못함(반사/투명/범위 밖/가림 등).

**Q10.** 2D 비전 대신 3D 비전이 필요한 예를 하나 쓰시오.  
- 정답: 박스 높이 측정, 로봇 빈피킹의 Z 높이 추정, 적재 부피 측정 등.

---

## 6. 심화 이해를 확인하기 위한 문제

**Q1.** disparity 계산이 텍스처가 없는 흰 벽에서 어려운 이유는?  
- 정답: 좌/우 이미지에서 대응점을 구별할 특징이 부족해 매칭이 모호해지기 때문이다.

**Q2.** RGB와 Depth를 정렬하지 않고 색상을 입히면 어떤 문제가 생기는가?  
- 정답: 색상이 실제 3D 위치와 어긋나 잘못된 색의 포인트 클라우드가 생성된다.

**Q3.** voxel size를 너무 크게/작게 설정하면 각각 어떤 문제가 생기는가?  
- 정답: 너무 크면 세부 형상이 사라지고, 너무 작으면 데이터가 많아 처리 속도가 느려진다.

**Q4.** statistical outlier removal이 하는 역할을 설명하시오.  
- 정답: 주변 점들과의 평균 거리 통계를 이용해 고립된 이상치 점(노이즈)을 제거한다.

**Q5.** 평면 RANSAC 분할이 bin picking 전처리에 유용한 이유는?  
- 정답: 바닥/테이블 같은 큰 평면을 제거하면 대상 물체 포인트만 남겨 후속 분할/인식이 쉬워진다.

**Q6.** `f*B/d` 식에서 baseline B를 크게 하면 장단점은?  
- 정답: 장점은 원거리 깊이 분해능이 좋아질 수 있음. 단점은 카메라가 커지고 근거리 사각지대/가림(occlusion)이 증가할 수 있다.

**Q7.** 투명 플라스틱 컵에서 RGB-D depth가 잘 안 잡히는 이유를 설명하시오.  
- 정답: 적외선/패턴이 투과하거나 굴절/반사되어 센서가 안정적인 반사 신호를 받기 어렵기 때문이다.

**Q8.** 포인트 클라우드 좌표를 카메라 좌표계에서 로봇 좌표계로 바꾸려면 무엇이 필요한가?  
- 정답: 카메라-로봇 간 외부 파라미터(회전/이동) 또는 hand-eye calibration 결과 변환행렬.

**Q9.** depth map을 단순 컬러맵으로 시각화할 때 주의할 점은?  
- 정답: 시각화용 정규화는 보기 편하게 만든 것일 뿐 실제 거리값이 아니다. 측정에는 원본 depth 값을 사용해야 한다.

**Q10.** 2D 검사로 가능해 보이는 문제를 굳이 3D로 풀면 생길 수 있는 단점은?  
- 정답: 비용 증가, 센서 설치/캘리브레이션 복잡도 증가, 노이즈/재질 문제, 처리량 감소.

---

## 7. 실무에서 많이 사용되는 문제들과 정답

### 7.1 센서/데이터

**P1. 문제:** RealSense depth가 검은 물체에서 0으로 나온다.  
- **원인:** 적외선 흡수/반사 부족.
- **해결:** 조명/재질/각도 조정, 센서 노출 설정 조정, 다른 센서(ToF/레이저 프로파일러) 검토.

**P2. 문제:** 투명 물체 깊이가 이상하다.  
- **원인:** 투과/굴절.
- **해결:** 3D 센서 한계 인정, 배경 패턴/편광/간접 측정/2D+규칙 방식 검토.

**P3. 문제:** depth 이미지와 color 이미지가 어긋난다.  
- **원인:** 센서 위치 차이, alignment 미적용.
- **해결:** SDK align 적용, intrinsics/extrinsics 확인.

### 7.2 포인트 클라우드

**P4. 문제:** 포인트 클라우드가 너무 느리다.  
- **원인:** 점 수가 너무 많음.
- **해결:** voxel downsample, ROI crop, 프레임 스킵.

**P5. 문제:** 포인트 클라우드에 떠다니는 노이즈 점이 많다.  
- **원인:** depth 노이즈, 경계 오차.
- **해결:** statistical/radius outlier removal, depth range 필터.

**P6. 문제:** 평면 제거 후 물체도 같이 사라진다.  
- **원인:** distance_threshold가 너무 큼.
- **해결:** 임계값 축소, ROI 먼저 자르기, 평면 후보 영역 제한.

### 7.3 측정/적용

**P7. 문제:** depth로 계산한 거리와 실제 거리가 다르다.  
- **원인:** depth scale 단위 착오(mm/m), intrinsics 오류.
- **해결:** 센서 depth scale 확인, 캘리브레이션 파라미터 확인.

**P8. 문제:** 스테레오 disparity가 지저분하다.  
- **원인:** 텍스처 부족, 파라미터 부적절, 조명 불균일.
- **해결:** 조명/패턴 개선, SGBM 파라미터 튜닝, rectification 확인.

**P9. 문제:** 실외에서 RGB-D가 불안정하다.  
- **원인:** 태양광 IR 간섭.
- **해결:** 실외 대응 센서/차광/ToF/스테레오 방식 재검토.

**P10. 문제:** 3D 좌표를 로봇에 보냈는데 위치가 틀린다.  
- **원인:** 좌표계 불일치(카메라/로봇/툴 좌표계).
- **해결:** hand-eye calibration, 축 방향/단위(mm/m) 확인, TF 체계 정리.

---

## 8. 실습 과제 (당일 제출용)

### 과제 A (기초)
1. 스테레오 샘플 이미지로 disparity map 생성
2. depth 이미지를 읽어 min/max/center depth 출력
3. 중심 픽셀을 3D 좌표(X,Y,Z)로 변환

### 과제 B (응용)
Open3D로 포인트 클라우드를 생성하고:
- voxel downsampling
- statistical outlier removal
- 결과 PLY 저장

### 과제 C (종합)
테이블 위 물체 장면(샘플 RGB-D 가능)에서:
- 포인트 클라우드 생성
- 평면(RANSAC) 제거
- 남은 물체 포인트 수를 출력  
보고서에 2D로 풀기 어려운 이유를 3줄 이상 적기.

---

## 9. 다음 시간 예고

**Day 8 — 산업 계측·검사 응용 (모듈 A 종합)**
- 치수 측정, OCR/바코드/QR
- 템플릿 기반 검사
- 전통 비전 검사 파이프라인 통합
- **모듈 A(영상처리 기초) 전체 종합 평가/실습**
