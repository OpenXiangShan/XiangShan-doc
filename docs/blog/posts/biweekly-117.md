---
slug: biweekly-117
date: 2026-12-09
categories:
  - Biweekly
---

# 【香山双周报 117】20261209 期

欢迎来到香山双周报专栏，我们将通过这一专栏定期介绍香山的开发进展。本次是第 117 期双周报。

关于香山近期开发进展，前端让 TAGE 优先采用写缓冲命中的预测项，后端支持软件预取指令参与 ROB 压缩。访存与缓存修复 DCache 回填覆盖新写入数据的问题。XSAI 在默认矩阵配置中启用 13 种无缩放矩阵乘加操作。基础设施为 NEMU 增加中断、异常和指令计数触发器。XS-GEM5 为单核、单线程的昆明湖 V2 全系统模型加入可选矩阵支持。

<!-- more -->

## 近期进展

### 前端

- 分支预测
  - TAGE 并行查询 SRAM 和各路写缓冲，优先使用写缓冲中的命中项（[#6843](https://github.com/OpenXiangShan/XiangShan/pull/6843)）
  - ITTAGE 在训练时重读预测表，减少随取指块传递的元数据（[#6892](https://github.com/OpenXiangShan/XiangShan/pull/6892)）
- Bug 修复
  - 主 BTB 停用时丢弃在途预测，避免恢复后按旧目标截断取指（[#6920](https://github.com/OpenXiangShan/XiangShan/pull/6920)）
  - 修复 µTAGE 写缓冲丢失新表项脏位的问题，并恢复预测器写缓冲命中时的 PLRU 更新（[#6960](https://github.com/OpenXiangShan/XiangShan/pull/6960)、[#6997](https://github.com/OpenXiangShan/XiangShan/pull/6997)）
  - 修复 ICache 连续回填时损坏和拒绝标志上报错误的问题（[#6948](https://github.com/OpenXiangShan/XiangShan/pull/6948)）
- 调试工具
  - 前端停顿归因区分向量类型恢复、指令缓冲区冲突和取指碎片（[#6808](https://github.com/OpenXiangShan/XiangShan/pull/6808)）
  - 流水线判空纳入指令缓冲区与 ROB 之间的在途指令及尚未完成的重定向（[#7084](https://github.com/OpenXiangShan/XiangShan/pull/7084)）
  - 修正误预测归因和 MicroRAS 计数，避免把较早的非分支重定向计入后续分支的误预测（[#6581](https://github.com/OpenXiangShan/XiangShan/pull/6581)）
  - 修复关闭返回地址栈（RAS）后返回指令误触发预测来源断言的问题（[#7081](https://github.com/OpenXiangShan/XiangShan/pull/7081)）（感谢 [@youzi27](https://github.com/youzi27) 的贡献）

### 后端

- RTL 新特性
  - 高密度 ROB 压缩支持软件预取指令 `prefetch.i`、`prefetch.r` 和 `prefetch.w` 与其他简单指令共用表项（[#7103](https://github.com/OpenXiangShan/XiangShan/pull/7103)）
- Bug 修复
  - 修复昆明湖 V3 的 AIA 虚拟中断注入，正确处理编号 0 并保留 `hvictl` 的完整 12 位中断号，同步更新 NEMU 和 DiffTest（[#7100](https://github.com/OpenXiangShan/XiangShan/pull/7100)、[NEMU #1316](https://github.com/OpenXiangShan/NEMU/pull/1316)、[difftest #1062](https://github.com/OpenXiangShan/difftest/pull/1062)）
  - 重命名只检查当前指令组所需的空闲寄存器列表，避免因无关的寄存器耗尽而停顿（[#7088](https://github.com/OpenXiangShan/XiangShan/pull/7088)）
  - 昆明湖 V2 按序读取性能计数器，修复写入 `minstret` 后的额外递增，以及写入硬件性能计数器时的误报溢出（[#6856](https://github.com/OpenXiangShan/XiangShan/pull/6856)、[#7109](https://github.com/OpenXiangShan/XiangShan/pull/7109)）
- 代码质量
  - 统一执行单元内不定延迟唤醒的仲裁与握手（[#7096](https://github.com/OpenXiangShan/XiangShan/pull/7096)）

### 访存与缓存

- RTL 新特性
  - 昆明湖 V3 的 L2 TLB 支持配置超过 2 个页表遍历客户端口（[#7107](https://github.com/OpenXiangShan/XiangShan/pull/7107)）
  - 昆明湖 V2 支持配置 L2 和 MMIO 桥的 CHI 请求 QoS（[CoupledL2 #535](https://github.com/OpenXiangShan/CoupledL2/pull/535)、[#7126](https://github.com/OpenXiangShan/XiangShan/pull/7126)）
- Bug 修复
  - 修复昆明湖 V3 DCache 回填与同一缓存行的探测或写入之间的竞争（[#6932](https://github.com/OpenXiangShan/XiangShan/pull/6932)、[#7039](https://github.com/OpenXiangShan/XiangShan/pull/7039)）
  - 修复昆明湖 V3 同拍合并缺失请求时的 load 重放停滞（[#6988](https://github.com/OpenXiangShan/XiangShan/pull/6988)）
  - 修复昆明湖 V3 关闭 load 推测执行时可能出现的提交停滞（[#7083](https://github.com/OpenXiangShan/XiangShan/pull/7083)）（感谢 [@youzi27](https://github.com/youzi27) 的贡献）
  - 昆明湖 V3 的软硬件写预取按写访问进行地址翻译和权限检查（[#7056](https://github.com/OpenXiangShan/XiangShan/pull/7056)）
  - 修复带标签指针漏触发地址断点的问题，覆盖昆明湖 V3 的访存与 V2 的原子操作（[#7044](https://github.com/OpenXiangShan/XiangShan/pull/7044)、[#7045](https://github.com/OpenXiangShan/XiangShan/pull/7045)、[#7069](https://github.com/OpenXiangShan/XiangShan/pull/7069)）
  - 修复昆明湖 V2 地址翻译的多重命中处理，避免翻译停滞或混用不同页的信息（[#7046](https://github.com/OpenXiangShan/XiangShan/pull/7046)、[#7052](https://github.com/OpenXiangShan/XiangShan/pull/7052)）
  - 修复昆明湖 V2 不可缓存 load 过早释放队列项和错报异常的问题（[#7047](https://github.com/OpenXiangShan/XiangShan/pull/7047)、[#7048](https://github.com/OpenXiangShan/XiangShan/pull/7048)、[#7072](https://github.com/OpenXiangShan/XiangShan/pull/7072)）
  - 防止重定向导致昆明湖 V2 已提交的跨页 store 写错物理页（[#7055](https://github.com/OpenXiangShan/XiangShan/pull/7055)）
  - 昆明湖 V2 的向量首次故障加载在首元素触发异常时恢复原始 `vl`（[#7020](https://github.com/OpenXiangShan/XiangShan/pull/7020)）
  - 为缓存管理应答 `CBOAck` 预留缓冲以避免背压时溢出，并将修复接入昆明湖 V2（[XSCache #80](https://github.com/OpenXiangShan/XSCache/pull/80)、[CoupledL2 #534](https://github.com/OpenXiangShan/CoupledL2/pull/534)、[#7060](https://github.com/OpenXiangShan/XiangShan/pull/7060)）
  - 修复 OpenNCB 的 CHI 两拍读回绕顺序及 AXI 回绕突发的地址和数据选择（[OpenNCB #17](https://github.com/OpenXiangShan/OpenNCB/pull/17)、[OpenNCB #19](https://github.com/OpenXiangShan/OpenNCB/pull/19)、[OpenNCB #20](https://github.com/OpenXiangShan/OpenNCB/pull/20)）
- Oceanus 开发分支
  - 探测响应和写回数据的两个半行可按任意顺序到达（[XSCache #82](https://github.com/OpenXiangShan/XSCache/pull/82)、[XSCache #83](https://github.com/OpenXiangShan/XSCache/pull/83)）
  - 逐出请求、数据阵列访问和下行响应改用分层仲裁（[XSCache #91](https://github.com/OpenXiangShan/XSCache/pull/91)、[XSCache #92](https://github.com/OpenXiangShan/XSCache/pull/92)、[XSCache #93](https://github.com/OpenXiangShan/XSCache/pull/93)、[XSCache #94](https://github.com/OpenXiangShan/XSCache/pull/94)）

### XSAI

- RTL 新特性
  - CUTE 接入支持 MXFP6、INT4/UINT4 和 MXINT4 的 FPEv3 混合精度点积单元（[CUTEFPE #4](https://github.com/OpenXiangShan/CUTEFPE/pull/4)、[CUTE #67](https://github.com/OpenXiangShan/CUTE/pull/67)）
  - 默认矩阵配置启用全部 13 种无缩放矩阵乘加（MMA）操作，包括新增的 INT4/UINT4 组合和累加到 FP32 的 FP16、TF32 操作（[CUTE #88](https://github.com/OpenXiangShan/CUTE/pull/88)、[NEMU #1329](https://github.com/OpenXiangShan/NEMU/pull/1329)、[difftest #1067](https://github.com/OpenXiangShan/difftest/pull/1067)、[XSAI #197](https://github.com/OpenXiangShan/XSAI/pull/197)）
  - TR 矩阵寄存器支持 4 位元素的紧凑访存，覆盖普通、转置和整寄存器操作（[CUTE #62](https://github.com/OpenXiangShan/CUTE/pull/62)、[NEMU #1315](https://github.com/OpenXiangShan/NEMU/pull/1315)、[difftest #1061](https://github.com/OpenXiangShan/difftest/pull/1061)、[XSAI #188](https://github.com/OpenXiangShan/XSAI/pull/188)）
  - 调整累加器（ACC）的 SRAM 布局，使转置访存可成对读写（[CUTE #57](https://github.com/OpenXiangShan/CUTE/pull/57)）
- Bug 修复
  - 同步昆明湖 V2 的 bug-fix（[XSAICache #20](https://github.com/OpenXiangShan/XSAICache/pull/20)、[XSAI #191](https://github.com/OpenXiangShan/XSAI/pull/191)、[XSAI #196](https://github.com/OpenXiangShan/XSAI/pull/196)）
  - 修复最小矩阵配置下 OpenLLC 探测过滤器与 L2 参数不匹配的问题（[XSAI #190](https://github.com/OpenXiangShan/XSAI/pull/190)）
- PPA 优化
  - 在 YunSuan 的 `v2r2a` 分支为 EVU 增加 FP16/FP32 的 `exp2` 运算，并通过优化 FP16 路径缩小指数单元的综合面积（[YunSuan #235](https://github.com/OpenXiangShan/YunSuan/pull/235)、[YunSuan #236](https://github.com/OpenXiangShan/YunSuan/pull/236)）
- 代码质量
  - 由各核的矩阵配置统一生成寄存器布局、译码能力和 CUTE 参数（[CUTE #60](https://github.com/OpenXiangShan/CUTE/pull/60)、[XSAI #187](https://github.com/OpenXiangShan/XSAI/pull/187)）
  - ROB 改为从单个端口发出最老的就绪 AMU 命令（[XSAI #189](https://github.com/OpenXiangShan/XSAI/pull/189)）
- 验证与评估工具
  - 在单端口同步配置中批量上报无掩码的 MMA 写回，减少 DiffTest 经 PCIe 传输的元数据（[CUTE #56](https://github.com/OpenXiangShan/CUTE/pull/56)、[difftest #1055](https://github.com/OpenXiangShan/difftest/pull/1055)、[XSAI #182](https://github.com/OpenXiangShan/XSAI/pull/182)）
  - 在 `test-xsaicache` 分支的 VCS 测试平台加入 CHI snoop 注入与应答校验，覆盖写回竞争等一致性场景（[tl-test-new #107](https://github.com/OpenXiangShan/tl-test-new/pull/107)、[tl-test-new #109](https://github.com/OpenXiangShan/tl-test-new/pull/109)、[tl-test-new #112](https://github.com/OpenXiangShan/tl-test-new/pull/112)）
  - 在 `test-xsaicache` 分支的 VCS 测试平台完善矩阵与 MMIO 的读回校验（[tl-test-new #111](https://github.com/OpenXiangShan/tl-test-new/pull/111)）
  - 支持手动评估 CUTE 默认矩阵配置的综合时序和面积（[CUTE #74](https://github.com/OpenXiangShan/CUTE/pull/74)、[CUTE #85](https://github.com/OpenXiangShan/CUTE/pull/85)、[CUTE #87](https://github.com/OpenXiangShan/CUTE/pull/87)）

### 基础设施

- 参考模型
  - NEMU 新增中断、异常和指令计数三类断点触发器（[NEMU #1290](https://github.com/OpenXiangShan/NEMU/pull/1290)）
  - NEMU 在关闭 H 扩展的构建中也会在 `MRET` 时刷新译码缓存，避免沿用旧特权级的取指权限（[NEMU #1313](https://github.com/OpenXiangShan/NEMU/pull/1313)）（感谢 [@Aharrypotter](https://github.com/Aharrypotter) 的贡献）
- 仿真与回归
  - 修复 GSIM 的 FIRRTL 解析器内存泄漏，降低大型设计生成仿真代码时的内存用量（[gsim #172](https://github.com/OpenXiangShan/gsim/pull/172)）
  - GSIM 支持带格式参数的 FIRRTL 断言，并把失败处理移出常用仿真路径（[gsim #166](https://github.com/OpenXiangShan/gsim/pull/166)）
  - 修复 GSIM 中的 DiffTest 复位流程，避免释放复位时多执行一拍而与 DRAMsim3 失步（[difftest #1060](https://github.com/OpenXiangShan/difftest/pull/1060)、[#7075](https://github.com/OpenXiangShan/XiangShan/pull/7075)）
  - XSPdb 发布构建改用 Clang，并修正 DiffTest 扩展的链接，使 Python 可独立导入（[difftest #1064](https://github.com/OpenXiangShan/difftest/pull/1064)、[#7122](https://github.com/OpenXiangShan/XiangShan/pull/7122)）
  - 性能回归取消或 SSH 断开时，按检查点清理对应的远端仿真进程（[env-scripts #197](https://github.com/OpenXiangShan/env-scripts/pull/197)）
  - 敏捷原型平台支持通过本地 XDMA 批量读取 FPGA 数据（[minjie-playground #50](https://github.com/OpenXiangShan/minjie-playground/pull/50)）

### XS-GEM5

- 新特性探索
  - 为单核、单线程的昆明湖 V2 全系统模型增加可选的矩阵访存与计算指令（[XS-GEM5 #1367](https://github.com/OpenXiangShan/GEM5/pull/1367)、[XS-GEM5 #1368](https://github.com/OpenXiangShan/GEM5/pull/1368)）
  - 新增难预测条件分支（H2P）分类器，根据已提交分支的误预测记录进行分类（[XS-GEM5 #1398](https://github.com/OpenXiangShan/GEM5/pull/1398)）
  - 在理想昆明湖 V3 配置中启用 EStride 值预测器，根据稳定步长预测指令结果（[XS-GEM5 #1475](https://github.com/OpenXiangShan/GEM5/pull/1475)）
- 模型对齐与修复
  - 昆明湖 V3 单线程模型默认使用 160 项混合压缩 ROB（每项最多 8 条指令），并在重命名阶段启用 352 项寄存器映射缓冲区（RAB）的容量限制（[XS-GEM5 #1412](https://github.com/OpenXiangShan/GEM5/pull/1412)、[XS-GEM5 #1331](https://github.com/OpenXiangShan/GEM5/pull/1331)、[XS-GEM5 #1459](https://github.com/OpenXiangShan/GEM5/pull/1459)）
  - 一级数据 TLB 分为 load、store 和预取三组，各 48 项并共享页表遍历器（[XS-GEM5 #1427](https://github.com/OpenXiangShan/GEM5/pull/1427)）
  - L0 页表遍历按缓存行合并同一上下文与阶段的读取，并跳过已缓存页表行的预取（[XS-GEM5 #1393](https://github.com/OpenXiangShan/GEM5/pull/1393)、[XS-GEM5 #1422](https://github.com/OpenXiangShan/GEM5/pull/1422)）
  - 昆明湖 V3 模型允许符合条件的 L1D 预取训练 L2 预取器，并启用前瞻 960 条缓存行的 L3 流式预取（[XS-GEM5 #1423](https://github.com/OpenXiangShan/GEM5/pull/1423)、[XS-GEM5 #1430](https://github.com/OpenXiangShan/GEM5/pull/1430)）
  - 昆明湖 V3 模型的 MicroTAGE 按实际分支结果训练，并优先使用空闲路分配新表项（[XS-GEM5 #1455](https://github.com/OpenXiangShan/GEM5/pull/1455)）
  - 将 SBuffer 的写入数据保留至 DCache 对应缓存行可读，避免后续 load 读到旧值（[XS-GEM5 #1330](https://github.com/OpenXiangShan/GEM5/pull/1330)）
  - L2 在排队的共享读命中时保留脏缓存行的所有权，避免数据丢失（[XS-GEM5 #1382](https://github.com/OpenXiangShan/GEM5/pull/1382)）
- 调试与回归
  - 尝试提交收到无效地址响应的 O3 load 时停止仿真，并报告 PC 和物理地址（[XS-GEM5 #1375](https://github.com/OpenXiangShan/GEM5/pull/1375)）（感谢来自阿里同事的贡献）
  - 在 SMT 和 SpMT 周回归中运行 RVWMO 内存顺序微测试，并用 herd7 校验结果（[XS-GEM5 #1359](https://github.com/OpenXiangShan/GEM5/pull/1359)）
  - 面向 `xs-dev` 的同仓库模型改动 PR 快速检查按 SPEC06 切片报告 IPC，分别对比拟合并版本与主线基线、PR 最新提交与分支起点（[XS-GEM5 #1409](https://github.com/OpenXiangShan/GEM5/pull/1409)、[XS-GEM5 #1458](https://github.com/OpenXiangShan/GEM5/pull/1458)）

## 性能评估

处理器及 SoC 配置

| 参数      | 选项       |
| --------- | ---------- |
| commit | `3c75c53c9` |
| 日期 | 2026/12/04 |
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
| 400.perlbench        | 58.09  | 61.60  | 410.bwaves          | 146.54 | 150.67 |
| 401.bzip2            | 31.11  | 32.53  | 416.gamess          | 62.11  | 58.03  |
| 403.gcc              | 64.44  | 62.64  | 433.milc            | 77.75  | 75.50  |
| 429.mcf              | 84.50  | 80.36  | 434.zeusmp          | 78.99  | 78.54  |
| 445.gobmk            | 47.26  | 45.44  | 435.gromacs         | 43.41  | 42.68  |
| 456.hmmer            | 55.31  | 67.39  | 436.cactusADM       | 89.56  | 96.15  |
| 458.sjeng            | 45.58  | 46.94  | 437.leslie3d        | 68.48  | 67.56  |
| 462.libquantum       | 168.04 | 381.72 | 444.namd            | 47.73  | 48.63  |
| 464.h264ref          | 70.37  | 74.12  | 447.dealII          | 86.35  | 168.66 |
| 471.omnetpp          | 59.51  | 61.68  | 450.soplex          | 70.54  | 81.40  |
| 473.astar            | 35.64  | 34.27  | 453.povray          | 84.31  | 79.64  |
| 483.xalancbmk        | 92.94  | 138.34 | 454.calculix        | 48.12  | 48.19  |
| GEOMEAN              | 61.15  | 69.17  | 459.GemsFDTD        | 83.01  | 83.30  |
|                      |        |        | 465.tonto           | 79.70  | 64.97  |
|                      |        |        | 470.lbm             | 128.11 | 151.46 |
|                      |        |        | 481.wrf             | 62.69  | 61.23  |
|                      |        |        | 482.sphinx3         | 69.02  | 100.16 |
|                      |        |        | GEOMEAN             | 74.32  | 79.08  |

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
