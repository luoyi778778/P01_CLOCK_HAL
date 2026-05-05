# P01_CLOCK_HAL - STM32 多功能智能时钟

基于 STM32F103C8T6 + FreeRTOS 的多功能智能时钟，支持实时时钟、温湿度监测、双闹钟语音播报、触摸控制等功能。

## 功能特性

| 功能 | 说明 |
|------|------|
| 实时时钟 | DS1302Z RTC 芯片，显示日期/时间/星期 |
| 温湿度 | DHT11 传感器，每 10 秒采集 |
| LED 数码管 | 74HC595 移位寄存器，3 组分时复用显示 |
| 双闹钟 | 闹钟 1/2 独立开关，支持 5 天工作日模式 |
| 语音播报 | NV020D 语音模块，闹钟响铃 + 8 级音量 |
| 触摸控制 | 触摸传感器控制屏幕亮度/开关 |
| 声控亮屏 | 麦克风检测声音，自动点亮 5 秒 |
| 温度切换 | 摄氏/华氏切换 |
| 时制切换 | 12/24 小时制 |
| 充电指示 | LED 充电状态指示 |

## 工作模式

| 模式 | 说明 |
|------|------|
| SHOW_MODE_NORMAL | 正常显示：时间 + 温湿度 + 状态 |
| SHOW_MODE_TIME_SET | 时间设置：年/月/日/时/分逐项闪烁 |
| SHOW_MODE_ALARM_SET | 闹钟设置：时/分逐项闪烁 |
| SHOW_MODE_VOLUME | 音量调节：8 级 + 语音反馈 |

## 硬件平台

| 项目 | 规格 |
|------|------|
| MCU | STM32F103C8T6 (Cortex-M3, 64KB Flash, 20KB RAM) |
| 系统时钟 | HSE 8MHz, PLL x9, SYSCLK 72MHz |
| APB1 | 36MHz (HCLK/2) |
| APB2 | 72MHz |
| Flash 等待 | 2 wait states |
| 调试接口 | SWD (PA13/PA14) |
| 串口 | USART1 115200bps (PA9-TX, PA10-RX) |

## 硬件连接

### DS1302Z 实时时钟 (GPIO 模拟 3 线接口)

| 信号 | 引脚 | 模式 |
|------|------|------|
| DS_CLK | PA0 | 推挽输出 |
| DS_IO | PA1 | 开漏 (双向数据) |
| DS_RST | PA2 | 推挽输出 |

### NV020D 语音模块 (单线控制)

| 信号 | 引脚 | 模式 |
|------|------|------|
| NVD_BUSY | PA3 | 输入上拉 |
| NVD_CLK | PA4 | 推挽输出 |
| NVD_SDA | PA5 | 推挽输出 |

语音指令: 0x00 播放闹铃, 0xFE 停止, 0xE0+n 设置音量(0-7)。

### 按键 (低电平有效, 内部上拉)

| 按键 | 引脚 | 短按 | 长按(>3s) |
|------|------|------|-----------|
| ALARM_SET | PA6 | 进入闹钟设置 | 进入闹钟设置模式 |
| ALARM_EN | PA7 | 循环切换闹钟使能 | - |
| ALARM_5 | PA8 | 切换 5 天工作日模式 | - |
| UP | PB0 | 数值加 | 切换摄氏/华氏 |
| DOWN | PB1 | 数值减 | 进入音量模式 |
| TIME_SET | PB2 | 切换 12/24h | 进入时间设置模式 |

### LED 数码管 (移位寄存器驱动)

| 信号 | 引脚 | 说明 |
|------|------|------|
| LED_OEA | PB3 | 输出使能 A (低有效) |
| LED_OEB | PB4 | 输出使能 B (低有效) |
| LED_LE | PB5 | 锁存使能 |
| LED_CLK | PB6 | 移位时钟 |
| LED_SDI | PB7 | 串行数据 |
| VCCP00 | PA11 | 时+湿度显示组 |
| VCCP01 | PA12 | 分+温度显示组 |
| VCCP02 | PA15 | 特殊指示符组 |

### 传感器与外设

| 设备 | 引脚 | 说明 |
|------|------|------|
| DHT11 | PB15 | 温湿度传感器 (开漏) |
| TOUCH | PB14 | 触摸传感器 |
| MIC_IN | PB13 | 麦克风信号 |
| MIC_VCC | PB12 | 麦克风电源控制 |
| LIGHT | PB11 | 光照传感器 |
| LED_ON | PB10 | LED 开关 (旋转编码器) |
| P03 | PB8 | 充电指示 LED |
| P04 | PB9 | LED 显示使能 |

## 软件架构

```
P01_CLOCK_HAL/
|-- Core/                        # STM32CubeMX 生成的 HAL 初始化
|   |-- Inc/                     #   main.h, gpio.h, usart.h, hal_conf.h
|   +-- Src/                     #   main.c, gpio.c, usart.c, hal_msp.c
|
|-- MDK-ARM/
|   |-- application/             # 应用逻辑层 (App_)
|   |   |-- App_freeRTOS.c/.h    #   FreeRTOS 任务创建与实现
|   |   |-- App_dateTime.c/.h    #   DS1302Z 日期时间读写
|   |   |-- App_show.c/.h        #   LED 显示模式状态机
|   |   +-- App_switch.c/.h      #   按键/触摸事件处理
|   |
|   |-- interface/               # 硬件接口层 (Inf_), GPIO 模拟驱动
|   |   |-- Inf_DS1302Z.c/.h     #   DS1302Z RTC 驱动
|   |   |-- Inf_dht11.c/.h       #   DHT11 温湿度驱动
|   |   |-- Inf_key.c/.h         #   按键扫描 (消抖 + 长按检测)
|   |   |-- Inf_led.c/.h         #   LED 数码管移位寄存器驱动
|   |   |-- Inf_nv020d.c/.h      #   NV020D 语音模块驱动
|   |   |-- Inf_mic.c/.h         #   麦克风读取
|   |   +-- Inf_touch.c/.h       #   触摸传感器驱动
|   |
|   |-- common/                  # 公共工具层 (Com_)
|   |   +-- Com_debug.c/.h       #   printf 重定向到 UART1
|   |
|   +-- freeRTOS/                # FreeRTOS 内核 (手动集成)
|       |-- FreeRTOSConfig.h     #   配置: 72MHz, 1000Hz tick, 17KB 堆
|       |-- source/              #   tasks.c, queue.c, list.c, ...
|       +-- portable/            #   port.c, heap_4.c
|
+-- Drivers/                     # ST 官方库
    |-- CMSIS/                   #   ARM CMSIS 头文件
    +-- STM32F1xx_HAL_Driver/    #   HAL 库源码
```

### 分层设计

| 层 | 前缀 | 职责 |
|----|------|------|
| 硬件接口层 | Inf_ | GPIO 模拟驱动, 直接操作外设 |
| 应用逻辑层 | App_ | FreeRTOS 任务, 状态机, 业务逻辑 |
| 公共工具层 | Com_ | 调试输出等通用工具 |

## FreeRTOS 任务

| 任务 | 优先级 | 周期 | 功能 |
|------|--------|------|------|
| task_collect | 1 (最低) | 1000ms | 采集 DHT11 (每 10s) 和 DS1302Z (每 1s) |
| task_show | 2 | 持续运行 | 根据当前模式驱动 LED 显示 |
| task_switch | 3 | 50ms | 轮询按键, 触摸传感器 |
| task_alarm | 4 | 1000ms | 检测闹钟条件, 触发 NV020D 语音 |
| task_volume | 4 | 50ms | 音量模式 UI + NV020D 音量控制 |

FreeRTOS 配置:
- 调度方式: 抢占式
- Tick 频率: 1000Hz (1ms)
- 最大优先级数: 5
- 内存分配: heap_4 (合并空闲块)
- FreeRTOS 堆: 17KB
- SysTick 中断手动集成 FreeRTOS tick + HAL tick

## 开发环境

| 工具 | 版本 |
|------|------|
| Keil MDK-ARM | V5.32 |
| STM32CubeMX | 6.12.1 |
| HAL 固件包 | STM32Cube FW_F1 V1.8.6 |
| 编译器 | ARMCC |
| FreeRTOS | V202212.01 |

## 构建与烧录

1. Keil uVision 打开 MDK-ARM/P01_CLOCK_HAL.uvprojx
2. 编译: Project -> Build Target (F7)
3. 烧录: 连接 ST-Link, Flash -> Download (F8)
4. 调试: Debug -> Start/Stop Debug Session (Ctrl+F5)

串口调试: PA9 (TX) @ 115200bps, 通过 Com_debug.h 中 DUBUG_ENABLE 宏控制开关。

## 技术要点

- 所有外设通过 GPIO 模拟协议驱动, 未使用硬件 SPI/I2C
- DHT11 读取使用 taskENTER_CRITICAL() 保护时序敏感的单总线协议
- NV020D 采用单线 PWM 协议, 数据位以 3:1/1:3 占空比编码
- LED 显示 32 位移位寄存器 MSB 优先写入, 3 组电源分时复用
- JTAG 已禁用, 仅保留 SWD 调试接口
- C 库堆 512B + FreeRTOS 堆 17KB, 独立管理
