# RC Vehicle · Bench tests

[main · Current](https://github.com/Unicorn-Ulink/RC-vehicle/tree/main)　|　[legacy · Original](https://github.com/Unicorn-Ulink/RC-vehicle/tree/legacy)　|　**test · Experiments**　|　[简体中文](README.zh-CN.md)

These two ESP32 sketches take text commands instead of Xbox input. They use **GPIO 16 for the ESC** and **GPIO 17 for steering**. The Xbox branches use GPIO 25 and 26.

> [!WARNING]
> Disconnect the drive motor before testing. Neither sketch has a command timeout. Both write the minimum ESC value when they process `S`, and only the serial sketch follows it with a center command.

![Serial and Bluetooth test sketches use GPIO 16 for the ESC and GPIO 17 for the servo.](images/test-pins.svg)

## Choose a sketch

| Sketch | Input | Status |
| --- | --- | --- |
| [serial_test1.ino](serial_test1/serial_test1.ino) | Serial monitor at 115200 baud | Use this sketch to check the command parser. |
| [v1.ino](v1/v1.ino) | Bluetooth Classic SPP, device name `rc` | Incomplete prototype. See [known issues](#known-issues). |

## Serial check

1. Install the ESP32 board package and **ESP32Servo** in the Arduino IDE. Open [serial_test1.ino](serial_test1/serial_test1.ino) in its own folder.
2. With the drive motor disconnected, upload the sketch. Set the serial monitor to **115200 baud** with **Newline** as the line ending. Wait about five seconds for `System ready!`.
3. To check parsing without moving the servo, send a question mark. Expect `Unknown command`.

```text
?
```

## Command reference

Use uppercase letters and one command per line. The parser expects integer values in the ranges below and does not check bounds.

| Command | Expected value | Output |
| --- | --- | --- |
| `F` / `B` | 0–180 | Forward / reverse ESC command. A value of zero still produces an offset from neutral. |
| `L` / `R` | 0–90 | Left / right steering command. |
| `S` | No value | Serial writes 0 then 90. Bluetooth writes 0 only. |

## Known issues

- [v1.ino](v1/v1.ino) is missing the final closing brace of `loop()` and cannot compile as saved.
- On startup, the serial sketch sends 1500 µs to the ESC. The Bluetooth prototype sends 1000 µs. With the configured 1000–2000 µs range, [ESP32Servo](https://github.com/madhephaestus/ESP32Servo) interprets `write(0)` as the low endpoint. The neutral pulse in the Xbox firmware is 1500 µs.
