# Day 6 — 특징점 검출 · 매칭 · 호모그래피 · RANSAC

> **1주차 6일차** | 총 학습시간 **11시간** (이론 4.5h / 실습 5.5h / 복습·평가 1h)  
> **핵심 목표**: 이미지에서 “같은 위치/같은 물체”를 다시 찾기 위한 특징점(feature) 개념을 이해하고, ORB/SIFT 매칭 + RANSAC + 호모그래피로 객체 위치를 추정한다.  
> **전제**: Day 2(기하변환/원근), Day 4(형상/컨투어), Day 5(캘리브레이션/호모그래피)

---

## 0. 오늘의 학습 목표

1. 좋은 특징점의 조건(반복성, 구별성, 지역성, 불변성)을 설명할 수 있다.
2. 코너/블롭 특징의 차이와 Harris 코너의 직관을 설명할 수 있다.
3. SIFT/ORB의 개념 차이(정확도/속도/특허/실무 사용처)를 설명할 수 있다.
4. 디스크립터 매칭(BF/FLANN), ratio test, cross-check를 적용할 수 있다.
5. RANSAC이 오매칭(outlier)을 제거하는 원리를 설명할 수 있다.
6. `findHomography`로 객체의 위치/자세(평면)를 추정하고 경계를 그릴 수 있다.
7. 템플릿 매칭과 특징점 매칭의 적합한 사용 상황을 구분할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–09:30 (0.5h) | 복습 | Day 2/5 원근·호모그래피 연결 |
| 09:30–11:00 (1.5h) | 기초 이론 | 특징점이란, 좋은 특징점, 코너/블롭, Harris 직관 |
| 11:00–12:30 (1.5h) | 기초 실습 | Harris/ORB 키포인트 검출 및 시각화 |
| 12:30–13:20 | 점심 | |
| 13:20–14:30 (1.2h) | 기초 이론 | 디스크립터, 매칭, 거리 척도, ratio test |
| 14:30–16:00 (1.5h) | 기초 실습 | ORB/SIFT 매칭, good match 선별 |
| 16:00–16:10 | 휴식 | |
| 16:10–17:30 (1.3h) | 심화 이론+예제 | RANSAC, 호모그래피 기반 객체 위치 추정 |
| 17:30–18:20 (0.8h) | 기초/심화 실습 | 템플릿 매칭 비교 |
| 18:20–20:00 (1.7h) | 종합 실습 | 로고/부품 인식 + 위치 표시 |
| 20:00–21:00 (1.0h) | 평가/정리 | 기초·심화·실무 문제 풀이 및 해설 |

---

## 2. 기초 이론

### 2.1 특징점(Feature)이 필요한 이유

컨투어/이진화는 "배경과 분리된 객체"에 강하다. 하지만 실제 현장에서는 다음 상황이 흔하다.
- 조명이 바뀜
- 물체가 회전/이동/부분 가림
- 배경이 복잡함
- 같은 로고/패턴을 다른 위치에서 찾아야 함

이때 픽셀 자체를 비교하기보다, **다시 찾기 쉬운 특징적인 지점**을 뽑아 비교한다.

### 2.2 좋은 특징점의 조건

| 조건 | 의미 | 왜 중요한가 |
|---|---|---|
| Repeatability(반복성) | 같은 지점이 다른 이미지에서도 다시 검출됨 | 매칭 가능 |
| Distinctiveness(구별성) | 주변과 구별되는 고유한 패턴 | 오매칭 감소 |
| Locality(지역성) | 작은 영역 기반 | 부분 가림에 강함 |
| Invariance(불변성) | 회전/스케일/조명 변화에 어느 정도 강함 | 실환경 대응 |
| Efficiency(효율성) | 계산이 빠름 | 실시간/임베디드 |

예: 평평한 흰 벽의 한 점은 어디든 비슷해서 특징점으로 나쁘다. 코너, 모서리, 패턴 교차점은 좋다.

### 2.3 코너 vs 블롭

- **코너(Corner)**: 두 방향 이상으로 밝기 변화가 큰 지점. (예: 사각형 모서리)
- **블롭(Blob)**: 주변과 대비되는 덩어리/영역. (예: 어두운 배경의 밝은 점)

### 2.4 Harris Corner (직관)

창(window)을 조금 움직였을 때 밝기 변화가 얼마나 큰지 본다.
- 평탄한 영역: 어느 방향으로 움직여도 변화 작음
- 엣지: 한 방향으로만 변화 큼
- 코너: 여러 방향으로 변화 큼

OpenCV:
```python
dst = cv2.cornerHarris(gray, blockSize=2, ksize=3, k=0.04)
```

### 2.5 특징점 파이프라인

```
검출(Detector) -> 기술(Descriptor) -> 매칭(Matcher) -> 기하 검증(RANSAC/Homography)
```

- **검출**: 어디가 특징점인가? (keypoint 위치, 크기, 방향)
- **기술**: 그 주변을 숫자 벡터로 표현 (descriptor)
- **매칭**: 두 이미지의 descriptor가 비슷한 것끼리 연결
- **기하 검증**: 말이 되는 위치 관계만 남김

### 2.6 SIFT / ORB 개요

| 항목 | SIFT | ORB |
|---|---|---|
| 이름 | Scale-Invariant Feature Transform | Oriented FAST and Rotated BRIEF |
| 특징 | 스케일/회전에 강함, 성능 우수 | 빠름, 실시간 친화적 |
| 디스크립터 | 실수(float) | 이진(binary) |
| 거리 | L2/Euclidean | Hamming |
| 속도 | 상대적으로 느림 | 빠름 |
| 실무 | 정확도 중요, 서버/PC | 실시간/임베디드/로봇 |

> OpenCV 버전/빌드에 따라 SIFT 사용 가능 여부가 달라질 수 있다. ORB는 기본 OpenCV에서 보통 바로 사용 가능.

### 2.7 매칭 기초

#### BFMatcher (Brute Force)
모든 descriptor 쌍을 비교해 가장 가까운 것을 찾는다.
- 정확하지만 데이터 많으면 느릴 수 있음
- ORB(binary)에는 `NORM_HAMMING`

#### FLANN
근사 최근접 탐색. 대규모 매칭에서 빠름.

#### 좋은 매칭 선별
- **Cross check**: A->B 최선과 B->A 최선이 같을 때만
- **Ratio test (Lowe)**: best1 거리 / best2 거리 < 0.75 정도면 채택
  - 가장 좋은 매칭이 두 번째보다 확실히 좋아야 함

### 2.8 RANSAC과 호모그래피

매칭에는 오탐이 섞인다. RANSAC(Random Sample Consensus)은 랜덤으로 일부 점을 뽑아 모델(예: 호모그래피)을 만들고, 많은 점이 동의하는 모델을 선택한다.

- inlier: 모델에 맞는 점
- outlier: 오매칭/노이즈

`cv2.findHomography(srcPts, dstPts, cv2.RANSAC)`는 호모그래피와 inlier mask를 준다.

### 2.9 템플릿 매칭과의 차이

| 항목 | 템플릿 매칭 | 특징점 매칭 |
|---|---|---|
| 원리 | 작은 이미지 패치를 슬라이딩 비교 | 키포인트/디스크립터 비교 |
| 강점 | 단순, 고정 크기/방향에 강함 | 회전/스케일/시점 변화에 상대적으로 강함 |
| 약점 | 회전/스케일/조명 변화에 약함 | 반복 패턴/저텍스처에 약함 |
| 사용 예 | 정렬된 부품 위치 찾기 | 로고 인식, 평면 객체 위치 추정 |

---

## 3. 기초 이론을 이해하기 위한 예제 및 실습

### 3.1 Harris Corner

#### 예제 3-1: Harris 코너 검출
```python
import cv2
import numpy as np

img = cv2.imread('checker_or_box.jpg')
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
gray_f = np.float32(gray)

dst = cv2.cornerHarris(gray_f, blockSize=2, ksize=3, k=0.04)
dst = cv2.dilate(dst, None)  # 시각화용

vis = img.copy()
vis[dst > 0.01 * dst.max()] = [0, 0, 255]
cv2.imwrite('harris.png', vis)
```
**확인 포인트**: 코너 주변이 빨간색으로 표시되는지 확인.

### 3.2 ORB 특징점

#### 예제 3-2: ORB keypoint/descriptor
```python
import cv2

img = cv2.imread('box.jpg')
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

orb = cv2.ORB_create(nfeatures=1000)
kp, des = orb.detectAndCompute(gray, None)

print('keypoints:', len(kp))
print('descriptor shape:', None if des is None else des.shape)

vis = cv2.drawKeypoints(img, kp, None, color=(0,255,0),
                        flags=cv2.DRAW_MATCHES_FLAGS_DRAW_RICH_KEYPOINTS)
cv2.imwrite('orb_kp.png', vis)
```
**해설**: `nfeatures`는 최대 특징점 수. 너무 적으면 매칭 실패, 너무 많으면 느려짐.

### 3.3 ORB 매칭

#### 예제 3-3: BFMatcher + ratio test
```python
import cv2

img1 = cv2.imread('box.jpg', cv2.IMREAD_GRAYSCALE)
img2 = cv2.imread('scene.jpg', cv2.IMREAD_GRAYSCALE)

orb = cv2.ORB_create(2000)
kp1, des1 = orb.detectAndCompute(img1, None)
kp2, des2 = orb.detectAndCompute(img2, None)

bf = cv2.BFMatcher(cv2.NORM_HAMMING)
matches = bf.knnMatch(des1, des2, k=2)

good = []
for m, n in matches:
    if m.distance < 0.75 * n.distance:
        good.append(m)

print('matches:', len(matches), 'good:', len(good))

vis = cv2.drawMatches(img1, kp1, img2, kp2, good[:50], None,
                      flags=cv2.DrawMatchesFlags_NOT_DRAW_SINGLE_POINTS)
cv2.imwrite('orb_matches.jpg', vis)
```
**확인 포인트**: good match가 같은 패턴을 잇는지 눈으로 확인.

### 3.4 SIFT 매칭 (가능한 환경)

#### 예제 3-4: SIFT
```python
import cv2

img1 = cv2.imread('box.jpg', 0)
img2 = cv2.imread('scene.jpg', 0)

sift = cv2.SIFT_create()
kp1, des1 = sift.detectAndCompute(img1, None)
kp2, des2 = sift.detectAndCompute(img2, None)

bf = cv2.BFMatcher(cv2.NORM_L2)
matches = bf.knnMatch(des1, des2, k=2)
good = [m for m,n in matches if m.distance < 0.75*n.distance]

vis = cv2.drawMatches(img1, kp1, img2, kp2, good[:50], None)
cv2.imwrite('sift_matches.jpg', vis)
```

### 3.5 호모그래피로 객체 위치 찾기

#### 예제 3-5: 객체 경계 투영
```python
import cv2
import numpy as np

img1 = cv2.imread('box.jpg', 0)
img2 = cv2.imread('scene.jpg', 0)
orb = cv2.ORB_create(3000)
kp1, des1 = orb.detectAndCompute(img1, None)
kp2, des2 = orb.detectAndCompute(img2, None)
bf = cv2.BFMatcher(cv2.NORM_HAMMING)
matches = bf.knnMatch(des1, des2, k=2)
good = [m for m,n in matches if m.distance < 0.75*n.distance]

if len(good) >= 10:
    src = np.float32([kp1[m.queryIdx].pt for m in good]).reshape(-1,1,2)
    dst = np.float32([kp2[m.trainIdx].pt for m in good]).reshape(-1,1,2)
    H, mask = cv2.findHomography(src, dst, cv2.RANSAC, 5.0)

    h, w = img1.shape
    corners = np.float32([[0,0],[w,0],[w,h],[0,h]]).reshape(-1,1,2)
    proj = cv2.perspectiveTransform(corners, H)

    scene_color = cv2.cvtColor(img2, cv2.COLOR_GRAY2BGR)
    cv2.polylines(scene_color, [np.int32(proj)], True, (0,255,0), 3)
    cv2.imwrite('detected_object.png', scene_color)
    print('inliers:', int(mask.sum()))
else:
    print('Not enough matches')
```

### 3.6 템플릿 매칭

#### 예제 3-6: matchTemplate
```python
import cv2
import numpy as np

img = cv2.imread('scene.jpg', 0)
template = cv2.imread('logo.jpg', 0)
h, w = template.shape

res = cv2.matchTemplate(img, template, cv2.TM_CCOEFF_NORMED)
threshold = 0.8
loc = np.where(res >= threshold)

out = cv2.cvtColor(img, cv2.COLOR_GRAY2BGR)
for pt in zip(*loc[::-1]):
    cv2.rectangle(out, pt, (pt[0]+w, pt[1]+h), (0,255,0), 2)
cv2.imwrite('template_match.png', out)
```
**해설**: 같은 크기/방향의 로고 찾기에 단순하고 강력하다.

---

## 4. 심화 이론 및 예제

### 4.1 RANSAC의 직관

1. 매칭점 중 일부(호모그래피면 4쌍)를 랜덤 샘플
2. 그 점들로 모델(H) 계산
3. 나머지 점들 중 모델에 잘 맞는 점(inlier) 개수 계산
4. 반복 후 inlier가 가장 많은 모델 채택

오매칭이 있어도 다수의 정상 매칭(inlier)이 모델을 지배하면 성공한다.

### 4.2 매칭 품질을 높이는 팁

- 특징이 풍부한 템플릿/객체 이미지 사용(평평한 로고는 약함)
- 해상도 너무 낮지 않게
- 입력과 템플릿의 스케일 차이가 크면 SIFT/다중 스케일 고려
- ratio test 적용
- RANSAC reprojection threshold 적절히 조정
- ORB는 `nfeatures`를 늘려볼 수 있음

#### 예제 4-1: 매칭 전처리
```python
import cv2

img = cv2.imread('scene.jpg', 0)
clahe = cv2.createCLAHE(2.0, (8,8))
img2 = clahe.apply(img)
# 특징 검출 전에 대비를 안정화하면 도움이 될 수 있음
```

### 4.3 실패 사례 이해

| 실패 상황 | 원인 | 대응 |
|---|---|---|
| 매칭점이 거의 없음 | 특징 부족, 블러, 스케일 차이 | 선명한 패턴, SIFT/스케일 대응 |
| 매칭은 많은데 엉뚱한 곳 | 반복 패턴, 오매칭 | ratio test, RANSAC, ROI 제한 |
| 호모그래피 계산 실패 | inlier 부족 | 좋은 매칭 수 확보, threshold 조정 |
| 템플릿 매칭 실패 | 회전/크기 변화 | 멀티스케일 템플릿, 특징점 매칭 |

### 4.4 멀티스케일 템플릿 매칭

#### 예제 4-2: 스케일 변화 대응(단순 버전)
```python
import cv2
import numpy as np

img = cv2.imread('scene.jpg', 0)
template0 = cv2.imread('logo.jpg', 0)
best = None

for scale in np.linspace(0.5, 1.5, 11):
    t = cv2.resize(template0, None, fx=scale, fy=scale)
    if t.shape[0] > img.shape[0] or t.shape[1] > img.shape[1]:
        continue
    res = cv2.matchTemplate(img, t, cv2.TM_CCOEFF_NORMED)
    _, maxv, _, maxloc = cv2.minMaxLoc(res)
    if best is None or maxv > best[0]:
        best = (maxv, maxloc, t.shape)

print(best[0], best[1], best[2])
```

### 4.5 산업 응용

- 로고/라벨 위치 찾기: 템플릿 매칭 또는 ORB
- PCB 기준 마크(fiducial) 정렬: 템플릿/형상/코너
- 평면 부품 위치 추정: 특징점 + 호모그래피
- 파노라마/정합: 특징점 매칭 + 변환 추정

---

## 5. 이해 확인을 위한 기초 문제

**Q1.** 특징점 기반 매칭의 4단계를 순서대로 쓰시오.  
- 정답: 검출(Detection) -> 기술(Description) -> 매칭(Matching) -> 기하 검증(RANSAC/Homography).

**Q2.** 좋은 특징점의 조건 3가지를 쓰시오.  
- 정답: 반복성, 구별성, 지역성/불변성/효율성 등(3개 이상).

**Q3.** ORB 디스크립터 비교에 주로 사용하는 거리 척도는?  
- 정답: Hamming distance.

**Q4.** SIFT 디스크립터 비교에 주로 사용하는 거리 척도는?  
- 정답: L2(Euclidean) distance.

**Q5.** ratio test의 목적은?  
- 정답: 가장 가까운 매칭이 두 번째 후보보다 충분히 더 좋은지 확인해 모호한 오매칭을 제거한다.

**Q6.** RANSAC의 역할은?  
- 정답: 오매칭(outlier)이 섞인 데이터에서 정상 데이터(inlier)에 맞는 모델을 강건하게 추정한다.

**Q7.** `findHomography`에 `cv2.RANSAC`을 넣으면 얻는 장점은?  
- 정답: 일부 오매칭이 있어도 inlier 기반으로 호모그래피를 추정하고 mask를 얻을 수 있다.

**Q8.** 템플릿 매칭이 잘 맞는 상황 한 가지는?  
- 정답: 객체 크기/회전 변화가 거의 없고, 촬영 조건이 고정된 환경.

**Q9.** 특징점 매칭이 템플릿 매칭보다 유리한 상황 한 가지는?  
- 정답: 객체가 회전/스케일/시점 변화가 있는 경우(평면 객체).

**Q10.** `drawMatches`로 확인해야 할 것은?  
- 정답: 매칭 선이 실제로 같은 물체의 같은 부위를 연결하는지(오매칭 여부).

---

## 6. 심화 이해를 확인하기 위한 문제

**Q1.** 반복 패턴(격자, 동일한 구멍 패턴)에서 특징점 매칭이 어려운 이유는?  
- 정답: 서로 다른 위치의 디스크립터가 비슷해져 구별성이 떨어지고 오매칭이 늘어난다.

**Q2.** ORB의 `nfeatures`를 너무 크게 하면 생기는 장단점은?  
- 정답: 장점은 매칭 후보 증가로 찾을 확률이 올라갈 수 있음. 단점은 계산량 증가, 오매칭 후보 증가.

**Q3.** 호모그래피를 계산하려면 최소 몇 쌍의 대응점이 필요한가? 그리고 왜 더 많은 점을 쓰는가?  
- 정답: 최소 4쌍. 실제로는 노이즈/오매칭 때문에 더 많은 점과 RANSAC을 사용해 안정적으로 추정한다.

**Q4.** 저텍스처(무늬 없는 금속판)에서 특징점 매칭이 잘 안 되는 이유와 대안은?  
- 정답: 구별되는 코너/패턴이 부족하기 때문. 대안은 조명/패턴 투사, 템플릿 매칭, 엣지/형상 기반, 마커 부착, 딥러닝.

**Q5.** 템플릿 매칭의 threshold를 낮추면/높이면 각각 어떤 일이 생기는가?  
- 정답: 낮추면 검출은 늘지만 오탐이 증가. 높이면 오탐은 줄지만 미검출이 증가.

**Q6.** RANSAC 임계값(reprojection threshold)을 너무 크게/작게 잡을 때 문제는?  
- 정답: 너무 크면 잘못된 매칭도 inlier로 포함될 수 있고, 너무 작으면 정상 매칭도 버려져 모델 추정이 실패할 수 있다.

**Q7.** `findHomography`가 실패하거나 이상한 결과를 내는 흔한 원인은?  
- 정답: 대응점 부족, 대응점이 한 직선/좁은 영역에 집중(collinear/degenerate), 오매칭 과다.

**Q8.** 평면 객체가 아닌 3D 객체에 2D 호모그래피를 적용할 때 한계는?  
- 정답: 시점 변화에 따라 3D 구조의 투영 관계가 단일 호모그래피로 완전히 설명되지 않아 오차가 커질 수 있다.

**Q9.** 특징점 매칭 전 CLAHE 같은 전처리가 도움이 될 때는?  
- 정답: 저대비/조명 불균일로 특징이 잘 안 잡히는 경우. 단 과도하면 노이즈 특징이 늘 수 있다.

**Q10.** 산업 검사에서 템플릿 매칭을 먼저 고려하는 경우는?  
- 정답: 대상 위치/크기/방향이 거의 고정되어 있고 패턴이 명확하며, 빠르고 단순한 해법이 필요한 경우.

---

## 7. 실무에서 많이 사용되는 문제들과 정답

### 7.1 특징점 검출/매칭

**P1. 문제:** keypoint가 너무 적다.  
- **원인:** 이미지가 흐리거나 저텍스처, threshold 높음.
- **해결:** 선명도 개선, CLAHE, `nfeatures` 증가, 다른 detector(SIFT/AKAZE) 시도.

**P2. 문제:** 매칭 결과가 엉망이다.  
- **원인:** 오매칭, 반복 패턴.
- **해결:** ratio test, RANSAC, ROI 제한, 특징 풍부한 영역 사용.

**P3. 문제:** SIFT가 실행 안 된다.  
- **원인:** OpenCV 빌드/버전 차이.
- **해결:** `opencv-contrib-python` 확인, 환경 버전 점검, 대안으로 ORB/AKAZE 사용.

**P4. 문제:** 실시간인데 특징점 매칭이 느리다.  
- **원인:** 고해상도, 특징점 과다.
- **해결:** ROI/다운스케일, nfeatures 제한, ORB 사용, 프레임 스킵.

### 7.2 객체 위치 추정

**P5. 문제:** 호모그래피 박스가 이상하게 찌그러진다.  
- **원인:** 오매칭 inlier 부족, 잘못된 기하 추정.
- **해결:** 최소 매칭 수 조건 강화(`len(good)`), RANSAC threshold 조정, 매칭 품질 확인.

**P6. 문제:** 정면 로고는 찾는데 기울어진 로고는 못 찾는다.  
- **원인:** 템플릿 매칭 사용.
- **해결:** 특징점 매칭+호모그래피 또는 회전/스케일 멀티 템플릿.

**P7. 문제:** 카메라가 흔들릴 때 위치가 튄다.  
- **원인:** 매칭/검출 프레임별 변동.
- **해결:** 시간 평균, tracking 결합, 카메라 고정, 조명 안정화.

### 7.3 템플릿 매칭

**P8. 문제:** 템플릿 매칭 점수가 전반적으로 낮다.  
- **원인:** 조명 차이, 크기/회전 차이, 템플릿 품질.
- **해결:** 템플릿 재추출, 정규화 방법(TMNORMED) 사용, 멀티스케일/회전 탐색.

**P9. 문제:** 비슷한 부품을 여러 개 잘못 찾는다.  
- **원인:** 반복 패턴/유사 형상.
- **해결:** NMS(중복 박스 제거), ROI 제한, 형상/색상 후검증.

**P10. 문제:** 조명 바뀌면 매칭 실패.  
- **원인:** 픽셀 밝기 민감.
- **해결:** 조명 고정, 히스토그램 정규화/CLAHE, edge 기반/feature 기반으로 전환.

---

## 8. 실습 과제 (당일 제출용)

### 과제 A (기초)
1. ORB로 keypoint를 검출하고 시각화 이미지 저장
2. 두 이미지에서 ORB 매칭 후 good match만 표시
3. ratio test 적용 전/후 매칭 수 비교

### 과제 B (응용)
템플릿 매칭으로 로고 위치를 찾고 bounding box를 그려라.  
동일 이미지에 대해 ORB 매칭도 수행해 결과를 비교하라.

### 과제 C (종합)
로고/부품 이미지 1장을 기준으로, 다른 장면 이미지에서 객체를 찾고 호모그래피 박스를 그려라.  
실패한 경우 원인(조명/회전/블러/저텍스처)을 분석해 5줄 이상 작성.

---

## 9. 다음 시간 예고

**Day 7 — 3D 비전 기초**
- 깊이(depth)와 3D 좌표의 개념
- 스테레오 비전 원리
- RealSense/D455 같은 RGB-D 센서 데이터 구조
- 포인트 클라우드 시각화와 기본 필터링
