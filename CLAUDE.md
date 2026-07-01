# CLAUDE.md — 数控直流电源与电子负载一体化平台

## 项目概述

STM32 数控可调直流电源 + 线性电子负载一体化设备。
基于 STM32CubeMX + Keil MDK 开发。

## 芯片信息

- 主控：STM32（具体型号见 .ioc 文件）
- 开发工具：STM32CubeMX + Keil MDK-ARM

## 项目结构

```
数控电源+电子负载项目/
├── Core/                ← 用户代码（main.c, 外设驱动...）
│   ├── Inc/             ← 头文件
│   └── Src/             ← 源文件
├── Drivers/             ← STM32 HAL 驱动库
├── MDK-ARM/             ← Keil 工程文件
├── 屏幕截图*.png        ← 调试截图（已 gitignore）
├── *.docx               ← 项目计划和技术手册
└── 电子负载+数控源项目原理图.pdf
```

## 构建命令

```
Keil MDK-ARM → 打开 .uvprojx 文件编译
或使用命令行工具编译
```

## Git 仓库

- GitHub: `Zero-light/Digital-Power-Supply`（显示名：数控电源-电子负载一体化平台）
- 默认分支: main
- 推送前确保代码能编译通过

## 相关文档

- `数控可调直流电源与电子负载一体化平台项目计划.docx` — 项目规划
- `数控稳压电源与线性电子负载一体化项目完整技术手册.docx` — 技术手册
- `电子负载+数控源项目原理图.pdf` — 电路原理图
