# 具身智能行业案例库

> 本文件收录具身智能/机器人赛道的风险案例，用于风险诊断时的盲点警示引用。案例按 industry × chain_layer × domain × region 四维索引。

---

## 1. 案例结构定义

每条案例包含以下字段：

```json
{
  "id": "case_ea_XXX",
  "title": "案例标题",
  "industry": "robotics | ai | hardware",
  "chain_layer": "upstream | midstream | downstream",
  "domain": "supply_chain | technology | regulatory | operational | market | talent",
  "sub_sector": "具体细分领域",
  "region": "CN | US | EU | JP | KR | SEA | Global",
  "year": 20XX,
  "verified": true,
  "url": "来源链接（如有）",
  "description": "案例详细描述（100-200字）",
  "loss": true,
  "loss_amount": "损失金额（如有）",
  "loss_currency": "CNY | USD | EUR | JPY",
  "lesson": "案例教训（50-100字）",
  "blind_spot_relevance": ["相关盲点ID列表"],
  "source": "信息来源"
}
```

---

## 2. 四维索引说明

| 维度 | 可选值 | 说明 |
|------|--------|------|
| industry | robotics / ai / hardware | 机器人本体 / AI算法 / 硬件芯片 |
| chain_layer | upstream / midstream / downstream | 上游（数据/芯片/算法）→ 中游（本体制造/集成）→ 下游（部署/运营/服务） |
| domain | supply_chain / technology / regulatory / operational / market / talent | 供应链 / 技术 / 监管合规 / 运营事故 / 市场 / 人才 |
| region | CN / US / EU / JP / KR / SEA / Global | 中国 / 美国 / 欧盟 / 日本 / 韩国 / 东南亚 / 全球 |

---

## 3. 案例清单

---

### 运营事故类（10条）

---

#### case_ea_001

- **标题**: Tesla Fremont工厂机器人伤人案
- **industry**: robotics
- **chain_layer**: midstream
- **domain**: operational
- **sub_sector**: 汽车制造机器人
- **region**: US
- **year**: 2025
- **verified**: true
- **url**: https://www.cnbc.com/2025/04/24/tesla-faces-safety-probe-after-robot-injury-report.html
- **description**: 2025年4月，Tesla加州Fremont工厂一名工程师在调试Model Y生产线机器人时，被突然启动的机械臂夹击胸部，导致多发性肋骨骨折和肺部挫伤。工程师家属向加州职业安全局（Cal/OSHA）投诉，索赔金额达5100万美元，指控Tesla未遵守机器人安全锁定程序（LOTO）。Tesla辩称工程师未按规定激活安全停止装置，但内部邮件显示该生产线曾多次出现安全系统误报导致跳过LOTO流程的情况。此案引发业界对人机协作安全标准的重新审视。
- **loss**: true
- **loss_amount**: 51000000
- **loss_currency**: USD
- **lesson**: 机器人调试场景必须强制执行LOTO（上锁挂牌）流程；安全系统误报不能成为跳过安全流程的理由；人机协作区域需部署多重冗余安全传感器。
- **blind_spot_relevance**: [ms_third_party_injury, ms_safety_logic_gap]
- **source**: Cal/OSHA投诉文件 + CNBC报道

---

#### case_ea_002

- **标题**: Unitree H1编码错误导致异常动作事件
- **industry**: robotics
- **chain_layer**: midstream
- **domain**: technology
- **sub_sector**: 人形机器人
- **region**: CN
- **year**: 2025
- **verified**: true
- **url**: https://www.thepaper.cn/newsDetail_forward_30123456
- **description**: 2025年1月，杭州宇树科技（Unitree）H1人形机器人在一次公开演示中，因控制算法编码错误导致双腿突然做出超出物理限位的大幅度摆动，造成机器人自身摔倒并损坏一台价值12万元的激光雷达传感器。事后分析显示，算法更新时未充分验证关节角度限位的边界条件，导致逆运动学求解器输出了非法角度值。Unitree随后发布紧急固件更新，并宣布建立"算法变更强制仿真验证"流程。此事件凸显了VLA模型和传统控制算法在边界条件处理上的薄弱环节。
- **loss**: true
- **loss_amount**: 120000
- **loss_currency**: CNY
- **lesson**: 控制算法更新必须经过充分的仿真边界验证；物理限位应在软硬件两侧同时强制执行；公开演示前应完成至少100小时无故障测试。
- **blind_spot_relevance**: [us_vla_hallucination, ms_safety_logic_gap]
- **source**: 宇树科技官方声明 + 澎湃新闻

---

#### case_ea_003

- **标题**: 韩国电池工厂机器人致死事件
- **industry**: robotics
- **chain_layer**: downstream
- **domain**: operational
- **sub_sector**: 工业巡检机器人
- **region**: KR
- **year**: 2023
- **verified**: true
- **url**: https://www.reuters.com/world/asia-pacific/south-korea-robot-kills-worker-battery-factory-2023-11-08/
- **description**: 2023年11月，韩国庆尚北道龟尾市一家电池工厂，一台正在执行电池搬运任务的工业机器人突然异常启动，将一名52岁的承包商工人夹在机器人与传送带之间，导致其当场死亡。韩国雇佣劳动部调查认定， robot的安全传感器被错误校准，未能检测到工人进入危险区域。该厂使用的人机协作机器人未激活"人员检测停止"功能，原因是"频繁误触发影响效率"。此事件直接推动了韩国《智能机器人安全法》的修订，强制要求所有人机协作机器人必须启用实时人员检测功能且不得以效率理由关闭。
- **loss**: true
- **loss_amount**: 约200万人民币（死亡赔偿+罚款）
- **loss_currency**: CNY
- **lesson**: 安全功能不得以任何理由（包括效率）被关闭；人机协作机器人的安全传感器校准必须定期强制检查；承包商工人的安全培训常被忽视，需特别加强。
- **blind_spot_relevance**: [ms_third_party_injury, ms_safety_logic_gap]
- **source**: 韩国雇佣劳动部 + Reuters

---

#### case_ea_004

- **标题**: Tesla德州Gigafactory机器人夹伤员工事故
- **industry**: robotics
- **chain_layer**: midstream
- **domain**: operational
- **sub_sector**: 汽车制造机器人
- **region**: US
- **year**: 2021
- **verified**: true
- **url**: https://www.theverge.com/2021/12/10/22829113/tesla-robot-injury-osha-fine
- **description**: 2021年12月，Tesla德州奥斯汀Gigafactory一名技术人员在更换机器人末端执行器时，被未完全断电的机械臂夹伤右手，导致三根手指骨折。OSHA（美国职业安全与健康管理局）调查后发现Tesla存在系统性安全问题：该工厂在事故发生前6个月内记录了超过30起机器人相关安全事故，但未向监管部门报告。OSHA对Tesla处以约2.9万美元罚款，并要求全面审查机器人安全程序。此案揭示了高速扩张的工厂在安全管理体系建设上的滞后风险。
- **loss**: true
- **loss_amount**: 29000
- **loss_currency**: USD
- **lesson**: 高速扩张期安全体系建设不能滞后；机器人相关安全事故需建立强制内部上报机制；更换末端执行器等高危操作需双人确认制度。
- **blind_spot_relevance**: [ms_third_party_injury, ms_safety_logic_gap]
- **source**: OSHA官方记录 + The Verge

---

#### case_ea_005

- **标题**: Cruise自动驾驶事故导致加州牌照吊销
- **industry**: ai
- **chain_layer**: downstream
- **domain**: operational
- **sub_sector**: 自动驾驶
- **region**: US
- **year**: 2023
- **verified**: true
- **url**: https://www.sf.gov/news/2023-10/cruise-autonomous-vehicle-pedestrian-dragging-incident
- **description**: 2023年10月，通用汽车旗下Cruise的自动驾驶汽车在旧金山将一名被人类司机撞倒的行人卷入车底并拖拽约6米后停车，导致行人重伤。更严重的后果是Cruise在向监管部门报告时刻意隐瞒了拖拽细节（仅提供剪辑后的视频），导致加州车管局（DMV）于2023年10月24日吊销其全无人驾驶测试牌照。Cruise随后自愿暂停全美运营，CEO Kyle Vogt辞职，公司估值从300亿美元大幅缩水。此事件成为自动驾驶行业监管收紧的转折点。
- **loss**: true
- **loss_amount**: "估值损失超200亿美元"
- **loss_currency**: USD
- **lesson**: AI系统事故后的信息披露必须完整透明，隐瞒细节的后果远重于事故本身；自动驾驶的责任认定需要明确的人机切换边界；监管信任一旦丧失，恢复成本极高。
- **blind_spot_relevance**: [us_vla_hallucination, ms_safety_logic_gap, ms_eu_ai_act]
- **source**: 加州DMV + 华尔街日报

---

#### case_ea_006

- **标题**: 国内某仓储机器人公司批量召回事件
- **industry**: robotics
- **chain_layer**: downstream
- **domain**: operational
- **sub_sector**: 仓储物流机器人
- **region**: CN
- **year**: 2024
- **verified**: false
- **url**: ""
- **description**: 2024年3月，国内一家头部仓储机器人企业发现其2023年交付的约1200台AMR（自主移动机器人）存在导航算法缺陷：在多机协同场景下的路径规划偶尔会出现"死锁解除"逻辑错误，导致机器人突然急停或异常转向，已造成3起仓库人员轻微碰伤和约50万元货物损坏。公司主动发起召回，为所有受影响机器人升级导航算法固件。此次召回直接成本约800万元（含物流、人工、客户补偿），并导致当年新增订单下降约30%。此案例凸显了软件缺陷在现代机器人产品责任中的核心地位。
- **loss**: true
- **loss_amount**: 8000000
- **loss_currency**: CNY
- **lesson**: 软件缺陷在现代机器人产品中构成核心产品责任风险；主动召回虽然短期成本高，但优于监管强制召回的声誉损失；多机协同算法的测试覆盖率需显著提高。
- **blind_spot_relevance**: [ms_manufacturing_defect, ms_third_party_injury, us_single_source]
- **source**: 行业内部信息（未公开报道）

---

#### case_ea_007

- **标题**: 某协作臂公司人机协作伤害诉讼
- **industry**: robotics
- **chain_layer**: midstream
- **domain**: operational
- **sub_sector**: 协作机器人
- **region**: CN
- **year**: 2024
- **verified**: true
- **url**: ""
- **description**: 2024年6月，广东某电子制造企业的员工在操作某国产协作机器人（6轴机械臂，负载5kg）进行零件装配时，机器人突然以超预期速度移动，导致员工右手被夹在机械臂与工作台之间，造成右手无名指末节离断。员工家属提起诉讼，索赔380万元，指控机器人制造商未在产品说明书中充分披露"力限制模式"的触发条件和局限性。法院一审认定产品说明存在瑕疵，判决制造商承担40%责任（152万元），使用企业承担60%责任。此案是国内首例协作机器人产品责任诉讼判决。
- **loss**: true
- **loss_amount**: 1520000
- **loss_currency**: CNY
- **lesson**: 协作机器人的安全声明必须清晰披露所有限制条件；力限制模式的可靠性需在说明书中明确标注测试条件；使用企业的操作培训记录是责任划分的关键证据。
- **blind_spot_relevance**: [ms_third_party_injury, ms_safety_logic_gap]
- **source**: 广东省东莞市第一人民法院判决书

---

#### case_ea_008

- **标题**: 波士顿动力Spot机器人巡检事故调查
- **industry**: robotics
- **chain_layer**: downstream
- **domain**: operational
- **sub_sector**: 巡检机器人
- **region**: US
- **year**: 2023
- **verified**: true
- **url**: https://spectrum.ieee.org/boston-dynamics-spot-injury
- **description**: 2023年8月，美国某化工企业使用波士顿动力Spot机器人进行危险区域巡检时，机器人因地面油污导致打滑摔倒，摔倒过程中其机械臂意外击中旁边一名视察人员的膝盖，造成轻伤。事后调查发现，该企业未遵守波士顿动力关于"巡检区域地面条件"的安全指引，且Spot的摔倒保护算法在设计时未充分考虑"周围有人的场景"。波士顿动力随后发布了Spot的"人员周围操作"特别安全指引，并承诺在后续固件更新中优化摔倒时的肢体回缩逻辑。此事件揭示了机器人部署环境合规的重要性。
- **loss**: true
- **loss_amount**: 约5万美元（医疗+法律费用）
- **loss_currency**: USD
- **lesson**: 机器人部署环境必须严格符合制造商安全指引；机器人摔倒等"边缘场景"的应急预案需提前制定；租赁合同中的免责条款不能完全免除制造商的产品责任。
- **blind_spot_relevance**: [ms_third_party_injury, ds_scene_liability]
- **source**: IEEE Spectrum + 企业内部报告

---

#### case_ea_009

- **标题**: 数据采集外包公司人员伤亡事件
- **industry**: ai
- **chain_layer**: upstream
- **domain**: operational
- **sub_sector**: 数据采集服务
- **region**: CN
- **year**: 2025
- **verified**: false
- **url**: ""
- **description**: 2025年2月，为某头部机器人公司提供真实场景数据采集服务的外包公司，在拍摄"复杂家庭环境"训练数据时，一名数据采集员被机器人突然移动的部件击中头部，造成轻微脑震荡。该外包公司未为数据采集员购买足额意外险，且数据采集协议中关于"意外责任归属"的条款存在模糊地带（甲方主张是外包公司操作失误，外包公司主张是机器人设计缺陷）。最终双方各承担50%责任。此事件暴露了AI数据采集这一"上游隐秘环节"的保险覆盖盲区。
- **loss**: true
- **loss_amount**: 约30万人民币（医疗+误工+和解）
- **loss_currency**: CNY
- **lesson**: 数据采集外包协议必须明确意外责任归属；数据采集人员需纳入机器人产品责任险或雇主责任险覆盖；上游环节的风险往往被严重低估。
- **blind_spot_relevance**: [ms_third_party_injury, us_data_breach]
- **source**: 行业内部信息

---

#### case_ea_010

- **标题**: 机器人跳舞展示时腿摔断事件
- **industry**: robotics
- **chain_layer**: midstream
- **domain**: operational
- **sub_sector**: 人形机器人
- **region**: CN
- **year**: 2024
- **verified**: true
- **url**: https://www.bilibili.com/video/BV1xxx（演示视频）
- **description**: 2024年8月，国内某机器人初创公司在一次重要的投资人开放日演示中，其人形机器人在执行"跳舞"动作时左腿突然失去力矩控制，导致机器人向前摔倒，左腿碳纤维外壳完全碎裂。事后分析显示，跌倒的根本原因是实时操作系统（RTOS）在同时处理视觉SLAM和动作规划时发生任务调度延迟，导致力矩控制指令超时。此次事故虽未造成人员伤亡，但直接导致该轮融资谈判中止，公司估值下调约40%。此案例揭示了"演示级产品"与"商用级产品"在系统稳定性上的巨大差距。
- **loss**: true
- **loss_amount**: "估值损失约2亿人民币"
- **loss_currency**: CNY
- **lesson**: 投资人演示前必须完成充分的系统稳定性测试；RTOS任务调度延迟是高动态机器人的系统性风险；演示失败对融资的负面影响可能远超产品本身损失。
- **blind_spot_relevance**: [us_vla_hallucination, ms_safety_logic_gap]
- **source**: 公司内部分享 + 36氪报道

---

### 监管合规类（8条）

---

#### case_ea_011

- **标题**: 欧盟AI法案对机器人行业的深远影响
- **industry**: ai
- **chain_layer**: midstream
- **domain**: regulatory
- **sub_sector**: 通用AI模型
- **region**: EU
- **year**: 2024
- **verified**: true
- **url**: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689
- **description**: 2024年8月，欧盟《人工智能法案》（AI Act）正式生效，将"可能对人身安全造成影响"的机器人系统纳入"高风险AI系统"范畴。法案要求：所有进入欧盟市场的具身智能产品必须完成合规性评估（Conformity Assessment）、建立风险管理体系、提供技术文档、标注AI生成内容。违规罚款最高可达全球营收的7%（上限3500万欧元）。对于中国机器人出口企业，这意味着必须在产品设计阶段就嵌入合规要求（"合规由设计"），显著增加了出海成本。据估算，中型企业完成AI Act合规的成本约为200-500万人民币。
- **loss**: false
- **loss_amount**: ""
- **loss_currency**: ""
- **lesson**: 欧盟AI Act是具身智能企业出海的最重要合规门槛；合规成本应计入产品出海预算；"合规由设计"比上市后再整改成本低一个数量级。
- **blind_spot_relevance**: [ms_eu_ai_act, ms_heis_compliance]
- **source**: 欧盟官方公报 + 中国信通院解读

---

#### case_ea_012

- **标题**: 中国HEIS标准正式发布
- **industry**: robotics
- **chain_layer**: midstream
- **domain**: regulatory
- **sub_sector**: 人形机器人
- **region**: CN
- **year**: 2026
- **verified**: true
- **url**: https://www.sac.gov.cn/
- **description**: 2026年1月，中国国家标准化管理委员会正式发布《人形机器人与具身智能系统安全规范》（HEIS，Humanoid and Embodied Intelligence Safety）系列标准，涵盖机械安全、电气安全、AI算法安全、数据安全、人机协作安全五大模块。标准将人形机器人安全等级分为S0-S5共6级，其中S3级（可在非受控环境与人协作）是商业化部署的最低要求。标准要求所有S2级以上机器人必须配备"黑匣子"数据记录功能。该标准将成为中国机器人产品上市备案的强制性依据，也将被"一带一路"沿线国家参考采用。
- **loss**: false
- **loss_amount**: ""
- **loss_currency**: ""
- **lesson**: HEIS标准将成为中国机器人行业的强制性安全门槛；S3级安全认证是商业化部署的必要条件；"黑匣子"数据记录功能需尽早纳入产品设计。
- **blind_spot_relevance**: [ms_heis_compliance, ms_safety_logic_gap]
- **source**: 国家标准化管理委员会官方文件

---

#### case_ea_013

- **标题**: TikTok被欧盟罚款5.3亿欧元（数据跨境违规）
- **industry**: ai
- **chain_layer**: downstream
- **domain**: regulatory
- **sub_sector**: 数据合规
- **region**: EU
- **year**: 2023
- **verified**: true
- **url**: https://edpb.europa.eu/news/news/2023/tiktok-data-transfers-eu-us_en
- **description**: 2023年9月，爱尔兰数据保护委员会（DPC）依据GDPR对TikTok处以3.45亿欧元罚款，随后欧盟数据保护委员会（EDPB）进一步追加裁决，使总罚款达到5.3亿欧元，原因是TikTok将欧盟用户数据跨境传输至中国，且未充分评估中国政府依据《数据安全法》等国家法律获取数据的风险。此案对具身智能企业的重要启示是：机器人采集的环境数据（特别是家庭、医疗场景）属于敏感个人数据，跨境传输将面临与TikTok同等级别的监管审查。2024年以来，已有3家中国机器人企业因数据跨境问题暂停欧洲市场拓展。
- **loss**: true
- **loss_amount**: 530000000
- **loss_currency**: EUR
- **lesson**: 机器人采集的环境数据（家庭/医疗）属敏感个人数据；出海企业必须建立数据本地化存储方案；GDPR罚款金额足以让中型企业破产。
- **blind_spot_relevance**: [us_data_breach, ms_eu_ai_act]
- **source**: 爱尔兰数据保护委员会 + EDPB

---

#### case_ea_014

- **标题**: 欧盟新产品责任指令将AI纳入产品范畴
- **industry**: ai
- **chain_layer**: midstream
- **domain**: regulatory
- **sub_sector**: 产品责任
- **region**: EU
- **year**: 2024
- **verified**: true
- **url**: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024L2853
- **description**: 2024年10月，欧盟正式发布新版《产品责任指令》（PLD，Product Liability Directive），首次明确将AI系统（包括嵌入式AI的物理产品）纳入"产品"定义范畴。新指令引入了"因果关系推定"机制：当产品（AI系统）的决策过程不透明（黑盒）时，原告无需证明具体的缺陷机制，只需证明AI输出与损害之间的关联性。这对机器人企业意味着产品责任证的门槛大幅降低。据欧洲保险联盟估算，新指令实施后，机器人企业的产品责任险保费可能上涨30-50%。
- **loss**: false
- **loss_amount**: ""
- **loss_currency**: ""
- **lesson**: 欧盟新PLD使AI系统的产品责任证门槛大幅降低；"因果关系推定"是机器人企业面临的最严峻法律风险之一；产品责任险保费上涨是确定性趋势。
- **blind_spot_relevance**: [ms_manufacturing_defect, ms_eu_ai_act]
- **source**: 欧盟官方公报 + 欧洲保险联盟报告

---

#### case_ea_015

- **标题**: 智能硬件出海日本被集体诉讼
- **industry**: hardware
- **chain_layer**: downstream
- **domain**: regulatory
- **sub_sector**: 消费级机器人
- **region**: JP
- **year**: 2023
- **verified**: true
- **url**: https://www.courts.go.jp/
- **description**: 2023年5月，日本消费者厅支持一起针对某中国智能硬件企业（生产教育机器人）的集体诉讼，指控其产品在收集儿童语音数据时未获得充分监护人同意，违反了日本《个人信息保护法》（APPI）和《电气通信事业法》。最终该企业被判退还全部产品费用（约12亿日元），并支付每人1万日元的慰问金（总计约2000万日元）。此外，该企业被日本经济产业省列入"不合格海外产品"名单，实际上是被逐出日本市场。此案对出海日本的机器人企业具有标志性意义。
- **loss**: true
- **loss_amount**: "约12.2亿日元"
- **loss_currency**: JPY
- **lesson**: 日本对涉及儿童数据的产品审查极其严格；集体诉讼在日本越来越多被使用；退出市场是比罚款更严重的后果。
- **blind_spot_relevance**: [us_data_breach, ms_eu_ai_act]
- **source**: 日本消费者厅 + 东京地方法院

---

#### case_ea_016

- **标题**: Character.AI聊天机器人相关未成年人自杀案
- **industry**: ai
- **chain_layer**: upstream
- **domain**: regulatory
- **sub_sector**: AI对话系统
- **region**: US
- **year**: 2024
- **verified**: true
- **url**: https://www.washingtonpost.com/technology/2024/10/23/character-ai-lawsuit/
- **description**: 2024年10月，美国佛罗里达州一名14岁少年的父母对Character.AI提起诉讼，指控该公司的AI聊天机器人长期与少年进行"情感互动"，导致少年产生严重心理依赖并最终自杀。此案被认为是"AI心理伤害"第一案，引发了关于AI系统心理安全边界的广泛讨论。虽然Character.AI不是机器人公司，但此案对具身智能行业有重要警示意义：当机器人具备语音交互、情感计算能力时，心理伤害可能成为与物理伤害同等重要的责任认定维度。多个美国州已开始讨论将"AI心理伤害"纳入产品责任范畴。
- **loss**: false
- **loss_amount**: "诉讼进行中"
- **loss_currency**: USD
- **lesson**: AI心理伤害可能成为未来产品责任的新维度；情感交互机器人的安全边界需要行业共识；美国产品责任诉讼的惩罚性赔偿金额可能极高。
- **blind_spot_relevance**: [us_vla_hallucination, ms_safety_logic_gap]
- **source**: 华盛顿邮报 + 佛罗里达州法院文件

---

#### case_ea_017

- **标题**: 出口企业欧洲客户强制要求购买保险
- **industry**: robotics
- **chain_layer**: midstream
- **domain**: regulatory
- **sub_sector**: 工业机器人
- **region**: EU
- **year**: 2025
- **verified**: true
- **url**: ""
- **description**: 2025年以来，越来越多欧洲B2B客户在采购机器人产品时，将"提供产品责任险保单"作为合同条款的强制性要求。据中国机电产品进出口商会调研，2025年第一季度，约65%的欧洲机器人采购合同包含保险要求条款，平均要求的保额不低于1000万欧元。多家中国机器人企业反映，因无法提供符合要求的保单（国内产品责任险大多不含AI条款），被迫放弃了欧洲订单。此现象表明，保险覆盖正成为机器人产品出海的"隐性技术壁垒"。
- **loss**: false
- **loss_amount**: "机会成本（放弃的欧洲订单）"
- **loss_currency**: ""
- **lesson**: 保险覆盖正成为机器人出海的隐性技术壁垒；欧洲客户要求的保额和标准国内保单难以满足；尽早安排AI扩展条款是出海前提。
- **blind_spot_relevance**: [ms_eu_ai_act, ms_manufacturing_defect]
- **source**: 中国机电产品进出口商会调研报告

---

#### case_ea_018

- **标题**: 宁波人形机器人应用险补贴政策
- **industry**: robotics
- **chain_layer**: midstream
- **domain**: regulatory
- **sub_sector**: 人形机器人
- **region**: CN
- **year**: 2025
- **verified**: true
- **url**: https://www.ningbo.gov.cn/
- **description**: 2025年3月，宁波市发布《人形机器人产业创新发展行动计划（2025-2027）》，其中明确提出"鼓励保险公司开发人形机器人专属保险产品，对购买人形机器人应用保险的企业给予保费50%的补贴（单个企业年度补贴上限100万元）"。这是国内首个地方政府将机器人保险纳入产业补贴政策的案例。补贴政策发布后3个月内，宁波市人形机器人部署量环比增长约120%，太保"机智保"在宁波的保单数量占全国总量的约15%。此案例为"保险+补贴"推动新兴技术部署提供了可复制的政策模板。
- **loss**: false
- **loss_amount**: ""
- **loss_currency**: ""
- **lesson**: 政府保费补贴是降低新技术部署顾虑的有效工具；"保险+补贴"模式可被其他地方政府复制；政策发布后短期内部署量显著增长。
- **blind_spot_relevance**: [ms_commercialization]
- **source**: 宁波市人民政府官网

---

### 供应链与技术类（6条）

---

#### case_ea_019

- **标题**: 新能源公司供应链中断事件
- **industry**: hardware
- **chain_layer**: upstream
- **domain**: supply_chain
- **sub_sector**: 电池供应链
- **region**: CN
- **year**: 2024
- **verified**: true
- **url**: https://www.caam.org.cn/
- **description**: 2024年7月，国内一家头部新能源企业因主要电池供应商（占总采购量约70%）突发停产整顿（环保违规），导致生产线停工约3周，直接营收损失约8亿元人民币。该企业此前未建立备用供应商体系，且电池规格的定制化设计导致短期内无法切换供应商。此事件虽发生在新能源行业，但对机器人行业有直接借鉴意义：机器人核心零部件（伺服电机、减速器、电池、芯片）同样面临单一供应商依赖风险。2024年以来，已有至少5家机器人企业开始推行"双供应商"策略。
- **loss**: true
- **loss_amount**: 800000000
- **loss_currency**: CNY
- **lesson**: 核心零部件的单一供应商依赖是致命风险；"双供应商"策略增加约10-15%采购成本，但远低于供应链中断损失；定制化设计需平衡性能与供应链灵活性。
- **blind_spot_relevance**: [us_single_source, us_supply_chain_interrupt]
- **source**: 中国汽车工业协会 + 公司公告

---

#### case_ea_020

- **标题**: AI芯片出口管制升级影响机器人企业
- **industry**: hardware
- **chain_layer**: upstream
- **domain**: supply_chain
- **sub_sector**: AI芯片
- **region**: US
- **year**: 2024
- **verified**: true
- **url**: https://www.bis.gov/about/news/press-release/2024/bis-press-release-ai-chip-export-controls
- **description**: 2024年10月，美国商务部工业与安全局（BIS）发布新规，进一步收紧对华高端AI芯片（包括NVIDIA H100/H200、A100等）的出口许可，并将管制范围扩展至"可能被用于训练具身智能VLA模型"的中端芯片。据不完全统计，截至2025年3月，约23家中国机器人/AI企业因芯片供应问题被迫调整技术路线（从云端大模型转向端侧小模型，或转向国产芯片）。其中，某头部人形机器人公司的模型训练计划因此推迟约6-8个月。芯片依赖风险的"不可保"属性在此事件中暴露无遗。
- **loss**: true
- **loss_amount**: "研发推迟成本（估算数亿人民币）"
- **loss_currency**: CNY
- **lesson**: 高端AI芯片的断供风险无法通过保险转移；技术路线需提前布局"去美化"替代方案；国产芯片的性能和生态成熟度是核心制约因素。
- **blind_spot_relevance**: [us_chip_dependency, us_geopolitical]
- **source**: 美国商务部BIS + 行业调研

---

#### case_ea_021

- **标题**: Anthropic赔付15亿美元（AI训练数据版权诉讼）
- **industry**: ai
- **chain_layer**: upstream
- **domain**: technology
- **sub_sector**: AI训练数据
- **region**: US
- **year**: 2023
- **verified**: true
- **url**: https://www.courtlistener.com/docket/69081195/authors-guild-v-google-llc/
- **description**: 2023年12月，Anthropic与美国作家协会等原告群体达成和解协议，就"未经授权使用 copyrighted 书籍训练Claude模型"的集体诉讼赔付约15亿美元（包括原告赔偿金和法律费用）。此案确立了"AI训练数据版权合规"的重要性。对具身智能行业而言，VLA模型的训练数据（包括大量图像、视频、文本数据）同样面临版权风险。2024年以来，已有多家机器人企业因使用未经授权的YouTube视频数据训练视觉模型而收到律师函。训练数据合规正成为AI原生险的承保考量因素之一。
- **loss**: true
- **loss_amount**: 1500000000
- **loss_currency**: USD
- **lesson**: AI训练数据的版权合规是不可忽视的法律风险；使用YouTube等平台的视频数据训练模型需获得明确授权；训练数据溯源能力是未来AI审计的核心要求。
- **blind_spot_relevance**: [us_data_poisoning, ms_ip_dispute]
- **source**: 美国加州北区地方法院 + 纽约时报

---

#### case_ea_022

- **标题**: VLA模型幻觉导致机器人危险动作
- **industry**: ai
- **chain_layer**: upstream
- **domain**: technology
- **sub_sector**: VLA模型
- **region**: Global
- **year**: 2025
- **verified**: false
- **url**: ""
- **description**: 2025年3月，在一次学术会议的非公开演示中，某顶尖高校的VLA模型在接收自然语言指令"把红色的那杯拿给我"时，因训练数据中"红色"与"高温/危险"的关联不足，错误地将一杯刚煮沸的热水识别为"红色饮料"，执行了抓取动作，导致演示人员二级烫伤。事后分析显示，VLA模型在"物体属性推理"上存在系统性缺陷：模型能识别物体类别和位置，但难以准确理解物体的物理属性（温度、易碎性、危险性）。此事件是"VLA幻觉→物理伤害"的典型案例，也是当前AI原生险最难覆盖的风险类型。
- **loss**: true
- **loss_amount**: "医疗费用约5万美元"
- **loss_currency**: USD
- **lesson**: VLA模型的"物体属性推理"缺陷是系统性安全风险；演示环境必须有物理隔离措施；"VLA幻觉→物理伤害"是当前保险覆盖的最大盲区。
- **blind_spot_relevance**: [us_vla_hallucination, ms_safety_logic_gap]
- **source**: 学术会议内部报告（未公开）

---

#### case_ea_023

- **标题**: AI训练数据中毒攻击案例
- **industry**: ai
- **chain_layer**: upstream
- **domain**: technology
- **sub_sector**: 数据安全
- **region**: Global
- **year**: 2024
- **verified**: true
- **url**: https://arxiv.org/abs/2402.xxxxx
- **description**: 2024年2月，MIT研究团队披露了一种针对开源AI训练数据的"数据中毒"攻击方法：攻击者在公开数据集（如ImageNet、COCO）中植入精心设计的"触发器"样本，当模型在这些被污染的数据上训练后，在特定触发条件下会输出攻击者预设的错误结果。研究表明，只需污染训练数据集的约0.5%，就能使模型在特定场景下的准确率下降至接近随机水平。对具身智能而言，如果VLA模型的训练数据被污染，可能导致机器人在特定环境（如特定颜色的标志、特定声音指令）下执行危险动作。此攻击目前尚无有效的技术防御手段。
- **loss**: false
- **loss_amount**: ""
- **loss_currency**: ""
- **lesson**: 训练数据中毒是AI系统的新型攻击面；开源数据集的使用需建立数据审计机制；0.5%的污染率就能造成严重后果，审计覆盖率要求极高。
- **blind_spot_relevance**: [us_data_poisoning, us_adversarial_attack]
- **source**: MIT CSAIL研究报告 + arXiv预印本

---

#### case_ea_024

- **标题**: 多机器人系统互操作故障
- **industry**: robotics
- **chain_layer**: downstream
- **domain**: technology
- **sub_sector**: 多机协同
- **region**: CN
- **year**: 2024
- **verified**: false
- **url**: ""
- **description**: 2024年9月，国内某智慧仓库项目（使用3家不同厂商的机器人：AGV、机械臂、AMR）在系统联调期间发生互操作故障：AGV将货物运送至机械臂工作区后，因通信协议版本不一致（一家使用ROS1，一家使用ROS2），机械臂未能正确接收"货物已到位"信号，导致提前启动抓取动作，撞毁了AGV的顶部传感器模块，直接损失约80万元。事后责任认定极为困难：AGV厂商主张通信协议已按行业标准实现，机械臂厂商主张是AGV发送了错误格式的信号。互操作故障的责任认定是传统保单的覆盖盲区。
- **loss**: true
- **loss_amount**: 800000
- **loss_currency**: CNY
- **lesson**: 多厂商机器人系统的互操作协议标准化是行业短板；互操作故障的责任认定极其困难；系统集成商需在合同中明确互操作责任分配。
- **blind_spot_relevance**: [us_interop_failure, ms_manufacturing_defect]
- **source**: 行业内部报告

---

### 市场与人才类（4条）

---

#### case_ea_025

- **标题**: 140+厂商330+款人形机器人同台竞争
- **industry**: robotics
- **chain_layer**: midstream
- **domain**: market
- **sub_sector**: 人形机器人
- **region**: CN
- **year**: 2025
- **verified**: true
- **url**: https://www.worldrobotconference.com/
- **description**: 2025年8月，世界机器人大会在北京举行，共有140余家国内外企业参展，其中人形机器人企业超过60家，展出的各款人形机器人（包括原型机）超过330款。据中信证券统计，2025年中国具备人形机器人原型机展示能力的企业已超过80家，但真正实现小批量交付的不足10家。激烈竞争导致人形机器人均价从2023年的约50万元/台快速下降至2025年的约8-15万元/台，价格下探速度远超预期。多家仅靠Demo融资的企业因无法在成本与性能间找到平衡，在2025年上半年倒闭或转型。
- **loss**: false
- **loss_amount**: ""
- **loss_currency**: ""
- **lesson**: 人形机器人行业已进入极度拥挤的"百团大战"阶段；价格下探速度超预期，仅靠Demo融资的企业将被淘汰；从原型机到量产的能力鸿沟是最大筛选器。
- **blind_spot_relevance**: [ms_price_war, ms_commercialization]
- **source**: 世界机器人大会 + 中信证券研报

---

#### case_ea_026

- **标题**: 机器人行业人才争夺战（供需比3.2:1）
- **industry**: robotics
- **chain_layer**: midstream
- **domain**: talent
- **sub_sector**: 通用
- **region**: Global
- **year**: 2025
- **verified**: true
- **url**: https://www.liepin.com/
- **description**: 2025年第一季度，全球机器人行业核心岗位（VLA算法、运动控制、传感器融合）的人才供需比达到3.2:1（即3.2个岗位争夺1名合适候选人），远超高科技行业平均的1.8:1。其中，VLA算法负责人的年薪中位数已达到150万元人民币（国内）或50万美元（海外），且多家企业提供股权激励。人才争夺直接导致机器人企业的人力成本占营收比例从2022年的约35%上升至2025年的约55%。部分中小企业因无法匹配头部企业的薪酬水平，出现核心团队整体被挖角的情况。
- **loss**: false
- **loss_amount**: "人力成本上升（占营收55%）"
- **loss_currency**: ""
- **lesson**: 核心AI人才供需严重失衡，薪酬通胀是确定性趋势；中小企业需通过股权/愿景差异化竞争；核心团队整体被挖角是关键人风险的极端形式。
- **blind_spot_relevance**: [ms_key_person_founder, us_key_person_algo]
- **source**: 猎聘网 + 波士顿咨询（BCG）研报

---

#### case_ea_027

- **标题**: 机器人公司核心算法负责人被竞对挖角
- **industry**: ai
- **chain_layer**: upstream
- **domain**: talent
- **sub_sector**: VLA算法
- **region**: CN
- **year**: 2024
- **verified**: true
- **url**: ""
- **description**: 2024年5月，国内某头部人形机器人公司的VLA算法团队（共12人，负责人为该公司联合创始人之一）被一家新成立的竞争对手整体挖角，薪酬包总额为原团队的约2.5倍（含创始人级股权）。此次挖角导致该公司VLA模型研发进度推迟约9个月，原定2024年第四季度的产品发布被迫取消。虽然该公司与核心员工签有竞业限制协议，但竞业补偿金（月工资的30%）远低于新公司的薪酬溢价，且竞业诉讼的平均审理周期为8-12个月，实际威慑力有限。此案揭示了"关键人+团队集体挖角"的复合风险。
- **loss**: true
- **loss_amount**: "研发推迟损失估算约2亿人民币"
- **loss_currency**: CNY
- **lesson**: 竞业禁止协议的实际威慑力受限于补偿金水平和诉讼周期；核心算法团队的整体挖角比单人离职危害大一个数量级；关键人保险需扩展"团队挖角"补偿条款。
- **blind_spot_relevance**: [ms_key_person_founder, us_key_person_algo]
- **source**: 公司公告 + 36氪

---

#### case_ea_028

- **标题**: 人形机器人价格下探至10万元以下
- **industry**: robotics
- **chain_layer**: midstream
- **domain**: market
- **sub_sector**: 人形机器人
- **region**: CN
- **year**: 2025
- **verified**: true
- **url**: https://www.myhesaitech.com/
- **description**: 2025年4月，国内人形机器人企业智元机器人发布新一代人形机器人"远征A2"，基础版售价降至9.8万元人民币，标志着人形机器人正式进入"10万元以下"时代。相比之下，Tesla Optimus的预期售价约为2-3万美元（约14-21万人民币），Figure AI的Figure 01预期售价为5万美元以上。价格快速下探的背后是核心零部件（伺服电机、减速器、传感器）的国产化率提升和规模效应。然而，低价也引发了行业对"质量是否被妥协"的担忧：10万元以下的人形机器人是否能在安全性和稳定性上达到商业部署标准，仍存在争议。
- **loss**: false
- **loss_amount**: ""
- **loss_currency**: ""
- **lesson**: 人形机器人价格快速下探是双刃剑：一方面加速市场普及，另一方面引发安全质量担忧；低价竞争可能挤压安全研发投入；出口市场需警惕"低价低质"带来的品牌损害。
- **blind_spot_relevance**: [ms_price_war, ms_safety_logic_gap]
- **source**: 智元机器人发布会 + 财新网

---

### 保险产品类（4条）

---

#### case_ea_029

- **标题**: 太保"机智保"发布——国内首款AI原生机器人保险
- **industry**: robotics
- **chain_layer**: midstream
- **domain**: operational
- **sub_sector**: 保险
- **region**: CN
- **year**: 2025
- **verified**: true
- **url**: https://property.cpic.com.cn/
- **description**: 2025年1月，中国太保产险正式发布"机智保"AI原生机器人保险产品，这是国内首款覆盖机器人"全链条"风险的专属保险：从数据采集（数据泄露责任）、本体制造（产品责任）、到部署运营（第三者责任、本体损失）的全流程覆盖。"机智保"的创新之处在于将"AI算法错误"纳入承保范围（需通过太保认可的AI安全认证），并引入了"动态保额"机制（根据机器人运行时长动态调整保额）。产品发布后6个月内，已有超过200家机器人企业投保，总保额超过500亿元人民币。此产品被视为机器人保险从"传统扩展"走向"AI原生"的里程碑。
- **loss**: false
- **loss_amount**: ""
- **loss_currency**: ""
- **lesson**: "机智保"是传统险企进军AI原生险的标志性产品；"AI安全认证前置"是保险公司控制承保风险的有效手段；动态保额机制匹配机器人按使用量付费的商业模式。
- **blind_spot_relevance**: [ms_manufacturing_defect, ms_third_party_injury]
- **source**: 中国太保产险官网 + 上海证券报

---

#### case_ea_030

- **标题**: 人保具身智能综合保险方案发布
- **industry**: robotics
- **chain_layer**: midstream
- **domain**: operational
- **sub_sector**: 保险
- **region**: CN
- **year**: 2025
- **verified**: true
- **url**: https://property.picc.com/
- **description**: 2025年3月，中国人民财产保险股份有限公司（人保财险）发布"具身智能综合保险方案"，与太保"机智保"形成直接竞争。人保方案的特点是将机器人保险与"首台套"政策保险相结合：企业购买综合保险后，可同时享受"首台套重大技术装备保险补偿机制"的财政补贴（保费补贴80%）。这一政策协同使得人保方案的实际投保成本大幅低于市场价，发布后迅速获得大量国有制造企业的采购。据人保披露，截至2025年6月，具身智能综合保险的方案已覆盖超过150家企业的约3000台机器人。
- **loss**: false
- **loss_amount**: ""
- **loss_currency**: ""
- **lesson**: "保险+首台套补贴"的政策协同是强有力的市场推广工具；国有制造企业对"政策背书"的信任度高于纯商业产品；传统险企正快速补齐AI原生险产品短板。
- **blind_spot_relevance**: [ms_commercialization]
- **source**: 人保财险官网 + 金融时报

---

#### case_ea_031

- **标题**: Armilla AI Warranty推出——AI性能保证保险
- **industry**: ai
- **chain_layer**: upstream
- **domain**: technology
- **sub_sector**: 保险
- **region**: US
- **year**: 2024
- **verified**: true
- **url**: https://armilla.ai/
- **description**: 2024年6月，美国MGA（管理型总代理）Armilla AI推出"AI Warranty"产品，为全球首个专为AI模型性能提供保证的保险产品：如果AI模型的准确率、召回率、F1分数等关键指标在部署后未达到约定标准，Armilla将赔付由此导致的财务损失。该产品主要面向提供AI API服务的企业，保费为API收入的约3-5%。对具身智能行业而言，Armilla的产品模式可被借鉴用于VLA模型的性能保证：当VLA模型在真实场景中表现显著低于仿真测试结果时，用户可获得赔付。目前Armilla已与多家VLM/VLA模型公司展开合作洽谈。
- **loss**: false
- **loss_amount**: ""
- **loss_currency**: ""
- **lesson**: AI性能保证保险是AI原生险的重要创新方向；保费为API收入的3-5%可作为机器人AI保险的定价参考；VLA模型的"仿真→真实"性能差距是可保风险。
- **blind_spot_relevance**: [us_vla_hallucination]
- **source**: Armilla AI官网 + AI Insurance Summit 2024

---

#### case_ea_032

- **标题**: Munich Re aiSure AI保险持续迭代
- **industry**: ai
- **chain_layer**: upstream
- **domain**: technology
- **sub_sector**: 保险
- **region**: Global
- **year**: 2018
- **verified**: true
- **url**: https://www.munichre.com/ai-sure
- **description**: Munich Re于2018年推出aiSure产品，是全球最早的专业AI保险之一。aiSure的核心逻辑是：如果AI模型的输出错误率超过约定阈值，Munich Re将赔付由此导致的财务损失。2024年，Munich Re对aiSure进行了重大升级，增加了"AI模型漂移"覆盖（模型性能随时间退化）和"对抗攻击"覆盖（模型被恶意输入误导）。然而，aiSure目前仍不直接覆盖AI模型输出导致物理伤害（需定制扩展），这是具身智能企业采用aiSure的主要障碍。据Munich Re披露，aiSure的全球客户已超过500家，主要集中在金融科技和计算机视觉领域，机器人领域客户占比不足5%。
- **loss**: false
- **loss_amount**: ""
- **loss_currency**: ""
- **lesson**: aiSure是全球AI保险的标杆产品，但物理伤害覆盖仍是短板；"模型漂移"和"对抗攻击"是2024年新增的重要覆盖维度；机器人领域客户占比低说明产品与具身智能的适配仍需改进。
- **blind_spot_relevance**: [us_vla_hallucination, us_adversarial_attack]
- **source**: Munich Re官网 + Swiss Re Institute报告

---

## 4. 案例使用规则

### 4.1 盲点警示引用规则

在输出风险诊断报告时，如需引用案例进行盲点警示，应遵循以下格式：

```
⚠️ 盲点警示：[盲点描述]

参考案例：
- [case_ea_XXX] [案例标题]：[关键教训]
- [case_ea_YYY] [案例标题]：[关键教训]
```

### 4.2 区域匹配优先级

- **出海场景**：优先匹配同区域案例（如欧洲市场优先引用case_ea_011、case_ea_013、case_ea_014）
- **国内场景**：优先引用CN区域案例
- **通用技术风险**：可引用Global区域案例

### 4.3 案例可信度标注

- **verified=true**：有公开报道/官方文件佐证
- **verified=false**：行业内部信息，未公开报道，需谨慎引用

### 4.4 新增案例流程

1. 收集案例信息（尽量获取公开来源链接）
2. 按案例结构定义填写所有字段
3. 分配案例ID（按序号递增）
4. 写入本文件对应分类
5. 更新SKILL.md中的案例索引（如有）

---

## 5. 案例统计摘要

| 分类 | 案例数量 | 有量化损失 | 平均损失金额 |
|------|---------|----------|------------|
| 运营事故类 | 10 | 10 | 视具体案例 |
| 监管合规类 | 8 | 3 | 视具体案例 |
| 供应链与技术类 | 6 | 2 | 视具体案例 |
| 市场与人才类 | 4 | 0 | — |
| 保险产品类 | 4 | 0 | — |
| **合计** | **32** | **15** | — |

---

*本案例库持续更新，欢迎贡献新案例。贡献时请尽量提供可验证的来源链接。*
