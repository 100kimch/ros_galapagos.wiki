---
id: ros-how-to-launch-roslaunch
title: Roslaunch 실행 방법
sidebar_label: Roslaunch 실행 방법
---

- 작성 기준일: 2019. 08. 12.
- 작성자: 송민수 (tjqansthd@konkuk.ac.kr)

## 변경 사항

- 본 문서를 수정한 이력이 있다면 다음 표에 작성해주시기 바랍니다.

| 순번 | 일자         | 수정자 | 수정자 이메일          | 수정 내용             | 비고 |
| ---- | ------------ | ------ | ---------------------- | --------------------- | ---- |
| 1    | 2019. 08. 12 | 송민수 | tjqansthd@konkuk.ac.kr | Initial Documentation |      |

## 개요

본 문서는 Roslaunch 실행 방법에 대해 기술합니다.

## Roslaunch_order

1. Define Remote PC's IP address (in Remote PC)

```bash
$ export ROS_MASTER_URI=http://192.168.137.230:11311 (Remote ip)
$ export ROS_HOSTNAME=192.168.137.230 (Turtlebot ip)
```

1. Connect to Turtlebot PC via SSH (in Remote PC)

```bash
$ ssh ku@192.168.??.??
```

1. Define Turtlebot PC's IP address (in Turtlebot PC)

```bash
$ export ROS_MASTER_URI=http://192.168.137.230:11311 (Remote ip)
$ export ROS_HOSTNAME=192.168.??.?? (Turtlebot ip)
```

1. excute roscore command (in Remote PC)

```bash
$ roscore
```

1. excute roslaunch command (in Turtlebot PC)

```bash
$ roslaunch turtlebot3_bringup turtlebot3_robot.launch
$ roslaunch turtlebot3_bringup turtlebot3_rpicamera.launch
```

1. excute your programmed code using rosrun command

```bash
$ rosrun package_name programming.py
```
