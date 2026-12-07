# 虚拟电厂多模态源荷预测：学位论文公开补充材料

**Multimodal Source–Load Forecasting for Virtual Power Plants: Public Thesis Supplement**

本仓库对应学位论文《面向虚拟电厂协同调度的多模态源荷预测系统设计与实现》，汇集调度物理校核、模型扩展实验、系统核心实现片段、基础设施测量，以及复现协议和有效性边界。表中明确区分公开量测、历史回放、受控压测、合成扰动和生产待验收项。

This repository supplements the thesis *Design and Implementation of a Multimodal Generation and Load Forecasting System for Coordinated Virtual Power Plant Dispatch*. It documents physical grid checks, extended forecasting experiments, core implementation excerpts, infrastructure measurements, and the limits of the evidence. The documents are primarily in Chinese; their scope and data access are summarized below in both languages.

| 文档 / Document | 内容 / Scope |
| --- | --- |
| [S1 · 附录 A / Grid & cloud-native checks](docs/S1_Appendix_Grid_Security_and_CloudNative.md) | PTDF、AC DistFlow、三相 Volt-VAR、FCAS/AGC 与云原生基础设施 / Grid feasibility, ancillary services and infrastructure |
| [S2 · 多模态 / Multimodal fusion](docs/S2_Ch3_Multimodal_Extended.md) | 新闻、历史变体、通知盲评、中文迁移、故障注入 / News, ablations, blind annotation, Chinese transfer, fault injection |
| [S3 · 预测 / Forecasting](docs/S3_Ch4_Forecast_Extended.md) | 冻结配置、CUDA Graph、跨市场、冲击工况、联合微调 / Frozen configurations, latency, market transfer, extremes and joint tuning |
| [S4 · 系统 / System](docs/S4_Ch5_System_Code_and_Benchmarks.md) | 核心代码、接口契约、18 项非功能需求、千人压测 / Core code, contracts, 18 nonfunctional requirements and cross-host load tests |
| [S5 · 复现与局限 / Reproducibility & limitations](docs/S5_Extended_Limitations_and_Reproducibility.md) | 时间切分、冻结与预处理、证据适用范围 / Chronological splits, freeze protocol, preprocessing and threats to validity |

## v1.0 扩展图表与数据总览 / v1.0 Extended Inventory

以下沿用迁移前的论文编号。S2–S4 各自的首表提供逐项索引。

| 文档 | 收录条目 / Included items |
| --- | --- |
| [S1](docs/S1_Appendix_Grid_Security_and_CloudNative.md) | 物理与云原生扩展校核、墙钟与吞吐测量；两幅灰度矢量图及预览。 |
| [S2](docs/S2_Ch3_Multimodal_Extended.md) | 表 3-2、3-7（7 行）、3-9；图 3-5（含六项数值）、3-8；原生异常与中文迁移统计、验证损失筛选与视觉容错迭代。 |
| [S3](docs/S3_Ch4_Forecast_Extended.md) | 表 4-4（含缺失压力）、4-6（26 行）、4-7（20 行）；图 4-5、4-6、4-9；去重、跨种子路由、专家规模、六种层级调和对照。 |
| [S4](docs/S4_Ch5_System_Code_and_Benchmarks.md) | 表 5-2、5-3、5-4、5-9、5-10、5-15；图 5-7 的 Mermaid 状态图及八条转换；两段 Java 清单及覆盖五个专题的三张原尺寸截图。 |
| [S5](docs/S5_Extended_Limitations_and_Reproducibility.md) | 冻结与数据重建步骤、原第 3–6 章扩展适用边界及待验收条件。 |

图件共 7 幅矢量 PDF、7 张对应的 150 dpi PNG 预览和 3 张原尺寸 UI 截图。除 S1 的两幅历史图从当前论文源图转换为灰度外，其余矢量图直接复制。原编号仅用于核对迁移前的图表。

## 公开数据来源 / Public data access and terms

| 来源 / Source | 访问 / Access | 许可或条款 / License or terms |
| --- | --- | --- |
| AEMO | [NEM data portal](https://www.aemo.com.au/energy-systems/electricity/national-electricity-market-nem/data-nem) 与 [NEMWeb/MMS 历史归档](https://nemweb.com.au/Reports/ARCHIVE/)（量测、RRP、FCAS）；[Market Notices](https://www.aemo.com.au/market-notices) 为公开市场通知 / historical reports and public notices. | [AEMO legal notices](https://www.aemo.com.au/privacy-and-legal-notices) 与具体产品条款适用 / public access does not grant a blanket redistribution license. |
| Open-Meteo / ECMWF | [Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) 获取 ERA5；真实业务预报另见[历史预报接口](https://open-meteo.com/en/docs/historical-forecast-api) / ERA5 reanalysis and archived operational forecasts are distinct. | [CC BY 4.0](https://open-meteo.com/en/licence)；注明 Open-Meteo、上游来源和改动；免费 API 按非商业服务条款使用 / attribute sources and modifications; API service terms are separate. |
| Ausgrid | [Distribution zone substation data](https://www.ausgrid.com.au/about-us/about-ausgrid/research-data-sets/distribution-zone-substation-data)，按年度下载 ZIP/CSV / annual actual interval-demand files. | Ausgrid 保留版权与知识产权，无通用开放再发布许可 / copyright retained; see publisher disclaimer. |
| FeederBW | [Zenodo 数据记录 v1.0](https://doi.org/10.5281/zenodo.17831177)；按需下载馈线批次及元数据 / feeder batches, weather and metadata. | 数据为 CC BY 4.0；[伴随代码](https://github.com/KIT-IAI/FeederBW)另为 MIT / data and code licenses differ. |
| PSML | [Zenodo v0.2](https://doi.org/10.5281/zenodo.5130612)；取区域负荷、风电、光伏和气象预测基准 / regional load, generation and weather benchmark. | 数据记录列 CC BY 4.0；[论文使用说明](https://arxiv.org/html/2110.06324)另描述非商业研究用途 / for uses beyond research, consult the publisher about the discrepancy. |
| SKIPP'D | [Stanford Benchmark](https://purl.stanford.edu/dj417rh1007)；[官方项目](https://github.com/yuhao-nie/Stanford-solar-forecasting-dataset)提供原始数据与基准入口 / benchmark images, PV and timestamps. | 数据 CC BY 4.0；伴随代码 MIT / data and code licenses differ. |
| Time-MMD | [作者仓库](https://github.com/AdityaLab/Time-MMD)下载 Energy 周频子集 / download the Energy subset. | [论文数据附录](https://papers.neurips.cc/paper_files/paper/2024/file/8e7768122f3eeec6d77cd2b424b72413-Paper-Datasets_and_Benchmarks_Track.pdf)列 ODC-By v1.0，转用文本时另核对其来源条款 / attribute the database and check underlying text terms. |

另见 [From News to Forecast](https://github.com/daydreamer-amelia/From_News_to_Forecast) 的基准访问说明；复现开放域新闻实验时遵守各原文来源条款。 The separate open-domain news experiment uses the *From News to Forecast* benchmark; consult the original source terms before reusing news text.

## 复现声明 / Reproducibility statement

本补充材料支持核对汇总结果、重建已公开的评测协议和比较口径。它包含配置、代码片段、测量表及七幅矢量图及其预览、三张原尺寸界面截图，不分发原始数据、冻结权重、逐条标注、运行产物或完整部署包。严格复算已有轨迹需要原始冻结配置和运行环境。获取数据、处理时钟和冻结评测的步骤见 [S5](docs/S5_Extended_Limitations_and_Reproducibility.md)。上游许可证仅适用于各自的上游工件。

The supplement supports audit of aggregate results and reconstruction of the documented protocols. It contains configurations, code excerpts, tables and vector figures with previews. Raw datasets, frozen weights, record-level annotations, run artifacts and a runnable deployment are not bundled. Exact numerical replay requires the original frozen setup. See [S5](docs/S5_Extended_Limitations_and_Reproducibility.md) for the acquisition, alignment and evaluation procedure. Upstream licenses govern their respective artifacts.
