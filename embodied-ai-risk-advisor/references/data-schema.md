# 具身智能风险诊断与保险规划 Skill — 数据结构定义

本文件定义 `embodied-ai-risk-advisor` skill 中所有使用的数据结构，包括输入输出、中间状态和最终报告的完整 Schema。

---

## 1. 公司锚定结构 (CompanyAnchor)

用于锚定目标公司的基本身份和产业链位置，是后续所有诊断推理的基础上下文。

```json
{
  "company_name": "string",
  "company_id": "string",
  "anchor_source": "tyc | web | user_input",
  "anchor_mode": "A | B | C",
  "industry_chain_position": "upstream_component | upstream_data | midstream_oem | midstream_platform | downstream_application | downstream_vertical",
  "sub_sector": "humanoid | quadruped | cobot | industrial | reducer | servo | sensor | chip | data_factory | vla_model | warehouse | assembly | inspection | consumer | medical | special",
  "chain_extent": "single | cross_chain",
  "cross_chain_layers": ["upstream", "midstream"]
}
```

### 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `company_name` | string | 公司全称 |
| `company_id` | string | 公司内部标识（天眼查ID或UUID） |
| `anchor_source` | enum | 锚定信息来源：天眼查(tyc) / 网络搜索(web) / 用户直接输入(user_input) |
| `anchor_mode` | enum | 锚定模式：A(仅有公司名) / B(有公司名+行业) / C(完整信息) |
| `industry_chain_position` | enum | 产业链位置，共6类 |
| `sub_sector` | enum | 细分赛道，共16类 |
| `chain_extent` | enum | 产业链覆盖范围：单环节(single) / 跨环节(cross_chain) |
| `cross_chain_layers` | array | 当 `chain_extent=cross_chain` 时，填写覆盖的产业链环节 |

---

## 2. 风险项结构 (RiskItem)

代表一条具体识别出的风险，包含严重等级、评分、证据链和保险关联度。

```json
{
  "risk_id": "string",
  "name": "string",
  "domain": "supply_chain | technology | regulatory | operational | market | talent",
  "chain_layer": "upstream | midstream | downstream | cross_chain",
  "severity": "high | medium | low",
  "probability": 0.0,
  "impact": 0.0,
  "risk_score": 0.0,
  "reasoning_source": "rule_hits | llm_added | llm_calibrated | blind_spot | case_reference",
  "description": "string",
  "evidence": [
    {
      "text": "string",
      "source": "string",
      "tool": "string",
      "url": "string"
    }
  ],
  "insurance_relevance": "high | medium | low | uninsurable",
  "watch_points": ["string"]
}
```

### 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `risk_id` | string | 风险唯一标识，格式：`RISK-{domain}-{序号}` |
| `name` | string | 风险名称，简洁描述（≤20字） |
| `domain` | enum | 风险域，共6类 |
| `chain_layer` | enum | 该风险主要影响的产业链环节 |
| `severity` | enum | 严重等级：高(high) / 中(medium) / 低(low) |
| `probability` | float | 发生概率，0.0-1.0 |
| `impact` | float | 影响程度，0.0-1.0 |
| `risk_score` | float | 风险综合评分，由 `probability × impact × 权重` 计算得出 |
| `reasoning_source` | enum | 推理来源：规则命中 / LLM新增 / LLM校准 / 盲点触发 / 案例引用 |
| `description` | string | 风险详细描述 |
| `evidence` | array | 证据链，每条证据包含文本、来源、工具、URL |
| `insurance_relevance` | enum | 保险关联度：高(可投保) / 中(部分可保) / 低(难投保) / 不可保(uninsurable) |
| `watch_points` | array | CEO应重点关注的预警信号 |

---

## 3. 盲点项结构 (BlindSpotItem)

代表CEO"不知道自己不知道"的风险盲区，是本 skill 的核心差异化价值。

```json
{
  "blind_spot_id": "string",
  "name": "string",
  "trigger_condition": "string",
  "detection_logic": "string",
  "persuasion_hook": "string",
  "case_anchor": "string",
  "insurance_gap": "string",
  "recommended_action": "string",
  "ceo_awareness_gap": "high | medium | low",
  "risk_severity": "high | medium | low"
}
```

### 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `blind_spot_id` | string | 盲点唯一标识，格式：`BLIND-{序号}` |
| `name` | string | 盲点名称 |
| `trigger_condition` | string | 触发条件：什么情况下此盲点会被激活 |
| `detection_logic` | string | 检测逻辑：如何通过数据/推理发现此盲点 |
| `persuasion_hook` | string | 说服钩子：用一句话让CEO意识到盲点的严重性 |
| `case_anchor` | string | 案例锚点：关联的真实案例ID |
| `insurance_gap` | string | 保险缺口：此盲点对应的未覆盖风险 |
| `recommended_action` | string | 建议行动 |
| `ceo_awareness_gap` | enum | CEO认知缺口程度：高(完全没意识到) / 中(有部分意识) / 低(已注意到) |
| `risk_severity` | enum | 该盲点若爆发的风险严重等级 |

---

## 4. 保险产品结构 (InsuranceProduct)

代表一条匹配的保险产品信息，来源于市场调研和案例提取。

```json
{
  "product_id": "string",
  "name": "string",
  "insurer": "string",
  "market": "CN | INTL",
  "type": "ai_native | traditional_extended | comprehensive",
  "coverage": ["string"],
  "exclusions": ["string"],
  "target_segment": "string",
  "coverage_limits": {
    "min": 0,
    "max": 0,
    "currency": "CNY | USD"
  },
  "priority": "P0 | P1 | P2 | P3",
  "notes": "string",
  "source": "string",
  "updated_at": "YYYY-MM-DD"
}
```

### 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `product_id` | string | 产品唯一标识 |
| `name` | string | 产品名称 |
| `insurer` | string | 承保公司 |
| `market` | enum | 适用市场：中国(CN) / 国际(INTL) |
| `type` | enum | 产品类型：AI专属险 / 传统扩展险 / 综合险 |
| `coverage` | array | 保障范围列表 |
| `exclusions` | array | 除外责任列表 |
| `target_segment` | string | 目标客群描述 |
| `coverage_limits` | object | 保额区间（最小值/最大值/货币单位） |
| `priority` | enum | 投保优先级：P0(必须) / P1(强烈建议) / P2(建议) / P3(可选) |
| `notes` | string | 补充说明 |
| `source` | string | 信息来源（URL或文档名） |
| `updated_at` | string | 信息更新日期 |

---

## 5. 案例结构 (CaseItem)

用于 RAG 检索和盲点触发的真实/验证案例。

```json
{
  "id": "string",
  "title": "string",
  "industry": "robotics | ai | hardware",
  "chain_layer": "upstream | midstream | downstream",
  "domain": "supply_chain | technology | regulatory | operational | market | talent",
  "sub_sector": "string",
  "region": "CN | US | EU | JP | KR | SEA | Global",
  "year": 2025,
  "verified": true,
  "url": "string",
  "description": "string",
  "loss": "string",
  "loss_amount": 0,
  "loss_currency": "CNY | USD | EUR",
  "lesson": "string",
  "blind_spot_relevance": ["string"],
  "source": "string"
}
```

### 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | 案例唯一标识 |
| `title` | string | 案例标题 |
| `industry` | enum | 所属行业 |
| `chain_layer` | enum | 涉及产业链环节 |
| `domain` | enum | 风险域 |
| `sub_sector` | string | 细分赛道（自由文本） |
| `region` | enum | 发生地区 |
| `year` | int | 发生年份 |
| `verified` | bool | 是否已验证（来源可靠） |
| `url` | string | 案例来源URL |
| `description` | string | 案例描述 |
| `loss` | string | 损失描述 |
| `loss_amount` | int | 损失金额（数字） |
| `loss_currency` | enum | 损失金额货币单位 |
| `lesson` | string | 教训总结 |
| `blind_spot_relevance` | array | 关联的盲点ID列表 |
| `source` | string | 案例来源（媒体/报告名） |

---

## 6. 完整报告结构 (Report)

最终输出给 CEO 的完整报告 JSON 结构，用于渲染 PDF/HTML 报告。

```json
{
  "version": "1.0",
  "generated_at": "YYYY-MM-DDTHH:MM:SSZ",
  "anchor": {},
  "intel_sources": [
    {
      "field": "string",
      "source": "string",
      "tool": "string"
    }
  ],
  "company": {
    "name": "string",
    "chain_position": "string",
    "sub_sector": "string",
    "chain_extent": "string",
    "funding_stage": "string",
    "team_size": "string",
    "headquarters": "string",
    "core_business": "string",
    "key_products": ["string"],
    "deployment_scenes": ["string"],
    "tech_stack": ["string"],
    "existing_policies": ["string"]
  },
  "risks": [],
  "blind_spots": [],
  "insurance_plan": {
    "matched_products": [],
    "priority_matrix": {
      "P0": [],
      "P1": [],
      "P2": [],
      "P3": []
    },
    "uninsurable_risks": [],
    "coverage_gap_analysis": {}
  },
  "cases": [],
  "risk_scores": {
    "supply_chain": 0,
    "technology": 0,
    "regulatory": 0,
    "operational": 0,
    "market": 0,
    "talent": 0,
    "overall": 0
  },
  "disclaimer": "string"
}
```

### 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `version` | string | 报告 Schema 版本 |
| `generated_at` | string | 报告生成时间（ISO 8601） |
| `anchor` | object | 公司锚定信息（CompanyAnchor结构） |
| `intel_sources` | array | 情报来源清单，记录每个字段的数据来源和使用的工具 |
| `company` | object | 公司详细信息 |
| `risks` | array | 识别出的风险列表（RiskItem结构） |
| `blind_spots` | array | 识别出的盲点列表（BlindSpotItem结构） |
| `insurance_plan` | object | 保险规划方案 |
| `insurance_plan.matched_products` | array | 匹配的保险产品列表 |
| `insurance_plan.priority_matrix` | object | 按优先级（P0-P3）分组的投保建议 |
| `insurance_plan.uninsurable_risks` | array | 不可投保的风险列表 |
| `insurance_plan.coverage_gap_analysis` | object | 保障缺口分析 |
| `cases` | array | 引用的相关案例列表（CaseItem结构） |
| `risk_scores` | object | 各维度风险评分（0-100） |
| `disclaimer` | string | 免责声明全文 |

---

## 7. 产业链定位决策树

根据公司业务描述中的关键词信号，自动判断产业链位置和细分赛道。

### 决策树规则

```
输入：公司业务描述文本
输出：industry_chain_position + sub_sector
```

#### 第一层：判断产业链环节

| 关键词信号 | 产业链位置 (industry_chain_position) | 细分赛道 (sub_sector) |
|-----------|--------------------------------------|----------------------|
| 减速器 / 伺服电机 / 传感器 / 芯片 / 激光雷达 | upstream_component | reducer / servo / sensor / chip |
| 数据标注 / 数据工厂 / 训练数据 / 仿真数据 | upstream_data | data_factory |
| 整机装配 / OEM / 代工 / 本体制造 | midstream_oem | 根据产品形态进一步判断 |
| 操作系统 / 平台 / 中间件 / VLA模型 / 大模型 | midstream_platform | vla_model |
| 仓储 / 拣选 / 搬运 / 配送 | downstream_application | warehouse |
| 装配 / 焊接 / 喷涂 / 检测 | downstream_application | assembly / inspection |
| 消费级 / 家庭 / 陪伴 / 扫地 / 割草 | downstream_vertical | consumer |
| 医疗 / 手术 / 康复 / 辅助 | downstream_vertical | medical |
| 特种 / 军工 / 消防 / 巡逻 / 防爆 | downstream_vertical | special |

#### 第二层：判断产品形态（仅 midstream_oem 和 downstream 环节）

| 关键词信号 | sub_sector |
|-----------|-----------|
| 人形 / 双足 / 仿人 | humanoid |
| 四足 / 机器狗 / 足式 | quadruped |
| 协作机器人 / 机械臂 / 机械手 / cobot | cobot |
| 工业机器人 / AGV / AMR | industrial |

#### 第三层：判断产业链覆盖范围

- 若公司同时涉及多个环节（如"同时做传感器和整机"）→ `chain_extent = "cross_chain"`，`cross_chain_layers` 填写所有涉及环节
- 若公司仅涉及单一环节 → `chain_extent = "single"`，`cross_chain_layers = []`

### 决策树伪代码

```
function determineChainPosition(companyDescription):
    description = lowercase(companyDescription)
    
    if contains(description, ["减速器", "伺服", "传感器", "芯片", "激光雷达"]):
        return "upstream_component", mapSubSector(description)
    
    if contains(description, ["数据标注", "数据工厂", "训练数据"]):
        return "upstream_data", "data_factory"
    
    if contains(description, ["VLA", "大模型", "操作系统", "平台", "中间件"]):
        return "midstream_platform", "vla_model"
    
    if contains(description, ["整机", "本体", "OEM", "代工"]):
        return "midstream_oem", mapProductForm(description)
    
    if contains(description, ["仓储", "拣选", "搬运"]):
        return "downstream_application", "warehouse"
    
    if contains(description, ["装配", "焊接", "喷涂", "检测"]):
        return "downstream_application", mapApplication(description)
    
    if contains(description, ["医疗", "手术", "康复"]):
        return "downstream_vertical", "medical"
    
    if contains(description, ["消费", "家庭", "陪伴", "扫地"]):
        return "downstream_vertical", "consumer"
    
    if contains(description, ["特种", "军工", "消防", "巡逻"]):
        return "downstream_vertical", "special"
    
    return "unknown", "unknown"
```
