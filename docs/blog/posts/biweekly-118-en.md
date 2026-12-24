---
slug: biweekly-118-en
date: 2026-12-23
categories:
  - Biweekly-en
---

# [XiangShan Biweekly 118] 20261223

Welcome to the XiangShan biweekly column! Through this column, we regularly share XiangShan development progress. This is the 118th issue.

This issue features TraceRTL, which was recently merged into the XiangShan mainline. TraceRTL uses recorded instruction traces to decouple the functional and performance components of a CPU design. Developers can then evaluate the performance impact of a new microarchitectural feature in XiangShan RTL before they finish implementing and verifying all the related functionality.

The frontend extends the branch predictor interface to the fetch target queue in preparation for multiple predicted blocks, while the backend carries interrupt metadata consistently through retirement. Memory and cache changes add L1 DCache ECC recovery and RERI error reporting. XSAI adds block-scaled multiply-accumulate to the default matrix configuration. XS-GEM5 adds a 10-wide Kunminghu V5 exploration configuration and extends its full-system matrix model.

<!-- more -->

## TraceRTL Merged into the XiangShan Mainline

Performance exploration is an important part of XiangShan's infrastructure for agile development. The XiangShan team has built a platform for evaluating performance at different levels of abstraction using the NEMU instruction set simulator, the XS-GEM5 architectural simulator, workload sampling and the GSIM simulator. To capture microarchitectural timing behavior that more closely reflects real silicon, we ultimately need to return to the register-transfer level (RTL) design itself. Traditionally, developers have had to implement and verify all the related functionality before they could evaluate the performance of a new microarchitectural feature in RTL.

The XiangShan team's work on TraceRTL<a id="fnref:1" href="#fn:1"><sup>[1]</sup></a> offers a new approach to this problem. By decoupling the functional and performance components of a CPU design, TraceRTL preserves the accuracy of performance evaluation while relaxing correctness requirements for noncritical functions. Specifically, TraceRTL takes a prerecorded **instruction trace stream** as input. The stream consists of a sequence of records, one for each instruction on the correct path, captured by NEMU or QEMU as it runs the program. Each record stores information that may affect performance, including the PC, instruction encoding, control-flow outcome and target address, exceptions and interrupts, and memory addresses. Replay takes the trace as input and requires no executable image, freeing TraceRTL from dependence on the original source code and runtime peripherals. TraceBridge, the trace conversion technique proposed in the paper, further enables support for workloads from different instruction set architectures (ISAs).

During replay, TraceRTL dynamically injects key information from the trace into the modules that generate performance-critical events. Register renaming, instruction issue, branch prediction, caches, TLBs and prefetchers continue to run in the actual RTL, and the memory model continues to simulate DRAM accesses. The five main areas of change are **execution flow**, **control flow**, **exceptions and interrupts**, **memory accesses** and **data-dependent latency modeling**.

Take execution flow, the most significant of these changes, as an example. TraceRTL takes over part of the instruction datapath in the frontend's instruction fetch unit (IFU). It injects the PCs and instruction encodings supplied by the Trace module into the fetch pipeline and forwards them to the backend, providing the backend pipeline and memory subsystem with the actual instruction stream.

![TraceRTL execution flow showing TraceReader supplying the instruction trace to the instruction fetch unit](./figs/biweekly-118/tracertl.png)

The changes in the other four areas keep branch and jump behavior, exception handling, memory address translation and data-dependent latencies consistent with the trace.

The TraceRTL changes have been merged into the XiangShan mainline. For usage and trace generation instructions, see the [TraceRTL user guide](https://github.com/OpenXiangShan/XiangShan/blob/kunminghu-v3/docs/tracertl/README.md) and [NEMU's `--tracefile` option](https://github.com/OpenXiangShan/NEMU/blob/dev-tracertl-v3/src/monitor/monitor.c#L329). You can also use the following commands to build and run XiangShan in trace-driven mode.

```bash
# Build
export NOOP_HOME=/abs/path/to/XiangShan
make emu-tracertl -j$(nproc) \
  SIM=gsim WITH_DRAMSIM3=1 DRAMSIM3_HOME=/abs/path/to/DRAMsim3

# Run
./build/emu --no-diff --tracertl-file /abs/path/to/trace.zstd
```

We plan to explore two extensions to TraceRTL.

- **Broader workload coverage**. We plan to generate traces and sampled slices for benchmarks from more application domains to cover a wider range of performance evaluation scenarios.
- **Independent trace-driven replay at the module level**. We are exploring how to replay traces on individual performance-sensitive modules, such as the branch prediction unit (BPU) and instruction cache (ICache), to evaluate local design changes more efficiently. This work is underway.

## Recent Developments

### Frontend

- RTL features
  - Extend the BPU-to-FTQ interface to enqueue a group of predicted fetch blocks in consecutive entries, preparing for two-taken prediction while keeping one block as the default ([#6797](https://github.com/OpenXiangShan/XiangShan/pull/6797))

- Bug fixes
  - Hold ICache ECC results while the fetch unit stalls so the result survives after the SRAM output is no longer valid ([#7147](https://github.com/OpenXiangShan/XiangShan/pull/7147))
  - Drop the second block of a paired ICache prefetch on an exception so it cannot issue an access without the exception marker ([#7236](https://github.com/OpenXiangShan/XiangShan/pull/7236))

- Debugging tools
  - Correct return misprediction attribution by distinguishing position errors from target errors according to whether the predicted and actual branch positions match ([#7102](https://github.com/OpenXiangShan/XiangShan/pull/7102))

### Backend

- Bug fixes
  - Carry the selected interrupt metadata through the ROB on Kunminghu V2 and V3 so CSR trap entry and DiffTest use the same interrupt information, including virtual interrupts with ID 0 ([#7124](https://github.com/OpenXiangShan/XiangShan/pull/7124), [#7143](https://github.com/OpenXiangShan/XiangShan/pull/7143))
  - Prevent the instruction that explicitly writes `minstret` from incrementing the counter again when it retires ([#6925](https://github.com/OpenXiangShan/XiangShan/pull/6925))
  - Prevent return instructions that raise illegal- or virtual-instruction exceptions from redirecting to a stale target, and make `DRET` leave `dcsr` unchanged ([#7058](https://github.com/OpenXiangShan/XiangShan/pull/7058), [#7164](https://github.com/OpenXiangShan/XiangShan/pull/7164))
  - Preserve the guest physical address on the first instruction-fetch guest-page fault after a flush on Kunminghu V2 and V3, reconstructing it only in VS Bare mode ([#7181](https://github.com/OpenXiangShan/XiangShan/pull/7181), [#7182](https://github.com/OpenXiangShan/XiangShan/pull/7182))
  - Remove a DiffTest-only signal from ROB retirement control and use compressed-entry exception state to keep retirement behavior consistent with DiffTest enabled or disabled ([#7213](https://github.com/OpenXiangShan/XiangShan/pull/7213))
  - Use the target privilege level and interrupt-enable state to suppress native-trigger breakpoints that would reenter the current trap handler ([#7223](https://github.com/OpenXiangShan/XiangShan/pull/7223))

- Code quality
  - Reorganize ROB enqueue, retirement and redirect recovery around shared bank-level allocation and access logic ([#7073](https://github.com/OpenXiangShan/XiangShan/pull/7073))

### MemBlock and Cache

- RTL features
  - Add ECC correction, local recovery and access replay to the L1 DCache, and report cache and uncacheable access errors through RISC-V RERI error records ([#6821](https://github.com/OpenXiangShan/XiangShan/pull/6821))
  - Rework speculative misses in MissTrack and MissQueue to predict from the full virtual cache-line address and issue speculative requests when the target L2 slice is idle ([#7120](https://github.com/OpenXiangShan/XiangShan/pull/7120), [#7176](https://github.com/OpenXiangShan/XiangShan/pull/7176))
  - Reserve load replay queue capacity at OG1, allocate entries as requests enter the pipeline, and manage free entries with a bitmap ([#7118](https://github.com/OpenXiangShan/XiangShan/pull/7118))
  - Limit MissQueue prefetches by occupancy, prioritize demand requests during allocation and merging, and return prefetch quota when a demand request takes over a prefetch entry ([#7180](https://github.com/OpenXiangShan/XiangShan/pull/7180))
  - Add an optional clean-first tree PLRU policy to OpenLLC that still uses invalid ways first and then prefers clean victims when available ([XSCache #126](https://github.com/OpenXiangShan/XSCache/pull/126))

- Bug fixes
  - Replay younger loads that overlap a store split across a 16-byte boundary when forwarding data is still unavailable ([#6388](https://github.com/OpenXiangShan/XiangShan/pull/6388))
  - Flush in-flight requests and cached state consistently throughout the translation pipeline when the memory protection table configuration changes ([#6468](https://github.com/OpenXiangShan/XiangShan/pull/6468), [#7110](https://github.com/OpenXiangShan/XiangShan/pull/7110))
  - Bring Kunminghu V2 page-fault entry handling and the L1 TLB multiple-hit fix to V3 so stale page-fault results can be refreshed and conflicting entries invalidated ([#6953](https://github.com/OpenXiangShan/XiangShan/pull/6953))
  - Use untagged addresses for translation, exception reporting and segment-memory breakpoint checks on Kunminghu V2, and apply `SFENCE.VMA` using the current virtualization state ([#7140](https://github.com/OpenXiangShan/XiangShan/pull/7140), [#7153](https://github.com/OpenXiangShan/XiangShan/pull/7153))
  - Fix two load replay cases on Kunminghu V2 by retaining ordering checks when the final misaligned split needs replay and suppressing fast replay after a refill error ([#7078](https://github.com/OpenXiangShan/XiangShan/pull/7078), [#7179](https://github.com/OpenXiangShan/XiangShan/pull/7179))
  - Prevent ROB pointer wraparound from rolling back or canceling committed loads that are still queued on Kunminghu V2 ([#7174](https://github.com/OpenXiangShan/XiangShan/pull/7174), [#7183](https://github.com/OpenXiangShan/XiangShan/pull/7183))
  - Route faulting uncacheable vector stores through vector exception handling on Kunminghu V2 to prevent later elements of the same instruction from writing memory incorrectly ([#7141](https://github.com/OpenXiangShan/XiangShan/pull/7141))
  - Fix duplicate atomic execution on Kunminghu V2 and V3 by preventing a refill from triggering replay after it has entered the processing pipeline ([#7169](https://github.com/OpenXiangShan/XiangShan/pull/7169), [#7197](https://github.com/OpenXiangShan/XiangShan/pull/7197))
  - Prevent requests that need write permission from merging into L2 prefetch entries that requested only read permission. The fix is integrated into Kunminghu V2 and V3 ([#7145](https://github.com/OpenXiangShan/XiangShan/pull/7145), [XSCache #98](https://github.com/OpenXiangShan/XSCache/pull/98), [#7206](https://github.com/OpenXiangShan/XiangShan/pull/7206))
  - Report newly detected L2 tag SRAM ECC errors during full-cache flushes on Kunminghu V2 ([CoupledL2 #539](https://github.com/OpenXiangShan/CoupledL2/pull/539))
  - Validate AXI IDs, QoS and region fields, and outstanding-transaction capacity at OpenNCB elaboration to prevent truncated parameters and out-of-range capacity ([OpenNCB #24](https://github.com/OpenXiangShan/OpenNCB/pull/24), [OpenNCB #25](https://github.com/OpenXiangShan/OpenNCB/pull/25), [OpenNCB #26](https://github.com/OpenXiangShan/OpenNCB/pull/26), [OpenNCB #29](https://github.com/OpenXiangShan/OpenNCB/pull/29))
  - Complete OpenNCB CHI link deactivation only after receive credits have drained, and handle REQ and DAT credit returns separately from transactions ([OpenNCB #27](https://github.com/OpenXiangShan/OpenNCB/pull/27), [OpenNCB #28](https://github.com/OpenXiangShan/OpenNCB/pull/28), [OpenNCB #30](https://github.com/OpenXiangShan/OpenNCB/pull/30), [OpenNCB #31](https://github.com/OpenXiangShan/OpenNCB/pull/31), [OpenNCB #32](https://github.com/OpenXiangShan/OpenNCB/pull/32), [OpenNCB #33](https://github.com/OpenXiangShan/OpenNCB/pull/33), [OpenNCB #34](https://github.com/OpenXiangShan/OpenNCB/pull/34))

- Oceanus development branch
  - Move L2 replacement decisions into a dedicated engine, adjust the bank mapping of replacement state, and preserve DRRIP reuse information on request hits ([XSCache #129](https://github.com/OpenXiangShan/XSCache/pull/129), [XSCache #131](https://github.com/OpenXiangShan/XSCache/pull/131), [XSCache #133](https://github.com/OpenXiangShan/XSCache/pull/133))
  - Allow eviction writebacks to retry when admission is blocked and keep transaction entries reserved for downstream snoops available ([XSCache #120](https://github.com/OpenXiangShan/XSCache/pull/120), [XSCache #130](https://github.com/OpenXiangShan/XSCache/pull/130))
  - Precompute transaction-entry allocation choices and start directory and data-array reads early when arbitration slots are idle ([XSCache #127](https://github.com/OpenXiangShan/XSCache/pull/127), [XSCache #134](https://github.com/OpenXiangShan/XSCache/pull/134))

### XSAI

- RTL features
  - Add 5 block-scaled matrix multiply-accumulate operations to the default configuration, covering NVFP4, MXFP4, MXINT4 and both MXFP8 formats, with separate scale transfers and DiffTest checking. Programs using the old whole-register transfer encodings must be reassembled ([CUTE #103](https://github.com/OpenXiangShan/CUTE/pull/103), [rocket-chip #48](https://github.com/OpenXiangShan/rocket-chip/pull/48), [NEMU #1340](https://github.com/OpenXiangShan/NEMU/pull/1340), [NEMU #1363](https://github.com/OpenXiangShan/NEMU/pull/1363), [difftest #1084](https://github.com/OpenXiangShan/difftest/pull/1084), [XSAI #205](https://github.com/OpenXiangShan/XSAI/pull/205))
  - Use an XOR-banked SRAM layout for TR matrix registers so regular and transposed memory beats map directly to the SRAM banks ([CUTE #73](https://github.com/OpenXiangShan/CUTE/pull/73), [difftest #1066](https://github.com/OpenXiangShan/difftest/pull/1066), [XSAI #195](https://github.com/OpenXiangShan/XSAI/pull/195))
  - Expand the CUTE issue window to 16 entries and simplify issue selection to allow more overlap between memory operations and compute ([CUTE #99](https://github.com/OpenXiangShan/CUTE/pull/99))
  - Add lookahead prefetching for pending matrix A operand loads in XSAICache and cancel queued prefetches when the matching demand read arrives ([XSAICache #26](https://github.com/OpenXiangShan/XSAICache/pull/26))

- Bug fixes
  - Track TR and ACC dependencies separately and let a later instruction overwrite a source register once the matrix multiply-accumulate operation has read it for the last time ([CUTE #95](https://github.com/OpenXiangShan/CUTE/pull/95))
  - Align the unscaled floating-point matrix multiply-accumulate reference model with FPEv3 by retaining wider partial sums until normalization ([difftest #1075](https://github.com/OpenXiangShan/difftest/pull/1075), [XSAI #201](https://github.com/OpenXiangShan/XSAI/pull/201))
  - Defer a CHI snoop while an upstream probe for the same line is pending so the same client does not receive a duplicate probe ([XSAICache #27](https://github.com/OpenXiangShan/XSAICache/pull/27))
  - Sync Kunminghu V2 bug fixes ([XSAICache #28](https://github.com/OpenXiangShan/XSAICache/pull/28))

- PPA optimizations
  - Rebalance the scaled FP4 alignment and reduction stages in FPEv3 to ease critical-path timing pressure in the array ([CUTEFPE #10](https://github.com/OpenXiangShan/CUTEFPE/pull/10))

- Verification and evaluation tools
  - Reuse the matrix array’s reduction PE definition to reduce repeated Chisel elaboration and the generated FIR size ([CUTEFPE #9](https://github.com/OpenXiangShan/CUTEFPE/pull/9), [CUTE #91](https://github.com/OpenXiangShan/CUTE/pull/91))
  - Package the matrix multiply-accumulate verification worker and make XSAI Nightly fail when a checkpoint workload fails ([XSAI #198](https://github.com/OpenXiangShan/XSAI/pull/198))
  - Run CUTE test workloads in parallel and stream build and run output into the job log ([CUTE #96](https://github.com/OpenXiangShan/CUTE/pull/96), [CUTE #101](https://github.com/OpenXiangShan/CUTE/pull/101))
  - Integrate optional xsai-blas and standalone ggml-xsai build entry points, with PP256 validation under Linux and a separate bare-metal replay flow ([xsai-env #9](https://github.com/OpenXiangShan/xsai-env/pull/9))

### Infra

- Simulation and regression
  - Add an optional TraceRTL simulation mode that drives fetch, execution outcomes and memory addresses from instruction traces and checks them at ROB retirement ([#6774](https://github.com/OpenXiangShan/XiangShan/pull/6774), [#7199](https://github.com/OpenXiangShan/XiangShan/pull/7199))
  - Integrate optional MCSim and YuQuan external memory backends into XiangShan simulation so tests can select a memory model ([#6807](https://github.com/OpenXiangShan/XiangShan/pull/6807), [difftest #997](https://github.com/OpenXiangShan/difftest/pull/997))
  - Enable ChiselDB in GSIM by generating and linking helpers for table writes and tagged tracing ([Utility #168](https://github.com/OpenXiangShan/Utility/pull/168), [difftest #1068](https://github.com/OpenXiangShan/difftest/pull/1068), [#7154](https://github.com/OpenXiangShan/XiangShan/pull/7154))
  - Generate simulation RTC pulses with clock gating to correct the timer rate under GSIM ([#6872](https://github.com/OpenXiangShan/XiangShan/pull/6872))
  - Lower dynamically indexed writes to split arrays in GSIM into guarded element writes while preserving assignment order ([gsim #149](https://github.com/OpenXiangShan/gsim/pull/149))
  - Unify sign extension in GSIM and correct code generation for signed high-bit extraction, padding and mixed-width subtraction ([gsim #178](https://github.com/OpenXiangShan/gsim/pull/178))
  - Add transparent huge page support for the GSIM code generator and, separately, for simulator text segments ([gsim #182](https://github.com/OpenXiangShan/gsim/pull/182), [gsim #191](https://github.com/OpenXiangShan/gsim/pull/191))
  - GSIM supports array inputs and outputs on external modules by flattening them at the simulation interface ([gsim #188](https://github.com/OpenXiangShan/gsim/pull/188))
  - Restore interprocessor interrupt state and the timer before releasing the multicore checkpoint restore barrier, and start SPEC profiling after workload setup ([LibCheckpoint #28](https://github.com/OpenXiangShan/LibCheckpoint/pull/28), [workload-builder #88](https://github.com/OpenXiangShan/workload-builder/pull/88))

- Reference models
  - NEMU adds configurable RISC-V Zicfiss shadow-stack support, and DiffTest can synchronize the shadow-stack pointer ([NEMU #1211](https://github.com/OpenXiangShan/NEMU/pull/1211), [difftest #1063](https://github.com/OpenXiangShan/difftest/pull/1063))
  - Mark vector state Dirty in NEMU when a vector load traps with nonzero `vstart`, matching XiangShan hardware behavior ([NEMU #1301](https://github.com/OpenXiangShan/NEMU/pull/1301))
  - Run NEMU performance tests in parallel by target and include standalone FastREF throughput in the combined report ([NEMU #1348](https://github.com/OpenXiangShan/NEMU/pull/1348))

- Debugging and prototyping
  - Update XSPdb for the new xspcomm runtime and fix an error when continuing execution from the first interactive prompt ([#7149](https://github.com/OpenXiangShan/XiangShan/pull/7149), [#7150](https://github.com/OpenXiangShan/XiangShan/pull/7150), [#7171](https://github.com/OpenXiangShan/XiangShan/pull/7171))
  - Move UVHS FPGA GBus return traffic to double-buffered URAM DMA and use Z16 compression to reduce transferred data ([env-scripts #202](https://github.com/OpenXiangShan/env-scripts/pull/202), [difftest #1078](https://github.com/OpenXiangShan/difftest/pull/1078))

### XS-GEM5

- New feature exploration
  - Add a 10-wide Kunminghu V5 exploration configuration with a dedicated scheduler and a larger out-of-order window ([XS-GEM5 #1535](https://github.com/OpenXiangShan/GEM5/pull/1535))
  - Extend the single-core, single-threaded Kunminghu V2 full-system matrix model with the CUTE backend, matrix memory translation and replay, asynchronous NEMU checking and operator regressions ([XS-GEM5 #1369](https://github.com/OpenXiangShan/GEM5/pull/1369), [XS-GEM5 #1370](https://github.com/OpenXiangShan/GEM5/pull/1370), [XS-GEM5 #1371](https://github.com/OpenXiangShan/GEM5/pull/1371), [XS-GEM5 #1366](https://github.com/OpenXiangShan/GEM5/pull/1366), [XS-GEM5 #1373](https://github.com/OpenXiangShan/GEM5/pull/1373))
  - Add opt-in fetch-directed instruction prefetching (FDIP), using the FTQ to supply prefetch targets in execution and trace-driven modes ([XS-GEM5 #1490](https://github.com/OpenXiangShan/GEM5/pull/1490), [XS-GEM5 #1502](https://github.com/OpenXiangShan/GEM5/pull/1502))
  - Allow selected vector configuration instructions and read-only accesses to `vl` and `vlenb` to execute out of order in O3, and suppress bypass wakeups from squashed instructions ([XS-GEM5 #1406](https://github.com/OpenXiangShan/GEM5/pull/1406), [XS-GEM5 #1553](https://github.com/OpenXiangShan/GEM5/pull/1553), [XS-GEM5 #1478](https://github.com/OpenXiangShan/GEM5/pull/1478))

- Model alignment and fixes
  - Limit demand fetches to the predicted 8-byte banks and current page, retaining the first halfword of an instruction that spans fetch blocks ([XS-GEM5 #1436](https://github.com/OpenXiangShan/GEM5/pull/1436))
  - Preserve instruction lengths and memory offsets in metadata-only traces and skip unrecorded memory operations in TraceRTL mode ([XS-GEM5 #1444](https://github.com/OpenXiangShan/GEM5/pull/1444), [XS-GEM5 #1500](https://github.com/OpenXiangShan/GEM5/pull/1500))
  - Use hardware thread IDs to distinguish entries in shared branch predictor tables and remove ASID from address-and-history indexing ([XS-GEM5 #1508](https://github.com/OpenXiangShan/GEM5/pull/1508))
  - Route O3 L1D hardware prefetches through the MainPipe model for pipeline-based duplicate filtering and miss allocation ([XS-GEM5 #1351](https://github.com/OpenXiangShan/GEM5/pull/1351))
  - Correct coherent writes and SMT ordering in the Kunminghu V3 Ruby/CHI model by updating DiffTest reference memory at the coherent write and tracking per-thread atomic reservations ([XS-GEM5 #1419](https://github.com/OpenXiangShan/GEM5/pull/1419))
  - Fix L1D refill replacement and merging by searching other ways when a victim is busy and blocking StoreBuffer writes from merging into load-origin MSHRs ([XS-GEM5 #1537](https://github.com/OpenXiangShan/GEM5/pull/1537), [XS-GEM5 #1542](https://github.com/OpenXiangShan/GEM5/pull/1542))
  - Use the configured replacement policy to select every L1 TLB refill way so cold fills also update replacement state as in RTL ([XS-GEM5 #1497](https://github.com/OpenXiangShan/GEM5/pull/1497), [XS-GEM5 #1545](https://github.com/OpenXiangShan/GEM5/pull/1545))

- Debugging and regression
  - Export structured statistics for trace measurement regions and report host simulation throughput for mainline alignment runs ([XS-GEM5 #1443](https://github.com/OpenXiangShan/GEM5/pull/1443), [XS-GEM5 #1480](https://github.com/OpenXiangShan/GEM5/pull/1480))
  - Compare SPEC06 0.3c scores between a PR and its merge base, and chart per-workload IPC changes in Quick Check ([XS-GEM5 #1528](https://github.com/OpenXiangShan/GEM5/pull/1528), [XS-GEM5 #1558](https://github.com/OpenXiangShan/GEM5/pull/1558))

## Performance Evaluation

Processor and SoC configuration

| Parameters           | Options    |
| -------------------- | ---------- |
| Commit | `03e7d62e9` |
| Date | 2026/12/18 |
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

---

<a id="fn:1" href="#fnref:1">[1]</a> Zifei Zhang, Yinan Xu, Sa Wang, Dan Tang, Yungang Bao. [*TraceRTL: Agile Performance Evaluation for Microarchitecture Exploration*](https://ieeexplore.ieee.org/document/11408626). HPCA 2026.
