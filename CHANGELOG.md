# Changelog

版本策略：本地迭代不升版；仅在发布节点统一升——功能级变化升次版本（0.x → 0.y），修复合并入下一次发布。发布时同步 git tag 与 GitHub Release。

## 未发布
- 阶段 2 新增子代理委托：宿主提供子代理能力时把手册精读交给只读子代理，简报要素、回收后逐条核对与验证状态标注写明；不支持或手册量小时主代理内联执行，纪律不变
- 新增 `CONTRIBUTING.md`（仓库结构、加/改 skill 流程、口径单一来源、验收与路由测试、版本与发布）与 `templates/skill-template/SKILL.md` 新清单模板
- 新增 `docs/routing-tests.md`：每个 skill 一组「应触发 / 不应触发」的用户原话，测 description 层的加载边界（人工执行，不替代 A1~A24）；`validate_repo.py` 校验其章节集合与技能集合一致、两类各不少于 3 条
- embedded-workflow 阶段 4 排障路由：架构清单"症状→原因→修法"表查到的原因只作候选，要用证据确认根因后才按修法改，根因未明时不以加延时、重试、复位重初始化或放宽超时兜底；新增验收样例 A21
- 小改动判据由「10 行以内且只有一种合理改法」改为「低风险且改法唯一，行数仅作参考」，与全局 AGENTS.md 对齐；验收样例 A20 换用非时序示例
- embedded-workflow 排障路由按症状分流（平台强相关先查架构清单，软件逻辑/竞态/状态漂移直接先加载 `review-embedded-c`）；手册缺失降级策略按工程有无既有 SDK 头文件/驱动参照分两档；评审规范与验证状态新增反汇编实证（`.o`/`.elf` + `objdump`）
- review-riscv 新增第 9 节「通用 RV32 裸机」（自定义本地中断、`csrrci` 保存/按原 MIE 恢复并带 `"memory"` clobber、M 扩展与软件例程、`AT(...)` 手动 LMA 溢出核对），症状表扩至 Top 13
- review-embedded-c §4 补充共用外设寄存器 RMW 临界区与增量状态重算/校准条目，§5 补充反汇编核对指令顺序条目；配套更新 README、验收样例 A3 并新增 A22~A23
- README 验收编号与任务模式覆盖表述校正（A1–A23；纯分析无专属样例，覆盖的是其余四种任务模式）；验收样例 A21 判定措辞去歧义（"未先查表就改代码"）
- embedded-workflow 阶段 3 新增版本控制写操作边界（不擅自 commit/push、不改 `.gitignore`、不切分支）
- 评审规范与 review-embedded-c §5 要求反汇编前确认产物时间戳晚于被评审源码，过期产物的结论降级为"产物可能过期"；review-embedded-c description 补充触发词以利自动路由
- validate_repo.py 修正 plugin manifest 解析失败时的误导报错，并新增 CHANGELOG 最新已发布版本与 manifest 版本一致性校验
- README 定位改为 agent 通用（基于 SKILL.md 规范，去除 ZCode 专属框架表述）；安装章节按宿主分列，其它支持 SKILL.md 的 agent 以拷贝技能目录方式安装
- 阶段 1 查档改为先 Glob 再按板名/型号匹配后通读，不匹配的档案只记标题（多板项目不再把全部档案灌进上下文）；补充扫描范围上限——只读判定所需文件，不遍历全量源码树
- 阶段 5 新增资源预算核对（map/size 输出的 Flash、RAM 余量与最坏栈深度；优化档位与 `--gc-sections`、调试宏去留是否与工程声明一致），明确不擅自更改优化等级
- review-embedded-c 新增第 6~8 节：低功耗与电源管理、固件升级/Bootloader/分区、外设总线时序（I2C 锁死恢复、SPI 模式与片选时序、UART/RS485 误差与方向切换、CAN 位时序与采样点），description 同步补触发词
- 三份架构清单补平台侧低功耗条目（模式名与唤醒寄存器一律指向该型号手册，不跨系列套用）；阶段 4 路由规则新增低功耗/升级分区/总线时序先加载 review-embedded-c 对应章节
- board-profile 第 6 块「配方」要求注明出处仓库/SDK 版本或 commit 与抄录日期，出处版本变化后降级为「参考」
- 新增验收样例 A24（总线症状路由与清单加载顺序，只测路由不测节内容）；.gitignore 补 `__pycache__/`
- 上下文效率：阶段 2 精读粒度由「按 15~20 页精读目标章节」收窄为「按页码区间一次取 3~8 页，够回答当前决策即停」，并要求同一章节一次任务内只精读一次、摘录后不保留原始 PDF 文本；工具链与烧录矩阵、手册下载渠道、缺手册降级策略、未覆盖架构外置到 `embedded-workflow/references/toolchain-matrix.md`（SKILL.md 只留指针，链接受校验脚本守护）；`embedded-workflow` description 收窄到芯片/外设/构建烧录/板级排障类；反汇编范围限定为 `--disassemble=<symbol>` 或地址区间，禁止 dump 整个 `.elf`
- 口径去重：铁律 2 的降级策略指向 `references/toolchain-matrix.md`；board-profile 查档措辞与阶段 1 对齐（匹配后通读）；Environment Profile 按任务模式只填相关字段，不生成空表；README 校验脚本说明补上新增检查项
- 严重度定义与最小 diff 口径只保留在 `embedded-workflow` 阶段 4 一处：`review-embedded-c` 报告格式不再重述 Critical/High/Medium；三份架构清单首段与 description 改为指向该 skill 的指针
- validate_repo.py 新增 README 验收编号范围与条数校验（README 写 `A1–A19` 或条数与 `docs/acceptance-examples.md` 不符会报错）
- `embedded-workflow` description 负向范围限定为「非固件工程」：固件工程内的代码修改仍走本流程（阶段 3 写纪律、门禁与版本控制边界不被跳过），只有语言层检查交 `review-embedded-c`——与阶段 4 路由规则和 review-embedded-c「修改请求遵循项目工作流」的口径对齐
- 阶段 5 资源预算补一句：所用工具链的 map/size 不含最坏栈深度时，按对应架构清单的栈与调用链相关条目核对并标注为估算（不写具体工具链机制，避免未经手册核实的断言）

## 0.6.0 — 2026-11-30

相对 0.5.0 的增量（命令精简 + 小改动模式）：

- `/mcu-pipeline` 精简为模式判定 + 引用主工作流（16→10 行），消除与 embedded-workflow 的重复口径——该重复曾导致两轮审查发现的口径漂移
- embedded-workflow 新增**小改动**任务模式（10 行以内且只有一种合理改法）：免阶段产出和探测提问，只跑构建检查；落在 ISR、临界区或时序敏感路径的仍走代码修复模式。铁律 1 收窄提问范围：探测不到的信息里，只有答错会坏硬件或难回头的才问，其余写明假设后继续。配套更新 `/mcu-pipeline` 模式清单、README 与验收样例 A20

## 0.5.0 — 2026-11-18

相对 0.4.0 的增量（协作者增量 + 深审修正）：

- 新增 `review-embedded-c` skill：架构无关的嵌入式 C 质量评审（整数/指针/状态/并发/工具证据五类清单），与三份架构清单分层配合——通用语言风险与芯片/ABI 细节分离
- 三份架构清单按问题范围裁剪核查条款：窄范围任务只核查相关路径，全面评审或跨类目改动才逐类完整检查
- 阶段 2 手册精读条件化：仅结论依赖硬件实现时精读；纯 C 逻辑/文档问题跳过——降低无关任务的上下文开销
- 阶段 3 口径优化：volatile 按编译器/ABI 判断且不机械套用；magic number 规则区分"含义不明的散落值"与"有配置含义的常量"；错误处理跟随模块现有接口
- 阶段 4 分层路由：代码评审先加载 review-embedded-c 再加载架构清单；症状排障先查架构清单，涉及 C 语言根因再加载通用清单；**同一发现只报告一次，注明由哪层清单定位**
- 未覆盖架构明确可用组合：`review-embedded-c` + 通用五阶段 + 构建门禁
- 新增 scripts/validate_repo.py：仓库自检（frontmatter/名称匹配/本地链接/JSON/版本同步/README 技能清单/验收编号连续性）
- README 与市场描述更新（含新 skill）；插件清单与市场描述同步

## 0.4.0 — 2026-11-15

相对 0.3.0 首发的全部增量（模糊症状协议 + 十五轮外部审查修正）：

- **模糊症状协议**：查板级档案 → 静默扫工作区推断型号 → 都失败则小步分诊（2~4 条高概率假设各附验证动作 + 一条简短提问收集 ≤3 个必要字段）
- 第一轮审查修正：SWD 失联改 Connect-Under-Reset 路径；WCH-LinkE 依据改为 1-wire SDI 接口兼容性；时钟未使能的后果标注依型号而异；Keil/IAR/SDK 管理的工程不套通用文件门禁
- 第二轮审查修正：`/mcu-pipeline` 步骤与最小 diff 口径统一；中断控制器按平台区分（WCH PFIC / GD32V ECLIC / ESP32-C IDF）；门 2 分开判定编译工具与烧录工具；新增烧录执行边界（确认芯片/设备/擦除后才执行）；板级档案过期以关键事实为准；新增行为验收样例 docs/acceptance-examples.md
- 第三、四、五、六轮审查修正：**Flash 等待周期顺序更正**（升频先增等待再切高频）；Makefile 生成只由门 1+编译工具控制（门 3 仅阻止烧录）；优先使用工程已有构建系统；门 1/2 按构建系统判定（设备包/SDK 管理的资源不要求在项目目录）；ARM 清单按平台标注（STM32/GD32 专属项与 RP2040 XIP 差异）；结果分级 构建成功≠烧录成功≠功能实测通过，档案只在功能实测后建档；**证据等级**（手册证实/多源互证/经验候选）取代置信度阈值；修复默认最小可应用 diff；验收样例增至 A1~A8
- 第七、八轮审查修正：GD32 Flash 等待周期寄存器按系列查（如 FMC_WS.WSCNT，非 FLASH_ACR.LATENCY）；门 1 应用入口按框架判定（`main()`/`app_main()`）；ILP32E 栈对齐明确 4 字节；阶段 1 补充 ESP-IDF/Zephyr 识别特征并要求组合判断；门 2 补 Zephyr（west）/PlatformIO（pio）构建入口；`/mcu-pipeline` 先判任务模式再执行阶段；新增 A10 ESP-IDF 自动识别样例
- 第九轮审查修正：Zephyr 识别改为候选特征组合（`prj.conf`/`find_package(Zephyr)`/应用目录结构；`west.yml` 在 workspace manifest 仓库，需向上查 `.west/config`）；工具链矩阵补 Zephyr（west build/flash，runner 按板级配置）与 PlatformIO（pio run/upload）完整门禁条目；FIFO 与未用引脚检查项泛化
- 第十轮审查修正：STC8 EXTRAM 方向澄清（清零启用，按型号手册设定）；sbit 位地址规则限定可位寻址 SFR；SDCC 中断编号 n 与向量地址 0x0003+8n 区分；`/mcu-pipeline` 按模式限定输出（只评审不出 diff）；铁律 3 改为"未过的门只停止其保护的动作"；阶段 1 查询顺序明确（档案→扫描→补问）；模糊症状提问口径统一
- 第十一轮审查修正：`/mcu-pipeline` 烧录任务改为使用工程已有构建系统；矩阵拆分构建/烧录/检测三列；MCS-51 端口模式按厂商分支；位寻址范围补 0xF8；新增 A11/A12 样例
- 第十二、十三轮审查修正：STC8G/8H 端口复位默认高阻（除 P3.0/P3.1）；MounRiver `.wvproj` 识别；CMSIS-DAP VID 按厂商核对；pdata 术语更正；定时器两步计算公式；STC15 复位默认细分子系列；板级症状档案逐条标注证据状态（已实测/候选）
- 第十四、十五轮审查修正：A11 收敛为纯代码修复模式；新增 A13 实际烧录确认样例；CMSIS-DAP VID 更正为 ARM 0x0d28（DAPLink 0x0d28:0x0204）；验收样例 A1~A13 覆盖全部四种任务模式

**已知未验证项**：插件实际安装与 A1~A13 行为验收尚未执行（见 docs/acceptance-examples.md）；GitHub 市场源在部分网络环境刷新超时（推荐 clone 本地添加）；插件 agents/ 形态未启用。

## 0.3.0 — 2026-11-15

- 五阶段工作流：环境分析 → 手册精读 → 编码 → 硬件评审 → 构建门禁
- 三份架构评审清单（ARM Cortex-M / RISC-V / 8051）+ 症状 → 常见原因 → 验证与修法表
- 板级档案 skill：事实表（引脚带极性）/防错规则/排障表/烧录恢复梯，三级验证状态（硬件实测/手册推导/未验证）并记录测试日期与料号
- 表述与报告纪律：祈使句、完整引脚/寄存器名、事实用表格、机制用散文
