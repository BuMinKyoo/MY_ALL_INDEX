<br/>

###### Top

- [Camera Calibration](#camera-calibration)
  - [Zhang's Calibration](#zhangs-calibration)
  - [Lens Distortion](#lens-distortion)
- [Stereo Vision](#stereo-vision)
  - [Stereo Calibration](#stereo-calibration)
  - [Stereo Rectification](#stereo-rectification)
  - [Stereo Matching](#stereo-matching)
  - [StereoBM & StereoSGBM](#stereobm--stereosgbm)
  - [Disparity Map & Depth Map](#disparity-map--depth-map)
  - [Point Cloud Generation](#point-cloud-generation)
- [COLMAP / Camera Calibration / Stereo Calibration 비교](#colmap--camera-calibration--stereo-calibration-비교)



<br/>
<br/>

# Camera Calibration
  - 카메라가 3D 공간을 2D 이미지로 투영하는 과정에서 사용되는 카메라 파라미터를 추정하는 과정
  - 실제 물체의 위치, 거리, 크기 등을 측정하기 위한 기초 작업
  - 3D Machine Vision, Robot Vision, Stereo Vision 등에서 사용
  - Camera Calibration을 통해 얻을 수 있는 정보
    - Intrinsic Parameter (내부 파라미터)
      - 초점거리 (fx, fy)
      - 주점 (cx, cy)
    - Extrinsic Parameter (외부 파라미터)
      - 캘리브레이션 이미지별 회전 행렬 R
      - 캘리브레이션 이미지별 이동 벡터 t
    - Distortion Coefficients (렌즈 왜곡 계수)
      - Radial Distortion (방사 왜곡)
      - Tangential Distortion (접선 왜곡)

<br/>

  - 카메라 투영 공식
~~~text
s[u, v, 1]ᵀ = K[R | t] [X, Y, Z, 1]ᵀ

X, Y, Z : 물체의 3D 월드 좌표
R       : 회전 행렬
t       : 이동 벡터
K       : 카메라 내부 파라미터
u, v    : 이미지 픽셀 좌표
s       : 스케일 계수 (카메라 기준 깊이 Zc)
~~~

<br/>

- K를 구하는 방법
  - EXIF 메타데이터
    - 사진에 기록된 카메라 정보를 활용하여 초기값 추정
  - 경험적 초기값 설정
    - 이미지 해상도를 기반으로 초기값 추정
  - Zhang's Calibration
    - 체커보드와 같은 평면 패턴을 촬영하여 직접 카메라
      내부 파라미터를 추정

<br/>

~~~text
double rms = cv::calibrateCamera(
    objectPoints,
    imagePoints,
    imageSize,
    K,
    D,
    rvecs,
    tvecs,
    cv::noArray(),
    cv::noArray(),
    errors
);


[매개변수 정리]
- 입력 (Input)
  objectPoints  : 사진별 체커보드의 실제 3D 월드 좌표
  imagePoints   : 사진별 검출된 2D 픽셀 좌표
  imageSize     : 원본 이미지 해상도

- 출력 (Output)
  K             : 카메라 내부 파라미터
                  (fx, fy, cx, cy)

  D             : 렌즈 왜곡 계수
                  (k₁, k₂, p₁, p₂, k₃)

  rvecs         : 사진별 회전 벡터 (외부 파라미터)
  tvecs         : 사진별 이동 벡터 (외부 파라미터)

  cv::noArray() : 내부 파라미터 추정 표준편차 출력 생략
  cv::noArray() : 외부 파라미터 추정 표준편차 출력 생략

  errors        : 사진별 재투영 RMS 오차 (단위 : pixel)

- 반환값 (Return)
  rms           : 전체 재투영 RMS 오차 (단위 : pixel)


[calibrateCamera() 내부 동작 과정]

체커보드의 3D 월드 좌표와 2D 픽셀 좌표 입력
    ↓
사진별 Homography Matrix H 계산
    ↓
여러 H를 이용하여 내부 파라미터 K 초기값 추정
    ↓
K와 평면 대응 관계를 이용하여
사진별 외부 파라미터 R, t 초기값 추정
    ↓
렌즈 왜곡 계수 D를 포함하여
재투영 오차가 최소화되도록 K, D, R, t 전체 최적화
    ↓
최적화된 결과를 출력 매개변수에 저장
    ↓
전체 재투영 RMS 오차 반환
~~~

<br/>

  - [Camera Calibration](#camera-calibration)
  - [Top](#top)

###### [Camera Calibration](#camera-calibration)
###### [Top](#top)

<br/>
<br/>

# Zhang's Calibration
  - Zhengyou Zhang이 제안한 카메라 캘리브레이션 방법
  - 실제 좌표를 알고 있는 평면 패턴을 여러 각도에서 촬영
  - 각 이미지에서 Homography Matrix H를 계산
  - 여러 개의 H를 이용하여 카메라 내부 파라미터 K를 추정
  - 이후 외부 파라미터와 렌즈 왜곡 계수를 추정하고 최적화

<br/>

  - Zhang's Calibration 전체과정
~~~text
- Zhang's Calibration 는 체커보드를 통해서 K를 구하게 된다.

- H를 구할 수 있는 이유
   -> 체커보드가 평면이고, 실제 좌표와 픽셀 좌표의 대응 관계를 알고 있기 때문
- H에서 K를 구할 수 있는 이유
   -> 체커보드를 아무리 회전시켜도 실제 3D 공간에서 두 축의 직교 관계와 동일한 길이가 유지되기 때문

체커보드의 실제 좌표 설정 (Z = 0)
-> 체커보드가 평면이므로 체커보드를 기준으로
   월드 좌표계를 설정하면 모든 교점의 Z 좌표를 0으로 설정할 수 있다.
단, 월드 좌표의 Z가 0이라는 의미이며,
   카메라 기준 깊이 Zc는 0이 아니다.
    ↓
동일한 카메라로 여러 각도에서 체커보드 촬영
    ↓
각 사진에서 체커보드 교점의 픽셀 좌표 검출
    ↓
실제 좌표와 픽셀 좌표의 대응 관계 확보
    ↓
각 사진의 Homography Matrix H 계산

-> 투영방정식에서
                         [ X ]
    [ u ]                [ Y ]
s × [ v ] = K[r₁ r₂ r₃ t] [ Z ]
    [ 1 ]                [ 1 ]

-> 체커보드가 평면이라 모든 Z 좌표를 0으로 가능
                         [ X ]
    [ u ]                [ Y ]
s × [ v ] = K[r₁ r₂ r₃ t] [ 0 ]
    [ 1 ]                [ 1 ]

-> 따라서

s[u, v, 1]ᵀ = K[r₁ r₂ t] [X, Y, 1]ᵀ
 (u, v) : 사진에 찍힌 픽셀 좌표
 (X, Y) : 체커보드의 실제 평면 좌표

    ↓
H ~ K[r₁ r₂ t]
-> s[u, v, 1]ᵀ = H[X, Y, 1]ᵀ
    ↓
H구하기
특징쌍이 4개 이상 된다면 구할수 있게 된다
미지수 8 개를 구한다

    [ a  b  c ]
H = [ d  e  f ]
    [ g  h  1 ]

3행 3열이 1인 이유는, 이 값은 H를 스케일링 한것과 같은데,
스케일링은 몇을 해도 결국 전부 다 비율로 변하기 때문에 의미 없음
    ↓
여러 각도에서 체커보드를 촬영해서
각각의 H값을 확보한다
    ↓
여러 H값들을 이용해서
각각의 H를 회전 행렬의 두 가지 성질 활용한다
  1. 두 축은 서로 직교한다. (K⁻¹h₁)ᵀ(K⁻¹h₂) = 0
  2. 두 축의 길이는 동일하다. ||K⁻¹h₁||² = ||K⁻¹h₂||²
    ↓
여러 H들을 2가지 수학적 성질을 이용하면 K값들을 하나씩 하나씩 찾을 수 있다
여러 사진의 제약식을 이용하여 K 추정
    ↓
각 사진의 외부 파라미터 R, t 추정

H ~ K[r₁ r₂ t]
양변에 K⁻¹을 곱하면
K⁻¹H ~ [r₁ r₂ t]

    [ h₁₁  h₁₂  h₁₃ ]
H = [ h₂₁  h₂₂  h₂₃ ]
    [ h₃₁  h₃₂  h₃₃ ]

  = [ h₁  h₂  h₃ ]

-> K⁻¹h₁ ~ r₁
-> K⁻¹h₂ ~ r₂
-> K⁻¹h₃ ~ t
스케일을 곱해주면

r₁ = λ × K⁻¹h₁
r₂ = λ × K⁻¹h₂
t  = λ × K⁻¹h₃


1. K를 알고 있다.
   → K⁻¹도 계산할 수 있다.

2. H를 알고 있다.
   → h₁, h₂, h₃도 알고 있다.
      (H의 각 열벡터)

3. K⁻¹과 h₁을 알고 있다.
   → λ도 계산할 수 있다.

   λ = 1 / ||K⁻¹h₁||

    ↓
렌즈 왜곡 계수 추정
    ↓
재투영 오차를 최소화하도록 전체 파라미터 최적화
    ↓
Camera Calibration 완료
~~~


###### [Zhang's Calibration](#zhangs-calibration)
###### [Camera Calibration](#camera-calibration)

<br/>
<br/>

# Lens Distortion
  - 이상적인 핀홀 카메라 모델에서 예상한 픽셀 위치와 실제 렌즈를 통해 형성되는 픽셀 위치 사이에 체계적인 차이가 발생하는 현상
  - 발생 원인
    - 실제 카메라는 빛의 굴절을 이용하는 렌즈를 사용하며, 렌즈는 곡면으로 이루어져 있다. 그래서 물체가 카메라 정면에 있을 때와 카메라 시야 가장자리에 있을 때는 빛이 렌즈에 들어오는 각도와 통과하는 경로가 달라진다.
    - 렌즈의 곡률, 굴절률, 배치, 조리개 위치 등에 의해, 시야 내 위치에 따라 확대율이 달라질 수 있음
  - 실제 공간의 직선이 이미지에서 곡선으로 나타날 수 있음
  - 내부 파라미터 K만으로는 표현하기 어려움
  - 별도의 왜곡 계수(Distortion Coefficients)가 필요
  - 대표적인 렌즈 왜곡 종류
    - Radial Distortion (방사 왜곡)
    - Tangential Distortion (접선 왜곡)

<br/>

  - Radial Distortion (방사 왜곡)
~~~text
// Radial Distortion (방사 왜곡)
- 왜곡 중심을 기준으로 각 픽셀의 위치가 중심 방향 또는 바깥 방향으로 이동하는 현상

3D 카메라 좌표
(X, Y, Z)
    ↓
정규화 좌표 계산
x = X/Z
y = Y/Z
    ↓
중심으로부터의 거리 계산
r² = x² + y²
    ↓
방사 왜곡 비율 계산
L(r) = 1 + k₁r² + k₂r⁴ + k₃r⁶
-> 1이 있는 이유는 중심 부근에서는 r이 0이 되니까 1만남는데, 원래 좌표 배율유지로 사용
-> k가 여러개가 필요할수도 있고 하나만 있어도 될 수도 있음 렌즈 왜곡 특성에 따라 다름
    ↓
왜곡된 정규화 좌표 계산
xd = x × L(r)
yd = y × L(r)
    ↓
카메라 내부 파라미터 K 적용
u = fx × xd + cx
v = fy × yd + cy
    ↓
최종 픽셀 좌표

///////////////////////

// 왜곡 계수 k 계산하기

Zhang's Calibration을 통해 K와 R, t의 초기값을 구했다고 가정하면
왜곡이 없을경우에, 체커보드의 실제 좌표를 알고 있음으로
이상적인 픽셀 위치를 계산할 수 있다
그것을 실제 촬영된 픽셀좌표와 비교해서 찾아낸다
~~~

<br/>

  - Tangential Distortion(접선 왜곡)
~~~text
// 접선 왜곡 발생이유
-> 이미지 센서의 정렬이 어긋난 경우

        렌즈        이미지 센서
         )(            ／
─────────)(───────────／
         )(          ／

방사 왜곡은 중심을 기준으로 대칭적으로 발생하지만,
접선 왜곡은 위치와 방향에 따라 비대칭적으로 발생

p₁, p₂
-> 방사 왜곡의 정도를 k₁, k₂, k₃로 표현했던 것처럼 접선 왜곡의 정도와 방향을 표현하는 두 개의 계수
- p₁ — 주로 Y축 방향의 비대칭 왜곡에 관계하는 계수
- p₂ — 주로 X축 방향의 비대칭 왜곡에 관계하는 계수

접선 왜곡 계수 또한 Camera Calibration 과정에서 자동으로 추정되게 된다
~~~

<br/>

  - Undistortion(왜곡 보정)
~~~text
빈 이미지의 픽셀 좌표 선택
(1360, 340)
    ↓
K⁻¹ 적용
    ↓
정규화 좌표
(0.4, -0.2)
    ↓
D를 이용하여 왜곡 공식 적용
    ↓
왜곡된 정규화 좌표
(0.38, -0.19)
    ↓
K 적용
    ↓
왜곡된 실제 촬영 원본 이미지의 픽셀 좌표 확보
(1340, 350)
    ↓
해당 위치의 RGB 값을 가져옴
    ↓
빈 이미지의 (1360, 340)에 저장
~~~

###### [Lens Distortion](#lens-distortion)
###### [Camera Calibration](#camera-calibration)

<br/>
<br/>

# Stereo Vision

~~~text
// Stereo Vision
  - 서로 다른 위치에서 촬영한 두 이미지를 이용하여 물체의 깊이(Depth)를 구하는 기술
  - 사람이 두 눈을 이용해서 거리감을 느끼는 것과 같은 원리
  - 삼각측량(Triangulation)을 기반으로 한다.
  - 두 카메라 사이의 실제 거리를 알고 있기 때문에 물체의 실제 깊이를 구할 수 있다.
  - Stereo Vision의 기본 원리
    - 손가락을 얼굴 앞에 두고 왼쪽 눈과 오른쪽 눈을 번갈아 감아 보면, 손가락의 위치가 다르게 보인다
    - 손가락이 가까이 있으면 위치 변화가 크게 보인다.
    - 손가락이 멀리 있으면 위치 변화가 작게 보인다.
    - 이러한 두 이미지 사이의 위치 차이를 시차(Disparity)라고 한다.


COLMAP과 Stereo Vision의 차이
COLMAP에서는 실제 카메라 사이의 거리를 알지 못하기 때문에
두 카메라 사이의 거리를 임의로 1로 설정하여 3D 공간을 복원할 수 있다.
카메라 사이의 거리 1이 실제로 1m인지, 10cm인지 알 수 없다.
Stereo Vision에서는 두 카메라 사이의 실제 거리를 알고 시작한다 == Baseline

Stereo Vision의 기본 깊이 계산 공식
     fx × B
Z = ────────
        d

Z  : 물체의 깊이(Depth)
fx : 픽셀 단위 초점거리
B  : 두 카메라 사이의 실제 거리(Baseline)
d  : 시차(Disparity)
d = uL - uR

d  : Disparity(시차)
uL : 왼쪽 이미지의 x 픽셀 좌표
uR : 오른쪽 이미지의 x 픽셀 좌표

왼쪽 카메라 투영공식
uL = fx × (X / Z) + cx
오른쪽 카메라 투영공식
uR = fx × ((X - B) / Z) + cx

이 두식을 빼서 시차를 구하는과정에서
     fx × B
Z = ────────
        d
이 식을 정립 할 수 있다
~~~

  - [Stereo Calibration](#stereo-calibration)
  - [Stereo Rectification](#stereo-rectification)
  - [Stereo Matching](#stereo-matching)
  - [StereoBM & StereoSGBM](#stereobm--stereosgbm)
  - [Disparity Map & Depth Map](#disparity-map--depth-map)
  - [Point Cloud Generation](#point-cloud-generation)

<br/>

###### [Stereo Vision](#stereo-vision)
###### [Top](#top)

<br/>
<br/>

# Stereo Calibration
  - Camera Calibration 은 카메라가 1대이지만, Stereo Calibration 은 카메라 2대를 1대처럼 묶어놓고 움직인다고 보면 된다
  - 그래서, 각카메라와 물체의 R, T가 아니라 두 카메라 사이의 상대적인 R, T를 구한다

<br/>

  - Stereo Calibration 과정
~~~text
두 카메라를 고정
    ↓
실제 한 칸의 크기를 알고 있는 체커보드 준비
체커보드의 위치와 각도를 변경하면서 여러쌍 사진 촬영
    ↓
각 카메라의 Camera Calibration
    ↓
Homography Matrix H 를 통해서
K의 초기값을 구하고,
이후 R, t와 왜곡 계수 D를 추정하여 전체 최적화를 진행

K₁, D₁, K₂, D₂ 확보
사진별 R₁, t₁, R₂, t₂ 확보
    ↓
Stereo Calibration
-> 두 카메라 사이의 상대적인 R, T를 계산하는것
-> 현재 두 카메라가 모두 동일한 체커보드를 기준으로 자신의 좌표계를 알고있음
-> 두 카메라 사이의 상대적인 R, T를 계산하려면
-> 왼쪽 카메라 좌표를 체커보드 좌표로 변환한 다음, 다시 오른쪽 카메라 좌표로 변환 하면 됨

왼쪽 카메라 좌표 ->  R₁, t₁의 역변환 -> 체커보드 월드 좌표
-> R₂, t₂ 적용 -> 오른쪽 카메라 좌표

-> 이걸 수학적으로 표현하면
R = R₂ R₁ᵀ
t = t₂ - R t₁
    ↓
Baseline 구하기
-> Stereo Calibration 에서는 월드 좌표 0,0,0을 왼쪽 카메라에 둔다
-> 그렇게 되면, 
-> P_R = R P_L + t 에서 P_L이 0 이기 때문에
t가 오른쪽 카메라 기준에서 바라본 왼쪽 카메라의 중심 좌표가 된다

-> 3차원 두 점 사이의 거리 공식
A = (x₁, y₁, z₁)
B = (x₂, y₂, z₂)
거리 = √((x₂-x₁)² + (y₂-y₁)² + (z₂-z₁)²)

실제 계산
t = (-10, 0, 0) cm
Baseline = √((-10)² + 0² + 0²)
         = 10cm
~~~

<br/>

  - 두 카메라 사이의 상대적인 회전 관계 구하기
~~~text
     체커보드
                    ●
                   / \
                  /   \
               R_L     R_R
                /       \
               /         \
              ●───────────●
           Camera L    Camera R

                   R = ?

체커보드 → 왼쪽 카메라   : +30° 회전
체커보드 → 오른쪽 카메라 : +40° 회전

왼쪽 카메라 좌표계
        ↓
      -30° (R_L⁻¹)
        ↓
체커보드 좌표계
        ↓
      +40° (R_R)
        ↓
오른쪽 카메라 좌표계

최종 회전 = -30° + 40° = +10°
R = R_R × R_L⁻¹
R = R_R × R_Lᵀ

이동벡터는 회전에 있을경우에는,
왼쪽 카메라의 이동 벡터를 오른쪽 카메라의 좌표축 방향에 맞춰줘야 한다
t = t_R - R × t_L
~~~

<br/>

  - 두 카메라의 상대적인 R,t가 없다면?
  - 두 카메라의 상대적인 R,t를 구하는이유
~~~text
현재 알고 있는것

-> 카메라의 월드좌표
-> 카메라의 외부파라미터
-> 카메라의 내부파라미터
-> 각 카메라에서 물체의 2d좌표

하지만 여기서 이미 
-> 카메라의 월드좌표
-> 각 카메라에서 물체의 2d좌표
를 알고 있기 때문에 

삼각측량으로 물체의 월드좌표를 구할수 있음

만약 2개의 카메라를 하나의 카메라처럼 이동하면서 찍어도
월드좌표까지 똑같이 이동시키게 되면 물체의 월드좌표를 구할수 있게 된다
그대신 현실에서의 위치는 바뀌는 거고 움직인 월드 좌표를 보정해야 한다

그렇다면 왜 두 카메라의 상대적인 R,t를 구하는가?
1. 고정된 외부 월드 좌표계에 의존하지 않고 물체의 3D 좌표를 구하기 위해서
2. Baseline을 구하기 위해서
3. Stereo Rectification을 하기 위해서
-> Stereo Matching 과정에서 대응점의 탐색 범위를
   2차원에서 1차원으로 줄일 수 있다.
~~~

###### [Stereo Calibration](#stereo-calibration)
###### [Stereo Vision](#stereo-vision)


<br/>
<br/>

# Stereo Rectification


###### [Stereo Rectification](#stereo-rectification)
###### [Stereo Vision](#stereo-vision)

<br/>
<br/>

# Stereo Matching


###### [Stereo Matching](#stereo-matching)
###### [Stereo Vision](#stereo-vision)

<br/>
<br/>

# StereoBM & StereoSGBM

###### [StereoBM & StereoSGBM](#stereobm--stereosgbm)
###### [Stereo Vision](#stereo-vision)


<br/>
<br/>

# Disparity Map & Depth Map

###### [Disparity Map & Depth Map](#disparity-map--depth-map)
###### [Stereo Vision](#stereo-vision)


<br/>
<br/>

# Point Cloud Generation

###### [Point Cloud Generation](#point-cloud-generation)
###### [Stereo Vision](#stereo-vision)


<br/>
<br/>

















# COLMAP / Camera Calibration / Stereo Calibration 비교

~~~text
// COLMAP / Camera Calibration / Stereo Calibration 비교

[COLMAP]

- 물리적인 카메라
  - 카메라 1대로도 가능

- 촬영 시점
  - 여러 위치와 방향에서 촬영

- 물체의 3D 좌표
  - 처음에는 알고 있지 않음

- 주요 목적
  - 카메라 자세 추정
  - 3D 공간 복원

- 실제 거리 기준
  - 사진만으로는 상대적인 거리만 확보 가능
  - 실제 거리를 구하려면 추가적인 길이 기준 필요


--------------------------------------------------


[Camera Calibration]

- 물리적인 카메라
  - 카메라 1대

- 촬영 시점
  - 카메라와 체커보드 사이의 상대적인 자세를 변경하며 촬영

- 물체의 3D 좌표
  - 체커보드의 3D 좌표를 알고 있음

- 주요 목적
  - 내부 파라미터 K 추정
  - 렌즈 왜곡 계수 D 추정
  - 사진별 외부 파라미터 R, t 추정

- 실제 거리 기준
  - 체커보드 한 칸의 실제 크기를 이용하여 확보 가능
  - K를 구하는 것만 목적이라면 실제 크기를 몰라도 됨


--------------------------------------------------


[Stereo Calibration]

- 물리적인 카메라
  - 일반적으로 카메라 2대

- 촬영 시점
  - 두 카메라의 상대적인 위치와 방향을 고정
  - 체커보드의 위치와 각도를 변경하며 여러 쌍의 사진 촬영

- 물체의 3D 좌표
  - 체커보드의 3D 좌표를 알고 있음

- 주요 목적
  - 두 카메라 사이의 상대적인 회전 행렬 R 추정
  - 두 카메라 사이의 상대적인 이동 벡터 t 추정
  - Baseline 확보

- 실제 거리 기준
  - 체커보드 한 칸의 실제 크기를 이용하여 확보 가능
  - Baseline = ||t||


~~~


~~~text
// 카메라 투영 공식을 기반으로 한 개념 비교

[카메라 투영 공식]

s[u, v, 1]ᵀ = K[R | t][X, Y, Z, 1]ᵀ

K       : 카메라 내부 파라미터
R       : 회전 행렬
t       : 이동 벡터
X, Y, Z : 3D 월드 좌표
u, v    : 2D 이미지 픽셀 좌표
s       : 스케일 계수 (카메라 기준 깊이 Zc)

※ 렌즈 왜곡은 별도로 고려한다.


--------------------------------------------------


1. Projection (투영)

알고 있는 정보
- K
- R, t
- 3D 월드 좌표

구하려는 정보
- 2D 이미지 픽셀 좌표

3D 공간에 존재하는 물체가 사진의 어디에 찍히는지 계산한다.


--------------------------------------------------


2. PnP (Perspective-n-Point)

알고 있는 정보
- K
- 3D 월드 좌표
- 대응하는 2D 이미지 픽셀 좌표

구하려는 정보
- R, t

알고 있는 3D 점들이 사진의 해당 픽셀에 찍히려면
카메라가 어디에 있고 어떤 방향을 바라봐야 하는지 추정한다.


--------------------------------------------------


3. Camera Calibration

알고 있는 정보
- 체커보드의 3D 좌표
- 여러 사진에서 검출한 2D 교점 좌표

구하려는 정보
- K
- D
- 사진별 R, t

여러 각도에서 촬영한 평면 패턴을 이용하여
카메라 내부 파라미터와 렌즈 왜곡 계수,
사진별 외부 파라미터를 추정한다.


--------------------------------------------------


4. Essential Matrix (E)

알고 있는 정보
- 두 카메라의 K
- 두 사진 사이의 2D 대응점

구하려는 정보
- 두 카메라 사이의 상대적인 회전 R
- 두 카메라 사이의 상대적인 이동 방향 t

두 사진의 에피폴라 기하 관계를 이용하여
상대적인 카메라 자세를 추정한다.

이동 벡터의 실제 크기는 알 수 없다.


--------------------------------------------------


5. Triangulation (삼각측량)

알고 있는 정보
- 두 카메라의 K
- 두 카메라의 R, t
- 두 사진 사이의 2D 대응점

구하려는 정보
- 3D 좌표

각 카메라에서 동일한 물체를 바라보는 광선을 이용하여
물체의 3D 위치를 계산한다.

복원된 3D 좌표의 단위는 카메라 위치의 단위를 따른다.


--------------------------------------------------


6. Stereo Calibration

알고 있는 정보
- 체커보드의 3D 좌표
- 좌우 사진에서 검출한 2D 교점 좌표
- 각 카메라의 K, D (사전에 확보한 경우)

구하려는 정보
- 두 카메라 사이의 상대적인 R, t
- Baseline

추가적으로 E, F도 계산할 수 있다.

동일한 체커보드를 관측한 두 카메라의 정보를 이용하여
두 카메라 사이의 상대적인 위치와 방향을 추정한다.


--------------------------------------------------


[핵심 정리]

Projection
3D 좌표 + 카메라 정보 → 2D 좌표

PnP
3D 좌표 + 2D 좌표 + K → R, t

Camera Calibration
여러 장의 3D-2D 대응점 → K, D, 사진별 R, t

Essential Matrix
2D-2D 대응점 + K → 상대 회전, 이동 방향

Triangulation
2D-2D 대응점 + 카메라 투영 정보 → 3D 좌표

Stereo Calibration
좌우 카메라의 체커보드 관측 정보 → 카메라 사이의 R, t
~~~

###### [COLMAP / Camera Calibration / Stereo Calibration 비교](#colmap--camera-calibration--stereo-calibration-비교)
###### [Top](#top)



