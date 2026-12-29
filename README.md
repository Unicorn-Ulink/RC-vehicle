# Xbox RC Vehicle

**main · Current**　|　[legacy · Original](https://github.com/Unicorn-Ulink/RC-vehicle/tree/legacy)　|　[test · Experiments](https://github.com/Unicorn-Ulink/RC-vehicle/tree/test)　|　[简体中文](README.zh-CN.md)

Drive an RC car with an Xbox controller over Bluetooth Low Energy. The ESP32 handles throttle, braking and steering, with a **60% throttle limit** at startup.

[Controls](#controls) · [Hardware](#hardware) · [Firmware](#firmware) · [Vehicle photo](#vehicle-photo)

![Xbox controller with a brake on LT and a throttle limit on A. Full bindings below.](images/controls.svg)

## Controls

| Input | Action |
| --- | --- |
| **RT** | Increase throttle in proportion to trigger travel. |
| **LT** | Apply the brake command. Braking takes priority over throttle. |
| **Left stick** | Steer left or right. |
| **A** / **Y** | Set the throttle limit to 60% / 100%. |
| **X** / **B** | Adjust steering trim by −0.5° / +0.5° per press. |
| **LB + RB** | Run the steering check at 40° → 90° → 140° → 90° with the ESC at neutral. |

> [!IMPORTANT]
> Switching from [legacy](https://github.com/Unicorn-Ulink/RC-vehicle/tree/legacy)? **LT** now sends a brake command and **A** sets the 60% limit. Pressing **A** while holding **RT** still commands throttle.

## Hardware

| ESP32 output | Device | Signal |
| --- | --- | --- |
| GPIO 25 | Electronic speed controller (ESC) | 50 Hz PWM, 1500 µs neutral |
| GPIO 26 | Steering servo | 50 Hz PWM, 90° center before trim |

The ESP32 holds the ESC at neutral for the first three seconds and when it detects a disconnect. Check your ESC’s response to the 1400 µs brake command with the drive motor disconnected before testing under power.

## Firmware

1. Install the ESP32 board package, **ESP32Servo** and **NimBLE-Arduino 2.x** in the Arduino IDE.
2. Copy the bundled [XboxController](libraries/XboxController) folder into the `libraries` directory of your Arduino sketchbook. Keep its four files together.
3. Open [RCVehicle.ino](RCVehicle/RCVehicle.ino), set the Bluetooth MAC address in `xboxController` to your controller’s address and select your ESP32 board.
4. After uploading, open the serial monitor at **115200 baud**. Look for `connected=1` and `waitingFirstNotification=0` once controller input arrives.

## Vehicle photo

<a href="images/2026_09_02_06_35_07_IMG_9596.JPG"><img src="images/2026_09_02_06_35_07_IMG_9596.JPG" width="240" alt="Blue, white and red number 82 RC car on a wooden floor"></a>
