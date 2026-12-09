---
slug: biweekly-117-en
date: 2026-12-09
categories:
  - Biweekly-en
---

# [XiangShan Biweekly 117] 20261209

Welcome to the XiangShan biweekly column! Through this column, we regularly share XiangShan development progress. This is the 117th issue.

Recent XiangShan development updates TAGE lookups in the frontend to prioritize write-buffer hits and enables software prefetch instructions to share compressed ROB entries in the backend. Memory and cache changes fix a DCache refill issue that could overwrite newer store data. XSAI enables 13 unscaled matrix multiply-accumulate operations in its default matrix configuration. Infrastructure adds interrupt, exception and instruction-count triggers to NEMU. XS-GEM5 adds optional matrix support to the single-core, single-threaded Kunminghu V2 full-system model.

<!-- more -->

## Recent Developments

### Frontend

- Branch prediction
  - Look up TAGE SRAM and per-way write buffers in parallel, giving priority to write-buffer hits ([#6843](https://github.com/OpenXiangShan/XiangShan/pull/6843))
  - Reread ITTAGE prediction tables during training to reduce metadata carried with each fetch block ([#6892](https://github.com/OpenXiangShan/XiangShan/pull/6892))
- Bug fixes
  - Discard in-flight predictions when the main BTB is disabled so a stale target cannot truncate a fetch after re-enabling it ([#6920](https://github.com/OpenXiangShan/XiangShan/pull/6920))
  - Preserve the new entry’s dirty bit in the MicroTAGE write buffer and restore PLRU updates on predictor write-buffer hits ([#6960](https://github.com/OpenXiangShan/XiangShan/pull/6960), [#6997](https://github.com/OpenXiangShan/XiangShan/pull/6997))
  - Correct ICache corruption and denial flags on back-to-back refills ([#6948](https://github.com/OpenXiangShan/XiangShan/pull/6948))
- Debugging tools
  - Distinguish vector-type recovery, instruction-buffer contention and fetch fragmentation in frontend stall attribution ([#6808](https://github.com/OpenXiangShan/XiangShan/pull/6808))
  - Account for pending redirects and in-flight instructions from the instruction buffer through ROB enqueue when checking whether the pipeline is empty ([#7084](https://github.com/OpenXiangShan/XiangShan/pull/7084))
  - Correct misprediction attribution and MicroRAS counters so an earlier non-branch redirect is no longer counted as a misprediction of a later branch ([#6581](https://github.com/OpenXiangShan/XiangShan/pull/6581))
  - Prevent spurious prediction-source assertions on returns when the return address stack (RAS) is disabled ([#7081](https://github.com/OpenXiangShan/XiangShan/pull/7081)) (Thanks to [@youzi27](https://github.com/youzi27) for their contribution)

### Backend

- RTL features
  - Allow the software prefetch instructions `prefetch.i`, `prefetch.r` and `prefetch.w` to share high-density ROB entries with other simple instructions ([#7103](https://github.com/OpenXiangShan/XiangShan/pull/7103))
- Bug fixes
  - Fix AIA virtual interrupt injection on Kunminghu V3 to handle interrupt ID 0 and preserve the full 12-bit ID from `hvictl`, with corresponding NEMU and DiffTest updates ([#7100](https://github.com/OpenXiangShan/XiangShan/pull/7100), [NEMU #1316](https://github.com/OpenXiangShan/NEMU/pull/1316), [difftest #1062](https://github.com/OpenXiangShan/difftest/pull/1062))
  - Check free-list capacity only for register classes requested by the current rename group to avoid unrelated stalls ([#7088](https://github.com/OpenXiangShan/XiangShan/pull/7088))
  - Serialize performance-counter reads on Kunminghu V2, suppress the extra increment after `minstret` writes, and fix spurious overflow reports on hardware performance counter writes ([#6856](https://github.com/OpenXiangShan/XiangShan/pull/6856), [#7109](https://github.com/OpenXiangShan/XiangShan/pull/7109))
- Code quality
  - Unify arbitration and handshakes for variable-latency wakeups within each execution unit ([#7096](https://github.com/OpenXiangShan/XiangShan/pull/7096))

### MemBlock and Cache

- RTL features
  - Allow more than 2 page-walk client ports in Kunminghu V3’s L2 TLB configuration ([#7107](https://github.com/OpenXiangShan/XiangShan/pull/7107))
  - Make CHI request QoS configurable for the L2 cache and MMIO bridge on Kunminghu V2 ([CoupledL2 #535](https://github.com/OpenXiangShan/CoupledL2/pull/535), [#7126](https://github.com/OpenXiangShan/XiangShan/pull/7126))
- Bug fixes
  - Fix races between DCache refills and probes or stores to the same cache line on Kunminghu V3 ([#6932](https://github.com/OpenXiangShan/XiangShan/pull/6932), [#7039](https://github.com/OpenXiangShan/XiangShan/pull/7039))
  - Fix a load replay stall during same-cycle miss merging on Kunminghu V3 ([#6988](https://github.com/OpenXiangShan/XiangShan/pull/6988))
  - Fix a commit stall on Kunminghu V3 when speculative loads are disabled ([#7083](https://github.com/OpenXiangShan/XiangShan/pull/7083)) (Thanks to [@youzi27](https://github.com/youzi27) for their contribution)
  - Treat software and hardware write prefetches as writes for address translation and permission checks on Kunminghu V3 ([#7056](https://github.com/OpenXiangShan/XiangShan/pull/7056))
  - Fix missed address breakpoints for tagged pointers in Kunminghu V3 memory accesses and Kunminghu V2 atomics ([#7044](https://github.com/OpenXiangShan/XiangShan/pull/7044), [#7045](https://github.com/OpenXiangShan/XiangShan/pull/7045), [#7069](https://github.com/OpenXiangShan/XiangShan/pull/7069))
  - Fix multiple-hit handling in Kunminghu V2 address translation to prevent stalls and inconsistent page metadata ([#7046](https://github.com/OpenXiangShan/XiangShan/pull/7046), [#7052](https://github.com/OpenXiangShan/XiangShan/pull/7052))
  - Fix premature queue release and exception reporting for non-cacheable loads on Kunminghu V2 ([#7047](https://github.com/OpenXiangShan/XiangShan/pull/7047), [#7048](https://github.com/OpenXiangShan/XiangShan/pull/7048), [#7072](https://github.com/OpenXiangShan/XiangShan/pull/7072))
  - Prevent a redirect from sending a committed cross-page store to the wrong physical page on Kunminghu V2 ([#7055](https://github.com/OpenXiangShan/XiangShan/pull/7055))
  - Restore the original `vl` when the first element of a fault-only-first vector load traps on Kunminghu V2 ([#7020](https://github.com/OpenXiangShan/XiangShan/pull/7020))
  - Reserve buffer space for cache-management acknowledgments (`CBOAck`) to prevent overflow under backpressure, with the fix integrated into Kunminghu V2 ([XSCache #80](https://github.com/OpenXiangShan/XSCache/pull/80), [CoupledL2 #534](https://github.com/OpenXiangShan/CoupledL2/pull/534), [#7060](https://github.com/OpenXiangShan/XiangShan/pull/7060))
  - Correct CHI two-beat read ordering and AXI wrapping-burst address and data selection in OpenNCB ([OpenNCB #17](https://github.com/OpenXiangShan/OpenNCB/pull/17), [OpenNCB #19](https://github.com/OpenXiangShan/OpenNCB/pull/19), [OpenNCB #20](https://github.com/OpenXiangShan/OpenNCB/pull/20))
- Oceanus development branch
  - Accept the two halves of snoop response data and copyback write data in either order ([XSCache #82](https://github.com/OpenXiangShan/XSCache/pull/82), [XSCache #83](https://github.com/OpenXiangShan/XSCache/pull/83))
  - Use hierarchical arbitration for eviction requests, data-array accesses and downstream responses ([XSCache #91](https://github.com/OpenXiangShan/XSCache/pull/91), [XSCache #92](https://github.com/OpenXiangShan/XSCache/pull/92), [XSCache #93](https://github.com/OpenXiangShan/XSCache/pull/93), [XSCache #94](https://github.com/OpenXiangShan/XSCache/pull/94))

### XSAI

- RTL features
  - CUTE integrates the FPEv3 mixed-precision dot-product unit, which supports MXFP6, INT4/UINT4 and MXINT4 ([CUTEFPE #4](https://github.com/OpenXiangShan/CUTEFPE/pull/4), [CUTE #67](https://github.com/OpenXiangShan/CUTE/pull/67))
  - Enable all 13 unscaled matrix multiply-accumulate (MMA) operations in the default matrix profile, including new INT4/UINT4 combinations and FP16 and TF32 operations with FP32 accumulation ([CUTE #88](https://github.com/OpenXiangShan/CUTE/pull/88), [NEMU #1329](https://github.com/OpenXiangShan/NEMU/pull/1329), [difftest #1067](https://github.com/OpenXiangShan/difftest/pull/1067), [XSAI #197](https://github.com/OpenXiangShan/XSAI/pull/197))
  - Support packed 4-bit elements in ordinary, transposed and whole-register TR transfers ([CUTE #62](https://github.com/OpenXiangShan/CUTE/pull/62), [NEMU #1315](https://github.com/OpenXiangShan/NEMU/pull/1315), [difftest #1061](https://github.com/OpenXiangShan/difftest/pull/1061), [XSAI #188](https://github.com/OpenXiangShan/XSAI/pull/188))
  - Rearrange the accumulator (ACC) SRAM layout to enable paired accesses for transposed loads and stores ([CUTE #57](https://github.com/OpenXiangShan/CUTE/pull/57))
- Bug fixes
  - Sync bug fixes from Kunminghu V2 ([XSAICache #20](https://github.com/OpenXiangShan/XSAICache/pull/20), [XSAI #191](https://github.com/OpenXiangShan/XSAI/pull/191), [XSAI #196](https://github.com/OpenXiangShan/XSAI/pull/196))
  - Fix a mismatch between the OpenLLC snoop filter and L2 parameters in the minimal matrix profile ([XSAI #190](https://github.com/OpenXiangShan/XSAI/pull/190))
- PPA optimizations
  - On YunSuan’s `v2r2a` branch, add FP16/FP32 `exp2` to the EVU and optimize the FP16 path to reduce the exponentiation unit’s synthesized area ([YunSuan #235](https://github.com/OpenXiangShan/YunSuan/pull/235), [YunSuan #236](https://github.com/OpenXiangShan/YunSuan/pull/236))
- Code quality
  - Derive each core’s matrix register layout, decoder capabilities and CUTE parameters from a single matrix profile ([CUTE #60](https://github.com/OpenXiangShan/CUTE/pull/60), [XSAI #187](https://github.com/OpenXiangShan/XSAI/pull/187))
  - Issue the oldest eligible AMU command through a single ROB port ([XSAI #189](https://github.com/OpenXiangShan/XSAI/pull/189))
- Verification and evaluation tools
  - Batch unmasked MMA writebacks in single-port synchronous configurations to reduce the metadata DiffTest sends over PCIe ([CUTE #56](https://github.com/OpenXiangShan/CUTE/pull/56), [difftest #1055](https://github.com/OpenXiangShan/difftest/pull/1055), [XSAI #182](https://github.com/OpenXiangShan/XSAI/pull/182))
  - Add CHI snoop injection and response checking to the VCS testbench on `test-xsaicache` to cover coherency cases such as writeback races ([tl-test-new #107](https://github.com/OpenXiangShan/tl-test-new/pull/107), [tl-test-new #109](https://github.com/OpenXiangShan/tl-test-new/pull/109), [tl-test-new #112](https://github.com/OpenXiangShan/tl-test-new/pull/112))
  - Strengthen matrix and MMIO readback checks in the VCS testbench on `test-xsaicache` ([tl-test-new #111](https://github.com/OpenXiangShan/tl-test-new/pull/111))
  - Add on-demand synthesis timing and area evaluation for the default CUTE matrix profile ([CUTE #74](https://github.com/OpenXiangShan/CUTE/pull/74), [CUTE #85](https://github.com/OpenXiangShan/CUTE/pull/85), [CUTE #87](https://github.com/OpenXiangShan/CUTE/pull/87))

### Infra

- Reference models
  - Add interrupt, exception and instruction-count breakpoint triggers to NEMU ([NEMU #1290](https://github.com/OpenXiangShan/NEMU/pull/1290))
  - Flush NEMU’s decode cache on `MRET` in builds without the H extension so subsequent fetches use the new privilege level’s permissions ([NEMU #1313](https://github.com/OpenXiangShan/NEMU/pull/1313)) (Thanks to [@Aharrypotter](https://github.com/Aharrypotter) for their contribution)
- Simulation and regression
  - Fix a memory leak in GSIM’s FIRRTL parser to reduce memory use when generating simulator code for large designs ([gsim #172](https://github.com/OpenXiangShan/gsim/pull/172))
  - Support formatted FIRRTL assertion messages in GSIM and move failure handling off the common simulation path ([gsim #166](https://github.com/OpenXiangShan/gsim/pull/166))
  - Remove an extra cycle from the GSIM DiffTest reset sequence to keep it in step with DRAMsim3 ([difftest #1060](https://github.com/OpenXiangShan/difftest/pull/1060), [#7075](https://github.com/OpenXiangShan/XiangShan/pull/7075))
  - Use Clang for XSPdb release builds and fix the DiffTest extension’s linking so Python can import it independently ([difftest #1064](https://github.com/OpenXiangShan/difftest/pull/1064), [#7122](https://github.com/OpenXiangShan/XiangShan/pull/7122))
  - Clean up remote simulation processes per checkpoint when a performance regression is canceled or its SSH connection drops ([env-scripts #197](https://github.com/OpenXiangShan/env-scripts/pull/197))
  - Support optional batched reads of FPGA data over local XDMA on the prototyping platform ([minjie-playground #50](https://github.com/OpenXiangShan/minjie-playground/pull/50))

### XS-GEM5

- Feature exploration
  - Add opt-in matrix memory and compute instructions to the single-core, single-threaded Kunminghu V2 full-system model ([XS-GEM5 #1367](https://github.com/OpenXiangShan/GEM5/pull/1367), [XS-GEM5 #1368](https://github.com/OpenXiangShan/GEM5/pull/1368))
  - Add a hard-to-predict conditional branch (H2P) classifier trained on mispredictions of committed branches ([XS-GEM5 #1398](https://github.com/OpenXiangShan/GEM5/pull/1398))
  - Enable the EStride value predictor in the ideal Kunminghu V3 configuration to predict results that follow a stable stride ([XS-GEM5 #1475](https://github.com/OpenXiangShan/GEM5/pull/1475))
- Model alignment and bug fixes
  - Use a 160-entry hybrid compressed ROB with up to 8 instructions per entry by default on single-threaded Kunminghu V3, and enforce the capacity of the 352-entry register mapping buffer (RAB) at rename ([XS-GEM5 #1412](https://github.com/OpenXiangShan/GEM5/pull/1412), [XS-GEM5 #1331](https://github.com/OpenXiangShan/GEM5/pull/1331), [XS-GEM5 #1459](https://github.com/OpenXiangShan/GEM5/pull/1459))
  - Split the first-level data TLB into three 48-entry TLBs for loads, stores and prefetches that share one page-table walker ([XS-GEM5 #1427](https://github.com/OpenXiangShan/GEM5/pull/1427))
  - Coalesce L0 page-table reads for the same cache line, context and translation stage, and skip prefetches for cached page-table lines ([XS-GEM5 #1393](https://github.com/OpenXiangShan/GEM5/pull/1393), [XS-GEM5 #1422](https://github.com/OpenXiangShan/GEM5/pull/1422))
  - Allow eligible L1D prefetches to train the L2 prefetchers and enable L3 stream prefetching with a 960-cache-line lookahead in the Kunminghu V3 model ([XS-GEM5 #1423](https://github.com/OpenXiangShan/GEM5/pull/1423), [XS-GEM5 #1430](https://github.com/OpenXiangShan/GEM5/pull/1430))
  - Train MicroTAGE on actual branch outcomes in the Kunminghu V3 model and prefer empty ways for new entries ([XS-GEM5 #1455](https://github.com/OpenXiangShan/GEM5/pull/1455))
  - Keep SBuffer forwarding data available until the DCache line is readable so subsequent loads see the new value ([XS-GEM5 #1330](https://github.com/OpenXiangShan/GEM5/pull/1330))
  - Keep ownership of dirty lines in L2 on buffered shared-read hits to prevent data loss ([XS-GEM5 #1382](https://github.com/OpenXiangShan/GEM5/pull/1382))
- Debugging and regression
  - Abort simulation at commit for an O3 load with a bad-address response and report its PC and physical address ([XS-GEM5 #1375](https://github.com/OpenXiangShan/GEM5/pull/1375)) (Thanks to our colleagues from Alibaba for their contribution)
  - Run RVWMO memory-ordering litmus tests in the weekly SMT and SpMT regressions and check their outcomes against herd7 ([XS-GEM5 #1359](https://github.com/OpenXiangShan/GEM5/pull/1359))
  - Report per-slice SPEC06 IPC in quick checks for same-repository model PRs targeting `xs-dev`, comparing the proposed merge with a mainline baseline and the PR head with its branch point ([XS-GEM5 #1409](https://github.com/OpenXiangShan/GEM5/pull/1409), [XS-GEM5 #1458](https://github.com/OpenXiangShan/GEM5/pull/1458))

## Performance Evaluation

Processor and SoC configuration

| Parameters           | Options    |
| -------------------- | ---------- |
| Commit | `3c75c53c9` |
| Date | 2026/12/04 |
| L1 ICache | 64 KB |
| L1 DCache | 64 KB |
| L2 Cache | 2 MB |
| L3 Cache | 32 MB |
| LSU | 3ld2st |
| Bus protocol | CHI E.b |
| Memory configuration | DDR4-3200 |

SPEC CPU2006 scores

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

Compiler configuration

| Parameters | GCC16 | XSCC |
| --- | --- | --- |
| Compiler | gcc16 | xscc |
| Optimization level | O3 | O3 |
| Memory library | jemalloc | jemalloc |
| ISA configuration | RVA23-based (vector disabled) | RV64GCB |
| -ffp-contract | Integer: off; floating-point: fast | fast |
| Linker optimization | -flto | -flto |
| Floating-point optimization | -ffast-math (except povray) | -ffast-math |
| -mcpu | - | xiangshan-kunminghu |

The scores in this section are estimates from SimPoint-sampled program segments saved in XiangShan’s checkpoint format. A full SPEC CPU2006 evaluation or a measurement on silicon can yield different results.

## Related Links

- XiangShan technical discussion QQ group: 879550595
- XiangShan technical discussion website: <https://github.com/OpenXiangShan/XiangShan/discussions>
- XiangShan Documentation: <https://docs.xiangshan.cc/>
- XiangShan User Guide: <https://docs.xiangshan.cc/projects/user-guide/>
- XiangShan Design Doc: <https://docs.xiangshan.cc/projects/design/>

Editors: Yanjun Li, Jinhong Zeng, Zechen Yang, Hanle Zhang, Kunlin You, Xin Li, Yiming Yan
