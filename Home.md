# 欢迎来到 agent-analytics-report 的 wiki！

这里可以找到 agent-analytics-report（又名 agent-usage-report）相关的开发者内部文档，包括报告结构与解读、代码审查结果、优化与迭代方案，以及本项目的发布与版本历史。

Welcome to the agent-analytics-report wiki!
Here you can find all developer-facing documents related to agent-analytics-report (a.k.a. agent-usage-report): report structure & analysis, code review results, optimisation plans, and the project's release/version history.

---

# 文档索引（Documentation Index）

> 标记说明：✅ 已发布 · ⏳ 规划中（待补）
> 文档来源：技能目录 `agent-analytics-report`、本对话框产物、office-token-booster 对话框产物（含 agent-usage-report 旧名设计文档）

## 报告结构与解析
- ✅ [报告结构](报告结构) — 报告 11 节结构、报告类型/时间窗口、关键口径（原始总量 vs 实际消耗）、三输出格式
- ✅ [项目分类解析](项目分类解析) — 任务类型判定两步流程、加权评分引擎、11 类规则表、Token 关联

## 数据源与适配器
- ✅ [数据源与适配器](数据源与适配器) — --source 适配器机制、WorkBuddy 默认源、Claude Code 适配器（数据定位/解析/会话派生/计价/限制）、新增 Agent 适配器步骤与验收清单

## 定价与成本
- ✅ [定价与成本](定价与成本) — pricing.json 结构、delisted/custom_local 边界、display_merge 合并、缓存折扣口径、pricing.local.json 自定义接入、fetch_pricing 半自动更新流程

## 测试与质量
- ⏳ 分层测试体系（TESTING.md，pytest + Allure）
- ⏳ 技术债清单（TECH_DEBT.md）
- ⏳ 代码审查与债务计划（本对话框：code-review-and-debt-plan.md）

## 发布与版本
- ⏳ 版本历史（CHANGELOG.md）
- ⏳ 发布说明页（releases.md，各版本 GitHub Release 链接）
- ⏳ v1.3.0 开发计划（本对话框：v1.3.0-development-plan.md）
- ⏳ 发布与 SkillHub 推送流程

## 优化路线与架构
- ⏳ TRACE 整改优化计划（OPTIMIZATION_PLAN.md，P0/P1/P2）
- ⏳ 下载注入机制（references/on-download-inject.md）
- ⏳ FAQ 全集（references/FAQ.md，36 问）
- ⏳ Copilot 开发指令（.github/copilot-instructions.md）

## 历史设计文档（agent-usage-report 旧名）
- ⏳ F4 PRD（agent-usage-report）
- ⏳ 7 月优化方案 / Skill 优化方案（agent-usage-report）
- ⏳ 对抗式代码审查报告（agent-analytics-report_对抗式审查报告.md）
- ⏳ 概览（overview.md）

## 关联项目：office-token-booster（姊妹项目）
- ⏳ 定位与竞品分析（office-token-booster-定位与竞品分析.md）
- ⏳ 竞品分析 — 省 Token Skill（office-token-booster-竞品分析-省Token-Skill.md）
- ⏳ 代码对抗式审查（office-token-booster_代码对抗式审查.md）

---

> 样例报告、Allure 测试报告、数据导出 json、临时辅助脚本等归入项目仓库/会话目录存档，不进入本 wiki。
