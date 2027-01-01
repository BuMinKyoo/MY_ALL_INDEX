<br/>

###### Top

- [Camera Calibration](#camera-calibration)
  - [Zhang's Calibration](#zhangs-calibration)
  - [Lens Distortion](#lens-distortion)
- [Stereo Vision](#stereo-vision)
  - [Stereo Calibration & Rectification](#stereo-calibration--rectification)
  - [Stereo Matching](#stereo-matching)
  - [3D Reconstruction](#3d-reconstruction)
- [COLMAP / Camera Calibration / Stereo Calibration 비교](#colmap--camera-calibration--stereo-calibration-비교)
- [Structured Light](#structured-light)
  - [Gray Code](#gray-code)
  - [Phase Shifting](#phase-shifting)
- [Laser Triangulation](#laser-triangulation)
  - [Laser Line Scanning](#laser-line-scanning)
- [Point Cloud Processing](#point-cloud-processing)
  - [Point Cloud Filtering](#point-cloud-filtering)
  - [Neighbor Search & Normal Estimation](#neighbor-search--normal-estimation)
  - [Point Cloud Segmentation](#point-cloud-segmentation)
- [Point Cloud Registration](#point-cloud-registration)
  - [Rigid Transformation](#rigid-transformation)
  - [Initial Alignment](#initial-alignment)
  - [ICP (Iterative Closest Point)](#icp-iterative-closest-point)
  - [Registration Evaluation](#registration-evaluation)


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
위의 H를  H = [h₁ h₂ h₃] 열 벡터로 표현하고
H에는 K도 들어 있는 상황이니 K를 분리하면
H = λK[r₁ r₂ t]
그렇다면

h₁ = λK × r₁
h₂ = λK × r₂
h₃ = λK × t

k의 역행렬을 곱한다

K⁻¹h₁ = λr₁
K⁻¹h₂ = λr₂
K⁻¹h₃ = λt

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

λ가 만약 5라면 t = (0, 0, 5) 가 되는데 이는
체커보드의 5칸 배수로 z값이 정해진다는 의미이다
카메라 기준으로 체커보드의 원점이 z축 방향으로 5칸만큼 떨어져 있다는것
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

<br/>

  - [Stereo Calibration & Rectification](#stereo-calibration--rectification)
  - [Stereo Matching](#stereo-matching)
  - [3D Reconstruction](#3d-reconstruction)

###### [Stereo Vision](#stereo-vision)
###### [Top](#top)

<br/>
<br/>

# Stereo Calibration & Rectification
  - Stereo Calibration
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

  - Stereo Rectification
    - 두 카메라에서 촬영한 이미지를 기하학적으로 변환하여, 동일한 물체의 대응점이 두 이미지에서 같은 가로줄에 위치하도록 정렬하는 과정
    - 두 카메라가 동일한 방향을 바라보고 수평으로 배치되어 있는 환경을 수학적으로 만들어 주는 과정
    - 이미지를 정렬하여 동일한 물체의 대응점이 같은 y 좌표를 가지도록 만드는 것
    - 왜 이미지를 수평으로 정렬해야 하는가?
      - 대응점을 쉽게 찾기 위해서
      - 간단한 깊이 계산 공식을 사용하기 위해서

<br/>

  - 두 카메라 사이의 R, t를 이용해서 어떻게 정렬하는가
~~~text
Stereo Calibration 을 통해 확보한 정보

K₁, D₁ : 왼쪽 카메라 내부 파라미터 및 왜곡 계수
K₂, D₂ : 오른쪽 카메라 내부 파라미터 및 왜곡 계수

R      : 두 카메라 사이의 상대적인 회전
t      : 두 카메라 사이의 상대적인 이동

Baseline = ||t||

1. 두 카메라의 회전 방향을 일치시킨다
-> 두 카메라 사이의 회전 관계인 R을 통해서 두 카메라의 방향을 중간 방향으로 맞출 수 있다
2. 두 카메라 사이의 Baseline을 X축으로 설정한다
-> 두 카메라의 회전을 중간으로 맞춰도 설치 높이가 다르거나 앞뒤로 다를수 있기 때문에,
-> 이동 백터 t를 통해서 좌표계의 x축을 재 설정 한다
-> t를 보고 x축을 얼마나 회전해야 할지 회전행열을 구한다
-> 이렇게 하면 두 카메라가 수평으로 배치된 것처럼 표한할 수 있다

[기존 좌표축]
        Y
        ↑
        │                 ● Camera R
        │               /
        │             /
        │           /
        ●────────────────────→ X
     Camera L

[새로운 좌표축]
                         ● Camera R
                       /   ↗ 새로운 X축
                     /
                   /
                 /
        Camera L ●

3. 새로운 카메라 내부 파라미터 설정
-> 카메라 방향을 일치시켰더라도,
-> 두 카메라의 초점거리와 주점이 다르면 픽셀 좌표가 달라질 수 있다

이렇게 3가지를 거치게 되면, y좌표가 동일해진다
~~~

<br/>

  - Stereo Rectification 에서 얻는것
~~~text
R₁, R₂, P₁, P₂, Q 행렬을 얻게 된다

R  : 실제 왼쪽 카메라 → 실제 오른쪽 카메라의 회전 관계
R₁ : 실제 왼쪽 카메라 → 가상 왼쪽 카메라의 회전 관계
R₂ : 실제 오른쪽 카메라 → 가상 오른쪽 카메라의 회전 관계

s[u, v, 1]ᵀ = K[R | t][X, Y, Z, 1]ᵀ 에서
P = K[R | t]
따라서
s[u, v, 1]ᵀ = P[X, Y, Z, 1]ᵀ
P₁과 P₂는 정렬이 완료된 가상 카메라에서 사용하는 투영 행렬이다
-> P안에 있는 K는 새롭게 설정된 가상 카메라의 내부 파라미터 K가 들어있다



<Q에 대한 설명>
체커보드로 내부파라미터 k를 구했고, 카메라 각각의 ,r,t를 구해놓아서
카메라가 월드 좌표 어디에 있는지 찾아 놓았을 때,
그 상태에서 물체를 놧을때도 지금 가지고 있는 정보로 사실 삼각측량을 할 수 는 있음
왜냐하면 카메라의 k를 알고, 월드좌표를 알고, 각각 카메라에서 찍은 2d좌표를 알고 있으니까
이건 colmap에서 배운 기하학 방법

하지만,
Stereo Vision에서 한것은,
- 카메라 내부 파라미터 K
- 카메라 사이의 상대적인 R, t
- Baseline
이걸 통해서도 더 쉽게 물체의 3d 점을 찾을수 있음

STEP 1. 시차 구하기
STEP 2. 깊이 구하기
STEP 3. 물체의 3D 좌표 구하기

Q는 여기서 2,3을 함께 행렬로 묶어 놓은 것

[직접 공식을 이용하는 방법]
u, v, d
    ↓
Z = fx × B / d
    ↓
X = (u - cx) × Z / fx
Y = (v - cy) × Z / fy
    ↓
(X, Y, Z)

[Q 행렬을 이용하는 방법]
u, v, d
    ↓
Q 행렬 곱셈
    ↓
W로 나누기
    ↓
(X, Y, Z)
~~~

<br/>

  - 실제 이미지의 픽셀은 어떻게 이동시키는가
~~~text
정렬된 빈 이미지의 픽셀 좌표 선택
    ↓
새로운 내부 파라미터 K'⁻¹ 적용
    ↓
가상 카메라 기준 정규화 좌표 획득
    ↓
Rectification 회전 행렬의 역변환
    ↓
원래 카메라 기준 광선 방향 획득
    ↓
Z로 나누어 정규화
    ↓
기존 왜곡 계수 D를 이용하여 왜곡 공식 적용
    ↓
기존 내부 파라미터 K 적용
    ↓
실제 촬영 원본 이미지의 픽셀 좌표 확보
    ↓
해당 위치의 RGB 값을 가져옴
    ↓
정렬된 빈 이미지에 저장
~~~

<br/>

  - 삼각측량 비교
~~~text
일반적인 삼각측량 (Triangulation)

알고 있는 정보
- K₁, K₂
- R₁, t₁ (월드 → 왼쪽 카메라)
- R₂, t₂ (월드 → 오른쪽 카메라)
- 각 이미지에서 사과의 픽셀 좌표
    ↓
두 카메라의 광선을 월드 좌표계로 변환
    ↓
삼각측량
    ↓
사과의 3D 월드 좌표 확보

/////////////////////////////////
/////////////////////////////////

Stereo Rectification을 이용한 삼각측량

K₁, K₂, D₁, D₂
두 카메라 사이의 상대적인 R, t
Baseline = ||t||
    ↓
Stereo Rectification
    ↓
수평 정렬된 이미지 확보
    ↓
STEP 1. 시차 구하기
d = uL - uR
    ↓
STEP 2. 깊이 구하기
Z = fx × B / d
    ↓
STEP 3. 3D 좌표 구하기
X = (u - cx) × Z / fx
Y = (v - cy) × Z / fy
    ↓
물체의 3D 좌표 확보
~~~

  - doffs
~~~text
우리는 위에서 깊이를 구하는 식을

     fx × B
Z = ────────
        d

으로 정의하였으나, 이것은 두 카메라의 x축 주점(cx)이
동일한 것을 기준으로 한 것이다.


Stereo Rectification을 진행할 때,
두 카메라의 내부 파라미터 K가 다르기 때문에
새로운 가상 카메라의 내부 파라미터 K₁', K₂'를 설정한다.

이때 두 카메라의 초점거리와 y축 주점(cy)은 동일하게 설정하지만,
x축 주점(cx)은 서로 다르게 설정할 수 있다.


[왜 x축 주점까지 동일하게 설정하지 않는가?]

Stereo Rectification의 목적은 동일한 물체의 대응점이
두 이미지에서 동일한 y 좌표를 가지도록 하는 것이다.

왼쪽 카메라
vL = fy × (Y / Z) + cy

오른쪽 카메라
vR = fy × (Y / Z) + cy

위 식에서 알 수 있듯이 cx는 y 좌표에 영향을 주지 않는다.

또한 Stereo Rectification 과정에서 이미지를 회전시키고
새로운 가상 카메라의 이미지 평면에 재투영하면
기존 이미지의 일부가 잘리거나 빈 영역이 발생할 수 있다.

이때 두 카메라의 cx까지 동일하게 설정하도록 제한하면
사용할 수 있는 유효한 이미지 영역이 줄어들 수 있다.

따라서 좌우 카메라의 cx를 서로 다르게 설정하여
유효한 이미지 영역을 최대한 확보할 수 있도록 한다.

OpenCV에서는 CALIB_ZERO_DISPARITY 옵션을 통해
두 카메라의 cx까지 동일하게 설정할 수도 있다.


[doffs (Disparity Offset)]

Stereo Rectification 이후 새롭게 설정된
두 가상 카메라의 x축 주점 차이를 의미한다.

doffs = cxR - cxL


[doffs를 고려한 깊이 계산 공식]

왼쪽 카메라 투영 공식
uL = fx × (X / Z) + cxL

오른쪽 카메라 투영 공식
uR = fx × ((X - B) / Z) + cxR


두 식을 빼면

d = uL - uR

  = fx × (X / Z) + cxL
    - fx × ((X - B) / Z) - cxR

  = fx × B / Z + cxL - cxR


기존에는 cx가 동일하기 때문에 서로 상쇄되었지만
cx가 다른 경우에는 주점의 차이가 남게 된다.

d + (cxR - cxL) = fx × B / Z

doffs = cxR - cxL

d + doffs = fx × B / Z


따라서 최종 깊이 계산 공식은

       fx × B
Z = ─────────────
      d + doffs


두 카메라의 x축 주점이 동일한 경우에는

doffs = cxR - cxL = 0

     fx × B
Z = ────────
        d

기존에 공부했던 깊이 계산 공식과 동일해진다.
~~~

###### [Stereo Calibration & Rectification](#stereo-calibration--rectification)
###### [Stereo Vision](#stereo-vision)

<br/>
<br/>

# Stereo Matching
  - 두 이미지에서 동일한 3D 지점에 대응하는 픽셀을 찾는 과정
  - 위의 단계들에서, 시차를 픽셀로 찍어 서로 바로 비교했는데 바로 그 점을 찾는단계라고 생각하면된다

<br/>

  - SIFT Matching과 Stereo Matching의 차이
~~~text
// SIFT Matching
사진 A                    사진 B
┌──────────────┐        ┌──────────────┐
│  ●           │        │       ●      │
│         ●    │        │  ●           │
│     ●        │        │          ●   │
│            ● │        │      ●       │
└──────────────┘        └──────────────┘
    ↓
SIFT Feature Extraction
특징점 검출
    ↓
각 특징점의 주변 정보를 이용하여
128차원의 Descriptor 생성
    ↓
Descriptor 간의 유사도 비교
    ↓
Ratio Test
    ↓
RANSAC을 이용한 기하학적 검증
    ↓
신뢰할 수 있는 대응점 확보
-> SIFT는 이미지의 모든 픽셀을 매칭하지 않고 특징이 뚜렷한 지점들을 검출해서 매칭
-> COLMAP에서 얻을 수 있었던 것이 Sparse Point Cloud(희소 점군)

///////////////////////////////////
///////////////////////////////////

// Stereo Matching
[Dense Stereo Matching]
┌──────────────────┐
│ ● ● ● ● ● ● ● ●  │
│ ● ● ● ● ● ● ● ●  │
│ ● ● ● ● ● ● ● ●  │
│ ● ● ● ● ● ● ● ●  │
│ ● ● ● ● ● ● ● ●  │
└──────────────────┘
이미지 전체의 픽셀에 대해 깊이를 구한다
이렇게 이미지 전체에 걸쳐 조밀하게 대응점을 찾는 것을 Dense Matching 이라고한다
~~~

<br/>

  - Stereo Matching은 어떻게 대응점을 찾는가?
~~~text
STEP 1. Stereo Rectification이 완료된 이미지 준비

왼쪽 이미지                 오른쪽 이미지
┌──────────────────┐      ┌──────────────────┐
│                  │      │                  │
│─────────────●────│      │──────────────────│
│                  │      │                  │
└──────────────────┘      └──────────────────┘
    (1360, 740)                 (?, 740)

STEP 2. Disparity Candidate (시차 후보) 설정
- Stereo Rectification을 완료했기 때문에 동일한 물체의 대응점은
  두 이미지에서 동일한 y좌표를 가지게 된다.
- 따라서 오른쪽 이미지에서 x좌표만 변경하면서 대응점을 찾으면 된다.
- 이때 x좌표를 얼마나 이동하여 탐색할 것인지가 시차 후보가 된다.

d = uL - uR
d  : Disparity (시차)
uL : 왼쪽 이미지의 x 픽셀 좌표
uR : 오른쪽 이미지의 x 픽셀 좌표

따라서
uR = uL - d

왼쪽 이미지의 기준 픽셀 = (1360, 740)
시차 후보별 오른쪽 이미지 탐색 위치
d = 0   → (1360 - 0,   740) = (1360, 740)
d = 1   → (1360 - 1,   740) = (1359, 740)
d = 2   → (1360 - 2,   740) = (1358, 740)
...
d = 198 → (1360 - 198, 740) = (1162, 740)
d = 199 → (1360 - 199, 740) = (1161, 740)
d = 200 → (1360 - 200, 740) = (1160, 740)
d = 201 → (1360 - 201, 740) = (1159, 740)
...

즉, 오른쪽 이미지에서 대응점의 x좌표를 찾는 것은
어떤 시차 d가 가장 적절한지 찾는 것과 동일하다.

STEP 3. Block Matching
- 픽셀 하나의 밝기만 비교하면 동일한 밝기를 가진 픽셀이 많기 때문에
  정확한 대응점을 찾기 어렵다.
- 따라서 기준 픽셀 주변의 밝기값까지 함께 비교하여
  가장 유사한 영역을 찾는다.
- 여기서는 Grayscale 이미지의 밝기값을 이용하여 설명한다.
- 비교하는 영역을 Block 또는 Window라고 한다.
- Block의 크기는 3×3, 5×5, 7×7 등으로 설정할 수 있다.
  (OpenCV StereoBM에서는 최소 5×5의 홀수 크기를 사용한다.)

[Pixel Matching]       [Block Matching]
                        ┌────┬────┬────┐
                        │ 10 │ 30 │ 50 │
┌────┐                  ├────┼────┼────┤
│ 80 │                  │ 20 │ 80 │ 40 │
└────┘                  ├────┼────┼────┤
                        │ 30 │ 70 │ 90 │
                        └────┴────┴────┘

이해하기 쉽게 가로 3픽셀로 구성된 Block을 예시로 사용한다.
왼쪽 이미지에서 기준 Block 선택
x좌표     1358  1359  1360  1361  1362
밝기값      10  [ 20    80    40 ]  30
                       ↑
                    기준 픽셀

기준 Block = [20, 80, 40]

오른쪽 이미지의 동일한 y좌표에서
시차 후보 d를 변경하면서 Block을 이동시킨다.

x좌표     1158  1159  1160  1161  1162  1163
밝기값      90    21    79    39    80    10

후보 1 (d = 198)
90    21    79   [39    80    10]
                        ↑
                      1162

후보 2 (d = 199)
90    21   [79    39    80]   10
                  ↑
                1161

후보 3 (d = 200)
90   [21    79    39]   80    10
            ↑
          1160

후보 4 (d = 201)
[90    21    79]   39    80    10
       ↑
     1159

STEP 4. Matching Cost (매칭 비용) 계산
- 두 Block이 얼마나 다른지를 수치로 표현한 값
- Matching Cost가 작을수록 두 Block이 유사하다는 의미
- 각 시차 후보에 대해 Matching Cost를 계산한다.
- 대표적인 계산 방법으로 SAD가 있다.

SAD (Sum of Absolute Differences)
-> 각 픽셀 밝기 차이의 절댓값을 모두 더하는 방법

기준 Block = [20, 80, 40]
후보 1 (d = 198)
오른쪽 Block = [39, 80, 10]

SAD = |20-39| + |80-80| + |40-10|
    = 19 + 0 + 30
    = 49

전체 시차 후보 비교

         중심 x좌표    시차(d)       Block          SAD
--------------------------------------------------------
후보 1      1162        198      [39, 80, 10]       49
후보 2      1161        199      [79, 39, 80]      140
후보 3      1160        200      [21, 79, 39]        3
후보 4      1159        201      [90, 21, 79]      168

STEP 5. 최적의 Disparity 선택
픽셀 하나만 비교했다면 밝기가 동일한 1162를 선택했겠지만,
주변 픽셀까지 비교하면 1160이 가장 유사하다는 것을 알 수 있다.

각 시차 후보에 대한 Matching Cost

시차(d)       Matching Cost
---------------------------
 198               49
 199              140
 200                3    ← 최소 비용
 201              168

가장 작은 Matching Cost를 가지는 시차를 선택한다.
최소 Matching Cost = 3
최적의 Disparity   = 200

따라서
왼쪽 이미지 픽셀 좌표  = (1360, 740)
오른쪽 이미지 대응점   = (1160, 740)

d = uL - uR
  = 1360 - 1160
  = 200px

※ Matching Cost는 시차 후보의 적합성을 판단하기 위한 값이다.
   최종적으로 구하고자 하는 값은 해당 Matching Cost를 가지는 시차이다.

STEP 6. 매칭 결과의 신뢰도 판단
시차 후보별 Matching Cost가 다음과 같다면

오른쪽 후보        시차(d)       SAD
------------------------------------
(1162, 740)         198           49
(1161, 740)         199          140
(1160, 740)         200            3   ← 선택
(1159, 740)         201          168

시차 200의 Matching Cost가 다른 후보보다 충분히 작기 때문에
신뢰할 수 있는 매칭 결과라고 판단할 수 있다.

하지만 만약 특징이 없는 벽이나 반복되는 패턴을 촬영하여
다음과 같은 결과가 나온다면

오른쪽 후보        시차(d)       SAD
------------------------------------
(1200, 740)         160          102
(1180, 740)         180          101
(1160, 740)         200          100   ← 선택?
(1140, 740)         220          103

시차 200의 Matching Cost가 가장 작지만
다른 시차 후보들과의 비용 차이가 매우 작다.

이러한 경우 정확한 대응점을 찾았다고 확신하기 어렵기 때문에
Uniqueness Ratio 등의 신뢰도 검사 기준에 따라
해당 픽셀의 매칭 결과를 무효 처리할 수 있다.

STEP 7. Disparity Map 생성

각 픽셀에 대해 최적의 시차를 구하고
서브픽셀 보간 및 신뢰도 검사 등을 수행한다.

왼쪽 이미지의 픽셀 좌표       최종 시차 예시
------------------------------------------
(1360, 740)                    200px
(1361, 740)                    201px
(1362, 740)                    200px
(1363, 740)                    199px
...

이 과정을 이미지 전체에 수행하여
각 픽셀의 시차값을 저장한 2차원 행렬을 생성한다.

이를 Disparity Map(시차 지도)이라고 한다.

[Disparity Map 예시 - 픽셀 단위]

┌─────┬─────┬─────┬─────┐
│ 200 │ 201 │ 200 │ 199 │
├─────┼─────┼─────┼─────┤
│ 201 │ 200 │ 200 │ 198 │
├─────┼─────┼─────┼─────┤
│  80 │  80 │  81 │  80 │
└─────┴─────┴─────┴─────┘

이후 Disparity Map을 이용하여 Depth Map을 생성할 수 있다.
~~~

<br/>

  - Stereo Matching 전체 과정
~~~text
Stereo Rectification이 완료된 좌우 이미지
    ↓
왼쪽 이미지에서 기준 픽셀 선택
    ↓
기준 픽셀 주변 Block 확보
    ↓
오른쪽 이미지에서 동일한 y 좌표 선택
    ↓
설정한 시차 범위만큼 Block 이동
    ↓
각 위치에서 Matching Cost 계산
    ↓
가장 적합한 대응점 선택
    ↓
신뢰도가 낮은 대응점 제외
- Uniqueness Check — 가장 좋은 매칭이 다른 후보보다 충분히 좋은지 확인
- Left-Right Consistency Check — 좌우 방향으로 구한 대응 관계가 일치하는지 확인
- Speckle Filtering — 주변과 동떨어진 작은 시차 영역 제거
    ↓
Disparity 계산
    ↓
전체 픽셀에 대해 반복
    ↓
Disparity Map 생성
~~~

<br/>

  - StereoBM 과 StereoSGBM
~~~text
StereoBM 은 위에서 설명한 Stereo Matching에서의 Block Matching으로 볼수 있다
- Block 간의 유사도를 비교하여 Matching Cost가 가장 작은 시차를 선택한다.
- 계산 속도가 빠르지만 잘못된 매칭이 발생할 수 있다.

StereoSGBM (Stereo Semi-Global Block Matching)
- Block 간의 유사도와 주변 픽셀의 시차 관계를 함께 고려한다.
- 여러 방향으로 비용을 누적하여 최종 시차를 결정한다.
- 인접한 픽셀은 비슷한 깊이를 가질 가능성이 높다고 가정한다.

P1 : 시차가 1만큼 변할 때 부여하는 Penalty
P2 : 시차가 1보다 크게 변할 때 부여하는 Penalty

//////////////////////////////
//////////////////////////////

[StereoBM]

왼쪽 이미지에서 기준 픽셀 선택
    ↓
시차 후보 d 설정
    ↓
오른쪽 이미지의 (x-d, y) 위치에서 Block 추출
    ↓
시차 후보별 Matching Cost 계산
    ↓
Matching Cost가 가장 작은 시차 선택
    ↓
신뢰도 검사 및 서브픽셀 보간 등
    ↓
Disparity Map 생성

//////////////////////////////
//////////////////////////////

[StereoSGBM]

왼쪽 이미지에서 기준 픽셀 선택
    ↓
시차 후보 d 설정
    ↓
오른쪽 이미지의 (x-d, y) 위치와 비교
    ↓
시차 후보별 Matching Cost 계산
    ↓
인접 픽셀의 시차 후보들과 연결되는 비용 계산
    ↓
시차 변화에 따라 P1, P2 적용
    ↓
여러 방향으로 비용 누적
    ↓
누적 비용의 합이 가장 작은 시차 선택
    ↓
신뢰도 검사 및 서브픽셀 보간 등
    ↓
Disparity Map 생성

//////////////////////////////
//////////////////////////////

[예시]

200  200  200
200  160  200
200  200  200

StereoBM
-> 시차 160의 Matching Cost가 가장 작으면 160을 선택

StereoSGBM
-> 주변 시차가 대부분 200이므로
   시차 160에 Penalty를 부여하여 최종 비용을 비교

[한계]
실제로 해당 위치가 움푹 들어간 물체일 수도 있다.
시차 차이가 실제 물체의 형태 때문인지,
잘못된 매칭 때문인지 완벽하게 구분할 수는 없다.
따라서 Penalty가 너무 크면 실제 물체의 세부적인
형태나 경계까지 뭉개질 수 있다.
~~~


###### [Stereo Matching](#stereo-matching)
###### [Stereo Vision](#stereo-vision)

<br/>
<br/>

# 3D Reconstruction
  - Disparity Map
    - 왼쪽 이미지의 각 픽셀에 대응하는 시차값을 저장한 2차원 행렬

~~~text
// Disparity Map 생성 과정

Stereo Rectification 완료
    ↓
StereoSGBM 실행
    ↓
Matching Cost 계산 및 여러 방향으로 누적
    ↓
최적의 정수 단위 Disparity 선택
    ↓
Quadratic Interpolation
서브픽셀 단위의 Disparity 추정
    ↓
Fixed-point 방식으로 표현
소수 부분 4bit 사용
    ↓
CV_16SC1 형태의 Disparity Map 생성
    ↓
CV_32FC1으로 변환하면서 16으로 나누기
    ↓
실제 픽셀 단위의 Disparity Map 확보
    ↓
유효하지 않은 Disparity 제외
    ↓
Depth Map 생성 준비 완료
~~~

<br/>

  - Depth Map
~~~text
// Depth Map

각 픽셀에 실제 깊이(Z)값을 저장한 2차원 행렬

Disparity Map 확보
    ↓
유효하지 않은 시차값 제외
    ↓
각 픽셀에 깊이 계산 공식 적용

Z = fx × Baseline / (d + doffs)

    ↓
Depth Map 생성

/////////////////////////

[Disparity Map]

단위 : pixel
┌─────┬─────┬─────┬─────┐
│  50 │  50 │ 100 │ 100 │
├─────┼─────┼─────┼─────┤
│  50 │ 100 │ 200 │ 200 │
├─────┼─────┼─────┼─────┤
│  50 │ 100 │ 200 │ 200 │
└─────┴─────┴─────┴─────┘
             ↓
Z = fx × B / (d + doffs)
             ↓
[Depth Map]
단위 : mm (반올림)

┌──────┬──────┬──────┬──────┐
│ 2831 │ 2831 │ 2373 │ 2373 │
├──────┼──────┼──────┼──────┤
│ 2831 │ 2373 │ 1793 │ 1793 │
├──────┼──────┼──────┼──────┤
│ 2831 │ 2373 │ 1793 │ 1793 │
└──────┴──────┴──────┴──────┘
~~~

<br/>

  - Back Projection(역투영)
    - 2D 이미지의 픽셀 좌표로부터 해당 픽셀을 통과하는 3D 광선의 방향을 구하는 과정
~~~text
[Back Projection / 역투영]

2D 픽셀 좌표 (u, v)
    ↓
K⁻¹ 적용
    ↓
정규화 좌표 (X/Z, Y/Z, 1)
    ↓
Depth Map에서 Z 확보
-> 위의 정규화 좌표에 해당 하는 픽셀의 Z값을 이미 알고 있다
    ↓
Z를 곱한다
    ↓
3D 좌표 (X, Y, Z)

위의 진행이 된다
기존에 알고 있던 
Pinhole Camera Model 에서 Z값을 확보한 상태 라는것이 다르다
~~~

<br/>

  - Back Projection 공식
~~~text
[u, v, 1]ᵀ = K × [X/Z, Y/Z, 1]ᵀ

K⁻¹ × [u, v, 1]ᵀ = [X/Z, Y/Z, 1]ᵀ

Z × K⁻¹ × [u, v, 1]ᵀ = [X, Y, Z]ᵀ

[ X ]             [ u ]
[ Y ] = Z × K⁻¹ × [ v ]
[ Z ]             [ 1 ]


X = (u - cx) × Z / fx

Y = (v - cy) × Z / fy

Z = DepthMap(v, u)
~~~

<br/>

  - Point Cloud란?
~~~text
3D 공간에 존재하는 점들의 집합

다음과 같은 형식의 데이터 이다
       X       Y       Z
P₀    0.2     0.1     0.5
P₁    0.3     0.1     0.5
P₂    0.4     0.1     0.5
P₃    0.5     0.1     0.8
P₄    0.6     0.1     0.8
...


Depth Map 확보
    ↓
각 픽셀의 깊이값 Z 확인
    ↓
유효하지 않은 깊이값 제외
    ↓
Back Projection
X = (u - cx) × Z / fx
Y = (v - cy) × Z / fy
    ↓
3D 좌표 (X, Y, Z) 확보
    ↓
정렬된 왼쪽 이미지의 동일한 픽셀 위치에서
RGB 정보 확보
    ↓
XYZ + RGB 결합
(X, Y, Z, R, G, B)
    ↓
전체 유효 픽셀에 대해서 반복
    ↓
Colored Point Cloud 생성
    ↓
PLY 파일 저장
~~~

###### [3D Reconstruction](#3d-reconstruction)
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

  - 카메라 투영 공식을 기반으로 한 개념 비교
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

-------------------------------------------------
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

-------------------------------------------------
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

<br/>
<br/>

# Structured Light
  - Stereo Vision의 한계
    - 왼쪽 이미지와 오른쪽 이미지의 동일한 물체를 찾기 위해 Block Matching을 수행 했다, 하지만 다음과 같은 것을 촬영하면 해당 방법을 쓰기가 어렵게 된다
      - 흰색 벽
      - 무늬 없는 흰색 컵
      - 무광 플라스틱 부품
      - 도색된 자동차 부품
    - 그래서 Structured Light는 무늬가 없는 물체에 프로젝터를 이용하여 우리가 알고 있는 패턴을 투사하는 것
    - 원래 특징이 없던 물체에도 관찰할 수 있는 패턴이 생긴다

<br/>

  - Structured Light의 기본 구성
~~~text
[Stereo Vision]

              물체 P
                ●
               / \
              /   \
             /     \
            /       \
           /         \
       Camera L    Camera R


[Structured Light]

              물체 P
                ●
               ↙ ↖
              /   \
             /     \
            /       \
           /         \
        Camera     Projector


구분                   Camera          Projector
--------------------------------------------------
역할                   빛을 수신       빛을 투사
내부 파라미터 K        있음            있음
외부 파라미터 R, t     있음            있음
픽셀 좌표              있음            있음
렌즈 왜곡              있음            있음
~~~

<br/>

<br/>

  - Camera와 Projector 사이의 대응점은 어떻게 찾는가?
~~~text
[Stereo Vision]

Camera L의 픽셀 좌표 = (1360, 740)
Camera R의 픽셀 좌표 = (1160, 740)

            ↓ Triangulation

        3D 좌표 확보


[Structured Light]

Camera의 픽셀 좌표    = (1360, 740)
Projector의 픽셀 좌표 = (????, ???)

            ↓ Triangulation

        3D 좌표 확보


Projector는 이미지를 촬영할 수 없기 때문에
Camera에서 관찰한 물체의 특정 지점에 대응하는
Projector의 픽셀 좌표를 알아내야 한다.

이를 위해 미리 설계된 패턴을 물체에 투사하고
Camera에서 관찰되는 밝기 변화를 분석한다.

대표적인 방법으로 Gray Code와 Phase Shifting이 있다.
~~~

<br/>

  - [Gray Code](#gray-code)
  - [Phase Shifting](#phase-shifting)

###### [Structured Light](#structured-light)
###### [Top](#top)

<br/>
<br/>

# Gray Code
  - Gray Code란?
    - 인접한 두 숫자 사이에서 항상 하나의 Bit만 변경되도록 구성된 이진 코드
    - Structured Light에서는 Projector의 각 열과 행에 고유한 코드를 부여하여 Camera와 Projector 사이의 대응점을 찾는 데 사용한다.
    - 패턴의 경계 영역에서 발생할 수 있는 위치 판독 오차를 줄일 수 있다.

<br/>

  - Binary Code vs Gray Code

~~~text
숫자       Binary Code       Gray Code
---------------------------------------
 0             000              000
 1             001              001
 2             010              011
 3             011              010
 4             100              110
 5             101              111
 6             110              101
 7             111              100


// 3번과 4번 열의 경계에서 판독 오류가 발생한 경우

Binary Code
011 → 111 (3번 → 7번, 4pixel 오차)

Gray Code
010 → 110 (3번 → 4번, 1pixel 오차)
~~~

  - 빛의 번짐이나 렌즈의 초점으로 인해 패턴의 경계가 흐릿해질 수 있다.
  - Gray Code는 인접한 영역에서 하나의 Bit만 변경되므로 경계에서 발생하는 판독 오류에 강하다.

<br/>

  - Gray Code를 이용한 대응점 탐색

~~~text
// Projector의 가로 해상도가 8pixel이라고 가정

Projector 열 번호

          0   1   2   3   4   5   6   7
        ─────────────────────────────────
1번째 Bit  0   0   0   0   1   1   1   1
2번째 Bit  0   0   1   1   1   1   0   0
3번째 Bit  0   1   1   0   0   1   1   0

각 Bit를 하나의 패턴 이미지로 생성하여 순서대로 투사한다.

■ = 0 (검은색)
□ = 1 (흰색)

첫 번째 패턴 : ■ ■ ■ ■ □ □ □ □
두 번째 패턴 : ■ ■ □ □ □ □ ■ ■
세 번째 패턴 : ■ □ □ ■ ■ □ □ ■

각 패턴을 투사할 때마다 Camera로 촬영한다.


[Camera의 동일한 픽셀 (1360, 740) 밝기 변화]

첫 번째 촬영 → 밝음 → 1
두 번째 촬영 → 어두움 → 0
세 번째 촬영 → 밝음 → 1

Gray Code = 101 → Projector의 6번 열


동일한 방법으로 행에 대한 패턴도 투사한다.

세로줄 패턴 → Projector의 X좌표 확보
가로줄 패턴 → Projector의 Y좌표 확보
            ↓
Camera와 Projector의 대응점 확보
            ↓
Triangulation
            ↓
3D 좌표 확보
~~~

<br/>

  - 필요한 패턴 이미지 개수

~~~text
// Projector Resolution = 1920 × 1080

X좌표 = ceil(log₂(1920)) = 11bit
Y좌표 = ceil(log₂(1080)) = 11bit

총 22장의 패턴 이미지 필요

OpenCV에서는 밝기 판독의 정확도를 높이기 위해
흑백을 반전한 Inverse Pattern도 함께 사용한다.

Original Pattern = 22장
Inverse Pattern  = 22장

총 44장
~~~

  - 여러 장을 촬영하므로 물체가 움직이면 측정 오류가 발생할 수 있다.
  - 픽셀보다 정밀한 위치를 구하기 위해 Phase Shifting과 함께 사용하기도 한다.

###### [Gray Code](#gray-code)
###### [Structured Light](#structured-light)

<br/>
<br/>

# Phase Shifting
  - Gray Code의 한계
    - Gray Code는 Projector의 각 픽셀에 고유한 코드를 부여하여 대응점을 찾는다.
    - 기본적인 Gray Code는 정수 단위의 픽셀 좌표를 구할 수 있지만, 픽셀 사이의 세밀한 위치(Subpixel)를 구하기 어렵다.

<br/>

  - Phase Shifting(위상천이)이란?
    - 사인파 형태의 밝기 패턴을 일정한 위상만큼 이동시키면서 촬영하는 방법
    - Camera의 동일한 픽셀에서 관찰되는 밝기 변화를 분석하여 Subpixel 단위의 위치를 추정한다.

~~~text
// Gray Code Pattern

픽셀 밝기값

  0   0   0   0  255 255 255 255
  0   0   0   0  255 255 255 255
  0   0   0   0  255 255 255 255


// Sinusoidal Pattern (사인파 패턴)

픽셀 밝기값

220 201 151  89  39  20  39  89 151 201 220
220 201 151  89  39  20  39  89 151 201 220
220 201 151  89  39  20  39  89 151 201 220


밝기
220 ┤●                             ●
201 ┤   ●                       ●
151 ┤      ●                 ●
 89 ┤         ●           ●
 39 ┤            ●     ●
 20 ┤               ●
    └────────────────────────────────→ X
     0  1  2  3  4  5  6  7  8  9  10

각 픽셀의 밝기값을 가로 방향으로 나열했을 때
사인파 형태가 되도록 이미지를 생성한다.
~~~

<br/>

  - Phase Shifting의 동작 원리
    - Camera, Projector, 물체는 고정한 상태에서 Projector가 출력하는 패턴의 위상만 변경한다.

~~~text
// 4-Step Phase Shifting

             Projector X좌표

         0   1   2   3   4   5   6   7   8   9
       ─────────────────────────────────────────
  0°   220 201 151  89  39  20  39  89 151 201
 90°   120 179 215 215 179 120  61  25  25  61
180°    20  39  89 151 201 220 201 151  89  39
270°   120  61  25  25  61 120 179 215 215 179

패턴의 위상을 변경하면 밝은 영역과 어두운 영역이 이동한다.


0° 패턴 투사   → Camera 촬영
90° 패턴 투사  → Camera 촬영
180° 패턴 투사 → Camera 촬영
270° 패턴 투사 → Camera 촬영


[Camera의 동일한 픽셀 (1360, 740) 밝기 변화 예시]

첫 번째 촬영 → 191
두 번째 촬영 → 191
세 번째 촬영 → 49
네 번째 촬영 → 49

밝기 변화 분석
    ↓
위상 계산 (45°)
    ↓
사인파 한 주기 내의 상대적인 위치 계산
    ↓
Subpixel 좌표 확보
~~~

<br/>

  - Gray Code와 Phase Shifting의 관계

~~~text
// 사인파 한 주기가 10pixel이라고 가정

Gray Code
    → 현재 어느 주기에 위치하는지 확인

Phase Shifting
    → 해당 주기 내부의 정밀한 위치 확인


20       22.5       25       27.5       30
│          │         │         │         │
0°        90°       180°      270°      360°
     ↑
    45°

Gray Code      → 주기 시작 위치 20pixel
Phase Shifting → 주기 내부 위치 1.25pixel

최종 Projector X좌표 = 21.25pixel

            ↓

정밀한 Camera - Projector 대응점 확보
            ↓
Triangulation
            ↓
3D 좌표 복원
~~~

###### [Phase Shifting](#phase-shifting)
###### [Structured Light](#structured-light)

<br/>
<br/>

<br/>
<br/>

# Laser Triangulation
  - Laser Triangulation(레이저 삼각측량)이란?
    - 물체의 표면에 레이저를 투사하고, Camera에서 관찰되는 레이저의 위치를 이용하여 물체의 거리 및 높이를 측정하는 기술
    - Camera와 Laser 사이의 기하학적 관계를 이용하여 3D 좌표를 계산한다.
    - Stereo Vision, Structured Light와 마찬가지로 Triangulation을 기반으로 한다.
    - 레이저의 투사 형태에 따라 Point Laser, Line Laser 등을 사용할 수 있다.
    - 산업용 3D 검사, 높이 측정, 단차 측정, 형상 검사 등에 사용된다.

<br/>

<br/>

  - Laser Plane(레이저 평면)이란?

~~~text
[Point Laser]             [Line Laser]

      Laser                   Laser
        ●                       ●
        │                      /│\
        │                     / │ \
        │                    /  │  \
        │                   /   │   \
        ↓                  /    │    \
────────●────────       ━━━━━━━━━━━━━━━━━
       물체                    물체

Line Laser는 광학 렌즈를 이용하여 레이저 빛을
부채꼴 형태로 펼쳐서 투사한다.

           Laser
             ●
            / \
           /   \
          /     \
         / Laser \
        /  Plane  \
       /           \
      /             \
     ━━━━━━━━━━━━━━━━━
          Laser Line

Laser Plane
  - 레이저 빛이 지나가는 공간을 하나의 평면으로 모델링한 것
Laser Line
  - Laser Plane과 물체의 표면이 만나서 만들어지는 선
~~~

<br/>

  - Laser Plane Calibration
    - Camera를 기준으로 Laser Plane의 위치와 방향을 알아내는 과정
    - Camera와 Laser를 고정하고 Checkerboard의 위치와 각도를 변경하면서 진행한다.
    - Camera Calibration을 통해 K와 왜곡 계수 D를 미리 확보한 상태에서 진행한다.

~~~text
             Checkerboard
        ┌─────────────────┐
        │ ■ □ ■ □ ■ □ ■ □ │
        │ ━━━━━━━━━━━━━━━ │ ← Laser Line
        │ □ ■ □ ■ □ ■ □ ■ │
        └─────────────────┘
              /       │
             /        │
            /         │
           ●          ●
        Camera       Laser
       
        (0,0,0)
        월드 원점


Camera 좌표계를 World 좌표계로 설정한다.

Camera       → 고정
Laser        → 고정
Laser Plane  → 고정
Checkerboard → 위치 및 각도 변경
~~~

<br/>

  - STEP 1. Checkerboard의 위치와 방향 구하기 (PnP)
~~~text
앞에서 공부했던 카메라 투영 공식

s[u, v, 1]ᵀ = K[R | t] [X, Y, Z, 1]ᵀ


알고 있는 정보

- Camera Intrinsic Parameter K
- Distortion Coefficients D
- Checkerboard의 실제 3D 좌표
- Checkerboard의 이미지 2D 픽셀 좌표

모르는 정보

- Checkerboard의 회전 R
- Checkerboard의 이동 t


따라서 cv::solvePnP()를 이용하여 R, t를 구할 수 있다.
~~~

~~~text
// Checkerboard 좌표계 → Camera 좌표계

s[u, v, 1]ᵀ = K × [R | t] [X, Y, Z, 1]ᵀ
                  └──────────────────────┘
                      Camera 기준 3D 좌표


P_camera = R × P_checkerboard + t


Checkerboard를 기준으로 설정한 3D 좌표를
Camera 기준의 3D 좌표로 변환할 수 있다.
~~~

<br/>

  - STEP 2. Laser Line의 픽셀 좌표 검출

~~~text
[Camera에서 촬영한 이미지]

       ┌─────────────────────┐
       │ ■ □ ■ □ ■ □ ■ □ ■ □ │
       │ □ ■ □ ■ □ ■ □ ■ □ ■ │
       │ ━━━━━━━━━━━━━━━━━━━ │ ← Laser Line
       │ ■ □ ■ □ ■ □ ■ □ ■ □ │
       └─────────────────────┘


이미지에서 Laser Line을 검출하여
Laser Line 위의 픽셀 좌표를 확보한다.

예시)

P₁ = (1360, 740)
P₂ = (1360, 741)
P₃ = (1360, 742)
...

현재 알고 있는 정보

- Camera Intrinsic Parameter K
- Distortion Coefficients D
- Checkerboard Plane의 위치 및 방향
- Laser Line의 2D 픽셀 좌표

모르는 정보

- Laser Line의 실제 3D 좌표
- Laser Plane의 방정식
~~~

<br/>

  - STEP 3. Camera Ray를 이용하여 Laser Line의 3D 좌표 구하기

~~~text
앞에서 공부했던 Back Projection(역투영)을 이용한다.


    [ 1000    0   960 ]
K = [    0 1000   540 ]
    [    0    0     1 ]


Laser Line 위의 특정 픽셀 좌표
(1360, 740)

        ↓ 렌즈 왜곡 보정 및 K⁻¹ 적용

정규화 좌표

x = (1360 - 960) / 1000 = 0.4
y = (740 - 540) / 1000 = 0.2

(0.4, 0.2, 1)

하지만 우리는 STEP 1에서
Checkerboard Plane의 위치를 구해 놓았기 때문에
즉 z값을 알고 있기 때문에 그것으로 3d위치를 확정할 수 있다

////////////////////

체커보드의 위치를 알고 있다.
        ↓
체커보드 위에 레이저를 쏜다.
        ↓
레이저가 닿은 지점은 반드시 체커보드 표면에 존재한다.
        ↓
따라서 레이저가 닿은 지점의 3D 좌표를 구할 수 있다.
~~~

<br/>

  - STEP 4. Checkerboard의 위치와 각도를 변경하면서 반복

~~~text
첫 번째 촬영

Checkerboard 위치 및 방향 추정
    ↓
Laser Line 픽셀 좌표 검출
    ↓
Camera Ray와 Checkerboard Plane의 교점 계산
    ↓
Laser Line의 3D 좌표 집합 확보


두 번째 촬영

Checkerboard 위치 및 각도 변경
    ↓
동일한 과정 반복
    ↓
새로운 Laser Line의 3D 좌표 집합 확보


세 번째 촬영

동일한 과정 반복
...
~~~

~~~text
[Laser Plane 위에서 바라본 모습]

                  Laser
                    ●
                   / \
                  /   \
                 /     \
                /       \
               ●───●───●       첫 번째 Laser Line
              /         \
             /           \
            ●─────●─────●       두 번째 Laser Line
           /             \
          /               \
         ●───────●───────●       세 번째 Laser Line


Checkerboard는 위치와 방향이 변경되지만
Camera와 Laser는 고정되어 있다.

따라서 여러 번의 촬영을 통해 확보한 Laser Line의
모든 3D 좌표는 동일한 Laser Plane 위에 존재한다.

Checkerboard의 위치와 각도를 변경하면서 여러 번 촬영하는 이유
우리가 최종적으로 구하려는 것은 Laser Plane의 방정식이다.

하지만 한 번의 촬영을 통해 확보한 Laser Line의 3D 좌표들은
이상적으로 모두 하나의 직선 위에 존재한다.

하나의 직선을 통과하는 평면은 무한히 존재하기 때문에
한 번의 촬영만으로는 Laser Plane을 결정할 수 없다.
~~~

<br/>

  - STEP 5. Laser Plane 방정식 구하기 (Plane Fitting)

~~~text
3차원 공간에서 평면의 방정식

aX + bY + cZ + d = 0

(a, b, c) : 평면의 법선 벡터
d         : 평면의 위치를 결정하는 상수


서로 일직선 위에 있지 않은 3개의 점을 알고 있다면
하나의 평면을 정의할 수 있다.


예시)

여러 번의 촬영을 통해 다음과 같은
Laser Line의 3D 좌표를 확보했다고 가정한다.

P₁ = (200, 100, 500)
P₂ = (200, 150, 500)
P₃ = (200, 100, 625)


세 점 모두 X = 200이라는 공통점을 가지고 있다.

따라서 Laser Plane의 방정식은

X = 200
또는
1X + 0Y + 0Z - 200 = 0


실제로는 측정 오차가 존재하므로
다수의 3D 좌표를 이용하여 Plane Fitting을 수행한다.

Laser Plane 방정식 확보
        ↓
Laser Plane Calibration 완료
~~~

<br/>

  - Laser Triangulation을 이용한 실제 물체의 3D 좌표 측정
    - Laser Plane Calibration이 완료되면 Checkerboard를 제거한다.
    - Camera와 Laser의 상대적인 위치 및 방향을 유지한다.
    - 측정 대상 물체를 가져다 놓고 촬영한다.

~~~text
              측정 대상 물체
            ┌─────────────┐
            │             │
            │ ━━━━━━━━━━━ │ ← Laser Line
            │             │
            └─────────────┘
               /       │
              /        │
             /         │
            ●          ●
         Camera       Laser

알고 있는 정보
- Camera Intrinsic Parameter K
- Distortion Coefficients D
- Laser Plane 방정식
- Laser Line의 2D 픽셀 좌표

모르는 정보
- 측정 대상 물체 표면의 실제 3D 좌표
~~~

~~~text
예시)

앞에서 Calibration을 통해 확보한 Laser Plane 방정식

X = 200

측정 대상 물체를 촬영한 결과
Laser Line 위에서 다음과 같은 픽셀 좌표를 검출하였다.

(1460, 790)

        ↓ 렌즈 왜곡 보정 및 K⁻¹ 적용

x = (1460 - 960) / 1000 = 0.5
y = (790 - 540) / 1000 = 0.25

Camera Ray

X = 0.5 × Z
Y = 0.25 × Z

Laser Plane의 방정식을 알고 있으므로

X = 200

두 식을 결합하면

200 = 0.5 × Z

Z = 400

따라서

X = 200
Y = 0.25 × 400 = 100
Z = 400

최종 Camera 기준 3D 좌표
P = (200, 100, 400)
~~~

<br/>

  - Laser Triangulation 전체 동작 과정
~~~text
// Laser Triangulation 전체 동작 과정


STEP 1. Camera Calibration

Checkerboard를 다양한 위치와 각도에서 촬영
    ↓
Zhang's Calibration
    ↓
Camera Intrinsic Parameter K 확보
Distortion Coefficients D 확보


STEP 2. Checkerboard에 Laser 투사

Camera와 Laser의 위치 및 방향 고정
    ↓
Checkerboard 위에 Laser Line 투사
    ↓
Camera로 촬영
    ↓
Checkerboard의 교차점 2D 픽셀 좌표 확보
Laser Line의 2D 픽셀 좌표 확보


STEP 3. Laser Line의 실제 3D 좌표 계산

Checkerboard의 실제 3D 좌표
Checkerboard의 이미지 2D 픽셀 좌표
Camera의 K, D
    ↓
solvePnP()
    ↓
Checkerboard의 R, t 확보
    ↓
Camera 기준 Checkerboard Plane 방정식 확보
    ↓
Laser Line의 2D 픽셀 좌표에 왜곡 보정 및 K⁻¹ 적용
    ↓
Camera Ray 확보
    ↓
Camera Ray와 Checkerboard Plane의 교점 계산
    ↓
Laser Line의 실제 3D 좌표 확보


STEP 4. 다양한 위치에서 반복 촬영

Camera       → 고정
Laser        → 고정
Laser Plane  → 고정
Checkerboard → 위치 및 각도 변경
    ↓
STEP 2 ~ STEP 3 반복
    ↓
여러 위치에서 Laser Line의 3D 좌표 집합 확보


STEP 5. Laser Plane Calibration

확보한 모든 Laser Line의 3D 좌표는
동일한 Laser Plane 위에 존재한다.
    ↓
Plane Fitting 수행
    ↓
Laser Plane 방정식 확보

aX + bY + cZ + d = 0

    ↓
Camera 기준 Laser Plane의 위치와 방향 확보
    ↓
Laser Plane Calibration 완료


STEP 6. 실제 물체의 3D 좌표 및 높이 측정

Checkerboard 제거
    ↓
실제 측정 대상 물체 배치
    ↓
물체 표면에 Laser Line 투사
    ↓
Camera로 촬영
    ↓
Laser Line의 2D 픽셀 좌표 검출
    ↓
렌즈 왜곡 보정 및 K⁻¹ 적용
    ↓
Camera Ray 확보
    ↓
Camera Ray와 Laser Plane의 교점 계산
    ↓
물체 표면의 실제 3D 좌표 (X, Y, Z) 확보
    ↓
미리 설정한 기준 평면과의 수직 거리 계산
    ↓
물체의 실제 높이 측정


--------------------------------------------------


[핵심 정리]

Laser Plane Calibration 단계

Camera Ray + Checkerboard Plane
    ↓
Laser Line의 3D 좌표
    ↓
여러 번 반복하여 Plane Fitting
    ↓
Laser Plane 방정식 확보


실제 물체 측정 단계

Camera Ray + Laser Plane
    ↓
물체 표면의 3D 좌표 확보
    ↓
기준 평면으로부터 높이 측정
~~~

<br/>

  - [Laser Line Scanning](#laser-line-scanning)

###### [Laser Triangulation](#laser-triangulation)
###### [Top](#top)

<br/>
<br/>

# Laser Line Scanning

~~~text
Laser Line Scanning

레이저 한 줄로 물체의 단면(Profile)을 측정하고,
물체를 이동시키면서 여러 단면을 연속적으로 획득한다.

Laser Triangulation → X, Z 좌표 확보
Conveyor 이동 거리 → Y 좌표 확보

각 단면을 이동 거리에 맞게 결합하여
물체의 3D Point Cloud를 생성한다.
~~~

###### [Laser Line Scanning](#laser-line-scanning)
###### [Laser Triangulation](#laser-triangulation)

<br/>
<br/>

# Point Cloud Processing
  - 3D 점들의 집합을 가공하고 분석하여 필요한 정보를 추출하는 과정
  - Stereo Vision, Structured Light, Laser Triangulation 등을 통해 획득한 Point Cloud를 처리한다.
  - Point Cloud Processing이 필요한 이유
    - 측정 과정에서 발생한 노이즈 제거
    - 불필요한 데이터 제거 및 데이터 크기 감소
    - 물체 표면의 방향 및 형상 분석
    - 배경과 물체의 분리
    - 개별 물체의 위치, 크기 및 자세 추정


<br/>

  - Image Processing과 Point Cloud Processing의 차이

~~~text
// Image Processing

일반적인 2D 이미지는 규칙적인 격자(Grid) 구조를 가지고 있다.

    ┌────┬────┬────┬────┬────┐
    │    │    │    │    │    │
    ├────┼────┼────┼────┼────┤
    │    │ P₁ │ P₂ │ P₃ │    │
    ├────┼────┼────┼────┼────┤
    │    │ P₄ │ P₀ │ P₅ │    │
    ├────┼────┼────┼────┼────┤
    │    │ P₆ │ P₇ │ P₈ │    │
    ├────┼────┼────┼────┼────┤
    │    │    │    │    │    │
    └────┴────┴────┴────┴────┘

P₀라는 픽셀의 주변 픽셀을 찾기 위해서는
해당 픽셀의 x, y 인덱스에 1을 더하거나 빼면 된다.

따라서 주변 픽셀을 이용하는 연산을 쉽게 수행할 수 있다.

- Gaussian Blur
- Median Filter
- Sobel Filter
- Convolution
- Morphology
~~~

<br/>

~~~text
// Point Cloud Processing

일반적인 비정형 Point Cloud는 규칙적인 격자 구조를 가지고 있지 않다.

                    · P₃

       · P₁                    · P₇

               · P₄
                      · P₈
    · P₂
                 ● P₀

                           · P₅
          · P₆


실제 데이터

          X       Y       Z
P₀      1.0     1.0     1.0
P₁      8.0     5.0     3.0
P₂      4.0     2.0     7.0
P₃      9.0     3.0     2.0
P₄      1.1     1.0     1.0
P₅      5.0     4.0     3.0
P₆      1.0     1.2     1.0
P₇      7.0     8.0     5.0
P₈      1.0     1.0     1.1


P₀를 기준으로 가장 가까운 점 3개를 찾는다고 가정하면

배열상 인접한 점      = P₁, P₂, P₃
3D 공간상 가까운 점   = P₄, P₆, P₈

데이터가 저장된 순서와 실제 3D 공간에서의 위치 관계는 다를 수 있다.

따라서 주변 점을 찾기 위해서는
3D 공간에서 점들 사이의 거리를 고려해야 한다.
~~~

<br/>

  - Depth Map에서 인접한 픽셀은 실제 3D 공간에서도 인접한 점일까?

~~~text
Depth Map은 기존 2D 이미지와 동일하게 격자 구조를 가지고 있다.

하지만 픽셀마다 깊이 정보가 존재하기 때문에
이미지상에서 인접한 픽셀이 실제 3D 공간에서도
가까운 점이라는 보장은 없다.

2D 픽셀 좌표

A = (960, 540)
B = (961, 540)

두 픽셀 사이의 거리 = 1 pixel


Depth Map

A = 950mm
B = 1000mm


카메라 내부 파라미터 K를 이용하여 Back Projection 수행

fx = fy = 1000
cx = 960
cy = 540

X = (u - cx) × Z / fx
Y = (v - cy) × Z / fy

3D 좌표

A = (0, 0, 950) mm
B = (1, 0, 1000) mm


유클리드 거리(Euclidean Distance)

d = √((x₂-x₁)² + (y₂-y₁)² + (z₂-z₁)²)

  = √(1² + 0² + 50²)

  ≈ 50.01 mm


이미지상에서는 1 pixel 떨어져 있지만
실제 3D 공간에서는 약 50mm 떨어져 있다.
~~~

<br/>

  - Point Cloud의 데이터 구조

| 구분 | Organized Point Cloud | Unorganized Point Cloud |
|---|---|---|
| 데이터 구조 | 2차원 격자 구조 유지 | 비정형 점들의 집합 |
| 데이터 크기 | Width × Height | N개의 점 |
| 픽셀과의 대응 관계 | 유지 | 일반적으로 없음 |
| 예시 | Depth Map을 역투영한 원본 점군 | 여러 시점에서 획득한 점군을 합친 데이터 |

<br/>

  - 3D 공간에서 주변 점을 탐색하는 방법
    - 모든 점 사이의 거리를 직접 계산하면 데이터가 많아질수록 연산량이 급격하게 증가한다.
    - 따라서 효율적인 공간 탐색 기법을 사용한다.
      - KD-Tree
        - 공간을 분할하여 주변 점을 효율적으로 탐색하기 위한 자료구조
      - K-Nearest Neighbors (KNN)
        - 특정 점을 기준으로 가장 가까운 K개의 점을 탐색
      - Radius Search
        - 특정 점을 기준으로 일정 반경 안에 존재하는 점들을 탐색

<br/>

  - Image Processing vs Point Cloud Processing

| 구분 | Image Processing | Point Cloud Processing |
|---|---|---|
| 기본 데이터 | Pixel | Point |
| 좌표 | u, v | X, Y, Z |
| 주요 정보 | 밝기, 색상 등 | 위치, 색상, 법선 등 |
| 데이터 구조 | 2D 격자 | 비정형 점 집합 또는 격자 |
| 주변 데이터 탐색 | 픽셀 인덱스 | KD-Tree, KNN 등 |
| 노이즈 제거 | Median Filter | Outlier Removal |
| 데이터 크기 감소 | Image Resize | Voxel Grid Filter |
| 영역 분리 | Threshold, Connected Components | RANSAC, Clustering |
| 대표 라이브러리 | OpenCV | PCL, Open3D |


<br/>

  - Point Cloud Processing을 이용한 물체 분리 과정 예시

~~~text
3D Camera를 이용한 데이터 획득
        ↓
Point Cloud 생성
        ↓
노이즈 제거 및 데이터 크기 감소
(Point Cloud Filtering)
        ↓
주변 점 탐색 및 표면의 법선 벡터 계산
(Neighbor Search & Normal Estimation)
        ↓
작업대에 해당하는 평면 검출 및 제거
(RANSAC)
        ↓
개별 물체 분리
(Clustering)
        ↓
각각의 물체에 대한 Point Cloud 확보
~~~

  - [Point Cloud Filtering](#point-cloud-filtering)
  - [Neighbor Search & Normal Estimation](#neighbor-search--normal-estimation)
  - [Point Cloud Segmentation](#point-cloud-segmentation)

###### [Point Cloud Processing](#point-cloud-processing)
###### [Top](#top)

<br/>
<br/>

# Point Cloud Filtering
  - 3D 점들의 집합에서 불필요한 데이터를 제거하거나 점의 개수와 위치 등을 조정하여 이후 처리에 적합한 데이터로 만드는 과정

<br/>

  - 데이터 크기 감소 (Downsampling)
    - 물체의 형상을 최대한 유지하면서 Point Cloud의 점 개수를 감소시키는 작업
    - 메모리 사용량 및 연산량 감소


~~~text
1920 × 1080 해상도의 Depth Camera를 사용한다고하면,
모든 픽셀에 유효한 깊이 정보가 존재한다면
1920 × 1080 = 2,073,600 Points
각 Point가 X, Y, Z 좌표를 가지고 있다면

struct Point
{
    float x;    // 4 Byte
    float y;    // 4 Byte
    float z;    // 4 Byte
};

1 Point = 12 Byte

1 Frame
= 2,073,600 × 12
= 24,883,200 Byte
≈ 24.88 MB

30 FPS로 데이터를 획득한다면

24.8832 MB × 30 FPS
≈ 746.5 MB/s

색상 정보, 법선 벡터 등의 추가 데이터까지 포함하면
메모리 사용량은 더욱 증가한다.

또한 이후에 수행할 Neighbor Search, Normal Estimation,
RANSAC, Clustering, ICP 등의 연산량도 증가하게 된다.


물체의 형상을 파악하기 위해 모든 점이 필요하지 않다

[Original Point Cloud]
    ●●●●●●●●●●●●●●●●●
    ●●●●●●●●●●●●●●●●●
    ●●●●●●●●●●●●●●●●●
    ●●●●●●●●●●●●●●●●●
    ●●●●●●●●●●●●●●●●●
    ●●●●●●●●●●●●●●●●●
    ●●●●●●●●●●●●●●●●●
              ↓
[Downsampling]
    ●   ●   ●   ●   ●

    ●   ●   ●   ●   ●

    ●   ●   ●   ●   ●

    ●   ●   ●   ●   ●

점의 개수가 감소하더라도 물체의 전체적인 형상을
유지할 수 있다면 이후 연산에 필요한 비용을 줄일 수 있다.

대표적인 방법으로 Voxel Grid Filter가 있다.
~~~

<br/>

  - Voxel Grid Filter
    - 3D 공간을 일정한 크기의 Voxel로 분할하고, 각 Voxel 내부에 존재하는 점들을 하나의 대표점으로 대체하여 전체 점의 개수를 감소시키는 Downsampling 기법
    - 물체의 전체적인 형상을 최대한 유지하면서 데이터의 크기 및 이후 연산량을 감소시킬 수 있다.
~~~text
// Voxel이란?

Pixel (Picture Element)
  - 2D 공간을 구성하는 단위
Voxel (Volume Element)
  - 3D 공간을 구성하는 부피 단위

Pixel                       Voxel

┌────────┐                    ┌────────┐
│        │                   /        /│
│        │                  /        / │
│        │                 ┌────────┐  │
└────────┘                 │        │  │
                           │        │  /
                           │        │ /
                           └────────┘

   2D                          3D

 Width                       Width
 Height                      Height
                             Depth

3D 공간 전체를 일정한 크기의 Voxel로 분할한 것을
Voxel Grid라고 한다.

        ┌────┬────┬────┐
       /    /    /    /│
      ┌────┬────┬────┐ │
     /    /    /    /│ ┤
    ┌────┬────┬────┐ │/│
    │    │    │    │ ┤ │
    ├────┼────┼────┤ │/│
    │    │    │    │ ┤ │
    ├────┼────┼────┤ │/
    │    │    │    │ /
    └────┴────┴────┘


// Voxel Grid Filter의 동작 원리
원본 Point Cloud
        ↓
Voxel 크기 설정
        ↓
3D 공간을 Voxel Grid로 분할
        ↓
각각의 Point가 어느 Voxel에 속하는지 확인
        ↓
Voxel 내부에 존재하는 점들의 Centroid(무게중심) 계산
        ↓
각 Voxel 내부의 점들을 하나의 대표점으로 대체
        ↓
Downsampling된 Point Cloud 생성


[1. 원본 Point Cloud]
       ● ● ●       ● ●
        ● ●       ● ● ●

        ● ●       ● ●
       ● ● ●       ● ● ●

       ● ● ●
        ● ●

[2. Voxel Grid 생성]
    ┌───────────┬───────────┐
    │  ● ● ●    │    ● ●    │
    │   ● ●     │   ● ● ●   │
    ├───────────┼───────────┤
    │   ● ●     │   ● ●     │
    │  ● ● ●    │    ● ● ●  │
    ├───────────┼───────────┤
    │  ● ● ●    │           │
    │   ● ●     │           │
    └───────────┴───────────┘
    
[3. 각 Voxel 내부에 존재하는 점들의 Centroid 계산]
    ┌───────────┬───────────┐
    │           │           │
    │    ●      │     ●     │
    ├───────────┼───────────┤
    │           │           │
    │    ●      │     ●     │
    ├───────────┼───────────┤
    │           │           │
    │    ●      │           │
    └───────────┴───────────┘

점이 존재하지 않는 Voxel은 무시한다.

[4. 최종 결과]

  ● ● ●     ● ●
   ● ●     ● ● ●             ●         ●

   ● ●     ● ●         →
  ● ● ●     ● ● ●            ●         ●

  ● ● ●
   ● ●                       ●


25 Points                 5 Points


-> Voxel의 크기를 정하게 되면 그 안에 포함되게 되는 점을 알수있게되고
-> 그 점들의 평균좌표에 하나를 남긴다고 보면 된다
-> 따라서 Voxel의 크기가 매우 중요하다,
-> Voxel이 크다면 포함되는 점이 많아져서, 형상이 달라질수가 있다

[원본 Point Cloud]

Z
↑
5                      ● ● ● ●
4
3
2    ● ● ● ●
1
0 ──────────────────────────────→ X


[Voxel Size = 10mm]

Z
↑
5                         ●
4
3
2       ●
1
0 ──────────────────────────────→ X


[Voxel Size = 20mm]

Z
↑
5
4
3.5              ●
3
2
1
0 ──────────────────────────────→ X
~~~

<br/>

  - 노이즈 및 이상점 제거 (Noise & Outlier Removal)
    - 3D Camera를 통해 획득한 데이터에는 측정 오차에 의한 노이즈 및 이상점이 존재할 수 있다.
    - 발생 원인
      - 카메라 센서의 측정 오차
      - Stereo Matching 과정에서 잘못된 대응점 선택
      - 물체 표면의 반사
      - 주변 조명의 영향
      - 물체 경계에서 발생하는 깊이 측정 오류

~~~text
[이상적인 측정 결과 - 측면]

Z
↑
│
│
│    ● ● ● ● ● ● ● ● ● ● ● ● ●
│
│
└────────────────────────────────→ X

[실제 측정 결과 - 측면]

Z
↑
│          ●
│                         ●
│
│    ● ●   ● ●   ● ● ●   ● ● ●
│        ●     ●       ●
│
│                  ●
└────────────────────────────────→ X

실제 물체의 깊이가 500mm인 평면이라고 가정하자.

         X       Y       Z
P₀      10      10     500.1
P₁      11      10     499.8
P₂      12      10     500.2
P₃      13      10     830.5   ← Outlier
P₄      14      10     500.0
P₅      15      10     499.9
P₆      16      10     500.3
P₇      17      10     210.2   ← Outlier
P₈      18      10     500.1

이러한 이상점이 존재하면 물체의 크기, 위치, 높이 등을
잘못 계산할 수 있다.

따라서 주변 점들과의 거리 및 분포를 분석하여
이상점을 제거하는 작업이 필요하다.



| 구분 | 설명 | 예시 |
|---|---|---|
| Noise | 측정값에 포함된 작은 흔들림이나 오차 | 499.8, 500.2 |
| Outlier | 주변 데이터의 분포에서 크게 벗어난 점 | 830.5, 210.2 |

- 대표적인 이상점 제거 방법
  - Statistical Outlier Removal (SOR)
    - 주변 점들과의 평균 거리를 통계적으로 분석하여 이상점 제거
    - 정상적인 점들은 주변 점들과 가까이 위치해 있는데, 이상점은 주변 점들과의 거리가 상대적으로 멀지 않을까?
    - KD-Tree 사용
  - Radius Outlier Removal (ROR)
    - 일정 반경 내부에 존재하는 주변 점의 개수가 기준보다 적으면 제거
    - 정상적인 점들은 자신의 주변에 다른 점들이 많이 존재하는데, 이상점은 주변에 다른 점들이 거의 존재하지 않지 않을까?
    - KD-Tree 사용


Statistical Outlier Removal (SOR)
원본 Point Cloud
        ↓
각 Point에서 가장 가까운 K개의 Point 탐색
        ↓
각 Point와 K개의 주변 Point 사이의 평균 거리 계산
        ↓
전체 평균 거리의 평균(Mean)과 표준편차 계산
        ↓
이상점 판단 기준값(Threshold) 설정
        ↓
기준값보다 평균 거리가 큰 Point 제거

-> 여기서의 하이퍼파라미터
MeanK : 평균 거리를 계산할 때 사용할 주변 점의 개수
StddevMulThresh : 표준편차에 곱할 계수 α


Radius Outlier Removal (ROR)
원본 Point Cloud
        ↓
탐색 반경(Radius) 설정
        ↓
최소 주변 점 개수(Min Neighbors) 설정
        ↓
각각의 Point를 중심으로 반경 내의 Point 탐색
        ↓
주변 Point 개수 확인
        ↓
최소 개수보다 적으면 제거
-> 여기서의 하이퍼파라미터
RadiusSearch : 주변 점을 탐색할 반경
MinNeighborsInRadius : 반경 내부에 존재해야 하는 최소 주변 점 개수
~~~

<br/>

  - 불필요한 영역 제거 (ROI Filtering)
    - ROI (Region of Interest)
    - 전체 Point Cloud에서 관심 있는 영역의 데이터만 추출하는 작업
    - 2D Image Processing에서는 X, Y축을 이용하여 관심 영역을 설정하지만 3D에서는 X, Y, Z축을 이용하여 공간적인 관심 영역을 설정할 수 있다.

~~~text
                 [3D Camera]
                      ↓
    ┌─────────────────────────────────┐
    │                                 │
    │   벽면              주변 장비   │
    │       ┌──────────────────┐      │
    │       │                  │      │
    │       │  부품 A   부품 B │      │
    │       │                  │      │
    │       │      작업대      │      │
    │       └──────────────────┘      │
    │              바닥               │
    └─────────────────────────────────┘

작업대 위에 존재하는 부품을 검사하는 것이 목적이라면
벽면, 바닥, 주변 장비 등의 Point Cloud는 불필요하다.

따라서 카메라 좌표계에서 관심 영역을 설정한다.

단위 = mm
-300 ≤ X ≤ 300
-200 ≤ Y ≤ 200
 400 ≤ Z ≤ 800

해당 범위에 포함되는 Point만 남기고
나머지 Point를 제거한다.


- 대표적인 ROI Filtering 방법
  - PassThrough Filter
    - 특정 좌표축의 값이 지정한 범위에 포함되는 점을 추출
  - Crop Box Filter
    - 3D 공간에서 지정한 Box 영역에 포함되는 점을 추출
    - X, Y, Z축의 최솟값과 최댓값을 설정하여 직육면체 내부의 Point만 추출
    - Box의 회전 및 이동 설정 가능
  - 각 Point의 좌표만 검사하므로 시간 복잡도는 O(N)
~~~

<br/>

  - Image Filtering vs Point Cloud Filtering

| 구분 | Image Filtering | Point Cloud Filtering |
|---|---|---|
| 처리 대상 | Pixel | Point |
| 처리 공간 | 2D | 3D |
| 노이즈 제거 | Median Filter | Statistical Outlier Removal |
| 데이터 크기 감소 | Image Resize | Voxel Grid Filter |
| 관심 영역 설정 | ROI, Crop | PassThrough, Crop Box |
| 주변 데이터 탐색 | 픽셀 인덱스 | 공간 거리 기반 탐색 |

<br/>

  - Point Cloud Filtering 시 주의사항
    - 과도한 Downsampling은 물체의 세부 형상 및 경계 정보를 손실시킬 수 있다.
    - 과도한 Outlier Removal은 실제 물체의 돌출부나 결함까지 제거할 수 있다.
    - 산업용 3D 검사에서는 측정하고자 하는 최소 형상 크기와 요구 정밀도를 고려하여 Filtering을 수행해야 한다.

~~~text
[실제 물체]

                ┌──────────────
                │ 1mm
────────────────┘


[원본 Point Cloud]

                ● ● ● ● ● ● ●
                ●
● ● ● ● ● ● ● ●


[과도한 Downsampling]

        ●               ●
●               ●


처리 속도를 높이기 위해 Point의 개수를 지나치게 줄이면
실제로 측정해야 하는 1mm의 단차 정보가 손실될 수 있다.
~~~

<br/>

  - 산업용 3D 검사 시스템에서의 활용 예시

~~~text
             Original Point Cloud
                      │
           ┌──────────┴──────────┐
           ↓                     ↓
    원본 데이터 보존          Filtering
           │                     │
           │               물체 인식 및 분리
           │                     │
           │               물체 위치 추정
           │                     │
           └──────────┬──────────┘
                      ↓
             원본에서 검사 영역 추출
                      ↓
                정밀 치수 측정


물체 인식 및 위치 추정 과정에서는 Filtering을 적용하여
연산량을 감소시킨다.

정밀 치수 측정 과정에서는 원본 데이터의 해상도를
최대한 활용하여 측정에 필요한 정보의 손실을 줄인다.


Original Point Cloud
        ↓
ROI Filtering
불필요한 공간 제거
        ↓
Voxel Grid Filter
데이터 크기 감소
        ↓
Outlier Removal
이상점 제거
        ↓
Filtered Point Cloud
~~~

###### [Point Cloud Filtering](#point-cloud-filtering)
###### [Point Cloud Processing](#point-cloud-processing)

<br/>
<br/>

# Neighbor Search & Normal Estimation

<br/>

  - Neighbor Search(이웃 탐색)
    - 특정 Point를 기준으로 주변에 존재하는 Point들을 탐색하는 과정
    - Point Cloud Filtering, Normal Estimation, Clustering, ICP 등에서 사용

~~~text
// Neighbor Search

Neighbor Search
│
├── 탐색 조건
│   ├── K-Nearest Neighbors (KNN)
│   │   └── 가장 가까운 K개의 Point 탐색
│   │
│   └── Radius Search
│       └── 일정 반경 내부에 존재하는 Point 탐색
│
└── 탐색 구현 방법
    ├── Brute Force
    │   └── 모든 Point와의 거리를 직접 계산
    │
    └── KD-Tree 활용
        └── 공간을 분할하여 효율적으로 주변 Point 탐색


KNN과 KD-Tree의 차이

KNN
  - 특정 Point에서 가장 가까운 K개의 Point를 찾는 것

KD-Tree
  - 공간을 분할하여 효율적인 탐색을 가능하게 하는 자료구조


따라서 Brute Force를 이용하여 KNN을 수행할 수도 있고,
KD-Tree를 이용하여 KNN을 수행할 수도 있다.


KNN에서 K는 탐색하고자 하는 주변 Point의 개수
KD-Tree에서 K는 데이터가 존재하는 공간의 차원 수를 의미한다.


Brute Force (완전 탐색)을 하게 되면, 모든 점에 대해서 거리를 계산해야 하기 때문에, 
전체 Point의 주변 점 탐색 = O(N²)
이 되어서 너무 느려지게 된다

KD-Tree에서는, 
Y
↑
7 │
6 │           C
5 │  A                                   G
4 │        B  ★                 D     F
3 │                                E
2 │
1 │
0 └──────────────────────────────────────────→ X
     1  2  3  4  5  6  7  8  9 10 11 12 13

★ = Q(4, 4)


Q에서 가장 가까운 Point 2개를 찾는다고 가정한다.

이미 B와 C를 탐색하여 다음과 같은 결과를 얻었다면

B와의 거리 = 1
C와의 거리 = 2

현재보다 더 가까운 Point를 찾기 위해서는
Q로부터 거리가 2 이하인 영역만 확인하면 된다.

그런데 D, E, F, G는 모두 X좌표가 10 이상이다.

Q의 X좌표 = 4

X축에서의 최소 거리 = 10 - 4 = 6

따라서 D, E, F, G는 Y좌표가 무엇이든
B와 C보다 가까워질 수 없다.

즉, 해당 Point들과의 실제 거리를 일일이 계산할 필요가 없다.

그렇다면 처음부터 Point들을 공간적으로 분할하여 관리한다면?

멀리 떨어져 있는 영역 전체를 탐색 대상에서 제외할 수 있고,
불필요한 거리 계산 횟수를 감소시킬 수 있다.

이러한 공간 탐색을 효율적으로 수행하기 위해 사용하는
대표적인 자료구조가 KD-Tree이다.
~~~

<br/>

  - KD-Tree
~~~text
// 3D Point Cloud를 이용한 KD-Tree 생성 예시

        X       Y       Z
        
A       1       5       3
B       3       4       5
C       4       6       4
D      10       4       6
E      11       3       6
F      12       4       7
G      13       5       3
H       2       2       2
I       7       3       8
J       5       7       1
K       6       8       7
L      14       1       3
M      15       2       9
N      16       7       1
O      17       6       8

1. Depth 0 (X축 기준 분할)

X좌표를 기준으로 정렬
Point   A   H   B   C   J   K   I    D    E   F   G   L   M   N   O
X       1   2   3   4   5   6   7   10   11  12  13  14  15  16  17
                                     ↑
                                   Median
D(10, 4, 6)를 Root Node로 선택
X = 10을 기준으로 공간 분할

                         D
                     (X = 10)
                     /      \
                    /        \
        A,H,B,C,J,K,I        E,F,G,L,M,N,O

            X < 10              X > 10

2. Depth 1 (Y축 기준 분할)
각각의 영역에서 Y좌표를 기준으로 정렬

왼쪽 영역 (X < 10)
Point   H   I   B   A   C   J   K
Y       2   3   4   5   6   7   8
                    ↑
                  Median

오른쪽 영역 (X > 10)
Point   L   M   E   F   G   O   N
Y       1   2   3   4   5   6   7
                    ↑
                  Median


                       D (X=10)
                      /        \
                A (Y=5)        F (Y=4)
                /     \        /     \
            H,I,B    C,J,K  L,M,E   G,O,N

3. Depth 2 (Z축 기준 분할)
각각의 영역에서 Z좌표를 기준으로 정렬

Point       Z좌표        Median
H, B, I     2, 5, 8       B (Z=5)
J, C, K     1, 4, 7       C (Z=4)
L, E, M     3, 6, 9       E (Z=6)
N, G, O     1, 3, 8       G (Z=3)


4. 최종 KD-Tree
                              D
                           (X=10)
                         /        \
                        /          \
                       A            F
                     (Y=5)        (Y=4)
                    /     \      /     \
                   B       C    E       G
                 (Z=5)  (Z=4) (Z=6)  (Z=3)
                 /   \   /  \  /  \   /  \
                H     I J    K L   M N    O

각 영역에 하나의 Point만 남았으므로
Leaf Node(말단 노드)로 설정하고 분할을 종료한다.

5. 공간 분할 결과
Point       X축 조건      Y축 조건      Z축 조건

H           X < 10        Y < 5         Z < 5
I           X < 10        Y < 5         Z > 5
J           X < 10        Y > 5         Z < 4
K           X < 10        Y > 5         Z > 4
L           X > 10        Y < 4         Z < 6
M           X > 10        Y < 4         Z > 6
N           X > 10        Y > 4         Z < 3
O           X > 10        Y > 4         Z > 3

트리의 깊이가 깊어질수록 이전에 분할했던 공간의 조건들이 누적된다.

전체 3D 공간 (1개)
        ↓
X축 기준 분할 (2개)
        ↓
Y축 기준 분할 (4개)
        ↓
Z축 기준 분할 (8개)

KD-Tree를 생성하는 과정에서는 Point 사이의 거리를 계산하지 않는다.
원본 Point의 좌표와 개수를 유지하면서 효율적인 탐색을 위한
공간 분할 자료구조를 생성한다.
~~~

<br/>

  - KD-Tree를 이용한 KNN 탐색
    - Backtracking — 부모 노드로 돌아가서 반대편 영역도 탐색해야 하는지 확인하는 과정
    - Pruning — 더 가까운 점이 존재할 가능성이 없는 영역을 탐색에서 제외하는 과정

~~~text
만약에

Q = (4, 4, 4)
K = 2
                             D
                          (X=10)
                        /        \
                       /          \
                      A            F
                    (Y=5)        (Y=4)
                   /     \      /     \
                  B       C    E       G
                (Z=5)  (Z=4) (Z=6)  (Z=3)
                /   \   /  \  /  \   /  \
               H     I J    K L   M N    O

이런 트리가 있다고 했을때 Q = (4, 4, 4)와 가까운 2개의 점을 탐색한다고 했을때
맨 처음에는 루트인 D부터 들어가서 점Q와 거리를 계산하게 되고
내려갈때 마다 점Q와 비교는 분할된 X면 X축, Y면 Y축, Z면 Z축중 1개만 가지고
크냐 작냐로 해서 밑으로 내려간다
하지만 이렇게 되면 방문하지 않은 점이 점Q와 더 가까울 가능성이 충분히 존재 해버리게 된다
따라서, Backtracking, Pruning 가 필요하게 된다

// Backtracking & Pruning 과정
현재 KNN 후보 가 다음과 같다고 할때
B = 1.414
A = 3.317

현재 후보 중 가장 먼 Point의 거리보다 가까운 Point가 발견되면
기존 후보를 교체해야 한다.

따라서 현재 탐색 반경은 3.317이 된다.

Search Radius = 현재 K번째로 가까운 Point의 거리

3D 공간에서는 Q를 중심으로 Search Radius를 반지름으로 하는
구(Sphere) 형태의 탐색 영역을 생성한다고 생각하면 된다.

후보가 K개만큼 확보되기 전까지는 탐색 반경을 무한대로 설정한다.
Backtracking 과정에서는 Q와 분할 평면 사이의 거리를 계산한다.

분할 평면까지의 거리 ≤ Search Radius
    → 반대편 영역에도 더 가까운 Point가 존재할 수 있으므로 탐색
분할 평면까지의 거리 > Search Radius
    → 더 가까운 Point가 존재할 수 없으므로 Pruning

1. H → B로 Backtracking
                  B (3, 4, 5)
                    (Z=5)
                   /     \
                  /       \
         H (2, 2, 2)     I (7, 3, 8)


B의 분할 평면 = Z = 5
Q = (4, 4, 4)
Q와 분할 평면 사이의 거리

Distance = |Q.z - B.z|
         = |4 - 5|
         = 1

Search Radius = 3.317
1 < 3.317
탐색 반경이 분할 평면을 넘어가기 때문에
반대편 영역에도 더 가까운 Point가 존재할 가능성이 있다.
따라서 I를 탐색한다.

I = (7, 3, 8)
d = √26 ≈ 5.099

기존 후보보다 멀기 때문에 제외한다.

현재 KNN 후보 = [B, A]
Search Radius = 3.317

2. B → A로 Backtracking
                       A (1, 5, 3)
                         (Y=5)
                        /     \
                       /       \
                      B         C
                    /   \     /   \
                   H     I   J     K

A의 분할 평면 = Y = 5
Distance = |Q.y - A.y|
         = |4 - 5|
         = 1

Search Radius = 3.317
1 < 3.317
따라서 반대편 영역인 C를 탐색한다.

C = (4, 6, 4)
d = √4 = 2

기존 후보와 비교

B = 1.414
C = 2.000
A = 3.317

A를 제외하고 C를 새로운 후보로 등록한다.

현재 KNN 후보 = [B, C]
Search Radius = 3.317 → 2.000
더 가까운 Point를 발견하면서 탐색 반경이 감소한다.

3. C의 자식 노드 탐색

                 C (4, 6, 4)
                    (Z=4)
                   /     \
                  /       \
           J (5, 7, 1)    K (6, 8, 7)

C의 분할 평면 = Z = 4

Distance = |Q.z - C.z|
         = |4 - 4|
         = 0

Search Radius = 2

Q가 분할 평면 위에 존재하므로 양쪽 영역을 모두 탐색한다.
좌표가 동일한 경우 왼쪽부터 탐색한다고 가정한다.

J = (5, 7, 1)
d = √19 ≈ 4.359

K = (6, 8, 7)
d = √29 ≈ 5.385

두 Point 모두 기존 후보보다 멀기 때문에 제외한다.

현재 KNN 후보 = [B, C]
Search Radius = 2

4. Root Node인 D로 Backtracking
                            [D]
                          (X=10)
                        /        \
                       /          \
                    [A]            F
                    (Y=5)        (Y=4)
                   /     \      /     \
                 [B]     [C]   E       G
                /   \   /  \  /  \   /  \
              [H]   [I][J] [K]L   M N    O

D의 분할 평면 = X = 10

Distance = |Q.x - D.x|
         = |4 - 10|
         = 6

Search Radius = 2
6 > 2

현재 탐색 반경이 분할 평면에 도달하지 못한다.

오른쪽 영역에 존재하는 모든 Point는 X > 10이라는
조건을 만족하고 있으므로 Y, Z좌표가 무엇이든
Q와의 거리가 6보다 작아질 수 없다.

이미 거리가 1.414인 B와 거리가 2인 C를 확보했으므로
오른쪽 영역 전체를 탐색할 필요가 없다.

                             D
                          (X=10)
                        /        \
                       /          ✕
                      A            F
                     / \          / \
                    B   C        E   G
                   / \ / \      / \ / \
                  H  I J  K    L  M N  O
                               └────────┘
                                 Pruning

최종 탐색 결과

탐색 순서
D → A → B → H → I → C → J → K

탐색을 생략한 Point
F, E, G, L, M, N, O

최종 KNN 결과

B = (3, 4, 5) → 거리 1.414
C = (4, 6, 4) → 거리 2.000

Brute Force 거리 계산 횟수 = 15회
KD-Tree 거리 계산 횟수     = 8회

KD-Tree는 분할 평면까지의 거리와 탐색 반경을 비교하여
불필요한 영역 전체를 탐색 대상에서 제외할 수 있다.
~~~

<br/>

  - Radius Search
    - Radius Search는 특정 Point를 기준으로 사용자가 지정한 반경 내부에 존재하는 모든 Point를 탐색하는 방법
    - KD-Tree를 이용한 탐색 과정은 KNN과 동일하지만 Search Radius가 고정되어 있다.

~~~text
[KNN]

Q = (4, 4, 4)
K = 2

Q에서 가장 가까운 Point 2개를 찾아라.
탐색할 Point의 개수는 고정
탐색 반경은 탐색 과정에서 변경됨


[Radius Search]

Q = (4, 4, 4)
Radius = 3.5

Q에서 반경 3.5 이내에 존재하는 모든 Point를 찾아라.
탐색 반경은 고정
탐색 결과의 Point 개수는 달라질 수 있음


Q = (4, 4, 4)
Search Radius = 3.5

각 노드를 방문하면서 Q와의 거리를 계산한다.
Point와의 거리 ≤ Search Radius
    → 결과 목록에 추가
Point와의 거리 > Search Radius
    → 결과 목록에서 제외

Backtracking & Pruning
분할 평면까지의 거리 ≤ Search Radius
    → 반대편 영역 탐색
분할 평면까지의 거리 > Search Radius
    → 반대편 영역 Pruning

여기서 제일 주의할 것은
현재 방문한 Point가 탐색 반경 외부에 존재하더라도
자식 노드가 탐색 반경 내부에 존재할 수 있으므로
해당 Point와의 거리만으로 하위 영역 전체를 제외할 수 없다.

반면 Backtracking 과정에서 분할 평면까지의 거리가
탐색 반경보다 크다면 반대편 영역에 존재하는 모든 Point는
탐색 반경 외부에 존재하므로 하위 노드 전체를 제외할 수 있다.
~~~

<br/>

  - Brute Force vs KD-Tree

| 구분 | Brute Force | KD-Tree |
|---|---|---|
| 탐색 방법 | 전체 Point와 직접 거리 계산 | 공간 분할 및 Pruning |
| 자료구조 생성 | 불필요 | 일반적으로 O(N log N) |
| 단일 최근접점 탐색 | O(N) | 평균적으로 O(log N) 기대 |
| 전체 Point의 최근접점 탐색 | O(N²) | 평균적으로 O(N log N) 기대 |
| 최악의 단일 탐색 | O(N) | O(N) |
| 추가 메모리 | 적음 | Tree 저장 공간 필요 |
| 소규모 데이터 | 구현이 간단하고 효율적일 수 있음 | Tree 생성 비용 발생 |
| 대규모 반복 탐색 | 연산량 증가 | 유리한 경우가 많음 |

  - KD-Tree의 탐색 성능은 데이터의 분포, 차원 수, 트리의 균형에 영향을 받는다.
  - 위 평균 탐색 복잡도는 저차원 공간에서 K가 작은 경우를 가정한다.
  - 동일한 Point Cloud에 대해 KD-Tree를 한 번 생성하고 반복적으로 재사용할 수 있다.

<br/>
<br/>
<br/>

  - Normal Estimation
    - Normal Estimation(법선 추정)은 Point Cloud에서 각 Point의 주변 점들을 분석하여 해당 위치에서 물체 표면의 법선 벡터를 추정하는 과정
    - Normal Estimation이 왜 필요한가?
      - 점3개를 알고 있으면(즉, 두개의 백터) 외적(Cross Product)를 통해서 면의 법선 벡터를 구할 수 있었는데, 현실에서 구한 Point Cloud는 점이 정확하지 않고 모든점에 오차가 존재함, 그래서 어떤점 3개를 골랐느냐에 따라서 법선벡터가 다 다르게 되버린다.그래서, 주변 점들의 공간적인 분포를 분석해서 물체의 표면을 추정하고, 해당 표면의 법선 벡터를 구해야 한다. 그것이, Normal Estimation
      - Normal Estimation은 주변 Point들의 분포를 분석하여 해당 위치에서의 표면 법선 벡터를 추정하는 과정
      - 대표적인 방법으로 PCA를 이용한 Local Plane Fitting이 있다.

<br/>

~~~text
// Normal Estimation

Computer Graphics (Triangle Mesh)
Vertex 간의 연결 정보가 존재
        ↓
Triangle을 구성하는 두 벡터의 외적
        ↓
Normal Vector 계산


Point Cloud
일반적으로 Point 간의 연결 정보가 존재하지 않음
        ↓
Neighbor Search를 통한 주변 Point 탐색
        ↓
주변 Point들의 공간적인 분포 분석
        ↓
Local Plane Fitting (국소 평면 추정)
        ↓
Normal Vector 추정
~~~

<br/>

  - Local Plane Fitting
    - 특정 Point 주변에 존재하는 점들의 분포를 가장 잘 표현하는 평면을 추정하는 과정, 그 과정에서 수학적 개념을 사용하게 된다
      - Covariance Matrix (공분산 행렬)
      - Eigenvalue (고유값)
      - Eigenvector (고유벡터)
      - PCA (주성분 분석)
        - 데이터의 분산이 가장 큰 방향을 순차적으로 찾아 서로 직교하는 새로운 좌표축을 구성하고, 이를 통해 데이터의 분포와 구조를 분석하는 기법, Local Plane Fitting은 PCA기법중 하나이다
    - Local Plane Fitting의 핵심 원리
      - 최적의 평면은 주변 Point들의 Centroid를 통과한다.
        - 직관 : 각점들의 평균을 구하면 해당 평균에 있는 그 점이 사실상 최적의 점이 되는데
        - 그것은 최적의 평면이 그 점을 가진다는 것과 같다
      - 주변 Point들이 가장 적게 퍼져 있는 방향이 해당 평면의 법선 방향이다.
        - 직관 : 물체가 평면이기 때문에, 만약 x,y축에 존재하는 2d면 z축에는 당연히 점 하나 없다
        - 그것을 말하는것
~~~text
Local Plane Fitting 설명

// 분산 이란?
X = [9, 10, 11]
X = [0, 10, 20]
이 두개의 평균은 10으로 동일하나 직관적으로 봐도
위에 있는 것이 더 촘촘하고 아래에 넓찍 하다

분산(Variance) 공식
Var(X) = Σ(Xᵢ - μx)² / N
Var(X) = ((9-10)² + (10-10)² + (11-10)²) / 3 = 0.667
Var(X) = ((0-10)² + (10-10)² + (20-10)²) / 3 = 66.667
분산이 클수록 멀리 떨어져 있는것이다

///////////////////////////////////
///////////////////////////////////

공분산(Covariance)이란
분산이 하나의 데이터가 얼마나 퍼져 있는지를 나타낸다면,
공분산은 두 변수가 각각의 평균을 기준으로 어떻게 함께 변화하는지를 나타내는 값

양의 공분산(Positive Covariance)
X가 증가할 때 Z도 증가 = Cov(X, Z) > 0

         X       Z
A       -2      -2
B       -1      -1
C        0       0
D        1       1
E        2       2

음의 공분산(Negative Covariance)
반대로 X가 증가할 때 Z가 감소 = Cov(X, Z) < 0

         X       Z

A       -2       2
B       -1       1
C        0       0
D        1      -1
E        2      -2

공분산이 0인 경우
X가 증가한다고 해서 Z가 증가하거나 감소하는 일정한 선형 경향이 없음
Cov(X, Z) = 0

         X       Z

A       -1      -1
B        1      -1
C       -1       1
D        1       1

[분산]
Var(X) = Σ((Xᵢ - μx) × (Xᵢ - μx)) / N
[공분산]
Cov(X, Z) = Σ((Xᵢ - μx) × (Zᵢ - μz)) / N
따라서,
분산은 자기 자신과의 공분산이라고 생각할 수도 있다

Covariance Matrix(공분산 행렬)?
          X           Y           Z
    ┌                                     ┐
X   │ Cov(X,X)    Cov(X,Y)    Cov(X,Z)    │
    │                                     │
Y   │ Cov(Y,X)    Cov(Y,Y)    Cov(Y,Z)    │
    │                                     │
Z   │ Cov(Z,X)    Cov(Z,Y)    Cov(Z,Z)    │
    └                                     ┘
대각선은 자기 자신과의 공분산이다.(= 분산)

///////////////////////////////////
///////////////////////////////////

Eigenvector — 고유벡터
-> 어느 방향으로 퍼져 있는가
Eigenvalue — 고유값
-> 해당 방향으로 얼마나 퍼져 있는가

상대적으로 면이 있는 Point Cloud방향은 고유값이 높고
법선 벡터쪽의 고유값은 훨씬 낮게 된다

A × v = λ × v
A = 행렬
v = 고유벡터 (Eigenvector)
λ = 고유값 (Eigenvalue)

공분산 행렬이 만약 아래와 같다면
    ┌             ┐
    │ 1    0    1 │
Σ = │ 0    1    0 │
    │ 1    0    1 │
    └             ┘

┌           ┐   ┌   ┐       ┌   ┐
│ 1   0   1 │   │ a │       │ a │
│ 0   1   0 │ × │ b │ = λ × │ b │
│ 1   0   1 │   │ c │       │ c │
└           ┘   └   ┘       └   ┘
이 연립 방정식을 풀면, 여러개의 교유벡터가 나오는데
이때 고유값도 같이 구할수 있게 된다

고유벡터     고유값
(1, 0, 1)    2
(0, 1, 0)    1
(-1, 0, 1)   0
///////////////////////////////////
///////////////////////////////////

Covariance Matrix 계산과,
Local Plane Fitting의 과정

다음과 같이 기울어진 평면에 존재하는 Point들이 있다고 가정한다.

        X       Y       Z
A       0       0      29
B       2       0      31
C       0       2      29
D       2       2      31

1. Centroid 계산
Cx = (0 + 2 + 0 + 2) / 4 = 1
Cy = (0 + 0 + 2 + 2) / 4 = 1
Cz = (29 + 31 + 29 + 31) / 4 = 30

Centroid = (1, 1, 30)

2. Centering (중심화)
모든 Point에서 Centroid를 빼서
절대적인 위치의 영향을 제거하고 점들의 분포를 분석한다.

P' = P - Centroid

        X'      Y'      Z'
A       -1      -1      -1
B        1      -1       1
C       -1       1      -1
D        1       1       1

3. 분산 계산
Var(X) = ((-1 × -1) + (1 × 1) + (-1 × -1) + (1 × 1)) / 4 = 1
Var(Y) = ((-1 × -1) + (-1 × -1) + (1 × 1) + (1 × 1)) / 4 = 1
Var(Z) = ((-1 × -1) + (1 × 1) + (-1 × -1) + (1 × 1)) / 4 = 1

4. 공분산 계산
이미 Centering을 수행했으므로
각 좌표의 값을 곱한 후 평균을 구하면 된다.

Cov(X, Y) = ((-1 × -1) + (1 × -1) + (-1 × 1) + (1 × 1)) / 4 = 0
Cov(X, Z) = ((-1 × -1) + (1 × 1) + (-1 × -1) + (1 × 1)) / 4 = 1
Cov(Y, Z) = ((-1 × -1) + (-1 × 1) + (1 × -1) + (1 × 1)) / 4 = 0

5. Covariance Matrix 생성
    ┌                                    ┐
    │ Var(X)     Cov(X,Y)    Cov(X,Z)    │
Σ = │ Cov(Y,X)   Var(Y)      Cov(Y,Z)    │
    │ Cov(Z,X)   Cov(Z,Y)    Var(Z)      │
    └                                    ┘
    ┌             ┐
    │ 1    0    1 │
Σ = │ 0    1    0 │
    │ 1    0    1 │
    └             ┘

행렬의 곱셈을 이용하면 다음과 같이 표현할 수 있다.

Centering된 Point들을 행렬로 구성
    ┌                ┐
    │ -1    -1    -1 │
M = │  1    -1     1 │
    │ -1     1    -1 │
    │  1     1     1 │
    └                ┘

Σ = (Mᵀ × M) / N

    ┌             ┐
    │ 4    0    4 │
  = │ 0    4    0 │ / 4
    │ 4    0    4 │
    └             ┘

    ┌             ┐
    │ 1    0    1 │
  = │ 0    1    0 │
    │ 1    0    1 │
    └             ┘

X, Y, Z축의 분산은 모두 동일하지만
X와 Z의 공분산이 1이라는 것을 확인할 수 있다.
즉, X와 Z가 함께 변화하는 경향이 존재한다.

6. 공분산 행렬을 이용한 데이터의 분포 확인
하여 법선 벡터 구하기

공분산 행렬을 보고 법선 벡터를 구하기 위해서는,
- Eigenvalue — 고유값
- Eigenvector — 고유벡터
을 사용하게 구하게 된다

λ₁ = 2    → v₁ = ( 1, 0, 1)
λ₂ = 1    → v₂ = ( 0, 1, 0)
λ₃ = 0    → v₃ = (-1, 0, 1)
-> 이렇게 3가지가 현재 데이터에서는 나오게 된다
가장 작은 Eigenvalue에 대응하는 Eigenvector가 법선 벡터가 된다

각각의 고유벡터를 정규화하면
v₁ = ( 0.7071, 0, 0.7071)
v₂ = ( 0,      1, 0     )
v₃ = (-0.7071, 0, 0.7071)

따라서

Normal Vector = (-0.7071, 0, 0.7071)
또는 반대 방향인
Normal Vector = (0.7071, 0, -0.7071)
여기까지 구할 수 있게 된다

7. 평면의 방정식 구하기 (Plane Equation)
-> 현재 이 과정에서 이것은 불필요한 과정임(Normal Estimation, Normal Orientation)
앞에서 구한 Centroid와 Normal Vector를 이용하면
해당 Local Plane의 방정식도 구할 수 있다.

하지만 Normal Estimation이 목적이라면
이미 법선 벡터를 획득했으므로
평면의 방정식을 별도로 계산할 필요는 없다

앞에서 구한 Centroid와 Normal Vector를 이용하면
해당 Local Plane의 방정식도 구할 수 있다.

Centroid = (1, 1, 30)
Normal Vector = (-0.7071, 0, 0.7071)

평면 위의 임의의 점을 P = (X, Y, Z)라고 가정한다.
Centroid와 P는 동일한 평면 위에 존재하므로
Centroid에서 P를 향하는 벡터는 법선 벡터와 수직이다.

따라서 두 벡터의 내적은 0이 된다.
N · (P - Centroid) = 0

각각의 값을 대입하면
(-0.7071, 0, 0.7071) · ((X, Y, Z) - (1, 1, 30)) = 0
(-0.7071, 0, 0.7071) · (X-1, Y-1, Z-30) = 0

내적을 수행하면
-0.7071(X-1) + 0(Y-1) + 0.7071(Z-30) = 0

양변을 0.7071로 나누면
-(X-1) + (Z-30) = 0
-X + 1 + Z - 30 = 0
-X + Z - 29 = 0

따라서 최종 평면의 방정식은
-X + Z - 29 = 0

또는
Z = X + 29

[평면의 방정식 검증]
처음에 사용했던 4개의 Point를 다시 대입해 본다.
        X       Y       Z
A       0       0      29
B       2       0      31
C       0       2      29
D       2       2      31

Z = X + 29

A → 29 = 0 + 29  (성립)
B → 31 = 2 + 29  (성립)
C → 29 = 0 + 29  (성립)
D → 31 = 2 + 29  (성립)

따라서 모든 Point가 해당 평면 위에 존재한다는 것을
확인할 수 있다.

Y가 평면의 방정식에서 사라진 이유는
법선 벡터의 Y 성분이 0이기 때문이다.

즉, Y축 방향으로 이동하더라도 Z값은 변하지 않고,
X축 방향으로 1만큼 이동하면 Z값도 1만큼 증가하는
기울어진 평면이라는 것을 알 수 있다.


8. Normal Orientation(법선 방향 정렬)
추정된 법선 벡터가 특정 기준에 따라 일관된 방향을 향하도록 결정하고 정렬하는 과정

[Normal Orientation 수행 전]
    ↑       ↑   ↑           ↑
    │       │   │           │
    ●───●───●───●───●───●───●───●
        │           │   │       │
        ↓           ↓   ↓       ↓
-> 현재 이렇게 각각의 점이 2가지 방향으로 결정되는데,
-> 이것을 하나로 정렬해야 한다
-> 이제 이렇게 양방향으로 나온 2개의 벡터중에서 하나를 선택해야 한다


카메라가 있기 때문에 여기서는,
PCA를 이용해서 구한 Normal Vector 와
해당 Point에서 Camera를 향하는 Vector 를
내적하여

N · V > 0
→ 법선 벡터가 카메라 쪽을 향하고 있음
→ 기존 법선 벡터 유지

N · V < 0
→ 법선 벡터가 카메라 반대쪽을 향하고 있음
→ 법선 벡터에 -1을 곱해서 방향 변경

N · V = 0
→ 두 벡터가 수직
→ 해당 기준만으로 방향을 결정하기 어려움


~~~

<br/>

~~~text
Normal Estimation (법선 추정)
│
├── Neighbor Search (이웃 탐색)
│   ├── KD-Tree
│   ├── KNN
│   └── Radius Search
│
├── Local Plane Fitting (국소 평면 추정)
│   │
│   ├── PCA (주성분 분석)
│   │   ├── Centroid 계산
│   │   ├── Centering
│   │   ├── Covariance Matrix 계산
│   │   ├── Eigenvalue 계산
│   │   ├── Eigenvector 계산
│   │   └── 주성분 결정
│   │
│   ├── 최소 고유값에 대응하는 고유벡터 선택
│   └── Normal Vector 및 국소 평면 결정
│
└── Normal Orientation (법선 방향 정렬)
    ├── 카메라 방향 벡터 계산
    ├── 내적 계산
    └── 법선 방향 결정
~~~

<br/>

  - 전체 과정 정리
~~~text
// Normal Estimation 전체 과정
// PCA 기반 Local Plane Fitting 및 Camera Viewpoint 기반 방향 정렬

원본 Point Cloud
(X, Y, Z)
        ↓

[1. Neighbor Search — 주변 Point 탐색]
KD-Tree 생성
- 3D 공간을 분할하여 효율적인 탐색을 위한 자료구조 생성
        ↓
KNN 또는 Radius Search
- 가장 가까운 K개의 점 또는 일정 반경 내부의 점 탐색
        ↓
주변 Point 확보
- 해당 위치의 표면을 추정하기 위한 데이터 확보
        ↓

[2. Local Plane Fitting — 국소 평면 추정 시작]
    [2-1. PCA — 주성분 분석 시작]
    Centroid 계산
    - 주변 Point들의 평균 좌표 계산
    - 최적의 평면이 통과하는 위치 확보
            ↓
    Centering (중심화)
    - 각 Point에서 Centroid를 뺀다.
    - 절대적인 위치의 영향을 제거하고 분포를 분석한다.

    P' = P - Centroid
            ↓
    Covariance Matrix (공분산 행렬) 계산
    - 각 축으로 얼마나 퍼져 있는지 계산 (분산)
    - 각 축이 어떻게 함께 변화하는지 계산 (공분산)

    Σ = (Mᵀ × M) / N
            ↓
    Eigenvalue & Eigenvector 계산
    - Eigenvector = 데이터가 퍼져 있는 주성분 방향
    - Eigenvalue = 해당 방향으로의 분산
            ↓
    고유값의 크기에 따라 주성분 결정

    PC1 = 가장 많이 퍼져 있는 방향
    PC2 = 두 번째로 많이 퍼져 있는 방향
    PC3 = 가장 적게 퍼져 있는 방향

    [2-1. PCA 종료]
        ↓
최소 고유값에 대응하는 고유벡터 선택
- 주변 Point들이 가장 적게 퍼져 있는 방향
- 추정된 평면에 수직인 방향
        ↓
Normal Vector 획득
- Centroid와 Normal Vector를 이용하여 평면 결정

N · (P - Centroid) = 0

- 법선 벡터는 서로 반대인 두 방향 모두 가능하다.

[2. Local Plane Fitting 종료]
        ↓

[3. Normal Orientation — 법선 방향 정렬]
Point에서 Camera를 향하는 벡터 계산

V = Camera Position - Point Position
        ↓
Normal Vector와 내적 수행

Dot = N · V
        ↓
법선 벡터의 방향 결정

Dot > 0  → 기존 방향 유지
Dot < 0  → 방향 반전 (N = -N)
Dot = 0  → 해당 기준만으로 방향 결정 불가
        ↓
최종 Normal Vector 획득

[3. Normal Orientation 종료]
각 Point에 대해 주변 점 탐색부터 방향 정렬까지 반복
        ↓
Normal Estimation 완료

[최종 데이터]
기존 Point Cloud
(X, Y, Z)

Normal Estimation 이후
(X, Y, Z, Nx, Ny, Nz)
~~~

###### [Neighbor Search & Normal Estimation](#neighbor-search--normal-estimation)
###### [Point Cloud Processing](#point-cloud-processing)

<br/>
<br/>

# Point Cloud Segmentation
  - Point Cloud Segmentation(점군 분할)이란 하나의 Point Cloud에 존재하는 점들을 위치, 거리, 표면의 방향, 기하학적 특징 등의 기준에 따라 의미 있는 그룹으로 분리하는 과정
  - RANSAC 을 사용한다

<br/>

  - RANSAC(Random Sample Consensus)
    - 전체 데이터에서 무작위로 일부 데이터를 선택하여 모델을 추정하고, 해당 모델을 지지하는 데이터가 가장 많은 모델을 찾는 알고리즘
    - 앞서 COLMAP에서 잘못된 특징점 매칭을 걸러낼 때도 사용했던 알고리즘
    - PCA는 주어진 점들을 가장 잘 표현하는 평면을 추정하고, RANSAC은 여러 데이터가 섞여 있을 때 어떤 점들이 동일한 모델에 속하는지 찾아낼 수 있다.


~~~text
// 전체 Point Cloud에 바로 PCA를 적용하면 발생하는 문제

우리는 다양한 Point 중에서 어떤 것이 바닥인지, 물체 A인지,
물체 B인지 구분하지 못하기 때문에 전체 Point를 대상으로
PCA를 수행하면 물체에 해당하는 Point들까지 계산에 포함된다.

따라서 실제 바닥과 다른 위치와 방향을 가지는 평면이
추정될 수 있다.

PCA를 통해 구한 최적의 평면은 반드시 주어진 Point들의
Centroid를 통과한다는 것을 생각하자!

우리가 원하는건 다음과 같다
전체 Point Cloud
        ↓
Segmentation
        ↓
    ┌───┴───┐
    ↓       ↓
 바닥 점군   물체 점군
    ↓       ↓
   PCA     개별 물체 분석
    ↓
 바닥 평면 추정

따라서 RANSAC을 이용하여 바닥에 해당하는 Point들을
먼저 구분하고, 해당 Point들을 이용하여 PCA를 수행한다.
~~~

<br/>

  - RANSAC을 이용한 Plane Segmentation
~~~text
// RANSAC을 이용한 평면 추정 과정

[1. 전체 Point Cloud에서 무작위로 3개의 Point 선택]
3D 공간에서 일직선 위에 존재하지 않는 3개의 Point를
알고 있으면 하나의 평면을 결정할 수 있다.

A = (0,   0,   0)
B = (100, 0,   0)
C = (0,   100, 0)

단위 = mm
        ↓
[2. 선택한 3개의 Point를 이용하여 평면 추정]
두 개의 벡터 생성

AB = B - A = (100, 0, 0)
AC = C - A = (0, 100, 0)

외적을 이용하여 법선 벡터 계산

N = AB × AC = (0, 0, 10000)
정규화
N = (0, 0, 1)

평면의 방정식
N · (P - A) = 0
(0, 0, 1) · (X, Y, Z) = 0

Z = 0
        ↓
[3. 전체 Point와 추정한 평면 사이의 거리 계산]
평면의 방정식
ax + by + cz + d = 0

특정 Point
P = (x₀, y₀, z₀)

점과 평면 사이의 거리
            |ax₀ + by₀ + cz₀ + d|
Distance = ────────────────────────
               √(a² + b² + c²)

현재 추정한 평면은 Z = 0 이므로
a = 0
b = 0
c = 1
d = 0

Distance = |z₀|
        ↓
[4. Inlier와 Outlier 구분]
Distance Threshold = 2mm

Point     X      Y      Z      Distance    Result
----------------------------------------------------
A         0      0      0        0mm       Inlier
B       100      0      0        0mm       Inlier
C         0    100      0        0mm       Inlier
D       100    100      0        0mm       Inlier
E        50     50      1        1mm       Inlier
F        50      0     50       50mm       Outlier
G        75     75     50       50mm       Outlier

Inlier  = 5개
Outlier = 2개
        ↓
[5. 현재 추정한 평면과 Inlier 정보 저장]

Plane Model = Z = 0
Inlier Indices = [A, B, C, D, E]
Inlier Count = 5
        ↓
[6. 무작위로 다른 3개의 Point를 선택하여 반복]
매번 다른 3개의 Point를 선택하여 평면을 추정하고
전체 Point와의 거리를 계산한다.

예시

Iteration    Sample Points    Inlier Count
-------------------------------------------
    1          A, B, F             3
    2          A, B, C             5
    3          A, C, G             3
   ...            ...             ...

현재까지 가장 많은 Inlier를 확보한 평면 정보를 유지한다.
        ↓
[7. 최적의 평면 후보 선택]
반복 종료 조건을 만족하면 가장 많은 Inlier를 확보한
평면 후보를 선택한다.

최종 선택된 평면 후보
Z = 0
Inlier  = [A, B, C, D, E]
Outlier = [F, G]

RANSAC 종료
~~~

<br/>

  - RANSAC과 PCA를 함께 사용하는 이유
    - RANSAC을 통해 선택된 평면 후보는 무작위로 선택된 3개의 Point를 이용하여 계산된 평면이다.
    - 실제 측정 데이터에는 오차가 존재하기 때문에 어떤 3개의 Point를 선택했느냐에 따라 평면의 위치와 방향이 달라질 수 있다.
    - 따라서 RANSAC을 통해 확보한 전체 Inlier를 대상으로 PCA를 수행하여 평면을 다시 추정할 수 있다.
~~~text
// RANSAC을 통해 확보한 Inlier
Point     X      Y      Z
----------------------------
A         0      0      0
B       100      0      0
C         0    100      0
D       100    100      0
E        50     50      1

RANSAC에서 최초 평면을 생성할 때 사용한 Point
A, B, C
        ↓
추정된 평면
Z = 0

그런데 D, E 또한 바닥에 해당하는 Point이다.

따라서 A, B, C만 사용하는 것보다
A, B, C, D, E 전체를 이용하여 평면을 다시 추정하는 것이
이 점들의 분포를 더 잘 반영할 수 있다.

///////////////////////////////////////////
// PCA를 이용한 Plane Refinement (평면 정밀화)

Inlier 확보
A, B, C, D, E
        ↓
[1. Centroid 계산]

X_mean = (0 + 100 + 0 + 100 + 50) / 5 = 50
Y_mean = (0 + 0 + 100 + 100 + 50) / 5 = 50
Z_mean = (0 + 0 + 0 + 0 + 1) / 5 = 0.2
Centroid = (50, 50, 0.2)
        ↓
[2. Centering]
각 Point에서 Centroid를 뺀다.

Point     X      Y      Z
----------------------------
A       -50    -50    -0.2
B        50    -50    -0.2
C       -50     50    -0.2
D        50     50    -0.2
E         0      0     0.8
        ↓
[3. Covariance Matrix 계산]
             ┌                  ┐
             │ 2000    0     0  │
Covariance = │    0 2000     0  │
             │    0    0  0.16  │
             └                  ┘
        ↓
[4. Eigenvalue & Eigenvector 계산]
Eigenvalue       Eigenvector
--------------------------------
2000             (1, 0, 0)
2000             (0, 1, 0)
0.16             (0, 0, 1)
        ↓
[5. 최소 고유값에 해당하는 고유벡터 선택]
Normal Vector = (0, 0, 1)
        ↓
[6. 최종 평면 결정]
N · (P - Centroid) = 0
(0, 0, 1) · (X-50, Y-50, Z-0.2) = 0

Z - 0.2 = 0
Z = 0.2

////////////////////////////////////////////

RANSAC을 통해 추정한 초기 평면
Z = 0

RANSAC + PCA를 통해 다시 추정한 평면
Z = 0.2

전체 Inlier의 분포를 반영하여 평면의 위치와 방향을
다시 계산할 수 있다.
        ↓
[7. Inlier와 Outlier 재분류]
최종적으로 추정된 평면을 기준으로
전체 Point Cloud와의 거리를 다시 계산한다.

Distance Threshold를 적용하여
최종 Inlier와 Outlier를 결정한다.
~~~

<br/>

  - RANSAC + PCA 전체 과정 정리

~~~text
전체 Point Cloud
        ↓
┌────────────────────────────────────────┐
│ RANSAC                                 │
│                                        │
│ 무작위로 3개의 Point 선택               │
│        ↓                               │
│ 외적을 이용한 평면 추정                 │
│        ↓                               │
│ 전체 Point와 평면 사이의 거리 계산      │
│        ↓                               │
│ Inlier / Outlier 구분                  │
│        ↓                               │
│ 가장 많은 Inlier를 가지는 모델 저장     │
│        ↓                               │
│ 위 과정 반복                           │
└────────────────────────────────────────┘
        ↓
최적의 평면 후보 및 Inlier 확보
        ↓
┌────────────────────────────────────────┐
│ PCA (Plane Refinement)                 │
│                                        │
│ 전체 Inlier를 이용한 Centroid 계산      │
│        ↓                               │
│ Centering                              │
│        ↓                               │
│ Covariance Matrix 계산                 │
│        ↓                               │
│ Eigenvalue & Eigenvector 계산          │
│        ↓                               │
│ 최소 고유값에 해당하는 고유벡터 선택    │
│        ↓                               │
│ 최종 평면 추정                         │
└────────────────────────────────────────┘
        ↓
최종 평면을 기준으로 Inlier / Outlier 재분류
        ↓
평면의 위치와 방향을 확인하여 작업대 여부 판단
        ↓
    ┌───┴────┐
    ↓        ↓
 Inlier   Outlier
    ↓        ↓
 작업대    나머지 점군
    ↓        ↓
 분리     Clustering
             ↓
        개별 물체 분리
~~~

<br/>

  - RANSAC 사용 시 주의사항
    - Distance Threshold가 너무 크면 물체의 일부가 작업대에 포함될 수 있다.
    - Distance Threshold가 너무 작으면 실제 작업대에 해당하는 Point가 제외될 수 있다.
    - 가장 많은 Inlier를 가지는 평면이 반드시 작업대라는 보장은 없다.
    - 작업대의 예상 위치 및 법선 방향 등을 함께 고려해야 한다.
    - 기본적인 평면 RANSAC은 각 Point의 Normal Vector를 미리 계산하지 않아도 수행할 수 있다.

<br>

  - Clustering(군집화)
    - 데이터 간의 거리, 유사성 등의 기준에 따라 여러 개의 그룹으로 분리하는 과정
    - RANSAC을 통해 작업대를 제거한 후 남아 있는 Point들을 개별 물체로 분리하기 위해 사용
    - 대표적인 Clustering 방법
      - Euclidean Cluster Extraction
      - K-Means Clustering
      - DBSCAN
      - Region Growing
~~~text
// 여기서는 Euclidean Cluster Extraction(유클리드 거리 기반 군집 추출) 을 설명한다
- Point 사이의 유클리드 거리를 기준으로 서로 연결되어 있는 Point들을 하나의 Cluster로 구성하는 방법
- KD-Tree, Radius Search, BFS를 활용한다.
- 사전에 물체의 개수를 알고 있을 필요가 없다.

1. 핵심 아이디어

동일한 물체를 구성하는 Point들은 서로 가까이 연결되어 있고,
서로 다른 물체를 구성하는 Point들은 상대적으로 멀리
떨어져 있지 않을까?


       ● ● ● ●                 ● ● ● ●
       ● ● ● ●                 ● ● ● ●
       ● ● ● ●                 ● ● ● ●

         물체 A                   물체 B


특정 Point를 기준으로 일정 반경 내부에 존재하는
모든 Point를 탐색한다.

탐색된 Point들을 동일한 Cluster에 추가하고,
새롭게 발견된 Point들을 기준으로 다시 주변 Point를 탐색한다.

더 이상 새롭게 발견되는 Point가 존재하지 않을 때까지
이 과정을 반복한다

   P₁          P₂          P₃
     ●───────────●───────────●
          4mm         4mm

     ←──────── 8mm ────────→


Cluster Tolerance = 5mm

Distance(P₁, P₂) = 4mm
Distance(P₂, P₃) = 4mm
Distance(P₁, P₃) = 8mm

P₁과 P₃는 직접 연결될 수 없지만
P₂를 통해 연결될 수 있으므로 동일한 Cluster에 포함된다.

이렇게 진행 되기 때문에
물체와 물체 사이의 거리가 너무 가까운 경우

Cluster Tolerance = 5mm
     물체 A                  물체 B

 ●────●────●    ●────●────●
   2mm  2mm  3mm  2mm  2mm

동일한 물체 내부의 Point 간 거리 = 2mm
서로 다른 물체 사이의 최소 거리  = 3mm

Cluster Tolerance가 5mm이므로
서로 다른 물체도 하나의 Cluster로 인식하게 된다.

또한 물체와 물체 사이에 원래 point가 없어야 하지만
노이즈 point가 있는 경우에도 연결 되기 때문에 문제가 된다
이런 경우에는 또 다른 방법으로 해결하게 된다

① Normal Vector (법선 벡터)
    ↑ ↑ ↑ ↑ ↑
    ● ● ● ● ●
            ● → 
            ● →
            ● →

주변 Point들의 법선 벡터 방향을 비교하여
표면의 방향이 급격하게 달라지는 부분을 찾아 분리한다.

② Curvature (곡률)
물체 표면의 휘어진 정도를 분석하여
모서리 및 경계 영역을 검출한다.

③ Region Growing
특정 Point에서 시작하여 주변 Point들의
Normal Vector, Curvature 등의 조건을 비교하고
유사한 표면을 가지는 Point들을 하나의 영역으로 확장한다.

④ RGB Color
물체의 색상이 서로 다른 경우 색상 정보를 활용하여
물체를 분리할 수 있다.

⑤ CAD Model Matching
사전에 알고 있는 물체의 3D 모델과
실제 Point Cloud를 비교하여 개별 물체를 찾는다.

⑥ Deep Learning 기반 Instance Segmentation
RGB 이미지 또는 Point Cloud를 이용하여
개별 물체에 해당하는 영역을 추정한다.

////////////////////////////////////
////////////////////////////////////

// KD-Tree의 역할
전체 Point Cloud
        ↓
KD-Tree 생성 (최초 1회)
        ↓
각 Point를 기준으로 Radius Search 반복 수행

Radius Search를 수행할 때마다 Root Node부터 탐색한다.
이때 Backtracking과 Pruning을 활용하여
탐색 반경 내부에 Point가 존재할 가능성이 없는 영역을 제외한다.

따라서 전체 Point와 직접 거리를 계산하는 연산을 줄일 수 있다.

KD-Tree는 주변 Point를 효율적으로 탐색하기 위한 자료구조이고,
Clustering은 탐색한 Point들을 이용하여 그룹을 구성하는 과정이다.
~~~

###### [Point Cloud Segmentation](#point-cloud-segmentation)
###### [Point Cloud Processing](#point-cloud-processing)

<br/>
<br/>

# Point Cloud Registration
  - Point Cloud Registration(점군 정합)이란 서로 다른 위치와 방향에서 획득하거나 서로 다른 좌표계로 표현된 Point Cloud를 동일한 좌표계에 정렬하는 과정
  - 두 Point Cloud의 공통된 형상이 최대한 일치하도록 변환 관계를 추정한다.
  - 일반적인 강체 정합에서는 물체의 크기와 형상을 유지하면서 회전과 이동을 수행한다.
    - Rotation Matrix (R) : 회전 행렬
    - Translation Vector (t) : 이동 벡터
  - 활용 분야
    - 여러 시점에서 촬영한 Point Cloud를 결합하여 3D 모델 생성
    - CAD 모델과 실제 측정 데이터 비교
    - 물체의 위치 및 방향 추정 (6D Pose Estimation)
    - 산업용 3D 부품 검사
    - 로봇 비전
    - SLAM

<br/>

  - Point Cloud Registration이 필요한 이유
~~~text
앞서 Point Cloud Processing을 통해 다음과 같은 과정을 수행하였다.

3D Camera를 이용한 데이터 획득
        ↓
Point Cloud 생성
        ↓
Point Cloud Filtering
        ↓
Neighbor Search & Normal Estimation
        ↓
RANSAC을 이용한 작업대 검출 및 제거
        ↓
Clustering을 이용한 개별 물체 분리
        ↓
각각의 물체에 대한 Point Cloud 확보


이제 우리는 작업대 위에 존재하는 개별 물체의 Point Cloud를
확보할 수 있게 되었다.

그런데 다음과 같은 의문이 발생한다.

- 이 물체는 우리가 알고 있는 어떤 부품인가?
- 이 부품은 현재 어디에 위치하고 있는가?
- 이 부품은 얼마나 회전되어 있는가?
- 로봇은 이 부품의 어느 부분을 잡아야 하는가?

이러한 문제를 해결하는 데 활용되는 기술 중 하나가
Point Cloud Registration이다.
~~~

<br/>

  - CAD 모델과 실제 측정 데이터의 정합
~~~text
자동차 부품을 생산하는 공장의 검사 시스템을 개발한다고 가정하자.

공장에서는 생산하는 부품의 CAD 모델을 가지고 있을 것이고,
CAD 모델의 표면에서 점들을 추출하여 Point Cloud를 생성할 수 있다.

또한 실제 생산된 부품을 3D Camera로 촬영하여
Point Cloud를 생성할 수 있다.


[설계 데이터]                     [실제 측정 데이터]

   CAD Model                        실제 부품
       ↓                               ↓
 Surface Sampling                   3D Camera
       ↓                               ↓
   Point Cloud                     Point Cloud


두 데이터는 동일한 형상의 부품을 나타내지만,
서로 다른 좌표계에서 표현되기 때문에 위치와 방향이 다를 수 있다.


[CAD Model Point Cloud]       [Camera Point Cloud]

●                                   ●
●                                   ●
●                                   ●
●                                   ●
● ● ● ● ● ●                         ●
                              ● ● ● ●


이때 CAD 모델의 Point Cloud를 회전 및 이동시켜
실제 측정한 Point Cloud와 일치시키고 싶다.


CAD Model Point Cloud
        ↓
Rotation (회전)
        ↓
Translation (이동)
        ↓
Camera Point Cloud와 정렬


얼마나 회전시키고 얼마나 이동시켜야 하는지를
찾아내는 것이 강체 점군 정합의 핵심이다.
~~~

<br/>

  - Source Point Cloud & Target Point Cloud
    - Source Point Cloud
      - 변환을 적용할 대상 Point Cloud
      - 회전 및 이동을 수행하는 Point Cloud
    - Target Point Cloud
      - 정렬의 기준이 되는 Point Cloud
      - Source Point Cloud가 일치해야 하는 대상
    - 어떤 방향으로 좌표 변환을 수행할 것인가에 따라 Source와 Target을 결정한다.

~~~text
Source Point Cloud = CAD 모델에서 추출한 Point Cloud

Target Point Cloud = 3D Camera로 측정한 부품의 Point Cloud


        Source Point Cloud
                ↓
       Rotation Matrix (R)
                ↓
      Translation Vector (t)
                ↓
       Target 좌표계로 변환
~~~

<br/>

  - Point Cloud Registration 예시
~~~text
이해를 돕기 위해 3개의 Point로 구성된 물체를 가정하고,
각각의 대응점을 이미 알고 있다고 가정한다.

단위 = mm


[Source Point Cloud]         [Target Point Cloud]

Point    X    Y    Z         Point    X     Y     Z
---------------------        ------------------------
  A      0    0    0           A'    100    50   500
  B     40    0    0           B'    100    90   500
  C      0   20    0           C'     80    50   500


      Source                         Target

    C                                    B'
    │                                    │
    │                                    │
    A────────────B                       │
                                  C'─────A'


어떻게 하면 Source Point Cloud를
Target Point Cloud와 일치시킬 수 있을까?


////////////////////////////////////////////////
// [1. Rotation - 회전]

Z축을 기준으로 +90° 회전한다.

(X, Y, Z) → (-Y, X, Z)


[회전 전]

A = ( 0,  0, 0)
B = (40,  0, 0)
C = ( 0, 20, 0)

        ↓ Rotation

[회전 후]

A = (  0,  0, 0)
B = (  0, 40, 0)
C = (-20,  0, 0)


[회전 전]                     [회전 후]

    C                              B
    │                              │
    │          +90°                │
    A────────B   →                 │
                            C──────A


이제 Target Point Cloud와 방향은 동일해졌지만
여전히 위치가 다르다.


////////////////////////////////////////////////
// [2. Translation - 이동]

회전된 모든 Point에 동일한 이동 벡터를 더한다.

Translation Vector

t = (100, 50, 500)


A = (0, 0, 0) + (100, 50, 500)
  = (100, 50, 500)

B = (0, 40, 0) + (100, 50, 500)
  = (100, 90, 500)

C = (-20, 0, 0) + (100, 50, 500)
  = (80, 50, 500)


////////////////////////////////////////////////
// [3. Registration 결과 확인]

       변환된 Source               Target

Point    X     Y     Z         X     Y     Z
-----------------------------------------------
  A     100    50   500       100    50   500
  B     100    90   500       100    90   500
  C      80    50   500        80    50   500


두 Point Cloud가 완전히 일치하게 되었다.
~~~

<br/>

  - Point Cloud Registration의 수학적 표현
~~~text
P_target = R × P_source + t


P_source : 변환 전 Source Point 좌표
P_target : 대응하는 Target Point 좌표
R        : 3×3 Rotation Matrix
t        : 3×1 Translation Vector


앞선 예제에서 사용한 회전 행렬과 이동 벡터

    ┌           ┐
    │ 0  -1   0 │
R = │ 1   0   0 │
    │ 0   0   1 │
    └           ┘

    ┌     ┐
    │ 100 │
t = │  50 │
    │ 500 │
    └     ┘


앞서 Camera Calibration에서 공부했던
외부 파라미터를 이용한 좌표 변환과 동일한 형태이다.


[Camera Calibration]

P_camera = R × P_world + t

월드 좌표계 → 카메라 좌표계


[Point Cloud Registration]

P_target = R × P_source + t

Source 좌표계 → Target 좌표계


두 경우 모두 하나의 3D 좌표계에서
다른 3D 좌표계로 좌표를 변환하는 과정이다.
~~~

<br/>

  - 실제 Point Cloud Registration에서 해결해야 하는 문제
~~~text
앞선 예제에서는 다음과 같은 정보를 미리 알고 있었다.

① 어떤 Point끼리 대응하는지 알고 있다.

A ↔ A'
B ↔ B'
C ↔ C'


② 얼마나 회전해야 하는지 알고 있다.

Rotation = Z축 기준 +90°


③ 얼마나 이동해야 하는지 알고 있다.

Translation = (100, 50, 500)


////////////////////////////////////////////////

그런데 실제 3D Camera를 이용하여
Point Cloud를 획득하면 어떨까?


Source Point Cloud          Target Point Cloud

P₁                          Q₁
P₂                          Q₂
P₃                          Q₃
P₄                          Q₄
...                         ...
P₁₀₀₀₀                      Q₇₅₀₀


- 두 Point Cloud의 Point 개수가 다를 수 있다.
- 어떤 Point끼리 대응하는지 모른다.
- 얼마나 회전되어 있는지 모른다.
- 얼마나 이동되어 있는지 모른다.
- 카메라에서 보이지 않는 부분이 존재한다.
- 측정 오차 및 노이즈가 존재한다.


따라서 실제 Point Cloud Registration에서는

Source Point Cloud와 Target Point Cloud의
공통된 영역이 최대한 일치하도록
Rotation Matrix(R)와 Translation Vector(t)를
추정해야 한다.
~~~

<br/>

  - Point Cloud Registration의 핵심 문제
~~~text
Point Cloud Registration
│
├── Rigid Transformation
│   └── 어떤 점끼리 대응하는지 알고 있을 때
│       R과 t를 어떻게 구할 것인가?
│
├── ICP (Iterative Closest Point)
│   └── 어떤 점끼리 대응하는지 모를 때
│       대응점을 찾고 R과 t를 어떻게 반복적으로 추정할 것인가?
│
└── Registration Evaluation
    └── 구한 R과 t가 정말 올바른지
        어떻게 평가할 것인가?
~~~

<br/>

  - Point Cloud Registration 전체 과정
~~~text
                         Point Cloud Registration
                                점군 정합

               Source Point Cloud      Target Point Cloud
                 (CAD 모델)               (측정 데이터)
                        │                       │
                        └────────────┬──────────┘
                                     ↓
            ┌──────────────── Initial Alignment ────────────────┐
            |                초기 위치 및 방향 설정               |
            │                                                   │
            │         Centroid       PCA       Feature-Based    │
            │             │           │              │          │
            │          중심점       중심점           FPFH        │
            │             │          주축             ↓         │
            │             │           │       Feature Matching  │
            │             │           │              ↓          │
            │             │           │       ┌── RANSAC ──┐    │
            │             │           │       │ 무작위 선택 │    │
            │             │           │       │      ↓     │    │
            │             │           │       │Point-to-   │    │
            │             │           │       │Point       │    │
            │             │           │       │      ↓     │    │
            │             │           │       │     SVD    │    │
            │             │           │       │      ↓     │    │
            │             │           │       │ Inlier 검증│    │
            │             │           │       └──────┬─────┘    │
            │             └───────────┼──────────────┘          │
            │                         ↓                         │
            │                  초기 R₀, t₀ 확보                  │
            └────────────────────────┬──────────────────────────┘
                                     ↓
                               ICP 방식 선택
                 ┌───────────────────┴──────────────────┐
                 ↓                                      ↓
         Point-to-Point ICP                     Point-to-Plane ICP
┌──────────────────────────────────┐   ┌──────────────────────────────────┐
│                                  │   │                                  │
│    ① Correspondence Estimation   │   │    ① Correspondence Estimation   │
│           대응점 추정             │   │           대응점 추정             │
│                ↓                 │   │                ↓                 │
│             KD-Tree              │   │             KD-Tree              │
│     Nearest Neighbor Search      │   │     Nearest Neighbor Search      │
│           최근접점 탐색           │   │           최근접점 탐색           │
│                ↓                 │   │                ↓                 │
│    ② Correspondence Rejection    │   │    ② Correspondence Rejection    │
│         잘못된 대응점 제거         │   │         잘못된 대응점 제거        │
│                ↓                 │   │                ↓                 │
│ ┌──────────────────────────────┐ │   │ ┌──────────────────────────────┐ │
│ │    ③ Rigid Transformation    │ │   │ │    ③ Rigid Transformation    │ │
│ │        강체 변환 추정         │ │   │ │        강체 변환 추정         │ │
│ │                              │ │   │ │                              │ │
│ │       Least Squares          │ │   │ │       Least Squares          │ │
│ │        최소제곱 문제          │ │   │ │        최소제곱 문제          │ │
│ │              ↓               │ │   │ │              ↓               │ │
│ │           점 ↔ 점            │ │   │ │         점 ↔ 접평면           │ │
│ │                              │ │   │ │                              │ │
│ │          ● P                 │ │   │ │          ● P                 │ │
│ │           ＼                 │ │   │ │          │                   │ │
│ │             ＼               │ │   │ │          │                   │ │
│ │               ＼             │ │   │ │          ↓                   │ │
│ │  ───────────────○ Q──────    │ │   │ │  ────────┴──────○ Q──────    │ │
│ │                              │ │   │ │                 ↑            │ │
│ │                              │ │   │ │                 n            │ │
│ │                              │ │   │ │                              │ │
│ │  점 사이 거리 제곱합 최소화    │ │   │ │   수직 거리 제곱합 최소화      │ │
│ │              ↓               │ │   │ │              ↓               │ │
│ │       Kabsch Algorithm       │ │   │ │        Normal Vector         │ │
│ │              ↓               │ │   │ │     Target 법선 벡터 사용     │ │
│ │        Centroid 계산         │ │   │ │              ↓               │ │
│ │              ↓               │ │   │ │     Point-to-Plane Error     │ │
│ │          Centering           │ │   │ │    점과 접평면의 오차 계산     │ │
│ │           중심화              │ │   │ │              ↓               │ │
│ │              ↓               │ │   │ │        Linearization         │ │
│ │   Cross-Covariance Matrix    │ │   │ │    작은 회전을 가정해 선형화   │ │
│ │     교차 공분산 행렬 계산      │ │   │ │              ↓               │ │
│ │              ↓               │ │   │ │     Linear Least Squares     │ │
│ │             SVD              │ │   │ │      선형 최소제곱 문제        │ │
│ │         특이값 분해           │ │   │ │              ↓               │ │
│ │              ↓               │ │   │ │         QR, SVD 등           │ │
│ │    Reflection Correction     │ │   │ │       연립방정식 풀이         │ │
│ │          반사 보정            │ │   │ │              ↓               │ │
│ │              ↓               │ │   │ │              ↓               │ │
│ │     Rotation Matrix (ΔR)     │ │   │ │     Rotation Matrix (ΔR)     │ │
│ │   Translation Vector (Δt)    │ │   │ │   Translation Vector (Δt)    │ │
│ │              ↓               │ │   │ │              ↓               │ │
│ │        강체 변환 확보         │ │   │ │        강체 변환 확보          │ │
│ └──────────────────────────────┘ │   │ └──────────────────────────────┘ │
│                ↓                 │   │                ↓                 │
│     ④ Transformation Update      │   │     ④ Transformation Update      │
│          강체 변환 적용           │   │          강체 변환 적용           │
│                ↓                 │   │                ↓                 │
│      Source Point Cloud 변환     │   │      Source Point Cloud 변환     │
│                ↓                 │   │                ↓                 │
│    P_new = ΔR × P_current + Δt   │   │    P_new = ΔR × P_current + Δt   │
│                ↓                 │   │                ↓                 │
│   Transformation Accumulation    │   │   Transformation Accumulation    │
│            변환 누적              │   │            변환 누적             │
│                ↓                 │   │                ↓                 │
│         Error Calculation        │   │         Error Calculation        │
│           정합 오차 계산          │   │           정합 오차 계산          │
│                ↓                 │   │                ↓                 │
│      ⑤ Convergence Criteria      │   │      ⑤ Convergence Criteria      │
│           종료 조건 확인          │   │           종료 조건 확인          │
│                ↓                 │   │                ↓                 │
│      No  → ①번으로 돌아가기       │   │      No  → ①번으로 돌아가기       │
│      Yes → 반복 종료              │   │      Yes → 반복 종료             │
│                                  │   │                                  │
└────────────────┬─────────────────┘   └────────────────┬─────────────────┘
                 ↓                                      ↓
          최종 누적 R, t 확보                    최종 누적 R, t 확보
                 │                                      │
                 └───────────────────┬──────────────────┘
                                     ↓
                          Registration Evaluation
                              정합 결과 평가
                                     │
                                     ├── Fitness
                                     │   점군의 겹침 정도
                                     │
                                     ├── RMSE
                                     │   정합 잔차의 크기
                                     │
                                     └── 정합 성공 여부 판단
~~~

<br/>

  - [Rigid Transformation](#rigid-transformation)
  - [Initial Alignment](#initial-alignment)
  - [ICP (Iterative Closest Point)](#icp-iterative-closest-point)
  - [Registration Evaluation](#registration-evaluation)

###### [Point Cloud Registration](#point-cloud-registration)
###### [Top](#top)

<br/>
<br/>

# Rigid Transformation
  - Rigid Transformation(강체 변환)이란 물체의 크기와 형상을 유지하면서 위치와 방향을 변경하는 변환
  - 물체를 구성하는 Point 사이의 거리가 변하지 않는다.
  - Rotation(회전)과 Translation(이동)으로 구성된다.
  - Point-to-Point Transformation과 Point-to-Plane Transformation은 서로 다른 방식으로 진행 된다

<br/>

~~~text
// Rigid Transformation

P_target = R × P_source + t

R : Rotation Matrix (회전 행렬)
t : Translation Vector (이동 벡터)
~~~

<br/>

  - Rigid Transformation을 구하는 기본 원리

~~~text
앞서 Point Cloud Registration에서 사용했던 예시를 이용한다.

단위 = mm

[Source]                     [Target]
A = ( 0,  0, 0)              A' = (100, 50, 500)
B = (40,  0, 0)              B' = (100, 90, 500)
C = ( 0, 20, 0)              C' = ( 80, 50, 500)


    C                              B'
    │                              │
    │                              │
    A────────────B                 │
                            C'─────A'

각 Point의 대응 관계를 알고 있다고 가정한다.

A ↔ A'
B ↔ B'
C ↔ C'

// [1. Translation 영향 제거]
A' = R × A + t
B' = R × B + t

두 식을 빼면

B' - A' = R × (B - A)
-> 이 말은 한마디로 특정 점을 원점으로 설정하고
-> 예를 들어 A를 원점으로 설정하고 모든 점을 A점으로 빼면
-> A는 (0,0,0) 이되고 나머지 점은 A에 대하여 비례적인 크기가 되기 때문에
-> Translation 영향이 없어진다

동일한 Translation Vector(t)가 제거되므로
Point 사이의 상대적인 방향을 이용하여
Rotation Matrix를 구할 수 있다.

[Source]                     [Target]

B - A = (40, 0, 0)           B' - A' = (  0, 40, 0)
C - A = (0, 20, 0)           C' - A' = (-20,  0, 0)

        ↓ 방향 벡터 정규화

X = (1, 0, 0)        →       X' = ( 0, 1, 0)
Y = (0, 1, 0)        →       Y' = (-1, 0, 0)

        ↓ 외적을 이용한 Z축 계산

Z' = X' × Y' = (0, 0, 1)


// [2. Rotation Matrix 계산]
이번 예제에서는 Source의 방향 벡터가
각각 X축, Y축과 정확하게 일치한다.

R × [X Y Z] = [X' Y' Z']
R × I = [X' Y' Z']
R = [X' Y' Z']

    ┌            ┐
    │ 0  -1   0  │
R = │ 1   0   0  │
    │ 0   0   1  │
    └            ┘

위에것의 계산
                       A   B   C           A'  B'  C'
┌             ┐   ┌              ┐   ┌              ┐
│ 0   -1    0 │   │    0  40   0 │   │    0   0 -20 │
│ 1    0    0 │ × │    0   0  20 │ = │    0  40   0 │
│ 0    0    1 │   │    0   0   0 │   │    0   0   0 │
└             ┘   └              ┘   └              ┘


// [3. Translation Vector 계산]
P_target = R × P_source + t

t = P_target - R × P_source

  = B' - R × B

  = (100, 90, 500) - (0, 40, 0)

  = (100, 50, 500)

최종 결과
Rotation    = Z축 기준 +90°
Translation = (100, 50, 500)
~~~

<br/>

  - 위 계산 방법의 한계

~~~text
앞의 예제는 Rigid Transformation의 원리를 이해하기 위해
다음과 같은 이상적인 조건을 가정하였다.

① Source와 Target의 대응 관계가 정확하다.
② 선택한 방향 벡터가 X축, Y축과 정확하게 일치한다.
③ 측정 오차가 존재하지 않는다.

그런데 실제 3D Camera로 획득한 Point Cloud에서는 어떨까?

[Source]                     [Target]

P₁ = (10, 20, 30)            Q₁ = (...)
P₂ = (45, 32, 18)            Q₂ = (...)
P₃ = (24, 53, 72)            Q₃ = (...)
...                          ...
P₁₀₀₀₀                       Q₁₀₀₀₀

- 임의로 선택한 두 방향 벡터가 서로 직각이라는 보장이 없다.
- 방향 벡터가 좌표축과 일치하지 않을 수 있다.
- 수천 개 이상의 대응점이 존재할 수 있다.
- 각각의 Point에 측정 오차 및 노이즈가 존재한다.

정확하게 대응하는 3개의 점이 일직선 위에 있지 않다면
이론적으로 강체 변환을 구할 수 있다.

하지만 실제 측정 데이터에서 특정 3개의 Point만 사용하면
선택한 Point의 측정 오차에 따라 결과가 달라질 수 있다.

따라서 신뢰할 수 있는 여러 대응점을 함께 이용하여
전체적인 정합 오차가 가장 작아지는 R과 t를 구하고 싶다.

이러한 문제를 해결하기 위해
SVD를 이용한 강체 변환 추정 방법을 사용할 수 있다.
~~~

<br/>

  - Point-to-Point 기반 강체 변환
    - SVD를 이용한 Rigid Transformation 추정
      - SVD(Singular Value Decomposition, 특이값 분해)를 이용하여 여러 대응점 사이의 강체 변환을 추정하는 방법
      - 대표적으로 Kabsch Algorithm이 있다.
      - Point-to-Point ICP에서 Rotation Matrix와 Translation Vector를 계산하는 데 사용할 수 있다.
~~~text
// SVD란?
- 특이값 분해
- 어떤 행렬이 주어졌을 때 그 행렬을 세 개의 행렬로 분해하는 방법

A = U × Σ × Vᵀ

                  하나의 행렬 A
                        ↓
방향 변환 행렬 × 크기 변환 행렬 × 방향 변환 행렬
       U               Σ               Vᵀ

으로쪼개는것
왜냐하면 하나의 행렬 안에 여러가지 정보가 다 들어있기 때문에
해당 정보를 쪼개야지 세부적으로 어떤 데이터가 어떻게 들어가 있는지 알 수 있음
///////////////////////////////////////////////

// 우리가 구하고자 하는 것

Source의 각 Point를 Pᵢ
Target의 각 대응 Point를 Qᵢ라고 한다.

측정 오차가 존재한다면 다음 관계가 성립한다.

Q₁ ≈ R × P₁ + t
Q₂ ≈ R × P₂ + t
Q₃ ≈ R × P₃ + t
...
Qₙ ≈ R × Pₙ + t

각 대응점 사이의 오차

eᵢ = Qᵢ - (R × Pᵢ + t)

전체 대응점 사이의 거리 제곱의 합

             N
Error =      Σ  || Qᵢ - (R × Pᵢ + t) ||²
            i=1

우리의 목표는 전체 대응점 사이의 거리 제곱의 합이
최소가 되는 R과 t를 구하는 것이다.

이를 최소제곱 문제(Least Squares Problem)라고 한다.

///////////////////////////////////////////////
// 전체 계산 과정

Source / Target 대응점 확보
        ↓
Centroid 계산
        ↓
Centering
        ↓
Cross-Covariance Matrix 계산
        ↓
SVD
        ↓
Rotation Matrix(R) 계산
        ↓
Translation Vector(t) 계산

///////////////////////////////////////////////

// Source / Target 대응점 확보
앞서 사용했던 예제에 D와 E Point를 추가한다.

D는 직사각형의 나머지 꼭짓점이며,
E는 직사각형의 중심에서 10mm 돌출된 Point이다.

실제 측정 데이터의 오차를 표현하기 위해
E'의 Z축에 1mm의 측정 오차가 발생했다고 가정한다.

단위 = mm

           Source                  Target

Point     X     Y     Z          X     Y     Z
------------------------------------------------
  A       0     0     0         100    50   500
  B      40     0     0         100    90   500
  C       0    20     0          80    50   500
  D      40    20     0          80    90   500
  E      20    10    10          90    70   511
                                             ↑
                                      실제값 510
                                      측정값 511

[XY 평면에서 바라본 모습]

Source                       Target

C────────────D               D'─────B'
│            │               │      │
│     E      │               │      │
│            │               │  E'  │
A────────────B               │      │
                             │      │
                             C'─────A'

각 Point의 대응 관계는 이미 알고 있다고 가정한다.

A ↔ A'
B ↔ B'
C ↔ C'
D ↔ D'
E ↔ E'

이 데이터를 이용하여 R과 t를 계산해보자

///////////////////////////////////////////////

// Centroid 계산
Centroid는 Point Cloud를 구성하는 모든 Point의 평균 위치이다.

앞서 특정 Point를 기준으로 Translation의 영향을 제거하였다면
이번에는 전체 Point의 평균 위치를 기준으로 사용한다.

[Source Centroid]

X_mean = (0 + 40 + 0 + 40 + 20) / 5 = 20
Y_mean = (0 + 0 + 20 + 20 + 10) / 5 = 10
Z_mean = (0 + 0 + 0 + 0 + 10) / 5 = 2


P_mean = (20, 10, 2)

[Target Centroid]

X_mean = (100 + 100 + 80 + 80 + 90) / 5 = 90
Y_mean = (50 + 90 + 50 + 90 + 70) / 5 = 70
Z_mean = (500 + 500 + 500 + 500 + 511) / 5 = 502.2

Q_mean = (90, 70, 502.2)

///////////////////////////////////////////////

// Centering
각 Point에서 해당 Point Cloud의 Centroid를 빼준다.

Pᵢ_centered = Pᵢ - P_mean
Qᵢ_centered = Qᵢ - Q_mean

[계산 예시]

A_centered = (0, 0, 0) - (20, 10, 2)
           = (-20, -10, -2)

A'_centered = (100, 50, 500) - (90, 70, 502.2)
            = (10, -20, -2.2)

[Centering 결과]

           Source                 Target

Point     X     Y     Z          X     Y     Z
------------------------------------------------
  A     -20   -10    -2         10   -20   -2.2
  B      20   -10    -2         10    20   -2.2
  C     -20    10    -2        -10   -20   -2.2
  D      20    10    -2        -10    20   -2.2
  E       0     0     8          0     0    8.8

Centering 이후 두 Point Cloud의 Centroid는
모두 (0, 0, 0)이 된다.

// Translation의 영향이 제거되는 원리
측정 오차가 없는 경우

Qᵢ = R × Pᵢ + t
Q_mean = R × P_mean + t

각 Point에서 Centroid를 빼면

Qᵢ - Q_mean
= (R × Pᵢ + t) - (R × P_mean + t)
= R × Pᵢ - R × P_mean
= R × (Pᵢ - P_mean)

따라서

Qᵢ_centered = R × Pᵢ_centered

Translation의 영향이 제거된다.

실제 측정 오차가 존재하는 경우에도 동일하게 Centering을
수행하여 Rotation Matrix를 추정할 수 있다.

///////////////////////////////////////////////

// Cross-Covariance Matrix 계산
앞서 Normal Estimation에서 PCA를 수행할 때
Covariance Matrix를 계산하였다.

[PCA의 Covariance Matrix]

Σ = (Pᵀ × P) / N

하나의 Point Cloud를 대상으로
각 좌표 성분이 어떻게 함께 변화하는지를 분석한다.

Source X와 Source X의 관계
Source X와 Source Y의 관계
Source X와 Source Z의 관계
...

[Rigid Transformation의 Cross-Covariance Matrix]

H = Pᵀ × Q

서로 대응하는 두 Point Cloud를 대상으로
각 좌표 성분이 어떻게 함께 변화하는지를 분석한다.

Source X와 Target X의 관계
Source X와 Target Y의 관계
Source X와 Target Z의 관계
...

P = Centering된 Source Point 행렬
Q = Centering된 Target Point 행렬

각 Point는 행(Row)으로 배치한다.

※ 여기서는 Rotation Matrix를 구하는 것이 목적이므로
   N으로 나누는 과정은 생략한다.
   일정한 양의 상수로 나누어도 최적의 회전은 동일하다.

[Source Matrix]

       X     Y     Z
    ┌                 ┐
    │ -20   -10   -2  │
    │  20   -10   -2  │
P = │ -20    10   -2  │
    │  20    10   -2  │
    │   0     0    8  │
    └                 ┘

[Target Matrix]

       X     Y      Z
    ┌                   ┐
    │  10   -20   -2.2  │
    │  10    20   -2.2  │
Q = │ -10   -20   -2.2  │
    │ -10    20   -2.2  │
    │   0     0    8.8  │
    └                   ┘

[행렬 곱셈]

H = Pᵀ × Q
     3×5   5×3
        ↓
       3×3

                 Target
                X     Y     Z
             ┌                 ┐
           X │ H11   H12   H13 │
Source     Y │ H21   H22   H23 │
           Z │ H31   H32   H33 │
             └                 ┘

[H11 계산 - Source X와 Target X의 관계]
H11 = (-20 × 10)
    + ( 20 × 10)
    + (-20 × -10)
    + ( 20 × -10)
    + (  0 × 0)
    = 0

[H12 계산 - Source X와 Target Y의 관계]
H12 = (-20 × -20)
    + ( 20 ×  20)
    + (-20 × -20)
    + ( 20 ×  20)
    + (  0 ×   0)
    = 1600

[H21 계산 - Source Y와 Target X의 관계]
H21 = (-10 ×  10)
    + (-10 ×  10)
    + ( 10 × -10)
    + ( 10 × -10)
    + (  0 ×   0)
    = -400

[H33 계산 - Source Z와 Target Z의 관계]
H33 = (-2 × -2.2)
    + (-2 × -2.2)
    + (-2 × -2.2)
    + (-2 × -2.2)
    + ( 8 ×  8.8)
    = 88

[최종 Cross-Covariance Matrix]

                  Target
                X     Y     Z
             ┌                  ┐
           X │    0   1600    0 │
Source     Y │ -400      0    0 │
           Z │    0      0   88 │
             └                  ┘

이번 예제에서는 다음과 같은 관계를 확인할 수 있다.

H12 = 1600
Source의 X 방향과 Target의 Y 방향이
양의 관계를 가진다.

H21 = -400
Source의 Y 방향과 Target의 X 방향이
음의 관계를 가진다.

H33 = 88
Source의 Z 방향과 Target의 Z 방향이
양의 관계를 가진다.

즉, 두 Point Cloud 사이의 회전 관계를 파악할 수 있는
정보가 Cross-Covariance Matrix에 포함되어 있다.

하지만 H에는 각 방향으로 Point들이 얼마나 퍼져 있는지에
대한 정보도 포함되어 있으므로 H 자체를 Rotation Matrix로
사용할 수는 없다.

///////////////////////////////////////////////

// SVD
Cross-Covariance Matrix를 SVD를 이용하여 분해한다.

H = U × Σ × Vᵀ

U  = Source 쪽의 직교 방향 벡터들로 구성된 행렬
Σ  = Singular Value(특이값)으로 구성된 대각행렬
V  = Target 쪽의 대응하는 직교 방향 벡터들로 구성된 행렬

[Cross-Covariance Matrix]
    ┌                  ┐
    │    0   1600    0 │
H = │ -400      0    0 │
    │    0      0   88 │
    └                  ┘

[SVD 수행 결과]
    ┌           ┐
    │ 1   0   0 │
U = │ 0   1   0 │
    │ 0   0   1 │
    └           ┘
    ┌                  ┐
    │ 1600     0     0 │
Σ = │    0   400     0 │
    │    0     0    88 │
    └                  ┘
    ┌             ┐
    │ 0   -1    0 │
V = │ 1    0    0 │
    │ 0    0    1 │
    └             ┘
     ┌             ┐
     │  0    1   0 │
Vᵀ = │ -1    0   0 │
     │  0    0   1 │
     └  
     
            U                        V
   (Source)                 (Target)
u₁ = (1, 0, 0)      →     v₁ = ( 0, 1, 0)
      X축                        +Y축

u₂ = (0, 1, 0)      →     v₂ = (-1, 0, 0)
      Y축                        -X축

u₃ = (0, 0, 1)      →     v₃ = ( 0, 0, 1)
      Z축                        +Z축┘

결국 SVD를 통해 우리가 확보한 것은 Source의 직교 기준 방향들과
그에 대응하는 Target의 직교 기준 방향들이다
크기 정보가 담긴 Σ를 제외하고, 이 방향들을 서로 일치시키는 회전 행렬을 구하려는것

앞서 직접 Rotation Matrix를 계산했던 예제와
동일한 방향 관계를 확인할 수 있다.

기존 X축 방향 → +Y축 방향
기존 Y축 방향 → -X축 방향
기존 Z축 방향 → +Z축 방향

이번 예제에서는 U가 단위행렬이지만
일반적인 Point Cloud에서는 U와 V 모두
임의의 직교 방향 벡터들로 구성될 수 있다.

///////////////////////////////////////////////

// Rotation Matrix(R) 계산
SVD를 통해 구한 Source 쪽의 직교 방향들을
Target 쪽의 대응하는 방향으로 정렬하고 싶다.

반사 보정이 필요하지 않은 경우

R × u₁ = v₁
R × u₂ = v₂
R × u₃ = v₃

열벡터를 이용하여 하나의 행렬로 표현하면

R × [u₁ u₂ u₃] = [v₁ v₂ v₃]
R × U = V

양변의 오른쪽에 U의 역행렬을 곱한다.

R × U × U⁻¹ = V × U⁻¹
R × I = V × U⁻¹
R = V × U⁻¹

U는 직교행렬(Orthogonal Matrix)이므로

U⁻¹ = Uᵀ
따라서
R = V × Uᵀ

하지만 여기서 반사 보정이 들어가야 한다
det(V × Uᵀ) = +1 → 회전
det(V × Uᵀ) = -1 → 반사 포함

특이값이 큰 순서로 정렬되어 있을 때
다음과 같은 보정 행렬 D를 사용한다.
    ┌                       ┐
    │ 1   0         0       │
D = │ 0   1         0       │
    │ 0   0    det(V × Uᵀ) │
    └                       ┘

최종 Rotation Matrix
R = V × D × Uᵀ

이번 예제 에서는, 
det(V × Uᵀ) = +1 이기때문에
D는 단위행렬이 된다

결과적으로, 
R = V × Uᵀ

    ┌             ┐   ┌           ┐
    │ 0   -1    0 │   │ 1   0   0 │
  = │ 1    0    0 │ × │ 0   1   0 │
    │ 0    0    1 │   │ 0   0   1 │
    └             ┘   └           ┘

    ┌             ┐
    │ 0   -1    0 │
  = │ 1    0    0 │
    │ 0    0    1 │
    └             ┘

Z축 기준 +90° 회전 행렬을 얻을 수 있다.

///////////////////////////////////////////////

// Translation Vector(t) 계산

전체 대응점의 거리 제곱의 합을 최소화하는
Translation Vector는 다음과 같다.

t = Q_mean - R × P_mean
-> 초기에 여기에서 바로 점을 구할수 없었던 이유는
-> R을 여기서는 찾을수 없기 때문이다

[알고 있는 정보]

P_mean = (20, 10, 2)

Q_mean = (90, 70, 502.2)

    ┌             ┐
    │ 0   -1    0 │
R = │ 1    0    0 │
    │ 0    0    1 │
    └             ┘

t = Q_mean - R × P_mean

  = (90, 70, 502.2) - (-10, 20, 2)

  = (100, 50, 500.2)


///////////////////////////////////////////////

// 최종 결과

    ┌             ┐
    │ 0   -1    0 │
R = │ 1    0    0 │
    │ 0    0    1 │
    └             ┘
    ┌       ┐
    │ 100   │
t = │  50   │
    │ 500.2 │
    └       ┘
Rotation    = Z축 기준 +90°
Translation = (100, 50, 500.2)


///////////////////////////////////////////////

// 오차계산
우리가 구한 부분중에 오차가 존재한다
하지만 이것은 우리가 실제 데이터를 임시로 가지고 있는 상태이기 때문에
오차를 확실하게, 오차라고 이야기할 수 있는것이지
그것이 아니면 불가능하다

앞서 E'의 Z축에 1mm의 측정 오차가 존재하였다.

실제값 = 510mm
측정값 = 511mm

[처음 데이터]
         Source (CAD)           Target (카메라 측정값)

Point     X     Y     Z          X     Y     Z
------------------------------------------------
  A       0     0     0         100    50   500
  B      40     0     0         100    90   500
  C       0    20     0          80    50   500
  D      40    20     0          80    90   500
  E      20    10    10          90    70   511

여기서 우리가 아까 얻은 R,T를 Source에 적용시켜서
Target에 맞는지 맞춰보자

    ┌             ┐
    │ 0   -1    0 │
R = │ 1    0    0 │
    │ 0    0    1 │
    └             ┘
    ┌       ┐
    │ 100   │
t = │  50   │
    │ 500.2 │
    └       ┘

P_transformed = R × P_source + t

[변환 결과]
Point    변환된 Z    측정된 Z    절대 오차
------------------------------------------
  A       500.2       500         0.2mm
  B       500.2       500         0.2mm
  C       500.2       500         0.2mm
  D       500.2       500         0.2mm
  E       510.2       511         0.8mm

여기서 생각해 볼 수 있는 의문

실제 Translation은 (100, 50, 500)인데
왜 (100, 50, 500.2)라는 결과가 나왔을까?

이번 예제에서는 Z축 방향의 측정 오차만 존재하므로
Z축 Translation을 변경하면서 비교한다.

① t_z = 500
Error = 0² + 0² + 0² + 0² + 1²
      = 1.0 mm²

② t_z = 501
Error = 1² + 1² + 1² + 1² + 0²
      = 4.0 mm²

③ t_z = 500.2
Error = 0.2² + 0.2² + 0.2² + 0.2² + 0.8²
      = 0.8 mm²

[비교 결과]

Translation Z       Error
----------------------------
500mm               1.0 mm²
501mm               4.0 mm²
500.2mm             0.8 mm²

실제 측정 데이터만 가지고는 어떤 Point에
측정 오차가 존재하는지 정확하게 알 수 없다.

따라서 주어진 모든 대응점을 동일한 가중치로 사용했을 때
전체 거리 제곱의 합이 가장 작아지는 결과를 구한다.

이번 예제에서는 500.2mm가 그 결과이다.

즉, 최소제곱법으로 구한 최적의 결과가
실제 물리적인 정답과 완전히 동일하다는 보장은 없다.

잘못된 대응점이나 큰 이상치가 존재하는 경우에는
정합 결과가 크게 달라질 수 있으므로
대응점 검증 및 이상치 제거 과정도 중요하다.

//////////////////////////////////////////

// SVD를 이용한 Rigid Transformation 계산 과정 정리

Source / Target 대응점 확보
        ↓
Centroid 계산
P_mean, Q_mean
        ↓
Centering
Pᵢ - P_mean
Qᵢ - Q_mean
        ↓
Translation 영향 제거
        ↓
Cross-Covariance Matrix 계산
H = Pᵀ × Q
        ↓
SVD
H = U × Σ × Vᵀ
        ↓
Reflection 확인 및 보정
D = diag(1, 1, det(V × Uᵀ))
        ↓
Rotation Matrix 계산
R = V × D × Uᵀ
        ↓
Translation Vector 계산
t = Q_mean - R × P_mean
        ↓
Rigid Transformation 확보
~~~

<br/>

 - Point-to-Plane 기반 강체 변환
    - Source의 Point와 Target의 대응 Point에서 정의한 접평면 사이의 수직 거리 제곱합을 최소화하는 강체 변환을 추정하는 방법
    - Target Point Cloud의 Normal Vector(법선 벡터)를 활용한다.

~~~text
////////////////////////////////////////////////
// Point-to-Plane의 개념

[Point-to-Point가 최소화하려는 거리]

           ● P (Source)
            ＼
              ＼
                ＼ Distance
                  ＼
                    ＼
──────────────────────○ Q (Target)
                      ↑
                 Target 표면

Source의 점 P와 Target의 점 Q 사이의 거리를 최소화한다.


[Point-to-Plane이 최소화하려는 거리]

           ● P (Source)
           │
           │ Distance
           │
           ↓
───────────●──────────○ Q (Target)─────────
           H          ↑
                      │
                      │ Normal Vector
                      n

Target의 점 Q를 지나고 법선 벡터가 n인 접평면과
Source의 점 P 사이의 수직 거리를 최소화한다.


P : Source Point
Q : Target의 대응 Point
H : P에서 접평면에 내린 수선의 발
n : Target Point의 단위 법선 벡터


[Point-to-Point Distance]

Distance = ||Q - P||


[Point-to-Plane Distance]

Distance = |n · (Q - P)|

         = |nx × (qx - px)
          + ny × (qy - py)
          + nz × (qz - pz)|


두 Point 사이의 벡터를 법선 벡터 방향으로 정사영하여
접평면까지의 수직 거리를 구한다.


////////////////////////////////////////////////
// Point-to-Plane을 사용하는 이유

동일한 물체의 표면을 서로 다른 위치에서 촬영했다고 가정한다.


[Source Point Cloud]

●       ●       ●       ●       ●


[Target Point Cloud]

    ○       ○       ○       ○       ○


[두 Point Cloud를 동일한 좌표계에 배치]

●   ○   ●   ○   ●   ○   ●   ○   ●   ○
────────────────────────────────────────
              실제 물체 표면


두 Point Cloud 모두 실제 물체의 동일한 표면에
위치하고 있지만 카메라의 위치, 해상도, 샘플링 위치 등의
차이로 인해 측정된 Point의 위치가 서로 다를 수 있다.


[Point-to-Point]

●───────○
    ↑
  Distance

두 Point 사이에 거리가 존재하므로 오차가 발생한다.


[Point-to-Plane]

●───────○────────────────────
       Target 접평면

Source Point가 Target의 접평면 위에 위치하므로
해당 Point-to-Plane Distance는 0이 된다.


Point-to-Plane은 개별 Point의 위치가 정확하게
일치하지 않더라도 물체 표면의 방향 정보를 활용하여
두 Point Cloud를 정합할 수 있다.

단, Point-to-Plane Distance가 0이라는 사실만으로
물체의 전체 위치와 방향이 정확하다고 판단할 수는 없다.


////////////////////////////////////////////////
// Point-to-Plane 기반 강체 변환의 전체 과정

          Source Point Cloud
          Target Point Cloud
                   │
                   ↓
        Target Normal Vector 확보
                   │
                   ↓
          현재 R, t를 Source에 적용
                   │
                   ↓
           Source / Target 대응점 확보
                   │
                   ↓
          Point-to-Plane Error 구성
                   │
                   ↓
          Linearization (선형화)
                   │
                   ↓
          Least Squares (최소제곱법)
                   │
                   ↓
          Rotation과 Translation
              보정량 계산
                   │
                   ↓
               ΔR, Δt 확보


R  : 현재 Rotation Matrix
t  : 현재 Translation Vector

ΔR : 추가적으로 적용해야 하는 Rotation Matrix
Δt : 추가적으로 적용해야 하는 Translation Vector


ICP에서는 이렇게 구한 ΔR과 Δt를 Source에 적용하고
대응점을 다시 찾는 과정을 반복한다.


////////////////////////////////////////////////
// Source / Target Point Cloud

앞서 Point-to-Point에서 사용했던 데이터를 이용한다.

단위 = mm


           Source                  Target

Point     X     Y     Z          X     Y     Z
------------------------------------------------
  A       0     0     0         100    50   500
  B      40     0     0         100    90   500
  C       0    20     0          80    50   500
  D      40    20     0          80    90   500
  E      20    10    10          90    70   511
                                             ↑
                                      실제값 510
                                      측정값 511


[XY 평면에서 바라본 모습]

Source                       Target

C────────────D               D'─────B'
│            │               │      │
│     E      │               │      │
│            │               │  E'  │
A────────────B               │      │
                             │      │
                             C'─────A'


이번 예제에서는 강체 변환의 오차 계산 방법을
이해하기 위해 다음 대응 관계를 사용한다.

A ↔ A'
B ↔ B'
C ↔ C'
D ↔ D'
E ↔ E'


실제 대응점을 찾는 과정은 ICP에서 설명한다.


////////////////////////////////////////////////
// Target Point Cloud의 Normal Vector 확보

Point-to-Plane에서는 Target Point Cloud의
Normal Vector가 추가로 필요하다.

앞서 공부한 Normal Estimation을 활용할 수 있다.


Target Point Cloud
        ↓
KD-Tree 생성
        ↓
KNN 또는 Radius Search
        ↓
주변 Point 확보
        ↓
Centroid 계산
        ↓
Centering
        ↓
Covariance Matrix 계산
        ↓
Eigenvalue & Eigenvector 계산
        ↓
최소 고유값에 해당하는 Eigenvector 선택
        ↓
Normal Vector 확보


이번 예제에서는 주변에 충분한 측정 Point가 존재하고
Normal Estimation을 통해 법선 벡터를 확보하였다.


[부품의 단면]

Z
↑
│
│                 ↑ Normal
│                 │
│             ┌───●───┐
│             │   E'  │
│    ↑        │       │        ↑
│    │        │       │        │
│ ───●────────┘       └────────●───
│    A'                        B'
│
└───────────────────────────────────→ X


A', B', C', D'는 평평한 기준면 위에 위치하고
E'는 돌출부의 평평한 윗면에 위치한다.

모든 표면이 위쪽을 향하고 있으므로
이번 예제에서는 다음과 같은 법선 벡터를 사용한다.


[Target Point Cloud + Normal Vector]

Point      X      Y      Z       Nx    Ny    Nz
-------------------------------------------------
  A'     100     50     500       0     0     1
  B'     100     90     500       0     0     1
  C'      80     50     500       0     0     1
  D'      80     90     500       0     0     1
  E'      90     70     511       0     0     1


////////////////////////////////////////////////
// 초기 변환 적용

다음과 같은 초기 R과 t를 사용한다.

초기 R과 t를 구하는 과정은 Initial Alignment에서
설명한다.


Rotation    = Z축 기준 +90°
Translation = (92, 40, 495)


    ┌            ┐       ┌     ┐
    │ 0  -1   0  │       │  92 │
R = │ 1   0   0  │   t = │  40 │
    │ 0   0   1  │       │ 495 │
    └            ┘       └     ┘


P_current = R × P_source + t


[초기 변환 적용 결과]

          Source                  Target

Point    X    Y    Z           X    Y    Z
--------------------------------------------
  A     92   40   495         100   50   500
  B     92   80   495         100   90   500
  C     72   40   495          80   50   500
  D     72   80   495          80   90   500
  E     82   60   505          90   70   511


현재 초기 R과 t가 적용되었지만
Source와 Target은 아직 정확하게 정합되지 않았다.

따라서 현재 상태에서 오차를 계산하고
추가적인 회전과 이동을 통해 오차를 줄여야 한다.


////////////////////////////////////////////////
// Point-to-Point와 Point-to-Plane 오차 계산 비교

A와 A'를 이용하여 계산한다.


P = (92, 40, 495)
Q = (100, 50, 500)
n = (0, 0, 1)


[1. Point-to-Point Distance]

Distance = ||Q - P||

         = √((100-92)² + (50-40)² + (500-495)²)

         = √(8² + 10² + 5²)

         = √189

         ≈ 13.748mm


[2. Point-to-Plane Distance]

Distance = |n · (Q - P)|


Q - P = (100, 50, 500) - (92, 40, 495)

      = (8, 10, 5)


n = (0, 0, 1)


Distance = |(0, 0, 1) · (8, 10, 5)|

         = |0 × 8 + 0 × 10 + 1 × 5|

         = 5mm


[그림으로 비교]

A' (100, 50, 500)

●────────────────────────● H (92, 40, 500)
 ＼                      │
   ＼                    │
     ＼                  │
       ＼                │
         ＼              │
  13.748mm ＼            │ 5mm
             ＼          │
               ＼        │
                 ＼      │
                   ＼    │
                     ＼  │
                       ＼│
                         ● A (92, 40, 495)


A → A' : Point-to-Point Distance
A → H  : Point-to-Plane Distance


[전체 대응점 계산 결과]

대응점       Point-to-Point     Point-to-Plane
-----------------------------------------------
A ↔ A'          13.748mm             5mm
B ↔ B'          13.748mm             5mm
C ↔ C'          13.748mm             5mm
D ↔ D'          13.748mm             5mm
E ↔ E'          14.142mm             6mm


동일한 Source와 Target을 사용하더라도
어떤 방식으로 거리를 계산하는지에 따라
오차가 달라진다.


////////////////////////////////////////////////
// Point-to-Plane Error

[Point-to-Point]

각 대응점의 잔차 벡터

eᵢ = Qᵢ - (R × Pᵢ + t)


전체 대응점 사이의 거리 제곱합

           N
Error =    Σ  ||Qᵢ - (R × Pᵢ + t)||²
          i=1


[Point-to-Plane]

각 대응점의 법선 방향 잔차

eᵢ = nᵢᵀ × (Qᵢ - (R × Pᵢ + t))


전체 대응점의 접평면까지의 수직 거리 제곱합

           N
Error =    Σ  [nᵢᵀ × (Qᵢ - (R × Pᵢ + t))]²
          i=1


Pᵢ : 변환 전 Source Point
Qᵢ : Target 대응 Point
nᵢ : Target 대응 Point의 단위 법선 벡터
R  : Rotation Matrix
t  : Translation Vector
N  : 대응점 개수


앞에서 계산한 예제를 적용하면 현재
Point-to-Plane Error는 다음과 같다.


Error = 5² + 5² + 5² + 5² + 6²

      = 25 + 25 + 25 + 25 + 36

      = 136mm²


Point-to-Plane의 목적은 이와 같은 전체 오차가
최소가 되는 R과 t를 구하는 것이다.

Point-to-Point와 Point-to-Plane 모두
Least Squares Problem(최소제곱 문제)에 해당한다.


////////////////////////////////////////////////
// Point-to-Plane에서 X축과 Y축을 이동해도
// 오차가 변하지 않는 이유

앞에서 사용했던 A와 A'를 다시 살펴본다.


Source A  = (92, 40, 495)
Target A' = (100, 50, 500)

Normal Vector = (0, 0, 1)


법선 벡터가 (0, 0, 1)이라는 것은 해당 Target Point의
접평면이 XY 평면과 평행하다는 의미이다.


[평면의 방정식]

n · (P - Q) = 0


n = (0, 0, 1)
Q = (100, 50, 500)
P = (X, Y, Z)


(0, 0, 1) · (X-100, Y-50, Z-500) = 0

0 × (X-100) + 0 × (Y-50) + 1 × (Z-500) = 0

Z - 500 = 0

Z = 500


따라서 A'을 지나고 높이가 500mm인 접평면이 존재한다.


Z
↑
│
500 ─────────────────────────● A'────────────
│                        (100,50,500)
│          ↕ 5mm
│
495        ● A
│       (92,40,495)
│
└──────────────────────────────────────────→ X


[Source의 위치를 변경하면서 거리 비교]

Target A' = (100, 50, 500)

Source A          Point-to-Point    Point-to-Plane
---------------------------------------------------
(92, 40, 495)        13.748mm            5mm
(100, 50, 495)        5.000mm            5mm
(200, 50, 495)      100.125mm            5mm
(1000, 50, 495)     900.014mm            5mm
(1000, 50, 500)     900.000mm            0mm


마지막 경우를 보면 실제 대응점과 900mm 떨어져 있지만
Point-to-Plane Distance는 0이다.

접평면은 수학적으로 무한히 펼쳐져 있으므로
해당 접평면과 평행한 방향으로 이동하더라도
수직 거리는 변하지 않기 때문이다.


위 비교는 동일한 대응점과 접평면을 유지한 상태에서
오차 계산 방식의 특성을 확인한 것이다.


////////////////////////////////////////////////
// 다양한 방향의 Normal Vector가 필요한 이유

그렇다면 X축과 Y축의 이동량은 어떻게 구할 수 있을까?

서로 다른 방향의 법선 벡터를 가지는 표면이 필요하다.


               Z
               ↑
               │
               │       ↑ n = (0, 0, 1)
               │       │
               │   ┌───●────────┐
               │   │            │
               │   │            ●───→ n = (1, 0, 0)
               │   │            │
               │   │            │
               └───┴────────────┴────────→ X


각 표면의 법선 벡터에 따라 어떤 방향의 이동이
오차에 영향을 미치는지 확인해 본다.


Q - P = (dx, dy, dz)


[1. 상단 표면]

n = (0, 0, 1)

Distance = |0 × dx + 0 × dy + 1 × dz|

         = |dz|

→ Z축 이동에 영향을 받는다.


[2. 측면 표면]

n = (1, 0, 0)

Distance = |1 × dx + 0 × dy + 0 × dz|

         = |dx|

→ X축 이동에 영향을 받는다.


[3. 전면 표면]

n = (0, 1, 0)

Distance = |0 × dx + 1 × dy + 0 × dz|

         = |dy|

→ Y축 이동에 영향을 받는다.


[4. 기울어진 표면]

n = (1/√2, 0, 1/√2)

Distance = |dx/√2 + dz/√2|

→ X축과 Z축 이동에 함께 영향을 받는다.


[Normal Vector 방향에 따른 비교]

표면         Normal Vector          영향을 받는 이동
----------------------------------------------------
상단         (0, 0, 1)                  Z
측면         (1, 0, 0)                  X
전면         (0, 1, 0)                  Y
경사면       (1/√2, 0, 1/√2)           X, Z


서로 다른 방향을 향하는 표면들을 함께 사용하면
여러 방향의 이동에 대한 정보를 얻을 수 있다.


////////////////////////////////////////////////
// Point-to-Plane의 한계

앞에서 사용한 A ~ E 예제를 다시 살펴본다.


Point      Normal Vector
--------------------------
  A'         (0, 0, 1)
  B'         (0, 0, 1)
  C'         (0, 0, 1)
  D'         (0, 0, 1)
  E'         (0, 0, 1)


모든 법선 벡터가 동일한 방향을 향하고 있다.

따라서 현재 예제의 Point-to-Plane Error만으로는
다음 변환을 구분할 수 없다.

- X축 방향 이동
- Y축 방향 이동
- Z축을 중심으로 하는 회전


[3차원 강체 변환의 자유도]

Rotation
├── X축 회전 (Rx)
├── Y축 회전 (Ry)
└── Z축 회전 (Rz)

Translation
├── X축 이동 (tx)
├── Y축 이동 (ty)
└── Z축 이동 (tz)


총 6개의 자유도(6 Degrees of Freedom)를 가진다.


모든 회전과 이동을 결정하기 위해서는
다양한 방향의 Normal Vector뿐만 아니라
충분한 공간적 분포를 가지는 대응점이 필요하다.


이번 A ~ E 예제는 Point-to-Plane의 오차 계산과
한계를 이해하기 위한 예제이다.

해당 데이터만으로는 전체 R과 t를 유일하게
결정할 수 없다.


////////////////////////////////////////////////
// Rotation과 Translation을 동시에 구하는 방법

실제 Point-to-Plane ICP에서는 현재 적용된
Rotation과 Translation에 오차가 존재할 수 있으므로
두 가지를 함께 보정해야 한다.


[우리가 구하고자 하는 값]

ΔR : 추가적으로 필요한 회전
Δt : 추가적으로 필요한 이동


회전과 이동을 보정한 Source Point

P_new = ΔR × P_current + Δt


이때 전체 Point-to-Plane Error를 최소화하는
ΔR과 Δt를 구하는 것이 목적이다.


일반적으로 다음과 같은 방법을 사용한다.


현재 Source Point와 Target Point의 대응 관계
                     ↓
          Target Normal Vector 활용
                     ↓
          Point-to-Plane Error 구성
                     ↓
          Linearization (선형화)
                     ↓
          Least Squares (최소제곱법)
                     ↓
           회전 및 이동 보정량 계산
                     ↓
                 ΔR, Δt 확보


[1. Linearization (선형화)]
-> 상세한 계산은 나중에 따로 확인하도록한다

회전이 포함된 Point-to-Plane Error는
비선형 문제에 해당한다.

현재 자세에서 추가적으로 필요한 회전이 작다는
가정을 이용하여 복잡한 비선형 계산식을
선형 방정식으로 근사한다.


[2. Least Squares (최소제곱법)]
-> 상세한 계산은 나중에 따로 확인하도록한다

각 대응점에서 얻은 방정식을 모아
전체 오차의 제곱합이 최소가 되는
회전과 이동의 보정량을 동시에 계산한다.

이 과정에서 QR Decomposition, SVD 등의
계산 방법을 사용할 수 있다.


[3. Rigid Transformation 확보]
-> 상세한 계산은 나중에 따로 확인하도록한다

계산된 회전 보정량으로 ΔR을 구성하고
이동 보정량 Δt와 함께 강체 변환을 구성한다.


    ┌                 ┐
    │                 │
    │      ΔR      Δt │
ΔT =│                 │
    │  0   0   0   1  │
    └                 ┘


ΔR : 3 × 3 Rotation Matrix
Δt : 3 × 1 Translation Vector
ΔT : 4 × 4 Transformation Matrix


ICP에서는 계산된 ΔT를 Source Point Cloud에 적용하고
현재까지의 변환에 누적한다.

~~~

<br/>

  - Point-to-Point와 Point-to-Plane 비교
~~~text
[Point-to-Point]

Source / Target 대응점
           ↓
     Centroid 계산
           ↓
        Centering
           ↓
  Cross-Covariance Matrix
           ↓
           SVD
           ↓
      Reflection 보정
           ↓
       ΔR, Δt 확보


[Point-to-Plane]

Source / Target 대응점
           ↓
   Normal Vector 활용
           ↓
  Point-to-Plane Error
           ↓
     Linearization
           ↓
      Least Squares
           ↓
       ΔR, Δt 확보


                    Point-to-Point       Point-to-Plane
----------------------------------------------------------
오차 기준           점과 점의 거리        점과 접평면의 거리

Normal Vector       필요 없음            필요함

대표적인 계산 방법   SVD 기반 강체 변환    선형화 + 최소제곱법

최소화 대상          점 사이의             접평면까지의
                    거리 제곱합           수직 거리 제곱합

계산 결과           ΔR, Δt              ΔR, Δt


Point-to-Point와 Point-to-Plane 모두
Rigid Transformation을 추정하는 방법이다.

두 방법의 가장 큰 차이는 오차를 정의하는 기준이며
그에 따라 강체 변환을 계산하는 방법에 차이가 있다.


////////////////////////////////////////////////
// Rigid Transformation과 ICP의 관계

                  ICP
                   │
                   ↓
        ① Correspondence Estimation
                대응점 추정
                   ↓
        ② Correspondence Rejection
             잘못된 대응점 제거
                   ↓
        ③ Transformation Estimation
                강체 변환 추정
                   │
       ┌───────────┴───────────┐
       ↓                       ↓
 Point-to-Point          Point-to-Plane
       │                       │
      SVD                Linearization
       │                 Least Squares
       │                       │
       └───────────┬───────────┘
                   ↓
               ΔR, Δt 확보
                   ↓
        ④ Transformation Update
           Source 변환 및 누적
                   ↓
        ⑤ Convergence Criteria
               수렴 조건 확인
                   ↓
          수렴할 때까지 반복


Point-to-Point와 Point-to-Plane은 ICP 과정 중
③ Transformation Estimation 단계에서 사용할 수 있는
대표적인 강체 변환 추정 방법이다.

어떤 오차 기준을 선택하느냐에 따라
Point-to-Point ICP 또는 Point-to-Plane ICP로 구분한다.
~~~


###### [Rigid Transformation](#rigid-transformation)
###### [Point Cloud Registration](#point-cloud-registration)

<br/>
<br/>

# Initial Alignment
  - 앞서 Rigid Transformation에서는 Source Point Cloud와 Target Point Cloud의 대응 관계를 이미 알고 있다고 가정하였는데 이것을 구하는방법

~~~text
////////////////////////////////////////////////
// Initial Alignment가 필요한 이유

초기 정렬 없이 ICP를 바로 하게 되면,
모든 Source점으로부터 가까운 Target점이 모두 똑같은 점을 가리킬수도 있다

이렇게 잘못된 대응 관계를 이용하여
Rigid Transformation을 계산하면
올바른 R과 t를 구하기 어렵다

////////////////////////////////////////////////
// Initial Alignment의 대표적인 방법

                  Initial Alignment
                       초기 정렬
                          │
      ┌───────────┬───────┴────────┬──────────────┐
      ↓           ↓                ↓              ↓
  Identity     Centroid          PCA        Feature-Based
Transformation Alignment       Alignment      Alignment
      │           │                │              │
  기본값 사용    중심점 정렬      주축 정렬      특징 기반 정렬
      │           │                │              │
   R = I       중심점 계산      Covariance       FPFH
   t = 0           │            Eigenvector        │
                   │                │            RANSAC
                   │                │              │
      └───────────┴───────┬────────┴──────────────┘
                          ↓
                   초기 R₀, t₀ 확보
                          ↓
                          ICP
                          ↓
                   최종 R, t 확보

- Identity Transformation (항등 변환)
  - 두 Point Cloud가 이미 어느 정도 정렬되어 있는 경우
  - R은 단위행렬, t는 (0, 0, 0)으로 설정한다.

- Centroid Alignment (중심점 정렬)
  - 두 Point Cloud의 중심점을 이용하여 이동량을 추정한다.

- PCA Alignment (주축 정렬)
  - 두 Point Cloud의 중심점과 주축을 이용하여
    회전과 이동을 추정한다.

- Feature-Based Alignment (특징 기반 정렬)
  - 주변 표면의 기하학적 특징을 이용하여 대응점 후보를 찾고
    회전과 이동을 추정한다.

이러한 방법들은 상황에 따라 선택하거나 조합하여 사용할 수 있다.


////////////////////////////////////////////////
// Centroid Alignment (중심점 정렬)

어떤 Point끼리 대응하는지는 알 수 없지만
각각의 Point Cloud가 어디에 모여 있는지는 알 수 있다.

앞서 Rigid Transformation에서 사용했던
Centroid를 이용하여 두 Point Cloud의 중심점을 일치시켜 보자.


[Source Point Cloud]

Point      X      Y      Z
---------------------------
  A        0      0      0
  B       40      0      0
  C        0     20      0
  D       40     20      0
  E       20     10     10


[Target Point Cloud]

Point      X      Y      Z
---------------------------
  Q₁      80     90     500
  Q₂      90     70     511
  Q₃     100     50     500
  Q₄      80     50     500
  Q₅     100     90     500


단위 = mm

이번에는 대응 관계를 모르는 상황을 가정하기 위해
Target Point의 순서를 변경하였다.


////////////////////////////////////////////////
// ① Centroid 계산

[Source Centroid]

X_mean = (0 + 40 + 0 + 40 + 20) / 5 = 20
Y_mean = (0 + 0 + 20 + 20 + 10) / 5 = 10
Z_mean = (0 + 0 + 0 + 0 + 10) / 5 = 2

P_mean = (20, 10, 2)


[Target Centroid]

X_mean = (80 + 90 + 100 + 80 + 100) / 5 = 90
Y_mean = (90 + 70 + 50 + 50 + 90) / 5 = 70
Z_mean = (500 + 511 + 500 + 500 + 500) / 5 = 502.2

Q_mean = (90, 70, 502.2)


Centroid를 계산하는 과정에서는
Source와 Target의 대응 관계를 알 필요가 없다.

각각의 Point Cloud에 대해 독립적으로 계산할 수 있기 때문이다.


////////////////////////////////////////////////
// ② Translation Vector 계산

Source의 중심점을 Target의 중심점으로 이동시킨다.


          Source                         Target

        ●────────●                       ○────○
        │        │                       │    │
        │   ★    │ ──────────────────→   │ ☆  │
        │        │                       │    │
        ●────────●                       ○────○

    ★ = (20, 10, 2)                ☆ = (90, 70, 502.2)


t₀ = Q_mean - P_mean

   = (90, 70, 502.2) - (20, 10, 2)

   = (70, 60, 500.2)


아직 Rotation은 고려하지 않았으므로
Rotation Matrix는 단위행렬을 사용한다.


     ┌           ┐         ┌       ┐
     │ 1   0   0 │         │  70   │
R₀ = │ 0   1   0 │    t₀ = │  60   │
     │ 0   0   1 │         │ 500.2 │
     └           ┘         └       ┘


이렇게 대응점을 모르는 상태에서도
최초의 R₀과 t₀을 설정할 수 있다.


////////////////////////////////////////////////
// ③ Source Point Cloud 변환

P_current = R₀ × P_source + t₀


[A Point]

A = (0, 0, 0) + (70, 60, 500.2)

  = (70, 60, 500.2)


[B Point]

B = (40, 0, 0) + (70, 60, 500.2)

  = (110, 60, 500.2)


[전체 변환 결과]

Point       X       Y       Z
--------------------------------
  A         70      60     500.2
  B        110      60     500.2
  C         70      80     500.2
  D        110      80     500.2
  E         90      70     510.2


[Centroid Alignment 결과 - XY 평면]

Y
↑
│
90│        ○────────○
  │        │        │
80│  ●─────┼────────┼─────●
  │  │     │        │     │
70│  │     │   ◉    │     │
  │  │     │        │     │
60│  ●─────┼────────┼─────●
  │        │        │
50│        ○────────○
  │
  └──────────────────────────→ X
     70    80   90  100   110


● : Source
○ : Target
◉ : XY 평면에서 일치하는 중심 위치


두 Point Cloud의 중심점이 일치하게 되었다.

하지만 여전히 Source는 가로 방향으로 길고
Target은 세로 방향으로 길게 분포하고 있다.

Centroid Alignment만으로는 회전된 방향까지
일치시킬 수 없다.


그렇다면 대응점을 모르는 상태에서
물체가 얼마나 회전되어 있는지는 어떻게 알 수 있을까?


////////////////////////////////////////////////
// PCA Alignment (주축 정렬)

앞서 Normal Estimation에서 PCA를 이용하여
Point들이 어떤 방향으로 얼마나 분포하고 있는지 확인하였다.


Point Cloud
     ↓
Centroid 계산
     ↓
Centering
     ↓
Covariance Matrix 계산
     ↓
Eigenvalue & Eigenvector 계산
     ↓
Point의 분포 방향 및 분포 정도 확인


[Normal Estimation]

주변 Point들의 분포를 PCA로 분석하여
가장 작은 Eigenvalue에 해당하는 Eigenvector를 선택한다.

→ Normal Vector 확보


[PCA Alignment]

전체 Point Cloud의 분포를 PCA로 분석하여
각 Eigenvalue에 해당하는 Eigenvector를 이용한다.

→ Principal Axis(주축) 확보


특히 가장 큰 Eigenvalue에 해당하는 Eigenvector는
Point들이 가장 길게 분포하고 있는 방향을 나타낸다.


[Source Point Cloud]

C────────────────D
│                │
│  ←─────E────→  │
│                │
A────────────────B

가장 길게 분포하는 방향 = X축


[Target Point Cloud]

     ○──────○
     │   ↑  │
     │   │  │
     │   ○  │
     │   │  │
     │   ↓  │
     ○──────○

가장 길게 분포하는 방향 = Y축


이러한 분포 방향의 차이를 이용하면
Source를 얼마나 회전시켜야 하는지 추정할 수 있다.


////////////////////////////////////////////////
// ① PCA를 이용한 Principal Axis 확보

앞서 사용한 Source와 Target에 각각 PCA를 수행한다.

상세한 PCA 계산 과정은 Normal Estimation에서
공부하였으므로 계산 결과만 확인한다.


[Source PCA 결과]

Eigenvalue    Eigenvector       의미
--------------------------------------------
  320         (1, 0, 0)        가장 긴 방향  X
   80         (0, 1, 0)        두 번째 방향  Y
   16         (0, 0, 1)        가장 짧은 방향 Z


[Target PCA 결과]

Eigenvalue    Eigenvector       의미
--------------------------------------------
  320         (0, 1, 0)        가장 긴 방향  Y
   80         (1, 0, 0)        두 번째 방향  X
   19.36      (0, 0, 1)        가장 짧은 방향 Z


위 결과는 Covariance Matrix 계산 시
전체 Point 개수인 5로 나눈 결과이다.

Eigenvector의 부호는 반대로 나타날 수도 있다.


Source와 Target의 가장 긴 방향을 비교해 보면

Source = (1, 0, 0) → X축

Target = (0, 1, 0) → Y축


Source의 X축 방향을 Target의 Y축 방향으로
회전시키면 두 Point Cloud의 긴 방향을 일치시킬 수 있다.


////////////////////////////////////////////////
// ② Rotation Matrix 계산

이번 예제에서는 부품이 평평한 작업대 위에 놓여 있고
두 Point Cloud의 위쪽 방향이 동일하다고 가정한다.

따라서 Z축을 기준으로 회전시키는 경우를 생각한다.


       Source                 Target

    ●──────────●               ○────○
    │          │               │    │
    │    ●     │    +90°       │ ○  │
    │          │  ───────→     │    │
    ●──────────●               ○────○


회전 후보 중 하나인 Z축 기준 +90°를 선택해 보자.


[Z축 회전 행렬]

     ┌                     ┐
     │ cosθ    -sinθ    0  │
R₀ = │ sinθ     cosθ    0  │
     │  0        0      1  │
     └                     ┘


θ = 90°

cos(90°) = 0
sin(90°) = 1


     ┌            ┐
     │ 0  -1   0  │
R₀ = │ 1   0   0  │
     │ 0   0   1  │
     └            ┘


이렇게 최초의 Rotation Matrix 후보를 확보하였다.


////////////////////////////////////////////////
// ③ Translation Vector 계산

앞서 Centroid Alignment에서는 회전이 없었으므로
다음과 같이 이동량을 계산하였다.

t₀ = Q_mean - P_mean


하지만 이번에는 Rotation을 적용하기 때문에
Source의 중심점 역시 회전하게 된다.

따라서 회전된 Source의 중심점과
Target의 중심점 사이의 차이를 계산해야 한다.

앞서 SVD를 이용한 Rigid Transformation에서
사용했던 식을 그대로 활용할 수 있다.


t₀ = Q_mean - R₀ × P_mean


P_mean = (20, 10, 2)

Q_mean = (90, 70, 502.2)


[Source Centroid 회전]

               ┌            ┐   ┌    ┐
               │ 0  -1   0  │   │ 20 │
R₀ × P_mean =  │ 1   0   0  │ × │ 10 │
               │ 0   0   1  │   │  2 │
               └            ┘   └    ┘

               ┌     ┐
               │ -10 │
            =  │  20 │
               │   2 │
               └     ┘


[Translation Vector 계산]

t₀ = Q_mean - R₀ × P_mean

   = (90, 70, 502.2) - (-10, 20, 2)

   = (100, 50, 500.2)

-> 여기서 중요한 부분은 우리는 초반에 Centroid를 계산후
먼저 이걸 통해서 T를 대강 구했었고, 그 후에 PCA를 사용해서 분산을 구하고
회전을 하게 되면 좌표계의 원점 (0, 0, 0)을 기준으로 회전하기 때문에
중심점도 바뀌게 된다, 그렇기에 다시 T를 구하고 있다
-> 하지만 이렇게 하지 않고 PCA를 먼저하고 회전R을 적용후 T를 구할 수도 있다


////////////////////////////////////////////////
// ④ 초기 R₀과 t₀ 확보

Rotation    = Z축 기준 +90°
Translation = (100, 50, 500.2)


     ┌            ┐        ┌       ┐
     │ 0  -1   0  │        │  100  │
R₀ = │ 1   0   0  │   t₀ = │   50  │
     │ 0   0   1  │        │ 500.2 │
     └            ┘        └       ┘


[4 × 4 Transformation Matrix]

     ┌                      ┐
     │ 0  -1   0    100    │
     │ 1   0   0     50    │
T₀ = │ 0   0   1    500.2  │
     │ 0   0   0      1    │
     └                      ┘


////////////////////////////////////////////////
// ⑤ Source Point Cloud 변환

P_current = R₀ × P_source + t₀


[A Point]

A = (0, 0, 0)

R₀ × A = (0, 0, 0)

A_current = (0, 0, 0) + (100, 50, 500.2)

          = (100, 50, 500.2)


[B Point]

B = (40, 0, 0)

R₀ × B = (0, 40, 0)

B_current = (0, 40, 0) + (100, 50, 500.2)

          = (100, 90, 500.2)


[전체 변환 결과 및 최근접점 비교]

         변환된 Source             가까운 Target

Point    X     Y      Z           X     Y     Z
--------------------------------------------------
 A      100    50    500.2       100    50   500
 B      100    90    500.2       100    90   500
 C       80    50    500.2        80    50   500
 D       80    90    500.2        80    90   500
 E       90    70    510.2        90    70   511


이번 예제에서는 대응점을 모르는 상태에서도
Centroid와 PCA를 이용하여 두 Point Cloud의
위치와 방향을 정렬할 수 있었다.

또한 +90° 회전 후보의 경우 앞서 대응점을 알고
SVD를 수행했을 때와 동일한 R과 t를 얻었다.

////////////////////////////////////////////////
// 그렇다면 앞에서는 왜 +90°를 선택하였는가?(PCA의 한계)

앞에서 PCA를 통해 다음과 같은 결과를 얻었다.

Source의 주축 = X축
Target의 주축 = Y축


하지만 PCA만으로는 +90° 회전해야 하는지
-90° 회전해야 하는지 결정할 수 없다.

앞에서는 PCA Alignment의 계산 과정을 설명하기 위해
두 가지 회전 후보 중 +90°를 임의로 선택하였다.


그렇다면 실제로는 어떤 방향으로 회전해야 하는지
어떻게 결정할 수 있을까?


////////////////////////////////////////////////
// 회전 후보별 정합 오차 비교

가능한 회전 후보를 각각 Source Point Cloud에 적용한 후
Target Point Cloud와의 정합 오차를 비교할 수 있다.


                     PCA 수행
                        ↓
                 Principal Axis 확보
                        ↓
                가능한 회전 후보 생성
                        │
             ┌──────────┴──────────┐
             ↓                     ↓
         +90° 회전              -90° 회전
             │                     │
         R₁ 계산                R₂ 계산
             │                     │
         t₁ 계산                t₂ 계산
             │                     │
       Source 변환             Source 변환
             │                     │
     Nearest Neighbor        Nearest Neighbor
          Search                  Search
             │                     │
         RMSE 계산              RMSE 계산
             │                     │
             └──────────┬──────────┘
                        ↓
                    오차 비교
                        ↓
              오차가 작은 후보 선택
                        ↓
                 초기 R₀, t₀ 확보


회전 방향에 따라 Translation도 달라지므로
각각의 Rotation Matrix에 대해 Translation을 계산한다.


[후보 1]

R₁ = Z축 기준 +90° 회전

t₁ = Q_mean - R₁ × P_mean

   = (100, 50, 500.2)


[후보 2]

R₂ = Z축 기준 -90° 회전

t₂ = Q_mean - R₂ × P_mean

   = (80, 90, 500.2)


각각의 변환을 Source에 적용한 후
Nearest Neighbor Search를 통해 대응점을 추정하고
정합 오차를 계산한다.


[후보별 정합 오차 비교]

Point       +90° 회전       -90° 회전
-------------------------------------
  A           0.2mm           0.2mm
  B           0.2mm           0.2mm
  C           0.2mm           0.2mm
  D           0.2mm           0.2mm
  E           0.8mm           0.8mm
-------------------------------------
 RMSE         0.4mm           0.4mm


이번 예제에서는 물체의 형상이 대칭이므로
두 회전 후보의 정합 오차가 동일하다.

따라서 오차를 비교하더라도 어느 회전 방향이
실제 물체의 방향인지 결정할 수 없다.


하지만 비대칭적인 물체에서 다음과 같은 결과를
얻었다고 가정해 보자.


[정합 오차 비교 예시]

+90° 회전 → RMSE = 0.4mm
-90° 회전 → RMSE = 8.5mm


이 경우 정합 오차가 작은 +90° 회전을
Initial Alignment의 초기 회전값으로 선택할 수 있다.

////////////////////////////////////////////////
// 실제 Point Cloud에서 발생할 수 있는 문제

[CAD Model]                  [Camera Point Cloud]

●──────────●                 ●──────────●
│          │                 │          │
│     ●    │                 │     ●    │
│          │                 │
●──────────●                 ●


3D Camera에서는 물체의 일부가 가려지거나
특정 방향의 표면만 측정되는 경우가 존재한다.

이러한 상황에서는 다음과 같은 문제가 발생할 수 있다.

- Source와 Target의 Centroid가 달라질 수 있다.
- PCA를 통해 계산한 Principal Axis가 달라질 수 있다.
- Outlier에 의해 중심점과 주축이 달라질 수 있다.
- 대칭적인 물체의 회전 방향을 구분하기 어렵다.


따라서 전체 Point Cloud의 중심점과 분포 방향을
이용하는 방법 외에도 주변 표면의 기하학적 특징을
이용하여 대응점 후보를 찾는 방법이 사용된다.

대표적인 방법이 FPFH + RANSAC이다.
~~~

<br/>

  - Feature-Based Alignment (특징 기반 초기 정렬)
~~~text
////////////////////////////////////////////////
// Feature-Based Alignment (특징 기반 초기 정렬)

앞서 Centroid Alignment와 PCA Alignment에서는
전체 Point Cloud의 중심점과 분포 방향을 이용하여
초기 R과 t를 추정하였다.

하지만 실제 3D Camera로 획득한 Point Cloud에서는
다음과 같은 문제가 발생할 수 있다.

- 물체의 일부가 가려져 있을 수 있다.
- Source와 Target의 Point 개수가 다를 수 있다.
- Point의 분포 및 밀도가 다를 수 있다.
- 측정 오차 및 노이즈가 존재한다.
- 대칭적인 형상으로 인해 방향을 구분하기 어려울 수 있다.

이러한 경우 Centroid와 PCA만으로는
올바른 초기 정렬을 수행하기 어려울 수 있다.


그렇다면 각각의 Point 주변이 어떻게 생겼는지를 이용하여
대응점 후보를 찾을 수는 없을까?


각 Point 주변의 기하학적 특징을 추출하고
서로 비슷한 특징을 가진 Point를 찾아
초기 Rotation과 Translation을 추정하는 방법을
Feature-Based Alignment라고 한다.

대표적인 방법으로 FPFH + RANSAC이 있다.


////////////////////////////////////////////////
// COLMAP과 Feature-Based Alignment의 관계

앞서 COLMAP에서도 서로 다른 두 이미지의 대응점을 찾기 위해
비슷한 과정을 수행하였다.


[COLMAP]                          [Point Cloud Registration]

2D Image                          3D Point Cloud
    ↓                                   ↓
SIFT                              FPFH
2D 이미지 특징 추출                 3D 표면 특징 추출
    ↓                                   ↓
Feature Matching                  Feature Matching
비슷한 특징을 가진 점 찾기           비슷한 특징을 가진 점 찾기
    ↓                                   ↓
RANSAC                            RANSAC
기하학적 관계 검증                  기하학적 관계 검증
    ↓                                   ↓
E, F 등 추정                       Rigid Transformation 추정
    ↓                                   ↓
상대 회전 및 이동 방향 추정          초기 R₀, t₀ 확보


사용하는 데이터와 추정하는 기하학적 모델에는 차이가 있지만
특징을 추출하고 대응점 후보를 찾은 후
기하학적 관계를 검증한다는 접근 방식은 유사하다.


////////////////////////////////////////////////
// Feature-Based Alignment 전체 과정

        Source Point Cloud       Target Point Cloud
             (CAD 모델)              (측정 데이터)
                 │                       │
                 ↓                       ↓
          Normal Estimation       Normal Estimation
            법선 벡터 계산           법선 벡터 계산
                 │                       │
                 ↓                       ↓
                FPFH                    FPFH
           기하학적 특징 추출         기하학적 특징 추출
                 │                       │
                 └───────────┬───────────┘
                             ↓
                      Feature Matching
                       특징 벡터 비교
                             ↓
                      대응점 후보 확보
                             ↓
┌──────────────────────── RANSAC ────────────────────────┐
│                                                       │
│    ┌──────────→ 무작위 대응점 3쌍 선택                 │
│    │                       ↓                          │
│    │               Edge Length Check                  │
│    │                변의 길이 검증                     │
│    │                       ↓                          │
│    │          Rigid Transformation 계산               │
│    │              Point-to-Point (SVD)                │
│    │                       ↓                          │
│    │                  R, t 후보 확보                  │
│    │                       ↓                          │
│    │              전체 Source 변환                    │
│    │                       ↓                          │
│    │             Inlier 개수 및 오차 평가              │
│    │                       ↓                          │
│    │              최적 변환 후보 갱신                  │
│    │                       ↓                          │
│    └──────── No ──── 종료 조건 만족?                  │
│                            │                          │
│                           Yes                         │
└────────────────────────────┼──────────────────────────┘
                             ↓
                  필요시 전체 Inlier를 이용하여
                         R과 t 재계산
                             ↓
                      초기 R₀, t₀ 확보
                             ↓
                            ICP
                 ┌───────────┴───────────┐
                 ↓                       ↓
          Point-to-Point ICP      Point-to-Plane ICP
                 │                       │
                 └───────────┬───────────┘
                             ↓
                       최종 R, t 확보

Feature-Based Alignment 할때는, RANSAC안에서, 
Point-to-Point (SVD) 방법을 많이 사용한다

////////////////////////////////////////////////
// Source / Target Point Cloud

앞서 사용했던 동일한 데이터를 이용한다.

단위 = mm


[Source Point Cloud]

Point      X      Y      Z
---------------------------
  A        0      0      0
  B       40      0      0
  C        0     20      0
  D       40     20      0
  E       20     10     10


[Target Point Cloud]

Point      X      Y      Z
---------------------------
  Q₁      80     90     500
  Q₂      90     70     511
  Q₃     100     50     500
  Q₄      80     50     500
  Q₅     100     90     500


[XY 평면에서 바라본 모습]

Source                       Target

C────────────D               Q₁─────Q₅
│            │               │      │
│     E      │               │      │
│            │               │  Q₂  │
A────────────B               │      │
                             │      │
                             Q₄─────Q₃


현재 Source와 Target의 대응 관계를 알 수 없다.

A ↔ ???
B ↔ ???
C ↔ ???
D ↔ ???
E ↔ ???

R = ???
t = ???


////////////////////////////////////////////////
// FPFH (Fast Point Feature Histograms)

FPFH는 각 Point와 주변 Point들의 상대적인 위치 및
Normal Vector의 관계를 이용하여
주변 표면의 기하학적 특징을 추출하는 알고리즘이다.


[실제 부품의 단면]

Z
↑
│
│                 ┌───────┐
│                 │   E   │
│                 │       │
│   A─────────────┘       └─────────────B
│
└──────────────────────────────────────────→ X


위와 같은 부품을 다른 위치와 방향에서 촬영하더라도
가운데 돌출된 부분은 주변 형상을 통해 구분할 수 있다.


- 평평한 표면
- 모서리가 존재하는 표면
- 돌출된 표면
- 움푹 들어간 표면
- 곡률이 존재하는 표면


이러한 주변 형상의 특징을 컴퓨터가 비교할 수 있도록
숫자로 표현하는 방법 중 하나가 FPFH이다.


단, 현재 사용하고 있는 5개의 Point만으로는
주변 표면의 특징을 충분히 표현하기 어렵다.

따라서 실제로는 수많은 Point가 존재하고
A ~ E는 그중 설명을 위해 선택한 대표 Point라고 가정한다.


[기존 예제]

C────────────D
│            │
│     E      │
│            │
A────────────B


[실제 Point Cloud를 단순화하여 표현]

C ● ● ● ● ● ● ● ● ● ● ● D
● ● ● ● ● ● ● ● ● ● ● ● ●
● ● ● ● ● ● ● ● ● ● ● ● ●
● ● ● ● ● ● E ● ● ● ● ● ●
● ● ● ● ● ● ● ● ● ● ● ● ●
● ● ● ● ● ● ● ● ● ● ● ● ●
A ● ● ● ● ● ● ● ● ● ● ● B


////////////////////////////////////////////////
// ① Normal Estimation

앞서 공부했던 Normal Estimation을 이용하여
각 Point의 Normal Vector를 계산한다.


Point Cloud
     ↓
KD-Tree 생성
     ↓
KNN 또는 Radius Search
     ↓
주변 Point 확보
     ↓
Centroid 계산
     ↓
Centering
     ↓
Covariance Matrix 계산
     ↓
Eigenvalue & Eigenvector 계산
     ↓
최소 고유값에 해당하는 Eigenvector 선택
     ↓
Normal Vector 확보


이렇게 계산된 Normal Vector를 이용하면
주변 표면의 형상에 대한 정보를 얻을 수 있다.


[평평한 표면]

     ↑     ↑     ↑     ↑     ↑
     │     │     │     │     │
     ●─────●─────●─────●─────●


Normal Vector들이 거의 동일한 방향을 가진다.


[모서리]

     ↑     ↑     ↑
     │     │     │
     ●─────●─────●
                 │
                 ●───→
                 │
                 ●───→


Normal Vector의 방향이 크게 달라진다.


[곡면]

          ↑
      ↖   │   ↗
        ● ● ●
    ↖ ●       ● ↗
     ●         ●


Normal Vector의 방향이 점진적으로 달라진다.


////////////////////////////////////////////////
// ② 주변 Point와의 기하학적 관계 계산

기준 Point와 주변 Point의 상대적인 위치 및
Normal Vector의 관계를 계산한다.


                    Normal Vector(Nⱼ)
                          ↑
                          │
                          ● Pⱼ
                         /
                        /
                       /
                      /
              ↑      /
          Nᵢ  │     /
              ●────
              Pᵢ


Pᵢ : 기준 Point
Pⱼ : 주변 Point

Nᵢ : 기준 Point의 Normal Vector
Nⱼ : 주변 Point의 Normal Vector


이러한 정보를 이용하여 세 가지 각도 관련 특징을 계산한다.


α (Alpha)
φ (Phi)
θ (Theta)


각각의 상세한 계산 과정은 추후 별도로 확인하도록 한다.


////////////////////////////////////////////////
// ③ Histogram 생성

기준 Point와 주변 Point들의 관계를 계산한 후
각 특징값이 어떻게 분포하고 있는지를 Histogram으로 표현한다.


[평평한 표면의 특징 분포 예시]

빈도
 ↑
 │         █
 │         █
 │         █
 │       █ █ █
 │       █ █ █
 └─────────────────→ 특징값


[모서리의 특징 분포 예시]

빈도
 ↑
 │     █
 │     █       █
 │     █       █
 │   █ █ █   █ █
 │   █ █ █   █ █ █
 └─────────────────→ 특징값


주변 표면의 형상이 다르면
서로 다른 특징 분포를 가질 수 있다.


////////////////////////////////////////////////
// ④ SPFH와 FPFH 계산

FPFH를 계산하는 과정은 크게 두 단계로 구성된다.


[SPFH (Simplified Point Feature Histogram)]

기준 Point와 주변 Point의 관계 계산
                ↓
       α, φ, θ 특징 계산
                ↓
          Histogram 생성
                ↓
             SPFH 확보


[FPFH (Fast Point Feature Histogram)]

기준 Point의 SPFH
                +
주변 Point들의 SPFH를 거리에 따라 가중 합산
                ↓
          최종 FPFH 확보


일반적인 FPFH는 하나의 Point 주변 형상을
총 33개의 숫자로 표현한다.


α Histogram    11개
φ Histogram    11개
θ Histogram    11개
--------------------
총             33개


FPFH(P) = [f₁, f₂, f₃, ..., f₃₃]


이렇게 각 Point의 특징을 숫자들의 집합으로 표현한 것을
Feature Descriptor(특징 기술자)라고 한다.


Point 하나에 다음과 같은 정보가 존재하게 된다.


Point
  ├── Position          (X, Y, Z)
  ├── Normal Vector     (Nx, Ny, Nz)
  └── FPFH              (f₁, f₂, ..., f₃₃)


////////////////////////////////////////////////
// Feature Matching (특징 매칭)

Source와 Target의 각 Point에 대해
FPFH를 계산했다고 가정한다.

이해하기 쉽도록 33개의 특징값을 3개로 축소하여 표현한다.

아래 특징값은 계산 원리를 설명하기 위한 가상의 값이다.


[Source]

Point       XYZ 좌표           Feature Descriptor
-------------------------------------------------
 A       (0, 0, 0)            [10, 20, 30]
 B       (40, 0, 0)           [11, 20, 29]
 C       (0, 20, 0)           [10, 21, 30]
 D       (40, 20, 0)          [10, 20, 31]
 E       (20, 10, 10)         [80, 90, 70]


[Target]

Point       XYZ 좌표           Feature Descriptor
-------------------------------------------------
 Q₁      (80, 90, 500)        [10, 20, 31]
 Q₂      (90, 70, 511)        [81, 89, 70]
 Q₃      (100, 50, 500)       [10, 20, 30]
 Q₄      (80, 50, 500)        [10, 21, 30]
 Q₅      (100, 90, 500)       [11, 20, 29]


Source의 E와 가장 비슷한 특징을 가진
Target Point를 찾아보자.


[Source E]

XYZ  = (20, 10, 10)
FPFH = [80, 90, 70]


각각의 Feature Descriptor 사이의 거리를 계산한다.


[E와 Q₁]

E  = [80, 90, 70]
Q₁ = [10, 20, 31]

Distance = √((80-10)² + (90-20)² + (70-31)²)

         = √(4900 + 4900 + 1521)

         = √11321

         ≈ 106.4


[E와 Q₂]

E  = [80, 90, 70]
Q₂ = [81, 89, 70]

Distance = √((80-81)² + (90-89)² + (70-70)²)

         = √(1 + 1 + 0)

         = √2

         ≈ 1.414


E와 Q₂의 특징 벡터 사이의 거리가 훨씬 가깝다.

따라서 다음과 같은 대응점 후보를 확보할 수 있다.

E ↔ Q₂


실제로는 33차원의 Feature Descriptor를 이용하여
특징 공간에서 Nearest Neighbor Search를 수행할 수 있다.

이렇게 하면 현재 Point들의 실제 XYZ 위치가 멀리 떨어져
있더라도 주변 형상이 비슷한 Point를 찾을 수 있다.

따라서 R과 t를 모르는 상태에서도
대응점 후보를 확보할 수 있다.


////////////////////////////////////////////////
// Feature Matching의 한계

현재 사용하고 있는 부품을 다시 확인해 보자.


C────────────D
│            │
│     E      │
│            │
A────────────B


가운데 돌출부에 위치한 E는 주변 형상이 상대적으로 독특하여
대응점을 찾기 쉬울 수 있다.

하지만 A, B, C, D는 모두 모서리에 위치하고 있기 때문에
주변 형상이 유사할 수 있다.

따라서 FPFH 역시 비슷한 값을 가질 수 있다.


이러한 경우 하나의 Source Point에 대해
여러 개의 대응점 후보를 확보하는 방법을 사용할 수 있다.


[Feature Matching 결과 예시]

Source          Target 후보
--------------------------------
  A        →    Q₃, Q₄, Q₁
  B        →    Q₅, Q₄, Q₃
  C        →    Q₄, Q₅, Q₁
  D        →    Q₁, Q₃, Q₅
  E        →    Q₂


그렇다면 이러한 대응점 후보 중에서
어떤 대응 관계가 올바른지 어떻게 판단할 수 있을까?


////////////////////////////////////////////////
// RANSAC (Random Sample Consensus)

앞서 Plane Segmentation에서는 RANSAC을 이용하여
작업대에 해당하는 평면을 검출하였다.

Point Cloud Registration에서도 동일한 원리를 이용하여
신뢰할 수 있는 R과 t를 추정할 수 있다.


[Plane Segmentation]            [Point Cloud Registration]

무작위 Point 3개 선택             무작위 대응점 3쌍 선택
         ↓                                ↓
평면 방정식 계산                   Rigid Transformation 계산
         ↓                                ↓
전체 Point와 평면의 거리 계산       전체 Source를 변환하여 거리 계산
         ↓                                ↓
Inlier 개수 확인                   Inlier 개수 및 오차 확인
         ↓                                ↓
반복 수행                          반복 수행
         ↓                                ↓
가장 적합한 평면 선택               가장 적합한 R과 t 선택


Plane Segmentation에서는 평면 방정식을 추정하고
Point Cloud Registration에서는 강체 변환을 추정한다.


////////////////////////////////////////////////
// ① 무작위 대응점 3쌍 선택

Feature Matching으로 확보한 대응점 후보 중에서
서로 다른 Source Point와 Target Point로 구성된
대응점 3쌍을 무작위로 선택한다.

3차원 강체 변환은 일직선 위에 있지 않은
세 쌍의 정확한 대응점이 있으면 결정할 수 있다.

실제 계산에서는 거의 일직선에 가까운 조합도
불안정할 수 있으므로 피하는 것이 좋다.


////////////////////////////////////////////////
// ② Edge Length Check (변의 길이 검증)

앞서 Rigid Transformation은 물체의 크기와 형상을
유지하면서 회전과 이동을 수행한다고 하였다.

따라서 강체 변환을 수행하더라도
두 Point 사이의 거리는 변하지 않는다.


[회전 및 이동 전]

A────────────────B

        40mm


[회전 및 이동 후]

B'
│
│
│ 40mm
│
│
A'


하지만 실제 3D Camera로 측정한 Point Cloud에서는
측정 오차, 노이즈, Point Sampling 위치 차이 등으로 인해
두 Point 사이의 거리가 정확하게 일치하지 않을 수 있다.

따라서 변의 길이가 허용 오차 이내에 존재하는지 확인한다.


[길이 유사도를 이용한 검증 예시]

                     짧은 변의 길이
Similarity = ──────────────────────────
                     긴 변의 길이


Similarity Threshold = 0.9로 가정한다.


Source 거리 = 40mm
Target 거리 = 39mm

Similarity = 39 / 40

           = 0.975

0.975 ≥ 0.9

→ 허용 범위 이내이므로 통과


Source 거리 = 40mm
Target 거리 = 20mm

Similarity = 20 / 40

           = 0.5

0.5 < 0.9

→ 허용 범위를 벗어나므로 제거


허용 오차는 센서의 정밀도, Point Cloud의 해상도,
Downsampling 간격 등을 고려하여 설정한다.


////////////////////////////////////////////////
// 첫 번째 시도 - 잘못된 대응점 선택

다음 세 쌍의 대응점을 무작위로 선택했다고 가정한다.


Source                      Target

A(0, 0, 0)       ↔      Q₃(100, 50, 500)
B(40, 0, 0)      ↔      Q₄(80, 50, 500)
C(0, 20, 0)      ↔      Q₅(100, 90, 500)


[Source]

C
│
│ 20mm
│
A────────────B
     40mm


[Target]

           Q₅
           │
           │ 40mm
           │
Q₄────────Q₃
    20mm


각각의 대응 관계에 대한 변의 길이를 비교한다.


Source              Target             Similarity
---------------------------------------------------
A ↔ B = 40mm        Q₃ ↔ Q₄ = 20mm        0.5
A ↔ C = 20mm        Q₃ ↔ Q₅ = 40mm        0.5
B ↔ C = 44.721mm    Q₄ ↔ Q₅ = 44.721mm    1.0


Similarity Threshold = 0.9


A ↔ B    → 실패
A ↔ C    → 실패
B ↔ C    → 통과


40mm인 변을 아무리 회전하고 이동하더라도
20mm로 만들 수는 없다.

따라서 해당 대응점 조합을 제거하고
새로운 대응점 3쌍을 선택한다.


이러한 검증을 이용하면 R과 t를 계산하기 전에
잘못된 대응점 조합을 빠르게 제거할 수 있다.


////////////////////////////////////////////////
// 두 번째 시도 - 거리 관계가 적절한 대응점 선택

이번에는 다음 세 쌍의 대응점을 선택했다고 가정한다.


Source                      Target

A(0, 0, 0)       ↔      Q₃(100, 50, 500)
B(40, 0, 0)      ↔      Q₅(100, 90, 500)
C(0, 20, 0)      ↔      Q₄(80, 50, 500)


각각의 대응 관계에 대한 변의 길이를 비교한다.


Source              Target             Similarity
---------------------------------------------------
A ↔ B = 40mm        Q₃ ↔ Q₅ = 40mm        1.0
A ↔ C = 20mm        Q₃ ↔ Q₄ = 20mm        1.0
B ↔ C = 44.721mm    Q₅ ↔ Q₄ = 44.721mm    1.0


Similarity Threshold = 0.9


A ↔ B    → 통과
A ↔ C    → 통과
B ↔ C    → 통과


모든 변의 길이가 허용 범위 이내에 존재한다.

따라서 해당 대응점 3쌍을 이용하여
Rigid Transformation을 계산할 수 있다.

단, Edge Length Check를 통과했다고 하여
전체 물체에 대한 올바른 대응 관계가 보장되는 것은 아니다.


////////////////////////////////////////////////
// ③ Rigid Transformation 계산

앞서 공부했던 Point-to-Point 기반 강체 변환을 이용한다.


A ↔ Q₃
B ↔ Q₅
C ↔ Q₄
    ↓
Point-to-Point 기반 Rigid Transformation
    ↓
SVD
    ↓
R, t 후보 확보


상세한 계산 과정은 앞서 공부하였으므로 생략한다.


[현재 대응점 3쌍을 이용한 계산 결과]

Rotation    = Z축 기준 +90°
Translation = (100, 50, 500)


    ┌            ┐        ┌     ┐
    │ 0  -1   0  │        │ 100 │
R = │ 1   0   0  │    t = │  50 │
    │ 0   0   1  │        │ 500 │
    └            ┘        └     ┘


현재는 RANSAC 내부에서 변환 후보를 생성하기 위해
Point-to-Point 기반 강체 변환을 한 번 계산한 것이다.

이후 ICP에서 사용할 정밀 정렬 방식은 별도로 선택할 수 있다.


////////////////////////////////////////////////
// ④ 전체 Source Point Cloud 변환

현재까지는 무작위로 선택한 대응점 3쌍만을 이용하여
R과 t를 계산하였다.

이제 해당 변환이 나머지 Point에도 적절하게 적용되는지
확인해야 한다.


P_current = R × P_source + t


[전체 Source Point Cloud 변환 결과]

          변환 전                  변환 후

Point    X    Y    Z            X      Y      Z
------------------------------------------------
 A       0    0    0           100     50     500
 B      40    0    0           100     90     500
 C       0   20    0            80     50     500
 D      40   20    0            80     90     500
 E      20   10   10            90     70     510


////////////////////////////////////////////////
// ⑤ Inlier 검증

변환된 각 Source Point에서 가장 가까운 Target Point를 찾고
두 Point 사이의 실제 3차원 거리를 계산한다.


변환된 Source           가장 가까운 Target          Distance
------------------------------------------------------------
A(100, 50, 500)         Q₃(100, 50, 500)              0mm
B(100, 90, 500)         Q₅(100, 90, 500)              0mm
C(80, 50, 500)          Q₄(80, 50, 500)               0mm
D(80, 90, 500)          Q₁(80, 90, 500)               0mm
E(90, 70, 510)          Q₂(90, 70, 511)               1mm


[Inlier 판단]

Distance Threshold = 1.5mm로 가정한다.


A = 0mm < 1.5mm    → Inlier
B = 0mm < 1.5mm    → Inlier
C = 0mm < 1.5mm    → Inlier
D = 0mm < 1.5mm    → Inlier
E = 1mm < 1.5mm    → Inlier


전체 Point 개수 = 5개

Inlier 개수 = 5개

Inlier 비율 = 5 / 5 × 100

            = 100%


R과 t를 계산할 때 사용하지 않았던 D와 E까지
허용 오차 이내에 위치하게 되었다.

따라서 현재 계산한 R과 t는 전체 Point Cloud를
잘 정렬할 수 있는 변환 후보라고 판단할 수 있다.


////////////////////////////////////////////////
// Edge Length Check와 Inlier 검증의 차이

두 과정 모두 허용 오차를 이용하지만
검증하는 대상과 시점에 차이가 있다.


[Edge Length Check]

R과 t를 계산하기 전

Source 내부의 두 Point 사이 거리
                   ↕ 비교
Target 내부의 두 Point 사이 거리


A ─────────── B

Q ─────────── Q


→ 대응점 조합의 기하학적 관계가 적절한지 확인한다.
→ R과 t를 몰라도 검증할 수 있다.


[Inlier 검증]

R과 t를 계산하고 Source를 변환한 후

변환된 Source Point
          ↕ 거리 측정
가장 가까운 Target Point


P_current ● ────── ○ Q_target


→ 계산된 R과 t가 전체 Point Cloud에 적절한지 확인한다.
→ R과 t를 구하여 Source를 먼저 변환해야 한다.


////////////////////////////////////////////////
// ⑥ RANSAC 반복 수행

무작위로 대응점 3쌍을 선택하여 R과 t를 계산하고
전체 Point Cloud를 대상으로 Inlier를 검증하는 과정을
반복적으로 수행한다.


[반복 수행 결과 예시 - 가상의 데이터]

Iteration      검사 결과          Inlier 비율
----------------------------------------------
    1          Edge 검증 실패          -
    2          변환 후보 1            40%
    3          변환 후보 2            60%
    4          Edge 검증 실패          -
    5          변환 후보 3           100%
    6          변환 후보 4            20%
   ...


정해진 반복 횟수 또는 종료 조건에 도달하면
Inlier 개수와 정합 오차 등을 기준으로
가장 적합한 R과 t를 선택한다.


////////////////////////////////////////////////
// ⑦ 전체 Inlier를 이용한 R과 t 재계산

RANSAC에서 선택된 변환은 처음에 무작위로 선택한
대응점 3쌍만을 이용하여 계산되었다.

필요하다면 최종적으로 확보한 Inlier 대응점 전체를
이용하여 R과 t를 다시 계산할 수 있다.

앞서 Plane Segmentation에서 RANSAC으로 확보한
전체 Inlier를 이용하여 PCA로 평면을 다시 추정했던
과정과 유사하다.

Inlier는 허용 오차를 만족하는 R과 t의 모음이 아니라,
특정 R과 t를 적용했을 때 허용 오차를 만족하는 대응점들의 모음
이다.
RANSAC을 여러번 진행하면서 우리가 정한 허용오차에 점들을 최대한 많이
들어오게 하는 R,T를 가장 최적의 점으로 잡는다.
그 R,T를 사용했을때의 허용범위 안에 들어오는 Inlier를 가지고 재계산한다

[최초 대응점 3쌍]

A ↔ Q₃
B ↔ Q₅
C ↔ Q₄

      ↓

Rotation    = Z축 기준 +90°
Translation = (100, 50, 500)


[검증을 통해 확보한 전체 Inlier 5쌍]

A ↔ Q₃
B ↔ Q₅
C ↔ Q₄
D ↔ Q₁
E ↔ Q₂

      ↓

Point-to-Point 기반 Rigid Transformation
      ↓
SVD
      ↓

Rotation    = Z축 기준 +90°
Translation = (100, 50, 500.2)


E에서 발생한 1mm의 측정 오차가 반영되어
Z축 이동량이 500mm에서 500.2mm로 변경되었다.

이번 예제에서는 앞서 전체 대응점을 알고
SVD를 수행했을 때와 동일한 결과를 얻었다.


////////////////////////////////////////////////
// 초기 R₀, t₀ 확보

최종적으로 다음과 같은 초기 변환을 확보하였다.


     ┌            ┐        ┌       ┐
     │ 0  -1   0  │        │  100  │
R₀ = │ 1   0   0  │   t₀ = │   50  │
     │ 0   0   1  │        │ 500.2 │
     └            ┘        └       ┘


[4 × 4 Transformation Matrix]

     ┌                     ┐
     │ 0  -1   0    100    │
     │ 1   0   0     50    │
T₀ = │ 0   0   1    500.2  │
     │ 0   0   0      1    │
     └                     ┘


이렇게 최초의 대응 관계와 R, t를 모르는 상황에서도
FPFH와 RANSAC을 이용하여 초기 변환을 추정할 수 있다.


이후 초기 R₀과 t₀을 이용하여
다음 두 가지 ICP 방식 중 하나를 선택해
정밀 정렬을 진행할 수 있다.


                   초기 R₀, t₀ 확보
                          ↓
                         ICP
              ┌───────────┴───────────┐
              ↓                       ↓
       Point-to-Point ICP      Point-to-Plane ICP
              │                       │
              └───────────┬───────────┘
                          ↓
                    최종 R, t 확보


////////////////////////////////////////////////
// Feature-Based Alignment의 한계

앞서 PCA Alignment에서는 대칭적인 물체의 방향을
구분하기 어렵다는 문제가 존재하였다.

그렇다면 FPFH + RANSAC을 이용하면
이러한 문제를 해결할 수 있을까?


[Source]

C──────────D
│          │
│    E     │
│          │
A──────────B


[+90° 회전]              [-90° 회전]

D──────B                 A──────C
│      │                 │      │
│  E   │                 │  E   │
│      │                 │      │
C──────A                 B──────D


현재 예제에서는 물체의 형상이 완전히 대칭이고
돌출부까지 정중앙에 위치하고 있다.

따라서 두 회전 후보 모두 동일한 좌표 집합을 만들고
동일한 Inlier 개수와 정합 오차를 가질 수 있다.

이러한 경우 FPFH + RANSAC을 사용하더라도
기하학적 정보만으로는 두 방향을 구분할 수 없다.


하지만 부품의 한쪽에만 구멍이 존재한다면 어떨까?


[Source]

C────────────────D
│                │
│       E        │
│   ◎            │
A────────────────B

◎ = 구멍 F


[+90° 회전]              [-90° 회전]

D──────B                 A──────C
│      │                 │      │
│      │                 │ ◎    │
│  E   │                 │  E   │
│    ◎ │                 │      │
│      │                 │      │
C──────A                 B──────D


회전 방향에 따라 구멍의 위치가 달라지게 된다.

구멍 주변은 다른 표면과 구별되는 기하학적 특징을
가지게 되므로 해당 특징을 안정적으로 추출할 수 있다면
올바른 회전 방향을 판단하는 데 활용할 수 있다.


- 구멍 (Hole)
- 홈 (Groove)
- 돌출부 (Protrusion)
- 모서리 (Edge)
- 비대칭 구조 (Asymmetric Structure)


이러한 특징들은 산업용 부품의 초기 자세를
추정하는 데 중요한 정보로 활용될 수 있다.


////////////////////////////////////////////////
// Feature-Based Alignment 전체 과정 정리

[1. FPFH + Feature Matching]

- 각 Point의 Normal Vector를 계산한다.
- 주변 Point의 상대적인 위치 및 Normal Vector의
  관계를 이용하여 기하학적 특징을 추출한다.
- 특징이 비슷한 Point끼리 매칭하여 대응점 후보를 확보한다.


[2. RANSAC]

- 대응점 후보 중 무작위로 3쌍을 선택한다.
- Edge Length Check를 통해 변의 길이가
  허용 범위 이내인지 확인한다.
- SVD(Point-to-Point)를 이용하여 R과 t를 계산한다.
- 계산된 R과 t를 전체 Source에 적용한다.
- Target과의 거리가 허용 오차 이내인 Point를
  Inlier로 판단한다.
- 위 과정을 반복하여 가장 적합한 R과 t를 선택한다.


[3. 초기 R₀과 t₀ 확보]

- 필요하다면 확보한 전체 Inlier 대응점을 이용하여
  R과 t를 다시 계산한다.
- 초기 Rotation Matrix와 Translation Vector를 확보한다.
~~~

<br/>

  - Feature-Based Alignment 와 icp의 계산 차이
~~~text
Feature-Based Alignment와 ICP의 계산 과정이 너무 비슷하다고 생각이 들었음
그런데 하나 큰 차이가 있었다

Feature-Based Alignment는
점3개를 골라 R,T를 추적해서
그 R,T를 전체 Point에 적용했을때 가장 많은 점이 적절한 R,T를 찾는과정이라면

ICP는 이전 계산 결과에서 이어서 계속 R과, T를 보정하면서 진행한다는 점이다
~~~


###### [Initial Alignment](#initial-alignment)
###### [Point Cloud Registration](#point-cloud-registration)


<br/>
<br/>


# ICP (Iterative Closest Point)
  - ICP는 두 Point Cloud 사이에서 대응점 추정과 강체 변환 계산을 반복하여 정합 오차를 줄이는 알고리즘이다.

~~~text
////////////////////////////////////////////////
// ICP (Iterative Closest Point)

Iterative    = 반복적인
Closest      = 가장 가까운
Point        = 점


앞서 Rigid Transformation에서는 Source와 Target의
대응 관계를 이미 알고 있다고 가정하고 R과 t를 계산하였다.

또한 Initial Alignment에서는 대응 관계와 R, t를
모르는 상황에서 최초의 R₀과 t₀을 추정하는 방법을 공부하였다.

하지만 Initial Alignment를 수행하더라도
실제 측정 환경에서는 다음과 같은 문제가 존재할 수 있다.


- 초기 Rotation과 Translation에 오차가 존재한다.
- 잘못된 대응점이 존재할 수 있다.
- 두 Point Cloud의 Point 개수가 다를 수 있다.
- 측정 오차 및 노이즈가 존재한다.
- 물체의 일부가 가려져 있을 수 있다.


따라서 초기 정렬 이후 남아 있는 오차를 줄이기 위해
대응점을 다시 찾고 강체 변환을 계산하는 과정을
반복적으로 수행한다.


////////////////////////////////////////////////
// 지금까지 공부한 내용과의 관계

[Rigid Transformation]

대응 관계를 알고 있는 상황
             ↓
       R과 t 계산


[Initial Alignment]

최초의 대응 관계와 R, t를 모르는 상황
             ↓
       초기 R₀, t₀ 추정


[ICP]

초기 R₀, t₀을 확보한 상황
             ↓
       대응점 재추정
             ↓
       ΔR, Δt 계산
             ↓
       Source 변환
             ↓
       반복 수행
             ↓
       최종 R, t 확보


////////////////////////////////////////////////
// ICP 전체 동작 과정

                Initial Alignment
                        ↓
                 초기 R₀, t₀ 확보
                        ↓
              Source Point Cloud 변환
                        ↓
┌────────────────────── ICP ───────────────────────┐
│                                                 │
│  ┌────────→ ① Correspondence Estimation         │
│  │                 대응점 추정                   │
│  │                     │                        │
│  │                  KD-Tree                     │
│  │            Nearest Neighbor Search           │
│  │                 최근접점 탐색                 │
│  │                     ↓                        │
│  │          ② Correspondence Rejection          │
│  │               잘못된 대응점 제거              │
│  │                     │                        │
│  │             Distance Threshold 등            │
│  │                     ↓                        │
│  │          ③ Transformation Estimation         │
│  │               강체 변환 추정                 │
│  │                     │                        │
│  │          ┌──────────┴──────────┐             │
│  │          ↓                     ↓             │
│  │   Point-to-Point        Point-to-Plane       │
│  │          │                     │             │
│  │    SVD (Kabsch)          Linearization       │
│  │          │               Least Squares       │
│  │          │                     │             │
│  │          └──────────┬──────────┘             │
│  │                     ↓                        │
│  │                 ΔR, Δt 확보                  │
│  │                     ↓                        │
│  │          ④ Transformation Update             │
│  │               변환 적용 및 누적              │
│  │                     │                        │
│  │            Source Point Cloud 변환           │
│  │              Transformation 누적             │
│  │                     ↓                        │
│  │               정합 오차 계산                 │
│  │                     ↓                        │
│  │          ⑤ Convergence Criteria             │
│  │                 수렴 조건 확인               │
│  │                     │                        │
│  └──────── No ── 수렴 조건 만족?                 │
│                        │                        │
│                       Yes                       │
└────────────────────────┼────────────────────────┘
                         ↓
                   최종 R, t 확보
                         ↓
               Registration Evaluation
                    정합 결과 평가


③ Transformation Estimation은 앞서 공부했던
Rigid Transformation을 수행하는 과정이다.

어떤 오차 기준과 강체 변환 추정 방법을 사용하느냐에 따라
Point-to-Point ICP 또는 Point-to-Plane ICP로 구분한다.


////////////////////////////////////////////////
// Source / Target Point Cloud

앞서 사용했던 동일한 데이터를 이용한다.

단위 = mm


[Source Point Cloud]

Point      X      Y      Z
---------------------------
  A        0      0      0
  B       40      0      0
  C        0     20      0
  D       40     20      0
  E       20     10     10


[Target Point Cloud]

Point      X      Y      Z
---------------------------
  Q₁      80     90     500
  Q₂      90     70     511
  Q₃     100     50     500
  Q₄      80     50     500
  Q₅     100     90     500


[XY 평면에서 바라본 모습]

Source                       Target

C────────────D               Q₁─────Q₅
│            │               │      │
│     E      │               │      │
│            │               │  Q₂  │
A────────────B               │      │
                             │      │
                             Q₄─────Q₃


실제 대응 관계는 다음과 같다.


A ↔ Q₃
B ↔ Q₅
C ↔ Q₄
D ↔ Q₁
E ↔ Q₂


하지만 ICP에서는 이러한 대응 관계를 모르는 상태에서
현재 위치를 기준으로 대응점을 추정한다.

이번 예제에서는 Point-to-Point ICP를 이용하여
전체 동작 과정을 확인한다.


////////////////////////////////////////////////
// 초기 R₀과 t₀ 적용

앞서 Feature-Based Alignment에서는
다음과 같은 초기 R₀과 t₀을 확보하였다.


Rotation    = Z축 기준 +90°
Translation = (100, 50, 500.2)


하지만 위 결과는 현재 예제에서 이미 정합이
충분히 이루어진 상태이므로 추가적인 보정량이 거의 없다.

따라서 ICP가 반복적으로 오차를 줄여 나가는 과정을
이해하기 위해 앞서 Point-to-Plane에서 사용했던
오차가 존재하는 초기값을 이용한다.


[Initial Alignment 결과로 가정]

Rotation    = Z축 기준 +90°
Translation = (92, 40, 495)


     ┌            ┐        ┌     ┐
     │ 0  -1   0  │        │  92 │
R₀ = │ 1   0   0  │   t₀ = │  40 │
     │ 0   0   1  │        │ 495 │
     └            ┘        └     ┘


P_current = R₀ × P_source + t₀


[초기 변환 결과]

          변환 전                  변환 후

Point    X    Y    Z            X      Y      Z
------------------------------------------------
 A       0    0    0            92     40     495
 B      40    0    0            92     80     495
 C       0   20    0            72     40     495
 D      40   20    0            72     80     495
 E      20   10   10            82     60     505


[XY 평면에서 바라본 모습]

Y
↑
│
90│          Q₁ ─────────── Q₅
  │          │              │
80│   D ─────────── B       │
  │   │      │      │       │
70│   │      │    Q₂│       │
  │   │      │      │       │
60│   │       E     │       │
  │   │      │      │       │
50│   │      Q₄ ─────────── Q₃
  │   │             │
40│   C ─────────── A
  │
  └────────────────────────────→ X


A ~ E   = Source Point Cloud
Q₁ ~ Q₅ = Target Point Cloud


대략적인 위치와 방향은 정렬되었지만
아직 두 Point Cloud 사이에는 오차가 존재한다.

이러한 상태에서 ICP를 시작한다.


////////////////////////////////////////////////
////////////////////////////////////////////////
// 첫 번째 ICP 반복 (Iteration 1)
////////////////////////////////////////////////
////////////////////////////////////////////////


////////////////////////////////////////////////
// ① Correspondence Estimation (대응점 추정)

Initial Alignment를 통해 Source와 Target이
어느 정도 가까운 위치에 존재하게 되었다.

따라서 각각의 Source Point에서 가장 가까운
Target Point를 찾아 대응점으로 추정한다.

이때 앞서 공부했던 KD-Tree와
Nearest Neighbor Search를 활용할 수 있다.


Target Point Cloud
        ↓
KD-Tree 생성
        ↓
각 Source Point를 Query Point로 사용
        ↓
Nearest Neighbor Search
        ↓
가장 가까운 Target Point 확보
        ↓
대응점 추정


Target Point Cloud는 ICP 과정에서 고정되어 있으므로
일반적으로 KD-Tree를 최초에 한 번 생성한 후
반복적으로 재사용할 수 있다.


////////////////////////////////////////////////
// A Point의 대응점 추정

현재 Source A의 위치는 다음과 같다.


A = (92, 40, 495)


각각의 Target Point와의 유클리드 거리를 계산한다.


Distance = √((x₂-x₁)² + (y₂-y₁)² + (z₂-z₁)²)


[A와 Q₃]

A  = (92, 40, 495)
Q₃ = (100, 50, 500)


Distance = √((100-92)² + (50-40)² + (500-495)²)

         = √(8² + 10² + 5²)

         = √(64 + 100 + 25)

         = √189

         ≈ 13.748mm


[전체 Target Point와의 거리]

Source         Target             Distance
--------------------------------------------
  A       Q₁(80, 90, 500)         51.662mm
  A       Q₂(90, 70, 511)         34.059mm
  A       Q₃(100, 50, 500)        13.748mm   ← 최소
  A       Q₄(80, 50, 500)         16.401mm
  A       Q₅(100, 90, 500)        50.882mm


가장 가까운 Target Point는 Q₃이다.


A ↔ Q₃


////////////////////////////////////////////////
// E Point의 대응점 추정

이번에는 가운데 돌출부에 위치한 E를 확인해 보자.


E = (82, 60, 505)


실제 대응 관계는 E와 Q₂이지만
현재 위치에서 가장 가까운 Target Point가
Q₂인지 확인해야 한다.


[E와 Q₂]

E  = (82, 60, 505)
Q₂ = (90, 70, 511)


Distance = √((90-82)² + (70-60)² + (511-505)²)

         = √(8² + 10² + 6²)

         = √(64 + 100 + 36)

         = √200

         ≈ 14.142mm


[E와 Q₄]

E  = (82, 60, 505)
Q₄ = (80, 50, 500)


Distance = √((80-82)² + (50-60)² + (500-505)²)

         = √((-2)² + (-10)² + (-5)²)

         = √(4 + 100 + 25)

         = √129

         ≈ 11.358mm


[전체 Target Point와의 거리]

Source         Target             Distance
--------------------------------------------
  E       Q₁(80, 90, 500)         30.480mm
  E       Q₂(90, 70, 511)         14.142mm
  E       Q₃(100, 50, 500)        21.190mm
  E       Q₄(80, 50, 500)         11.358mm   ← 최소
  E       Q₅(100, 90, 500)        35.341mm


실제 대응 관계

E ↔ Q₂


현재 Nearest Neighbor Search 결과

E ↔ Q₄


현재 위치에서는 실제 대응점인 Q₂보다
Q₄가 더 가까운 위치에 존재한다.

따라서 잘못된 대응점이 추정된다.


////////////////////////////////////////////////
// 전체 대응점 추정 결과

Source       Target       Distance       실제 대응 관계
------------------------------------------------------
  A     ↔      Q₃         13.748mm          일치
  B     ↔      Q₅         13.748mm          일치
  C     ↔      Q₄         13.748mm          일치
  D     ↔      Q₁         13.748mm          일치
  E     ↔      Q₄         11.358mm          불일치


현재 C와 E는 동일한 Target Point를 선택하였다.


C ──────┐
        ├────→ Q₄
E ──────┘


일반적인 단방향 Nearest Neighbor Search에서는
여러 Source Point가 동일한 Target Point를
대응점으로 선택할 수 있다.

또한 Initial Alignment를 수행하였더라도
초기 정렬 오차로 인해 잘못된 대응점이 발생할 수 있다.


////////////////////////////////////////////////
// ② Correspondence Rejection (잘못된 대응점 제거)

Nearest Neighbor Search를 통해 확보한 대응점 중에서
신뢰하기 어려운 대응점을 제거하는 과정이다.


대표적인 방법은 다음과 같다.


[Distance Threshold]

두 Point 사이의 거리가 일정 기준을 초과하면
해당 대응점을 제거한다.


[Normal Angle Threshold]

두 Point의 Normal Vector 사이의 각도가
설정한 기준을 초과하면 해당 대응점을 제거한다.


[Reciprocal Correspondence]

Source에서 Target으로 최근접점을 탐색하고
Target에서 Source로도 최근접점을 탐색한다.

양방향에서 서로를 최근접점으로 선택한 경우만 유지한다.


Source A ───────→ Target Q₃
         ←───────

→ 대응점 유지


Source A ───────→ Target Q₃
Source B ←─────── Target Q₃

→ A와 Q₃의 대응 관계 제거


[Trimmed ICP]

전체 대응점 중에서 오차가 작은 대응점들을
일정 비율만큼 선택하여 강체 변환을 계산한다.


////////////////////////////////////////////////
// Distance Threshold를 이용한 대응점 제거

이번 예제에서는 가장 간단한 방법인
Distance Threshold를 이용한다.

다른 대응점 제거 방법은 추가로 적용하지 않는다.


Distance Threshold = 15mm로 가정한다.


Source       Target       Distance       결과
------------------------------------------------
  A     ↔      Q₃         13.748mm       통과
  B     ↔      Q₅         13.748mm       통과
  C     ↔      Q₄         13.748mm       통과
  D     ↔      Q₁         13.748mm       통과
  E     ↔      Q₄         11.358mm       통과


모든 대응점이 허용 거리 이내에 존재한다.

하지만 E와 Q₄는 실제로 잘못된 대응 관계이다.

심지어 현재 다섯 개의 대응점 중에서
가장 짧은 거리를 가지고 있다.


따라서 Distance Threshold를 만족한다고 하여
올바른 대응 관계가 보장되는 것은 아니다.


앞서 RANSAC 예제에서 사용했던 1.5mm를
현재 초기 정렬 상태에 그대로 적용한다면
모든 대응점이 제거된다.

따라서 Distance Threshold는 초기 정렬 오차,
Point Cloud의 해상도 및 측정 오차 등을 고려하여 설정한다.

필요에 따라 정렬이 진행되면서 허용 거리를
점진적으로 줄이는 방법도 사용할 수 있다.


이번에는 잘못된 대응 관계가 ICP 반복 과정에서
어떻게 변경되는지 확인하기 위해 그대로 진행한다.


////////////////////////////////////////////////
// ③ Transformation Estimation (강체 변환 추정)

Correspondence Estimation과 Correspondence Rejection을
수행하여 다음과 같은 대응점을 확보하였다.


        현재 Source                  Target

A     (92, 40, 495)       ↔      Q₃(100, 50, 500)
B     (92, 80, 495)       ↔      Q₅(100, 90, 500)
C     (72, 40, 495)       ↔      Q₄(80, 50, 500)
D     (72, 80, 495)       ↔      Q₁(80, 90, 500)
E     (82, 60, 505)       ↔      Q₄(80, 50, 500)
                                          ↑
                                    잘못된 대응점


이제 확보한 대응점을 이용하여
앞서 공부했던 Rigid Transformation을 수행한다.


            대응점 확보
                 ↓
       Rigid Transformation
                 │
       ┌─────────┴─────────┐
       ↓                   ↓
 Point-to-Point      Point-to-Plane
       │                   │
      SVD            Linearization
       │             Least Squares
       │                   │
       └─────────┬─────────┘
                 ↓
             ΔR, Δt 확보


[Point-to-Point]

점과 점 사이의 거리 제곱합을 최소화한다.


Centroid 계산
      ↓
Centering
      ↓
Cross-Covariance Matrix 계산
      ↓
SVD
      ↓
Reflection 보정
      ↓
ΔR, Δt 확보


[Point-to-Plane]

점과 Target 접평면 사이의 수직 거리 제곱합을 최소화한다.


Target Normal Vector 확보
      ↓
Point-to-Plane Error 구성
      ↓
Linearization
      ↓
Least Squares
      ↓
ΔR, Δt 확보


각각의 상세한 계산 과정은 앞서 Rigid Transformation에서
공부하였으므로 생략한다.


이번 예제에서는 Point-to-Point 방식을 이용하여
현재 대응점 5쌍에 대한 강체 변환을 계산한다.


////////////////////////////////////////////////
// R₀, t₀과 ΔR, Δt의 차이

[R₀, t₀]

Initial Alignment에서 확보한
최초의 Rotation과 Translation


[ΔR, Δt]

현재 Source 위치에서 추가적으로 적용해야 하는
Rotation과 Translation의 보정량


[R, t]

원본 Source Point Cloud에서 현재 위치까지의
누적 Rotation과 Translation


                 원본 Source
                      ↓
                   R₀, t₀
                      ↓
                 초기 정렬 상태
                      ↓
                  ΔR₁, Δt₁
                      ↓
                첫 번째 보정 상태
                      ↓
                  ΔR₂, Δt₂
                      ↓
                두 번째 보정 상태
                      ↓
                     ...
                      ↓
                  최종 정렬 상태


ICP에서는 현재 변환된 Source와 Target의 대응점을
이용하여 추가적인 보정량 ΔR과 Δt를 계산한다.


////////////////////////////////////////////////
// ④ Transformation Update (변환 적용 및 누적)

앞서 계산한 ΔR과 Δt를 현재 Source 전체에 적용한다.


P_new = ΔR × P_current + Δt


현재 잘못된 대응 관계가 하나 포함되어 있기 때문에
첫 번째 강체 변환만으로는 완벽하게 정렬되지 않는다.

이번 예제의 실제 좌표를 이용하여 SVD를 수행하면
약 12.61°의 추가적인 회전이 발생한다.

초기 Rotation이 이미 올바른 상태였더라도
잘못된 대응점에 의해 일시적으로 회전 오차가 발생할 수 있다.


[첫 번째 ICP 반복 결과]

           초기 정렬 상태                첫 번째 보정 후

Point      X     Y     Z             X        Y        Z
-------------------------------------------------------------
 A        92    40    495           98.507   46.257   498.048
 B        92    80    495           97.887   86.061   501.952
 C        72    40    495           78.891   46.334   494.145
 D        72    80    495           78.272   86.138   498.048
 E        82    60    505           86.443   65.210   507.807


////////////////////////////////////////////////
// Transformation Accumulation (변환 누적)

ICP에서는 각 반복에서 계산한 ΔR과 Δt를
현재 Source에 적용하는 것과 함께 누적해야 한다.

최종적으로 우리가 구하고자 하는 것은
원본 Source를 Target에 정렬하는 R과 t이기 때문이다.


[최초 변환]

P_current = R₀ × P_source + t₀


[첫 번째 추가 변환]

P_new = ΔR₁ × P_current + Δt₁


P_current를 대입하면


P_new = ΔR₁ × (R₀ × P_source + t₀) + Δt₁

      = ΔR₁ × R₀ × P_source + ΔR₁ × t₀ + Δt₁


다음과 같은 형태로 정리할 수 있다.


P_new = R₁ × P_source + t₁


따라서


R₁ = ΔR₁ × R₀

t₁ = ΔR₁ × t₀ + Δt₁


일반화하면 다음과 같다.


R_new = ΔR × R_current

t_new = ΔR × t_current + Δt


이때 Translation은 단순히 이전 이동량에
새로운 이동량을 더하는 방식으로 계산할 수 없다.

이전 이동량 역시 새로운 Rotation의 영향을 받기 때문이다.


////////////////////////////////////////////////
// Transformation Matrix를 이용한 변환 누적

4 × 4 Transformation Matrix를 사용하면
Rotation과 Translation을 한 번에 누적할 수 있다.


      ┌                 ┐
      │                 │
      │      R       t  │
T  =  │                 │
      │  0   0   0   1  │
      └                 ┘


      ┌                 ┐
      │                 │
      │     ΔR      Δt  │
ΔT =  │                 │
      │  0   0   0   1  │
      └                 ┘


T_new = ΔT × T_current


[첫 번째 반복]

T₁ = ΔT₁ × T₀


[두 번째 반복]

T₂ = ΔT₂ × T₁

   = ΔT₂ × ΔT₁ × T₀


[세 번째 반복]

T₃ = ΔT₃ × T₂

   = ΔT₃ × ΔT₂ × ΔT₁ × T₀


[최종 누적 변환]

T_final = ΔTₙ × ... × ΔT₂ × ΔT₁ × T₀


최종적으로 원본 Source Point Cloud에
T_final을 한 번 적용하면 최종 정렬 위치를 얻을 수 있다.

위 식은 Point를 열벡터로 표현하는 방식을 기준으로 한다.


////////////////////////////////////////////////
// Error Calculation (정합 오차 계산)

Source Point Cloud를 변환한 후
현재 정렬 상태가 얼마나 개선되었는지 확인한다.

대표적으로 RMSE(Root Mean Square Error)를 사용할 수 있다.


RMSE = √((d₁² + d₂² + ... + dₙ²) / N)


dᵢ = 각 대응점 사이의 거리
N  = 오차 계산에 사용한 대응점 개수


이번 예제에서는 각 정렬 상태에서 최근접점을 다시 찾고
허용 거리 이내의 대응점으로 RMSE를 계산한다.


[초기 정렬 상태]

RMSE ≈ 13.304mm


[첫 번째 ICP 반복 후]

RMSE ≈ 5.662mm


정합 오차가 감소하였지만
여전히 추가적인 보정이 필요한 상태이다.


////////////////////////////////////////////////
// ⑤ Convergence Criteria (수렴 조건 확인)

현재 정렬 결과를 확인하여
ICP를 계속 반복할 것인지 종료할 것인지 판단한다.


대표적인 종료 조건은 다음과 같다.


① Rotation 변화량

추가적인 회전 보정량이 설정한 기준보다 작아진 경우


② Translation 변화량

추가적인 이동 보정량이 설정한 기준보다 작아진 경우


③ Error 변화량

이전 반복과 현재 반복의 정합 오차 차이가
설정한 기준보다 작아진 경우


④ Maximum Iteration

미리 설정한 최대 반복 횟수에 도달한 경우


최대 반복 횟수에 도달하는 것은 계산을 종료하기 위한
조건이며 올바른 위치에 수렴했음을 보장하지는 않는다.


[현재 상태]

초기 RMSE          = 13.304mm
첫 번째 보정 RMSE  =  5.662mm

RMSE 변화량        =  7.642mm


아직 수렴 조건을 만족하지 않았다고 가정한다.


첫 번째 ICP 반복 완료
        ↓
수렴 조건 만족?
        ↓
       No
        ↓
① Correspondence Estimation으로 돌아간다.


여기서 중요한 부분은 이전에 사용했던 대응점을
그대로 유지하지 않고 새롭게 추정한다는 것이다.

Source Point Cloud의 위치가 변경되었기 때문이다.


////////////////////////////////////////////////
////////////////////////////////////////////////
// 두 번째 ICP 반복 (Iteration 2)
////////////////////////////////////////////////
////////////////////////////////////////////////


////////////////////////////////////////////////
// ① Correspondence Estimation (대응점 재추정)

첫 번째 반복에서 Source Point Cloud의 위치가
변경되었으므로 Nearest Neighbor Search를 다시 수행한다.


앞서 잘못된 대응점이 선택되었던 E를 확인해 보자.


[초기 위치]

E = (82, 60, 505)


[첫 번째 ICP 보정 이후]

E = (86.443, 65.210, 507.807)


E의 위치가 변경되었으므로
각 Target Point까지의 거리도 변경되었다.


[E와 Q₂]

E  = (86.443, 65.210, 507.807)
Q₂ = (90, 70, 511)


Distance = √((90-86.443)²
            + (70-65.210)²
            + (511-507.807)²)

         ≈ 6.767mm


[E와 Q₄]

E  = (86.443, 65.210, 507.807)
Q₄ = (80, 50, 500)


Distance = √((80-86.443)²
            + (50-65.210)²
            + (500-507.807)²)

         ≈ 18.271mm


[첫 번째 탐색과 두 번째 탐색 비교]

대응점          최초 탐색       첫 번째 보정 후 재탐색
------------------------------------------------------
E ↔ Q₂          14.142mm             6.767mm
E ↔ Q₄          11.358mm            18.271mm


[첫 번째 대응점 추정]

E ─────────→ Q₄    잘못된 대응점


[두 번째 대응점 추정]

E ─────────→ Q₂    올바른 대응점


첫 번째 강체 변환을 통해 Source의 위치가 변경되면서
기존에 잘못 추정되었던 대응 관계가 올바르게 변경되었다.


////////////////////////////////////////////////
// 두 번째 전체 대응점 추정 결과

Source       Target       Distance       실제 대응 관계
------------------------------------------------------
  A     ↔      Q₃          4.478mm          일치
  B     ↔      Q₅          4.878mm          일치
  C     ↔      Q₄          6.997mm          일치
  D     ↔      Q₁          4.659mm          일치
  E     ↔      Q₂          6.767mm          일치


[첫 번째 대응점]               [두 번째 대응점]

A ↔ Q₃                         A ↔ Q₃
B ↔ Q₅                         B ↔ Q₅
C ↔ Q₄                         C ↔ Q₄
D ↔ Q₁                         D ↔ Q₁
E ↔ Q₄                         E ↔ Q₂
     ↑                              ↑
잘못된 대응점                  올바른 대응점


이제 다섯 개의 Point 모두 올바른 대응 관계를 가지게 되었다.


////////////////////////////////////////////////
// ② Correspondence Rejection

Distance Threshold = 15mm


A ↔ Q₃      4.478mm    → 통과
B ↔ Q₅      4.878mm    → 통과
C ↔ Q₄      6.997mm    → 통과
D ↔ Q₁      4.659mm    → 통과
E ↔ Q₂      6.767mm    → 통과


모든 대응점이 허용 거리 이내에 존재하므로
전체 대응점을 이용하여 강체 변환을 계산한다.


////////////////////////////////////////////////
// ③ Transformation Estimation

새롭게 확보한 대응점 5쌍을 이용하여
다시 한번 Rigid Transformation을 수행한다.


A ↔ Q₃
B ↔ Q₅
C ↔ Q₄
D ↔ Q₁
E ↔ Q₂
    ↓
Point-to-Point 기반 Rigid Transformation
    ↓
SVD
    ↓
새로운 ΔR₂, Δt₂ 확보


이번에는 올바른 대응점을 이용하여 계산하기 때문에
첫 번째 반복에서 발생했던 회전 오차도 보정된다.


////////////////////////////////////////////////
// ④ Transformation Update

P_new = ΔR₂ × P_current + Δt₂


[Transformation 누적]

R₂ = ΔR₂ × R₁

t₂ = ΔR₂ × t₁ + Δt₂


또는


T₂ = ΔT₂ × T₁

   = ΔT₂ × ΔT₁ × T₀


[두 번째 ICP 반복 결과]

         변환된 Source              Target

Point    X     Y      Z           X     Y     Z
--------------------------------------------------
 A      100    50    500.2       100    50   500
 B      100    90    500.2       100    90   500
 C       80    50    500.2        80    50   500
 D       80    90    500.2        80    90   500
 E       90    70    510.2        90    70   511


[현재 누적 변환]

Rotation    = Z축 기준 +90°
Translation = (100, 50, 500.2)


     ┌            ┐        ┌       ┐
     │ 0  -1   0  │        │  100  │
R₂ = │ 1   0   0  │   t₂ = │   50  │
     │ 0   0   1  │        │ 500.2 │
     └            ┘        └       ┘


앞서 Rigid Transformation에서 전체 대응 관계를
이미 알고 있다고 가정하고 SVD를 수행했을 때와
동일한 결과를 얻었다.


////////////////////////////////////////////////
// 정합 오차 계산

각각의 대응점 사이의 거리를 계산한다.


A ↔ Q₃ = 0.2mm
B ↔ Q₅ = 0.2mm
C ↔ Q₄ = 0.2mm
D ↔ Q₁ = 0.2mm
E ↔ Q₂ = 0.8mm


RMSE = √((0.2² + 0.2² + 0.2² + 0.2² + 0.8²) / 5)

     = √((0.04 + 0.04 + 0.04 + 0.04 + 0.64) / 5)

     = √(0.8 / 5)

     = √0.16

     = 0.4mm


////////////////////////////////////////////////
// ⑤ Convergence Criteria

첫 번째 보정 RMSE = 5.662mm
두 번째 보정 RMSE = 0.400mm

RMSE 변화량       = 5.262mm


현재 정합 오차는 매우 작아졌지만
이전 반복에 비해 오차 변화량이 여전히 크다.

이번에는 오차 변화량과 추가적인 보정량을 확인하기 위해
한 번 더 ICP를 수행한다.


////////////////////////////////////////////////
////////////////////////////////////////////////
// 세 번째 ICP 반복 (Iteration 3)
////////////////////////////////////////////////
////////////////////////////////////////////////


////////////////////////////////////////////////
// ① Correspondence Estimation

현재 Source의 위치를 기준으로 대응점을 다시 추정한다.


Source       Target       Distance
-----------------------------------
  A     ↔      Q₃          0.2mm
  B     ↔      Q₅          0.2mm
  C     ↔      Q₄          0.2mm
  D     ↔      Q₁          0.2mm
  E     ↔      Q₂          0.8mm


두 번째 반복에서 사용했던 대응 관계와 동일하다.


////////////////////////////////////////////////
// ② Correspondence Rejection

Distance Threshold = 15mm

모든 대응점이 허용 거리 이내에 존재한다.


////////////////////////////////////////////////
// ③ Transformation Estimation

현재 대응점 5쌍을 이용하여
다시 SVD 기반 강체 변환을 계산한다.

이미 현재 대응 관계에서 점 사이 거리 제곱합이
최소화된 상태이므로 추가적인 회전과 이동이 거의 발생하지 않는다.


      ┌           ┐         ┌   ┐
      │ 1   0   0 │         │ 0 │
ΔR₃ ≈ │ 0   1   0 │   Δt₃ ≈ │ 0 │
      │ 0   0   1 │         │ 0 │
      └           ┘         └   ┘


ΔR₃ ≈ I

Δt₃ ≈ (0, 0, 0)


추가적인 Rotation ≈ 0°

추가적인 Translation ≈ 0mm


////////////////////////////////////////////////
// ④ Transformation Update

P_new = ΔR₃ × P_current + Δt₃

      ≈ I × P_current + (0, 0, 0)

      ≈ P_current


추가적인 변환을 적용하더라도
Source Point Cloud의 위치가 거의 변경되지 않는다.


T₃ = ΔT₃ × T₂

   ≈ T₂


////////////////////////////////////////////////
// ⑤ Convergence Criteria

두 번째 보정 RMSE = 0.400mm
세 번째 보정 RMSE = 0.400mm


RMSE 변화량 = |0.400 - 0.400|

            = 0mm


추가적인 Rotation 변화량    ≈ 0°
추가적인 Translation 변화량 ≈ 0mm
정합 오차 변화량            ≈ 0mm


수렴 조건을 만족하였으므로 ICP를 종료한다.


////////////////////////////////////////////////
// 최종 R과 t 확보

Rotation    = Z축 기준 +90°
Translation = (100, 50, 500.2)


    ┌            ┐        ┌       ┐
    │ 0  -1   0  │        │  100  │
R = │ 1   0   0  │    t = │   50  │
    │ 0   0   1  │        │ 500.2 │
    └            ┘        └       ┘


[최종 Transformation Matrix]

          ┌                     ┐
          │ 0  -1   0    100    │
          │ 1   0   0     50    │
T_final = │ 0   0   1    500.2  │
          │ 0   0   0      1    │
          └                     ┘


P_final = R × P_source + t


이제 원본 CAD 모델의 모든 Point에 해당 변환을 적용하면
측정된 Target Point Cloud의 위치와 방향으로 정렬할 수 있다.


////////////////////////////////////////////////
// 전체 ICP 반복 결과 비교

각 정렬 상태에서 최근접점을 다시 찾은 후
계산한 RMSE를 비교한다.


구분                E의 최근접점       RMSE
-----------------------------------------------
초기 정렬                Q₄          13.304mm
첫 번째 보정 후           Q₂           5.662mm
두 번째 보정 후           Q₂           0.400mm
세 번째 보정 후           Q₂           0.400mm


[정합 오차 변화]

13.304mm  ███████████████████████████
          ↓
 5.662mm  ███████████
          ↓
 0.400mm  █
          ↓
 0.400mm  █

          수렴


[회전 및 이동 변화]

초기 정렬

Rotation    = Z축 기준 +90°
Translation = (92, 40, 495)

                 ↓

ICP 반복 수행

                 ↓

최종 정렬

Rotation    = Z축 기준 +90°
Translation = (100, 50, 500.2)


측정 오차가 존재하거나 두 Point Cloud의 형상이
완벽하게 일치하지 않는 경우에는 최종 오차가
0이 되지 않더라도 정상적으로 수렴할 수 있다.


////////////////////////////////////////////////
// ICP가 반복적으로 수행되어야 하는 이유

앞서 Rigid Transformation에서는 대응 관계를
이미 알고 있다고 가정하였다.


[Rigid Transformation]

올바른 대응점 확보
        ↓
Rigid Transformation 계산
        ↓
R, t 확보


하지만 ICP에서는 현재 Source의 위치를 기준으로
대응점을 추정하기 때문에 잘못된 대응점이 존재할 수 있다.


[ICP]

현재 위치에서 대응점 추정
        ↓
잘못된 대응점이 일부 존재
        ↓
Rigid Transformation 계산
        ↓
Source Point Cloud 변환
        ↓
Source의 위치 변경
        ↓
대응점 재추정
        ↓
기존에 잘못 추정된 대응 관계가 변경될 수 있음
        ↓
새로운 대응점으로 Rigid Transformation 계산
        ↓
반복 수행


이번 예제에서는 다음과 같은 변화가 발생하였다.


[첫 번째 대응점 추정]

E ↔ Q₄

Distance = 11.358mm

잘못된 대응 관계

        ↓

Rigid Transformation을 이용하여 Source 전체 변환

        ↓

[두 번째 대응점 추정]

E ↔ Q₂

Distance = 6.767mm

올바른 대응 관계

        ↓

새로운 대응점으로 Rigid Transformation 계산

        ↓

[최종 정렬]

E ↔ Q₂

Distance = 0.8mm


이렇게 Source의 위치가 변경되면
가장 가까운 Target Point 역시 변경될 수 있다.

따라서 대응점 추정과 강체 변환 계산을
반복적으로 수행하는 것이 ICP의 핵심이다.


////////////////////////////////////////////////
// Local Minimum (지역 최솟값)

ICP를 반복적으로 수행한다고 해서
항상 올바른 정렬 결과를 얻을 수 있는 것은 아니다.


이번 예제에서는 최초 대응점 5쌍 중에서
4쌍이 올바른 대응 관계를 가지고 있었다.

따라서 첫 번째 강체 변환을 통해 전체적인 정합 상태가
개선되었고 잘못된 대응점도 올바르게 변경될 수 있었다.


하지만 초기 위치가 지나치게 멀리 떨어져 있거나
초기 회전 방향이 크게 잘못되어 있다면 어떨까?


잘못된 초기 정렬
        ↓
잘못된 대응점 추정
        ↓
잘못된 Rigid Transformation 계산
        ↓
잘못된 위치로 Source 이동
        ↓
잘못된 대응 관계가 계속 유지됨
        ↓
추가적인 회전 및 이동 보정량 감소
        ↓
잘못된 위치에서 수렴


이와 같이 전체적으로 더 작은 오차를 가지는
정렬 상태가 존재하더라도 현재 위치 주변에서
오차가 더 이상 감소하지 않는 상태에 도달할 수 있다.

이를 Local Minimum(지역 최솟값)이라고 한다.


[Local Minimum과 Global Minimum]

Error
  ↑
  │
  │ ＼                ／＼
  │   ＼            ／    ＼
  │     ＼＿＿＿＿／        ＼              ／
  │          ●                ＼          ／
  │     Local Minimum          ＼＿＿＿＿／
  │                                  ●
  │                           Global Minimum
  │
  └────────────────────────────────────────→ Pose


Local Minimum
  - 현재 위치 주변에서 오차가 최소인 상태

Global Minimum
  - 전체 탐색 범위에서 오차가 최소인 상태


ICP는 초기 위치에 영향을 받는 Local Registration 방법이다.

따라서 적절한 Initial Alignment를 수행하는 것이 중요하다.

또한 대칭적인 물체는 서로 다른 자세에서 동일한 최소 오차를
가질 수도 있으므로 오차가 작다는 사실만으로 실제 물체의
방향이 올바르다고 판단할 수는 없다.


////////////////////////////////////////////////
// ICP 전체 과정 정리

[1. 초기 변환 적용]

- Initial Alignment를 통해 확보한 R₀과 t₀을
  Source Point Cloud에 적용한다.


[2. Correspondence Estimation]

- Target Point Cloud를 이용하여 KD-Tree를 생성한다.
- 각 Source Point에서 가장 가까운 Target Point를 찾는다.
- 현재 위치를 기준으로 대응점을 추정한다.


[3. Correspondence Rejection]

- Distance Threshold 등을 이용하여
  신뢰하기 어려운 대응점을 제거한다.


[4. Transformation Estimation]

- 확보한 대응 관계를 이용하여 강체 변환을 계산한다.
- Point-to-Point 또는 Point-to-Plane 방식을 사용한다.
- 현재 위치에서 추가적으로 적용할 ΔR과 Δt를 확보한다.


[5. Transformation Update]

- 계산된 ΔR과 Δt를 현재 Source 전체에 적용한다.
- 이전까지의 Transformation에 새로운 변환을 누적한다.


P_new = ΔR × P_current + Δt

R_new = ΔR × R_current

t_new = ΔR × t_current + Δt

T_new = ΔT × T_current


[6. Convergence Criteria]

- 회전 및 이동 변화량을 확인한다.
- 정합 오차의 변화량을 확인한다.
- 최대 반복 횟수를 확인한다.
- 종료 조건을 만족하지 않으면 대응점 추정부터 반복한다.


[7. 최종 R과 t 확보]

- 누적된 최종 Transformation Matrix를 확보한다.
- Registration Evaluation을 통해 정합 결과를 평가한다.


////////////////////////////////////////////////
// 마지막으로 전체 과정 확인

                   Initial Alignment
                          ↓
                    초기 R₀, t₀ 확보
                          ↓
                  Source 초기 변환
                          ↓
             ┌────────── ICP ──────────┐
             │                         │
             │    ┌──→ 대응점 추정      │
             │    │         ↓          │
             │    │   잘못된 대응점 제거 │
             │    │         ↓          │
             │    │    강체 변환 계산   │
             │    │         ↓          │
             │    │      ΔR, Δt        │
             │    │         ↓          │
             │    │     Source 변환     │
             │    │         ↓          │
             │    │      변환 누적      │
             │    │         ↓          │
             │    │      오차 계산      │
             │    │         ↓          │
             │    └─ No ─ 수렴 조건?    │
             │              │          │
             │             Yes         │
             └──────────────┼──────────┘
                            ↓
                      최종 R, t 확보
                            ↓
                  Registration Evaluation
                            │
                    ├── Fitness
                    ├── RMSE
                    └── 정합 성공 여부 판단
~~~

###### [ICP (Iterative Closest Point)](#icp-iterative-closest-point)
###### [Point Cloud Registration](#point-cloud-registration)

<br/>
<br/>

# Registration Evaluation
  - ICP가 수렴하였더라도 Local Minimum 등의 문제로 인해 잘못된 위치에서 정합이 종료될 수 있다.
  - 따라서 최종 정합 결과를 평가하는 과정이 필요하다.
  - 대표적인 평가 지표로 Fitness와 RMSE가 있다.

~~~text
////////////////////////////////////////////////
// 최종 ICP 정합 결과

앞서 ICP에서 확보한 최종 정합 결과를 이용한다.

Distance Threshold = 1.5mm로 가정한다.


Source    Target    Distance      판단
-----------------------------------------
  A    ↔    Q₃       0.2mm       Inlier
  B    ↔    Q₅       0.2mm       Inlier
  C    ↔    Q₄       0.2mm       Inlier
  D    ↔    Q₁       0.2mm       Inlier
  E    ↔    Q₂       0.8mm       Inlier


////////////////////////////////////////////////
// Fitness (정합된 Point의 비율)

전체 Source Point 중에서 허용 거리 이내에
위치하는 Point의 비율을 의미한다.


                Inlier 개수
Fitness = ─────────────────────────
           전체 Source Point 개수

        = 5 / 5

        = 1.0 (100%)


1에 가까울수록 많은 Point가 정합되었음을 의미한다.


////////////////////////////////////////////////
// Inlier RMSE (Root Mean Square Error)

Inlier로 판단된 대응점 사이의 정합 오차를 나타낸다.


RMSE = √((d₁² + d₂² + ... + dₙ²) / N)

dᵢ = 각 Inlier 대응점 사이의 거리
N  = Inlier 개수


RMSE = √((0.2² + 0.2² + 0.2² + 0.2² + 0.8²) / 5)

     = √(0.8 / 5)

     = √0.16

     = 0.4mm


0에 가까울수록 정합 오차가 작음을 의미한다.


////////////////////////////////////////////////
// Fitness와 RMSE를 함께 확인해야 하는 이유

동일한 정합 결과에서 Distance Threshold를 변경해 보자.


Distance Threshold    Inlier    Fitness    RMSE
------------------------------------------------
      1.5mm             5개       100%     0.4mm
      0.5mm             4개        80%     0.2mm


허용 거리를 0.5mm로 변경하면 오차가 큰 E가
Outlier로 제외되면서 RMSE가 감소한다.

실제 정합 상태는 동일하지만 평가 결과가 달라진다.

따라서 동일한 평가 조건에서 Fitness와 RMSE를
함께 확인해야 한다.


////////////////////////////////////////////////
// 정합 성공 여부 판단

시스템에서 요구하는 정밀도에 따라 평가 기준을 설정한다.


[평가 기준 예시]

Distance Threshold = 1.5mm
Minimum Fitness    = 90%
Maximum RMSE       = 0.5mm


[평가 결과]

Fitness = 100% ≥ 90%       → PASS
RMSE    = 0.4mm ≤ 0.5mm    → PASS

→ 정합 수치 기준 통과


단, 대칭적인 물체는 서로 다른 자세에서도
동일한 Fitness와 RMSE를 가질 수 있으므로
필요에 따라 추가적인 자세 검증을 수행한다.


////////////////////////////////////////////////
// Open3D와 PCL의 차이

위에서 설명한 Fitness는 Open3D의 정의를 기준으로 한다.


Open3D fitness
  - Inlier 개수 / 전체 Source Point 개수
  - 높을수록 좋다.


PCL getFitnessScore()
  - 대응점 사이 거리의 제곱평균(MSE)
  - 낮을수록 좋다.


동일한 대응점 5쌍을 이용한 계산 결과

Open3D fitness          = 1.0
Open3D inlier_rmse      = 0.4mm
PCL getFitnessScore()   = 0.16mm²
~~~

###### [Registration Evaluation](#registration-evaluation)
###### [Point Cloud Registration](#point-cloud-registration)





