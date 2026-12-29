# Xbox RC Vehicle

Drive an RC car with an Xbox controller. An ESP32 receives input over Bluetooth Low Energy and sends PWM signals to the electronic speed controller (ESC) and steering servo.

[简体中文](README.zh-CN.md) · [Controls](#controls) · [Hardware](#hardware) · [Firmware](#firmware) · [Vehicle photo](#vehicle-photo)

![Xbox controller layout for src.ino. The controls are listed below.](images/controls.svg)

## Controls

These bindings apply to [src.ino](src.ino). The car starts with a **60% throttle limit**.

| Input | Action |
| --- | --- |
| **RT** | Increase throttle in proportion to trigger travel. |
| **LT** | Apply the brake command. Braking takes priority over throttle. |
| **Left stick** | Steer left or right. |
| **A** / **Y** | Set the throttle limit to 60% / 100%. |
| **X** / **B** | Adjust steering trim by −0.5° / +0.5° per press. |
| **LB + RB** | Run the steering check at 40° → 90° → 140° → 90° with the ESC at neutral. |

> **Version difference** — In the [legacy sketch](main%281%29.cpp), holding **A** commands neutral throttle and centers the steering. In `src.ino`, **A** only sets the throttle limit.

## Hardware

| ESP32 output | Device | Signal |
| --- | --- | --- |
| GPIO 25 | ESC | 50 Hz PWM, 1500 µs neutral |
| GPIO 26 | Steering servo | 50 Hz PWM, 90° center before trim |

The firmware holds the ESC at neutral for the first three seconds after setup and whenever it detects a controller disconnect. Check how your ESC interprets the 1400 µs brake command before driving.

## Firmware

1. Use [src.ino](src.ino) as the entry point. Keep [main(1).cpp](main%281%29.cpp) out of the same build because both files define `setup()` and `loop()`.
2. Use Arduino for ESP32 with **ESP32Servo** and **NimBLE-Arduino**. Include the bundled Xbox headers in the compiler’s include path and compile [XboxControllerNotificationParser.cpp](XboxControllerNotificationParser.cpp) with the sketch.
3. Replace the Bluetooth MAC address in the `xboxController` constructor with your controller’s address.
4. After uploading, open the serial monitor at **115200 baud**. Check the `connected` and `waitingFirstNotification` fields to see whether the ESP32 is receiving input.

## Vehicle photo

<a href="images/2026_09_02_06_35_07_IMG_9596.JPG"><img src="images/2026_09_02_06_35_07_IMG_9596.JPG" width="240" alt="Blue, white and red number 82 RC car on a wooden floor"></a>
