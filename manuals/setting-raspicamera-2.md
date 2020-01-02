---
id: ros-setting-raspicamera-2
title: Catkin package - raspicam 세팅 방법
sidebar_label: Catkin package - raspicam 세팅 방법
---

- 작성 기준일: 2019. 08. 12.
- 작성자: 송민수 (tjqansthd@konkuk.ac.kr)

## 변경 사항

- 본 문서를 수정한 이력이 있다면 다음 표에 작성해주시기 바랍니다.

| 순번 | 일자         | 수정자 | 수정자 이메일          | 수정 내용             | 비고 |
| ---- | ------------ | ------ | ---------------------- | --------------------- | ---- |
| 1    | 2019. 08. 12 | 송민수 | tjqansthd@konkuk.ac.kr | Initial Documentation |      |

## 개요

본 문서는 Catkin package - raspicam 세팅 방법에 대해 기술합니다.

## Catkin package 제거

1. Clean the package dir

```bash
$ cd ~/catkin_ws/src
$ rm -rdf raspicam_node
$ cd ~/catkin_ws
$ catkin_make clean
$ catkin_make
$ catkin_make
```

## Raspicam 설치

1. Download raspicam library and modify setting

```bash
$ source ~/.bashrc
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install libraspberrypi-dev
$ cd ~/catkin_ws/src
$ git clone https://github.com/UbiquityRobotics/raspicam_node.git
$ cd /etc/ros/rosdep/sources.list.d
$ sudo nano 30-ubiquity.list
yaml https://raw.githubusercontent.com/UbiquityRobotics/rosdep/master/raspberry-pi.yaml

rosdep update
```

1. install raspicam package

```bash
$ cd ~/catkin_ws
$ rosdep install --from-paths src --ignore-src --rosdistro=melodic -y
$ catkin_make
```
