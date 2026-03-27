# STM32 UART PWM LED Control

通过串口控制LED亮灭和PWM调节亮度的STM32工程。

## 硬件

- MCU: STM32F103C8T6
- LED: PA6 (TIM3_CH1)
- 串口: USART1 (PA9 TX, PA10 RX)

## 功能

| 命令 | 功能 |
|------|------|
| `1` | LED全亮 (100%) |
| `0` | LED熄灭 (0%) |
| `P` + 数字 + 回车 | PWM调光 (0-100%) |

## 串口配置

- 波特率: 115200
- 数据位: 8位
- 停止位: 1位
- 校验位: 无

## 编译

```bash
cd build/Debug
cmake --build .
```

## 烧录

使用ST-Link或其他编程器将 `stm32-uart-pwm.elf` 烧录到MCU。

## 项目结构

```
├── Core/
│   ├── Inc/          # 头文件
│   └── Src/          # 源文件
├── Drivers/          # STM32 HAL驱动
├── cmake/            # CMake配置
└── stm32-uart-pwm.ioc  # CubeMX配置文件
```

## 依赖

- STM32F1xx HAL
- CMake
- arm-none-eabi-gcc