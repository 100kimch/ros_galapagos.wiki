---
id: ros-catkin-package-installation
title: Catkin Package 설치 방법
sidebar_label: Catkin Package 설치 방법
---

- 작성 기준일: 2019. 08. 12.
- 작성자: 송민수 (tjqansthd@konkuk.ac.kr)

## 변경 사항

- 본 문서를 수정한 이력이 있다면 다음 표에 작성해주시기 바랍니다.

| 순번 | 일자         | 수정자 | 수정자 이메일          | 수정 내용             | 비고 |
| ---- | ------------ | ------ | ---------------------- | --------------------- | ---- |
| 1    | 2019. 08. 12 | 송민수 | tjqansthd@konkuk.ac.kr | Initial Documentation |      |

## 개요

본 문서는 터틀봇 파이썬 및 코드파일을 노드 하나로 설정해서 실행시키는 방법을 정리합니다.

## Catkin Package 다루기

1. 새로운 catkin 패키지를 만든다

```bash
$ cd ~/catkin_ws/src
$ catkin_create_pkg 패키지 이름 의존라이브러리1 의존라이브러리2 의존라이브러리3...
(ex: $ catkin_create_pkg turtle_packagename geometry_msgs rospy)
```

1. catkin_make 명령어를 통해 new package의 워크스페이스를 확립한다

```bash
$ cd ~/catkin_ws
$ catkin_make
```

1. 만들어진 패키지 폴더에서 코드파일이 들어갈 소스폴더를 만들고 다시 make 명령어 실행

```bash
$ cd ~/catkin_ws/src/turtle_packagename
$ mkdir src
$ cd ~/catkin_ws
$ catkin_make
```

1. 내가 실행시킬 코드파일을 패키지 내의 소스폴더 안으로 넣는다

- (~/catkin_ws/src/turtle_packagename/src 폴더 안에)

1. chmod u+x 명령어를 통해 코드파일을 바로 실행가능한 파일로 권한부여

```bash
$ chmod u+x ~/catkin_ws/src/turtlesim_cleaner/src/mycode.py
```

1. Node들을 다룰 환경설정

   1. Remote PC에서:

      ```bash
      $ roscore
      ```

   1. TurtleBot PC에서:

      ```bash
      $ roslaunch turtlebot3_bringup turtlebot3_robot.launch
      ```

   1. Remote PC에서:

      ```bash
      $ rosrun <package_name> mycode.py
      ```

1. Node visulization

   1. 실시간으로 들어오는 변수 data의 실체 확인
      ```bash
      $ rostopic echo /cmd_vel
      '''
      ```
   1. 해당 topic(예: /cmd_vel )이 어떤 형태의 메세지를 사용하는지(예: Twist) 보여주는 명령어

      ```bash
      $ rostopic info /cmd_vel
      ```

      ![rostopic](http://wiki.ros.org/turtlesim/Tutorials/Rotating%20Left%20and%20Right?action=AttachFile&do=get&target=rostopicinfocmdvel.png)

   1. 해당 메세지(예: Twist)가 어떤 형태의 변수로 구성되는지 보여주는 명령어

      ```bash
      $ rosmsg show geometry_msgs/Twist
      ```

      ![message](http://wiki.ros.org/turtlesim/Tutorials/Rotating%20Left%20and%20Right?action=AttachFile&do=get&target=rosmsgtwist.png)
