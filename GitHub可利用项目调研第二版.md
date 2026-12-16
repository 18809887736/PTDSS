# 中广核电力交易辅助决策系统 — GitHub 可利用开源项目调研（第二版）

> 依据：《000-中广核电力交易辅助决策系统项目需求规格说明书V2.1.md》（41 个业务事件 + 补充规约）
>
> 调研日期：2026-12-16。Star 数、协议、最近更新时间通过 GitHub API 获取，会随时间变化，引用前请复核。

## 0. 与第一版的区别

| 项目 | 第一版 | 第二版 |
|---|---|---|
| 技术栈范围 | 限定 Vue3 + Ant Design Vue、Spring Boot 2.7、MySQL 8 | **不限技术栈与版本**：Java / Python / Go / TypeScript（Vue、React）/ Rust / Julia / C# 等均纳入 |
| 检索方式 | 关键词搜索 | 关键词 + GitHub topic（electricity-market、energy-trading、power-market、electricity-price-forecasting、energy-markets、power-systems-analysis、energy-system-modelling、renewable-energy-forecasting） |
| 新增重点 | — | 国内现货电价预测工具、量化交易与撮合引擎、电力报价与回测库、ETRM、多维分析表、交易日历、地理可视化、填报表格、更多 OCR / 采集 / 编排 / 时序库 |

第一版文档《GitHub可利用项目调研.md》保留不变；本文为合并后的完整版，可独立阅读。

## 1. 结论

1. **GitHub 上仍没有可直接拿来用的、面向国内发电侧的完整电力交易辅助决策系统。** 中文关键词结果多为无关仓库或区块链 Demo；英文领域项目多为论文代码，规则以欧洲、美国、澳洲市场为主。
2. 可行路线不变：**开源后台底座 + 成熟组件（图表 / 表格 / OCR / 采集 / 预测 / 优化）+ 自研各省业务规则与交易算法。**
3. 不限版本后的三处变化：
   - **电价预测**有了国内起点：[ronaldowzy/price_forecast](https://github.com/ronaldowzy/price_forecast)（山东 15 分钟实时电价，含采集、训练、预测、回测、Excel 报告）。
   - **滚动撮合、报价、复盘**可参考 vnpy、exchange-core、nexa-bidkit、nexa-backtest，第一版中这部分基本只能自研。
   - **交易日历、网架热力图、多维聚合表、填报页**有更合适的组件：FullCalendar、AntV L7、AntV S2 / VTable、Univer。
4. 后台底座不再受 Spring Boot 2.7 限制，**JeecgBoot 主线（Spring Boot 4.1 / JDK 17 / 原生 Ant Design Vue）与 ruoyi-vue-pro `master-jdk17` / `master-jdk25` 均可选**，见第 4 节。

## 2. 图解

### 2.1 开源组件复用架构图

![开源组件复用架构图（第二版）](docs/github-research/architecture-v2.svg)

### 2.2 业务流程闭环图

![业务流程闭环图（第二版）](docs/github-research/business-loop-v2.svg)

> 第二版图已加入 price_forecast、AntV L7 / S2、FullCalendar、Univer、exchange-core、Temporal、docling、RapidOCR 等组件；绿色为可复用开源，橙色为需自研（副标题为可参考的项目）。底座选型以第 4 节为准。
>
> 第一版图（`architecture.svg`、`business-loop.svg`）保留不变，供《GitHub可利用项目调研.md》引用。

## 3. 业务环节 × 可复用项目对照

| 阶段 | 业务事件 | 可复用开源项目（★ 为第二版新增） | 需自研 |
|---|---|---|---|
| 1 数据采集与治理 | 33 功率预测数据配置、34 分时段交易限价、37 网架图配置、38 机组配置、39 考核参数配置 | Scrapy、Playwright、★Crawlee、★crawl4ai、★gridstatus（架构参考）、DataX、★SeaTunnel、DolphinScheduler、★Airflow / Prefect / Dagster、★IoTDB / QuestDB / DuckDB | 各省交易中心披露格式解析器 |
| 2 市场情报 | 1 市场信息披露、2 节点价格对比、3 市场出清概况、4 现货供需分析、5 省间现货披露、6 交易公告、7 交易日历、9 中长期行情、10 外送价格计算器、11 公众号披露、12 网架及热力图 | ECharts、★AntV G2 / VChart、★FullCalendar（事件 7）、★AntV L7 / MapLibre（事件 12）、Leaflet / OpenLayers、★wechat-article-exporter（事件 11） | 外送价格正算 / 反算规则、合规底图 |
| 3 智能决策 | 8 相似日管理、13 合约管理、14 合约分析、15 现货价差预测、16 现货电价预测、17 现货报价策略 | ★price_forecast、LightGBM / XGBoost、Nixtla、epftoolbox、TimesFM / Chronos / ★granite-tsfm、★OpenSTEF、Pyomo + HiGHS、★emhass、★AntV S2 / VTable（事件 14）、★vnpy（策略模板参考）、★leanetrm（合约 / 仓位建模参考） | 相似日匹配、报价策略模型、各省价格修正规则 |
| 4 交易申报 | 18 省内现货申报、19 省间现货申报、20 集中竞价申报、21 滚动撮合申报、22 挂牌交易申报 | KLineChart、★exchange-core（撮合 / 盘口参考）、★nexa-bidkit（报价曲线结构参考）、Flowable / ★warm-flow、xxl-job / ★Temporal（定时申报） | 买五卖五盘口、各省申报格式、申报对接 |
| 5 出清跟踪 | 23 中长期交易出清、24 省内现货出清、25 省间现货出清 | ECharts、vxe-table、★VTable | 出清数据口径 |
| 6 结算复盘 | 26 对标分析、27 结算单管理、28 结算单分类汇总、29 中长期策略复盘、30 省间现货复盘、31 省内现货复盘、32 预测功率调整复盘、35 电费结算单填报、36 结算科目数据维护 | pdfplumber、Camelot、★tabula-java、★docling、PaddleOCR / ★RapidOCR、Apache POI、★Univer（事件 35）、★AntV S2（聚合维度拖拽）、★nexa-backtest、★DuckDB（聚合计算） | 结算单模板解析、偏差回收 / 考核 / 滚动盈亏计费逻辑 |
| 平台基础 | 40 用户管理、41 角色管理 | JeecgBoot / ruoyi-vue-pro / ★gin-vue-admin / ★fastapi-best-architecture | — |

## 4. 后台底座（不限版本）

### 4.1 Java 底座分支核查（2026-12-16，读取各分支 pom.xml）

| 项目 | 分支 | Spring Boot | JDK | 最近提交 |
|---|---|---|---|---|
| [jeecgboot/JeecgBoot](https://github.com/jeecgboot/JeecgBoot)（48.8k，Apache-2.0） | `main`（3.9.6） | 4.1.0 | 17 | 2026-12-02 |
| | `springboot3-satoken` / `springboot3_sas`（3.9.1） | 3.5.5 | 17 | 2026-03 |
| | `springboot2`（3.8.3） | 2.7.18 | 17 | 2025-11-28 |
| [YunaiV/ruoyi-vue-pro](https://github.com/YunaiV/ruoyi-vue-pro)（41.0k，MIT） | `master` | 2.7.18 | 8 | 2026-12-13 |
| | `master-jdk17` | 3.5.16 | 17 | 2026-12-13 |
| | `master-jdk25` | 4.1.2 | 25 | 2026-12-13 |

- JeecgBoot 前端在同仓库 `jeecgboot-vue3/`（Vue3 + Ant Design Vue），低代码能力强（在线表单、报表、大屏）。
- ruoyi-vue-pro 三条主线每月同步发布；前端 [yudaocode/yudao-ui-admin-vben](https://github.com/yudaocode/yudao-ui-admin-vben)（939，MIT，vben5 + Ant Design Vue）或 [yudao-ui-admin-vue3](https://github.com/yudaocode/yudao-ui-admin-vue3)（4.0k，MIT，Element Plus）。
- 两者代码无关、基础设施各成一套，只能二选一作底座。

### 4.2 其他技术栈底座

| 技术栈 | 项目 | Star / 协议 | 说明 |
|---|---|---|---|
| Java | [dromara/RuoYi-Vue-Plus](https://github.com/dromara/RuoYi-Vue-Plus) | 2.9k MIT | 多租户，集成 Sa-Token、WarmFlow |
| Go | [flipped-aurora/gin-vue-admin](https://github.com/flipped-aurora/gin-vue-admin) | 25.2k Apache-2.0 | Gin + Vue3 |
| Go | [go-admin-team/go-admin](https://github.com/go-admin-team/go-admin) | 12.9k MIT | Gin + Vue |
| Python | [fastapi-practices/fastapi-best-architecture](https://github.com/fastapi-practices/fastapi-best-architecture) | 2.6k MIT | 与算法服务统一语言 |
| Python | [insistence/RuoYi-FastAPI](https://github.com/insistence/RuoYi-FastAPI) | 1.6k MIT | 若依 FastAPI 版，含代码生成 |
| Python | [huge-dream/django-vue3-admin](https://github.com/huge-dream/django-vue3-admin) | 817 Apache-2.0 | Django + Vue3 |
| C# | [abpframework/abp](https://github.com/abpframework/abp) | 14.5k LGPL-3.0 | .NET 企业框架 |
| 前端（Vue3） | [vbenjs/vue-vben-admin](https://github.com/vbenjs/vue-vben-admin)、[soybeanjs/soybean-admin](https://github.com/soybeanjs/soybean-admin)、[pure-admin/vue-pure-admin](https://github.com/pure-admin/vue-pure-admin) | 33.9k / 15.4k / 20.8k，均 MIT | |
| 前端（React） | [ant-design/ant-design-pro](https://github.com/ant-design/ant-design-pro)、[refinedev/refine](https://github.com/refinedev/refine) | 39.0k / 36.1k，均 MIT | |
| 低代码 | [appsmithorg/appsmith](https://github.com/appsmithorg/appsmith)、[nocobase/nocobase](https://github.com/nocobase/nocobase) | 41.4k Apache-2.0 / 25.3k 协议需核实 | 适合配置、维护类页面 |
| 审批流 | [flowable/flowable-engine](https://github.com/flowable/flowable-engine)、[dromara/warm-flow](https://github.com/dromara/warm-flow) | 9.7k / 648，均 Apache-2.0 | 超阈值申报审批 |

### 4.3 选型建议

| 看重的方面 | 建议 |
|---|---|
| 前端原生 Ant Design Vue、配置类页面多、想用低代码提效 | JeecgBoot `main` |
| 业务逻辑复杂（申报、复盘计费）、BPM 规范、MIT 协议 | ruoyi-vue-pro `master-jdk17` + yudao-ui-admin-vben |
| 后端与算法统一用 Python，团队偏数据 / 算法 | fastapi-best-architecture，算法服务同进程或同仓库 |

若甲方坚持 Spring Boot 2.7，则只有 ruoyi-vue-pro `master` 仍在维护（JeecgBoot `springboot2` 已停更约一年）。

## 5. 可利用项目清单

### 5.1 前端组件

| 需求点 | 项目 | Star / 协议 |
|---|---|---|
| 96 点曲线、柱图、散点、箱线 | [apache/echarts](https://github.com/apache/echarts) + [ecomfe/vue-echarts](https://github.com/ecomfe/vue-echarts) | 68.0k Apache-2.0 / 10.8k MIT |
| 图表备选 | [antvis/G2](https://github.com/antvis/G2)、[VisActor/VChart](https://github.com/VisActor/VChart) | 12.7k / 1.9k MIT |
| 滚动撮合 K 线（事件 21） | [klinecharts/KLineChart](https://github.com/klinecharts/KLineChart)、[tradingview/lightweight-charts](https://github.com/tradingview/lightweight-charts) | 4.4k / 18.3k Apache-2.0（后者须保留署名） |
| 普通大表格 | [x-extends/vxe-table](https://github.com/x-extends/vxe-table) | 8.6k MIT |
| 多维交叉分析表（聚合维度拖拽，事件 14、28–32） | ★[antvis/S2](https://github.com/antvis/S2)、★[VisActor/VTable](https://github.com/VisActor/VTable) | 1.7k / 3.7k MIT |
| 类 Excel 填报（事件 35、36） | ★[dream-num/univer](https://github.com/dream-num/univer) | 32.7k Apache-2.0 |
| 交易日历（事件 7） | ★[fullcalendar/fullcalendar](https://github.com/fullcalendar/fullcalendar) | 20.8k MIT |
| 网架图、热力图（事件 12、37） | ★[antvis/L7](https://github.com/antvis/L7)、★[maplibre/maplibre-gl-js](https://github.com/maplibre/maplibre-gl-js)、[Leaflet](https://github.com/Leaflet/Leaflet)、[OpenLayers](https://github.com/openlayers/openlayers)、[deck.gl](https://github.com/visgl/deck.gl)、★[kepler.gl](https://github.com/keplergl/kepler.gl) | 4.1k MIT / 12.3k 协议需核实 / 46.1k BSD-2 / 12.7k BSD-2 / 14.9k MIT / 12.1k MIT |
| 拓扑 / 关系图 | [antvis/X6](https://github.com/antvis/X6)、★[antvis/G6](https://github.com/antvis/G6) | 6.8k / 12.4k MIT |

注意：买五卖五盘口需自研；网架地图须用合规底图（如天地图，带审图号）。

### 5.2 数据采集、集成与调度

| 类别 | 项目 | Star / 协议 | 说明 |
|---|---|---|---|
| 网页采集 | [scrapy/scrapy](https://github.com/scrapy/scrapy) | 65.9k BSD-3 | 静态页 |
| 动态页 | [microsoft/playwright-python](https://github.com/microsoft/playwright-python)、★[apify/crawlee-python](https://github.com/apify/crawlee-python)、★[apify/crawlee](https://github.com/apify/crawlee)（Node） | 15.2k / 9.7k / 26.8k Apache-2.0 | 交易中心 JS 渲染页面 |
| 动态页 | ★[unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | 89.0k Apache-2.0 | 提取结构化内容 |
| 动态页 | ★[g1879/DrissionPage](https://github.com/g1879/DrissionPage) | 12.6k 自定义协议 | 商用前核实 |
| 公众号披露（事件 11） | ★[wechat-article/wechat-article-exporter](https://github.com/wechat-article/wechat-article-exporter) | 13.2k MIT | 可 Docker 私有部署 |
| 公众号披露 | ★[rachelos/we-mp-rss](https://github.com/rachelos/we-mp-rss) | 5.4k 协议需核实 | 公众号转 RSS |
| 电力市场采集架构参考 | ★[gridstatus/gridstatus](https://github.com/gridstatus/gridstatus) | 461 BSD-3 | 美国各 ISO，每市场一个解析器 |
| 电力市场采集架构参考 | ★[electricitymaps/electricitymaps-contrib](https://github.com/electricitymaps/electricitymaps-contrib) | 4.1k AGPL-3.0 | 仅参考架构，不复制代码 |
| 市场数据客户端参考 | ★[phasenexa/nexa-marketdata](https://github.com/phasenexa/nexa-marketdata)、★[fboerman/entsoe-py](https://github.com/fboerman/entsoe-py) | 15 / 757 MIT | 统一接口设计 |
| 数据集成 | [alibaba/DataX](https://github.com/alibaba/DataX)、★[apache/seatunnel](https://github.com/apache/seatunnel)、★[airbytehq/airbyte](https://github.com/airbytehq/airbyte) | 17.4k / 9.9k Apache-2.0 / 22.5k | SIS、合约系统同步；DataX、Airbyte 协议需核实 |
| 任务编排 | [apache/dolphinscheduler](https://github.com/apache/dolphinscheduler)、★[apache/airflow](https://github.com/apache/airflow)、★[PrefectHQ/prefect](https://github.com/PrefectHQ/prefect)、★[dagster-io/dagster](https://github.com/dagster-io/dagster) | 14.6k / 47.9k / 24.3k / 16.6k，均 Apache-2.0 | 采集 → 清洗 → 预测 DAG |
| 可靠定时执行 | ★[temporalio/temporal](https://github.com/temporalio/temporal) | 25.1k MIT | 定时申报这类必须可靠执行的流程 |
| 定时任务 | [xuxueli/xxl-job](https://github.com/xuxueli/xxl-job) | 30.7k GPL-3.0 | 交付前评估协议 |

### 5.3 存储与分析

| 项目 | Star / 协议 | 用途 |
|---|---|---|
| MySQL 8 | — | 业务数据（需求指定） |
| ★[apache/iotdb](https://github.com/apache/iotdb) | 6.4k Apache-2.0 | 96 点 / 场站时序数据 |
| ★[questdb/questdb](https://github.com/questdb/questdb) | 17.6k Apache-2.0 | 时序数据 |
| ★[influxdata/influxdb](https://github.com/influxdata/influxdb) | 31.9k Apache-2.0 | 时序数据 |
| [timescale/timescaledb](https://github.com/timescale/timescaledb) | 24.0k 协议需核实 | PostgreSQL 时序扩展 |
| ★[duckdb/duckdb](https://github.com/duckdb/duckdb) | 44.0k MIT | 复盘聚合计算、嵌入式分析 |
| [ClickHouse](https://github.com/ClickHouse/ClickHouse)、[apache/doris](https://github.com/apache/doris) | 51.5k / 16.3k Apache-2.0 | 大规模 OLAP |
| [taosdata/TDengine](https://github.com/taosdata/TDengine) | 25.2k AGPL-3.0 | 协议受限 |

### 5.4 电费结算单 PDF 识别（事件 27、35、36）

| 项目 | Star / 协议 | 用法 |
|---|---|---|
| [jsvine/pdfplumber](https://github.com/jsvine/pdfplumber) | 11.0k MIT | 电子版 PDF 首选 |
| [camelot-dev/camelot](https://github.com/camelot-dev/camelot) | 3.9k MIT | 带线框表格 |
| ★[tabulapdf/tabula-java](https://github.com/tabulapdf/tabula-java) | 2.0k MIT | Java 进程内解析表格 |
| ★[docling-project/docling](https://github.com/docling-project/docling) | 72.0k MIT | 复杂表格结构化 |
| [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | 94.5k Apache-2.0 | 扫描件 / 图片 |
| ★[RapidAI/RapidOCR](https://github.com/RapidAI/RapidOCR) | 8.8k Apache-2.0 | ONNX 轻量 OCR，部署简单 |
| ★[hiroi-sora/Umi-OCR](https://github.com/hiroi-sora/Umi-OCR) | 49.5k MIT | 离线 OCR 服务，有 HTTP 接口 |
| [Unstructured-IO/unstructured](https://github.com/Unstructured-IO/unstructured) | 16.0k Apache-2.0 | 文档统一解析 |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | 85.2k 自定义协议 | 商用前核实 |
| ★[datalab-to/marker](https://github.com/datalab-to/marker)、★[datalab-to/surya](https://github.com/datalab-to/surya) | 41.3k / 21.7k | 代码 Apache，模型权重有商用限制 |
| [apache/poi](https://github.com/apache/poi) | Apache-2.0 | Excel 导入导出 |

### 5.5 预测算法（事件 9、15、16、32、33）

| 类别 | 项目 | Star / 协议 |
|---|---|---|
| **国内现货电价预测** | ★[ronaldowzy/price_forecast](https://github.com/ronaldowzy/price_forecast) | 31 MIT（山东 15 分钟实时电价；负电价、尖峰、抽蓄、净负荷特征；含采集脚本与回测） |
| 电价预测基准 | [jeslago/epftoolbox](https://github.com/jeslago/epftoolbox) | 423 Apache-2.0 |
| 电价基础模型 | ★[runyao-yu/PriceFM](https://github.com/runyao-yu/PriceFM) | 162 无协议，仅参考 |
| 梯度提升基线 | [LightGBM](https://github.com/lightgbm-org/LightGBM)、[XGBoost](https://github.com/dmlc/xgboost) | 19.1k MIT / 29.1k Apache-2.0 |
| 预测框架 | Nixtla [statsforecast](https://github.com/Nixtla/statsforecast) / [mlforecast](https://github.com/Nixtla/mlforecast) / [neuralforecast](https://github.com/Nixtla/neuralforecast) / [hierarchicalforecast](https://github.com/Nixtla/hierarchicalforecast) | 5.0k / 1.3k / 4.3k / 776 Apache-2.0 |
| 预测框架 | [unit8co/darts](https://github.com/unit8co/darts)、[sktime](https://github.com/sktime/sktime)、[autogluon](https://github.com/autogluon/autogluon)、[prophet](https://github.com/facebook/prophet)、[neural_prophet](https://github.com/ourownstory/neural_prophet) | 9.6k Apache / 10.1k BSD-3 / 10.9k Apache / 20.6k MIT / 4.3k MIT |
| 深度时序模型库 | [thuml/Time-Series-Library](https://github.com/thuml/Time-Series-Library) | 13.2k MIT |
| 时序基础模型 | [timesfm](https://github.com/google-research/timesfm)、[chronos-forecasting](https://github.com/amazon-science/chronos-forecasting)、★[granite-tsfm](https://github.com/ibm-granite/granite-tsfm)、★[uni2ts](https://github.com/SalesforceAIResearch/uni2ts)、★[lag-llama](https://github.com/time-series-foundation-models/lag-llama) | 36.4k / 6.6k / 928 / 1.6k / 1.6k，均 Apache-2.0 |
| 功率 / 负荷预测流水线 | ★[OpenSTEF/openstef](https://github.com/OpenSTEF/openstef) | 190 MPL-2.0（荷兰电网 Alliander） |
| 新能源物理模型 | [pvlib-python](https://github.com/pvlib/pvlib-python)、[windpowerlib](https://github.com/wind-python/windpowerlib)、★[PyPSA/atlite](https://github.com/PyPSA/atlite) | 1.8k BSD-3 / 401 MIT / 423 MIT |
| 风电 | [shiyu-coder/WindFM](https://github.com/shiyu-coder/WindFM)、★[OpenOA](https://github.com/NatLabRockies/OpenOA) | 127 MIT / 261 BSD-3 |
| 服务化与模型管理 | [FastAPI](https://github.com/fastapi/fastapi)、[MLflow](https://github.com/mlflow/mlflow)、★[BentoML](https://github.com/bentoml/BentoML)、★[Ray](https://github.com/ray-project/ray) | 105k MIT / 29.2k / 9.0k / 44.5k Apache-2.0 |

相似日匹配（事件 8）无专门成熟库，建议按特征加权距离自研。

### 5.6 报价策略、储能、优化与市场仿真（事件 17、18、29–31）

| 用途 | 项目 | Star / 协议 |
|---|---|---|
| 优化建模 | [Pyomo](https://github.com/Pyomo/pyomo)、★[cvxpy](https://github.com/cvxpy/cvxpy)、★[coin-or/pulp](https://github.com/coin-or/pulp)、★[PyPSA/linopy](https://github.com/PyPSA/linopy)、★[JuMP.jl](https://github.com/jump-dev/JuMP.jl)、[google/or-tools](https://github.com/google/or-tools) | 2.6k / 6.4k Apache / 2.5k / 266 MIT / 2.5k / 14.7k Apache |
| 求解器 | [HiGHS](https://github.com/ERGO-Code/HiGHS)、★[SCIP](https://github.com/scipopt/scip)、[coin-or/Cbc](https://github.com/coin-or/Cbc) | 2.0k MIT / 693 Apache-2.0 / 1.0k |
| 储能充放电优化 | ★[davidusb-geek/emhass](https://github.com/davidusb-geek/emhass)、[EdwardBarbour/ArbitrageOptimisation](https://github.com/EdwardBarbour/ArbitrageOptimisation) | 772 / 17 MIT |
| 报价曲线构建与校验 | ★[phasenexa/nexa-bidkit](https://github.com/phasenexa/nexa-bidkit) | 16 MIT |
| 市场仿真 | [assume-framework/assume](https://github.com/assume-framework/assume)、★[rte-france/ATLAS](https://github.com/rte-france/ATLAS)、★[Grid2op/grid2op](https://github.com/Grid2op/grid2op) | 133 MIT / 19 MPL-2.0 / 500 MPL-2.0 |
| 出清 / 机组组合 | [PyPSA](https://github.com/PyPSA/PyPSA)、[PowNet](https://github.com/Critical-Infrastructure-Systems-Lab/PowNet)、★[UnitCommitment.jl](https://github.com/ANL-CEEESA/UnitCommitment.jl)、★[calliope](https://github.com/calliope-project/calliope) | 2.3k MIT / 95 MIT / 156 / 383 Apache-2.0 |
| 强化学习报价 | [stable-baselines3](https://github.com/DLR-RM/stable-baselines3)、[Gymnasium](https://github.com/Farama-Foundation/Gymnasium)、★[FinRL](https://github.com/AI4Finance-Foundation/FinRL) | 14.1k / 12.9k / 17.3k MIT |

### 5.7 交易框架、撮合与回测（事件 21、29–31）

| 项目 | Star / 协议 / 语言 | 用途 |
|---|---|---|
| ★[vnpy/vnpy](https://github.com/vnpy/vnpy) | 46.8k MIT Python | 事件引擎、策略模板、回测、风控，可参考设计“策略 → 申报 → 回测复盘” |
| ★[exchange-core/exchange-core](https://github.com/exchange-core/exchange-core) | 2.7k Apache-2.0 Java | 订单簿撮合引擎，用于撮合模拟和盘口结构 |
| ★[nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader) | 32.4k LGPL-3.0 Rust/Python | 事件驱动交易引擎，架构参考 |
| ★[hummingbot/hummingbot](https://github.com/hummingbot/hummingbot) | 21.7k Apache-2.0 Python | 做市 / 报价策略框架参考 |
| ★[microsoft/qlib](https://github.com/microsoft/qlib) | 51.1k MIT Python | AI 量化研究平台，因子 / 模型 / 回测流程参考 |
| ★[phasenexa/nexa-backtest](https://github.com/phasenexa/nexa-backtest) | 5 MIT | 电力交易专用回测 |

### 5.8 合约、仓位与风险（ETRM，事件 13、14）

| 项目 | Star / 协议 | 说明 |
|---|---|---|
| ★[trustygenius/leanetrm](https://github.com/trustygenius/leanetrm) | 20 Apache-2.0 C# | 开源 ETRM：电力、天然气等合约、仓位、风险 |
| ★[sleire/etrm](https://github.com/sleire/etrm) | 48 R | 能源交易风险管理算法 |

### 5.9 电网建模与网架数据模型（事件 12、37）

| 项目 | Star / 协议 | 说明 |
|---|---|---|
| ★[powsybl/powsybl-core](https://github.com/powsybl/powsybl-core) | 199 MPL-2.0 Java | 电网拓扑模型、潮流 |
| ★[SanPen/VeraGrid](https://github.com/SanPen/VeraGrid)（原 GridCal） | 653 MPL-2.0 Python | 电力系统分析 |
| ★[PowerGridModel/power-grid-model](https://github.com/PowerGridModel/power-grid-model) | 266 MPL-2.0 C++/Python | 配网计算 |
| [e2nIEE/pandapower](https://github.com/e2nIEE/pandapower) | 1.3k 协议需核实 | 潮流计算 |
| ★[switch-model/switch-china-open-model](https://github.com/switch-model/switch-china-open-model)、★[Zheng-Energy/CEpower](https://github.com/Zheng-Energy/CEpower) | 43 GPL-3.0 / 6 Apache-2.0 | 含中国分省电力数据 |

### 5.10 国内电力市场相关小项目（仅参考思路）

| 项目 | 说明 |
|---|---|
| ★[ronaldowzy/price_forecast](https://github.com/ronaldowzy/price_forecast)（MIT） | 山东现货电价预测与回测，最值得先跑通 |
| [ShengPan888/electricity-storage-trading](https://github.com/ShengPan888/electricity-storage-trading)（MIT） | 蒙西现货：LightGBM 电价预测、储能约束调度、回测复盘 |
| [caolei0830/Shanxi-Power-Market-Trading-Risk-Sandbox](https://github.com/caolei0830/Shanxi-Power-Market-Trading-Risk-Sandbox) | 山西现货模拟，无协议 |
| [coolhz1/ningxia-power-market-research](https://github.com/coolhz1/ningxia-power-market-research) | 宁夏现货预测与储能报价调研，无协议 |
| [BillChen24/scrapeAll](https://github.com/BillChen24/scrapeAll) | 国内电力市场数据采集，无协议 |
| [XM-Vance/OpenPTS](https://github.com/XM-Vance/OpenPTS)（MIT） | 开放式电力交易系统骨架（Go + Next.js + PostgreSQL） |
| ★[SLAI-wanxiang-automl/Wanxiang](https://github.com/SLAI-wanxiang-automl/Wanxiang) | 新能源出力预测 Agent，协议需核实 |
| ★[jwmycz/UkeyLoginTools](https://github.com/jwmycz/UkeyLoginTools) | 电力交易系统 UKey 登录辅助，GPL-3.0；涉及登录凭据，仅了解，不建议引入 |

以上项目 Star 很少，仅 price_forecast 看过说明与目录结构，其余未审查代码质量；无协议项目不能复用代码。

### 5.11 可选扩展

| 用途 | 项目 | Star / 协议 |
|---|---|---|
| 内部运营看板 | [apache/superset](https://github.com/apache/superset)、[grafana/grafana](https://github.com/grafana/grafana)、[metabase/metabase](https://github.com/metabase/metabase)、[dataease/dataease](https://github.com/dataease/dataease) | 76.0k Apache / 78.6k AGPL / 51.0k / 24.8k（后两者协议需核实） |
| 交易公告、政策规则知识库问答 | ★[infiniflow/ragflow](https://github.com/infiniflow/ragflow)、★[langgenius/dify](https://github.com/langgenius/dify) | 95.6k Apache-2.0 / 163k 自定义协议 |

需求未明确要求，作为后续扩展参考。

## 6. 不建议使用

| 原因 | 项目 |
|---|---|
| 协议限制（GPL / AGPL） | kernc/backtesting.py、mementum/backtrader（且 2024 年后基本停更）、freqtrade、opendatalab/PDF-Extract-Kit、OpenEMS、open-meteo |
| 无协议 | oemof-solph、pypsa-eur、PriceFM、多数国内小项目 |
| 已归档 / 停止维护 | camunda-bpm-platform（Camunda 7）、salesforce/Merlion、alibaba/easyexcel、JeecgBoot-vue3 独立仓库 |

## 7. 风险与注意事项

1. **版本**：放开版本后可用 Spring Boot 3.5 / 4.1 等受支持版本，但需与甲方确认是否修改需求中的“Spring Boot 2.7.x”约束；坚持 2.7 则存在上游不再修复漏洞的问题。
2. **协议**：GPL / AGPL / LGPL / MPL 及 NOASSERTION 项目在交付客户前需逐个确认；MPL-2.0 修改文件需开源该文件，LGPL 需动态链接。
3. **模型权重**：marker / surya 等模型权重另有商用限制。
4. **数据采集合规**：爬取交易中心与公众号数据须遵守平台规定；涉及 UKey 登录的，建议走官方接口，不使用第三方自动登录工具。
5. **地图合规**：网架地图使用带审图号的合规底图。
6. **领域项目成熟度**：电力领域项目普遍 Star 少、以欧美规则为主，只宜参考架构与数据结构，业务规则需按各省细则自研。

## 8. 后续待办

- [ ] 克隆 price_forecast，用山东样例跑通训练、预测、回测，评估可复用程度
- [ ] 与甲方确认 Spring Boot 版本约束能否放开，据此在 JeecgBoot `main` 与 ruoyi-vue-pro `master-jdk17` 间定底座
- [ ] 评估 AntV S2 / VTable 对“聚合维度自由拖动”复盘表的支持程度
- [ ] 评估 exchange-core 用于滚动撮合模拟与买五卖五盘口的可行性
- [x] 更新架构图与业务闭环图为第二版（`docs/github-research/architecture-v2.svg`、`business-loop-v2.svg`），第一版图保留
- [ ] 逐个确认拟采用项目的开源协议
