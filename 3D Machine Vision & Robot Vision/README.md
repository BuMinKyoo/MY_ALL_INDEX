<br/>

###### Top

- [Camera Calibration](#camera-calibration)
- [Zhang's Calibration](#zhangs-calibration)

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

    ↓


    ↓
회전 행렬의 두 가지 성질 활용
  1. 두 축은 서로 직교한다.
  2. 두 축의 길이는 동일하다.
    ↓
각 H에서 두 개의 제약식 확보
    ↓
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
###### [Top](#top)






