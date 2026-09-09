# 졸음운전 방지를 위한 감지 및 경보 시스템

> Detection and Warning System to Prevent Drowsy Driving

Jetson Nano와 카메라를 이용해 운전자의 얼굴과 졸음 상태를 실시간으로 분석하고, GPS 운행 정보와 감지 이력을 Django 서버에 저장하여 안드로이드 앱에서 확인할 수 있도록 설계한 한국공학대학교 졸업작품입니다.

## 프로젝트 소개

졸음운전은 운전자가 위험을 인지하거나 대응하기 전에 사고로 이어질 수 있습니다. 본 프로젝트는 차량 내부에서 운전자의 상태를 즉시 분석하는 엣지 AI 장치와 원격 모니터링 시스템을 결합하여 다음 문제를 해결하는 것을 목표로 합니다.

- 눈 감김과 하품을 분석한 졸음운전 감지
- 졸음 감지 시 운전자에게 즉각적인 경보 제공
- 얼굴 인식을 통한 등록 운전자 확인
- 비인가 운전자 감지 및 사진 전송
- 차량의 현재 위치와 운행경로 기록
- 모바일 앱을 통한 운행 및 졸음 이력 확인

## 시스템 구성

```mermaid
flowchart LR
    Camera[차량 내부 카메라] --> Jetson[Jetson Nano]
    GPS[GPS 모듈] --> Jetson

    Jetson --> Face[운전자 얼굴 인증]
    Jetson --> Drowsy[졸음 상태 분석]
    Jetson --> Route[위치 및 운행경로 수집]

    Drowsy --> Alarm[차량 내 경보]
    Face -->|비인가자 사진| Server[Django 서버]
    Drowsy -->|졸음 이벤트| Server
    Route -->|현재 위치와 운행기록| Server

    Android[안드로이드 앱] <-->|REST API / JWT| Server
    Server --> DB[(사용자 및 운행 데이터)]
    Server -->|알림| Android
```

### Jetson Nano

차량에 설치되는 엣지 컴퓨팅 장치입니다. 차량 내부에서 카메라 영상을 분석하여 빠르게 운전자의 상태를 판단합니다.

- YOLO 모델을 사용한 눈과 입 상태 분류
- KNN 기반 등록 운전자 얼굴 인식
- 비인가자 감지 시 이미지 생성
- GPS 모듈의 NMEA 데이터 수신 및 좌표 변환
- 현재 위치와 운행경로를 Django 서버로 전송

### 안드로이드 앱

운전자 또는 보호자가 차량 상태와 기록을 확인하기 위한 클라이언트입니다. 이 저장소에는 안드로이드 소스가 포함되어 있지 않으며, 서버 API를 기준으로 다음 기능과의 연동을 의도했습니다.

- 회원가입 및 로그인
- 등록 운전자 얼굴 이미지 관리
- 차량의 현재 위치 확인
- 운행 목록과 상세 이동경로 조회
- 졸음 발생 시간과 위치 조회
- 비인가 운전자 이미지 및 알림 확인

### Django 서버

Jetson Nano와 안드로이드 앱 사이에서 데이터를 저장하고 전달하는 중앙 서버입니다.

- 사용자 계정 및 JWT 인증
- 실시간 GPS 좌표 저장·조회
- 운행 시작/종료 정보 및 경로 파일 관리
- 졸음 감지 이력 관리
- 등록 운전자 및 비인가자 이미지 관리
- 모바일 알림 토큰 관리

## 주요 기능

### 1. 운전자 얼굴 인증

카메라에서 얼굴이 감지되면 사전에 학습한 KNN 모델을 통해 등록 운전자인지 확인합니다.

- 등록된 운전자: 졸음 감지 프로세스 시작
- 등록되지 않은 운전자: 최대 3회 재확인
- 비인가 상태가 계속되면 촬영 이미지와 알림을 서버로 전송

### 2. 졸음 상태 감지

YOLO 모델이 영상 프레임에서 다음 네 가지 상태를 분류합니다.

| 클래스 | 감지 상태 |
| --- | --- |
| 0 | 눈 감음 |
| 1 | 눈 뜸 |
| 2 | 입 닫음 |
| 3 | 입 벌림 |

연속 프레임의 상태를 누적하여 눈 감김 또는 하품이 일정 시간 지속되면 졸음으로 판단합니다. 현재 코드에 설정된 기준은 다음과 같습니다.

- 눈 감김: 약 2초 이상
- 입 벌림: 약 5초 이상

### 3. GPS 및 운행경로 기록

GPS 모듈을 통해 수신한 GPRMC/GNRMC 데이터를 파싱하여 위도와 경도를 계산합니다.

- 서버의 현재 위치를 지속적으로 갱신
- 약 10초 간격으로 시간과 좌표를 JSON 파일에 기록
- 운행 시작·종료 시간과 좌표 저장
- 운행 종료 시 전체 경로 파일을 서버에 업로드

### 4. 운행 및 졸음 이력 조회

Django 서버는 사용자별로 다음 정보를 관리합니다.

- 운행 시작·종료 시각
- 출발지·도착지 좌표
- 운행 중 이동경로
- 졸음이 감지된 시각과 위치
- 비인가 운전자 촬영 이미지

## 동작 흐름

1. 사용자가 로그인하면 서버에서 JWT를 발급받습니다.
2. Jetson Nano가 카메라로 운전자의 얼굴을 촬영합니다.
3. 등록 운전자라면 졸음 감지를 시작하고, 비인가자라면 서버에 알림과 사진을 전송합니다.
4. 주행 중 YOLO 모델이 눈과 입 상태를 지속적으로 분석합니다.
5. 졸음이 감지되면 차량 내 경보를 발생시키고 감지 시각과 위치를 기록합니다.
6. GPS 현재 위치는 서버에 갱신되며 이동경로는 주기적으로 로컬 JSON 파일에 저장됩니다.
7. 운행 종료 시 운행 요약과 전체 경로가 서버에 업로드됩니다.
8. 안드로이드 앱은 서버를 통해 차량 위치와 각종 이력을 조회합니다.

## 서버 API 구성

저장소의 서버 코드 및 테스트 클라이언트에서 확인할 수 있는 주요 API는 다음과 같습니다.

| 구분 | 엔드포인트 | 설명 |
| --- | --- | --- |
| 사용자 | `/join_member/` | 회원가입 및 아이디 확인 |
| 인증 | `/login/` | 로그인 및 JWT 발급·검증 |
| 앱 | `/login/apptoken_put` | 모바일 알림 토큰 등록 |
| GPS | `/user_gps/gps_put` | 차량의 현재 위치 등록·갱신 |
| GPS | `/user_gps/gps_get` | 차량의 현재 위치 조회 |
| 운행 | `/user_log/log_put` | 운행 요약 및 경로 파일 등록 |
| 운행 | `/user_log/log_get_list` | 운행기록 목록 조회 |
| 운행 | `/user_log/log_get` | 상세 이동경로 조회 |
| 졸음 | `/user_sleep/sleep_put` | 졸음 감지 이력 등록 |
| 졸음 | `/user_sleep/sleep_get_list` | 졸음 감지 이력 조회 |
| 얼굴 | `/user_model/model_put` | 등록 운전자 이미지 업로드 |
| 얼굴 | `/user_model/model_get` | 등록 운전자 이미지 다운로드 |
| 비인가자 | `/user_unknown/unknown_put` | 비인가자 이미지 등록 |
| 비인가자 | `/user_unknown/unknown_get_list` | 비인가자 감지 목록 조회 |
| 비인가자 | `/user_unknown/unknown_get` | 비인가자 이미지 조회 |

## 디렉터리 구조

```text
.
├── AI/
│   ├── drowsy_detection_cam.py   # YOLO 기반 졸음 감지
│   ├── face_recognition.py       # 운전자 얼굴 인식
│   ├── face_train.py             # KNN 얼굴 모델 학습
│   ├── YOLO model train.py       # YOLO 모델 학습 및 테스트
│   ├── best*.pt                  # 학습된 YOLO 가중치
│   └── trained_knn_model.clf     # 학습된 얼굴 인식 모델
├── GPS/
│   ├── timerMain.c               # GPS 수신, 경로 기록 및 서버 전송
│   ├── logMake.c                 # GPS 로그 생성 코드
│   ├── com.h                     # 시리얼 통신 유틸리티
│   └── si.py                     # GPS 관련 실험 코드
├── server/
│   ├── login/                    # 로그인 API
│   ├── join/                     # 회원가입 API
│   ├── gps/                      # 현재 위치 API
│   ├── userlog/                  # 운행기록 API
│   ├── user_sleep_vie/           # 졸음기록 API
│   ├── put/                      # API 요청 테스트 클라이언트
│   └── client_*.py               # API 조회 테스트 클라이언트
├── Client/ incomplete/           # Jetson용 로그인 UI 프로토타입
└── face/                         # 얼굴 감지 테스트 영상
```

## 사용 기술

| 영역 | 기술 |
| --- | --- |
| Edge device | NVIDIA Jetson Nano |
| AI / Vision | Python, PyTorch, Ultralytics YOLO, OpenCV, face_recognition, scikit-learn KNN |
| 위치 수집 | GPS, NMEA, C, Serial Communication |
| Backend | Python, Django, Django REST Framework, JWT |
| Client | Android 앱, Tkinter 기반 Jetson UI 프로토타입 |
| Data exchange | REST API, JSON, Multipart file upload |
| Collaboration | Git, Agile |

## 현재 구현 상태

이 저장소는 기능별 개발 및 연동 테스트를 위한 졸업작품 프로토타입입니다.

- AI 추론, 얼굴 인식, GPS 수집 및 일부 Django API 코드가 포함되어 있습니다.
- 실제 안드로이드 앱과 완전한 Django 프로젝트 구성 파일은 저장소에 포함되어 있지 않습니다.
- 일부 AI 이벤트의 서버 전송 및 차량 내 경보 호출은 주석 또는 TODO 상태입니다.
- GPS 코드가 참조하는 일부 헤더와 실행 환경 설정이 저장소에 포함되어 있지 않아 별도의 통합 작업이 필요합니다.
- 테스트 코드에 사용된 서버 주소와 인증 값은 실제 배포 시 환경변수 또는 보안 설정으로 분리해야 합니다.

## 팀원

- 임회영
- 윤찬열
- 이동혁
- 최형진

한국공학대학교 졸업작품 팀 프로젝트
