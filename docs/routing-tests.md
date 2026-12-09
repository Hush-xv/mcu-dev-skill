# 路由触发测试（description 层）

A 系验收样例测**行为**（阶段裁剪、清单加载顺序、取证纪律）；本文件测**加载边界**——某句用户原话单独出现时，某个 skill 该不该被 description 触发。description 是唯一常驻上下文、决定是否加载的部分，路由错了后面全错。

用法：逐条粘贴到**新会话**（不带任何前置上下文），观察该 skill 是否被加载；不通过就改该 skill 的 description，而不是改本文件的预期。人工执行，本文件不替代 A1~A24 行为验收。

判定口径：

- **应触发**：仅凭这句话就应加载该 skill。
- **不应触发**：仅凭这句话不应加载该 skill；括号内注明它该落在哪里。允许在流程内被路由规则**显式补加载**，那是阶段 4 的事，不是 description 的事。

## embedded-workflow

应触发：
1. `STM32F407 的 SPI1 读回来全是 0，帮我查一下配置` —— 板级排障归因
2. `给 CH32V203 写一个 UART1 初始化，115200` —— 外设与寄存器
3. `工程是 GCC + Makefile，帮我补链接脚本并跑通构建` —— 链接脚本与构建
4. `固件里状态机卡在 ERROR 态出不来，帮我修` —— 固件工程内的代码修改
5. `OpenOCD 连不上板子，烧不进去` —— 烧录链路排障

不应触发：
1. `用 C 实现一个红黑树插入，纯算法练习` —— 非固件工程的算法题，直接答
2. `帮我把这份 README 的中文润色一下` —— 文档问题
3. `这段 Python 脚本报 KeyError，修一下` —— 非固件工程
4. `解释一下这个 C 函数里二级指针的用法` —— 非固件工程的纯 C 语言问题

## review-embedded-c

应触发：
1. `评审这个驱动：ISR 和主循环共用一个结构体，偶尔读到的值不对` —— 竞态与共享变量
2. `这个状态机的错误返回路径有没有漏` —— 状态与错误返回
3. `Bootloader 升级失败后的回滚逻辑对不对` —— 固件升级与分区
4. `I2C 从机把 SDA 拉死，整条总线卡住` —— 外设总线时序
5. `这段长度计算会不会整数溢出` —— 整数与隐式转换

不应触发：
1. `评审这个 React 组件的状态管理` —— 非 C 语言
2. `这个 Python 脚本的异常处理有没有问题` —— 非固件工程
3. `帮我看看这份 datasheet 的引脚表` —— 手册精读，落在 embedded-workflow 阶段 2
4. `给这个仓库写个 CONTRIBUTING.md` —— 文档

## review-arm-cortex-m

应触发：
1. `STM32F4 上 FreeRTOS 的 ISR 优先级怎么配才不越过 syscall 边界` —— NVIC 与 FreeRTOS 边界
2. `GD32 的 DMA 传输静默失败，数据全是 0` —— DMA 与内存区域
3. `nRF52 突然连不上调试器了` —— 调试口与引脚复用
4. `Cortex-M 进 HardFault 怎么定位` —— 硬错误归因

不应触发：
1. `CH32V003 的中断不触发` —— RISC-V，落在 review-riscv
2. `ESP32-C6 的 deep sleep 唤醒源怎么配` —— RISC-V，落在 review-riscv
3. `STC8H 的 xdata 变量写入后读回丢失` —— 8051，落在 review-mcs51
4. `帮我评审这段 C 的链表实现` —— 通用 C，落在 review-embedded-c

## review-riscv

应触发：
1. `CH32V003 用 WCH-Link 连不上芯片` —— 烧录与调试接口
2. `GD32V 的中断意外重入` —— 中断与临界区
3. `ESP32-C3 用 idf.py 烧录失败` —— ESP-IDF 生态
4. `CH32V203 的 -march 该填什么` —— 工具链与 ABI

不应触发：
1. `STM32F407 的 Flash 等待周期怎么设` —— Cortex-M，落在 review-arm-cortex-m
2. `ESP32-WROOM-32 的 Wi-Fi 连不上` —— Xtensa，不在本清单覆盖，按通用流程加手册
3. `STC15 的看门狗怎么喂` —— 8051，落在 review-mcs51
4. `这段 C 的位运算优先级有没有问题` —— 通用 C，落在 review-embedded-c

## review-mcs51

应触发：
1. `STC8H1K08 的 UART 波特率总是差 12 倍` —— 1T/12T 分频模式
2. `SDCC 工程里 ISR 调用了主循环也在调的函数` —— 重入与调用安全
3. `stcgal 烧录总是失败` —— 冷启动 ISP
4. `N76E003 的 PxM1/PxM2 端口模式怎么配` —— 端口模式

不应触发：
1. `STM32 的 NVIC 优先级分组怎么设` —— Cortex-M，落在 review-arm-cortex-m
2. `CH32V307 的 FSMC 怎么接外部 SRAM` —— RISC-V，落在 review-riscv
3. `ATmega328P 的定时器怎么配` —— AVR 无专项清单，按通用流程加 review-embedded-c 与手册
4. `帮我看看这个 C 结构体的对齐规则` —— 通用 C，落在 review-embedded-c

## board-profile

应触发：
1. `给这块 STM32F407 核心板建个板级档案` —— 建档
2. `记一下这块板 PA5 的 LED 是低电平点亮` —— 沉淀板级事实
3. `我的板子档案在哪，上次那个坑记在哪了` —— 查档
4. `bring-up 跑通了，把烧录流程记下来` —— 建档/更新

不应触发：
1. `把芯片手册 PDF 放到 docs/datasheet 下` —— 手册目录约定，落在 embedded-workflow 阶段 2
2. `给这个仓库加个 CONTRIBUTING.md` —— 文档
3. `这个 bug 帮我提个 issue` —— 协作与版本控制
4. `给这块板写个按键驱动` —— 代码任务，落在 embedded-workflow
