# Day 8 — 산업 계측·검사 응용 (모듈 A 종합)

> **1주차 8일차 (모듈 A 마무리)** | 총 학습시간 **11시간** (이론 3.5h / 실습 5.5h / 종합평가 2h)  
> **핵심 목표**: Day 1~7의 전통 비전 기술을 통합해 실제 산업 검사에 가까운 **치수 측정·QR/바코드 인식·템플릿 기반 결함 검사** 파이프라인을 만들고, 모듈 A 전체를 종합 점검한다.

---

## 0. 오늘의 학습 목표

1. 카메라 캘리브레이션/스케일 정보를 이용해 길이·면적을 mm 단위로 측정할 수 있다.
2. QR/바코드/간단 OCR 도구를 사용해 제품 식별 정보를 읽을 수 있다.
3. 골든 템플릿(정상 기준) 대비 차분 기반 결함 검사를 구현할 수 있다.
4. 검사 결과를 OK/NG로 판정하고 시각화/로그로 저장할 수 있다.
5. 모듈 A(기초 영상처리) 핵심 개념을 연결하여 설명하고 문제를 해결할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–09:40 (0.7h) | 복습 | Day 1~7 핵심 흐름 복습 |
| 09:40–11:10 (1.5h) | 기초 이론 | 산업 검사 파이프라인, 계측/OCR/QR/템플릿 매칭 |
| 11:10–12:30 (1.3h) | 기초 실습 | QR/바코드 검출, OCR 맛보기 |
| 12:30–13:20 | 점심 | |
| 13:20–15:00 (1.7h) | 기초/심화 실습 | mm 측정 + 템플릿 차분 결함 검사 |
| 15:00–16:30 (1.5h) | 종합 실습 | 전통 비전 검사기 미니 프로젝트 |
| 16:30–16:40 | 휴식 | |
| 16:40–18:40 (2.0h) | 평가 | **모듈 A 종합 시험(이론+실기+실무)** |
| 18:40–20:00 (1.3h) | 해설/보완 | 오답 해설, 재실습 |
| 20:00–21:00 (1.0h) | 정리 | 모듈 A 회고, Day 9 ROS2 예고 |

---

## 2. 기초 이론

### 2.1 산업 검사 파이프라인(전통 비전)

```
촬상(카메라/조명/렌즈)
 -> 보정(왜곡 보정, 스케일/호모그래피)
 -> 전처리(그레이, 블러, CLAHE)
 -> 분리(이진화/엣지/색상/템플릿)
 -> 후처리(모폴로지, contour)
 -> 특징 측정(길이/면적/원형도/위치)
 -> 판정(OK/NG) + 로그/통신
```

핵심은 "알고리즘 하나"가 아니라 **조건을 고정하고 파이프라인을 안정화**하는 것이다.

### 2.2 치수 측정의 기본

#### 2.2.1 픽셀 측정
- edge/contour로 길이 후보를 픽셀로 측정
- `arcLength`, bounding box, 두 점 거리 등 사용

#### 2.2.2 mm 변환
- 스케일 방식: `mm_per_px = 실제길이 / 픽셀길이`
- 호모그래피 방식: 픽셀 좌표를 평면 mm 좌표로 변환
- 캘리브레이션 방식: 왜곡 보정 후 정확한 측정

#### 2.2.3 측정 오차 원인
- 조명 변화로 에지 위치 흔들림
- 렌즈 왜곡
- 카메라 기울기
- 이진화 임계값 변화
- 서브픽셀 미적용

### 2.3 QR/바코드/ OCR

| 기술 | 용도 | 특징 |
|---|---|---|
| QR 코드 | 제품 ID, URL, 로트번호 | 방향/오염에 비교적 강함 |
| 1D 바코드 | 물류/재고 | 인쇄 품질/방향 영향 |
| OCR | 문자/숫자 판독 | 폰트/조명/블러에 민감 |

OpenCV에는 `QRCodeDetector`가 있다. 바코드/OCR은 환경에 따라 `pyzbar`, `pytesseract` 등 추가 라이브러리를 사용할 수 있다.

### 2.4 템플릿 기반 검사

정상 제품 이미지(골든 템플릿)와 검사 이미지를 정렬 후 비교한다.

#### 방식
1. **위치 정렬**: 템플릿 매칭/특징점 정합
2. **차분**: `absdiff`로 차이 계산
3. **마스크/임계값**: 차이 큰 영역 추출
4. **판정**: 면적/개수/위치 기준으로 OK/NG

장점: 규칙이 직관적.  
단점: 정렬/조명 변화에 민감.

### 2.5 판정 기준 설계

판정은 단일 값보다 범위/마진이 필요하다.
- 면적: `A_min <= area <= A_max`
- 길이: `L_nominal ± tolerance`
- 결함: `defect_area < limit`
- 코드 인식: `decoded == expected_pattern`

실무에서는 **오검(과검, false reject)** 과 **미검(false accept)** 의 비용을 함께 고려한다.

---

## 3. 기초 이론을 이해하기 위한 예제 및 실습

### 3.1 QR 코드 검출

#### 예제 3-1: OpenCV QRCodeDetector
```python
import cv2

img = cv2.imread('qr.jpg')
detector = cv2.QRCodeDetector()
data, points, _ = detector.detectAndDecode(img)

out = img.copy()
if points is not None:
    pts = points.astype(int).reshape(-1, 2)
    for i in range(len(pts)):
        cv2.line(out, tuple(pts[i]), tuple(pts[(i+1)%len(pts)]), (0,255,0), 2)
    cv2.putText(out, data, (20,40), cv2.FONT_HERSHEY_SIMPLEX, 0.8, (0,0,255), 2)
    print('QR:', data)
else:
    print('QR not found')

cv2.imwrite('qr_result.png', out)
```

#### 예제 3-2: 실시간 QR 읽기
```python
import cv2

cap = cv2.VideoCapture(0)
det = cv2.QRCodeDetector()
while True:
    ret, frame = cap.read()
    if not ret: break
    data, points, _ = det.detectAndDecode(frame)
    if points is not None and data:
        pts = points.astype(int).reshape(-1,2)
        cv2.polylines(frame, [pts], True, (0,255,0), 2)
        cv2.putText(frame, data, (20,40), cv2.FONT_HERSHEY_SIMPLEX, 0.8, (0,0,255), 2)
    cv2.imshow('qr', frame)
    if cv2.waitKey(1) & 0xFF == 27: break
cap.release(); cv2.destroyAllWindows()
```

### 3.2 바코드/OCR (선택 실습)

#### 예제 3-3: pyzbar 바코드(설치된 경우)
```python
# pip install pyzbar
import cv2
from pyzbar.pyzbar import decode

img = cv2.imread('barcode.jpg')
for code in decode(img):
    print(code.type, code.data.decode('utf-8'))
    x,y,w,h = code.rect
    cv2.rectangle(img,(x,y),(x+w,y+h),(0,255,0),2)
cv2.imwrite('barcode_result.png', img)
```

#### 예제 3-4: pytesseract OCR(설치된 경우)
```python
# pip install pytesseract (Tesseract 설치 필요)
import cv2
import pytesseract

img = cv2.imread('label.jpg')
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
gray = cv2.threshold(gray, 0, 255, cv2.THRESH_BINARY+cv2.THRESH_OTSU)[1]
text = pytesseract.image_to_string(gray, lang='eng')
print(text)
```

### 3.3 픽셀-mm 치수 측정

#### 예제 3-5: 기준 스케일로 길이 측정
```python
import cv2
import numpy as np

img = cv2.imread('part.jpg')
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
_, th = cv2.threshold(gray, 0,255,cv2.THRESH_BINARY_INV+cv2.THRESH_OTSU)
contours,_ = cv2.findContours(th, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
cnt = max(contours, key=cv2.contourArea)

x,y,w,h = cv2.boundingRect(cnt)
mm_per_px = 50.0 / 250.0  # 예: 50mm 기준물이 250px
width_mm = w * mm_per_px
height_mm = h * mm_per_px

out = img.copy()
cv2.rectangle(out,(x,y),(x+w,y+h),(0,255,0),2)
cv2.putText(out,f"{width_mm:.2f}mm x {height_mm:.2f}mm",(x,y-10),
            cv2.FONT_HERSHEY_SIMPLEX,0.6,(0,0,255),2)
cv2.imwrite('measure.png', out)
print(width_mm, height_mm)
```

### 3.4 템플릿 차분 검사

#### 예제 3-6: Golden sample 비교
```python
import cv2
import numpy as np

golden = cv2.imread('golden.png')
test = cv2.imread('test.png')
test = cv2.resize(test, (golden.shape[1], golden.shape[0]))

g1 = cv2.cvtColor(golden, cv2.COLOR_BGR2GRAY)
g2 = cv2.cvtColor(test, cv2.COLOR_BGR2GRAY)
g1 = cv2.GaussianBlur(g1,(5,5),0)
g2 = cv2.GaussianBlur(g2,(5,5),0)

diff = cv2.absdiff(g1, g2)
_, mask = cv2.threshold(diff, 40, 255, cv2.THRESH_BINARY)
kernel = np.ones((3,3),np.uint8)
mask = cv2.morphologyEx(mask, cv2.MORPH_OPEN, kernel)
mask = cv2.morphologyEx(mask, cv2.MORPH_CLOSE, kernel)

defect_area = int(np.sum(mask == 255) / 255)
result = 'NG' if defect_area > 500 else 'OK'

vis = test.copy()
vis[mask==255] = (0,0,255)
cv2.putText(vis, f"{result} defect_px={defect_area}", (20,40),
            cv2.FONT_HERSHEY_SIMPLEX, 0.8, (0,0,255) if result=='NG' else (0,255,0), 2)
cv2.imwrite('diff_result.png', vis)
print(result, defect_area)
```

---

## 4. 심화 이론 및 예제

### 4.1 정렬 오차가 차분 검사에 미치는 영향

템플릿 차분은 1~2픽셀만 어긋나도 정상 경계가 결함으로 잡힌다.
해결:
- 기계적으로 위치를 고정(지그/가이드)
- 카메라/조명 고정
- 템플릿 매칭 또는 ECC alignment로 정렬
- 엣지 마스크를 제외(경계 완충)

#### 예제 4-1: 정렬 후 차분(간단)
```python
# 템플릿 매칭으로 test 이미지를 golden 위치에 맞추는 방식은
# 대상이 평행 이동 위주일 때 간단히 적용 가능.
# 회전/스케일이 있으면 특징점+호모그래피 또는 ECC 정렬 고려.
```

### 4.2 검사 ROI와 마스크

검사하지 말아야 할 영역(배경, 고정 지그, 반사부)을 제외하면 오검이 크게 줄어든다.
```python
roi_mask = np.zeros(gray.shape, dtype=np.uint8)
cv2.rectangle(roi_mask,(100,100),(500,400),255,-1)
filtered = cv2.bitwise_and(mask, mask, mask=roi_mask)
```

### 4.3 판정 로직 설계

#### 예제 4-2: 다중 조건 판정
```python
def judge(area_mm2, circularity, defect_area_px, code):
    reasons = []
    if not (100 <= area_mm2 <= 120):
        reasons.append('AREA')
    if circularity < 0.85:
        reasons.append('SHAPE')
    if defect_area_px > 300:
        reasons.append('DEFECT')
    if not code:
        reasons.append('NO_CODE')
    ok = len(reasons) == 0
    return ok, reasons
```
실무에서는 NG 사유코드를 남겨야 원인 분석이 쉽다.

### 4.4 로그/리포트 저장

```python
import csv, datetime

with open('inspect_log.csv', 'a', newline='') as f:
    w = csv.writer(f)
    w.writerow([datetime.datetime.now().isoformat(), 'part001', 'NG', 1234, 'DEFECT'])
```

### 4.5 실무 관점: Rule-based vs DL

| 항목 | Rule-based(전통) | Deep Learning |
|---|---|---|
| 데이터 | 적음 | 많음(라벨 포함) |
| 설명성 | 높음 | 상대적으로 낮음 |
| 유지보수 | 규칙 수정 | 데이터/재학습 |
| 복잡한 결함 | 어려움 | 강점 |
| 설치 조건 고정 | 매우 유리 | 유리하지만 데이터 필요 |

---

## 5. 이해 확인을 위한 기초 문제

**Q1.** 산업 검사 파이프라인의 일반적인 순서를 쓰시오.  
- 정답: 촬상 -> 보정 -> 전처리 -> 분리/검출 -> 후처리 -> 측정/판정 -> 로그/통신.

**Q2.** mm/px 스케일이 0.2mm/px일 때 150px 길이는 몇 mm인가?  
- 정답: 30mm.

**Q3.** QRCodeDetector가 반환하는 주요 정보는?  
- 정답: 디코딩된 문자열(data), QR 위치 좌표(points) 등.

**Q4.** 템플릿 차분 검사에서 `absdiff`의 역할은?  
- 정답: 기준 이미지와 검사 이미지의 픽셀 차이를 계산해 변화/결함 후보를 찾는다.

**Q5.** 골든 템플릿 검사에서 정렬이 중요한 이유는?  
- 정답: 작은 위치 어긋남도 큰 차이로 검출되어 정상 제품이 NG로 판정될 수 있기 때문이다.

**Q6.** OK/NG 판정에서 면적 기준만 쓰면 위험한 이유는?  
- 정답: 면적은 같아도 모양 불량, 위치 불량, 표면 결함, 코드 미인식 등을 놓칠 수 있다.

**Q7.** OCR 전에 이진화/노이즈 제거를 하는 이유는?  
- 정답: 문자와 배경 대비를 높이고 노이즈를 줄여 인식률을 높이기 위해.

**Q8.** 검사 ROI를 제한하는 이유는?  
- 정답: 배경/지그/불필요 영역의 오검을 줄이고 속도를 높이기 위해.

**Q9.** false reject와 false accept의 의미는?  
- 정답: false reject는 정상인데 불량으로 판정(과검), false accept는 불량인데 정상으로 판정(미검).

**Q10.** 산업 현장에서 조명 고정이 중요한 이유는?  
- 정답: 영상 밝기/그림자/반사가 바뀌면 임계값과 특징이 흔들려 검사 결과가 불안정해지기 때문이다.

---

## 6. 심화 이해를 확인하기 위한 문제

**Q1.** 차분 기반 검사에서 조명 변화가 오검을 만드는 이유와 대응책을 설명하시오.  
- 정답: 조명 변화가 픽셀 밝기 차이를 만들어 실제 결함이 아니어도 diff가 커진다. 대응은 조명/노출 고정, 히스토그램 정규화, 배경 보정, 임계값/마스크 튜닝, 정렬 개선.

**Q2.** 템플릿 매칭 기반 정렬이 회전이 큰 경우 한계가 있는 이유는?  
- 정답: 기본 템플릿 매칭은 이동에 강하지만 회전/스케일 변화에 취약하다. 회전 각도 후보 탐색이나 특징점+호모그래피 정렬이 필요하다.

**Q3.** mm 측정 정확도를 높이기 위한 방법 3가지를 쓰시오.  
- 정답: 카메라 캘리브레이션/왜곡 보정, 카메라-평면 거리/각도 고정, 서브픽셀 에지 검출, 조명 안정화, 고해상도 렌즈/센서 사용.

**Q4.** QR은 읽히는데 작은 바코드는 실패하는 현장의 흔한 원인과 해결책은?  
- 정답: 해상도 부족, 블러, 인쇄 품질, 원근 왜곡. 해결은 해상도/렌즈 조정, 노출·초점 개선, ROI 확대, 조명 개선, 코드 크기/인쇄 품질 개선.

**Q5.** NG 사유코드를 저장해야 하는 이유를 시스템 운영 관점에서 설명하시오.  
- 정답: 불량 유형별 빈도 분석, 설비/공정 원인 추적, 재현/튜닝, 품질 리포트 자동화에 필요하기 때문이다.

**Q6.** rule-based 검사와 딥러닝 검사를 선택하는 기준을 2가지 이상 쓰시오.  
- 정답: 결함 패턴의 복잡성, 데이터 확보량, 설명 가능성 요구, 설치 조건 고정 여부, 유지보수 인력/환경, 실시간 성능 요구.

**Q7.** 검사 임계값을 너무 빡빡하게 잡으면 어떤 문제가 생기는가?  
- 정답: 미검은 줄 수 있지만 정상품까지 NG로 판정하는 과검(false reject)이 증가한다.

**Q8.** 측정 시스템에서 반복성(repeatability)과 정확도(accuracy)의 차이는?  
- 정답: 반복성은 같은 대상을 여러 번 재도 같은 값이 나오는 정도, 정확도는 실제 참값에 얼마나 가까운가의 정도다.

**Q9.** 캘리브레이션 후에도 픽셀-실제 거리 오차가 남는 이유는?  
- 정답: 초점 변화, 렌즈 왜곡 잔차, 측정 평면 기울기, 에지 검출 오차, 조명/노이즈, 물체 높이 변화.

**Q10.** 생산 라인에서 검사 알고리즘 배포 전 해야 할 검증은?  
- 정답: 정상/불량 샘플셋 평가, 오검/미검률 측정, 조명/속도/위치 변화 내성 테스트, 로그/예외처리/복구 시나리오 점검.

---

## 7. 실무에서 많이 사용되는 문제들과 정답

### 7.1 측정/판정

**P1. 문제:** 치수 측정값이 제품마다 흔들린다.  
- **원인:** 조명 흔들림, 에지 불안정, 자동노출.
- **해결:** 노출 고정, 조명 안정화, 엣지 기반 서브픽셀 측정, 캘리브레이션.

**P2. 문제:** 정상인데도 NG가 많이 나온다(과검).  
- **원인:** 임계값 과도, 정렬 불량, ROI 미설정.
- **해결:** 정상 샘플 분포를 보고 기준 재설정, 정렬 보정, ROI/마스크 적용.

**P3. 문제:** 불량인데 OK가 나온다(미검).  
- **원인:** 임계값 너무 느슨, 특징 부족, 카메라 해상도 부족.
- **해결:** 결함 샘플 분석, 조명/렌즈/해상도 개선, 특징 추가, 딥러닝 검토.

### 7.2 코드/문자 인식

**P4. 문제:** QR이 간헐적으로 안 읽힌다.  
- **원인:** 블러, 반사, 작은 크기.
- **해결:** 초점/셔터속도 조정, 편광/확산 조명, ROI 확대.

**P5. 문제:** OCR 인식률이 낮다.  
- **원인:** 폰트/크기/대비/기울기 문제.
- **해결:** 이진화/리사이즈/정렬 전처리, OCR 전용 폰트/라벨 설계, 영역 크롭.

### 7.3 운영

**P6. 문제:** 현장 조명이 바뀐 뒤 검사 전체가 망가졌다.  
- **원인:** 조명 의존적인 규칙.
- **해결:** 조명 표준화, 노출 고정, 기준 이미지 재수집, 적응형 전처리.

**P7. 문제:** 검사 속도가 느려 라인 속도를 못 따라간다.  
- **원인:** 고해상도 전체 처리.
- **해결:** ROI, 다운스케일, 불필요 연산 제거, GPU/최적화.

**P8. 문제:** 결과는 나오는데 원인 분석이 안 된다.  
- **원인:** 로그/이미지 저장 부재.
- **해결:** NG 이미지/마스크/수치/사유코드 저장.

**P9. 문제:** 기준 이미지가 오래되어 현재 제품과 맞지 않는다.  
- **원인:** 제품 리비전 변경, 공정 조건 변경.
- **해결:** 마스터 이미지 버전 관리, 변경 시 재검증.

**P10. 문제:** 카메라를 교체했더니 측정이 틀어졌다.  
- **원인:** 내부 파라미터/설치 위치/초점 변경.
- **해결:** 재캘리브레이션, 스케일 재측정, 레시피 업데이트.

---

## 8. 종합 실습 (모듈 A 미니 프로젝트)

### 프로젝트: "전통 비전 기반 간이 검사기"

#### 요구사항
1. 입력 이미지(또는 카메라 프레임)에서 부품 ROI 추출
2. 크기(폭/높이 또는 면적) 측정
3. QR 코드 읽기(없으면 "NO_QR")
4. 템플릿/기준 대비 결함 후보 영역 검출
5. 최종 결과를 이미지에 `OK/NG + reason`으로 표시
6. CSV 로그 저장

#### 평가 포인트
- 파이프라인 단계가 함수로 분리되어 있는가
- 파라미터가 하드코딩만 되어 있지 않은가
- 실패 케이스(코드 없음/컨투어 없음)를 처리하는가
- 결과 이미지와 로그가 남는가

---

## 9. 모듈 A 종합 평가 (데일리 + 챕터 전체)

### 9.1 데일리 퀴즈 (Day 8 내용, 10문항)

**D1.** 템플릿 차분 검사에서 `absdiff` 후 threshold를 하는 이유는?  
- 정답: 작은 노이즈를 무시하고 의미 있는 차이(결함 후보)만 이진 마스크로 분리하기 위해.

**D2.** QR 코드 검출 시 OpenCV 기본 클래스 이름은?  
- 정답: `cv2.QRCodeDetector`.

**D3.** mm/px 환산식은?  
- 정답: `길이(mm) = 길이(px) * mm_per_px`.

**D4.** 차분 검사에서 false reject를 줄이는 방법 하나는?  
- 정답: ROI 제한, 정렬 개선, 조명 고정, 임계값 재조정 등.

**D5.** OCR 전처리에 유용한 기본 연산 2가지는?  
- 정답: 그레이 변환, 이진화, 블러/노이즈 제거, 리사이즈, 기울기 보정 등.

**D6.** 검사 결과에 NG 사유를 남겨야 하는 이유는?  
- 정답: 원인 추적/통계/재발 방지/튜닝에 필요.

**D7.** 골든 샘플 방식의 약점 하나는?  
- 정답: 정렬/조명 변화에 민감하다.

**D8.** 치수 측정에서 카메라 캘리브레이션이 필요한 경우는?  
- 정답: 렌즈 왜곡이 있거나 mm 단위 정밀 측정이 필요한 경우.

**D9.** ROI를 쓰는 이유 2가지는?  
- 정답: 속도 향상, 배경 오검 감소.

**D10.** false accept가 위험한 이유는?  
- 정답: 불량품이 정상으로 출하되어 품질 사고/클레임으로 이어질 수 있다.

### 9.2 모듈 A 종합 이론 시험 (Day 1~8 범위, 20문항)

**A1.** `(1080,1920,3)` uint8 이미지의 의미와 메모리 크기(바이트)는?  
- 정답: 높이 1080, 너비 1920, 3채널 컬러. 1080*1920*3 = 6,220,800 bytes.

**A2.** OpenCV BGR과 matplotlib RGB 혼동 시 증상과 해결은?  
- 정답: 색이 반전되어 보임. `cv2.cvtColor(img, cv2.COLOR_BGR2RGB)` 사용.

**A3.** `img[y,x]`와 `cv2.circle(img,(x,y),...)`의 좌표 체계를 설명하시오.  
- 정답: NumPy는 (row,col)=(y,x), OpenCV 그리기 좌표는 (x,y).

**A4.** uint8 오버플로우를 방지하는 방법 2가지는?  
- 정답: `cv2.add/subtract` 사용, 더 큰 dtype로 연산 후 `clip`해서 uint8 변환.

**A5.** 아핀 변환과 원근 변환의 차이를 대응점 수와 기하 성질로 설명하시오.  
- 정답: 아핀은 3쌍, 평행선 보존. 원근은 4쌍, 직선은 보존하지만 평행선은 보존되지 않을 수 있음.

**A6.** 마스크 리사이즈에 INTER_NEAREST를 써야 하는 이유는?  
- 정답: 선형 보간은 클래스 경계에 중간값을 만들어 라벨이 오염되기 때문.

**A7.** Gaussian blur와 median blur의 차이와 적합한 노이즈는?  
- 정답: Gaussian은 가우시안 노이즈에 적합, median은 salt&pepper 노이즈에 강함.

**A8.** 히스토그램이 좁게 몰린 영상에 적합한 개선 방법은?  
- 정답: 정규화, 히스토그램 평활화, CLAHE(지역 대비 개선).

**A9.** Otsu가 실패하기 쉬운 조건 2가지는?  
- 정답: 조명 불균일, 히스토그램이 bimodal이 아님.

**A10.** Opening과 Closing의 효과 차이는?  
- 정답: Opening은 작은 흰 잡음 제거, Closing은 작은 구멍/끊김 메움.

**A11.** contour를 찾기 전 일반적인 전처리 순서를 쓰시오.  
- 정답: Gray -> Blur -> Threshold -> Morphology.

**A12.** `moments`에서 중심좌표를 구하는 식은?  
- 정답: `cx=m10/m00`, `cy=m01/m00`.

**A13.** circularity 식과 의미는?  
- 정답: `4*pi*area/(perimeter^2)`, 1에 가까울수록 원형.

**A14.** `findChessboardCorners`가 실패하는 흔한 원인 2가지는?  
- 정답: pattern_size 오류, 블러/조명 불량, 체커보드 가림/잘림.

**A15.** reprojection error의 의미는?  
- 정답: 캘리브레이션된 모델로 3D 점을 재투영했을 때 실제 검출 픽셀과의 차이.

**A16.** ORB와 SIFT의 대표 차이 2가지는?  
- 정답: ORB는 이진 디스크립터/Hamming/빠름, SIFT는 실수 디스크립터/L2/상대적으로 느리지만 강인함.

**A17.** RANSAC이 필요한 이유는?  
- 정답: 매칭점에 outlier가 섞여 있어도 올바른 기하 모델을 추정하기 위해.

**A18.** 스테레오 식 `Z=fB/d`에서 d가 작아지면 Z는?  
- 정답: 커진다(더 멀어진다).

**A19.** 포인트 클라우드에서 voxel downsample을 하는 이유는?  
- 정답: 점 개수를 줄여 노이즈/연산량을 감소시키기 위해.

**A20.** 템플릿 차분 검사에서 정렬이 중요한 이유는?  
- 정답: 작은 위치 오차가 정상 영역을 결함으로 만들 수 있기 때문.

### 9.3 모듈 A 실기 평가 (60분)

**과제:** 제공 이미지 1세트(정상/불량/QR 포함)로 간이 검사기 구현
1. 이미지 로드 및 전처리
2. 부품 외곽 검출 후 면적/중심 계산
3. QR 코드 읽기
4. 기준 대비 차분 결함 마스크 생성
5. 결과 이미지와 CSV 저장

**채점 기준(100점)**
| 항목 | 점수 |
|---|---|
| 올바른 전처리/이진화 | 15 |
| 컨투어/측정값 계산 | 20 |
| QR 인식/예외처리 | 15 |
| 차분/결함 후보 추출 | 20 |
| OK/NG 판정 로직 | 10 |
| 코드 구조/로그/가독성 | 10 |
| 결과 해석(오검/미검 원인 설명) | 10 |

### 9.4 모듈 A 실무형 문제 (정답 포함)

**M1. 현장 문제:** 라인에서 오전엔 OK였는데 오후에 과검이 급증했다.  
- **점검 순서:** 조명/노출 변화 확인 -> 기준 이미지 비교 -> threshold/히스토그램 확인 -> 카메라/지그 위치 이동 확인 -> 최근 제품 리비전 변경 확인.  
- **핵심 원인 후보:** 자연광 유입/조명 노후/자동노출.

**M2. 현장 문제:** 원형 부품 치수(mm)가 카메라 가장자리에서만 크게 측정된다.  
- **원인:** 렌즈 왜곡, 평면 기울기.  
- **해결:** 캘리브레이션/왜곡 보정, 카메라 수직 정렬, 호모그래피.

**M3. 현장 문제:** QR은 인식되지만 결함 검출이 안 된다.  
- **원인:** 조명 방향이 결함을 드러내지 못함, 해상도 부족, threshold 과다.  
- **해결:** 저각 조명/동축 조명 테스트, 결함 샘플 기반 파라미터 튜닝.

**M4. 현장 문제:** 새 제품이 추가되어 기존 검사기가 자꾸 NG를 낸다.  
- **원인:** 레시피/기준값이 이전 제품에 고정.  
- **해결:** 제품별 레시피(ROI, threshold, 면적 기준, 템플릿) 분리.

**M5. 현장 문제:** 검사기는 빠른데 로그가 없어 불량 원인을 모른다.  
- **해결:** 입력 이미지, 마스크, 수치, 판정 사유, 시간/모델명/로트번호를 저장하도록 로깅 설계.

---

## 10. 모듈 A 핵심 요약 (Day 1~8)

- Day1: 이미지 = 숫자 배열, 좌표/채널/dtype/BGR-HSV 이해
- Day2: 기하 변환/비디오/마스크로 입력을 다루는 능력
- Day3: 필터·히스토그램·이진화·모폴로지로 전처리/분리
- Day4: 컨투어/형상 특징/허프로 객체를 수치화
- Day5: 캘리브레이션으로 픽셀을 실제 좌표로 연결
- Day6: 특징점 매칭/호모그래피로 위치 찾기
- Day7: depth/포인트클라우드로 3D 확장
- Day8: 계측+인식+검사를 통합한 실무형 파이프라인

다음 모듈(ROS2)에서는 이 비전 결과를 **노드/토픽/서비스/TF**로 연결해 로봇·설비와 통합한다.
