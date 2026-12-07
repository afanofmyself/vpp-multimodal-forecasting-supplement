# S3 · 分级多尺度预测扩展实验 / Forecast architecture and extended results

[返回目录 / Contents](../README.md)

## 网络结构与训练冻结清单

| 尺度 | 分辨率 | 历史窗 | 分片长 | 分片数 | 预测步 | 发布间隔 | 对象与头数 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 实时（RT） | 5 min | 144（12 h） | 12 | 12 | 12（1 h） | 每5 min | 负荷5、风电5、集中光伏4（14头） |
| 短期（ST） | 15 min | 192（2 d） | 16 | 12 | 16（4 h） | 每15 min | 负荷5、风电5、集中光伏4（14头） |
| 日内（ID） | 30 min | 336（7 d） | 16 | 21 | 48（24 h） | 每1 h | 全部4类资源（含5区屋顶光伏，19头） |
| 日前（DA） | 30 min | 672（14 d） | 24 | 28 | 48（次日） | 每日12时 | 全部4类资源（含5区屋顶光伏，19头） |

| 项 | 冻结规格 |
| --- | --- |
| 随机种子与切分 | 2026、2027、2028。2021-10 至 2022-12 训练；2023H1 验证；2023H2 测试；2024 全年跨年外推 |
| 分片编码 | 每尺度独立 2 层 Transformer，隐维 128，4 注意力头；不重叠分片线性投影和位置编码，前置尺度摘要标记，叠加区域及资源嵌入并掩蔽不可用尺度 |
| 跨尺度交互 | RT/ST 查询 ID/DA 分片库，缺粗尺度返回零；ID/DA 由有效 RT/ST 摘要均值做逐维门控残差，缺细尺度回零 |
| 因果锚点 | 左填充移动均值核宽 RT/ST/ID/DA 为 13/13/25/49；趋势与季节线性项加末步持续性门控；RT–ST 前 4 个 15 分钟槽、ST–ID 前 8 个 30 分钟槽做物理空间一致性约束 |
| 共享与异质专家 | 共享专家常开；四异质专家末层零初始化，激活 Top-2 并对入选的概率重新归一化 |
| LocalRampConv | 末尾 24 步，3/7 双核因果一维卷积，加末步一阶差分 |
| SpectralTrend | rFFT 前 16 个低频谐波实虚部及首尾四分位趋势差 |
| WeatherBilinear | 五通道气象末值、24 步变率、均值与标准差，生成 FiLM 仿射参数 |
| RegimeTailSwiGLU | 六维状态向量，由窗口极差、末步相对位置、最大单步跳变和波动率等构成；SwiGLU 门控 |
| 风险路由 | 两层 MLP；尺度嵌入与四维因果描述符（差分波动、自相关代理、近零平直占比、归一斜率）；资源×尺度非空桶等权；止梯度误差分布温度 0.4 |
| 输出与损失 | 点预测＝锚点＋专家残差；尺度头 softplus＋0.05；止梯度均值的 Laplace NLL 权重 0.02，路由 z-loss 0.001，一致性 0.1，KL 0.08、边际熵 0.08、条件熵 0.03 |
| 训练 | AdamW，初始学习率 0.001，批量 256，最多 20 轮，早停耐心 3–4 轮；验证确认后单次留出测试 |
| 参数量 | 固定门控模型总参 2,226,906、激活 2,095,178；尺度门控版增加 4 个标量，变为 2,226,910 / 2,095,182 |
| 尺度门控 | 验证冻结后 RT/ST/ID/DA 三种子平均 0.5548 / 0.5526 / 0.3629 / 0.1025；跨市场 RevIN 对照在功率通道使用窗口内统计和可逆输出还原 |

这里列出白名单能核验的配置；权重及其完整导出、依赖锁定文件、未披露的层内参数和逐窗预测不随本仓库分发。

## 历史旧版审计、同脚本消融与尺度门控

| 批次 | 模型 | 2023H2 E % | 2024 E % | 2023H2 RT % | 2023H2 ST % | 2023H2 光伏 % | 路由熵 / SD 或死专家率 | 配对检验 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 历史 | `RP2-Full` | 6.152 ± 0.006 | 6.294 ± 0.032 | – | – | 16.636 | 0.983/0.010 | 死专家7.14% |
| 诊断 | 去跨尺度注意 | 6.210 ± 0.120 | – | – | – | – | 失配7.31% | ST–ID翻倍 |
|  | 去均衡（$\lambda_b=0$） | 5.950 ± 0.040 | – | – | – | – | 0.912/0.109 | SD增10.9× |
| 同脚本 | `Dense-IsoTotal` | 5.797 ± 0.015 | 5.896 ± 0.026 | 3.138 | 6.175 | 16.169 | – | 双年$p=0.0006$ |
| 八组 | `Dense-IsoActive` | 5.744 ± 0.043 | 5.838 ± 0.057 | 3.145 | 6.110 | 15.793 | – | 双年$p=0.0006$ |
| 消融 | `SpecMoE-$\lambda_s$Only` | 5.787 ± 0.251 | 5.951 ± 0.203 | 3.260 | 5.985 | 15.445 | 0.609/坍缩 | 双年$p=0.0006$ |
| 与门控 | `RH2-HomoMLP` | 5.655 ± 0.066 | 5.742 ± 0.062 | 3.104 | 5.967 | 15.669 | 0.950/死16.7% | RT/ST $p=0.0006$ |
| 升级 | `RH2-SwitchBal` | 5.645 ± 0.043 | 5.751 ± 0.052 | 3.050 | 5.761 | 14.835 | 0.973/死0.0% | RT $p=0.0006$ |
|  | `RH2-SharedOnly` | 5.623 ± 0.018 | 5.718 ± 0.020 | 3.102 | 5.949 | 15.436 | – | RT/ST $p=0.0006$ |
|  | `RH²-MoE+`（固定门控） | 5.635 ± 0.052 | 5.751 ± 0.059 | 3.032 | 5.722 | **14.672** | 0.939/0.0%死 | 等参主基准 |
|  | **`RH²-MoE-SG`（在线部署主干）** | **5.576 ± 0.020** | **5.681 ± 0.024** | **3.015** | **5.717** | 14.679 | 0.924/0.0%死 | **双年$E$第1 $p\le 0.0015$** |

历史与诊断行来自旧批次；同脚本八组对照按三个种子各自训练、验证冻结，单次留出。旧版不能与新批次作配对推断。固定门控七组用 7 日循环块 9,999 次，Holm 6 重；尺度门控版对四个对照为 4 重。

| Split | E (%) | RT (%) | ST (%) | ID (%) | DA (%) | Macro14 (%) | NMI | Dead |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2023H1 Val | 4.824±0.026 | 2.589 | 4.841 | 10.620 | 13.387 | 18.483 | 0.0986 | 0.00 |
| 2023H2 Test | 5.576±0.020 | 3.015 | 5.717 | 12.025 | 14.727 | 20.358 | 0.0978 | 0.00 |
| 2024 Holdout | 5.681±0.024 | 3.011 | 5.862 | 12.335 | 15.192 | 20.671 | 0.0963 | 0.00 |

## CUDA Graph 纯 GPU 前向时延

![CUDA Graph 中位时延与相对加速](../figures/fig_ch4_stageb_cudagraph_latency.png)

[脱敏矢量 PDF](../figures/fig_ch4_stageb_cudagraph_latency.pdf)

NVIDIA GPU、FP32、TF32 关闭。合成静态输入，20 次预热，500 次 CUDA Events 测量，不计辅助损失。稀疏模型静态路径计算全部专家；以同静态 eager 与 graph 的比较隔离捕获作用。Batch 1 主模型稀疏 eager 4.106 ms，静态 eager 3.508 ms，Graph 0.392 ms，分别 10.47× 和 8.95×。本表没有计入预处理、网络、排队与落盘。

| 模型 | Batch | 路径 | Median (ms) | P95 (ms) | P99 (ms) | 吞吐 (items/s) | 单条延迟 (ms/item) |
|---|---:|---|---:|---:|---:|---:|---:|
| RP2-Full | 1 | `sparse_eager_forward_only` | 4.106 | 4.202 | 4.251 | 242.4 | 4.1057 |
| RP2-Full | 1 | `static_eager_forward_only` | 3.508 | 3.623 | 3.671 | 284.2 | 3.5083 |
| RP2-Full | 1 | `cuda_graph_static_forward_only` | 0.392 | 0.394 | 0.395 | 2548.8 | 0.3920 |
| RP2-Full | 8 | `sparse_eager_forward_only` | 4.388 | 4.471 | 4.527 | 1817.3 | 0.5485 |
| RP2-Full | 8 | `static_eager_forward_only` | 3.795 | 3.890 | 3.938 | 2103.6 | 0.4743 |
| RP2-Full | 8 | `cuda_graph_static_forward_only` | 0.576 | 0.577 | 0.577 | 13893.3 | 0.0720 |
| RP2-Full | 32 | `sparse_eager_forward_only` | 4.472 | 4.550 | 4.576 | 7139.7 | 0.1398 |
| RP2-Full | 32 | `static_eager_forward_only` | 3.870 | 3.938 | 3.977 | 8264.1 | 0.1209 |
| RP2-Full | 32 | `cuda_graph_static_forward_only` | 0.796 | 0.799 | 0.799 | 40209.7 | 0.0249 |
| RP2-Full | 64 | `sparse_eager_forward_only` | 4.468 | 4.544 | 4.575 | 14293.3 | 0.0698 |
| RP2-Full | 64 | `static_eager_forward_only` | 3.850 | 3.938 | 3.998 | 16579.4 | 0.0602 |
| RP2-Full | 64 | `cuda_graph_static_forward_only` | 0.883 | 0.884 | 0.886 | 72459.4 | 0.0138 |
| Dense-Global-2.1M | 1 | `dense_eager_forward_only` | 3.527 | 3.588 | 3.638 | 283.4 | 3.5265 |
| Dense-Global-2.1M | 1 | `static_eager_forward_only` | 3.125 | 3.187 | 3.225 | 319.7 | 3.1249 |
| Dense-Global-2.1M | 1 | `cuda_graph_static_forward_only` | 0.355 | 0.355 | 0.356 | 2820.4 | 0.3548 |
| Dense-Global-2.1M | 8 | `dense_eager_forward_only` | 3.814 | 3.875 | 3.941 | 2096.2 | 0.4767 |
| Dense-Global-2.1M | 8 | `static_eager_forward_only` | 3.377 | 3.441 | 3.501 | 2365.9 | 0.4222 |
| Dense-Global-2.1M | 8 | `cuda_graph_static_forward_only` | 0.521 | 0.522 | 0.523 | 15357.8 | 0.0651 |
| Dense-Global-2.1M | 32 | `dense_eager_forward_only` | 3.870 | 3.937 | 3.969 | 8267.9 | 0.1209 |
| Dense-Global-2.1M | 32 | `static_eager_forward_only` | 3.442 | 3.501 | 3.566 | 9297.5 | 0.1076 |
| Dense-Global-2.1M | 32 | `cuda_graph_static_forward_only` | 0.729 | 0.732 | 0.732 | 43888.0 | 0.0228 |
| Dense-Global-2.1M | 64 | `dense_eager_forward_only` | 3.868 | 3.920 | 3.948 | 16556.6 | 0.0604 |
| Dense-Global-2.1M | 64 | `static_eager_forward_only` | 3.429 | 3.490 | 3.543 | 18658.7 | 0.0536 |
| Dense-Global-2.1M | 64 | `cuda_graph_static_forward_only` | 0.817 | 0.820 | 0.821 | 78331.1 | 0.0128 |
| RP2-CondMoE | 1 | `sparse_eager_forward_only` | 5.317 | 5.367 | 5.425 | 187.9 | 5.3170 |
| RP2-CondMoE | 1 | `static_eager_forward_only` | 3.573 | 3.634 | 3.667 | 279.7 | 3.5728 |
| RP2-CondMoE | 1 | `cuda_graph_static_forward_only` | 0.394 | 0.394 | 0.394 | 2543.1 | 0.3935 |
| RP2-CondMoE | 8 | `sparse_eager_forward_only` | 5.618 | 5.672 | 5.714 | 1422.5 | 0.7023 |
| RP2-CondMoE | 8 | `static_eager_forward_only` | 3.866 | 3.918 | 3.964 | 2069.6 | 0.4833 |
| RP2-CondMoE | 8 | `cuda_graph_static_forward_only` | 0.574 | 0.575 | 0.576 | 13935.4 | 0.0718 |
| RP2-CondMoE | 32 | `sparse_eager_forward_only` | 5.699 | 5.755 | 5.806 | 5611.2 | 0.1781 |
| RP2-CondMoE | 32 | `static_eager_forward_only` | 3.930 | 3.983 | 4.009 | 8144.5 | 0.1228 |
| RP2-CondMoE | 32 | `cuda_graph_static_forward_only` | 0.792 | 0.793 | 0.795 | 40399.8 | 0.0247 |
| RP2-CondMoE | 64 | `sparse_eager_forward_only` | 5.688 | 5.749 | 5.815 | 11238.7 | 0.0889 |
| RP2-CondMoE | 64 | `static_eager_forward_only` | 3.916 | 3.970 | 3.998 | 16342.3 | 0.0612 |
| RP2-CondMoE | 64 | `cuda_graph_static_forward_only` | 0.878 | 0.880 | 0.881 | 72879.6 | 0.0137 |

## 跨电压及跨市场独立测试

nMAE（%）；RH²-MoE+ RevIN 使用 9 个冻结权重、三市场 × 三种子，同市场所有模型共享抽样网格与样本数。Ausgrid 为 175 站中的 40 个序列（无气象）；FeederBW 为 29 序列（含 24 条馈线与聚合层级）；PSML 为 6 ISO 的 18 序列，后二者含气象。抽样步幅依次 4、6、8。

| 数据集 | 尺度 | 每种子目标项 | RH²-MoE+ RevIN | MoE-RevIN 4E | MoE-NoRev 4E | Time-MoE 50M | Moirai-MoE small |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Ausgrid | ST | 337920 | **4.415 ± 0.093** | 5.845 | 6.334 | 6.189 | 9.169 |
| Ausgrid | ID | 1004160 | **7.522 ± 0.135** | 8.817 | 9.154 | 7.708 | 14.882 |
| Ausgrid | DA | 167040 | 10.277 ± 0.612 | 13.135 | 12.756 | **9.084** | 25.483 |
| FeederBW | RT | 253344 | **9.519 ± 0.085** | 9.836 | 10.026 | 11.691 | 10.975 |
| FeederBW | ST | 337328 | **11.658 ± 0.084** | 11.864 | 12.167 | 12.939 | 21.175 |
| FeederBW | ID | 1007808 | **14.531 ± 0.163** | 15.266 | 15.506 | 15.562 | 21.419 |
| FeederBW | DA | 250560 | **15.647 ± 0.247** | 16.817 | 17.356 | 17.024 | 25.679 |
| PSML | RT | 236520 | **3.228 ± 0.049** | 4.341 | 4.177 | 7.143 | 4.766 |
| PSML | ST | 315360 | **6.525 ± 0.108** | 7.035 | 6.819 | 11.037 | 11.270 |
| PSML | ID | 943488 | **11.582 ± 0.148** | 12.317 | 12.147 | 14.147 | 17.993 |
| PSML | DA | 313632 | **13.168 ± 0.231** | 14.003 | 13.652 | 16.640 | 24.296 |

## 三大洲高冲击切片与概率层级对照

实时 12 步。爬坡与高负荷日用训练期 95% 分位冻结门槛，实际价格仅事后分层；高价 >300 AUD/MWh。配对按发布日 7 日循环区块，2,000 次，保留对象、策略和种子配对；高冲击 99 项 Holm 校正。表内 `ResEWMA6h25-8B-shift1` 是 `8B-EWMA` 对照。

| 分析 | 层级或工况 | 万点 | 覆盖 | 带宽 / 代价或缺额 / 覆盖 | 对 4B/42d 或综合对比 | 末端覆盖或对全局降幅 | Holm p |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 概率层级 | AEMO五区 → NEM全网 | 379.43 | 81.95% | −35.2% / −16.7% | −6.02% | 79.4 → 51.9% | 0.0180 |
| 纯池化调和 | FeederBW全29节点 | 15.71 | 80.33% | −72.0% / −61.5% | −1.82% | 79.8 → 26.1% | 0.0180 |
| ($\beta=0$) | FeederBW 30%缺测 | 15.71 | 80.46% | −71.2% / −60.5% | −1.93% | 72.1 → 24.6% | 0.0180 |
| 有界分散化 | AEMO（$\beta^*=0.7$） | 379.43 | 93.26% | −10.6% / −7.3% | 综合−2.2% / −5.8%$^\ddagger$ | 末端升至73.4% | 0.0120 |
| 混合调和 | FeederBW全（$\beta^*=0.4$） | 15.71 | 98.95% | −43.2% / −42.7% | 综合−13.9% / −18.4%$^\ddagger$ | 末端升至53.7% | 0.0120 |
| ($\beta^*$冻结) | FeederBW缺（$\beta^*=0.4$） | 15.71 | 98.93% | −42.7% / −42.2% | 综合−7.9% / −17.7%$^\ddagger$ | 末端升至48.0% | 0.0120 |
| 跨洲冲击 | AEMO高价尖峰 | 100.00 | 76.40% | 缺额−19.96%$^\dagger$ | −13.67% | −23.74% | 0.0495 |
| 8B-EWMA | AEMO剧烈爬坡 | 254.26 | 59.90% | 覆盖+7.48 pp | −5.10% | −19.08% | 0.0495 |
|  | AEMO高负荷日 | 450.33 | 79.47% | 缺额−11.22%$^\dagger$ | −4.45% | −21.89% | 0.0495 |
|  | PSML剧烈爬坡 | 25.46 | 54.29% | 覆盖+14.87 pp | −8.14% | −23.81% | 0.0495 |
|  | PSML高负荷日 | 25.75 | 81.16% | 缺额−16.95%$^\dagger$ | −6.32% | −12.51% | 0.0495 |
|  | FeederBW剧烈爬坡 | 19.06 | 56.37% | 覆盖+7.35 pp | −5.03% | −10.41% | 0.0495 |
|  | FeederBW高负荷日 | 53.80 | 79.80% | 缺额−9.53%$^\dagger$ | −1.46% | −3.92% | 0.0495 |

纯池化相对独立加和报告根带宽与根代价；混合调和综合两项变化分别相对独立加和与纯池化。三类最小 Holm 分辨率由比较族大小决定。下面保留逐市场策略明细及配对检验。

### FeederBW（欧洲）

| 工况 | 策略 | 预测样本 × 种子 | 发布日 | 覆盖 % | 较常规 pp | 缺额 / 训练尺度 % | Cost@10x / 训练尺度 % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ramp | ResEWMA6h25-8B-shift1 | 190,641 | 181 | 56.370 | -24.685 | 11.247 | 190.015 |
| ramp | DiurnalBin-Asym-4B/42d | 190,641 | 181 | 53.195 | -27.359 | 12.720 | 200.071 |
| ramp | Rolling-28d-Asym | 190,641 | 181 | 49.018 | -32.305 | 14.559 | 212.081 |
| ramp | Rolling-28d-Sym | 190,641 | 181 | 48.094 | -33.304 | 15.222 | 218.715 |
| high_load_day | ResEWMA6h25-8B-shift1 | 538,044 | 160 | 79.798 | -1.257 | 3.384 | 112.257 |
| high_load_day | DiurnalBin-Asym-4B/42d | 538,044 | 160 | 78.693 | -1.861 | 3.741 | 113.924 |
| high_load_day | Rolling-28d-Asym | 538,044 | 160 | 79.443 | -1.880 | 3.933 | 116.831 |
| high_load_day | Rolling-28d-Sym | 538,044 | 160 | 79.364 | -2.033 | 4.105 | 118.735 |
| regular | ResEWMA6h25-8B-shift1 | 2,966,679 | 181 | 81.055 | 0.000 | 2.402 | 85.316 |
| regular | DiurnalBin-Asym-4B/42d | 2,966,679 | 181 | 80.554 | 0.000 | 2.677 | 87.104 |
| regular | Rolling-28d-Asym | 2,966,679 | 181 | 81.323 | 0.000 | 2.969 | 90.146 |
| regular | Rolling-28d-Sym | 2,966,679 | 181 | 81.397 | 0.000 | 3.034 | 90.872 |

| 对照 | 层或工况 | 指标 | 配对点数 | 发布日 | 降幅 % 或覆盖差 pp | 95% CI | p_Holm |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DiurnalBin-Asym-4B/42d | ramp | normalized_cost10 | 190,641 | 181 | +5.027 | [+4.697, +5.346] | 0.04948 |
| DiurnalBin-Asym-4B/42d | ramp | normalized_shortfall | 190,641 | 181 | +11.581 | [+10.891, +12.335] | 0.04948 |
| DiurnalBin-Asym-4B/42d | high_load_day | normalized_cost10 | 538,044 | 160 | +1.463 | [+1.102, +1.820] | 0.04948 |
| DiurnalBin-Asym-4B/42d | high_load_day | normalized_shortfall | 538,044 | 160 | +9.532 | [+8.249, +10.828] | 0.04948 |
| DiurnalBin-Asym-4B/42d | regular | normalized_cost10 | 2,966,679 | 181 | +2.053 | [+1.843, +2.263] | 0.04948 |
| DiurnalBin-Asym-4B/42d | regular | normalized_shortfall | 2,966,679 | 181 | +10.292 | [+9.425, +11.135] | 0.04948 |
| Rolling-28d-Asym | ramp | normalized_cost10 | 190,641 | 181 | +10.405 | [+9.398, +11.400] | 0.04948 |
| Rolling-28d-Asym | ramp | normalized_shortfall | 190,641 | 181 | +22.750 | [+20.740, +24.788] | 0.04948 |
| Rolling-28d-Asym | high_load_day | normalized_cost10 | 538,044 | 160 | +3.915 | [+3.232, +4.533] | 0.04948 |
| Rolling-28d-Asym | high_load_day | normalized_shortfall | 538,044 | 160 | +13.946 | [+11.372, +16.356] | 0.04948 |
| Rolling-28d-Asym | regular | normalized_cost10 | 2,966,679 | 181 | +5.358 | [+4.704, +5.943] | 0.04948 |
| Rolling-28d-Asym | regular | normalized_shortfall | 2,966,679 | 181 | +19.092 | [+16.304, +21.699] | 0.04948 |
| Rolling-28d-Sym | ramp | normalized_cost10 | 190,641 | 181 | +13.122 | [+12.301, +13.989] | 0.04948 |
| Rolling-28d-Sym | ramp | normalized_shortfall | 190,641 | 181 | +26.116 | [+24.347, +27.911] | 0.04948 |
| Rolling-28d-Sym | high_load_day | normalized_cost10 | 538,044 | 160 | +5.456 | [+4.763, +6.131] | 0.04948 |
| Rolling-28d-Sym | high_load_day | normalized_shortfall | 538,044 | 160 | +17.569 | [+14.847, +20.103] | 0.04948 |
| Rolling-28d-Sym | regular | normalized_cost10 | 2,966,679 | 181 | +6.115 | [+5.509, +6.668] | 0.04948 |
| Rolling-28d-Sym | regular | normalized_shortfall | 2,966,679 | 181 | +20.825 | [+18.151, +23.393] | 0.04948 |
| DiurnalBin-Asym-4B/42d | ramp | coverage | 190,641 | 181 | +3.175 | [+2.921, +3.440] | 0.04948 |
| DiurnalBin-Asym-4B/42d | high_load_day | coverage | 538,044 | 160 | +1.105 | [+0.897, +1.329] | 0.04948 |
| DiurnalBin-Asym-4B/42d | regular | coverage | 2,966,679 | 181 | +0.501 | [+0.385, +0.622] | 0.04948 |
| Rolling-28d-Asym | ramp | coverage | 190,641 | 181 | +7.352 | [+6.706, +8.039] | 0.04948 |
| Rolling-28d-Asym | high_load_day | coverage | 538,044 | 160 | +0.355 | [-0.078, +0.763] | 0.83558 |
| Rolling-28d-Asym | regular | coverage | 2,966,679 | 181 | -0.268 | [-0.656, +0.106] | 1.00000 |
| Rolling-28d-Sym | ramp | coverage | 190,641 | 181 | +8.276 | [+7.661, +8.959] | 0.04948 |
| Rolling-28d-Sym | high_load_day | coverage | 538,044 | 160 | +0.434 | [-0.050, +0.900] | 0.75862 |
| Rolling-28d-Sym | regular | coverage | 2,966,679 | 181 | -0.343 | [-0.765, +0.075] | 0.83558 |

### PSML（北美）

| 工况 | 策略 | 预测样本 × 种子 | 发布日 | 覆盖 % | 较常规 pp | 缺额 / 训练尺度 % | Cost@10x / 训练尺度 % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ramp | ResEWMA6h25-8B-shift1 | 254,586 | 364 | 54.293 | -28.917 | 19.174 | 255.063 |
| ramp | DiurnalBin-Asym-4B/42d | 254,586 | 364 | 50.169 | -32.375 | 22.510 | 277.677 |
| ramp | Rolling-28d-Asym | 254,586 | 364 | 39.422 | -42.146 | 30.393 | 334.787 |
| ramp | Rolling-28d-Sym | 254,586 | 364 | 40.690 | -41.108 | 30.351 | 335.685 |
| high_load_day | ResEWMA6h25-8B-shift1 | 257,460 | 64 | 81.159 | -2.051 | 1.118 | 39.171 |
| high_load_day | DiurnalBin-Asym-4B/42d | 257,460 | 64 | 79.195 | -3.350 | 1.346 | 41.815 |
| high_load_day | Rolling-28d-Asym | 257,460 | 64 | 79.302 | -2.266 | 2.240 | 44.769 |
| high_load_day | Rolling-28d-Sym | 257,460 | 64 | 78.895 | -2.904 | 2.317 | 46.929 |
| regular | ResEWMA6h25-8B-shift1 | 5,158,542 | 365 | 83.210 | 0.000 | 1.834 | 45.321 |
| regular | DiurnalBin-Asym-4B/42d | 5,158,542 | 365 | 82.545 | 0.000 | 2.111 | 47.214 |
| regular | Rolling-28d-Asym | 5,158,542 | 365 | 81.568 | 0.000 | 3.118 | 53.252 |
| regular | Rolling-28d-Sym | 5,158,542 | 365 | 81.799 | 0.000 | 3.105 | 54.760 |

| 对照 | 层或工况 | 指标 | 配对点数 | 发布日 | 降幅 % 或覆盖差 pp | 95% CI | p_Holm |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DiurnalBin-Asym-4B/42d | ramp | normalized_cost10 | 254,586 | 364 | +8.144 | [+7.405, +8.812] | 0.04948 |
| DiurnalBin-Asym-4B/42d | ramp | normalized_shortfall | 254,586 | 364 | +14.819 | [+13.354, +16.144] | 0.04948 |
| DiurnalBin-Asym-4B/42d | high_load_day | normalized_cost10 | 257,460 | 64 | +6.323 | [+5.259, +7.680] | 0.04948 |
| DiurnalBin-Asym-4B/42d | high_load_day | normalized_shortfall | 257,460 | 64 | +16.947 | [+14.022, +19.874] | 0.04948 |
| DiurnalBin-Asym-4B/42d | regular | normalized_cost10 | 5,158,542 | 365 | +4.010 | [+3.412, +4.632] | 0.04948 |
| DiurnalBin-Asym-4B/42d | regular | normalized_shortfall | 5,158,542 | 365 | +13.140 | [+12.009, +14.232] | 0.04948 |
| Rolling-28d-Asym | ramp | normalized_cost10 | 254,586 | 364 | +23.813 | [+22.075, +25.533] | 0.04948 |
| Rolling-28d-Asym | ramp | normalized_shortfall | 254,586 | 364 | +36.913 | [+33.938, +39.794] | 0.04948 |
| Rolling-28d-Asym | high_load_day | normalized_cost10 | 257,460 | 64 | +12.505 | [+9.066, +16.036] | 0.04948 |
| Rolling-28d-Asym | high_load_day | normalized_shortfall | 257,460 | 64 | +50.096 | [+46.962, +52.817] | 0.04948 |
| Rolling-28d-Asym | regular | normalized_cost10 | 5,158,542 | 365 | +14.893 | [+14.062, +15.685] | 0.04948 |
| Rolling-28d-Asym | regular | normalized_shortfall | 5,158,542 | 365 | +41.187 | [+39.618, +42.813] | 0.04948 |
| Rolling-28d-Sym | ramp | normalized_cost10 | 254,586 | 364 | +24.017 | [+22.209, +25.842] | 0.04948 |
| Rolling-28d-Sym | ramp | normalized_shortfall | 254,586 | 364 | +36.824 | [+33.784, +39.837] | 0.04948 |
| Rolling-28d-Sym | high_load_day | normalized_cost10 | 257,460 | 64 | +16.532 | [+12.961, +20.163] | 0.04948 |
| Rolling-28d-Sym | high_load_day | normalized_shortfall | 257,460 | 64 | +51.755 | [+48.389, +54.579] | 0.04948 |
| Rolling-28d-Sym | regular | normalized_cost10 | 5,158,542 | 365 | +17.237 | [+16.479, +18.000] | 0.04948 |
| Rolling-28d-Sym | regular | normalized_shortfall | 5,158,542 | 365 | +40.947 | [+39.310, +42.701] | 0.04948 |
| DiurnalBin-Asym-4B/42d | ramp | coverage | 254,586 | 364 | +4.124 | [+3.313, +4.953] | 0.04948 |
| DiurnalBin-Asym-4B/42d | high_load_day | coverage | 257,460 | 64 | +1.963 | [+1.599, +2.321] | 0.04948 |
| DiurnalBin-Asym-4B/42d | regular | coverage | 5,158,542 | 365 | +0.665 | [+0.448, +0.881] | 0.04948 |
| Rolling-28d-Asym | ramp | coverage | 254,586 | 364 | +14.871 | [+13.634, +16.279] | 0.04948 |
| Rolling-28d-Asym | high_load_day | coverage | 257,460 | 64 | +1.857 | [+0.827, +2.616] | 0.04948 |
| Rolling-28d-Asym | regular | coverage | 5,158,542 | 365 | +1.642 | [+1.324, +1.939] | 0.04948 |
| Rolling-28d-Sym | ramp | coverage | 254,586 | 364 | +13.602 | [+12.307, +15.144] | 0.04948 |
| Rolling-28d-Sym | high_load_day | coverage | 257,460 | 64 | +2.264 | [+0.676, +3.332] | 0.10495 |
| Rolling-28d-Sym | regular | coverage | 5,158,542 | 365 | +1.411 | [+1.035, +1.767] | 0.04948 |

### AEMO（澳洲）

| 工况 | 策略 | 预测样本 × 种子 | 发布日 | 覆盖 % | 较常规 pp | 缺额 / 训练尺度 % | Cost@10x / 训练尺度 % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| high_price | ResEWMA6h25-8B-shift1 | 999,972 | 299 | 76.398 | -4.641 | 1.862 | 44.374 |
| high_price | DiurnalBin-Asym-4B/42d | 999,972 | 299 | 75.571 | -5.633 | 2.327 | 51.398 |
| high_price | Rolling-28d-Asym | 999,972 | 299 | 75.480 | -6.883 | 3.017 | 58.186 |
| high_price | Rolling-28d-Sym | 999,972 | 299 | 75.572 | -6.917 | 2.911 | 57.608 |
| negative_price | ResEWMA6h25-8B-shift1 | 8,297,964 | 356 | 75.915 | -5.125 | 3.938 | 92.249 |
| negative_price | DiurnalBin-Asym-4B/42d | 8,297,964 | 356 | 75.617 | -5.587 | 4.097 | 94.544 |
| negative_price | Rolling-28d-Asym | 8,297,964 | 356 | 68.951 | -13.412 | 6.304 | 104.450 |
| negative_price | Rolling-28d-Sym | 8,297,964 | 356 | 68.659 | -13.830 | 6.396 | 105.799 |
| ramp | ResEWMA6h25-8B-shift1 | 2,542,563 | 366 | 59.897 | -21.143 | 5.717 | 104.536 |
| ramp | DiurnalBin-Asym-4B/42d | 2,542,563 | 366 | 60.297 | -20.907 | 6.099 | 110.150 |
| ramp | Rolling-28d-Asym | 2,542,563 | 366 | 52.415 | -29.948 | 9.104 | 129.183 |
| ramp | Rolling-28d-Sym | 2,542,563 | 366 | 53.160 | -29.329 | 9.193 | 130.629 |
| high_load_day | ResEWMA6h25-8B-shift1 | 4,503,312 | 144 | 79.474 | -1.565 | 1.219 | 39.965 |
| high_load_day | DiurnalBin-Asym-4B/42d | 4,503,312 | 144 | 79.637 | -1.567 | 1.373 | 41.826 |
| high_load_day | Rolling-28d-Asym | 4,503,312 | 144 | 79.555 | -2.808 | 2.096 | 51.165 |
| high_load_day | Rolling-28d-Sym | 4,503,312 | 144 | 80.214 | -2.275 | 2.265 | 53.223 |
| regular | ResEWMA6h25-8B-shift1 | 36,729,765 | 366 | 81.039 | 0.000 | 1.144 | 35.421 |
| regular | DiurnalBin-Asym-4B/42d | 36,729,765 | 366 | 81.204 | 0.000 | 1.231 | 36.839 |
| regular | Rolling-28d-Asym | 36,729,765 | 366 | 82.363 | 0.000 | 1.662 | 44.705 |
| regular | Rolling-28d-Sym | 36,729,765 | 366 | 82.489 | 0.000 | 1.734 | 46.002 |

| 对照 | 层或工况 | 指标 | 配对点数 | 发布日 | 降幅 % 或覆盖差 pp | 95% CI | p_Holm |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DiurnalBin-Asym-4B/42d | high_price | normalized_cost10 | 999,972 | 299 | +13.665 | [+10.533, +17.224] | 0.04948 |
| DiurnalBin-Asym-4B/42d | high_price | normalized_shortfall | 999,972 | 299 | +19.962 | [+8.987, +30.074] | 0.04948 |
| DiurnalBin-Asym-4B/42d | negative_price | normalized_cost10 | 8,297,964 | 356 | +2.428 | [+1.864, +3.035] | 0.04948 |
| DiurnalBin-Asym-4B/42d | negative_price | normalized_shortfall | 8,297,964 | 356 | +3.895 | [+1.836, +6.015] | 0.04948 |
| DiurnalBin-Asym-4B/42d | ramp | normalized_cost10 | 2,542,563 | 366 | +5.097 | [+3.607, +6.581] | 0.04948 |
| DiurnalBin-Asym-4B/42d | ramp | normalized_shortfall | 2,542,563 | 366 | +6.260 | [+2.952, +9.562] | 0.04948 |
| DiurnalBin-Asym-4B/42d | high_load_day | normalized_cost10 | 4,503,312 | 144 | +4.451 | [+3.313, +5.579] | 0.04948 |
| DiurnalBin-Asym-4B/42d | high_load_day | normalized_shortfall | 4,503,312 | 144 | +11.218 | [+7.746, +14.254] | 0.04948 |
| DiurnalBin-Asym-4B/42d | regular | normalized_cost10 | 36,729,765 | 366 | +3.849 | [+3.360, +4.370] | 0.04948 |
| DiurnalBin-Asym-4B/42d | regular | normalized_shortfall | 36,729,765 | 366 | +7.014 | [+4.516, +9.323] | 0.04948 |
| Rolling-28d-Asym | high_price | normalized_cost10 | 999,972 | 299 | +23.737 | [+21.387, +26.039] | 0.04948 |
| Rolling-28d-Asym | high_price | normalized_shortfall | 999,972 | 299 | +38.262 | [+32.722, +43.025] | 0.04948 |
| Rolling-28d-Asym | negative_price | normalized_cost10 | 8,297,964 | 356 | +11.682 | [+10.512, +12.854] | 0.04948 |
| Rolling-28d-Asym | negative_price | normalized_shortfall | 8,297,964 | 356 | +37.531 | [+35.407, +39.786] | 0.04948 |
| Rolling-28d-Asym | ramp | normalized_cost10 | 2,542,563 | 366 | +19.079 | [+17.773, +20.407] | 0.04948 |
| Rolling-28d-Asym | ramp | normalized_shortfall | 2,542,563 | 366 | +37.199 | [+35.141, +39.104] | 0.04948 |
| Rolling-28d-Asym | high_load_day | normalized_cost10 | 4,503,312 | 144 | +21.890 | [+19.796, +23.674] | 0.04948 |
| Rolling-28d-Asym | high_load_day | normalized_shortfall | 4,503,312 | 144 | +41.831 | [+38.044, +45.315] | 0.04948 |
| Rolling-28d-Asym | regular | normalized_cost10 | 36,729,765 | 366 | +20.767 | [+19.908, +21.692] | 0.04948 |
| Rolling-28d-Asym | regular | normalized_shortfall | 36,729,765 | 366 | +31.141 | [+28.070, +34.022] | 0.04948 |
| Rolling-28d-Sym | high_price | normalized_cost10 | 999,972 | 299 | +22.973 | [+20.416, +25.343] | 0.04948 |
| Rolling-28d-Sym | high_price | normalized_shortfall | 999,972 | 299 | +36.025 | [+30.628, +40.909] | 0.04948 |
| Rolling-28d-Sym | negative_price | normalized_cost10 | 8,297,964 | 356 | +12.808 | [+11.509, +14.093] | 0.04948 |
| Rolling-28d-Sym | negative_price | normalized_shortfall | 8,297,964 | 356 | +38.435 | [+36.167, +40.818] | 0.04948 |
| Rolling-28d-Sym | ramp | normalized_cost10 | 2,542,563 | 366 | +19.975 | [+18.676, +21.312] | 0.04948 |
| Rolling-28d-Sym | ramp | normalized_shortfall | 2,542,563 | 366 | +37.805 | [+35.782, +39.787] | 0.04948 |
| Rolling-28d-Sym | high_load_day | normalized_cost10 | 4,503,312 | 144 | +24.912 | [+22.424, +27.450] | 0.04948 |
| Rolling-28d-Sym | high_load_day | normalized_shortfall | 4,503,312 | 144 | +46.173 | [+41.560, +50.642] | 0.04948 |
| Rolling-28d-Sym | regular | normalized_cost10 | 36,729,765 | 366 | +23.002 | [+22.238, +23.814] | 0.04948 |
| Rolling-28d-Sym | regular | normalized_shortfall | 36,729,765 | 366 | +34.006 | [+30.951, +36.882] | 0.04948 |
| DiurnalBin-Asym-4B/42d | high_price | coverage | 999,972 | 299 | +0.827 | [-0.614, +3.093] | 1.00000 |
| DiurnalBin-Asym-4B/42d | negative_price | coverage | 8,297,964 | 356 | +0.298 | [+0.096, +0.526] | 0.10495 |
| DiurnalBin-Asym-4B/42d | ramp | coverage | 2,542,563 | 366 | -0.400 | [-0.835, +0.027] | 0.75862 |
| DiurnalBin-Asym-4B/42d | high_load_day | coverage | 4,503,312 | 144 | -0.163 | [-0.495, +0.231] | 1.00000 |
| DiurnalBin-Asym-4B/42d | regular | coverage | 36,729,765 | 366 | -0.164 | [-0.342, +0.011] | 0.75862 |
| Rolling-28d-Asym | high_price | coverage | 999,972 | 299 | +0.918 | [-0.874, +3.571] | 1.00000 |
| Rolling-28d-Asym | negative_price | coverage | 8,297,964 | 356 | +6.964 | [+6.079, +7.840] | 0.04948 |
| Rolling-28d-Asym | ramp | coverage | 2,542,563 | 366 | +7.481 | [+6.847, +8.068] | 0.04948 |
| Rolling-28d-Asym | high_load_day | coverage | 4,503,312 | 144 | -0.081 | [-0.583, +0.411] | 1.00000 |
| Rolling-28d-Asym | regular | coverage | 36,729,765 | 366 | -1.323 | [-1.898, -0.781] | 0.04948 |
| Rolling-28d-Sym | high_price | coverage | 999,972 | 299 | +0.826 | [-0.807, +3.153] | 1.00000 |
| Rolling-28d-Sym | negative_price | coverage | 8,297,964 | 356 | +7.256 | [+6.423, +8.095] | 0.04948 |
| Rolling-28d-Sym | ramp | coverage | 2,542,563 | 366 | +6.736 | [+6.041, +7.373] | 0.04948 |
| Rolling-28d-Sym | high_load_day | coverage | 4,503,312 | 144 | -0.740 | [-1.467, -0.045] | 0.50975 |
| Rolling-28d-Sym | regular | coverage | 36,729,765 | 366 | -1.450 | [-2.044, -0.913] | 0.04948 |

## 冻结事件门控与端到端联合微调：三臂比较

验证于 2023H1，随后 2023H2 单次留出；三种子。冻结臂用约 1.2 万参数零初始化事件残差，乘法掩码在无事件窗强制归零。验证准入口径在记录中分别为 12/14 有效格与 12/16 总格，二者不可混用。端到端臂选定主干差分学习率 3e-5、无事件锚定蒸馏权重 1.0、活跃样本权重 2.0。


### 2023H2 一次性留出测试汇总（三随机种子均值±标准差）
| 对照臂 | 全窗 ALL_full (%) | 活跃事件窗 ALL_active (%) | 无事件窗 (%) | 无事件 最大绝对偏差 (MW) |
| --- | ---: | ---: | ---: | ---: |
| Arm0 纯数值冻结 `RH²-MoE-SG` | 5.5764±0.0200 | 5.6156±0.0162 | 5.4910 | 0.00000000 |
| Arm1 冻结主干+事件门控 (`FrozenSG-EG`) | 5.5742±0.0203 | 5.6124±0.0166 | 5.4910 | 0.00000000 |
| Arm2 端到端联合微调 (`E2E-Joint`) | 5.5699±0.0239 | 5.6079±0.0192 | 5.4871 | 712.5277 |

### B=9999 Phipson-Smyth 7 日循环区块配对自助检验（3 重 Holm 校正）
- `Arm2_vs_Arm0` [ALL_full]: `5.5699%` vs `5.5764%` (diff=`-0.0065` pp, 95%CI=`[-0.0117, -0.0006]`, z=`-2.31`, p_Holm=`0.0626`)
- `Arm2_vs_Arm0` [ALL_active]: `5.6079%` vs `5.6156%` (diff=`-0.0077` pp, 95%CI=`[-0.0148, 0.0003]`, z=`-2.02`, p_Holm=`0.0626`)
- `Arm2_vs_Arm0` [load_active]: `2.6394%` vs `2.6459%` (diff=`-0.0065` pp, 95%CI=`[-0.0114, -0.0022]`, z=`-2.79`, p_Holm=`0.0045`)
- `Arm2_vs_Arm1` [ALL_full]: `5.5699%` vs `5.5742%` (diff=`-0.0043` pp, 95%CI=`[-0.0089, 0.0008]`, z=`-1.71`, p_Holm=`0.2026`)
- `Arm2_vs_Arm1` [ALL_active]: `5.6079%` vs `5.6124%` (diff=`-0.0045` pp, 95%CI=`[-0.0103, 0.0022]`, z=`-1.39`, p_Holm=`0.2026`)
- `Arm2_vs_Arm1` [load_active]: `2.6394%` vs `2.6422%` (diff=`-0.0028` pp, 95%CI=`[-0.005, -0.0003]`, z=`-2.29`, p_Holm=`0.0951`)
- `Arm1_vs_Arm0` [ALL_full]: `5.5742%` vs `5.5764%` (diff=`-0.0022` pp, 95%CI=`[-0.0043, -0.0003]`, z=`-2.17`, p_Holm=`0.0370`)
- `Arm1_vs_Arm0` [ALL_active]: `5.6124%` vs `5.6156%` (diff=`-0.0033` pp, 95%CI=`[-0.0063, -0.0005]`, z=`-2.18`, p_Holm=`0.0370`)
- `Arm1_vs_Arm0` [load_active]: `2.6422%` vs `2.6459%` (diff=`-0.0037` pp, 95%CI=`[-0.007, -0.001]`, z=`-2.47`, p_Holm=`0.0129`)

端到端对冻结门控的全窗、活跃窗增量未达显著（Holm p=0.2026），无事件最大漂移 712.53 MW。冻结门控相对纯数值全窗改善 0.0022 pp，且保留逐点恒等。
