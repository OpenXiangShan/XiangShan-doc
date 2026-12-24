# 昆明湖 V2 CPU 子系统集成与实现指南 {#sec-1}

本指南面向 SoC 集成与物理实现工程师，介绍昆明湖 V2 CPU 子系统的配置、接口连接、复位时序和后端实现。建议从[系统架构](subsystem.md)开始，生成 RTL 后按[集成指南](integration.md)和[顶层信号清单](signals.md)核对接口。

相关文档：[用户手册](https://docs.xiangshan.cc/projects/user-guide/zh-cn/kunminghu-v2/) · [设计文档](https://docs.xiangshan.cc/projects/design/zh-cn/kunminghu-v2/)

## 1.1 修订历史 {#sec-1-1}

**表 1-1  版本修订记录**

| 修订版本 | 修订描述 | RTL版本（commit） | 修订日期 |
| --- | --- | --- | --- |
| Rev0.1 | 初始版本 | kunminghu-v2 f2145ad6dd8cd2568711123c28ea5859ef1a60f6 | 2026.12.16 |

说明：表中记录编写本版指南时使用的 RTL 提交。具体交付配置和验证基线以项目交付记录为准。

## 1.2 术语 {#sec-1-2}

**表 1-2  术语与缩写**

| 缩写 | 全称 |
| --- | --- |
| RISC-V | RISC-V Instruction Set Architecture（RISC：Reduced Instruction Set Computer；V 为罗马数字五） |
| CPU | Central Processing Unit |
| SoC | System on Chip |
| RTL | Register Transfer Level |
| SRAM | Static Random Access Memory |
| MSI | Message-Signaled Interrupt |
| IMSIC | Incoming MSI Controller |
| APLIC | Advanced Platform-Level Interrupt Controller |
| AIA | Advanced Interrupt Architecture |
| CLINT | Core-Local Interruptor |
| PCIe | Peripheral Component Interconnect Express |
| CHI | Coherent Hub Interface |
| CMN | Coherent Mesh Network |
| AXI | Advanced eXtensible Interface |
| TL | TileLink |
| MMIO | Memory-Mapped Input/Output |
| CSR | Control and Status Register |
| CRG | Clock and Reset Generator |
| CDC | Clock Domain Crossing |
| ICG | Integrated Clock Gating |
| SDC | Synopsys Design Constraints |
| DFT | Design for Test |
| MBIST | Memory Built-In Self-Test |
| ECC | Error-Correcting Code |
| RAS | Reliability, Availability and Serviceability |
| PMA | Physical Memory Attributes |
| WFI | Wait for Interrupt |
| JTAG | Joint Test Action Group |
| DMI | Debug Module Interface |
| PPA | Power, Performance and Area |
| RNI | I/O-coherent Request Node Interface (RN-I) |
| HNI | I/O-coherent Home Node Interface (HN-I) |
| PUB | CMN Utility Bus |
