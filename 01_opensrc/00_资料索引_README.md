# FOC 项目资料总索引
归档日期：2026-12-29。源文件保持上游原样，排除 .git 历史；以实际下载 commit 固定快照。各压缩包解压到同一个项目目录即可。

- 01：官方 Microspora V1.7 完整硬件（含 EDA Pro、原理图、BOM、Gerber、贴片坐标、3D 模型）、板级固件、SimpleFOC 核心库、驱动库 master/dev、SimpleCANio、WebController。
- 02：官方文档站的源码快照及仓库内图文资源；Markdown 文档可直接阅读，离线网站可按其 README 构建。
- 03：STM32G4 HAL/LL、CMSIS Device、Cortex-M4 CMSIS Core 源码快照及芯片手册。独立下载的 ST 组件仅用作学习参考；创建 Keil 工程时请以 CubeMX 同一固件包的配套版本为准。完整 STM32CubeG4 软件包：https://github.com/STMicroelectronics/STM32CubeG4

官方固件的 platformio.ini 指定 Arduino-FOC-drivers 的 dev 分支，故保留 master 和 dev 两套。Simple FOC、SimpleCANio、PlatformIO ststm32 未固定版本，此资料集不是已验证的离线构建包，具体编译时需要验证依赖兼容性和固定版本。没有修改、编译或运行原工程。
各上游 LICENSE 原样保留。官方文档/上位机仓库未发现独立根目录 LICENSE，不假定它们可商用再分发；公开数据手册也不等于开源许可证，仅作个人技术参考。

## 仓库及固定版本
- 01_Microspora_Hardware: https://github.com/simplefoc/SimpleFOC-microspora.git · main · 132fd1b390991d95edcf5ddfe5b4fbf481556c14
- 02_Microspora_Firmware: https://github.com/simplefoc/microspora_simplefoc_firmware.git · main · 98f7a8013392c06aa8bb3ca3041ac12abe701ec4
- 03_Arduino-FOC: https://github.com/simplefoc/Arduino-FOC.git · master · b3d8f3931342ae68a980d0140e24b9048eba098b
- 04_Arduino-FOC-drivers: https://github.com/simplefoc/Arduino-FOC-drivers.git · master · ed05aa1644de36cbd19f43e8ea5c3edb643cefa9
- 05_Arduino-FOC-drivers_dev: https://github.com/simplefoc/Arduino-FOC-drivers.git · dev · 1f67e02e685118fff8442669157e21a4aee13b5c
- 06_SimpleCANio: https://github.com/simplefoc/SimpleCANio.git · main · c0ba5752e5b05141808745ecf5b511072c12202e
- 07_WebController: https://github.com/simplefoc/simplefoc-webcontroller.git · main · 8833df1004b50cdb3a970becc3d0b1b7411556e8
- 08_OfficialDocs: https://github.com/simplefoc/simplefoc.github.io.git · master · 5746b1d0a101f8fc7f44eadacfee445e13425b95
- 09_STM32G4_HAL_LL: https://github.com/STMicroelectronics/stm32g4xx-hal-driver.git · master · a6001282dfacfff57e9710250f15e4333b578865
- 10_STM32G4_CMSIS_Device: https://github.com/STMicroelectronics/cmsis-device-g4.git · master · 025330caaa70b6c92d62e8a1dc4a83942441abb4
- 11_CMSIS_Core_CM4: https://github.com/STMicroelectronics/cmsis-core.git · cm4 · be0e91fb4ba19a2ee427ba8b6b75b43eb02b2810

## 官方手册来源
- STM32G431 数据手册：https://www.st.com/resource/en/datasheet/stm32g431cb.pdf
- STM32G4 RM0440：https://www.st.com/resource/en/reference_manual/dm00355726.pdf
- DRV8316C 数据手册：https://www.ti.com/lit/ds/symlink/drv8316c.pdf
- MT6701：https://www.magntek.com.cn/upload/pdf/202407/MT6701_Rev.1.8.pdf
- CA-IF1044-Q1：https://www.chipanalog.com/Public/Uploads/uploadfile/files/20250215/CAIF1044Q1datasheetVersion1.05.pdf

注意：原始 V1.7 BOM U11 是 CA-IF1044VD-Q1 / C5155979；官方教程表中 C5382546 实为建议替代 SIT1042ATK/3，不能当作同一原件。

## 阅读顺序
先看原版硬件原理图、官方 microspora_fabrication / microspora_connection / microspora_code 文档、板级固件 README 和 platformio.ini，再进入具体控制算法和芯片参考手册。
