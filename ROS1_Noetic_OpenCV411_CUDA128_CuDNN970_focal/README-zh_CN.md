# README

中文 | [English](README.md) 

1. 项目名称：ROS1_Noetic_OpenCV411_CUDA128_CuDNN970_focal
2. 版本：v1.0
3. 版本状态：预发行版本
4. 作者：Tung Chia-hui
5. 网站：[https://github.com/tungchiahui](https://github.com/tungchiahui)
6. 电子邮件：tungchiahui@gmail.com
7. 团队：山东理工大学机电创新学会Vinci机器人队
8. 构建日期：2024-10-03
9. 未来功能：
    1. 查找错误。

## 拉取镜像

[Docker Hub · tungchiahui/ros-opencv](https://hub.docker.com/r/tungchiahui/ros-opencv)

```bash
docker pull tungchiahui/ros-opencv:noetic-411-cuda128-cudnn970-focal
```

## 创建容器

在宿主机的图形桌面终端中运行以下命令。X11 和启用了 XWayland 的 Wayland 桌面使用同一套参数。容器以特权模式运行，并可读写主目录，请只运行可信镜像。

```bash
sudo docker run --name=ros_noetic_opencv \
    --gpus all \
    -e NVIDIA_DRIVER_CAPABILITIES=all \
    -e DISPLAY="$DISPLAY" \
    -dit \
    --privileged \
    --net=host \
    --ipc=host \
    --group-add audio \
    --group-add video \
    --group-add dialout \
    -e XAUTHORITY="$HOME/.Xauthority" \
    -e WAYLAND_DISPLAY="$WAYLAND_DISPLAY" \
    -e XDG_RUNTIME_DIR="$XDG_RUNTIME_DIR" \
    -e QT_QPA_PLATFORM=xcb \
    -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
    -v /dev:/dev \
    -v "$HOME/.Xauthority:$HOME/.Xauthority:ro" \
    -v "/run/user/$(id -u)/wayland-0:/run/user/$(id -u)/wayland-0" \
    -v "/run/user/$(id -u):/run/user/$(id -u)" \
    -v "$HOME:$HOME" \
    -w "$HOME" \
    tungchiahui/ros-opencv:noetic-411-cuda128-cudnn970-focal
```
