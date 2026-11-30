# 实验 1 按键输入与数码管显示

在 Lattice Diamond 3.14 中打开 `lab1_keypad.ldf`。工程使用 Lattice Synthesis Engine，顶层为 `lab1_keypad`，目标器件为 STEP-MXO2 V2 核心板上的 `LCMXO2-4000HC-4MG132C`。将核心板插入 STEP-BaseBoard V2.1 后，可测试底板矩阵键。

## 显示与按键

| 输入 | 核心板数码管显示 |
| --- | --- |
| 上电 | `--` |
| 核心板 KEY1 至 KEY4 | `-1` 至 `-4` |
| 底板矩阵 K1 至 K16 | `01` 至 `16` |

矩阵键号由行列决定。ROW1 对应 K1–K4，ROW2 对应 K5–K8，ROW3 对应 K9–K12，ROW4 对应 K13–K16。每行的四个键依次对应 COL1–COL4。

松开按键时保留最后一次显示。长按只产生一次按下事件。同时检测到底板上有多个矩阵键时，保持原显示。同一扫描帧内若有多个新按下的独立键，显示编号最小的独立键。独立键与矩阵键同时确认时，优先显示独立键。

## 电路与消抖

核心板独立键与矩阵列输入均为低有效，各经过两级触发器同步。使用板载 12 MHz 晶振，每 12,000 个周期切换一行。选中的行输出低电平，其他行处于高阻态，列由底板电阻上拉。每行停留 1 ms，扫完四行为 4 ms。消抖从第一次观察到新状态开始，在随后 10 个扫描间隔内确认状态持续一致，稳定窗口为 40 ms。两位数码管有各自的段线，公共阴极保持低电平，段线高电平点亮。

现场修改显示时，编辑 `rtl/lab1_keypad.vhd` 中的 `CORE_LABELS` 或 `MATRIX_LABELS`。例如把底板 K1 对应的首项从 `"01"` 改为 `"A1"`。当前译码支持数字 0–9、`A`、`b`、`C`、`d`、`E`、`F`、横杠、小数点和空格。

## 生成与下载

1. 在 Diamond 的 Process 视图中运行 **Export Files → JEDEC File**。也可以在工程目录中用 Diamond 的 `pnmainc.exe` 执行 `build.tcl`。
2. 生成文件位于 `impl1/lab1_keypad_impl1.jed`。用 Micro USB 连接核心板，在 Diamond Programmer 中扫描 JTAG 链，确认 MachXO2-4000HC 设备。
3. 选用 Flash 配置区的 **Flash Erase, Program, Verify** 操作，加载该 JEDEC 文件并执行编程。
4. 上电后确认显示 `--`，逐一按下核心板和底板的键。确认显示与表格一致，并检查松开后能保持最后一次显示。

## 仿真与实现结果

在 Questa/ModelSim 中将当前目录切换为工程根目录，在 Transcript 窗口执行以下命令。

| 命令 | 验证内容 | 波形 |
| --- | --- | --- |
| `do sim/run.do` | 全部 20 键、扫描顺序、触点抖动、松键保持、长按和多键处理 | `sim/output/keys.wlf` |
| `do sim/run.do true` | 按 12 MHz 板载时序验证独立键和矩阵键的约 40 ms 消抖 | `sim/output/board_timing.wlf` |

两次 Questa 仿真均通过。Diamond 已完成综合、映射、布局布线和 JEDEC 导出。映射使用 203 个 LUT4 和 97 个寄存器，布局布线后的报告频率为 20.924 MHz，满足 12 MHz 约束，建立和保持时序错误均为 0。布局布线报告提示板载晶振所在的 C1 经过通用布线接入主时钟网络。实物下载及按键验收待接板后进行。
