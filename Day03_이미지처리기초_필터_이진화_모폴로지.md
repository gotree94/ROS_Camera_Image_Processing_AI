# Day 3 — 이미지 처리 기초: 필터링 · 히스토그램 · 이진화 · 모폴로지

> **1주차 3일차** | 총 학습시간 **11시간** (이론 4.5h / 실습 5.5h / 복습·평가 1h)  
> **핵심 목표**: 노이즈를 줄이고, 대비를 개선하고, 전경/배경을 분리한 뒤, 형태를 정리하여 **결함 후보를 추출하는 전통 비전 파이프라인**을 완성한다.  
> **전제**: Day 1~2 (ndarray, BGR/HSV, ROI, 마스크, 기본 연산)

---

## 0. 오늘의 학습 목표

1. 컨볼루션(합성곱) 연산의 원리(커널, 패딩, stride, 정규화)를 설명할 수 있다.
2. 노이즈 종류(가우시안/소금후추)에 맞는 필터를 선택할 수 있다.
3. 히스토그램을 읽고, 대비 개선(정규화, equalizeHist, CLAHE)을 적용할 수 있다.
4. 전역 이진화, Otsu, 적응형 이진화의 차이를 설명하고 적절히 선택할 수 있다.
5. 모폴로지 연산(침식/팽창/열림/닫힘/gradient/tophat/blackhat)의 의미와 용도를 설명할 수 있다.
6. 실제 표면/부품 이미지에서 "전처리 → 이진화 → 모폴로지 → 후보 추출" 파이프라인을 구성할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–09:30 (0.5h) | 복습 | Day 2 핵심 확인(변환/마스크/HSV) |
| 09:30–11:00 (1.5h) | 기초 이론 | 컨볼루션/노이즈/필터 원리 |
| 11:00–12:30 (1.5h) | 기초 실습 | 블러/샤프닝/노이즈 제거 비교 |
| 12:30–13:20 | 점심 | |
| 13:20–14:20 (1.0h) | 기초 이론 | 히스토그램/대비/이진화 원리 |
| 14:20–15:30 (1.2h) | 기초 실습 | 히스토그램, CLAHE, threshold/Otsu/adaptive |
| 15:30–16:30 (1.0h) | 기초 이론+실습 | 모폴로지 원리와 기본 연산 |
| 16:30–16:40 | 휴식 | |
| 16:40–18:10 (1.5h) | 심화 이론+예제 | 경계 처리, 조명 불균일, tophat/blackhat, 파라미터 튜닝 |
| 18:10–20:00 (1.8h) | 종합 실습 | 결함 후보 추출 파이프라인 구축 |
| 20:00–21:00 (1.0h) | 평가/정리 | 기초·심화·실무 문제 풀이 및 해설 |

---

## 2. 기초 이론

### 2.1 영상 처리 파이프라인의 큰 그림

전통 머신비전에서 결함/객체를 찾는 전형적인 흐름:

```
입력 이미지
  -> 전처리(그레이/노이즈 제거/대비 개선)
  -> 분리(이진화/색 분할/엣지)
  -> 후처리(모폴로지/구멍 메움)
  -> 특징 추출(컨투어/면적/길이/원형도)
  -> 판정(OK/NG)
```

오늘은 2~4단계를 집중적으로 다룬다. (컨투어/특징 추출은 Day 4)

### 2.2 컨볼루션(Convolution) 원리

#### 2.2.1 직관
컨볼루션은 작은 행렬(커널/필터)을 이미지 위에 슬라이딩하면서, **겹치는 영역의 가중합**을 계산해 새 픽셀 값을 만드는 연산이다.

예: 3x3 평균 필터
```
1/9 * [[1,1,1],
       [1,1,1],
       [1,1,1]]
```
중심 픽셀과 주변 8개를 평균내므로 노이즈가 줄고 부드러워진다.

#### 2.2.2 수식(개념)
출력 `G(x,y)`:
```
G(x,y) = Σ Σ K(i,j) * I(x+i, y+j)
```
- `K`: 커널
- `I`: 입력 이미지
- 커널 크기, 값, 정규화 여부에 따라 효과가 달라진다.

#### 2.2.3 용어
| 용어 | 의미 |
|---|---|
| Kernel/Filter | 작은 가중치 행렬(보통 3x3,5x5) |
| Stride | 커널 이동 간격(일반 영상처리에선 1) |
| Padding | 경계 밖을 어떻게 채울지 |
| Normalization | 합이 1이 되게 나누어 밝기 보존 |

#### 2.2.4 경계 처리(Padding/Border)
커널이 가장자리에 걸리면 밖의 픽셀이 필요하다.
OpenCV `borderType` 예:
- `BORDER_DEFAULT`/`BORDER_REFLECT_101`: 가장자리 반사(일반적)
- `BORDER_CONSTANT`: 상수(0 등)로 채움
- `BORDER_REPLICATE`: 가장자리 값 복제

경계 처리 방식에 따라 테두리 결과가 달라질 수 있다.

### 2.3 노이즈 종류

| 노이즈 | 모습 | 원인 예 | 적합한 필터 |
|---|---|---|---|
| Gaussian noise | 전체적으로 자글자글 | 센서 열잡음 | Gaussian blur |
| Salt & Pepper | 하얀/검은 점이 튐 | 전송 오류, 센서 불량 픽셀 | Median blur |
| Speckle | 곱셈성 잡음 | 초음파/레이더 등 | Median/Bilateral |
| Motion blur | 흐릿하게 번짐 | 흔들림/이동 | (복원 문제, 단순 블러로 악화 가능) |

실무에서는 조명 반사, 먼지, 센서 노이즈가 섞여 나타난다.

### 2.4 대표 필터

#### 2.4.1 평균 필터(Mean/Box)
- 커널 주변 평균
- 빠르지만 엣지까지 무뎌짐

```python
cv2.blur(img, (5,5))
```

#### 2.4.2 가우시안 필터(Gaussian)
- 중앙에 더 큰 가중치(가우시안 분포)
- 평균 필터보다 자연스럽고 일반적

```python
cv2.GaussianBlur(img, (5,5), sigmaX=0)
```

#### 2.4.3 미디언 필터(Median)
- 주변 값의 중앙값
- Salt & Pepper 노이즈에 매우 강함
- 엣지 보존이 평균보다 나음

```python
cv2.medianBlur(img, 5)
```

#### 2.4.4 양방향 필터(Bilateral)
- 거리 + 색 차이를 함께 고려
- 엣지는 보존하면서 평탄한 영역 노이즈 제거
- 느리지만 품질 좋음

```python
cv2.bilateralFilter(img, d=9, sigmaColor=75, sigmaSpace=75)
```

#### 2.4.5 샤프닝(Sharpening)
- 엣지를 강조
- 노이즈도 함께 강조될 수 있음

예시 커널:
```
[[ 0,-1, 0],
 [-1, 5,-1],
 [ 0,-1, 0]]
```

### 2.5 히스토그램(Histogram)

히스토그램은 픽셀 밝기값(0~255)의 분포를 세어 놓은 그래프다.

- 가로축: 밝기 값
- 세로축: 픽셀 개수

#### 해석
| 형태 | 의미 |
|---|---|
| 왼쪽 치우침 | 어두운 영상 |
| 오른쪽 치우침 | 밝은 영상 |
| 좁게 몰림 | 대비 낮음(흐릿함) |
| 넓게 퍼짐 | 대비 좋음 |
| 두 봉우리(bimodal) | 배경/전경 분리 쉬울 가능성 |

### 2.6 대비 개선

#### 2.6.1 정규화(Normalize)
값 범위를 0~255로 늘려 펴줌.
```python
cv2.normalize(img, None, 0, 255, cv2.NORM_MINMAX)
```

#### 2.6.2 히스토그램 평활화(Equalization)
밝기 분포를 넓게 펼쳐 대비를 키움.
```python
eq = cv2.equalizeHist(gray)
```
주의: 전역적으로 과해질 수 있고, 노이즈도 강조될 수 있음.

#### 2.6.3 CLAHE
CLAHE(Contrast Limited Adaptive Histogram Equalization)는 영상을 작은 타일로 나눠 지역적으로 평활화하고, 대비 증폭을 제한한다.
```python
clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8,8))
out = clahe.apply(gray)
```
실무에서 조명 불균일/저대비 결함에 매우 자주 사용.

### 2.7 이진화(Thresholding)

이진화는 픽셀을 기준값(T)을 기준으로 0/255로 나누는 것.

#### 2.7.1 전역 이진화
```python
ret, th = cv2.threshold(gray, 127, 255, cv2.THRESH_BINARY)
```
- 조건이 단순하고 조명 균일할 때 좋음
- T를 잘못 잡으면 결과가 망함

#### 2.7.2 Otsu
히스토그램이 두 봉우리일 때 클래스 간 분산이 최대가 되는 T를 자동 계산.
```python
ret, th = cv2.threshold(gray, 0, 255, cv2.THRESH_BINARY+cv2.THRESH_OTSU)
```
- 자동화에 유용
- 조명 불균일/히스토그램이 단봉이면 실패 가능

#### 2.7.3 적응형 이진화(Adaptive)
픽셀마다 주변 영역의 평균/가우시안 가중 평균으로 임계값을 다르게 계산.
```python
th = cv2.adaptiveThreshold(gray,255,cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
                           cv2.THRESH_BINARY,11,2)
```
- 조명 불균일 문서/표면에 강함
- 블록 크기, C 파라미터 튜닝 필요

### 2.8 모폴로지(Morphology)

모폴로지는 보통 이진 이미지의 형태를 다루는 연산이다(그레이에도 적용 가능).

#### 구조 요소(Structuring Element)
커널 같은 작은 모양(사각형/타원/십자).
```python
kernel = cv2.getStructuringElement(cv2.MORPH_RECT, (3,3))
```

#### 기본 연산
| 연산 | 의미 | 효과 |
|---|---|---|
| Erosion(침식) | 전경을 깎음 | 작은 흰 잡음 제거, 객체 축소 |
| Dilation(팽창) | 전경을 키움 | 구멍 메움, 끊김 연결 |
| Opening | 침식 후 팽창 | 작은 잡음 제거(형태 비교적 보존) |
| Closing | 팽창 후 침식 | 작은 구멍/틈 메움 |
| Gradient | dilation - erosion | 외곽선 강조 |
| Top-hat | 원본 - opening | 밝은 작은 요소 강조 |
| Black-hat | closing - 원본 | 어두운 작은 요소 강조 |

---

## 3. 기초 이론을 이해하기 위한 예제 및 실습

### 3.1 필터링

#### 예제 3-1: 평균/가우시안/미디언 비교
```python
import cv2
import numpy as np

img = cv2.imread("sample.jpg")
mean = cv2.blur(img, (5,5))
gauss = cv2.GaussianBlur(img, (5,5), 0)
median = cv2.medianBlur(img, 5)

cv2.imwrite("mean.jpg", mean)
cv2.imwrite("gauss.jpg", gauss)
cv2.imwrite("median.jpg", median)
```
**확인**: median은 점잡음에 강하고, gauss는 자연스러운 블러.

#### 예제 3-2: 소금-후추 노이즈 만들고 제거
```python
import cv2
import numpy as np

img = cv2.imread("sample.jpg", cv2.IMREAD_GRAYSCALE)
noisy = img.copy()
n = noisy.size

# salt
xs = np.random.randint(0, noisy.shape[0], n//100)
ys = np.random.randint(0, noisy.shape[1], n//100)
noisy[xs, ys] = 255
# pepper
xp = np.random.randint(0, noisy.shape[0], n//100)
yp = np.random.randint(0, noisy.shape[1], n//100)
noisy[xp, yp] = 0

mean = cv2.blur(noisy, (5,5))
median = cv2.medianBlur(noisy, 5)

cv2.imwrite("noisy.png", noisy)
cv2.imwrite("denoise_mean.png", mean)
cv2.imwrite("denoise_median.png", median)
```
**관찰**: mean은 점이 번지고, median은 점을 잘 제거.

#### 예제 3-3: 샤프닝
```python
import cv2
import numpy as np

img = cv2.imread("sample.jpg")
kernel = np.array([[0,-1,0],
                   [-1,5,-1],
                   [0,-1,0]], dtype=np.float32)
sharp = cv2.filter2D(img, -1, kernel)
cv2.imwrite("sharp.jpg", sharp)
```

#### 예제 3-4: bilateral filter
```python
import cv2
img = cv2.imread("sample.jpg")
bil = cv2.bilateralFilter(img, 9, 75, 75)
cv2.imwrite("bilateral.jpg", bil)
```
**관찰**: 평탄면은 부드럽고 엣지는 비교적 유지.

---

### 3.2 히스토그램과 대비 개선

#### 예제 3-5: 히스토그램 시각화
```python
import cv2
import matplotlib.pyplot as plt

gray = cv2.imread("sample.jpg", cv2.IMREAD_GRAYSCALE)
hist = cv2.calcHist([gray], [0], None, [256], [0,256])

plt.plot(hist)
plt.title("Histogram")
plt.xlabel("Pixel value")
plt.ylabel("Count")
plt.show()
```

#### 예제 3-6: equalizeHist
```python
import cv2

gray = cv2.imread("dark.jpg", cv2.IMREAD_GRAYSCALE)
eq = cv2.equalizeHist(gray)
cv2.imwrite("eq.png", eq)
```

#### 예제 3-7: CLAHE
```python
import cv2

gray = cv2.imread("dark.jpg", cv2.IMREAD_GRAYSCALE)
clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8,8))
cl = clahe.apply(gray)
cv2.imwrite("clahe.png", cl)
```
**비교 포인트**: equalizeHist는 전역, CLAHE는 국소+과증폭 제한.

---

### 3.3 이진화

#### 예제 3-8: 전역 threshold
```python
import cv2
gray = cv2.imread("sample.jpg", cv2.IMREAD_GRAYSCALE)
ret, th = cv2.threshold(gray, 127, 255, cv2.THRESH_BINARY)
print(ret)
cv2.imwrite("th_127.png", th)
```

#### 예제 3-9: Otsu
```python
import cv2
gray = cv2.imread("sample.jpg", cv2.IMREAD_GRAYSCALE)
blur = cv2.GaussianBlur(gray, (5,5), 0)
ret, th = cv2.threshold(blur, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)
print("otsu T:", ret)
cv2.imwrite("otsu.png", th)
```
**핵심**: Otsu 전에는 약간의 블러가 도움이 되는 경우가 많다.

#### 예제 3-10: Adaptive threshold
```python
import cv2
gray = cv2.imread("doc.jpg", cv2.IMREAD_GRAYSCALE)
gray = cv2.GaussianBlur(gray, (5,5), 0)

th_mean = cv2.adaptiveThreshold(gray,255,cv2.ADAPTIVE_THRESH_MEAN_C,
                                cv2.THRESH_BINARY,11,2)
th_gaus = cv2.adaptiveThreshold(gray,255,cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
                                cv2.THRESH_BINARY,11,2)
cv2.imwrite("th_mean.png", th_mean)
cv2.imwrite("th_gaus.png", th_gaus)
```

---

### 3.4 모폴로지

#### 예제 3-11: 침식/팽창
```python
import cv2
import numpy as np

img = cv2.imread("binary.png", cv2.IMREAD_GRAYSCALE)
_, binimg = cv2.threshold(img, 127, 255, cv2.THRESH_BINARY)
kernel = np.ones((3,3), np.uint8)

er = cv2.erode(binimg, kernel, iterations=1)
di = cv2.dilate(binimg, kernel, iterations=1)
cv2.imwrite("erode.png", er)
cv2.imwrite("dilate.png", di)
```

#### 예제 3-12: opening/closing
```python
import cv2
import numpy as np

binimg = cv2.imread("binary.png", cv2.IMREAD_GRAYSCALE)
kernel = np.ones((5,5), np.uint8)

opening = cv2.morphologyEx(binimg, cv2.MORPH_OPEN, kernel)
closing = cv2.morphologyEx(binimg, cv2.MORPH_CLOSE, kernel)
cv2.imwrite("opening.png", opening)
cv2.imwrite("closing.png", closing)
```

#### 예제 3-13: gradient/tophat/blackhat
```python
import cv2
import numpy as np

gray = cv2.imread("metal.png", cv2.IMREAD_GRAYSCALE)
kernel = cv2.getStructuringElement(cv2.MORPH_RECT, (9,9))

grad = cv2.morphologyEx(gray, cv2.MORPH_GRADIENT, kernel)
tophat = cv2.morphologyEx(gray, cv2.MORPH_TOPHAT, kernel)
blackhat = cv2.morphologyEx(gray, cv2.MORPH_BLACKHAT, kernel)
```
**해설**: tophat은 밝은 미세 결함, blackhat은 어두운 미세 결함 강조에 유용.

---

## 4. 심화 이론 및 예제

### 4.1 왜 "블러 후 이진화"가 흔한가

이진화는 픽셀 값을 기준으로 자르기 때문에 노이즈에 민감하다.  
블러는 작은 노이즈를 줄여 히스토그램을 더 매끈하게 만들어 Otsu/threshold의 안정성을 높인다.

단, 과도한 블러는 결함 경계도 지운다. 그래서 **필터 크기와 목적**을 맞춰야 한다.

### 4.2 조명 불균일 문제

실무에서 가장 흔한 실패 원인 중 하나.
- 이미지 왼쪽은 밝고 오른쪽은 어두움
- 배경은 원래 균일해야 하지만 조명 때문에 그라데이션 발생

이때 전역 threshold/Otsu가 실패할 수 있다. 해결 전략:
1. 조명 자체 개선(가장 근본)
2. 배경 추정 후 보정(rolling ball/큰 블러로 배경 추정)
3. Adaptive threshold
4. CLAHE + 국소 처리

#### 예제 4-1: 조명 불균일 시 Otsu vs Adaptive
```python
import cv2
import numpy as np

gray = cv2.imread("uneven.jpg", cv2.IMREAD_GRAYSCALE)
blur = cv2.GaussianBlur(gray, (5,5), 0)

ret, otsu = cv2.threshold(blur, 0, 255, cv2.THRESH_BINARY+cv2.THRESH_OTSU)
adap = cv2.adaptiveThreshold(blur,255,cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
                             cv2.THRESH_BINARY,35,5)

cv2.imwrite("uneven_otsu.png", otsu)
cv2.imwrite("uneven_adap.png", adap)
```

#### 예제 4-2: 큰 블러로 배경 추정 후 정규화
```python
import cv2
import numpy as np

gray = cv2.imread("uneven.jpg", cv2.IMREAD_GRAYSCALE).astype(np.float32)
bg = cv2.GaussianBlur(gray, (0,0), sigmaX=31, sigmaY=31)
norm = cv2.divide(gray, bg, scale=255)  # 조명 성분 완화
norm = np.clip(norm, 0, 255).astype(np.uint8)

ret, th = cv2.threshold(norm, 0, 255, cv2.THRESH_BINARY+cv2.THRESH_OTSU)
cv2.imwrite("illum_norm.png", norm)
cv2.imwrite("illum_norm_th.png", th)
```
**해설**: 큰 sigma 블러는 저주파(조명) 근사로 볼 수 있다.

### 4.3 모폴로지 커널 선택

| 커널 모양 | 특징 | 사용 예 |
|---|---|---|
| RECT | 사각형 방향성 강함 | 일반적 |
| ELLIPSE | 둥근 객체에 자연스러움 | 원형 부품 |
| CROSS | 십자 형태 | 얇은 선 구조 보존 시 |

커널 크기도 중요:
- 너무 작으면 노이즈 남음
- 너무 크면 결함/문자/얇은 구조가 사라짐

#### 예제 4-3: 커널 크기 영향
```python
import cv2
import numpy as np

binimg = cv2.imread("binary.png", 0)
for k in [3,5,7,11]:
    kernel = np.ones((k,k), np.uint8)
    opened = cv2.morphologyEx(binimg, cv2.MORPH_OPEN, kernel)
    cv2.imwrite(f"open_{k}.png", opened)
```

### 4.4 Tophat/Blackhat의 실무 감각

금속 표면처럼 배경이 대체로 균일하지만 미세한 흠집이 있는 경우:
- 밝은 흠집: Top-hat
- 어두운 흠집: Black-hat

#### 예제 4-4: 어두운 흠집 강조
```python
import cv2

gray = cv2.imread("surface.jpg", cv2.IMREAD_GRAYSCALE)
kernel = cv2.getStructuringElement(cv2.MORPH_RECT, (15,15))
blackhat = cv2.morphologyEx(gray, cv2.MORPH_BLACKHAT, kernel)

# 대비 강화
bh_norm = cv2.normalize(blackhat, None, 0, 255, cv2.NORM_MINMAX)
_, th = cv2.threshold(bh_norm, 0, 255, cv2.THRESH_BINARY+cv2.THRESH_OTSU)
cv2.imwrite("blackhat.png", blackhat)
cv2.imwrite("blackhat_th.png", th)
```

### 4.5 연결요소(Connected Components)로 후보 개수 세기

모폴로지까지 끝난 이진 이미지에서 흰 덩어리 수를 세는 실무 기본기.

#### 예제 4-5: connectedComponentsWithStats
```python
import cv2
import numpy as np

binimg = cv2.imread("binary_clean.png", 0)
_, binimg = cv2.threshold(binimg, 127, 255, cv2.THRESH_BINARY)

num, labels, stats, centroids = cv2.connectedComponentsWithStats(binimg)
print("num labels (including bg):", num)

out = cv2.cvtColor(binimg, cv2.COLOR_GRAY2BGR)
for i in range(1, num):  # 0은 배경
    x,y,w,h,area = stats[i]
    cx,cy = centroids[i]
    if area < 30:
        continue
    cv2.rectangle(out, (x,y), (x+w, y+h), (0,255,0), 2)
    cv2.circle(out, (int(cx), int(cy)), 3, (0,0,255), -1)

cv2.imwrite("components.png", out)
```
**해설**: `stats`에는 bbox/area, `centroids`에는 중심 좌표가 나온다. Day 4의 contour 분석과 연결됨.

### 4.6 파이프라인 함수화

#### 예제 4-6: 재사용 가능한 검사 함수
```python
import cv2
import numpy as np

def detect_candidates(img_bgr, min_area=50):
    gray = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2GRAY)
    blur = cv2.GaussianBlur(gray, (5,5), 0)
    _, th = cv2.threshold(blur, 0, 255, cv2.THRESH_BINARY_INV+cv2.THRESH_OTSU)

    kernel = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (5,5))
    th = cv2.morphologyEx(th, cv2.MORPH_OPEN, kernel, iterations=1)
    th = cv2.morphologyEx(th, cv2.MORPH_CLOSE, kernel, iterations=1)

    num, labels, stats, centroids = cv2.connectedComponentsWithStats(th)
    boxes = []
    for i in range(1, num):
        x,y,w,h,area = stats[i]
        if area >= min_area:
            boxes.append((x,y,w,h,area))
    return th, boxes

img = cv2.imread("parts.jpg")
mask, boxes = detect_candidates(img)
print("candidates:", len(boxes))
```
**포인트**: 임계값/커널/최소면적을 파라미터화하면 튜닝이 쉬워진다.

---

## 5. 이해 확인을 위한 기초 문제

**Q1.** 컨볼루션에서 커널(kernel)의 역할은?  
- 정답: 주변 픽셀에 가중치를 곱해 합산함으로써 블러/샤프닝/엣지 강조 등 원하는 영상 변환을 수행한다.

**Q2.** 소금-후추 노이즈에 평균 필터보다 미디언 필터가 더 적합한 이유는?  
- 정답: 미디언은 극단값(0 또는 255 점잡음)에 덜 민감하고 중앙값을 선택하므로 점 노이즈를 효과적으로 제거한다.

**Q3.** `cv2.GaussianBlur(img,(5,5),0)`에서 `(5,5)`의 의미는?  
- 정답: 커널 크기(가로 5, 세로 5).

**Q4.** 히스토그램이 좁은 구간에 몰려 있으면 영상 특성은?  
- 정답: 대비가 낮고 흐릿해 보이는 경우가 많다.

**Q5.** Otsu 이진화가 잘 동작하는 대표적인 히스토그램 형태는?  
- 정답: 배경과 전경이 분리된 두 봉우리(bimodal) 형태.

**Q6.** Adaptive threshold가 Global threshold보다 유리한 상황은?  
- 정답: 조명 불균일로 이미지 위치마다 밝기 배경이 다른 경우.

**Q7.** 침식(Erosion)의 효과를 한 줄로 설명하시오.  
- 정답: 전경 객체를 깎아 작게 만들고 작은 흰 잡음을 제거하는 경향이 있다.

**Q8.** Opening은 어떤 연산의 조합인가?  
- 정답: 침식 후 팽창(Erosion -> Dilation).

**Q9.** Closing은 어떤 문제를 해결하는 데 유용한가?  
- 정답: 전경 내부의 작은 구멍이나 끊긴 틈을 메우는 데 유용하다.

**Q10.** CLAHE에서 `clipLimit`의 역할은?  
- 정답: 지역 히스토그램 대비 증폭이 과도해지지 않도록 제한한다.

---

## 6. 심화 이해를 확인하기 위한 문제

**Q1.** Otsu를 적용하기 전에 Gaussian blur를 자주 넣는 이유는?  
- 정답: 작은 노이즈를 줄여 히스토그램을 안정화하고, 잘못된 임계값 선택 가능성을 낮추기 위해서다.

**Q2.** 조명 불균일 영상에서 Otsu가 실패하는 이유를 설명하시오.  
- 정답: 하나의 전역 임계값으로는 밝은 영역과 어두운 영역의 배경/전경을 동시에 분리하기 어렵기 때문이다. 픽셀 위치에 따라 적절한 임계값이 달라진다.

**Q3.** Opening과 Closing을 반대로 적용하면 어떤 문제가 생길 수 있는가?  
- 정답: 목적과 반대로 잡음이 남거나 객체가 과도하게 분리/결합될 수 있다. 예: 구멍을 메워야 하는데 opening을 하면 구멍/갈라짐이 더 커질 수 있다.

**Q4.** Top-hat이 밝은 미세 결함 검출에 유용한 이유를 설명하시오.  
- 정답: 원본에서 opening 결과(배경의 큰 구조)를 빼면, 작고 밝은 돌출 성분(미세 결함)이 강조되기 때문이다.

**Q5.** 커널 크기를 무작정 키우면 생길 수 있는 부작용 2가지는?  
- 정답: (1) 작은 결함/문자/세부 구조가 사라짐 (2) 서로 다른 객체가 붙어버리거나 위치/면적 오차가 커짐.

**Q6.** Adaptive threshold의 blockSize가 너무 작거나 너무 클 때 각각의 문제는?  
- 정답: 너무 작으면 노이즈에 민감해 지저분해지고, 너무 크면 전역 threshold와 비슷해져 조명 불균일 보정 효과가 줄어든다.

**Q7.** `THRESH_BINARY`와 `THRESH_BINARY_INV`의 차이는?  
- 정답: BINARY는 조건 만족(보통 밝은 영역)을 255로, INV는 반대로 어두운 영역을 255로 만든다. 배경/전경 밝기 관계에 따라 선택한다.

**Q8.** 모폴로지 전에 이진화 품질이 나쁘면 어떤 일이 생기는가?  
- 정답: 노이즈가 덩어리로 굳거나 실제 객체가 끊긴 상태에서 모폴로지가 적용되어 오류가 증폭된다. 전처리/이진화가 선행되어야 한다.

**Q9.** `connectedComponentsWithStats`가 contour보다 편한 점 하나, contour가 더 유용한 점 하나를 쓰시오.  
- 정답: connectedComponents는 라벨/면적/bbox/centroid를 한 번에 얻기 쉽다. contour는 외곽선 점, 둘레, 계층구조, 근사/형상 분석에 더 유용하다.

**Q10.** 샤프닝을 결함 검출 전처리에 무조건 쓰면 안 되는 이유는?  
- 정답: 엣지뿐 아니라 노이즈와 조명 질감도 강조되어 오검(false positive)이 증가할 수 있다.

---

## 7. 실무에서 많이 사용되는 문제들과 정답

### 7.1 필터/노이즈

**P1. 문제:** 점 노이즈(Salt & Pepper)가 많은데 blur를 써도 얼룩이 남는다.  
- **원인:** 평균/가우시안은 점잡음을 주변으로 번지게 함.
- **해결:** `cv2.medianBlur(img, 3 또는 5)` 사용.

**P2. 문제:** 노이즈 제거 후 제품 경계가 너무 뭉개진다.  
- **원인:** 커널이 너무 큼.
- **해결:** 커널 크기 축소(5x5 -> 3x3), bilateral filter 검토, ROI에만 강한 필터 적용.

**P3. 문제:** 샤프닝 후 검사 결과가 더 나빠졌다.  
- **원인:** 노이즈/질감이 함께 강조됨.
- **해결:** 샤프닝 전 노이즈 제거, 강도 낮춤, 결함 유형이 엣지 기반일 때만 제한적으로 사용.

### 7.2 이진화

**P4. 문제:** Otsu를 썼는데 배경과 객체가 거의 안 나뉜다.  
- **원인:** 히스토그램이 bimodal이 아님, 조명 불균일, 대비 부족.
- **해결:** CLAHE/조명 보정 후 Otsu, 또는 adaptive threshold, 또는 색상 기반 분리(HSV).

**P5. 문제:** 이진화 결과가 프레임마다 깜빡인다.  
- **원인:** 조명 흔들림, 자동노출(AE), 임계값 경계 근처 픽셀 변동.
- **해결:** 카메라 노출 고정, 조명 안정화, 모폴로지/temporal smoothing, ROI 평균 기반 기준값 사용.

**P6. 문제:** 문서/명판이 한쪽은 잘리고 한쪽은 안 보인다.  
- **원인:** 전역 threshold 사용.
- **해결:** `adaptiveThreshold` 또는 조명 정규화 + Otsu.

**P7. 문제:** 검은 배경에 밝은 객체인데 이진화가 반대로 된다.  
- **원인:** `THRESH_BINARY`/`INV` 선택 반대.
- **해결:** `THRESH_BINARY_INV` 사용 또는 결과 반전 `cv2.bitwise_not()`.

### 7.3 모폴로지/후처리

**P8. 문제:** 작은 점 노이즈가 남는다.  
- **원인:** 이진화 후 잡음 잔존.
- **해결:** Opening 적용, contour/component 면적 필터(`area < min_area` 제거).

**P9. 문제:** 결함이 하나인데 여러 조각으로 분리된다.  
- **원인:** 임계값 높음, 침식 과다.
- **해결:** threshold 완화, Closing 적용, dilation 소량 적용.

**P10. 문제:** 서로 다른 객체가 붙어버린다.  
- **원인:** dilation/closing 과다, 블러 과다.
- **해결:** 커널 크기 줄이기, iterations 줄이기, 이진화 기준 재조정, watershed(추후) 검토.

### 7.4 현장 체크리스트
- [ ] 입력이 컬러/그레이인지 확인했는가
- [ ] 히스토그램을 보고 대비/조명 문제를 판단했는가
- [ ] Otsu 전 블러를 적용했는가
- [ ] 조명 불균일이면 adaptive/배경보정을 고려했는가
- [ ] 모폴로지 커널 크기/모양/횟수를 근거 있게 선택했는가
- [ ] 면적 필터로 작은 노이즈를 제거했는가
- [ ] 파라미터를 하드코딩하지 말고 변수/설정으로 관리하는가

---

## 8. 실습 과제 (당일 제출용)

### 과제 A (기초)
1. 샘플 이미지에 평균/가우시안/미디언 필터를 적용해 비교 이미지 저장
2. 히스토그램을 그리고 설명 3줄 작성
3. Otsu와 adaptive threshold 결과 비교

### 과제 B (응용)
오염/노이즈가 있는 부품 이미지(또는 샘플)에서:
- 그레이 변환
- 블러
- 이진화
- 모폴로지 정리
- 후보 개수 출력

### 과제 C (종합)
"결함 후보 추출 파이프라인" 함수 작성:
- 입력: BGR 이미지
- 출력: 이진 마스크, 후보 bbox 리스트, 디버그 시각화 이미지
- 파라미터: blur_ksize, thresh_mode, morph_ksize, min_area

---

## 9. 다음 시간 예고

**Day 4 — 기하학적 분석·형상 검출**
- 컨투어 찾기/그리기/계층 구조
- 면적, 둘레, 중심, bounding box, minAreaRect
- 허프 변환(직선/원)
- 부품 개수/위치/방향 검출 미니 프로젝트
