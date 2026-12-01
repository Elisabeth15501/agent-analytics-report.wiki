# 欢迎来到 agent-analytics-report 的 wiki！

这里可以找到 agent-analytics-report（又名 agent-usage-report）相关的开发者内部文档，包括报告结构与解读、代码质量与审查记录、测试体系、优化方案与版本计划，以及本项目的发布与版本历史。

Welcome to the agent-analytics-report wiki!
Here you can find all developer-facing documents related to agent-analytics-report (a.k.a. agent-usage-report): report structure & analysis, code quality & review records, testing & quality, optimisation plans, and the project's release/version history.

---

# 文档索引（Documentation Index）

> 标记说明：✅ 已发布 ｜ 🗄️ 已归档（保留作证据链，结论以新页为准）
> 文档来源：技能目录 `agent-analytics-report`、本对话框产物、office-token-booster 对话框产物（含 agent-usage-report 旧名设计文档）

## 报告结构与解析
- ✅ [报告结构](报告结构) — 报告 11 节结构、报告类型/时间窗口、关键口径（原始总量 vs 实际消耗）、三输出格式
- ✅ [项目分类解析](项目分类解析) — 任务类型判定两步流程、加权评分引擎、11 类规则表、Token 关联

## 数据源与适配器
- ✅ [数据源](数据源) — WorkBuddy 原生用量数据位置与结构（traces / workbuddy.db / usage-log / 会话目录 / 自动化 API / 配置缓存）
- ✅ [适配器](适配器) — `--source` 切换机制、Claude Code 适配器、新增 Agent 适配器指南

## 定价与成本
- ✅ [定价与成本](定价与成本) — pricing.json 五段结构、delisted vs custom_local 边界、display_merge、缓存折扣、自定义模型接入、fetch_pricing 半自动更新

## 使用说明
- ✅ [FAQ](FAQ) — 48 问：安装/生成/计价/自定义模型/标记合并/数据源隐私/分类异常/排查/档位维度/兼容性
- ✅ [下载后自动注入自定义模型](下载后自动注入自定义模型) — 下载技能后让 Agent 扫描本机 custom-local 模型并写入 pricing.local.json
- ✅ [添加自定义模型](添加自定义模型) — 后续新加/补全自定义模型的大白话 Prompt 模板与写入规则

## 测试与质量
- ✅ [测试体系详细解说](测试体系详细解说) — L0–L4 分层矩阵、关键测试文件、运行命令、marker 体系
- ✅ [代码质量路线](代码质量路线) — **【入口】代码质量主题的唯一编号权威源**：阶段 0/1/2 + 文档地图 + 历史编号映射
- ✅ [代码审核](代码审核) — 【诊断】Clean Code 最小清单审核：A1–A7 / B1–B7，红 5 / 黄 4 / 绿 3
- ✅ [代码优化方案](代码优化方案) — 【处方】阶段 0/1/2 的具体改动、落点与验收（红优先、黄顺手、绿保留）
- ✅ [仓库与wiki优化报告](仓库与wiki优化报告) — 【治理】oracle 深扫：仓库 D1–D5 + wiki W1–W5 + 三批执行方案
- ✅ [技术债清单](技术债清单) — 【运维】遗留隐患 A–G（含 2026-09-22 勘误）、Pages 自动部署、交付状态
- ✅ [幽灵调用排查报告](幽灵调用排查报告) — Agent workflow span 还原排查：幽灵率 42%→4.7%、回收 ~16.7M Token

> 历史审查记录已移入文末「归档 · 历史审查」段（结论仍有效，但编号一律以《代码质量路线》为准）。

## 设计文档与优化计划
- ✅ [产品定位与范围说明书](产品定位与范围说明书) — 一句话定位、三层模型、北极星、F1–F16、ADR 1–6、集群兼容
- ✅ [v2总纲](v2总纲) — v2 产品演进总览：愿景四主轴、时间线、版本路线、架构演进、F1–F16 全景、ADR 1–6
- ✅ [v2规划-多Agent导入与半自动省token](v2规划-多Agent导入与半自动省token) — v2 实施规划：F7 多Agent导入层 + F8 半自动省token（ADR-5 / ADR-6）
- ✅ [功能规格-隐形消费洞察](功能规格-隐形消费洞察) — F4 权威 PRD：Why/用户故事/FR-1~17/指标/竞品/边界/验收
- ✅ [Skill能力缺口](Skill能力缺口) — 基于 2026-07 真实数据的 Skill 能力缺口 O1–O7（v1.5/v2/v2.5 排期）
- ✅ [开发计划-v1.3.0](开发计划-v1.3.0) — 档位维度（快速/均衡/极致）接入设计与风险登记
- ✅ [开发计划-v1.4.0](开发计划-v1.4.0) — TRACE 评测整改 P0/P1/P2 闭环（→ v1.5.0）；v1.5.0 起计划并入 CHANGELOG

## 发布与版本
- ✅ [版本历史](版本历史) — 各版本变更明细（v1.0.0 ~ **v1.9.15**；由 repo `CHANGELOG.md` 同步生成）
- ✅ [发布说明页](发布说明页) — 各版本 GitHub Release 速览与链接（v1.0.0 ~ **v1.9.15**；由 repo `releases.md` 同步生成）
- ✅ [1.9.x 开发说明](v1.9.x优化总纲) — v1.9.0~v1.9.15 的六条改动主线、扫描器 finding 处置方法论与证据索引
- 🧪 [1.9.16 在研开发说明](1.9.16在研开发说明) — 架构拆分 / 宿主感知 auto / 口径决策；版本暂定、未发版

## 关联项目：office-token-booster（姊妹项目）
- ✅ [产品发展计划时间线-双产品线](产品发展计划时间线-双产品线) — 双产品线（A/B）发展时间线：Now/Next/Later、ADR 7–9、质量门禁、双线北极星

## 归档 · 历史审查
> 两轮代码审查的历史记录。**结论已修复/闭档**，保留作证据链；其中出现的「Phase 0–4」是历史编号，
> 与现行「阶段 0/1/2」的映射见 [代码质量路线](代码质量路线)。

- 🗄️ [历史审查 · 对抗式安全与健壮性](历史审查-对抗式安全与健壮性) — 第一轮：XSS / 脏数据 / 非法日期（1 P0 + 2 P1 + 1 P2，全修复）
- 🗄️ [历史审查 · 2026-09-02 工程债治理](历史审查-2026-09-02-工程债治理) — 第二轮：未命名会话归因 + D1–D14 + 旧 Phase 0–4 路线图

---

> 样例报告、Allure 测试报告、数据导出 json、临时辅助脚本等归入项目仓库/会话目录存档，不进入本 wiki。
---

[← 返回首页](Home)
