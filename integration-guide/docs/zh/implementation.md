# 5 后端实现 {#sec-5}

本章节主要介绍昆明湖V2R2结合TSMC 7nm的物理设计方法，包括综合、PNR、时序约束等。由于昆明湖V2R2的整体inst数量较多，通常在综合之后达到规模5M以上，且时序路径较为紧张。因此建议将昆明湖V2R2单独harden，且选用H240（或其它高密度）的标准单元库，以达到PPA相对平衡的效果；

## 5.1 工具版本 {#sec-5-1}

**表 5-1  物理实现工具及版本**

| 工具 | 版本 | 备注 |
| --- | --- | --- |
| Genus | 23.14.000-s088 |  |
| Innovus | 23.14.000-s088 |  |
| StarRC | R-2020.09-SP1 |  |
| PrimeTime | R-2020.09-SP1 |  |

## 5.2 规格和参数 {#sec-5-2}

**表 5-2  物理实现参考配置与规格**

| 名称 | 规格 | 备注 |
| --- | --- | --- |
| L1 icache | 64KB |  |
| L1 dcache | 64KB |  |
| L2 dcache | 512KB | 支持1MB L2 |
| 安全模块 | Bitmap cache data 128 × 8 Bytes |  |
| Mbist | W/O |  |

## 5.3 PPA数据 {#sec-5-3}

### 5.3.1 FloorPlan面积 {#sec-5-3-1}

2.1mm2；post-route 利用率：54%； inst-num：6.5M

### 5.3.2 功耗分析（dhrystone@tt0p85v85c） {#sec-5-3-2}

Time-based-power： total-power 1.74w；peak-power 2.31w；

Average-power：1.65w

### 5.3.3 时序分析 {#sec-5-3-3}

2.83GHz @ tt0p85v85c, 3.0GHz @ ff0p935v125c

## 5.4 数据流简要说明 {#sec-5-4}

![图 5-1  处理器数据流与物理布局](figures/fig-5-1.png)

从dispatch 开始，分成几个路径：

-&gt; mem-scheduler -&gt; mem-block -&gt; L2-top

-&gt; int-scheduler -&gt; int-exe -&gt; int-regfile

-&gt; fp-scheduler -&gt; fp-exe -&gt; fp-regfile

BPU -&gt; IFU -&gt; decode -&gt; rename -&gt; dispatch  -&gt; vf-schedule -&gt; vf-exe -&gt; vf-regfile

ptw &lt;-&gt; pmp（安全模块） &lt;-&gt; dtlb/itlb

## 5.5 时序约束 {#sec-5-5}

### 5.5.1 创建时钟部分 {#sec-5-5-1}

![图 5-2  主时钟与派生时钟约束示例](figures/fig-5-2.png)

主时钟从port送入，内部因为L2 data ram的min-period需求，由ICG产生占空比1：3的二分频时钟。

### 5.5.2 时序例外部分 {#sec-5-5-2}

![图 5-3  L2 数据 RAM 多周期路径约束示例](figures/fig-5-3.png)

只有L2 data ram的读出需要mcp 2。

其余部分例如uncertainty、边界约束等参考工艺节点、SOC要求、FP等情况设置。

## 5.6 复位通路 {#sec-5-6}

![图 5-4  CPU 复位通路与子模块物理布局（1）](figures/fig-5-4-1.png)

![图 5-4  CPU 复位通路与子模块物理布局（2）](figures/fig-5-4-2.png)

## 5.7 实现流程简单介绍 {#sec-5-7}

### 5.7.1 综合 {#sec-5-7-1}

配合FloorPlan的def，完成physical-aware的综合环节。uncertainty视情况设置60ps-80ps；

Syn map qor:

![图 5-5  综合映射阶段的 QoR 报告示例](figures/fig-5-5.png)

几点说明：

- 建议选择ulvt-only来完成综合；由于post-pnr会有专门的leakage环节，故在综合阶段保持ulvt的比例100%即可。

- 昆明湖V2R2 有mem2mem的path，这是指令tag-ram到指令data-ram的路径。在综合阶段，由于没有使用useful-skew，这类path会被报出critical-path。

### 5.7.2 FloorPlan {#sec-5-7-2}

昆明湖V2R2的四个sub-blk （Front-end, Back-end, Mem-block, L2top）

各子模块的相对位置见图 5-4 右图。

由于昆明湖V2R2的面积较大且寄存器数量较多，FloorPlan阶段在PG之后，还需要搭建multi-tap结构的clock-tree。这部分时钟结构高度依赖FloorPlan的形状、工艺库中ckbuf/ckinv的选型、signoff时序对clock-transition的要求等。

Tap点的数量分配参考：

**表 5-3  各子模块的时钟树 Tap 点数量**

| 子模块 | Tap 点数量 |
| --- | --- |
| Front-end | 2 |
| Back-end | 6 |
| Mem-block | 3 |
| L2top | 5 |

几点说明：

- tap点的分配只是依照其临近的sub-block的位置而定，并没有强行绑定内部寄存器的行为；

- 选择可使用的最大尺寸buf/inv来构建，选择可使用的最高层金属绕线，以得到相对较小的clock-latency。

- 选择单一尺寸的buf/inv，选择H/V方向balance的方式绕线，已得到各个corner下相对较小的clock-skew。

参考命令：

![图 5-6  多 Tap 时钟树配置命令示例](figures/fig-5-6.png)

![图 5-7  子模块布局与时钟树 Tap 点分布（1）](figures/fig-5-7-1.png)

![图 5-7  子模块布局与时钟树 Tap 点分布（2）](figures/fig-5-7-2.png)

### 5.7.3 PNR {#sec-5-7-3}

建议选择innovus23/25版本完成；时序优化和power优化的策略视情况选择；

几个关键的timing优化参考：

![图 5-8  布局布线阶段的时序优化选项](figures/fig-5-8.png)

post-pnr建议hold-fix之前完成leakage的替换；建议使用xtop完成hold-fix.
