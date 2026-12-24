# 4 集成指南 {#sec-4}

## 4.1 集成概述 {#sec-4-1}

本章说明 XSTop 与 SoC 的连接方式、接口定义和时序要求。图 4-1 中，青色表示昆明湖 V2 交付的 IP，浅蓝色表示 SoC 外围模块，灰色表示互连网络。

## 4.2 系统框图 {#sec-4-2}

![图 4-1  CPU 子系统 SoC 级典型集成框图](figures/fig-4-1.png)

XSTop 通过 CHI 接入 CMN, APLIC 和 PCIe 通过 RN-I 发起 MSI 写事务，经 HN-I/PUB 路径访问 IMSIC, 外设配置访问由 HN-I 转发。

单独总线通过私有调试网络访问 StandaloneDM。调试中断、Hart 复位请求及复位状态通过边带信号传递。

SoC 寄存器提供 Hart ID 和复位入口地址。

Trace Encoder 接收指令跟踪信息，并返回使能和暂停控制。

## 4.3 接口定义 {#sec-4-3}

接口方向以 XSTop 为参照。星号（\*）表示同一前缀下的一组信号。附录 A 按配置列出完整信号名和方向，可按接口前缀检索。

**表 4-1  XSTop 接口总览**

| 接口组 | 配置条件 | 接口名或前缀 | 对接模块 |
| --- | --- | --- | --- |
| 时钟与复位 | 固定 | clock、reset<br>soc_clock、soc_reset<br>clint_clock、clint_reset | CRG |
| 时钟与复位 | EnableColdReset = true | cold_reset | CRG |
| 时钟与复位 | EnableCHIAsyncBridge = true | noc_clock、noc_reset | CRG |
| 一致性互连 | 固定 | io_chi_\* | CMN |
| 单独总线 | SeperateBus = AXI | io_sepbus_\* | 私有网络或外设 |
| 单独总线 | SeperateBus = TL | io_sepbus_0_a_\*<br>io_sepbus_0_d_\* | 私有网络或外设 |
| 单独总线 | SeperateBus = NONE | 不生成单独总线接口 | 私有网络或外设 |
| MSI 访问 | IMSICBusType = AXI | imsic_axi4_\* | MSI 路由或协议桥 |
| MSI 访问 | IMSICBusType = TL | imsic_m_tl_\*<br>imsic_s_tl_\* | MSI 路由或协议桥 |
| MSI 访问 | IMSICBusType = NONE | imsic_vld_req、imsic_data<br>imsic_vld_ack | MSI 路由或协议桥 |
| 指令跟踪 | 固定 | io_traceCoreInterface_\* | Trace Encoder |
| 时间戳输入 | 固定 | io_clintTime_valid、io_clintTime_bits | 系统计时器 |
| 启动与状态 | 固定 | io_hartId、io_nodeID<br>io_riscv_rst_vec<br>io_riscv_halt<br>io_riscv_critical_error | SoC 寄存器 |
| 启动与状态 | EnableResetMtvec = true | io_riscv_rst_mtvec | SoC 寄存器 |
| 中断与错误 | 固定 | plic_0_0、plic_1_0<br>nmi_0_0、nmi_0_1<br>beu_0_0 | 中断控制器、SoC 定时器及错误处理模块 |
| 中断与错误 | UsePrivateClint = false | clint_0_0、clint_0_1 | 中断控制器、SoC 定时器及错误处理模块 |
| 调试 | 固定 | debug_0_0<br>io_hartResetReq<br>io_hartIsInReset | StandaloneDM |
| 测试与存储器 | EnableDFX 或 EnableSramCtl 为 true | io_dft_ram_\*、io_dft_cgen | DFT 控制器 |
| 测试与存储器 | EnableDFX = true | io_dft_reset_\* | DFT 控制器 |
| 低功耗 | EnablePowerDown = true | io_lp_i_cpu_iso_en<br>io_lp_i_cpu_sw_rst_n<br>io_lp_i_cpu_pwrdown_req_n<br>io_lp_o_cpu_pwrdown_ack_n<br>io_lp_o_cpu_no_op | 电源控制器 |

### 4.3.1 时钟与复位 {#sec-4-3-1}

SoC 时钟与复位控制模块（CRG）向 XSTop 提供各时钟域的时钟和复位。下表所列端口方向均为输入。集成时，先按配置确认端口，再按表 4-4 核对跨域连接。

#### 4.3.1.1 时钟接口 {#sec-4-3-1-1}

**表 4-2  XSTop 时钟接口**

| 时钟端口 | 用途与生成条件 |
| --- | --- |
| clock | CPU 主时钟，驱动处理器核和私有 L2 Cache。 |
| soc_clock | SoC 接口时钟，供单独总线外侧及 IMSIC 的 AXI4 或 TileLink 接口使用。 |
| noc_clock | CHI 异步桥的 CMN 侧时钟。仅在 EnableCHIAsyncBridge = true 时生成。 |
| clint_clock | CLINT 时间戳源侧时钟。启用时间戳异步桥时用于采样时间戳输入。 |

#### 4.3.1.2 复位接口 {#sec-4-3-1-2}

**表 4-3  XSTop 复位接口**

| 复位端口 | 作用范围与生成条件 |
| --- | --- |
| reset | CPU 主复位，对应 clock。上电时最后释放。 |
| soc_reset | 复位 soc_clock 域的接口逻辑。 |
| noc_reset | 复位 noc_clock 域的 CHI 异步桥逻辑，与 noc_clock 同时生成。 |
| clint_reset | 复位 clint_clock 域的时间戳接口逻辑。 |
| cold_reset | 冷复位输入，高电平有效，复位整个 XSTile，启动前须解除。仅在 EnableColdReset = true 时生成。 |

说明：表 4-3 中的复位输入均为高电平有效。低功耗控制接口的 io_lp_i_cpu_sw_rst_n 为低电平有效，不属于本表所列的时钟域复位。

#### 4.3.1.3 时钟域划分与频率要求 {#sec-4-3-1-3}

**表 4-4  接口时钟域与跨域要求**

| 接口 | 采样时钟与跨域要求 |
| --- | --- |
| CHI | EnableCHIAsyncBridge 为 true 时，CMN 侧使用 noc_clock 和 noc_reset。关闭时，CHI 与 CPU 同域，使用 clock 和 reset。 |
| 单独总线 | AXI4 和 TileLink 均使用 soc_clock 和 soc_reset。内部 TileLink 异步桥连接 CPU 域与 SoC 域。 |
| IMSIC | AXI4 和 TileLink 使用 soc_clock。与 CPU 异步时须启用 EnableImsicAsyncBridge；关闭时须同步对接。直连模式按请求与应答时序传输。 |
| CLINT | 启用异步桥时，时间戳源使用 clint_clock 和 clint_reset；直连时与 CPU 同域。 |
| Trace、启动和状态 | 以 CPU 的 clock 为基准。异步 Trace Encoder 须在外部对控制和数据进行跨域处理，保持指令组对齐。 |

说明：当前集成基线要求 soc_clock 的频率不高于 clock 的频率。使用私有定时器时，建议将 1 GHz 时钟按 2ⁿ 分频后作为 clint_clock。

#### 4.3.1.4 复位方案 {#sec-4-3-1-4}

正常工作模式下，各时钟域的复位异步置位，XSTop 在对应时钟域内同步释放。CRG 应在释放复位前提供稳定、连续的时钟，并在复位同步期间保持时钟运行。

启用冷复位时，上电须拉高 cold_reset，复位整个 XSTile，包括 CPU 核、L2 缓存和总线错误单元（BEU）。冷复位在 CPU 时钟域内同步释放，不能替代各接口域的 soc_reset、noc_reset 和 clint_reset。

启用冷复位后，BEU 及其全局和本地中断缓冲器仅由 cold_reset 复位，暖复位保留其状态。为避免中断持续或再次触发，暖复位前应消除错误源，清零所有已置位的 accrued 位并等待写入完成。

启动前，reset 和 cold_reset（若生成）须为低，io_lp_i_cpu_sw_rst_n（若生成）须为高。

独立交付的调试模块和系统计数器不使用 XSTop 内部的复位同步逻辑。SoC 侧须保证其复位在各自时钟域内同步释放。

### 4.3.2 CHI 一致性接口 {#sec-4-3-2}

CHIIssue 选择 B、C 或 E.b。CMN 与 XSTop 的协议版本、节点 ID 位宽和 flit 格式须一致。

**表 4-5  CHI 一致性接口信号**

| 信号组 | 方向 | 用途 |
| --- | --- | --- |
| io_chi_tx_req_\*<br>io_chi_tx_rsp_\*<br>io_chi_tx_dat_\* | 输出 | 向 CMN 发送请求、响应和数据。 |
| io_chi_rx_rsp_\*<br>io_chi_rx_dat_\*<br>io_chi_rx_snp_\* | 输入 | 接收响应、数据和探测请求。 |
| io_chi_tx_linkactivereq<br>io_chi_rx_linkactiveack | 输出 | 请求激活发送链路，确认接收链路激活。 |
| io_chi_rx_linkactivereq<br>io_chi_tx_linkactiveack | 输入 | 接收对端激活请求和确认。 |
| io_chi_txsactive<br>io_chi_syscoreq | 输出 | 指示发送活动，申请加入一致性域。 |
| io_chi_rxsactive<br>io_chi_syscoack | 输入 | 指示接收活动，确认一致性域状态。 |

说明：表中方向适用于 flitpend、flitv 和 flit。lcrdv 的方向相反，逐信号方向见附录 A。

### 4.3.3 单独总线（sepbus） {#sec-4-3-3}

SeperateBus 选择 64 位 MMIO 主接口。下表按请求或响应的传输方向列出通道，ready 方向相反。

**表 4-6  单独总线配置与通道**

| 配置值 | 协议与通道 | 接口名或信号前缀 | 方向与用途 |
| --- | --- | --- | --- |
| NONE | 关闭 | 无 io_sepbus 接口 | 不引出独立总线 |
| TL | TileLink A | io_sepbus_0_a_\* | 输出读写请求 |
| TL | TileLink D | io_sepbus_0_d_\* | 输入响应及读数据 |
| AXI | AXI4 AW | io_sepbus_aw\* | 输出写地址 |
| AXI | AXI4 W | io_sepbus_w\* | 输出写数据 |
| AXI | AXI4 B | io_sepbus_b\* | 输入写响应 |
| AXI | AXI4 AR | io_sepbus_ar\* | 输出读地址 |
| AXI | AXI4 R | io_sepbus_r\* | 输入读数据及响应 |

说明：TL 模式连接 TileLink Manager，支持 Get、PutFullData 和 PutPartialData。AXI 模式连接 AXI4 从设备。SeperateBusRanges 指定访问窗口。

注意事项：启用私有定时器时，SeperateBus 须选择 TL 或 AXI，并排除与 TIMERRange 重叠的外部地址项。

### 4.3.4 IMSIC / MSI 访问接口 {#sec-4-3-4}

IMSICBusType 取 AXI、TL 或 NONE，分别对应 AXI4、TileLink 或直连方式。TL 模式同时引出 M 和 S 两组接口。启用 HasTEEIMSIC 时仅支持 AXI。

**表 4-7  IMSIC 接入方式与接口**

| 配置 | 接口 | 方向 | 用途 |
| --- | --- | --- | --- |
| AXI | imsic_axi4_aw\*<br>imsic_axi4_w\*<br>imsic_axi4_ar\* | 输入 | 接收写地址、写数据和读地址。 |
| AXI | imsic_axi4_b\*<br>imsic_axi4_r\* | 输出 | 返回写响应和读数据。 |
| TL | imsic_m_tl_\*<br>imsic_s_tl_\* | 双向 | 分别访问 M 和 S/VS 中断文件。A 通道输入，D 通道输出。 |
| NONE | imsic_vld_req<br>imsic_data | 输入 | 直接接收 MSI 请求和数据。 |
| NONE | imsic_vld_ack | 输出 | 确认接收 MSI 请求。 |

### 4.3.5 指令跟踪接口 {#sec-4-3-5}

**表 4-8  指令跟踪接口信号**

| 信号组 | 方向 | 用途 |
| --- | --- | --- |
| io_traceCoreInterface_fromEncoder_enable<br>io_traceCoreInterface_fromEncoder_stall | 输入 | 使能跟踪或请求暂停。 |
| io_traceCoreInterface_toEncoder_valid | 输出 | 每一位对应一个有效的指令组。 |
| io_traceCoreInterface_toEncoder_iaddr<br>io_traceCoreInterface_toEncoder_itype<br>io_traceCoreInterface_toEncoder_iretire<br>io_traceCoreInterface_toEncoder_ilastsize | 输出 | 各组首地址、结束类型、退休半字数和末条指令长度编码。 |
| io_traceCoreInterface_toEncoder_priv<br>io_traceCoreInterface_toEncoder_mstatus<br>io_traceCoreInterface_toEncoder_cause<br>io_traceCoreInterface_toEncoder_tval | 输出 | 特权级、状态、陷入原因及陷入值。 |

### 4.3.6 死机调试接口 {#sec-4-3-6}

昆明湖 V2 的指令跟踪接口（\*trace_\*）也可供 SoC 在处理器挂死时调试。下图给出相关信号。

![图 4-2  死机调试使用的指令跟踪接口信号](figures/fig-4-2.png)

最后一条提交的指令的pc valid有效条件下：

~~~text
pc = iaddr + (iretire - ilastsize) << 1,
~~~

cause : valid = 1 &amp;&amp; itype = 1/2 时，发生异常/中断时对应的cause，具体是mcause/scause/vscause需要根据接下来提交的指令的priv来判断

mstatus: 直接从CSR里拉的，在任何情况下都是csr mstatus的值

**表 4-9  指令跟踪接口的特权模式编码**

| 信号名称 | 信号位宽 | 信号描述 |
| --- | --- | --- |
| io_traceCoreInterface_0_toEncoder_priv | 3 | 3’d0: HU<br>3’d1: HS<br>3’d3: M<br>3’d4: Debug<br>3’d5: VU<br>3’d6: VS |

### 4.3.7 CLINT 时间戳输入 {#sec-4-3-7}

系统计时器通过 io_clintTime_bits[63:0] 输入时间戳值，io_clintTime_valid 指示有效。UsePrivateClint 选择私有定时器，TIMERRange 指定寄存器窗口。

### 4.3.8 启动、状态与中断接口 {#sec-4-3-8}

**表 4-10  启动、状态、中断与调试信号**

| 信号组 | 方向 | 用途 |
| --- | --- | --- |
| io_hartId、io_nodeID | 输入 | Hart 标识和 CHI 节点标识。 |
| io_riscv_rst_vec、io_riscv_rst_mtvec | 输入 | 复位入口和可选的初始陷阱向量。 |
| io_riscv_halt、io_riscv_critical_error | 输出 | WFI 等待状态和严重错误。接口表将后者写作 io_riscv_crtical_error。 |
| plic_0_0、plic_1_0、nmi_0_0、nmi_0_1 | 输入 | 外部中断和不可屏蔽中断。 |
| clint_0_0、clint_0_1 | 输入 | UsePrivateClint 为 false 时，分别接收 SoC 的软件中断和定时器中断。 |
| beu_0_0 | 输出 | BEU 全局中断输出，高电平有效。错误来源包括 ICache、DCache 和 L2 Cache 的校验错误，以及 Uncache 写访问的总线响应错误。启用冷复位功能（EnableColdReset = true）时，BEU 及其中断缓冲器仅受 cold_reset 控制，暖复位不清除其状态。 |
| debug_0_0、io_hartResetReq | 输入 | 调试中断和 Hart 复位请求。 |
| io_hartIsInReset | 输出 | 向 StandaloneDM 返回复位状态。 |

BEU 将上报的错误记录在 accrued 中。任一 accrued 位及对应的 plic_interrupt 使能位均为 1 时，beu_0_0 保持高电平。全局中断默认关闭。消除错误源后，软件将相应 accrued 位写 0；无其他待上报错误时，中断撤销。

### 4.3.9 DFT / MBIST 接口 {#sec-4-3-9}

EnableDFX 和 EnableSramCtl 决定测试与 SRAM 控制接口的生成。

**表 4-11  DFT 与 MBIST 接口信号**

| 信号组 | 方向 | 用途 |
| --- | --- | --- |
| io_dft_ram_hold<br>io_dft_ram_mcp_hold | 输入 | 控制 SRAM 保持及多周期访问。 |
| io_dft_ram_bypass<br>io_dft_ram_bp_clken<br>io_dft_ram_aux_clk<br>io_dft_ram_aux_ckbp | 输入 | 旁路控制、时钟使能和辅助时钟。 |
| io_dft_ram_ctl<br>io_dft_cgen | 输入 | SRAM 宏控制和测试时钟门控。控制位定义由所选 SRAM 宏决定。 |
| io_dft_reset_lgc_rst_n<br>io_dft_reset_mode<br>io_dft_reset_scan_mode | 输入 | 测试复位及扫描模式选择。 |

### 4.3.10 低功耗控制接口 {#sec-4-3-10}

EnablePowerDown 为 true 时生成下列接口，由 SoC 电源控制器驱动请求并接收状态，设为 false 时不生成这组接口。

**表 4-12  低功耗控制信号**

| 信号 | 方向 | 用途 |
| --- | --- | --- |
| io_lp_i_cpu_pwrdown_req_n | 输入 | 低有效下电请求。 |
| io_lp_o_cpu_pwrdown_ack_n | 输出 | 低电平表示下电确认；恢复为高电平后可解除隔离。 |
| io_lp_o_cpu_no_op | 输出 | 指示 CPU 已进入下电请求阶段。 |
| io_lp_i_cpu_iso_en<br>io_lp_i_cpu_sw_rst_n | 输入 | 高有效隔离使能和低有效软件复位。 |

上电恢复时，SoC 电源控制器先保持隔离和复位有效，将 io_lp_i_cpu_pwrdown_req_n 拉高，撤销下电请求。待 io_lp_o_cpu_pwrdown_ack_n 返回高电平后，先拉低 io_lp_i_cpu_iso_en 解除隔离，再拉高 io_lp_i_cpu_sw_rst_n 释放复位。

![图 4-3  CPU 低功耗上电与恢复时序](figures/fig-4-3.png)

说明：图中信号名加上 io_lp_ 前缀即为表 4-12 中的顶层接口名。图示仅表示信号先后顺序，不规定各阶段的等待周期。详见《昆明湖 V2 用户手册》[“低功耗”](https://docs.xiangshan.cc/projects/user-guide/zh-cn/kunminghu-v2/low-power/)。

## 4.4 接口时序 {#sec-4-4}

### 4.4.1 上电与复位时序 {#sec-4-4-1}

图 4-4 以启用 CHI 异步桥的配置为例，说明 CPU 子系统首次上电时的复位释放顺序。未生成的接口无需连接。低功耗恢复流程见图 4-3。

![图 4-4  CPU 子系统首次上电与复位释放时序示例](figures/fig-4-4.png)

T0：保持各域复位有效，启动各时钟。自 CPU 时钟稳定起，reset 须保持高电平至少 100 个完整的 clock 周期。

T1：确认各域时钟稳定，并在释放复位前稳定 io_hartId、io_nodeID 和 io_riscv_rst_vec。若启用 EnableResetMtvec，还须提供稳定的 io_riscv_rst_mtvec。

T2：释放 soc_reset、noc_reset 和 clint_reset。图中三者的相对顺序仅为示例，各域均须在本域时钟稳定后解除复位。

T3：确认其他时钟域已解除复位且满足最短复位时间后，最后拉低 reset。运行期间保持 Hart ID 和节点 ID 不变。

说明：图中双斜线表示省略的周期，时钟频率和相位仅作示意。

![图 4-5  TileLink 复位期间的 valid 信号时序](figures/fig-4-5.png)

说明：TileLink 各通道的发送端在复位有效期间须将 valid 保持为低至少 100 个本域时钟周期。仅在本域时钟上升沿采样到复位无效后，才可拉高 valid。

### 4.4.2 总线传输时序 {#sec-4-4-2}

**表 4-13  总线传输与握手时序**

| 接口 | 传输条件与信号保持要求 |
| --- | --- |
| CHI | 完成链路激活并取得相应通道的信用后方可发送。flitpend 提前一拍提示可能发送，接收端仅在 flitv 为高时采样 flit。每个有效的 lcrdv 返还一个信用。 |
| AXI4 | 各通道独立握手。在时钟上升沿，valid 和 ready 同时为高时完成一拍传输。等待 ready 期间，发送端保持 valid 及负载稳定。写地址和写数据可在不同周期握手。 |
| TileLink | A、D 通道分别在 valid 与 ready 同时为高的上升沿完成传输。请求端按 source 匹配响应，多拍事务不得交错传输同一通道的不同消息。 |
| MSI 直连 | 先稳定 imsic_data，再拉高 imsic_vld_req。保持数据和请求，直至发送端采样到 imsic_vld_ack 为高，再拉低请求。采样到应答为低后，方可发起下一笔请求。异步对接时，发送端须先同步应答。 |

![图 4-6  单独总线 AXI4 写地址通道握手时序示例](figures/fig-4-6.png)

说明：当 SeperateBus = AXI 时，XSTop 在 T1、T2 上升沿采样到 io_sepbus_awready 为低，保持 io_sepbus_awvalid 为高，写地址 A0 和控制信息保持不变。T3 上升沿两者均为高，写地址握手完成。图中等待两个周期仅为示例。

![图 4-7  MSI 直连请求与应答时序（IMSICBusType = NONE）](figures/fig-4-7.png)

说明：图中以同域握手为例，clk_src 表示发送端时钟。T2 上升沿采样到 imsic_vld_ack 为高，发送端在该沿后拉低 imsic_vld_req。T4 上升沿采样到应答为低，示例中于 T5 发起下一笔请求。跨时钟域时，以发送端同步后的应答电平为准。

### 4.4.3 控制与状态时序 {#sec-4-4-3}

**表 4-14  控制与状态信号时序**

| 信号组 | 时序要求 |
| --- | --- |
| 启动配置 | 在 reset 释放前稳定 io_hartId、io_nodeID 和复位向量 io_riscv_rst_vec。运行期间保持 Hart ID 和节点 ID 不变。 |
| CLINT 时间戳值 | 在 io_clintTime_valid 为高的采样沿提供完整的 64 位时间戳值。接口无 ready，异步模式下须限制更新速率，避免队列溢出。 |
| 低功耗 | 下电请求保持至收到低有效确认。io_lp_o_cpu_no_op 不替代下电确认。隔离、复位和停钟按电源控制器规定的顺序执行。 |

## 4.5 IP替换与映射 {#sec-4-5}

### 4.5.1 时钟门控单元（ICG） {#sec-4-5-1}

对应文件名ClockGate.sv，需要替换为对应工艺库文件。

![图 4-8  ClockGate 时钟门控逻辑](figures/fig-4-8.png)

### 4.5.2 ClockMux {#sec-4-5-2}

对应文件名为ClockMux.sv,内容如下，需要替换为对应工艺库文件：

![图 4-9  ClockMux 时钟选择逻辑](figures/fig-4-9.png)

### 4.5.3 同步器 {#sec-4-5-3}

单bit同步打拍IP为common IP，内部逻辑固定打了3拍。涉及文件名： \*AsyncResetSynchronizerPrimitiveShiftReg_d3_i0.sv，需要替换为SOC统一文件。

![图 4-10  单比特同步器逻辑](figures/fig-4-10.png)

### 4.5.4 复位同步释放IP {#sec-4-5-4}

对应文件\*ResetGen.sv, 需要替换为soc通用IP.

![图 4-11  复位同步释放逻辑](figures/fig-4-11.png)

### 4.5.5 SRAM宏 {#sec-4-5-5}

kmh交付代码目前是chisel编译后生成的RTL代码，SRAM WRAPPER内部未对工艺库，仿真做宏定义区分，需要物理实现人员替换整个WRAPPER内容，具体描述如下。

图 4-12 列出了昆明湖 V2 使用的 SRAM Wrapper 类型。

![图 4-12  昆明湖 V2 SRAM Wrapper 类型](figures/fig-4-12.png)

替换前，Chisel 生成的 RTL 在 SRAM Wrapper 内部实例化寄存器文件，如图 4-13 所示。

![图 4-13  SRAM Wrapper 实例化示例（替换前）](figures/fig-4-13.png)

物理实现时，将 Wrapper 内部的寄存器文件替换为目标工艺库的 SRAM 宏，如图 4-14 所示。

![图 4-14  SRAM Wrapper 实例化示例（替换后）](figures/fig-4-14.png)
