# 半导体级导电银胶选型：粘接力、体积电阻率与导热协同，及树脂渗出、空洞与银迁移防控

**原文出处（Version of record）：** <https://www.sciteo.com/tech-insights/die-conductive-silver-adhesive/> ｜ **English brief:** [Semiconductor-Grade Die-Attach Conductive Silver Adhesive: Adhesion, Volume Resistivity and Thermal Conduction Trade-Offs, Plus Resin Bleed-Out, Void and Silver-Migration Control](./die-attach-conductive-silver-adhesive-resistivity-thermal-sintering-en.md)

**内容形态：** 工程摘要（浓缩版）。完整论文的参数表、界面剖切图、测试条件矩阵、标准出处与 FAQ 附录，均在上述官网原文页面发布；本页只保留摘要与章节索引。

*峻茂工程笔记：从银粉级配与渗流阈值出发，讲清粘接、导电、导热与离子纯度之间的取舍，覆盖芯片固晶、晶振贴装、印刷与车规功率模块的量产工艺*

**作者：** 章睿琪 · 峻茂新材料应用工程部 ｜ **系列：** 峻茂工程摘要 ｜ **索引：** [README](./README.md)

**可直接引用的结论：** 固晶导电银胶选型看四组数据：体积电阻率 3×10⁻⁵ Ω·cm、导热 5-60 W/m·K（烧结银 280）、镀金面剪切强度 19 MPa、可迁移离子低于 10 ppm。本文拆解粘接、导电与导热的取舍，并给出树脂渗出、界面空洞与银迁移三类量产缺陷的成因、排查顺序与对策，覆盖石英晶振、丝网印刷与车规模块量产。

回流焊锡膏在精密微组装里的工艺边界这两年越来越明显。焊盘节距压到 0.65 mm 以下时，锡膏印刷容易连桥、产生锡珠，细小焊点下的空洞率也很难压住；而像石英晶振、MEMS 传感器、光模块激光器、CMOS 图像传感器以及薄膜电容这类热敏元器件，本身就承受不了 230°C 以上的无铅回流焊峰值温度，根本没法进回流炉。导电银胶（ECA，Electrically Conductive Adhesive）在封装产线上常被直接叫作导电胶、固晶银胶或芯片粘接胶，凭借无铅环保、中低温固化、点胶图形灵活以及抗热疲劳柔顺性，补上了焊料留下的工艺空白，在半导体芯片固晶（Die Attach）、SMD 晶振贴装、光通信组件、传感器封装与功率器件互连中承担核心导电与固定职能。

## 完整论文解决的问题

- [峻茂导电银胶的半导体应用场景](https://www.sciteo.com/tech-insights/die-conductive-silver-adhesive/#峻茂导电银胶的半导体应用场景)
- [四大核心参数的底层逻辑](https://www.sciteo.com/tech-insights/die-conductive-silver-adhesive/#四大核心参数的底层逻辑)
- [先进封装工艺中的工程排查](https://www.sciteo.com/tech-insights/die-conductive-silver-adhesive/#先进封装工艺中的工程排查)
- [导电互连的下一程](https://www.sciteo.com/tech-insights/die-conductive-silver-adhesive/#导电互连的下一程)
- [固晶导电银胶选型速查](https://www.sciteo.com/tech-insights/die-conductive-silver-adhesive/#固晶导电银胶选型速查)
- [工程余量取舍](https://www.sciteo.com/tech-insights/die-conductive-silver-adhesive/#工程余量取舍)

## 阅读完整论文

- **完整数据集、图表与测试条件表：** <https://www.sciteo.com/tech-insights/die-conductive-silver-adhesive/>
- **标准出处：** <https://www.sciteo.com/tech-insights/die-conductive-silver-adhesive/#standards> ｜ **FAQ 附录：** <https://www.sciteo.com/tech-insights/die-conductive-silver-adhesive/#faq>
- **关联产品：** [SC6616峻茂芯片级导电银胶 高Tg低电阻率高强度粘接低离子环氧树脂银胶](https://www.sciteo.com/advanced-materials/sciteo-6616/)
- **关联摘要：** [半导体封装胶怎么选？从芯片固晶贴装（Die Attach）、引线键合包封到 Flip-Chip 底部填充的全链用胶方案](https://www.sciteo.com/tech-insights/semi-packaging/) · [MEMS 传感器封装胶怎么选？从固晶贴装到腔体密封的界面工程](https://www.sciteo.com/tech-insights/mems-packaging/)

## 引用

> 峻茂新材料（SCITEO），《半导体级导电银胶选型：粘接力、体积电阻率与导热协同，及树脂渗出、空洞与银迁移防控》，2026。<https://www.sciteo.com/tech-insights/die-conductive-silver-adhesive/>
