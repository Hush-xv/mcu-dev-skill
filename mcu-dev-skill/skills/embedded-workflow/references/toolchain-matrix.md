# 工具链、降级策略与覆盖边界（按需参考）

本文件不随 `embedded-workflow` 的 SKILL.md 常驻上下文。只在下列三种情况读取：

- 门 2 / 门 3 判定（需要工具链、烧录工具或板载检测线索）
- 需要精读手册但文档缺失（执行降级策略）
- 目标架构不在三份专项清单覆盖范围内

## 工具链与烧录矩阵

| 架构 | 编译器 | 烧录/调试 | 板载检测 |
|---|---|---|---|
| ARM Cortex-M | `arm-none-eabi-gcc` | OpenOCD / pyOCD / J-Link | USB VID `0x0483`(ST) / `0x1366`(Segger)；CMSIS-DAP 探针的 VID:PID 依厂商/型号而定（常见如 DAPLink 的 `0x0d28:0x0204`），按探针核对或用工具枚举 |
| RISC-V (WCH CH32V) | `riscv-none-elf-gcc`(xPack) 或 MounRiver 自带 GCC（`.wvproj` 工程走 MounRiver 构建入口） | OpenOCD-WCH / minichlink / WCH-LinkUtility | USB VID `0x1a86`(WCH-Link/CH34x) |
| RISC-V (ESP32-C3/C6) | ESP-IDF (`riscv32-esp-elf-gcc`) | `esptool` / `idf.py flash` | USB VID `0x303a`(Espressif) |
| 8051 (STC 等) | SDCC 或 Keil C51 | `stcgal` / 官方 STC-ISP（串口冷启动 ISP） | USB 转串口 VID `0x1a86`(CH340) |
| Zephyr RTOS 工程 | 工程配置的工具链（Zephyr SDK / GNU Arm Embedded 等）；构建入口 `west build` | 烧录入口 `west flash`（runner 由板级配置决定） | runner 预检能力依板而定——不可预检时要求提供 OS 设备列表或探针枚举结果 |
| PlatformIO 工程 | pio 平台包管理的工具链；构建入口 `pio run` | 烧录入口 `pio run -t upload`（上传目标由 `platformio.ini` 声明） | 串口上传用 `pio device list`（仅列串口，调试探针不在其中）——探针连接不可预检时要求提供设备列表或枚举结果 |

板载检测列的 VID 只是**候选识别线索**（如 `0x1a86` 同时覆盖 WCH-Link 与 CH34x 串口）：确认目标在线还需核对 PID/设备名与工具连接结果（如 OpenOCD 连接输出、`esptool chip_id`、stcgal 握手）；用户提供的设备管理器截图或命令输出同样有效。

手册下载渠道：ST.com（RM/DS/UM/AN 全套）、WCH（wch.cn + MounRiver 文档）、Espressif（espressif.com/docs）、STC（stcmcudata.com，中文）。

## 手册缺失时的降级策略

用户暂无 PDF 时：明确告知需要哪类文档，建议尽快补 `docs/`。按手头证据分两档，避免已有完整 SDK 工程的常规修复被一律降级成框架代码：

- **工程内有既有寄存器定义可参照**（厂商 SDK 头文件、既有驱动与官方例程）：逻辑、并发、状态机类修改不降级，照常交付最小 diff。沿用既有代码已在使用的寄存器位域不逐项标未核对，写法以同工程对同一位域的既有读写序列为参照；只对本次新增或改变用途的寄存器位、时序参数、电气参数标注 **"未经该型号手册核对，烧录前需核对"**，并说明缺的是哪类文档。
- **没有任何既有参照、纯凭通用知识写寄存器**：所有寄存器值与复用配置逐项标注 **"未经该型号手册核对，烧录前需核对"**；此模式下仅生成框架代码与通用逻辑分析，**不输出可直接烧录的确定寄存器配置**。

## 未覆盖架构

清单仅覆盖 ARM Cortex-M、RISC-V（WCH/GD32V/ESP32-C 为专项条目，其余 RISC-V 核查 `review-riscv` 第 9 节）与 8051。AVR/MSP430/PIC/STM8 等平台按通用五阶段流程执行并明确标注"无专项清单"；评审加载 `review-embedded-c`（架构无关 C 质量检查）加构建门禁，芯片/外设细节以该型号手册为准。
