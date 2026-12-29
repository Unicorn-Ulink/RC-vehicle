# Xbox RC Vehicle · Legacy

[main · Current](https://github.com/Unicorn-Ulink/RC-vehicle/tree/main)　|　**legacy · Original**　|　[test · Experiments](https://github.com/Unicorn-Ulink/RC-vehicle/tree/test)　|　[简体中文](README.zh-CN.md)

The original ESP32 firmware combines both triggers into a single throttle command. **RT** requests forward drive, **LT** requests reverse and the throttle limit stays at **70%** in both directions.

[Controls](#controls) · [Hardware](#hardware) · [Firmware](#firmware) · [Vehicle photo](#vehicle-photo)

![Legacy Xbox controls. LT commands reverse and holding A centers steering and throttle.](images/controls.svg)

## Controls

| Input | Action |
| --- | --- |
| **RT** / **LT** | The ESP32 subtracts LT from RT. Equal trigger values cancel out. |
| **Left stick** | Steer from 45° to 135° with a 90° center. |
| **Hold A** | Send neutral throttle and center the wheels. Releasing A restores live trigger and stick input. |

> [!IMPORTANT]
> Release both triggers before letting go of **A**. If you are used to [main](https://github.com/Unicorn-Ulink/RC-vehicle/tree/main), remember that **LT** requests reverse here. The ESC determines how the vehicle responds.

## Hardware

| ESP32 output | Device | Signal |
| --- | --- | --- |
| GPIO 25 | Electronic speed controller (ESC) | 50 Hz PWM, 1150–1850 µs with the 70% limit |
| GPIO 26 | Steering servo | 50 Hz PWM, 90° center |

The ESP32 sends 1500 µs to the ESC and centers the steering during the three-second startup delay, while waiting for the first controller report and when it detects a disconnect.

## Firmware

1. Install the ESP32 board package, **ESP32Servo** and **NimBLE-Arduino 2.x** in the Arduino IDE.
2. Copy the bundled [XboxController](libraries/XboxController) folder into the `libraries` directory of your Arduino sketchbook. Keep its four files together.
3. Open [RCVehicleLegacy.ino](RCVehicleLegacy/RCVehicleLegacy.ino) in the Arduino IDE. This file opens the sketch. The original C++ code, including `setup()` and `loop()`, lives in [main.cpp](RCVehicleLegacy/main.cpp).
4. Set the controller’s Bluetooth MAC address in `xboxController` in **main.cpp**. Select the board, upload and open the serial monitor at **115200 baud**. The firmware prints comma-separated input values when it receives controller reports.

## Vehicle photo

<a href="images/2026_09_02_06_35_07_IMG_9596.JPG"><img src="images/2026_09_02_06_35_07_IMG_9596.JPG" width="240" alt="Blue, white and red number 82 RC car on a wooden floor"></a>
