---
id: ros-galapagos-file-structure
title: Galapagos Turtle 프로젝트 파일 구조도
sidebar_label: Galapagos Turtle 프로젝트 파일 구조도
---

- 작성 기준일: 2019. 08. 25.
- 작성자: 김지형 (100kimch@naver.com)

## 변경 사항

- 본 문서를 수정한 이력이 있다면 다음 표에 작성해주시기 바랍니다.

| 순번 | 일자         | 수정자 | 수정자 이메일      | 수정 내용             | 비고 |
| ---- | ------------ | ------ | ------------------ | --------------------- | ---- |
| 1    | 2019. 08. 25 | 김지형 | 100kimch@naver.com | Initial Documentation |      |

## 개요

갈라파고스코끼리거북팀의 갈라파고스 깃 프로젝트 파일 구조에 대한 설명입니다.

## 구조도

- Git Project

  - assets/ : 이미지, 수상작 코드 등 참고 자료
  - docs/ : 프로젝트 진행 중 필요에 의해 기술한 문서
    - manuals/ : 프로젝트 문서 중 학습을 위한 매뉴얼 모음
  - packages/ : ROS 패키지 모음
    - galapagos/ : 주행 중 각종 연산을 위한 실행 패키지
      - launch/ : roslaunch로 실행 가능한 launch 파일
      - scripts/ : 연산 소스코드
        - talker/ : deprecated
  - setup/ : 설치 자동화를 위한 Bash 명령어 모음
  - README.md : 프로젝트 개요 문서

- 갈라파고스 패키지 내 소스코드에 대한 상세 내용을 보려면 [다음 문서](system_architecture.md)를 참고하십시오.
