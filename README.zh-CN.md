# 遥控车 · 台架测试

[main · 当前版](https://github.com/Unicorn-Ulink/RC-vehicle/blob/main/README.zh-CN.md)　|　[legacy · 旧版](https://github.com/Unicorn-Ulink/RC-vehicle/blob/legacy/README.zh-CN.md)　|　**test · 实验程序**　|　[English](README.md)

这两份 ESP32 测试程序接收文本指令。**GPIO 16 接电调信号，GPIO 17 接转向舵机信号**。两个 Xbox 手柄版本用的是 GPIO 25 和 26，切换前请核对引脚。

> [!WARNING]
> 测试前请断开驱动电机。两份程序都没有指令超时保护。收到 `S` 后，两者都会先向电调写入最小值，只有串口版随后会再写入中位值。

![串口和蓝牙测试程序都通过 GPIO 16 控制电调、GPIO 17 控制转向舵机](images/test-pins.svg)

## 选择程序

| 测试程序 | 输入方式 | 用途与状态 |
| --- | --- | --- |
| [serial_test1.ino](serial_test1/serial_test1.ino) | 串口监视器，115200 波特率 | 检查串口指令解析。 |
| [v1.ino](v1/v1.ino) | 经典蓝牙串口（SPP），设备名为 `rc` | 原型尚未完成，详见[已知问题](#已知问题)。 |

## 串口测试

1. 在 Arduino IDE 中安装 ESP32 开发板支持包和 **ESP32Servo**，打开独立目录中的 [serial_test1.ino](serial_test1/serial_test1.ino)。
2. 确认驱动电机已断开，再上传程序。串口监视器选择 **115200** 波特率，行尾选择**换行符（Newline）**。等待约 5 秒，直到出现 `System ready!`。
3. 发送下方的英文问号。正常情况下会收到 `Unknown command`，可以在不改变舵机指令的情况下检查串口通信。

```text
?
```

## 指令说明

每行发送一条指令，字母使用大写。参数应为下表范围内的整数，程序本身没有检查输入是否越界。

| 指令 | 参数范围 | 输出 |
| --- | --- | --- |
| `F` / `B` | 0–180 | 前进 / 倒车指令。即使参数为零，电调信号也会偏离中位。 |
| `L` / `R` | 0–90 | 左转 / 右转指令。 |
| `S` | 无参数 | 串口版先写 0，再写 90。蓝牙版只写 0。 |

## 已知问题

- [v1.ino](v1/v1.ino) 的 `loop()` 末尾缺少一个右花括号，原型按现状无法编译。
- 串口版启动时向电调发送 1500 µs，蓝牙原型启动时发送 1000 µs。按照当前 1000–2000 µs 的设置，[ESP32Servo](https://github.com/madhephaestus/ESP32Servo) 会将 `write(0)` 映射到脉宽下限。两个 Xbox 手柄版本使用的中位信号为 1500 µs。
