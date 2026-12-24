# 6 SDC 约束 {#sec-6}

当所有异步桥打开情况下，异步路径列举如下：

**表 6-1  bosc_XSTop 跨时钟域路径与 SDC 约束参考**

## IMSIC req

~~~text
src_inst：XStop/u_imsic_bus_top/axi_reg_imsic/axireg
src_clock: CLK_soc_clock
dst_inst：XStop/core_with_l2/
dst_clock: CLK_clock
~~~

| 信号 | 源端 | 目的端 |
| --- | --- | --- |
| req | `$src_inst/msi_vld_req/${CK}` | `$dst_inst/msi_vld_sync_chain/output_chain/sync_2_reg/${D}` |
| payload | `$src_inst/msi_id_data_reg*/${D}` | `$dst_inst/msi_data_cpu_r*_reg*/${D}` |

## IMSIC ack

~~~text
src_inst：XStop/core_with_l2/tile/core/backend/inner_intExuBlock/exus_7/csr/imsic/imsicGateWay
dst_inst：XStop/u_imsic_bus_top/axi_reg_imsic/msi_vld_ack_soc_chain
~~~

| 信号 | 源端 | 目的端 |
| --- | --- | --- |
| ack | `$src_inst/msi_vld_ack_cpu_reg*/${CK}` | `$dst_inst/output_chain/sync_2_reg/${D}` |

## 异步FIFO

## CLINT

~~~text
src_inst: XSTop/time_source/
src_clock: CLK_clint_clock
dst_inst: XSTop/core_with_l2/time_sink
dst_clock: CLK_clock
~~~

| 信号 | 源端 | 目的端 |
| --- | --- | --- |
| wptr | `$src_inst/widx_gray*_reg*/${CK}` | `$dst_inst/widx_widx_gray/output_chain/sync_2_reg/${D}` |
| wdata | `$src_inst/mem_*_reg*/${CK}` | `$dst_inst/io_deq_bits_deq_bits_reg/cdc_reg_reg*/${D}` |
| rptr | `$dst_inst/ridx_gray*_reg*/${CK}` | `$src_inst/ridx_ridx_gray/output_chain/sync_2_reg/${D}` |

## 单独总线（A 通道）

~~~text
src_inst: Xstop/core_with_l2/tlAsyncSourceOpt/nodeOut_a_source
src_clock: CLK_clock
dst_inst: XSTop/tlAsyncSinkOpt/nodeOut_a_sink
dst_clock: CLK_soc_clock
~~~

| 信号 | 源端 | 目的端 |
| --- | --- | --- |
| wptr | `$src_inst/widx_gray*_reg*/${CK}` | `$dst_inst/widx_widx_gray/output_chain/sync_2_reg/${D}` |
| wdata | `$src_inst/mem_*_reg*/${CK}` | `$dst_inst/io_deq_bits_deq_bits_reg/cdc_reg_reg*/${D}` |
| rptr | `$dst_inst/ridx_gray*_reg*/${CK}` | `$src_inst/ridx_ridx_gray/output_chain/sync_2_reg/${D}` |

## 单独总线（D 通道）

~~~text
src_inst: XSTop/tlAsyncSinkOpt/nodeIn_d_source
src_clock: CLK_soc_clock
dst_inst: Xstop/core_with_l2/tlAsyncSourceOpt/nodeIn_d_sink
dst_clock: CLK_clock
~~~

| 信号 | 源端 | 目的端 |
| --- | --- | --- |
| wptr | `$src_inst/widx_gray*_reg*/${CK}` | `$dst_inst/widx_widx_gray/output_chain/sync_2_reg/${D}` |
| wdata | `$src_inst/mem_*_reg*/${CK}` | `$dst_inst/io_deq_bits_deq_bits_reg/cdc_reg_reg*/${D}` |
| rptr | `$dst_inst/ridx_gray*_reg*/${CK}` | `$src_inst/ridx_ridx_gray/output_chain/sync_2_reg/${D}` |

## CHI bus

|  | `$NAMES` | `$NAMEE` |
| --- | --- | --- |
| TXFLIT | `tx_req_flit` | `txreq_flit` |
|  | `tx_rsp_flit` | `txrsp_flit` |
|  | `tx_dat_flit` | `txdat_flit` |
| TX LCRDV | `tx_req_lcrdv` | `txreq_lcrdv` |
|  | `tx_rsp_lcrdv` | `txrsp_lcrdv` |
|  | `tx_dat_lcrdv` | `txdat_lcrdv` |
| RX FLIT | `rx_dat_flit` | `rxdat_flit` |
|  | `rx_rsp_flit` | `rxrsp_flit` |
|  | `rx_snp_flit` | `rxsnp_flit` |
| RX LCRDV | `rx_dat_lcrdv` | `rxdat_lcrdv` |
|  | `rx_rsp_lcrdv` | `rxrsp_lcrdv` |
|  | `rx_snp_lcrdv` | `rxsnp_lcrdv` |

## CHI TX FLIT

~~~text
src_inst: XSTop/core_with_l2.source.io_async_$NAMES_asyncQSource_$NAMEE
src_clock: CLK_clock
dst_inst: XSTop/time_sink.io_deq_$NAMES_asyncQSink_$NAMEE
dst_clock: CLK_noc_clock
~~~

| 信号 | 源端 | 目的端 |
| --- | --- | --- |
| wptr | `$src_inst/widx_gray_reg*/${CK}` | `$dst_inst/widx_widx_gray/output_chain*/sync_2_reg/${D}` |
| wdata | `$src_inst/mem_*_reg*/${CK}` | `$dst_inst/io_deq_bits_deq_bits_reg/cdc_reg_reg*/${D}` |
| rptr | `$dst_inst/ridx_gray*_reg*/${CK}` | `$src_inst/ridx_ridx_gray/output_chain*/sync_2_reg/${D}` |

## CHI TX LCRDV

~~~text
src_inst: XSTop/time_sink.io_async_$NAMES_asyncQBitSource_$NAMEE
src_clock: CLK_noc_clock
dst_inst: XSTop/core_with_l2.source.io_enq_$NAMES_asyncQBitSink_$NAMEE
dst_clock: CLK_clock
~~~

| 信号 | 源端 | 目的端 |
| --- | --- | --- |
| wptr | `$src_inst/widx_gray*_reg*/${CK}` | `$dst_inst/widx_widx_gray/output_chain*/sync_2_reg/${D}` |
| wdata | `NA` | `NA` |
| rptr | `$dst_inst/ridx_gray*_reg*/${CK}` | `$src_inst/ridx_ridx_gray/output_chain*/sync_2_reg/${D}` |

## CHI RX FLIT

~~~text
src_inst: XSTop/time_sink.io_async_$NAMES_asyncQSource_$NAMEE
src_clock: CLK_noc_clock
dst_inst: XSTop/core_with_l2.source.io_enq_$NAMES_asyncQSink_$NAMEE
dst_clock: CLK_clock
~~~

| 信号 | 源端 | 目的端 |
| --- | --- | --- |
| wptr | `$src_inst/widx_gray*_reg*/${CK}` | `$dst_inst/widx_widx_gray/output_chain*/sync_2_reg/${D}` |
| wdata | `$src_inst/mem_*_reg*/${CK}` | `$dst_inst/io_deq_bits_deq_bits_reg/cdc_reg*_reg*/${D}` |
| rptr | `$dst_inst/ridx_gray*_reg*/${CK}` | `$src_inst/ridx_ridx_gray/output_chain*/sync_2_reg*/${D}` |

## CHI RX LCRDV

~~~text
src_inst: XSTop/core_with_l2.source.io_async_$NAMES_asyncQBitSource_$NAMEE
src_clock: CLK_clock
dst_inst: XSTop/time_sink.io_deq_$NAMES_asyncQBitSink_$NAMEE
dst_clock: CLK_noc_clock
~~~

| 信号 | 源端 | 目的端 |
| --- | --- | --- |
| wptr | `$src_inst/widx_gray*_reg*/${CK}` | `$dst_inst/widx_widx_gray/output_chain*/sync_2_*reg*/${D}` |
| wdata | `NA` | `NA` |
| rptr | `$dst_inst/ridx_gray*_reg*/${CK}` | `$src_inst/ridx_ridx_gray/output_chain*/sync_2*_reg*/${D}` |
