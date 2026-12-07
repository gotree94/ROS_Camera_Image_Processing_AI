# Day 14 — CNN · 이미지 분류 · 전이학습

> **3주차 2일차** | 총 학습시간 **11시간** (이론 4.5h / 실습 5.5h / 복습·평가 1h)  
> **핵심 목표**: CNN이 이미지 특징을 학습하는 원리를 이해하고, 사전학습 모델(ResNet/MobileNet 등)을 이용한 전이학습으로 산업용 정상/불량 분류기를 구현한다.

---

## 0. 오늘의 학습 목표

1. MLP의 한계와 CNN(합성곱/풀링/특징맵)의 필요성을 설명할 수 있다.
2. 합성곱 연산, 채널, stride, padding, receptive field 개념을 설명할 수 있다.
3. 데이터 증강(augmentation)이 일반화에 왜 중요한지 설명할 수 있다.
4. 전이학습(transfer learning)의 개념과 feature extraction/fine-tuning 차이를 설명할 수 있다.
5. PyTorch/Torchvision으로 사전학습 분류 모델을 불러와 클래스 수를 바꾸고 학습할 수 있다.
6. confusion matrix, precision, recall, F1으로 분류 성능을 해석할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–09:30 (0.5h) | 복습 | Day 13 학습루프/손실/과적합 |
| 09:30–11:10 (1.7h) | 기초 이론 | CNN 구조, 합성곱/풀링, 특징 계층 |
| 11:10–12:30 (1.3h) | 기초 실습 | 간단 CNN 분류 실습 |
| 12:30–13:20 | 점심 | |
| 13:20–14:40 (1.3h) | 기초 이론 | 전이학습, ResNet/MobileNet, 데이터 증강 |
| 14:40–16:10 (1.5h) | 기초 실습 | Torchvision 전이학습 학습 |
| 16:10–16:20 | 휴식 | |
| 16:20–17:40 (1.3h) | 심화 이론+예제 | 불균형 데이터, 평가 지표, 오분류 분석 |
| 17:40–20:00 (2.3h) | 종합 실습 | 정상/불량 분류기 학습·평가·리포트 |
| 20:00–21:00 (1.0h) | 평가/정리 | 기초·심화·실무 문제 풀이 및 해설 |

---

## 2. 기초 이론

### 2.1 MLP의 한계

Day 13의 MLP는 이미지를 1차원으로 펼쳐(Flatten) 입력한다.
문제:
- 공간 구조(근처 픽셀 관계)가 깨짐
- 파라미터 수가 급증
- 이동(translation)에 취약

이미지는 "근처 픽셀끼리 관련이 크다"는 지역성이 있다. CNN은 이 구조를 활용한다.

### 2.2 CNN 핵심 구성

```
Input Image -> [Conv + ReLU + Pool] x N -> Feature Maps -> Flatten/GlobalAvgPool -> FC -> Output
```

| 구성요소 | 역할 |
|---|---|
| Convolution | 지역 패턴(엣지, 텍스처) 추출 |
| Activation(ReLU) | 비선형성 부여 |
| Pooling | 크기 축소, 요약, 위치 민감도 완화 |
| Fully Connected | 최종 분류 |
| Softmax(해석) | 클래스 확률 |

### 2.3 합성곱(Convolution)

커널(필터)이 이미지 위를 움직이며 특징맵(feature map)을 만든다.
- 입력: `H x W x C`
- 커널: `kH x kW x C`
- 출력 채널 수 = 필터 개수

예: 3x3 필터 32개를 적용하면 32개의 특징맵이 생성된다.

#### 주요 파라미터
| 파라미터 | 의미 |
|---|---|
| kernel size | 필터 크기(3x3,5x5) |
| stride | 이동 간격 |
| padding | 경계 채움. same padding은 크기 유지에 도움 |
| in/out channels | 입력/출력 채널 수 |

#### Receptive Field
출력 한 점이 입력의 어느 영역을 보는가. 층이 깊어질수록 receptive field가 커져 더 큰 패턴을 본다.

### 2.4 풀링(Pooling)

- Max Pooling: 영역에서 최대값 선택(강한 특징 유지)
- Average Pooling: 평균값

효과: 계산량 감소, 작은 위치 변화에 강건해짐. 단, 너무 많이 줄이면 세부 위치 정보 손실.

### 2.5 CNN이 배우는 특징 계층

| 층 깊이 | 예시 특징 |
|---|---|
| 초기 층 | 엣지, 색 변화, 코너 |
| 중간 층 | 질감, 패턴, 부품 일부 |
| 깊은 층 | 객체/결함의 의미적 패턴 |

산업 이미지도 마찬가지로 초기에는 경계/질감, 깊은 층은 스크래치/오염/형상 패턴을 표현할 수 있다.

### 2.6 데이터 증강(Data Augmentation)

학습 이미지를 변형해 데이터 다양성을 늘린다.

예:
- 좌우반전, 회전, 크롭, 색상 변화, 밝기/대비, 노이즈

주의: 산업 검사에서는 증강이 실제 공정을 왜곡하면 안 된다.
- 좌우반전은 가능해도 상하반전은 비현실적일 수 있음
- 결함의 의미가 바뀌는 증강 금지
- 색상 증강은 조명 변화와 실제 관계를 고려

### 2.7 전이학습(Transfer Learning)

대규모 데이터(ImageNet 등)로 미리 학습된 모델을 가져와 내 문제에 맞게 재사용.

#### 왜 유용한가?
- 데이터가 적어도 시작 가능
- 학습 시간 단축
- 성능이 좋은 경우 많음

#### 방식
| 방식 | 설명 | 언제 |
|---|---|---|
| Feature Extraction | 백본 가중치 고정, 마지막 분류기만 학습 | 데이터 적음, 빠른 베이스라인 |
| Fine-tuning | 일부/전체 층을 낮은 lr로 추가 학습 | 데이터 어느 정도 있음, 도메인 차이 있음 |

### 2.8 대표 모델

| 모델 | 특징 |
|---|---|
| ResNet | skip connection으로 깊은 학습 안정화 |
| MobileNet | 경량, 모바일/엣지에 유리 |
| EfficientNet | 성능/효율 균형 |
| VGG | 단순하지만 무거움 |

산업 입문 실습은 ResNet18/50 또는 MobileNetV2로 시작하기 좋다.

---

## 3. 기초 이론을 이해하기 위한 예제 및 실습

### 3.1 간단 CNN

#### 예제 3-1: CNN 모델
```python
import torch.nn as nn

class SmallCNN(nn.Module):
    def __init__(self, num_classes=10):
        super().__init__()
        self.features = nn.Sequential(
            nn.Conv2d(3, 16, 3, padding=1), nn.ReLU(), nn.MaxPool2d(2),
            nn.Conv2d(16, 32, 3, padding=1), nn.ReLU(), nn.MaxPool2d(2),
        )
        self.classifier = nn.Sequential(
            nn.Flatten(),
            nn.Linear(32*8*8, 64), nn.ReLU(),
            nn.Linear(64, num_classes)
        )
    def forward(self, x):
        return self.classifier(self.features(x))
```

### 3.2 증강 Transform

#### 예제 3-2: train/val transform
```python
from torchvision import transforms

train_tf = transforms.Compose([
    transforms.Resize((224,224)),
    transforms.RandomHorizontalFlip(),
    transforms.RandomRotation(10),
    transforms.ColorJitter(brightness=0.2, contrast=0.2),
    transforms.ToTensor(),
    transforms.Normalize([0.485,0.456,0.406],[0.229,0.224,0.225])
])
val_tf = transforms.Compose([
    transforms.Resize((224,224)),
    transforms.ToTensor(),
    transforms.Normalize([0.485,0.456,0.406],[0.229,0.224,0.225])
])
```
**주의**: val/test에는 랜덤 증강을 넣지 않는다.

### 3.3 ImageFolder 데이터셋

#### 예제 3-3: 폴더 구조
```
dataset/
  train/
    ok/
    ng/
  val/
    ok/
    ng/
```
```python
from torchvision.datasets import ImageFolder
from torch.utils.data import DataLoader

train_ds = ImageFolder('dataset/train', transform=train_tf)
val_ds = ImageFolder('dataset/val', transform=val_tf)
train_loader = DataLoader(train_ds, batch_size=32, shuffle=True)
val_loader = DataLoader(val_ds, batch_size=32, shuffle=False)
print(train_ds.classes)  # ['ng','ok'] 또는 폴더명 기준
```

### 3.4 전이학습(ResNet18)

#### 예제 3-4: 모델 준비
```python
import torch.nn as nn
from torchvision import models

model = models.resnet18(weights=models.ResNet18_Weights.DEFAULT)
for p in model.parameters():
    p.requires_grad = False  # feature extractor freeze

in_features = model.fc.in_features
model.fc = nn.Linear(in_features, 2)  # OK/NG 2클래스
```

#### 예제 3-5: 학습 설정
```python
import torch
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model = model.to(device)
criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(model.fc.parameters(), lr=1e-3)
```

### 3.5 평가

#### 예제 3-6: accuracy
```python
def eval_acc(model, loader):
    model.eval(); correct=total=0
    with torch.no_grad():
        for x,y in loader:
            x,y = x.to(device), y.to(device)
            pred = model(x).argmax(1)
            correct += (pred==y).sum().item(); total += y.size(0)
    return correct/total
```

---

## 4. 심화 이론 및 예제

### 4.1 Fine-tuning

마지막 FC만 학습 후, 일부 상위 층을 풀어 작은 학습률로 미세조정.
```python
for name, p in model.named_parameters():
    if name.startswith('layer4') or name.startswith('fc'):
        p.requires_grad = True
    else:
        p.requires_grad = False

optimizer = torch.optim.Adam(filter(lambda p: p.requires_grad, model.parameters()), lr=1e-4)
```

### 4.2 불균형 데이터와 지표

불량이 5%뿐이면 accuracy가 높아도 쓸모없을 수 있다.

#### Confusion Matrix
|  | Pred NG | Pred OK |
|---|---|---|
| Actual NG | TP | FN |
| Actual OK | FP | TN |

- Precision = TP/(TP+FP): NG라고 한 것 중 진짜 NG 비율
- Recall = TP/(TP+FN): 실제 NG 중 잡아낸 비율
- F1 = 2PR/(P+R)

산업에서는 보통 **미검(FN)** 비용이 매우 크다.

#### 예제 4-1: sklearn 지표
```python
from sklearn.metrics import classification_report, confusion_matrix
import numpy as np

y_true, y_pred = [], []
model.eval()
with torch.no_grad():
    for x,y in val_loader:
        pred = model(x.to(device)).argmax(1).cpu().numpy()
        y_pred.extend(pred); y_true.extend(y.numpy())

print(confusion_matrix(y_true, y_pred))
print(classification_report(y_true, y_pred, target_names=train_ds.classes))
```

### 4.3 클래스 불균형 대응

- class weight
- oversampling/undersampling
- focal loss(심화)
- 불량 데이터 수집/증강
- anomaly detection으로 문제 재정의

```python
weights = torch.tensor([1.0, 3.0]).to(device)  # 예시
criterion = nn.CrossEntropyLoss(weight=weights)
```

### 4.4 오분류 분석

모델이 틀린 이미지를 직접 봐야 한다.
- 조명 문제?
- 라벨 오류?
- 경계 사례?
- 새로운 결함 유형?

```python
# 틀린 샘플 저장
import torchvision.utils as vutils
mis = []
for x,y in val_loader:
    pred = model(x.to(device)).argmax(1).cpu()
    wrong = pred != y
    for img, yt, yp in zip(x[wrong], y[wrong], pred[wrong]):
        mis.append((img, yt.item(), yp.item()))
```

### 4.5 Grad-CAM 개념(설명)

Grad-CAM은 모델이 어느 영역을 보고 판단했는지 히트맵으로 보여준다.
장점: "불량이라고 했는데 배경을 보고 있네" 같은 문제를 발견.
실무에서는 모델 신뢰성 설명에 도움.

### 4.6 학습 스크립트 실무 팁

- train/val 분리 고정
- 클래스별 개수 출력
- 최고 val F1 모델 저장
- config(json/yaml)로 실험 관리
- random seed 고정

---

## 5. 이해 확인을 위한 기초 문제

**Q1.** CNN이 MLP보다 이미지에 적합한 이유 2가지는?  
- 정답: 지역 패턴 학습(지역성), 파라미터 공유로 효율적, 공간 구조 보존.

**Q2.** 합성곱 커널이 하는 일은?  
- 정답: 입력의 작은 영역에 가중합을 적용해 특징맵을 만든다.

**Q3.** Max Pooling의 역할은?  
- 정답: 특징맵 크기를 줄이고 강한 특징을 요약하며 작은 위치 변화에 강건하게 한다.

**Q4.** 데이터 증강의 목적은?  
- 정답: 데이터 다양성을 늘려 과적합을 줄이고 일반화 성능을 높인다.

**Q5.** 전이학습이란?  
- 정답: 사전학습된 모델의 지식을 새 작업에 재사용하는 방법.

**Q6.** Feature extraction과 fine-tuning의 차이는?  
- 정답: feature extraction은 백본 고정 후 분류기만 학습, fine-tuning은 일부/전체를 추가 학습.

**Q7.** ImageFolder는 폴더 구조를 어떻게 기대하는가?  
- 정답: 루트 아래 클래스별 하위 폴더(`train/ok`, `train/ng`) 구조.

**Q8.** val transform에 RandomFlip을 넣으면 안 되는 이유는?  
- 정답: 검증은 일관된 조건에서 평가해야 하며 랜덤 변형은 평가를 불안정하게 만든다.

**Q9.** ResNet의 마지막 FC를 바꾸는 이유는?  
- 정답: 원래 1000 클래스(ImageNet) 출력을 내 문제의 클래스 수로 맞추기 위해.

**Q10.** confusion matrix에서 FN은 무엇인가?  
- 정답: 실제 불량(NG)인데 정상(OK)으로 예측한 경우(미검).

---

## 6. 심화 이해를 확인하기 위한 문제

**Q1.** 산업 데이터에서 RandomCrop/ColorJitter를 무조건 쓰면 위험한 이유는?  
- 정답: 결함 위치/색상이 의미를 가지는 경우 실제와 다른 샘플을 만들어 학습을 방해할 수 있다.

**Q2.** accuracy가 99%인데 recall이 20%일 수 있는가? 설명하시오.  
- 정답: 가능. 불량 비율이 매우 낮을 때 대부분 정상으로 예측해도 accuracy는 높지만 실제 불량을 거의 못 잡아 recall이 낮을 수 있다.

**Q3.** fine-tuning 시 학습률을 작게 주는 이유는?  
- 정답: 사전학습된 유용한 가중치를 크게 망가뜨리지 않고 새 데이터에 맞게 미세 조정하기 위해.

**Q4.** train/val 데이터가 같은 제품 이미지에서 프레임 단위로 섞여 있으면 생기는 문제는?  
- 정답: 거의 같은 이미지가 train/val에 동시에 들어가 성능이 과대평가(data leakage)된다.

**Q5.** class weight를 주는 목적은?  
- 정답: 소수 클래스(불량)의 오분류 손실을 더 크게 반영해 모델이 무시하지 않게 한다.

**Q6.** 사전학습 모델 입력 정규화(mean/std)를 맞춰야 하는 이유는?  
- 정답: 모델이 학습된 입력 분포와 동일한 조건을 맞춰야 특징 추출이 제대로 작동한다.

**Q7.** validation 성능이 불안정하게 출렁일 때 가능한 원인은?  
- 정답: 데이터가 적음, 배치가 작음, 학습률 큼, 라벨 노이즈, 데이터 분할 편향.

**Q8.** 오분류 이미지를 직접 확인해야 하는 이유는?  
- 정답: 단순 수치만으로는 라벨 오류, 데이터 누락, 도메인 문제, 모델 편향 원인을 알기 어렵기 때문.

**Q9.** ResNet18과 큰 모델 중 무조건 큰 모델이 좋은가?  
- 정답: 아니다. 데이터가 적으면 과적합/속도 저하가 생길 수 있고, 현장에서는 속도/메모리/성능 균형이 중요하다.

**Q10.** 정상/불량 분류 문제를 anomaly detection으로 바꾸는 것이 유리한 경우는?  
- 정답: 불량 샘플이 매우 적고 정상 패턴은 풍부하며 불량 유형이 다양/미지인 경우.

---

## 7. 실무에서 많이 사용되는 문제들과 정답

### 7.1 데이터

**P1. 문제:** 학습 정확도는 좋은데 현장 카메라에서 성능이 떨어진다.  
- **원인:** 학습 데이터와 현장 도메인 차이.
- **해결:** 현장 데이터 수집, 조명/거리/제품 변형 포함, 증강/재학습.

**P2. 문제:** 특정 불량만 계속 놓친다.  
- **원인:** 해당 클래스 데이터 부족, 특징 약함.
- **해결:** 데이터 보강, class weight, 모델/해상도 조정, 결함 크기 맞는 crop.

**P3. 문제:** 라벨링이 일관되지 않다.  
- **원인:** 기준 불명확.
- **해결:** 결함 정의서/예시 이미지/경계 샘플 리뷰.

### 7.2 학습

**P4. 문제:** validation accuracy가 epoch마다 크게 흔들린다.  
- **원인:** 데이터 적음, lr 큼.
- **해결:** lr 감소, 데이터 확장, cross validation 고려, seed 고정.

**P5. 문제:** fine-tuning 후 오히려 성능이 떨어졌다.  
- **원인:** lr 과다, 데이터 부족, 과적합.
- **해결:** 더 작은 lr, 일부 층만 해제, early stopping.

**P6. 문제:** GPU 메모리 부족.  
- **원인:** 큰 배치/모델/입력.
- **해결:** batch 축소, 이미지 축소, MobileNet 사용, AMP.

### 7.3 평가/운영

**P7. 문제:** accuracy만 보고 배포했는데 불량 유출이 발생했다.  
- **원인:** 지표 선택 오류.
- **해결:** recall/F1/불량 클래스 성능 별도 관리, 임계값 조정.

**P8. 문제:** 모델이 배경만 보고 정상으로 판단한다.  
- **원인:** 데이터 편향(shortcut learning).
- **해결:** 배경 다양화, ROI crop, Grad-CAM 점검.

**P9. 문제:** 추론 속도가 느리다.  
- **원인:** 과도한 모델.
- **해결:** 경량 모델, ONNX/TensorRT, 입력 크기 조정.

**P10. 문제:** 신제품이 들어오면 모델이 못 맞춘다.  
- **원인:** 데이터 분포 변화.
- **해결:** 신규 데이터 수집/재학습 파이프라인, 모델 버전관리.

---

## 8. 실습 과제 (당일 제출용)

### 과제 A (기초)
ResNet18을 불러와 마지막 FC를 2클래스로 수정하고 구조를 출력하라.

### 과제 B (응용)
정상/불량(또는 대체 데이터셋)으로 전이학습을 수행하고 accuracy, confusion matrix, F1을 출력하라.

### 과제 C (종합)
오분류 이미지 5장을 분석해 원인을 분류(조명/라벨/경계/배경/기타)하고 개선안을 작성하라.

---

## 9. 다음 시간 예고

**Day 15 — 객체 탐지(Object Detection) & YOLO**
- 분류와 탐지의 차이
- 바운딩박스/IoU/mAP 개념
- YOLO 데이터셋 포맷, 학습/추론/평가 실습
