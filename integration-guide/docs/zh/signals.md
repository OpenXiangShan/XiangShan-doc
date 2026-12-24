# 附录 A  XSTop 顶层信号清单

按表 4-1 中的配置条件选择对应接口。下列各表汇总多种配置，输入和输出均以 XSTop 为参照。交付配置的完整接口声明及位宽见 build/rtl 下的 XSTop.sv 或带模块前缀的同名文件。

IMSIC 的 TL 和 NONE 模式按 Chisel 接口定义展开。TL 模式下，M 和 S 两组接口同时存在。集成时请核对生成 RTL 中的索引和字段。

**表 A-1  时钟、复位与边带信号**

| 信号组 | 接口全名 | 方向 |
| --- | --- | --- |
| 调试 | debug_0_0<br>io_hartResetReq | 输入 |
| 调试 | io_hartIsInReset | 输出 |
| 中断与错误 | plic_1_0<br>plic_0_0<br>nmi_0_0<br>nmi_0_1<br>clint_0_0 | 输入 |
| 中断与错误 | clint_0_1 | 输入 |
| 中断与错误 | beu_0_0 | 输出 |
| 时钟与复位 | clock<br>reset<br>noc_clock<br>noc_reset<br>soc_clock | 输入 |
| 时钟与复位 | soc_reset<br>clint_clock<br>clint_reset<br>cold_reset | 输入 |
| 启动与状态 | io_hartId<br>io_riscv_rst_vec<br>io_nodeID<br>io_riscv_rst_mtvec | 输入 |
| 启动与状态 | io_riscv_halt<br>io_riscv_critical_error | 输出 |
| 时间戳输入 | io_clintTime_valid<br>io_clintTime_bits | 输入 |

**表 A-2  CHI 一致性接口**

| 信号组 | 接口全名 | 方向 |
| --- | --- | --- |
| 链路控制 | io_chi_txsactive<br>io_chi_syscoreq<br>io_chi_tx_linkactivereq<br>io_chi_rx_linkactiveack | 输出 |
| 链路控制 | io_chi_rxsactive<br>io_chi_syscoack<br>io_chi_tx_linkactiveack<br>io_chi_rx_linkactivereq | 输入 |
| TXREQ | io_chi_tx_req_flitpend<br>io_chi_tx_req_flitv<br>io_chi_tx_req_flit | 输出 |
| TXREQ | io_chi_tx_req_lcrdv | 输入 |
| TXRSP | io_chi_tx_rsp_flitpend<br>io_chi_tx_rsp_flitv<br>io_chi_tx_rsp_flit | 输出 |
| TXRSP | io_chi_tx_rsp_lcrdv | 输入 |
| TXDAT | io_chi_tx_dat_flitpend<br>io_chi_tx_dat_flitv<br>io_chi_tx_dat_flit | 输出 |
| TXDAT | io_chi_tx_dat_lcrdv | 输入 |
| RXRSP | io_chi_rx_rsp_flitpend<br>io_chi_rx_rsp_flitv<br>io_chi_rx_rsp_flit | 输入 |
| RXRSP | io_chi_rx_rsp_lcrdv | 输出 |
| RXDAT | io_chi_rx_dat_flitpend<br>io_chi_rx_dat_flitv<br>io_chi_rx_dat_flit | 输入 |
| RXDAT | io_chi_rx_dat_lcrdv | 输出 |
| RXSNP | io_chi_rx_snp_flitpend<br>io_chi_rx_snp_flitv<br>io_chi_rx_snp_flit | 输入 |
| RXSNP | io_chi_rx_snp_lcrdv | 输出 |

**表 A-3  单独总线**

| 信号组 | 接口全名 | 方向 |
| --- | --- | --- |
| AXI AW | io_sepbus_awready | 输入 |
| AXI AW | io_sepbus_awvalid<br>io_sepbus_awid<br>io_sepbus_awaddr<br>io_sepbus_awlen<br>io_sepbus_awsize | 输出 |
| AXI AW | io_sepbus_awburst<br>io_sepbus_awlock<br>io_sepbus_awcache<br>io_sepbus_awprot<br>io_sepbus_awqos | 输出 |
| AXI W | io_sepbus_wready | 输入 |
| AXI W | io_sepbus_wvalid<br>io_sepbus_wdata<br>io_sepbus_wstrb<br>io_sepbus_wlast | 输出 |
| AXI B | io_sepbus_bready | 输出 |
| AXI B | io_sepbus_bvalid<br>io_sepbus_bid<br>io_sepbus_bresp | 输入 |
| AXI AR | io_sepbus_arready | 输入 |
| AXI AR | io_sepbus_arvalid<br>io_sepbus_arid<br>io_sepbus_araddr<br>io_sepbus_arlen<br>io_sepbus_arsize | 输出 |
| AXI AR | io_sepbus_arburst<br>io_sepbus_arlock<br>io_sepbus_arcache<br>io_sepbus_arprot<br>io_sepbus_arqos | 输出 |
| AXI R | io_sepbus_rready | 输出 |
| AXI R | io_sepbus_rvalid<br>io_sepbus_rid<br>io_sepbus_rdata<br>io_sepbus_rresp<br>io_sepbus_rlast | 输入 |
| TL A | io_sepbus_0_a_ready | 输入 |
| TL A | io_sepbus_0_a_valid<br>io_sepbus_0_a_bits_opcode<br>io_sepbus_0_a_bits_param<br>io_sepbus_0_a_bits_size<br>io_sepbus_0_a_bits_source | 输出 |
| TL A | io_sepbus_0_a_bits_address<br>io_sepbus_0_a_bits_mask<br>io_sepbus_0_a_bits_data<br>io_sepbus_0_a_bits_corrupt | 输出 |
| TL D | io_sepbus_0_d_ready | 输出 |
| TL D | io_sepbus_0_d_valid<br>io_sepbus_0_d_bits_opcode<br>io_sepbus_0_d_bits_param<br>io_sepbus_0_d_bits_size<br>io_sepbus_0_d_bits_source | 输入 |
| TL D | io_sepbus_0_d_bits_sink<br>io_sepbus_0_d_bits_denied<br>io_sepbus_0_d_bits_data<br>io_sepbus_0_d_bits_corrupt | 输入 |

**表 A-4  IMSIC 访问接口**

| 信号组 | 接口全名 | 方向 |
| --- | --- | --- |
| AXI AW | imsic_axi4_awready | 输出 |
| AXI AW | imsic_axi4_awvalid<br>imsic_axi4_awid<br>imsic_axi4_awaddr<br>imsic_axi4_awlen<br>imsic_axi4_awsize | 输入 |
| AXI AW | imsic_axi4_awburst<br>imsic_axi4_awlock<br>imsic_axi4_awcache<br>imsic_axi4_awprot<br>imsic_axi4_awqos | 输入 |
| AXI W | imsic_axi4_wready | 输出 |
| AXI W | imsic_axi4_wvalid<br>imsic_axi4_wdata<br>imsic_axi4_wstrb<br>imsic_axi4_wlast | 输入 |
| AXI B | imsic_axi4_bready | 输入 |
| AXI B | imsic_axi4_bvalid<br>imsic_axi4_bid<br>imsic_axi4_bresp | 输出 |
| AXI AR | imsic_axi4_arready | 输出 |
| AXI AR | imsic_axi4_arvalid<br>imsic_axi4_arid<br>imsic_axi4_araddr<br>imsic_axi4_arlen<br>imsic_axi4_arsize | 输入 |
| AXI AR | imsic_axi4_arburst<br>imsic_axi4_arlock<br>imsic_axi4_arcache<br>imsic_axi4_arprot<br>imsic_axi4_arqos | 输入 |
| AXI R | imsic_axi4_rready | 输入 |
| AXI R | imsic_axi4_rvalid<br>imsic_axi4_rid<br>imsic_axi4_rdata<br>imsic_axi4_rresp<br>imsic_axi4_rlast | 输出 |
| NONE | imsic_vld_req<br>imsic_data | 输入 |
| NONE | imsic_vld_ack | 输出 |
| TL M A | imsic_m_tl_0_a_ready | 输出 |
| TL M A | imsic_m_tl_0_a_valid<br>imsic_m_tl_0_a_bits_opcode<br>imsic_m_tl_0_a_bits_param<br>imsic_m_tl_0_a_bits_size<br>imsic_m_tl_0_a_bits_source | 输入 |
| TL M A | imsic_m_tl_0_a_bits_address<br>imsic_m_tl_0_a_bits_mask<br>imsic_m_tl_0_a_bits_data<br>imsic_m_tl_0_a_bits_corrupt | 输入 |
| TL M D | imsic_m_tl_0_d_ready | 输入 |
| TL M D | imsic_m_tl_0_d_valid<br>imsic_m_tl_0_d_bits_opcode<br>imsic_m_tl_0_d_bits_param<br>imsic_m_tl_0_d_bits_size<br>imsic_m_tl_0_d_bits_source | 输出 |
| TL M D | imsic_m_tl_0_d_bits_sink<br>imsic_m_tl_0_d_bits_denied<br>imsic_m_tl_0_d_bits_data<br>imsic_m_tl_0_d_bits_corrupt | 输出 |
| TL S A | imsic_s_tl_0_a_ready | 输出 |
| TL S A | imsic_s_tl_0_a_valid<br>imsic_s_tl_0_a_bits_opcode<br>imsic_s_tl_0_a_bits_param<br>imsic_s_tl_0_a_bits_size<br>imsic_s_tl_0_a_bits_source | 输入 |
| TL S A | imsic_s_tl_0_a_bits_address<br>imsic_s_tl_0_a_bits_mask<br>imsic_s_tl_0_a_bits_data<br>imsic_s_tl_0_a_bits_corrupt | 输入 |
| TL S D | imsic_s_tl_0_d_ready | 输入 |
| TL S D | imsic_s_tl_0_d_valid<br>imsic_s_tl_0_d_bits_opcode<br>imsic_s_tl_0_d_bits_param<br>imsic_s_tl_0_d_bits_size<br>imsic_s_tl_0_d_bits_source | 输出 |
| TL S D | imsic_s_tl_0_d_bits_sink<br>imsic_s_tl_0_d_bits_denied<br>imsic_s_tl_0_d_bits_data<br>imsic_s_tl_0_d_bits_corrupt | 输出 |

**表 A-5  指令跟踪、测试与低功耗接口**

| 信号组 | 接口全名 | 方向 |
| --- | --- | --- |
| DFT | io_dft_ram_hold<br>io_dft_ram_bypass<br>io_dft_ram_bp_clken<br>io_dft_ram_aux_clk<br>io_dft_ram_aux_ckbp | 输入 |
| DFT | io_dft_ram_mcp_hold<br>io_dft_ram_ctl<br>io_dft_cgen<br>io_dft_reset_lgc_rst_n<br>io_dft_reset_mode | 输入 |
| DFT | io_dft_reset_scan_mode | 输入 |
| 低功耗 | io_lp_o_cpu_no_op<br>io_lp_o_cpu_pwrdown_ack_n | 输出 |
| 低功耗 | io_lp_i_cpu_pwrdown_req_n<br>io_lp_i_cpu_iso_en<br>io_lp_i_cpu_sw_rst_n | 输入 |
| Trace | io_traceCoreInterface_fromEncoder_enable<br>io_traceCoreInterface_fromEncoder_stall | 输入 |
| Trace | io_traceCoreInterface_toEncoder_cause<br>io_traceCoreInterface_toEncoder_tval<br>io_traceCoreInterface_toEncoder_priv<br>io_traceCoreInterface_toEncoder_mstatus<br>io_traceCoreInterface_toEncoder_valid | 输出 |
| Trace | io_traceCoreInterface_toEncoder_iaddr<br>io_traceCoreInterface_toEncoder_itype<br>io_traceCoreInterface_toEncoder_iretire<br>io_traceCoreInterface_toEncoder_ilastsize | 输出 |
