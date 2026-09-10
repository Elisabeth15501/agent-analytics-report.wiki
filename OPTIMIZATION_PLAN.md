# 优化方案（TRACE 整改 P0/P1/P2）

> 分类：**设计文档与优化计划** → 优化路线。基于 SkillHub TRACE 评测报告的整改闭环（v1.3.0 → v1.5.0）。
> 相关：[产品定位与范围说明书](产品定位与范围说明书) · [Skill优化方案](Skill优化方案) · [v1.3.0开发计划](v1.3.0开发计划) · [测试体系详细解说](测试体系详细解说)

- **整理时间**：2026-09-04 ｜ 最后更新：2026-09-05（P1-2 错误处理细化完成，commit `8d2edd7`）
- **当前状态**：P0/P1/P2 **全部完成**，TRACE 评测整改闭环，已发布 v1.5.0。

---

## 一、TRACE 评测结果（官方 API 获取）

**总体平均：4.73 / 5.0（优秀）**

| 维度 | 总分 | 主要扣分原因 |
|------|------|--------------|
| **T** rust（信任） | 4.90 | 测试数据含英文模型名 |
| **R** eliability | 4.50 | 边缘错误处理可细化；多 Agent 适配器未实现；无自动重试 |
| **A** daptability | 4.65 | 缺 OS 兼容性/数据量上限/trace 格式兼容性说明 |
| **C** onvention | 4.80 | — |
| **E** ffectiveness | 4.80 | 定价为估算值；hy3 限免日期不一致 |

---

## 二、问题清单（按优先级）

### P0 — 必须修复（影响准确性/正确性）✅ 全部完成
- **P0-1** hy3 限免日期不一致（`collect_usage_data.py` 写 08-31，`pricing.json` 写 09-30）→ 以 `pricing.json` 为准（`cac9caf`）。
- **P0-2** 文档数字陈旧（FAQ/TECH_DEBT 用例数漂移）→ 刷新为实测值（`cac9caf`）。
- **P0-3** 示例报告非自动生成 → 新增 `gen_example_report.py` + 测试，CI 自动生成（`7788e1d`）。
- **P0-4** 官方倍率覆盖路径 CI skip → `conftest` 加 fixture 真实验证（`34d8240`）。

### P1 — 应当改进 ✅ 全部完成
- **P1-1** 边界说明缺失（OS/数据量上限/trace 兼容）→ FAQ Q38-Q40（`34d8240`）。
- **P1-2** 错误处理可细化 → 21 处 `except Exception` 拆分为具体异常类型 + `test_no_broad_except` 门禁（`8d2edd7`）。
- **P1-3** 测试数据中文化（移除 `_CHEAPER_ALT` 英文模型名）（`P1-3`）。
- **P1-4** 自定义模型发现依赖 Agent 引导 → FAQ Q41/Q42（`P1-4`）。

### P2 — 可选增强 ✅ 全部完成
- **P2-1** 无自动重试机制 → Claude Code 适配器 MVP（`_gen` 容错）。
- **P2-2** Kimi K3 价格引用媒体报道 → 标注非一手来源。
- **P2-3** 任务分类为关键词启发式 → 重写为加权评分（信号密度 + 词边界 + 置信度），规则外置 `task_rules.json`；可选 LLM 分类器 opt-in。

---

## 三、P2 重大交付（v1.5.0）

- **P2-1 Claude Code 适配器 MVP**（`adapters/claude_code.py`，374 行）：读取 `~/.claude/projects/**/*.jsonl`，归一化为统一 trace schema；根目录定位三级回退；健壮性跳过坏行；`--source claude-code` 端到端跑通；`test_claude_code_adapter.py` 11 用例。已知限制：无技能/自动化维度、`duration_ms` 恒 0、不区分 Max 订阅与 API。
- **P2-3 任务分类增强**：`classify_task` 重写为加权评分（全规则参与打分、信号密度累加、重复命中几何衰减、词边界 `\b`、置信度字段 `_task_confidence`）；规则外置 `task_rules.json`；可选 LLM 分类器（`--task-classifier llm`，自备端点，默认离线）。**附带修复 P0：v1.3.0 拆分漏导入致 WorkBuddy 采集 NameError**。
- **P2-2 定价数据自动更新**：`fetch_pricing.py` 半自动（自备源拉取 → 校验 schema/倍率 → 候选+diff → `--apply` 备份落盘；`--check --stale-days` CI 过期检查）。**附带修复**：拒绝条目双重收录、default-arg 绑定绕过路径覆盖。

> P2-3 实施说明：原计划「升级为基于 LLM 的分类」，实施时改为**加权启发式为主 + LLM 可选增强**——理由：纯 LLM 与「离线自治、零强制依赖」发布承诺冲突；生成成本报告先花 LLM 费逻辑自相矛盾；旧启发式真实缺陷是算法问题（首匹配即返回、无词边界、无信号密度），加权评分已解决主要误判。

---

## 四、验收指标（v1.5.0 准出）✅ 全部完成

| 维度 | 准出条件 |
|------|----------|
| **T** rust | hy3 限免日期一致；测试数据无英文模型名 |
| **R** eliability | 官方倍率覆盖路径 CI 真实验证；错误处理细化 |
| **A** daptability | 补充 OS 兼容性 / 数据量上限 / trace 格式说明 |
| **C** onvention | 文档数字与实测 ±0 |
| **E** ffectiveness | 示例报告 CI 自动生成；至少 1 个非 WorkBuddy 适配器跑通（Claude Code） |

---

## 五、下一步（可选项）

- 报告端消费 `_task_confidence`：任务类型表格标注低置信度行（⚠️）
- `fetch_pricing.py` 接入 CI 定时跑 `--check`，过期自动开 issue
- Claude Code 适配器增强（需等 Claude Code 落盘 Skills/自动化数据）

---

*本页内容源自技能仓库 `OPTIMIZATION_PLAN.md`（2026-09-04/05），当前已演进至 v1.5.0（398 用例全绿，已发布）。*
