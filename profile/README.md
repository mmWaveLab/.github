# mmWaveLab

mmWaveLab 是一个面向毫米波雷达、FMCW 成像、DCA1000 采集链路和嵌入式感知实验的工程组织。我们把实验装置、采集工具、处理流程和报告沉淀成可复用的开源/内部项目，让新的雷达实验能更快从硬件连线走到可验证的数据结果。

## 我们关注什么

- 毫米波雷达采集：IWR1843、IWR6843AOP、DCA1000 等平台的稳定采集、配置和数据落盘。
- FMCW 与成像实验：二维扫描、CSAR/近场成像、农产品与材料检测等实验流程。
- 工具链自动化：串口 CLI、以太网采集、配置模板、数据整理和一键复现实验。
- 可验证报告：把实验记录、图表、参数、结论和风险点整理成可以追溯的文档。

## 主要仓库

- [`xy-fmcw`](https://github.com/mmWaveLab/xy-fmcw)：XY 扫描与 FMCW 实验相关资料、报告和前端展示。
- [`mmwavelab-dca1000`](https://github.com/mmWaveLab/mmwavelab-dca1000)：DCA1000 采集与雷达控制脚手架。
- [`ti-mmwave-build-tools`](https://github.com/mmWaveLab/ti-mmwave-build-tools)：TI mmWave 工具链、构建与环境辅助。
- [`mmwave`](https://github.com/mmWaveLab/mmwave)：毫米波相关底层实验与代码资料。

## 工作方式

我们更偏向小步、可验证、可复现的工程节奏：先让硬件链路跑通，再把配置、命令、数据结构和分析结论写成别人能继续接手的材料。每个项目尽量保留清楚的入口、实验参数、产物目录和故障排查记录。

## 联系与协作

如果你关注毫米波雷达实验、FMCW 成像、雷达数据采集或嵌入式感知工具链，可以从公开仓库和 Issue 开始交流。
