# [视觉移动Solution套件使用手册](https://github.com/D-Robotics/tros_vims_doc.git)

## 1. 功能介绍

基于 [D-Robotics RDK X5](https://developer.d-robotics.cc/rdkx5) 平台，面向室内移动机器人场景，提供软硬结合、深度优化、低成本、开箱即用的**全栈纯视觉移动参考解决方案**，帮助用户建立起移动机器人底层的核心和基础能力，推动智能机器人产品快速落地。支持轮式、四足、双足等不同机器人类型。

针对室内家庭场景，移动Solution提供了先建图、再定位导航的稳定使用流程：通过自主探索或手动遥控快速完成环境建图并保存地图，随后在定位模式下执行重定位、自主导航、巡逻、人体跟随等任务，并在家庭复杂环境下自主避障与自动脱困。移动过程中默认保持当前 SLAM 模式不变，保证建图与定位过程稳定可控；如需开启 SLAM 模式自动切换以实现无感和断点续建的建图能力，可参考 [SLAM 模式与子图管理深度指南](guides/slam_modes.html) 按需启用。

移动Solution包含双目深度估计、VSLAM（6DoF位姿估计、重定位、实时3D建图）、障碍物识别、导航和避障、以及用于开发的工具箱。

**极简&低成本硬件：**

| 移动底盘 | RDK X5 | 双目相机 | → | 组装后 |
| :---: | :---: | :---: | :---: | :---: |
| <img src="images/originbot_controller_install.png" height="250"> | <img src="images/image_004.png" height="250"> | <img src="images/cam_132gswi.png" height="250"> | → | <img src="images/originbot_cam70mm.jpg" height="250"> |

**纯视觉 & 实时 3D建图和导航效果：**

<img src="images/mapping.gif" width="900">

### 1.1 系统框架

整个系统只使用双目相机一个传感器，相机驱动已对双目RGB图像和IMU两种数据进行了时间同步。

```mermaid
flowchart TD
    subgraph SRC[Sensor]
        cam[stereo cam with IMU]
    end

    subgraph PERC[Perception System]
        sde[stereo depth estimation]
        yolov8_seg[yolov8-seg]
        proj[projection]
    end

    subgraph SLAM[SLAM System]
        front_vio[front end VIO]
        back_end[back end]
    end

    subgraph OBS_REC[Obstacle Recognition]
        gen_obs_recog[general obs recog]
        pcl2grid[pcl to grid]
    end

    subgraph explore[Autonomous Exploration]
        frontier_search[frontier search]
        loop_trigger[loop closure trigger]
        reloc_strategy[relocating strategy]
        mode_switch[mapping/localization switch optional]
        trapped_recovery[trapped recovery]
    end

    subgraph NAV[Nav2 System]
        nav_frame[navigation framework]
    end

    %% 输入源分发
    cam -->|Stereo RGB Images| sde
    cam -->|RGB Image| yolov8_seg
    cam -->|Stereo RGB Images| front_vio
    cam -->|IMU| front_vio

    %% 感知系统内部流向
    sde -->|pcl| gen_obs_recog
    sde -->|depth| proj
    yolov8_seg -->|instance seg| proj

    %% back_end
    proj -->|masked depth| back_end
    front_vio -->|odom| back_end

    %% 障碍物识别系统内部流向
    gen_obs_recog -->|general obstacle pcl| pcl2grid

    %% 跨系统数据交互
    back_end -->|slam info| mode_switch
    back_end -->|slam info| loop_trigger
    back_end -->|slam info| reloc_strategy
    nav_frame -->|costmap| frontier_search
    proj -->|semantic obstacle pcl| pcl2grid
    pcl2grid -->|dynamic grid map| nav_frame
    back_end -->|static grid map| nav_frame
    back_end -->|pose and tf| nav_frame
    frontier_search -->|goal| nav_frame
    reloc_strategy -->|goal| nav_frame
    loop_trigger -->|goal| nav_frame
    trapped_recovery -->|goal| nav_frame
    mode_switch -->|mode| back_end
```

### 1.2 双目深度估计

地瓜自研的采用GRU架构的双目深度估计算法，输入为双目图像数据，输出为左视图对应的视差图、深度图和点云，具有较好的数据泛化性和较高的推理效率。算法详细介绍：[双目深度算法](https://developer.d-robotics.cc/tros_doc/boxs/spatial/hobot_stereonet?p=RDK+X5)。

| 双目左图和视差图（室内） | 双目左图和视差图（室外） | 点云 |
| :---: | :---: | :---: |
| <img src="intro_images/intro_001.png" height="200"> | <img src="intro_images/intro_002.png" height="200"> | <img src="intro_images/intro_003.png" height="200"> |

### 1.3 VSLAM

移动Solution中的VSLAM算法资源占用低（前端VIO占用1.5个CPU@8fps，后端回环和建图占用1个CPU），支持重定位，能够在动态场景下实时重建出场景的3D地图，可用于机器人6DoF位姿估计以及下游的导航和操作任务；默认采用先建图再定位的工作方式，并支持按需开启自动模式管理。

#### 1.3.1 VIO

VSLAM前端是一个基于双目图像和 IMU 的视觉惯性里程计 (VIO) 算法，用于在线持续估计设备6DoF位姿、速度和轨迹，并输出可用于定位、可视化或下游融合的里程计结果。

<img src="intro_images/vio.gif" width="800">

#### 1.3.2 回环

VSLAM通过后端回环，消除前端VIO的累积误差，从而提升VIO的定位精度。

如下图，机器人移动4圈回到起点，轨迹总长度100米，每次回到起点map轨迹（有回环）都能闭合，里程计（无回环）轨迹持续漂移，最终里程计定位偏差为80cm。

| 回环轨迹（绿色）和里程计轨迹（蓝色） | 运动轨迹和回环 |
| :---: | :---: |
| <img src="intro_images/intro_017.jpg" height="200"> | <img src="intro_images/intro_004.gif" height="200"> |

#### 1.3.3 3D建图

VSLAM支持构建3D地图，可用于机器人定位以及下游导航和操作任务。

| 3D地图 | 3D建图过程 |
| :---: | :---: |
| <img src="intro_images/intro_020.png" height="200"> | <img src="intro_images/intro_005.gif" height="200"> |

#### 1.3.4 重定位

支持机器人在启动时和劫持时的重定位。

如下图，机器人被劫持过程中，能够实时完成重定位。

<img src="intro_images/kidnap_relocation.gif" width="900">

#### 1.3.5 动态障碍物去除

去除环境中的动态障碍物（例如室内的人），避免其干扰SLAM定位和建图。

如下图，人被识别为动态障碍物（地图中红色区域），未标记在SLAM的静态地图中（黑色区域）。

<img src="intro_images/mask_person.gif" width="900">

### 1.4 障碍物识别

提供了视觉语义障碍物识别和通用障碍物识别算法。

其中视觉语义障碍物识别算法能够识别出lidar无法识别的低矮/小尺寸障碍物，以及对应的障碍物语义信息。例如积木、书本、小玩偶等家庭常见障碍物。通用障碍物识别算法能够识别出一定尺寸范围的任意类别的障碍物。两种算法结合，保证了机器人能够识别出障碍物并绕障。

此外，障碍物识别具有低延迟的优势，保证了避障的及时性。从障碍物出现到识别成功并控制机器人，整个流程最大延迟为0.35秒（平均0.28秒），在机器人以0.2m/s速度移动的情况下，安全距离为7.0cm。

| 语义障碍物类别、尺寸和坐标信息 | 语义障碍物地图 | 通用障碍物点云 |
| :---: | :---: | :---: |
| <img src="intro_images/intro_009.png" height="200"> | <img src="intro_images/intro_010.png" height="200"> | <img src="intro_images/intro_011.png" height="200"> |

### 1.5 导航和避障

基于nav2框架，结合视觉传感器特性（相较于Lidar，相机FOV小），提供了深度优化的规划和避障算法，提升算法规划和避障的成功率和效率。

- 动态障碍物管理算法：引入障碍物的生命期管理和概率地图，提升避障和路径规划的成功率和效率。

- 环境探索算法：引入盲区地图和盲区探测算法，路径规划失败或者路径抖动情况下的路径搜索算法，解决由于相机视野盲区导致的碰撞问题。

- 优化的DWB控制算法：解决大转弯角度等特殊路径情况下轨迹规划失败的问题。

| 避障小物体 | 长距离导航 |
| :---: | :---: |
| <img src="intro_images/intro_012.gif" height="200"> | <img src="intro_images/nav_obs_avoidance.gif" height="200"> |


### 1.6 自主探索

自主探索功能会实时获取机器人状态、空间状态和任务状态信息，在建图阶段自动探索未知区域、高效完成地图构建，并在定位阶段提供重定位与脱困支持。

其核心功能包括：

1. 未知环境下自主探索建图 — 自动搜索地图边界frontier并导航前往，用户零干预下完成地图构建任务。
2. 回环检测(loop closure)触发 — 支持按需开启主动回环检测（默认关闭，依赖被动回环），提升定位精度和地图质量。
3. 重定位(relocating)策略 — 丢失定位时自动触发重定位策略，加速机器人恢复定位。
4. SLAM模式切换（默认关闭，可选开启） — 支持在 mapping/localization 模式间自动切换与子图自动管理，详见 [SLAM 模式与子图管理深度指南](guides/slam_modes.html)。
5. 脱困(trapped recovery) — 自动识别机器人是否被困，被困时自动脱困。

未知环境下探索建图：

<img src="intro_images/intro_014.gif" width="800">

### 1.7 工具

移动Solution提供了多种用于开发和分析问题的工具，具体如下表：

|工具|功能|
| :---: | --- |
|数据采集工装|双目深度估计算法迭代。|
|云平台|数据标注和管理、算法训练、模型转换等全栈的算法和数据管理平台。|
|双目深度估计算法可视化评测工具|评测双目深度估计算法量化指标，以及可视化分析指标误差情况。|
|标定工具|双目相机内参标定；相机和机器人底盘外参标定。|
|轨迹规划算法分析工具|可视化DWB轨迹规划算法的计算过程和结果，用于优化轨迹规划算法功能。|
|运行时latency统计工具|统计时间窗口内功能模块的latency，包括模块的输出帧率，输入、处理和输出的平均、最大和最小延迟等数据，用于识别和优化系统pipeline的latency瓶颈。|
|在线数据trigger & recorder|用于路径规划时自动触发录制系统状态数据，通过离线回放数据定位问题，支持录制触发前的数据（影子模式）。|
|[离线录制/回放工具（ViMS_offline）](#111-离线数据录制与回放vims_offline)|录制最小传感器源topic集合并导出硬件绑定静态TF；离线按profile选定模块组合回放，用于问题复现与算法评测。|

| rviz hud（左上区域） | 离线回放trigger自动录制的数据 |
| :---: | :---: |
| <img src="intro_images/intro_013.gif" height="250"> | <img src="intro_images/intro_015.gif" height="250"> |

### 1.8 资源占用

|功能|CPU占用（注1）|BPU占用（%）|MEM占用（注2）|
| :---: | :---: | :---: | :---: |
|环境感知（注3）|268|49|318 MB（4.5%）|
|VSLAM|115|0|437 MB（6.1%）|
|规控|107|0|117 MB（1.6%）|
|其他（注4）|30|——|109 MB（1.4%）|
|总计|520（65.0%）|49|981 MB（13.5%）|

注1：X5总共8核CPU@1500MHz，总CPU为800%。

注2：采用8G版本RDK X5，可用内存大小6.9GB（% 相对 6.9GB 计），**地图面积 200㎡**。统计进程的 RSS 数据，另整机系统占用（`free -m` used，含 kernel/桌面/工具）约 1429MB（20.7%）。

注3：包含双目数据采集、双目深度估计算法、VIO、视觉语义障碍物识别算法和通用障碍物识别算法，**图像采集频率6fps**，gdc硬件resize。

注4：包含自主探索（explore 15%）、状态监控（tros_stat_monitor 11%）、slam_relocalization_helper（4%）等功能。不包含 websocket、bridge、ros2launch 等工具进程（合计MEM占用约 194MB）。可视化功能全部关闭：`run_rviz=False run_foxglove=False`。

统计命令：

- CPU占用： `ps -eo pcpu,pmem,rss,args`（逐进程）

- BPU占用： `hrut_somstatus`（bpu0 ratio 列）

- MEM占用： `ps -eo rss`（逐进程 RSS，KB/1024=MB）+ `free -m`（整机系统 used）

## 2. 套件清单

| [OriginBot移动底盘](https://class.guyuehome.com/p/t_pc/goods_pc_detail/goods_detail/SPU_ENT_16652164516Tu5oIXjFa3Vo) | [RDK Stereo Camera GS130WI](https://archive.d-robotics.cc/TogetheROS/files/vision_mobile_solution/docs/moduls/d_robotics_rdk_RDK_stereo_camera_gs130wi_zh_v1_1.pdf) | [RDK X5 8G](https://developer.d-robotics.cc/rdkx5) |
| :---: | :---: | :---: |
| <img src="images/originbot_controller_install.png" height="300"> | <img src="images/cam_132gswi.png" height="300"> | <img src="images/image_004.png" height="300"> |

> **提示**
>
> 1. 移动Solution的软件配置默认采用的是套件清单中设备，支持更换移动底盘和双目相机。
> 2. 更换移动底盘方法参考[适配其他底盘](#8-适配其他底盘)章节。
> 3. 如果您没有移动底盘，仍然能够运行VSLAM（VIO和3D建图），具体方法参考[手持建图](#75-手持建图)章节。

## 3. 安装硬件

### 3.1 RDK X5上安装双目相机

RDK Stereo Camera GS130WI 安装在RDK X5上的方法参考手册[4.2. 硬件连接](https://developer.d-robotics.cc/tros_doc/boxs/spatial/stereo_imu_cam?p=RDK+X5#42-%E7%A1%AC%E4%BB%B6%E8%BF%9E%E6%8E%A5)章节介绍。

### 3.2 底盘上安装 RDK X5

参考OriginBot智能机器人开源套件的[安装处理器板卡](https://www.originbot.org/guide/hardware_setup.html#_9)章节内容，将RDK X5安装在OriginBot底盘上。

> **提示**
>
> 给RDK X5供电的移动电源输出要求电压为5V，电流3A以上。

双目相机和RDK X5安装到OriginBot底盘上的效果图：

<img src="images/originbot_cam70mm.jpg" width="300">

#### 安装到其他底盘

参考本页面[适配其他底盘](#8-适配其他底盘)章节。

## 4. 软件配置

### 4.1 系统和TROS

RDK X5已安装RDK OS系统镜像，已安装TROS并升级到最新版本。
- 系统烧录指引：如需重新烧录系统，请参考官方文档 [全镜像烧录](https://developer.d-robotics.cc/rdk_x_doc/Quick_start/install_os/rdk_x5/system_burn?p=RDK+X5) 章节。
- 基础环境配置参考RDK[入门配置](https://developer.d-robotics.cc/rdk_x_doc/Quick_start/configuration_wizard)
- 安装和升级TROS参考[安装和升级TROS](https://developer.d-robotics.cc/tros_doc/Quick_start/install_tros)

> **注意！请使用root用户名登录RDK X5。**
>
> **SSH登录建议** 建议PC使用Windows系统，并使用MobaXterm工具通过SSH连接RDK X5。
>

移动Solution套件版本依赖的TROS版本对应关系如下：

| 移动Solution套件版本号 | TROS版本号 |
| :---: | :---: |
| V0.0.7 | 2.5.2 |
| V0.0.6 | 2.5.2 |
| V0.0.5 | 2.5.2 |

移动Solution套件版本发布记录请查看[版本发布记录](#9-版本发布记录)章节。查看版本方法参考[查看软件版本号](#47-查看软件版本号)章节。

查看当前TROS版本命令：`apt show tros-humble`，详细参考[查看当前TROS版本](https://developer.d-robotics.cc/tros_doc/Quick_start/install_tros#%E6%9F%A5%E7%9C%8B%E5%BD%93%E5%89%8Dtrosb%E7%89%88%E6%9C%AC)。

### 4.2 环境配置

#### 配置CPU为性能模式

ViMS 的感知、SLAM 与导航均为计算密集型负载，CPU 若按负载动态调频，高负载阶段会因降频出现算力不足、帧率下降。将调度策略固定为 `performance` 使 CPU 始终运行在最高频率，保障建图与导航的实时性；命令写入 `~/.bashrc`，每次打开终端自动生效。

终端下执行以下命令：

```bash
echo "echo performance > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor" >> ~/.bashrc 
echo "echo performance > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor" >> ~/.bashrc
```

#### 配置ROS Domain ID

ROS 2 按 Domain ID 划分通信域：只有 Domain ID 相同的节点才能互相发现与通信。配置后 PC 与开发板处于同一域内正常交互，并与同一场地的其他机器人相互隔离，避免话题串扰。PC 与开发板必须配置相同的 Domain ID（`42` 为示例值，取值范围 [0, 101]）。

终端下执行以下命令：

```bash
# 使用命令export ROS_DOMAIN_ID=<your_domain_id>配置ROS Domain ID，其中<your_domain_id>的取值范围是[0, 101]
# 例如export ROS_DOMAIN_ID=42
# 将配置命令放在启动脚本中执行 
echo "export ROS_DOMAIN_ID=42" >> ~/.bashrc
```

#### 使用cyclonedds

将 ROS 2 的默认中间件（RMW）指定为 CycloneDDS。通信双方必须使用同一种 DDS 实现才能互相发现——ViMS 在开发板上按 CycloneDDS 验证部署（板端若落到默认 FastRTPS，会出现参数服务响应丢失、组件加载断链等问题），因此 PC 侧需与板端统一为 CycloneDDS。

终端下执行以下命令，将配置命令放在启动脚本中执行，使每个终端生效：

```bash
echo "export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp" >> ~/.bashrc
```

#### 关闭开发板WiFi省电模式

RDK X5 的 aic8800 WiFi 模块默认开启省电模式，会引入链路延迟抖动，长时间运行还可能触发路由器（AP）转发表异常，导致开发板与局域网内个别设备断连。进行SLAM建图、NFS挂载开发板文件系统等对链路稳定性敏感的操作前，建议关闭（软件省电标志会被 NetworkManager 每次联网重新打开，故需开机、联网两层配置）。

在RDK X5上执行以下命令：

```bash
# ① 立即关闭软件省电
iw dev wlan0 set power_save off

# ② 驱动级省电开关（重启后仍生效）
printf "options aic8800_fdrv ps_on=N\n" > /etc/modprobe.d/aic8800-ps-off.conf

# ③ 开机自动关闭软件省电
printf "[Unit]\nDescription=Disable WiFi power saving\nAfter=network.target\n\n[Service]\nType=oneshot\nExecStart=/sbin/iw dev wlan0 set power_save off\nRemainAfterExit=yes\n\n[Install]\nWantedBy=multi-user.target\n" > /etc/systemd/system/wifi-powersave-off.service
systemctl daemon-reload && systemctl enable wifi-powersave-off.service

# ④ NetworkManager 连接级省电（<connection> 为连接名，通过 nmcli device 查询）
nmcli connection modify <connection> 802-11-wireless.powersave 2
```

验证当前省电状态（前一条应输出 `Power save: off`，后一条应输出 `N`）：

```bash
iw dev wlan0 get power_save
cat /sys/module/aic8800_fdrv/parameters/ps_on
```

> **提示**
>
> 1. 上述配置重启后自动保持，无需重复执行；若曾通过 `ifconfig wlan0 down/up` 等绕过 NetworkManager 的方式重连WiFi，需补执行一次 `iw dev wlan0 set power_save off`。
> 2. 关闭省电约增加零点几瓦功耗，电池供电的移动场景需自行权衡；`iw` 位于 `/sbin/iw`。

#### 关闭系统更新自启动

RDK X5 的系统镜像为桌面版（Xubuntu），并默认开机自动登录桌面用户 `sunrise`。每次开机后桌面会话会自启动 `update-notifier`，它检测到可用更新时会自动拉起 `update-manager`。这两个进程与 ViMS 无关，会占用开发板的 CPU 与内存，建议关闭。

在RDK X5上执行以下命令（以桌面自动登录用户 `sunrise` 为例，其他用户替换路径中的用户名）：

```bash
# ① 在桌面用户的自启动目录放置同名配置，覆盖系统默认项；重启后不再随桌面会话启动
mkdir -p /home/sunrise/.config/autostart
printf "[Desktop Entry]\nType=Application\nName=Update Notifier\nHidden=true\nX-GNOME-Autostart-enabled=false\n" > /home/sunrise/.config/autostart/update-notifier.desktop
chown -R sunrise:sunrise /home/sunrise/.config/autostart

# ② 结束当前已在运行的进程（①重启后才生效）
pkill -u sunrise -x update-notifier
pkill -u sunrise -f "^/usr/bin/python3 /usr/bin/update-manager"
```

验证（重启后执行，两条命令均无输出表示已关闭）：

```bash
pgrep -x update-notifier
pgrep -f "^/usr/bin/python3 /usr/bin/update-manager"
```

> **提示**
>
> 1. 该配置只关闭更新检查器的开机自启动，不影响手动更新（`apt` 或从桌面菜单打开更新器）；如需恢复，删除 `/home/sunrise/.config/autostart/update-notifier.desktop` 后重新登录即可。
> 2. 配置文件中的 `Name` 为桌面启动项规范的必填项，不能省略；可用 `desktop-file-validate <文件>` 校验，无输出即合规。
> 3. 执行②后进程退出需要一两秒，紧接着执行验证命令可能仍会看到 `update-notifier` 的进程号，稍后复查即可；是否不再自启动以重启后的验证结果为准。不重启也可以验证：执行 `systemctl restart lightdm` 重建桌面会话（会断开正在使用的桌面），约两分钟后再执行上面的验证命令，两条均无输出即生效。

### 4.3 安装依赖

#### 安装ROS功能包

在RDK X5上执行如下命令，安装必要的软件:

```bash
apt update 
apt upgrade -y 
apt install ros-dev-tools ros-humble-cyclonedds* ros-humble-rmw-cyclonedds* ros-humble-rviz* ros-humble-rtabmap* ros-humble-octomap-rviz-plugins ros-humble-teleop-twist-keyboard ros-humble-nav* ros-humble-robot-localization ros-humble-foxglove-bridge ros-humble-joy-linux ros-humble-teleop-twist-joy -y
```

> **提示**
>
> 1. 如遇到执行apt命令速度慢的问题，可以尝试使用社区中广受好评的第三方ROS安装工具，例如“小鱼的一键安装系列”（FishROS）。这些工具通常会处理好软件源配置、依赖安装等繁琐步骤。
> 2. 例如使用“小鱼的一键安装系列”更新软件源命令：wget http://fishros.com/install -O fishros && bash fishros，选择[5] 一键配置:系统源，后续根据提示进行选择。
> 3. 配置完成后如果遇到apt安装ROS2包失败，请更新ros签名：sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg。

#### 安装yq

安装yq，用于处理 YAML 的命令行工具。

```bash
wget https://github.com/mikefarah/yq/releases/latest/download/yq_linux_arm64 -O /usr/local/bin/yq 
chmod +x /usr/local/bin/yq 
yq --version
```

### 4.4 安装移动Solution

下载移动Solution安装包后，请先校验安装包完整性（基于官方发布的 SHA-256 校验和，检测下载不完整或被篡改），校验通过后再解压到 `/userdata/vims/install`。

```bash
mkdir /userdata/vims
mkdir /userdata/rtabmap
cd /userdata/vims

# 1) 先取官方基准校验和（KB 级小文件，不必下整包）
wget https://archive.d-robotics.cc/TogetheROS/files/vision_mobile_solution/install-vims-v0.0.7.tar.gz.sha256

# 2) 下载安装包
wget https://archive.d-robotics.cc/TogetheROS/files/vision_mobile_solution/install-vims-v0.0.7.tar.gz

# 3) 校验完整性：输出 "install-vims-v0.0.7.tar.gz: OK" 即通过；FAILED 则删除后重新下载
sha256sum -c install-vims-v0.0.7.tar.gz.sha256

# 4) 校验通过后再解压（解压到 /userdata/vims/install）
tar -zxvf /userdata/vims/install-vims-v0.0.7.tar.gz -C /userdata/vims
```

### 4.5 配置相机

#### 更新驱动

基于**RDK X5 3.5.0**版本系统，使用以下3个安装包更新驱动（拷贝到X5后使用dpkg -i hobot-*安装）。

```bash
wget https://archive.d-robotics.cc/TogetheROS/files/vision_mobile_solution/deb/hobot-kernel-headers_3.0.4-20260514041655_arm64.deb
wget https://archive.d-robotics.cc/TogetheROS/files/vision_mobile_solution/deb/hobot-boot_3.1.0-20260514041708_arm64.deb
wget https://archive.d-robotics.cc/TogetheROS/files/vision_mobile_solution/deb/hobot-dtb_3.0.8-20260514041655_arm64.deb
sudo dpkg -i hobot-kernel-headers_3.0.4-20260514041655_arm64.deb hobot-boot_3.1.0-20260514041708_arm64.deb hobot-dtb_3.0.8-20260514041655_arm64.deb
```

#### 连接硬件

参考[4.2. 硬件连接](https://developer.d-robotics.cc/tros_doc/boxs/spatial/stereo_imu_cam?p=RDK+X5#42-%E7%A1%AC%E4%BB%B6%E8%BF%9E%E6%8E%A5)。

#### 配置软件

参考[RDK X5配置](https://developer.d-robotics.cc/tros_doc/boxs/spatial/stereo_imu_cam?p=RDK+X5#43-rdk-x5-%E9%85%8D%E7%BD%AE)。

### 4.6 配置生效

reboot重启RDK X5，使配置生效。

### 4.7 查看软件版本号

软件安装完成后，RDK X5终端输入如下命令，查看套件版本号：

```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash
grep "<version>" `ros2 pkg prefix tros_vision_nav --share`/package.xml
```

输出如下信息（以0.0.1版本为例）：

<img src="images/image_012.png" width="600">

### 4.8 使用 Foxglove 展示

Foxglove 是面向机器人开发者的数据平台，帮助开发者在整个数据生命周期中快速构建、监控和改进机器人，支持机器人数据的采集、排查、调试和回放分析。

本章节介绍如何配置和使用Foxglove，详细的配置和使用说明请参考 [Foxglove 官网](https://foxglove.dev/) 和 [官方使用文档](https://docs.foxglove.dev/)。

1. PC 浏览器（chrome/firefox/edge）输入 (https://foxglove.dev/studio) ， 进入 foxglove 官网（除了在浏览器上展示，也可以下载 Foxglove 桌面版）：

   <img src="images/foxglove_guide_1.png" width="800">

2. 首次使用需要注册，可使用谷歌账号或第三方邮箱进行注册：

   <img src="images/foxglove_guide_11.png" width="800">

3. 从RDK上移动solution的安装路径中下载 foxglove layout 配置文件，并参考Foxglove使用文档将配置导入到foxglove studio。

   foxglove layout 配置文件在RDK上的位置：

   ```bash
   source /opt/tros/humble/local_setup.bash
   source /userdata/vims/install/local_setup.bash
   ls `ros2 pkg prefix tros_vision_nav --share`/params/vims-foxglove-layout.json
   ```

   配置导入方法（右上角下拉菜单）：

   <img src="images/foxglove_guide_import_layout.png" width="400">

4. RDK X5上运行如下命令，启动foxglove bridge（若已启动solution，foxglove bridge会随栈自动启动，请跳过本步——重复启动会因8765端口被占用而失败）：

   ```bash
   source /opt/tros/humble/local_setup.bash
   source /userdata/vims/install/local_setup.bash
   ros2 run foxglove_bridge foxglove_bridge
   ```

5. PC端foxglove studio连接RDK（其中192.168.66.191为RDK X5的IP地址，使用时请替换为实际IP地址）：

   <img src="images/foxglove-pc-openning.png" width="800">

连接成功后，RDK X5运行foxglove bridge的终端会输出`publishing connection graph`日志信息。

> **提示**
>
> - 移动solution支持使用rviz和foxglove进行数据可视化，启动时使用`run_rviz`和`run_foxglove`参数进行开关。`params.yaml`中默认`run_rviz=False run_foxglove=True`，即**默认使用Foxglove**并自动启动foxglove bridge。
> - 例如启动时`run_rviz=False run_foxglove=True`表示使用foxglove进行数据可视化，将会自动启动 foxglove bridge 。`run_rviz=True run_foxglove=False`表示使用rviz进行数据可视化（本手册各示例命令均按 Foxglove 方式显式指定）。
> - 单独调试rviz显示配置的方法，参考FAQ「只启动rviz」章节。


## 5. 基础功能测试

测试双目数据采集、深度估计、双目视野遮挡检查与底盘驱动。

### 5.1 双目数据采集和深度估计

安装完成双目相机后，RDK X5上运行如下命令，启动双目数据采集和深度估计：

```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash 
ros2 launch hobot_stereonet stereonet_model_web_visual_component_v2.4_int16_uncertainty.launch.py \
mipi_image_width:=640 mipi_image_height:=352 mipi_rotation:=0.0 mipi_cal_alpha:=0.0 \
need_rectify:=False mipi_image_framerate:=20.0
```

启动成功后，运行终端输出帧率统计信息（左下图）。PC端打开网页浏览器查看左目RGB图和深度图（右下图），在浏览器输入 `http://ip:8000` (图中IP为RDK的WIFI IP地址，例如192.168.1.100)。

| 运行终端输出的帧率统计信息 | PC端网页浏览器查看左目RGB图（上）和深度图（下） |
| :---: | :---: |
| <img src="images/image_019.png" height="200"> | <img src="images/image_020.png" height="200"> |

如果启动失败，请参考[双目深度算法使用手册](https://developer.d-robotics.cc/tros_doc/boxs/spatial/hobot_stereonet?p=RDK+X5)排查问题。

> **如何验证双目相机的左右目是否连接正确** 
当相机的左右目接反时，程序能够正常运行，但是会导致深度估计错误。
遮住相机的左目，如果网页浏览器上显示的RGB图被遮挡，说明左右目接线正确。正确接线时，遮住左目图的现象如下：
>

| 遮住左目相机 | 网页浏览器上显示的RGB图被遮挡 |
| :---: | :---: |
| <img src="images/image_021.jpg" height="300"> | <img src="images/image_022.png" height="300"> |

### 5.2 双目视野遮挡检查

检查相机安装后机器人本体是否遮挡双目视野：若本体进入相机视野，图像边缘会拍摄到机器人本体，影响VIO算法效果。

安装完成双目相机后，RDK X5上运行如下命令，启动双目图像采集与网页显示（仅采集图像，无需启动深度估计）：

```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash
ros2 launch mipi_cam mipi_cam_dual_channel_websocket.launch.py mipi_gdc_enable:=False mipi_image_width:=544 mipi_image_height:=640
```

启动成功后，PC端打开网页浏览器输入 `http://ip:8000`（IP为RDK的WIFI IP地址，例如192.168.1.100），查看左右目拼接图像。

<img src="images/web_stereo_raw.png" width="800">

检查拼接图像的边缘与四角是否出现机器人本体（如底盘、线束、安装结构件）：
- 未出现本体：相机安装无视野遮挡，检查通过；
- 出现本体：调整相机安装位置或角度后重新检查。

### 5.3 底盘驱动测试

检查底盘驱动与运动控制链路：键盘发送的速度指令能正确驱动机器人直行与转向，确认底盘硬件连接与软件安装正常。

RDK X5上运行如下命令，启动底盘驱动：

```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash
ros2 launch originbot_base originbot.launch.py
```

打开RDK X5新的终端，运行如下命令，启动键盘控制功能包：

```bash
source /opt/tros/humble/local_setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

**测试**

按键盘控制键发送指令（`i`=前进、`,`=后退、`j`=原地左转、`l`=原地右转），检查机器人运动是否与指令一致：
- 前进/后退：机器人沿直线平稳移动，方向与指令一致；
- 左转/右转：机器人原地旋转，转向与指令一致。

机器人按指令正确直行与左右旋转，说明底盘驱动测试通过；若无响应或运动方向异常，参考[8. 适配其他底盘](#8-适配其他底盘)章节检查硬件连接与底盘适配。

## 6. 外参标定

以下两种情况下，需要重新执行标定：
- 首次使用安装包，或者重新更新了安装包。
- 双目相机安装位置发生了变化。

### 6.1 相机和底盘外参标定（粗标定）

本章节介绍不依赖标定治具的情况下，实现相机和底盘之间x, y, z, roll, pitch外参的快速粗标定。
此方法无法标定yaw角，如果相机和底盘之间yaw角较大，或者对标定精度有极高要求，请参考[相机和底盘外参标定（高精度标定）](guides/calibration.html)进行标定。

简单、快速的粗标定能够满足基本使用需求，建议采用此标定方法。

#### 标定平移向量XY
使用尺子测量相机左目和底盘base_footprint之间的XY偏移（右手坐标系，X为机器人朝向的正前方，Y向左，Z向上）。
标定参数说明和标定方法，及其和配置参数的对应关系，示例工装的标定结果如下表：

| 标定参数 | 说明 | 配置参数 | 标定结果 |
| :---: | :---: | :---: | :---: |
| X偏移 | 双目相机左目相对于底盘两个轮子连线，X方向的偏移 | robot_to_camera_x | 0.105m |
| Y偏移 | 双目相机左目相对于底盘两个轮子连线的中心点，Y方向的偏移 | robot_to_camera_y | 0.018m |

<img src="images/originbot_cam70mm.jpg" width="300">

修改配置文件中calibration的参数，设置平移向量：

```bash
# 打开配置文件
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash 
vi `ros2 pkg prefix tros_vision_nav --share`/params/params.yaml
# 使用标定结果设置 robot_to_camera_x  robot_to_camera_y
```

#### 标定旋转矩阵和平移向量Z

**准备环境**

将机器放置在平整地面上，前方1m范围内，左边、右边0.5m范围内没有任何障碍物。

#### 启动标定程序

打开RDK终端，启动环境感知：

```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash 
YAML_CONFIG_FILE=`ros2 pkg prefix tros_vision_nav --share`/params/params.yaml \
stereonet_pub_web=True run_perc=False run_slam=False run_nav=False run_explore=False run_mask_depth=False \
pcl_process_mode=1 pcl_in_pcl_frame_id=camera_link pcl_out_pcl_frame_id=camera_link \
pcl_filter_max_x=1.0 pcl_filter_max_y=0.5 pcl_filter_min_y=-0.5 pcl_filter_min_z=-1.0 max_obstacle_height=2.0 \
run_rviz=False run_foxglove=True \
bash `ros2 pkg prefix tros_vision_nav --share`/launch/run_launch.sh
```

Foxglove上，将三维面板的参考系（Fixed frame / Display frame）设置为base_footprint，在话题列表勾选`/object_point_cloud`，并点击三维面板右上角的3D图标，移动底盘，确保Foxglove上渲染的点云是平面。
 <img src="images/image_027.png" height="450" width="800"> 

#### 更新标定参数
RDK终端将会打印如下标定结果信息：

```bash
[tros_container-2] [WARN] [1776682622.617492624] [pcl_filter]: Sensor Roll: 0.014, 0.792°, Pitch: 0.133, 7.622°, Camera Height: 0.146 m 
[tros_container-2] [WARN] [1776682622.617754583] [pcl_filter]: You can set tf with cmd: 'run tf2_ros static_transform_publisher --roll -0.014 --pitch -0.133 --x 0.0 --y 0.0 --z 0.146 --frame-id base_footprint --child-frame-id camera_link'
```

说明标定出来的相机距离地面高度（Camera Height）为0.146 m。

- **方法一（动态生效）**：可直接在终端中执行上述 `run tf2_ros static_transform_publisher` 命令，标定参数将立即生效。该方式适用于临时调试，重启后失效。
  
- **方法二（永久生效）**：修改配置文件中calibration的参数，使用log中run tf2_ros static_transform_publisher提示的`--roll`和`--pitch`设置旋转矩阵，使用Camera Height（`--z`）设置robot_to_camera_z：

```bash
# 打开配置文件
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash 
vi `ros2 pkg prefix tros_vision_nav --share`/params/params.yaml
# 使用标定结果中的 --roll 和 --pitch 设置 robot_to_camera_roll robot_to_camera_pitch
# 使用Camera Height（--z）设置robot_to_camera_z
```

#### 使用（验证）标定参数
停止终端下的程序，将机器放置在平整地面上，前方1m范围内，左边、右边0.5m范围内没有任何障碍物。运行如下命令：

```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash 
YAML_CONFIG_FILE=`ros2 pkg prefix tros_vision_nav --share`/params/params.yaml \
stereonet_pub_web=True pcl_en_debug=True run_perc=False run_slam=False run_nav=False run_explore=False run_mask_depth=False \
pcl_filter_max_y=0.5 pcl_filter_min_y=-0.5 \
run_rviz=False run_foxglove=True \
bash `ros2 pkg prefix tros_vision_nav --share`/launch/run_launch.sh
```

终端输出如下log，说明标定正确：

<img src="images/image_028.png" width="600">

Foxglove上，将三维面板的参考系（Fixed frame / Display frame）设置为base_link/base_footprint，在话题列表勾选`/object_point_cloud`，并点击三维面板右上角的3D图标。在机器人前方摆放障碍物，可以看到识别出的纸巾盒和水杯两种障碍物的点云：
 <img src="images/image_030.png" height="450" width="800"> 

### 6.2 底盘高度标定
通过标定，得到底盘的高度，用于过滤高于底盘的障碍物，使机器人能够从高于底盘的障碍物下方通过（例如从桌子下面穿过）。不同工装对应的参数不同。

**开始标定**

底盘安装完成后，使用尺子测量底盘最上方和地面之间的高度。例如对于如下图工装，测量出来的底盘高度为0.19m。为了使机器人能够顺利从高于底盘的障碍物下方通过，选取0.22m作为底盘高度。

<img src="images/image_031.jpg" width="300">

标定出来的参数用于设置配置文件中参数：rtabmap_Grid_MaxObstacleHeight:="'0.22'" max_obstacle_height:=0.22。

```bash
# 打开配置文件
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash 
vi `ros2 pkg prefix tros_vision_nav --share`/params/params.yaml
# 使用标定结果设置 rtabmap_Grid_MaxObstacleHeight max_obstacle_height
```

#### 使用（验证）标定参数
在机器人正前方，摆放不同高度障碍物，用于验证标定结果。
打开RDK X5终端，运行如下命令，包含环境感知，Foxglove可视化：

```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash
YAML_CONFIG_FILE=`ros2 pkg prefix tros_vision_nav --share`/params/params.yaml \
stereonet_pub_web=True localization=False run_nav=False run_explore=False rtabmap_Grid_3D="'true'" \
run_rviz=False run_foxglove=True \
bash `ros2 pkg prefix tros_vision_nav --share`/launch/run_launch.sh
```

Foxglove上，在话题列表勾选`/object_point_cloud`打开障碍物点云的渲染，并将点大小调至可辨识的大小，如下图：

<img src="images/image_033.png" height="450" width="800">

其中障碍物1和障碍物2的离地高度低于阈值0.22m，障碍物3整个区域的离地高度高于阈值0.22m。可以看到地图只有障碍物1和障碍物2的渲染，无障碍物3，说明标定参数生效。

## 7. 应用示例

本章节介绍使用移动底盘运行VSLAM、导航和避障等示例的方法。

如果您没有移动底盘，仍然能够运行VSLAM（VIO和3D建图）示例，具体方法参考[手持建图](#75-手持建图)章节。

### 7.1 Checklist

运行应用示例前，请先检查是否已经完成必要的基础配置项，并已更新到配置文件：

```bash
`ros2 pkg prefix tros_vision_nav --share`/params/params.yaml
```

| 基础配置项 | 参数 | 配置方法 |
| :---: | :---: | :---: |
| 相机和底盘外参 | robot_to_camera_x <br> robot_to_camera_y <br> robot_to_camera_z <br> robot_to_camera_roll <br> robot_to_camera_pitch | [相机和底盘外参标定](#61-相机和底盘外参标定粗标定)章节 |
| 底盘高度 | rtabmap_Grid_MaxObstacleHeight <br> max_obstacle_height | [底盘高度标定](#62-底盘高度标定)章节 |
| 验证标定参数 | —— | [相机和底盘外参标定](#61-相机和底盘外参标定粗标定)章节中【使用（验证）标定参数】小节 |

> **提示**
>
> 如未使用套件默认的硬件，即存在如下任意一种情况，请完成下面表格中的**额外配置项**。
> 1. 未使用 OriginBot 底盘
> 2. 未使用 RDK Stereo Camera GS130WI（70mm 基线(带IMU)双目相机）
> 3. 未使用 VIO （vio模式），使用轮式里程计（wheel模式）

| 额外配置项 | 参数 | 配置方法 |
| :---: | :---: | :---: |
| 底盘类型 | robot_base | 根据机器人底盘类型选择 |
| 相机参数 | mipi_rotation | RDK Stereo Camera GS130WI（70mm 基线(带IMU)双目相机）设置为0.0，80mm基线（不带IMU）双目相机设置为90.0 |
| 里程计类型 | odom_type | wheel/vio |
| 运动类型 | rtabmap_Reg_Force3DoF | vio 模式设置 False，wheel 模式选择 True |
| 运动类型 | rtabmap_Mem_UseOdomGravity | vio 模式设置 True，wheel 模式选择 False |

> **提示**
>
> 如需了解更详细的常用模式配置说明，请参考 [FAQ - 常用模式配置](faq.html)。

> **注意：** 
1. 基于点云的通用障碍物识别算法，默认开启了自适应阈值（`params.yaml`配置文件中的`en_pcl_filter_min_z_auto_adjust`配置项），即启动时自动计算并更新阈值。 
2. 启动时要求机器放置在**平整、无反光**地面上，地面上可以存在障碍物，但是机器人正前方[0.3米, 1.0米]范围内至少存在一块15cm*15cm的无障碍物区域。
>

### 7.2 双目视觉里程计（VIO）
本章节介绍如何启动双目视觉里程计，并可视化机器人的移动轨迹。

VIO 示例按以下 3 步顺序进行，从启动 VIO 开始，到遥控机器人验证轨迹结束。建议对照下表逐项核对每一步的完成标志，避免遗漏步骤；各步骤的详细操作见后续小节。

```mermaid
flowchart TD
    s1["1 启动VIO"]
    s2["2 配置Foxglove"]
    s3["3 远程操纵测试"]
    finish["完成"]

    s1 --> s2 --> s3 --> finish
```

| 步骤 | 功能 | 操作 | 完成标志（核对项） |
| :---: | --- | --- | --- |
| [1 启动VIO](#1-启动vio) | 启动双目深度估计与 VIO，输出里程计与轨迹话题 | 终端运行启动命令（不含 SLAM、导航、探索） | 终端无报错；foxglove bridge 随 solution 自动运行 |
| [2 配置Foxglove](#2-配置foxglove) | 连接 Foxglove 并显示 VIO 轨迹 | 连接 RDK X5 并导入 layout；勾选 `/drobotics_vio/pathimu`；参考系设为 `base_link` | bridge 终端输出 `publishing connection graph`；3D 面板参考系为 `base_link` |
| [3 远程操纵测试](#3-远程操纵测试) | 遥控机器人移动，验证 VIO 轨迹渲染 | 用「远程操纵」面板方向键控制机器人移动 | Foxglove 上渲染出机器人移动轨迹（`/drobotics_vio/pathimu`） |

> **提示**
>
> 第 2 步勾选 `/drobotics_vio/pathimu` 是第 3 步看到轨迹的前提：默认布局不显示轨迹，未勾选不会渲染。

#### 1 启动VIO

打开RDK X5终端，运行如下命令，包含双目深度估计，VIO，Foxglove可视化：

```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash
YAML_CONFIG_FILE=`ros2 pkg prefix tros_vision_nav --share`/params/params.yaml \
odom_type=vio stereonet_pub_web=True run_pcl2grid=False \
run_perc=False run_slam=False run_nav=False run_explore=False run_mask_depth=False \
bash `ros2 pkg prefix tros_vision_nav --share`/launch/run_launch.sh
```

#### 2 配置Foxglove
启动后foxglove bridge会随solution自动运行，无需手动启动。

1. PC端打开 Foxglove Studio 连接 RDK X5，并导入套件自带的 layout 配置文件，方法见 [4.8 使用 Foxglove 展示](#48-使用-foxglove-展示) 章节。
2. 在3D面板左侧**话题**列表中勾选`/drobotics_vio/pathimu`，显示VIO轨迹。
3. 将3D面板**参考系**的 `Fixed frame` 和 `Display frame` 设置为 `base_link` 。

#### 3 远程操纵测试
导入套件layout后，Foxglove中已包含「远程操纵」面板，无需额外配置。使用该面板遥控机器人移动：点击方向键控制机器人前进、后退、左转、右转，松开后停止。

面板以 10 Hz 向 `/cmd_vel` 话题发布 `geometry_msgs/Twist` 速度指令，各方向对应的速度为：

| 方向键 | 速度 |
| :---: | :--- |
| ▲（前进） | 线速度 x = 0.3 m/s |
| ▼（后退） | 线速度 x = −0.3 m/s |
| ◀（左转） | 角速度 z = 0.8 rad/s |
| ▶（右转） | 角速度 z = −0.8 rad/s |

**测试**

使用「远程操纵」面板遥控机器人移动，Foxglove 上将会渲染机器人移动轨迹（即「配置Foxglove」第 2 步勾选的 `/drobotics_vio/pathimu` VIO 轨迹；默认布局不显示轨迹，未勾选则不会渲染）：

<img src="images/vio.gif" width="900">

### 7.3 VSLAM建图

本章节介绍如何使用VSLAM生成用于导航的2D地图。

建图按以下 7 步顺序进行，从启动 solution 开始，到退出 solution 保存地图结束；其中 7 为可选步骤，仅在已有地图需要补充新增区域时执行。建议对照下表逐项核对每一步的完成标志，避免遗漏步骤；各步骤的详细操作见后续小节。

```mermaid
flowchart TD
    s1["1 建图模式启动移动solution"]
    s2["2 启动建图（自主建图 / 手动控制）"]
    s3["3 停止建图（Stop）"]
    s4["4 优化地图（StartOptimizeMap）"]
    v4{"4 优化结果"}
    s5{"5 检查地图"}
    s6["6 保存地图（Ctrl-C 退出）"]
    s7["7 续建地图（可选）"]
    finish["完成"]

    s1 --> s2 --> s3 --> s4 --> v4
    v4 -- "failed：重新优化" --> s4
    v4 -- done --> s5
    s5 -- "有错误：再次优化" --> s4
    s5 -- "仍有错误：删库重建" --> s1
    s5 -- "无错误" --> s6
    s6 -- "需补充新增区域" --> s7
    s6 -- "无需续建" --> finish
    s7 --> finish
```

| 步骤 | 功能 | 操作 | 完成标志（核对项） |
| :---: | --- | --- | --- |
| [1 启动solution](#1-启动solution) | 以建图模式启动移动solution | 终端运行启动命令（`localization=False` 建图模式；重建地图时先删除旧地图） | Foxglove 渲染出地图；`/explore/status` 面板 `data` 为 `IDLE`；`/tros_diagnostics` 面板显示 `slam: MAPPING` |
| [2 启动建图](#2-启动建图) | 行走采集环境数据，构建覆盖所需区域的地图 | 点击 `StartMapping` 自主探索，或用「远程操纵」面板 / 键盘手动控制建图 | 地图逐步扩展，覆盖需要导航的区域 |
| [3 停止建图](#3-停止建图) | 结束建图任务，使地图优化可以启动 | 点击 `Stop` | `/explore/status` 面板 `data` 回到 `IDLE` |
| [4 优化地图](#4-优化地图) | 补拍关键帧并巡访全图，提升地图质量 | 点击 `StartOptimizeMap`（自动分两阶段：先在已建图区域内走访补拍关键帧，再对全图巡访） | 日志面板显示 `map optimize done`（`running` 表示进行中，`failed` 需排除原因后重试） |
| [5 检查地图](#5-检查地图) | 确认地图无明显错误，决定保存还是再优化 / 重建 | 在 Foxglove 上检查地图是否有偏移或明显错误 | 无明显错误；有错误则再次执行 4，多次优化后仍有错误则删除旧地图回到 1 |
| [6 保存地图](#6-保存地图) | 退出移动solution，把地图写入本地供定位导航使用 | 在启动终端按 `Ctrl-C`，等待程序退出 | 终端退出，地图已写入 `/userdata/rtabmap/office.db` |
| [7 续建地图](#7-续建地图) | 在已有地图的基础上，对场景中新增区域继续建图 | 备份地图后保留旧地图、以建图模式重新启动，并按 2 ～ 6 重新建图到保存 | 新增区域建出并与旧地图拼接（子图连通数 `connected N/N`）；地图写回 `/userdata/rtabmap/office.db` |

> **提示**
>
> 1. 3 必须在 4 之前完成：自主探索未停止时点击 `StartOptimizeMap` 会被拒绝，需先点击 `Stop`；采用手动控制建图时可不点 `Stop` 直接进入 4。
> 2. 6 必须用 `Ctrl-C` 优雅退出，请勿直接断电或 `kill -9` 强杀，否则可能丢失地图数据。

#### 1 启动solution

打开RDK X5终端，运行如下命令，包含环境感知，VSLAM，导航，自主探索建图，Foxglove可视化：

```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash
mkdir -p /userdata/rtabmap/ 

# 删除旧地图文件（重建地图时执行；明确列出三个文件，避免 office.db* 连带删除备份）
rm -f /userdata/rtabmap/office.db /userdata/rtabmap/office.db-shm /userdata/rtabmap/office.db-wal

YAML_CONFIG_FILE=`ros2 pkg prefix tros_vision_nav --share`/params/params.yaml \
localization=False \
bash `ros2 pkg prefix tros_vision_nav --share`/launch/run_launch.sh
```

启动完成后 Foxglove 端的渲染：

<img src="images/image_040.png" width="900">

建图涉及的面板如下（面板布局见上图）：

| 面板 | 作用 |
| :--- | :--- |
| `StartMapping` | 启动自主探索建图：机器人开始驶向地图边界（前沿） |
| `StartOptimizeMap` | 启动地图优化：在已建图区域内行驶补充收集关键帧，提升地图质量 |
| `Stop` | 停止当前任务（探索建图 / 地图优化）：取消当前导航目标，状态回到 `IDLE` |
| `Pause` | 暂停探索：当前探索目标位置加入灰名单 |
| `Resume` | 继续探索：选择一个新的目标位置继续探索 |
| `/explore/status` | 显示探索状态与事件：`IDLE`（待启动）/ `EXPLORING`（探索中）/ `PAUSED`（暂停），以及每个导航目标的开始/结果事件 |
| `/tros_diagnostics` | 显示建图统计：`slam: MAPPING`（当前为建图模式）、子图连通数、`map known area`（已建图面积）、`unlc traj`（未闭合轨迹长度）等 |
| `远程操纵` | 手动遥控机器人前后左右移动（发布 `/cmd_vel`），用于手动控制建图 |
| `/image_jpeg` | 相机实时画面 |

> **提示**
>
> 1. 启动建图必须显式指定 `localization=False`（`params.yaml` 默认 `localization: True`），**开启建图模式**。
> 2. 判断当前是建图模式还是定位模式：看 Foxglove `/tros_diagnostics` 面板统计行中的 `slam: MAPPING`（建图模式）或 `slam: LOCALIZATION`（定位模式），该字段来自 SLAM 节点 rtabmap 的实时状态并持续刷新；没有 Foxglove 时，在开发板终端执行 `ros2 param get /rtabmap Mem/IncrementalMemory`，返回值为 `true`（不区分大小写）即建图模式、`false` 即定位模式。
> 3. 默认使用 PC 端 Foxglove 进行渲染，Foxglove 连接开发板的方法见 [4.8 使用 Foxglove 展示](#48-使用-foxglove-展示)。将3D面板**参考系**的 `Fixed frame` 和 `Display frame` 设置为 `map` 。
> 4. 当Foxglove上渲染出地图，并且`/explore/status`面板的`data`为IDLE时，表示启动完成，可以开始启动自主探索建图或手动遥控建图（方法参考后续章节）。
> 5. 建图过程中，Foxglove上`tros_diagnostics`面板会显示当前地图面积（map known area）并实时刷新。
> 6. 默认关闭3D建图，启动建图时使用参数打开：`rtabmap_Grid_3D="'true'"`。开启3D建图将会导致回环检测速度显著变慢，请根据实际需求选择是否开启3D建图。

#### 2 启动建图

建图有两种方式，可单独使用，也可交替使用：

##### 自主探索建图

通过`StartMapping`面板启动自主探索建图后， Foxglove 端的渲染：

<img src="images/image_042.png" width="900">

> **提示**
>
> 自主探索建图过程中，选择Pause（暂停）按键将会暂停探索，并将本次探索目标位置加入灰名单，选择Resume（继续）按键将会选择一个新的目标位置进行探索。如果需要跳过当前探索目标，可以使用Pause（暂停）功能。

##### 手动控制建图

**方式一：Foxglove「远程操纵」面板**

使用 Foxglove 中的「远程操纵」面板遥控机器人移动实现建图（面板布局见上图）：点击方向键控制机器人前进、后退、左转、右转，松开后停止。

面板以 10 Hz 向 `/cmd_vel` 话题发布 `geometry_msgs/Twist` 速度指令，各方向对应的速度为：

| 方向键 | 速度 |
| :---: | :--- |
| ▲（前进） | 线速度 x = 0.3 m/s |
| ▼（后退） | 线速度 x = −0.3 m/s |
| ◀（左转） | 角速度 z = 0.8 rad/s |
| ▶（右转） | 角速度 z = −0.8 rad/s |

**方式二：键盘控制**

打开终端，启动键盘控制功能包，发布 `/cmd_vel` 话题，使用键盘控制机器人移动实现建图：

```bash
source /opt/tros/humble/local_setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard 
```

#### 3 停止建图

点击 `Stop` 面板停止建图：取消当前导航目标，探索状态回到 `IDLE`。

> **提示**
>
> 采用自主探索建图时，本步必须在地图优化前完成——自主探索未停止时点击 `StartOptimizeMap` 会被拒绝。采用手动控制建图时没有在跑的探索任务，可跳过本步直接进入 4 优化地图。

#### 4 优化地图

地图优化在已建图区域内行驶补充收集关键帧，提升地图质量。点击 `StartOptimizeMap` 面板启动，优化自动分两个阶段执行——先在已建图区域内走访补拍关键帧，再对全图巡访一遍。

优化进度与结果通过 Foxglove 的 `/explore/status` 面板回执判断：显示 `map optimize running` 表示优化已在进行中；显示 `map optimize done` 表示两个阶段全部完成、优化成功，可进入 5 检查地图；显示 `map optimize failed` 表示优化未完整执行（例如部分区域无法到达，或中途被 `Stop` 停止），排除原因后可再次点击 `StartOptimizeMap` 重新优化。

> **提示**
>
> 1. 优化进行中，`/explore/status` 面板会滚动显示走访进度（如 `SEARCHING_KEYFRAMES`、`goal_result=…`），`/explore/search_status` 面板显示第二阶段的全图巡访进度（`PATROL:n/N`）；这些都不是终态，完成与否只认 `map optimize done` / `map optimize failed`。
> 2. 面板只显示最新一条消息，终态可能被后续消息刷新；在日志面板过滤 `map optimize` 可回看 `running` → `done`/`failed` 的完整记录。

#### 5 检查地图

地图优化完成后，在 Foxglove 上检查地图是否存在偏移或其他明显错误：

- 无明显错误：进入 6 保存地图。
- 存在错误：回到 4 再次优化地图。
- 多次优化后仍存在错误：删除地图重新建图，删除旧地图与重新启动建图的方法见 [1 启动solution](#1-启动solution)。

#### 6 保存地图

在启动终端按 `Ctrl-C` 优雅退出，等待程序完成保存并将地图写入 `/userdata/rtabmap/office.db`。

> **提示**
>
> 请勿直接断电或 `kill -9` 强杀，否则可能丢失地图数据。

地图保存完成后，即可进入 [7.4 导航和避障](#74-导航和避障) 使用该地图启动定位导航；如需在已有地图上补充新增区域，见 [7 续建地图](#7-续建地图)。

#### 7 续建地图

本步为可选步骤，介绍在已有地图的基础上，对场景中新增区域（例如新开放的房间）继续建图的方法。续建不删除 [6 保存地图](#6-保存地图) 保存的地图 `/userdata/rtabmap/office.db`：启动时加载已有地图，新增区域建到同一张地图上。

续建与首次建图的区别只在启动环节，其余步骤相同：

| 步骤 | 功能 | 操作 | 完成标志（核对项） |
| :---: | --- | --- | --- |
| [备份地图](#备份地图) | 保留续建前的地图，续建结果不理想时可恢复 | 执行备份命令 | `/userdata/rtabmap/` 下生成 `office.db.bak_<时间>` |
| [启动solution](#启动solution保留旧地图) | 以建图模式加载已有地图 | 不删除旧地图，其余与首次建图相同 | Foxglove 渲染出机器人周围的地图（已有地图此时不显示，属正常现象，与本次建图拼接后重新显示）；`/tros_diagnostics` 面板显示 `slam: MAPPING`，子图连通数为 `not connected 1/N`；`/explore/status` 面板 `data` 为 `IDLE` |
| [2 启动建图](#2-启动建图) | 对新增区域建图 | 从已建图区域出发，点击 `StartMapping` 自主探索建图，或手动控制建图 | 新增区域逐步建出；`/tros_diagnostics` 面板子图连通数显示 `connected N/N` |
| [3 停止建图](#3-停止建图) ～ [6 保存地图](#6-保存地图) | 停止建图、优化地图、检查地图并保存 | 依次执行 | 同各步完成标志；地图写回 `/userdata/rtabmap/office.db` |

##### 备份地图

续建前，先确认 solution 已退出、地图已保存（见 [6 保存地图](#6-保存地图)），再执行以下命令备份地图：

```bash
cp -p /userdata/rtabmap/office.db /userdata/rtabmap/office.db.bak_$(date +%Y%m%d_%H%M%S)
```

续建结果不理想时，先按 `Ctrl-C` 退出 solution，再用备份文件覆盖原地图，即可恢复续建前的地图：

```bash
cp -p /userdata/rtabmap/office.db.bak_<时间> /userdata/rtabmap/office.db
```

##### 启动solution（保留旧地图）

将机器人放置在已建图区域内，运行如下命令启动（与首次建图相同，但不包含删除旧地图的命令）：

```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash
mkdir -p /userdata/rtabmap/ 

YAML_CONFIG_FILE=`ros2 pkg prefix tros_vision_nav --share`/params/params.yaml \
localization=False \
bash `ros2 pkg prefix tros_vision_nav --share`/launch/run_launch.sh
```

> **提示**
>
> 1. 续建启动后，`/tros_diagnostics` 面板的子图连通数为 `not connected 1/N`，表示本次建图尚未与旧地图拼接。机器人静止时不会拼接；机器人移动后，系统自动将本次建图与旧地图拼接，子图连通数变为 `connected N/N`。
> 2. 保存前请确认子图连通数为 `connected N/N`：未拼接时保存，新增区域会成为地图文件中的孤立子图，不与旧地图拼接。若仍为 `not connected`，先让机器人在已建图区域内移动，待拼接后再保存。

### 7.4 导航和避障

本章节介绍如何使用已经创建好的地图进行导航和避障。

导航按以下 3 步顺序进行，从启动 solution 开始，到向目标点导航结束。建议对照下表逐项核对每一步的完成标志，避免遗漏步骤；各步骤的详细操作见后续小节。

```mermaid
flowchart TD
    s1["1 定位模式启动移动solution"]
    s2{"2 启动时重定位"}
    s3["3 导航（Publish pose）"]
    finish["完成"]

    s1 --> s2
    s2 -- 成功 --> s3
    s2 -- "失败：重新触发重定位" --> s2
    s2 -- "或重启solution" --> s1
    s3 -- "再次点击目标点可继续导航" --> s3
    s3 --> finish
```

| 步骤 | 功能 | 操作 | 完成标志（核对项） |
| :---: | --- | --- | --- |
| [1 启动solution（定位模式）](#1-启动solution定位模式) | 以定位模式启动移动solution，加载已建好的地图 | 终端运行启动命令（`localization=True`；须已有 [7.3 VSLAM建图](#73-vslam建图) 保存的 `/userdata/rtabmap/office.db`） | 启动完成；`/tros_diagnostics` 面板显示 `slam: LOCALIZATION` |
| [2 启动时重定位](#2-启动时重定位) | 在已有地图中确认机器人位置，使导航可用 | 等待系统自动重定位，无需操作 | `/explore/status` 面板显示 `Relocate successfully (largest-component anchored), time cost X seconds` |
| [3 导航](#3-导航) | 向目标点导航并自主避障 | 在 Foxglove 3D 面板工具栏选择「Publish pose」，在地图上点击目标点 | 机器人到达目标点；`/explore/status` 面板显示 `goal_result=SUCCEEDED` |

> **提示**
>
> 1. 前置条件：先按 [7.3 VSLAM建图](#73-vslam建图) 完成建图并保存 `/userdata/rtabmap/office.db`，地图文件不存在时请勿以定位模式启动。
> 2. 重定位失败（`/explore/status` 面板显示 `RELOCATING_FAILED`）不会自动切回建图模式：将机器人移至已建图且视觉特征明显的区域后重新触发重定位，或重启 solution 回到 1。

#### 1 启动solution（定位模式）

打开RDK X5终端，运行如下命令，包含环境感知，VSLAM，导航，重定位、Foxglove可视化：

```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash
YAML_CONFIG_FILE=`ros2 pkg prefix tros_vision_nav --share`/params/params.yaml \
localization=True \
bash `ros2 pkg prefix tros_vision_nav --share`/launch/run_launch.sh
```

> **提示**
>
> 1. 本方案采用**先建图再定位**的使用方式：运行本节前请先按 [7.3 VSLAM建图](#73-vslam建图) 完成建图并保存 `/userdata/rtabmap/office.db`；地图文件不存在时请勿以定位模式（`localization=True`）启动。
> 2. 定位模式下运行期间固定保持定位模式，即使移动到未建图区域，也不会自动切回建图模式。如需开启自动模式切换，详见 [SLAM 模式与子图管理深度指南](guides/slam_modes.html)。
> 3. 启动后确认当前处于定位模式的方法（`/tros_diagnostics` 面板 `slam: LOCALIZATION`，或 `ros2 param get /rtabmap Mem/IncrementalMemory` 返回 `false`）见 [7.3 VSLAM建图](#73-vslam建图) 提示第 2 条。

#### 2 启动时重定位

定位模式下，SLAM启动后，机器人将会自动进入到重定位状态。定位成功后，Foxglove 的 `/explore/status` 面板将会显示重定位成功信息（`Relocate successfully (largest-component anchored), time cost X seconds`）；`/tros_diagnostics` 面板中 `slam:` 在定位模式下始终为 `LOCALIZATION`（模式判断方法见本节提示第 3 条），不随重定位成败变化：

> **提示**
>
> 若启动重定位超时失败（在已有地图中未能匹配到回环），系统不会自动切回建图模式，机器人会停留在重定位失败状态（`/explore/status` 面板显示 `RELOCATING_FAILED`）。请将机器人移动至已建图且视觉特征明显的区域后，调用命令`ros2 service call /slam_helper/start_relocating std_srvs/srv/Empty`重新触发重定位，或重启 solution。

#### 3 导航

在 Foxglove 的 3D 面板工具栏中选择「Publish pose」工具，在地图上点击目标点位置，机器人即开始导航；导航过程中 3D 面板会实时渲染规划的全局和局部路径、全局和局部代价地图，`/explore/status` 面板显示 `goal_started` / `goal_result` 事件，导航过程和完成后的结果如下：

<img src="images/image_049.gif" width="900">

> **提示**
>
> 导航过程中可以使用 `Pause` 面板停止导航（取消当前导航目标，机器人停止移动）；停止后重新点击目标点即可再次导航。

### 7.5 手持建图

本章节介绍在没有移动底盘的情况下，运行VSLAM（VIO和3D建图）示例的方法。

手持建图按以下 3 步顺序进行，从安装相机并配置软件开始，到手持 RDK X5 移动建图结束。建议对照下表逐项核对每一步的完成标志，避免遗漏步骤；各步骤的详细操作见后续小节。

```mermaid
flowchart TD
    s1["1 前置准备"]
    s2["2 启动VSLAM（手持模式）"]
    s3["3 手持移动建图"]
    finish["完成"]

    s1 --> s2 --> s3 --> finish
```

| 步骤 | 功能 | 操作 | 完成标志（核对项） |
| :---: | --- | --- | --- |
| [1 前置准备](#1-前置准备) | 完成相机安装与软件配置 | 参考对应章节安装双目相机、完成软件配置 | 基础配置项已写入 `params.yaml`（见 [7.1 Checklist](#71-checklist)） |
| [2 启动VSLAM（手持模式）](#2-启动vslam手持模式) | 以 3D 建图模式启动 VSLAM，并发布 `base_link`→`base_footprint` 静态 TF | 终端运行启动命令 | 启动完成，终端无报错；foxglove bridge 随 solution 自动运行 |
| [3 手持移动建图](#3-手持移动建图) | 手持 RDK X5 移动，完成定位与 3D 建图 | 手持 RDK X5 缓慢移动（支持 roll / pitch 角度变化） | Foxglove 上渲染出定位轨迹与 3D 地图 |

#### 1 前置准备

参考[RDK X5上安装双目相机](#31-rdk-x5上安装双目相机)和[软件配置](#4-软件配置)章节完成相机的安装和配置。

#### 2 启动VSLAM（手持模式）

打开RDK X5终端，运行如下命令，包含base_link和base_footprint之间的tf变换，环境感知，VSLAM，Foxglove可视化：

```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash

ros2 run tf2_ros static_transform_publisher --frame-id base_link --child-frame-id base_footprint --z -0.0 &

YAML_CONFIG_FILE=`ros2 pkg prefix tros_vision_nav --share`/params/params.yaml \
rtabmap_Grid_3D="'true'" rtabmap_Grid_MaxObstacleHeight="'0.75'" \
run_pcl2grid=False run_nav=False run_explore=False localization=False \
bash `ros2 pkg prefix tros_vision_nav --share`/launch/run_launch.sh

```

#### 3 手持移动建图

手持RDK X5缓慢移动，支持roll和pitch角度变化，定位和建图效果如下：

<img src="images/handheld_vslam.gif" width="900">

### 7.6 人机交互

本章节介绍机器人对人体目标的自动跟随功能。机器人通过双目相机识别并选取目标人体，自主导航跟随，实现人机交互，不依赖预先建好地图，支持跟随过程中建图。该功能包含目标选择和跟随、目标丢失恢复（belief search）、边缘转向等能力，详细机制和代码实现参考 [tros_person_following](https://github.com/D-Robotics/tros_person_following)。

#### 1 跟随效果

<img src="images/vims_person_tracking.gif" width="900">

> 完整跟随效果视频：[vims_person_tracking.mp4](https://archive.d-robotics.cc/TogetheROS/files/vision_mobile_solution/images/vims_person_tracking.mp4)

#### 2 运行示例

运行人体跟随示例需依次完成三步：启动基础 solution（建图/定位/导航/感知）、启动跟随服务（人体检测/跟踪/跟随控制）、按需启停跟随请求。

##### （1）启动solution

在 RDK X5 终端运行如下命令，启动环境感知、VSLAM、Nav2（两种启动方式按是否已有地图选择）：

- **已有地图（定位模式跟随，与 [7.4 导航和避障](#74-导航和避障) 一致）**：

```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash
YAML_CONFIG_FILE=`ros2 pkg prefix tros_vision_nav --share`/params/params.yaml \
localization=True \
bash `ros2 pkg prefix tros_vision_nav --share`/launch/run_launch.sh
```

- **无预先建图（建图模式，边跟随边建图）**（如需重建地图，请先按 [7.3 VSLAM建图](#73-vslam建图) 删除旧 `/userdata/rtabmap/office.db` 及其 `-shm`/`-wal` 文件）：

```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash
mkdir -p /userdata/rtabmap/
YAML_CONFIG_FILE=`ros2 pkg prefix tros_vision_nav --share`/params/params.yaml \
localization=False \
bash `ros2 pkg prefix tros_vision_nav --share`/launch/run_launch.sh
```

##### （2）启动跟随服务

基础 solution 就绪后，在新的 RDK X5 终端启动人体跟随链路（深度融合 + MOT + 跟随控制 + 可视化）：

```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash
ros2 launch tros_person_following tros_person_following.launch.py enable_perc_render:=True follow_distance_min:=1.5 follow_distance_max:=2.0

```

常用启动参数（可用 `ros2 launch ... <参数>:=<值>` 覆盖）：

| 参数 | 默认 | 说明 |
| :---: | :---: | --- |
| `follow_distance_min` / `follow_distance_max` | 1.8 / 2.0 | 跟随距离带（m）：停车 / withhold / 跟随 |
| `target_filter_confidence_thr` / `select_min_confidence` | 0.5 / 0.7 | 目标过滤 / 选择的置信度门槛 |

##### （3）启停跟随请求

跟随服务启动后默认**没有激活跟随**（忽略所有检测），需通过 `/enable_follow` service 显式开启，运行中可随时启停。

在 Foxglove 中使用跟随控制面板，可启动/停止跟随并查看当前跟踪状态（Foxglove 配置方法见 [4.8 使用 Foxglove 展示](#48-使用-foxglove-展示)）：

<img src="images/vims-foxglove-person-tracking.png" width="400">

控件说明：

（1） 启动跟随服务；

（2） 停止跟随服务；

（3） 当前跟随状态；

（4） 跟随目标渲染

开启后机器人进入 IDLE 搜索目标 → 检测到有效 moving 目标进入 TRACKING → 按距离带跟随。当前状态通过 `/tros_tracking_status` topic发布。

停止后机器人取消当前导航目标、停止旋转搜索，原地不动。

> **提示**
>
> 除了使用 Foxglove，也可以使用命令行开启跟随：`ros2 service call /enable_follow std_srvs/srv/SetBool "{data: true}"`

#### 3 跟随状态机

跟随控制节点核心是一个三状态有限状态机：

```mermaid
flowchart LR
    IDLE -- 检测到有效 moving 目标 --> TRACKING
    TRACKING -- 连续丢失超过阈值 --> LOST
    LOST -- 超时 --> IDLE
    LOST -- 重新发现同一 id / 接受新目标 --> TRACKING
```

- **IDLE**：未跟踪目标。超时无目标时原地旋转搜索；出现有效 moving 目标则进入 TRACKING（含静止目标观察期）。
- **TRACKING**：正在跟踪目标。按 robot↔target 距离分三段：小于 `follow_distance_min` 停车（cancel + 零速 + 边缘转向）；处于 `[min, max]` 迟滞区 withhold（不发 nav、不 cancel）；大于 `follow_distance_max` 发 `NavigateToPose` 跟随。max 边界带迟滞，防抖动。
- **LOST**：目标丢失。优先找回原 id，其次接受上次已知位置（LKP）附近的新 moving 目标，同时跑 belief search（预测点优先 + LKP 附近观测点扫描）主动恢复；超时回 IDLE。

> 目标丢失后的恢复流程详见 [tros_person_following](https://github.com/D-Robotics/tros_person_following)。

#### 4 蜂鸣器状态提示

跟随过程中通过蜂鸣器提醒**被跟踪人**当前跟踪状态：仅在 `TRACKING → LOST`（目标丢失）时响 1 声，进入 `TRACKING`（锁定 / 重锁 / 切换目标）不响，`LOST → IDLE`（放弃）静默。被跟踪人听到响声即知"机器人丢失目标了"。

该功能由 `tros_person_following` 发布 pattern id 到 `/buzzer_pattern`（`std_msgs/UInt8`），由 `originbot_base` 解码后驱动蜂鸣器发声，需 `originbot_base` 新二进制同板在线。

节流参数 `buzzer_min_interval_sec`（启动时可配，默认 3.0s）压制检测闪烁导致的 `TRACKING ↔ LOST` 快速震荡嗡鸣：

| 取值 | 行为 |
| :---: | --- |
| `>0` | 距上次发声不足该值则跳过（默认 3.0，推荐） |
| `==0` | 不限制，每次 `TRACKING → LOST` 都响 |
| `<0` | 完全禁用，不发任何蜂鸣器消息 |

启动时配置示例：

```bash
ros2 launch tros_person_following tros_person_following.launch.py enable_perc_render:=True buzzer_min_interval_sec:=3.0
```

#### 5 数据流

人体跟随基于"感知 → 深度融合 → 多目标跟踪 → 跟随控制 → Nav2"的链路，复用 [7.4 导航和避障](#74-导航和避障) 章节已启动的建图、定位、导航和障碍物感知能力：

```mermaid
flowchart LR
    subgraph Base[基础 solution 7.4 已启动]
        depth[双目深度估计]
        detect[人体检测]
        slam[SLAM 定位]
        nav[Nav2 导航/避障]
    end
    detect --> fusion[障碍物深度融合]
    depth --> fusion
    fusion --> mot[多目标跟踪 MOT]
    mot --> follow[tros_person_following 跟随控制]
    follow -->|NavigateToPose| nav
    nav -->|costmap| follow
```

### 7.7 自主巡逻

本章节介绍如何使用已有地图进行自主巡逻（patrol）：机器人对地图中的可达自由点进行巡逻走访，支持**全图单遍**（默认）、**区域定点**（指定圆心，只巡重点区域）与**循环巡逻**（按遍数多轮续巡或不限次循环）三种形态。详细功能参考[自主巡逻深度指南](guides/patrol.html)。

自主巡逻为移动巡视类应用提供底座行为——用一台移动机器人按点位序列巡视，替代多个固定监控点。结合场景可实现的能力：

| 场景 | 能力 | 巡逻的用法 |
|------|------|-----------|
| 全屋移动监控 | 一台机器人覆盖全屋各区域，消除固定监控点的视角死角 | 发起全图巡逻，走访全程相机视野覆盖各区域，配合远程图像查看实现移动巡视 |
| 重点区域看护 | 对老人房、宠物活动区等特定区域高频巡视 | 发起区域巡逻，只走访重点区域，单轮时间短、可重复发起 |
| 定时/离家值守 | 无人在家或夜间时段按计划自动巡视 | 巡逻通过service发起和停止，上层应用（定时任务、语音助手等）可按计划调用 |

> **提示**
>
> 巡逻本身完成"走访"这一移动行为；巡视中的异常发现（人员、宠物等检测）可结合solution已有的感知能力，告警推送等由上层应用实现。

与自主探索建图不同：自主探索面向未知区域持续扩展地图，自主巡逻只走访已知地图内的自由点，不扩展地图。

#### 1 巡逻效果

机器人自主巡逻过程如下（候选点走访、到访标记与实时避障）：

<img src="images/vims_patrol.gif" width="900">

> 完整巡逻效果视频：[vims_patrol.mp4](https://archive.d-robotics.cc/TogetheROS/files/vision_mobile_solution/images/vims_patrol.mp4)

#### 2 启动solution

在 RDK X5 终端运行如下命令，与[7.4 导航和避障](#74-导航和避障)启动命令一致：

```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash
YAML_CONFIG_FILE=`ros2 pkg prefix tros_vision_nav --share`/params/params.yaml \
localization=True \
bash `ros2 pkg prefix tros_vision_nav --share`/launch/run_launch.sh
```

> **注意** 
巡逻依赖已有地图：需先按[7.3 VSLAM建图](#73-vslam建图)完成建图，且地图面积需大于参数 `patrol_map_area_thr`（默认20.0 m²）。面积过小或无自由点可访时，发起巡逻会立即结束并发布终态 `EXHAUSTED`，终态中的 `empty_reason` 会标明空池阶段原因。
>

#### 3 发起和停止巡逻

在 Foxglove 中可发起/停止巡逻，观察巡逻候选点、走访过程、进度与结果（Foxglove 连接与 layout 导入方法见 [4.8 使用 Foxglove 展示](#48-使用-foxglove-展示)）。

面板布局如下（图中标注与下文控件说明（1）-（3）对应）：

<img src="images/fg_patrol_panel.png" width="600">

1. `StartPatrol`面板启动巡逻 service 。
2. `StopPatrol` 面板停止巡逻 service。
3. `/explore/search_status` 面板显示当前巡逻进度与结果。

> **提示**
>
> - 巡逻进度：进行中 `PATROL:n/N t:m/M`（已走访n个/共N个候选点，已耗时 m 秒，时间限制 M 秒）。
> - 巡逻结果：正常结束 `EXHAUSTED`；时间预算耗尽 `TIMEOUT`；手动停止 `CANCELLED`。
> - 若发起后立即出现 `EXHAUSTED`，看消息里有没有 `empty_reason`：有（如 `EXHAUSTED ok:0 fail:0 cancel:0 empty_reason:no_cand`）说明启动时就没建出候选点、没有真正巡逻，按 `empty_reason` 排查；没有 `empty_reason` 且 n==N 才是正常巡完。原因含义见[自主巡逻深度指南](guides/patrol.html)。
> - **时间限制采用软超时**：若在前往当前点期间超过时间限制，不会立即取消当前导航；当前点结果处理完成后，若启用默认到点旋转，还会先完成旋转，随后发布 `TIMEOUT`，不再前往下一个巡逻点。因此状态中的已耗时 m 可能大于时间限制 M，超出幅度取决于当前点剩余导航与旋转时间。
> - 需要立即停止时，使用 `StopPatrol`：取消当前导航目标并原地停车，不要只依赖时间限制。
> - Foxglove中左侧区域地图上会展示走访过程中的marker特写（绿色方块=已到访、红色方块=到访失败、橙色方块=临时取消走访、黄色球形=候选池/待走访）。

#### 4 参数和配置

巡逻相关参数（如时间限制、巡逻采样点密度、定点巡逻等）与 service 接口字段的完整说明见 [自主巡逻深度指南](guides/patrol.html)。参数修改方式同4.6（编辑 `params.yaml` 后重新启动solution）。

## 8. 适配其他底盘

本章节介绍将基于VIO算法的移动Solution套件迁移到其他底盘的方法（如自研底盘myrobot）。
以下以自研底盘（myrobot）举例介绍适配底盘方法。

### 8.1 前置条件

- 由于采用VIO作为里程计，底盘只需要电机，无需编码器和IMU。
- 已完成通过MCU控制自研底盘电机。
- 已完成基于ROS2 Humble版本的电机驱动功能（例如功能包为myrobot_base）开发。能够使用ROS2的键盘遥控工具（teleop_twist_keyboard功能包），通过键盘发送控制指令来操作机器人底盘移动。

### 8.2 连接硬件

将RDK X5和相机固定到自研底盘上。

使用串口通信线连接MCU控制器和RDK X5。其中RDK X5的串口GND, TX, RX分别对应6, 8, 10管脚。

<img src="images/image_050.png" width="900">

### 8.3 安装软件

将ROS2 Humble版本的电机驱动功能（myrobot_base功能包）迁移到RDK X5上。

RDK X5上运行myrobot_base功能包。

RDK X5上运行ROS2的键盘遥控工具：

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

通过键盘能够正常控制底盘运动，说明硬件连接和软件安装成功。

### 8.4 外参标定

参考[外参标定](#6-外参标定)章节完成相机和底盘之间的外参标定。

### 8.5 适配移动Solution

打开配置文件
```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash 
vi `ros2 pkg prefix tros_vision_nav --share`/params/params.yaml
```
 
根据实际使用的机器人底盘半径更新如下配置（以机器人底盘半径为0.20米举例）：

```bash
robot:
  robot_base: myrobot
  myrobot:
    robot_radius: 0.20
    inflation_radius: 0.30
    inflation_footprint_radius: 0.10
    recovery_inflation_radius: 0.26
```

其中robot_radius为底盘半径，其他参数建议值如下：
- inflation_radius: robot_radius * 1.5
- inflation_footprint_radius: robot_radius * 0.5
- recovery_inflation_radius: robot_radius * 1.3

### 8.6 运行移动Solution

RDK X5上启动base_link和base_footprint 之间的tf变换，z的值为底盘轮子半径：

```bash
ros2 run tf2_ros static_transform_publisher --frame-id base_link --child-frame-id base_footprint --z -0.05
```

RDK X5上启动电机驱动功能myrobot_base，例如：

```bash
ros2 run myrobot_base myrobot_base
```

参考[Checklist](#71-checklist)章节检查参数是否全部完成配置后，即可运行[应用示例](#7-应用示例)章节示例。

## 9. 版本发布记录

### 版本号：0.0.7 (2026-12-22)

本版本主要围绕**VIO 弱纹理定位更稳、新增自主巡逻、建图更流畅可靠、运行策略更可预期、地图优化更完整、新增离线录制/回放工具链**：

- **定位更稳**：VIO 在弱纹理场景下纯旋转的定位精度和稳定性增强，启动纹理不足时自动旋转补搜。
- **新增自主巡逻**：新增 patrol 模式，基于已有地图走访自由点，支持全图单遍（默认）、区域定点（指定圆心）与循环巡逻（按遍数或不限次），可巡完返回起点。
- **建图更流畅可靠**：长时间建大地图不再出现周期性卡顿（词典重建转后台执行），建图全程连续流畅；跨子图回环双重确认、图坏边自动修复，误回环不再错并子图，重回久未到过的区域定位确认正常，长图更一致、长时运行更稳。
- **运行策略更可预期**：默认改为「先建图后定位」，运行中不再自动切换建图 / 定位模式、不再自动新建子图；需要自动管理时可经参数打开。
- **地图优化更完整**：地图优化分两阶段执行（区域内补拍关键帧 → 全图巡访），`/explore/status` 明确回执 `map optimize done` / `failed`，完成与否一眼可判。
- **新增离线工具链**：新增 `ViMS_offline` 录制/回放工具，bag 回放可重建图并自动导出 2D 栅格图。
- **调试更好用**：默认可视化切换为 Foxglove，布局新增巡检控制与搜索状态面板，帧显示不再滞后；新增跨子图无回环距离统计。
- **稳定性修复**：修复向目标点导航时临近目标点停车停滞、到点后原地来回摆动（未知区域旁行驶更平滑）、自动管理模式下定位与探索不稳定、人体跟随时近距离丢失目标后恢复搜索无效、续建地图失败等。

### 版本号：0.0.6 (2026-09-30)

本版本主要围绕**建图与导航更稳、回环更可靠、避障更顺、更好用**：

- **定位更稳**：VIO在反光、玻璃、长走廊、大白墙等弱纹理场景下定位稳定性显著提升。对比0.0.5版本，在234个数据集的测试中，跑飞（轨迹首尾误差大于20m）率为 8.9%，降低约 43.6%，大幅位置跳变（单帧位置变化大于2m）概率为 1.3%，减少约 77%。
- **建图更可靠**：优化子图重连与重访，地图更一致，闭环稳定性更高。
- **探索建图更高效**：优化选点、减少伪前沿，自主探索建图更快更干净。
- **避障更顺**：低矮障碍分流、障碍感知更准，避障更流畅、漏碰误碰更少。
- **目标不丢**：导航目标在 SLAM 建图维护中不再被丢弃。
- **稳定性修复**：修复 rtabmap sqlite 清理与 `reduceGraph` 边界问题，SLAM 长时运行更稳。
- **更好用**：导航参数可配置、速度上限提升、无地图也能启动；修复 nav2 costmap/controller 配置不生效（rewrite 回退），导航参数真正起作用。
- **人机交互**：新增 `tros_person_following` 跟人节点与 Foxglove 调试看板。

### 版本号：0.0.5 (2026-07-20)

初始版本。

## 10. FAQ

详见 [FAQ](faq.html)。

如有问题，请[提issue](https://github.com/D-Robotics/tros_vims_doc/issues)。

## 11. 附录

### 11.1 离线数据录制与回放（ViMS_offline）

ViMS_offline 是移动Solution的离线数据录制/回放工具：在机器人端录制最小传感器源topic集合（rosbag2/mcap）并导出硬件绑定的静态TF（标定外参）；离线回放时按profile选定模块组合拉起系统。

典型用途：

- **现场问题离线复现**：录制现场数据，回开发环境反复回放定位问题
- **算法评测**：同一份数据在不同参数/算法版本下回放对比（VIO轨迹、建图效果等）
- **数据留存**：只录传感器源数据（7个topic），体积远小于全量录制

> 详细使用说明（环境准备、子命令与参数、质量检查、回放profile、单参数调试覆盖等）参考 [离线数据录制与回放深度指南](guides/vims_offline.html)。

#### 11.1.1 数据录制

子码流（VIO用）以jpeg编码，主码流与IMU照录原始数据；子流体积大幅缩小，回放时VIO内部软解码：

```bash
vims_offline record -o /userdata/recordings -n my_session
# Ctrl-C 停止；结束时打印会话目录，如 /userdata/recordings/my_session_20260922_093000
```

指定`-n my_session`时会话目录为`my_session_<时间戳>`；不指定`-n`则为`session_<时间戳>`（时间戳为录制开始时刻，格式`YYYYmmdd_HHMMSS`）。

**录制操作流程**：启动录制后，浏览器打开`机器人IP:8000`（web端实时预览）确认看到相机图像，**另开一个终端**（同样source好环境）用键盘遥控移动小车采集数据：

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
# 键位：i 前进 / , 后退 / j 左转 / l 右转 / k 停止
# 速度调节：q/z 增大/减小最大速度（每次±10%），w/x 只调平移速度，e/c 只调转弯速度
```

遥控采集时注意速度平稳、转弯缓慢——按 `z` 将平移速度降至约 0.3 m/s 后再开始采集。剧烈运动容易造成图像模糊/丢帧，影响回放时VIO/rtabmap的效果。采集完成后回到录制终端Ctrl-C停止。

录制完成的会话目录结构（录制后不可变）：

```
<output>/<session>/
├── bag/               # rosbag2 (mcap) — 7个传感器源topic
├── tf_static.yaml     # 录制开始时捕获的硬件绑定静态TF
└── session_info.yaml  # 元信息（时间、topic列表、大小）
```

#### 11.1.2 数据回放

```bash
# 按 profile 回放（depth / vio / rtabmap / full）
# 原速回放 rtabmap 建图
vims_offline replay /userdata/recordings/my_session_<时间戳> \
    --profile rtabmap --rate 1.0 --run-dir /userdata/replay_runs
```

详细用法——[查看可用回放 profile 与回放能力profile](guides/vims_offline.html#6-回放能力profile)、[单参数调试覆盖（`--launch-arg`）](guides/vims_offline.html#7-单参数调试覆盖launch-arg)、回放输出目录说明等——详见 [离线数据录制与回放深度指南](guides/vims_offline.html#2-子命令与参数)。
