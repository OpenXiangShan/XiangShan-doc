---
slug: biweekly-118
date: 2026-12-23
categories:
  - Biweekly
---

# 【香山双周报 118】20261223 期

欢迎来到香山双周报专栏，我们将通过这一专栏定期介绍香山的开发进展。本次是第 118 期双周报。

本期双周报将专题介绍近期合入香山主线的 TraceRTL。它通过回放预先采集的指令踪迹，将 CPU 设计中的功能组件与性能组件解耦。即使相关功能尚未全部实现并通过验证，开发者也能在香山 RTL 上评估新微架构特性对性能的影响。

关于香山近期开发进展，前端扩展分支预测到取指队列的接口，为多块预测做准备。后端统一中断元数据的传递，访存与缓存加入 L1 DCache 的 ECC 恢复和 RERI 错误上报。XSAI 为默认矩阵配置加入块缩放乘加。XS-GEM5 增加 10 宽昆明湖 V5 探索配置，并继续完善矩阵全系统模型。

<!-- more -->

## TraceRTL 合入香山主线

性能探索是香山敏捷开发基础设施的重要一环。香山团队已围绕 NEMU 指令模拟器、XS-GEM5 架构模拟器、切片采样与 GSIM 仿真器等工具，建设了覆盖不同抽象层次的性能评估平台。在这些工具之上，要获得更贴近真实芯片的微架构时序行为，最终仍需回到寄存器传输级（RTL）设计本身。但传统上，要在 RTL 上评估一项新的微架构特性，往往必须先补齐与之相关的全部功能实现并通过验证，才能开始性能评估。

香山团队开展的 TraceRTL<a id="fnref:1" href="#fn:1"><sup>[1]</sup></a> 工作为这一问题提供了一条新路径。TraceRTL 通过将 CPU 设计中的功能组件与性能组件解耦，在适当放宽非关键功能正确性要求的同时，保持性能评估的准确性。具体而言，TraceRTL 的输入是预先采集的**指令踪迹流（trace stream）**。指令踪迹流是一系列记录，每条记录对应正确路径上的一条指令，由 NEMU 或 QEMU 在运行程序时捕获。每条记录保存可能影响性能的信息，包括 PC、指令编码、控制流结果与目标地址、异常与中断，以及访存地址。由于回放时直接输入踪迹，无需可执行镜像，TraceRTL 摆脱了对原始源码和运行时外设环境的依赖。配合论文提出的 TraceBridge 踪迹转换技术，还能进一步支持不同指令集架构（ISA）的负载。

在回放过程中，TraceRTL 将踪迹中的关键信息动态注入到产生性能关键事件的模块中，而重命名、发射、分支预测、缓存、TLB、预取器等模块仍作为真实 RTL 运行，DRAM 访问仍由内存模型模拟。核心改动可以分为**执行流**、**控制流**、**异常与中断**、**内存访问**和**数据延迟模拟**五个方面。

以其中最关键的执行流改动为例，TraceRTL 接管了前端取指单元（IFU）中的部分指令数据通路，将 Trace 模块提供的 PC 和指令编码注入取指流程并送入后端，从而为后端流水线与访存模块提供真实的指令流输入。

![TraceRTL 执行流示意图，TraceReader 向取指单元提供指令踪迹](./figs/biweekly-118/tracertl.png)

其余四个方面的改动，则分别负责让分支跳转、异常陷入、访存地址转换以及数据相关延迟等行为与踪迹保持一致。

目前，TraceRTL 相关改动已合入香山主线。具体的使用说明和踪迹生成方法可分别参考 [TraceRTL 使用文档](https://github.com/OpenXiangShan/XiangShan/blob/kunminghu-v3/docs/tracertl/README.md) 和 [NEMU 的 `--tracefile` 选项](https://github.com/OpenXiangShan/NEMU/blob/dev-tracertl-v3/src/monitor/monitor.c#L329)，也可以通过下面的命令直接构建和使用踪迹驱动的香山。

```bash
# 构建
export NOOP_HOME=/abs/path/to/XiangShan
make emu-tracertl -j$(nproc) \
  SIM=gsim WITH_DRAMSIM3=1 DRAMSIM3_HOME=/abs/path/to/DRAMsim3

# 使用
./build/emu --no-diff --tracertl-file /abs/path/to/trace.zstd
```

后续将尝试在两个方面对 TraceRTL 进行扩展。

- **拓展更多负载类型**，面向更多领域的工作负载（benchmark）生成踪迹和采样切片，丰富性能评估的场景覆盖。
- **模块级独立踪迹驱动**，针对分支预测器（BPU）、指令缓存（ICache）等性能敏感模块，探索模块级的单独踪迹驱动回放，进一步提升局部性能探索的效率。相关工作目前正在开发中。

## 近期进展

### 前端

- RTL 新特性
  - 扩展 BPU 到 FTQ 的接口，支持将同一组预测中的多个取指块写入连续表项，为双跳转预测提供接口，默认仍为单块预测（[#6797](https://github.com/OpenXiangShan/XiangShan/pull/6797)）

- Bug 修复
  - 在取指单元停顿期间保留 ICache 的 ECC 检查结果，避免 SRAM 输出失效后丢失判定（[#7147](https://github.com/OpenXiangShan/XiangShan/pull/7147)）
  - 双块 ICache 预取检测到异常时丢弃第二块，避免第二块在异常标记丢失后继续发起访问（[#7236](https://github.com/OpenXiangShan/XiangShan/pull/7236)）

- 调试工具
  - 修正返回指令的误预测归因，按预测和实际分支的位置是否一致区分位置与目标错误（[#7102](https://github.com/OpenXiangShan/XiangShan/pull/7102)）

### 后端

- Bug 修复
  - 昆明湖 V2 和 V3 通过 ROB 向异常入口传递选定的中断元数据，使 CSR 和 DiffTest 使用同一份中断信息，并保留编号为 0 的虚拟中断（[#7124](https://github.com/OpenXiangShan/XiangShan/pull/7124)、[#7143](https://github.com/OpenXiangShan/XiangShan/pull/7143)）
  - 显式写入 `minstret` 时，避免写入指令退休后再次递增计数器（[#6925](https://github.com/OpenXiangShan/XiangShan/pull/6925)）
  - 阻止触发非法指令或虚拟指令异常的返回指令使用旧目标重定向，并取消 `DRET` 执行时对 `dcsr` 的更新（[#7058](https://github.com/OpenXiangShan/XiangShan/pull/7058)、[#7164](https://github.com/OpenXiangShan/XiangShan/pull/7164)）
  - 修复昆明湖 V2 和 V3 在刷新后首次取指触发客户页异常时的地址上报，仅在 VS 级为 Bare 模式时重构地址（[#7181](https://github.com/OpenXiangShan/XiangShan/pull/7181)、[#7182](https://github.com/OpenXiangShan/XiangShan/pull/7182)）
  - 从 ROB 退休控制移除仅用于 DiffTest 的信号，按压缩表项的异常状态决定提交，使开启与关闭 DiffTest 时的退休行为一致（[#7213](https://github.com/OpenXiangShan/XiangShan/pull/7213)）
  - 当原生触发器的断点会重入当前异常处理程序时，按目标特权级和中断使能状态阻止该断点（[#7223](https://github.com/OpenXiangShan/XiangShan/pull/7223)）

- 代码质量
  - 重整 ROB 的入队、提交与重定向恢复逻辑，复用分 bank 的分配与读写控制（[#7073](https://github.com/OpenXiangShan/XiangShan/pull/7073)）

### 访存与缓存

- RTL 新特性
  - 为 L1 DCache 增加 ECC 纠错、本地恢复和访存重放，并用 RISC-V RERI 错误记录统一上报缓存及不可缓存访问错误（[#6821](https://github.com/OpenXiangShan/XiangShan/pull/6821)）
  - 重构 MissTrack 和 MissQueue 的投机缺失请求路径，使用完整虚拟缓存行地址预测，并在目标 L2 分片空闲时发出投机请求（[#7120](https://github.com/OpenXiangShan/XiangShan/pull/7120)、[#7176](https://github.com/OpenXiangShan/XiangShan/pull/7176)）
  - 将 Load 重放队列的容量预留提前到 OG1，在请求进入流水线时分配表项，并用位图管理可用项（[#7118](https://github.com/OpenXiangShan/XiangShan/pull/7118)）
  - 按实际占用限制 MissQueue 预取请求数量，让需求请求优先分配和合并，并在需求请求接管预取表项时归还配额（[#7180](https://github.com/OpenXiangShan/XiangShan/pull/7180)）
  - 为 OpenLLC 的树形 PLRU 增加可选的干净行优先替换策略，优先使用无效路，其次在可用时选择干净行（[XSCache #126](https://github.com/OpenXiangShan/XSCache/pull/126)）

- Bug 修复
  - 跨 16 字节的 store 拆分后，对尚无法获得转发数据的年轻 load 发起重放，避免 load 读取旧值（[#6388](https://github.com/OpenXiangShan/XiangShan/pull/6388)）
  - 在内存保护表配置改变时，统一冲刷地址翻译流水线中的在途请求和缓存状态（[#6468](https://github.com/OpenXiangShan/XiangShan/pull/6468)、[#7110](https://github.com/OpenXiangShan/XiangShan/pull/7110)）
  - 将昆明湖 V2 的页异常项处理及 L1 TLB 多重命中修复同步到 V3，避免缓存失效的页异常结果，并在多重命中时清除冲突项（[#6953](https://github.com/OpenXiangShan/XiangShan/pull/6953)）
  - 昆明湖 V2 使用去除指针标签后的地址完成翻译、异常上报和段访存断点比较，并按当前虚拟化状态执行 `SFENCE.VMA`（[#7140](https://github.com/OpenXiangShan/XiangShan/pull/7140)、[#7153](https://github.com/OpenXiangShan/XiangShan/pull/7153)）
  - 修复昆明湖 V2 的两类 load 重放问题，非对齐访问末段待重放时保留顺序检查，回填报错时避免再次快速重放（[#7078](https://github.com/OpenXiangShan/XiangShan/pull/7078)、[#7179](https://github.com/OpenXiangShan/XiangShan/pull/7179)）
  - 修复昆明湖 V2 中 ROB 指针回绕导致的误回滚，防止已提交但仍在队列中的 load 被回滚或取消（[#7174](https://github.com/OpenXiangShan/XiangShan/pull/7174)、[#7183](https://github.com/OpenXiangShan/XiangShan/pull/7183)）
  - 修复昆明湖 V2 不可缓存向量 store 的异常处理，确保故障项经过向量异常处理路径，防止同一指令的后续元素误写内存（[#7141](https://github.com/OpenXiangShan/XiangShan/pull/7141)）
  - 修复昆明湖 V2 和 V3 上原子操作回填时的重复执行，避免同一次回填进入处理流水线后又触发重放（[#7169](https://github.com/OpenXiangShan/XiangShan/pull/7169)、[#7197](https://github.com/OpenXiangShan/XiangShan/pull/7197)）
  - 阻止需要写权限的请求并入仅申请读权限的 L2 预取项，避免错误授予写权限，修复已接入昆明湖 V2 和 V3（[#7145](https://github.com/OpenXiangShan/XiangShan/pull/7145)、[XSCache #98](https://github.com/OpenXiangShan/XSCache/pull/98)、[#7206](https://github.com/OpenXiangShan/XiangShan/pull/7206)）
  - 昆明湖 V2 的 L2 在全缓存刷出期间也上报新检测到的标签 SRAM ECC 错误（[CoupledL2 #539](https://github.com/OpenXiangShan/CoupledL2/pull/539)）
  - OpenNCB 在生成硬件时检查 AXI ID、QoS、区域字段及在途事务数量配置，防止参数截断或容量越界（[OpenNCB #24](https://github.com/OpenXiangShan/OpenNCB/pull/24)、[OpenNCB #25](https://github.com/OpenXiangShan/OpenNCB/pull/25)、[OpenNCB #26](https://github.com/OpenXiangShan/OpenNCB/pull/26)、[OpenNCB #29](https://github.com/OpenXiangShan/OpenNCB/pull/29)）
  - 修正 OpenNCB 的 CHI 链路退激活流程，待接收信用全部收回后完成应答，并单独处理 REQ 和 DAT 的信用归还（[OpenNCB #27](https://github.com/OpenXiangShan/OpenNCB/pull/27)、[OpenNCB #28](https://github.com/OpenXiangShan/OpenNCB/pull/28)、[OpenNCB #30](https://github.com/OpenXiangShan/OpenNCB/pull/30)、[OpenNCB #31](https://github.com/OpenXiangShan/OpenNCB/pull/31)、[OpenNCB #32](https://github.com/OpenXiangShan/OpenNCB/pull/32)、[OpenNCB #33](https://github.com/OpenXiangShan/OpenNCB/pull/33)、[OpenNCB #34](https://github.com/OpenXiangShan/OpenNCB/pull/34)）

- Oceanus 开发分支
  - 将 L2 替换决策移入独立引擎，调整替换状态的 bank 映射，并在请求命中时保留 DRRIP 的重用判定信息（[XSCache #129](https://github.com/OpenXiangShan/XSCache/pull/129)、[XSCache #131](https://github.com/OpenXiangShan/XSCache/pull/131)、[XSCache #133](https://github.com/OpenXiangShan/XSCache/pull/133)）
  - 允许逐出回写请求在无法接纳时重试，避免占用为下游探测预留的事务表项（[XSCache #120](https://github.com/OpenXiangShan/XSCache/pull/120)、[XSCache #130](https://github.com/OpenXiangShan/XSCache/pull/130)）
  - 提前计算事务表项分配候选，并在仲裁空闲时提前发起目录和数据阵列读取（[XSCache #127](https://github.com/OpenXiangShan/XSCache/pull/127)、[XSCache #134](https://github.com/OpenXiangShan/XSCache/pull/134)）

### XSAI

- RTL 新特性
  - 默认矩阵配置新增 5 种块缩放矩阵乘加，涵盖 NVFP4、MXFP4、MXINT4 和两种 MXFP8 格式，并支持独立的缩放因子访存与 DiffTest 校验。使用旧版整寄存器访存指令编码的程序需重新汇编（[CUTE #103](https://github.com/OpenXiangShan/CUTE/pull/103)、[rocket-chip #48](https://github.com/OpenXiangShan/rocket-chip/pull/48)、[NEMU #1340](https://github.com/OpenXiangShan/NEMU/pull/1340)、[NEMU #1363](https://github.com/OpenXiangShan/NEMU/pull/1363)、[difftest #1084](https://github.com/OpenXiangShan/difftest/pull/1084)、[XSAI #205](https://github.com/OpenXiangShan/XSAI/pull/205)）
  - TR 矩阵寄存器采用基于异或映射的 SRAM 分组布局，使常规和转置访存的数据拍都可直接读写相应的存储组（[CUTE #73](https://github.com/OpenXiangShan/CUTE/pull/73)、[difftest #1066](https://github.com/OpenXiangShan/difftest/pull/1066)、[XSAI #195](https://github.com/OpenXiangShan/XSAI/pull/195)）
  - CUTE 将发射窗口扩展到 16 项，缩短发射选择路径，并为访存与计算提供更多重叠机会（[CUTE #99](https://github.com/OpenXiangShan/CUTE/pull/99)）
  - XSAICache 增加对待处理矩阵 A 操作数加载的前瞻预取，在对应需求读取到达时取消排队的预取（[XSAICache #26](https://github.com/OpenXiangShan/XSAICache/pull/26)）

- Bug 修复
  - 分别跟踪 TR 与 ACC 的寄存器依赖，乘加操作完成对应源寄存器的最后一次读取后即可允许后续指令覆盖该寄存器（[CUTE #95](https://github.com/OpenXiangShan/CUTE/pull/95)）
  - 将无缩放浮点矩阵乘加的参考模型与 FPEv3 对齐，在规格化前保留更宽的部分和（[difftest #1075](https://github.com/OpenXiangShan/difftest/pull/1075)、[XSAI #201](https://github.com/OpenXiangShan/XSAI/pull/201)）
  - 同一缓存行的上游探测尚未完成时推迟相应 CHI 探测，避免向同一客户端重复发送探测（[XSAICache #27](https://github.com/OpenXiangShan/XSAICache/pull/27)）
  - 同步昆明湖 V2 的 bug-fix（[XSAICache #28](https://github.com/OpenXiangShan/XSAICache/pull/28)）

- PPA 优化
  - 在 FPEv3 中重新划分缩放 FP4 的对齐和归约流水级，缓解阵列的关键路径时序压力（[CUTEFPE #10](https://github.com/OpenXiangShan/CUTEFPE/pull/10)）

- 验证与评估工具
  - 复用矩阵阵列的归约单元定义，减少 Chisel 重复展开及生成的 FIR 体积（[CUTEFPE #9](https://github.com/OpenXiangShan/CUTEFPE/pull/9)、[CUTE #91](https://github.com/OpenXiangShan/CUTE/pull/91)）
  - 打包矩阵乘加校验所需的工作进程，并让 XSAI Nightly 在检查点运行失败时将作业标为失败（[XSAI #198](https://github.com/OpenXiangShan/XSAI/pull/198)）
  - 并行运行 CUTE 测试负载，并在作业日志中输出构建和运行信息（[CUTE #96](https://github.com/OpenXiangShan/CUTE/pull/96)、[CUTE #101](https://github.com/OpenXiangShan/CUTE/pull/101)）
  - 集成可选的 xsai-blas 与独立 ggml-xsai 构建入口，提供 Linux 上的 PP256 验证流程和单独的裸机回放流程（[xsai-env #9](https://github.com/OpenXiangShan/xsai-env/pull/9)）

### 基础设施

- 仿真与回归
  - 新增可选 TraceRTL 仿真模式，按指令轨迹驱动取指、执行结果和访存地址，并在 ROB 提交时进行核对（[#6774](https://github.com/OpenXiangShan/XiangShan/pull/6774)、[#7199](https://github.com/OpenXiangShan/XiangShan/pull/7199)）
  - 为香山仿真接入可选的 MCSim 和 YuQuan 外部内存后端，使测试可按需选用不同内存模型（[#6807](https://github.com/OpenXiangShan/XiangShan/pull/6807)、[difftest #997](https://github.com/OpenXiangShan/difftest/pull/997)）
  - 在 GSIM 仿真中支持 ChiselDB，生成并链接表写入及带标签跟踪的辅助代码（[Utility #168](https://github.com/OpenXiangShan/Utility/pull/168)、[difftest #1068](https://github.com/OpenXiangShan/difftest/pull/1068)、[#7154](https://github.com/OpenXiangShan/XiangShan/pull/7154)）
  - 使用门控时钟生成仿真用 RTC 脉冲，修正 GSIM 运行时的计时速率（[#6872](https://github.com/OpenXiangShan/XiangShan/pull/6872)）
  - 在 GSIM 中将拆分数组的动态索引写入展开成带条件的元素写入，保留原有赋值顺序（[gsim #149](https://github.com/OpenXiangShan/gsim/pull/149)）
  - 统一 GSIM 的符号扩展处理，修正有符号取高位、填充和混合位宽减法的代码生成（[gsim #178](https://github.com/OpenXiangShan/gsim/pull/178)）
  - 在 GSIM 代码生成和仿真执行的不同阶段引入透明大页支持，分别用于代码生成器和仿真器的代码段（[gsim #182](https://github.com/OpenXiangShan/gsim/pull/182)、[gsim #191](https://github.com/OpenXiangShan/gsim/pull/191)）
  - GSIM 支持外部模块的数组输入输出，将数组展开后传递给仿真接口（[gsim #188](https://github.com/OpenXiangShan/gsim/pull/188)）
  - 在多核检查点恢复退出同步屏障前恢复核间中断状态和计时器，并将 SPEC 采样区间起点移至负载准备之后（[LibCheckpoint #28](https://github.com/OpenXiangShan/LibCheckpoint/pull/28)、[workload-builder #88](https://github.com/OpenXiangShan/workload-builder/pull/88)）

- 参考模型
  - NEMU 增加可配置的 RISC-V Zicfiss 影子栈支持，DiffTest 可同步影子栈指针（[NEMU #1211](https://github.com/OpenXiangShan/NEMU/pull/1211)、[difftest #1063](https://github.com/OpenXiangShan/difftest/pull/1063)）
  - NEMU 在向量 load 发生异常且 `vstart` 非零时将向量状态标为 Dirty，与香山硬件行为对齐（[NEMU #1301](https://github.com/OpenXiangShan/NEMU/pull/1301)）
  - NEMU 性能回归按目标并行运行，并将独立 FastREF 的吞吐测试纳入统一报告（[NEMU #1348](https://github.com/OpenXiangShan/NEMU/pull/1348)）

- 调试与原型
  - XSPdb 适配新版 xspcomm 运行时，并修复交互调试从首个提示符继续执行时报错的问题（[#7149](https://github.com/OpenXiangShan/XiangShan/pull/7149)、[#7150](https://github.com/OpenXiangShan/XiangShan/pull/7150)、[#7171](https://github.com/OpenXiangShan/XiangShan/pull/7171)）
  - UVHS FPGA 原型的 GBus 回传改用基于 URAM 的双缓冲 DMA，并用 Z16 压缩减少传输数据量（[env-scripts #202](https://github.com/OpenXiangShan/env-scripts/pull/202)、[difftest #1078](https://github.com/OpenXiangShan/difftest/pull/1078)）

### XS-GEM5

- 新特性探索
  - 增加 10 宽的昆明湖 V5 探索配置，使用独立的调度器和更大的乱序执行窗口（[XS-GEM5 #1535](https://github.com/OpenXiangShan/GEM5/pull/1535)）
  - 完善昆明湖 V2 单核单线程矩阵全系统模型，接入 CUTE 后端、矩阵访存的地址翻译与重放，并增加 NEMU 异步校验和算子回归（[XS-GEM5 #1369](https://github.com/OpenXiangShan/GEM5/pull/1369)、[XS-GEM5 #1370](https://github.com/OpenXiangShan/GEM5/pull/1370)、[XS-GEM5 #1371](https://github.com/OpenXiangShan/GEM5/pull/1371)、[XS-GEM5 #1366](https://github.com/OpenXiangShan/GEM5/pull/1366)、[XS-GEM5 #1373](https://github.com/OpenXiangShan/GEM5/pull/1373)）
  - 增加可选的取指引导指令预取（FDIP），由 FTQ 提供预取目标，并扩展到轨迹驱动模式（[XS-GEM5 #1490](https://github.com/OpenXiangShan/GEM5/pull/1490)、[XS-GEM5 #1502](https://github.com/OpenXiangShan/GEM5/pull/1502)）
  - 让 O3 模型乱序执行部分向量配置指令及 `vl`、`vlenb` 的只读访问，并防止已冲刷指令通过旁路唤醒后继指令（[XS-GEM5 #1406](https://github.com/OpenXiangShan/GEM5/pull/1406)、[XS-GEM5 #1553](https://github.com/OpenXiangShan/GEM5/pull/1553)、[XS-GEM5 #1478](https://github.com/OpenXiangShan/GEM5/pull/1478)）

- 模型对齐与修复
  - 将取指请求限制在预测块覆盖的 8 字节 bank 和当前页内，保留跨取指块指令的前半部分（[XS-GEM5 #1436](https://github.com/OpenXiangShan/GEM5/pull/1436)）
  - 为仅含元数据的指令轨迹保留真实指令长度和访存偏移，并在 TraceRTL 模式下跳过轨迹未记录的访存（[XS-GEM5 #1444](https://github.com/OpenXiangShan/GEM5/pull/1444)、[XS-GEM5 #1500](https://github.com/OpenXiangShan/GEM5/pull/1500)）
  - 共享分支预测表用硬件线程 ID 区分表项，地址与历史的索引计算去掉 ASID（[XS-GEM5 #1508](https://github.com/OpenXiangShan/GEM5/pull/1508)）
  - 让 O3 的 L1D 硬件预取经过 MainPipe 模型，按流水线规则过滤重复请求并分配缺失表项（[XS-GEM5 #1351](https://github.com/OpenXiangShan/GEM5/pull/1351)）
  - 修正昆明湖 V3 Ruby/CHI 模型的写入与 SMT 顺序，在实际一致性写入时更新 DiffTest 参考内存，并跟踪各线程的原子保留状态（[XS-GEM5 #1419](https://github.com/OpenXiangShan/GEM5/pull/1419)）
  - 修复 L1D 回填时的替换与合并规则，遇到忙碌的候选替换路时继续查找，并阻止 StoreBuffer 写入并入由 load 发起的缺失项（[XS-GEM5 #1537](https://github.com/OpenXiangShan/GEM5/pull/1537)、[XS-GEM5 #1542](https://github.com/OpenXiangShan/GEM5/pull/1542)）
  - 将 L1 TLB 的回填路统一交由可配置的替换策略选择，使冷回填也按 RTL 的方式更新替换状态（[XS-GEM5 #1497](https://github.com/OpenXiangShan/GEM5/pull/1497)、[XS-GEM5 #1545](https://github.com/OpenXiangShan/GEM5/pull/1545)）

- 调试与回归
  - 在性能回归中输出轨迹测量区间的结构化统计，并为主线对齐回归报告宿主机上的仿真吞吐（[XS-GEM5 #1443](https://github.com/OpenXiangShan/GEM5/pull/1443)、[XS-GEM5 #1480](https://github.com/OpenXiangShan/GEM5/pull/1480)）
  - 支持在 PR 上对比提交与合并基点的 SPEC06 0.3c 分数，并在快速检查中以图表呈现各负载的 IPC 变化（[XS-GEM5 #1528](https://github.com/OpenXiangShan/GEM5/pull/1528)、[XS-GEM5 #1558](https://github.com/OpenXiangShan/GEM5/pull/1558)）

## 性能评估

处理器及 SoC 配置

| 参数      | 选项       |
| --------- | ---------- |
| commit | `03e7d62e9` |
| 日期 | 2026/12/18 |
| L1 ICache | 64 KB |
| L1 DCache | 64 KB |
| L2 Cache | 2 MB |
| L3 Cache | 32 MB |
| 访存单元 | 3ld2st |
| 总线协议 | CHI E.b |
| 内存配置 | DDR4-3200 |

SPEC CPU2006 分数

| SPECint 2006 @ 3 GHz | GCC16  | XSCC   | SPECfp 2006 @ 3 GHz | GCC16  | XSCC   |
| :------------------- | :----: | :----: | :------------------ | :----: | :----: |
| 400.perlbench        | 58.02  | 61.63  | 410.bwaves          | 146.04 | 150.05 |
| 401.bzip2            | 31.16  | 32.55  | 416.gamess          | 62.10  | 58.02  |
| 403.gcc              | 64.47  | 62.71  | 433.milc            | 77.51  | 75.47  |
| 429.mcf              | 84.28  | 80.33  | 434.zeusmp          | 79.13  | 78.68  |
| 445.gobmk            | 47.26  | 45.47  | 435.gromacs         | 43.45  | 42.63  |
| 456.hmmer            | 55.32  | 67.43  | 436.cactusADM       | 89.51  | 95.89  |
| 458.sjeng            | 45.55  | 46.93  | 437.leslie3d        | 68.57  | 67.61  |
| 462.libquantum       | 168.09 | 383.06 | 444.namd            | 47.74  | 48.66  |
| 464.h264ref          | 70.40  | 74.17  | 447.dealII          | 86.42  | 168.66 |
| 471.omnetpp          | 59.37  | 61.69  | 450.soplex          | 70.51  | 81.56  |
| 473.astar            | 35.60  | 34.30  | 453.povray          | 84.38  | 79.72  |
| 483.xalancbmk        | 93.06  | 138.56 | 454.calculix        | 48.17  | 48.28  |
| GEOMEAN              | 61.13  | 69.23  | 459.GemsFDTD        | 82.92  | 83.71  |
|                      |        |        | 465.tonto           | 79.93  | 64.85  |
|                      |        |        | 470.lbm             | 128.18 | 151.75 |
|                      |        |        | 481.wrf             | 62.67  | 61.31  |
|                      |        |        | 482.sphinx3         | 68.89  | 100.23 |
|                      |        |        | GEOMEAN             | 74.32  | 79.11  |

编译配置

| 参数 | GCC16 | XSCC |
| --- | --- | --- |
| 编译器 | gcc16 | xscc |
| 编译优化 | O3 | O3 |
| 内存库 | jemalloc | jemalloc |
| 指令集配置 | 基于 RVA23（禁用向量扩展） | RV64GCB |
| -ffp-contract | 整数：off；浮点：fast | fast |
| 链接优化 | -flto | -flto |
| 浮点优化 | -ffast-math（povray 除外） | -ffast-math |
| -mcpu | - | xiangshan-kunminghu |

本栏使用 SimPoint 采样的程序片段和香山自定义格式的检查点估算分数。完整 SPEC CPU2006 评测和芯片实测的结果可能与采样估计有差异。

## 相关链接

- 香山技术讨论 QQ 群：879550595
- 香山技术讨论网站：<https://github.com/OpenXiangShan/XiangShan/discussions>
- 香山文档：<https://docs.xiangshan.cc/>
- 香山用户手册：<https://docs.xiangshan.cc/projects/user-guide/>
- 香山设计文档：<https://docs.xiangshan.cc/projects/design/>

编辑：李衍君、曾锦鸿、杨泽辰、张韩乐、游昆霖、李昕、燕翼鸣

---

<a id="fn:1" href="#fnref:1">[1]</a> Zifei Zhang, Yinan Xu, Sa Wang, Dan Tang, Yungang Bao. [*TraceRTL: Agile Performance Evaluation for Microarchitecture Exploration*](https://ieeexplore.ieee.org/document/11408626). HPCA 2026.
