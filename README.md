# mros-z-challenge
Trying out mros-z, mROS 2 on Zenoh

## 1. Overview
mros-zをZephyr上で動かし、ROS 2 Jazzy側と通信することを目指す。

## 2. Environment
- Board:
  - [NUCLEO-H743ZI2](https://www.st.com/en/evaluation-tools/nucleo-h743zi.html) (order code of NUCLEO-H743ZI)
  - [NUCLEO-H753ZI](https://www.st.com/en/evaluation-tools/nucleo-h753zi.html)
  - [ESP32-S3-DevKitC-1](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide_v1.0.html) (ordering code: TBD)
- OS/RTOS: Zephyr (version: TBD)
- Host: Ubuntu 24.04, ROS 2 Jazzy (NVIDIA Jetson Orin, JetPack 7.2.2)

## 3. Build & Run
### 3-1. ...

### 3-2. ...

## 4. Status
- [ ] 環境構築
- [ ] Pub/Sub動作確認

## 5. References
- Boards
  - [UM2407: STM32H7 Nucleo-144 boards (MB1364)](https://st.com/resource/en/user_manual/um2407-stm32h7-nucleo144-boards-mb1363-stmicroelectronics.pdf)
  - [Zephyr: Nucleo H743ZI](https://docs.zephyrproject.org/latest/boards/st/nucleo_h743zi/doc/index.html)
  - [Zephyr: Nucleo H753ZI](https://docs.zephyrproject.org/latest/boards/st/nucleo_h753zi/doc/index.html)
  - [Zephyr: ESP32-S3-DevKitC](https://docs.zephyrproject.org/latest/boards/espressif/esp32s3_devkitc/doc/index.html)
- Software
  - [mROS-base / mros-z](https://github.com/mROS-base/mros-z)
  - [zephyrproject-rtos / zephyr](https://github.com/zephyrproject-rtos/zephyr) 
  - mROS 2: TBD
  - [mros2-mbed](https://github.com/mROS-base/mros2-mbed)
  - [mros2-esp32](https://github.com/mROS-base/mros2-esp32)
  - Zenoh: https://zenoh.io
  - zenoh-pico: https://github.com/eclipse-zenoh/zenoh-pico


## 6. License
Apache-2.0
