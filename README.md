# CRAIC 蓝牙遥控全地形小车

基于 Arduino 的蓝牙遥控小车：单字符指令控制差速底盘、三自由度机械臂、OLED 状态显示和 GM65 二维码扫描。

作者在原 README 中写明：本项目为 **CRAIC 全地形小车挑战赛** 参赛作品，并**晋级省赛**。本仓库未附成绩单、排名或实测记录，下文不补充任何比赛数据。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Board: Arduino Uno](https://img.shields.io/badge/Board-Arduino%20Uno-00979D.svg)](#硬件清单)
[![Compile](https://github.com/yuanquanlink/CRAIC-bluetooth-car/actions/workflows/compile.yml/badge.svg)](https://github.com/yuanquanlink/CRAIC-bluetooth-car/actions/workflows/compile.yml)

[功能](#功能) ·
[硬件清单](#硬件清单) ·
[引脚表](#引脚表) ·
[接线说明](#接线说明) ·
[蓝牙指令表](#蓝牙指令表) ·
[烧录与使用](#烧录与使用) ·
[目录导览](#目录导览) ·
[开发历程](#开发历程) ·
[已知限制](#已知限制)

---

## 功能

- **蓝牙遥控**：前进 / 后退 / 原地左右转 / 微调弧线转向，以及停止、刹车
- **逐级调速**：步进 20，下限 80、上限 255；一键极速把目标速度设为 PWM 250
- **三自由度机械臂**：大臂摆动、小臂俯仰、夹爪开合；支持归位和两个预设位置，也可用单步指令微调大臂 / 小臂
- **OLED 实时显示**：128×64 SSD1306，显示运动状态、速度和机械臂角度
- **二维码扫描**：GM65 经软件串口读取，结果回传到硬件串口并显示在 OLED 上
- **断连停车**：超过 2 秒没有收到任何串口字符时，电机 PWM 归零

仓库目前**没有**实物照片、实测接线图和 OLED 实拍画面。下面的接线图是按源码画的示意图。

---

## 硬件清单

| 模块 | 型号 / 参数 | 依据 |
|------|-------------|------|
| 主控 | Arduino Uno（ATmega328P） | 原 README 写「Arduino（ATmega328P）」；源码用 Uno 的 I2C 脚 A4/A5，以及 Uno 上等于 A3 的数字脚 17 |
| 电机驱动 | L298N / L9110S 双路 H 桥 | 原 README；源码只对四路 IN 脚输出 PWM，未区分具体驱动板 |
| 驱动轮电机 | 双轴直流减速电机 × 2（差速驱动 + 后万向从动轮） | 原 README 与 `car.ino` 的左右轮控制 |
| 舵机 | MG996R × 2（大臂 / 小臂）+ SG90 × 1（夹爪） | 原 README；`arm.ino` 控制三路舵机 |
| 显示屏 | SSD1306 OLED 128×64（I2C，地址 0x3C） | `OLed_Show.ino` |
| 二维码扫描 | GM65（SoftwareSerial，9600 bps） | `GM65_modele.ino` |
| 蓝牙模块 | HC-05 / HC-06（硬件串口透传，9600 bps） | 原 README；主程序用 `Serial.begin(9600)` 收指令 |

电源电压、电池规格和舵机供电方式在源码里没有定义，这里不补写。

### 依赖库

| 库名 | 用途 | 安装方式 |
|------|------|----------|
| Adafruit SSD1306 | OLED 驱动 | Arduino IDE 库管理器 |
| Adafruit GFX Library | 图形渲染 | Arduino IDE 库管理器（安装 SSD1306 时通常会一并装上 BusIO） |
| SoftwareSerial | GM65 软件串口 | AVR 核心自带 |
| Wire | OLED I2C | AVR 核心自带 |
| ServoTimer2 | 舵机驱动，避免占用 Timer1 | 已包含在本仓库 `ServoTimer2.cpp` / `ServoTimer2.h` |

---

## 引脚表

下表按**当前源码**整理。括号中的文件是定义位置。

| 功能 | Arduino Uno 引脚 | 源码 |
|------|------------------|------|
| 蓝牙串口 RX / TX | D0 / D1（`Serial`） | `Bluetooth_Telecontrol_Car.ino` |
| 左电机 IN1 / IN2 | D5 / D6 | `car.ino`：`MOTOR1_PIN1` / `MOTOR1_PIN2` |
| 右电机 IN1 / IN2 | D9 / D10 | `car.ino`：`MOTOR2_PIN1` / `MOTOR2_PIN2` |
| 舵机 1（大臂） | D3 | `arm.ino`：`SERVO1_PIN` |
| 舵机 2（小臂） | D4 | `arm.ino`：`SERVO2_PIN` |
| 舵机 3（夹爪） | D8 | `arm.ino`：`SERVO3_PIN` |
| GM65：Arduino RX ← 模块 TX | A3（代码写作 `17`） | `GM65_modele.ino`：`Software_Pin_Rx` |
| GM65：Arduino TX → 模块 RX | D2 | `GM65_modele.ino`：`Software_Pin_Tx` |
| OLED SDA / SCL | A4 / A5 | `OLed_Show.ino` 使用 `Wire` 默认脚 |

原 README 把 GM65 写成「RX / TX = A3 / D2」。`SoftwareSerial QRcode(17, 2)` 的第一个参数是 **Arduino 的 RX**，所以应接 **GM65 的 TX**；D2 是 Arduino 的 TX，应接 **GM65 的 RX**。接线时按交叉连接，不要按模块丝印的 RX 去对 A3。

---

## 接线说明

> **这是示意图，不是实物照片，也不是作者实测接线图。**  
> 图中信号关系只来自本仓库的引脚定义和源码。电源、电平和机械安装位置源码没有给出，图中也不编造。

![接线示意图：按源码绘制，非实物照片](docs/wiring-schematic.svg)

```mermaid
flowchart LR
  Phone["手机蓝牙串口 App"] --> BT["HC-05 / HC-06"]
  BT -->|"TX → D0 / RX ← D1"| Uno["Arduino Uno"]
  GM65["GM65"] -->|"TX → A3 / RX ← D2"| Uno
  OLED["SSD1306 OLED"] -->|"SDA A4 / SCL A5"| Uno
  Uno -->|"D5 D6 / D9 D10"| Driver["电机驱动 IN1–IN4"]
  Driver --> Motors["左右减速电机"]
  Uno -->|"D3 D4 D8"| Arm["大臂 / 小臂 / 夹爪舵机"]
```

接线时建议按这个顺序核对：

1. 所有模块与 Arduino **共地**。
2. 蓝牙模块交叉接到 D0/D1。上传程序前先断开蓝牙，避免和 USB 串口抢线。
3. GM65 的 TX 接 A3，RX 接 D2，波特率 9600。
4. OLED 接 A4/A5，确认模块地址是 0x3C。
5. 左电机驱动输入接 D5/D6，右电机接 D9/D10。若驱动板是 L298N，ENA/ENB 需要保持使能。
6. 三路舵机信号线分别接 D3、D4、D8。舵机电流通常不能从 Arduino 5V 脚直接硬扛，具体供电请等作者补实物照片后再按实物连接。

---

## 蓝牙指令表

指令是**单个字符**。主程序读到一个字符后会清空后续缓冲，所以一次只发送一个指令字符。未列出的字符仍会刷新心跳计时，但不会执行动作。

### 运动控制

| 指令 | 功能 | 实现方式（源码） |
|------|------|------------------|
| `F` | 前进 | 左右轮同速正转，PWM = `currentSpeed` |
| `B` | 后退 | 左右轮同速反转，PWM = `currentSpeed` |
| `L` | 左转 | 左轮反转 + 右轮正转，原地旋转，PWM = 180 |
| `R` | 右转 | 左轮正转 + 右轮反转，原地旋转，PWM = 180 |
| `J` | 微左 | 只驱动右轮正转 |
| `K` | 微右 | 只驱动左轮正转 |
| `S` | 停止 | 四路电机 PWM 归零 |
| `E` | 刹车 | 四路满占空比 100 ms 后关闭 |

### 速度控制

| 指令 | 功能 | 源码取值 |
|------|------|----------|
| `W` | 加速 | `currentSpeed + 20`，上限 255 |
| `Z` | 减速 | `currentSpeed - 20`，下限 80 |
| `G` | 一键极速 | `currentSpeed = 250`（`FULL_SPEED`） |

上电默认速度是 150。`G` 只改速度变量，不会自动开始前进；要运动仍需再发 `F` / `B` 等运动指令。

### 机械臂控制

| 指令 | 功能 | 源码取值 |
|------|------|----------|
| `O` | 夹爪张开 | 舵机 3 脉冲 700 µs |
| `C` | 夹爪夹紧 | 舵机 3 脉冲 1300 µs |
| `H` | 机械臂归位 | 大臂 110°，小臂 35°，夹爪 1000 µs |
| `1` | 预设位置 A | 大臂 130°，小臂 110° |
| `2` | 预设位置 B | 大臂 200°，小臂 175° |
| `U` | 大臂升 | 大臂角度 +10°，限制在 0–270° |
| `D` | 大臂降 | 大臂角度 −10°，限制在 0–270° |
| `V` | 小臂升 | 小臂角度 +10°，限制在 0–225° |
| `N` | 小臂降 | 小臂角度 −10°，限制在 0–225° |

大臂 / 小臂角度会映射到 750–2250 µs。小臂在映射前会先加 45° 补偿。夹爪直接写脉冲宽度，不走角度映射。

### 辅助功能

| 指令 | 功能 |
|------|------|
| `Q` | 触发 GM65 扫描。函数会一直等到读到非空数据，期间主循环不再处理新指令 |
| `I` | 串口查询：大臂角度 / 小臂角度 / 夹爪百分比，以及当前速度 |
| `?` | 串口打印帮助：`F/B/L/R/J/K/S/E \| W/Z/G \| O/C/H/1/2/U/D/V/N \| Q/I/?` |

---

## 烧录与使用

Arduino IDE 要求：**草图文件夹名必须和主程序 `.ino` 同名**。本仓库克隆下来的文件夹叫 `CRAIC-bluetooth-car`，主程序却是 `Bluetooth_Telecontrol_Car.ino`，而且 `.ino` 文件都在仓库根目录，没有 `arm` 子文件夹。请按下面步骤准备一份可打开的草图目录。

### 1. 克隆仓库

```bash
git clone https://github.com/yuanquanlink/CRAIC-bluetooth-car.git
cd CRAIC-bluetooth-car
```

### 2. 做成 Arduino 能打开的草图文件夹

```bash
mkdir -p ../Bluetooth_Telecontrol_Car
cp Bluetooth_Telecontrol_Car.ino car.ino arm.ino OLed_Show.ino GM65_modele.ino ServoTimer2.cpp ServoTimer2.h ../Bluetooth_Telecontrol_Car/
```

然后用 Arduino IDE 打开：

```text
Bluetooth_Telecontrol_Car/Bluetooth_Telecontrol_Car.ino
```

同一文件夹里必须同时有 `car.ino`、`arm.ino`、`OLed_Show.ino`、`GM65_modele.ino`、`ServoTimer2.cpp`、`ServoTimer2.h`。只打开 `arm.ino` 或只打开仓库根目录，都无法按完整工程编译。

也可以不复制，直接用 `arduino-cli`：

```bash
arduino-cli core update-index
arduino-cli core install arduino:avr
arduino-cli lib install "Adafruit SSD1306" "Adafruit GFX Library"

mkdir -p /tmp/Bluetooth_Telecontrol_Car
cp Bluetooth_Telecontrol_Car.ino car.ino arm.ino OLed_Show.ino GM65_modele.ino ServoTimer2.cpp ServoTimer2.h /tmp/Bluetooth_Telecontrol_Car/
arduino-cli compile --fqbn arduino:avr:uno /tmp/Bluetooth_Telecontrol_Car
```

### 3. 安装依赖并选择开发板

1. Arduino IDE → 工具 → 管理库，安装 `Adafruit SSD1306` 和 `Adafruit GFX Library`
2. 开发板选 **Arduino Uno**
3. 选择对应串口后上传

原 README 写过「Arduino Uno / Mega」。本仓库这次只把 **Uno** 作为接线与文档目标：`GM65_modele.ino` 使用脚 17，Uno 上 17 等于 A3，Mega 上不是。

### 4. 上车使用

1. 按 [接线说明](#接线说明) 接好信号线并共地
2. 上传完成后重新接上蓝牙模块
3. 手机安装蓝牙串口 App（原 README 举例为 **Serial Bluetooth Terminal**），配对 HC-05 / HC-06
4. 发送单字符指令。上电后串口会打印 `Ready`，OLED 先显示 `Init...`
5. 需要帮助时发送 `?`，查询状态时发送 `I`

本次文档升级在维护者环境中用 `arduino-cli` 对 `arduino:avr:uno` 做过编译，结果通过。这只说明源码能通过编译，不代表已经在实车上跑过。

---

## 目录导览

```text
CRAIC-bluetooth-car/
├── README.md                         # 本说明
├── LICENSE                           # MIT
├── Bluetooth_Telecontrol_Car.ino     # 主程序：指令解析、心跳超时
├── car.ino                           # 电机：差速驱动、调速、刹车
├── arm.ino                           # 机械臂三路舵机
├── OLed_Show.ino                     # OLED 显示
├── GM65_modele.ino                   # GM65 软件串口扫描
├── ServoTimer2.cpp                   # 基于 Timer2 的舵机驱动
├── ServoTimer2.h
├── docs/
│   ├── wiring-schematic.svg        # 源码整理的接线示意图（非实物照片）
│   ├── development-history.md      # 开发历程与版本时间线
│   ├── design/                     # 设计与结构说明
│   ├── parts/                      # 独立模块说明
│   ├── verification/               # 编译与验证记录
│   └── history-assets/             # 场地视频截帧（仅供场地参考）          # 接线示意图（非实物照片）
└── .github/workflows/
    └── compile.yml                   # 用 arduino-cli 编译 Uno 目标
```

Arduino 会把同一草图目录下的多个 `.ino` 拼成一份程序。`ServoTimer2` 以 `.cpp` / `.h` 形式放在同一目录，由主程序 `#include "ServoTimer2.h"`。

---

## 开发历程

CRAIC 全地形小车是合作项目。这里记录的是蓝牙遥控小车程序的版本变化：

- 2026-04-28：早期版，第二路电机用舵机定时器脉冲驱动，已有心跳超时停车，附电脑端控制程序。
- 2026-05-14：整合版 V2，整理结构，电机驱动统一为 PWM。
- 2026-05-16：补充中文注释，新增机械臂点动和角度限制。
- 2026-05-30：夹爪改为脉冲控制，显示改为百分比。
- 2026-06-16：上传到 GitHub。

- [开发历程](docs/development-history.md)

**设计文档**

- [控制设计整理](docs/design/control-design.md)

**验证记录**

- [验证记录说明](docs/verification/verification-notes.md)

**有意思的小部分**

- [夹爪从角度控制改为脉冲控制](docs/parts/gripper-pulse-control.md)
- [心跳超时停车](docs/parts/heartbeat-timeout.md)
- [电脑端图形控制程序](docs/parts/pc-controller.md)

---

## 技术说明

以下内容保留自原 README，并按源码核对过机制本身。

**ServoTimer2 自定义舵机库**  
标准 Arduino `Servo` 库使用 Timer1，与 D9/D10 的 PWM 电机控制产生冲突。本项目使用基于 Timer2 溢出中断的 `ServoTimer2`，用计数器值和余数产生舵机脉冲，避免和电机 PWM 争用 Timer1。

**心跳超时停车**  
主循环大约每 10 ms 检查一次 `millis() - lastCmdTime`。超过 2000 ms 就调用 `stop()`，把电机 PWM 归零。超时后走停止，不走刹车。任意收到的字符都会刷新计时，包括未识别指令。

**`F()` 宏节省 SRAM**  
串口和 OLED 上的多数固定字符串使用 `F()`，放在 Flash 中，给 ATmega328P 的 SRAM 留空间。

---

## 已知限制

- 仓库没有单独的实物照片、实测接线图和 OLED 画面；`docs/history-assets/` 里是场地视频截帧，仅供场地参考。示意图不能代替实拍。
- 文档目标板是 Arduino Uno。Mega 可以编译通过，但脚 17 与 A3 的对应关系和 Uno 不同，不能按本文引脚表直接接线。
- `Q` 扫描在 `gm65_read()` 里阻塞等待，直到收到非空数据；等待期间心跳检测和后续指令都不会运行。
- 心跳超时后会停车，但 OLED 不一定马上改成停止画面。
- 蓝牙与 USB 共用硬件串口 D0/D1，上传和蓝牙遥控不能同时占用这对引脚。
- 原 README 中的部分数值与当前源码不一致（例如极速 PWM、预设角度、夹爪开合单位）。本文指令表已改成与源码一致。
- 本次升级没有改固件行为，也没有补做实车测试。编译通过不等于运动方向、舵机方向或扫描流程已经在实物上核对过。
- 比赛结果只保留作者原文中的「晋级省赛」表述，仓库内没有成绩证明材料。

### 建议作者补充的实拍材料

1. 整车正面、侧面、背面照片  
2. Arduino 与电机驱动板近景  
3. 机械臂三个关节和夹爪近景  
4. OLED 上电、运动状态、速度、机械臂角度、扫码结果等真实画面  
5. 蓝牙模块、GM65、OLED 的实际接线特写  
6. 如有条件，补一张按实物拍摄的接线图或标注照片  

---

## 许可证

本仓库使用 [MIT License](LICENSE)。
