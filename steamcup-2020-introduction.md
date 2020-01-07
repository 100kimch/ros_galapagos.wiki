# Project. Galapagos_Turtle

- 건국대학교 공과대학 전기전자공학부 소속 학부생 4인은 ROS 및 터틀봇을 이용한 2020 STEAMCUP에 다음과 같은 내용으로 참가합니다.
- 기간: 2019. 07. 23 ~ 2019. 01. 19
- 참여 인원: 김지형 등 4명
  - 김지형 (14)
  - 지건영 (14)
  - 송민수 (14)
  - 강민지 (18)

## 경기 개요

![docs_competition_info](uploads/6fd454ed30ce9ab52d716ebf99d3a345/docs_competition_info.jpg)

- ROS 소프트웨어에서 운용가능한 모바일 플랫폼을 기반으로 자율주행 코드를 작성하고 주행능력 및 미션해결 능력을 평가
- 터틀봇3 버거를 이용해야 하며, 중간제어기는 OpenCR, 구동장치는 다이나믹셀 XL만 사용 가능, 크기 무게의 변형에 제한이 없음
- 대회 일정
  - 예선 1차: 8월 14일 (부산 BEXCO, 부산 로봇 경진대회)
  - 예선 2차: 9월 22일 (로보티즈 캠퍼스)
  - 예선 3차: 10월 20일 (로보티즈 캠퍼스)
- 경기 방법
  1. 모든 팀은 3번의 예선, 각 예선당 1번의 기회가 주어지며 최고 점수를 최종점수로 한다.
  2. 경기 시작 이후 접촉 시 5점 감점
  3. 로봇 정지 시간이 30초 이상 지속 시 실격
  4. 팀당 최대 10분 (준비 시간 5분, 미션 수행 제한시간 5분)
- 심사 기준 (각 20점, 총 140점)
  - 신호등 구간
  - 주차 구간
  - 차단바 구간
  - 터널 구간
  - 삼거리 구간
  - 공사 구간
  - 시간 점수

## 팀원별 역할

- 김지형: 팀장, 알고리즘 개발
- 송민수: 알고리즘 개발, 영상 처리
- 지건영: 알고리즘 개발, 영상 처리
- 강민지: 트랙 구성, 퍼실레이터

- [다음 문서](https://docs.google.com/spreadsheets/d/e/2PACX-1vTjNJdUrCRWtqMPzEjEuTnMfj-iZi4R_TfxEc5ZJSfhGh2msDbg_C5zhT0D0-xICQ8gv7wRd7qHIUs1/pubhtml?gid=83834335&single=true)를 참고하십시오.

## 진행 계획

- 17년도 수상작 코드를 바탕으로 1차 예선을 위한 빠른 프로토타이핑을 끝내고 주행 로봇을 완성시킨다.
- 향상된 알고리즘을 적용 및 코드 최적화를 통하여 2차 예선을 준비한다.
- 향상된 알고리즘을 안정화하여 로봇을 완성한다. 여유 시간이 있을 시 엔비디아 Jetson Nano 보드를 이용하여 GPU 이용 및 딥러닝 알고리즘을 적용한다.
- 트랙 구성은 시작일로부터 2주 뒤인 8월 2일 금요일 완성을 목표로 한다. 강민지 학우가 트랙 구성을 총괄하며, 권미경 학우 및 소모임 1학년 회원들이 아두이노를 이용한 신호등, 차단바 제작을 통해 트랙구성을 돕는다.
- 진행된 모든 과정은 깃허브 프로젝트 및 마크다운을 이용하여 문서화한다.

## 소요 예산

- 별도 첨부
  - 1차 예선 (부산) 참가 경비
  - 터틀봇 센서 등 하드웨어 물품
  - 트랙 제작

## 1차 예선 시 터틀봇 구성

- 기존 수상작에서 구성한 시스템을 기반으로 제작하는 데 충실히 구현한다.
- 하드웨어 구성

  - Raspberry Pi 3 Model B+ 2EA
  - Raspberry Pi Camera (Fish Eye Lens)
  - Raspberry Pi Camera (Normal)
  - Logitech C270
  - OpenCR
  - DynamicCell Motor 2EA
  - LDS-01 Lidar

- 소프트웨어 구성
  - 1 Laptop for routing (Ubuntu 16.04)
  - 4 Laptop for developing (Ubuntu 16.04)
  - Raspberry Pi 2EA (Ubuntu 18.04)

## 2차 예선 시 터틀봇 구성

- NVIDIA Jetson Board 및 Raspberry Pi 보드를 각각 구성하여 성능을 비교한다.
- 2차 예선 목표
  - 주행용 ROS 고유 패키지를 제작
  - 트랙 완주
- 터틀봇 하드웨어 구성

  - Type 1
    - NVIDIA Jetson Nano 1EA
    - 전방 인식용 카메라 (Logitech C270)
    - Raspberry Pi Camera (Fish Eye Lens)
    - LDS-01 Lidar
    - OpenCR
    - DynamicCell Motor 2EA
    - External Cooler 2EA
    - Customized External Case
  - Type 2
    - Raspberry Pi 3 Model B+ 1EA
    - 전방 인식용 카메라 (Logitech C270)
    - Raspberry Pi Camera (Fish Eye Lens)
    - LDS-01 Lidar
    - OpenCR
    - DynamicCell Motor 2EA
    - External Cooler
    - Customized External Case

- 외부 하드웨어 구성

  - galapagos 연산용 NVIDIA Jetson Nano 1EA

## 시스템 구조도

![System Architecture](uploads/ace5481c26c0a041189992c5945297e8/flow_chart_ver_1_0_0.png)

- [다음 문서](./docs/system_architecture.md)를 참고하십시오.
