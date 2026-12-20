# Hi，我是小翊 · Xiaoyi-f

**Vue + UniApp + Python + Java 全干 AI 应用开发工程师**

*Let's use AI to create a better world.*

---

## 关于我

- 一名 19 岁的全干开发者 / 独立开发者，后端、前端、数据采集、自动化、AI Agent 一条龙
- 正在做 **景枢知途 PathPivot**：面向求职者端的岗位情报系统，链路是「采集 → 清洗 → 图谱分析 → 用户端触达」
- 也在给开源项目提 PR：`hutool` / `Sa-Token` / `element-plus` / `vueuse` / `vant`

## 技术栈

| 方向 | 技术 |
| --- | --- |
| 后端 | Spring Boot 3 · MyBatis-Plus · RabbitMQ · Netty-SocketIO · Knife4j |
| 存储 | MySQL · Redis · MongoDB · Neo4j（Cypher / GDS） |
| 数据 / AI | Python · requests / BeautifulSoup / Playwright · pandas · FastAPI · LangChain / LangGraph · Ollama |
| 前端 | Vue 3 · Vite · Element Plus · Pinia · TypeScript · UniApp |
| 部署 | Docker · Nginx · 阿里云 OSS · CI/CD |

## 主项目：景枢知途 PathPivot

| 仓库 | 描述 | 技术栈 | ⭐ |
| --- | --- | --- | --- |
| [PathPivotCrawlerSystem](https://github.com/Xiaoyi-f/PathPivotCrawlerSystem) | 爬虫管理控制台 JobsTrack：数据源接入、任务调度、MongoDB 原始库 → 清洗流水线 → MySQL 业务库、节点与日志监控 | Vue 3 · TypeScript · Vite 6 · Pinia · Element Plus · ECharts | 1 |
| [PathPivotAnalyseSystem](https://github.com/Xiaoyi-f/PathPivotAnalyseSystem) | 分析系统与数据大屏：岗位图谱、社区发现、新兴岗位与证据链、人工复核工作台 | Vue 3 · TypeScript · ECharts Graph · Neo4j GDS | 2 |
| [PathPivotFrontendAll](https://github.com/Xiaoyi-f/PathPivotFrontendAll) | 用户端：Web + 小程序 + 浏览器插件 | Vue 3 · UniApp | 1 |
| [PathPivotFaceDetection](https://github.com/Xiaoyi-f/PathPivotFaceDetection) | 人脸登录：Python 后端 + Web 前端，百度 / 腾讯云双 Provider，单次云调用完成活体与比对 | Python · FastAPI | 2 |

在建：

- **PathPivotAgentBackend** — Agent / RAG 后端
- **PathPivotMainBackend** — Spring Boot 主后端

## 数据链路

```text
数据源 → 爬虫任务 / 定时调度 → MongoDB 原始库 → 清洗流水线 → MySQL 业务库
                                                ↓
                                 Neo4j 图谱 → 社区发现 / 新兴岗位 → 分析大屏 → 用户端
```

---

<p align="center"><i>上面六个仓库均为公开仓库，欢迎提 issue、提 PR、点 star。</i></p>
