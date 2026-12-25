# 虚拟电厂多模态源荷预测系统——学位论文补充材料

本仓库用来存放硕士学位论文《面向虚拟电厂协同调度的多模态源荷预测系统设计与实现》的扩展图表、补充实验明细、部分系统核心代码片段及适用边界说明。

由于学位论文正文有篇幅限制，把部分次级消融表、扩展物理校核、原尺寸系统界面截图和补充说明整理到这里，方便答辩评阅和后续查阅，正文里按 `S1`–`S5` 对应索引。

## 文档目录

| 编号 | 文档 | 主要内容 |
| :-: | --- | --- |
| **S1** | [物理校核与容器扩展测试](docs/S1_Appendix_Grid_Security_and_CloudNative.md) | 输配电网潮流（PTDF / AC DistFlow / 三相无功调压）、FCAS/AGC 校核及单机容器扩展测试 |
| **S2** | [第 3 章扩展实验与细节](docs/S2_Ch3_Multimodal_Extended.md) | 开放域新闻、Time-MMD、V1–V4b 演进与因子归因图、历史小模型与规则—大模型字段级混合抽取、全量 14,619 条通知下游 150 模型消融、异常校正混合状态空间负对照、中文迁移与云图 7 行独立测试及容错明细 |
| **S3** | [第 4 章扩展实验与细节](docs/S3_Ch4_Forecast_Extended.md) | 模型配置与简称索引、2024 跨年 NWP 替换表、CUDA Graph 纯前向时延、多任务对照与全 18 组/六法保形全表、宽度与独立主干对照、跨设备数值精度拆解、预测—调度经济性机理与残差去偏重校准、按需教师调用权衡、跨市场外推及层级调和详表 |
| **S4** | [第 5 章系统实现与测试明细](docs/S4_Ch5_System_Code_and_Benchmarks.md) | 核心代码片段、FR-01–FR-22 完整功能需求与 REST/gRPC 接口规格、五微服务类清单、18 项非功能需求细表、兼容路由分源误差拆解、228 项需求追溯矩阵、多实例熔断故障表、跨机并发梯度图、Java 多版本因果异步抽取、独立影子旁路、批量入库与推理剖面优化、只读运维排障实机评测及 7 张原尺寸界面截图 |
| **S5** | [实验设置与边界说明](docs/S5_Extended_Limitations_and_Reproducibility.md) | 时间划分与评价口径简述、验证探索与留出测试分列说明、各章扩展适用边界及待生产验证项 |

仓库里另外保留了 10 幅灰度矢量图（PDF + 预览 PNG）、2 幅移出正文的扩展对比图（PNG）和 7 张系统高清实景截图，均放在 [`figures/`](figures/) 目录下。各文档采用独立的 `图 S2-x / 表 S4-x` 补充编号并在标题与导航表中标明对应正文位置，方便查阅核对。

## 公开数据与非公开数据边界说明

1. **主基准与全部公开扩展实验**：论文正文第 3–5 章主实验、跨市场/跨电压迁移及全部系统回放均基于下表所列公开数据集与公开市场数据，所有汇总指标、图表与核心代码片段均可在对应 `S1`–`S5` 文档中核对。
2. **非公开脱敏验证数据的隔离边界**：正文第 4 章 §4.6.1 仅将国内某省级区域脱敏无气象负荷数据用于 `MoE-RevIN` 跨年漂移适配验证，该数据在论文中仅披露无量纲 $z$-score 匿名汇总指标；**原始明细、地区名称与供数单位均严格保密，不纳入本公开仓库，也不参与主基准或系统公开回放**。
3. **本仓库不包含的资产**：大体积公开原始数据集、训练权重检查点、完整生产部署包及任何内部环境凭据均不打包在本仓库内；各公开原始数据可按下列原始地址自行获取：

| 数据集 / 来源 | 用途 | 原始地址 |
| --- | --- | --- |
| **AEMO（东澳五区）** | 主基准：量测、市场通知、RRP 电价与 FCAS | [NEM 数据门户](https://www.aemo.com.au/energy-systems/electricity/national-electricity-market-nem/data-nem)、[NEMWeb 历史归档](https://nemweb.com.au/Reports/ARCHIVE/)、[市场通知](https://www.aemo.com.au/market-notices) |
| **Open-Meteo / ECMWF** | ERA5 再分析气象与 24h 历史业务预报（IFS） | [Historical Weather](https://open-meteo.com/en/docs/historical-weather-api)、[Historical Forecast](https://open-meteo.com/en/docs/historical-forecast-api)（CC BY 4.0） |
| **Ausgrid** | 澳洲配网变电站负荷跨电压泛化 | [Ausgrid 公开数据集](https://www.ausgrid.com.au/about-us/about-ausgrid/research-data-sets/distribution-zone-substation-data) |
| **FeederBW** | 德国 0.4 kV 低压配网层级调和与三相校核 | [Zenodo v1.0](https://doi.org/10.5281/zenodo.17831177)（CC BY 4.0） |
| **PSML** | 美国六大 ISO 多能源基准对比 | [Zenodo v0.2](https://doi.org/10.5281/zenodo.5130612)（CC BY 4.0） |
| **SKIPP'D** | 斯坦福地基全天空云图与光伏短临预测 | [Stanford Benchmark](https://purl.stanford.edu/dj417rh1007)、[官方仓库](https://github.com/yuhao-nie/Stanford-solar-forecasting-dataset) |
| **Time-MMD** | 能源周频多模态低频边界验证 | [Time-MMD 仓库](https://github.com/AdityaLab/Time-MMD) |
| **From News to Forecast** | 开放域长新闻负迁移对照 | [项目仓库](https://github.com/daydreamer-amelia/From_News_to_Forecast) |

## 说明

本仓库仅作为学位论文的公开查阅附件，整理了实验汇总表、矢量图、界面截图、核心实现代码片段及实验边界说明；原始数据、模型权重和完整工程部署包不包含在内。如对论文中的某项实验口径或图表细节有疑问，可结合对应文档（`S1`–`S5`）查阅。
