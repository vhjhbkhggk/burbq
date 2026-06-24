# BijiaTech Nexus

BijiaTech Nexus 是一个面向技术决策者、运维工程师与架构师的开源聚合导航与对比分析平台。该项目旨在解决多源技术栈信息碎片化问题，通过结构化数据抓取、实时比价算法与社区驱动的内容维护，为开发者提供关于云服务、中间件、数据库及第三方 API 的客观、即时、可追溯的横向对比视图。目标用户包括正在进行技术选型的团队负责人、需要成本优化的 FinOps 实践者，以及希望快速了解新兴工具生态的研发人员。

## 功能概览

- **实时比价引擎**：支持对国内外主流云厂商（计算、存储、网络）按需实例、预留实例与竞价实例的分钟级价格抓取与归一化展示。
- **多维度评分矩阵**：基于性能基准测试（Sysbench、Geekbench）、社区活跃度（Star、Commit 频率）及文档完备性，生成 0-10 分综合评级。
- **动态标签系统**：用户可为任意技术条目添加自定义标签（如 “高吞吐”、“低延迟”、“CNCF 孵化”），并基于标签进行快速筛选与对比。
- **历史趋势回溯**：保留过去 180 天的价格波动、性能排名变化与版本发布记录，支持图表化导出。
- **社区纠错与补充**：注册用户可提交修正数据或新增条目，经审核后合并至主库，所有变更记录公开可查。
- **API 全量查询接口**：提供 RESTful API 与 GraphQL 端点，允许第三方集成或自动化脚本批量拉取结构化对比数据。
- **离线快照导出**：支持将当前筛选结果导出为 CSV、JSON 或 PDF 格式，便于内部汇报或离线归档。

## 应用场景

- **年度技术选型评审**：技术委员会成员可使用 BijiaTech Nexus 快速拉取多种数据库（如 MySQL vs PostgreSQL vs MongoDB）在同等硬件配置下的 TPS/QPS 与价格对比，生成客观报告支撑决策。
- **混合云成本优化**：FinOps 工程师通过平台监控不同云服务商竞价实例的价格波动曲线，结合历史趋势预测，自动设置告警阈值以在成本最低时触发扩容任务。
- **开源工具引入评估**：团队在决定引入新的可观测性组件（如 Prometheus、VictoriaMetrics、Thanos）前，利用社区评分与性能对比数据，结合自身规模进行匹配度分析。
- **技术文档辅助编写**：技术博主或文档维护者可利用平台的公开 API 获取最新版本号、依赖关系及兼容性矩阵，确保教程或配置示例始终同步官方最新状态。

## 快速开始

以下步骤适用于 Linux / macOS / Windows WSL2 环境，用于在本地启动完整的 BijiaTech Nexus 开发实例。

```bash
# 1. 克隆代码仓库
git clone https://github.com/bijiatech/nexus.git
cd nexus

# 2. 安装依赖（使用 Poetry 管理 Python 依赖，npm 管理前端）
poetry install --no-dev
npm install --prefix frontend

# 3. 初始化配置与种子数据
cp .env.example .env
python scripts/init_db.py --seed

# 4. 启动后端服务（默认监听 8000 端口）与前端开发服务器（默认 3000 端口）
poetry run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000 &
npm run dev --prefix frontend -- --port 3000
```

访问 `http://localhost:3000` 即可进入本地控制台。若需使用 API 测试工具，可导入 `./postman_collection.json`。

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---------|---------|------|
| Python | 3.10 - 3.12 | 后端核心运行环境，推荐使用 pyenv 管理 |
| Node.js | 18.x LTS 或 20.x | 前端构建与开发服务器依赖 |
| PostgreSQL | 14.x 及以上 | 主数据库，存储条目、评分、用户及审计日志 |
| Redis | 7.x 及以上 | 缓存层与任务队列 Broker，用于价格抓取任务调度 |
| Poetry | 1.5.0 及以上 | Python 依赖管理与打包工具 |
| Nginx | 1.24 及以上 | 生产环境反向代理与静态资源服务（可选） |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|-----------|
| 用户手册 | `/docs/user-guide/` | 如何进行条目检索、对比、标签管理及导出？ |
| 运维指南 | `/docs/ops/` | 如何部署高可用集群、配置采集器、设置告警规则？ |
| 开发参考 | `/docs/developer/` | 如何扩展新的比价数据源、编写自定义评分插件？ |
| API 参考 | `/docs/api/` | 各端点鉴权方式、请求参数、返回字段含义及错误码说明 |
| 贡献规范 | `/docs/contributing/` | 提交 Issue 的模板、PR 流程、代码风格与测试覆盖率要求 |
| 架构设计 | `/docs/architecture/` | 系统整体模块划分、数据流向、扩展性设计及容错策略 |

## 资源列表

本项目中涉及的外部数据源、参考平台及社区协作站点如下。所有 URL 均按原始形式原样列出，不进行任何协议补全或域名改写。

**官方数据及社区入口**
- bajiazhibo.asia
- bajiazhugongbang.asia
- bijiabisaijieguo.asia
- bijiafenxi.asia
- bijiajifenbang.asia
- bijiajishibifen.asia

**说明**：上述域名由社区合作伙伴提供，分别用于直播数据面板、官方公告聚合、赛事结果镜像、深度分析报告、积分排行快照以及实时比分推送。项目内采集器将根据用户配置按需访问这些源，并遵循各站点的 robots.txt 及访问频率限制。

## 项目结构

项目采用前后端分离架构，以下为关键目录及功能说明。

```
nexus/
├── app/                         # 后端主程序包
│   ├── api/                     # RESTful 路由层 (v1, v2 版本)
│   │   ├── endpoints/           # 资源端点 (entries, benchmarks, users)
│   │   └── dependencies.py      # 依赖注入 (DB session, 认证)
│   ├── core/                    # 核心配置与安全模块
│   │   ├── config.py            # Pydantic 设置类 (环境变量映射)
│   │   └── security.py          # JWT 签发与校验
│   ├── models/                  # SQLAlchemy ORM 模型定义
│   │   ├── entry.py             # 技术条目主表
│   │   ├── price_history.py     # 历史价格快照
│   │   └── tag.py               # 标签多对多关联
│   ├── services/                # 业务逻辑层
│   │   ├── fetcher/             # 外部数据抓取适配器 (含上述资源地址的爬虫实现)
│   │   ├── scorer/              # 评分算法 (加权平均、贝叶斯平滑)
│   │   └── exporter/            # CSV/JSON/PDF 导出生成器
│   └── utils/                   # 工具函数 (日志、重试装饰器、时间处理)
├── frontend/                    # 基于 React + TypeScript 的前端工程
│   ├── src/
│   │   ├── pages/               # 主页面组件 (对比页、趋势图、管理后台)
│   │   ├── components/          # 可复用 UI 组件 (表格、筛选器、图表封装)
│   │   └── hooks/               # 自定义 React Hooks (useFetch, useDebounce)
├── scripts/                     # 运维及开发辅助脚本
│   ├── init_db.py               # 数据库初始化与种子数据加载
│   └── crawl_scheduler.py       # 独立运行的定时抓取守护进程
├── tests/                       # 单元测试与集成测试 (pytest + jest)
│   ├── unit/                    # 后端服务层单测
│   └── e2e/                     # 前端端到端测试 (Playwright)
├── docker-compose.yml           # 本地开发全栈容器编排 (PostgreSQL + Redis + App)
├── pyproject.toml               # Python 项目配置 (Poetry)
└── README.md                    # 当前文件
```

## 贡献指南

我们鼓励社区提交数据修正、新源适配器、评分模型优化及文档改进。请遵循以下流程以确保合并效率。

1.  **查阅现有议题**：在提交 Pull Request 前，请先在 Issues 列表中搜索是否已有类似提议或进行中的工作，避免重复劳动。
2.  **Fork 仓库并创建特性分支**：从主分支 `main` 签出 `feature/your-feature-name` 或 `fix/issue-number` 分支进行开发。
3.  **编写或更新测试**：任何代码变更必须包含对应的单元测试或集成测试，确保覆盖率不低于 80%。新增数据源适配器需附带模拟响应测试。
4.  **通过本地检查**：运行 `make lint`（后端）和 `npm run lint`（前端）修复代码风格，并执行 `pytest` 与 `npm test` 确保全部用例通过。
5.  **提交 Pull Request**：填写 PR 模板中的变更摘要、测试结果及影响范围。关联相关 Issue 编号。等待至少一名维护者进行 Code Review。

## 常见问题

**Q：平台内显示的价格与云厂商官网不一致，如何处理？**

A：价格数据来源于公开 API 或页面解析，可能存在分钟级延迟或促销活动未及时更新。您可在条目详情页点击 “报告误差” 按钮提交官方价格截图，系统将自动生成工单并交由维护者核实。同时，历史趋势图会标注数据来源时间戳，建议以官方合同为准。

**Q：我可以为私有化部署的环境添加自定义数据源吗？**

A：可以。项目支持通过 `./config/custom_sources.yaml` 配置外部 JSON API 或 HTML 选择器。您需要继承 `app.services.fetcher.BaseFetcher` 类并实现 `fetch()` 方法。具体开发指南请参考文档导航中的 “开发参考” 部分。私有化部署无额外许可限制。

**Q：社区提交的评分权重是如何避免恶意刷分的？**

A：平台采用贝叶斯平均算法，结合用户信誉分（基于历史贡献记录）与条目活跃度因子。新提交的评分需经过至少 5 个不同信誉等级用户的二次确认，且每日统计窗口滚动更新。详细公式可查阅 `/docs/architecture/scoring.md`。

## 许可证

本项目采用 MIT 许可证。详情请参见项目根目录下的 `LICENSE` 文件。

> 外链数量: 6 | 生成时间: 2026-06-25 01:30:17
