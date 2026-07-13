---
name: embodied-ai-risk-advisor
description: |
  This skill should be used when the user wants to perform risk diagnostics
  and insurance planning for robotics/embodied AI industry companies.
  8-stage workflow: company anchoring, supply chain mapping, risk reasoning,
  blind spot detection, insurance matching, HTML report generation, planning
  chat, and monitoring. Covers upstream (components/data/VLA models), midstream
  (OEM/platform), and downstream (application/vertical) companies in the
  robotics and embodied intelligence sector. Produces a polished interactive
  HTML report designed for founders/CEOs that highlights blind spots they may
  have overlooked, with insurance planning recommendations (coverage types and
  ranges, no quotes). Triggers: "具身智能风险", "机器人保险", "盲点探测",
  "产业链风险", "embodied AI risk", "robotics insurance", "blind spot detector",
  "保险规划建议", "风险诊断报告", "机器人公司风险".
agent_created: true
---

# embodied-ai-risk-advisor

## Overview

具身智能/机器人赛道风险诊断与保险规划 skill。从产业链视角分析目标公司风险，通过盲点探测器引擎发现 CEO 忽略的风险死角，输出精美交互式 HTML 报告（含风险热力图、盲点警示、保险方案矩阵），直接发送给创始人/CEO。

核心设计哲学："三发现" — 发现盲点 · 发现缺口 · 发现优先级

核心原则："诊断风险·规划保障·不含报价" — 可推荐险种和保额区间，绝不报价、不提供购买链接、不使用销售话术。

## Step 0: 加载 References & Connector 状态检查

Skill 触发后，首先依次读取以下 references 文件：

1. `references/compliance.md` — 合规边界（必读，优先于一切）
2. `references/methodology.md` — 八阶段飞轮方法论
3. `references/chain-map.md` — 产业链全景图
4. `references/risk-framework.md` — 风险框架（3链层×6域×24风险）
5. `references/blind-spot-detector.md` — 盲点探测器（12项）
6. `references/insurance-matrix.md` — 保险匹配矩阵
7. `references/case-library.md` — 行业案例库
8. `references/data-schema.md` — 数据结构定义
9. `references/html-report-spec.md` — HTML报告规范

然后检查天眼查 Connector 可用性：

| Connector 状态 | 数据源策略 |
|---------------|-----------|
| 可用 | 天眼查工商数据 + WebSearch 补充融资/产品/事故 |
| 不可用 | WebSearch + WebFetch 降级，标注精度有限 |

## Step 1: 标准调用路径

根据用户意图路由到不同起点阶段：

| 用户输入 | 起点阶段 | 工作流 |
|---------|---------|--------|
| "帮我分析{公司}的风险和保险方案" | ① 公司锚定 | 跑全 ①-⑥ |
| "这家{公司}有什么盲点" | ④ 盲点探测 | 前置 ①②③ → ④⑤⑥ |
| "生成一份具身智能公司风险报告" | ① 公司锚定 | 跑全 ①-⑥ |
| "调整保险方案，预算X万以内" | ⑦ 规划对话 | 基于已有报告 → ⑦ |
| "这家公司最近有什么新风险" | ⑧ 持续追踪 | 对比历史报告 → 增量 |

## Step 2: 公司锚定 (① company-anchor)

三模式消歧：

- **模式 A**：完整企业全称/统一社会信用代码 → 天眼查验证
- **模式 B**：简称/品牌名 → 天眼查搜索候选（最多5条，优先存续+赛道匹配）
- **模式 C**：境外公司/天眼查不可用 → WebSearch + WebFetch 降级

**赛道验证**（新增）：锚定后 WebSearch 搜索 `{公司名} 机器人 OR 具身智能 OR humanoid OR robotics OR VLA OR 灵巧手`，确认赛道归属。无法确认时向用户确认产业链角色。

Session 内锁定：`company_name` + `company_id` + `anchor_source` + `anchor_mode`

## Step 3: 产业链定位 (② chain-mapping)

按 `references/chain-map.md` 中的定位决策树分类：

1. 获取公司主营业务描述（天眼查经营范围 / WebSearch 产品描述）
2. 按关键词信号映射到产业链位置（upstream_component / upstream_data / midstream_oem / midstream_platform / downstream_application / downstream_vertical）
3. 识别跨链延伸（如本体厂自研模型 = 中游+上游延伸）
4. 标注上下游依赖关系

输出：`industry_chain_position` + `sub_sector` + `chain_extent` + `cross_chain_layers` + `upstream_dependencies` + `downstream_scenes`

## Step 4: 风险推理 (③ risk-engine + llm-reasoner)

三层推理：

**第一层：规则引擎 (rule_hits)** — 按 `references/risk-framework.md` 中的条件表达式自动命中 24 项风险。根据产业链位置 + 公司特征触发。

**第二层：LLM 增强 (llm_added)** — 识别 6 类隐性跨域风险：技术债务累积 / 供应链传导 / 监管套利幻觉 / 人才虹吸 / 场景泛化失败 / 保险真空叠加。

**第三层：LLM 校准 (llm_calibrated)** — 按子赛道调整严重度倍率：人形 1.5x / 工业 1.2x / 协作 1.3x / 仓储 1.1x / 消费 1.4x / 特种 1.6x。

每条风险标注 `reasoning_source`：`rule_hits` / `llm_added` / `llm_calibrated` / `blind_spot` / `case_reference`

## Step 5: 盲点探测 (④ blind-spot-detector)

逐项运行 `references/blind-spot-detector.md` 中的 12 个盲点检测器。每个盲点检测器根据公司特征（产品类型/部署场景/技术栈/现有保单）判断是否触发。

命中的盲点生成完整描述：一句话钩子 + 触发场景 + 案例锚点 + 保险缺口 + 建议动作。

按"CEO认知差距 × 风险严重度"排序，得分高的排在最前。

## Step 6: 保险匹配 (⑤ insurance-matching)

按 `references/insurance-matrix.md` 将风险匹配到保险产品：

1. 判断每条风险的 `insurance_relevance`（high/medium/low/uninsurable）
2. 查找匹配的国内产品（cn_001-cn_010）或国际产品（int_001-int_007）
3. 确定保额区间建议
4. 按优先级排序：P0(立即) / P1(3个月内) / P2(6个月内) / P3(12个月内)
5. 标注不可保风险及替代方案

## Step 7: 报告生成 (⑥ report-generation)

按 `references/html-report-spec.md` 生成精美交互式 HTML 报告：

1. 封面区（公司名 + 产业链定位 + 风险评分仪表盘）
2. 产业链定位图
3. 风险热力图（6域×3链层矩阵）
4. **盲点警示区**（核心差异化，位于报告前1/3）
5. 保险方案矩阵（风险→险种→保额→优先级）
6. 保障缺口分析（12类保单×6类AI风险矩阵）
7. 风险评分仪表盘（6维度雷达图）
8. 行业案例参考（3条最相关案例）

从 `references/case-library.md` 中按 industry × chain_layer × domain × region 四维匹配最相关案例。

**报告生成后强制合规自检**（按 `references/compliance.md` 执行5步自检）。

## Step 8: 规划对话 (⑦ planning-chat)

支持用户多轮对话深化保险方案：
- 选择风险维度展开讨论
- 调整保额区间假设
- 讨论不可保风险替代方案
- 模拟预算分配

## Step 9: 持续追踪 (⑧ monitoring)

- 建议关键词监控（诉讼/监管/事故新闻）
- 下次调用对比历史报告，标注变化项
- 新增案例通过 normalizeCase 流程入库

## 合规自检

每次输出前必须执行合规自检：

1. 扫描禁用词：`报价` `产品链接` `销售` `加微` `私聊` `限时` → 命中则替换/删除
2. 检查是否有具体保费数字 → 删除
3. 检查是否有产品购买链接 → 删除
4. 检查免责声明是否完整 → 补全
5. 检查保险产品信息是否标注来源和时效 → 补全

免责声明模板见 `references/compliance.md`。

## 触发词库

中文：具身智能风险 · 机器人保险 · 盲点探测 · 产业链风险 · 保险规划建议 · 风险诊断报告 · 机器人公司风险 · 人形机器人保险 · 协作机器人风险 · 机器人产品责任 · AI责任险 · 具身智能保险规划

英文：embodied AI risk · robotics insurance · blind spot detector · supply chain risk · insurance planning · risk diagnostics report · robotics product liability · AI liability insurance

## 版本信息

- V1 · 2026-07-07 · 初始版本
- 八阶段飞轮 · 3链层×6域×24风险 · 12盲点检测器 · 17款保险产品 · 32条行业案例
