<br/>

###### Top

- [Computer Graphics 기초이론](#computer-graphics-기초이론)
- [Computer Vision 기초이론](#computer-vision-기초이론)
- [가우시안 함수](#가우시안-함수)
- [미분 가능한 렌더링](#미분-가능한-렌더링)
- [렌더링 가속(바운딩 박스)](#렌더링-가속바운딩-박스)
- [가우시안 밀도 조절 (분할,복제,제거)](#가우시안-밀도-조절-분할복제제거)
- [기저 함수와 푸리에 분석, 파동의 중첩에서 이미지 복원까지](#기저-함수와-푸리에-분석-파동의-중첩에서-이미지-복원까지)
- [구면 조화 함수](#구면-조화-함수)
- [EWA스플래팅](#ewa스플래팅)
- [렌더링 파이프라인,알파 합성과 타일 기반 래스터화](#렌더링-파이프라인알파-합성과-타일-기반-래스터화)
- [3DGS전체 과정,학습](#3dgs전체-과정학습)
- [훈련최적화기법](#훈련최적화기법)
  - [Depth Regularization in 3D Gaussian Splatting](#depth-regularization-in-3d-gaussian-splatting)
  - [Fused SSIM](#fused-ssim)
  - [simple knn](#simple-knn)
  - [Sparse Adam Optimizer](#sparse-adamoptimizer)
  - [Evaluation Metrics](#evaluation-metrics)
- [COLMAP, 다중시점 기하학 (Multiview Geometry)](#colmap-다중시점-기하학-multiview-geometry)
- [Project Index](#project-index)
  - [splat-scene-lab](https://github.com/BuMinKyoo/splat-scene-lab)

 
<br/>
<br/>

# Computer Graphics 기초이론
  - 점과 백터
    - 그래픽스에서는 점과 백터의 표현을 달리하며, 점은 이동할수 있고 백터는 이동할수 없다
    - 각각의 동차 좌표 표현
      - 점 : (x,y,z)	-> (x,y,z,1)
      - 벡터 : (x,y,z)	-> (x,y,z,0)

<br/>

  - 이동,회전, 크기 조절 행렬

<br/>

~~~text
// 이동행렬은 아래와 같다
    ⎡ 1  0  0  5 ⎤
T = ⎢ 0  1  0  3 ⎥
    ⎢ 0  0  1  2 ⎥
    ⎣ 0  0  0  1 ⎦

// 좌표 곱하기 예시
⎡ 1  0  0  5 ⎤   ⎡ x ⎤   ⎡ x + 5w ⎤
⎢ 0  1  0  3 ⎥ × ⎢ y ⎥ = ⎢ y + 3w ⎥
⎢ 0  0  1  2 ⎥   ⎢ z ⎥   ⎢ z + 2w ⎥
⎣ 0  0  0  1 ⎦   ⎣ w ⎦   ⎣    w   ⎦


// 회전행렬은 아래와 같다
// 여기는 전부다 오른손 좌표계 사용시의 행렬이라는것을 기억하기
     ⎡ c  -s  0  0 ⎤
Rz = ⎢ s   c  0  0 ⎥
     ⎢ 0   0  1  0 ⎥
     ⎣ 0   0  0  1 ⎦

// 좌표 곱하기 예시
⎡ c  -s  0  0 ⎤   ⎡ x ⎤   ⎡ cx - sy ⎤
⎢ s   c  0  0 ⎥ × ⎢ y ⎥ = ⎢ sx + cy ⎥
⎢ 0   0  1  0 ⎥   ⎢ z ⎥   ⎢    z    ⎥
⎣ 0   0  0  1 ⎦   ⎣ w ⎦   ⎣    w    ⎦

- cosθ = 가로 / 빗변  →  가로 = 빗변 · cosθ
- sinθ = 세로 / 빗변  →  세로 = 빗변 · sinθ
- 빗변이 1이면: 가로 = cosθ, 세로 = sinθ

[ A  B ] [ x ] = [ Ax + By ]  ← 이동된 x좌표 (x')
[ C  D ] [ y ]   [ Cx + Dy ]  ← 이동된 y좌표 (y')

이동된 x좌표 (Ax + By) 구하기
- Ax: x값에 곱해지므로, 가로변(1, 0)이 움직여서 만든 새로운 '가로' 성분
  → 빗변이 1일 때 가로는 cosθ이므로: A = cosθ (Ax = x·cosθ)

- By: y값에 곱해지므로, 세로변(0, 1)이 움직여서 만든 새로운 '가로' 성분
  → 세로변이 기울어지면서 생긴 가로는 sinθ인데, 왼쪽(-) 방향으로 움직이므로: B = -sinθ (By = -y·sinθ)

이동된 y좌표 (Cx + Dy) 구하기
- Cx: x값에 곱해지므로, 가로변(1, 0)이 움직여서 만든 새로운 '세로' 성분
  → 가로변이 들려 올라가면서 생긴 세로는 sinθ이므로: C = sinθ (Cx = x·sinθ)

- Dy: y값에 곱해지므로, 세로변(0, 1)이 움직여서 만든 새로운 '세로' 성분
  → 세로변이 기울어진 후 남은 세로는 cosθ이므로: D = cosθ (Dy = y·cosθ)


// 크기 조절 행렬
    ⎡ sx   0   0  0 ⎤
S = ⎢  0  sy   0  0 ⎥
    ⎢  0   0  sz  0 ⎥
    ⎣  0   0   0  1 ⎦

// 좌표 곱하기 예시
⎡ sx   0   0  0 ⎤   ⎡ x ⎤   ⎡ sx × x ⎤
⎢  0  sy   0  0 ⎥ × ⎢ y ⎥ = ⎢ sy × y ⎥
⎢  0   0  sz  0 ⎥   ⎢ z ⎥   ⎢ sz × z ⎥
⎣  0   0   0  1 ⎦   ⎣ w ⎦   ⎣    w   ⎦


// 이동,회전,크기조절을 동시에
// Z축을 중심으로 θ만큼 회전
// 크기 조절은 (2, 3, 1)배, 이동은 (5, 3, 2)
    ⎡ 2cosθ  -3sinθ  0  5 ⎤
M = ⎢ 2sinθ   3cosθ  0  3 ⎥
    ⎢   0       0    1  2 ⎥
    ⎣   0       0    0  1 ⎦
~~~

<br/>

  - 좌표계와 투영

<br/>

~~~text
카메라 위치: (0, 0, 5)
물체의 한 점: (2, 1, 0)

// 카메라와 월드의 축 방향이 같을 때
카메라 좌표 = 월드 좌표 - 카메라 위치
(2, 1, 0) - (0, 0, 5)
= (2, 1, -5)

    ⎡ 1  0  0   0 ⎤
V = ⎢ 0  1  0   0 ⎥
    ⎢ 0  0  1  -5 ⎥
    ⎣ 0  0  0   1 ⎦

// 월드 좌표 → 카메라 좌표
⎡ 1  0  0   0 ⎤   ⎡ 2 ⎤   ⎡  2 ⎤
⎢ 0  1  0   0 ⎥ × ⎢ 1 ⎥ = ⎢  1 ⎥
⎢ 0  0  1  -5 ⎥   ⎢ 0 ⎥   ⎢ -5 ⎥
⎣ 0  0  0   1 ⎦   ⎣ 1 ⎦   ⎣  1 ⎦

// 단순하게 한마디로 "카메라가 왼쪽으로 1 가면 카메라 입장에서는 물체가 오른쪽으로 1더 멀어짐"

// 회전에서는 카메라가 시계방향으로 회전하면 물체가 반시계방향으로 돌아가는것이됨
// 카메라의 위치·회전을 나타내는 행렬의 역행렬을 물체의 월드 좌표에 곱하면, 카메라 기준으로 표현한 물체의 3D 좌표가 나옴
~~~

<br/>

  - 원근투영행렬
    - 멀리 있는 물체는 작게 보이고 가까이 있는 물체는 크게 보이도록 좌표를 줄여주는 계산

<br/>

~~~text
// 행렬이 이렇게 된다고함, 따로 깊이 보지는 않고 이정도만으로 넘어가자!
⎡ k/a   0   0   0 ⎤   ⎡ x ⎤   ⎡ (k/a)·x ⎤  ← 1행: 가로 위치
⎢  0    k   0   0 ⎥ × ⎢ y ⎥ = ⎢   k·y   ⎥  ← 2행: 전봇대 높이(y)에 줌(k)만 곱함
⎢  0    0   A   B ⎥   ⎢ z ⎥   ⎢  A·z+B  ⎥  ← 3행: Z버퍼(앞뒤 판정용, 크기는 무관)
⎣  0    0  -1   0 ⎦   ⎣ 1 ⎦   ⎣   -z    ⎦  ← 4행: w 자리에 거리(-z)를 복사해 둠!
~~~

<br/>

  - 삼각형 레스터화
    - 무게중심 좌표(Barycentric Coordinates) 를사용한다
    - 삼각형의 꼭짓점을 A, B, C라고 하면, 검사할 점 P를 세 꼭짓점의 가중합으로 표현

<br/>

~~~text
삼각형의 꼭짓점:
A = (0, 0)
B = (4, 0)
C = (0, 4)

검사할 점:
P = (1, 1)

이때 수학적으로
① P = αA + βB + γC
② α + β + γ = 1
이렇게 2가지를 만족한다

(1, 1) = α(0, 0) + β(4, 0) + γ(0, 4)

α(0, 0) = (0, 0)
β(4, 0) = (4β, 0)
γ(0, 4) = (0, 4γ)

(1, 1) = (0, 0) + (4β, 0) + (0, 4γ)
       = (4β, 4γ)

x좌표 비교:
1 = 4β
β = 1/4 = 0.25

y좌표 비교:
1 = 4γ
γ = 1/4 = 0.25

α + β + γ = 1
α + 0.25 + 0.25 = 1
α + 0.5 = 1
α = 0.5

α = 0.5
β = 0.25
γ = 0.25
// 세 가중치가 모두 0 이상이므로 P는 삼각형 안에 있다

// 바깥 점 P = (3, 3) 의 계산
(3, 3) = (4β, 4γ)

β = 3/4 = 0.75
γ = 3/4 = 0.75

α = 1 - β - γ
  = 1 - 0.75 - 0.75
  = -0.5
~~~

<br/>

  - 타원레스터화

<br/>

~~~text
타원:
중심 = (0, 0)
가로 반지름 = 2
세로 반지름 = 1

검사할 점:
P = (1, 0.5)

// 이 타원은 반지름 1인 원을 가로로 두 배 늘려서 만든 것임. 따라서 가로를 절반으로 줄이면 다시 원이 된다

                  x좌표를 2로 나눔
타원 ───────────────────────────→ 반지름 1인 원

점 P도 같은 변환 적용:
(1, 0.5) ──────────────────────→ (0.5, 0.5)
                                      ↑
                              변환된 점 P'

// 이제 변환된 점 (0.5, 0.5)가 원 안에 있는지 검사하면된다

x'² + y'²
= 0.5² + 0.5²
= 0.25 + 0.25
= 0.5

0.5 ≤ 1이므로 원 안에 있음
→ 점 P가 타원 안에 있음

// 여기서 x좌표를 2로 나누는 작업이 바로 역변환
⎡ 0.5  0  0 ⎤   ⎡  1  ⎤   ⎡ 0.5 ⎤
⎢  0   1  0 ⎥ × ⎢ 0.5 ⎥ = ⎢ 0.5 ⎥
⎣  0   0  1 ⎦   ⎣  1  ⎦   ⎣  1  ⎦
~~~

###### [Computer Graphics 기초이론](#computer-graphics-기초이론)
###### [Top](#top)


<br/>
<br/>

# Computer Vision 기초이론
  - 렌즈 왜곡
    - 카메라 렌즈를 통과하면서 실제 직선이 휘어져 보이는 현상입니다. 이상적인 핀홀 카메라 모델과 실제 광학 렌즈 사이의 오차 때문에 발생
  - 특징 추출
    - 이미지 전체 픽셀을 그대로 쓰지 않고, 다른 시점이나 조명 변화에서도 잘 변하지 않고 식별하기 쉬운 핵심 지점(키포인트)과 묘사자(디스크립터)를 찾아내는 과정
  - 삼각 측량
    - 서로 다른 두 위치(또는 두 시점의 카메라)에서 바라본 동일한 3D 점의 2D 투영 좌표와 카메라 위치·자세를 알고 있을 때, 그 3D 점의 실제 공간 좌표 $(X, Y, Z)$를 계산하는 기법

<br/>

  - 위의 3가지에 대해서는 우선 깊이 보지 않고, 간단한 개념만 다루고 이해만 하고 넘어간다

###### [Computer Vision 기초이론](#computer-vision-기초이론)
###### [Top](#top)

<br/>
<br/>

# 가우시안 함수
  - 가우시안 함수란
    - 가우시안 함수는 중심에서 값이 가장 크고, 중심에서 멀어질수록 0에 가까워지는 함수다. 1차원에서는 종 모양이고, 2차원에서는 같은 값을 갖는 점들을 이으면 원이나 타원이 된다.
  - Gaussian Splatting에서 왜 사용하는가?
    - 가우시안을 쓰면 하나의 스플랫이 주변 픽셀에 얼마나 기여하는지 부드러운 가중치로 표현할 수 있다. 중심 주변에는 색과 불투명도가 강하게 반영되고, 가장자리로 갈수록 기여도가 작아진다.

<br/>

  - 최종계산식

~~~text
// 최종 계산식

화면의 픽셀 위치를 x, 스플랫의 중심을 mu라고 하면 해당 픽셀의 가중치는 다음과 같다.

d = x - mu
G(x) = exp(-0.5 * d^T * Sigma^(-1) * d)

d         중심에서 픽셀까지의 좌표 차이
d^T       d의 전치
Sigma^(-1)  공분산 행렬 Sigma의 역행렬
G(x)      픽셀 x에서 스플랫의 가중치
~~~

<br/>

  - 코드 계산

```python
# 픽셀 좌표에서 가우시안의 중심을 뺀다.
translated = np.stack([x_flat - mu_x, y_flat - mu_y], axis=1)

# 스케일 행렬 S와 회전 행렬 R로 공분산을 만든다.
Sigma = R @ S @ S.T @ R.T
Sigma_inv = np.linalg.inv(Sigma)

# 모든 픽셀의 지수를 계산하고 가중치로 변환한다.
power = -0.5 * np.einsum('ij,jk,ik->i', translated, Sigma_inv, translated)
gaussian_value = np.exp(power).reshape(x.shape)
```

###### [가우시안 함수](#가우시안-함수)
###### [Top](#top)

<br/>
<br/>

# 미분 가능한 렌더링
  - 현실 장면을 컴퓨터 그래픽으로 재현하려면, 사진을 보고 어떤 위치에 어떤 모양과 색이 있어야 그 이미지가 나오는지 추정해야 한다
  - PyTorch로 장면의 파라미터를 직접 조정하면서 목표 이미지에 가까워지도록 학습한다
  - 여러가지 도형 모두(원, 타원, 삼각형 등) 장면을 표현하는 데 쓸 수 있다. 어떤 요소를 쓰느냐에 따라 표현할 수 있는 모양, 학습에 쓸 수 있는 기울기, 렌더링 비용이 달라진다

<br/>

  - 순방향 렌더링
    - 위치와 색 같은 장면 설정을 받아 이미지를 그리는 과정
  - 역방향 렌더링
    - 목표 이미지가 주어졌을 때, 비슷한 이미지를 만드는 장면 설정을 찾는 과정
      - 1. 현재 설정으로 이미지를 그린다.
      - 2. 그린 이미지와 목표 이미지의 차이를 구한다.
      - 3. 차이가 줄어드는 방향으로 설정을 업데이트한다.

<br/>

  - 삼각형으로 삼각형 맞추기
    - 위치가 조금 틀린 흰 삼각형에서 시작.
    - 목표는 검은 배경 위에 그려진 RGB 삼각형.
    - 학습하는 값은 **꼭짓점 3개의 위치와 각 꼭짓점의 색**.
    - 목표 삼각형과, 학습하고 있는 삼각형을 mse로 해서 LOSS를 비교한다

<br/>

  - 타겟 삼각형 그리기

~~~python
import numpy as np
import matplotlib.pyplot as plt
import torch
from matplotlib.animation import FuncAnimation, FFMpegWriter
from IPython.display import Video

# Figure defaults (keeps visuals readable and consistent)
plt.rcParams["figure.dpi"] = 120
plt.rcParams["savefig.dpi"] = 120

def make_pixel_grid(H, W, device='cpu'):
    # Pixel centers in normalized device coords [-1, 1] with y pointing up
    xs = (torch.arange(W, device=device) + 0.5) / W * 2 - 1
    ys = (torch.arange(H, device=device) + 0.5) / H * 2 - 1
    Y, X = torch.meshgrid(ys, xs, indexing='ij')
    Y = torch.flip(Y, dims=[0])  # flip so first row is +1 (top) for nicer plotting consistency
    P = torch.stack([X, Y], dim=-1)  # (H, W, 2)
    return P

def edge_function(a, b, p):
    # Signed area (2D cross) of (b-a) x (p-a)
    return (b[..., 0] - a[..., 0]) * (p[..., 1] - a[..., 1]) - (b[..., 1] - a[..., 1]) * (p[..., 0] - a[..., 0])

def barycentric_weights(v0, v1, v2, p):
    # Works for any p; weights sum to 1 for points in the triangle plane
    area = edge_function(v0, v1, v2)
    # Avoid divide-by-zero (degenerate triangles)
    area = torch.where(torch.abs(area) < 1e-12, torch.tensor(1e-12, device=area.device), area)
    w0 = edge_function(v1, v2, p) / area
    w1 = edge_function(v2, v0, p) / area
    w2 = edge_function(v0, v1, p) / area
    return w0, w1, w2

def render_triangle_hard(H, W, verts, colors, background=(0.0, 0.0, 0.0)):
    """Hard-edge triangle rasterizer (non-smooth).
    verts: (3,2) in [-1,1] NDC; colors: (3,3) in [0,1].
    """
    device = verts.device
    P = make_pixel_grid(H, W, device=device)
    v0, v1, v2 = verts[0], verts[1], verts[2]
    # Ensure consistent orientation by using area sign for inside test
    area = edge_function(v0, v1, v2)
    s = 1.0 if area >= 0 else -1.0
    e0 = s * edge_function(v0, v1, P)
    e1 = s * edge_function(v1, v2, P)
    e2 = s * edge_function(v2, v0, P)
    inside = (e0 >= 0) & (e1 >= 0) & (e2 >= 0)
    w0, w1, w2 = barycentric_weights(v0, v1, v2, P)
    rgb = (w0[..., None] * colors[0] + w1[..., None] * colors[1] + w2[..., None] * colors[2])
    rgb = torch.clamp(rgb, 0.0, 1.0)
    img = torch.zeros((H, W, 3), device=device, dtype=verts.dtype)
    img[...] = torch.tensor(background, device=device, dtype=verts.dtype)
    img[inside] = rgb[inside]
    return img

def show_images(images, titles, figsize=None, vmin=0.0, vmax=1.0):
    n = len(images)
    if figsize is None:
        # Default: compact but readable; scales with number of panels
        figsize = (3.6 * n, 3.6)
    fig, axes = plt.subplots(1, n, figsize=figsize)
    if n == 1:
        axes = [axes]
    for ax, im, title in zip(axes, images, titles):
        # Convert to numpy for display if tensor
        if torch.is_tensor(im):
            im = im.detach().cpu().numpy()
        ax.imshow(im, vmin=vmin, vmax=vmax, interpolation="nearest")
        ax.set_title(title)
        ax.axis('off')
    plt.tight_layout()
    plt.show()

def show_image_grid(images, titles, cols=4, cell_size=3.2, vmin=0.0, vmax=1.0):
    n = len(images)
    cols = int(max(1, cols))
    rows = int(np.ceil(n / cols))
    fig, axes = plt.subplots(rows, cols, figsize=(cell_size * cols, cell_size * rows))
    axes = np.array(axes).reshape(rows, cols)
    for i in range(rows * cols):
        r, c = divmod(i, cols)
        ax = axes[r, c]
        if i < n:
            im = images[i]
            # Convert to numpy for display if tensor
            if torch.is_tensor(im):
                im = im.detach().cpu().numpy()
            ax.imshow(im, vmin=vmin, vmax=vmax, interpolation="nearest")
            ax.set_title(titles[i])
        ax.axis('off')
    plt.tight_layout()
    plt.show()

def diff_image(a, b):
    # pixel-wise absolute difference (RGB) and a grayscale magnitude view
    d = torch.abs(a - b)
    mag = torch.clamp(torch.norm(d, dim=-1, keepdim=True) / np.sqrt(3.0), 0.0, 1.0)
    return d, mag.repeat(1, 1, 3)

def save_training_video(frames, filename, fps=30, title="Training Progress"):
    """Save list of image frames as MP4 video."""
    if len(frames) == 0:
        print(f"No frames to save for {filename}")
        return
    
    fig, ax = plt.subplots(figsize=(6, 6))
    ax.set_title(title)
    ax.axis('off')
    
    # Initialize with first frame
    im_display = ax.imshow(frames[0], vmin=0.0, vmax=1.0, interpolation="nearest")
    text = ax.text(0.5, -0.05, f"Iteration: 0", transform=ax.transAxes, 
                   ha='center', fontsize=12)
    
    def update(frame_idx):
        im_display.set_array(frames[frame_idx])
        text.set_text(f"Iteration: {frame_idx}")
        return [im_display, text]
    
    anim = FuncAnimation(fig, update, frames=len(frames), interval=1000/fps, blit=True)
    
    # Save as MP4
    writer = FFMpegWriter(fps=fps, bitrate=1800)
    anim.save(filename, writer=writer)
    plt.close(fig)
    print(f"Video saved to {filename}")
~~~

<br/>

  - 삼각형 학습(아마 잘 안됨)

~~~python
# Optimization with PyTorch (hard-edge version)
# Create trainable parameters
verts_hard = verts_init.clone().detach().requires_grad_(True) # True/False 바꿔보세요
colors_hard = colors_init.clone().detach().requires_grad_(True)


# Use Adam optimizer for simpler, more stable training
optimizer_hard = torch.optim.Adam([verts_hard, colors_hard], lr=0.01)

history_hard = []
snapshots_hard = []  # list of (iter, verts, colors)
snapshot_schedule_hard = {0, 1, 2, 5, 10, 20, 40, 80, 100, 140, 160, 200}

# Video frames - capture every N iterations to keep video size reasonable
video_frames_hard = []
video_sample_rate = 1  # capture every 1 iterations

# Snapshot initial state
snapshots_hard.append((0, verts_hard.detach().clone(), colors_hard.detach().clone()))
# Add initial frame for video
initial_img = render_triangle_hard(H, W, verts_hard, colors_hard).detach().cpu().numpy()
video_frames_hard.append(initial_img)

max_iters_hard = 200
for it in range(max_iters_hard):
    optimizer_hard.zero_grad()
    
    # Clamp values to valid ranges (vertices and colors)
    with torch.no_grad():
        verts_hard.clamp_(-1.2, 1.2)
        colors_hard.clamp_(0.0, 1.0)
    
    # Render and compute loss
    img = render_triangle_hard(H, W, verts_hard, colors_hard)
    loss = torch.mean((img - img_target) ** 2)
    
    # Backward pass (NOTE: hard edges have zero/undefined gradients at discontinuities)
    loss.backward()
    optimizer_hard.step()
    
    # Record history
    history_hard.append(loss.item())
    
    # Take snapshots
    if (it + 1) in snapshot_schedule_hard:
        snapshots_hard.append((it + 1, verts_hard.detach().clone(), colors_hard.detach().clone()))
    
    # Capture video frames
    if (it + 1) % video_sample_rate == 0:
        frame = render_triangle_hard(H, W, verts_hard, colors_hard).detach().cpu().numpy()
        video_frames_hard.append(frame)

# Add final frame
final_frame = render_triangle_hard(H, W, verts_hard, colors_hard).detach().cpu().numpy()
video_frames_hard.append(final_frame)

# Save video
print(f"Creating video with {len(video_frames_hard)} frames...")
save_training_video(video_frames_hard, "hard_edge_training.mp4", fps=30, 
                   title="Hard-Edge Triangle Optimization")

# Display video
Video("hard_edge_training.mp4", embed=True, width=600)

# Final render
img_trained_hard = render_triangle_hard(H, W, verts_hard, colors_hard)

# Required: pixel-wise difference between target and trained
d_rgb_t, d_mag_t = diff_image(img_target, img_trained_hard)
show_images(
    [img_target, img_init_hard, img_trained_hard, d_mag_t],
    ["Target", "Initial", "Trained (hard)", "|Target - Trained|"],
    figsize=(16, 4)
 )

# Intermediate results during training (hard edges often jump / stall)
seen = set()
snapshots_hard_unique = []
for it, v, c in snapshots_hard:
    if it not in seen:
        snapshots_hard_unique.append((it, v, c))
        seen.add(it)
snapshots_hard_unique.sort(key=lambda t: t[0])

snap_imgs = []
snap_titles = []
for it, v, c in snapshots_hard_unique:
    snap_imgs.append(render_triangle_hard(H, W, v, c))
    snap_titles.append(f"iter {it}")
show_image_grid(snap_imgs, snap_titles, cols=4, cell_size=3.0)

plt.figure(figsize=(6, 3))
plt.plot(history_hard)
plt.title("Hard-edge optimization loss (often jagged / stuck)")
plt.xlabel("Iteration")
plt.ylabel("MSE")
plt.grid(True)
plt.show()

print("Hard-edge final loss:", history_hard[-1])
print("Hard-edge verts:\n", verts_hard.detach().numpy())
print("Hard-edge colors:\n", colors_hard.detach().numpy())
~~~

<br/>

  - 가우시안 스플랫으로 맞추기
    - 스플랫 하나는 중심에서 영향이 가장 크고, 멀어질수록 영향이 부드럽게 줄어드는 타원형 요소
    - 스플랫마다 다음 값을 학습
      - 중심 위치 `mu`
      - 두 방향의 크기 `sigma_x`, `sigma_y`
      - 회전 각도
      - 불투명도
      - RGB 색

<br/>

  - 가우시안 스플랫 그리기

~~~python
import numpy as np
import matplotlib.pyplot as plt
import torch
from matplotlib.animation import FuncAnimation, FFMpegWriter
from IPython.display import Video

# Figure defaults
plt.rcParams["figure.dpi"] = 120
plt.rcParams["savefig.dpi"] = 120

def make_pixel_grid(H, W, device='cpu'):
    """Create pixel centers in normalized device coords [-1, 1] with y pointing up"""
    xs = (torch.arange(W, device=device) + 0.5) / W * 2 - 1
    ys = (torch.arange(H, device=device) + 0.5) / H * 2 - 1
    Y, X = torch.meshgrid(ys, xs, indexing='ij')
    Y = torch.flip(Y, dims=[0])
    P = torch.stack([X, Y], dim=-1)  # (H, W, 2)
    return P

def render_gaussians_2d(H, W, mus, sigmas, thetas, opacities, rgbs):
    """Render multiple 2D Gaussian splats using full covariance matrices.
    
    Args:
        H, W: image dimensions
        mus: (N, 2) center positions μ
        sigmas: (N, 2) scale parameters σ
        thetas: (N,) rotation angles θ in radians
        opacities: (N,) opacity scalars α in [0, 1]
        rgbs: (N, 3) RGB color vectors
    
    Returns:
        img: (H, W, 3) rendered image
    
    Full covariance formulation: I(p) = Σ(i=1 to N) α_i * rgb_i * f_i(p; μ_i, Σ_i)
    where f_i uses 2×2 covariance matrix with rotation.
    """
    device = mus.device
    P = make_pixel_grid(H, W, device=device)  # (H, W, 2)
    
    img = torch.zeros((H, W, 3), device=device, dtype=mus.dtype)
        
    # Additive blending: sum all Gaussian contributions
    for i in range(len(mus)):
        mu = mus[i]
        sigma = sigmas[i]
        theta = thetas[i]
        opacity = opacities[i]
        rgb = rgbs[i]
        
        # Build inverse covariance matrix inline (formerly build_sigma_inv)
        cos_theta = torch.cos(theta)
        sin_theta = torch.sin(theta)
        rotation = torch.stack((
            torch.stack((cos_theta, -sin_theta)),
            torch.stack((sin_theta, cos_theta)),
        ))
        inv_scale_sq = sigma.reciprocal().square()
        sigma_inv = rotation @ torch.diag(inv_scale_sq) @ rotation.T
        
        # Compute Gaussian function f_i(p) with full covariance
        offsets = P - mu
        power = -0.5 * torch.einsum(
            "...i,ij,...j->...", offsets, sigma_inv, offsets
        )
        gaussian = torch.exp(power)

        # Accumulate: I(p) += α_i * rgb_i * f_i(p)
        img = img + opacity * gaussian[..., None] * rgb
    
    img = torch.clamp(img, 0.0, 1.0)
    return img

def show_images(images, titles, figsize=None, vmin=0.0, vmax=1.0):
    n = len(images)
    if figsize is None:
        figsize = (3.6 * n, 3.6)
    fig, axes = plt.subplots(1, n, figsize=figsize)
    if n == 1:
        axes = [axes]
    for ax, im, title in zip(axes, images, titles):
        if torch.is_tensor(im):
            im = im.detach().cpu().numpy()
        ax.imshow(im, vmin=vmin, vmax=vmax, interpolation="nearest")
        ax.set_title(title)
        ax.axis('off')
    plt.tight_layout()
    plt.show()

def show_image_grid(images, titles, cols=4, cell_size=3.2, vmin=0.0, vmax=1.0):
    n = len(images)
    cols = int(max(1, cols))
    rows = int(np.ceil(n / cols))
    fig, axes = plt.subplots(rows, cols, figsize=(cell_size * cols, cell_size * rows))
    axes = np.array(axes).reshape(rows, cols)
    for i in range(rows * cols):
        r, c = divmod(i, cols)
        ax = axes[r, c]
        if i < n:
            im = images[i]
            if torch.is_tensor(im):
                im = im.detach().cpu().numpy()
            ax.imshow(im, vmin=vmin, vmax=vmax, interpolation="nearest")
            ax.set_title(titles[i])
        ax.axis('off')
    plt.tight_layout()
    plt.show()

def diff_image(a, b):
    """Compute pixel-wise absolute difference"""
    d = torch.abs(a - b)
    mag = torch.clamp(torch.norm(d, dim=-1, keepdim=True) / np.sqrt(3.0), 0.0, 1.0)
    return d, mag.repeat(1, 1, 3)

def save_training_video(frames, filename, fps=30, title="Training Progress"):
    """Save list of image frames as MP4 video."""
    if len(frames) == 0:
        print(f"No frames to save for {filename}")
        return
    
    fig, ax = plt.subplots(figsize=(6, 6))
    ax.set_title(title)
    ax.axis('off')
    
    im_display = ax.imshow(frames[0], vmin=0.0, vmax=1.0, interpolation="nearest")
    text = ax.text(0.5, -0.05, f"Iteration: 0", transform=ax.transAxes, 
                   ha='center', fontsize=12)
    
    def update(frame_idx):
        im_display.set_array(frames[frame_idx])
        text.set_text(f"Iteration: {frame_idx}")
        return [im_display, text]
    
    anim = FuncAnimation(fig, update, frames=len(frames), interval=1000/fps, blit=True)
    writer = FFMpegWriter(fps=fps, bitrate=1800)
    anim.save(filename, writer=writer)

    plt.close(fig)    
    print(f"Video saved to {filename}")

def draw_gaussian_ellipses(ax, mus, sigmas, thetas, color='yellow', label='Gaussians', 
                          sigma_scale=3.0, show_centers=True, alpha=0.7, linewidth=2):
    """Draw nσ ellipse boundaries for Gaussian parameters.
    
    Args:
        ax: matplotlib axis to draw on
        mus: (N, 2) center positions μ (or (2,) for single Gaussian)
        sigmas: (N, 2) scale parameters σ (or (2,) for single Gaussian)
        thetas: (N,) rotation angles θ in radians (or scalar for single Gaussian)
        color: edge color for ellipses and center markers
        label: legend label (only applied to first element)
        sigma_scale: multiplier for ellipse size (default 3.0 for 3σ boundary)
        show_centers: whether to draw center markers
        alpha: transparency of ellipses
        linewidth: line width of ellipse boundaries
    
    The 3σ boundary represents where ~99% of the Gaussian's mass is contained,
    effectively showing the Gaussian's "support" in the image.
    """
    from matplotlib.patches import Ellipse
    
    # Convert to numpy if needed
    if torch.is_tensor(mus):
        mus = mus.detach().cpu().numpy()
    if torch.is_tensor(sigmas):
        sigmas = sigmas.detach().cpu().numpy()
    if torch.is_tensor(thetas):
        thetas = thetas.detach().cpu().numpy()
    
    # Handle single Gaussian (1, 2) or (2,) shape
    if mus.ndim == 2 and mus.shape[0] == 1:
        mus = mus[0]
        sigmas = sigmas[0]
        thetas = thetas[0:1]
    
    # Ensure arrays are 2D for iteration
    if mus.ndim == 1:
        mus = mus.reshape(1, -1)
        sigmas = sigmas.reshape(1, -1)
        thetas = np.atleast_1d(thetas)
    
    # Draw centers if requested
    if show_centers:
        ax.scatter(mus[:, 0], mus[:, 1], c=color, s=80, marker='x', 
                  linewidths=2, label=label if label else None, zorder=100)
    
    # Draw ellipses
    for i in range(len(mus)):
        ellipse = Ellipse(
            (mus[i, 0], mus[i, 1]),
            width=sigmas[i, 0] * sigma_scale,
            height=sigmas[i, 1] * sigma_scale,
            angle=np.degrees(thetas[i]),
            edgecolor=color,
            facecolor='none',
            linewidth=linewidth,
            alpha=alpha,
            label=label if (i == 0 and not show_centers) else None,
            zorder=99
        )
        ax.add_patch(ellipse)
~~~

<br/>

~~~python
# Scene setup
H, W = 96, 96

# Target: a single rotated Gaussian with purple color
# Use batched format (1, k) for consistency with render_gaussians_2d
target_mu = torch.tensor([[0.2, 0.1]], dtype=torch.float32)  # (1, 2)
target_sigma = torch.tensor([[0.35, 0.25]], dtype=torch.float32)  # (1, 2)
target_theta = torch.tensor([0.6], dtype=torch.float32)  # (1,) ~34 degrees rotation
target_opacity = torch.tensor([0.95], dtype=torch.float32)  # (1,) opacity
target_rgb = torch.tensor([[0.8, 0.3, 0.9]], dtype=torch.float32)  # (1, 3) Purple RGB

img_target_g = render_gaussians_2d(H, W, target_mu, target_sigma, target_theta, target_opacity, target_rgb)

# Visualize with and without ellipse boundary
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(10, 5))

# Left: plain target image
ax1.imshow(img_target_g.detach().cpu().numpy(), interpolation="nearest")
ax1.set_title("Target Gaussian (rotated)")
ax1.axis('off')

# Right: target with ellipse boundary
ax2.imshow(img_target_g.detach().cpu().numpy(), extent=[-1, 1, -1, 1], origin='upper', interpolation="nearest")
draw_gaussian_ellipses(ax2, target_mu, target_sigma, target_theta, 
                       color='yellow', label='Center', alpha=0.9)
ax2.set_xlim(-1, 1)
ax2.set_ylim(-1, 1)
ax2.set_aspect('equal')
ax2.set_title('Target with Ellipse Boundary (1.5σ)')
ax2.legend()
ax2.grid(True, alpha=0.3)

plt.tight_layout()
plt.show()
~~~

  - 학습하기
    - 가우시안 스플릿 하나에서 하나로 맞추기

~~~python
# Optimization with PyTorch - now with separate opacity and RGB!
mu_param = init_mu.clone().detach().requires_grad_(True)
sigma_param = init_sigma.clone().detach().requires_grad_(True)
theta_param = init_theta.clone().detach().requires_grad_(True)
opacity_param = init_opacity.clone().detach().requires_grad_(True)
rgb_param = init_rgb.clone().detach().requires_grad_(True)

optimizer_g = torch.optim.Adam([mu_param, sigma_param, theta_param, opacity_param, rgb_param], lr=0.01)

history_g = []
snapshots_g = []
snapshot_schedule_g = {0, 1, 2, 5, 10, 20, 40, 60, 100, 150, 200, 250}

# Video frames
video_frames_g = []
video_sample_rate = 2

# Snapshot initial state
snapshots_g.append((0, mu_param.detach().clone(), sigma_param.detach().clone(),
                    theta_param.detach().clone(), opacity_param.detach().clone(), rgb_param.detach().clone()))
video_frames_g.append(img_init_g.detach().cpu().numpy())

max_iters_g = 250
for it in range(max_iters_g):
    optimizer_g.zero_grad()
    
    # Clamp parameters to valid ranges
    with torch.no_grad():
        mu_param.clamp_(-1.0, 1.0)
        sigma_param.clamp_(0.01, 2.0)
        opacity_param.clamp_(0.0, 1.0)
        rgb_param.clamp_(0.0, 1.0)
        # No clamping for theta - let it rotate freely
    
    # Render and compute loss
    img = render_gaussians_2d(H, W, mu_param, sigma_param, theta_param, opacity_param, rgb_param)
    loss = torch.mean((img - img_target_g) ** 2)
    
    # Backward pass
    loss.backward()
    optimizer_g.step()
    
    # Record history
    history_g.append(loss.item())
    
    # Take snapshots
    if (it + 1) in snapshot_schedule_g:
        snapshots_g.append((it + 1, mu_param.detach().clone(), sigma_param.detach().clone(),
                           theta_param.detach().clone(), opacity_param.detach().clone(), rgb_param.detach().clone()))
    
    # Capture video frames
    if (it + 1) % video_sample_rate == 0:
        frame = render_gaussians_2d(H, W, mu_param, sigma_param, theta_param, opacity_param, rgb_param).detach().cpu().numpy()
        video_frames_g.append(frame)

# Add final frame
final_frame = render_gaussians_2d(H, W, mu_param, sigma_param, theta_param, opacity_param, rgb_param).detach().cpu().numpy()
video_frames_g.append(final_frame)

print(f"Final loss: {history_g[-1]:.6f}")
print(f"Final mu: {mu_param.detach().numpy()}")
print(f"Final sigma: {sigma_param.detach().numpy()}")
print(f"Final theta: {theta_param.detach().numpy()[0]:.4f} rad ({np.degrees(theta_param.detach().numpy()[0]):.1f}°)")
print(f"Final opacity: {opacity_param.detach().numpy()}")
print(f"Final RGB: {rgb_param.detach().numpy()}")
~~~

<br/>

  - 삼각형을 스플릿으로 맞추는 학습하기

~~~python
// 삼각형 그리기
# Helper function for triangle rendering (from 0202)
def edge_function(a, b, p):
    return (b[..., 0] - a[..., 0]) * (p[..., 1] - a[..., 1]) - (b[..., 1] - a[..., 1]) * (p[..., 0] - a[..., 0])

def barycentric_weights(v0, v1, v2, p):
    area = edge_function(v0, v1, v2)
    area = torch.where(torch.abs(area) < 1e-12, torch.tensor(1e-12, device=area.device), area)
    w0 = edge_function(v1, v2, p) / area
    w1 = edge_function(v2, v0, p) / area
    w2 = edge_function(v0, v1, p) / area
    return w0, w1, w2

def render_triangle_hard(H, W, verts, colors, background=(0.0, 0.0, 0.0)):
    """Hard-edge triangle rasterizer."""
    device = verts.device
    P = make_pixel_grid(H, W, device=device)
    v0, v1, v2 = verts[0], verts[1], verts[2]
    area = edge_function(v0, v1, v2)
    s = 1.0 if area >= 0 else -1.0
    e0 = s * edge_function(v0, v1, P)
    e1 = s * edge_function(v1, v2, P)
    e2 = s * edge_function(v2, v0, P)
    inside = (e0 >= 0) & (e1 >= 0) & (e2 >= 0)
    w0, w1, w2 = barycentric_weights(v0, v1, v2, P)
    rgb = (w0[..., None] * colors[0] + w1[..., None] * colors[1] + w2[..., None] * colors[2])
    rgb = torch.clamp(rgb, 0.0, 1.0)
    img = torch.zeros((H, W, 3), device=device, dtype=verts.dtype)
    img[...] = torch.tensor(background, device=device, dtype=verts.dtype)
    img[inside] = rgb[inside]
    return img




// 삼각형 표출
# Create target triangle
verts_target = torch.tensor([
    [-0.65, -0.55],
    [ 0.90, -0.20],
    [-0.05,  0.75],
], dtype=torch.float32)

colors_target = torch.tensor([
    [1.0, 0.0, 0.0],  # Red
    [0.0, 1.0, 0.0],  # Green
    [0.0, 0.0, 1.0],  # Blue
], dtype=torch.float32)

img_target_tri = render_triangle_hard(H, W, verts_target, colors_target)
show_images([img_target_tri], ["Target Triangle (RGB)"])





// 가우시안 24개
# Initialize multiple random Gaussians to fit the triangle
num_gaussians = 24  # Use multiple Gaussians to approximate the triangle

# Random initialization
torch.manual_seed(42)
init_mus = torch.randn(num_gaussians, 2) * 0.5
init_sigmas = torch.rand(num_gaussians, 2) * 0.2 + 0.1  # Random sizes
init_thetas = torch.rand(num_gaussians) * 2 * np.pi  # Random rotations [0, 2π]
init_opacities = torch.rand(num_gaussians) * 0.5 + 0.3  # Random opacities [0.3, 0.8]
init_rgbs = torch.rand(num_gaussians, 3) * 0.6 + 0.2  # Random RGB colors

img_init_tri = render_gaussians_2d(H, W, init_mus, init_sigmas, init_thetas, init_opacities, init_rgbs)
d_rgb_tri, d_mag_tri = diff_image(img_init_tri, img_target_tri)
show_images(
    [img_target_tri, img_init_tri, d_mag_tri],
    ["Target Triangle", f"Initial ({num_gaussians} Gaussians)", "|Target - Initial|"],
    figsize=(12, 4)
)





// 학습하기
# Optimize multiple Gaussians to fit the triangle - now with rotation!
mus_param = init_mus.clone().detach().requires_grad_(True)
sigmas_param = init_sigmas.clone().detach().requires_grad_(True)
thetas_param = init_thetas.clone().detach().requires_grad_(True)
opacities_param = init_opacities.clone().detach().requires_grad_(True)
rgbs_param = init_rgbs.clone().detach().requires_grad_(True)

optimizer_tri = torch.optim.Adam([mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param], lr=0.01)

history_tri = []
snapshots_tri = []
snapshot_schedule_tri = {0, 1, 2, 5, 10, 20, 40, 80, 120, 160, 200, 250, 300, 350}

# Video frames
video_frames_tri = []
video_sample_rate = 3

# Snapshot initial state
snapshots_tri.append((0, mus_param.detach().clone(), sigmas_param.detach().clone(),
                     thetas_param.detach().clone(), opacities_param.detach().clone(), rgbs_param.detach().clone()))
video_frames_tri.append(img_init_tri.detach().cpu().numpy())

max_iters_tri = 350
print(f"Optimizing {num_gaussians} Gaussians (with rotation) to fit triangle...")
for it in range(max_iters_tri):
    optimizer_tri.zero_grad()
    
    # Clamp parameters to valid ranges
    with torch.no_grad():
        mus_param.clamp_(-1.5, 1.5)
        sigmas_param.clamp_(0.01, 1.0)
        opacities_param.clamp_(0.0, 1.0)
        rgbs_param.clamp_(0.0, 1.0)
        # No clamping for thetas - let them rotate freely
    
    # Render all Gaussians and compute loss
    img = render_gaussians_2d(H, W, mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param)
    loss = torch.mean((img - img_target_tri) ** 2)
    
    # Backward pass
    loss.backward()
    optimizer_tri.step()
    
    # Record history
    history_tri.append(loss.item())
    
    # Take snapshots
    if (it + 1) in snapshot_schedule_tri:
        snapshots_tri.append((it + 1, mus_param.detach().clone(), sigmas_param.detach().clone(),
                             thetas_param.detach().clone(), opacities_param.detach().clone(), rgbs_param.detach().clone()))
    
    # Capture video frames
    if (it + 1) % video_sample_rate == 0:
        frame = render_gaussians_2d(H, W, mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param).detach().cpu().numpy()
        video_frames_tri.append(frame)
    
    if (it + 1) % 50 == 0:
        print(f"Iteration {it+1}/{max_iters_tri}, Loss: {loss.item():.6f}")

# Add final frame
final_frame = render_gaussians_2d(H, W, mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param).detach().cpu().numpy()
video_frames_tri.append(final_frame)


print(f"Final loss: {history_tri[-1]:.6f}")
print(f"Trained {num_gaussians} Gaussians to approximate triangle")
~~~

###### [미분 가능한 렌더링](#미분-가능한-렌더링)
###### [Top](#top)

<br/>
<br/>

# 렌더링 가속(바운딩 박스)
  - 컴퓨터 그래픽스에서는 속도를 빠르게 하니 위해서 렌더링을 할때 렌더링이 필요한 부분만 진행 함으로써 속도를 높인다
  - 공분산을 통해서 바운딩 박스의 크기를 어떻게 할지 결정할 수 있다
    - 공분산은 두 값이 평균을 기준으로 어느 방향으로 함께 변하는지 나타내는 값, 대각선 값은 가로·세로로 얼마나 퍼지는지, 대각선 밖의 값은 두 축이 어떻게 함께 변하는지를 담는다. 그래서 바운딩 박스를 구할 때는 대각선 값에 제곱근을 씌워 화면 x, y 방향의 표준편차를 얻고, 각각 3을 곱해 3σ 박스의 반폭으로 사용한다

<br/>

~~~python
def render_gaussians_2d(H, W, mus, sigmas, thetas, opacities, rgbs, n_sigma=3.0):
    P = make_pixel_grid(H, W, device=mus.device)
    img = torch.zeros((H, W, 3), device=mus.device, dtype=mus.dtype)

    for i in range(len(mus)):
        mu = mus[i]
        sigma = torch.clamp(sigmas[i], min=1e-3)
        theta = thetas[i]
        opacity = opacities[i]
        rgb = rgbs[i]

        # Axis-aligned 3σ (default) box for the rotated ellipse to cull distant pixels
        cos_t, sin_t = torch.cos(theta), torch.sin(theta)
        bbox_half = n_sigma * sigma.max()
        lower, upper = mu - bbox_half, mu + bbox_half
        mask_bbox = ((P >= lower) & (P <= upper)).all(dim=-1)
        if not mask_bbox.any():
            continue

        # Gaussian evaluation only inside the bounding box
        R = torch.stack([torch.stack([cos_t, -sin_t]), torch.stack([sin_t, cos_t])])
        sigma_inv = R @ torch.diag(1.0 / (sigma ** 2)) @ R.T

        diff = P[mask_bbox] - mu
        exponent = torch.einsum("bi,ij,bj->b", diff, sigma_inv, diff)
        f_x = torch.exp(-0.5 * exponent)
        img[mask_bbox] = img[mask_bbox] + (opacity * rgb).view(1, 3) * f_x.unsqueeze(-1)

    return torch.clamp(img, 0.0, 1.0)
~~~

<br/>

  - 학습

~~~python
# Optimize multiple Gaussians to fit the triangle - now with rotation!
mus_param = init_mus.clone().detach().requires_grad_(True)
sigmas_param = init_sigmas.clone().detach().requires_grad_(True)
thetas_param = init_thetas.clone().detach().requires_grad_(True)
opacities_param = init_opacities.clone().detach().requires_grad_(True)
rgbs_param = init_rgbs.clone().detach().requires_grad_(True)

optimizer_tri = torch.optim.Adam([mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param], lr=0.01)

history_tri = []
snapshots_tri = []
snapshot_schedule_tri = {0, 1, 2, 5, 10, 20, 40, 80, 120, 160, 200, 250, 300, 350}

# Video frames
video_frames_tri = []
video_sample_rate = 3

# Snapshot initial state
snapshots_tri.append((0, mus_param.detach().clone(), sigmas_param.detach().clone(),
                     thetas_param.detach().clone(), opacities_param.detach().clone(), rgbs_param.detach().clone()))
video_frames_tri.append(img_init_tri.detach().cpu().numpy())

max_iters_tri = 100
print(f"Optimizing {num_gaussians} Gaussians (with rotation) to fit triangle...")
for it in range(max_iters_tri):
    optimizer_tri.zero_grad()
    
    # Clamp parameters to valid ranges
    with torch.no_grad():
        mus_param.clamp_(-1.5, 1.5)
        sigmas_param.clamp_(0.01, 1.0)
        opacities_param.clamp_(0.0, 1.0)
        rgbs_param.clamp_(0.0, 1.0)
        # No clamping for thetas - let them rotate freely
    
    # Render all Gaussians and compute loss
    img = render_gaussians_2d(H, W, mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param)
    loss = torch.mean((img - img_target_tri) ** 2)
    
    # Backward pass
    loss.backward()
    optimizer_tri.step()
    
    # Record history
    history_tri.append(loss.item())
    
    # Take snapshots
    if (it + 1) in snapshot_schedule_tri:
        snapshots_tri.append((it + 1, mus_param.detach().clone(), sigmas_param.detach().clone(),
                             thetas_param.detach().clone(), opacities_param.detach().clone(), rgbs_param.detach().clone()))
    
    # Capture video frames
    if (it + 1) % video_sample_rate == 0:
        frame = render_gaussians_2d(H, W, mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param).detach().cpu().numpy()
        video_frames_tri.append(frame)
    
    if (it + 1) % 50 == 0:
        print(f"Iteration {it+1}/{max_iters_tri}, Loss: {loss.item():.6f}")

# Add final frame
final_frame = render_gaussians_2d(H, W, mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param).detach().cpu().numpy()
video_frames_tri.append(final_frame)


print(f"Final loss: {history_tri[-1]:.6f}")
print(f"Trained {num_gaussians} Gaussians to approximate triangle")
~~~

  - 스플랫마다 바운딩 박스를 하나씩 만들게 된다, 스필랫이 20개면 20개 전부 바운딩 박스를 만드는 거고, 그것은 결국 스플랫의 맨 끝 부분인 바운딩 박스를 넘어가는 부분은 짤리게 된다는것

~~~python
// 이 부분에서, 전체 이미지 img를 만들 때 스플랫마다 계산한 색을 같은 이미지에 더한다
img[mask_bbox] = img[mask_bbox] + (opacity * rgb).view(1, 3) * f_x.unsqueeze(-1)
~~~

###### [렌더링 가속(바운딩 박스)](#렌더링-가속바운딩-박스)
###### [Top](#top)


<br/>
<br/>

# 가우시안 밀도 조절 (분할,복제,제거)
  - 1. Splitting: 크기가 너무 커졌을 때 쪼개기
  - 2. Cloning: 기울기(gradient)가 너무 클때 추가
  - 3. Pruning: 투명해졌을 때 삭제

<br/>

  - 가우시안 스플랫 생성

~~~python
import numpy as np
import torch
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation, FFMpegWriter
from IPython.display import Video
from matplotlib.patches import Ellipse, Rectangle

# Keep figures sharp
plt.rcParams["figure.dpi"] = 120
plt.rcParams["savefig.dpi"] = 120

# Image size (normalized coordinate frame [-1, 1])
H, W = 96, 96

def make_pixel_grid(H, W, device="cpu"):
    xs = (torch.arange(W, device=device) + 0.5) / W * 2 - 1
    ys = (torch.arange(H, device=device) + 0.5) / H * 2 - 1
    Y, X = torch.meshgrid(ys, xs, indexing="ij")
    Y = torch.flip(Y, dims=[0])
    return torch.stack([X, Y], dim=-1)

def render_gaussians_2d(H, W, mus, sigmas, thetas, opacities, rgbs, n_sigma=3.0):
    P = make_pixel_grid(H, W, device=mus.device)
    img = torch.zeros((H, W, 3), device=mus.device, dtype=mus.dtype)

    for i in range(len(mus)):
        mu = mus[i]
        sigma = torch.clamp(sigmas[i], min=1e-3)
        theta = thetas[i]
        opacity = opacities[i]
        rgb = rgbs[i]

        # Axis-aligned 3σ (default) box for the rotated ellipse to cull distant pixels
        cos_t, sin_t = torch.cos(theta), torch.sin(theta)
        half_w = n_sigma * (torch.abs(cos_t) * sigma[0] + torch.abs(sin_t) * sigma[1])
        half_h = n_sigma * (torch.abs(sin_t) * sigma[0] + torch.abs(cos_t) * sigma[1])
        x0, x1 = mu[0] - half_w, mu[0] + half_w
        y0, y1 = mu[1] - half_h, mu[1] + half_h
        mask_bbox = (P[..., 0] >= x0) & (P[..., 0] <= x1) & (P[..., 1] >= y0) & (P[..., 1] <= y1)
        if not mask_bbox.any():
            continue

        # Gaussian evaluation only inside the bounding box
        R = torch.stack([torch.stack([cos_t, -sin_t]), torch.stack([sin_t, cos_t])])
        sigma_inv = R @ torch.diag(1.0 / (sigma ** 2)) @ R.T

        diff = P[mask_bbox] - mu
        exponent = torch.einsum("bi,ij,bj->b", diff, sigma_inv, diff)
        f_x = torch.exp(-0.5 * exponent)
        img[mask_bbox] = img[mask_bbox] + (opacity * rgb).view(1, 3) * f_x.unsqueeze(-1)

    return torch.clamp(img, 0.0, 1.0)

def draw_gaussian_ellipses(ax, mus, sigmas, thetas, color="yellow", label=None, alpha=0.7, n_sigma=3.0):
    """Draw n-sigma ellipses for 2D Gaussians in normalized coords [-1, 1]."""
    mus = mus.detach().cpu()
    sigmas = sigmas.detach().cpu()
    thetas = thetas.detach().cpu()
    first = True
    for i in range(len(mus)):
        width = sigmas[i, 0].item() * n_sigma * 2.0
        height = sigmas[i, 1].item() * n_sigma * 2.0
        angle = float(thetas[i].item() * 180.0 / np.pi)
        e = Ellipse(
            (mus[i, 0].item(), mus[i, 1].item()),
            width=width,
            height=height,
            angle=angle,
            edgecolor=color,
            facecolor="none",
            linewidth=2.0,
            alpha=alpha,
            label=label if first and label is not None else None,
        )
        ax.add_patch(e)
        first = False

    ax.scatter(mus[:, 0], mus[:, 1], c=color, s=30, marker="x", linewidths=2, alpha=alpha)

def show_images(images, titles, figsize=None, vmin=0.0, vmax=1.0):
    n = len(images)
    figsize = figsize or (3.6 * n, 3.6)
    fig, axes = plt.subplots(1, n, figsize=figsize)
    axes = [axes] if n == 1 else axes
    for ax, im, title in zip(axes, images, titles):
        if torch.is_tensor(im):
            im = im.detach().cpu().numpy()
        ax.imshow(im, vmin=vmin, vmax=vmax, interpolation="nearest")
        ax.set_title(title)
        ax.axis("off")
    plt.tight_layout()
    plt.show()

def show_image_grid(images, titles, cols=4, cell_size=3.2, vmin=0.0, vmax=1.0):
    n = len(images)
    cols = int(max(1, cols))
    rows = int(np.ceil(n / cols))
    fig, axes = plt.subplots(rows, cols, figsize=(cell_size * cols, cell_size * rows))
    axes = np.array(axes).reshape(rows, cols)
    for i in range(rows * cols):
        r, c = divmod(i, cols)
        ax = axes[r, c]
        if i < n:
            im = images[i]
            if torch.is_tensor(im):
                im = im.detach().cpu().numpy()
            ax.imshow(im, vmin=vmin, vmax=vmax, interpolation="nearest")
            ax.set_title(titles[i])
        ax.axis("off")
    plt.tight_layout()
    plt.show()

def diff_image(a, b):
    d = torch.abs(a - b)
    mag = torch.clamp(torch.norm(d, dim=-1, keepdim=True) / np.sqrt(3.0), 0.0, 1.0)
    return d, mag.repeat(1, 1, 3)

def save_training_video(frames, filename, fps=30, title="Training Progress"):
    if len(frames) == 0:
        print(f"No frames to save for {filename}")
        return

    fig, ax = plt.subplots(figsize=(6, 6))
    ax.set_title(title)
    ax.axis("off")

    im_display = ax.imshow(frames[0], vmin=0.0, vmax=1.0, interpolation="nearest")
    text = ax.text(0.5, -0.05, "Iteration: 0", transform=ax.transAxes, ha="center", fontsize=12)

    def update(frame_idx):
        im_display.set_array(frames[frame_idx])
        text.set_text(f"Iteration: {frame_idx}")
        return [im_display, text]

    anim = FuncAnimation(fig, update, frames=len(frames), interval=1000 / fps, blit=True)
    writer = FFMpegWriter(fps=fps, bitrate=1800)
    anim.save(filename, writer=writer)
    plt.close(fig)
    print(f"Video saved to {filename}")
~~~

<br/>

  - Splitting: 크기가 너무 커졌을 때 쪼개기
    - max_sigma 로 얼마나 커졌을때 쪼갤지 하이퍼파라미터
    - split_gaussians_if_large 함수 안에서 어떻게 쪼갤지 정하기

~~~python
def split_gaussians_if_large(mus, sigmas, thetas, opacities, rgbs, max_sigma=0.35):
    """Split Gaussians whose largest sigma exceeds max_sigma along their major axis."""
    largest = sigmas.max(dim=1).values
    large_mask = largest > max_sigma
    if not torch.any(large_mask):
        return mus, sigmas, thetas, opacities, rgbs
    
    # Clone originals to serve as the "updated parents" (Child 1)
    # This preserves index alignment: index i corresponds to optimizer param i
    new_mus = mus.clone()
    new_sigmas = sigmas.clone()
    new_thetas = thetas.clone()
    new_opacities = opacities.clone()
    new_rgbs = rgbs.clone()
    
    # Collect new children (Child 2) to append at the end
    added_mus, added_sigmas, added_thetas, added_opacities, added_rgbs = [], [], [], [], []
    
    split_indices = torch.nonzero(large_mask).flatten()
    num_splits = len(split_indices)
    if num_splits > 0:
        print(f"Splitting: {num_splits} Gaussians → {num_splits} new points added")
    
    for i in split_indices:
        cos_t, sin_t = torch.cos(thetas[i]), torch.sin(thetas[i])
        R = torch.stack([torch.stack([cos_t, -sin_t]), torch.stack([sin_t, cos_t])])
        major_first = sigmas[i, 0] >= sigmas[i, 1]
        major_dir = R[:, 0] if major_first else R[:, 1]
        
        offset = major_dir * (largest[i] * 0.35)
        child_sigma = torch.clamp(sigmas[i] * 0.7, min=1e-3)
        child_opacity = opacities[i] * 0.5
        
        # Update original slot (Child 1)
        new_mus[i] = mus[i] + offset
        new_sigmas[i] = child_sigma
        new_opacities[i] = child_opacity
        
        # Create new particle (Child 2)
        added_mus.append(mus[i] - offset)
        added_sigmas.append(child_sigma)
        added_thetas.append(thetas[i])
        added_opacities.append(child_opacity)
        added_rgbs.append(rgbs[i])
        
    # Concatenate: [Updated Originals] + [New Children]
    return (
        torch.cat([new_mus, torch.stack(added_mus)], dim=0),
        torch.cat([new_sigmas, torch.stack(added_sigmas)], dim=0),
        torch.cat([new_thetas, torch.stack(added_thetas)], dim=0),
        torch.cat([new_opacities, torch.stack(added_opacities)], dim=0),
        torch.cat([new_rgbs, torch.stack(added_rgbs)], dim=0)
    )

# Demo: one oversized Gaussian gets split into two children
mus_demo = torch.tensor([[0.0, 0.0]], dtype=torch.float32)
sigmas_demo = torch.tensor([[0.7, 0.4]], dtype=torch.float32)
thetas_demo = torch.tensor([0.2], dtype=torch.float32)
opacities_demo = torch.tensor([0.9], dtype=torch.float32)
rgbs_demo = torch.tensor([[1.0, 0.8, 0.2]], dtype=torch.float32)

img_before = render_gaussians_2d(H, W, mus_demo, sigmas_demo, thetas_demo, opacities_demo, rgbs_demo)
split_out = split_gaussians_if_large(mus_demo, sigmas_demo, thetas_demo, opacities_demo, rgbs_demo, max_sigma=0.35)
mus_split, sigmas_split, thetas_split, opacities_split, rgbs_split = split_out
img_after = render_gaussians_2d(H, W, mus_split, sigmas_split, thetas_split, opacities_split, rgbs_split)

print(f"Gaussians before: {len(mus_demo)}, after split: {len(mus_split)}")

# Draw Gaussian boundaries (n-sigma ellipses) on top of the images
fig, axes = plt.subplots(1, 2, figsize=(10, 4))
pairs = [
    (axes[0], img_before, "Before split", mus_demo, sigmas_demo, thetas_demo),
    (axes[1], img_after, "After split", mus_split, sigmas_split, thetas_split),
]
for ax, img, title, mus_v, sigmas_v, thetas_v in pairs:
    ax.imshow(img.detach().cpu().numpy(), extent=[-1, 1, -1, 1], origin="upper", vmin=0.0, vmax=1.0)
    draw_gaussian_ellipses(ax, mus_v, sigmas_v, thetas_v, color="cyan", alpha=0.8, n_sigma=1.5)
    ax.set_xlim(-1, 1)
    ax.set_ylim(-1, 1)
    ax.set_title(title)
    ax.axis("off")
plt.tight_layout()
plt.show()
~~~

<br/>

  - Cloning: 기울기(gradient)가 너무 클때 추가
    - 기울기가 grad_threshold 이상이면 복사함
    - 가우시안의 중심을 조금 움직였을 때, 렌더링 이미지와 목표 이미지의 차이인 loss가 얼마나 변하는지 나타내는 값
      - 대응되는 픽셀은 놔두고, 스플릿의 중심이 옮겨지는것에 따라 loss를 확인했을때 크면 기울기가 크다고 하는것
      - 기울기가 커서 스플릿을 복사한다고 해서 loss가 작아지는것은 아니지만(스플릿되는 영역이 밝아질뿐), 복제하는 이유는 이후 학습에서 두 스플랫을 따로 조정할 수 있게 하기 위해서임

<br/>

~~~python
def clone_gaussians_if_high_grad(mus, sigmas, thetas, opacities, rgbs, mus_grad, grad_threshold=0.1, max_sigma=None):
    """
    Clone Gaussians whose positional gradient norm exceeds grad_threshold.
    If max_sigma is provided, do NOT clone Gaussians larger than this size (they should be split instead).
    """
    if mus_grad is None:
        return mus, sigmas, thetas, opacities, rgbs

    # Compute gradient norms
    grad_norms = torch.norm(mus_grad, dim=-1)
    clone_mask = grad_norms > grad_threshold
    
    # Exclude large Gaussians if requested (they should be split, not cloned)
    if max_sigma is not None:
        largest_sigma = sigmas.max(dim=1).values
        large_mask = largest_sigma > max_sigma
        clone_mask = clone_mask & (~large_mask)
    
    if not torch.any(clone_mask):
        return mus, sigmas, thetas, opacities, rgbs
    
    # Indices to clone
    clone_indices = torch.nonzero(clone_mask).flatten()
    num_clones = len(clone_indices)
    if num_clones > 0:
        print(f"Cloning: {num_clones} Gaussians → {num_clones} new points added")
    
    # Create clones (duplicates)
    added_mus = mus[clone_indices].clone()
    added_sigmas = sigmas[clone_indices].clone()
    added_thetas = thetas[clone_indices].clone()
    added_opacities = opacities[clone_indices].clone()
    added_rgbs = rgbs[clone_indices].clone()
    
    # Concatenate original + clones
    return (
        torch.cat([mus, added_mus], dim=0),
        torch.cat([sigmas, added_sigmas], dim=0),
        torch.cat([thetas, added_thetas], dim=0),
        torch.cat([opacities, added_opacities], dim=0),
        torch.cat([rgbs, added_rgbs], dim=0)
    )

# Demo: Clone a Gaussian with high gradient
mus_demo_c = torch.tensor([[0.0, 0.0]], dtype=torch.float32)
sigmas_demo_c = torch.tensor([[0.2, 0.2]], dtype=torch.float32)
thetas_demo_c = torch.tensor([0.0], dtype=torch.float32)
opacities_demo_c = torch.tensor([0.5], dtype=torch.float32)
rgbs_demo_c = torch.tensor([[0.0, 1.0, 0.0]], dtype=torch.float32) # Green

# Simulate high gradient
rl = torch.tensor([[1.0, 1.0]], dtype=torch.float32)

img_before_c = render_gaussians_2d(H, W, mus_demo_c, sigmas_demo_c, thetas_demo_c, opacities_demo_c, rgbs_demo_c)

clone_out = clone_gaussians_if_high_grad(
    mus_demo_c, sigmas_demo_c, thetas_demo_c, opacities_demo_c, rgbs_demo_c, 
    mus_grad_demo, grad_threshold=0.5
)
mus_clone, sigmas_clone, thetas_clone, opacities_clone, rgbs_clone = clone_out

img_after_c = render_gaussians_2d(H, W, mus_clone, sigmas_clone, thetas_clone, opacities_clone, rgbs_clone)

print(f"Gaussians before: {len(mus_demo_c)}, after clone: {len(mus_clone)}")

# Visualization
fig, axes = plt.subplots(1, 2, figsize=(10, 4))
pairs = [
    (axes[0], img_before_c, "Before clone", mus_demo_c, sigmas_demo_c, thetas_demo_c),
    (axes[1], img_after_c, "After clone", mus_clone, sigmas_clone, thetas_clone),
]
for ax, img, title, mus_v, sigmas_v, thetas_v in pairs:
    ax.imshow(img.detach().cpu().numpy(), extent=[-1, 1, -1, 1], origin="upper", vmin=0.0, vmax=1.0)
    draw_gaussian_ellipses(ax, mus_v, sigmas_v, thetas_v, color="magenta", alpha=0.8, n_sigma=1.5)
    ax.set_xlim(-1, 1)
    ax.set_ylim(-1, 1)
    ax.set_title(title)
    ax.axis("off")
plt.tight_layout()
plt.show()
~~~

<br/>

  - Pruning: 투명해졌을 때 삭제
    - min_opacity 정해놓은 불투명도보다 opacities 크면 제거하기(불투명도가 크다는건 더 불투명 하다는것)

<br/>

~~~python
def prune_gaussians(mus, sigmas, thetas, opacities, rgbs, min_opacity=0.01, max_sigma=None):
    """
    Remove Gaussians with opacity below min_opacity or size exceeding max_sigma.
    Returns filtered tensors and a mask indicating which Gaussians to keep.
    """
    # Create keep mask based on opacity
    keep_mask = opacities >= min_opacity
    
    # Optionally filter by maximum size
    if max_sigma is not None:
        largest_sigma = sigmas.max(dim=1).values
        size_mask = largest_sigma <= max_sigma
        keep_mask = keep_mask & size_mask
    
    num_pruned = (~keep_mask).sum().item()
    if num_pruned > 0:
        print(f"Pruning: {num_pruned} Gaussians removed (kept {keep_mask.sum().item()})")
    
    if not torch.any(keep_mask):
        print("Warning: All Gaussians would be pruned! Keeping all instead.")
        return mus, sigmas, thetas, opacities, rgbs, torch.ones_like(opacities, dtype=torch.bool)
    
    # Filter all parameters
    return (
        mus[keep_mask],
        sigmas[keep_mask],
        thetas[keep_mask],
        opacities[keep_mask],
        rgbs[keep_mask],
        keep_mask
    )

def remove_from_optimizer(opt, old_params, keep_mask):
    """
    Remove pruned points from optimizer state (opposite of extend_optimizer_with_new_points).
    Returns new parameters with only the kept Gaussians.
    """
    mus_old, sigmas_old, thetas_old, opacities_old, rgbs_old = old_params
    
    # Helper to filter a single parameter and its optimizer state
    def _filter_param_and_state(opt, old_param, keep_mask):
        group = opt.param_groups[0]
        idx = None
        for i, p in enumerate(group["params"]):
            if p is old_param:
                idx = i
                break
        if idx is None:
            raise ValueError("Parameter not found in optimizer")
        
        # Filter the parameter
        filtered_data = old_param.data[keep_mask]
        new_param = torch.nn.Parameter(filtered_data)
        group["params"][idx] = new_param
        
        # Filter the optimizer state
        state = opt.state.pop(old_param, {})
        if state:
            step = state.get("step", 0)
            exp_avg = state.get("exp_avg", torch.zeros_like(old_param))
            exp_avg_sq = state.get("exp_avg_sq", torch.zeros_like(old_param))
            opt.state[new_param] = {
                "step": step,
                "exp_avg": exp_avg[keep_mask],
                "exp_avg_sq": exp_avg_sq[keep_mask],
            }
        
        return new_param
    
    # Filter all parameters and their states
    mus_param = _filter_param_and_state(opt, mus_old, keep_mask)
    sigmas_param = _filter_param_and_state(opt, sigmas_old, keep_mask)
    thetas_param = _filter_param_and_state(opt, thetas_old, keep_mask)
    opacities_param = _filter_param_and_state(opt, opacities_old, keep_mask)
    rgbs_param = _filter_param_and_state(opt, rgbs_old, keep_mask)
    
    return mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param

# Demo: Prune low-opacity Gaussians
mus_demo_p = torch.tensor([[0.0, 0.0], [0.5, 0.5], [-0.3, 0.3]], dtype=torch.float32)
sigmas_demo_p = torch.tensor([[0.2, 0.2], [0.15, 0.15], [0.25, 0.2]], dtype=torch.float32)
thetas_demo_p = torch.tensor([0.0, 0.5, -0.3], dtype=torch.float32)
opacities_demo_p = torch.tensor([0.7, 0.005, 0.6], dtype=torch.float32)  # Middle one is nearly transparent
rgbs_demo_p = torch.tensor([[1.0, 0.0, 0.0], [0.0, 1.0, 0.0], [0.0, 0.0, 1.0]], dtype=torch.float32)

img_before_p = render_gaussians_2d(H, W, mus_demo_p, sigmas_demo_p, thetas_demo_p, opacities_demo_p, rgbs_demo_p)

prune_out = prune_gaussians(
    mus_demo_p, sigmas_demo_p, thetas_demo_p, opacities_demo_p, rgbs_demo_p, 
    min_opacity=0.01
)
mus_pruned, sigmas_pruned, thetas_pruned, opacities_pruned, rgbs_pruned, keep_mask = prune_out

img_after_p = render_gaussians_2d(H, W, mus_pruned, sigmas_pruned, thetas_pruned, opacities_pruned, rgbs_pruned)

print(f"Gaussians before: {len(mus_demo_p)}, after pruning: {len(mus_pruned)}")
print(f"Removed opacities: {opacities_demo_p[~keep_mask].tolist()}")

# Visualization
fig, axes = plt.subplots(1, 2, figsize=(10, 4))
pairs = [
    (axes[0], img_before_p, f"Before pruning ({len(mus_demo_p)} points)", mus_demo_p, sigmas_demo_p, thetas_demo_p),
    (axes[1], img_after_p, f"After pruning ({len(mus_pruned)} points)", mus_pruned, sigmas_pruned, thetas_pruned),
]
for ax, img, title, mus_v, sigmas_v, thetas_v in pairs:
    ax.imshow(img.detach().cpu().numpy(), extent=[-1, 1, -1, 1], origin="upper", vmin=0.0, vmax=1.0)
    draw_gaussian_ellipses(ax, mus_v, sigmas_v, thetas_v, color="yellow", alpha=0.8, n_sigma=1.5)
    ax.set_xlim(-1, 1)
    ax.set_ylim(-1, 1)
    ax.set_title(title)
    ax.axis("off")
plt.tight_layout()
plt.show()
~~~

<br/>

  - L1과 D-SSIM 을 LOSS함수로 해서 학습하기

~~~python
// 초기 생성 세팅
# Initialize multiple random Gaussians to fit the triangle
num_gaussians = 3  # Use multiple Gaussians to approximate the triangle

# Random initialization
torch.manual_seed(42)
init_mus = torch.randn(num_gaussians, 2) * 0.5
init_sigmas = torch.rand(num_gaussians, 2) * 0.2 + 0.1  # Random sizes
init_thetas = torch.rand(num_gaussians) * 2 * np.pi  # Random rotations [0, 2π]
init_opacities = torch.rand(num_gaussians) * 0.5 + 0.3  # Random opacities [0.3, 0.8]
init_rgbs = torch.rand(num_gaussians, 3) * 0.6 + 0.2  # Random RGB colors

img_init_tri = render_gaussians_2d(H, W, init_mus, init_sigmas, init_thetas, init_opacities, init_rgbs)
d_rgb_tri, d_mag_tri = diff_image(img_init_tri, img_target_tri)
show_images(
    [img_target_tri, img_init_tri, d_mag_tri],
    ["Target Triangle", f"Initial ({num_gaussians} Gaussians)", "|Target - Initial|"],
    figsize=(12, 4)
)




// ssim 로스 함수
import torch.nn.functional as F

def create_window(window_size, channel):
    def gaussian(window_size, sigma):
        gauss = torch.exp(torch.tensor([-(x - window_size // 2) ** 2 / float(2 * sigma ** 2) for x in range(window_size)]))
        return gauss / gauss.sum()

    _1D_window = gaussian(window_size, 1.5).unsqueeze(1)
    _2D_window = _1D_window.mm(_1D_window.t()).float().unsqueeze(0).unsqueeze(0)
    window = _2D_window.expand(channel, 1, window_size, window_size).contiguous()
    return window

def ssim(img1, img2, window_size=11, size_average=True):
    # Expects [H, W, C] images, converts to [1, C, H, W]
    if img1.ndim == 3:
        img1 = img1.permute(2, 0, 1).unsqueeze(0)
        img2 = img2.permute(2, 0, 1).unsqueeze(0)
    
    channel = img1.size(1)
    window = create_window(window_size, channel)
    
    if img1.is_cuda:
        window = window.cuda(img1.get_device())
    window = window.type_as(img1)

    mu1 = F.conv2d(img1, window, padding=window_size // 2, groups=channel)
    mu2 = F.conv2d(img2, window, padding=window_size // 2, groups=channel)

    mu1_sq = mu1.pow(2)
    mu2_sq = mu2.pow(2)
    mu1_mu2 = mu1 * mu2

    sigma1_sq = F.conv2d(img1 * img1, window, padding=window_size // 2, groups=channel) - mu1_sq
    sigma2_sq = F.conv2d(img2 * img2, window, padding=window_size // 2, groups=channel) - mu2_sq
    sigma12 = F.conv2d(img1 * img2, window, padding=window_size // 2, groups=channel) - mu1_mu2

    C1 = 0.01 ** 2
    C2 = 0.03 ** 2

    ssim_map = ((2 * mu1_mu2 + C1) * (2 * sigma12 + C2)) / ((mu1_sq + mu2_sq + C1) * (sigma1_sq + sigma2_sq + C2))

    if size_average:
        return ssim_map.mean()
    else:
        return ssim_map.mean(1).mean(1).mean(1)




// 학습하기
# Optimize multiple Gaussians to fit the triangle - now with rotation and pruning!
mus_param = init_mus.clone().detach().requires_grad_(True)
sigmas_param = init_sigmas.clone().detach().requires_grad_(True)
thetas_param = init_thetas.clone().detach().requires_grad_(True)
opacities_param = init_opacities.clone().detach().requires_grad_(True)
rgbs_param = init_rgbs.clone().detach().requires_grad_(True)

optimizer_tri = torch.optim.Adam([mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param], lr=0.01)

# Learning rate scheduler: exponential decay
lr_decay_rate = 0.995  # Decay factor per iteration
scheduler = torch.optim.lr_scheduler.ExponentialLR(optimizer_tri, gamma=lr_decay_rate)

history_tri = []
history_lr = []  # Track learning rate
snapshots_tri = []
snapshot_schedule_tri = {0, 1, 2, 5, 10, 20, 40, 80, 120, 160, 200, 250, 300, 350, 400, 450, 500, 600, 700, 800, 900, 1000}

# Video frames
video_frames_tri = []
video_sample_rate = 1

# Snapshot initial state
snapshots_tri.append((0, mus_param.detach().clone(), sigmas_param.detach().clone(),
                     thetas_param.detach().clone(), opacities_param.detach().clone(), rgbs_param.detach().clone()))
video_frames_tri.append(img_init_tri.detach().cpu().numpy())

max_iters_tri = 1000
densify_interval = 30
prune_interval = 10  
max_sigma_threshold = 0.3 # Threshold for splitting (and avoiding cloning)
min_opacity_threshold = 0.05  # Minimum opacity to keep a Gaussian

for it in range(max_iters_tri):
    optimizer_tri.zero_grad()
    
    # Clamp parameters to valid ranges
    with torch.no_grad():
        mus_param.clamp_(-1.5, 1.5)
        sigmas_param.clamp_(0.01, 1.0)
        opacities_param.clamp_(0.0, 1.0)
        rgbs_param.clamp_(0.0, 1.0)
        # No clamping for thetas - let them rotate freely
    
    # Render all Gaussians and compute loss
    img = render_gaussians_2d(H, W, mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param)
    
    # L1 + D-SSIM loss
    lambda_dssim = 0.2
    l1_loss = torch.abs(img - img_target_tri).mean()
    ssim_loss = 1.0 - ssim(img, img_target_tri)
    loss = (1.0 - lambda_dssim) * l1_loss + lambda_dssim * ssim_loss
    
    # Backward pass
    loss.backward()
    
    # Save gradients before optimizer step (for cloning decision)
    mus_grad = mus_param.grad.clone() if mus_param.grad is not None else None
    
    optimizer_tri.step()
    
    # Learning rate decay starts from iteration 300
    if it >= 300:
        scheduler.step()
    
    # Density control: Clone, Split, and Prune
    if (it + 1) % densify_interval == 0 or (it + 1) % prune_interval == 0:
        with torch.no_grad():
            # Densification: Clone and Split (only until iter 300)
            if (it + 1) % densify_interval == 0 and it < 300:
                prev_count = mus_param.shape[0]
                
                # 1. Clone high-gradient Gaussians (that are NOT large)
                clone_full = clone_gaussians_if_high_grad(
                    mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param,
                    mus_grad, grad_threshold=0.0002, max_sigma=max_sigma_threshold
                )
                
                # 2. Split large Gaussians
                split_full = split_gaussians_if_large(
                    clone_full[0], clone_full[1], clone_full[2], clone_full[3], clone_full[4], 
                    max_sigma=max_sigma_threshold
                )
                
                # 3. Extend the optimizer with new points
                mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param = extend_optimizer_with_new_points(
                    optimizer_tri,
                    (mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param),
                    split_full,
                    prev_count,
                )
                mus_param.requires_grad_(True)
                sigmas_param.requires_grad_(True)
                thetas_param.requires_grad_(True)
                opacities_param.requires_grad_(True)
                rgbs_param.requires_grad_(True)
            
            # Pruning: Remove low-opacity Gaussians (continues throughout all training)
            if (it + 1) % prune_interval == 0:
                prune_result = prune_gaussians(
                    mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param,
                    min_opacity=min_opacity_threshold, max_sigma=None
                )
                mus_pruned, sigmas_pruned, thetas_pruned, opacities_pruned, rgbs_pruned, keep_mask = prune_result
                
                # Only update if we actually pruned something
                if keep_mask.sum() < len(mus_param):
                    mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param = remove_from_optimizer(
                        optimizer_tri,
                        (mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param),
                        keep_mask
                    )
                    mus_param.requires_grad_(True)
                    sigmas_param.requires_grad_(True)
                    thetas_param.requires_grad_(True)
                    opacities_param.requires_grad_(True)
                    rgbs_param.requires_grad_(True)
    
    # Record history
    history_tri.append(loss.item())
    history_lr.append(scheduler.get_last_lr()[0])
    
    # Take snapshots
    if (it + 1) in snapshot_schedule_tri:
        snapshots_tri.append((it + 1, mus_param.detach().clone(), sigmas_param.detach().clone(),
                             thetas_param.detach().clone(), opacities_param.detach().clone(), rgbs_param.detach().clone()))
    
    # Capture video frames
    if (it + 1) % video_sample_rate == 0:
        frame = render_gaussians_2d(H, W, mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param).detach().cpu().numpy()
        video_frames_tri.append(frame)
    
    if (it + 1) % 50 == 0:
        current_lr = scheduler.get_last_lr()[0]
        print(f"Iteration {it+1}/{max_iters_tri}, Loss: {loss.item():.6f}, LR: {current_lr:.6f}, Gaussians: {mus_param.shape[0]}")

# Add final frame
final_frame = render_gaussians_2d(H, W, mus_param, sigmas_param, thetas_param, opacities_param, rgbs_param).detach().cpu().numpy()
video_frames_tri.append(final_frame)

print(f"Final loss: {history_tri[-1]:.6f}")
print(f"Final learning rate: {history_lr[-1]:.6f}")
print(f"Final number of Gaussians: {mus_param.shape[0]} (started with {num_gaussians})")
~~~

<br/>

  - 학습 하이퍼파라미터

~~~text
## 학습 하이퍼파라미터

1. 시작 러닝레이트 `lr = 0.01`
   학습 초반에 위치, 크기, 색을 얼마나 크게 바꿀지 정한다.

2. 러닝레이트 감소 비율 `lr_decay_rate = 0.995`
   후반에는 매 반복마다 러닝레이트에 `0.995`를 곱한다.

3. 총 학습 횟수 `max_iters_tri = 1000`
   파라미터를 총 몇 번 업데이트할지 정한다.

4. 복제·분할 검사 간격 `densify_interval = 30`
   30회마다 복제와 분할 대상을 찾는다.
   마지막 검사는 300회째에 한다.

5. 복제 기울기 기준 `grad_threshold = 0.0002`
   위치 기울기의 크기가 이 값을 넘으면 복제 후보가 된다.

6. 분할 크기 기준 `max_sigma_threshold = 0.3`
   가장 큰 sigma가 이 값을 넘으면 분할 대상이 된다.
   이 값 이하면 기울기 기준을 통과한 경우 복제할 수 있다.

7. 제거 검사 간격 `prune_interval = 10`
   10회마다 제거 대상을 찾는다.
   1000회 학습이 끝날 때까지 계속 검사한다.

8. 최소 불투명도 `min_opacity_threshold = 0.05`
   불투명도가 이 값보다 낮은 가우시안은 제거 후보가 된다.

9. 구조 손실 비중 `lambda_dssim = 0.2`
   전체 손실에 픽셀 오차(L1)를 80%,
   구조 차이(1 - SSIM)를 20% 반영한다.
~~~

###### [가우시안 밀도 조절 (분할,복제,제거)](#가우시안-밀도-조절-분할복제제거)
###### [Top](#top)

<br/>
<br/>

# 기저 함수와 푸리에 분석, 파동의 중첩에서 이미지 복원까지
  - 기저 함수와 계수
    - 복잡한 신호나 함수를, 미리 정한 기본 함수들의 가중합으로 표현할 수 있다. 이때 표현의 기본 재료가 되는 함수를 기저 함수라고 하고, 각 함수의 기여량을 계수라고 한다
    - 여기서 기본 재료를 삼각함수인 코사인, 사인으로 표현
    - 코사인, 사인함수를 중첩 시킴으로써 여러 모양을 근사시킬수 있다
    - 부드러운 삼각함수들을 여러 주파수로 조합하면, 급격하게 변하는 모양도 근사할 수 있다. 사용하는 항의 개수가 제한되어 있으므로 목표 모양과 완전히 같지는 않을 수 있다

<br/>

~~~text
// 이미지 준비와 RGB 분리

img = img.resize((128, 128))
img_rgb = np.array(img.convert('RGB')) / 255.0
// 계산량을 줄이기 위해 128×128로 크기를 변경한다.
// 각 픽셀을 RGB 세 값으로 표현한다.
// 0~255 값을 0~1 범위로 바꾼다.

// 배열 구조
img_rgb.shape = (128, 128, 3)
                 높이  너비  RGB

img_rgb[y, x, 0] → 해당 픽셀의 빨강 값
img_rgb[y, x, 1] → 해당 픽셀의 초록 값
img_rgb[y, x, 2] → 해당 픽셀의 파랑 값

// 여기서 가로한줄을 꺼냈을때 각각의 픽셀에 RGB값이 각각 0~1로 존재한다


~~~

<br/>

  - FFT, DFT
    - 1차원 신호를 주파수별 계수로 바꾸고, 일부 성분으로 다시 합쳐보는 과정
      - 저주파 : 완만한 밝기 변화, 넓은 명암 구조
      - 고주파 : 급격한 경계, 세밀한 무늬와 질감

<br/>

~~~text
이미지의 RGB 값
    ↓ FFT
주파수별 계수
    ↓ 필요한 계수만 남김
선택된 계수
    ↓ IFFT
근사 이미지

// 한픽셀에 rgb값이 있는데 그것은 원래 0~255로 표현하지만 
// 그것을 일단 0~1의 값으로 바꾸고
// 그것을 그래프로 쭉 그려봤을때 각각의 rgb가 그래프가 나옴

R[y, x] : 각 위치의 빨강 값
G[y, x] : 각 위치의 초록 값
B[y, x] : 각 위치의 파랑 값

R(x,y) = 빨강의 평균 밝기 + 여러 sin·cos 패턴의 기여
-> 이것이 된다, 각각 rgb는 기본으로 가지고 있는 평균 밝기를 두고, 패턴을 만든다

따라서 사진을 복원할때는,어떤 sin·cos를 얼마나 더해야 원본 모양이 되는가? 를 계산해서 가지고 있으면,

어떤 픽셀하나에서 다음과 같다면, 
| 채널 | 공통 평균 밝기 | 그 위치에서 패턴들의 기여 합 | 최종 값 |
| R    | 0.3           | +0.2                      | 0.5 |
| G    | 0.4           | −0.1                      | 0.3 |
| B    | 0.5           | +0.1                      | 0.6 |

그러면 그 픽셀의 색은,
pixel = [0.5, 0.3, 0.6] 값이 된다, 이것을 다시 0~255로 바꾸고 컬러를 보면 된다
~~~

###### [기저 함수와 푸리에 분석, 파동의 중첩에서 이미지 복원까지](#기저-함수와-푸리에-분석-파동의-중첩에서-이미지-복원까지)
###### [Top](#top)

<br/>
<br/>

# 구면 조화 함수
  - 앞에서 푸리에 변환으로 사진을 복원할 때는, 픽셀 위치에 따라 RGB가 어떻게 변하는지 파동의 합으로 표현했다.
  - 3DGS에서는 같은 가우시안을 여러 방향에서 볼 수 있다. 금속 표면처럼 보는 각도에 따라 밝기나 색이 달라지는 경우, 카메라 방향에 따른 색 변화를 구면 조화 함수(SH)로 표현한다.

<br/>

  - 구면조화함수 수식

<img width="311" height="82" alt="image" src="https://github.com/user-attachments/assets/b4a091ae-9cdb-4938-bee4-a17ad61207e1" />

<br/>
<br/>

  - CUDA

<img width="598" height="111" alt="image" src="https://github.com/user-attachments/assets/e33eca06-01a3-479a-a4bd-d31418b9fbaf" />

<br/>
<br/>

  - 각 계수 sh[k]에 곱할 기저 함수의 계산식을, 인덱스 순서대로 나열한 표
    - 예를 들어 index 2를 보면
    - sh[2] * (SH_C1 × z) 가 된다

<img width="912" height="883" alt="image" src="https://github.com/user-attachments/assets/b463ce5c-642c-4ecf-8baa-0ce5d9beef4a" />


~~~text
// 구면 조화 함수 수식과 CUDA 코드 연결

// 구면조화함수
f_real(θ, φ) ≈ Σ[ℓ = 0..L] Σ[m = −ℓ..ℓ] × a[ℓ, m] × Y_real[ℓ, m](θ, φ)

Y_real[ℓ, m](θ, φ) = 기저함수(방향에 따라 계산되는 값)
a[ℓ, m] = 계수
Σ[ℓ = 0..L] Σ[m = −ℓ..ℓ] = 계수 * 기저함수를 한것을 다 더해서
f_real(θ, φ) = 한채널의 값이 나온다, 예를들어 특정방향에서 빨강채널이라면 이거에 값이 0.8이 나온다던지
-> 이 식은 색 채널 하나를 계산하는 식이다.
-> 카메라 방향에서 각 기저 함수의 값을 구하고,
-> 학습된 계수를 곱해서 전부 더한다.

1. 수식의 (θ, φ) → CUDA의 (x, y, z)
(θ, φ)는 보는 방향을 각도로 표현한 것이다.
CUDA에서는 카메라에서 가우시안 중심으로 향하는 벡터를
길이로 나눠, 같은 방향을 단위벡터 (x, y, z)로 표현한다.

glm::vec3 pos = means[idx];
glm::vec3 dir = pos - campos;
dir = dir / glm::length(dir);

float x = dir.x;
float y = dir.y;
float z = dir.z;



2. 수식의 a[ℓ, m] → CUDA의 sh[k]

3DGS에서는 같은 계산을 R, G, B에 각각 하므로, 계수 하나를 RGB용 숫자 3개로 묶어 저장
sh[i] = (a_i^R, a_i^G, a_i^B)

아래 코드는 전체 계수 배열에서 idx번 가우시안의
계수가 시작하는 위치를 찾는다.

예를 들어 (ℓ, m) = (1, 0)의 계수는 sh[2]에 있다.
빨강의 a[1, 0]은 sh[2].x,
초록의 a[1, 0]은 sh[2].y,
파랑의 a[1, 0]은 sh[2].z에 해당한다.

glm::vec3* sh = ((glm::vec3*)shs) + idx * max_coeffs;

shs : 모든 가우시안의 계수가 저장된 메모리.
(glm::vec3*)shs : 숫자 3개씩, 즉 RGB 계수 묶음으로 읽겠다는 뜻.
+ idx * max_coeffs : idx번 가우시안의 계수 시작 위치로 이동.

sh[0] → 현재 가우시안의 (ℓ=0, m=0) RGB 계수
sh[1] → 현재 가우시안의 (ℓ=1, m=-1) RGB 계수



3. 밴드

밴드0일 때는 -> (0, 0) 이거 한개 들어가 있음
glm::vec3 result = SH_C0 * sh[0];  // Band 0

밴드1일때는 m 이 -1 부터 1까지니까 -1, 0, 1 이렇게 3개 (1, 0), (1, 1), (1, 2)
result = result - SH_C1 * y * sh[1] + SH_C1 * z * sh[2] - SH_C1 * x * sh[3];

밴드2일때는 m 이 -2 부터 2까지니까 -2, -1, 0, 1, 2 이렇게 5개 
~~~

<br/>


  - 앞의 2D 실습에서는 스플랫마다 고정된 RGB를 학습했다.
  - 3DGS에서는 카메라 방향을 넣으면 RGB가 나오는 함수의 계수를 학습한다.
  - 차수를 높이면 방향에 따른 더 세밀한 색 변화를 표현할 수 있다.

<br/>

  - SH_C0, SH_C1 같은 상수는 정해져 있음
  - 기저 함수의 형태도 정해져 있음
  - 여기서 학습하는 것은 계수 a[ℓ,m], 즉 sh[k] 안의 RGB 숫자들

<br/>

  - 정리!!
    - 3d는 2d와 다르게 방향에 따라서 컬러가 달리지기 때문에 해당 부분까지 구현해야함
    - 따라서 각 RGB컬러를 xsin(φ), xcos(φ), xcos(2φ)과 같은 기저함수 들로 표현하고 있을때 그걸 구 모양으로 생각하게 되면, 각각의 방향에서 각도와 x계수가 몇인지를 확인해야함, 한마디로 기저함수로 구현된 파동의 모양이 구형태로 있을때 특정 위치에서 바라볼때, 해당 패동을 구해야함
    - 이때 구면 조화 함수를 사용해서, 각 기저함수와 계수를 구해서 해당 파동을 구하고 그것으로 rgb를 구함
    - 기저함수가 많다는것은 저주파에서 갈수록 고주파를 표현할 수 있는 함수가 많다는것
    - 그리고 계수는 각 파동의 높낮이 라고 생각할수 있음
    - band는 각 기저함수 몇개를 표현할수 있는지에 대한것 0은 1개, 1은 3개, 2는 5개 등등
      - 여기서 추가 설명할것
        - band 0은 1개이니까, band 1은 기존에 있었던 1개 + 3개 총 4개가됨, 그럼 band 2는 9개가 됨

###### [구면 조화 함수](#구면-조화-함수)
###### [Top](#top)

<br/>
<br/>

# EWA스플래팅
  - 3차원에 있는것을 2차원으로 원근 투영을 하게 되면, 현실에서 원이 찌그러지게 보이게 된다. 그런데 그렇게 찌그러지게 원을 투영하면 수학적 공식도 쓰기 어렵고 계산이 어려워 지기 때문에 효율도 떨어지게됨
  - 그래서, 이것을 해결 하기 위해서, 3차원에 있는 중심과 축을 가지고 와서, 그걸 통해서 원을 그려주는 방식을 거치게 된다
  - 투영을 할때 현재 모양을 가장잘 포함하는 2차원 도형을 그린다.
  - 3차원의 타원채를 프로젝션 했을때, 적절한 2차원 타원으로 그릴수 있게 도와줌
    - 예를 들어 길쭉한 타원체라면
      - 옆에서 볼 때: 길쭉한 타원으로 보여야 함
      - 긴 축 방향에서 볼 때: 짧고 둥글게 보여야 함
  - 여기서 공부해야 할것은, 3D 가우시안 하나가 화면의 2D 타원이 되는 과정을 설명할 수 있는 정도면 충분
      
<br/>

~~~text
- 원근 투영에서는 깊이에 따라 화면의 확대율이 달라진다.
  그래서 같은 3D 가우시안도 보는 방향과 거리에 따라
  화면에서 퍼지는 크기와 방향이 달라진다.

- EWA는 이 퍼짐을 2D 가우시안으로 근사한다.
  먼저 3D 가우시안의 중심을 화면에 투영한다.
  그 중심에서 구한 야코비안 J를 사용해
  3D 공분산을 화면의 2D 공분산으로 바꾼다.

  Sigma_2D = J @ Sigma_camera @ J.T

- 화면에 투영된 중심은 타원의 위치를 정한다.
  2D 공분산은 타원의 폭과 기울기를 정한다.
  이 두 값을 구하면 픽셀마다 2D 가우시안 식으로
  가중치를 빠르게 계산할 수 있다.

- 예를 들어 길쭉한 3D 타원체를 옆에서 보면
  화면에서도 길쭉한 타원으로 나타난다.
  긴 축 방향에서 보면 그 길이가 화면에 덜 드러난다.
  나머지 두 축의 길이가 비슷하면 둥글게 보인다.

- 이번 공부의 목표는 3D 가우시안 하나가
  화면의 2D 타원이 되는 과정을 설명하는 것이다.
~~~

<br/>

  - 해당 부분의 상세한 것들은 나중에 다시 공부하도록 한다

###### [EWA스플래팅](#ewa스플래팅)
###### [Top](#top)

<br/>
<br/>

# 렌더링 파이프라인,알파 합성과 타일 기반 래스터화
  - EWA로 화면에 투영한 가우시안들을 최종 이미지로 만드는 과정을 다룬다
    - 볼륨 렌더링
      - 픽셀 하나의 최종 색을 어떻게 계산할까?, 겹치는 가우시안을 가까운 것부터 합성. 앞의 가우시안이 불투명할수록 뒤의 가우시안 색은 덜 반영된다
    - 타일 기반 래스터화
      - 그 계산을 화면 전체에서 어떻게 빠르게 할까? 화면을 16×16 픽셀 타일로 나누고, 가우시안을 겹치는 타일에 배정합니다. (타일 ID, 깊이)로 한 번에 정렬한 뒤, 각 타일의 픽셀을 GPU에서 병렬로 합성

<br/>

~~~text
// 볼륨 렌더링

EWA는 3D 가우시안 하나를 화면 위의 2D 가우시안 타원으로 근사한다.
투영된 중심은 타원의 위치를 정하고, 2D 공분산은 타원의 크기와 방향을 정한다.
그다음에는 화면에서 타원 여러 개가 겹친다. 이때 어느 타원이 어떤 픽셀에 영향을 주는지,
그리고 그 색들을 어떤 순서로 합칠지 정해야 한다

→ 바운딩 박스로 겹치는 타일 찾기
→ 타일별로 가우시안을 깊이순으로 정리
→ 픽셀마다 가까운 가우시안부터 색 합성


T = 1.0    # Transmittance -> 앞쪽 스플랫들을 지나고 남은 투과율
C = 0.0    # Accumulated color -> 1픽셀에 반영 되어야 할 컬러, 스플릿의 컬러들을 섞는다

for i in sorted_gaussians:  # Front-to-back
    # Compute opacity α_i from Gaussian falloff
    alpha = compute_alpha(gaussian_i, pixel) // // 현재 스플릿의 불투명도를 구한다
    
    # Volume rendering: C += T * α * c
    C += T * alpha * color[i] // 현재 해당 픽셀에 있는 스플릿들의 컬러 값을 합산
    
    # Update transmittance: T *= (1 - α)
    T *= (1 - alpha) // // 해당 픽셀에서 현재 스플릿에 적용된 불투명도 만큼 제외하고 다음 스플릿에 적용하기 위해 계산한다
    
    if T < 0.0001: break  # Early termination // 픽셀에 더이상 적용할수 있는 정도가 없으면 해당 픽셀은 끝
~~~

<br/>

  - CUDA코드(볼륨 렌더링)

~~~c++
float T = 1.0f;              // Transmittance -> 앞쪽 스플랫들을 지나고 남은 투과율
float C[CHANNELS] = { 0 };   // Accumulated color -> 1픽셀에 반영 되어야 할 컬러, 스플릿의 컬러들을 섞는다

for (int j = 0; !done && j < min(BLOCK_SIZE, toDo); j++)
{
    // Gaussian evaluation using conic matrix
    float2 d = { xy.x - pixf.x, xy.y - pixf.y };
    float power = -0.5f * (con_o.x * d.x * d.x + con_o.z * d.y * d.y) 
                  - con_o.y * d.x * d.y;
    if (power > 0.0f) continue;

    // Opacity = learned_opacity × Gaussian_falloff
    float alpha = min(0.99f, con_o.w * exp(power));  // 현재 스플릿의 불투명도를 구한다
    if (alpha < 1.0f / 255.0f) continue;`
    
    // Early termination check
    float test_T = T * (1 - alpha);
    // 해당 픽셀에서 현재 스플릿에 적용된 불투명도 만큼 제외하고 다음 스플릿에 적용하기 위해 계산한다

    if (test_T < 0.0001f) {  // 픽셀에 더이상 적용할수 있는 정도가 없으면 해당 픽셀은 끝
        done = true;
        continue;
    }

    // Volume rendering equation: C += T * α * c
    for (int ch = 0; ch < CHANNELS; ch++) // RGB 3컬러를 따로따로 계산
        C[ch] += features[...] * alpha * T;

    // Update transmittance: T *= (1 - α)
    T = test_T;
}

~~~

<br/>

~~~text
// 타일 기반 래스터화

1. 타일 ID와 깊이를 하나의 키로 만든다
먼저 화면을 16×16 픽셀 타일로 나눈다.
각 스플랫의 바운딩 박스가 걸치는 타일마다 정렬 키와 스플랫 ID를 하나씩 기록한다

정렬 키의 상위 32비트는 타일 ID, 하위 32비트는 카메라 기준 깊이를 담는다.
이 키로 전체를 한 번 정렬하면, 타일별로 모이면서 각 타일 안에서는 가까운 순이 된다

예를 들어 A는 타일 0과 1에 걸치고,
B는 타일 0, C는 타일 1에만 걸친다고 하자

             (타일 ID, 깊이, 스플랫)
정렬 전:      (0, 4, A)
              (1, 4, A)
              (0, 1, B)
              (1, 2, C)

정렬 후:      (0, 1, B)
              (0, 4, A)
              (1, 2, C)
              (1, 4, A)


2. 각 타일이 읽을 범위를 찾는다
정렬된 스플랫 ID 목록은 `[B, A, C, A]`다.
타일 ID가 바뀌는 지점을 찾아
각 타일의 시작과 끝 인덱스를 저장한다

타일 0: [0, 2) → B, A
타일 1: [2, 4) → C, A


3. 자기 타일의 픽셀만 그린다
타일 하나를 CUDA 블록 하나가 맡는다.
블록의 스레드는 각각 자기 타일의 픽셀 하나를 계산한다

의 중심이 타일 1에 있어도,
A가 타일 0까지 퍼지면 두 블록 모두 중심 좌표가 필요하다.
두 블록은 같은 스플랫 ID로 GPU 전역 메모리(VRAM)를 읽고,
필요한 데이터를 각자의 공유 메모리에 가져온다

공유 메모리에 올린 중심과 모양은
같은 블록 안의 스레드들이 함께 사용한다.
각 스레드는 자기 픽셀에서 그 중심까지의 거리를 구하고,
그 픽셀의 가우시안 가중치와 최종 색을 계산한다
~~~

<br/>

  - key만드는 cuda코드

~~~c++
__global__ void identifyTileRanges(int L, uint64_t* point_list_keys, uint2* ranges)
{
    uint64_t key = point_list_keys[idx];
    uint32_t currtile = key >> 32;  // Extract tile ID
    
    if (idx == 0)
        ranges[currtile].x = 0;  // First entry
    else
    {
        uint32_t prevtile = point_list_keys[idx - 1] >> 32;
        if (currtile != prevtile)  // Tile transition
        {
            ranges[prevtile].y = idx;  // End previous
            ranges[currtile].x = idx;  // Start current
        }
    }
    
    if (idx == L - 1)
        ranges[currtile].y = L;  // Last entry
}
~~~

<br/>

  - CUDA로직

~~~c++
// Shared memory visible to all 256 threads in this tile
__shared__ int collected_id[256];
__shared__ float2 collected_xy[256];
__shared__ float4 collected_conic_opacity[256];

// Process in batches of 256 Gaussians
for (int i = 0; i < rounds; i++, toDo -= 256)
{
    // COLLABORATIVE LOADING: Each thread loads ONE Gaussian
    int progress = i * 256 + block.thread_rank();  // thread_rank = 0..255
    
    if (range.x + progress < range.y)  // Within this tile's range?
    {
        int coll_id = point_list[range.x + progress];
        
        // Thread N loads data into slot N
        collected_id[block.thread_rank()] = coll_id;
        collected_xy[block.thread_rank()] = points_xy_image[coll_id];
        collected_conic_opacity[block.thread_rank()] = conic_opacity[coll_id];
    }
    
    block.sync();  // ⚠️ CRITICAL: Wait for all 256 threads to finish loading
    
    // Now shared memory contains 256 Gaussians, ready for all threads to use
    // ...
}
~~~

###### [렌더링 파이프라인,알파 합성과 타일 기반 래스터화](#렌더링-파이프라인알파-합성과-타일-기반-래스터화)
###### [Top](#top)

<br/>
<br/>

# 3DGS전체 과정,학습
  - 1.사진을 찍는다. 같은 물체를 여러 각도에서 찍는다
  - 2.COLMAP으로 카메라와 초기 3D 점을 구한다. 여러 사진에서 같은 특징점을 찾아 삼각측량하고, 사진마다 카메라 위치와 방향도 계산. AI 깊이 맵은 이 결과에 맞춰 보정한 뒤, 원할 때 학습에 추가 깊이 손실로 사용
    - AI 깊이 맵은 COLMAP에서 진행한 삼각측량에서 나온 값을 더 정확히 하기 위해서 사용한다(사용 안해도 됨)
  - 3.처음에는 COLMAP의 각 3D 점을 중심으로 가우시안 하나씩을 놓는다. 학습할 때는 매 반복마다 여러 사진 중 한 장을 골라, 그 사진을 찍었던 카메라 시점으로 현재 가우시안들을 렌더링. 렌더링 결과와 실제 사진의 차이로 손실을 계산. 여러 각도의 사진을 번갈아 쓰면서, 같은 3D 가우시안들이 여러 시점에서 실제 사진과 비슷하게 보이도록 조정
    - 가우시안들은 학습을 하면서 복사, 분할, 제거가 된다
  - 4.뷰어로 확인

<br/>

~~~text
for 사진 in 무작위 순서의 사진 20장:
    그 사진과 같은 카메라 시점에서 현재 가우시안들을 렌더링
    렌더링 결과와 원본 사진을 비교해 loss 하나 계산
    그 loss로 가우시안 업데이트


[각 iteration마다]
├─→ Update learning rate (exponential decay)
├─→ Increase SH degree (매 1000 iter)  -> 초반에는 밴드0에서 시작해서 횟수가 증가할때 밴드를 늘린다
├─→ Sample random camera -> 랜덤으로 사진과 그에 해당하는 카메라를 고른다, 고른건 다음번에 제외
├─→ Render image
├─→ Compute loss (L1 + SSIM + depth)
├─→ Backpropagation
├─→ Densification (500~15000 iter, 매 100 iter)
│   ├─ Clone small Gaussians (high gradient)
│   ├─ Split large Gaussians (high gradient)
│   └─ Prune (low opacity, too large)
├─→ Optimizer step
├─→ Logging & Saving
│   ├─ TensorBoard (매 iteration)
│   ├─ Test evaluation (7000, 30000 iter)
│   └─ Checkpoint (지정된 iteration)
│
└─→ Repeat
~~~

<br/>

  - 특이사항
    - 특정 훈련 반복수 이상에서 러닝레이트를 점점 낮춤
    - 특정 훈련 반복수 이상에서 Spherical Harmonics Degree를 증가시킴
    - 사진과 해당 카메라 데이터를 핸덤으로 뽑아서 학습하고, 다음 순서에는 해당 카메라 제외후 뽑음(Epoch 기반 순환)
    - 딥러닝을 이용해서 깊이 값을 가져오고 정밀도를 높인다
    - Adaptive Density Control(가우시안들의 복사, 제거, 분할)
      - Gradient를 누적시켜서 나중에 적용함
        - 분할, 복사, 제거 등이 1회마다 발생하는것이 아니기 때문
        - 또한 여러 시점마다 다른 사진으로 loss구하기 때문에 여러 시점에서 꾸준히 큰 기울기가 나오는것을 찾으려고함
          - 포물선 그래프 모양에서 우리가 미분했을때 그 값이 크면, 만약에 3보다 10일경우에 오른쪽으로 조금더 옮긴다는 가정을 하면 기울기가 크기때문에 변화가 크다, 변화가 크다는 것은 LOSS손실이 더 가파르다는것을 의미한다. 3DGS에서 여러 시점에 걸쳐 기울기 크기가 계속 크다면, 이 스플랫의 화면상 위치를 조금만 바꿔도 전체 손실이 크게 달라지는 경우가 많다는 뜻이다. 이걸 그 주변을 더 세밀하게 표현할 필요가 있다는 신호로 보고, 해당 스플랫을 복제하거나 분할할 후보로 삼는다
      - 분할할때 꼭 1개를 2개로 분할하는 것이 아니라 n개로 분할한다
      - 불투명도가 낮아서 제거 할때, 불투명도를 주기적으로 리셋하는 방법도 있음
        - 불투명도를 다시 찾으면서 재사용성을 증가
    - Exposure Compensation (노출 보정)
      - 사진마다 생긴 밝기와 색의 차이를, 학습 가능한 RGB 보정값으로 맞추는 기능
      - 사진을 여러장 촬영하게 되면, 카메라가 자동으로 밝기를 조절하기 때문에 같은 조건이 아님
      - 따라서 훈련하기 좋은 방식으로 노출도 보정을 함
      - 3DGS는 하나의 3D 색상으로 모든 뷰를 설명해야 하는데, 노출 차이 때문에 불가능한것들이 발생하기 때문
        - exposure_optimizer.step()의 옵티마이저가 따로 있음
        - 같은 오차를 보고도 두 종류의 값을 각자의 러닝레이트와 업데이트 방식으로 조정한다는 뜻

###### [3DGS전체 과정,학습](#3dgs전체-과정학습)
###### [Top](#top)

<br/>
<br/>

# 훈련최적화기법
  - [Depth Regularization in 3D Gaussian Splatting](#depth-regularization-in-3d-gaussian-splatting)
  - [Fused SSIM](#fused-ssim)
  - [simple knn](#simple-knn)
  - [Sparse Adam Optimizer](#sparse-adamoptimizer)
  - [Evaluation Metrics](#evaluation-metrics)

###### [훈련최적화기법](#훈련최적화기법)
###### [Top](#top)

<br/>
<br/>

# Depth Regularization in 3D Gaussian Splatting
  - Depth regularization은 각 입력 이미지의 depth map을 prior로 사용하여 학습을 보조하는 기능
  - 3DGS에 처음에는 없었지만 나중에 추가됨
  - 딥려닝을 통해서 depth를 계산해서 COLMAP에서 계산한것을 보조 하게 된다
  - 컴퓨터 그래픽스에서 depth를 계산할때는 역수를 보고 계산하는 경우가 많음
    - 이유는 먼 거리는 끝도 없기 때문이고, 가까운것이 훨씬 관심 있는 부분이기 때문에

<br/>

  - Depth Regularization
    - 아래 사진과 같이 표현된다
    - depth의 수치가 나오는것이 아니라, 정규화된 값이 나온다
    - 예를 들어 가장 먼곳은 1, 가장 가까운 곳은 0 이런식으로 상대 적으로만 알수 있음
    - 따라서, COLMAP으로 만들어낸 포인트 클라우드(절대적 주소)와 Depth Regularization(상대적 값)으로 만들어낸 상대 값을 비교해서 서로 정밀도를 높인다

<br/>

<img width="869" height="587" alt="image" src="https://github.com/user-attachments/assets/3f138a01-d66d-4bbf-93dc-438f096db4f1" />

<br/>
<br/>

  - 학습 과정(rgb도 loss에 참여하지만 depth도 loss에 참여한다)
    - 1.초기화
      - COLMAP 포인트 클라우드의 각 3D 점에 가우시안 중심을 놓고 시작
    - 2.역깊이 보정
      - 사진마다 COLMAP 점이 보이는 픽셀에서 COLMAP 역깊이와 AI 역깊이를 비교해 scale과 offset을 구한다. 이 보정은 AI 역깊이 지도 전체에 적용된다. 그래서 COLMAP 점이 없는 픽셀에서도 보정된 AI 값을 학습 기준으로 쓸 수 있다.
    - 3.학습
      - 사진 한 장의 카메라 시점에서 현재 가우시안들을 렌더링. RGB는 원본 사진과 비교하고, 픽셀별 역깊이는 보정된 AI 역깊이 지도와 비교.
      - 두 손실을 합쳐 가우시안을 업데이트하고, 이때 깊이 오차를 손실에 더하는 게 Depth Regularization
        - RGB 손실에 가중치를 곱한 깊이 손실을 더한다는 의미


###### [훈련최적화기법](#훈련최적화기법)
###### [Top](#top)

<br/>
<br/>

# Fused SSIM
  - SSIM 손실 함수를 고속으로 계산하는 최적화된 CUDA 구현입니다
    - Fully Fused Single-Pass Implementation : 5개의 CUDA 커널을 1개로 통합
      - 여러 GPU 작업을 한 커널로 묶어서 커널을 실행하는 횟수와 GPU 메모리에서 중간 결과를 쓰고 읽는 비용을 줄인다는 뜻
        - 기존 방식 : GPU 이미지 → 여러 커널 → 중간 결과를 VRAM에 저장 → 다시 읽어서 SSIM 맵 계산
        - Fused SSIM : GPU 이미지 → 한 커널 안에서 평균·분산·공분산을 구해 바로 SSIM 맵 계산 → 결과를 VRAM에 저장
    - 5-8배 빠른 성능: pytorch-msssim 대비 대폭 향상된 속도
    - 역전파 지원: End-to-end 학습 가능
      - 최종 이미지에서 계산한 SSIM 손실의 기울기가 그 이미지를 만든 가우시안 파라미터까지 전달된다는 뜻
    - 메모리 효율성: Shared memory를 최대한 활용하여 global memory 접근 최소화

<br/>

~~~text
일반적인 SSIM 구현 (pytorch-msssim 등)
Step 1: Gaussian Blur (커널 1) → global memory write
Step 2: Mean 계산 (커널 2) → global memory write  
Step 3: Variance 계산 (커널 3) → global memory write
Step 4: Covariance 계산 (커널 4) → global memory write
Step 5: SSIM 공식 적용 (커널 5)

Fused SSIM
Single Kernel:
  - Tile 로드 (shared memory)
  - Horizontal Gaussian blur (shared memory)
  - Vertical Gaussian blur (shared memory)
  - Mean/Variance/Covariance 계산 (register)
  - SSIM 계산
  - 결과 출력
→ 단 1개의 CUDA 커널, 중간 단계에서 global memory 접근 없음
~~~

###### [훈련최적화기법](#훈련최적화기법)
###### [Top](#top)

<br/>
<br/>

# simple knn
  - 3DGS의 커스텀 CUDA 확장 중 하나
  - COLMAP 점마다 가우시안을 하나씩 놓을 때, 처음 크기를 어떻게 정할지에 대한것

<br/>

~~~text
1.가까운 세 점의 거리로 시작 크기를 정한다
distCUDA2 결과    (1² + 2² + 2²) / 3 = 3
실제 초기 크기    √3 ≈ 1.73
세 축의 크기     (1.73, 1.73, 1.73)

2. 가까운 세 점을 찾는 데 Morton 정렬을 사용
점의 인덱스를 Morton 순서로 정렬하면 공간상 가까운 점들이 목록에서도 가까이 모이는 경향이 있다.
이 목록을 최대 1,024개씩 묶고, 각 묶음을 감싸는 바운딩 박스를만든다

목록에서 바로 앞뒤에 있는 점을 먼저 살펴보고, 세 번째로 가까운 후보의 거리를 기준으로 잡는다.
각 박스까지의 최소 거리를 검사해서, 세 번째 후보가 거리 3에 있고 어떤 박스의 가장 가까운 부분도 거리 10이라면,
그 안의 점들은 전부 건너뛴다.
비교의 횟수를 줄일 수 있다

초기화 단계에서 한 번만 실행한다
~~~

###### [훈련최적화기법](#훈련최적화기법)
###### [Top](#top)

<br/>
<br/>

# Sparse Adam Optimizer
  - 학습 속도를 2.7배 향상시킨다

<br/>

  - 기존 Adam의 비효율성
    - 학습할때, 전체 Gaussian 중 일부만 해당 뷰에서 보인다
    - 보이지 않는 Gaussian은 gradient = 0
    - 그러나 기존 Adam은 모든 Gaussian을 업데이트
  - Sparse Adam
    - 보이지 않는 Gaussian은 업데이트하지 않는다

<br/>

  - Gaussian이 유효하려면 다음 조건을 모두 만족해야한다
    - Frustum Culling: 카메라 시야각(Frustum) 내부에 중심점이 위치해야 함
    - Covariance Validity: 2D 공분산 행렬이 유효해야 함 (역행렬 존재, determinant != 0)
    - Tile Touched > 0: Screen space에서 Gaussian의 2D Bounding Box가 16x16 픽셀 타일을 하나라도 덮어야 함

###### [훈련최적화기법](#훈련최적화기법)
###### [Top](#top)

<br/>
<br/>

# Evaluation Metrics
  - 학습을 마친 3DGS가 학습에서 빼둔 카메라 시점도 얼마나 잘 재현하는지 평가하는 내용

<br/>

~~~text
# 1. Train/test split으로 훈련
python train.py -s <dataset_path> --eval
-> 사진을 학습용과 테스트용으로 나눈다.

# 2. 렌더링 생성
python render.py -m <model_path>
-> 저장된 가우시안 모델을 불러와 테스트 사진과 같은 카메라 위치와 방향에서 이미지를 그린다

# 3. 메트릭 계산
python metrics.py -m <model_path>
-> 같은 시점의 두 이미지를 비교해 세 가지 점수를 계산한다.
~~~

<br/>

  - 메트릭 계산 관련

~~~text
// 메트릭 계산 관련

SSIM
- 구조적 유사도를 측정하는 지표
- 이미지의 작은 영역을 비교한다.
- 밝기, 대비, 윤곽 같은 구조가 얼마나 비슷한지 본다.
- 높을수록 좋다.
- 문서 예시  0.957
- 단순 계산

PSNR
- 신호(원본 이미지)의 최대 가능한 power와 noise(오차)의 power 비율을 데시벨(dB) 단위로 표현한 지표
- 같은 위치의 RGB 값이 얼마나 정확한지 본다.
- 픽셀 오차의 제곱 평균(MSE)으로 계산한다.
- 높을수록 좋다.
- 문서 예시  29.73 dB
- 단순 계산

LPIPS
- 사전 학습된 VGG로 두 이미지의 특징을 뽑는다.
- 윤곽과 질감 같은 특징이 얼마나 다른지 비교한다.
- 낮을수록 좋다.
- 문서 예시  0.143
- 학습을 통해서 얻어진 기준으로 평가함
- vgg가 보기에 학습해서 렌더링한 사진과 원본과 얼마나 비슷하냐를 본다(인공지능이 보기에 실제 사진과 비슷한가?)
~~~

###### [훈련최적화기법](#훈련최적화기법)
###### [Top](#top)

<br/>
<br/>

# COLMAP, 다중시점 기하학 (Multiview Geometry)
  - 여러 각도에서 찍은 2D 사진을 비교해, 각 사진을 찍은 카메라의 위치와 방향, 그리고 장면의 3D 구조를 복원하는 오픈소스 도구

<br/>

  - 전체 과정 4단계
    - Step 1. Feature Extraction — 사진마다 특징점 찾기
      - 사진을 한 장씩 보면서 특징점을 찾는다. 예를 들어 특정사진안에 있는 받침대에 있는 글자 모서리의 픽셀 위치와, 그 주변이 어떻게 생겼는지 요약한 SIFT 특징 벡터를 저장한다. 그 벡터는 다음 단계에서 다른 사진의 특징점과 비교할 때 사용
      - SIFT 라는 알고리듬을 사용한다
    - Step 2. Feature Matching — 서로 다른 사진에서 같은 지점 찾기
      - 사진 두 장씩 비교. 예를 들어 같은 글자 모서리가 왼쪽 사진에서는 (120, 300), 오른쪽 사진에서는 (450, 290)에 있을 수 있다. 특징 벡터와 기하 관계를 확인해서 이 두 픽셀이 실제 물체의 같은 지점에 대응한다고 판단한다
    - Step 3. Mapper(다중시점 기하학) — 카메라 위치와 3D 점 계산하기
      - Step 2에서 얻은 대응 관계로 카메라가 사진을 찍은 위치와 방향, 그리고 특징점의 3D 위치를 추정. 여러 카메라에서 같은 지점을 본 방향을 이용해 그 점의 3D 위치를 구하는 게 삼각측량
    - Step 4. Image Undistortion — 사진의 렌즈 왜곡 보정하기
      - Step 3에서 추정한 렌즈 정보를 사용해 사진을 펴고, 펴진 사진에 맞는 카메라 내부 파라미터도 함께 계산해요. 예를 들어 렌즈 때문에 사진 가장자리에서 휘어 보이는 직선을 보정하는 과정

<br/>

  - 상세과정 SFM설명
    - SfM(Structure from Motion) 은 여러 시점에서 찍은 사진으로 카메라의 위치·방향과 물체의 3D 점을 구하는 전체 과정

<br/>

  - 1.Feature Extraction — SIFT (특징점 추출)
    - SIFT : 사진 한 장에서 특징점의 위치·크기·방향을 찾고, 그 점의 주변 모양을 128개의 숫자로 요약하는 알고리즘
    - 사진을 여러 강도로 흐리게 만든다
      - 사진 속 특징이 얼마나 크게 보이는지 알아내려고 하는것. 가우시안으로 흐리게 만든다는 건 각 픽셀의 밝기에 주변 픽셀의 밝기를 섞는 것
      - 작은 흰 점은 조금만 범위를 넓혀도 중심에 검은 배경이 섞이기 시작해요. 그래서 중심 밝기가 일찍 떨어짐
      - 큰 흰 점은 같은 강도로 흐려도 중심 주변에 흰색이 많이 남아 있어요. 더 넓게 섞어야 검은 배경의 영향이 커진다.
    - DoG : 서로 다른 강도로 흐리게 만든 두 사진의 밝기값을 뺀 것의 차이를 이미지
      - 흐림 강도 σ의 변화     1 → 2    2 → 4    4 → 8    8 → 16 일때
      - 작은 점의 밝기 감소      35      120       70        22
      - 큰 점의 밝기 감소         0       35      120        70
      - 라고 변화한다고 하면 흐림 강도가 낮은 2->4인 상황에서 크게 바뀐것이 작은 점이라고 할수 있다
      - 작은 점은 검은 배경이 중심에 가까우니 작은 σ 구간에서 큰 변화가 생겨요. 큰 점은 배경이 더 멀리 있으니 큰 σ 구간에서 크게 변한다
    - DoG에서 특징점 후보 찾기
      - DoG 이미지에서 픽셀을 하나씩 검사한다.
      - 같은 단계의 주변 8개와 앞뒤 단계의(가우시안의 흐림 단계) 9개씩, 총 26개의 이웃과 비교한다.
      - 검사한 값이 모두보다 크거나 모두보다 작으면, 그 픽셀의 위치와 스케일을 특징점 후보로 기록한다.
        - 서로 다른 사진에서도 같은 무늬를 찾기 위해서 해당 부분을 특징점 후보로 기록한다.
      - 예시에서 작은 점은 2 → 4, 큰 점은 4 → 8에서 가장 강하게 반응한다.
    - 특징점 후보 정제
      - 위치와 스케일을 더 세밀하게 추정한다.
      - 대비가 낮거나 가장자리를 따라 위치가 불안정한 후보를 걸러낸다
        - 위치와 스케일을 조금 더 정확히 다듬은 뒤, 그 지점의 DoG 절댓값을 보는것
        - |−120| = 120이면 흐림을 바꿨을 때 밝기가 많이 변한 곳이고, |−2| = 2처럼 반응이 약하면 작은 노이즈에도 후보 위치가 흔들릴 수 있음
        - 따라서 값이 너무 작으면 밝기 변화가 약해서 후보를 걸러낸다
        - 가장자리 검사 : 경계를 가로지르는 방향과 따라가는 방향의 DoG 곡률을 비교해, 경계를 따라 위치가 쉽게 흔들리는 후보를 걸러낸다
    - 대표 방향 정하기
      - 주변 밝기 변화로 특징점의 대표 방향을 구한다
        - 특징점 주변 픽셀마다 어느 쪽으로 갈 때 밝아지는지 계산한다
        - 위70, 왼쪽50, 아래70, 오른쪽90 일 경우에, 가로로는 밝아지고 세로로는 변화가 없으니, 이 픽셀의 밝기 변화 방향은 오른쪽 0°예요. 가로와 세로 변화가 둘 다 있으면 두 값을 atan2에 넣어 각도를 계산한다
        - SIFT는 이걸 “오른쪽 0° 방향으로, 세기 40만큼 밝기가 변한다” 고 기록한다
        - 방향은 총 36개의 방향으로 나누어 지고, 각도로 36개 방향 구간 중 점수를 넣을 곳을 고른다. 그곳에 밝기 변화 세기 × 가우시안 거리 가중치를 더한다. 일정한 범위만큼의 픽셀의 방향 값들을 전부 합해서, 가장 높은 합을 가진 방향이 해당 픽셀의 대표 방향이 된다, 이것을 가우시안을 한 크기만큼(σ)의 픽셀을 평균으로 잡아서 진행한다(가우시안 1이면 범위 작음, 가우시안 3이면 범위 큼((ex. 가우시안 스케일 σ=2 이면 6픽셀, 즉 지름이 12픽셀, 특징점 중심에서 원의 가장자리까지의 반경))
      - 특징점 하나의 기록
        - 위치 (100, 80)
        - 스케일 σ = 2
        - 대표 방향 90°
    - descriptor 계산하기
      - 4 x 4 격자를 구성하게 되는데, 만약 해당 픽셀이 스케일이 σ = 2 라면, 격자 한칸의 폭이 6픽셀이 되고, 4 x 4 격자의 한변은 24필셀이 된다
      - 또한 격자 한칸에 8개의 방향을 두고 그 8게 값을 결정해야 하는데, 1격자 안에 36개의 픽셀에서의 각각의 방향과 처음에 지정했던 1픽셀의 대표 방향을 비교해서 8개의 방향에 점수를 매긴다
      - 주변을 4×4칸으로 나누어 각 칸의 방향별 밝기 변화 8개를 기록한다. 4×4×8 = 128개다.
    - 정리
      - SIFT는 사진 속 크기나 회전이 달라져도 비교할 수 있는 특징을 만든다
      - Scale Invariance (스케일 불변성)
        - 여러 σ로 사진을 흐리게 만들고, 이웃한 흐림 단계끼리 빼서 DoG를 만든다
        - DoG에서 주변 픽셀과 인접 스케일을 비교해 극값을 찾는다
        - 이 극값으로 특징점의 위치와 스케일을 정한다
      - Rotation Invariance (회전 불변성)
        - 특징점 주변의 밝기 변화 방향을 모아 대표 방향을 정한다
        - 대표 방향을 0°로 놓고, 그 방향에 맞춰 주변을 읽는다
      - 특징점 후보 정제
        - 대비가 너무 낮거나, 가장자리를 따라 위치가 불안정한 후보를 걸러낸다
      - SIFT Descriptor (128차원 특징 벡터)
        - 특징점 주변을 4×4칸으로 나누고, 칸마다 밝기 변화 세기를 8개 방향으로 모은다. 4×4×8 = 128개의 숫자가 된다.
        - Keypoint는 특징점이 사진의 어디에 있는지 나타낸다.
        - Descriptor는 그 점 주변이 어떻게 생겼는지 요약한다.
        - COLMAP은 둘을 별도로 저장하고, 사진 ID와 특징점 순서로 연결한다.
      - 특징점 1개당
        - Keypoint     위치 (100, 80), 스케일 σ=2, 대표 방향 90°
        - Descriptor   [d₁, d₂, d₃, …, d₁₂₈]

<br/>

  - 2.Feature Matching (특징점 매칭)
    - 여러 사진에서 실제로 같은 3D 지점에 해당하는 특징점을 찾는다.
    - 먼저 SIFT descriptor로 주변 모양을 비교하고, 마지막에 특징점의 2D 좌표로 기하 관계를 확인한다.
      - 비교할 사진 쌍 고르기 (Exhaustive Matching)
        - 3DGS의 convert.py는 가능한 모든 사진 쌍을 후보로 삼는다.
        - 사진이 23장이면 각 사진을 나머지 22장과 짝지을 수 있다.
        - 23 × 22로 세면 A-B와 B-A가 같은 쌍인데 두 번 들어간다.
        - 따라서 서로 다른 사진 쌍은 23 × 22 ÷ 2 = 253개다.
      - Descriptor 비교 (Dot Product)
        - 사진 A의 특징점 하나를 사진 B의 여러 특징점과 비교한다.
        - 여기서 거리는 두 특징점의 128개 숫자로 요약된 주변 모양이 얼마나 다른지를 나타내는 값이다.(128차원 백터)
        - COLMAP의 GPU SIFT 매칭은 두 벡터의 내적을 사용한다.
        - 정규화된 벡터끼리 내적하면, 내적이 클수록 두 방향이 비슷하다. 이 내적을 acos()에 넣어 두 벡터 사이의 각도를 거리로 쓴다.
        - 예시  숫자 두 개짜리 단위 벡터로 단순화하면
          - [1, 0]과 [0.8, 0.6] → 내적 0.8 → 각도 약 0.64 rad
          - [1, 0]과 [0, 1]     → 내적 0   → 각도 약 1.57 rad
          - 첫 번째 쌍의 거리가 작으므로 두 descriptor가 더 비슷하다.
          - 내적을 하게 되면, 1이면 같은 방향, 0 이면 수직, -1이면 반대 방향이다
    - 후보 걸러내기
      - Ratio Test — 1등 후보가 2등보다 확실히 비슷한가?
        - 둘이 비슷하면 현재 사진에서는 같은 지점이 없다고 판단
        - COLMAP에서는 기본값은 0.8이하여야함
        - 거리 비율 = 1등 거리 ÷ 2등 거리 -> 내적 했을때 1등과 2등이 얼마나 차이나는지를 구함
        - 0.20 ÷ 0.50 = 0.40 → 0.8보다 작아서 통과 -> 차이가 많이남
        - 0.45 ÷ 0.50 = 0.90 → 1등과 2등이 비슷해서 제외 -> 별로 차이 안남
        - 이것은 결국, 비슷한 점들을 다 제외 해버리게 되는데, 그 비용을 감수하는 이유는 잘못된 매칭이 많이 섞이면 다음 단계에서 두 사진의 기하 관계를 구하기가 어려워지기 때문
      - Distance Threshold — 1등 후보 자체가 충분히 비슷한가?
        - 1등 거리가 기본 상한인 0.7 rad보다 크면 제외한다.
        - 예를 들어 1등이 0.80, 2등이 1.20이면
          비율은 약 0.67이라 Ratio Test는 통과한다.
          그래도 1등 자체가 0.7보다 멀어서 최종 제외한다.
      - Cross-Check — 반대 방향으로 찾아도 같은 짝인가?
        - A의 7번 → B의 12번, B의 12번 → A의 7번이면 통과한다.
        - B의 12번이 반대로 A의 3번을 고르면 이 매칭은 제외한다.
        - A의 7에서 B전체를 확인할때 12번이 가장 비슷했지만, B의 12에서 A의 전체를 보는 것이기 때문에 다른 점이 더 비슷 하다고 나올수 있다
    - Geometric Verification (기하 검증)
      - RANSAC을 사용해 기하검증한다
      - 3번째 단계인 Two-View Geometry 에서 상세히 설명한다

<br/>

  - step2에서의 Feature Matching

<img width="500" height="450" alt="image" src="https://github.com/user-attachments/assets/6de9cd11-468a-41b9-8784-a7b8b143f544" />

<br/>
<br/>

  - 3.Two-View Geometry
  - Geometric Verification (기하 검증)
    - 2단계까지 끝나면, COLMAP은 ‘같은 점으로 보이는 후보들의 목록’을 가지고 있다
      - A7 ↔ B12
      - 사진 A에서 A7이 찍힌 위치   (0.40, 0.20)
      - 사진 B에서 B12가 찍힌 위치  (0.20, 0.20)
    - E를 안다고 가정하면
      -  Epipolar Geometry (에피폴라 기하학) 을 사용해서 "x₂ᵀ E x₁ = 0" 을 사용한다
      -  x₂ᵀ E x₁ = 0 을 사용하면 점 A7이 사진 B에 어떤 선에 놓여야 하는것을 예측 할 수 있음
        - A7의 좌표                      (0.40, 0.20)
        - E가 사진 B에서 예측한 선        세로 좌표 v = 0.20
        - B12가 실제로 찍힌 좌표          (0.20, 0.20)
        - 결과                           B12가 예측한 선 위에 있음
        - 이렇게 E을 알면 A7을 보고 B12가 있어야 할 선을 계산한 뒤 실제 B12의 위치와 비교할 수 있다, 측정 오차가 있으니 선에 충분히 가까운지본다
    - E을 알기 위해서, RANSAC을 사용한다
      - Feature Matching에서 살아남은 점 쌍을 이용한다
      - 무작위로 대응점 5쌍을 뽑는다.
      - 사진 B의 점이 사진 A의 점에서 예측한 에피폴라 선 위에 있어야 한다는 조건을 준다 "x₂ᵀ E x₁ = 0"
      - 여러 대응점 쌍을 잘 설명하는 공통 E를 찾는 것, 쌍의 x₁, x₂는 다르지만, 사용하는 E는 같다. 같은 두 카메라 사이의 관계이기 때문, 잘못된 매칭도 섞여 있으므로, 모든 후보를 억지로 만족시키기보다는 기하적으로 잘 맞는 대응점이 많은 E를 찾는다
        - 코끝의 대응점 쌍       → x₂ᵀ E x₁ ≈ 0
        - 눈 주변의 대응점 쌍    → x₂ᵀ E x₁ ≈ 0
        - 배경의 대응점 쌍       → x₂ᵀ E x₁ ≈ 0
      - 이렇게 5쌍이 잘 맞는 E후보를 찾게 되면, RANSAC이 각 E 후보를 전체 매칭 목록에 적용한다.
        - E 후보 A → 100쌍 중 12쌍이 잘 맞음
        - E 후보 B → 100쌍 중 75쌍이 잘 맞음
        - B를 더 좋은 카메라 관계 후보로 평가된다
        - 맞지 않은 쌍은 매칭 목록에서는 재외하지만 해당 사진에서의 특징점으로는 남아 있고 다른 사진과 다시 특징 비교를 하게 된다
      - RANSAC 알고리즘
        - 1. 5개를 랜덤하게 뽑아서
        - 2. E를 계산하고
        - 3. 그게 일반적으로 잘 적용되면 사용하지만 -> 잘되면 inlier , 안되면 outlier
        - 4. 적용이 안되면 다시 돌아가서 5개를 랜덤하게 뽑느다
    - E는 "Essential Matrix" 라고 부른다
      - E = [t]× R
      - T는 카메라 1과 2의 Translation을 보여주고(2자유도)
      - R은 카메라 1과 2의 회전을 보여준다(3자유도)
      - T가 3자유도가 아닌 2자유도인 이유는, 방향만 알수 있고 크기를 알 수 없기 때문, 크기는 앞에 부분에 있는 것과 같이 비례로 있으면 똑같다고 느끼기 때문
      - 합쳐서 5자유도로 5개를 구해야 한다
    - E에서 상대 카메라 포즈 복원하기
      - E를 SVD분해를 해서, R과 T를 찾을수 있게 된다
      - 이것은 즉, 두 카메라의 이동과 회전을 얻을 수 있게 된것
      - 이 이후부터는 카메라의 위치를 알고 있기 때문에 드디어 삼각측량을 할수 가 있다
    - Homography Matrix
      - 찾아놓은 특징점들이 같은 평면위에 있거나, 아니면 그냥 회전만 하는 경우는 더 간단하게 풀기 위해서 사용한다
      - E vs H: 어떤 것을 사용할지 어떻게 결정하나?
      - 사전에 알수가 없기 때문에 둘다 해보고 그때그때 결정한다
    - LO-RANSAC 알고리즘
      - RANSAC에서 마지막 단계가 추가됬다
      - 잘된 inlier 로 더 좋은 E를 다시 찾는다
  - 정리
    - 사진A와 사진B가 있을때 특징점을 이미 추출했고 비슷한 쌍도 연결해 놨으니까, 어차피 사진A와 사진B는 같은 카메라 움직임 이기 때문에 매칭된 쌍의 카메라 회전과 이동을 동시에 계산해서 전체적으로 잘 맞는 것을 찾는다 라는것

<br/>

  - 4.삼각측량하기
    - 두 카메라가 같은 방향을 보고, A는 (0, 0, 0), B는 (1, 0, 0)에 있다고 할때
    - A7 (0.4, 0.2) 는 카메라 A에서 출발해 가상 사진 평면의 (0.4, 0.2, 1)을 지나는 방향이다. 이 방향으로 깊이 Z만큼 가면 (0.4Z, 0.2Z, Z)에 도달
    - B12 (0.2, 0.2)는 카메라 B에서 출발해 가상 사진 평면의 (0.2, 0.2, 1)을 지나는 방향이다. 같은 월드 좌표로 적으면 B의 출발점이 오른쪽으로 1만큼 떨어져 있으므로 (1 + 0.2Z, 0.2Z, Z)에 도달한다
    - 두 광선이 같은 위치에 오는 깊이를 찾는다
    - 이렇게 삼각측량을 해서 결국 z값을 찾게 된다

<br/>

  - 삼각 측량을 하면 두 카메라의 월드 좌표에 물체가 있고, 해당 물체의 월드좌표가 구해진다
  - 각각 카메라에서 물체의 카메라기준 좌표를 구하려면, 카메라의 외부 파라미터를 통해서 다시 구해야한다

<br/>

<img width="253" height="220" alt="image" src="https://github.com/user-attachments/assets/5b618074-996a-4fd0-8307-1eedbae44e54" />

<br/>
<br/>

~~~text
                  A에서 출발한 광선       B에서 출발한 광선
깊이 Z = 2.5      (1, 0.5, 2.5)          (1.5, 0.5, 2.5)
깊이 Z = 5        (2, 1,   5)            (2,   1,   5)     ← 만남
깊이 Z = 10       (4, 2,  10)            (3,   2,  10)
~~~

<br/>

  - 5.Incremental Reconstruction
    - 사진 A와 B로 만든 작은 3D 지도를 발판 삼아, 사진 C·D·E를 하나씩 붙여 가는 과정
    - PnP (Perspective-n-Point)란?
      - 사진 C의 카메라 포즈를 구해 기존 3D 지도에 붙이는 단계
      - A와 B로 코끝의 3D 위치 (2, 1, 5)를 구했으니, 이제 그 점이 C의 어디에 찍혔는지 보고 C를 어디에 두고 어느 방향으로 향하게 해야 그 사진이 나오는지 계산
      - 왜 E행렬이 아니라 PnP를 사용하는가?
        - E행렬
          - 입력 : 2D-2D 대응
          - 출력 : 상대 포즈
          - Scale	: 알 수 없음 (방향만)
          - 용도 : 초기 두 카메라만
          - 좌표계 :	새로운 좌표계 생성
        - PnP
          - 입력 : 3D-2D 대응
          - 출력 : 절대 포즈
          - Scale	: 기존 모델과 일치
          - 용도 : 3번째 카메라부터
          - 좌표계 :	기존 좌표계에 통합
        -  우리가 처음에 사진2장으로 부터 특징점을 얻어 매칭한 점에서 E를구해서 카메라 위치를 구하고 삼각측량해서 Z를 구한건데, 3D점은 이 두 좌표의 절대값을 구할수 없고 상대값만을 알수가 있다, 왜냐면 카메라 사이 거리와 장면의 크기를 같은 비율로 바꿔도 두 사진에 찍히는 좌표가 같기 때문에,
        -  따라서 해당 스케일의 문제를 해결하기 위해서 3번째 점에서는 E보다는 PnP를 사용한다
        -  | B의 위치 | 삼각측량한 코끝 | 사진 A에서 | 사진 B에서 |
        -  | (1, 0, 0) | (2, 1, 5)  | (0.4, 0.2) | (0.2, 0.2) |
        -  | (2, 0, 0) | (4, 2, 10) | (0.4, 0.2) | (0.2, 0.2) |
    - PnP과정
      - A-B에서 이미 삼각측량한 점을 가지고, 사진 C에 맞는 특징점을 매칭한다
      - A-B에서 삼각측량한 3D점 3개로 삼각형을 만들고, 그 삼각형이 사진 C에서 관측된 모양대로 보이려면 카메라 C가 어디에서 어느 방향을 봐야 하는지 구한다(P3P과정)
        - 이때 AB의 3D 점 3개는 C에서 특이점 쌍이 매칭된 점3개이다. 이상황에서 C의 점 3개는 2D에 있지만 이것을 3D방향으로 회전하고 돌리고 이동시켜서, 두 3D삼각형을 겹친다. 얼마나 돌렸는지가 C의 방향이고, C 좌표계의 원점이 지도 어디로 옮겨졌는지가 C의 위치가 된다

<br/>

~~~text
// PnP의 상세 과정(P3P)

STEP 1. 기존 3D 지도에서 세 점을 가져온다.

               P₁
               ●
              / \
             /   \
            /     \
           ●───────●
          P₂       P₃
P₁ = (2, 1, 5)
P₂ = (3, 2, 6)
P₃ = (1, 3, 4)
이것은 현재 3D점이다

세변의 길이를 계산
a = ||P₂ - P₃||
b = ||P₁ - P₃||
c = ||P₁ - P₂||

STEP 2. 사진 C에서 동일한 점을 찾는다.

사진 C
┌────────────────────────┐
│           ● p₁         │
│                        │
│     ● p₂        ● p₃   │
└────────────────────────┘
이 세 점은 현재 픽셀 좌표

STEP 3. K⁻¹을 이용해서 광선의 방향을 구한다.
v₁ = K⁻¹[u₁, v₁, 1]ᵀ
v₂ = K⁻¹[u₂, v₂, 1]ᵀ
v₃ = K⁻¹[u₃, v₃, 1]ᵀ
길이가 1이 되도록 정규화

STEP 4. 삼각형의 세 변의 길이를 이용해서 거리를 구한다.

현재의 상태
- P₁, P₂, P₃ 사이의 거리
- Camera C에서 각 점을 바라보는 광선의 방향
- 광선 사이의 각도

모르는 정보
- Camera C에서 P₁까지의 거리
- Camera C에서 P₂까지의 거리
- Camera C에서 P₃까지의 거리
여기서 코사인 법칙을 이용하면 각 점까지의 거리 후보를 계산할 수 있다.

STEP 5. 두 3D 삼각형을 이용하여 R, t를 구한다.

기존 3D 지도 기준 삼각형
P₁, P₂, P₃
          ↕ 동일한 삼각형
Camera C 기준 삼각형
P₁', P₂', P₃'

동일한 삼각형을 서로 다른 좌표계에서 표현한 것이므로 두 삼각형 사이의 회전과 이동을 구할 수있다

P₁' = R × P₁ + t
P₂' = R × P₂ + t
P₃' = R × P₃ + t

/////////////////////////////
/////////////////////////////
/////////////////////////////

사진 A, B에서 삼각측량을 통해 3D 좌표 확보
    ↓
사진 C의 2D 특징점과 기존 3D 좌표의 대응점 확보
    ↓
3개의 3D-2D 대응점 선택
    ↓
기존 3D 좌표 3개로 삼각형의 세 변의 길이 계산
    ↓
사진 C의 픽셀 좌표에 K⁻¹ 적용
    ↓
카메라에서 각 점을 바라보는 광선의 방향 확보
    ↓
광선 사이의 각도와 삼각형 세 변의 길이를 이용
    ↓
코사인 법칙을 통해 카메라에서 각 점까지의 거리 후보 계산
    ↓
카메라 C 기준 3D 좌표 후보 확보
    ↓
기존 3D 지도 기준 삼각형과
카메라 C 기준 삼각형 사이의 회전, 이동 계산
    ↓
R, t 후보 확보
    ↓
RANSAC과 재투영 오차를 이용하여 검증
    ↓
Inlier를 이용하여 카메라 자세 최적화
    ↓
최종 R, t 확보
~~~

<br/>

  - 6.Bundle Adjustment(BA)
    - 모든 카메라 포즈와 모든 3D 점을 동시에 최적화
    - PnP와 Triangulation은 각각 독립적으로 계산됨:
      - PnP: "3D 점 좌표가 정확하다"고 가정 → 카메라 포즈 계산
      - Triangulation: "카메라 포즈가 정확하다"고 가정 → 3D 점 계산
      - 문제: 둘 다 약간의 오차가 있음!, 이미지를 추가할수록 오차가 누적됨
      - BA: 모든 것을 동시에 고려하여 "전체적으로 가장 일관된" 해를 찾음

<br/>

  - Pinhole Camera Model(핀홀 카메라 모델)을 이용한 3D → 2D 투영 과정

~~~text
Pinhole 카메라 모델
-> 핀홀 카메라 모델은 3D 점 하나가 사진의 어디에 찍히는지 계산하는 가장 기본적인 카메라 모델

  s[u, v, 1]ᵀ = K[R | t] [X, Y, Z, 1]ᵀ
2D 이미지 좌표 = 내부파라미터,외부파라미터 3D월드좌표

- 투영 방정식 p = K x [R | t]
  - [R | t]는 월드의 3D 점을 카메라 기준 3D좌표로 바꾼다.
    - R은 좌표축을 카메라의 가로·세로·앞쪽 방향에 맞추는 회전이다.
    - t는 원점을 카메라 중심에 맞추는 데 쓰는 이동값이다.
    - 카메라 좌표 = R × 월드 좌표 + t
    - 카메라 좌표 = [R | t] × [Xw, Yw, Zw, 1]ᵀ

월드 좌표 (3D)
(3, 1, 7)
    ↓
[R | t] 외부 파라미터
    ↓
카메라 좌표 (3D)
(2, 1, 5)
    ↓
Z로 나누기 (원근 투영)
    ↓
정규화 좌표 (2D)
(0.4, 0.2)
    ↓
K 내부 파라미터
    ↓
픽셀 좌표 (2D)
(1360, 740)

-> 외부 파라미터를 통하여, 카메라 위치와 회전을 알게되고
-> 그것을 통해서 카메라 기준으로 물체가 어디 있는지 확보(물론 카메라, 물체 둘다 월드 좌표를 미리 알아야함)
-> Z를 나누어서 정규화를 하고(정규화 해서 현재 3d의점 을 2d로의 원근 투영함)
-> 정규화한 좌표를 k를 통하여 2d 평면위 좌표로 변환
-> 핀홀 카메라 모델은 카메라의 위치와 회전, 물체의 3D 월드 좌표를 알고 있을 때,
카메라 고유의 특성(K)을 이용하여 해당 물체가 2D 이미지의 어느 픽셀에 찍히는지 계산하는 모델


<정규화 좌표 관련>
카메라 중심을 (0, 0, 0)으로 두고, 카메라가 바라보는 방향을 Z축이라고 한경우
사진 평면은 카메라 앞 Z = 1에 놓는다

만약 물체의 위치가, 카메라기준으로 (X, Y, Z) = (2, 1, 5) 인경우,
X = 2   카메라 중심에서 가로로 2만큼
Y = 1   세로로 1만큼
Z = 5   앞쪽으로 5만큼

이지만
사진 평면은 z = 1 이기 때문에 전부를 z축만큼 나눠주면된다, 그럼
앞쪽으로 5만큼 간 곳   (2,   1,   5)   ← 물체 위치
앞쪽으로 1만큼 간 곳   (0.4, 0.2, 1)   ← 사진 평면과 만나는 점
이렇게 된다

(2, 1, 5)와 (4, 2, 10)은 카메라 중심에서 볼 때 같은 직선 위에 있어서
둘 다 (0.4, 0.2)에 찍힌다. 사진 한 장으로는 그 직선 위의 어디에 점이 있었는지 구별하기 어렵다

* 하지만 실제 카메라는 렌즈 왜곡이 있다
COLMAP은 왜곡 파라미터를 Bundle Adjustment에서 함께 추정하며,
3DGS 학습 전에 image_undistorter로 이미지를 보정합니다
3DGS에서: image_undistorter로 왜곡을 제거하면 보통 PINHOLE 모델로 변환됩니다.
~~~

<br/>

<img width="319" height="118" alt="image" src="https://github.com/user-attachments/assets/6b7f5c42-4f93-4eec-99af-9287ee024d8c" />

<br/>
<br/>

<img width="334" height="130" alt="image" src="https://github.com/user-attachments/assets/9e1b8f35-8397-49c6-9746-5df6e21349b0" />

<br/>
<br/>

  - Epipolar Geometry (에피폴라 기하학) / Essential Matrix E

~~~text
두 카메라가 동일한 3D 물체를 서로 다른 위치에서 촬영했을 때,
두 이미지에 투영된 점들 사이에 존재하는 기하학적 관계를 의미한다.
첫 번째 사진에서 하나의 점을 알고 두 카메라 사이의 기하학적 관계를 알고 있다면,
두 번째 사진에서 동일한 점이 존재할 수 있는 범위를 하나의 직선으로 좁힐 수 있다.
이 직선을 Epipolar Line(에피폴라 선)이라고 한다.

1. 에피폴라 기하학이 필요한 이유
픽셀 좌표에서 K의 역행렬을 이용하여 정규화 좌표를 구하면
카메라에서 물체를 바라보는 방향을 알 수 있다.

하지만 물체까지의 깊이 Z는 알 수 없다.

픽셀 좌표
(1360, 740)
    ↓
K⁻¹ 적용
    ↓
정규화 좌표
(0.4, 0.2, 1)

X / Z = 0.4
Y / Z = 0.2

따라서 다음과 같은 모든 3D 좌표가 동일한 픽셀에 투영된다.
(1, 0.5, 2.5)
(2, 1.0, 5.0)
(4, 2.0, 10.0)

이러한 깊이의 모호성을 해결하기 위해
서로 다른 위치에서 촬영된 여러 사진을 활용한다.

2. Essential Matrix E 추정
COLMAP에서는 특징점 검출과 Descriptor 비교를 통해
두 사진 사이의 대응점 후보를 찾는다.

이후 K의 역행렬을 이용하여 픽셀 좌표를 정규화 좌표로 변환한다.

         카메라 A              카메라 B
         정규화 좌표            정규화 좌표

P₁     (0.4, 0.2, 1)    ↔    (0.2, 0.2, 1)
P₂     (0.7, 0.3, 1)    ↔    (0.4, 0.3, 1)
P₃     (0.3, 0.5, 1)    ↔    (0.2, 0.5, 1)
P₄     (0.6, 0.7, 1)    ↔    (0.1, 0.7, 1)
P₅     (0.8, 0.1, 1)    ↔    (0.6, 0.1, 1)

두 카메라가 동일한 3D 지점을 관찰했다면
각 대응점은 다음과 같은 기하학적 관계를 만족해야 한다.
이를 Epipolar Constraint(에피폴라 제약 조건)라고 한다.

x₂ᵀ E x₁ = 0

x₁          첫 번째 사진의 정규화 좌표
x₂          두 번째 사진의 정규화 좌표
E           Essential Matrix (3×3 행렬)
E x₁        두 번째 사진의 정규화 영상 평면에서의 에피폴라 선
x₂ᵀ E x₁ = 0   두 번째 사진의 대응점이 해당 선 위에 있다는 조건

현재 x₁, x₂는 특징점 매칭을 통해 확보한 상태이고,
우리가 구해야 하는 값은 E이다.

여러 대응점을 이용하여 위 조건을 만족하는 E를 추정하고,
RANSAC을 활용하여 잘못된 대응점들을 걸러낸다.

3. Epipolar Line(에피폴라 선)의 예시

카메라 A의 월드 위치 = (0, 0, 0)
카메라 B의 월드 위치 = (1, 0, 0)

두 카메라는 동일한 방향을 바라보고 있으며 회전은 없다고 가정한다.

카메라 A에서 특정 물체의 정규화 좌표가 (0.4, 0.2)인 경우,
해당 물체가 존재할 수 있는 여러 3D 위치를
각 카메라의 정규화 영상 평면에 투영하면 다음과 같다.

가능한 3D 좌표       카메라 A          카메라 B
--------------------------------------------------
(1, 0.5, 2.5)       (0.4, 0.2)       (0.0, 0.2)
(2, 1.0, 5.0)       (0.4, 0.2)       (0.2, 0.2)
(4, 2.0, 10.0)      (0.4, 0.2)       (0.3, 0.2)


카메라 A의 경우

카메라가 월드 원점에 위치하고 회전이 없으므로
월드 좌표와 카메라 좌표가 동일하다.

x = X / Z
y = Y / Z

(2, 1, 5)
    ↓
(2/5, 1/5)
    ↓
(0.4, 0.2)


카메라 B의 경우

카메라가 X축 방향으로 1만큼 이동했으므로
월드 좌표의 X값에서 1을 빼서 카메라 좌표로 변환한다.

x = (X - 1) / Z
y = Y / Z

(2, 1, 5)
    ↓
(1, 1, 5)
    ↓
(1/5, 1/5)
    ↓
(0.2, 0.2)


결과적으로 카메라 A에서는 동일한 위치에 투영되는 점들이
카메라 B에서는 가로 위치가 달라지지만 세로 위치는 모두 0.2이다.

따라서 이 카메라 배치에서 해당 점의 에피폴라 선은
y = 0.2인 수평선이 된다.

카메라 A                       카메라 B

┌──────────────────┐         ┌──────────────────┐
│                  │         │                  │
│                  │         │                  │
│            ●     │         │──●────●──●───────│
│                  │         │                  │
└──────────────────┘         └──────────────────┘
                                  ↑
                           Epipolar Line

카메라 A에서 하나의 픽셀에 해당하는 모든 3D 위치 후보들을
카메라 B에 투영하면 하나의 직선 위에 놓이게 된다.

카메라의 상대적인 회전 및 이동 방향에 따라
에피폴라 선의 기울기는 달라질 수 있다.


4. Essential Matrix E와 외부 파라미터 R, t의 관계

Essential Matrix는 다음과 같이 구성된다.

E = [t]ₓ R

    [  0   -tz   ty ]   [ r11  r12  r13 ]
E = [  tz   0   -tx ] × [ r21  r22  r23 ]
    [ -ty   tx   0  ]   [ r31  r32  r33 ]

R     두 카메라 사이의 상대 회전 행렬
t     두 카메라 좌표계 사이의 상대 이동 벡터
[t]ₓ  이동 벡터를 외적 연산용 행렬로 표현한 것

E에는 두 카메라 사이의 상대적인 회전과 이동 방향에 관한
정보가 포함되어 있다.

따라서 추정된 E를 SVD를 이용하여 분해하고
가능한 자세 후보를 검증하면 R과 t의 방향을 구할 수 있다.

다만 두 카메라 사이의 실제 이동 거리는 알 수 없다.
~~~

<br/>

  - 스케일 모호성
~~~text
Essential Matrix E를 분해하면 두 카메라 사이의 상대적인 회전 R과
이동 방향 t를 구할 수 있다.

하지만 이동 벡터 t의 실제 크기, 즉 두 카메라 사이의 실제 이동 거리는
알아낼 수 없다.

[상황 A] 카메라가 1m 이동한 경우
카메라 A 위치 = (0, 0, 0)
카메라 B 위치 = (1, 0, 0)
물체 위치 P = (2, 1, 5)

두 카메라의 회전은 없다고 가정한다.

카메라 A의 정규화 좌표
(2/5, 1/5)
= (0.4, 0.2)

카메라 B의 정규화 좌표
((2-1)/5, 1/5)
= (0.2, 0.2)

[상황 B] 카메라가 10m 이동한 경우
카메라의 이동 거리와 물체의 위치를 모두 10배로 확대한다.

카메라 A 위치 = (0, 0, 0)
카메라 B 위치 = (10, 0, 0)
물체 위치 P = (20, 10, 50)

카메라 A의 정규화 좌표
(20/50, 10/50)
= (0.4, 0.2)

카메라 B의 정규화 좌표
((20-10)/50, 10/50)
= (0.2, 0.2)

[결과 비교]
구분                     상황 A          상황 B
------------------------------------------------------
카메라 이동 거리           1m              10m
물체 깊이                 5m              50m
카메라 A 정규화 좌표       (0.4, 0.2)      (0.4, 0.2)
카메라 B 정규화 좌표       (0.2, 0.2)      (0.2, 0.2)

실제 공간의 크기는 10배 차이가 나지만 정규화 좌표는 동일하다.
내부 파라미터 K까지 동일하다면 최종 픽셀 좌표도 동일하다.

이는 원근 투영 과정에서 분자와 분모에 동일한 배율이 적용되어
서로 상쇄되기 때문이다.

x = X / Z = 10X / 10Z
y = Y / Z = 10Y / 10Z

즉, 모든 물체의 위치와 카메라의 위치를 동일한 비율로 확대하거나
축소하더라도 이미지에 투영되는 좌표는 변하지 않는다.

따라서 사진의 대응점 정보만으로는 실제 공간의 절대적인 크기를
결정할 수 없다.

이것을 Scale Ambiguity(스케일 모호성)라고 한다.


에피폴라 제약 조건은 다음과 같다.
x₂ᵀ E x₁ = 0

여기서 Essential Matrix E를 10배로 확대하면
x₂ᵀ (10E) x₁

= 10 × (x₂ᵀ E x₁)
= 10 × 0
= 0

E를 10배로 확대해도 동일한 에피폴라 제약 조건을 만족한다.
즉, 에피폴라 제약 조건만으로는 이동 벡터 t의 크기를 결정할 수 없다.
따라서 E를 분해하고 자세 후보를 검증하면 다음 정보를 얻을 수 있다.

R       상대적인 회전 행렬
t       상대적인 이동 방향 (일반적으로 크기가 1인 단위 벡터)
||t||   실제 이동 거리 정보는 확보할 수 없음


COLMAP에서의 Scale Ambiguity 처리

COLMAP은 최초 두 카메라 사이의 거리를 임의로 1로 설정하여
3D 복원을 시작할 수 있다.

카메라 A 위치 = (0, 0, 0)
카메라 B 위치 = (1, 0, 0)

이후 Triangulation(삼각측량)을 통해 물체의 위치를 구한다.

물체 위치 P = (2, 1, 5)

여기서 카메라 사이의 거리 1은 1m라는 의미를 가지지 않는다.

카메라 사이의 거리를 기준 단위로 설정한 것이며,
물체의 깊이 Z가 5라는 것은 카메라 사이의 거리보다
5배 만큼 깊은 위치에 존재한다는 의미이다.


[실제 스케일 복원]
추가적인 측정을 통해 두 카메라 사이의 실제 거리가
50cm라는 사실을 알게 되었다고 가정한다.

복원된 카메라 사이의 거리 = 1
실제 카메라 사이의 거리   = 0.5m

Scale Factor = 실제 거리 / 복원된 거리
             = 0.5 / 1
             = 0.5

전체 3D 좌표에 Scale Factor를 곱하면 실제 크기를 복원할 수 있다.

                      복원된 좌표         실제 좌표(m)
--------------------------------------------------------
카메라 A              (0, 0, 0)          (0, 0, 0)
카메라 B              (1, 0, 0)          (0.5, 0, 0)
물체 P                (2, 1, 5)          (1, 0.5, 2.5)


[결론]
COLMAP은 사진만으로 카메라와 물체의 상대적인 위치,
거리, 크기의 비율을 복원할 수 있다.
하지만 실제 물리적인 크기(m, cm, mm)를 복원하려면
추가적인 거리 기준 정보가 필요하다.

- 실제 거리를 알고 있는 두 카메라 사이의 간격
- 실제 크기를 알고 있는 물체
- 실제 크기를 알고 있는 체커보드 또는 마커
- 외부 센서를 통해 얻은 카메라의 실제 이동 거리

이러한 정보를 이용하여 복원된 3D 공간의 실제 스케일을 결정할 수 있다.
~~~

<br/>

  - 특이값 분해(SVD)
~~~text

카메라 2개로 삼각측량을 해서 3d점의 위치를 알아 낼때

Ax = 0인 해를 구하려고 한다

3D 점을 두 카메라에 투영하면 각 사진에서 관측한 좌표와 같아야 한다.
이 조건을 정리하면 카메라마다 가로·세로 식이 두 개씩 나온다.
네 식을 모두 ‘계산식 = 0’ 형태로 만들고, 각 식의 계수를 A의 한 행에 넣는다.
구할 점을 x = [X, Y, Z, W]ᵀ로 두면 네 식을 한꺼번에 Ax = 0으로 쓸 수 있다.

여기서 우리는 Ax = 0을 만족하는 x를 구해야하는데, x를 구하지 않고 ,A를 svd로 분해하고, V의 마지막열을 구하게 된다

x = 0은 항상 성립하므로, 길이가 1인 x 중에서 Ax가 가장 작아지는 방향을 찾는다.
A를 SVD로 분해하면 A = UΣVᵀ가 된다.
V의 각 열에 A를 곱한 결과의 길이가 그 열에 대응하는 특이값이다.
특이값은 큰 순서대로 놓이므로, V의 마지막 열이 Ax를 가장 작게 만드는 x다.
가장 작은 특이값이 0이면 Ax = 0을 정확히 만족한다.

따라서,


// src/colmap/geometry/triangulation.cc
Eigen::Matrix4d A;
A.row(0) = cam_point1(0) * cam1_from_world.row(2) - cam1_from_world.row(0);
A.row(1) = cam_point1(1) * cam1_from_world.row(2) - cam1_from_world.row(1);
A.row(2) = cam_point2(0) * cam2_from_world.row(2) - cam2_from_world.row(0);
A.row(3) = cam_point2(1) * cam2_from_world.row(2) - cam2_from_world.row(1);

const Eigen::JacobiSVD<Eigen::Matrix4d> svd(A, Eigen::ComputeFullV);
*xyz = svd.matrixV().col(3).hnormalized();  // V의 4번째(마지막) 열

이런 코드에서도 Ax = 0 에서 x를 구하지 않고, A를 svd해서 마지막 열을 구해서 답을 가져가게 된다

svd.matrixV().col(3)   → 해 x = [X, Y, Z, W]를 꺼냄
.hnormalized()         → W로 나눠 [X/W, Y/W, Z/W]를 구함
*xyz                   → 최종 3D 좌표를 저장
~~~

<br/>

  - k를 구하는 방법
    - EXIF 메타데이터 : 사진에 기록된 카메라 정보 활용
      - COLMAP에서 이것을 보고 판단한다
      - 만약에 이게 없을경우에는, 이미지 해상도를 이용해서 초점거리의 초기값을 임의로 추정한다
    - 초기값 추정 : 이미지 해상도를 기반으로 초기값 설정
    - Zhang's Calibration : 체커보드 촬영을 통해 직접 K를 추정하는 방법

<br/>

  - K를 알고 있을때와 모르고 있을때의 과정

~~~textt
EXIF 초점거리 정보 있음          EXIF 초점거리 정보 없음
          ↓                              ↓
    EXIF 기반 초기값                해상도 기반 초기값
     fx = 2628.57                    fx = 4800
          ↓                              ↓
    E, F, H 추정·검증                 F, H 추정·검증
          ↓                              ↓
          └──────────────┬───────────────┘
                         ↓
              카메라 자세 및 3D 점 복원
                         ↓
                Bundle Adjustment
                         ↓
              카메라 파라미터 추가 최적화

EXIF가 없고 신뢰할 만한 초점거리 정보도 없을 때는 초기 기하 검증에서 F와 H를 사용한다.
초기값이 부정확하면 복원이나 최적화에 실패할 수도있다


//////////////////////////////////////////////////////
//////////////////////////////////////////////////////


// EXIF 초점거리 정보가 있는 경우
사진에서 EXIF 정보 추출
    ↓
초점거리를 이용하여 K 초기값 생성
    ↓
사진에서 특징점 검출
    ↓
두 사진 사이의 대응점 후보 찾기

사진 A의 (1360, 740)
사진 B의 (1160, 740)
가 서로 대응점으로 되었다고 했을때,
이것들이 서로 매우 흡사하지만 틀린 연결일수도 있음,
그래서 이후에 에피폴라 기하학을 활용해서 검증한다
    ↓
K를 이용해 픽셀 좌표를 정규화

-> 이상황에서 현재, 픽셀좌표를 알고 있고 K도 추정해서 알고 있음
-> K의 역행렬을 곱해서 정규화 좌표를 알아 낸다
-> 이 점은 Z값에 따라서있는 모든 X,Y 좌표가 후보가 되는 것이다
-> 즉,각각의 x, y, z를 비율로만 알고 있고 정확한 지점을 알 수 없다.
    ↓
Essential Matrix E 직접 추정 + 잘못된 매칭 걸러내기
(F, H도 함께 추정하여 비교)

-> 아직 카메라 B가 카메라 A를 기준으로 어디에 있고 얼마나 회전했는지 모름
-> 대응점을 여러 개 활용해 두 카메라 사이의 기하학적 관계를 추정
-> 이때 에피폴라 제약식 사용(x₂ᵀ E x₁ = 0)
-> RANSAC을 활용
    ↓
상대 회전 R과 이동 방향 t 구하기
-> E를 분해하여 R, t 를 구함
    ↓
삼각측량 (Triangulation)을 통해 3D 좌표 구하기
-> 초기에 카메라 위치를 임의로 x축으로 1만큼 이동한 것을 통해서 z를 5를 구했다면
-> z값은 카메라 거리 1당 5배의 비례식으로 이동한다는 비례 정보일뿐이다 
    ↓
Bundle Adjustment를 통해 K, R, t, 3D 좌표 최적화
->지금까지 구한 값들에는 오차가 존재한다
- EXIF로 추정한 K의 오차
- 특징점 픽셀 좌표의 오차
- R, t를 추정하면서 발생한 오차
- 삼각측량으로 구한 3D 좌표의 오차
그래서 구해놓은 3D 좌표를 다시 이미지에 투영 한다

1.추정된 3D 좌표
2.추정된 R, t 적용
3.추정된 K 적용
4.예측 픽셀 좌표 = (1357, 743) <-> 실제 픽셀 좌표 = (1360, 740)


//////////////////////////////////////////////////////
//////////////////////////////////////////////////////


// EXIF 초점거리 정보가 없는 경우
사진의 해상도 확인
    ↓
경험적인 공식으로 K 초기값 생성
    ↓
사진에서 특징점 검출
    ↓
두 사진 사이의 대응점 후보 찾기
    ↓
F, H 추정 + 잘못된 매칭 걸러내기
    ↓
초기 3D 복원에 사용할 이미지 쌍 선택
    ↓
앞에서 추정해 둔 K를 이용해 좌표 정규화
    ↓
E 직접 추정
    ↓
상대 회전 R과 이동 방향 t 구하기
    ↓
Bundle Adjustment를 통해 K, R, t, 3D 좌표 최적화

~~~

<br/>

  - Fundamental Matrix F / Homography Matrix H
~~~text
// Fundamental Matrix F
사진 두 장에서 SIFT를 이용해 구한 대응점쌍 후보의 픽셀 위치만 가지고 확인한다

       사진 A의 v       사진 B의 v

P1        740      →       740
P2        600      →       600
P3        500      →       500
P4        300      →       300
P5        800      →       800
P6        400      →       400
P7        200      →       200
P8        900      →       900
P9        100      →       600 

이 데이터의 규칙을 찾는다.

v₁ = v₂
또는
v₂ - v₁ = 0

이걸 식으로 보여주면
p₂ᵀ F p₁ = 0

                    [ f11  f12  f13 ]   [ u₁ ]
[u₂, v₂, 1]     ×   [ f21  f22  f23 ] × [ v₁ ] = 0
                    [ f31  f32  f33 ]   [  1 ]

대응점 한 쌍을 확보할 때마다 F에 대한 방정식을
하나씩 만들 수 있다.

RANSAC을 사용하여 F를 찾는다

대응점 후보 1,000개 확보
    ↓
무작위로 7쌍 선택
    ↓
F 후보 계산
    ↓
전체 1,000개 대응점에 적용
    ↓
에피폴라 제약을 얼마나 잘 만족하는지 검사
    ↓
위 과정을 반복
    ↓
신뢰할 만한 F와 대응점 확보
    ↓
검증된 대응점들을 이용해 F 정교화


////////////////////////////////////////////////
////////////////////////////////////////////////
////////////////////////////////////////////////

// Homography Matrix H

동일한 포스터를 서로 다른 위치에서 촬영했다고 가정하자.
K, R, t, 실제 3D 좌표는 모르는 상태이며,
SIFT를 통해 얻은 픽셀 대응점만 알고 있다.

       사진 A             사진 B

P1   (  0,   0)   ↔   (100, 100)
P2   (100,   0)   ↔   (300, 100)
P3   (  0, 100)   ↔   (150, 200)
P4   (100, 100)   ↔   (250, 200)

핀홀 카메라 모델은
s[u, v, 1]ᵀ = K[R | t] [X, Y, Z, 1]ᵀ 이와 같은데
포스터 위의 모든 특징점은 동일한 평면에 존재하기 때문에 z값을 전부 0으로 정의할수 있다
s[u, v, 1]ᵀ = K[r₁ r₂ t] [X, Y, 1]ᵀ

여기서 K[r₁ r₂ t]를 하나의 3×3 행렬 M으로 합치면
s × p = M × P

동일한 포스터를 촬영한 사진 A와 B에 각각 적용하면
s₁ × p₁ = M₁ × P
s₂ × p₂ = M₂ × P

두 사진이 동일한 평면 위의 점 P를 공유하므로
P를 제거하여 두 사진 사이의 관계만 남길 수 있다.
(s₂ / s₁) × p₂ = M₂ × M₁⁻¹ × p₁
여기서

H = M₂ × M₁⁻¹
이라고 정의하면 최종적으로

s × p₂ = H × p₁
이것이 Homography Matrix H 가 된다


    [ u₂ ]   [ h11  h12  h13 ]   [ u₁ ]
s × [ v₂ ] = [ h21  h22  h23 ] × [ v₁ ]
    [  1 ]   [ h31  h32  h33 ]   [  1 ]

대응점 후보 확보
    ↓
RANSAC을 통해 무작위로 대응점 4쌍 선택
    ↓
H 추정
    ↓
사진 A의 특징점들에 H 적용
    ↓
사진 B의 예상 픽셀 좌표 계산
    ↓
실제 대응점과 예상 좌표 사이의 오차 확인
    ↓
위 과정을 반복하여 신뢰할 수 있는 H와 대응점 확보


////////////////////////////////////////////////
////////////////////////////////////////////////
////////////////////////////////////////////////

F와 H의 차이

[F] Fundamental Matrix

p₂ᵀ F p₁ = 0

사진 A의 점 → 사진 B의 에피폴라 선


[H] Homography Matrix

s × p₂ = H × p₁

사진 A의 점 → 사진 B의 예상 대응점 위치


H는 동일한 평면 위의 점들이라는 조건을 활용하기 때문에
대응점의 위치까지 직접 예측할 수 있다.

하지만 일반적인 3D 장면에서는 물체들이 서로 다른 평면과
깊이에 존재하기 때문에 하나의 H로 모든 대응점을 설명하기 어렵다.

따라서 COLMAP에서는 F와 H를 함께 추정하여 비교한다.

단, 카메라가 위치 이동 없이 회전만 하는 경우에도
H를 이용하여 서로 다른 깊이의 대응점을 설명할 수 있다.
~~~

<br/>

  - 정리
    - 핀홀 카메라 모델
      - 3D 물체가 사진의 어디에 찍히는가?
    - K의 역행렬
      - 해당 픽셀이 카메라에서 어느 방향을 가리키는가?
    - 에피폴라 기하학
      - 두 사진에서 동일한 물체의 관측점은 어떤 관계를 가지는가?
    - Essential Matrix
      - 그 관계를 정규화 좌표계에서 어떻게 표현하는가?
    - R, t
      - 두 카메라는 상대적으로 어떻게 배치되어 있는가?
    - 삼각측량
      - 그렇다면 물체는 실제로 어느 위치에 있는가?

<br/>

  - COLMAP 실행 후 구조

~~~text
vaultboy/
├── input/                          # 원본 이미지 (사용자 준비)
├── images/                         # ⭐ Undistorted 이미지 (학습에 사용)
├── sparse/                         # ⭐ 최종 COLMAP 재구성 (학습에 사용)
│   └── 0/
│       ├── cameras.bin            # 카메라 내부 파라미터
│       ├── images.bin             # 카메라 외부 파라미터 (포즈)
│       └── points3D.bin           # 초기 3D 포인트 클라우드
├── distorted/                     # ⚙️ COLMAP 중간 결과물
│   ├── database.db               # Feature 매칭 DB
│   └── sparse/
│       └── 0/
│           ├── cameras.bin        # 렌즈 왜곡 포함된 카메라
│           ├── images.bin
│           ├── points3D.bin
│           └── project.ini
├── stereo/                        # COLMAP dense reconstruction용
├── run-colmap-geometric.sh
└── run-colmap-photometric.sh


원본 사진 82장
  ↓ 특징점 추출과 사진 매칭
distorted/database.db
  ↓ 카메라 위치·방향과 3D 점 계산
distorted/sparse/0/
  ↓ 원본 사진의 렌즈 왜곡 보정
images/ + sparse/0/
  ├─ 지금 할 작업 → 3DGS 학습
  └─ 별도 작업 → COLMAP 밀집 재구성 → stereo/에 깊이·법선 맵



COLMAP 3.10 기준 하이퍼파라미터

1. 특징점 추출
   SiftExtraction.max_image_size     기본값 3200
   특징점을 찾을 때 사용할 이미지의 최대 변 길이.
   원본이 4000×3000이면 전체를 3200×2400으로 줄여서 처리한다.

   SiftExtraction.peak_threshold     기본값 약 0.0067
   낮추면 대비가 약한 부분에서도 특징점 후보를 더 많이 찾는다.

2. 사진 매칭
   SiftMatching.max_ratio            기본값 0.8
   높이면 가장 유사한 후보와 두 번째 후보가 비슷해도 매칭을 허용한다.
   후보가 늘어나는 만큼 잘못된 매칭도 늘 수 있다.

   SiftMatching.guided_matching      기본값 0
   1로 설정하면 기하 검증에서 구한 관계로 같은 두 사진을 다시 매칭한다.
   기본 기하 검증은 0에서도 실행된다.

3. 카메라 포즈 등록
   Mapper.abs_pose_min_num_inliers   기본값 30
   새 사진을 등록할 때 추정 포즈에 맞는 2D–3D 대응이 최소 30개 필요하다.
   새 사진의 2D 특징점과 기존에 삼각측량된 3D 점 사이의 대응을 센다.
   세번째 사진 C를 등록할때

4. 재구성 필터링
   Mapper.filter_max_reproj_error    기본값 4픽셀
   3D 점을 사진에 다시 투영한 위치와 실제 관측 위치 사이의 거리를 본다.
   오차가 4픽셀을 넘는 관측을 걸러낸다.
~~~


###### [COLMAP 다중시점 기하학 (Multiview Geometry)](#colmap-다중시점-기하학-multiview-geometry)
###### [Top](#top)

<br/>
<br/>

# Project Index

- [splat-scene-lab](https://github.com/BuMinKyoo/splat-scene-lab)
  - COLMAP을 활용한 카메라 자세 추정 및 3D 공간 복원
  - 3D Gaussian Splatting 학습 및 렌더링
  - 후속 논문 구현 및 성능 비교
  - Web Viewer를 통한 3D 공간 탐색

###### [Top](#top)

