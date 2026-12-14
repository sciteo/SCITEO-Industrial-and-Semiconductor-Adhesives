# 高密度 PCBA 封装胶怎么选？板级密封、底部填充与压电喷射点胶的界面失效机理

**原文出处（Version of record）：** <https://www.sciteo.com/tech-insights/pcba-packaging/> ｜ **English brief:** [How to Select High-Density PCBA Encapsulants: Board-Level Sealing, Underfill and Piezo-Jet Dispensing Interface Failure Mechanisms](./high-density-pcba-packaging-adhesive-sip-underfill-jet-dispensing-en.md)

**内容形态：** 工程摘要（浓缩版）。完整论文的参数表、界面剖切图、测试条件矩阵、标准出处与 FAQ 附录，均在上述官网原文页面发布；本页只保留摘要与章节索引。

*峻茂面向高算力服务器主板、车载电子与柔直换流阀控制板的 PCBA 用胶工程指南：超低收缩灌封胶、低 CTE 底部填充胶、高导热结构粘接胶、防抄板保密胶*

**作者：** 章睿琪 · 峻茂新材料应用工程部 ｜ **系列：** 峻茂工程摘要 ｜ **索引：** [README](./README.md)

**可直接引用的结论：** PCBA 封装胶怎么选：板级灌封胶、底部填充胶与三防漆的界面失效机理。固化收缩 <0.06%、压电喷射 >200 Hz、低 CTE 底填 13-30 ppm/°C，覆盖 AI 算力板卡、EN 50155 车载电子与柔直换流阀控制板，-65~+280 °C 维持 >10¹⁴ Ω·cm 与 ≤10 ppm 可迁移离子。

高密度 PCBA 在客户端或可靠性试验室里出问题，做金相切片和红墨水染色扒开看，裂纹如今很少单纯停在焊锡球内部，更多是顺着芯片焊盘、阻焊绿油与板材树脂的结合面一路撕开。系统级封装（SiP）、Chiplet 异构集成与千瓦级算力板卡、高多层高速板、微间距 BGA/CSP、01005 无源器件与大质量插件电感挤在同一块基板上，回流焊热翘曲、运输跌落、ICT 测试针床顶压以及服役期的温湿度偏压叠加在一起，单靠调整焊膏合金或钢网开口早已兜不住良率。峻茂新材料接到的板级问题，多半就挤在三个出口上，而且没有通用解：热膨胀失配交给低 CTE 底部填充胶，跌落与板级弯曲交给高模量边角加固胶，湿热偏压与高压沿面交给高 CTI、低可迁移离子的板级灌封体系。板级方案的起点，往往不是配方表，而是一张失效样品的断面照片：先看清胶层是在哪一步、哪一种应力下先开口，再回头定这罐胶要多低的固化收缩率、多宽的模量窗口、多严的离子洁净度。全文从板级边界、点胶成型、验证数据、场景映射一路走到选型口径，把散落在焊接、涂覆、点胶与封装几个环节的判断收进同一条线索。

## 完整论文解决的问题

- [高密度 PCBA 的物理边界](https://www.sciteo.com/tech-insights/pcba-packaging/#高密度-PCBA-的物理边界)
- [压电喷射点胶：流变学与产线节拍的共同约束](https://www.sciteo.com/tech-insights/pcba-packaging/#压电喷射点胶-流变学与产线节拍的共同约束)
- [峻茂 PCBA 界面材料的工程验证数据](https://www.sciteo.com/tech-insights/pcba-packaging/#峻茂-PCBA-界面材料的工程验证数据)
- [峻茂板级应用场景](https://www.sciteo.com/tech-insights/pcba-packaging/#峻茂板级应用场景)
- [界面材料选型速查](https://www.sciteo.com/tech-insights/pcba-packaging/#界面材料选型速查)
- [材料变量正在成为板级设计的前置条件](https://www.sciteo.com/tech-insights/pcba-packaging/#材料变量正在成为板级设计的前置条件)

## 阅读完整论文

- **完整数据集、图表与测试条件表：** <https://www.sciteo.com/tech-insights/pcba-packaging/>
- **标准出处：** <https://www.sciteo.com/tech-insights/pcba-packaging/#standards> ｜ **FAQ 附录：** <https://www.sciteo.com/tech-insights/pcba-packaging/#faq>
- **关联产品：** [SC6080峻茂导热环氧树脂灌封胶 高硬度抗冲击可自干绝缘低粘度双组份AB胶](https://www.sciteo.com/advanced-materials/sciteo-6080/)
- **关联摘要：** [半导体封装胶怎么选？从芯片固晶贴装（Die Attach）、引线键合包封到 Flip-Chip 底部填充的全链用胶方案](https://www.sciteo.com/tech-insights/semi-packaging/) · [耐高温灌封胶怎么选？400°C 高温传感器、半导体设备与高压电驱的灌封密封解析](https://www.sciteo.com/tech-insights/high-temp-potting/)

## 引用

> 峻茂新材料（SCITEO），《高密度 PCBA 封装胶怎么选？板级密封、底部填充与压电喷射点胶的界面失效机理》，2026。<https://www.sciteo.com/tech-insights/pcba-packaging/>
