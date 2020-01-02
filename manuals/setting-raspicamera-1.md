---
id: ros-setting-raspicamera-1
title: Catkin package - raspicam 세팅 방법
sidebar_label: Catkin package - raspicam 세팅 방법
---

- 작성 기준일: 2019. 08. 01.
- 작성자: 송민수 (tjqansthd@konkuk.ac.kr)

## 변경 사항

- 본 문서를 수정한 이력이 있다면 다음 표에 작성해주시기 바랍니다.

| 순번 | 일자         | 수정자 | 수정자 이메일          | 수정 내용             | 비고 |
| ---- | ------------ | ------ | ---------------------- | --------------------- | ---- |
| 1    | 2019. 08. 01 | 송민수 | tjqansthd@konkuk.ac.kr | Initial Documentation |      |

## 개요

본 문서는 Catkin package - raspicam 세팅 방법에 대해 기술합니다.

## setting raspi camera

### installation

#### set camera setting "on"

```bash
sudo raspi-config
```

- Interfacing options > Camera > Enable, and reboot

#### install raspicam_node

```bash
cd ~/catkin_ws/src
git clone https://github.com/UbiquityRobotics/raspicam_node.git
sudo nano /etc/ros/rosdep/sources.list.d/30-ubiquity.list
```

- add this:

```text
yaml https://raw.githubusercontent.com/UbiquityRobotics/rosdep/master/raspberry-pi.yaml
```

- bash again:

```bash
rosdep update
cd ~/catkin_ws
sudo apt install librasperrypi-dev
rosdep install --from-paths src --ignore-src --rosdistro=melodic -y
cd ..
catkin_make
```

### How to do raspicam_node

#### at fish node

```bash
roslaunch turtlebot3_bringup turtlebot3_rpicamera.launch __ns:=fish
```

#### at recog camera node

```bash
roslaunch turtlebot3_bringup turtlebot3_rpicamera.launch __ns:=recog
```
