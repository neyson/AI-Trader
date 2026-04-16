# HYRULE 改造记录

## 项目信息
- **原项目**: [HKUDS/AI-Trader](https://github.com/HKUDS/AI-Trader)
- **Fork**: [neyson/AI-Trader](https://github.com/neyson/AI-Trader)
- **改造日期**: 2026-04-16
- **改造目标**: 整合为海拉鲁 A 股量化平台的实盘交易层

## 改造概述
AI-Trader 是 Agent-Native 交易平台，支持多 AI Agent 协作交易、一键跟单、跨平台信号同步。已有 FastAPI 后端 + Web 前端 + 实盘交易能力。

## 主要改造点

### 1. A 股适配
- [ ] 接入 A 股交易接口（券商 API）
- [ ] 适配 T+1 交易规则
- [ ] 适配涨跌停限制
- [ ] 适配 A 股交易时间

### 2. 数据源
- [ ] 替换为 WeStock Data 作为主数据源
- [ ] 保留 Polymarket 等境外市场支持

### 3. Agent 集成
- [ ] 接入海拉鲁投资大师 Agent
- [ ] 接入 A 股特色 Agent
- [ ] 接入 Kronos 预测信号

### 4. 与海拉鲁平台整合
- [ ] 作为海拉鲁平台的实盘执行层
- [ ] 选股 → Agent 分析 → Kronos 预测 → 回测 → AI-Trader 执行
- [ ] 飞书推送交易信号

## 改造日志
| 日期 | 改造内容 | 状态 |
|------|---------|------|
| 2026-04-16 | 初始化 Fork，创建 hyrule 分支 | ✅ |
