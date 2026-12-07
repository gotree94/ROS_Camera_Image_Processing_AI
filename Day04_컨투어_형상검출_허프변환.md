# Day 4 — 기하학적 분석: 컨투어 · 형상 특징 · 허프 변환

> **1주차 4일차** | 총 학습시간 **11시간** (이론 4.5h / 실습 5.5h / 복습·평가 1h)  
> **핵심 목표**: 이진화된 객체를 "의미 있는 도형"으로 해석한다. 컨투어/형상 특징/허프 변환을 이용해 부품 개수·위치·방향·결함 후보를 정량적으로 계산할 수 있다.  
> **전제**: Day 3 (블러/이진화/모폴로지, connected components 기초)

---

## 0. 오늘의 학습 목표

1. 컨투어(contour)의 정의와 `findContours`의 동작 원리(이진 이미지, 경계 추적)를 설명할 수 있다.
2. `RETR_EXTERNAL/LIST/TREE`와 `CHAIN_APPROX_SIMPLE/NONE`의 차이를 설명할 수 있다.
3. 면적, 둘레, 중심(moment), bounding box, minAreaRect, convex hull, 원형도 등을 계산할 수 있다.
4. 형상 근사(`approxPolyDP`)로 꼭짓점 수 기반 도형 분류를 구현할 수 있다.
5. 허프 변환(Hough Line/Circle)의 원리를 설명하고 직선/원 검출에 적용할 수 있다.
6. 실제 부품 이미지에서 개수/위치/불량(크기/형상 이상) 판정을 구현할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–09:30 (0.5h) | 복습 | Day 3 파이프라인 점검(이진화/모폴로지) |
| 09:30–11:00 (1.5h) | 기초 이론 | 컨투어 개념, 계층 구조, 근사 방식 |
| 11:00–12:30 (1.5h) | 기초 실습 | findContours/drawContours/bounding box |
| 12:30–13:20 | 점심 | |
| 13:20–14:30 (1.2h) | 기초 이론 | 형상 특징(면적/둘레/모멘트/원형도/convexity) |
| 14:30–15:40 (1.2h) | 기초 실습 | 중심/각도/도형 분류/크기 필터 |
| 15:40–16:50 (1.2h) | 기초 이론+실습 | 허프 직선/원 검출 |
| 16:50–17:00 | 휴식 | |
| 17:00–18:20 (1.3h) | 심화 이론+예제 | 컨투어 계층, 결함 판정 규칙, 실무 노이즈 대응 |
| 18:20–20:00 (1.7h) | 종합 실습 | 부품 카운팅/위치/형상 검사 미니 프로젝트 |
| 20:00–21:00 (1.0h) | 평가/정리 | 기초·심화·실무 문제 풀이 및 해설 |

---

## 2. 기초 이론

### 2.1 컨투어란?

컨투어(contour)는 **같은 색상 또는 같은 강도(보통 이진 이미지의 흰 영역 경계)** 를 따라 이어진 점들의 곡선이다.  
실무에서는 "객체의 외곽선"으로 이해하면 된다.

#### 왜 중요한가?
이진화까지만 하면 "흰 픽셀 덩어리"가 있을 뿐이다. 컨투어를 추출해야 다음이 가능해진다.
- 객체 개수 세기
- 각 객체의 위치(중심), 크기(면적), 방향(각도) 계산
- 형상 분류(원/사각형/삼각형)
- 불량 판정(면적 부족, 찌그러짐, 구멍 유무)

### 2.2 findContours의 입력과 전제

```python
contours, hierarchy = cv2.findContours(image, mode, method)
```

#### 입력 이미지
- 보통 **이진 이미지**(0/255)
- OpenCV 버전에 따라 `findContours`가 입력을 변형할 수 있으므로 원본이 필요하면 복사본 사용
- 객체가 흰색(255), 배경이 검정(0)인 형태가 일반적

#### 전처리 전형
```
BGR -> Gray -> Blur -> Threshold/Otsu/Adaptive -> Morphology -> findContours
```

### 2.3 Retrieval Mode (계층 구조)

컨투어는 객체 안에 구멍이 있거나, 객체가 다른 객체 안에 있을 수 있다. 이 관계를 어떻게 반환할지 결정한다.

| mode | 의미 | 사용 예 |
|---|---|---|
| `RETR_EXTERNAL` | 가장 바깥 외곽선만 | 바깥 객체 개수 세기(가장 흔함) |
| `RETR_LIST` | 모든 컨투어, 계층 관계 단순 리스트 | 계층 필요 없고 전체 윤곽 필요 |
| `RETR_CCOMP` | 2단계 계층(외곽/홀) | 구멍 있는 객체 |
| `RETR_TREE` | 전체 계층 트리 | 중첩 구조 분석 |

#### hierarchy
`hierarchy[0][i] = [next, prev, first_child, parent]`
- `-1`이면 없음
- TREE/CCOMP에서 구멍(hole) 판별에 사용

### 2.4 Approximation Method

컨투어 점을 얼마나 저장할지 결정.

| method | 의미 | 특징 |
|---|---|---|
| `CHAIN_APPROX_NONE` | 모든 경계 점 저장 | 점이 많음, 정밀 |
| `CHAIN_APPROX_SIMPLE` | 직선 구간의 끝점만 저장 | 메모리 절약, 일반적으로 권장 |

예: 사각형은 NONE이면 수백 점, SIMPLE이면 보통 4점 근처.

### 2.5 컨투어 그리기

```python
cv2.drawContours(image, contours, contourIdx, color, thickness)
```
- `contourIdx = -1`이면 전체 컨투어
- `thickness = -1`이면 내부 채움

주의: `drawContours`는 입력 이미지 자체를 수정한다. 원본 보존 시 `img.copy()` 사용.

### 2.6 형상 특징(Shape Features)

컨투어를 얻은 후 숫자로 특징을 뽑는다.

#### 2.6.1 면적(Area)
```python
area = cv2.contourArea(cnt)
```
- 픽셀 수 기반 면적
- 너무 작은 면적은 노이즈로 제거

#### 2.6.2 둘레(Perimeter)
```python
peri = cv2.arcLength(cnt, True)  # True=닫힌 곡선
```

#### 2.6.3 모멘트(Moments)와 중심
```python
M = cv2.moments(cnt)
cx = int(M["m10"] / (M["m00"] + 1e-6))
cy = int(M["m01"] / (M["m00"] + 1e-6))
```
- `m00`은 면적과 관련
- 중심(centroid)은 로봇 픽킹 좌표, 위치 판정에 핵심

#### 2.6.4 Bounding Rectangle
```python
x, y, w, h = cv2.boundingRect(cnt)
```
- 축 정렬 사각형(AABB)
- 빠르고 단순

#### 2.6.5 최소 회전 사각형(Min Area Rect)
```python
rect = cv2.minAreaRect(cnt)   # ((cx,cy),(w,h),angle)
box = cv2.boxPoints(rect)
box = np.intp(box)
```
- 객체가 기울어져 있어도 맞는 회전 사각형
- 방향(angle) 추정 가능

#### 2.6.6 최소 외접원
```python
(x,y), radius = cv2.minEnclosingCircle(cnt)
```

#### 2.6.7 Convex Hull
```python
hull = cv2.convexHull(cnt)
```
- 객체를 감싸는 볼록 껍질
- 오목함(concavity) 측정에 활용

#### 2.6.8 형상 지표
| 지표 | 식/의미 | 용도 |
|---|---|---|
| Aspect Ratio | w/h | 길쭉함 판정 |
| Extent | area / bbox_area | bbox 대비 채움 정도 |
| Solidity | area / hull_area | 볼록한 정도(찌그러짐/결손 감지) |
| Circularity | 4π*area / perimeter^2 | 원에 가까울수록 1 |

### 2.7 다각형 근사 (Polygon Approximation)

```python
epsilon = 0.02 * cv2.arcLength(cnt, True)
approx = cv2.approxPolyDP(cnt, epsilon, True)
```
- `epsilon`이 클수록 점이 적어짐(단순해짐)
- 꼭짓점 개수로 도형 분류 가능
  - 3: 삼각형
  - 4: 사각형
  - >4: 원/다각형 후보(원형도와 함께 판정)

### 2.8 허프 변환(Hough Transform)

허프 변환은 엣지 점들을 특정 도형(직선/원)의 파라미터 공간으로 투표(voting)하여 도형을 찾는 방법이다.

#### 2.8.1 왜 필요한가?
컨투어는 "연결된 경계"를 잘 찾지만, 끊긴 선/노이즈가 있는 이미지에서 직선/원 같은 기하 도형을 찾을 때 허프 변환이 유용하다.

#### 2.8.2 HoughLines / HoughLinesP
- `HoughLines`: (rho, theta) 반환, 무한 직선
- `HoughLinesP`: 선분의 시작/끝점 반환(실무에서 더 많이 씀)

```python
lines = cv2.HoughLinesP(edges, 1, np.pi/180, threshold=100,
                        minLineLength=50, maxLineGap=10)
```

#### 2.8.3 HoughCircles
```python
circles = cv2.HoughCircles(gray, cv2.HOUGH_GRADIENT, dp=1.2, minDist=30,
                           param1=100, param2=30, minRadius=10, maxRadius=100)
```
- 조명/노이즈/파라미터에 민감
- 입력을 blur한 gray로 주는 것이 일반적

---

## 3. 기초 이론을 이해하기 위한 예제 및 실습

### 3.1 컨투어 기본

#### 예제 3-1: 이진화 후 컨투어 찾기
```python
import cv2

img = cv2.imread("parts.jpg")
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
blur = cv2.GaussianBlur(gray, (5,5), 0)
_, th = cv2.threshold(blur, 0, 255, cv2.THRESH_BINARY_INV + cv2.THRESH_OTSU)

contours, hierarchy = cv2.findContours(th, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
print("contours:", len(contours))

vis = img.copy()
cv2.drawContours(vis, contours, -1, (0,255,0), 2)
cv2.imwrite("contours.png", vis)
```
**확인 포인트**: 객체가 흰색이 되도록 threshold 방향(BINARY/INV)을 맞춘다.

#### 예제 3-2: bounding box와 중심
```python
import cv2

img = cv2.imread("parts.jpg")
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
_, th = cv2.threshold(gray, 0, 255, cv2.THRESH_BINARY_INV+cv2.THRESH_OTSU)
contours, _ = cv2.findContours(th, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

out = img.copy()
for i, cnt in enumerate(contours):
    area = cv2.contourArea(cnt)
    if area < 500:
        continue
    x,y,w,h = cv2.boundingRect(cnt)
    M = cv2.moments(cnt)
    cx = int(M["m10"]/(M["m00"]+1e-6))
    cy = int(M["m01"]/(M["m00"]+1e-6))

    cv2.rectangle(out, (x,y), (x+w, y+h), (255,0,0), 2)
    cv2.circle(out, (cx,cy), 4, (0,0,255), -1)
    cv2.putText(out, f"#{i}", (x, y-5), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0,255,0), 2)

cv2.imwrite("boxes_centers.png", out)
```

#### 예제 3-3: 면적 필터링
```python
filtered = [c for c in contours if cv2.contourArea(c) >= 1000]
print("filtered:", len(filtered))
```
**해설**: 작은 점 노이즈를 제거하는 가장 간단하고 효과적인 방법.

---

### 3.2 형상 특징 계산

#### 예제 3-4: 특징 테이블 출력
```python
import cv2
import numpy as np

img = cv2.imread("shapes.png")
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
_, th = cv2.threshold(gray, 0, 255, cv2.THRESH_BINARY_INV+cv2.THRESH_OTSU)
contours, _ = cv2.findContours(th, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

for idx, cnt in enumerate(contours):
    area = cv2.contourArea(cnt)
    peri = cv2.arcLength(cnt, True)
    x,y,w,h = cv2.boundingRect(cnt)
    aspect = w / (h + 1e-6)
    hull = cv2.convexHull(cnt)
    hull_area = cv2.contourArea(hull) + 1e-6
    solidity = area / hull_area
    circularity = 4*np.pi*area / ((peri**2) + 1e-6)
    print(f"[{idx}] area={area:.1f} peri={peri:.1f} ar={aspect:.2f} sol={solidity:.2f} circ={circularity:.2f}")
```

#### 예제 3-5: 도형 분류(삼각형/사각형/원)
```python
import cv2
import numpy as np

img = cv2.imread("shapes.png")
out = img.copy()
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
_, th = cv2.threshold(gray, 0, 255, cv2.THRESH_BINARY_INV+cv2.THRESH_OTSU)
contours, _ = cv2.findContours(th, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

for cnt in contours:
    area = cv2.contourArea(cnt)
    if area < 300: continue
    peri = cv2.arcLength(cnt, True)
    approx = cv2.approxPolyDP(cnt, 0.02 * peri, True)
    v = len(approx)

    if v == 3:
        name = "Triangle"
    elif v == 4:
        x,y,w,h = cv2.boundingRect(approx)
        ar = w/(h+1e-6)
        name = "Square" if 0.95 <= ar <= 1.05 else "Rectangle"
    else:
        circ = 4*np.pi*area/((peri**2)+1e-6)
        name = "Circle" if circ > 0.8 else "Polygon"

    x,y,w,h = cv2.boundingRect(cnt)
    cv2.drawContours(out, [approx], -1, (0,255,0), 2)
    cv2.putText(out, name, (x, y-5), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (255,0,0), 2)

cv2.imwrite("shape_classified.png", out)
```

#### 예제 3-6: minAreaRect로 방향 추정
```python
import cv2
import numpy as np

img = cv2.imread("rotated_part.jpg")
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
_, th = cv2.threshold(gray, 0,255,cv2.THRESH_BINARY_INV+cv2.THRESH_OTSU)
contours, _ = cv2.findContours(th, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

out = img.copy()
for cnt in contours:
    if cv2.contourArea(cnt) < 1000: continue
    rect = cv2.minAreaRect(cnt)  # ((cx,cy),(w,h),angle)
    box = cv2.boxPoints(rect)
    box = np.intp(box)
    cv2.drawContours(out, [box], 0, (0,255,0), 2)
    (cx,cy),(rw,rh),angle = rect
    cv2.putText(out, f"angle={angle:.1f}", (int(cx), int(cy)),
                cv2.FONT_HERSHEY_SIMPLEX, 0.5, (0,0,255), 1)
cv2.imwrite("minarearect.png", out)
```
**주의**: OpenCV 버전에 따라 angle 범위 해석이 다를 수 있어 실측 확인 필요.

---

### 3.3 허프 변환

#### 예제 3-7: HoughLinesP
```python
import cv2
import numpy as np

img = cv2.imread("road_or_parts.jpg")
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
edges = cv2.Canny(gray, 50, 150)

lines = cv2.HoughLinesP(edges, 1, np.pi/180, threshold=80,
                        minLineLength=50, maxLineGap=10)
out = img.copy()
if lines is not None:
    for x1,y1,x2,y2 in lines[:,0]:
        cv2.line(out, (x1,y1), (x2,y2), (0,255,0), 2)
cv2.imwrite("hough_lines.png", out)
```

#### 예제 3-8: HoughCircles
```python
import cv2
import numpy as np

img = cv2.imread("coins.jpg")
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
blur = cv2.medianBlur(gray, 5)

circles = cv2.HoughCircles(blur, cv2.HOUGH_GRADIENT, dp=1.2, minDist=30,
                           param1=100, param2=35, minRadius=10, maxRadius=100)
out = img.copy()
if circles is not None:
    circles = np.uint16(np.around(circles))
    for x,y,r in circles[0,:]:
        cv2.circle(out, (x,y), r, (0,255,0), 2)
        cv2.circle(out, (x,y), 2, (0,0,255), 3)
cv2.imwrite("hough_circles.png", out)
```

---

## 4. 심화 이론 및 예제

### 4.1 컨투어 계층 구조 활용

구멍이 있는 부품(와셔, 너트) 검사에서는 외곽선과 내곽선(구멍)을 구분해야 한다.

#### 예제 4-1: RETR_CCOMP
```python
import cv2

img = cv2.imread("washer.jpg")
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
_, th = cv2.threshold(gray, 0,255,cv2.THRESH_BINARY_INV+cv2.THRESH_OTSU)
contours, hierarchy = cv2.findContours(th, cv2.RETR_CCOMP, cv2.CHAIN_APPROX_SIMPLE)

out = img.copy()
for i, cnt in enumerate(contours):
    parent = hierarchy[0][i][3]
    color = (0,255,0) if parent == -1 else (0,0,255)  # 외곽:초록, 홀:빨강
    cv2.drawContours(out, contours, i, color, 2)
cv2.imwrite("hierarchy.png", out)
```
**해설**: parent가 -1이면 외곽, 아니면 홀(내부 윤곽) 가능성이 큼.

### 4.2 형상 기반 불량 판정

#### 예제 4-2: 면적/원형도 기준 판정
```python
import cv2
import numpy as np

def inspect_parts(img_bgr):
    gray = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2GRAY)
    blur = cv2.GaussianBlur(gray,(5,5),0)
    _, th = cv2.threshold(blur,0,255,cv2.THRESH_BINARY_INV+cv2.THRESH_OTSU)
    th = cv2.morphologyEx(th, cv2.MORPH_OPEN, np.ones((3,3),np.uint8))

    contours,_ = cv2.findContours(th, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    out = img_bgr.copy()
    results = []
    for cnt in contours:
        area = cv2.contourArea(cnt)
        if area < 500: continue
        peri = cv2.arcLength(cnt, True)
        circ = 4*np.pi*area/((peri*peri)+1e-6)
        x,y,w,h = cv2.boundingRect(cnt)

        ok = (2000 < area < 8000) and (circ > 0.75)
        color = (0,255,0) if ok else (0,0,255)
        label = "OK" if ok else "NG"
        cv2.rectangle(out,(x,y),(x+w,y+h),color,2)
        cv2.putText(out,f"{label} A={area:.0f} C={circ:.2f}",(x,y-5),
                    cv2.FONT_HERSHEY_SIMPLEX,0.45,color,1)
        results.append({"area":area,"circularity":circ,"ok":ok,"bbox":(x,y,w,h)})
    return out, results

img = cv2.imread("parts.jpg")
vis, results = inspect_parts(img)
cv2.imwrite("inspect.png", vis)
print(results[:3])
```

### 4.3 Convexity Defect (오목 결함)

손가락/치형/패임 감지 등에 사용 가능.
```python
import cv2
import numpy as np

cnt = contours[0]
hull_idx = cv2.convexHull(cnt, returnPoints=False)
defects = cv2.convexityDefects(cnt, hull_idx)
# defects: [start, end, far, depth]
```
**해설**: 볼록 껍질과 실제 윤곽의 차이를 통해 패인 부분을 찾는다.

### 4.4 허프 변환 파라미터 감각

#### HoughLinesP 주요 파라미터
| 파라미터 | 의미 | 너무 작으면 | 너무 크면 |
|---|---|---|---|
| threshold | 투표 수 임계값 | 선이 너무 많이 검출 | 선을 놓침 |
| minLineLength | 최소 선 길이 | 짧은 노이즈 선 검출 | 짧은 실제 선 놓침 |
| maxLineGap | 선분 사이 허용 간격 | 선이 끊겨 보임 | 멀리 떨어진 선이 붙음 |

#### HoughCircles 주요 파라미터
- `dp`: accumulator 해상도 비율
- `minDist`: 원 중심 간 최소 거리
- `param1`: Canny 높은 임계값
- `param2`: 원 검출 투표 임계값(낮을수록 많이 검출)

### 4.5 실무형 파이프라인: 카운팅 + CSV 저장

```python
import cv2
import numpy as np
import csv

img = cv2.imread("parts.jpg")
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
blur = cv2.GaussianBlur(gray,(5,5),0)
_, th = cv2.threshold(blur,0,255,cv2.THRESH_BINARY_INV+cv2.THRESH_OTSU)
th = cv2.morphologyEx(th, cv2.MORPH_OPEN, np.ones((3,3),np.uint8))
contours,_ = cv2.findContours(th, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

rows = []
out = img.copy()
for i,cnt in enumerate(contours):
    area = cv2.contourArea(cnt)
    if area < 500: continue
    M = cv2.moments(cnt)
    cx = M['m10']/(M['m00']+1e-6)
    cy = M['m01']/(M['m00']+1e-6)
    x,y,w,h = cv2.boundingRect(cnt)
    rows.append([i, area, cx, cy, x,y,w,h])
    cv2.rectangle(out,(x,y),(x+w,y+h),(0,255,0),2)
    cv2.putText(out,str(i),(x,y-5),cv2.FONT_HERSHEY_SIMPLEX,0.5,(255,0,0),1)

with open("parts.csv","w",newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["id","area","cx","cy","x","y","w","h"])
    writer.writerows(rows)

cv2.imwrite("parts_labeled.png", out)
print("count:", len(rows))
```

---

## 5. 이해 확인을 위한 기초 문제

**Q1.** 컨투어를 찾기 전에 보통 영상을 어떤 형태로 만들어야 하는가?  
- 정답: 그레이스케일 후 이진화(또는 엣지 영상)로 만들어 객체/배경 경계를 명확히 한다.

**Q2.** `cv2.RETR_EXTERNAL`은 어떤 컨투어만 반환하는가?  
- 정답: 가장 바깥쪽 외곽 컨투어만 반환한다.

**Q3.** `CHAIN_APPROX_SIMPLE`의 장점은?  
- 정답: 직선 구간의 불필요한 점을 줄여 메모리와 연산량을 절약한다.

**Q4.** 컨투어 면적을 구하는 OpenCV 함수는?  
- 정답: `cv2.contourArea(contour)`.

**Q5.** 모멘트(moments)로 중심좌표를 구하는 식은?  
- 정답: `cx = m10/m00`, `cy = m01/m00` (m00이 0이 아님을 확인).

**Q6.** `boundingRect`와 `minAreaRect`의 차이는?  
- 정답: `boundingRect`는 축 정렬 사각형, `minAreaRect`는 객체 회전을 고려한 최소 면적 회전 사각형.

**Q7.** 원형도(circularity)가 1에 가까울수록 의미하는 것은?  
- 정답: 해당 형상이 원에 가깝다.

**Q8.** `approxPolyDP`에서 epsilon이 커지면 어떻게 되는가?  
- 정답: 근사가 더 단순해져 꼭짓점 수가 줄어든다.

**Q9.** `HoughLinesP`가 `HoughLines`보다 실무에서 편한 이유는?  
- 정답: 무한 직선 파라미터가 아니라 선분의 시작점/끝점 좌표를 직접 반환한다.

**Q10.** `HoughCircles` 입력으로 보통 컬러 영상보다 어떤 영상을 권장하는가?  
- 정답: 노이즈를 줄인 그레이스케일 영상(보통 blur 적용).

---

## 6. 심화 이해를 확인하기 위한 문제

**Q1.** `findContours` 결과 객체 수가 실제보다 많게 나오는 흔한 원인 3가지는?  
- 정답: (1) 이진화 노이즈/작은 점 (2) 모폴로지 부족으로 객체가 분절 (3) 배경 텍스처/반사광이 전경으로 잡힘.

**Q2.** `RETR_EXTERNAL`만으로 부족한 경우는 어떤 상황인가?  
- 정답: 와셔/너트처럼 객체 내부 구멍 유무를 검사해야 하거나, 중첩 객체 계층을 분석해야 하는 경우.

**Q3.** 중심점 계산 시 `m00`가 0일 수 있는 상황과 대응은?  
- 정답: 면적이 0인 비정상 컨투어(점/퇴화)일 수 있다. `m00 + 1e-6`으로 나누거나 해당 컨투어를 건너뛴다.

**Q4.** 면적만으로 불량 판정을 하면 생길 수 있는 오판 사례는?  
- 정답: 면적은 정상인데 찌그러진 부품, 구멍이 막힌 부품, 깨진 위치가 다른 부품을 구분하지 못할 수 있다. 원형도/solidity/aspect ratio 등을 함께 사용해야 한다.

**Q5.** `minAreaRect` 각도를 그대로 로봇 회전값으로 쓰기 전에 확인할 것은?  
- 정답: OpenCV 버전별 angle 정의 범위, width/height 축 정의, 카메라 좌표계와 로봇 좌표계 방향(부호) 일치 여부.

**Q6.** `approxPolyDP`의 epsilon을 너무 크게 잡으면 어떤 문제가 생기는가?  
- 정답: 실제 꼭짓점이 사라져 사각형이 삼각형처럼 단순화되거나 형상 분류가 틀릴 수 있다.

**Q7.** 허프 원 검출이 실패하는 흔한 이유를 설명하시오.  
- 정답: 원 크기 범위(min/maxRadius) 부적절, 원 간 거리(minDist) 부적절, param2가 너무 크거나 작음, 블러 부족/과다, 조명으로 원 윤곽이 불완전함.

**Q8.** 컨투어 기반 검출과 허프 기반 검출을 선택하는 기준은?  
- 정답: 객체가 닫힌 영역으로 분리 가능하면 컨투어가 강력하고 형상 특징 계산이 쉽다. 끊긴 선/원 같은 기하 프리미티브를 직접 찾을 때 허프가 유리하다.

**Q9.** Solidity(면적/convex hull 면적)가 낮다는 것은 무엇을 의미하는가?  
- 정답: 오목한 부분, 패임, 결손, 노치가 있어 볼록 껍질 대비 실제 면적이 작다는 의미일 수 있다.

**Q10.** 검사 기준값(면적/원형도 임계값)을 하드코딩하면 어떤 문제가 생기는가?  
- 정답: 카메라 거리, 조명, 렌즈, 제품 모델 변경 시 즉시 오동작한다. 설정 파일/캘리브레이션/레시피 기반으로 관리해야 한다.

---

## 7. 실무에서 많이 사용되는 문제들과 정답

### 7.1 컨투어 검출

**P1. 문제:** 객체가 있는데 컨투어가 0개 나온다.  
- **원인:** 이진화 결과가 반전됨(객체가 검정, 배경이 흰색), 전처리 실패.
- **해결:** threshold 이미지 확인, `THRESH_BINARY_INV` 적용, `imshow/imwrite`로 이진화 결과부터 점검.

**P2. 문제:** 컨투어가 너무 많이 나온다.  
- **원인:** 노이즈, 배경 텍스처.
- **해결:** blur/모폴로지/면적 필터, ROI 제한, 조명 개선.

**P3. 문제:** 객체 1개가 여러 조각으로 잡힌다.  
- **원인:** 이진화 임계값 불안정, 객체 내부 그림자/반사.
- **해결:** 조명 개선, threshold 튜닝, closing/dilate, CLAHE+adaptive 조합.

**P4. 문제:** 붙어 있는 객체가 1개로 합쳐진다.  
- **원인:** 객체 간격이 좁거나 이진화가 뭉침.
- **해결:** erosion/opening, 거리변환+watershed(심화), 카메라 해상도/조명 개선.

### 7.2 형상 측정

**P5. 문제:** bounding box 크기가 프레임마다 흔들린다.  
- **원인:** 이진화 경계 노이즈, 조명 변화.
- **해결:** 노출 고정, 모폴로지 안정화, 윤곽 스무딩, 시간 평균.

**P6. 문제:** 원형 부품인데 circularity가 낮게 나온다.  
- **원인:** 윤곽이 거칠거나 이진화 경계가 들쭉날쭉함.
- **해결:** blur/모폴로지로 윤곽 안정화, 해상도 확보, perimeter 계산 특성 고려.

**P7. 문제:** minAreaRect 각도가 가끔 튄다.  
- **원인:** 정사각형에 가까운 객체는 각도 정의가 불안정, 노이즈로 긴 축이 바뀜.
- **해결:** 형상 조건 분기, 각도 후처리(범위 정규화), 프레임 평균.

### 7.3 허프 변환

**P8. 문제:** HoughLinesP가 선을 너무 많이 검출한다.  
- **원인:** threshold/minLineLength가 낮음.
- **해결:** Canny 결과 확인 후 threshold/minLineLength 상향, ROI 제한.

**P9. 문제:** HoughCircles가 원을 못 찾거나 엉뚱한 곳을 찾는다.  
- **원인:** 파라미터 부적절.
- **해결:** blur 적용, min/maxRadius를 실제 픽셀 범위로 제한, param2 조정, dp/minDist 튜닝.

**P10. 문제:** 허프 결과가 이미지마다 파라미터를 바꿔야 한다.  
- **원인:** 조명/크기/노이즈 변화.
- **해결:** 촬영 조건 표준화, 전처리 고정, 파라미터 자동 탐색 범위 제한, 가능하면 컨투어/템플릿/딥러닝 방식 검토.

---

## 8. 실습 과제 (당일 제출용)

### 과제 A (기초)
`parts.jpg`(또는 제공 샘플)에서:
1. 이진화 후 컨투어 추출
2. 객체 개수 출력
3. 각 객체 bbox/centroid/area 표시 이미지 저장

### 과제 B (응용)
도형 이미지에서 삼각형/사각형/원 분류기를 만들고, 분류 결과를 이미지에 라벨링하라.

### 과제 C (종합)
부품 검사 프로그램 작성:
- 입력: 부품 이미지
- 출력: OK/NG 라벨링 이미지, CSV(area, centroid, circularity, result)
- 기준: 면적 범위, 원형도 범위(사용자가 설정)

---

## 9. 다음 시간 예고

**Day 5 — 카메라 모델 & 캘리브레이션**
- 핀홀 카메라 모델과 렌즈 왜곡의 원리
- 체커보드 캘리브레이션으로 내부 파라미터/왜곡 계수 추정
- 왜곡 보정과 픽셀→실세계 좌표(호모그래피) 기초
- mm 단위 측정의 시작
