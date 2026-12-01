# Hi, I'm QiJi11

专注于 AI 应用后端、Agent Harness / 工具链工程、RAG 检索与浏览器自动化基建。

## 核心项目

| 项目 | 内容 |
| --- | --- |
| [Browser Bridge](https://github.com/QiJi11/browser-bridge) | CDP-free 本机浏览器桥（Chrome MV3 扩展 + WebSocket 推 / HTTP 轮询拉，零 `debugger` 权限、token/Origin/白名单隔离与真实浏览器 E2E 验证）。 |
| [CCSwitch Codex Sync](https://github.com/QiJi11/ccswitch-codex-current-sync) | Windows Codex 多实例隔离启动器：按次独立 `CODEX_HOME` 快照、并发退出写回、认证规范化审计与多 Shell shim。 |
| [AgentKB](https://github.com/QiJi11/agentkb-portfolio) | 轻量 RAG 知识库问答系统（FastAPI + React/TS）：TTL 文档索引、确定性多步骤 Agent 编排、SSE 流式输出与多租户队列隔离。 |
| [Agent Flow](https://github.com/QiJi11/agent-flow) | FastAPI / LangGraph 智能体编排与工具调用后端：Tool Registry、执行状态机、RAG 检索集成与异常降级。 |
| [RAG Engine](https://github.com/QiJi11/rag-engine) | FastAPI RAG 检索引擎：TXT/PDF 分块入库、ChromaDB 向量召回、CrossEncoder 重排、多轮窗口与 SSE 流式回答。 |
| [Mini Multi-Agent](https://github.com/QiJi11/mini-multi-agent) | 零第三方依赖的轻量多 Agent 协作内核（Python 3.12+）：Orchestrator-Worker / Pipeline 拓扑、全量审计消息总线、共享黑板与 fail-closed 重试。 |
| [Screenshot OCR](https://github.com/QiJi11/screenshot-ocr-demo) | Electron + FastAPI + RapidOCR 离线桌面截图识别工具：支持 PP-OCRv3/v4、自定义 ONNX 模型热切换与 LLM 流式后处理。 |

## 在线演示

- **nuboai 中文文档 RAG 演示与检索诊断**（[nuboai.xyz](https://nuboai.xyz) · [免费 3 文件体检](https://nuboai.xyz/start) · [服务与价格](https://nuboai.xyz/pricing)）：50 份中文制度文档实测，30 题四类评测集抽取式准确率 83.3%、引用忠实度 91.3%（RAGAS faithfulness 口径），超纲问题拒答、不编造。
- **外贸单证四单交叉核对工作台**（[nuboai.xyz/bl-check/](https://nuboai.xyz/bl-check/)）：海运提单草件（B/L Draft）与箱单发票、托书、东盟 FORM E 自动交叉防错与 ISO 6346 柜号校验。

## 技术方向

- **Agent 与 LLM 应用**：Agent Harness、Tool Calling、LangGraph 编排、RAG（分块/向量召回/CrossEncoder 重排）、OpenAI-compatible API。
- **工程与基建**：Python、FastAPI、Chrome MV3 扩展、WebSocket / HTTP 轮询桥接、PowerShell / 多实例状态隔离、自动化 E2E 测试（pytest / Playwright / node:test）。
- **前后端与桌面**：React、TypeScript、Electron、Java、Spring Boot、MySQL、Redis。

## 联系方式

[tianhe200300@163.com](mailto:tianhe200300@163.com)
