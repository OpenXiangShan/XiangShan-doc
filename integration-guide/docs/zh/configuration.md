# 3 配置与代码生成 {#sec-3}

本章说明如何根据 SoC 集成需求选择昆明湖 V2 的可配置特性，并生成对应的 RTL。配置项可能影响缓存、中断、总线协议、时钟跨域、复位、调试及顶层接口；因此应先确定用户需求和 SoC 连接方案，再修改 YAML。

## 3.1 YAML 配置说明 {#sec-3-1}

昆明湖 V2 支持通过 YAML 配置文件选择或覆盖部分功能参数。YAML 配置用于 RTL 生成，不是运行时寄存器设置。基础配置由 Scala 配置类决定，YAML 仅覆盖解析器支持的字段；未填写的字段沿用当前基础配置。YAML 中的 Config 会重新选择基础配置，再应用其余字段。

下表按功能列出配置项、默认值、可选值和使用注意事项。默认值取自昆明湖 V2 源码中的 Default.yml（src/main/resources/config/Default.yml）。PmemRanges 和 PMAConfigs 的地址配置一般都会根据SOC需求来修改，不再单独列出默认值，也可直接查阅Default.yml文件。类别为 YAML 对象名时，配置项列仅列出子键，例如 L2CacheConfig 下的 size。

**表 3-1  YAML 配置项及默认值**

| 类别 | 配置项 | 默认值 | 配置项说明 | 备注 |
| --- | --- | --- | --- | --- |
| 内存与属性 | PmemRanges | - | DDR 地址区间列表，每项含 lower 和 upper，含下界、不含上界。 | 启用 KeyID 时，覆盖各 KeyID 对应的地址区间。 |
| 内存与属性 | PMAConfigs | - | 每项用 base_addr 和匹配模式 a 指定地址区域。r、w、x 分别控制读、写、执行权限，true 表示允许，false 表示禁止，未填写时默认为 false。atomic 表示支持原子操作，c 表示可缓存。 | 先设全区无权限，再配置各区权限。RTL 处理 KeyID。 |
| 处理器 | HartIDBits | 6 | Hart ID 位宽，取正整数 n。 | 编号范围为 0 至 2ⁿ−1，需覆盖最大 Hart ID。 |
| 处理器 | EnableColdReset | false | 是否启用冷复位。启用后，普通复位保留 BEU 及其中断缓冲器的状态。<br>true：启用。false：不启用。 | 启用后接口增加cold_reset。 |
| 处理器 | EnableResetMtvec | false | 是否启用复位时的 mtvec 初值输入。<br><br>true：启用。<br>false：不启用。 | 启用后，生成 io_riscv_rst_mtvec 输入接口，由 SoC 提供机器模式异常及中断处理入口的初始配置。 |
| CHI | CHIIssue | E.b | 协议版本可选 B、C、E.b。 | 应于SOC互联网络保持一致 |
| CHI | CHIAddrWidth | 48 | CHI 接口的地址位宽，单位为 bit。 | 应与 SoC 一致性互连网络的地址位宽配置匹配。 |
| CHI | EnableCHINS | false | 是否启用CHI 非安全访问标识。<br><br>true：启用。<br>false：不启用。 | 用于区分安全与非安全访问。 |
| CHI | EnableCHIAsyncBridge | true | 是否启用CHI 异步桥。<br><br>true：启用。<br>false：不启用。 | 关闭时需保证同步对接。 |
| CHI | CHIQoS | 14 | CHI 请求的 QoS 值，取 0 至 14 的整数。 | 与 SoC 互连的服务质量策略匹配。 |
| L2Cache<br>Config | size | 1 MB | 缓存总容量，支持以 KB 或 MB 为单位配置。以 KB 为单位时仅支持整数，以 MB 为单位时支持整数或小数。 | 如 512 KB、1 MB。 |
| L2Cache<br>Config | ways | 8 | 组相联路数，取正整数。 | 每个 bank 的组数见表后说明。 |
| L2Cache<br>Config | inclusive | true | 是否采用 L2 包含式缓存策略。<br>true：启用。<br>false：不支持。 | 设为 false 将触发参数检查。 |
| L2Cache<br>Config | banks | 4 | 分组存储体（bank）数量，取正整数。 |  |
| L2Cache<br>Config | tp | true | 是否启用L2 时序预取器（TP）。<br><br>true：启用。<br>false：不启用。 | L2 直连 NoC 且无 L3 时设为 false。 |
| L2Cache<br>Config | enableFlush | false | 是否启用L2 缓存清空功能。<br>true：启用。<br>false：不启用。 | 单核关断时设为 true，并关闭 WFIResume。 |
| L3Cache<br>Config | size | 16 MB | 缓存总容量。 | 无效选项。<br>XSNoCTopConfig 和 XSNoCDiffTopConfig 下本组不生效（修改该值不影响生成结果） |
| L3Cache<br>Config | ways | 16 | 组相联路数，取正整数。 | 无效选项。<br>XSNoCTopConfig 和 XSNoCDiffTopConfig 下本组不生效（修改该值不影响生成结果） |
| L3Cache<br>Config | inclusive | false | 是否启用L3 包含式缓存策略。<br>true：启用。<br>false：不启用。 | 无效选项。<br>XSNoCTopConfig 和 XSNoCDiffTopConfig 下本组不生效（修改该值不影响生成结果） |
| L3Cache<br>Config | banks | 4 | 分组存储体（bank）数量，取正整数。 | 无效选项。<br>XSNoCTopConfig 和 XSNoCDiffTopConfig 下本组不生效（修改该值不影响生成结果） |
| 调试接口 | DebugAttachProtocals | [JTAG] | 调试协议列表。可填 JTAG、DMI、CJTAG、APB。 | 可用组合取决于调试顶层引出的接口。 |
| 调试接口 | SeperateDM | false | 是否启用独立调试模块模式。<br>true：启用。<br>false：不启用。 | 无效选项。<br>当前 XSNoCTop 不使用此选项，修改该值不影响生成结果。 |
| Debug<br>Module<br>Params | nAbstractDataWords | 2 | Abstract Command 用到的数据寄存器组的深度 | 每个寄存器 32 位。RV64 通常配置 2 个。 |
| Debug<br>Module<br>Params | maxSupportedSBAccess | 64 | SBA 支持的单次最大访问数据位宽，单位为 bit。 | 当进行 64 bit 写访问时，256 bit 数据总线中只有对应的 8 个字节有效，由 WSTRB 指示 |
| Debug<br>Module<br>Params | hasBusMaster | true | Debug Module 自身是否会作为总线 Master<br>true：启用。<br>false：不启用。 | 使用 SBA 时开启。 |
| Debug<br>Module<br>Params | baseAddress | 0x38020000 | Debug Module 的寄存器空间起始地址 | 固定 mask 为 0xFFF。 |
| Debug<br>Module<br>Params | nScratch | 2 | Debug Module 提供的 scratch 寄存器数量 | 与 Hart 和调试 ROM 实现匹配。 |
| Debug<br>Module<br>Params | crossingHasSafeReset | false | 当 Debug Module 其跨时钟域接口间使用异步桥时，是否生成 safe 逻辑。<br>true：启用。<br>false：不启用。 | 核对两端复位顺序。 |
| Debug<br>Module<br>Params | hasHartResets | true | Debug Module 是否会输出 hart 的 reset 请求。<br>true：启用。<br>false：不启用。 | 需连接复位请求和状态反馈。 |
| 单独总线 | SeperateBus | NONE | 单独总线协议。NONE：不启用。AXI：AXI4。TL：TileLink。 | 键名按 YAML 原拼写填写。 |
| 单独总线 | SeperateBusRanges | base:<br>0x38020000<br>mask: 0xFFF | 单独总线地址范围配置，每项含 base 和 mask。 | 仅 AXI 或 TL 模式使用（当 SeperateBus 不为 NONE 时才有意义）。 |
| 单独总线 | EnableSeperateBusAsyncBridge | true | 是否启用单独总线异步桥。<br>true：启用。<br>false：不启用。 | 无效配置。<br>当前 YAML 解析器不读取此项。修改该值不会改变异步桥配置。 |
| 定时器 | UsePrivateClint | false | 是否启用每核私有定时器（CLINT）。<br>true：启用。<br>false：不启用。 | 启用时，SeperateBus 须选 AXI 或 TL；不启用时使用 SoC 定时器。 |
| 定时器 | TIMERRange | base:<br>0x38000000<br>mask: 0xFFFF | 定时器寄存器地址段，填写 base 和 mask。 | 私有定时器使用该基址。外部定时器地址由 SoC 规划。 |
| 核内寄存器 | BEURange | base:<br>0x38010000<br>mask: 0xFFF | 总线错误单元寄存器地址段，填写 base 和 mask。 | 核内使用。 |
| 核内寄存器 | EnableDCacheCtrl | true | 是否启用DCache 控制寄存器。<br>true：启用。<br>false：不启用。 | 核内 L1 DCache 控制寄存器地址段 |
| 核内寄存器 | DCacheCtrlRange | base:<br>0x38022000<br>mask: 0x7F | DCache 控制寄存器地址段，填写 base 和 mask。 | 启用对应控制寄存器时使用。 |
| 核内寄存器 | EnableICacheCtrl | true | 是否启用ICache 控制寄存器。<br>true：启用。<br>false：不启用。 | 核内 L1 ICache 控制寄存器地址段 |
| 核内寄存器 | ICacheCtrlRange | base:<br>0x38022080<br>mask: 0x7F | ICache 控制寄存器地址段，填写 base 和 mask。 | 启用对应控制寄存器时使用。 |
| 中断接口 | IMSICBusType | AXI | IMSIC 与 SoC 总线的连接方式类型。<br>可选 AXI / TL / NONE（直接连 MSITransBundle） | NONE 仍可传递 MSI，只是非总线协议。 |
| IMSIC<br>Params | imsicIntSrcWidth | 8 | IMSIC 中断源数量的对数 | 默认 2^8 = 256 个中断源 |
| IMSIC<br>Params | mAddr | 0x3a800000 | M 态中断文件基地址，按 4 KB 对齐。 | 需满足多 Hart 窗口对齐要求。 |
| IMSIC<br>Params | sgAddr | 0x3b000000 | S/VS 态中断文件基地址，按 4 KB 对齐。 | 按 Hart 数和 VS 文件数量预留空间。 |
| IMSIC<br>Params | geilen | 5 | 每个 Hart 的 VS 中断文件数量，取整数。 | 与虚拟化配置和地址布局匹配。 |
| IMSIC<br>Params | vgeinWidth | 6 | VS interrupt file 的位宽 | 最大支持63个vs interrupt file，因此该取值最大6，用户可不做修改。 |
| IMSIC<br>Params | iselectWidth | 12 | memory map 4KB 对齐，log2(4096) = 12 | 中断文件窗口固定为 4 KB，用户可不做修改。 |
| IMSIC<br>Params | EnableImsicAsyncBridge | true | 是否启用IMSIC 总线异步桥。<br>true：启用。<br>false：不启用。 |  |
| IMSIC<br>Params | HasTEEIMSIC | false | 是否启用TEE IMSIC。<br>true：启用。<br>false：不启用。 |  |
| 低功耗 | WFIResume | true | 是否启用WFI 超时自动唤醒。<br>true：启用。<br>false：不启用。 | 单核关断时设为 false。停钟后不能依靠此计数器唤醒。<br>enableFlush 设置为 true 才有意义 |
| 低功耗 | WFIClockGate | false | 是否启用WFI 状态下的时钟门控。<br>true：启用。<br>false：不启用。 | 须保留可用的唤醒路径。 |
| 低功耗 | EnablePowerDown | false | 是否启用单核关断控制逻辑。<br>true：启用。<br>false：不启用。 | 启用时，设置 L2CacheConfig 下的 enableFlush 为 true，WFIResume 为 false。 |
| CVM<br>Params | MEMENCRange | base:<br>0x38030000<br>mask: 0xFFF | 内存加密寄存器地址段，填写 base 和 mask。 | 仅HasMEMencryption为true时使用。 |
| CVM<br>Params | KeyIDBits | 0 | 密钥 ID 位宽 |  |
| CVM<br>Params | MemencPipes | 4 | MemencPipe 的数量 | 例如 2、4、8。 |
| CVM<br>Params | HasMEMencryption | false | 是否启用内存加密功能。<br>true：启用。<br>false：不启用。 | 开启时 KeyIDBits 必须大于 0。 |
| CVM<br>Params | HasDelayNoencryption | false | 是否启用仅模拟加密延迟的测试模式。<br>true：启用。<br>false：不启用。 | 仅供测试，正常使用时保持 false。 |
| Bitmap检查 | EnableBitmapCheck | true | 是否启用Bitmap Check功能。<br>true：启用。<br>false：不启用。 |  |
| Bitmap检查 | EnableBitmapCheckDefault | false | 是否在复位后默认启用Bitmap Check。<br>true：启用。<br>false：不启用。 | 仅供测试，正常使用时保持 false。 |
| DFT | EnableDFX | true | 是否启用DFT / MBIST 相关逻辑<br>true：启用。<br>false：不启用。 |  |
| DFT | EnableSramCtl | false | 是否启用SRAM 控制总线。<br>true：启用。<br>false：不启用。 | 与 SRAM 宏和测试方案匹配。 |
| RTL 生成 | XSTopPrefix | "" | 生成 verilog 时，为模块名前添加前缀 | 空字符串表示不添加前缀。 |

说明：对 MMIO  base/mask 地址窗口，须满足 (base &amp; mask) = 0，命中条件是 (A &amp; ~mask) = base。mask 中为 1 的位不参与比较。

当 mask = 2ⁿ − 1 且 base 按 2ⁿ 字节对齐时，范围为 [base, base + mask]，大小为 mask + 1 字节。例如 base=0x38010000、mask=0xFFF 对应 0x38010000 至 0x38010FFF，共 4 KiB。其他掩码按位匹配，可能表示非连续地址集合。

## 3.2 RTL 生成方法 {#sec-3-2}

使用昆明湖 V2 的 Chisel 源码生成 CPU 子系统 RTL 时，请切换到 kunminghu-v2 分支或检出交付版本对应的提交，初始化子模块后，在工程根目录选择以下一种方式生成 RTL。

使用默认配置：指定 XSNoCTopConfig 作为基础配置。此命令不会自动加载[第 3.1 节](configuration.md#sec-3-1)所列的 Default.yml。

~~~bash
make verilog CONFIG=XSNoCTopConfig
~~~

使用自定义配置：通过 YAML_CONFIG 指定项目配置文件。请将 /path/to/project.yml 替换为实际文件路径。

~~~bash
make verilog CONFIG=XSNoCTopConfig YAML_CONFIG=/path/to/project.yml
~~~

注意事项：本指南对应的集成顶层为 XSNoCTop。YAML 中的 Config 字段会覆盖命令行指定的基础配置

生成的 RTL 位于 build/rtl/ 目录。请根据 XSTopPrefix 确认 XSTop 的模块名，按[第 3.3 节](configuration.md#sec-3-3)核对接口，并记录源码提交号、子模块版本、配置文件及生成命令。

## 3.3 生成后配置与集成核对 {#sec-3-3}

生成 RTL 后，应核对实际顶层接口、CHI Issue/地址位宽、sepbus/MSI 协议、Hart ID 与 MSI 地址、CRG/复位、私有 timer、调试路径及 SRAM 清单。关闭异步桥时，必须重新确认时钟关系和 CDC 约束，不能沿用异步连接假设。SRAM 组织、接口清单和时序约束应与同一 RTL/config 版本绑定。
