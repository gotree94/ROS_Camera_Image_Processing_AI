# Day 13 — 딥러닝 · PyTorch 기초

> **3주차 1일차 (모듈 C 시작)** | 총 학습시간 **11시간** (이론 4.5h / 실습 5.5h / 복습·평가 1h)  
> **핵심 목표**: 딥러닝 학습의 핵심 원리(텐서, 모델, 손실함수, 역전파, 옵티마이저)를 이해하고, PyTorch로 이미지 분류 학습 루프를 직접 구현한다.  
> **전제**: Python/NumPy 기초, Day 1~8 이미지 처리, GPU 없어도 CPU로 실습 가능

---

## 0. 오늘의 학습 목표

1. 딥러닝과 전통 머신비전의 차이, 지도학습의 기본 개념을 설명할 수 있다.
2. Tensor, shape, dtype, device(CPU/GPU), gradient의 개념을 설명할 수 있다.
3. 신경망 학습의 흐름(데이터→모델→손실→역전파→업데이트→평가)을 설명할 수 있다.
4. PyTorch로 Dataset/DataLoader/모델/학습 루프를 구성할 수 있다.
5. 과적합(overfitting), train/val/test 분리, 정확도/손실 곡선의 의미를 해석할 수 있다.
6. 간단한 이미지 분류 모델을 학습하고 예측 결과를 확인할 수 있다.

---

## 1. 하루 시간표 (11시간)

| 시간 | 구분 | 주제 |
|---|---|---|
| 09:00–09:40 (0.7h) | 복습/전환 | 모듈 B 요약, 딥러닝 학습 로드맵 |
| 09:40–11:30 (1.8h) | 기초 이론 | 딥러닝 개요, 퍼셉트론/MLP, 손실함수/경사하강/역전파 |
| 11:30–12:30 (1.0h) | 기초 실습 | PyTorch Tensor 기초, autograd |
| 12:30–13:20 | 점심 | |
| 13:20–15:00 (1.7h) | 기초 실습 | Dataset/DataLoader, 간단 분류 모델 학습 |
| 15:00–16:20 (1.3h) | 기초 이론 | 활성화함수, softmax, cross entropy, optimizer |
| 16:20–16:30 | 휴식 | |
| 16:30–18:00 (1.5h) | 심화 이론+예제 | 과적합/정규화, 정규화 입력, 학습률, 실험 관리 |
| 18:00–20:00 (2.0h) | 종합 실습 | MNIST/CIFAR 또는 커스텀 이미지 분류 학습/평가 |
| 20:00–21:00 (1.0h) | 평가/정리 | 기초·심화·실무 문제 풀이 및 해설 |

---

## 2. 기초 이론

### 2.1 딥러닝이란?

딥러닝은 인공신경망(Neural Network)을 여러 층으로 쌓아 데이터로부터 특징과 규칙을 학습하는 방법이다.

#### 전통 비전 vs 딥러닝
| 항목 | 전통 비전 | 딥러닝 |
|---|---|---|
| 특징 | 사람이 설계(HOG, edge, color rule) | 모델이 학습 |
| 데이터 요구 | 적을 수 있음 | 보통 많음 |
| 복잡한 패턴 | 규칙 설계 어려움 | 강함 |
| 설명성 | 상대적으로 높음 | 낮을 수 있음 |
| 디버깅 | 규칙 단위 조정 | 데이터/모델/학습 과정 점검 |

산업 현장에서는 둘을 경쟁 관계로 보지 말고 **적재적소**로 쓴다.
- 규칙이 명확한 치수 측정: 전통 비전
- 복잡한 표면 결함 분류: 딥러닝

### 2.2 지도학습(Supervised Learning)

입력 X와 정답 y를 함께 주고 학습.
- 분류(Classification): 고양이/개, 정상/불량
- 회귀(Regression): 길이, 온도, 점수 예측

비전에서 흔한 문제:
- 이미지 분류: 이미지 1장 -> 클래스 1개
- 객체 탐지: 객체 위치 + 클래스
- 세그멘테이션: 픽셀 단위 클래스

오늘은 분류로 기본기를 익힌다.

### 2.3 신경망의 기본

#### 퍼셉트론/선형 결합
```
y = w1*x1 + w2*x2 + ... + b
```
가중치 w와 편향 b를 학습한다.

#### 다층 신경망(MLP)
입력층 -> 은닉층 -> 출력층
각 층은 선형변환 + 비선형 활성화 함수로 구성.

왜 비선형이 필요한가?
선형층만 여러 개 쌓아도 결국 하나의 선형변환이 된다. 비선형 활성화가 있어야 복잡한 패턴을 표현한다.

### 2.4 학습의 흐름

```
1. 데이터 준비 (입력 X, 정답 y)
2. 모델 예측 (y_hat = model(X))
3. 손실 계산 (loss = loss_fn(y_hat, y))
4. 역전파 (loss.backward())
5. 파라미터 업데이트 (optimizer.step())
6. 반복(epoch)
7. 검증/평가
```

### 2.5 손실함수(Loss)

손실함수는 "얼마나 틀렸는지"를 수치화한다.

| 문제 | 흔한 손실함수 |
|---|---|
| 회귀 | MSELoss |
| 다중 클래스 분류 | CrossEntropyLoss |
| 이진 분류 | BCEWithLogitsLoss |

CrossEntropyLoss는 내부적으로 softmax/log-softmax와 NLL을 결합한 형태(구현 세부는 버전 확인)로, 다중 클래스 분류에 표준적으로 사용된다.

### 2.6 경사하강법과 역전파

- **경사하강법(Gradient Descent)**: 손실이 줄어드는 방향으로 가중치를 조금씩 업데이트
- **학습률(learning rate)**: 한 번에 얼마나 움직일지
- **역전파(Backpropagation)**: 출력 오차를 체인룰로 각 파라미터의 기울기로 전달

```python
optimizer.zero_grad()  # 이전 기울기 초기화
loss.backward()        # 기울기 계산
optimizer.step()       # 가중치 업데이트
```

이 3줄은 PyTorch 학습 루프의 핵심이다.

### 2.7 PyTorch 핵심 객체

| 객체 | 역할 |
|---|---|
| `torch.Tensor` | 데이터/파라미터 배열 |
| `nn.Module` | 모델 정의 |
| `Dataset` | 샘플 1개를 어떻게 읽을지 |
| `DataLoader` | 배치/셔플/병렬 로딩 |
| `optimizer` | SGD/Adam 등 |
| `loss function` | 오차 계산 |

### 2.8 Train/Validation/Test 분리

| 구분 | 용도 |
|---|---|
| Train | 가중치 학습 |
| Validation | 하이퍼파라미터/모델 선택, 과적합 감시 |
| Test | 최종 성능 평가(마지막에 한 번) |

Test를 학습/튜닝에 반복 사용하면 Test에 과적합된다.

---

## 3. 기초 이론을 이해하기 위한 예제 및 실습

### 3.1 Tensor 기초

#### 예제 3-1: 텐서 생성
```python
import torch

a = torch.tensor([1, 2, 3])
b = torch.zeros((2, 3))
c = torch.randn((2, 3))  # 정규분포 난수
print(a.shape, a.dtype)
print(b)
print(c)
```

#### 예제 3-2: 연산/shape
```python
import torch
x = torch.arange(6).reshape(2, 3)
print(x)
print(x + 10)
print(x.sum(dim=1))
```

#### 예제 3-3: device
```python
import torch
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
print(device)
x = torch.randn(2,3).to(device)
print(x.device)
```

### 3.2 Autograd

#### 예제 3-4: 기울기 계산
```python
import torch

x = torch.tensor(2.0, requires_grad=True)
y = x**2 + 3*x
y.backward()
print(x.grad)  # dy/dx = 2x+3 = 7
```
**해설**: PyTorch가 연산 그래프를 기억했다가 backward로 미분값을 계산한다.

### 3.3 간단한 분류 모델

#### 예제 3-5: 모델 정의
```python
import torch.nn as nn

class SimpleMLP(nn.Module):
    def __init__(self):
        super().__init__()
        self.net = nn.Sequential(
            nn.Flatten(),
            nn.Linear(28*28, 128),
            nn.ReLU(),
            nn.Linear(128, 10)
        )

    def forward(self, x):
        return self.net(x)
```

### 3.4 Dataset/DataLoader

#### 예제 3-6: MNIST 로딩
```python
from torchvision import datasets, transforms
from torch.utils.data import DataLoader

transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.1307,), (0.3081,))
])

train_ds = datasets.MNIST(root='data', train=True, download=True, transform=transform)
test_ds  = datasets.MNIST(root='data', train=False, download=True, transform=transform)

train_loader = DataLoader(train_ds, batch_size=64, shuffle=True)
test_loader  = DataLoader(test_ds, batch_size=64, shuffle=False)

x, y = next(iter(train_loader))
print(x.shape, y.shape)  # [64,1,28,28], [64]
```

### 3.5 학습 루프

#### 예제 3-7: 학습/평가
```python
import torch
import torch.nn as nn

device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model = SimpleMLP().to(device)
criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)

def train_one_epoch(loader):
    model.train()
    total_loss, correct, total = 0, 0, 0
    for x, y in loader:
        x, y = x.to(device), y.to(device)
        optimizer.zero_grad()
        out = model(x)
        loss = criterion(out, y)
        loss.backward()
        optimizer.step()
        total_loss += loss.item() * x.size(0)
        correct += (out.argmax(1) == y).sum().item()
        total += x.size(0)
    return total_loss/total, correct/total

def evaluate(loader):
    model.eval()
    total_loss, correct, total = 0, 0, 0
    with torch.no_grad():
        for x, y in loader:
            x, y = x.to(device), y.to(device)
            out = model(x)
            loss = criterion(out, y)
            total_loss += loss.item() * x.size(0)
            correct += (out.argmax(1) == y).sum().item()
            total += x.size(0)
    return total_loss/total, correct/total

for epoch in range(3):
    tr_loss, tr_acc = train_one_epoch(train_loader)
    te_loss, te_acc = evaluate(test_loader)
    print(f'epoch={epoch} train_loss={tr_loss:.4f} train_acc={tr_acc:.4f} test_acc={te_acc:.4f}')
```

### 3.6 예측

#### 예제 3-8: 단일 이미지 예측
```python
import torch

model.eval()
x, y = test_ds[0]
with torch.no_grad():
    logits = model(x.unsqueeze(0).to(device))
    pred = logits.argmax(1).item()
print('pred=', pred, 'label=', y)
```

---

## 4. 심화 이론 및 예제

### 4.1 활성화 함수

| 함수 | 특징 | 주의 |
|---|---|---|
| ReLU | 빠르고 흔함 | 음수 영역 dead neuron |
| Sigmoid | 0~1 출력 | 기울기 소실 가능 |
| Tanh | -1~1 | 기울기 소실 가능 |
| Softmax | 클래스 확률 분포 | 출력층/해석용 |

분류 모델의 출력층은 보통 클래스별 점수(logits)를 내고, `CrossEntropyLoss`에 logits을 전달한다.

### 4.2 과적합(Overfitting)

훈련 데이터에는 매우 잘 맞지만 새 데이터에 못 맞는 현상.

원인:
- 데이터 부족
- 모델이 너무 큼
- 학습 과다
- 데이터 편향

대응:
- 데이터 더 수집
- 데이터 증강(augmentation)
- Dropout/Weight decay
- Early stopping
- 더 단순한 모델

#### 예제 4-1: loss curve 관찰
```python
# epoch별 train/val loss를 리스트에 저장 후 그래프
import matplotlib.pyplot as plt
plt.plot(train_losses, label='train')
plt.plot(val_losses, label='val')
plt.legend(); plt.show()
```
해석: train loss는 계속 감소하는데 val loss가 올라가면 과적합 의심.

### 4.3 학습률(Learning Rate)

- 너무 크면 발산/진동
- 너무 작으면 느리고 local minimum에 머무를 수 있음

실무 시작점:
- Adam: `1e-3` 또는 `1e-4`
- SGD: `0.01` 등(문제/배치에 따라)

### 4.4 정규화(Normalization)

입력 이미지 스케일을 맞추면 학습이 안정적이다.
- `ToTensor()`: [0,255] -> [0,1]
- `Normalize(mean,std)`: 분포 정렬

모델 학습 시 사용한 정규화는 추론 시에도 동일하게 적용해야 한다.

### 4.5 실험 관리 기본

최소한 기록할 것:
- 데이터 버전/개수
- 모델 구조
- 하이퍼파라미터(lr, batch, epoch)
- seed
- train/val/test 성능
- 모델 파일 경로

#### 예제 4-2: 모델 저장/로드
```python
torch.save(model.state_dict(), 'model.pth')

model2 = SimpleMLP().to(device)
model2.load_state_dict(torch.load('model.pth', map_location=device))
model2.eval()
```

### 4.6 산업 데이터에서의 현실

MNIST처럼 깨끗하지 않다.
- 클래스 불균형(불량이 적음)
- 조명/카메라 변경
- 라벨 노이즈
- 미세 결함

따라서 정확도 하나만 보지 말고 confusion matrix, precision/recall/F1을 봐야 한다(Day 14에서 심화).

---

## 5. 이해 확인을 위한 기초 문제

**Q1.** 지도학습에서 필요한 두 가지 핵심 요소는?  
- 정답: 입력 데이터(X)와 정답 레이블(y).

**Q2.** PyTorch에서 `loss.backward()`의 역할은?  
- 정답: 손실을 기준으로 각 파라미터의 기울기(gradient)를 계산한다.

**Q3.** `optimizer.step()`의 역할은?  
- 정답: 계산된 기울기를 사용해 모델 파라미터를 업데이트한다.

**Q4.** `optimizer.zero_grad()`를 매 배치마다 호출하는 이유는?  
- 정답: PyTorch는 기울기를 누적할 수 있으므로 이전 배치 기울기를 지워야 한다.

**Q5.** `CrossEntropyLoss`는 주로 어떤 문제에 쓰는가?  
- 정답: 다중 클래스 분류 문제.

**Q6.** `DataLoader`의 역할 2가지는?  
- 정답: 배치 생성, 셔플, 병렬 로딩, 반복 편의 제공.

**Q7.** train/validation/test를 나누는 이유는?  
- 정답: 학습, 튜닝, 최종 성능 평가를 분리해 일반화 성능을 공정하게 보기 위해.

**Q8.** 과적합(overfitting)이란?  
- 정답: 훈련 데이터 성능은 높지만 새로운 데이터 성능이 낮은 상태.

**Q9.** `model.train()`과 `model.eval()`의 차이는?  
- 정답: 학습/평가 모드 전환. Dropout/BatchNorm 등이 모드에 따라 다르게 동작.

**Q10.** GPU를 사용할 때 텐서/모델에 공통적으로 해야 하는 것은?  
- 정답: 같은 device(예: cuda)로 이동 (`to(device)`).

---

## 6. 심화 이해를 확인하기 위한 문제

**Q1.** 학습률이 너무 클 때/작을 때 각각 어떤 현상이 생기는가?  
- 정답: 너무 크면 loss가 발산하거나 진동. 너무 작으면 학습이 매우 느리고 수렴이 어렵다.

**Q2.** train loss는 계속 줄지만 val loss가 증가한다면 무엇을 의심해야 하는가?  
- 정답: 과적합. 데이터 증강, 정규화, early stopping, 모델 단순화 등을 검토.

**Q3.** `with torch.no_grad()`를 평가/추론에 쓰는 이유는?  
- 정답: 기울기 계산을 비활성화해 메모리와 연산을 줄이고 속도를 높인다.

**Q4.** 정규화(mean/std)를 학습과 추론에서 다르게 적용하면 어떤 문제가 생기는가?  
- 정답: 입력 분포가 달라져 모델 성능이 크게 저하될 수 있다.

**Q5.** 정확도(accuracy)만 보면 안 되는 산업 사례를 설명하시오.  
- 정답: 불량률 1% 데이터에서 전부 정상으로 예측해도 정확도 99%. 하지만 불량 검출 실패(치명적)라서 recall/F1이 필요.

**Q6.** 배치 크기를 크게/작게 할 때의 일반적 영향은?  
- 정답: 크게 하면 안정적이지만 메모리 사용 증가. 작게 하면 노이즈가 있지만 일반화에 도움될 때도 있고 메모리 적게 사용.

**Q7.** `model.eval()`만 호출하고 `no_grad()`를 안 쓰면 어떻게 되는가?  
- 정답: 모드는 평가지만 기울기 계산 그래프는 생성될 수 있어 불필요한 메모리 사용이 생긴다.

**Q8.** 데이터 라벨이 틀린 경우 모델 학습에 어떤 영향이 있는가?  
- 정답: 잘못된 패턴을 학습해 성능 저하/불안정/오검 증가를 유발한다.

**Q9.** MNIST에서 잘 된 모델이 공장 카메라 이미지에서 바로 안 되는 이유는?  
- 정답: 도메인 차이(배경, 조명, 해상도, 클래스, 노이즈)가 크기 때문.

**Q10.** 재현성(reproducibility)을 위해 고정하면 좋은 요소는?  
- 정답: random seed, 데이터 분할, 하이퍼파라미터, 라이브러리 버전, 학습 코드/설정.

---

## 7. 실무에서 많이 사용되는 문제들과 정답

### 7.1 학습/환경

**P1. 문제:** CUDA out of memory.  
- **원인:** 배치/모델/이미지 크기가 GPU 메모리 초과.
- **해결:** batch size 축소, 이미지 크기 축소, 작은 모델, gradient accumulation, mixed precision.

**P2. 문제:** loss가 NaN이 된다.  
- **원인:** 학습률 과다, 잘못된 데이터/라벨, 수치 불안정.
- **해결:** lr 낮추기, 데이터 확인, normalize 확인, gradient clipping.

**P3. 문제:** 학습이 너무 느리다.  
- **원인:** CPU 학습, DataLoader 병목, 큰 이미지.
- **해결:** GPU 사용, num_workers 조정, 캐시/리사이즈, 전처리 최적화.

### 7.2 성능

**P4. 문제:** train 정확도는 높은데 test 정확도가 낮다.  
- **원인:** 과적합.
- **해결:** 증강, 정규화, 데이터 확장, early stopping.

**P5. 문제:** train/test 모두 낮다.  
- **원인:** underfitting, 학습 설정 문제.
- **해결:** 모델 용량 증가, lr 조정, epoch 증가, 데이터/라벨 점검.

**P6. 문제:** 정확도는 높은데 불량을 못 잡는다.  
- **원인:** 클래스 불균형, accuracy 중심 평가.
- **해결:** recall/F1/confusion matrix 사용, class weight, resampling.

### 7.3 데이터/운영

**P7. 문제:** 현장 조명 바뀌니 성능 급락.  
- **원인:** 학습 데이터 분포와 다름.
- **해결:** 다양한 조명 데이터 수집/증강, 전처리 표준화.

**P8. 문제:** 라벨링 기준이 사람마다 다르다.  
- **원인:** 라벨 품질 문제.
- **해결:** 라벨 가이드 문서화, 샘플 리뷰, 이중 검수.

**P9. 문제:** 모델 파일 저장/로드가 안 맞는다.  
- **원인:** 모델 구조 불일치, device 불일치.
- **해결:** 같은 클래스 정의 사용, `map_location` 지정.

**P10. 문제:** 추론 결과가 매번 달라 혼란스럽다.  
- **원인:** dropout train 모드, 랜덤 전처리.
- **해결:** `model.eval()`, 추론 transform 고정.

---

## 8. 실습 과제 (당일 제출용)

### 과제 A (기초)
- PyTorch로 텐서 연산 10개 수행(shape/dtype/device 포함).

### 과제 B (응용)
- MNIST MLP 학습을 실행하고 epoch별 train/test accuracy 기록.

### 과제 C (종합)
- 학습된 모델을 저장/로드 후 테스트 이미지 10개 예측 결과를 시각화하고, 틀린 샘플 2개를 분석하라.

---

## 9. 다음 시간 예고

**Day 14 — CNN & 이미지 분류 전이학습**
- CNN(합성곱/풀링/특징맵) 원리
- ResNet/MobileNet 같은 사전학습 모델 전이학습
- 불량/정상 분류 실습, confusion matrix/F1 평가
