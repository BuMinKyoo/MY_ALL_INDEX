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









