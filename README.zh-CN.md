# Xbox 手柄遥控车 · 旧版

[main · 当前版](https://github.com/Unicorn-Ulink/RC-vehicle/blob/main/README.zh-CN.md)　|　**legacy · 旧版**　|　[test · 实验程序](https://github.com/Unicorn-Ulink/RC-vehicle/blob/test/README.zh-CN.md)　|　[English](README.md)

旧版 ESP32 固件将两个扳机的输入合成一条油门指令。**RT** 前进，**LT** 倒车，两个方向的油门上限都固定为 **70%**。

[手柄操作](#手柄操作) · [硬件接线](#硬件接线) · [固件配置](#固件配置) · [实车照片](#实车照片)

![旧版 Xbox 按键图，LT 倒车，按住 A 让油门回中、转向回正](images/controls.svg)

## 手柄操作

| 按键 | 功能 |
| --- | --- |
| **RT** / **LT** | 用 RT 的读数减去 LT 的读数。两个扳机按下的程度相同时，油门回中。 |
| **左摇杆** | 左右控制舵机，角度范围为 45° 至 135°，中位为 90°。 |
| **按住 A** | 油门回中，转向回正。松开后立即恢复扳机和摇杆控制。 |

> [!IMPORTANT]
> 松开 **A** 前先松开两个扳机。如果你习惯了[当前版](https://github.com/Unicorn-Ulink/RC-vehicle/blob/main/README.zh-CN.md)的操作，请注意旧版 **LT** 发出的是倒车指令，车辆的实际反应取决于电调设置。

## 硬件接线

| ESP32 输出引脚 | 设备 | 控制信号 |
| --- | --- | --- |
| GPIO 25 | 电子调速器（电调） | 50 Hz PWM，70% 限幅下脉宽为 1150–1850 µs |
| GPIO 26 | 转向舵机 | 50 Hz PWM，中位为 90° |

启动延时的 3 秒内、等待手柄首次发送数据时，以及检测到断连时，ESP32 都会向电调输出 1500 µs 的中位信号并让转向回正。

## 固件配置

1. 在 Arduino IDE 中安装 ESP32 开发板支持包、**ESP32Servo** 和 **NimBLE-Arduino 2.x**。
2. 将仓库内的 [XboxController](libraries/XboxController) 文件夹整体复制到 Arduino 项目文件夹（Sketchbook）的 `libraries` 目录下，保留其中的四个文件。
3. 在 Arduino IDE 中打开 [RCVehicleLegacy.ino](RCVehicleLegacy/RCVehicleLegacy.ino)。这个文件仅用于打开工程，原有的 `setup()`、`loop()` 和控制逻辑都在 [main.cpp](RCVehicleLegacy/main.cpp) 中。
4. 在 **main.cpp** 的 `xboxController` 中填入自己的手柄蓝牙 MAC 地址。选择开发板并上传，然后以 **115200** 波特率打开串口监视器。收到手柄数据后，串口会输出以逗号分隔的按键和摇杆读数。

## 实车照片

<a href="images/2026_09_02_06_35_07_IMG_9596.JPG"><img src="images/2026_09_02_06_35_07_IMG_9596.JPG" width="240" alt="木地板上的蓝白红三色 82 号遥控车"></a>
