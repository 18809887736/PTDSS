# 中广核电力交易辅助决策系统 — GitHub 可利用开源项目调研

> 依据：《000-中广核电力交易辅助决策系统项目需求规格说明书V2.1.md》（41 个业务事件 + 补充规约）
>
> 调研日期：2026-12-16。Star 数、协议、最近更新时间通过 GitHub API 获取，会随时间变化，引用前请复核。

## 1. 结论

GitHub 上**没有可直接拿来用的、面向国内发电侧的电力交易辅助决策系统**。中文关键词的搜索结果多为无关仓库或区块链 Demo；英文领域项目多为论文代码，市场规则以欧洲、澳洲为主。

可行路线：**开源后台框架做底座 + 成熟组件解决图表 / OCR / 预测 / 优化 + 自研业务规则与交易算法。**

底座选型：**ruoyi-vue-pro `master` 分支（Spring Boot 2.7.18 / JDK 8）+ yudao-ui-admin-vben（vben5 + Ant Design Vue）**，依据见第 5 节。

## 2. 需求硬约束（来自设计约束与信息安全需求表）

- 前端：Vue.js 3.x + TypeScript + Ant Design Vue
- 后端：Spring Boot 2.7.x + MyBatis-Plus，RESTful + JSON，JWT 鉴权
- 数据库：MySQL 8.0，不允许跨模块直接读库
- 部署：Docker + Nginx，PDF 识别引擎独立部署
- 权限：RBAC + 数据权限（按机组 / 区域 / 交易类型 / 用户隔离）+ 审批流 + 操作日志（保留 180 天）
- 结算单 PDF 识别：≤10 秒/份，准确率 ≥95%

## 3. 图解

### 3.1 开源组件复用架构图

![开源组件复用架构图](docs/github-research/architecture.svg)

绿色为可直接复用的开源项目，橙色为需要自研的部分，下层支撑上层。底座、图表、采集、OCR 和通用算法基本都能用开源项目，**橙色一列是项目的核心工作量**：

- **前端**：买五卖五盘口，没有现成组件。
- **业务后台**：各省申报规则、合约逻辑，以及结算和复盘的计费口径（偏差回收、考核费用、滚动盈亏等）。
- **算法**：相似日匹配和报价策略模型。开源库只提供预测和求解工具，交易策略本身要自己做。
- **数据采集**：各省交易中心披露格式不同，每个省都要单独写解析规则。

### 3.2 业务流程闭环图

![业务流程闭环图](docs/github-research/business-loop.svg)

六个阶段首尾相连，结算复盘的结果通过模型优化和参数迭代反哺下一轮的预测与报价。各阶段对应关系如下：

| 阶段 | 业务事件 | 可复用开源项目 | 需自研 |
|---|---|---|---|
| 1 数据采集与治理 | 33 功率预测数据配置、34 分时段交易限价、37 网架图配置、38 机组配置、39 考核参数配置 | Scrapy、Playwright、DataX、DolphinScheduler | 各省披露格式解析规则 |
| 2 市场情报 | 1 市场信息披露、2 节点价格对比、3 市场出清概况、4 现货供需分析、5 省间现货披露、6 交易公告、7 交易日历、9 中长期行情、10 外送价格计算器、11 公众号披露、12 网架及热力图 | ECharts、vue-echarts、Leaflet / OpenLayers | 网架地图（需合规底图） |
| 3 智能决策 | 8 相似日管理、13 合约管理、14 合约分析、15 现货价差预测、16 现货电价预测、17 现货报价策略 | LightGBM、XGBoost、Nixtla、epftoolbox、Pyomo + HiGHS | 相似日匹配、报价策略模型 |
| 4 交易申报 | 18 省内现货申报、19 省间现货申报、20 集中竞价申报、21 滚动撮合申报、22 挂牌交易申报 | KLineChart、Flowable、xxl-job | 买五卖五盘口、各省申报规则、定时申报 |
| 5 出清跟踪 | 23 中长期交易出清、24 省内现货出清、25 省间现货出清 | ECharts、vxe-table | 出清数据口径 |
| 6 结算复盘 | 26 对标分析、27 结算单管理、28 结算单分类汇总、29 中长期策略复盘、30 省间现货复盘、31 省内现货复盘、32 预测功率调整复盘、35 电费结算单填报、36 结算科目数据维护 | pdfplumber、Camelot、PaddleOCR、Apache POI | 结算单模板解析、偏差回收 / 考核 / 滚动盈亏计费逻辑 |
| 平台基础 | 40 用户管理、41 角色管理 | ruoyi-vue-pro（`master`）+ yudao-ui-admin-vben、Flowable | — |

> 归类说明：配置类事件（33–34、37–39）为全流程提供基础参数，归入数据采集与治理；对标分析（26）归入结算复盘。如内部划分不同可调整。

## 4. 可利用项目清单

### 4.1 后台底座（用户、角色、权限、审批、日志，业务事件 40、41）

| 项目 | Star | 协议 | 适配说明 |
|---|---|---|---|
| **[YunaiV/ruoyi-vue-pro](https://github.com/YunaiV/ruoyi-vue-pro)（芋道）** | 41.0k | MIT | **推荐底座**：RBAC、数据权限、Flowable 审批流、操作日志齐全；`master` 分支即 Spring Boot 2.7.18，按月发布 |
| [yudaocode/yudao-ui-admin-vben](https://github.com/yudaocode/yudao-ui-admin-vben) | 939 | MIT | ruoyi-vue-pro 配套前端，vben5 + Vue3 + Ant Design Vue |
| [jeecgboot/JeecgBoot](https://github.com/jeecgboot/JeecgBoot) | 48.8k | Apache-2.0 | 备选：Vue3 + Ant Design Vue + Spring Boot + MyBatis-Plus，低代码、数据权限、多租户、报表。主线已升到 Spring Boot 4.1；2.7 分支 `springboot2` 停在 3.8.3，2025-11 后未更新 |
| [yangzongzhuan/RuoYi-Vue3](https://github.com/yangzongzhuan/RuoYi-Vue3) | 6.8k | MIT | 轻量，但前端为 Element Plus，与 Ant Design Vue 要求不符 |
| [vbenjs/vue-vben-admin](https://github.com/vbenjs/vue-vben-admin) | 33.9k | MIT | 纯前端底座，v5 支持 Ant Design Vue |
| [flowable/flowable-engine](https://github.com/flowable/flowable-engine) | 9.7k | Apache-2.0 | 超阈值申报需主管审批等审批流 |

### 4.2 前端组件（市场分析、出清、复盘等页面）

| 需求点 | 推荐项目 | Star / 协议 |
|---|---|---|
| 96 点曲线、柱图、散点图（价格与竞价空间相关性）、箱线（Q1/Q3 价差） | [apache/echarts](https://github.com/apache/echarts) + [ecomfe/vue-echarts](https://github.com/ecomfe/vue-echarts) | 68.0k Apache-2.0 / 10.8k MIT |
| 滚动撮合 K 线（事件 21） | [klinecharts/KLineChart](https://github.com/klinecharts/KLineChart) | 4.4k Apache-2.0 |
| K 线备选 | [tradingview/lightweight-charts](https://github.com/tradingview/lightweight-charts) | 18.3k Apache-2.0，须保留 TradingView 署名 |
| 聚合维度表、合约分析、结算汇总等大表格 | [x-extends/vxe-table](https://github.com/x-extends/vxe-table) | 8.6k MIT |
| 网架图、热力图（事件 12、37） | ECharts geo / lines / heatmap；地图选点用 [Leaflet](https://github.com/Leaflet/Leaflet) 或 [OpenLayers](https://github.com/openlayers/openlayers) | 46.1k / 12.7k BSD-2-Clause |

注意：买五卖五盘口无现成组件需自研；网架地图须使用合规底图（如天地图，带审图号），不要使用来源不明的 GeoJSON。

### 4.3 数据采集与调度（文档中大量“取爬虫”数据）

| 需求点 | 推荐项目 | 说明 |
|---|---|---|
| 交易中心披露页、公告、公众号采集 | [scrapy/scrapy](https://github.com/scrapy/scrapy)（65.9k BSD-3）+ [microsoft/playwright-python](https://github.com/microsoft/playwright-python)（15.2k Apache-2.0） | 交易中心页面多为 JS 动态渲染，部分需 UKey 登录 |
| SIS、合约系统数据同步 | [alibaba/DataX](https://github.com/alibaba/DataX)（17.4k） | 批量 ETL，协议需核实 |
| 采集、清洗、预测任务编排 | [apache/dolphinscheduler](https://github.com/apache/dolphinscheduler)（14.6k Apache-2.0） | 有 DAG 依赖时使用 |
| 定时申报、定时任务 | [xuxueli/xxl-job](https://github.com/xuxueli/xxl-job)（30.7k） | GPL-3.0，交付客户前需评估协议 |

### 4.4 电费结算单 PDF 识别（事件 27、35、36，验收重点）

| 项目 | Star / 协议 | 用法 |
|---|---|---|
| [jsvine/pdfplumber](https://github.com/jsvine/pdfplumber) | 11.0k MIT | 电子版 PDF 直接解析文字和表格，速度和准确率最好，易达 ≤10 秒/份、≥95% 指标 |
| [camelot-dev/camelot](https://github.com/camelot-dev/camelot) | 3.9k MIT | 带线框表格解析 |
| [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | 94.5k Apache-2.0 | 扫描件 / 图片，独立部署为 OCR 服务 |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | 85.2k 自定义协议 | 商用前需核实协议 |
| [apache/poi](https://github.com/apache/poi) | Apache-2.0 | Excel 导入导出（需求已指定） |

alibaba/easyexcel 已于 2024 年归档，新项目不建议使用。

### 4.5 预测算法（现货电价、价差、出力、负荷预测，事件 9、15、16、32）

| 类别 | 推荐项目 | Star / 协议 |
|---|---|---|
| 主力基线（气象、竞价空间、负荷等特征） | [LightGBM](https://github.com/lightgbm-org/LightGBM) / [XGBoost](https://github.com/dmlc/xgboost) | 19.1k MIT / 29.1k Apache-2.0 |
| 工程化预测框架（概率区间，可用于“置信度”） | Nixtla [statsforecast](https://github.com/Nixtla/statsforecast) / [mlforecast](https://github.com/Nixtla/mlforecast) / [neuralforecast](https://github.com/Nixtla/neuralforecast) | 5.0k / 1.3k / 4.3k Apache-2.0 |
| 统一预测接口 | [unit8co/darts](https://github.com/unit8co/darts) | 9.6k Apache-2.0 |
| 电价预测专用基准（LEAR / DNN 及评估方法） | [jeslago/epftoolbox](https://github.com/jeslago/epftoolbox) | 423 Apache-2.0 |
| 零样本基础模型（新场站数据少时） | [google-research/timesfm](https://github.com/google-research/timesfm)、[amazon-science/chronos-forecasting](https://github.com/amazon-science/chronos-forecasting) | 36.4k / 6.6k Apache-2.0 |
| 光伏物理模型 | [pvlib/pvlib-python](https://github.com/pvlib/pvlib-python) | 1.8k BSD-3 |
| 风电零样本预测 | [shiyu-coder/WindFM](https://github.com/shiyu-coder/WindFM) | 127 MIT |
| 算法服务化与模型版本管理 | [fastapi/fastapi](https://github.com/fastapi/fastapi) + [mlflow/mlflow](https://github.com/mlflow/mlflow) | 105k MIT / 29.2k Apache-2.0 |

相似日匹配（事件 8）无专门成熟库，建议按特征加权距离自研。open-meteo 为 AGPL-3.0 且免费接口仅限非商用，不适用；需求本身规定使用第三方商业气象服务。

### 4.6 报价策略、储能与仿真（事件 17、18、29–31）

| 用途 | 推荐项目 | Star / 协议 |
|---|---|---|
| 储能充放电、报价优化建模（MILP） | [Pyomo](https://github.com/Pyomo/pyomo) + [HiGHS](https://github.com/ERGO-Code/HiGHS) | 2.6k / 2.0k MIT |
| 优化建模备选 | [google/or-tools](https://github.com/google/or-tools) | 14.7k Apache-2.0 |
| 策略仿真与回测 | [assume-framework/assume](https://github.com/assume-framework/assume) | 133 MIT |
| 出清与机组组合仿真 | [PyPSA](https://github.com/PyPSA/PyPSA)、[PowNet](https://github.com/Critical-Infrastructure-Systems-Lab/PowNet) | 2.3k MIT / 95 MIT |
| 强化学习报价（探索性） | [stable-baselines3](https://github.com/DLR-RM/stable-baselines3) + [Gymnasium](https://github.com/Farama-Foundation/Gymnasium) | 14.1k / 12.9k MIT |

### 4.7 国内电力市场相关小项目（仅参考思路）

| 项目 | 说明 |
|---|---|
| [ShengPan888/electricity-storage-trading](https://github.com/ShengPan888/electricity-storage-trading)（MIT） | 蒙西现货：LightGBM 电价预测、储能约束调度、回测复盘，与事件 16、17、31 最接近 |
| [caolei0830/Shanxi-Power-Market-Trading-Risk-Sandbox](https://github.com/caolei0830/Shanxi-Power-Market-Trading-Risk-Sandbox) | 山西现货、负电价、储能套利模拟，无协议 |
| [coolhz1/ningxia-power-market-research](https://github.com/coolhz1/ningxia-power-market-research) | 宁夏现货预测与储能报价调研，无协议 |
| [BillChen24/scrapeAll](https://github.com/BillChen24/scrapeAll) | 国内电力市场数据采集，无协议 |
| [XM-Vance/OpenPTS](https://github.com/XM-Vance/OpenPTS)（MIT） | 开放式电力交易系统骨架，但技术栈为 Go + Next.js，与需求不符 |

以上项目 Star 很少，未逐个审查代码质量；无协议项目不能复用代码。

## 5. 后台底座选型（二选一）

### 5.1 为什么只能二选一

JeecgBoot 与 ruoyi-vue-pro 在代码上没有关系：ruoyi-vue-pro 是芋道（YunaiV）在若依（RuoYi）基础上全部重写的增强版，JeecgBoot 是 JEECG 团队的独立产品。两者的用户 / 角色 / 菜单 / 字典表结构、认证鉴权、数据权限实现、前端请求封装与路由各成一套，不能合并使用。

做法：选定一个作底座，另一个只作设计参考。Flowable、ECharts、vxe-table 等独立组件与底座无关，两边都能接入。

### 5.2 分支核查（2026-12-16，读取各分支 pom.xml）

**ruoyi-vue-pro**（默认分支 `master`）

| 分支 | Spring Boot | JDK | 最近提交 |
|---|---|---|---|
| **`master`** | **2.7.18** | 1.8 | 2026-12-13 |
| `master-jdk17` | 3.5.16 | 17 | 2026-12-13 |
| `master-jdk25` | 4.1.2 | 25 | 2026-12-13 |
| `develop`、`feature/*` | 3.3 – 4.1 | 17 / 21 | 已停止更新 |

- 三条主线每月同步发布，最新 2.7 线标签为 `v2026.11(jdk8/11)`，功能与其他两条线一致。
- 前端：`yudaocode/yudao-ui-admin-vben` 的 `master` 分支（vben5 + Ant Design Vue，MIT，最近更新 2026-12-04）。

**JeecgBoot**（默认分支 `main`）

| 分支 | Spring Boot | JeecgBoot 版本 | 最近提交 |
|---|---|---|---|
| `main` | 4.1.0 | 3.9.6 | 2026-12-02 |
| **`springboot2`** | **2.7.18** | 3.8.3 | **2025-11-28** |
| `springboot3-satoken` / `springboot3_sas` | 3.5.5 | 3.9.1 | 2026-03 |

- 2.7 线停在 3.8.3，落后主线多个版本，后续功能和安全修复未合入；历史标签 `v3.8.2last_springboot2`、`v3.7.4` 同为 2.7.18。
- 2.7 分支的 `java.version` 为 17，运行需 JDK 17。
- 前端在同仓库 `jeecgboot-vue3/` 目录；独立仓库 `JeecgBoot-vue3` 自 2024 年起未更新。

### 5.3 结论

在 Spring Boot 2.7 约束下，选 **ruoyi-vue-pro `master` + yudao-ui-admin-vben**：

1. 2.7 是其主线之一，持续按月发布；JeecgBoot 的 2.7 分支已停更约一年。
2. 若甲方同意升级，可平滑切换到 `master-jdk17`（Spring Boot 3.5），代码结构相同，迁移成本低。
3. PTDSS 核心工作量在申报、结算、复盘计费等手写业务逻辑，低代码帮助有限；ruoyi-vue-pro 的 BPM 审批流、操作日志、数据权限更贴合需求。
4. 2.7.18 是 Spring Boot 2.x 最后一个开源版本，上游已不再修复漏洞，无论选哪个底座都需与甲方确认安全风险（见第 6 节）。

## 6. 风险与注意事项

1. **Spring Boot 2.7 已于 2023 年 11 月停止开源维护**，与信息安全表“无已知高危 CVE、通过安全扫描”的要求冲突，建议与甲方确认能否升级到 3.x。
2. **协议**：GPL / AGPL 项目（xxl-job、TDengine、open-meteo）及 NOASSERTION 项目（MinerU、DataX、DataEase）在交付客户前需逐个确认。
3. **数据采集合规**：爬取交易中心数据须遵守平台规定；涉及 UKey 登录的，建议走官方接口。

## 7. 后续待办

- [x] 核查 JeecgBoot、ruoyi-vue-pro 分支，确认符合 Spring Boot 2.7 + Ant Design Vue 约束的分支（见第 5 节）
- [ ] 克隆 ruoyi-vue-pro `master` + yudao-ui-admin-vben，验证 Docker + MySQL 8 部署
- [ ] 逐个审查 4.7 国内项目代码，评估可参考程度
- [ ] 与甲方确认 Spring Boot 版本及开源协议要求
