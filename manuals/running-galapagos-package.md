---
id: ros-running-galapagos-package
title: Galapagos Package 실행 방법
sidebar_label: Galapagos Package 실행 방법
---

- 작성 기준일: 2019. 08. 12.
- 작성자: 김지형 (100kimch@naver.com)

## 변경 사항

- 본 문서를 수정한 이력이 있다면 다음 표에 작성해주시기 바랍니다.

| 순번 | 일자         | 수정자 | 수정자 이메일      | 수정 내용             | 비고 |
| ---- | ------------ | ------ | ------------------ | --------------------- | ---- |
| 1    | 2019. 08. 12 | 김지형 | 100kimch@naver.com | Initial Documentation |      |

## 개요

본 문서는 본 프로젝트 때 제작한 Galapagos 패키지 빌드 및 실행 방법에 대해 기술합니다.

## Running galapagos package

### Make Galapagos Package

```bash
cd ~/catkin_ws/src
sudo rm -rdf galapagos/
sudo cp -r ~/steamcup_2020/packages/galapagos/ .
cd galapagos/scripts
sudo chmod +x *.py
cd ~/catkin_ws/
catkin_make
cd ~
source ~/.bashrc
```

### Run Galapagos Package

```bash
rosrun galapagos lib_runner.py
```
