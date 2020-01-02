---
id: ros-setting-usbcamera
title: USB Camera 패키지 설정
sidebar_label: USB Camera 패키지 설정
---

- 작성 기준일: 2019. 08. 08.
- 작성자: 김지형 (100kimch@naver.com)

## 변경 사항

- 본 문서를 수정한 이력이 있다면 다음 표에 작성해주시기 바랍니다.

| 순번 | 일자         | 수정자 | 수정자 이메일      | 수정 내용             | 비고 |
| ---- | ------------ | ------ | ------------------ | --------------------- | ---- |
| 1    | 2019. 08. 08 | 김지형 | 100kimch@naver.com | Initial Documentation |      |
| 2 | 2019. 08. 26 | 김지형 | 100kimch@naver.com | Fixed: `~/catkin-ws/src` to `~/catkin_ws/src` | ##`usb-cam` 설치 |

## `usb-cam` 설치

```bash
cd ~/catkin_ws/src
git clone https://github.com/ros-drivers/usb_cam.git
cd ..
catkin_make
source ~/catkin_ws/devel/setup.bash
```

## `usb-cam` 실행

```bash
rosparam set /usb_cam/pixel_format yuyv
rosrun usb_cam usb_cam_node
```

## Troubleshooting

> VIDIOC_S_FMT error 16, Device or resource busy

- problem is "motion"
- `sudo ps`에서 찾아낸 motion process id를 `sudo kill`한다.

```bash
sudo ps -aux | grep motion
sudo kill -9 <id_of_motion>
```
