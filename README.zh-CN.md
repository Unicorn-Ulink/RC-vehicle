# Xbox 手柄遥控车

**main · 当前版**　|　[legacy · 旧版](https://github.com/Unicorn-Ulink/RC-vehicle/blob/legacy/README.zh-CN.md)　|　[test · 实验程序](https://github.com/Unicorn-Ulink/RC-vehicle/blob/test/README.zh-CN.md)　|　[English](README.md)

用 Xbox 手柄通过低功耗蓝牙（BLE）驾驶遥控车。ESP32 控制油门、刹车和转向，启动时的**油门上限为 60%**。

[手柄操作](#手柄操作) · [硬件接线](#硬件接线) · [固件配置](#固件配置) · [实车照片](#实车照片)

![当前版 Xbox 按键图，LT 刹车，A 限制油门，完整操作见下表](images/controls.svg)

## 手柄操作

| 按键 | 功能 |
| --- | --- |
| **RT** | 控制油门，按得越深，油门越大。 |
| **LT** | 发送刹车指令。同时按下两个扳机时，刹车优先。 |
| **左摇杆** | 左右拨动控制转向。 |
| **A** / **Y** | 分别将油门上限设为 60% / 100%。 |
| **X** / **B** | 微调转向中位，每按一次分别减小 / 增大 0.5°。 |
| **LB + RB** | 启动转向自检。舵机依次转到 40° → 90° → 140° → 90°，期间电调保持中位。 |

> [!IMPORTANT]
> 从[旧版](https://github.com/Unicorn-Ulink/RC-vehicle/blob/legacy/README.zh-CN.md)切换过来时请注意，**LT** 现在发送刹车指令，**A** 将油门上限设为 60%。如果一直按着 **RT**，按下 **A** 后仍有油门输出。

## 硬件接线

| ESP32 输出引脚 | 设备 | 控制信号 |
| --- | --- | --- |
| GPIO 25 | 电子调速器（电调） | 50 Hz PWM，中位脉宽 1500 µs |
| GPIO 26 | 转向舵机 | 50 Hz PWM，微调前中位为 90° |

初始化后的前 3 秒内，以及检测到手柄断连时，电调信号都保持在中位。请先断开驱动电机，确认所用电调如何响应 1400 µs 的刹车指令。

## 固件配置

1. 在 Arduino IDE 中安装 ESP32 开发板支持包、**ESP32Servo** 和 **NimBLE-Arduino 2.x**。
2. 将仓库内的 [XboxController](libraries/XboxController) 文件夹整体复制到 Arduino 项目文件夹（Sketchbook）的 `libraries` 目录下，保留其中的四个文件。
3. 打开 [RCVehicle.ino](RCVehicle/RCVehicle.ino)，将 `xboxController` 中的蓝牙 MAC 地址换成自己的手柄地址，选择对应的 ESP32 开发板。
4. 上传后，以 **115200** 波特率打开串口监视器。收到手柄数据后，应能看到 `connected=1` 和 `waitingFirstNotification=0`。

## 实车照片

<a href="images/2026_09_02_06_35_07_IMG_9596.JPG"><img src="images/2026_09_02_06_35_07_IMG_9596.JPG" width="240" alt="木地板上的蓝白红三色 82 号遥控车"></a>
