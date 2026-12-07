# Day 3 — 이미지 처리 기초: 컨볼루션 · 필터링 · 히스토그램 · 이진화 · 모폴로지

> **1주차 3일차** | 총 학습시간 **11시간** (이론 5h / 실습 5h / 복습평가 1h)
> **핵심 목표**: "노이즈 제거 → 대비 개선 → 이진화 → 모폴로지 → 결함 후보 추출"이라는 산업 비전의 **기본 파이프라인**을 완성한다.
> **전제**: Day 1–2 (ndarray, I/O, 색공간, 기하 변환, 마스크)

---

## 0. 오늘의 학습 목표

1. 컨볼루션(합성곱)의 원리를 커널·패딩·스트라이드 관점에서 설명할 수 있다.
2. 평균/가우시안/중앙값/양방향 필터의 차이와 적합한 사용 상황을 구분할 수 있다.
3. 샤프닝(언샤프 마스킹)과 커스텀 커널을 적용할 수 있다.
4. 히스토그램을 계산·시각화하고, 평활화/CLAHE로 대비를 개선할 수 있다.
5. 전역·Otsu·적응형 이진화를 구분해 상황에 맞게 적용할 수 있다.
6. 모폴로지(erode/dilate/open/close/gradient/tophat/blackhat)의 효과를 이해하고 결함/노이즈 제거에 활용할 수 있다.
7. 위 기법을 조합한 **결함 후보 검출 파이프라인**을 코드로 구현할 수 있다.
8. 각 처리 단계가 **속도와 정확도**에 미치는 영향을 정량적으로 비교할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–09:30 (0.5h) | 워밍업 | Day 2 복습 + 오늘 파이프라인 미리보기 |
| 09:30–11:00 (1.5h) | 이론 | 컨볼루션 원리(커널·패딩·스트라이드) |
| 11:00–12:30 (1.5h) | 실습 | 필터링(블러 4종/샤프닝/커스텀 커널) |
| 12:30–13:20 | 점심 | |
| 13:20–14:30 (1.2h) | 이론 | 히스토그램·대비 개선 이론 |
| 14:30–15:30 (1.0h) | 실습 | 히스토그램 분석/평활화/CLAHE |
| 15:30–16:40 (1.2h) | 이론 | 이진화(Global/Otsu/Adaptive/Triangle) |
| 16:40–16:50 | 휴식 | |
| 16:50–18:00 (1.2h) | 실습 | 이진화 4종 비교 + 조명 불균일 대응 |
| 18:00–19:20 (1.3h) | 이론+실습 | 모폴로지 7종 + 구조요소(SE) 크기 실험 |
| 19:20–20:30 (1.2h) | 실습 | 종합 결함 후보 검출 파이프라인 |
| 20:30–21:00 (0.5h) | 평가 | 당일 복습 퀴즈(10문항) + 정리 |

---

## 2. 워밍업 — Day 2 복습 브리지 (0.5h)

```python
import cv2, numpy as np
img = cv2.imread("sample.jpg", cv2.IMREAD_GRAYSCALE)
print(img.shape, img.dtype)         # (H,W) uint8

# Day2에서 배운 것: absdiff, inRange, bitwise_and
# 오늘은 "노이즈/대비/이진화"로 이미지 품질 자체를 다룬다.
```

- Day 2 = 기하·색·마스크(공간/색 변환)
- Day 3 = **픽셀 값 자체 변환**(스무딩/대비/이진화) → 검출의 전처리

**오늘 만들 파이프라인(미리보기)**
```
[원본] → [그레이] → [블러(노이즈↓)] → [이진화(전경/배경 분리)] → [모폴로지(정리)] → [후보 영역]
```

---

## 3. 컨볼루션 원리 (1.5h 이론)

### 3.1 컨볼루션이란
작은 행렬(**커널/필터/마스크**)을 이미지 위로 슬라이딩하며 **가중합**하는 연산. 출력 픽셀 = 커널과 주변 픽셀의 곱의 합.

**예: 3×3 평균 커널 (박스 블러)**
```
커널 K = 1/9 * [[1,1,1],
                [1,1,1],
                [1,1,1]]
```
원본 일부:
```
[10 10 10]
[20 20 20]
[30 30 30]
```
중앙 픽셀 출력 = (10+10+10+20+20+20+30+30+30)/9 = 180/9 = **20** (주변 평균)

### 3.2 Correlation vs Convolution
- **Correlation(상관)**: 커널을 그대로 곱함 → **OpenCV `filter2D` 기본 동작**
- **Convolution(합성곱)**: 커널을 **180° 회전** 후 곱함
- 대칭 커널(블러 등)은 둘의 결과가 같음. 비대칭 커널에서 차이가 난다. 실무 대부분은 OpenCV의 correlation을 쓴다.

### 3.3 패딩(Padding)
경계 픽셀은 주변이 없으므로 채워 넣는다.
| 종류 | 설명 | OpenCV |
|---|---|---|
| Zero | 0으로 채움(테두리 어두워짐) | `BORDER_CONSTANT` |
| Replicate | 가장자리 값 복제 | `BORDER_REPLICATE` |
| Reflect | 경계 반사 | `BORDER_REFLECT` |
| Wrap | 반대편 값 | `BORDER_WRAP` |
> 검사용 이미지에서는 **REPLICATE/REFLECT**가 테두리 왜곡을 줄인다.

### 3.4 스트라이드(Stride) & 커널 크기와 블러 강도
- 커널이 클수록 더 강하게 흐려짐, 경계 유지 약화
- 커널 크기는 **홀수(3,5,7...)** 를 사용(중심 정렬)
- 큰 커널 = 계산량 증가 (3×3 → 5×5 → 7×7 순으로 느려짐)

### 3.5 커스텀 커널 만들기 (`filter2D`)
```python
kernel = np.array([[0, -1, 0],
                   [-1, 5, -1],
                   [0, -1, 0]])        # 샤프닝 커널(중심 5, 주변 -1)
sharp = cv2.filter2D(img, -1, kernel)  # ddepth=-1 → 입력과 동일 dtype
```
> 커널 합(sum)이 1이면 밝기 유지(블러/샤프닝), 0이면 엣지 검출(밝기 정보 제거), 음수 포함 시 경계 강조.

### ▶ 개념 확인
1. 3×3 평균 커널의 각 원소 값은? (1/9)
2. Correlation과 Convolution의 차이는? (커널 180° 회전 여부)
3. 커널 합이 0이면 어떤 효과? (엣지/윤곽 강조)

---

## 4. 필터링 실습 (1.5h)

### 4.1 평균 블러 (Mean / Box)
```python
import cv2, numpy as np
img = cv2.imread("noisy.jpg", cv2.IMREAD_GRAYSCALE)

mean3 = cv2.blur(img, (3,3))    # 3x3 평균
mean7 = cv2.blur(img, (7,7))    # 더 강함
```
- 장점: 빠르고 단순 / 단점: **경계도 흐려짐**, 임펄스 노이즈(점)에 약함

### 4.2 가우시안 블러 (Gaussian)
```python
g3 = cv2.GaussianBlur(img, (3,3), sigmaX=0)   # sigma=0 → 커널 크기로 자동
g9 = cv2.GaussianBlur(img, (9,9), sigmaX=2)
```
- 중심에 가중치를 크게 주는 정규분포 커널. **자연스러운 스무딩**, 가우시안 노이즈에 효과적
- 딥러닝 전처리, 엣지 검출(Canny) 전 단계로 자주 사용

### 4.3 중앙값 블러 (Median)
```python
med = cv2.medianBlur(img, 5)    # 5x5 중앙값 (ksize는 정수, 홀수)
```
- 주변의 **중앙값**을 취함 → **소금·후추(salt & pepper) 노이즈 제거의 최강**
- 경계 보존이 평균/가우시안보다 우수

### 4.4 양방향 필터 (Bilateral)
```python
bi = cv2.bilateralFilter(img, d=9, sigmaColor=75, sigmaSpace=75)
```
- **공간 거리 + 색 유사도**를 모두 고려 → **경계는 살리고 평탄부만 스무딩**
- 단점: 느림. 얼굴/제품 표면 노이즈 제거에 적합

### 4.5 샤프닝 (Unsharp Masking)
```python
blurred = cv2.GaussianBlur(img, (0,0), sigmaX=3)
sharp = cv2.addWeighted(img, 1.5, blurred, -0.5, 0)   # 원본 + (원본-블러)
```
- "원본 - 블러 = 엣지 성분"을 원본에 더해 경계를 강조

### 4.6 노이즈별 최적 필터 (요약)
| 노이즈 유형 | 특징 | 최적 필터 |
|---|---|---|
| 가우시안 | 전체적으로 자글자글 | GaussianBlur |
| Salt & Pepper | 흰/검은 점 | **medianBlur** |
| 혼합 | 점 + 자글 | Median → Gaussian |
| 경계 보존 필요 | 형태 유지 | **bilateralFilter** |

### ▶ 실습 4 (30분, 제출)
1. 같은 노이즈 이미지에 mean/Gaussian/median/bilateral 적용해 2×2 subplot 비교
2. salt&pepper 노이즈를 인위적으로 추가(`np.random`) 후 median으로 제거
3. 가우시안 노이즈 추가 후 Gaussian으로 완화, PSNR 또는 육안 비교
4. 샤프닝 전/후를 나란히 표시하고 차이 서술
5. 커널 크기 3,5,7,9에 따른 블러 강도(경계 뭉개짐) 변화 관찰

---

## 5. 히스토그램 · 대비 개선 (1.2h 이론)

### 5.1 히스토그램이란
각 밝기값(0~255)이 **몇 개의 픽셀**을 가지는지 센 분포. 이미지의 노출/대비 상태를 진단한다.
```python
hist = cv2.calcHist([img], [0], None, [256], [0,256])
```
- **한쪽으로 치우침** → 노출 과다/부족
- **좁게 몰림** → 대비 낮음(흐릿)
- **양쪽으로 넓게** → 대비 좋음

### 5.2 정규화(Normalization)
밝기 범위를 `[0,255]`로 늘려 대비 개선.
```python
norm = cv2.normalize(img, None, 0, 255, cv2.NORM_MINMAX)
```
- 히스토그램의 최소/최대를 0/255로 선형 확장. 밝은 영역 포화 가능성 주의.

### 5.3 히스토그램 평활화(Equalization)
누적분포(CDF)를 이용해 밝기를 **고르게 재분배** → 전체 대비 향상.
```python
eq = cv2.equalizeHist(img)     # 그레이스케일 전용
```
- 장점: 전역 대비 향상
- 단점: **국소 영역 과강조**, 노이즈 증폭, 원래 의도한 명암 무시

### 5.4 CLAHE (제한 대비 적응 평활화)
이미지를 작은 타일로 나눠 **국소적으로** 평활화 + 과강조 제한(clip).
```python
clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8,8))
clahe_img = clahe.apply(img)
```
- 산업 검사에서 **조명 불균일/국소 대비 부족** 해결에 매우 유용. equalizeHist보다 실무 선호도 높음.

### 5.5 컬러 이미지 대비 개선
- Grayscale로 변환 후 처리하거나,
- **LAB 색공간의 L 채널**만 CLAHE 적용 후 다시 BGR로 합성(색 유지)
```python
lab = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2LAB)
l, a, b = cv2.split(lab)
l2 = clahe.apply(l)
out = cv2.cvtColor(cv2.merge([l2, a, b]), cv2.COLOR_LAB2BGR)
```

### ▶ 개념 확인
1. 히스토그램이 좁게 몰리면? (대비 낮음)
2. equalizeHist의 부작용은? (국소 과강조/노이즈 증폭)
3. CLAHE가 equalizeHist보다 산업에 유리한 이유는? (국소 적응 + 과강조 제한)

---

## 6. 이진화 실습 (1.2h) — 이론 포함

### 6.1 전역 임계값 (Global Threshold)
```python
_, th = cv2.threshold(img, 127, 255, cv2.THRESH_BINARY)
_, th_inv = cv2.threshold(img, 127, 255, cv2.THRESH_BINARY_INV)  # 반전
```
- `dst = (src > T) ? 255 : 0`
- 임계값 T를 **직접 지정**. 조명 균일한 경우 적합.

### 6.2 Otsu 자동 임계값
```python
_, otsu = cv2.threshold(img, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)
```
- 히스토그램이 **두 봉우리(bimodal)** 일 때 두 클래스 간 분산을 최대화하는 T를 자동 선택
- 조명 균일 + 전경/배경 명암 차 뚜렷 → **매우 잘 동작**
- 조명 불균일하면 Otsu는 실패하기 쉽다

### 6.3 적응형 이진화 (Adaptive)
픽셀 주변 **국소 영역**마다 임계값을 다르게 계산 → **조명 불균일**에 강함.
```python
adapt_mean = cv2.adaptiveThreshold(
    img, 255, cv2.ADAPTIVE_THRESH_MEAN_C, cv2.THRESH_BINARY, 11, 2)
adapt_gauss = cv2.adaptiveThreshold(
    img, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C, cv2.THRESH_BINARY, 11, 2)
```
- `blockSize`(홀수): 국소 창 크기 / `C`: 평균에서 뺄 상수(작을수록 민감)
- 문서 스캔, 표면 결함, 조명 그라데이션 있는 부품 검사에 필수

### 6.4 Triangle / 기타
- `THRESH_TRIANGLE`: 한쪽으로 치우친 히스토그램(예: 밝은 배경 위 작은 객체)에 유용

### 6.5 이진화 선택 가이드
| 상황 | 권장 |
|---|---|
| 조명 균일 + 명암 뚜렷 | **Otsu** |
| 조명 불균일/그라데이션 | **Adaptive Gaussian** |
| 임계값을 실측으로 알고 있음 | Global |
| 히스토그램 편중(작은 객체) | Triangle |
| 색 기반 분리 | `inRange`(HSV) (Day 2) |

### 6.6 전처리 순서 팁
```
그레이 → (블러) → (CLAHE 대비) → 이진화
```
> 이진화 전에 **노이즈 제거 + 대비 개선**을 하면 임계값 품질이 크게 좋아진다.

### ▶ 실습 6 (25분)
1. 조명 균일 샘플에 Global(여러 T값)·Otsu·Adaptive를 비교
2. 조명 불균일(그라데이션) 이미지를 인위 생성해 Otsu vs Adaptive 결과 비교
3. Otsu의 자동 임계값을 출력해 확인
4. Triangle로 작은 객체 분리 실험
5. `addWeighted`/CLAHE 전처리 유무에 따른 이진화 품질 비교

---

## 7. 모폴로지 (1.3h 이론+실습)

### 7.1 개념
구조요소(Structuring Element, SE)를 이미지에 적용해 **형태(shape)** 를 다듬는 연산. 이진화 후 **구멍/돌기/노이즈** 정리에 필수.

```python
se = cv2.getStructuringElement(cv2.MORPH_RECT, (3,3))
# MORPH_ELLIPSE(원형), MORPH_CROSS(십자)
```

### 7.2 기본 연산
```python
erode  = cv2.erode(img, se, iterations=1)   # 침식: 밝은 영역 축소, 작은 흰 점 제거
dilate = cv2.dilate(img, se, iterations=1)  # 팽창: 밝은 영역 확대, 구멍 메움
```
| 연산 | 효과 | 용도 |
|---|---|---|
| 침식(Erode) | 전경 축소, 작은 돌기/노이즈 제거 | 점 노이즈 제거 |
| 팽창(Dilate) | 전경 확대, 구멍/틈 메움 | 끊긴 영역 연결 |

### 7.3 복합 연산
```python
opening = cv2.morphologyEx(img, cv2.MORPH_OPEN, se)    # 침식→팽창 : 작은 점 제거
closing = cv2.morphologyEx(img, cv2.MORPH_CLOSE, se)   # 팽창→침식 : 작은 구멍 메움
gradient = cv2.morphologyEx(img, cv2.MORPH_GRADIENT, se) # 팽창-침식 : 윤곽(엣지)
tophat   = cv2.morphologyEx(img, cv2.MORPH_TOPHAT, se)   # 원본-열림 : 밝은 작은 돌기
blackhat = cv2.morphologyEx(img, cv2.MORPH_BLACKHAT, se)# 닫힘-원본 : 어두운 작은 홈
```

| 연산 | 정의 | 산업 응용 |
|---|---|---|
| **Opening** | erode→dilate | 배경 점 노이즈/작은 반점 제거 |
| **Closing** | dilate→erode | 결함 구멍/틈 메우기, 끊긴 선 연결 |
| **Gradient** | dilate−erode | 객체 테두리(윤곽) 추출 |
| **Tophat** | src−open | **밝은 미세 결함**(스크래치/먼지) 강조 |
| **Blackhat** | close−src | **어두운 미세 결함**(크랙/홈) 강조 |

> **결함 검출 실무 팁**: Tophat/Blackhat은 배경 밝기 변화에 강인하게 **미세 결함만 부각**시켜 준다. 균일 표면의 스크래치/오염 검출에 자주 사용.

### 7.4 SE 크기/형태 실험
- SE가 클수록 효과 강함 → 과도하면 형상 손실
- 원형(ELIPSE)은 모서리를 둥글게, 사각(RECT)은 직각 유지
- `iterations`로 반복 횟수 조절(=SE를 키우는 것과 유사)

### ▶ 실습 7 (25분)
1. 이진화 이미지에 erode/dilate를 각각 적용해 차이 시각화
2. opening으로 점 노이즈 제거, closing으로 구멍 메우기 실험
3. gradient로 객체 윤곽 추출
4. 밝은 표면에 인위적 스크래치(밝은 선)를 그린 뒤 tophat으로 강조
5. SE 크기 (3,3)/(7,7) 및 iterations 1/2에 따른 결과 비교

---

## 8. 종합 실습 — 결함 후보 검출 파이프라인 (1.2h)

**시나리오**: 균일 금속 표면에 존재하는 **밝은/어두운 미세 결함 + 점 노이즈**를 검출해 후보 영역을 표시.

**파이프라인**
```
그레이 → CLAHE → GaussianBlur → (Tophat/Blackhat) → 이진화(Otsu/Adaptive)
→ Opening(노이즈제거) → Closing(구멍메움) → 컨투어 → 면적 필터 → 후보 표시
```

**참고 구현**
```python
import cv2, numpy as np

def detect_defects(path, min_area=20):
    gray = cv2.imread(path, cv2.IMREAD_GRAYSCALE)
    assert gray is not None

    # 1) 대비 개선
    clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8,8))
    g = clahe.apply(gray)

    # 2) 노이즈 제거
    g = cv2.GaussianBlur(g, (5,5), 0)

    # 3) 미세 결함 부각 (밝은 결함 예시)
    se = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (9,9))
    top = cv2.morphologyEx(g, cv2.MORPH_TOPHAT, se)

    # 4) 이진화
    _, th = cv2.threshold(top, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)

    # 5) 모폴로지 정리
    th = cv2.morphologyEx(th, cv2.MORPH_OPEN, np.ones((3,3), np.uint8))
    th = cv2.morphologyEx(th, cv2.MORPH_CLOSE, np.ones((5,5), np.uint8))

    # 6) 컨투어 + 면적 필터
    cnts, _ = cv2.findContours(th, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    out = cv2.cvtColor(gray, cv2.COLOR_GRAY2BGR)
    n = 0
    for c in cnts:
        if cv2.contourArea(c) >= min_area:
            n += 1
            x, y, w, h = cv2.boundingRect(c)
            cv2.rectangle(out, (x,y), (x+w,y+h), (0,0,255), 2)
    cv2.putText(out, f"defects: {n}", (10,30),
                cv2.FONT_HERSHEY_SIMPLEX, 0.9, (0,255,0), 2)
    return out, th, n

out, mask, n = detect_defects("surface.jpg")
cv2.imwrite("defects.png", out)
print("검출 후보 수:", n)
```

**채점 기준**
| 항목 | 배점 |
|---|---|
| 전처리(CLAHE/블러) 적용 | 2 |
| Tophat/Blackhat 중 결함 유형에 맞게 선택 | 3 |
| 이진화 + 모폴로지 정리 | 2 |
| 면적 필터로 오검 감소 | 2 |
| 후보 표시/개수 출력 | 1 |

**토의 주제**
- min_area를 키우면? (오검↓, 미검↑) → **검출률 vs 오검률 트레이드오프**
- 조명이 바뀌면 어떤 파라미터부터 재조정? (임계/CLAHE clip)

---

## 9. 데일리 복습 퀴즈 (10문항 · 당일 내용)

**Q1.** 3×3 평균 커널(박스 블러)의 각 원소 값은?
**Q2.** Correlation과 Convolution(합성곱)의 핵심 차이는?
**Q3.** 소금·후추(salt & pepper) 노이즈 제거에 가장 효과적인 필터는?
**Q4.** 경계는 보존하고 평탄 영역만 스무딩하는 필터와 그 단점은?
**Q5.** 히스토그램이 좁은 범위에 몰려 있을 때 나타나는 현상은?
**Q6.** `equalizeHist`와 CLAHE의 가장 큰 차이(장점)는?
**Q7.** 조명이 불균일한 이미지의 이진화에 Otsu보다 적합한 방법은?
**Q8.** Opening과 Closing은 각각 어떤 순서의 연산이며 무엇을 제거/연결하는가?
**Q9.** Tohat(Tophat)과 Blackhat은 각각 어떤 결함(밝/어두움)을 강조하는가?
**Q10.** 커널(SE) 크기를 키우면 일반적으로 나타나는 두 가지 상반된 효과는?

### [정답 및 해설]
1. **1/9** (9칸 각각 1/9; 합=1이라 밝기 보존)
2. Convolution은 커널을 **180° 회전** 후 곱함(대칭 커널은 결과 동일)
3. **`cv2.medianBlur`(중앙값 필터)**
4. **`cv2.bilateralFilter`(양방향 필터)**, 단점은 **속도가 느림**
5. **대비가 낮아 흐릿하게** 보임(좁은 동적 범위)
6. CLAHE는 **국소(타일) 적응 + 과강조 제한(clipLimit)** → 조명 불균일에 강하고 과강조 억제
7. **적응형 이진화(`adaptiveThreshold`, Gaussian)**
8. Opening = **침식→팽창**(작은 점 노이즈 제거), Closing = **팽창→침식**(작은 구멍/틈 메움)
9. Tophat = **밝은** 미세 결함(스크래치/먼지), Blackhat = **어두운** 미세 결함(크랙/홈)
10. 효과 **강해짐(노이즈/구멍 더 잘 정리)** ↔ **형상 손실/디테일 뭉개짐** 위험 증가

---

## 10. 정리 & 핵심 요약

- 컨볼루션 = 커널 슬라이딩 가중합, **커널 합 1(밝기유지)/0(엣지)**
- 노이즈별 필터: **Gaussian(가우시안) / median(점) / bilateral(경계보존)**
- 히스토그램으로 노출 진단 → **CLAHE**가 산업 대비 개선의 기본
- 이진화: **균일=Otsu, 불균일=Adaptive**
- 모폴로지: **Open(점 제거)/Close(구멍 메움)/Tophat·Blackhat(미세결함)**
- 파이프라인: **그레이→CLAHE→블러→(Tophat)→이진화→모폴로지→컨투어→면적필터**
- 항상 **검출률 vs 오검률** 트레이드오프를 지표로 관리

---

### 부록. 오늘의 치트시트
```python
# 필터
cv2.blur / cv2.GaussianBlur / cv2.medianBlur / cv2.bilateralFilter
cv2.filter2D(img, -1, kernel)
# 히스토그램
cv2.calcHist([img],[0],None,[256],[0,256])
cv2.normalize / cv2.equalizeHist / cv2.createCLAHE(...).apply
# 이진화
cv2.threshold(img, T, 255, cv2.THRESH_BINARY[_INV])
cv2.threshold(img, 0, 255, cv2.THRESH_BINARY+cv2.THRESH_OTSU)
cv2.adaptiveThreshold(img,255,cv2.ADAPTIVE_THRESH_GAUSSIAN_C,cv2.THRESH_BINARY,11,2)
# 모폴로지
cv2.getStructuringElement(cv2.MORPH_ELLIPSE,(k,k))
cv2.erode / cv2.dilate
cv2.morphologyEx(img, cv2.MORPH_OPEN/CLOSE/GRADIENT/TOPHAT/BLACKHAT, se)
```

## 11. 심화 — 임계값·모폴로지 파라미터 체계적 탐색

산업 검사는 "감"이 아니라 **측정**으로 파라미터를 정한다. 좋은 임계값/SE 크기를 **격자 탐색**으로 고른다.

### 11.1 Otsu 임계값 진단
```python
import cv2, numpy as np
gray = cv2.imread("part.jpg", cv2.IMREAD_GRAYSCALE)
T, _ = cv2.threshold(gray, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)
print("Otsu 임계값:", T)
```
- Otsu가 이상하게 나오면 → 히스토그램이 **단봉(unimodal)** 이거나 조명 불균일 의심 → Adaptive로 전환

### 11.2 Adaptive 파라미터 격자 탐색
```python
def grid_adaptive(gray, blocks=(11, 21, 31, 51), Cs=(-5, 0, 5, 10)):
    best = []
    for b in blocks:
        for c in Cs:
            th = cv2.adaptiveThreshold(
                gray, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
                cv2.THRESH_BINARY, b, c)
            fg = cv2.countNonZero(th) / th.size   # 전경 비율
            best.append((b, c, round(fg, 3)))
    return best

for row in grid_adaptive(gray):
    print(row)   # 전경 비율이 목표(예: 5~20%)에 드는 (blockSize, C) 선택
```
> 지표 없이 "예뻐 보이는" 파라미터를 고르면 다른 부품에서 무너진다. **전경 비율/면적/개수**를 지표로 삼는다.

### 11.3 모폴로지 SE 크기 선택 근거
- SE 지름은 **제거하려는 결함/노이즈의 대표 크기보다 살짝 크게**
- 예: 5px 점 노이즈 제거 → SE (7,7) 또는 (5,5)+iterations 2
- 너무 크면 **정상 형상까지 침식/팽창** → 미검/과검 유발

---

## 12. 심화 — 히스토그램 매칭(Histogram Specification)

평활화는 "균등 분포"로 만든다. **매칭**은 "원하는 기준 이미지(레퍼런스)의 분포"에 맞춘다. 조명/노출이 다른 배치 간 **명암 정규화**에 유용하다.

```python
import numpy as np, cv2

def histogram_matching(src, ref):
    src_hist, _ = np.histogram(src, bins=256, range=(0,256))
    ref_hist, _ = np.histogram(ref, bins=256, range=(0,256))
    src_cdf = np.cumsum(src_hist).astype(np.float64); src_cdf /= src_cdf[-1]
    ref_cdf = np.cumsum(ref_hist).astype(np.float64); ref_cdf /= ref_cdf[-1]

    # 각 src 밝기 → ref CDF 상에서 대응 밝기 매핑
    mapping = np.zeros(256, np.uint8)
    for i in range(256):
        j = np.searchsorted(ref_cdf, src_cdf[i])
        mapping[i] = np.clip(j, 0, 255)
    return mapping[src]

ref = cv2.imread("reference_normal.jpg", cv2.IMREAD_GRAYSCALE)
matched = histogram_matching(gray, ref)
```
> 골든 샘플(golden sample) 대비 명암을 맞춰 두면 `absdiff` 기반 검사(Day 2) 정확도가 올라간다.

---

## 13. 심화 — 미세 결함 검출 최적화

### 13.1 Tophat + Blackhat 결합 (밝은/어두운 결함 동시)
```python
se = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (11, 11))
bright_defects = cv2.morphologyEx(gray, cv2.MORPH_TOPHAT,   se)   # 밝은 스크래치
dark_defects   = cv2.morphologyEx(gray, cv2.MORPH_BLACKHAT, se)   # 어두운 크랙

defects = cv2.addWeighted(bright_defects, 1.0, dark_defects, 1.0, 0)
_, th = cv2.threshold(defects, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)
```
- 배경의 완만한 밝기 변화는 제거되고, **국소 결함만** 남는다.

### 13.2 배경 정규화 (조명 그라데이션 제거)
```python
# 큰 커널로 배경(조명) 추정 → 원본에서 나눠/빼서 평탄화
bg = cv2.GaussianBlur(gray, (0, 0), sigmaX=25)
norm = cv2.divide(gray, bg, scale=255)   # 조명 불균일 상쇄
```
> "조명 빼기"는 금속/반도체 표면 검사의 표준 전처리다. 이후 Otsu가 훨씬 안정적으로 동작.

### 13.3 결함 후보 필터링(면적/종횡비/원형도)
```python
def filter_contours(mask, min_area=20, max_area=5000, min_ar=0.2, max_ar=5.0):
    cnts, _ = cv2.findContours(mask, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    keep = []
    for c in cnts:
        a = cv2.contourArea(c)
        if a < min_area or a > max_area:
            continue
        x, y, w, h = cv2.boundingRect(c)
        ar = w / float(h + 1e-6)
        if not (min_ar <= ar <= max_ar):
            continue
        keep.append(c)
    return keep
```
- **스크래치(길쭉함)** vs **먼지(둥근)** 구분에 종횡비/솔리디티 활용

---

## 14. 성능·파라미터 튜닝 가이드 (요약표)

| 단계 | 핵심 파라미터 | 튜닝 지표 |
|---|---|---|
| 블러 | 커널 크기, sigma | 노이즈 잔존 vs 경계 보존(PSNR/육안) |
| CLAHE | clipLimit, tileGrid | 결함 대비, 과강조 여부 |
| 이진화 | 방법, blockSize, C | 전경 비율, 오검 면적 |
| 모폴로지 | SE 크기/형태, iterations | 점/구멍 잔존, 형상 손실 |
| 후보 필터 | 면적/종횡비 범위 | 검출률(Recall)↑, 오검률↓ |

**정량 평가 기본식**
```
Recall(검출률) = TP / (TP + FN)
Precision(정밀도) = TP / (TP + FP)
F1 = 2·P·R / (P + R)
```
> 라벨링한 소량의 검증셋(정상/불량)으로 파라미터를 고르면 "감"이 아니라 **재현 가능한 검사기**가 된다.

---

## 15. 트러블슈팅

| 증상 | 원인 | 해결 |
|---|---|---|
| Otsu 결과가 온통 한 색 | 단봉 히스토그램/조명 불균일 | Adaptive/배경정규화 |
| 이진화에 테두리 띠 | 경계 패딩/조명 | border 처리, 배경 빼기 |
| 결함이 너무 많이 잡힘 | 임계 낮음, min_area 작음 | 임계↑, 면적필터 강화 |
| 결함이 사라짐 | 모폴로지 과다(큰 SE) | SE/iterations 축소 |
| 평활화 후 노이즈 폭발 | equalizeHist | CLAHE로 교체 |
| 필터가 너무 느림 | 큰 커널/고해상도 | 다운스케일, 분리형 커널 |
| 색 검출 마스크 깨짐 | 조명/채도 | HSV 트랙바, 모폴로지 정리 |

---

## 16. 도전 과제 (심화, 선택)

1. **골든 샘플 검사**: 정상 이미지와 검사 이미지를 `histogram_matching`으로 정렬 후 `absdiff`→이진화→모폴로지→후보 개수 출력
2. **결함 분류(규칙 기반)**: 종횡비/면적으로 "스크래치/먼지/찍힘" 3분류 라벨링 규칙 작성
3. **파라미터 스윕 리포트**: (blockSize, C, SE) 조합을 바꿔가며 검출 개수를 표로 기록, 최적 조합 근거 서술
4. **성능 벤치마크**: 원본 vs 다운스케일 처리의 처리시간(ms)과 검출 개수 변화를 비교

---

## 17. 심화 복습 문제 (5문항 · 선택)

**S1.** Otsu가 실패하는 대표적인 두 상황은?
**S2.** 조명 그라데이션을 제거하는 대표 전처리(수식 개념)는?
**S3.** 밝은 스크래치와 어두운 크랙을 **동시에** 부각하려면 어떤 두 모폴로지를 결합하는가?
**S4.** 검출률(Recall)과 정밀도(Precision)의 정의를 수식으로 쓰시오.
**S5.** SE 크기를 "제거하려는 노이즈 크기"에 맞추는 이유는?

### [정답]
S1. **히스토그램이 단봉(전경/배경 구분 약함)** 이거나 **조명이 불균일**할 때
S2. 큰 커널로 **배경(조명)을 추정해 나눗셈/뺄셈**으로 평탄화(예: `divide(gray, GaussianBlur(gray), 255)`)
S3. **Tophat(밝은 결함) + Blackhat(어두운 결함)** 을 더함
S4. Recall = TP/(TP+FN), Precision = TP/(TP+FP)
S5. 너무 작으면 노이즈가 남고, 너무 크면 **정상 형상까지 손상**되어 미검/과검이 생기므로

---

> **다음 예고 (Day 4)**: 컨투어 심화·허프 변환·형상 검출 — 객체 개수/면적/중심/자세 계산, 직선·원 검출로 "부품 카운팅/위치 검출" 미니 프로젝트.
