# awesome-tools

热门好用工具精选，带中文注释。星标数为 2026-12-14 记录的约数。

## 量化与金融

- vnpy/vnpy（约 4.7 万星）：Python 量化交易框架，接口齐全，含回测和多因子模块。定位：执行层。
- hsliuping/TradingAgents-CN（约 3.3 万星）：多智能体 A 股研究系统。定位：研究层。社区版为混合许可证。
- ZhuLinsen/daily_stock_analysis（约 7.7 万星）：LLM 多市场股票分析与自动推送。定位：每日分析。
- mnemox-ai/tradememory-protocol（约 1.5 千星）：AI 交易 Agent 决策审计与记忆。定位：记忆层。
- microsoft/qlib（约 5.1 万星）：微软 AI 量化投研平台。定位：因子与模型研究。
- akfamily/akshare（约 2.4 万星）：开源财经数据接口库。定位：免费数据源。

## AI Agent 框架

- langchain-ai/langgraph（约 4.6 万星）：有状态 Agent 工作流。定位：自研编排首选。
- crewAIInc/crewAI（约 6.2 万星）：角色扮演式多 Agent 协作。定位：快速原型。
- microsoft/autogen（约 6.2 万星）：微软 Agent 编程框架。定位：多 Agent 实验。

## 大模型应用

- ollama/ollama（约 19 万星）：本地运行开源大模型。定位：私人电脑本地模型。
- open-webui/open-webui（约 16 万星）：本地模型聊天界面。定位：图形界面。
- langgenius/dify（约 16 万星）：可视化 Agent 工作流和 RAG。定位：不写代码搭 AI 应用。

## 开发效率

- astral-sh/uv（约 9.3 万星）：极快的 Python 包管理器。定位：管项目环境。
- astral-sh/ruff（约 5.2 万星）：极快的 Python 代码检查工具。定位：保持代码规范。

## 数据处理

- pola-rs/polars（约 4.1 万星）：高性能 DataFrame。定位：处理行情数据。
- duckdb/duckdb（约 4.4 万星）：嵌入式分析数据库。定位：本地存行情和回测结果。

## 组合建议

研究层用 TradingAgents-CN 和 daily_stock_analysis，tradememory-protocol 记录决策，vnpy 做回测与模拟交易；数据用 akshare、polars、duckdb；本地模型用 ollama，环境用 uv。实盘下单前务必人工确认。
