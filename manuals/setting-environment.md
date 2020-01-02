---
id: ros-setting-environment
title: Steamcup 프로젝트 진행을 위한 환경설정
sidebar_label: Steamcup 프로젝트 진행을 위한 환경설정
---

- 작성 기준일: 2019. 07. 25.
- 작성자: 김지형 (100kimch@naver.com)

## 변경 사항

- 본 문서를 수정한 이력이 있다면 다음 표에 작성해주시기 바랍니다.

| 순번 | 일자         | 수정자 | 수정자 이메일      | 수정 내용             | 비고 |
| ---- | ------------ | ------ | ------------------ | --------------------- | ---- |
| 1    | 2019. 07. 25 | 김지형 | 100kimch@naver.com | Initial Documentation |      |

## 개요

본 문서는 2020 Steamcup 프로젝트 진행하기 위한 환경 설정을 위한 문서입니다.

## 개발 환경

본 공모전은 다음과 같이 개발 환경을 구성하였습니다.

### Hardware

- 노트북 4대

  - OS
    - 듀얼부팅 체제
    - Ubuntu 16.04 LTS (Xenial Xerus)
    - Windows 10 Education
  - Storage
    - 60GB for Ubuntu
    - 120GB for Windows

- TurtleBot 2대
  - TurtleBot #1
  - TurtleBot #2

### Software

- Framework
  - openCV2
  - numpy

## 환경 설정

### Raspberry Pi 3 B+ 설치

- [다음 사이트](https://kyubot.tistory.com/90)를 참고하여 설치를 진행했습니다.

#### 기본 스왑 설정

- /etc/dphys-swapfile 파일을 에디터로 열고 `CONF_SWAPSIZE=1024`로 변경해주고 `$ free -m`을 쳐준다.

#### ROS Repository 설정

- 먼저 `apt key`를 업데이트 리스트에 저장해야 하는데 `dirmngr` 패키지가 필요하므로 `apt-get`으로 설치한다.

```bash
sudo apt-get install dirmngr
```

- 이제 Repository 에 ROS Package리스트를 추가한다.

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install -y python-rosdep python-rosinstall-generator python-wstool python-rosinstall build-essential cmake
sudo rosdep init
rosdep update
```

#### 설치하기

##### Catkin Workspace 만들기

```bash
mkdir -p ~/ros_catkin_ws
cd ~/ros_catkin_ws
```

- 추천하는 방식대로 ROS-Comm을 설치한다.

```bash
rosinstall_generator ros_comm --rosdistro kinetic --deps --wet-only --tar > kinetic-ros_comm-wet.rosinstall
wstool init src kinetic-ros_comm-wet.rosinstall
```

##### 의존성 해결

```bash
mkdir -p ~/ros_catkin_ws/external_src
cd external_src/
wget http://sourceforge.net/projects/assimp/files/assimp-3.1/assimp-3.1.1_no_test_models.zip/download -O assimp-3.1.1_no_test_models.zip
unzip assimp-3.1.1_no_test_models.zip
cd assimp-3.1.1/
cmake .
make
sudo make install
```

##### Rosdep으로 의존성 해결

```bash
cd ~/ros_catkin_ws
rosdep install -y --from-paths src --ignore-src --rosdistro kinetic -r --os=debian:stretch
```

##### Catkin Workspace 빌드하기

```bash
sudo ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release --install-space /opt/ros/kinetic
source /opt/ros/kinetic/setup.bash
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
```

- 여기까지 진행하면 /opt/ros/kinetic/bin 에 실행파일이 생성되어 ROS를 실행시킬 수 있다.
- ros + `TAB`키를 치면 다음과 같이 나타난다.

```bash
rosawesome                    roslaunch-complete
rosbag                        roslaunch-deps
rosboost-cfg                  roslaunch-logs
roscat                        roslocate
roscd                         rosls
rosclean                      rosmake
rosco                         rosmaster
rosconsole                    rosmsg
roscore                       rosmsg-proto
roscp                         rosnode
roscreate-pkg                 rospack
rosd                          rosparam
rosdep                        rospd
rosdep-source                 rospython
rosdistro_build_cache         rosrun
rosdistro_freeze_source       rosservice
rosdistro_migrate_to_rep_141  rossrv
rosdistro_migrate_to_rep_143  rosstack
rosdistro_reformat            rostest
rosed                         rostopic
rosgraph                      rosunit
rosinstall                    rosversion
rosinstall_generator          rosws
roslaunch                     roswtf
```

##### Workspace 업데이트하기

```bash
cd ~/ros_catkin_ws
rosinstall_generator ros_comm ros_control joystick_drivers --rosdistro kinetic --deps --wet-only --tar > kinetic-custom_ros.rosinstall
```

- 아무 응답이 없는것처럼 보이지만 잠시 기다리면 된다.
- 이제 wstool을 이용하여 workspace 를 업데이트한다.

```bash
wstool merge -t src kinetic-custom_ros.rosinstall
wstool update -t src
```

- Workspace를 업데이트한 다음에는 rosdep을 실행하여 새로운 의존성 항목들을 설치할 수 있다.
- Raspbian Stretch 인 경우 다음을 수행한다.

```bash
rosdep install --from-paths src --ignore-src --rosdistro kinetic -y -r --os=debian:stretch
```

- 마지막으로 workspace가 업데이트되고 모든 의존성이 해결되면 workspace를 리빌드 한다.

```bash
sudo ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release --install-space /opt/ros/kinetic
```

### OpenCV 설치

#### 1번째 방법

- Pip를 이용하여 opencv-python을 설치하는 방법입니다.

```bash
sudo python -m pip uninstall pip && sudo apt-get install python-pip --reinstall
pip install --upgrade pip
pip install opencv-python
```

#### 2번째 방법

- OpenCV를 설치하는 방법입니다.
- 직접 빌드하는 과정이 포함되어 있으므로 `cmake <...>`, `make -j7`하는데 다소 시간이 걸릴 수 있습니다.

```bash
cd ~
sudo apt-get install build-essential
sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libdc1394-22-dev
git clone https://github.com/opencv/opencv.git
git clone https://github.com/opencv/opencv_contrib.git
git clone https://github.com/opencv/opencv_extra.git
cd ~/opencv
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local ..
make -j7
sudo make install
```

### Raspi Cam 설정

- 라즈베리파이 캠 모듈의 라이브 스트림 관리는 [다음 사이트](https://www.raspberrypi.org/documentation/raspbian/applications/camera.md) 를 참고하였다.
-

## Troubleshooting

- [Ubuntu 18.04 Unable to locate package 문제 해결 방법](https://idchowto.com/?p=46187)
- [Unable to reconfigure locale in raspberry pi](https://raspberrypi.stackexchange.com/questions/43550/unable-to-reconfigure-locale-in-raspberry-pi)

### Fixing Setup procedure

- http://wiki.ros.org/melodic/Installation/Ubuntu

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
sudo apt update
sudo apt install ros-melodic-desktop-full
sudo rosdep init
rosdep update
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
source ~/.bashrc
sudo apt install python-rosinstall python-rosinstall-generator python-wstool build-essential
source devel/setup.bash
sudo apt-get install ros-melodic-joy ros-melodic-teleop-twist-joy ros-melodic-teleop-twist-keyboard ros-melodic-laser-proc ros-melodic-rgbd-launch ros-melodic-depthimage-to-laserscan ros-melodic-rosserial-arduino ros-melodic-rosserial-python ros-melodic-rosserial-server ros-melodic-rosserial-client ros-melodic-rosserial-msgs ros-melodic-amcl ros-melodic-map-server ros-melodic-move-base ros-melodic-urdf ros-melodic-xacro ros-melodic-compressed-image-transport ros-melodic-rqt-image-view ros-melodic-gmapping ros-melodic-navigation ros-melodic-interactive-markers
```

- TurtleBot

```bash
export OPENCR_PORT=/dev/ttyACM0
export OPENCR_MODEL=burger
rm -rf ./opencr_update.tar.bz2
wget https://github.com/ROBOTIS-GIT/OpenCR-Binaries/raw/master/turtlebot3/ROS1/latest/opencr_update.tar.bz2 && tar -xvf opencr_update.tar.bz2 && cd ./opencr_update && ./update.sh $OPENCR_PORT $OPENCR_MODEL.opencr && cd ..
```

```bash
sudo apt install ros-melodic-image-transport ros-melodic-cv-bridge ros-melodic-vision-opencv python-opencv libopencv-dev ros-melodic-image-proc
sudo apt install ros-melodic-compressed-image-transport ros-melodic-camera-info-manager
```
