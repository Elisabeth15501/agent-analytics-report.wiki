# 欢迎来到 agent-analytics-report 的 wiki！

这里可以找到 agent-analytics-report（又名 agent-usage-report）相关的开发者内部文档，包括报告结构与解读、代码审查结果、测试与质量、优化方案与版本计划，以及本项目的发布与版本历史。

Welcome to the agent-analytics-report wiki!
Here you can find all developer-facing documents related to agent-analytics-report (a.k.a. agent-usage-report): report structure & analysis, code review results, testing & quality, optimisation plans, and the project's release/version history.

---

# 文档索引（Documentation Index）

> 标记说明：✅ 已发布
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
- ✅ [技术债清单](技术债清单) — 遗留隐患 A–G（含 2026-09-22 勘误）、Pages 自动部署、交付状态
- ✅ [代码审核](代码审核) — Clean Code 最小清单审核（诊断）：A1–A7 / B1–B7，红 5 / 黄 4 / 绿 3
- ✅ [代码优化方案](代码优化方案) — 重构处方：Phase 0/1/2 落地顺序（红优先、黄顺手、绿保留）
- ✅ [仓库与wiki优化报告](仓库与wiki优化报告) — oracle 深扫：仓库治理 D1–D5 + wiki W1–W5 + 三批执行方案
- ✅ [代码审查结果（1）](代码审查结果（1）) — 对抗式审查：XSS/脏数据/日期（1 P0 + 2 P1 + 1 P2，全修复）
- ✅ [代码审查结果（2）](代码审查结果（2）) — 工程债综合治理：未命名会话归因 + D1–D14 + Phase 0–4 路线图
- ✅ [幽灵调用排查报告](幽灵调用排查报告) — Agent workflow span 还原排查：幽灵率 42%→4.7%、回收 ~16.7M Token

## 设计文档与优化计划
- ✅ [产品定位与范围说明书](产品定位与范围说明书) — 一句话定位、三层模型、北极星、F1–F16、ADR 1–6、集群兼容
- ✅ [v2规划_F7+F8](v2规划_F7+F8) — v2 实施规划：F7 多Agent导入层 + F8 半自动省token（ADR-5 / ADR-6）
- ✅ [v2总纲](v2总纲) — v2 产品演进总览：愿景四主轴、时间线、版本路线、架构演进、F1–F16 全景、ADR 1–6
- ✅ [隐形消费洞察功能规格优化方案](隐形消费洞察功能规格优化方案) — 隐形消费洞察功能规格（Why/用户故事/FR-1~17/指标/竞品/边界/验收）
- ✅ [Skill优化方案](Skill优化方案) — 基于 7 月真实数据的优化机会 O1–O7（v1.5/v2/v2.5 排期）
- ✅ [v1.3.0开发计划](v1.3.0开发计划) — 档位维度（快速/均衡/极致）接入设计与风险登记
- ✅ [v1.4.0开发计划](v1.4.0开发计划) — TRACE 评测整改 P0/P1/P2 闭环（→ v1.5.0）

## 发布与版本
- ✅ [版本历史](版本历史) — 各版本变更明细（v1.0.0 ~ **v1.7.2**，17 个版本；由 repo `CHANGELOG.md` 同步生成）
- ✅ [发布说明页](发布说明页) — 各版本 GitHub Release 速览与链接（v1.0.0 ~ **v1.7.2**，17 个版本；由 repo `releases.md` 同步生成）

## 关联项目：office-token-booster（姊妹项目）
- ✅ [产品发展计划时间线_双产品线](产品发展计划时间线_双产品线) — 双产品线（A/B）发展时间线：Now/Next/Later、ADR 7–9、质量门禁、双线北极星

---

> 样例报告、Allure 测试报告、数据导出 json、临时辅助脚本等归入项目仓库/会话目录存档，不进入本 wiki。
