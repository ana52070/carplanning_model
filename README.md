# 大车 3D 建模文件库

本仓库存放大车机器人平台的全套 SolidWorks 三维建模文件，涵盖底盘结构、传感器、计算模块、电源系统等各组成部分。

## 文件结构

```
model/
├── 主要装配体.SLDASM          # 整车顶层装配体
├── 大车装配体/                # 底盘结构
│   ├── 底盘.SLDPRT
│   ├── 底盘_2600414.STEP
│   └── 底盘_2600414.DXF
├── mid360/                    # Livox Mid-360 激光雷达
│   ├── mid-360s.SLDASM
│   └── mid-360-asm.stp
├── Nvdia_Xiaver_NX/           # NVIDIA Jetson Xavier NX 计算模块
│   └── Nvdia_Xaiver_NX.SLDASM
├── Nvidia_Xiaver_NX_中间件/   # Xavier NX 安装中间件
│   ├── Nvida中间件1.SLDPRT
│   └── Nvida中间件2.SLDPRT
├── JGB35-520/                 # JGB37-520 直流减速电机
│   └── JGB37-520.SLDASM
├── Jadi/                      # Jadi 轮子/底盘组件
│   └── Assem1.SLDASM
├── 4S电池/                    # 4S 锂电池组件
│   ├── 电池盒子.SLDPRT
│   └── 电池盖子.SLDPRT
├── XT60PW分流板/              # XT60 电源分流板
│   └── XT60PW分流板.SLDASM
├── 降压模块/                  # 12V 降压稳压模块
│   └── 12V稳压模块.SLDASM
├── 钮子大开关/                # 主电源开关
├── 电机驱动板/                # 电机驱动板
├── RTK/                       # RTK 定位模块
│   └── RTK.SLDPRT
└── 小零件/                    # 标准件（M3 铜柱等）
```

## 文件格式说明

| 格式 | 说明 |
|------|------|
| `.SLDPRT` | SolidWorks 零件文件 |
| `.SLDASM` | SolidWorks 装配体文件 |
| `.STEP` / `.stp` | 通用 STEP 格式，可用其他 CAD 软件打开 |
| `.DXF` / `.DWG` | 二维工程图，可用 AutoCAD 打开 |
| `.x_b` | Parasolid 格式 |

## 开发环境

- 主要软件：**SolidWorks 2024**（或更高版本）
- 通用格式（`.STEP`）可在 Fusion 360、FreeCAD、SOLIDWORKS、CATIA 等软件中打开

## 主要组件

| 组件 | 型号 | 备注 |
|------|------|------|
| 计算平台 | NVIDIA Jetson Xavier NX | 主控计算模块 |
| 激光雷达 | Livox Mid-360 | 3D 点云感知 |
| 驱动电机 | JGB37-520 直流减速电机 | 底盘驱动 |
| 电源 | 4S 锂电池 + XT60 分流板 | 主电源系统 |
| 定位 | RTK 模块 | 高精度定位 |
