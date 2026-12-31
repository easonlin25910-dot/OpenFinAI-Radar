# OpenFinAI Radar — 最近30天运行结果

时间窗口：**2026-12-02—2026-12-31**（含首尾日期）

> 自动发现结果属于候选情报。RSS候选通常以证据发布日期作为降级时间，不把它冒充产品真实发布时间。

## 运行指标

- 原始信息：4379
- 窗口内信息：4248
- 达到阈值的候选：407
- 去重合并数量：168
- 来源成功率：91.7%

## 分布统计

> 统计口径：本报告展示的 250 条候选案例。

### 成熟阶段

| 分类 | 数量 | 占比 |
| --- | ---: | ---: |
| M5 规模化 | 23 | 9.2% |
| M4 付费/成效 | 1 | 0.4% |
| M3 产品可用/部署 | 174 | 69.6% |
| M2 试点/合作 | 52 | 20.8% |

### 商业化事件

| 分类 | 数量 | 占比 |
| --- | ---: | ---: |
| 规模化应用 | 23 | 9.2% |
| 客户部署 | 20 | 8.0% |
| 产品发布 | 154 | 61.6% |
| 商业合作 | 42 | 16.8% |
| 试点 | 11 | 4.4% |

### 相关度

| 分类 | 数量 | 占比 |
| --- | ---: | ---: |
| 90-100 | 20 | 8.0% |
| 75-89 | 42 | 16.8% |
| 60-74 | 86 | 34.4% |
| <60 | 102 | 40.8% |

### 创新判断

| 分类 | 数量 | 占比 |
| --- | ---: | ---: |
| 可能存在实质创新 | 5 | 2.0% |
| 应用设计创新 | 7 | 2.8% |
| 增量改进 | 6 | 2.4% |
| 未证明有实质创新 | 232 | 92.8% |

## 候选案例

### 1. Kobana Banking Gateway

- 来源标题：Kobana Banking Gateway
- 产品名称状态：明确产品名
- 产品分类：银行运营与客户服务、支付与钱包
- 客户类型：TO B。公开标题或摘要出现机构侧信号（bank），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Kobana+Banking+Gateway%22+br.com.kobana)
- 官方地址：[https://docs.banking.kobana.com.br/en/mcp/overview/introduction](https://docs.banking.kobana.com.br/en/mcp/overview/introduction)（官方产品页或代码库）
- 有效时间：2026-12-31（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：100/100；审核状态：needs_review
- 发布者：br.com.kobana
- 摘要：该候选涉及银行业务、支付，被识别为产品发布，成熟度暂定M3。当前判断依据br.com.kobana公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://docs.banking.kobana.com.br/en/mcp/overview/introduction · https://docs.banking.kobana.com.br/en

### 2. Alpha-analyst 未公开名称AI产品

- 来源标题：Alpha-analyst/fincopilot
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务、信贷与融资、金融科技基础设施
- 客户类型：TO B & TO C。公开标题或摘要同时指向机构用户和个人/终端客户，暂判为TO B与TO C兼有。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Alpha-analyst%2Ffincopilot)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / pilot
- 相关度：100/100；审核状态：needs_review
- 发布者：Alpha-analyst
- 摘要：该候选涉及银行业务、金融科技、信贷，被识别为试点，成熟度暂定M2。当前判断依据Alpha-analyst公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：增量改进。现有信息更像把成熟的对话式AI嵌入既有金融流程，属于增量体验或效率改进；未发现新的AI技术证据。
- 证据：https://github.com/Alpha-analyst/fincopilot

### 3. FairAnvil Banking Payments

- 来源标题：FairAnvil Banking Payments
- 产品名称状态：明确产品名
- 产品分类：银行运营与客户服务、支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22FairAnvil+Banking+Payments%22+com.fairanvil)
- 官方地址：[https://fairanvil.com/developers.html](https://fairanvil.com/developers.html)（官方产品页或代码库）
- 有效时间：2026-12-31（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：96/100；审核状态：needs_review
- 发布者：com.fairanvil
- 摘要：该候选涉及银行业务、金融机构、支付，被识别为产品发布，成熟度暂定M3。当前判断依据com.fairanvil公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：可能存在实质创新。公开文字明确提到面向智能体的协议或跨系统接口，属于可能的基础设施创新；开放程度和实际采用情况仍需核验。
- 证据：https://fairanvil.com/developers.html

### 4. Charleston Gazette-Mail 未公开名称Agentic AI系统

- 来源标题：Tencent Cloud Previews Cube Sandbox 1.0, an Open-Source Sandbox Platform for AI Agents at Scale
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Tencent+Cloud+Previews+Cube+Sandbox+1.0%2C+an+Open-Source+Sandbox+Platform+for+AI+Agents+at+Scale)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：84/100；审核状态：needs_review
- 发布者：Charleston Gazette-Mail
- 摘要：该候选涉及待确认金融场景，被识别为规模化应用，成熟度暂定M5。当前判断依据Charleston Gazette-Mail公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMiogJBVV95cUxPNXF2ZG1IWS0xdHhGWkUzdlZ3OU9EeUluWHBRMTh2WVEtdDNSYjVvZHBXdXdJTTVvdHNDQjVRUGo0R3R5M1VReDJKdnIwNk9fX1BDMm1ZU1MzNDM2YVJoR3ZCMi11eU5iWHU0Y3dlbE9BZWR0NGlJd1Z6Q19NdFdDXzIwY3RZWDBDT2FUTDRNV3NSUXJfckF2cUV1ZE1BbzI2MVY3WmRObkEzQlJzRExMejNHMEI2eGk5TEJhMXFkN3RsSzgtYmJqUm1nY25MZ3hUdFBUUFdWdUhpeHhHVmRZS0tkTllFRHkweFNTUVdIOWVocy13QUxhODMzcDFsdHFtcFJGVmRZUngxcDFTdzJiaV95OWQzQ2tjMlo2Qlg1blRYdw?oc=5 · https://news.google.com/rss/articles/CBMiqwJBVV95cUxNWHctcm5YeTNaOERHYmVXNWkyejFuYUhFekxvMVhMVzFvMzZYVE1fbk9QdDBQSS1BMG84NkZxeHBZT1NtUkIyNTBPMWlwWU95dGJUckk1QlFqamhNbkRSZE10SEpRYzFMY00yU0pCRjdRdTRSeWVsM0lnQ2lrbXExanRuaUg5LWFXb1dQMm1QSnZla25DeHJFX0VxNTdaNXprTXV6NlY3VWxjRXpNSURBaVhUSm9EWlZaM1Q4bmF3TDdKMTNDal8tMl9GS2dQa1lXNWwxd1p3dGxMNkNwX0o1a2tyNnlRbXVmRUZGNmdhN0psaElMNGltZzVhY0tsM1M1RDB1WEw5dTFBaUc5RlZJVFpHWjJOTDZxeFpRZlEwM0hBRG56dFR3TGs2WQ?oc=5

### 5. Pochhay 未公开名称AI产品

- 来源标题：Pochhay/SentinelRAG
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：TO B。公开标题或摘要出现机构侧信号（enterprise），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Pochhay%2FSentinelRAG)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / pilot
- 相关度：80/100；审核状态：needs_review
- 发布者：Pochhay
- 摘要：该候选涉及银行业务，被识别为试点，成熟度暂定M2。当前判断依据Pochhay公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：增量改进。现有信息更像把成熟的对话式AI嵌入既有金融流程，属于增量体验或效率改进；未发现新的AI技术证据。
- 证据：https://github.com/Pochhay/SentinelRAG

### 6. Symmetry7 未公开名称AI产品

- 来源标题：Symmetry7/OpsLedger
- 产品名称状态：名称未公开
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Symmetry7%2FOpsLedger)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：80/100；审核状态：needs_review
- 发布者：Symmetry7
- 摘要：该候选涉及支付，被识别为商业合作，成熟度暂定M2。当前判断依据Symmetry7公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：应用设计创新。创新点可能在智能体工作流设计，而非新的底层模型；是否显著优于常规自动化仍需产品细节或生产指标证明。
- 证据：https://github.com/Symmetry7/OpsLedger

### 7. Kobana Smart Finance

- 来源标题：Kobana Smart Finance
- 产品名称状态：明确产品名
- 产品分类：银行运营与客户服务、金融科技基础设施
- 客户类型：TO B。公开标题或摘要出现机构侧信号（bank），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Kobana+Smart+Finance%22+br.com.kobana)
- 官方地址：[https://docs.finance.kobana.com.br/en/mcp/overview/introduction](https://docs.finance.kobana.com.br/en/mcp/overview/introduction)（官方产品页或代码库）
- 有效时间：2026-12-31（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：78/100；审核状态：needs_review
- 发布者：br.com.kobana
- 摘要：该候选涉及银行业务、金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据br.com.kobana公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://docs.finance.kobana.com.br/en/mcp/overview/introduction · https://docs.finance.kobana.com.br/en

### 8. DexTrading: Solana copy trading and narratives

- 来源标题：DexTrading: Solana copy trading and narratives
- 产品名称状态：明确产品名
- 产品分类：支付与钱包、投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22DexTrading%3A+Solana+copy+trading+and+narratives%22+com.dextrading)
- 官方地址：[https://dextrading.com/mcp](https://dextrading.com/mcp)（官方产品页或代码库）
- 有效时间：2026-12-31（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：78/100；审核状态：needs_review
- 发布者：com.dextrading
- 摘要：该候选涉及支付、财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据com.dextrading公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://dextrading.com/mcp

### 9. The Economic Times 未公开名称AI产品

- 来源标题：6 smart money resolutions for 2027: Prepare for AI job uncertainty, repay loans, rebalance investments and
- 产品名称状态：名称未公开
- 产品分类：信贷与融资、投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=6+smart+money+resolutions+for+2027%3A+Prepare+for+AI+job+uncertainty%2C+repay+loans%2C+rebalance+investments+and)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：78/100；审核状态：needs_review
- 发布者：The Economic Times
- 摘要：该候选涉及信贷、财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据The Economic Times公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMihwJBVV95cUxNTkpTbVBMWS1zcnNwOEowZGJiMFNLY21CcE92eDYwaXFNdU5BQU9ObURqY0Y4cm1lZEpnZkpqUG1NTUp1X0ZHUlZJN05XQ2NYcUcxMm9aUldRYV9iOTduSGVORGh0Qm5ybGVEZ0JzN2FzaDBuLXdERFI4a25udUp0SnBES3I0aGJ3ZTVqcDlYcnpKLXVld0xWMkxWR3FzaWpVcTVGcDFnNklWdFpBRUFVVFBLdDNfWUd2YnNlU0JsdlZBVGFPT1BGd0pKLVhPam1rZXBxZFYtaTFMN2RkMmwzbnRWSGdFVm9iUWxXVldYdzNKUzdKcnRTRmZLYXkzek9EUFJjeUlmMNIBjAJBVV95cUxOUGRTSmRySExzYmlxTFhQWEtWajVLR0tITnBpazNnVzV1ZW9uVU1tWld5S0gwZzItQ2lYLWM1MXRzbThtOUt4WGM0eHhLMUtVWWhKZ3ppS3Y4LXlCZUpwT2FldEp3Z0dzcHozSld3SzMtUEJDZDNzdlZGZThnOVIxclJfLUdtZEFKWXIzNDZMWjFBRDNSa2tJaUlxQkUxRDJFc2c2ZU51dWctRWZtbFZMekJ2VkhtTkljMnN0c1JoZkd6RTlKQTQ0SXMwQ1VycVRkcUZUVWJIUnpXc183MEVNZzJ4WVplSjVVc0xPYVJBZVJwUl9MdzV0cWtUWERXYU5DTnN5ZEFwYkh1aDB2?oc=5

### 10. Windows Forum 未公开名称AI产品

- 来源标题：Microsoft Maia 200 Runs Copilot as Nvidia Rubin Racks Reach Azure: AI Inference Chip Competition Grows
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Microsoft+Maia+200+Runs+Copilot+as+Nvidia+Rubin+Racks+Reach+Azure%3A+AI+Inference+Chip+Competition+Grows)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / pilot
- 相关度：62/100；审核状态：needs_review
- 发布者：Windows Forum
- 摘要：该候选涉及待确认金融场景，被识别为试点，成熟度暂定M2。当前判断依据Windows Forum公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：增量改进。现有信息更像把成熟的对话式AI嵌入既有金融流程，属于增量体验或效率改进；未发现新的AI技术证据。
- 证据：https://news.google.com/rss/articles/CBMi1gFBVV95cUxNamRPbVBtbjZxdHQzdVRrX2RJNXZKNzVvb24wRU83Z1p5ZTkwdGZFX0tpUUtjZnlOWk5LcFVpMVh5bG95VjNwX1dmeEx0VlFmMElhTFp0bWtLRDFoRmg5RWlLRWNScVdwMDdvTlJ5WmtrZFJ2bmh3cVA1M3c4QzVOUzlTODJhSnoxd0w5S2JXNDRYSE8xcVE1b0xVOC1ReVRGU2tIMml6dzhlS1FHOUR1cVRvUUI0UmgxUVdldkNmN0tfcFZjakhBMURhcmJwM2ltajQyZG13?oc=5

### 11. TENCENT Reportedly Kicks off Internal Testing of Personal AI Agent 'Xiaoyuan', 未公开名称Agentic AI系统

- 来源标题：TENCENT Reportedly Kicks off Internal Testing of Personal AI Agent 'Xiaoyuan', Adopts IM-style Interaction to Enhance Human-like Experience
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：TO B。公开标题或摘要出现机构侧信号（internal），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=TENCENT+Reportedly+Kicks+off+Internal+Testing+of+Personal+AI+Agent+%27Xiaoyuan%27%2C+Adopts+IM-style+Interaction+to+Enhance+Human-like+Experience)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：62/100；审核状态：needs_review
- 发布者：AASTOCKS.com
- 摘要：该候选涉及待确认金融场景，被识别为客户部署，成熟度暂定M3。当前判断依据AASTOCKS.com公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMicEFVX3lxTE9RdC1XWGFwcElrZGRDdlFfcUp4LThvV0F6c1p0Y0J1eHhwQVZFczBfU3dDVmMyNGhjcjRkTW9ValBOOE9TT05mbV9fZHRULWJSODB6VlZXSGd3WFQtZ3gzMWcyLVoyTHFTU3NYdUE2ZTU?oc=5 · https://news.google.com/rss/articles/CBMihAFBVV95cUxOUDdWaTh1M2RidTk2SjhoMGpLb0VlV1J5VkJfRVlaME1yUWhQRHotSXk1OEZULXBHbmhXQVZzd25EYmRmLVFYYUVSSjZEWl81eGVrTWg4QXJYMXd3ZlpvdzhFTElJOVR4clhVdHBOa1phenFDSm5JNTBqUy1vaktpM083MHQ?oc=5

### 12. Muse 匿名论坛

- 来源标题：Muse 匿名论坛
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Muse+%E5%8C%BF%E5%90%8D%E8%AE%BA%E5%9D%9B%22+com.gourdtrading)
- 官方地址：[https://gourdtrading.com/join](https://gourdtrading.com/join)（官方产品页或代码库）
- 有效时间：2026-12-31（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.gourdtrading
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据com.gourdtrading公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于交易研究与执行工作流，让交易员或AI智能体调用行情、分析能力，并在有权限的情况下连接交易执行。
- 预期作用与价值：预期缩短从信息分析到交易决策的时间；对收益率、风险和执行质量的影响尚无可核验结论。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://gourdtrading.com/join

### 13. PRUVIQ: test a trading rule on past prices

- 来源标题：PRUVIQ: test a trading rule on past prices
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22PRUVIQ%3A+test+a+trading+rule+on+past+prices%22+com.pruviq)
- 官方地址：[https://pruviq.com/for-agents/](https://pruviq.com/for-agents/)（官方产品页或代码库）
- 有效时间：2026-12-31（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.pruviq
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据com.pruviq公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于交易研究与执行工作流，让交易员或AI智能体调用行情、分析能力，并在有权限的情况下连接交易执行。
- 预期作用与价值：预期缩短从信息分析到交易决策的时间；对收益率、风险和执行质量的影响尚无可核验结论。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://pruviq.com/for-agents/

### 14. nikhil-gn 未公开名称AI产品

- 来源标题：nikhil-gn/pocket-ledger
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：TO C。公开标题或摘要出现个人用户信号（personal finance），暂判为TO C。
- Google 检索：[搜索该产品](https://www.google.com/search?q=nikhil-gn%2Fpocket-ledger)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / pilot
- 相关度：60/100；审核状态：needs_review
- 发布者：nikhil-gn
- 摘要：该候选涉及金融科技，被识别为试点，成熟度暂定M2。当前判断依据nikhil-gn公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://github.com/nikhil-gn/pocket-ledger

### 15. nafew-azim 未公开名称AI产品

- 来源标题：nafew-azim/nafew-azim
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=nafew-azim%2Fnafew-azim)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：60/100；审核状态：needs_review
- 发布者：nafew-azim
- 摘要：该候选涉及金融科技，被识别为商业合作，成熟度暂定M2。当前判断依据nafew-azim公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://github.com/nafew-azim/nafew-azim

### 16. Pandawiththewin 未公开名称AI产品

- 来源标题：Pandawiththewin/papers-on-trial
- 产品名称状态：名称未公开
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Pandawiththewin%2Fpapers-on-trial)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / pilot
- 相关度：60/100；审核状态：needs_review
- 发布者：Pandawiththewin
- 摘要：该候选涉及财富管理与资本市场，被识别为试点，成熟度暂定M2。当前判断依据Pandawiththewin公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于交易研究与执行工作流，让交易员或AI智能体调用行情、分析能力，并在有权限的情况下连接交易执行。
- 预期作用与价值：预期缩短从信息分析到交易决策的时间；对收益率、风险和执行质量的影响尚无可核验结论。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://github.com/Pandawiththewin/papers-on-trial

### 17. andyAGH 未公开名称AI产品

- 来源标题：andyAGH/OpsPilot-AI
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=andyAGH%2FOpsPilot-AI)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / pilot
- 相关度：60/100；审核状态：needs_review
- 发布者：andyAGH
- 摘要：该候选涉及银行业务，被识别为试点，成熟度暂定M2。当前判断依据andyAGH公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：可能存在实质创新。公开文字明确提到面向智能体的协议或跨系统接口，属于可能的基础设施创新；开放程度和实际采用情况仍需核验。
- 证据：https://github.com/andyAGH/OpsPilot-AI

### 18. MUNIRAJA03 未公开名称AI产品

- 来源标题：MUNIRAJA03/AI_INTELLIGENCE_BANKING_SUPPORT
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=MUNIRAJA03%2FAI_INTELLIGENCE_BANKING_SUPPORT)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：60/100；审核状态：needs_review
- 发布者：MUNIRAJA03
- 摘要：该候选涉及银行业务，被识别为商业合作，成熟度暂定M2。当前判断依据MUNIRAJA03公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://github.com/MUNIRAJA03/AI_INTELLIGENCE_BANKING_SUPPORT

### 19. Nellyyii 未公开名称AI产品

- 来源标题：Nellyyii/discord-bill-reminder-bot
- 产品名称状态：名称未公开
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Nellyyii%2Fdiscord-bill-reminder-bot)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：60/100；审核状态：needs_review
- 发布者：Nellyyii
- 摘要：该候选涉及支付，被识别为商业合作，成熟度暂定M2。当前判断依据Nellyyii公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于支付中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://github.com/Nellyyii/discord-bill-reminder-bot

### 20. ashupatait-debug 未公开名称Agentic AI系统

- 来源标题：ashupatait-debug/AI-Payment-Recovery-Invoice-Reminder-Agent
- 产品名称状态：名称未公开
- 产品分类：支付与钱包
- 客户类型：TO B。公开标题或摘要出现机构侧信号（integration），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=ashupatait-debug%2FAI-Payment-Recovery-Invoice-Reminder-Agent)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：60/100；审核状态：needs_review
- 发布者：ashupatait-debug
- 摘要：该候选涉及支付，被识别为客户部署，成熟度暂定M3。当前判断依据ashupatait-debug公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于支付中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://github.com/ashupatait-debug/AI-Payment-Recovery-Invoice-Reminder-Agent

### 21. dbottrader 未公开名称AI产品

- 来源标题：dbottrader/verified-autonomous-ai-payments-and-ledger
- 产品名称状态：名称未公开
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=dbottrader%2Fverified-autonomous-ai-payments-and-ledger)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：dbottrader
- 摘要：该候选涉及支付，被识别为产品发布，成熟度暂定M3。当前判断依据dbottrader公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于支付中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：应用设计创新。创新点主要在应用设计：让AI从给出建议进一步连接受控的交易或执行流程；自主程度和安全边界仍需核验。
- 证据：https://github.com/dbottrader/verified-autonomous-ai-payments-and-ledger

### 22. Traders Union 未公开名称AI产品

- 来源标题：Bitrue sees increased adoption of AI-powered trading on its platform
- 产品名称状态：名称未公开
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Bitrue+sees+increased+adoption+of+AI-powered+trading+on+its+platform)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：60/100；审核状态：needs_review
- 发布者：Traders Union
- 摘要：该候选涉及财富管理与资本市场，被识别为客户部署，成熟度暂定M3。当前判断依据Traders Union公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于交易研究与执行工作流，让交易员或AI智能体调用行情、分析能力，并在有权限的情况下连接交易执行。
- 预期作用与价值：预期缩短从信息分析到交易决策的时间；对收益率、风险和执行质量的影响尚无可核验结论。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMihwFBVV95cUxOcEs0U3NDZF9aREoxX0g4eGZ1aUwxNUxtemNzSTdDM1Jnb3k4d1V0Y1lGRHlXNzRPLThHa3NnYjhEcHBETlE2ZzJ0Z21manBvUHpvTVRsNmRPNTQ4NTJScEpEUkticS02Rnhkbi1xRjc3azN2OElVZlhjTGRHcHhfZ1psejlnd3M?oc=5

### 23. TradingView 未公开名称AI产品

- 来源标题：Key facts: SPCX signs Anthropic deal; AI revenue exceeds $7 billion; wins NASA contracts
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Key+facts%3A+SPCX+signs+Anthropic+deal%3B+AI+revenue+exceeds+%247+billion%3B+wins+NASA+contracts)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：42/100；审核状态：needs_review
- 发布者：TradingView
- 摘要：该候选涉及待确认金融场景，被识别为商业合作，成熟度暂定M2。当前判断依据TradingView公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi3wFBVV95cUxPc1ZaSk8yZnpvQ0psaTJaY3haTG1VajhDa1J6MXo3T3k0VDdfcTZjeW1NbXR4TXZfa0VNMWktTW1TSzVxVTRoRFlzRC1pMzlDUnpMeVBXdmhUWTYzM2JXUGI0dnZNc0w2N3ZaQW0yTjJtZjJrUEV0dThES1ppcDN0V3VGNFM1X3JLWko1MDBNN0NlUEhqT2d1YmRuS3FNSXpNeTNVOS0wQ0laTFFhaEV1VllHSHpyR3FRVkQ3Q1NkNWpjbFpqM2lYWDYweVBvWFlldGhFaFoyd0t2U0F4cTFF?oc=5

### 24. FT: OpenAI, Apple and Rivals Line Up 2027 AI Device as CES 2027 Preview Heats Up

- 来源标题：FT: OpenAI, Apple and Rivals Line Up 2027 AI Device Launches as CES 2027 Preview Heats Up
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22FT%3A+OpenAI%2C+Apple+and+Rivals+Line+Up+2027+AI+Device+as+CES+2027+Preview+Heats+Up%22+FT%3A+OpenAI%2C+Apple+and+Rivals+Line+Up+2027+AI+Device)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：AI Weekly
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据AI Weekly公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiqAFBVV95cUxQaGMyWWVRaTlJemVUWnJhSG9QWFZSdU1NTTFjbmpGNFdwaWV3dU5FdFBTYzlRbEUyRWc0OWNuTzNBLWk0RjdORWMwVElCaXd5WXdrX2piRXMyVGgzMWFZb3VmRXU0M09mUzVPSVdOaTZVeEltVWZmeDJDRHB1NmpleGpfUDdtT3dqSXdxbVl2YXFkbmltTjgxWGt6NXBfeUVxTm1CU1RESHg?oc=5

### 25. Shortlist Tools Analysis of Software Price Accuracy in Google AI Answers

- 来源标题：Shortlist Tools Releases Analysis of Software Price Accuracy in Google AI Answers
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Shortlist+Tools+Analysis+of+Software+Price+Accuracy+in+Google+AI+Answers%22+Shortlist+Tools)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：The Columbus Dispatch
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据The Columbus Dispatch公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMizwFBVV95cUxNcWV5SFYzLVBKdkhkd1RnaUNxS3VQa3hyVjZWU3I0d2lmNWFHRnowN2pLbWtXazV3ZnVTTzR4WkFHM2xiYkRyaHE0RFdzcHdHam43S3dZbXkwaGRBOFQ1YnI1QThEODVkenM2VGt0TFVOZzZyNEJUbFpCQm9LYkNwam5aTFRoMFpZRS1FbjFvdzA2ZVlqOE1ST3pteGo5M1JEMXFYMXY3SHRlcXhyOEwzY01OVWtQSFBnU1o1QXkwYlN1dHZxNV95RWRHanZPX0k?oc=5 · https://news.google.com/rss/articles/CBMi1gFBVV95cUxPMVBOZE9aSnBid3VMel9JencycVRhcjA2aG5pSFF4VG80b1VJTnpoWmtJbl9td1JIanJhS3dWNDV6QkRNVnpUMGkzMm5WV00zbWxSdlk2QXYySi1hWlotaTJULWxjUFI2YVN2U2ZQaWJtLXJJNjBFSXFiVjd1ZVJIalhHcGxfUVZDY0ozeTNaelpqcFdBdnlxVlk3WDdkSjNvaVdjSzNtRG9oZm5Sdng3ckxTV19KWTNZR3NoNDJJWVlRZGw2MWNHQk8yOG5aMlpwZ1JiV1pR?oc=5

### 26. RNZ 未公开名称AI产品

- 来源标题：Google warned top AI model, now raided by hackers, could cause 'harm at severe scale'
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Google+warned+top+AI+model%2C+now+raided+by+hackers%2C+could+cause+%27harm+at+severe+scale%27)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：42/100；审核状态：needs_review
- 发布者：RNZ
- 摘要：该候选涉及待确认金融场景，被识别为规模化应用，成熟度暂定M5。当前判断依据RNZ公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMivwFBVV95cUxNb1ZiREIzd3lLLVFPX3F2dlAtNERnT0dyak14ZGlpbDVvWWl4QS02R0NHU1E5Wl9EN0tUVWhjV2tETXpucUdpdFBiNUlXQ0w1eW1HdThKMG5ZYTNPS0FfcF9ZaUNrLU1YSnpkNk5EU2lTZC1iUHNtSm9YZTRtOFFZdTNHOEdKbkZocFoybEtkNHIyS1RlN09zQlcweFBCRnR1QkxWNlc1blFfZ1gyVG9Pa1ZzaldTV2lkUGZDU3MzVQ?oc=5

### 27. International Business Times Australia 未公开名称AI产品

- 来源标题：Jensen Huang Heads to CES Under Pressure as Google Closes In and Nvidia's Big Customers Weigh Rival AI Chips
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Jensen+Huang+Heads+to+CES+Under+Pressure+as+Google+Closes+In+and+Nvidia%27s+Big+Customers+Weigh+Rival+AI+Chips)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：42/100；审核状态：needs_review
- 发布者：International Business Times Australia
- 摘要：该候选涉及待确认金融场景，被识别为商业合作，成熟度暂定M2。当前判断依据International Business Times Australia公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMihAFBVV95cUxPZWJKaHdxUldRejZZQkJTUmU0U09QZ3J6OWdRcjB4WS1VY25nN1NLV1dqV0YydUh0QW54aWpQT0IyRF94b0RvSG4tdGp4Y3RYVk1wbks5UXhPbHVtM1RuV0NDc0ZvUFZYeU1JaWdPQW54M0stS1FXa2sybFFyNktBNGtwbEs?oc=5

### 28. Superpower Daily 未公开名称AI产品

- 来源标题：AWS adds AI serving benchmarks inside customers’ HyperPod clusters
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=AWS+adds+AI+serving+benchmarks+inside+customers%E2%80%99+HyperPod+clusters)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：42/100；审核状态：needs_review
- 发布者：Superpower Daily
- 摘要：该候选涉及待确认金融场景，被识别为商业合作，成熟度暂定M2。当前判断依据Superpower Daily公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMioAFBVV95cUxNSVJsRlA2Mm1mVVJWeXZqUmJSSU5MczI3MzBMaGltNVg1dHg0SHhIMWpUNEdlSlJ5bkQ2ZHBNdG9BNWpxMG4tQzNsZW42MEgya0ZFRzF3dzJiMVlwZ0x4YlVDeklFQVYxeDdHQlpobVdvRWRJYXo2c181Z1FCSXlQUVVFMGZNR2M3bEJRbVdUb3lseS1NM1NvaHFXM1pMZzJR?oc=5

### 29. Alibaba Qwen-Audio-4

- 来源标题：Alibaba releases Qwen-Audio-4, three voice AI models for live talk, ASR and TTS
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Alibaba+Qwen-Audio-4%22+Alibaba)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：Pasquale Pillitteri
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据Pasquale Pillitteri公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMieEFVX3lxTFBGZXBvLWlILUZtX21xbkRxdTRqOFJ0bVpSbDduRFlZdldIRFBPSzlrcUtEaUpmZEFhTnViVmRsZURzdzI3dEZWdFlybjhkQ1VkOFBOc0JNOHVCSmdDcDVTN2hwMGZpZ1YtVEdYNzVPTnVqRS1fLVRXUg?oc=5 · https://news.google.com/rss/articles/CBMidEFVX3lxTE9jd2tNQlpWZ2RxQ25XNjJGT3VOUFM3V0hncFJ6OEpIOW9wbnFvd0FwYVRJWThVT0V4RTFMTDlUdmctcWZuVnh1dDR4UFo2dGpGZ0VjUUl1dzgzRTZBSms2enotaUJUTUxxbW5sZ1pzN0Z2b0hN0gF0QVVfeXFMT2N3a01CWlZnZHFDblc2MkZPdU5QUzdXSGdwUno4Skg5b3BucW93QXBhVElZOFVPRXhFMUxMOVR2Zy1xZm5WeHV0NHhQWjZ0akZnRWNRSXV3ODNFNkFKazZ6ei1pQlRNTHFtbmxnWnM3RnZvSE0?oc=5

### 30. Tencent Cloud AI Gateway Version

- 来源标题：Tencent Cloud AI Gateway Unveils New Version to Govern AI Calls Through a Single Entry Point
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Tencent+Cloud+AI+Gateway+Version%22+Tencent+Cloud+AI+Gateway)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：WV News
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据WV News公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiuAFBVV95cUxOWTU2cS1Fd2tQLXJuWDYyVVNaQmhuS2NTMTl6ekdnU2Q0dGRSU0szRHBJYk9SekpOQXFFdHRVRkdDZW1zTFJKQWlwazZPdXRiU0lJTnhqekRLblRJbk5tOVpHUVNlQlJpTndmNk5KMGt2RllSQUZNYi01WTdyTUdDOEgxRHRySE0wc2RDOFF1NkdobUR5TUpFaVhhZzJBLWRwZEF3V3g1VC1ockgwSGRiTUUwc0M5RHJk?oc=5

### 31. BigGo Finance 未公开名称AI产品

- 来源标题：Tencent's All-Staff Letter Sets the Tone: All Core Businesses on the AI Frontline as It Launches a New Round of Entrepreneurship
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Tencent%27s+All-Staff+Letter+Sets+the+Tone%3A+All+Core+Businesses+on+the+AI+Frontline+as+It+Launches+a+New+Round+of+Entrepreneurship)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：BigGo Finance
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据BigGo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMidkFVX3lxTE01ZEFVMDhiN2djWWxEdWUtaWpFbVRjYTVxVUE5dE93WUhQVkhoVlB6cy04cklvMlUtZ09zUmkyM3RJeW0zUVA1YWxEMFl2VEJDLXhaa2E5Z3cySDl3djJUUFFFOUozcmFwV3VHa3VSUkdTRm4tbmc?oc=5

### 32. Tencent Cloud AI Gateway unified AI governance platform

- 来源标题：Tencent Cloud AI Gateway introduces unified AI governance platform
- 产品名称状态：描述性名称
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Tencent+Cloud+AI+Gateway+unified+AI+governance+platform%22+Tencent+Cloud+AI+Gateway)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：CXO Digitalpulse
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据CXO Digitalpulse公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMioAFBVV95cUxPRU5mM19MTG52OXpPOXpuZ2FmVE53Ui1fbzFCMmhfZnFaQ05tWU1UY2h0NUpzQzEyY3lSOE5nbDc0ZHFGWjV4MGRXRG5BSzJmbHlMNk5Tb0oyTm5EZXdjdFpsQlVRbE42QWN0WGZEemdvRC01ek1GRGRMbHM0d2tzS21HcTgxNXJ0QllEZTlTTmNqaUVPVF8yWHpDdFdxbnJ3?oc=5

### 33. Expert AI Prompts Free Seven-Step AI Strategy Guide for Small Businesses Planning 2027

- 来源标题：Expert AI Prompts Releases Free Seven-Step AI Strategy Guide for Small Businesses Planning 2027
- 产品名称状态：明确产品名
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Expert+AI+Prompts+Free+Seven-Step+AI+Strategy+Guide+for+Small+Businesses+Planning+2027%22+Expert+AI+Prompts)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：The Clarion-Ledger
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据The Clarion-Ledger公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi6AFBVV95cUxOLVg0cl9nN0JwR212YXBTbXNhTFdtUF9kLWVGTXVxRTdLRFFPakR1M25mZjR3LTB0eEduQV9ySVFhSUtSQjZNVGJISjN1d1drRV9yM2pydE1BVFY4RUkwUmhLYlV0Y2YwV3NqX2twYzFBNVNmS3ZoMTJiaGZfWS1teXY2WTlNZmtiVGtiODRrMmRzZ01NTTI5aWRfQ1NTTzUxUG5nMVA5N0F6R1lhaUVNSUc4NU5QOWZpQXJMLXRNaVgtdGh1NThscjB6cmtMMkZJZWN2bVZDbXB1WWxoMzNmeU5QakozU3FL?oc=5

### 34. SettlePal Surpasses $7 Million in $SET Purchases in 72 Hours and Visa-Powered Rewards Card

- 来源标题：SettlePal Surpasses $7 Million in $SET Purchases in 72 Hours and Unveils Visa-Powered Rewards Card
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22SettlePal+Surpasses+%247+Million+in+%24SET+Purchases+in+72+Hours+and+Visa-Powered+Rewards+Card%22+SettlePal+Surpasses+%247+Million+in+%24SET+Purchases+in+72+Hours+and)
- 官方地址：[https://www.visa.com/](https://www.visa.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：40/100；审核状态：needs_review
- 发布者：TechBullion
- 摘要：该候选涉及金融机构，被识别为产品发布，成熟度暂定M3。当前判断依据TechBullion公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融机构中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMivgFBVV95cUxQU0tzX1lKRjZZUmRwWkF0ZzRXLTAyN19Ed3VDZ2p1VFdrWTRtTUZMMW1hejNRd19naWRMcGpzc2NHM3BDRHg4RHJsalJxdGZMeDhzb0RZVE5wV3FJMUVjMnJaZmF4dWxlbnI3Z29uamVKYjR3WEEzRTlPMHNteUFPZzYyMkFuVU9CNGdvdHN2eF9ud29WS1F5NnI2eFlGMEZ0TnV4ZGtDZGx6dno5N3A3dV9nbzc4NndEYmRRV3h3?oc=5

### 35. The Economic Times 未公开名称AI产品

- 来源标题：How India's MSMEs Can Scale Globally | Shri. Sumit Phakka, DMD, IDBI Bank | ET
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：TO B。公开标题或摘要出现机构侧信号（bank），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=How+India%27s+MSMEs+Can+Scale+Globally+%7C+Shri.+Sumit+Phakka%2C+DMD%2C+IDBI+Bank+%7C+ET)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：40/100；审核状态：needs_review
- 发布者：The Economic Times
- 摘要：该候选涉及银行业务，被识别为规模化应用，成熟度暂定M5。当前判断依据The Economic Times公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMizAFBVV95cUxQVjBKSGV4YVBUcW04SmRrMm1GM2N6YnBDTGV4UGRXS3pCMW8taS1NSU00Nk1ORkdNZldJMFZlZ0FxV1Jvd0x0aGFSYzhlY1l6NjZaOGZJZWp1bFhyQ3pld28yaUd6NEFEUTVocFJpVnJKV3R0dlJmWW1FdE9xSzFHVHg4ckVjN0xWLUlZTFdrVkFabGo5ZWNva1ZNOWZiYndBMUZrZDN5djBaaDQycmIyV3UyYXZzdjJZbDFCaWFEY3pYaGttY2JQWG9QMFHSAdIBQVVfeXFMTjdtSTF1dFp3MlRFTjNfU3RUMXdXYkNEQm1CMFB2d0plWWNMcUNndXdDVE5ITkJsYXlKNFlrTTFXNXJTM2t1M2h0Yl9wVzVsU1p3WEJ6bDhSVmJlWXBQMGFfOWQ1V2toN3lXRW1Tb0FVU0VHcW1TOG5HNmhodmdqVzZxcThtNDBZbG52Q25YeVJ3OUgyRTJJWHFlUzFCQUpOMk5fZXBZWE1EWWw5Nng4dkxCdGFpZEdWaks3OTJmZzRUTkNrWm1fOTczYjZvOTZRNTNB?oc=5

### 36. 新一轮创业

- 来源标题：腾讯总办发布全员信：全公司开启AI“新一轮创业”
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22%E6%96%B0%E4%B8%80%E8%BD%AE%E5%88%9B%E4%B8%9A%22+Jiemian.com)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：Jiemian.com
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据Jiemian.com公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiWEFVX3lxTE9uM1lkSFBJZS1BMUtMS1VobXdDNmViRzd0b0dlYnkxWXdDajF1T3RycV9aMnRqN1VNT3RnZlRheUpSRDZTUEdycnFDY3ZIdlhQZUx0MjlzTnE?oc=5

### 37. Yahoo Finance 未公开名称AI产品

- 来源标题：Anthropic PBC (ANT) Could Be 94% Overvalued After Everli Partnership News
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Anthropic+PBC+%28ANT%29+Could+Be+94%25+Overvalued+After+Everli+Partnership+News)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：22/100；审核状态：needs_review
- 发布者：Yahoo Finance
- 摘要：该候选涉及待确认金融场景，被识别为商业合作，成熟度暂定M2。当前判断依据Yahoo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMilgFBVV95cUxOTnVMVC1NQkcwal9sRFJiZ21Sb3VDQjA4SFg0cGx6VmpiZ28tdmQ1VUdhUDB0X2xlSEFmNWR2SHZLeDMyRFAzYWtDY1hjYjc4U2tCMkhPbFJPYTU0UVh2VDBYNnkxbE90MnVtcllBek9FZ2ZHUldpYTFZYkx4S1FDcGJkMTJvY1ktRm5FUlc3QW03NFZvdEE?oc=5

### 38. Open Magazine 未公开名称AI产品

- 来源标题：Nvidia Employee Allegedly Paid to Overlook Chip Smuggling to China: Report
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：TO B。公开标题或摘要出现机构侧信号（employee），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Nvidia+Employee+Allegedly+Paid+to+Overlook+Chip+Smuggling+to+China%3A+Report)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：22/100；审核状态：needs_review
- 发布者：Open Magazine
- 摘要：该候选涉及待确认金融场景，被识别为商业合作，成熟度暂定M2。当前判断依据Open Magazine公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiqwFBVV95cUxNS1hPZlBQQ2xQV1NXR0pEMHJucFZSNEc5ek5Xay1LZWVWc0Q0eDVhTFc3Y0dDVXJBdzFuMldWU0ZnWUVtZzJYOGU2Sm96WnlnTHRUTUwzejR4YVYtYlh2UXdoc3JOa2tZUGdYdEhEazRHWVhZSmN5V21VMU5ZZjFzLTY2cEpEQ2VsaHNNMmF1cHNxTGs4QUJWbm1OUHJUdlZsaDhUNzNQZzBFMVk?oc=5 · https://news.google.com/rss/articles/CBMi8AFBVV95cUxQNDJQb3pCamh3cGVlc2gtX3E2X1RSRGRRajVydEdwTzU3MUhUNGZacHhLclJSazV5eFQwdVN3bTZoOHBDd1dmZUgwVlVGaG4wTVlmM2hVTEx2MWVwUi1KRF9rMldqdWpXT05TYzhKd3ROYWtvYjN3UmdiVFVialdfNFlNY0ZVMFJ2QVV1SW9ZVlhDZnVmNWxaQzFfeXlYOUNPVnI0OHRRZDUzbzdrZllmNFlLNEZKZG5BUmZwUW5rR1RLbGhmTldJOEI1SURWTkg3TllhQzBHRzB5OU1hcXN2VVNyR2JBX3RUMjByZE9lWVPSAfYBQVVfeXFMTUk0VWFWdFdlZi01b2tpYzZ1ZmdpRkNYclBRMEpMbEZOYk1RN3R4NHNCOWVTc0hMUlNRTl9Wd2szY1ItV2kzbUJYOVVwaUY5MXpuejRJdmtsTDA2SVhoUGpjS0gxeVlUNFlMdUhVS0dDTW8xYmZvV0pzNHVrM2hPU0xCbEFnYmt5TloxckdtbDU3MUdyUFphSWFPVDgxZnV6N0xlY0ZHd1kzbVJOdlY3SlBHaTVYTUNzVmVLNFNHaVBVOXl4NllJSlRldWFKV2R6T1FVQVVoWmFObFdLQXo3eFlxUW1RU2IyR09zTElqTWs3UFZrX0JR?oc=5

### 39. digitimes 未公开名称AI产品

- 来源标题：Nvidia employee was 'paid off', Supermicro shareholder suit alleges
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：TO B。公开标题或摘要出现机构侧信号（employee），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Nvidia+employee+was+%27paid+off%27%2C+Supermicro+shareholder+suit+alleges)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：22/100；审核状态：needs_review
- 发布者：digitimes
- 摘要：该候选涉及待确认金融场景，被识别为商业合作，成熟度暂定M2。当前判断依据digitimes公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMijwFBVV95cUxQN1c1SHpoZ2F5bXJvMGo5NnQzRlF3Y2FkalNnNmJySmJxamh5NFpqMTZuNkJhXzNCSkU1SVl2ZkpUNUZUVTIxRFJ0V0lXV3BINGlFc2tlNDY0RzVKVm83ZXFEMnE1aUdQUGdjQWU5VHRjaTYwYnZRMjRDT3ZZanB5T25WWS1Nb3ZIMUNhZTFwTQ?oc=5

### 40. Simply Wall St 未公开名称AI产品

- 来源标题：Amazon.com (AMZN) Begins Supervised Delivery Robot Trials In Austin
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Amazon.com+%28AMZN%29+Begins+Supervised+Delivery+Robot+Trials+In+Austin)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / pilot
- 相关度：22/100；审核状态：needs_review
- 发布者：Simply Wall St
- 摘要：该候选涉及待确认金融场景，被识别为试点，成熟度暂定M2。当前判断依据Simply Wall St公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMixAFBVV95cUxNRmV5RzlTZVJRa3RBNGdVb2phWTQ3TDk1d3kySnpYaExkaVRYNTd5VTJwYllVUzg2QXNzQ3VvSjNkRDg0aDVHTjBQOHp0UVlDVnJScUN4Q3BOSjkxUXQ0Tk54Q1VRSGxfa0lxR0hrdl96MkFZMDBFWnhyYWZQakFsOVQxVnZzNkN1ZVpodEc4aFU0MVFFTVdBWXZENWdCNGFKUUpYZ3k5U2JQUFRicFFDbTdESmtPc3hWUklfZm8zS3Fkcjdi0gHKAUFVX3lxTE56ZmwxQTN3bjBKYVZyVWhLWDdTdkFUNmJtVXhSZTFKZmRtd0ZSb3R1NW5QVFBvRW01Z3lMeEZXOE1NYy16NzNDNzVXX1hUNnA2YUwzclFpQ0pUVzFSLUZyUWhPSzlXalU5YWkzbUUtek00bFlFYVVQbFE4dEhpZzJMZGFtRnFiR2ZDdjJfX2FCcDU2Tm1hdDlsTFpmajRibkNaMEo4cXVneEJ3dWFuQzcxbHJpeXoxYTJyZmVhY2h1U1ZFN3I5NVVxcUE?oc=5

### 41. Gujarat Samachar 未公开名称AI产品

- 来源标题：IBM Tells Employees, Including Indians, to Relocate or Resign; Microsoft Offers Paid Exit Packages
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=IBM+Tells+Employees%2C+Including+Indians%2C+to+Relocate+or+Resign%3B+Microsoft+Offers+Paid+Exit+Packages)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：22/100；审核状态：needs_review
- 发布者：Gujarat Samachar
- 摘要：该候选涉及待确认金融场景，被识别为商业合作，成熟度暂定M2。当前判断依据Gujarat Samachar公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi7gFBVV95cUxQUlV4VEUtYjBMWU1mZG9ZM1hvek55WDlrS1ZzTWZhZlBhTkRkVWpKTUFNbS1QeDZvREVyNFJjRHFNRHBic0NnZUg0YmtPX210UGFwYUJ6ZTVFbnlHOHJ1M1VtSWRHUXl4QVQ4ZEk4cXJENExOUzJvNk1xNjFLUVdZWXdhMVR6T2V4UXl2dks2NkFxUUtlYWFnWTFqUWdqRTlLTHIzZ2dKM0gydTE3dmx5bTJ2SU4tMVdmdGhlNkdhLW92TmJEVlducTdPb1hJOVBWNzNvMW5tT0JHcWNUdkZYa3dnRE82Q0k3Y0FMWEJB?oc=5

### 42. The Defiant 未公开名称AI产品

- 来源标题：Alibaba’s Qwen Audio 4 Live Alpha Tops Customer-Service Test
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Alibaba%E2%80%99s+Qwen+Audio+4+Live+Alpha+Tops+Customer-Service+Test)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：22/100；审核状态：needs_review
- 发布者：The Defiant
- 摘要：该候选涉及待确认金融场景，被识别为商业合作，成熟度暂定M2。当前判断依据The Defiant公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMimgFBVV95cUxPc0NCMUFKV1c5bUNIei1PWTFDUHE1RktOYkFraWdLMXExVW9NS2FZUkNoUTFQcnhMZWd4c1ZhVnNCNjRHX2J2ZWZhR2NJMDhyOU13TkJRVHViUHQwUkhXX1BpS040ZjZwSEN1RWpudWhsMUQtRDFHYmtVb1FoU3pySDZIYnFWNDl3MUYxUS1fRkUtS0xqcUtlOGxR?oc=5

### 43. Digg 未公开名称AI产品

- 来源标题：Coinbase says Christmas Day theft took about $87.5 million, but no customer funds
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Coinbase+says+Christmas+Day+theft+took+about+%2487.5+million%2C+but+no+customer+funds)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：22/100；审核状态：needs_review
- 发布者：Digg
- 摘要：该候选涉及金融科技，被识别为商业合作，成熟度暂定M2。当前判断依据Digg公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiREFVX3lxTE1SdEhwVEtFaWxfTnhob2xuN0lDRkxRcDF6ZEtqWTdqTVNnN3RwZWwzNXdJQlg1UENQVW9ENWJIcTZ0NlpZ?oc=5

### 44. TOKENPOST 未公开名称AI产品

- 来源标题：Coinbase Paid Hackers $57.22 Million After Monitoring Alert
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Coinbase+Paid+Hackers+%2457.22+Million+After+Monitoring+Alert)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：22/100；审核状态：needs_review
- 发布者：TOKENPOST
- 摘要：该候选涉及金融科技，被识别为商业合作，成熟度暂定M2。当前判断依据TOKENPOST公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiW0FVX3lxTE1oN3kwc0pfeFhiU2lUd25FRTltZHZOcTRpMElGdjNNYWdpYkNiSG1CcThqMVFFNFNUUElsR1Vnd0JUVmttLS1OdF9peXRGQy00YTZ6eF9wSDV2d0k?oc=5

### 45. Crypto Briefing 未公开名称AI产品

- 来源标题：Crypto.com says ScyllaDB breach may have exposed some customer transaction data
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Crypto.com+says+ScyllaDB+breach+may+have+exposed+some+customer+transaction+data)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：22/100；审核状态：needs_review
- 发布者：Crypto Briefing
- 摘要：该候选涉及金融科技，被识别为商业合作，成熟度暂定M2。当前判断依据Crypto Briefing公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMie0FVX3lxTFBTa0pQSHNHZTJfMWVxdVlhb1prYWE3a3BTZXZGdHpmZHE5cDVTSUFYMmtfbS1ZZjNOdFNmV21IQk5uOV8tWEt4S3JDVlpHbUNzWDVRZnpTb05HN3ZkdkY4WUYwSlh0UFVGUDF6R0VoTVUzdlgzTUNYWTh6dw?oc=5 · https://news.google.com/rss/articles/CBMikAFBVV95cUxONnlvdVgyZVpCSFNoN21DMmdLWnpjdEkzb2hpQ1Bpa1Q1Yzd0NWZrdVE5X1hGR1lrbGl5NlVjNWVqMjdIYTVpWmJIR2E5c2oyZnJHTGNZczM4NEhad2FaWmpqT1VJOXVkN3pEcTgtNHktVEZMNVRpajZ4VDZXYmJVWDJncU1uSmFLY21hWWhIUnM?oc=5

### 46. Startup Fortune 未公开名称AI产品

- 来源标题：Aave clears its rsETH bad debt, and its DAO paid most of the bill
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Aave+clears+its+rsETH+bad+debt%2C+and+its+DAO+paid+most+of+the+bill)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：22/100；审核状态：needs_review
- 发布者：Startup Fortune
- 摘要：该候选涉及金融科技，被识别为商业合作，成熟度暂定M2。当前判断依据Startup Fortune公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMilwFBVV95cUxNZjJySEJDU3RPOGFiUklKT19uOFJESldleXlZOXVabXJLeDlZWG1ERzRLTVk1dlBjeUd2RGNobnFqNDNoZzBtcVhhOU5XbTZPS1NhLWRjLVpLTl9wbzU5TEplN1QwVFM5T3lkb0hqZVozM1hKWE9mejRDdGthWjhwMGRWNzI5cHRXSVFXU2FBUV9tazB2ZWZ3?oc=5

### 47. Sovereign native Operating System hom3os Christmas Day

- 来源标题：Sovereign native Operating System hom3os released Christmas Day.
- 产品名称状态：明确产品名
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Sovereign+native+Operating+System+hom3os+Christmas+Day%22+Sovereign+native+Operating+System+hom3os)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：The Clarion-Ledger
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据The Clarion-Ledger公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMivgFBVV95cUxOM19FTHBLXzBrTy15d25wTnFCTlZPSk1LUjBDZzZiVklJbXdSa24waTA3MjlkeHdWR2YtaTY4OFBrc1BZVEIwQzJ0ajhhZlVIbFd5bUlCczM3YXFlQ3JtbDZDU0E2RWlkYWRQNlR2MThRSmhhZ1hJUkhIRm4wQl9EUDk0QkpSck43QWdibml1NnBTTmxCUzlHa0JsMTNPaDBsMkFYLTZtYmRFeGtXNEFZNE5mWnlGTVU1a3pFQ1Rn?oc=5

### 48. index.vn 未公开名称AI产品

- 来源标题：Grayscale's Zach Pandl Analyzes Bitcoin's Market Direction and Token Selection in 2026
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Grayscale%27s+Zach+Pandl+Analyzes+Bitcoin%27s+Market+Direction+and+Token+Selection+in+2026)
- 官方地址：暂未确认
- 有效时间：2026-12-31（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：22/100；审核状态：needs_review
- 发布者：index.vn
- 摘要：该候选涉及金融科技，被识别为规模化应用，成熟度暂定M5。当前判断依据index.vn公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMirgFBVV95cUxPa05SekFHWmFiR3RUTW5GcHJJdlFJY0xUQU14LVdoaDB4MTdLVmRFRkNCa1gyZTdGVkE1WWpRTHJBNGVJMGNwZERxM0tWZnVQdlM5dXVlUVdFV3hhdGN1SUhXZ2RnNXRNQzM2TEdVSldDaEw5WkVaUEV4U1k4OWFCZVRiQllQcnhrakRFUnB0MWdlUUhTeTd4M1JJTlk5dmp5NzMzZE0zak5vMEtxdVE?oc=5

### 49. The Chosun Ilbo on MSN 未公开名称Agentic AI系统

- 来源标题：Financial firms to launch AI agents for payments and insurance
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务、支付与钱包、保险、金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Financial+firms+to+launch+AI+agents+for+payments+and+insurance)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：100/100；审核状态：needs_review
- 发布者：The Chosun Ilbo on MSN
- 摘要：该候选涉及银行业务、金融科技、保险、支付，被识别为产品发布，成熟度暂定M3。当前判断依据The Chosun Ilbo on MSN公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b363906a95746738f0a749a9127621c&url=https%3a%2f%2fwww.msn.com%2fen-xl%2ftechnology%2fartificial-intelligence%2ffinancial-firms-to-launch-ai-agents-for-payments-and-insurance%2far-AA2kEz5p&c=5446229133656990717&mkt=en-us · https://news.google.com/rss/articles/CBMijgFBVV95cUxPcE1OR0Q3S1NXRlhtUUdQcExIRUd6N1RUajI3TVBDS3E0bU0ycXdJb3Y0LWNXNkVYUmVMSEtRRFJBWU56MktXTzZ6NHBXTUxhbFQyak1mVUNESFVjQUhsVGpmblVZX1I2WUQ1YmROYmtxZVNib3R1di1OS3NUMG1jQ1ZDZjM5N2N4OVcxbUVn?oc=5

### 50. Alphattic

- 来源标题：Alphattic
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Alphattic%22+com.alphattic)
- 官方地址：[https://alphattic.com](https://alphattic.com)（官方产品页或代码库）
- 有效时间：2026-12-30（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：80/100；审核状态：needs_review
- 发布者：com.alphattic
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据com.alphattic公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于交易研究与执行工作流，让交易员或AI智能体调用行情、分析能力，并在有权限的情况下连接交易执行。
- 预期作用与价值：预期缩短从信息分析到交易决策的时间；对收益率、风险和执行质量的影响尚无可核验结论。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://alphattic.com

### 51. PYMNTS.com 未公开名称AI产品

- 来源标题：FinTechs Turn Their In-House AI Tools Into New Products
- 产品名称状态：名称未公开
- 产品分类：支付与钱包、金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=FinTechs+Turn+Their+In-House+AI+Tools+Into+New+Products)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：78/100；审核状态：needs_review
- 发布者：PYMNTS.com
- 摘要：该候选涉及金融科技、支付，被识别为产品发布，成熟度暂定M3。当前判断依据PYMNTS.com公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技、支付中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b36390758bd422292c1b0837d58de7f&url=https%3a%2f%2fwww.pymnts.com%2fnews%2fartificial-intelligence%2f2026%2ffintechs-turn-in-house-ai-tools-into-new-products%2f&c=17407466516619541541&mkt=en-us

### 52. Malta Business Weekly 未公开名称AI产品

- 来源标题：CrediaBank plans to extend ERGO insurance partnership to Malta following HSBC acquisition
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务、保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=CrediaBank+plans+to+extend+ERGO+insurance+partnership+to+Malta+following+HSBC+acquisition)
- 官方地址：[https://www.hsbc.com/](https://www.hsbc.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：76/100；审核状态：needs_review
- 发布者：Malta Business Weekly
- 摘要：该候选涉及银行业务、金融机构、保险，被识别为商业合作，成熟度暂定M2。当前判断依据Malta Business Weekly公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMixwFBVV95cUxPbldXN3JnRm5jN0t6elNDeXc4dkFNU0phSHo0NWxiLWlXRy1rbHZMejJpQXFlNHFrRUJkYnVmbzRlUFpsRXdqMUZHZ0NDT3F1WGlRUXF5OElOaWtfMk0yamg1TG9VRXFkZXk5dmdBSHdTeFJCOGFoUXlsMjl1Smh6TzFMYWhFcXJLTmh2anlsS0dYWWlKd2xaa3ZUNjBNZ2txRThPQXdsbFdaQTM2SHlKTHBIQlhhTENuYkp4WG8waFkzQkdvYTVv0gHMAUFVX3lxTE9nUnAxU2w5U0xUV2V2Y1JMM2VXYVlyXzl3RjJUWHV0ckp3VnpMaUZ1RVBWVDZ5RjdmaGFlc2gtczV4SmFSbE93b0YzaGdpWG8tenhqczdYcW1kOGJEcDduUVBGaXo4djJ0bWdHVm5walgzeDdaMi1yRUQ4MU9kcWl0MzdvNmVGekN6b1ZpelB4SllCMVZ1WGMzSXlLT2FGaG9nSVAzRFpPeFlGdzJXaHlPSmVIcXBlVHVuMWZaSjlDd1hzOVRRNENOMlBDWQ?oc=5

### 53. Security Boulevard 未公开名称AI产品

- 来源标题：Microsoft 365 Copilot oversharing: finding and fixing SharePoint permissions before rollout
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Microsoft+365+Copilot+oversharing%3A+finding+and+fixing+SharePoint+permissions+before+rollout)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：64/100；审核状态：needs_review
- 发布者：Security Boulevard
- 摘要：该候选涉及待确认金融场景，被识别为规模化应用，成熟度暂定M5。当前判断依据Security Boulevard公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：增量改进。现有信息更像把成熟的对话式AI嵌入既有金融流程，属于增量体验或效率改进；未发现新的AI技术证据。
- 证据：https://news.google.com/rss/articles/CBMiyAFBVV95cUxQdW9PSXc5Tk5Hck1qRU9uUkVCUnVLX2lKWmlicEMtcDQybGpBSUdUMmUySFRrV2xhU192MFcwWnpfb0FvQ3VUQnpVSHJPNHBNMDVaWE1VVlpGV1JiVERBaV9NNDFiNXV3Y00zcElLVmE2cFBiQjhiOE41Q19tSkc5eE1kci00Mk5TTkV0QzFHc0ZsWkIxU0sxalFjcU5uWlZWYXZKQXVIWjJ0Ry1zSW91QzZIMkJJRHlRd2ozRDAydHVvZjNVNW1OVQ?oc=5

### 54. www.marketscreener.com 未公开名称AI产品

- 来源标题：AI Adoption Is Outpacing Governance as Organizations Scale AI Engineering, According to New Progress Software Report
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=AI+Adoption+Is+Outpacing+Governance+as+Organizations+Scale+AI+Engineering%2C+According+to+New+Progress+Software+Report)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：64/100；审核状态：needs_review
- 发布者：www.marketscreener.com
- 摘要：该候选涉及待确认金融场景，被识别为规模化应用，成熟度暂定M5。当前判断依据www.marketscreener.com公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi5wFBVV95cUxOREJOdXNhTnI0aXQ3OTJKVEMyUmVsdzN3RXNOMW1UeWpndFdFc3FHUUVfUk5LNFFBZ09VMlk2MEQ0NUUwcGZ4cERINE1hM2JYMEY5c1FGZWlGd0R1R09EenFWV0pPa3ZMblM1RDVvb1RRQVdpWnhKSTRwZ3VjQ2tQYkNFWjhKNFJlakhaUFdCUGNqN3FRRjZlNDhSbF9fWEFDeFRYMWdQUHZIUjJIM1F4RTBQb19seU9QejNfRFdFb1dLNm5wQk5YTWNmUnZjd3NOb09Pbmk0ZTEzSFg2blpYSmw4VWowNFU?oc=5 · https://news.google.com/rss/articles/CBMilgJBVV95cUxOYzFoVHYySHBoekpfaTBFeXh3S19xUnVfcjl2UDlHN2t1SWJUeVRSZkdPeHR6bXM5dEZiU3o4ckJ3UnBtcTk4d0Uya2g0M3NGb2VpYWVrNVQwTk9PUHl3M1B0SzJwMjlBa0JkVHpsalhPa3NHSm13Nk9ONnJTdEJEZ2hLUy10QVBaZkRTdUhIVjg3ZEpiZDR3OVpYSEYySmJSNTFTNEhOTlpSdGZscFF6bU1OQlA4RmFZV2Yyb3ZSQWVjQjEybVVtRTFmRHRQd19yZzNQdF9DREh6S2dsQ0pPMG5VNTJjT192NUNTT1pVLU9CV0RRSVVDZzNfS3kwbWFUTGV6OUg3RDhRNmZlM3hZUFM0X2lZZw?oc=5

### 55. Amazon Web Services 未公开名称AI产品

- 来源标题：Amazon SageMaker Optimized Generative AI inference recommendations are now available on your Amazon SageMaker HyperPod clusters
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Amazon+SageMaker+Optimized+Generative+AI+inference+recommendations+are+now+available+on+your+Amazon+SageMaker+HyperPod+clusters)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：62/100；审核状态：needs_review
- 发布者：Amazon Web Services
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据Amazon Web Services公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMihAJBVV95cUxQVUVOUzYtT0RPbVlvSGlWblljSGJyZlRHMkdPTGRoQTQtM1JrOTdfdERLN3ZvNjc5eEZhNGttbTRycDN2SHhEYjl3STB3NmpTWTlTMGpvd2ExN19FZ012eWtXcU5ZbjBVNXk0aWF1S0hjdHNacWdfdGtMREpfOGMtcHlVN0dYb09sMFNhZzIzS2tLSml5TmxjQURUX3J3MlRsR0tmbnRkZnhWYjhqYlZESWVLSldfeGNMWlZ2ZUpsYVZzUVVENUEtOHRkZmdfcDAzbHNMNE1CeUNwWmdiaXk1MUhJSkVyWmNoWkZrYXJMMmkxOHRhc0tQY2ZfNWs5THdOZ2VaSA?oc=5

### 56. Alibaba Qwen-Image-3.5 for Advanced Generative AI Capabilities

- 来源标题：Alibaba Launches Qwen-Image-3.5 for Advanced Generative AI Capabilities
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Alibaba+Qwen-Image-3.5+for+Advanced+Generative+AI+Capabilities%22+Alibaba)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：62/100；审核状态：needs_review
- 发布者：Asianet Newsable
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据Asianet Newsable公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMizgFBVV95cUxObkhReVdhTkNhX3JSUEREcnV2bXRkblJMSE9yeURSaHBiMndyZzd6TFV6QWQ0T0k2dVg5aWZMQkpFNS1wa2R6dDh2REZ4eEx1VlA3TTVHM1ZZNDFOcWNWOVdjb2JrVEFqWUVZdkFTaDZYU0ppYmNNRFY5ZzRSVm1oMWx1dnFjbVFoYzVrVTY3eHAzT01od08ydzFZanlwVEN2TE5qbE5kWXlqa0JXZ0ZiTUh3ZGU5elc0U0pweUNKa2ZKUkJQNzYxNmVia1VqQdIB0wFBVV95cUxQSWNCd1NjcWR6OHF0REQtLXI1Zm1pWEJZQnRLS25YbktTYUs5aXlfRjJLaS12cFpxLTZYSWczcmJNbFJQa1VrWHZfLUo0UUs1Q3pyR1AwQTdnME1QWEhBbUUtTUdSeW5NLXI3djJxNlBOcFBfeFQ1ZUJJMVNYZmRGWC1TN0NGTllHZS1YLTlpVUZTYkthVnRwa0VVR2IycjR3UHZYdkUzNXN3cVpINTE3ZV96VE9jejJoZDNzWUR4SlJSdWpDdTl6dnl3TTVnZDZFNnIw?oc=5 · https://news.google.com/rss/articles/CBMi2AFBVV95cUxQa0NOS09NUjlzMktiZVdoSmNsSHQ0TDU1MHEwVWNobmp0QjJfcVg5cFk3bkwxRGVZcjdXZ2FyYXM1TlFFUjd1U2ppREF4ZGEyRFlfLWpacjdweXFPMXJqck91M3Z4Z0gtNVBzUFg4Y2ZZWmFvMFNrTTZKdHNPSlFacFQ3aE50ZkpQUlN4Q1U5VTFZMTNFdzZuRmh3eGdyeWZ3dHp4d2JpblI2WDdieGIyT0FkZ0pZN1F4LXgtSk9LamxtTWhjUTJvdXZCVl95ZjV0dlBsSGRIWXA?oc=5 · https://news.google.com/rss/articles/CBMigAFBVV95cUxOZnJlcllQMjJEc1k5VEo3Y01CcHpjUC0zSGtjSW10a2JsX3BnR3FlUGFlRmhQWUR2Q21iN2EweVhlV1NaM0hPYjJfZXIxbkd1Q2FTNmN0RHdpUjlIeFdsWjBQTUxCSzdyR1BlOHRGaXFSWXdtV3g0WXNWRGJ5TzVQZA?oc=5 · https://news.google.com/rss/articles/CBMimAFBVV95cUxOa3NHY2x6N1lnQ2w3RVdTU0kwXzFCSVcxV21CU0c4YmFXa25MRksyR0JWeHNrbUdMR1FNMXNYTDlHbnZFMHMwMHFVNkVtZlVwbExtR3oxRWxhWUFtX040cGxjVVkzbWpWQTVOTG1hUWttazMxakljQ0xPWml1OFkzaWNEN29SMmhJUS1PbzhrWG5SLXc0X00yaw?oc=5 · https://news.google.com/rss/articles/CBMisAFBVV95cUxOanI1VEZoNzYtM3lKUDYxRGZhakFrdE4zSF9EVWs4WE9fRG1IUVB1ODBVaVFmWWV6QWdmYVFQTVNJZmpiMllxMVVDZldmS0VRMFZwOUYxOG1scExYQjBpZjhoMUJqXzU0d3BBUDM0aHQ3TmMtMktvaGFIMzZKclpVRWU1MjlzUEhkU0xxNFNRWk8wcFJzQUZscXI3TldlZWFvcWRsOUFSTmd5ZWJsZWRrYQ?oc=5 · https://news.google.com/rss/articles/CBMilAFBVV95cUxQOVBrd3NGMlU2cDNaRVdwRzFVQXEyNHVnQllLRkt5cjdSdlU2eGJtNVp3blVYY0t5YlA3dURFTWhYTkpISFVUUmpvSm9KYXBYbmRXOG12NFJ1M1Nsc3JZYVV2X1cyalBHTmlGQ1pOWlJURnhaT282OHJOcTJDY2dPeWVGbjIxTVdvWERDUk1BMmRWWTJo?oc=5 · https://news.google.com/rss/articles/CBMi8wFBVV95cUxQTUdpanRuTE9TVW45dVp0RnhKYURvUHd1cnJOSVhKaG1ULUdvNG1VTE1INi1DUHlCY05iRURNQ1JGZU5CQkljb0JVUm40MC1ic2pIc3lyaW5mYkRIazlleFg2R0V0N1pnRE82N0VwM0x5ODAyR2drNDJ6T1NId1FYTDh3bTZFSUJiMGl6Unh0dG5GcWZlTjZ0YVJKMXlYMC1CWm9XSW0zTGFDS3otWDg2Ym1qR09kelBvRy1sR2JJVFp0c2plYmlSUVVxS0FHNDNNX1YtN1l3NTBlRGJZYkFiN3pOdW9mdEY2Uk4tcF9OSDByMEHSAfMBQVVfeXFMUE1HaWp0bkxPU1VuOXVadEZ4SmFEb1B3dXJyTklYSmhtVC1HbzRtVUxNSDYtQ1B5QmNOYkVETUNSRmVOQkJJY29CVVJuNDAtYnNqSHN5cmluZmJESGs5ZXhYNkdFdDdaZ0RPNjdFcDNMeTgwMkdnazQyek9TSHdRWEw4d202RUlCYjBpelJ4dHRuRnFmZU42dGFSSjF5WDAtQlpvV0ltM0xhQ0t6LVg4NmJtakdPZHpQb0ctbEdiSVRadHNqZWJpUlFVcUtBRzQzTV9WLTdZdzUwZURiWWJBYjd6TnVvZnRGNlJOLXBfTkgwcjBB?oc=5

### 57. IndiaInsurances

- 来源标题：IndiaInsurances
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22IndiaInsurances%22+com.indiainsurances)
- 官方地址：[https://indiainsurances.com/for-agents](https://indiainsurances.com/for-agents)（官方产品页或代码库）
- 有效时间：2026-12-30（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.indiainsurances
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据com.indiainsurances公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://indiainsurances.com/for-agents

### 58. AlgoPico

- 来源标题：AlgoPico
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22AlgoPico%22+com.algopico)
- 官方地址：[https://algopico.com/connect](https://algopico.com/connect)（官方产品页或代码库）
- 有效时间：2026-12-30（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.algopico
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据com.algopico公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于交易研究与执行工作流，让交易员或AI智能体调用行情、分析能力，并在有权限的情况下连接交易执行。
- 预期作用与价值：预期缩短从信息分析到交易决策的时间；对收益率、风险和执行质量的影响尚无可核验结论。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://algopico.com/connect

### 59. PhotoTradingCards

- 来源标题：PhotoTradingCards
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22PhotoTradingCards%22+com.ihatelickingenvelopes)
- 官方地址：[https://phototradingcards.com](https://phototradingcards.com)（官方产品页或代码库）
- 有效时间：2026-12-30（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.ihatelickingenvelopes
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据com.ihatelickingenvelopes公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于交易研究与执行工作流，让交易员或AI智能体调用行情、分析能力，并在有权限的情况下连接交易执行。
- 预期作用与价值：预期缩短从信息分析到交易决策的时间；对收益率、风险和执行质量的影响尚无可核验结论。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://phototradingcards.com

### 60. 移动支付网 未公开名称AI产品

- 来源标题：韩国拟于2027年一季度启动金融AI智能体试点，涉支付
- 产品名称状态：名称未公开
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%E9%9F%A9%E5%9B%BD%E6%8B%9F%E4%BA%8E2027%E5%B9%B4%E4%B8%80%E5%AD%A3%E5%BA%A6%E5%90%AF%E5%8A%A8%E9%87%91%E8%9E%8DAI%E6%99%BA%E8%83%BD%E4%BD%93%E8%AF%95%E7%82%B9%EF%BC%8C%E6%B6%89%E6%94%AF%E4%BB%98)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / pilot
- 相关度：60/100；审核状态：needs_review
- 发布者：移动支付网
- 摘要：该候选涉及支付，被识别为试点，成熟度暂定M2。当前判断依据移动支付网公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMiY0FVX3lxTE5Jd0d3b2g1dkF0ZDZPWUp1YkYxbWVFTWNuUEFLTXhZX3lJcFBaWlMtSzRNREVfbExIYkZ0dWlIM0FBbEd6ckFlSU9ucmlnVTFvNHJIR2daOGVtNmZ0QS1hUnVoQQ?oc=5

### 61. Banks, NBFCs 未公开名称AI产品

- 来源标题：Banks, NBFCs deploy AI the least on cyber security: RBI
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Banks%2C+NBFCs+deploy+AI+the+least+on+cyber+security%3A+RBI)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：60/100；审核状态：needs_review
- 发布者：BusinessLine
- 摘要：该候选涉及银行业务，被识别为客户部署，成熟度暂定M3。当前判断依据BusinessLine公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMixwFBVV95cUxQdjEzWTY0SW96VjZIc2JxVEJCa1AtVkNXMTlWbUJXZ2o1NzZiX0tfZkNxZ2pJVmNPak93RkdiYTNCRUpoenZ0VUpJcDc4ODFCZXNuTWgyNFRjczVBcWZ0Zjk0WTZheHNfSzlQUGhZSzZtQWF1UGVNM0dqbFNSaEpROWtxeU00ejF6Q3dwU0g5N2pFTDVZS2NfRUxrSWdSTGRWenFEcEN1dl9WZFZHRFhfbVp6Qmh4VWVwNF9fckp3TVVCRlMxb2lJ0gHOAUFVX3lxTFB5MXMzeW5pdGlhTDdjOWdHTVFZam5QbE1wWGlNR2dvWEpjU3M4dnQ2ajhYbmp0YzVCQjJPVmk0UEtqWVB6RTBVa05Pb2g5dWFQa01YQUhkcUdYMVR0TEtET25Rb3Y0RmcyaHU5QmZCYXU1cFRZeFd0RmJHY3FGTXJJdHM3Y3pyMmZxQTdGUk12ejRWYXN1ZTI1emVLRlpUbE5ZOFMtNjhPeS1ETlJOUUlvMTMyeGhUS0I2bTJEQXVRZGR4VURGMG83cVBXbFBR?oc=5

### 62. bevri.ai AI-enabled loan origination system

- 来源标题：bevri.ai launches AI-enabled loan origination system
- 产品名称状态：明确产品名
- 产品分类：信贷与融资
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22bevri.ai+AI-enabled+loan+origination+system%22+bevri.ai)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：HousingWire
- 摘要：该候选涉及信贷，被识别为产品发布，成熟度暂定M3。当前判断依据HousingWire公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiaEFVX3lxTE94UWhMT3lleTFKbjdpdEI1SjRBNE56U2xwSDFIaHlRei1haU5xWk5nYlpJVk05ZXctTHlGWVYtVXBvdGcxUUNiYWZfaGJRdk8wR3d6QUFKYzBWWExGeldFYlVKZmQ3dDMz?oc=5

### 63. JournalArta 未公开名称Agentic AI系统

- 来源标题：AI Buying Agents Leave Bank Customers Liable for Purchases
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：TO B。公开标题或摘要出现机构侧信号（bank），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=AI+Buying+Agents+Leave+Bank+Customers+Liable+for+Purchases)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：60/100；审核状态：needs_review
- 发布者：JournalArta
- 摘要：该候选涉及银行业务，被识别为商业合作，成熟度暂定M2。当前判断依据JournalArta公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiiwFBVV95cUxOUkZoNnNNNmhZRkxhOVBJM0tlY2YxZ3I2SG1LYkNJUzVFV0x3MEhQYkVYS0dIa29Ea3p5TjFtWTlJY25ZSFlqeUFiTERyWHpJNk5SMG5vMEF0cm5MbXZ0dldpWXJOY096UzFjNUtscUZwZnNGeFcyRVh5X01QUU1TZ3p5UVI3UFZhSVow?oc=5

### 64. Kalkine Media 未公开名称AI产品

- 来源标题：Sandisk (NASDAQ:SNDK) Slips on the S&P Index Even as AI Storage Contracts Pile Up
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Sandisk+%28NASDAQ%3ASNDK%29+Slips+on+the+S%26P+Index+Even+as+AI+Storage+Contracts+Pile+Up)
- 官方地址：[https://www.nasdaq.com/](https://www.nasdaq.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：60/100；审核状态：needs_review
- 发布者：Kalkine Media
- 摘要：该候选涉及金融机构，被识别为商业合作，成熟度暂定M2。当前判断依据Kalkine Media公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融机构中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiwAFBVV95cUxNWkVnSlpQbHJpNjNWX0pPTVlHbnl3bk1Db3JTYVJBd3FKRVRYSjlMQTNCT3NPcDFFV0lteEQxM0FoZVlERmJ5cHhuakhYbTFSLXphUjFIb3lLVU5ocHFEcFBZTFRkTEdhRHdnUXFhRjBHNjl6UHJoYm1FX1JFMDdicUxHb3JNdlYxWVlxall6WEFPc1pFUU9WaWpoN2dNTXJfNXRubGtxdXhVbnFHTlB6QV9yZFBYV1lWUmZuM1NTR1Q?oc=5

### 65. Global South Opportunities 未公开名称AI产品

- 来源标题：Research Strategist Job 2027: Cooperative AI Foundation Hiring in the UK – Visa Sponsorship and Relocation Support Available
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Research+Strategist+Job+2027%3A+Cooperative+AI+Foundation+Hiring+in+the+UK+%E2%80%93+Visa+Sponsorship+and+Relocation+Support+Available)
- 官方地址：[https://www.visa.com/](https://www.visa.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：Global South Opportunities
- 摘要：该候选涉及金融机构，被识别为产品发布，成熟度暂定M3。当前判断依据Global South Opportunities公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融机构中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMidEFVX3lxTE1Sem9NRTBIZkIwUkZibWpDRkVjZ0w2TlNyMF80NVF1S0lLdjFNaTVtNUE1UVlBdWpTNDJhLU1pWlJVTlRLR01jNFJMU0s4cUhDOTVnYXdqMjNuT3BIRXdCY0ppTHQ2UzZlc0RaY2FpVkdfcmo4?oc=5

### 66. Crypto Briefing 未公开名称AI产品

- 来源标题：Spark says it scaled onchain liquidity in 2026 through OTC lending, Robinhood and OKX ties
- 产品名称状态：名称未公开
- 产品分类：信贷与融资
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Spark+says+it+scaled+onchain+liquidity+in+2026+through+OTC+lending%2C+Robinhood+and+OKX+ties)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：58/100；审核状态：needs_review
- 发布者：Crypto Briefing
- 摘要：该候选涉及金融机构、信贷，被识别为规模化应用，成熟度暂定M5。当前判断依据Crypto Briefing公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMigwFBVV95cUxPRUo4WFowNGxBemM4NmpHNGdsNDY5MVFaTVZWUnQ2aWtKN2xpV2xncGZWYXd5RWx5WWlQNmJGMVY3UmFzSlc3MkRxc2Y4NE1LV3ZhLUtPZXJ3VWhhY0w5ZW5zMU9pSURvcUtRem9PeVlZZDhnLUJOVmRPckFseGlINlBFZw?oc=5

### 67. Evotek JSC 未公开名称AI产品

- 来源标题：Revolut’s U.S. Banking Push Puts a Premium on Customer Primacy
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Revolut%E2%80%99s+U.S.+Banking+Push+Puts+a+Premium+on+Customer+Primacy)
- 官方地址：[https://www.revolut.com/](https://www.revolut.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：58/100；审核状态：needs_review
- 发布者：Evotek JSC
- 摘要：该候选涉及银行业务、金融机构，被识别为商业合作，成熟度暂定M2。当前判断依据Evotek JSC公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiigFBVV95cUxPUE9zdGRlUlg0R3E4cU5VR2VQcTFlcVl4UTVCeWtqZEtzWExjVjBYdWM1WHNyc1VqTFpSR1VOQU9sdWJBdjhqWUNrQ0pVdEVjdGFOVVNhajRDT3dPNDJoN3ZYMUo4RF9ZWVhYMjhFUlQ3ME93VlptVE03QXFZQ2V5N0VZenZYWDdPZ0E?oc=5

### 68. TradingView 未公开名称AI产品

- 来源标题：Energy Recovery Amends JPMorgan Credit Agreement, Pausing Key Covenant Tests Through June 2027
- 产品名称状态：名称未公开
- 产品分类：信贷与融资
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Energy+Recovery+Amends+JPMorgan+Credit+Agreement%2C+Pausing+Key+Covenant+Tests+Through+June+2027)
- 官方地址：[https://www.jpmorgan.com/](https://www.jpmorgan.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：58/100；审核状态：needs_review
- 发布者：TradingView
- 摘要：该候选涉及金融机构、信贷，被识别为商业合作，成熟度暂定M2。当前判断依据TradingView公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi6wFBVV95cUxPZEVKeGswRVBsbkZRb3hGSXVYYTdTX0ttS2NhUS1vT2RZNXYwcW1SZGg5WVNJbUlDMjA3V0ttY3cyYmxsbm0tMnM2czZRaTQwdDhwemVXd3UyWWFuVnVuLWlvUzlzVHlsVkxyZ2NHX2JlTy1rXzV0Q3pOei03U1VvMXNpRWg3OE1lU1U1bGZYUGU2VDhjWFpydXNmcjlldWpxM1RKVXNwQzUzeTJTUHJuZW9OS0c4X2RDYXR0ajZwREUyQXVXbXNHYUhIWGdkOEoxUkNPOHhnUWw3azZEeERfdUVmejVSVXhveU80?oc=5

### 69. Alibaba AI Model for 500 Repeated Image Edits

- 来源标题：Alibaba Launches AI Model for 500 Repeated Image Edits
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Alibaba+AI+Model+for+500+Repeated+Image+Edits%22+Alibaba)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：TechJuice
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据TechJuice公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMihwFBVV95cUxOOTJGZlZsRTdOa2JURkZMcWFLRjZDNE5nekRhbElMaG55ZHl6Y3N5bjl3Qi1TbkFrZDRpem5kMmJNVUZCR3FDVUdYR0JGVTBfcXo4cklvVF9DMElPOHRMMGlYUUpQbXJPS0tMYm1IT0NXZFFMY2JOeVpISTBIMHE3TC1tRkRiRG8?oc=5

### 70. Bybit AI Events feature

- 来源标题：Bybit unveils AI Events feature to offer multiple perspectives on news headlines
- 产品名称状态：明确产品名
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Bybit+AI+Events+feature%22+Bybit)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：Traders Union
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据Traders Union公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMikwFBVV95cUxQODJwZ21qQzVkV0JvUHdSNi1GNkM3VUxYeVJxUS1vMTZNUWxjcHFsZmx3ekp3cjhLalg0Q015TXhkeG4zX1dlQzFzT0dzV3hXOHctdWtQa0NTRkJqTEo1VzJuZFBIN3ZnYy1LY0RkNWttOGQxMDNBQ3ZBbk93ME80M3NEMVZBWHVRWlFtOFhTMnlfWUE?oc=5

### 71. RoboSense Space Camera

- 来源标题：RoboSense Launches Space Camera, a Unified Perception Gateway for Physical AI
- 产品名称状态：明确产品名
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22RoboSense+Space+Camera%22+RoboSense)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：Fidelity Investments
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据Fidelity Investments公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMijgFBVV95cUxOOGp5M3lpZzdUN2t2WXk4VnRqRXVud1huMFNrN29ra0twQ3VGYmg2MFlLM01jX0VRRXlpdV9FUUNsaEI3czBfU2lsZUs2THlmckwwVnoxdjdWZlNtWnN5dm5LcjZ2VlV3QXNjc241a2JleW1VY0ZOUktQNlUyV1Fma1B3cGhzYVlOa2xMWmFR?oc=5

### 72. 24/7 Wall St. 未公开名称AI产品

- 来源标题：Jensen Huang Wants Nvidia to Get Paid for the Same AI Chip for Years. Here's the Catch for NVDA Stock.
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Jensen+Huang+Wants+Nvidia+to+Get+Paid+for+the+Same+AI+Chip+for+Years.+Here%27s+the+Catch+for+NVDA+Stock.)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：42/100；审核状态：needs_review
- 发布者：24/7 Wall St.
- 摘要：该候选涉及待确认金融场景，被识别为商业合作，成熟度暂定M2。当前判断依据24/7 Wall St.公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi2wFBVV95cUxOWVRIUWpWMFZhblhvRFZOVFY3SGxrWkhzVm5DQXRsWmhUZGdqQXN1VDdNMmQwWUtzYnRNTXdiOXZZZWlibjduX0pxZnVaWUZWU1lsZURkcS1rVDNQSjJNT2pic3RsdVFTUExZZC1kTTVQQzB6U3RXZU5sM1dlSVBwZ0RMXzR6VmlJck0yd3AzOWVzUS1yNG51YkNac3Z2SkozdDlSa0IxcnFLbmlGU3RkcjVsd3RQSEMzZ3NFSko5VklzWWFvQWRMcllYU281V0dnd28zVVd1dEREeE0?oc=5

### 73. Technology Org 未公开名称AI产品

- 来源标题：Robbyant Closes RMB 6 Billion Series A to Scale Its Embodied AI Models
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Robbyant+Closes+RMB+6+Billion+Series+A+to+Scale+Its+Embodied+AI+Models)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：42/100；审核状态：needs_review
- 发布者：Technology Org
- 摘要：该候选涉及待确认金融场景，被识别为规模化应用，成熟度暂定M5。当前判断依据Technology Org公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMirgFBVV95cUxNMVdJVWNac1JOQmkzRGs4YXBUcmUyZzI1NkJXLXYydWFTNXJ2aHRJVmJZalVpSDZfbHJna01sZGpDbGhvRU1GcGFtbEFNNTBXQVJJbjVHZjJyUEJhVE5wbnFsdFhSUjF6ZmlvRDg5ZXQ1RjI4MEF2d0VPOE50bnVDTFpadUxGQ3lFWHhpZU9GZkZKaEtZOXZtQ1UxNWxEYWFmWDV0N3BISXBDc0g0S0E?oc=5

### 74. Yahoo Finance 未公开名称AI产品

- 来源标题：OpenAI Reportedly Weighs ‘Full Vertical Integration’ As AI Reshapes Silicon and Data Centers
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：TO B。公开标题或摘要出现机构侧信号（integration），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=OpenAI+Reportedly+Weighs+%E2%80%98Full+Vertical+Integration%E2%80%99+As+AI+Reshapes+Silicon+and+Data+Centers)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：42/100；审核状态：needs_review
- 发布者：Yahoo Finance
- 摘要：该候选涉及待确认金融场景，被识别为客户部署，成熟度暂定M3。当前判断依据Yahoo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMipAFBVV95cUxNLThRZ0NoZndwdXdtNWJESmMzTlg2cnJDa2d2SnhGNmI2RVZ3ald1YnRldzdNdkxLa3lvODNwQ005NnMwZldpRlJaZ0wzUklzLTlaV0dycldLUUQ2ZTY0TTAtbWc5Q1ZlQnFZTU15SGZEV0RsTm1HZXV1M1BMTkNvdF82bmNYVU9hYWFhZ1JUcG9GdXpFbG8tR1F5VGE0akpFbDQ2bw?oc=5

### 75. dev.ua 未公开名称AI产品

- 来源标题：OpenAI's top manager believes that AI will replace salespeople who are the first to call customers
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=OpenAI%27s+top+manager+believes+that+AI+will+replace+salespeople+who+are+the+first+to+call+customers)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：42/100；审核状态：needs_review
- 发布者：dev.ua
- 摘要：该候选涉及待确认金融场景，被识别为商业合作，成熟度暂定M2。当前判断依据dev.ua公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiaEFVX3lxTE1vYXRLaEpwUU0zYjFrbkpPVTZ1aHluZld1b2JRVXduU1gwZWVIT1hiQU1mdHg0TnlXN2IwZ2hSTDZnaEVVRzdqN21ldWRJOHV6ck9hM3hGTTdzRkR0T2pua25JMHNsMG1D?oc=5

### 76. Business Insider 未公开名称AI产品

- 来源标题：Elon Musk says Tesla signed a 'long-term' AI agreement with Anthropic after a brief dispute
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Elon+Musk+says+Tesla+signed+a+%27long-term%27+AI+agreement+with+Anthropic+after+a+brief+dispute)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：42/100；审核状态：needs_review
- 发布者：Business Insider
- 摘要：该候选涉及待确认金融场景，被识别为商业合作，成熟度暂定M2。当前判断依据Business Insider公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMipwFBVV95cUxQekFZOGpTVlFYaUx2VDJ2QVJIclRrLUEtM1h3bGlsUFdULTRpXzVvaThDUGYzZFVZaGpTeWFXb081cjA2SWRtTXNCTjJkRGZ6a3dzeU5kV0h0ZlpjNjdGaDBHUVlfaklfVHVLaFI5X19DUFFyeENGWDAzSGpyeGkzLWd5S2FsQVZJWExEck1YeDlkZ1owYnd6YXY3dUlBcDVxaFppMVV2SQ?oc=5

### 77. Yahoo Finance 未公开名称AI产品

- 来源标题：Google Could Match Nvidia's AI Chip Production in 2027
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Google+Could+Match+Nvidia%27s+AI+Chip+Production+in+2027)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：42/100；审核状态：needs_review
- 发布者：Yahoo Finance
- 摘要：该候选涉及待确认金融场景，被识别为客户部署，成熟度暂定M3。当前判断依据Yahoo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMimAFBVV95cUxQbUV5aGJ4aGJaZXZxcFZ4VmR5eTE1U1BCaTV6Mm10VUlUZ1dQSzVmSjQ4ZUNvZnZXd1U1WUZLTDNBUGI0SmU4RzNCMkdLUmJuLTlBRlZFOGItd0NQWEd0T2g1N2o5dHNvWEw4YVgxclZLeGU4OVliR2xLcWJYeWpwV3BGMG5QM19sLVBBd0hQT0ZRRWRmUjlyVw?oc=5 · https://news.google.com/rss/articles/CBMisgFBVV95cUxOR1Q5ZTdfZUczWDhsN3dLN2R0MFlub1VYZS1UZ0ZPc2taaUJ5UW50dHRscW9RQ1oyNGRqYTZOZDhjS2ZLQ0oxc0ktNVBXSG9Wd0ZPWE50d1g3OHBqaWFjeVVxdFZCM2xoSVJTYmtfY0hoZWt6WUxVN3lZVjNxdDA1TFRROTNkUnJNMjZrQklIdTNjeXJNMWk3WHRSaDZkSjFEU25YY2tNVEFqSktJOExFXzBn?oc=5 · https://news.google.com/rss/articles/CBMiugFBVV95cUxOeTExRzhrRzc1aXlhQ201b0xhbldOMW1ubFlONWRiWkI5ekNDTEhtbEp2Qm14c0lRdGZyUllZeWxQQjJUWXp2X2RKbDd5QUp1R2RRaERFZEctV2oxVklrZnBEbDVsSUw2UTlBaENWbnBzRGhEbExHVDZmMXViMlFpcER1ZVBFWGQwZDhiejYxLWdCRy1DakZKQzZHQXl4V1l3THdscFRoSmFwdFJqTkpVZHpGblh5bUVpOVE?oc=5 · https://news.google.com/rss/articles/CBMiuAFBVV95cUxQNHl5SUZoMFZNWFhtQVZ5T2FVbkRUTnV3SFNvRXQ1UzVhZkN4dUFkTWdxamtvTXpkSUtRbEFsU2tibi04WlVtV256dGw2cU1VaEZTOWJjRmhiSDI4QktBUGExYVZiYTJNYXVvc19JVkJtb2h5U2t4WkRrU3AxeUdpUnd2Q1JybkdJYUR2SGIzU0FYQmtfRjcyS2h2TXRVYWtoSTV4aWtvY3pINnNvYnVyb1NuNEJ4MVBi?oc=5 · https://news.google.com/rss/articles/CBMiggNBVV95cUxNck80N1ktVlN1SWFDenlITnpsMFBIUVpXTHZqRWZBR3NmV2I4SXIwcXpKS3N2V21MbEJGcHBvdG1ObXBCbmRqRVY2MEtKWlZSWFZ1QmsxVnhtaXUtT2l6eTFvcy1DYzdESGFhSE5LcldYR3ZSUE1PbzdoRS1XdjZDNmJqaktUX3hFTnhreTZOcUgtQUNVMGhFd1pXX1V2SUg3d09FdW5RQUpCZS1YeXV1b3hRZFhYRlhEWUdiZDBPYm5aelVKRm8xek9yWE5FZTk2cHNZZHNZNXRpUU81UzZBemRFVS1CZERRRnlKVDBvN3VIMTVqNk55VmExUHA5bXN3QUlWb0xuMm1jWldOd043YTZDXzhqM1BSWGxtcTNxR2tlLWtkd2V6RFY4c0dWTXhqYmJvTHhPSVMyZlh6VnJQdGFQQXdPSFRiTXJwYXVGdEtsRG12NEJZa3IwUWhwQ29STnV4NmZqM2t3Z1c5amh1dTI4T0JqaDdwZXdqTGxNOEtpUdIBhwNBVV95cUxQNnBMM284di0xMEtqVVVZa0tkdnVySDZjdkFLa0xwc2hhZEhyMS0xTm9qbUt1d2xONGJEYnNJWnQzNFZQTVhVcGF3N3pCdjh6X0JmdGFRLU8wVEdBZ3JUZWlyT1pERFNDRkdvUWV0eVd6RjNydTdQLU5lVVZScm1QSDZMa1hFc3pvUWdBRVF0LW5ENVBDRW10RHlGaUwtOHJrRnBOcFhwV3dTLVdjT3M1dEpQWlhYbkZMYnFhejAwMmlhaWpIUV83MzhCMV9yRm80aVozeEJGdlUtMGFMUktqS1FaRWdQTXk2WHVWU1U1SXVqMkNwZ01sWE52WVZtSUFIMzZZNERVOG13ZmxRNEl3SElsMUJsV0hib1lVZU5wUm1fdlFCTVdjZEJZSlBFUEpJYUQ1MGwwamo1cXNpcUVpM254ZnQ1T3R5ajRCUWNfMko2UklYYlhRcUFuYWlvQW9OdmQwRE1ZYXdzVVJwZTkzLU05em9lRGU5aWJiVnFWTW80ejlZQk00?oc=5

### 78. qz.com 未公开名称AI产品

- 来源标题：How Alexandr Wang rose from Scale AI founder to Meta chief AI officer
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=How+Alexandr+Wang+rose+from+Scale+AI+founder+to+Meta+chief+AI+officer)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：42/100；审核状态：needs_review
- 发布者：qz.com
- 摘要：该候选涉及待确认金融场景，被识别为规模化应用，成熟度暂定M5。当前判断依据qz.com公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMijAFBVV95cUxObEI1b0hwNmFTSHBTN1ZIeEhmcW5Td1hKd1ppSjNZak9qd3YzaF9fdHRpVzJQU1BzVVhpZDF5WElWU3BYeFdEY01YcjNBdXdwenZaUlpnNUkxZEltVk41Q2o1TGYyTHN2Y1JiY20wRm12SmNxRlFvSXp0NldQdzRJSG9JeWFmRWdjOHo2SQ?oc=5

### 79. BigGo Finance 未公开名称AI产品

- 来源标题：Rapid7 Shares Jump 5% to 52-Week High as Nvidia AI Security Partnership Draws Buyers
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：TO B。公开标题或摘要出现机构侧信号（integration），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Rapid7+Shares+Jump+5%25+to+52-Week+High+as+Nvidia+AI+Security+Partnership+Draws+Buyers)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：42/100；审核状态：needs_review
- 发布者：BigGo Finance
- 摘要：该候选涉及待确认金融场景，被识别为商业合作，成熟度暂定M2。当前判断依据BigGo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMidkFVX3lxTE1aNEFFZl9kNEVodl83M0gxeDBvWUtucTNVYmxoNlBkLXhwaFRtQnM0ODJ4X1VxaUl3LW8yVVo4LTNnUFh1NnFpeVNwdzdqdXBpZ25WcE01YVMxUS1RNFI4UUdpbUlVcFRwQXRRZkNyYVhKVFZMWXc?oc=5 · https://news.google.com/rss/articles/CBMiowFBVV95cUxNR2tLaUx6TGI2TUg5akJqNUpBV0N1cTVwZlBnb1o2SldiUV9kV2d4TTNsbXowek1PMld0Q1JUVFFYNTlJdm9fZ05XMG15dlVFS3pnU3ZjX3RPYTNpZjRpT3o4RWJJTEVOTFJvX3V4WWFuSUoyTHdFY0lJUllQSXE2Y3BuNTU5cVZ0Zmk1N0RaQU5xM2FucVdTOTRTZXgtV0JrTVZV?oc=5

### 80. Amazon.com Inc. stock: Company Ergo AI model

- 来源标题：Amazon.com Inc. stock: Company introduces Ergo AI model
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Amazon.com+Inc.+stock%3A+Company+Ergo+AI+model%22+Amazon.com+Inc.+stock%3A+Company)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：AD HOC NEWS
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据AD HOC NEWS公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMitwFBVV95cUxPYnlvbHFYUU5OaUhVM19qREhFN1JBcjM2N29YZXN3WFVRZE05WWJ5UnhqNVdwSWlGSk9MUzRRVzNYQmNoZExidWZ5OVd2WlBsXy1LYzBrWG9HUG1QeHdLOFNYX212YWxsR09XNndOaEhGeFlmejBFN2tUOGswSjVPNjM2ZUhtZU5IaEV2aWREVGstUTNFd2RQNGNaUkp6MkF0WWpqQWp6Y2RWTVhKX2l5NlFQNWNpa1U?oc=5

### 81. IBM FutureNow Centre

- 来源标题：IBM Launches FutureNow Centre to Boost AI in Vizag
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22IBM+FutureNow+Centre%22+IBM)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：Yo Vizag
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据Yo Vizag公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMigAFBVV95cUxOTFB1cENqN1Izcm5yMmZWNHVKNXplLWNvZldHd2tvQUp2R0RFN0JkVkpVc3JJWmlTUjNmRExfWUd4VHBQSFA4Vi1TaUQ1VWlycU9VQUoxWUROX000ZXA2Z2RnQVF5YTBqQTJ1dXVjeGtQaDZXWHdIUlhBaS0wVUY0RQ?oc=5

### 82. Quiver Quantitative 未公开名称AI产品

- 来源标题：Snowflake gains as investors continue to reward stronger growth outlook and AI partnership momentum
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Snowflake+gains+as+investors+continue+to+reward+stronger+growth+outlook+and+AI+partnership+momentum)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：42/100；审核状态：needs_review
- 发布者：Quiver Quantitative
- 摘要：该候选涉及待确认金融场景，被识别为商业合作，成熟度暂定M2。当前判断依据Quiver Quantitative公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMizAFBVV95cUxQTnp1XzRvNmMyT2ZSWlhBeXd5YUEyUTZaaHhEY3hqUkFSS1FOTFJ2U1BWOFJ5N2FUQWVGU2tWWUFseTBRMjhXNlZpbmctYzdlRGtVaEVNT2dwLUJieUxPaVY1NEJNV3Q4ZnpGUlNyMDNoV19GU0RZZFdOajB6LWhEaVZ6VHRoRFdKNjFKRDJiRWZpM21oQi1FaGJJd0p1SFZUU1lVSVJqdmZjMVg5ZU9Zb05KT0JkY1pKRnNXYXpVbndYc0xRRnU0ZWo4RG4?oc=5

### 83. Alibaba Qwen Image 3.5

- 来源标题：Alibaba releases Qwen Image 3.5, an AI that creates and edits images
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Alibaba+Qwen+Image+3.5%22+Alibaba)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：Pasquale Pillitteri
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据Pasquale Pillitteri公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMihwFBVV95cUxQV3ktN1R1QjFHOUtScXFjV2JDQU9OOE9Wb21rVUlYTS01bER0UFIwSDRqMEdzRUMtSTlaRzBhaTRiVkNfRVpRbEF4NUtzZVROeHd2N3lXdHVHUWdrcUNTemFVZlBac1N6bk1rTjlVUVdPRk1FOFFVVUpQaXVVSU5XTmRFMXA3TGM?oc=5 · https://news.google.com/rss/articles/CBMiswFBVV95cUxOaGtpbDI5TGNIUnVLcDhVOHBQdUxYVkFTOVBLNTVjc2JrbmVmTmFuSi1EUWV6X056MXNJdFMwQ0lMSlhUT3VwQ3VkNW00ZFBsb29Ec1oweTBpOEJvUVlQVmNxbnZtd3dvNmhCV3p3U2M2VlhZcWttUXhMSGd2emFkRkNaUFc2cExnNGRJUUVCaG1VYWo3SmZ0MWlOZzVBWGt0cTFXV19KWk5hQUJ0NkZROVFuaw?oc=5 · https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBaM0RyTHRqeFhNa2VPQWxxZFZ5LWFLMDN1Q1ZNMkpuSUVfMWxpU1JNQThGRE15Y1BKSk5Bdm5JYnM1WVRMYmRjdkpqSjJtMEUtX3N1YTl0aHRraTh0WUdSTHQ2Z3JKNW8?oc=5 · https://news.google.com/rss/articles/CBMiqAFBVV95cUxOeTdlZHF0cVlsdGJ5V3JRdWVTaVFlTDE4c3ZJY0NXY3FaMk5IcWduNnV4TUFhMWlYRTFRRFc2UmgzNmNGRURFSHpEVmI3bUhTeE9xTFcya0VINnlsSDFuVDJqc0xYSmJBeWNCaHJmSHpSc1V4NGIzbDQtT3RDWmJQV2JhbHBXalFfTTlUdnJRcXlnWjhUU2UwcUdxdS0xMVhJWGV3eHJyYkQ?oc=5

### 84. ByteDance SeedWorld

- 来源标题：ByteDance launches SeedWorld to build AI worlds with separate controls for motion and events
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22ByteDance+SeedWorld%22+ByteDance)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：Superpower Daily
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据Superpower Daily公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMixAFBVV95cUxQTG9VSUJOQkw5emdnOTJFNG5lME5lbzhEVjNzRHVpVkRhV01sUmw4Z2hGajVhZEU2eFV1WkcxTjItTGRQNlJacVlMbDJSXzR6NjZ3Wk1QNVJXb2VYTHk2Uk5mYXNVRkpQTmZSNHlWRFhSajFlampyY29aMnJydEtiQkt2TWszQmFXZWhnQjZhVWxEWVh6eFRqdk0yYnVLQW9XYnZCcmx6RVRrS2lJZ1JOcGp6NWVNemhocjBmSUdPdm4weHVp?oc=5

### 85. PEI Private Equity 未公开名称AI产品

- 来源标题：Scale, AI and recession resilience: What draws PE to franchises
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Scale%2C+AI+and+recession+resilience%3A+What+draws+PE+to+franchises)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：42/100；审核状态：needs_review
- 发布者：PEI Private Equity
- 摘要：该候选涉及待确认金融场景，被识别为规模化应用，成熟度暂定M5。当前判断依据PEI Private Equity公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiqAFBVV95cUxPTHgtMkNMel95TjBiaUxJOUo3TkRwMm5XT18xRG01ZTlzMmRnNUxrdlE2ckJNZGo1a2N1M1VwOGNSQkVkVFFYcHRIYnA4ZnRXT2VicUltdmhxWVdPaXctX19VOWo2MVNVS3NVMHR2WjdLTU1kZURreVZiNnpzZWxyOHRZRU1rUWZsZzVIaXYtcmJIWkVmVmN1WkhJTkpMVDNXRHlIaXcwcV8?oc=5

### 86. GuruFocus 未公开名称AI产品

- 来源标题：GOOGL Eyes Nvidia-Scale AI Chip Output in 2027
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=GOOGL+Eyes+Nvidia-Scale+AI+Chip+Output+in+2027)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：42/100；审核状态：needs_review
- 发布者：GuruFocus
- 摘要：该候选涉及待确认金融场景，被识别为规模化应用，成熟度暂定M5。当前判断依据GuruFocus公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMijAFBVV95cUxOclFuTGl4ZEo3LThtaVMtZl9zWDRuUGpqOUtVYm5pRWdlWFJEQkJHeWJDTmJwbXFCQ0F1NjdJZDE4RzMtcVB2a2FpLXk2REgydjd0cVpvdFZwNVJYUEJyU3BLOU5CNGhTSWFzWEt4WkVkM3JMZ0s3a3FsTHI1eWVrZy03MFB2QUpzTnh5cA?oc=5

### 87. Ukrainian designer Redly service for editing application screens via agents

- 来源标题：Ukrainian designer launches Redly service for editing application screens via agents: just circle and AI will change it in the code
- 产品名称状态：明确产品名
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Ukrainian+designer+Redly+service+for+editing+application+screens+via+agents%22+Ukrainian+designer)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：dev.ua
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据dev.ua公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMixAFBVV95cUxQOFhwMFBiZndRaHdVUFVSTGE5MmtVRUhxYlVzWUdHcU1ITDlqamlpQXJCa0J5RHNxVFlMVlJLWjhod2VPdTB6amNnM3lyNHdLeVdOZVVkaC00N25xckZhU21ScGVmMmdoclVNZ2dlVmlwOWo5VzVKS3lWZC1qRFQ5cDlTTk5PN1lkeGVXR3JSUXpJS3l3UnFtQ3F1R1ZrcXo0djkteXU4NnE5YmcwdzB1TlBCODlSTmxrWVhkRWEtTzcwd2sz?oc=5

### 88. Tomorrow, Today Interview

- 来源标题：Tomorrow, Today Releases Interview With Destro AI Founder Manthan Pawar on Human-Robot Teams in Warehouses
- 产品名称状态：明确产品名
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Tomorrow%2C+Today+Interview%22+Tomorrow%2C+Today)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：The Clarion-Ledger
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据The Clarion-Ledger公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi9gFBVV95cUxQTEExX1hmM3BPSkJKc1pUSHlENzVOM3gwVmZnNklmcTU4eE5RNzRpUGVjZEMxejBndGlTZkdla1ZHZzhkYi1ScWpSdXVOX0JURjdyS0dtZ1BUY3Z6TUZYUHlsRTBlcm5GM24zOThJYmdmVGR4OV9vQVFzekpMQXROUlp0cHJfeUtpM2pwMnF0LXhkMlJNbFAwN0lHTTg5LUM4bkUyNDNCRjFGczNtUk1kcmhMUEYxdmhxb3VZRTdqelJ5cXhLYUo1QkJ3UmJ3UUJkU2g5QWFKUjlKYWNfX1hKTnJtejk2d1FnY2xZcFlzdi1PTE9NMVE?oc=5

### 89. Business Insider 未公开名称AI产品

- 来源标题：Grayscale AI Compute ETF (GCPU) ETF Price and Holdings
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Grayscale+AI+Compute+ETF+%28GCPU%29+ETF+Price+and+Holdings)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：42/100；审核状态：needs_review
- 发布者：Business Insider
- 摘要：该候选涉及金融科技，被识别为规模化应用，成熟度暂定M5。当前判断依据Business Insider公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiigFBVV95cUxOWWRNRGk5YXE1RU1wUUtpX2trZDFzb2NtVXFPTUx0elhWenBmd2hidG1LWkZtRWdxSy1TWlBJSlVYZWRmNWczclBJT2xnTEVzWXQ5dFI4cDd4bTg0V3dGUG5fVGd0NEUxWmVKblRqTUNKUkJlTXJ0N2JjbHk0NE9LeTFtSlh3MFFMSkE?oc=5 · https://news.google.com/rss/articles/CBMilgFBVV95cUxQc2YtTy1mcHZXT3dldXZBY2QtUDRUNkp3LXhmdTlOZGM5cVU5eXRnR1JtaEs3dWF4dW42NmdBTEZ4dzRSZnFoWEozQ1Y4RGx0V0xta1hEbzlVSExtRTFzaDRkcm1MMk55ekVKTHlnWWoyNVplUlBLMGFlQi1VYldydXlSQk52SHluc0h2WlRrYUJHbkdRT3c?oc=5

### 90. Banco Santander 未公开名称AI产品

- 来源标题：Santander lanza una herramienta digital para valorar un coche de forma inmediata y gratuita
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Santander+lanza+una+herramienta+digital+para+valorar+un+coche+de+forma+inmediata+y+gratuita)
- 官方地址：[https://www.santander.com/](https://www.santander.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：40/100；审核状态：needs_review
- 发布者：Banco Santander
- 摘要：该候选涉及金融机构，被识别为产品发布，成熟度暂定M3。当前判断依据Banco Santander公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融机构中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi-AFBVV95cUxPR19fWi1xUHQwYmVVQjFuVUJIeWZBLTdWU013ZVJISTgwNm1nRjVuOGdEbWxwOTZkSHh3c0wzektkWnE0bmo5dVpTUUFqa3hUZGpObGxUTnNNZnRseXEwanVGTFdaWUtCbG9pd2t0UmtnenhseDVKNWxMSXlfdVc3T25qNUNqZlcyU3dVLTN6ZllEQ19Vb09zT0pUMWw4R0x1RTRhazBweHQ3akF0ZXFFcHVwTFIwWUU2UzJ4eGNCWGwwbjM0RFMyczFRZ3JvLVowTm9ZOU10SWpXczB1dlFXem55aUtnemlkQS1tMVRUTlUzQ01NQTdJVA?oc=5

### 91. FourWeekMBA 未公开名称AI产品

- 来源标题：Robinhood (HOOD) Makes $200 per Customer; Stock Near $72
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Robinhood+%28HOOD%29+Makes+%24200+per+Customer%3B+Stock+Near+%2472)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：40/100；审核状态：needs_review
- 发布者：FourWeekMBA
- 摘要：该候选涉及金融机构，被识别为商业合作，成熟度暂定M2。当前判断依据FourWeekMBA公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融机构中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMigwFBVV95cUxNT3ZwNlhkaTNvOEItM3NQUnMwb0hlZXUzX2NxQmhSMmtkb1Z6cFlxMjdzZGttYkI4VVBtZW5YVnpTVmJaUEJqVThvQ2pUeXlMYXlTVzY0ZGxvbFNOR28ycE5mSF9CRWd6UUxQS05fWmNVNFdpLTJWX1JVYnBmcWFZQlhlWQ?oc=5

### 92. FourWeekMBA 未公开名称AI产品

- 来源标题：JPMorgan (JPM) Paid $342 for Its Own Stock; Now Near $311
- 产品名称状态：名称未公开
- 产品分类：其他金融场景、金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=JPMorgan+%28JPM%29+Paid+%24342+for+Its+Own+Stock%3B+Now+Near+%24311)
- 官方地址：[https://www.jpmorgan.com/](https://www.jpmorgan.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：40/100；审核状态：needs_review
- 发布者：FourWeekMBA
- 摘要：该候选涉及金融机构，被识别为商业合作，成熟度暂定M2。当前判断依据FourWeekMBA公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融机构中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMijgFBVV95cUxQUzZOTkMyZEltVFFZem1IWExwNmJGZF93VllPWUtuQzBSWk90d2IxMWU1VXg4WDJqQ0p6ejNscFJNTEVBWjh4aG5NNXFQU2NyTjkwcDdudzNBRldkOE10UlVFdmR1WHFCZDJRMHowenFtdUl6UkdaR0NEdGYxVERaaHhuYnAzT0E3SXhsNDlR?oc=5 · https://news.google.com/rss/articles/CBMilAFBVV95cUxQNERhMVJEdGdZYjZ1WWFVTlh4UzZMV2kydG80UF9YOHhaVG9oM1BFSmhIWFB5aFk2RTMzd2ppaGFsVlhSdFVvbS1JTkFFbHRKTm9kMFFFbkxMM1V6RnRtendGSHprVF9MNzhSb2ZtOEhXZC04d1VnZkpLZjRSOUtVSE9HUW5FSENmb1hRVEhOTEQ4M2Iw?oc=5

### 93. International Business Times Australia 未公开名称AI产品

- 来源标题：Amazon Stock Pauses Near $274 After Beating Nasdaq in 2026 as $12.6 Billion Price-Fixing Trial Approaches
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Amazon+Stock+Pauses+Near+%24274+After+Beating+Nasdaq+in+2026+as+%2412.6+Billion+Price-Fixing+Trial+Approaches)
- 官方地址：[https://www.nasdaq.com/](https://www.nasdaq.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / pilot
- 相关度：40/100；审核状态：needs_review
- 发布者：International Business Times Australia
- 摘要：该候选涉及金融机构，被识别为试点，成熟度暂定M2。当前判断依据International Business Times Australia公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融机构中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiiwFBVV95cUxNcEVoVlhqUjJZTTRvR2M2dm9BcHo3Sm5oVV92RWc0LUdlSmFGZk9nSGg2SUUyM0dIX01KOVBHREI4TWI3dlh2YmdCZERsb3JCaS1CLXh6RlM5cGhINmE1d01jY0dKcGdhU0lLc1BjRUlaRmhrNmZwLTZab19OdWxPZUkyQzdudXVfZGFn?oc=5

### 94. BigGo Finance 未公开名称AI产品

- 来源标题：Nasdaq Finalizes Tokenized Stock Platform Latitude ATS, Set to Launch in Q2 2027 with BNY and Kraken
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Nasdaq+Finalizes+Tokenized+Stock+Platform+Latitude+ATS%2C+Set+to+Launch+in+Q2+2027+with+BNY+and+Kraken)
- 官方地址：[https://www.nasdaq.com/](https://www.nasdaq.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：40/100；审核状态：needs_review
- 发布者：BigGo Finance
- 摘要：该候选涉及金融机构，被识别为产品发布，成熟度暂定M3。当前判断依据BigGo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融机构中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMidkFVX3lxTE5UYUt0RVFoUWZ2T1ZkTDBIX3lScHNHWThvSHVTdVVTS19zb193cTJCcWNIU2tWbzUzTjBHRmNpYmVudFp2MEtSYnlsUkJkWmRmUEtzbnRjUk1KRk1KUUczOG9LWTBWZHVpMXF6czZZSzFXSThTNVE?oc=5

### 95. XRP Liquidity Crisis Theory: Macro Analyst Explains How Banks Could 未公开名称AI产品

- 来源标题：XRP Liquidity Crisis Theory: Macro Analyst Explains How Banks Could Adopt XRP
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=XRP+Liquidity+Crisis+Theory%3A+Macro+Analyst+Explains+How+Banks+Could+Adopt+XRP)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：40/100；审核状态：needs_review
- 发布者：TradingView
- 摘要：该候选涉及银行业务，被识别为客户部署，成熟度暂定M3。当前判断依据TradingView公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi0gFBVV95cUxQTmpyYjQ4aUdNX3JObm8xRWRtQlhFbGhfQVZoMjlpR2ltVS1qaGtyVFBQYjl2RnVhaU5zaFFaWTJOMVdQNW1STDB3NWtHWVY1eV85XzB1b3hKT190NlR2NG50Zzl0MzIydGZSYnlzQTIyaVgwZHBfV3JqWVJoV3dJWnYydVl0dkZid25RRGRzSzVMMTlLREFOLXN6T2JLZTBEaWVzeGdMM2ZKbm1RRTRTRXkzWDVFcF9xNUhvZk04bmNURTJJLWxUeTVrajZhRVpDbHc?oc=5

### 96. 3万亿级参数模型 ：重新定义AI在复杂场景中的应用边界

- 来源标题：3万亿级参数模型发布：重新定义AI在复杂场景中的应用边界
- 产品名称状态：描述性名称
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%223%E4%B8%87%E4%BA%BF%E7%BA%A7%E5%8F%82%E6%95%B0%E6%A8%A1%E5%9E%8B+%EF%BC%9A%E9%87%8D%E6%96%B0%E5%AE%9A%E4%B9%89AI%E5%9C%A8%E5%A4%8D%E6%9D%82%E5%9C%BA%E6%99%AF%E4%B8%AD%E7%9A%84%E5%BA%94%E7%94%A8%E8%BE%B9%E7%95%8C%22+3%E4%B8%87%E4%BA%BF%E7%BA%A7%E5%8F%82%E6%95%B0%E6%A8%A1%E5%9E%8B)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：Baidu AI Cloud
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据Baidu AI Cloud公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiW0FVX3lxTE1SZU1NNjRVQkxlaFVEaU5LSFh0NTFtQ1BVbU1qWXRBT0t6ejh3ZVYyeVJ1VjhJd3lCdE1SMWFQYktIWHBLQlByVlBZSFVORm9CR3dkYk5menJOVEU?oc=5

### 97. Baidu AI Cloud 未公开名称AI产品

- 来源标题：国产AI新突破：新一代开源模型发布，场景交付成核心战略
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%E5%9B%BD%E4%BA%A7AI%E6%96%B0%E7%AA%81%E7%A0%B4%EF%BC%9A%E6%96%B0%E4%B8%80%E4%BB%A3%E5%BC%80%E6%BA%90%E6%A8%A1%E5%9E%8B%E5%8F%91%E5%B8%83%EF%BC%8C%E5%9C%BA%E6%99%AF%E4%BA%A4%E4%BB%98%E6%88%90%E6%A0%B8%E5%BF%83%E6%88%98%E7%95%A5)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：Baidu AI Cloud
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据Baidu AI Cloud公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiW0FVX3lxTE9RY2FMTEY2RUdEcGhzUlJOeWh1eU5MWG5lYzUzUk5teTR6X1RGM2d5ZzYwTXVEQ2VPTWdhbm9iOW1obTVkSUhYcnFaRW11QXJRaC1DUWhmRjJfY1k?oc=5

### 98. The Block 未公开名称AI产品

- 来源标题：New York regulator aligns stablecoin rules with GENIUS Act ahead of January rollout
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=New+York+regulator+aligns+stablecoin+rules+with+GENIUS+Act+ahead+of+January+rollout)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：22/100；审核状态：needs_review
- 发布者：The Block
- 摘要：该候选涉及金融科技，被识别为规模化应用，成熟度暂定M5。当前判断依据The Block公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi2AFBVV95cUxNbHBCQlo0TG0zTEFiYUlmNUZqOW1nZWo0N0oxYlBCQzZOMHhzelJocFNCNG1rdDdGTTBGeGlLMGdlN2ctZmMxTXZzdFdGNUQzWU1tY0d3dWluWWtFdmZ6ZkF2aG5JNWdPNkJURTBXZWhOZWtjRHkzRjBqVzZiX1g3N0RUMmhjbW42R3JudGhRZFp0bzN1VHZjM3dEUG1yMTNEQWY0dDdzYlZIX2JuY09XZWZjNWJ4aGxaaEZ0UncyOHRMQlgxd2x2TFdidHBRMFIzRFYtaFRsbXg?oc=5

### 99. Briefs Finance 未公开名称AI产品

- 来源标题：Bittensor Halts Block Production After Large TAO Transfers
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Bittensor+Halts+Block+Production+After+Large+TAO+Transfers)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：22/100；审核状态：needs_review
- 发布者：Briefs Finance
- 摘要：该候选涉及金融科技，被识别为客户部署，成熟度暂定M3。当前判断依据Briefs Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMijwFBVV95cUxNWlpxM2dBRElWbUJIaTY0bDRiTHoxVklwSE8yZ19jYkZXUjB3RmhFVnVLSWQxa3V1Yk40cUkzQVd4M2pJNW1wbHRzUmdoZ2VQRXBGZlBaTDVQMjFlTFNJSjZ6MHBDVXQ3YmNDYmxXeXBBSmhSMVBhVS12SUV0ZUtQRFNNbWJkNjJVSW5jOWZGNA?oc=5

### 100. Pharos post-quantum devnet spanning transactions

- 来源标题：Pharos launches post-quantum devnet spanning transactions, consensus and networking
- 产品名称状态：描述性名称
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Pharos+post-quantum+devnet+spanning+transactions%22+Pharos)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：The Block
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据The Block公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMixwFBVV95cUxPblRNOFdTbG80THpFTVJ3Z0ZobjVmYURhRDgwZjlEZmNudWJ2UG04MG44ZXl1TlJpcWRuSEN2SVZzM1NFaEVweVJLUEZ5OWlSZTRNMldjaVFqTnpyd2lONXcta01RakpycEtRazNucW52TERwWTgydmZHcC1MaXhMbXZ4amRsaHczd19VZ1RqaldhLW5pZlhSTmFsUWdrOGltXzl3enhCSmhZenZyUE5ZcmVKODZQME9wTHd3bHpTM3ptUGw0c2dJ?oc=5

### 101. PSEB Board Exam 2027: Punjab Board class VIII

- 来源标题：PSEB 12th Date Sheet 2027 Released! Know subject-wise Punjab Board Science, Arts & Commerce exam dates
- 产品名称状态：明确产品名
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22PSEB+Board+Exam+2027%3A+Punjab+Board+class+VIII%22+PSEB+Board+Exam+2027%3A+Punjab+Board)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：Education Times
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据Education Times公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi8wFBVV95cUxQNGNDOU82RVBtRmczSTlXdmdpd3JOcHJnYkRkYno1dWJUcGgzakh1TjVXMUJ3ZnRKUkVOQXVZWkhSLVhRV3RKVVFmbW9NV1RJZkdNMnFCemFFOWVMaWgyb3pFY3l1eXc2bVVhVy1OLXBFRmo4YWNTRDRJbldBcmlWNWZkOEc3ZjVnMlI5QmNTbnYtUFF4YzBJck9VZjg2SjhRSTJaUnp1TWRUXzFfcXlYVGdZQXZQQkExVG9vLWFaQWNia2xKOE9vNWNxSThlRThUbFNNT3JhdloyQzhfQWR5ODAyRTFfT2M5OVhEMjZwS0Y2OXfSAfgBQVVfeXFMTzhrUTV3Q0ItSEgxTklQZWRVS2hWanRQWmJCQS1EenZWNFR5a004TzVOTzZxVlFaTk1ldjRPdHBPUTVBU3NtbzBNU0FKNXhhZXM0ck85b1FHWUlWa210Zl9IdHNSRzJVMnFJbHRqVkFab0RxRG9ucGZ6NmRIVHdpSWFYd3VGSE1JQ2hWbWhvZ3psSTVnZlNrRXFIa1VqTWRYV0gyakhESXNnTjI5ZnF5LWhZTnBEWS1WbTdpNk9mS2ctWGR3bU1VOHMtbDRBT3pLZzEwMXZCVmNGUzhyTWhXWHZyT3hYelNKVF9ORHVwcXYxNnRsUHlWM1M?oc=5 · https://news.google.com/rss/articles/CBMi7AFBVV95cUxOY1ZRbjd3LXgyekpZcllHdzZSenF5OFVMUGR5VEpIRDdHV1dPd1NNWDZEbmFtd2RKRGV0RnBZQlRKN21aSVdOZHRiaHN1U3dwZUQxd1F6VkJIeGY3cGZFbGFjelpLUzVrcXhvcUxqYVMwc1hvYWd2LWZNT2hHQmh4QXhGVmlNMDRrSVVNa0F3YkhBZ1k3dFJrcWo2UVV1NWdPWnNqaFVpWnFQd293SlNfb2hRZUVnVWF6NzdfTXFlWGRWc212MnFBMk1WRTdmMXZ0a3JpTEZwUmlNVklTY0FQTUV6Wm1YTWY4THBRQdIB8gFBVV95cUxPemwxNEhrOUYwR2JOMlVVU3pPaUpHTVhLT3drcXd4bExSR1BZZFR3QlNfNlVCdUZZVkhsZ3MwVE5WbnB2VEVLeXE3NHlhQy14NFhZR0I2ZjRUelVOSlZxd1J3MlhDTldWdlh5U0EtYTQ4ay01V2FCVFJEcVpTd055OVhTazBmNmI2QW1PVkpQV095WGZVVUdnSkhPNEpVSDRzVE1ROGxjY3diSXZKNVQ2S1IyOG8zc05XY1N6YVNhZXRicFpnVDVsM0tBRGsteERTdTBDekNESzVpRno4WVVWQmxuRi1kLURxT3NkNnZQMVZ1Zw?oc=5

### 102. 富途牛牛 未公开名称AI产品

- 来源标题：Are in-house chips not enough? OpenAI’s VP of Hardware: Does not rule out building its own semiconductor foundry to achieve full vertical integration
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：TO B。公开标题或摘要出现机构侧信号（integration），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Are+in-house+chips+not+enough%3F+OpenAI%E2%80%99s+VP+of+Hardware%3A+Does+not+rule+out+building+its+own+semiconductor+foundry+to+achieve+full+vertical+integration)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：22/100；审核状态：needs_review
- 发布者：富途牛牛
- 摘要：该候选涉及待确认金融场景，被识别为客户部署，成熟度暂定M3。当前判断依据富途牛牛公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMikAFBVV95cUxNcGxGMjFuSkNaT0lBMDFfdWFsUE5aV2QtZzhtS1BNWVRXZ1pldy0xRzd0X2ZJdk44dENhVTMyZTVOTmFHQ3JrWnV2cllaZ2l4cWdtdnh6bEFKNzRKNGdONWF5TTFNbXl3Z3dqQkh0ZTcyUG9jOVFZUEZkR0xqUFBmaHg4UFJZYVdwUTBvLVl5a2c?oc=5

### 103. BigGo Finance 未公开名称AI产品

- 来源标题：OpenAI Hardware VP Leaves Door Open to Building Own Wafer Fab; Broadcom's $15.7 Billion Financing Paves Way for Jalapeño Mass Production
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=OpenAI+Hardware+VP+Leaves+Door+Open+to+Building+Own+Wafer+Fab%3B+Broadcom%27s+%2415.7+Billion+Financing+Paves+Way+for+Jalape%C3%B1o+Mass+Production)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：22/100；审核状态：needs_review
- 发布者：BigGo Finance
- 摘要：该候选涉及待确认金融场景，被识别为客户部署，成熟度暂定M3。当前判断依据BigGo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMidkFVX3lxTE80aDZKX1BQQ0l3OFBpUkxRREhnNElFSDNQekVCcnpFVUM3Q05EaDcySThwSFhMNDZqSk5zdEtmYjd5TUF5eFdWdTZzdF92M3lTcFdWdG9qLXQwcTVUQnFteDlHSDRkd1hYQnNyeW1qMGpseFdRekE?oc=5

### 104. paid off

- 来源标题：Smugglers "paid off" Nvidia inspector in scheme to allow $2.5 billion worth of chips to reach China, lawsuit claims
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22paid+off%22+CBS+News)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：22/100；审核状态：needs_review
- 发布者：CBS News
- 摘要：该候选涉及待确认金融场景，被识别为商业合作，成熟度暂定M2。当前判断依据CBS News公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMifkFVX3lxTE43ZU1GdTVNdExZTjVDbkEycndxTEtJamR2T3l5UnhSNWY2V1VoTFdOZkdSMUhUaE1WbXo2b25SZlo2TWZMUlJxaEpKZDBFQzRNdThHLUFhYlRURldaRDIzTEo4VUhGZk4xR1lOWHFIMTg5NXJmOENVTXVmaW5HUQ?oc=5 · https://news.google.com/rss/articles/CBMinwFBVV95cUxNREZiSU5RdXZZdlotREFvTjJHMTdSLU13eWZ2TTRsTmpNUmVZMmdUZ20tNjNhaVBGaEgwcWpCaWpHSlFhbGEya0l6anhaMzF4VGxrV0UtbXlEN3M2SEtPRWhJT2R2VVJNY1dJOHJELXFjUHZ2UllrNlByTExXR2RmLUxrWXlReE1lQ2N1cEFZSHVkeGhyVlE4cXREOXVWamc?oc=5

### 105. Amazon Web Services 未公开名称AI产品

- 来源标题：Dropbox transforms product launch process with AWS Quick
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Dropbox+transforms+product+launch+process+with+AWS+Quick)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：Amazon Web Services
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据Amazon Web Services公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMipgFBVV95cUxQXy0wRTNETjM2VWRtNTdxZFpuT2lLLXFjZzVMY0dPVnVIZHdoMWdIRVZMcXNoeVk4VmlEcDA3WFk0SVhSaklKai1LM3JxQk85S0V1NHljUzQzUjhxcTFMSC1HMjV1a0NTT0lWdGFaZVNLZnNJWlJVUGdOUnZuN2NOd2NwNEl1V1pkRG9qSy1nd2RRWDJRSWZVVVJxNmd2YUxGRDZpZ0Z3?oc=5

### 106. Elon Musk’s SpaceX Amazon Leo Satellites

- 来源标题：Elon Musk’s SpaceX Launches Amazon Leo Satellites
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Elon+Musk%E2%80%99s+SpaceX+Amazon+Leo+Satellites%22+Elon+Musk%E2%80%99s+SpaceX)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：JournalArta
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据JournalArta公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMijgFBVV95cUxPNFB0THB2cEpIQkRkaGlPTy1sc2E3ZklMNDFUdkpxb3N4cHpKMU9MdlZkQVA0cFBsNDFwbFFHOUVYcDhWTnNUVjc4c0RiTDBIME1vT1NCeE05LWNSZXJleFFhcXd3ZjJBWFNxZFNiZ2JPX2RqRDVFVllfVWFqeVVIRHRrZ2cyUXpNaXhQekJB?oc=5

### 107. OrcaRouter 未公开名称AI产品

- 来源标题：Mistral Vibe sandbox breach: seven-week wait for notice
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Mistral+Vibe+sandbox+breach%3A+seven-week+wait+for+notice)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / pilot
- 相关度：22/100；审核状态：needs_review
- 发布者：OrcaRouter
- 摘要：该候选涉及待确认金融场景，被识别为试点，成熟度暂定M2。当前判断依据OrcaRouter公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiigFBVV95cUxNTUZjVjRXTkFKN0ZzUjIxSm9QdkNwS3J6WGEzME5KWkp3SjdUNTRwMVhkTlBzVmg0dVFQNWl1WFg0S2NGWjhoMGlQVGNEUXhQdFNiLVFzQlVucXhwRGF4ZXJGRV8yTVdkeWFCR3BoMXhDa1ZJMkVfemI0YUtPYzdkNF9NQjlxcGF2MUE?oc=5

### 108. Yahoo Finance 未公开名称AI产品

- 来源标题：CrowdStrike and Datadog surge as SaaSpocalypse 2.0 leaves Salesforce and ServiceNow in the dust: Chart of the Day
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=CrowdStrike+and+Datadog+surge+as+SaaSpocalypse+2.0+leaves+Salesforce+and+ServiceNow+in+the+dust%3A+Chart+of+the+Day)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / pilot
- 相关度：22/100；审核状态：needs_review
- 发布者：Yahoo Finance
- 摘要：该候选涉及待确认金融场景，被识别为试点，成熟度暂定M2。当前判断依据Yahoo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi_AFBVV95cUxPWEIybUc5dUxGdFRwTzRXOFZ1NEhmclJEdUt2RDY2STRrTk9xRUNtMVF3REFabXBnLXNyY3UxMVpwWVg5MzlnSHNRMWZkRmpjclVjeDhLWEZmQ1JVNmtKY192NmlaRFd0SktkS1BuUlA1RDJ4ejhTR090WWpnSWNDRmF6aVVMeV9SNXlRZnRrS19HMTBPM2RDMTd5dmQ3RlVvUk9wckxXcFV0WFZkdXZ0cGxPUW5PenhiQ19NY0tXcGlIU3c0SVFHX3V1NVdlaGFoaHpyY3FmV3BWNU94LUd5YS1FRGl0aUxlYXZBY1dmQ0UzRkxISHNoMHg1T24?oc=5

### 109. Alibaba's Amap ABot-Sim 0 Robot Simulation Platform

- 来源标题：Alibaba's Amap Launches ABot-Sim 0 Robot Simulation Platform
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Alibaba%27s+Amap+ABot-Sim+0+Robot+Simulation+Platform%22+Alibaba%27s+Amap)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：Smartkarma
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据Smartkarma公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMivgFBVV95cUxNZFZLUDVrNFRIajJWN1hLTFdwVVlxVHVJM245aFc5SGhITmk4Nlg4ZkJvdGgxMTJRQlJ6T3E1XzRFNU4yNExYQTNWdUtoSVBKYlNiUmN1SHJNcGlNU3FrbzZrdnpDamxJZkt5Tm1reTFzeVROWDJuWnNDTDR3SzZhd3dMMmlhSWI3RzJybEQ0cjJRN0ZpUGF6Ylo5VndndWQ2SV9WOEl6dnROUnRoQ0hRNFBjTDdmaGg0RjJLUmhB?oc=5

### 110. programmable world model

- 来源标题：Bytedance launches SeedWorld, a "programmable world model" for creating interactive 4D worlds
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22programmable+world+model%22+The+Decoder)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：The Decoder
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据The Decoder公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMitgFBVV95cUxPVUdaRzBQSlgtNnFkdzg4bVpFRDRuaE9DOTdneTlUMjAxREg4dEQyNnJrZGs0cENyRHUwZ1JKRHA1T21DR3FhUVdHenFJc05WWTczY2FZRnRJN0dKa3NCcHVYNVlpaDRpLTItcmcwa2MyZUpUT1dQN08xYmM5bC1rYmZwVEZFRVBXejZqaFRmc2hocGhhWDdpa2VwX1hOSEZLNUNyejMzaExZTFZBTWtkVGJGZ05mUQ?oc=5 · https://news.google.com/rss/articles/CBMiqAFBVV95cUxPOFRkdDNiLVRka09PYzZJb3dvN2lDSnpSS1NsQVdTLTg4M3h3M1V5bll4Z1JYT0FjVFZQNThMdlJHdVBTeWZlQklxbzl6X2lnbHpUX25IMVpNX0QwZk5CWkxraWplWG82ZmYySG1NN01jaUtGQzBpWW12eF9qaHRSdnRFYVRmc050NHNKLVVmWnBjVnRMOUhtRnBqZWJpcndCMGVQdm03MHA?oc=5 · https://news.google.com/rss/articles/CBMikwFBVV95cUxNWXBtMHctdWg0aFNjazFwNmlMeXludWJydzZJYURQbVhCTkdMSzVSX1RHNGN3TEJMTWNRWEpZLWJhLWxPbmtFeXJNNmEtc1BQT01CLUsyX1VzbldmNXdnNWZNczV5WTg4V2lEVmVJS0hORkZLMm1rRkotdnphLXd6aGdXdEV3OXJ1cUYzU2k0T0lPQ00?oc=5 · https://news.google.com/rss/articles/CBMifEFVX3lxTFAyMEpDdzRYRU5XTXFJbk5VcUhMMWY5Sk1WeVJCVDVsYkZmenlYZ19nanhjZjNZTlNSR1o5ckxwZE5mNmFObjdDRlFmQ0ZMb2RTajQ2RWx1dW1SNTVvRGI5M1hUclA4alFrTGhhYXFDSGRpYlBtM0R0ZXZiM0I?oc=5 · https://news.google.com/rss/articles/CBMidkFVX3lxTE9qWHdZSnhabjlBM3E2dmFPVUxsVGtFUG5sZGQ5SlJ4ZUhpc1Y3RVVJTXVLVGpoZGUyLVF1cDA3ekxQV1hJWXJaQ3J3R2pLX3VZc0o2QlpWU2ZpSXBJbzQ0MndxU0Q5Y0VSYnlYX1Q1ZlItNTRKU0E?oc=5 · https://news.google.com/rss/articles/CBMibEFVX3lxTE9YbWhvTDA3UnR5ZUpaY0NXQjRfbjlFSU51R0hkVXZMakR0WHRIdm1RVHhpYTM4TzlIbWx2QkFQdzlHQXF2YTAtSkNtUW5WRmxsalpiTTZLWUxDdzN5WW5OLUpxMV9kcDl2NTgyRg?oc=5

### 111. BigGo Finance 未公开名称AI产品

- 来源标题：Doubao Denies Huawei Ascend 950 Used for Seedance Inference, Says ByteDance Has Run Domestic Chips at Scale Since 2024
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Doubao+Denies+Huawei+Ascend+950+Used+for+Seedance+Inference%2C+Says+ByteDance+Has+Run+Domestic+Chips+at+Scale+Since+2024)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：22/100；审核状态：needs_review
- 发布者：BigGo Finance
- 摘要：该候选涉及待确认金融场景，被识别为规模化应用，成熟度暂定M5。当前判断依据BigGo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMidkFVX3lxTE1CcXJRWFhNVU10ZjVxM21fZU9SaV9fZTBoSmNwaUMyU0hPZ093aVNaU0o0RG1Ca01LOFBleE9fRWNKQTlJbm5HQnBqaUJfWlhnUnFPajExWEg0bGUwNFB3dW5sbXgzejNJRnlvc1gybVZ5Wl9IRVE?oc=5

### 112. Draw Object Trajectories by Dragging Your Mouse! ByteDance SeedWorld 1.0 Preview World Model

- 来源标题：Draw Object Trajectories by Dragging Your Mouse! ByteDance Unveils SeedWorld 1.0 Preview World Model, Highlighting Programmability and Native A/V Synchronization
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Draw+Object+Trajectories+by+Dragging+Your+Mouse%21+ByteDance+SeedWorld+1.0+Preview+World+Model%22+Draw+Object+Trajectories+by+Dragging+Your+Mouse%21+ByteDance)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：mashdigi.com
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据mashdigi.com公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMif0FVX3lxTE1rRDVvQ2l6T0txVktJV0tfOGxJOG9TcjZsdkFEaFptak5oa0tkc1RSWUhqb2RycnVKbXhkUTBWY1FDLWhYOC1naDJ4ZUc3RmZiUUZLNlF4SjRKdks4OHNZZjQ0X2Fsa3lCdGFqanpNLVJwZjBaWG9SRVhBdHF6S28?oc=5 · https://news.google.com/rss/articles/CBMie0FVX3lxTFA0WXYtZm1Tc0U2bm9oUXpRTkVUX1NaVjBORDJDUFFHUjUxUmF5ZmtjamlfTTNpMnZuSXctbWw5ZUtHem1DMWlvYzdzTGxSRkhFenJHamxrcFNhR005Wi05QU9xd0V5QVVmMm1tbktFZW53OU1nSFpOS21kRQ?oc=5

### 113. BigGo Finance 未公开名称AI产品

- 来源标题：ZTE's Shenqi Jiyuan Terminal Platform Begins Independent Operations; Ni Fei Says Doubao Phone Partnership Still Advancing
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=ZTE%27s+Shenqi+Jiyuan+Terminal+Platform+Begins+Independent+Operations%3B+Ni+Fei+Says+Doubao+Phone+Partnership+Still+Advancing)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：22/100；审核状态：needs_review
- 发布者：BigGo Finance
- 摘要：该候选涉及待确认金融场景，被识别为商业合作，成熟度暂定M2。当前判断依据BigGo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMidkFVX3lxTE9sWFZwT0N0eFp5X2xvaE1BVTJtWkUzb2h3NlJFYkFkRVJFS3lfdWU0aHZCTlQyNk02MEs5a1BVX3h6UDc5ci10ZmNHREZacmZicG8yUktCTVkzRjI5UzlzZloyRW52LXBCUnhqU3pSMTJabjV4ZUE?oc=5

### 114. TechJuice 未公开名称AI产品

- 来源标题：China’s Tech Giants Launch Cheaper Rivals to Challenge Google’s Nano Banana
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=China%E2%80%99s+Tech+Giants+Launch+Cheaper+Rivals+to+Challenge+Google%E2%80%99s+Nano+Banana)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：TechJuice
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据TechJuice公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMioAFBVV95cUxQd2tHbVk3RU02T0VHc0lrOTRjT1lMUXBicld4ZWNxalpsN29qZnhZYWtkcnFTQmxfaVdDVFpWamkxMnhVLXBqREwyTV9HdFBTTVQ5NkYxSmZ3T3lhcjNnRjYxc1FYeG41dXkySng5SVRtc3VZa2J0YzJjRjYwVndTQXp5YjBpYVBkRXRaME96alM5bGlOVTBHaUZDN2xjZTJ1?oc=5

### 115. Kraken Bond Pond Foam Sealant for Cold Weather Use

- 来源标题：Kraken Bond Launches Pond Foam Sealant for Cold Weather Use
- 产品名称状态：明确产品名
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Kraken+Bond+Pond+Foam+Sealant+for+Cold+Weather+Use%22+Kraken+Bond)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：The Des Moines Register
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据The Des Moines Register公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMivgFBVV95cUxOdGxoNHBtVmx0UWRVVXRqWnZBelp2ZG5ZcU9KcHNrMll6ak9MTjc1a3Rlak5kTk9JUlk5SmFwd3Q3MFgwRndUczBCN2dCNml3TWNTYUNtZzRod0lxZWtXWXZjWGpJd3pvd0N2dnVwZTV0WkdSQnhNdlNGMktEYlkxekhpb2dkelktc1pod2NOOFF6M0ZPTUFPa21oaXJhVHg0aWtTUnJHaFVXVjVhdVM5UUNrbkFDbUsyQ3BRVFVn?oc=5

### 116. Circle K ‘Free Coffee Mondays’ for New Year

- 来源标题：Circle K Introduces ‘Free Coffee Mondays’ for New Year
- 产品名称状态：明确产品名
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Circle+K+%E2%80%98Free+Coffee+Mondays%E2%80%99+for+New+Year%22+Circle+K)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：CStore Decisions
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据CStore Decisions公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiiAFBVV95cUxNMm5ranZZNDNWWkhVQ0dLbWFjTkZzOWNnV0EyYl9xdzl4aWloSlNwb3RJZE9Ba19ZVDhaR0JMMUd1MGdGaFNDWnFWbUwxaFRWTWpVLU1FbF9vOFE0NDJobHBSS1FuRTlqNk5oSEx5Z1lDZkoxXzdiOHFueGlVWXM3QVBYRnNqNkFp?oc=5

### 117. India.com 未公开名称AI产品

- 来源标题：Circle release date announced: Kangana Ranaut and R Madhavan reunite after Tanu Weds Manu Returns
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Circle+release+date+announced%3A+Kangana+Ranaut+and+R+Madhavan+reunite+after+Tanu+Weds+Manu+Returns)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：India.com
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据India.com公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi2AFBVV95cUxNamtNSi1OU2ZWVlJBZDJIVXRTTnl0bWJKZkFUWnc5bXA5Y0pOSHZ3ZnZfcEtFNUYyMV9DdGtpOWN3VTZPTllmd2o0SHBySnlyTkxKbnFpMVJBMlNUalJoMThQYVdhWGZLa0w2dTRuamJZZmEwWEk1czVnMXNFR1NlVWZzd0JjYkV1OXB2R2Q5Z0x5NnNVQ0NQeVpRSUNzZzkyVlVBejVmblJKMUhYV0Z6YmJnM29nbElDNmxOTDVONE1JVGlwbzJNd0xxVnVUTkJtX1hQdndNYnrSAd4BQVVfeXFMTkVoUk5fc2FQMHhoLWdDWS13NHFJcWIwMHRSakxQUUpNNHNQRlBWWi1ZQVdSZFlMV2JPbnVmeHgwNUYzUFpFeERkZnJsWHZ4Z2VHTkdPaXVEOU0wdWpMUzNfRFpxS3l1eUlHdW1XTnNxMzlWbC0yVFNhYWd4dHpCejhCWk9QMVJEZXRwMnpidUZLQVFCaDFGUWtrd21mbFl4bWRJNVBZVGRTeUNXekdxcWpNNXhiWUJXQ2tnWW1hNDNrYkpJa2FlbWRXeHFzTjh1SkNKdEZCZ3NJdHBzaW53?oc=5

### 118. bloomingbit 未公开名称AI产品

- 来源标题：Bithumb to Launch USDT Market on Jan. 6, Supporting 10 Tokens Including Bitcoin
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Bithumb+to+Launch+USDT+Market+on+Jan.+6%2C+Supporting+10+Tokens+Including+Bitcoin)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：bloomingbit
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据bloomingbit公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiVEFVX3lxTE10S291RHl5Z1Boa05DeVNtUUpqaXhfekdWZmIxVUxFYzNsQ2pwWGt6ZTd6TTJWQnRYclZpZmE1YWtSNF8tYksxRTNzbk9SZ3dFUmcyZA?oc=5

### 119. AD HOC NEWS 未公开名称AI产品

- 来源标题：Tether USDt price: Bithumb schedules USDT market relaunch
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Tether+USDt+price%3A+Bithumb+schedules+USDT+market+relaunch)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：AD HOC NEWS
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据AD HOC NEWS公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiugFBVV95cUxQdXJWNFQ1M0J3S2kxcEFXelBjM003VnRac1dIalFjTG5ULXdUSFVYZzJiWnJJbzdXS0lBSnhPcGRFRXZLS1BVckpLZENxSEhFbVZJOS0xdU1ZdDJ0WEgxZDBWdnFnWEVlZjF0TnVMVUJIdlVJQzJxc0swT2Vjb3BjOTM1cTZFRnVrbnZKQWZtc0t3dklRblZwX0lacE5MTVFCYUZ3MXRxUmtQV0RZZ0puZGxhbVg0QXFuVnc?oc=5

### 120. Startup Fortune 未公开名称AI产品

- 来源标题：Ripple Gets 50 Million XRP Back Just Before Its January Escrow Release
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Ripple+Gets+50+Million+XRP+Back+Just+Before+Its+January+Escrow+Release)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：Startup Fortune
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据Startup Fortune公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMinwFBVV95cUxOVWJycXBJUW5iaUlIV0dkMGh6Z09QNVBFTDZuS2NpS3M5UFJVekFjN3daMVNCZ0p2R2ctUDFEYVRlUWRNNXNRVjdKdjJwMXhETkJpUk1qV0dCVkU0QnZfTjlicXJNOUVGcU5ESTk4TTFGNG1fOHZMYndZZG1hZjI4TFZOZ2pxcl9HM3lZRVRMSS1ZSlg5RXhrUUdVTUVZMkk?oc=5

### 121. AD HOC NEWS 未公开名称AI产品

- 来源标题：Ethena USDe price: PT-sUSDe goes live as Aave V3 collateral on Plasma
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Ethena+USDe+price%3A+PT-sUSDe+goes+live+as+Aave+V3+collateral+on+Plasma)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：22/100；审核状态：needs_review
- 发布者：AD HOC NEWS
- 摘要：该候选涉及金融科技，被识别为客户部署，成熟度暂定M3。当前判断依据AD HOC NEWS公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiygFBVV95cUxQa3R0VmNfYlhZcDluUWVsU0Jub24wWUFVQkt2OUdvcFlteUhEZFlQY0EwNUFCUk1LR0FFUkxma2t4SWRLNG15Y3JFU0wzdzZyVU9SS0ZoRGdia0V2YmtwV0RMcDRMUklMWFFmeU9mVzVqSE0wQ01JRExEVmxmYVBoTjEzenJ6TVk1MHF3LWNyY0NvbExkVWZxNDF3VGVRZ0M3X3MyNnhsNW5WcW0yY2dQSHI3Vm5UeXF4Ml9KOG5WM3BxTmZpWnRaaXRB?oc=5

### 122. The Defiant 未公开名称AI产品

- 来源标题：Grayscale: 26% of 349 Tokens Studied Beat Bitcoin Through Dec. 27
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Grayscale%3A+26%25+of+349+Tokens+Studied+Beat+Bitcoin+Through+Dec.+27)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：22/100；审核状态：needs_review
- 发布者：The Defiant
- 摘要：该候选涉及金融科技，被识别为规模化应用，成熟度暂定M5。当前判断依据The Defiant公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMingFBVV95cUxPZy1hMGN0dUFhcERqZWNvamVEU2lwaWxkQTQwbGVxY3dXNWtfNmRMT1RtYXNMRkpzdk05UkpmeUhhN3VsWEpnSmg0Qlh0QnpaUmgtMU9YamNFanpGVnJZbGNFZWxrR1diV1ZUTTdHZWhveFpxczZNVHY4amtvSUhYVGc3UmN5U1BZazVUNWtSTUQwbFZQRGhIczZtRE03Zw?oc=5 · https://news.google.com/rss/articles/CBMigwFBVV95cUxPaG1KM2xmRWd1N0dQeXd3TW1zZlZXZ3ZwRTM4MzVwZHByeDltQXExcE5hU0ZNUzZuSkxkRzI0X3NLLWhWck5nYmVad0xkX1JiNUhUalNLQXN6cFVjb3Zyb0Q5U0xnZ2Vkc1FsdlB0SF8wOXQ5ZjdPWVVodDhOUmp0WUdDdw?oc=5 · https://news.google.com/rss/articles/CBMitgFBVV95cUxNcXIwZU1kVGdaMGpsQ0pJTmhnRURqMHk1MDdLTl90QkJZQm54b2pSNHhsd2x1SUszLUk5bXNkVTI2amt4a05OWjZoQk1ETFhqQlZaWThhUlR5U3l5eWlLX0x6RUZmdkdpbFBsTUlaRWhJVXVqYVlYc1FKT0NjOXRrbGNpZGJOeGdGR18yN09kZTBzY2o5Rll1SkIxWGg3VU1fcGs2RFJSYTBZczFxM1hIcTcxSkVfdw?oc=5

### 123. TOKENPOST 未公开名称AI产品

- 来源标题：Grayscale Says About a Quarter of Tokens Beat Bitcoin in 2026 So Far
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Grayscale+Says+About+a+Quarter+of+Tokens+Beat+Bitcoin+in+2026+So+Far)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：22/100；审核状态：needs_review
- 发布者：TOKENPOST
- 摘要：该候选涉及金融科技，被识别为规模化应用，成熟度暂定M5。当前判断依据TOKENPOST公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiWkFVX3lxTE5SX0U1cFhYWV9zVElMREtmZ0o4WUJGQ1lRTzdnVG1kMldFSV9lNlZERkJ0ZWZvT21kZWw1a0VBbjVsRmRqUWtnMk1YUmsyUUQ1Q00yb0Y2d0Rsdw?oc=5

### 124. TOKENPOST 未公开名称AI产品

- 来源标题：Zcash Nears $1,000 After 17% Gain as Grayscale ETF Draws Inflows
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Zcash+Nears+%241%2C000+After+17%25+Gain+as+Grayscale+ETF+Draws+Inflows)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：22/100；审核状态：needs_review
- 发布者：TOKENPOST
- 摘要：该候选涉及金融科技，被识别为规模化应用，成熟度暂定M5。当前判断依据TOKENPOST公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiWkFVX3lxTFA1UTlQeF9WMzlPTjNwWHVtS1pRNjFidldfOUxnaWVxRjktUGpUbUxtR2R5MXpfOEt5eENxZ201bU8tQjlZaWZhTFVpdXI4b2NTczNHNmxZV2Y0QQ?oc=5 · https://news.google.com/rss/articles/CBMiWkFVX3lxTE5SbVFRZlNIblJnbDNMaThKZjNTRFNZXzl3WVdIeUtWMkt6MDZ2UVVUbzNPOUlvNjRGakwzUElXZ296VDRyWTlaZWlwSkN2eHFQa3Y0YUI2NFdadw?oc=5

### 125. Coinfomania 未公开名称AI产品

- 来源标题：Grayscale Highlights Major Crypto Fundamentals
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Grayscale+Highlights+Major+Crypto+Fundamentals)
- 官方地址：暂未确认
- 有效时间：2026-12-30（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：22/100；审核状态：needs_review
- 发布者：Coinfomania
- 摘要：该候选涉及金融科技，被识别为规模化应用，成熟度暂定M5。当前判断依据Coinfomania公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMie0FVX3lxTE1GckFrLXRGTUI2d2R0cHNtN0lJM2tFSGVxZGp2NU84UWZienRuMV9RZHJHVmlqSG5WSUY3UVp0OUV0X1JJY3RGSXdWYkt1ajJ4OFJlc3FpYkozV3ltVkxvU01XUnZ6cmEybnJrc2VlRlJJajFNQnJGNE4xdw?oc=5

### 126. kucoin 未公开名称Agentic AI系统

- 来源标题：South Korea to Launch Financial AI Agent Pilot in Q1 2027, Covering Account Management and Limited Payments
- 产品名称状态：名称未公开
- 产品分类：支付与钱包、金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=South+Korea+to+Launch+Financial+AI+Agent+Pilot+in+Q1+2027%2C+Covering+Account+Management+and+Limited+Payments)
- 官方地址：暂未确认
- 有效时间：2026-12-29（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：100/100；审核状态：needs_review
- 发布者：kucoin
- 摘要：该候选涉及金融科技、支付，被识别为产品发布，成熟度暂定M3。当前判断依据kucoin公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b363906a95746738f0a749a9127621c&url=https%3a%2f%2fwww.kucoin.com%2fnews%2fflash%2fsouth-korea-to-launch-financial-ai-agent-pilot-in-q1-2027-covering-account-management-and-limited-payments&c=7809281691464028574&mkt=en-us

### 127. Coforge agentic AI solution

- 来源标题：Coforge launches agentic AI solution to accelerate insurance product, market rollouts
- 产品名称状态：描述性名称
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Coforge+agentic+AI+solution%22+Coforge)
- 官方地址：暂未确认
- 有效时间：2026-12-29（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：100/100；审核状态：needs_review
- 发布者：ET Enterprise AI
- 摘要：该候选涉及保险，被识别为规模化应用，成熟度暂定M5。当前判断依据ET Enterprise AI公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：应用设计创新。创新点可能在智能体工作流设计，而非新的底层模型；是否显著优于常规自动化仍需产品细节或生产指标证明。
- 证据：https://news.google.com/rss/articles/CBMi7wFBVV95cUxOeDVhQUtXY2M4QkpaYkVPWkpaMERVSEdfLUJYU0cwYXJHNVFhSE4yZGRHemI1eUxXdnc3WlJoOGktVDBVWklnbTNiZnlsZ0hkNmZscW9IWHJmc2V2dVQ2bFpNbVV4dTRUNml5TEpwWURhOGhPcjNBUWdlSzdDdG5ibXJZUlEzMTROekVDbkk2LTdsRXJmeHhrUU9iNk9lbDVEOUprSTF4QUprblc2VjBJS0gzZzBNUGwzNHI2S0l0TTdiOENiOHhyUlFJTUYtR0h3S0VGQ0hZSEtRbUdqSUQzNElMa1hCNU5NZ2duSG1MQdIB9AFBVV95cUxNa0tqT3hfMnNYUTFYbmVZR1lFQVhPY25VdllhNDVsZHp5QVMwVi1uOFBfYWMtRTB3QW5TYXVEMUNHRDZPenRLM3pKWDVCdHJtOUFfWi1uemVVbFQ4cHhLOFJtMDhHZGVZMzFmd2tHN1V1QUc0aFdoRC1jd3FhS2ctVThWbi0xc29RTFJIT3dFYmlKc1pCY29kbnBhMEYyakVGSXBVbVhqV2U0MEFPck9WcURUUWlDOXBzWnhEZ3Rid3B4bU5hYXVfSTdkaXJrX3Y3YXRid2VkQWFxaGJMVW5TQ0hiajdERDJsZEU4SVRlbThkbUVG?oc=5 · https://news.google.com/rss/articles/CBMirAFBVV95cUxQbWE5NG1JT2h6VHAwMjlqV0d6VDZjbng0ellWcDVrRDRkRUFxMkM1U291TW5lbmR5ZmtobkxULTVWM2FJRGJoc2dBcHJFTnJuSHRCUGdrVm5GcjVicVI2TEJCVVF0b2sxZzdReEw1UkFGYnFpWGJsa1liNThGQzlXQ1NZeFAzY1NObHJNalY1TTJhdlZLU3RtUEJPN2xUdjJPMGZJYjJvUGVqQldk?oc=5 · https://news.google.com/rss/articles/CBMiwAFBVV95cUxQRzMySlBseDhGbjJBWlF0bzhENkV2NTJjM0doTENVcUZpZ0RQWlpIdlBOdmZoWjByS0h5eXpjSDhpd1lPWk5teHFwbm9FcHZaMFdjTzE0c3lmWkkxREcwWndVX0lrZ0tfZW9mYXZxUzhwVWI1SWlkY0FiOTJKTmhUU3BvamFzTHQ3bHFGenRaQlFuOFh6eThJTDVQcllGYzVSSzJWWHFSWnRBVEdCUllKV1lfeFFkQlB0V0hucGJWTnY?oc=5 · https://news.google.com/rss/articles/CBMitAFBVV95cUxNVUZhWTBKUzJZSVVPYTNyZ2FLcUR3V2xGamU5UzNTNF9EZGlxdDZubHB4cFlBellWRGJfYlY3dWI0dE44Q0dvM2MyZy1zeTJLV2gzWmRwMVhzaW9HclRuUnRldXc1SEw5SW5HRzl5S3ZoUUhBWnBMMkcxYlNSZmYxUDJPZlVPRTNhNjhvNHBxZy1TX1VDOXF4aHhwcE5yMUJJWk9xZjlnZmtkaW9jSEZvcXhoRU0?oc=5

### 128. azərtac 未公开名称Agentic AI系统

- 来源标题：ABB and Mastercard introduce Azerbaijan’s first agentic shopping and payment service through AI-nur and AI-khan
- 产品名称状态：名称未公开
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=ABB+and+Mastercard+introduce+Azerbaijan%E2%80%99s+first+agentic+shopping+and+payment+service+through+AI-nur+and+AI-khan)
- 官方地址：[https://www.mastercard.com/](https://www.mastercard.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-29（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：98/100；审核状态：needs_review
- 发布者：azərtac
- 摘要：该候选涉及金融机构、支付，被识别为产品发布，成熟度暂定M3。当前判断依据azərtac公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMi4AFBVV95cUxQa3F2OWdJRy0yRElLMGJBZGtNd3hIdkdUSldaQV9jUmwxQmNBc180dExjbjVOcTlKR0Rpdm1BWHUySkJSUFV5M0NweWV2dy1UYTg0ZGFBTHliZm1YZ2VOMGNWUTNaWnk2b2k2NDExcXA1VFdVSHQ2VHIxNUFZZ3JYY0pRV0JzZ0dnYk1Pdmh5YS1jS0l0MmgwZF8yT21IU3BUOTFjNlhzbDh0SER0UWVuRHpCejZveUpFWEs0ZXg1djluZG81cWhfWWl6a05KUFRwcXZsbmtLOEc4c3FsZ3FxUQ?oc=5

### 129. Analytics India Magazine 未公开名称Agentic AI系统

- 来源标题：Coforge Combines NEXA and Nuuron to Bring AI Agents to Insurance Rollouts
- 产品名称状态：名称未公开
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Coforge+Combines+NEXA+and+Nuuron+to+Bring+AI+Agents+to+Insurance+Rollouts)
- 官方地址：暂未确认
- 有效时间：2026-12-29（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：80/100；审核状态：needs_review
- 发布者：Analytics India Magazine
- 摘要：该候选涉及保险，被识别为规模化应用，成熟度暂定M5。当前判断依据Analytics India Magazine公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMiswFBVV95cUxOS1IzdGJscWpfQkNINXRsdkM3TFAzMGlpWkJqT0VHYnRVSTBVSU04VEtURHN0Yjh4RU9nS1FZYkxwWGkwbEo3WDY2cVFWdmJPb0ROdDFHMVFLYUUxZlgxYmRNWEt4anNPSnR2SjJBTllrTElsaEcyb0NqLWx2QmhCS3VzazFDZ3V6QzJLMmZYWDlxQzNtcTd5LVo0bnNiV2dLWWVfdjZ4RklaVllRbmt6dkNPUQ?oc=5 · https://news.google.com/rss/articles/CBMi2AFBVV95cUxQemY1R09wYW5lVkF6MFFOWE02a01HX3hsaVhxRk5LdV9ULTRlZXpPZkxtaW9iYlBteUxyZFg3dHM4ekpKbEVvUHVITm5VM3JQcTg3VHlPVEZfVmNGOHJLSE5BWEpfbWQycjJ5SjVKcFN4VUlfbUZrQXJ3SjZEbC1hLWoxNHNhbGJtUU55d2VLSF9wbzd1d0hkM2h4cVdnLTFSc3p3dG1EMmdsOUg0TmpOU1ZWUGxMQ1Q0cWZmYk9KdU9PTnc1TFdkWjdnR3VoeHNkZlpTZTNoSEHSAd4BQVVfeXFMTUtvdXI3U3NyQS1sb01GM2UzQkxUZFF0cTlvbkFlelBsNTNYQnlFaExvWUV4WmVlYmM2a0tQUXdmM2o5UUZZNUczZkpiN1BoOFRSa3dCMUFfOVprZ19ETUNSSHk3cFE2a2R2UzRPZnNqRncyTzVFRk5qbFFNTjJfdWVzdmF2eS1saE1GcTE1c1gtMEcydzgzcUpab1VnSFVtZ0R3VFhWakM3aWtuREd3bmxwQ3J4TGpjeFk0azU4M0pNdEU4UUkzX2N0MVpnckFpWmJqS29NZFR2Tk9VNUZ3?oc=5

### 130. Duplicate Payments & Invoice Reconciliation | Foundry

- 来源标题：Duplicate Payments & Invoice Reconciliation | Foundry
- 产品名称状态：明确产品名
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Duplicate+Payments+%26+Invoice+Reconciliation+%7C+Foundry%22+app.vercel.tvi-foundry)
- 官方地址：[https://tvi-foundry.vercel.app/invoice-reconciliation.html](https://tvi-foundry.vercel.app/invoice-reconciliation.html)（官方产品页或代码库）
- 有效时间：2026-12-29（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：app.vercel.tvi-foundry
- 摘要：该候选涉及支付，被识别为产品发布，成熟度暂定M3。当前判断依据app.vercel.tvi-foundry公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://tvi-foundry.vercel.app/invoice-reconciliation.html

### 131. Soluciones de Pago

- 来源标题：Soluciones de Pago
- 产品名称状态：明确产品名
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Soluciones+de+Pago%22+es.solucionesdepago)
- 官方地址：[https://solucionesdepago.es/](https://solucionesdepago.es/)（官方产品页或代码库）
- 有效时间：2026-12-29（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：es.solucionesdepago
- 摘要：该候选涉及支付，被识别为产品发布，成熟度暂定M3。当前判断依据es.solucionesdepago公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://solucionesdepago.es/

### 132. ZAWYA 未公开名称AI产品

- 来源标题：Globant selected by First Abu Dhabi Bank to drive its ai-native banking reinvention with FAB First
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：TO B。公开标题或摘要出现机构侧信号（bank、financial institutions），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Globant+selected+by+First+Abu+Dhabi+Bank+to+drive+its+ai-native+banking+reinvention+with+FAB+First)
- 官方地址：暂未确认
- 有效时间：2026-12-28（media_report，置信度 0.65）
- 阶段/事件：M4 / commercial_agreement
- 相关度：100/100；审核状态：needs_review
- 发布者：ZAWYA
- 摘要：该候选涉及银行业务，被识别为商业合作，成熟度暂定M4。当前判断依据ZAWYA公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b36390744bb4b95ac7640a16a134bd1&url=https%3a%2f%2fwww.zawya.com%2fen%2fpress-release%2fcompanies-news%2fglobant-selected-by-first-abu-dhabi-bank-to-drive-its-ai-native-banking-reinvention-with-fab-first-3298372&c=5716500168692395029&mkt=en-us

### 133. sTraderZ.com Trading Journal

- 来源标题：sTraderZ.com Trading Journal
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22sTraderZ.com+Trading+Journal%22+com.straderz)
- 官方地址：[https://straderz.com/mcp-connect](https://straderz.com/mcp-connect)（官方产品页或代码库）
- 有效时间：2026-12-28（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：80/100；审核状态：needs_review
- 发布者：com.straderz
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据com.straderz公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于交易研究与执行工作流，让交易员或AI智能体调用行情、分析能力，并在有权限的情况下连接交易执行。
- 预期作用与价值：预期缩短从信息分析到交易决策的时间；对收益率、风险和执行质量的影响尚无可核验结论。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://straderz.com/mcp-connect

### 134. Senaro Personal Finance

- 来源标题：Senaro Personal Finance
- 产品名称状态：明确产品名
- 产品分类：信贷与融资、金融科技基础设施
- 客户类型：TO C。公开标题或摘要出现个人用户信号（personal finance），暂判为TO C。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Senaro+Personal+Finance%22+ai.senaro)
- 官方地址：[https://senaro.ai/mcp](https://senaro.ai/mcp)（官方产品页或代码库）
- 有效时间：2026-12-28（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：78/100；审核状态：needs_review
- 发布者：ai.senaro
- 摘要：该候选涉及金融科技、信贷，被识别为产品发布，成熟度暂定M3。当前判断依据ai.senaro公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://senaro.ai/mcp

### 135. Moneycontrol.com 未公开名称AI产品

- 来源标题：RBI’s AI-powered MuleHunter tool deployed in 31 banks to detect fraudulent accounts
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务、风险合规与反欺诈
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=RBI%E2%80%99s+AI-powered+MuleHunter+tool+deployed+in+31+banks+to+detect+fraudulent+accounts)
- 官方地址：暂未确认
- 有效时间：2026-12-28（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：78/100；审核状态：needs_review
- 发布者：Moneycontrol.com
- 摘要：该候选涉及银行业务、风险与合规，被识别为客户部署，成熟度暂定M3。当前判断依据Moneycontrol.com公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于合规、反洗钱、欺诈或审计检查，辅助识别异常、整理证据并生成待人工复核的结果。
- 预期作用与价值：预期降低重复审查工作量并缩短调查时间；不能据此认定系统可替代合规责任人。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi3wFBVV95cUxPTlVYN2FRVklJS05hbzhIcnRUNGNiQVNKdXpITmxieUNFTTVmNl9aRUwyS1Q3UXNXX1lUZ3JDWDhyRjBrNFMtRDRuN0xPVzhuaU9jdVMwbHhmQmtrZ0xvYVg2bi1pYXpwNW9ERm9tbEZPMVB1RDlQNS05UGRXUU11YzB1OUVrc2k4cTZZUGVqRHhnVkxGOTlqdVpxSUMyc0ItRWtjY1FLOFJ0XzJUcW5wZHB5SDBPMFgzQmNQdmJwOWZabzVMVEdQb1BKZW1FU2djRXVIbHdVZkFNZFBVWHVn0gHkAUFVX3lxTE9GelBoSlpVeTVoX1pOTzk2TVRPRDI1ZWEyTzFtR014NFlXWm1sQi14ZTVOaXZaVjdoOWpkalhvMkh4Y3hOM2stdEoyOF9KcUdFYzlLdkxDLXgtdTExYTcyQ2NYYktWMC00TFhEYi1yV0poZE1jNVZvVjVhcWhEU1E5M2x6TU9Pc01SUFZWMVMwaW50N0Juelh3MUFhcEdSa3piaklnS1BLMl8xTTZVR1o5UVg2bXZfLTNHNWhpODhlRDZVbFlSX2pGUTNURGlseTlFSlpjcmFxMzlXVXF5OUV1RUVlVA?oc=5 · https://news.google.com/rss/articles/CBMizwFBVV95cUxPVlBPRmlGdEdnaUQwNlBES1ZXRGR1NHpVQ2ZRb3R3NGNEa1o2ZXExVE5MTHBrMDhHNzlyUmRsTUxzSEEzT3p3ei1jMlktTHZrSkhEbXlpY1dqdzMzWVlYb1dEMWtjdXhYTWVnMTRsbnRxTmFmLVI0STZrRDIycFN3cXRUOUtFMW41UVVialAxdjNTOWlXSGhKN1ZwVk9MMUhIaXBZcml0eFpzTnBSWlVhY2Y5dnRJRHduaEZBakF4Mk1paTAtVmkzdHJHX3VMWWvSAdQBQVVfeXFMT1Z2S0prUFpwVE5NZjVWWVpwNGs3SERIMGNyd2w1VUVJWHVwR1l5bzh5bWtYQ1IzemxaQTNzSk1ZZ3k3V2Y0NlY2Y1RrOUZ1NVNzaVhHX3I1SG00MWRPZm83UERXTXdrU0xBRUV5NzBieDZmeGtQWXJwenpsaVVfVWI2QnBBQzhUbmJNcWQ4V3RxWlJVMW5KRTh0ak1JUFlvZ2pJdFJJSXpNaS1KZ21ZRDd6clRDQ1poeXlMdmp1em9ManMxS0dSQU5LdUdIdzhHQXcxV2w?oc=5 · https://news.google.com/rss/articles/CBMi0wFBVV95cUxQVjJIcFJISE01czJaa0NPTGVNZFpuamtxN0o0SGxSeTlIdTFoN21ucU0zdXAwOGM3VzFObmd6OGNsVlNPaUo3ekFWajVibXhiQ0o5UzNRUzJJNXFTQVlCczdCSVVwMzJ4aFdoeElRS0hxM2ExdExlWDRDcW5lM1U5ZllEQVowVVNONVY3ZVZBM05SMm4wNHZEUUlQVUMwV0UtRURmM2U1OEFmTV84cGZTWTZVMTVpblJBT20tUHlZa1lxaFdqWXhQYjFoQ0NpUVRVNDJB0gHYAUFVX3lxTE9GeGh6RFhFX0ZFY2R1eXpJdWI5OTBFd3BRSkJ4LWI5WkJJMW9EbVBTNnVyQlR0U3Fzck9VUjF2S1QtdWljLUw1dzlfMjJta1ZvaUMtTE1DSTJpUThWUnQ0WVVyS3RraTIwVTJ0UlhWemdnQjFoU0lqLVJ4cFhnbi1WbVJFWmNkOEl5cEdQanB5eFY1X3Q0eDdhNnhhbk95WEt4VnpSejkteFk1T2hrQWZkTHp6aWpqdnlKWjFyb3lrWHZ1M2I3OUtLN0dNWDlfdy1SLUtJN3JIbA?oc=5

### 136. AIM Media House 未公开名称Agentic AI系统

- 来源标题：Capital One Will Hold Customers Liable for AI Agents That Ignore Instructions.
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Capital+One+Will+Hold+Customers+Liable+for+AI+Agents+That+Ignore+Instructions.)
- 官方地址：暂未确认
- 有效时间：2026-12-28（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：62/100；审核状态：needs_review
- 发布者：AIM Media House
- 摘要：该候选涉及金融科技，被识别为商业合作，成熟度暂定M2。当前判断依据AIM Media House公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMisAFBVV95cUxNV1ZYRkM3aGZiazJyRmJ0emJkSnVRWjNGVUZ3MlVGY2RtdzFodWt6RVcyY0t0QUZUOHF6WnRmMW1ybTlvOTRHYWoxMlhLRTRranhrS2FHUmhya0RLcnZiZlF6dUlyb2oyZTJNclRmQ2YxejZoRk1Ub3h2X0Y3T2pFRGpxZUl5MnVzZDZFeF9VOEEyS0FZY2NEUFFKcTl5SVdjNFg4cXNfclc3S083S0ltVQ?oc=5

### 137. EveryFinanceTool

- 来源标题：EveryFinanceTool
- 产品名称状态：明确产品名
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22EveryFinanceTool%22+com.everyfinancetool)
- 官方地址：[https://everyfinancetool.com/connect](https://everyfinancetool.com/connect)（官方产品页或代码库）
- 有效时间：2026-12-28（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.everyfinancetool
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据com.everyfinancetool公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://everyfinancetool.com/connect

### 138. Meta Investment

- 来源标题：Meta Investment
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Meta+Investment%22+in.metainvestment)
- 官方地址：[https://metainvestment.in/ai-connector/](https://metainvestment.in/ai-connector/)（官方产品页或代码库）
- 有效时间：2026-12-28（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：in.metainvestment
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据in.metainvestment公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于财富管理与资本市场中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://metainvestment.in/ai-connector/

### 139. Lemonade Insurance

- 来源标题：Lemonade Insurance
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Lemonade+Insurance%22+com.lemonade.conversations)
- 官方地址：[https://www.lemonade.com](https://www.lemonade.com)（官方产品页或代码库）
- 有效时间：2026-12-28（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.lemonade.conversations
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据com.lemonade.conversations公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://www.lemonade.com

### 140. x402 Agent Payments Reference

- 来源标题：x402 Agent Payments Reference
- 产品名称状态：明确产品名
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22x402+Agent+Payments+Reference%22+dev.x402wallet)
- 官方地址：[https://x402wallet.dev](https://x402wallet.dev)（官方产品页或代码库）
- 有效时间：2026-12-27（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：82/100；审核状态：needs_review
- 发布者：dev.x402wallet
- 摘要：该候选涉及支付，被识别为产品发布，成熟度暂定M3。当前判断依据dev.x402wallet公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://x402wallet.dev

### 141. Cashflo.AI

- 来源标题：Cashflo.AI
- 产品名称状态：明确产品名
- 产品分类：信贷与融资、金融科技基础设施
- 客户类型：TO B。公开标题或摘要出现机构侧信号（business），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Cashflo.AI%22+au.com.gpsfinance)
- 官方地址：[https://gpsfinance.com.au/cashflo-ai/](https://gpsfinance.com.au/cashflo-ai/)（官方产品页或代码库）
- 有效时间：2026-12-26（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：98/100；审核状态：needs_review
- 发布者：au.com.gpsfinance
- 摘要：该候选涉及金融科技、信贷，被识别为产品发布，成熟度暂定M3。当前判断依据au.com.gpsfinance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://gpsfinance.com.au/cashflo-ai/

### 142. CoinRobot.AI - AI Trading Automation

- 来源标题：CoinRobot.AI - AI Trading Automation
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22CoinRobot.AI+-+AI+Trading+Automation%22+ai.coinrobot)
- 官方地址：[https://coinrobot.ai/](https://coinrobot.ai/)（官方产品页或代码库）
- 有效时间：2026-12-26（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：80/100；审核状态：needs_review
- 发布者：ai.coinrobot
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据ai.coinrobot公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于交易研究与执行工作流，让交易员或AI智能体调用行情、分析能力，并在有权限的情况下连接交易执行。
- 预期作用与价值：预期缩短从信息分析到交易决策的时间；对收益率、风险和执行质量的影响尚无可核验结论。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://coinrobot.ai/

### 143. GWR Florida Home Check

- 来源标题：GWR Florida Home Check
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22GWR+Florida+Home+Check%22+com.gwrinsurancegroup)
- 官方地址：[https://gwrinsurancegroup.com/](https://gwrinsurancegroup.com/)（官方产品页或代码库）
- 有效时间：2026-12-26（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.gwrinsurancegroup
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据com.gwrinsurancegroup公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://gwrinsurancegroup.com/

### 144. Insurance Agents List MCP

- 来源标题：Insurance Agents List MCP
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Insurance+Agents+List+MCP%22+com.insuranceagentslist)
- 官方地址：[https://insuranceagentslist.com/mcp](https://insuranceagentslist.com/mcp)（官方产品页或代码库）
- 有效时间：2026-12-26（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.insuranceagentslist
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据com.insuranceagentslist公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：可能存在实质创新。公开文字明确提到面向智能体的协议或跨系统接口，属于可能的基础设施创新；开放程度和实际采用情况仍需核验。
- 证据：https://insuranceagentslist.com/mcp

### 145. FutureBANK AI HUB

- 来源标题：第四北越銀行、東邦銀行、融資業務のさらなる高度化に向けフューチャーアーキテクトの生成AIエージェントプラットフォーム「FutureBANK AI HUB」を導入
- 产品名称状态：明确产品名
- 产品分类：银行运营与客户服务、信贷与融资
- 客户类型：TO B。公开标题或摘要出现机构侧信号（銀行），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22FutureBANK+AI+HUB%22+Infoseek)
- 官方地址：暂未确认
- 有效时间：2026-12-25（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：100/100；审核状态：needs_review
- 发布者：Infoseek
- 摘要：该候选涉及银行业务、信贷，被识别为产品发布，成熟度暂定M3。当前判断依据Infoseek公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMiZ0FVX3lxTE9IMkdrZjFXMU5YS1NCRmRYVUs0eWFPb0FzVVJpa2I3dzEzX1EyVTNPdGhSS3VmRlNaM09xbG9kWl84NExOeHNiOGg5bTVZVC1EdHUyNzdwOUZ3ZHlrYzNLMnMxams3dHM?oc=5 · https://news.google.com/rss/articles/CBMiW0FVX3lxTE1sNlY4ZzJTb3NxWFdBMU5UNEF0ck44ZlE1dnFMMnM0dE9aNkh0em41VGhRWkw3SmE4NUN5T1Z4ZFpTM2h6Ums0SU5paXVjWkJiNzN5ZFowdzlhZ3M?oc=5 · https://news.google.com/rss/articles/CBMiYkFVX3lxTE9JYmhubUtjZzVXX2pNRlAtS1JLQWJOdlVvUjlWQnFqMTMwM3hLVlJwTzFlVTdkc1lObERpLWVoMnhCaHd1VW1CdUZjdVlmaEIwM1BjWnJQS2lIdEprUDI4c3lB?oc=5 · https://news.google.com/rss/articles/CBMiX0FVX3lxTE5JVlh1ZnJqVUIzb0c4amk2anNnZnVkbHctekU4MzhMYU9rNlpEaktqZTRrX0pvUGhJT3haVjZENXV4MzZmazhTOTZ0M2I4d1lIaG9ZTFR4NE5MOERKRXI4?oc=5

### 146. Agentic Finance Graph

- 来源标题：Agentic Finance Graph
- 产品名称状态：明确产品名
- 产品分类：支付与钱包、金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Agentic+Finance+Graph%22+com.agenticfinancegraph)
- 官方地址：[https://agenticfinancegraph.com/mcp-server](https://agenticfinancegraph.com/mcp-server)（官方产品页或代码库）
- 有效时间：2026-12-25（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：98/100；审核状态：needs_review
- 发布者：com.agenticfinancegraph
- 摘要：该候选涉及金融科技、支付，被识别为产品发布，成熟度暂定M3。当前判断依据com.agenticfinancegraph公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://agenticfinancegraph.com/mcp-server

### 147. International Health Insurance Plan Finder

- 来源标题：International Health Insurance Plan Finder
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22International+Health+Insurance+Plan+Finder%22+com.internationalhealthinsurance)
- 官方地址：[https://internationalhealthinsurance.com/ai/](https://internationalhealthinsurance.com/ai/)（官方产品页或代码库）
- 有效时间：2026-12-25（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.internationalhealthinsurance
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据com.internationalhealthinsurance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://internationalhealthinsurance.com/ai/

### 148. Tracepair Payment Records

- 来源标题：Tracepair Payment Records
- 产品名称状态：明确产品名
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Tracepair+Payment+Records%22+dev.workers.naeem07n.tracepair)
- 官方地址：[https://tracepair.naeem07n.workers.dev/receipt](https://tracepair.naeem07n.workers.dev/receipt)（官方产品页或代码库）
- 有效时间：2026-12-24（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：82/100；审核状态：needs_review
- 发布者：dev.workers.naeem07n.tracepair
- 摘要：该候选涉及支付，被识别为产品发布，成熟度暂定M3。当前判断依据dev.workers.naeem07n.tracepair公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://tracepair.naeem07n.workers.dev/receipt

### 149. Chapaty: Open-Source Rust Engine to Backtest and Optimize Trading Strategies with AI

- 来源标题：Chapaty: Open-Source Rust Engine to Backtest and Optimize Trading Strategies with AI
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Chapaty%3A+Open-Source+Rust+Engine+to+Backtest+and+Optimize+Trading+Strategies+with+AI%22+com.chapaty)
- 官方地址：[https://chapaty.com](https://chapaty.com)（官方产品页或代码库）
- 有效时间：2026-12-24（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：80/100；审核状态：needs_review
- 发布者：com.chapaty
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据com.chapaty公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于交易研究与执行工作流，让交易员或AI智能体调用行情、分析能力，并在有权限的情况下连接交易执行。
- 预期作用与价值：预期缩短从信息分析到交易决策的时间；对收益率、风险和执行质量的影响尚无可核验结论。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://chapaty.com

### 150. 存款保险公社 生成式人工智能指引服务- 阿视亚经济

- 来源标题：存款保险公社推出生成式人工智能指引服务- 阿视亚经济
- 产品名称状态：描述性名称
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22%E5%AD%98%E6%AC%BE%E4%BF%9D%E9%99%A9%E5%85%AC%E7%A4%BE+%E7%94%9F%E6%88%90%E5%BC%8F%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E6%8C%87%E5%BC%95%E6%9C%8D%E5%8A%A1-+%E9%98%BF%E8%A7%86%E4%BA%9A%E7%BB%8F%E6%B5%8E%22+%E5%AD%98%E6%AC%BE%E4%BF%9D%E9%99%A9%E5%85%AC%E7%A4%BE)
- 官方地址：暂未确认
- 有效时间：2026-12-24（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：80/100；审核状态：needs_review
- 发布者：아시아경제
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据아시아경제公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiZEFVX3lxTE9FU1VyYjBCRlNreU5oZjNyY2lXdHdCck1ySkFhNGZsOXkwVFdWclYyNU1HY1V2WldsMEluV25jNnI1QjQwTkV5OWkxSkhsWUpxU3VoTW5GSnUxbHNjRno4Ym9Hbmw?oc=5

### 151. Cyber Press 未公开名称Agentic AI系统

- 来源标题：Hackers Use AI Agents to Steal Millions of Bank Records, Passports and Customer Documents
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：TO B。公开标题或摘要出现机构侧信号（bank），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Hackers+Use+AI+Agents+to+Steal+Millions+of+Bank+Records%2C+Passports+and+Customer+Documents)
- 官方地址：暂未确认
- 有效时间：2026-12-24（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：80/100；审核状态：needs_review
- 发布者：Cyber Press
- 摘要：该候选涉及银行业务，被识别为商业合作，成熟度暂定M2。当前判断依据Cyber Press公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMiXkFVX3lxTE52NnVuSVVEZmFac0FwRXE2Z3JjZ3VRWjFIWTVqV2VDUzBiVUJDcWF1bEhGUXhyXzVFSWp3amFNTnBYZjVaTGJmdWR2Y2pqNW5QSVByOUJrbVVDSmpyNFHSAV5BVV95cUxOdjZ1bklVRGZhWnNBcEVxNmdyY2d1UVoxSFk1aldlQ1MwYlVCQ3FhdWxIRlF4cl81RUlqd2phTU5wWGY1WkxiZnVkdmNqajVuUElQcjlCa21VQ0pqcjRR?oc=5

### 152. Rena LanCai

- 来源标题：Tencent Launches Financial AI Agent "Rena LanCai"; Tests Show Overseas Sources and Cross-Market Data Still Lag General-Purpose Agents
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Rena+LanCai%22+BigGo+Finance)
- 官方地址：暂未确认
- 有效时间：2026-12-24（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：62/100；审核状态：needs_review
- 发布者：BigGo Finance
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据BigGo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMidkFVX3lxTFBaNXJXdFI1S2ZZM190R3pHNEpxbVpUQnlpRnRyeEtIbGprclFEX3IyeUxvYzNJLVVMTkhYTEliZFpidXBGYVdYOTVfWUQ5VGNfdHJnSlI1VE1Cck01TElIYVR2cHJFVGM2MHF6RDJ2SGZRNWJFNFE?oc=5

### 153. Finance App Radar referral codes

- 来源标题：Finance App Radar referral codes
- 产品名称状态：明确产品名
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Finance+App+Radar+referral+codes%22+com.financeappradar)
- 官方地址：[https://financeappradar.com/](https://financeappradar.com/)（官方产品页或代码库）
- 有效时间：2026-12-24（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.financeappradar
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据com.financeappradar公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://financeappradar.com/

### 154. Critorino payments

- 来源标题：Critorino payments
- 产品名称状态：明确产品名
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Critorino+payments%22+com.critorino)
- 官方地址：[https://critorino.com/api](https://critorino.com/api)（官方产品页或代码库）
- 有效时间：2026-12-24（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.critorino
- 摘要：该候选涉及支付，被识别为产品发布，成熟度暂定M3。当前判断依据com.critorino公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://critorino.com/api

### 155. CareerInsurance

- 来源标题：CareerInsurance
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22CareerInsurance%22+ai.careerinsurance)
- 官方地址：[https://careerinsurance.ai/ai](https://careerinsurance.ai/ai)（官方产品页或代码库）
- 有效时间：2026-12-24（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：ai.careerinsurance
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据ai.careerinsurance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://careerinsurance.ai/ai

### 156. Australia Tradie Insurance

- 来源标题：Australia Tradie Insurance
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Australia+Tradie+Insurance%22+au.com.australiatradieinsurance)
- 官方地址：[https://australiatradieinsurance.com.au/](https://australiatradieinsurance.com.au/)（官方产品页或代码库）
- 有效时间：2026-12-24（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：au.com.australiatradieinsurance
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据au.com.australiatradieinsurance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://australiatradieinsurance.com.au/

### 157. GreatFlorida Insurance

- 来源标题：GreatFlorida Insurance
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22GreatFlorida+Insurance%22+com.greatflorida)
- 官方地址：[https://www.greatflorida.com](https://www.greatflorida.com)（官方产品页或代码库）
- 有效时间：2026-12-24（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.greatflorida
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据com.greatflorida公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://www.greatflorida.com

### 158. Taiwan Day Trading

- 来源标题：Taiwan Day Trading
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Taiwan+Day+Trading%22+com.cubelv)
- 官方地址：[https://cubelv.com/en/mcp/taiwan-day-trading/](https://cubelv.com/en/mcp/taiwan-day-trading/)（官方产品页或代码库）
- 有效时间：2026-12-24（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.cubelv
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据com.cubelv公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于交易研究与执行工作流，让交易员或AI智能体调用行情、分析能力，并在有权限的情况下连接交易执行。
- 预期作用与价值：预期缩短从信息分析到交易决策的时间；对收益率、风险和执行质量的影响尚无可核验结论。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://cubelv.com/en/mcp/taiwan-day-trading/

### 159. FF News 未公开名称AI产品

- 来源标题：Freedom Holding Corp. to Launch $2 Billion Sovereign AI Hub with NVIDIA B300 Infrastructure
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Freedom+Holding+Corp.+to+Launch+%242+Billion+Sovereign+AI+Hub+with+NVIDIA+B300+Infrastructure)
- 官方地址：暂未确认
- 有效时间：2026-12-24（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：FF News
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据FF News公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiswFBVV95cUxOblhtQ0l3dDJZVWZhN2xDXzRBSEplMlZzLTFqU3FfQ0dPdFF4ZW1JYm5DaXZXVXprR1JkVmpRNEluZ2M4QTRNQ3hrdVp6Y0l6RVNkSFJpUWw0X3FvdHRQaTZ1OW1CbFQwYUZsZVVKMGlsZy1aWkx2MjJGTUFIaHdhd1c5cUJZbXl0SGZxbVJtSDVLdXI2S05qRFVvRTlxdU1hVGZqdHl6QzhEVFBLWS1qTTdJQQ?oc=5

### 160. Yahoo Finance 未公开名称AI产品

- 来源标题：How banks, credit unions and fintechs use Generative AI in retail lending – New Celent report alert
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务、信贷与融资、金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=How+banks%2C+credit+unions+and+fintechs+use+Generative+AI+in+retail+lending+%E2%80%93+New+Celent+report+alert)
- 官方地址：暂未确认
- 有效时间：2026-12-23（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：100/100；审核状态：needs_review
- 发布者：Yahoo Finance
- 摘要：该候选涉及银行业务、金融科技、信贷，被识别为客户部署，成熟度暂定M3。当前判断依据Yahoo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b363906a81e4781948c214172687181&url=https%3a%2f%2ffinance.yahoo.com%2fnews%2fbanks-credit-unions-fintechs-generative-163232735.html&c=17086307397702442792&mkt=en-us

### 161. Cover by Trade

- 来源标题：Cover by Trade
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Cover+by+Trade%22+com.coverbytrade)
- 官方地址：[https://coverbytrade.com/assistants](https://coverbytrade.com/assistants)（官方产品页或代码库）
- 有效时间：2026-12-23（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：82/100；审核状态：needs_review
- 发布者：com.coverbytrade
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据com.coverbytrade公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://coverbytrade.com/assistants

### 162. CleaRank

- 来源标题：CleaRank
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22CleaRank%22+com.clearank)
- 官方地址：[https://clearank.com/ai-trading/](https://clearank.com/ai-trading/)（官方产品页或代码库）
- 有效时间：2026-12-23（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：80/100；审核状态：needs_review
- 发布者：com.clearank
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据com.clearank公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于交易研究与执行工作流，让交易员或AI智能体调用行情、分析能力，并在有权限的情况下连接交易执行。
- 预期作用与价值：预期缩短从信息分析到交易决策的时间；对收益率、风险和执行质量的影响尚无可核验结论。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://clearank.com/ai-trading/

### 163. Hong Kong Pushes Banks to 未公开名称Agentic AI系统

- 来源标题：Hong Kong Pushes Banks to Deploy AI Agents Against Stablecoin Money Laundering
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Hong+Kong+Pushes+Banks+to+Deploy+AI+Agents+Against+Stablecoin+Money+Laundering)
- 官方地址：暂未确认
- 有效时间：2026-12-23（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：80/100；审核状态：needs_review
- 发布者：BigGo Finance
- 摘要：该候选涉及银行业务，被识别为客户部署，成熟度暂定M3。当前判断依据BigGo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMidkFVX3lxTE45bFlJbGxrRTBmUjlqcFpiT0Z2cXdIWWxBWTdqLTFFemNDdUp0Zk5NQV9LRjJpY1JQMnFIa2RsSnB5aVRpZ3JVQUVLM3A0ZnMxVVZ4VEwxb2JTZW1DX3ZjZVlwendUeEt2clVXbDBRSmlFMDFrX1E?oc=5

### 164. CANDID Autonomous Biz Dev AI Agent

- 来源标题：CANDID Launches Autonomous Biz Dev AI Agent, Trained on the Playbook of $100M+ Loan Originators
- 产品名称状态：明确产品名
- 产品分类：信贷与融资
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22CANDID+Autonomous+Biz+Dev+AI+Agent%22+CANDID)
- 官方地址：暂未确认
- 有效时间：2026-12-23（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：80/100；审核状态：needs_review
- 发布者：The Detroit News
- 摘要：该候选涉及信贷，被识别为产品发布，成熟度暂定M3。当前判断依据The Detroit News公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：应用设计创新。创新点主要在应用设计：让AI从给出建议进一步连接受控的交易或执行流程；自主程度和安全边界仍需核验。
- 证据：https://news.google.com/rss/articles/CBMi4gFBVV95cUxNcHJpYWtJRzVING4zaFNOVXNfN1V2SkppT2pkdndMUW5kNzJGYjhmNFF2TVJUcFNBTUp1M3ZmS3owakdBN1ZyaWxaVld4WFhVQWRxNFJ6bmVLSjBWbmNqZE9CZGtfSXRDMzVXcDU5LWs5aW9oR0pUZTlSTW1FeGhGY3d4a21UOVRQRHcxbmVpN0I3UUEyUkk0WVFqNEtaT2h6YXlzYkFXU2diYTZtN3ZvX0ZJMlZWd0diMGhNTC1uckdqM2xGaUhKdlY2VVJGWU1pRkZIZ1BNOV9DU0VUUHFSSWd3?oc=5

### 165. EX7 Capital

- 来源标题：EX7 Capital
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22EX7+Capital%22+com.ex7capital)
- 官方地址：[https://ex7capital.com/developers](https://ex7capital.com/developers)（官方产品页或代码库）
- 有效时间：2026-12-23（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.ex7capital
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据com.ex7capital公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于交易研究与执行工作流，让交易员或AI智能体调用行情、分析能力，并在有权限的情况下连接交易执行。
- 预期作用与价值：预期缩短从信息分析到交易决策的时间；对收益率、风险和执行质量的影响尚无可核验结论。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://ex7capital.com/developers

### 166. 摩根大通私人银行 第三代顾问AI平台

- 来源标题：摩根大通私人银行推出第三代顾问AI平台，整合超25个智能体
- 产品名称状态：描述性名称
- 产品分类：银行运营与客户服务
- 客户类型：TO B。公开标题或摘要出现机构侧信号（银行、顾问），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22%E6%91%A9%E6%A0%B9%E5%A4%A7%E9%80%9A%E7%A7%81%E4%BA%BA%E9%93%B6%E8%A1%8C+%E7%AC%AC%E4%B8%89%E4%BB%A3%E9%A1%BE%E9%97%AEAI%E5%B9%B3%E5%8F%B0%22+%E6%91%A9%E6%A0%B9%E5%A4%A7%E9%80%9A%E7%A7%81%E4%BA%BA%E9%93%B6%E8%A1%8C)
- 官方地址：暂未确认
- 有效时间：2026-12-23（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：移动支付网
- 摘要：该候选涉及银行业务，被识别为产品发布，成熟度暂定M3。当前判断依据移动支付网公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMiY0FVX3lxTE1VS2JqVXg5LUw5RTUxa3dvRWFvUE1leHJWa1Z4NzFLSGh0NlpaNDN6cDJENGhIVG1nLU5hTDhuZ09zanRLclJTZXd6NlNCZGtFYmR2S0xRVDd1R3A1cE5KdG5Bdw?oc=5

### 167. Etisalat Money UAE microloans from AED100

- 来源标题：Etisalat Money launches UAE microloans from AED100 with AI-powered credit checks
- 产品名称状态：明确产品名
- 产品分类：信贷与融资
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Etisalat+Money+UAE+microloans+from+AED100%22+Etisalat+Money)
- 官方地址：暂未确认
- 有效时间：2026-12-23（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：https://internationalfinance.com/
- 摘要：该候选涉及信贷，被识别为产品发布，成熟度暂定M3。当前判断依据https://internationalfinance.com/公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiwAFBVV95cUxPNHVGN2ptdFdHVlQzcmVaZXZTUEJiSGpyNWZfMGdyb2tMMW0zUkVzeHlpZnFibHBUdnNlOFd5T2hmZ052c2hKLW9mVGo1MnVzUDE0NnVyakJPOFlJNndRdWtnVWdIVVB0VnZCX0NJaWppOC0wdWRWYVVCSU1LcXVFSzdUYTNRT3QzNi0zMF9tYXB5MktYUjRzN0NUdm10emN2eDNocW1ScG1YMzhyTzNRVlFLbERVVk5hZHFxRlN1MFk?oc=5

### 168. CareCloud AI-Powered Compliance Platform Ahead of CMS Reforms Targeting $90 Billion in Taxpayer Savings

- 来源标题：CareCloud Launches AI-Powered Compliance Platform Ahead of CMS Reforms Targeting $90 Billion in Taxpayer Savings
- 产品名称状态：明确产品名
- 产品分类：风险合规与反欺诈
- 客户类型：TO B。公开标题或摘要出现机构侧信号（compliance），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22CareCloud+AI-Powered+Compliance+Platform+Ahead+of+CMS+Reforms+Targeting+%2490+Billion+in+Taxpayer+Savings%22+CareCloud)
- 官方地址：暂未确认
- 有效时间：2026-12-23（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：The Manila Times
- 摘要：该候选涉及风险与合规，被识别为产品发布，成熟度暂定M3。当前判断依据The Manila Times公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于合规、反洗钱、欺诈或审计检查，辅助识别异常、整理证据并生成待人工复核的结果。
- 预期作用与价值：预期降低重复审查工作量并缩短调查时间；不能据此认定系统可替代合规责任人。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMikwJBVV95cUxPSG14RHVjcGZhUWNfZVlndEVvdHpib3BCRmRjaFFpUnR6SFpZSEo1eDdqcGlTQzVGMVlLeTVEalk5MlVsdUdpVXNEblU3aExEWkpaQVE2MW9WUVVEbnBoQzJGdkRub1NHdFh1cTJ2aFFueEVMbmFodXhUMDhYUjFIVUM0LTE1QVcwT1EwYmhPc25JNm54N3YxTHFtRFpXajdEU2JhTE9VYUhnWGc4UkpEcFZrbC1haGhjdmlfRzExV3FQcVZFTmUxakdHcUx0anFFYTZOeEdyT1R0bDBjVW9oNm9HaG9ZdFJ1NnlMTU1XcXRlOEp5LWl5Q0JPNm40WlhwRnJqajJQVEhsVDYxOGgybDB5QdIBmAJBVV95cUxNc04wWjMwc0MxLWRoTkVGam5jX09kN3kweUtfSnpsUXNZWTNfcm1BSFVjLXNJSTZLVWE0emdSLUxQYllBS1drTVo0TjlZeHhqUjhvcE00LUZYSEp4XzdsZUZwYUtGS093WVM3emlqY2dadkZyYXpOSGp5VTVmWk5CSGlqR0hZUXNEc0w0NmxYR0JYcFJ0eG5xTWZ3SGs5Qmgwck5mTmw4WWpIT2hiM1VTTnlqd09LTHduanBRZXpqU29ic21obVRoN2tQRGt1ak1pYk9vcjlDaGV6WUpybTJiV2J0eWFYQmdDWlBCQlBfTWtRdy1mVjJ6bkVwS3FtMGNpM25PcFYwYm5IWVhsQkZXMFYxYVhrLTM3?oc=5 · https://news.google.com/rss/articles/CBMixAFBVV95cUxNN091UndxRTFhTXZXRF9lVTYxMWR2amQ1ay0waGtFQThwal84aUdJaHhXQlVQZWZsb0Q3Ulo2NnBCWEhNMGhfNExDOVlFdTNYOVJucEljZkMydjMyWU9JVzYwekNGRnBCTzkxWWhuNnBIOTBlVWk1SFVaOUw2XzlaVjY1U2tpeWRXWVR4dTJ2NTRMVjdHMEx6cWNuYko2cTdHRDRZTnh3QlQwbTRFOEh2NU1GMkpLQzNIczZpdjhNakFEcHc3?oc=5

### 169. Cinco Días 未公开名称AI产品

- 来源标题：El Banco Santander lanza una oferta de hasta 1.700 millones de euros para comprar el 10% de Santander Brasil que aún no tiene
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=El+Banco+Santander+lanza+una+oferta+de+hasta+1.700+millones+de+euros+para+comprar+el+10%25+de+Santander+Brasil+que+a%C3%BAn+no+tiene)
- 官方地址：[https://www.santander.com/](https://www.santander.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-23（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：58/100；审核状态：needs_review
- 发布者：Cinco Días
- 摘要：该候选涉及银行业务、金融机构，被识别为产品发布，成熟度暂定M3。当前判断依据Cinco Días公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiigJBVV95cUxNSm0tMkNnUFc1SlpBZ1I5WXR1U3I0d29BVG0zaVhZYkowTDZISGktUGcwVWkzMlA2dGk4LWhYaDUxdGhRRl90VDRYTmJIMXpUZGNLX25oTUpyb0JqX0Q1RGx0LWd5QnJDZV9EbWhMS3o0VDc0V0kweUllSHctS2dPZjdhTWFkMGhvcWh4bjJfWERwQlpubU9zRmFMdnRFLVFvUV9ETXh4eHA1X2JwanEzS1c0VG93QXhFSmk3SVY5TFJHWE9nTDJCbmFjc0pKNFBCczJnbjR1d3l2YVR0S1ZWcnBLY2JjTDQ4cWpKLV95M2J4d0hrS1JpVlJscG1ncS11T2V5cnpjTmJBUdIBngJBVV95cUxQZjhmejBzV0hNajFPa2ItX1AtamFSZHJVY3dHUlVpV29uQXdVbXpFYThNNGZSYlBTRVpJclk4UVZxOEFzMU5ObzRsU1JfaGpIbXdheFNnZnd1WTQ3dldWaXEtMFBBWm9qQmZodEkyNFI1NHRER181VnlPTjYyWE16VGd1czNtQmMzaU5tQzVxcGZiaGh6RWxZbDNpNEhpUXE4U0FzbnhpY0UyWHF1Mk1RR2IySnFEczNEU0VRTk0xMnJpSTdkbnlCN3JyZUFHZUdQSkZVb0Z2VnZuUXFVNDhxdnRweUZ2NTBvYkFJUmdjYk4wd0piOFFFZExLSW1ocnd5NVFnZHZoZF9jY3BzNUZ5Ujg5STFKZ2liQWJidURn?oc=5

### 170. i黑马 未公开名称Agentic AI系统

- 来源标题：MiniMax联合EDA研发芯片设计智能体；腾讯金融Personal Agent将于12月底推出；跨境大卖韶音科技被曝启动裁员…
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=MiniMax%E8%81%94%E5%90%88EDA%E7%A0%94%E5%8F%91%E8%8A%AF%E7%89%87%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93%EF%BC%9B%E8%85%BE%E8%AE%AF%E9%87%91%E8%9E%8DPersonal+Agent%E5%B0%86%E4%BA%8E12%E6%9C%88%E5%BA%95%E6%8E%A8%E5%87%BA%EF%BC%9B%E8%B7%A8%E5%A2%83%E5%A4%A7%E5%8D%96%E9%9F%B6%E9%9F%B3%E7%A7%91%E6%8A%80%E8%A2%AB%E6%9B%9D%E5%90%AF%E5%8A%A8%E8%A3%81%E5%91%98%E2%80%A6)
- 官方地址：暂未确认
- 有效时间：2026-12-23（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：i黑马
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据i黑马公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMiT0FVX3lxTE9HNXdlWGIyNGxLQ3ZLVjNubFdsNlpIWkl2Tm8xSXd6QUJ0NE1ndjlCWUlmN3BxdnF2cTJmSTBRazlkWXN5NjlqcjRNdzhoM0k?oc=5

### 171. CoinMarketCap 未公开名称AI产品

- 来源标题：Aave App lanza cuentas virtuales para transferencias bancarias en Estados Unidos
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Aave+App+lanza+cuentas+virtuales+para+transferencias+bancarias+en+Estados+Unidos)
- 官方地址：暂未确认
- 有效时间：2026-12-23（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：CoinMarketCap
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据CoinMarketCap公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMikgFBVV95cUxNY3hFVmgtcDUyai1rVFBGQkdLQ2FJalRQVGNWMHNUOEFlVG9ZSHVCZzhPaEFBT1BvOWJGRTFzVDRhMVdmRmdGYm5iX3lGdDlCZGRGVTI0UUxuUGoxSk1vb05yOUtWVTF1cnc2ZURWTEZWRW8wMUJQdGRsZTJQSXNBSFlwZUhrWFc0bEh2Wm5pU1hkdw?oc=5

### 172. Stripe Vault

- 来源标题：Stripe launches Vault to store payment credentials for human and AI agent purchases
- 产品名称状态：明确产品名
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Stripe+Vault%22+Stripe)
- 官方地址：[https://stripe.com/](https://stripe.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-22（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：98/100；审核状态：needs_review
- 发布者：Crypto Briefing
- 摘要：该候选涉及金融机构、支付，被识别为产品发布，成熟度暂定M3。当前判断依据Crypto Briefing公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMihgFBVV95cUxOeTAyS3U4QlYxX3hFNGJ4a29MZXgtQmNRNnprbG1LVnE3Y0ZjOUdacjZNY1UxeTlELUtITS15Rk9VcUZGNkxodm85U0dvcjF1aWRZcG54QWczYUc0TXlYdVh3Yjh1Tm93VEpjWTViZGwwZjBCMWZKaHR3U3NFNnpMSW51S0RGdw?oc=5

### 173. India Technology News 未公开名称AI产品

- 来源标题：Lentra Announces Next-Generation AI Platform for Banks to Enhance Credit Risk Management and Customer Interactions; Eyes Global Expansion
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务、信贷与融资、风险合规与反欺诈
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Lentra+Announces+Next-Generation+AI+Platform+for+Banks+to+Enhance+Credit+Risk+Management+and+Customer+Interactions%3B+Eyes+Global+Expansion)
- 官方地址：暂未确认
- 有效时间：2026-12-22（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：96/100；审核状态：needs_review
- 发布者：India Technology News
- 摘要：该候选涉及银行业务、信贷、风险与合规，被识别为商业合作，成熟度暂定M2。当前判断依据India Technology News公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi_AFBVV95cUxNd0dnLUJMZU80N1BrSjJmSV95OE5PdVFrQ3Mzdi11SjkyM1RlRWg3WnAwcHQ5VzE1VWhhclJMc1J3Q2ViWUV3RDBZcmd4THN0YzF4NjdNMXd3YWRjUVg2OFlaNzFTcGJ3SERfemh4SzZ4SVdjb3ZsQm9Sclc2YUdDZ3EzcTNWakFSQ0pTSGt3bU9LTlVYVndxbFpmNWZNbmNWcXZNWUY1Uko4SnpUWVUzZnphajkxd1F1RDg3R0hwamU1U3RoQktSNkFTQmhrY3RjVU0zc3hkRDJzNUV5emNtRXIwMVE3WVVLZlNmYnlacW5MbHVpNGN5OWpwZkc?oc=5

### 174. DJO2 IA finance checks

- 来源标题：DJO2 IA finance checks
- 产品名称状态：明确产品名
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22DJO2+IA+finance+checks%22+app.railway.up.jarvis-gateway-production-c03df2bc)
- 官方地址：[https://jarvis-gateway-production-c03df2bc.up.railway.app/leistungen](https://jarvis-gateway-production-c03df2bc.up.railway.app/leistungen)（官方产品页或代码库）
- 有效时间：2026-12-22（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：80/100；审核状态：needs_review
- 发布者：app.railway.up.jarvis-gateway-production-c03df2bc
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据app.railway.up.jarvis-gateway-production-c03df2bc公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://jarvis-gateway-production-c03df2bc.up.railway.app/leistungen

### 175. ai.ohmyfin/banking-intelligence

- 来源标题：ai.ohmyfin/banking-intelligence
- 产品名称状态：明确产品名
- 产品分类：银行运营与客户服务
- 客户类型：TO B。公开标题或摘要出现机构侧信号（bank），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22ai.ohmyfin%2Fbanking-intelligence%22+ai.ohmyfin)
- 官方地址：[https://mcp.ohmyfin.ai](https://mcp.ohmyfin.ai)（官方产品页或代码库）
- 有效时间：2026-12-22（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：80/100；审核状态：needs_review
- 发布者：ai.ohmyfin
- 摘要：该候选涉及银行业务，被识别为产品发布，成熟度暂定M3。当前判断依据ai.ohmyfin公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://mcp.ohmyfin.ai

### 176. Yahoo Finance 未公开名称Agentic AI系统

- 来源标题：SciSparc to Launch Its First Agentic AI-Powered Capital Markets Intelligence Product
- 产品名称状态：名称未公开
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=SciSparc+to+Launch+Its+First+Agentic+AI-Powered+Capital+Markets+Intelligence+Product)
- 官方地址：暂未确认
- 有效时间：2026-12-22（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：80/100；审核状态：needs_review
- 发布者：Yahoo Finance
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据Yahoo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于财富管理与资本市场中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：应用设计创新。创新点可能在智能体工作流设计，而非新的底层模型；是否显著优于常规自动化仍需产品细节或生产指标证明。
- 证据：https://news.google.com/rss/articles/CBMinAFBVV95cUxQMFdkMXpjWWlmQXZmQUJ6WWJDSmdzeWh2WHg0TTBVLWhJclpUVkRKN3VROXU3ZXNvdUxXZkJiRXYycXBRXzc1NUk1RG5ZM281MHVFMC1DQ0Z0MHp1a0hRMDVmRWxiSExsZW4xbXE0ZjZ0RTRNaEgzTXhtWUQtX0NxQXY1OW9KSnAwbFBXYnJ2M3k5RzVhTW5KMkIwZzA?oc=5 · https://news.google.com/rss/articles/CBMiuwFBVV95cUxQOG5ManJLYndZcFp2c2NRZFF6bU53SHUxNnhabHQwa1R5X1Z4cDR4YzVfaHI4ZUQtNTI2NkFEcDFzQUdnSktCQVdCT1JPUG9DeG82YVpvV0ZZdDBScXVma2FJSHdFZWVURkhPMlFzZHY3ZHJ1R2FaY0hKQ3RqdW1oOGZWVVkxYk1jdGdia1RFRWJCR2s2OERnNVhiMXRMS3NwMlVDRzUwUFVBWFhzWlNIQVZHWGhsZmM1dHpR?oc=5

### 177. Alexander Aviation Associates Insurance

- 来源标题：Alexander Aviation Associates Insurance
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Alexander+Aviation+Associates+Insurance%22+com.alexanderaviation)
- 官方地址：[https://www.alexanderaviation.com/mcp](https://www.alexanderaviation.com/mcp)（官方产品页或代码库）
- 有效时间：2026-12-22（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：68/100；审核状态：needs_review
- 发布者：com.alexanderaviation
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据com.alexanderaviation公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://www.alexanderaviation.com/mcp

### 178. Johal Insurance Brokers

- 来源标题：Johal Insurance Brokers
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Johal+Insurance+Brokers%22+com.johalinsurancebrokers)
- 官方地址：[https://johalinsurancebrokers.com/for-ai-agents](https://johalinsurancebrokers.com/for-ai-agents)（官方产品页或代码库）
- 有效时间：2026-12-22（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.johalinsurancebrokers
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据com.johalinsurancebrokers公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://johalinsurancebrokers.com/for-ai-agents

### 179. 亚洲日报 未公开名称AI产品

- 来源标题：人工智能支付时代来临，信用卡公司加速与代理商合作与基础设施建设
- 产品名称状态：名称未公开
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E6%94%AF%E4%BB%98%E6%97%B6%E4%BB%A3%E6%9D%A5%E4%B8%B4%EF%BC%8C%E4%BF%A1%E7%94%A8%E5%8D%A1%E5%85%AC%E5%8F%B8%E5%8A%A0%E9%80%9F%E4%B8%8E%E4%BB%A3%E7%90%86%E5%95%86%E5%90%88%E4%BD%9C%E4%B8%8E%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD%E5%BB%BA%E8%AE%BE)
- 官方地址：暂未确认
- 有效时间：2026-12-22（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：60/100；审核状态：needs_review
- 发布者：亚洲日报
- 摘要：该候选涉及支付，被识别为商业合作，成熟度暂定M2。当前判断依据亚洲日报公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于支付中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiVkFVX3lxTE9tdHF6Vlg4aEQxd3dtbk41SlhmRTROSEZQR1dSWC1LejlMaFFpSW9QdlRWYVlLR2RGdVZVMnhhdVNsY1Jia1BJeHU1enZMRG9mTmQzNlBn?oc=5

### 180. Razorpay ACE

- 来源标题：Razorpay Launches ACE, a Gateway to Agentic Commerce for 5,000+ Brands
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Razorpay+ACE%22+Razorpay)
- 官方地址：[https://razorpay.com/](https://razorpay.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-22（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：ANI News
- 摘要：该候选涉及金融机构，被识别为产品发布，成熟度暂定M3。当前判断依据ANI News公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向商户或零售经营场景，为商品、营销、客户交互或交易流程提供AI工具；具体开放能力需查看产品原文。
- 预期作用与价值：预期降低商户使用AI和连接经营系统的门槛；现有证据不足以证明销售转化或运营效率提升。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMiuwFBVV95cUxOQTN1ZE1LUUlES2VVMEdQaFZqYUVGVVpQM0k1SFRpZlM5VkZud2s4dVNaQnItd3ZGNW5CUFRlcTJqR1p3X2c2R2hEbGVNYmF1NVZwU1RXTHI0OWZzc1psU0F6b2p6R21TZHlZeGZhd3o3WFNadndwSzdaU2dRUFI4U0sxclVNZUlGVmN3TXBBd1prQkJOZmNfZDdGYk5zM0tpdDRlUjRrRl9GcUk3TWhValpjMzRXSktCZlBR?oc=5 · https://news.google.com/rss/articles/CBMirwFBVV95cUxNVXFudHEwNDRlSldTQkF5ejFqcGJhUHBURUdiWDc2OWdxaXNyYUpkV2pidHNzbWUwbkpUbTJodGZTampndEt6LUt2SGd5REp2Tlk0RncyVGNnanUzVDB3eWY3Rl8yLXhOZEVENE9aNEJNMEhfU3dKWGdDQjN6Rjd0Vk0wcHpsdWRUakhmQmRxMWwwX0dDeDNmMnRTbm9teVhiNDh0ZWdNVnZ2aTFMZWR30gGvAUFVX3lxTE1VcW50cTA0NGVKV1NCQXl6MWpwYmFQcFRFR2JYNzY5Z3Fpc3JhSmRXamJ0c3NtZTBuSlRtMmh0ZlNqamd0S3otS3ZIZ3lESnZOWTRGdzJUY2dqdTNUMHd5ZjdGXzIteE5kRUQ0T1o0Qk0wSF9Td0pYZ0NCM3pGN3RWTTBwemx1ZFRqSGZCZHExbDBfR0N4M2YydFNub215WGI0OHRlZ01WdnZpMUxlZHc?oc=5

### 181. Territorio Fintech 未公开名称AI产品

- 来源标题：BBVA lanza transferencias en el mismo día en 100 divisas e integra IA para impulsar la internacionalización de las pymes
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=BBVA+lanza+transferencias+en+el+mismo+d%C3%ADa+en+100+divisas+e+integra+IA+para+impulsar+la+internacionalizaci%C3%B3n+de+las+pymes)
- 官方地址：[https://www.visa.com/](https://www.visa.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-22（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：40/100；审核状态：needs_review
- 发布者：Territorio Fintech
- 摘要：该候选涉及金融机构，被识别为产品发布，成熟度暂定M3。当前判断依据Territorio Fintech公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融机构中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMimwFBVV95cUxPVmY2LWw1REpOLW14U2hVS1R5TjZzUmhsTjRoM0p0OFk2aGRXWmxvVmNzSDRSYW1fbDlKamxYUFV3RWZGUmdpRWR0Zm5qNDlqbzFDakZ2XzMtUXBvMnMzOWh0TUh2YVNkWGRYRGFuTkwzSXV1YkhXa2JiZEdMYUloNm91LXRxU0NoWm52dVhnd2xzNVl2bnVadV9NUQ?oc=5

### 182. Arageek 未公开名称AI产品

- 来源标题：Moneymoon Raises $6M Series A to Scale Saudi Peer-to-Peer Lending
- 产品名称状态：名称未公开
- 产品分类：信贷与融资
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Moneymoon+Raises+%246M+Series+A+to+Scale+Saudi+Peer-to-Peer+Lending)
- 官方地址：暂未确认
- 有效时间：2026-12-22（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：40/100；审核状态：needs_review
- 发布者：Arageek
- 摘要：该候选涉及信贷，被识别为规模化应用，成熟度暂定M5。当前判断依据Arageek公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMilgFBVV95cUxNWkRWY3ZocVJIUWV0dExGM2RNTHd2NEZHWXNxMUo3VmFtYUtHbjZGV0RVNk80aWNDRlFfaWY4SzBHT3hmNVMyYVI4VTVicTdqb2dERks3WGxSYWs5YlpVWkwwai1NbTZ1SGNVdWpUNTEwSkpRRlh3Y05BbU1ENHRSNU5oR2xiWDZpREdDRWZDYW1zN0VJRlE?oc=5

### 183. Daybreak

- 来源标题：韓国のKB金融、OpenAIの「Daybreak」導入…AX・セキュリティを同時強化
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Daybreak%22+BigGo+%E3%83%95%E3%82%A1%E3%82%A4%E3%83%8A%E3%83%B3%E3%82%B9)
- 官方地址：暂未确认
- 有效时间：2026-12-22（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：BigGo ファイナンス
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据BigGo ファイナンス公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMidEFVX3lxTE1ya2pXNWE1ME82ajFZLXNlcVNQQVNEbFNHNk1PUVdOdlF2TVZMT0lrUU1SQ3hUWmNXUmtLUEpLOXhCeGlvM3JlLW85ZW5NOVU0OGNkTERMVVRPU3pFdEpZNlRYeGd2UWtXMC1lS29Yd1ZSWVBQ?oc=5

### 184. 腾讯首个金融Personal Agent将于12月底 财经新闻Financial News

- 来源标题：腾讯首个金融Personal Agent将于12月底推出财经新闻Financial News
- 产品名称状态：描述性名称
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22%E8%85%BE%E8%AE%AF%E9%A6%96%E4%B8%AA%E9%87%91%E8%9E%8DPersonal+Agent%E5%B0%86%E4%BA%8E12%E6%9C%88%E5%BA%95+%E8%B4%A2%E7%BB%8F%E6%96%B0%E9%97%BBFinancial+News%22+%E8%85%BE%E8%AE%AF%E9%A6%96%E4%B8%AA%E9%87%91%E8%9E%8DPersonal+Agent%E5%B0%86%E4%BA%8E12%E6%9C%88%E5%BA%95)
- 官方地址：暂未确认
- 有效时间：2026-12-22（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：AASTOCKS.com
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据AASTOCKS.com公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMikgFBVV95cUxOV25IdjlDajktVk9UMEZ3X09tNzdvUjN2M0NKRmZhYVhORXBVN0tYY2lzbm9FamVscDQ4d2t0YkFFMmZfUHFPeU5waG1WQktLTnMtMGxXUHgwYkQ3VlN5c242Q0NzakM0M3RZcU4yWkE1bTJpZWI3UFRuZ1dPWTVqakc2S3JRbG4tMjgyQnJweUhSUQ?oc=5

### 185. 腾讯首个金融Personal Agent将于12月底 有App

- 来源标题：腾讯首个金融Personal Agent将于12月底推出 有App
- 产品名称状态：描述性名称
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22%E8%85%BE%E8%AE%AF%E9%A6%96%E4%B8%AA%E9%87%91%E8%9E%8DPersonal+Agent%E5%B0%86%E4%BA%8E12%E6%9C%88%E5%BA%95+%E6%9C%89App%22+%E8%85%BE%E8%AE%AF%E9%A6%96%E4%B8%AA%E9%87%91%E8%9E%8DPersonal+Agent%E5%B0%86%E4%BA%8E12%E6%9C%88%E5%BA%95)
- 官方地址：暂未确认
- 有效时间：2026-12-22（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：凤凰网
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据凤凰网公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiTEFVX3lxTE1NcEdOZHFCUGwwbk90blZJcjBkRGthNW5JTEdUcmh2NkFNUU9TLWkySDFWbUtva3dTMEVXb1ZxRHFSTmF0Yy0xTWtsU3U?oc=5 · https://news.google.com/rss/articles/CBMiTEFVX3lxTFBuRnBjd3VVUzhBZXZpWEVOYTZ1VWtQU3g4VzUwdEtiVjNvNk1pMTh2UmZiQW50NW5yenZyakc0UjJtTlRPSVRVd09YdlQ?oc=5 · https://news.google.com/rss/articles/CBMiowFBVV95cUxOS0JtREhFSmhvT0M4aDlLbk1sRVZaNjdFOURRX0hOXzBGV1BTOXktQjk3QXJoY1NOZVBwN3JYbDl1MkY1VXpMNVBHLUlKWjloS1J2MUI4Tk03cUYwNldYdVZCN2Fkc09BdXpwaGZjdHBjUDhLeXhxeEZKa3pBVVFDNDhab05kRU5IX0JyZ2hlYnRyMjIxaXhSd05wdmc1RnFYaWVV?oc=5

### 186. Yahoo Finance 未公开名称AI产品

- 来源标题：Mutual of Enumclaw Selects ZestyAI's ZORRO Discover™ to Advance Its Growth Strategy
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Mutual+of+Enumclaw+Selects+ZestyAI%27s+ZORRO+Discover%E2%84%A2+to+Advance+Its+Growth+Strategy)
- 官方地址：暂未确认
- 有效时间：2026-12-22（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：22/100；审核状态：needs_review
- 发布者：Yahoo Finance
- 摘要：该候选涉及金融科技，被识别为客户部署，成熟度暂定M3。当前判断依据Yahoo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMipAFBVV95cUxNTzZ1WFFoMWFhbG9qcWNoZ3BiRzlIRVBQN29ROEItLXRDZVduRm5SZUE3NWZOQ3RJVElOZktMMEo1RV9yQ21QMjVCVk5kQ3NCM1RxY1lpdnBRWHRwRjNlUDFuWVpqaFNDa0o0Sjctd3ZSdG9GdVI3WXR6eUNLVnRZNkpZcS0wbnNsR1RxeUpCMV9VM0EwNzBoNDk4LVZIREhrcC1TVw?oc=5

### 187. JPMorgan AI Agents

- 来源标题：JPMorgan Launches AI Agents: Can Wealth Management Growth Accelerate?
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22JPMorgan+AI+Agents%22+JPMorgan)
- 官方地址：[https://www.jpmorgan.com/](https://www.jpmorgan.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-21（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：98/100；审核状态：needs_review
- 发布者：Yahoo Finance
- 摘要：该候选涉及金融机构、财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据Yahoo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融机构、财富管理与资本市场中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMinwFBVV95cUxNUjM4dENxQ0pNYWpyWG14anVZM3Q1Yy1fczZTZ0pqMHU2QW9QanB1N2V0ZDU5Z3pvSGFxU183dWJUTkpkQm5VaWR0dzFLZkl3TGg3eUlzRmdjdUtjUE9CMEVLUkFqX2dvNUxnQ0RZQUlxRmkycks1ZTFJUFpUV2U5a1hrem1WNjdudXlsQW9YZzBFZ3o0Vmt5QWhBa0JyLVk?oc=5

### 188. DIB 未公开名称Agentic AI系统

- 来源标题：DIB Partners with Microsoft and HCLTech to Explore Agentic AI Across Banking Operations
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：TO B。公开标题或摘要出现机构侧信号（banking operations），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=DIB+Partners+with+Microsoft+and+HCLTech+to+Explore+Agentic+AI+Across+Banking+Operations)
- 官方地址：暂未确认
- 有效时间：2026-12-21（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：80/100；审核状态：needs_review
- 发布者：Convergence Now
- 摘要：该候选涉及银行业务，被识别为商业合作，成熟度暂定M2。当前判断依据Convergence Now公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：应用设计创新。创新点可能在智能体工作流设计，而非新的底层模型；是否显著优于常规自动化仍需产品细节或生产指标证明。
- 证据：https://news.google.com/rss/articles/CBMiywFBVV95cUxPUGJHODh6R2daY01VWGNvVUMzbFpMZGtWdVVJSFdqY0NVNFpBVDJpUWJ2TndiR1M2UThRVEVxd1pzdFFEQWdpQ0NaWW52UURTQUhQSkVpR3JzMHNvdG0zMmw3VTVpc19FQWlsa0Vvdm5zY2RvQ1lmRWl6QlJFTXRTV01PYVJ6d1Z2WlRTTE92UFRfb0RkdmVzYnM2Rk1jSWRmMTRlUm1lRjZ0aVFFWEphRHlvdE56SEhUbm9iOUtZWEZfRU1DeWpGc0xXUQ?oc=5

### 189. Lentra Ambitious AI Roadmap For Banks

- 来源标题：Lentra Unveils Ambitious AI Roadmap For Banks, Can ‘Living Loans’ Transform India’s Credit Landscape?
- 产品名称状态：明确产品名
- 产品分类：银行运营与客户服务、信贷与融资
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Lentra+Ambitious+AI+Roadmap+For+Banks%22+Lentra)
- 官方地址：暂未确认
- 有效时间：2026-12-21（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：78/100；审核状态：needs_review
- 发布者：Free Press Journal
- 摘要：该候选涉及银行业务、信贷，被识别为产品发布，成熟度暂定M3。当前判断依据Free Press Journal公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi0wFBVV95cUxQcWRTZC1FbWdlcU9hV01CWXBKV3JqV2hTRnQtaXRsa2tvZ25BT2xXWWgwdkw0X3FnVWFja1VpSVRTa19NMDVaMC1BaHFjdExBcHdVeTkzVWozdzhjd2w5Nk9TZW00cVRKV255enh5V1RxSjJYVG42TmtIaVhEVWdpcTZxNVdKbXl0aDlUQWVlcDU0cFpWT2hTQVZtc0JTd1ZKRWtFakh3YkpvMC1TOUZMWVU4dzZrOU1sTFJkOHh4R0dYLTlxa2JwSUJXQzNNSy1QTW1F0gHYAUFVX3lxTE9rXzMzWFgxTGl0djZSeDlObjdEcmFrdkZpRjRHWnVRcTEzR1VfQV9zZ2ZnQU81MmhkNG1pTXZUQzZNek16UUwyTEhKaF9BYlo2amJ3aWtOX3VabzY4WXlpNkdHM0tRTUZPZnJ1cFB1Z2Qzcy1TbW9hN1h5aVhPTlhEbVJFODRTV1hrc3dVM2dzVnNQbEh5UVhNdWE1MmhUNUVYM2Q0eUxSR2UwNjZ3cUE0S1RRSklsUmVsUko3Sktjd1VjeFlfeGVEZ2Vnc0F4eldUYzdNby1fVA?oc=5

### 190. SnapTrade Trading

- 来源标题：SnapTrade Trading
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22SnapTrade+Trading%22+com.snaptrade)
- 官方地址：[https://registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io)（官方产品页或代码库）
- 有效时间：2026-12-21（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.snaptrade
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据com.snaptrade公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于交易研究与执行工作流，让交易员或AI智能体调用行情、分析能力，并在有权限的情况下连接交易执行。
- 预期作用与价值：预期缩短从信息分析到交易决策的时间；对收益率、风险和执行质量的影响尚无可核验结论。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://registry.modelcontextprotocol.io

### 191. 新华网客户端 未公开名称AI产品

- 来源标题：中国银联正式启动智能体支付开放合作计划——安全筑基、开放赋能 共建智能互联新生态
- 产品名称状态：名称未公开
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%E4%B8%AD%E5%9B%BD%E9%93%B6%E8%81%94%E6%AD%A3%E5%BC%8F%E5%90%AF%E5%8A%A8%E6%99%BA%E8%83%BD%E4%BD%93%E6%94%AF%E4%BB%98%E5%BC%80%E6%94%BE%E5%90%88%E4%BD%9C%E8%AE%A1%E5%88%92%E2%80%94%E2%80%94%E5%AE%89%E5%85%A8%E7%AD%91%E5%9F%BA%E3%80%81%E5%BC%80%E6%94%BE%E8%B5%8B%E8%83%BD+%E5%85%B1%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BA%92%E8%81%94%E6%96%B0%E7%94%9F%E6%80%81)
- 官方地址：暂未确认
- 有效时间：2026-12-21（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：60/100；审核状态：needs_review
- 发布者：新华网客户端
- 摘要：该候选涉及支付，被识别为商业合作，成熟度暂定M2。当前判断依据新华网客户端公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：应用设计创新。创新点主要在应用设计：让AI从给出建议进一步连接受控的交易或执行流程；自主程度和安全边界仍需核验。
- 证据：https://news.google.com/rss/articles/CBMimgFBVV95cUxQNUNzR3YyYVlud3NGUTBSdGIxUW1ValNHbGRUNklkVDlwTkNSWkN0UlpwN1M0c0tfQWJUeTIyUzEwbXZKVnlIc3hZaG9ibXlVR2ROWEgwMzdKREtiNjZVd2k5dkZqR2JqcjVhaXZpZzRSRHI1TXFwX012THA0ZWtJRklkenUtV3ZRQnBZbl96ZkFoaWNNbVNUSFBR?oc=5

### 192. 投诉预防

- 来源标题：借助“投诉预防”AI智能体，提前解决保险客户的不便
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22%E6%8A%95%E8%AF%89%E9%A2%84%E9%98%B2%22+%EB%A7%A4%EC%9D%BC%EA%B2%BD%EC%A0%9C)
- 官方地址：暂未确认
- 有效时间：2026-12-21（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：60/100；审核状态：needs_review
- 发布者：매일경제
- 摘要：该候选涉及保险，被识别为客户部署，成熟度暂定M3。当前判断依据매일경제公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMiXEFVX3lxTE9GY2N3OGlpc0ViWHd2QTFURTVFZmM0RXZyNERwd0VpZVhSZWtwSzhPNkpHQmpCWlAwTHZqTE43VHc4dVpINzdnaGlQSXFPVHpCUUJxekVydVFuSzB3?oc=5

### 193. HKMA push

- 来源标题：HKMA launches push to bolster banks’ AI defences against cyberattacks
- 产品名称状态：描述性名称
- 产品分类：银行运营与客户服务
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22HKMA+push%22+HKMA)
- 官方地址：暂未确认
- 有效时间：2026-12-21（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：South China Morning Post
- 摘要：该候选涉及银行业务，被识别为产品发布，成熟度暂定M3。当前判断依据South China Morning Post公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMixgFBVV95cUxNS01tV1RqU0kwa1JYbGZKVmFpQThObDRNYU96TWlMNnM3bUw2ZGI1R05OdWNqUnV1S1l1ajVQTkI2VWRPdld3Q2ItYm5NLW1PSEZvT3RLMVhSRElLbzM0UFFOYzd4aVVQbjJuUlN3Wk1BNTExOUluZlMxcnhjSXhfN1Rlc0tsZUxfbHg0RUhoZUhzZ29VTXh5b1pUWFl0MmQ5eUFnMEZ0WUxCdVlpUUJ1RVNEUzU0SzE3RWt6SDFKMUwxTUtEalHSAcYBQVVfeXFMT21EMTRlbzh6cnoxejk1SmVZcW13OWZMUDU3YWFZV3AyaXlIeFdFYnRqMUJSbGM1bmlJQU1IRXdreTZQX0c5bVR2VlVKbi0tSkJKLV93SVBvX0J2NFg3a1dSbjczaWhSRGswWGtjZVN2ZldUa2JuNFVqc1ZKN0hNVHRSSHJUNEFSbk4tWVdNMFpwVW9UaTZmbmxFWTU4WVRnQWY4dWdnYVI4V0haRS0teHZiSVdDeGFnQ3U0VXZYUldwOEVEMEdn?oc=5

### 194. Livemint 未公开名称AI产品

- 来源标题：YES BANK CIO on scaling enterprise AI beyond isolated deployments
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：TO B。公开标题或摘要出现机构侧信号（bank、enterprise），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=YES+BANK+CIO+on+scaling+enterprise+AI+beyond+isolated+deployments)
- 官方地址：暂未确认
- 有效时间：2026-12-21（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：60/100；审核状态：needs_review
- 发布者：Livemint
- 摘要：该候选涉及银行业务，被识别为客户部署，成熟度暂定M3。当前判断依据Livemint公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiygFBVV95cUxNOW1hVXlUb0VLQXJwMGJTLTRWMzBaUXBTQl84Wk5kQ2cyUVE0R2pHNjNiRzhkLV9SRDNXVTA5WkpObVJhbDRraHNSNHZTUkViUzVoTEhkM0RZeDFwUHA3dUlxcVRLa29rWWptUVdDN2JXZGpzNzZwRVdlY0ZvRFJMMGhEbC0zMXc2MlBGNFZ4WkExaTdGQ0NXTHRsczdLMEZsUVBIUERsbGVINFI5VlRPR2U0UzljMnlvUGxBTmNJd0RrN3I1bU5DMGlB?oc=5

### 195. Moomoo 未公开名称AI产品

- 来源标题：高知特推出面向甲骨文的智能体财务转型方案，将OpenAI引入企业财务团队
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：TO B。公开标题或摘要出现机构侧信号（企业），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%E9%AB%98%E7%9F%A5%E7%89%B9%E6%8E%A8%E5%87%BA%E9%9D%A2%E5%90%91%E7%94%B2%E9%AA%A8%E6%96%87%E7%9A%84%E6%99%BA%E8%83%BD%E4%BD%93%E8%B4%A2%E5%8A%A1%E8%BD%AC%E5%9E%8B%E6%96%B9%E6%A1%88%EF%BC%8C%E5%B0%86OpenAI%E5%BC%95%E5%85%A5%E4%BC%81%E4%B8%9A%E8%B4%A2%E5%8A%A1%E5%9B%A2%E9%98%9F)
- 官方地址：暂未确认
- 有效时间：2026-12-21（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：Moomoo
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据Moomoo公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMitwFBVV95cUxNSllCaXRkRThyQXJ2TVozX1d3VHZ5eFRBM2tpcjFlai00QWJxRkFWbC11Um9xeVV3bk5Qd09obFY5ZFp3UUhhaVV1SFdBaXlhZnZqNTczR3dtc2NTSnVOcDdIUWh2aU9KTVExdkNVUC15Y2tsbkwtVloxM3lOQWk5aXp0ci1fQmhUclhNQ253Vk1DS1JPc0oycHRaSzRPU2w1bzdEZm1YeHpPTGs1QVBWMVp5NXRIZVE?oc=5

### 196. SecondSight

- 来源标题：SecondSight
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22SecondSight%22+com.secondsight-trading)
- 官方地址：[https://secondsight-trading.com](https://secondsight-trading.com)（官方产品页或代码库）
- 有效时间：2026-12-19（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：80/100；审核状态：needs_review
- 发布者：com.secondsight-trading
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据com.secondsight-trading公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于交易研究与执行工作流，让交易员或AI智能体调用行情、分析能力，并在有权限的情况下连接交易执行。
- 预期作用与价值：预期缩短从信息分析到交易决策的时间；对收益率、风险和执行质量的影响尚无可核验结论。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://secondsight-trading.com

### 197. Amber Finance

- 来源标题：Amber Finance
- 产品名称状态：明确产品名
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Amber+Finance%22+com.amberstocks)
- 官方地址：[https://github.com/Talyen/amber](https://github.com/Talyen/amber)（官方产品页或代码库）
- 有效时间：2026-12-19（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.amberstocks
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据com.amberstocks公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://github.com/Talyen/amber

### 198. Homo Universalis — Wing III Sovereign Commerce: x402 v2, Stripe/Tempo MPP, Escrow & Pacioli

- 来源标题：Homo Universalis — Wing III Sovereign Commerce: x402 v2, Stripe/Tempo MPP, Escrow & Pacioli
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Homo+Universalis+%E2%80%94+Wing+III+Sovereign+Commerce%3A+x402+v2%2C+Stripe%2FTempo+MPP%2C+Escrow+%26+Pacioli%22+ai.homouniversalis)
- 官方地址：[https://homouniversalis.ai/.well-known/mcp-commerce.json](https://homouniversalis.ai/.well-known/mcp-commerce.json)（官方产品页或代码库）
- 有效时间：2026-12-19（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：ai.homouniversalis
- 摘要：该候选涉及金融机构，被识别为产品发布，成熟度暂定M3。当前判断依据ai.homouniversalis公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向商户或零售经营场景，为商品、营销、客户交互或交易流程提供AI工具；具体开放能力需查看产品原文。
- 预期作用与价值：预期降低商户使用AI和连接经营系统的门槛；现有证据不足以证明销售转化或运营效率提升。
- 创新判断：可能存在实质创新。公开文字明确提到面向智能体的协议或跨系统接口，属于可能的基础设施创新；开放程度和实际采用情况仍需核验。
- 证据：https://homouniversalis.ai/.well-known/mcp-commerce.json

### 199. Pasquale Pillitteri 未公开名称AI产品

- 来源标题：Nvidia lanza Nemotron Cascade 3, modelo de código de 30B con licencia OpenMDW
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Nvidia+lanza+Nemotron+Cascade+3%2C+modelo+de+c%C3%B3digo+de+30B+con+licencia+OpenMDW)
- 官方地址：暂未确认
- 有效时间：2026-12-19（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：22/100；审核状态：needs_review
- 发布者：Pasquale Pillitteri
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据Pasquale Pillitteri公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMilwFBVV95cUxNc0MzaTdiMVJZRlRYU2FyNndCZ1BiandpTEdjRUVzeHhfbi1SUERhNDBGamZKeV9Wa29MVnNBYV9xV19IUDU1ekY2TDdaaGd0MndTMmJJcGQ1NXhkU1pZR2MxOTVnVVVsaDE1bFpPWktlOWxIVXZBM3lkOVpBR2thMHpVbWk1YW5XQWNPNF94RExsczNtWHAw?oc=5

### 200. Business Wire 未公开名称AI产品

- 来源标题：First Rate Announces Investment and Strategic Partnership with governr to Bring Continuous AI Risk Assurance to Wealth Managers and Banks
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务、保险、投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=First+Rate+Announces+Investment+and+Strategic+Partnership+with+governr+to+Bring+Continuous+AI+Risk+Assurance+to+Wealth+Managers+and+Banks)
- 官方地址：暂未确认
- 有效时间：2026-12-18（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：96/100；审核状态：needs_review
- 发布者：Business Wire
- 摘要：该候选涉及银行业务、保险、财富管理与资本市场，被识别为商业合作，成熟度暂定M2。当前判断依据Business Wire公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMinwJBVV95cUxOVlN1QWNFX0w4eUJpcHhFQUl6d0VXTnNZd0dXUTRsVVJhcGVVYW43eTdoMll2OExjMlAwcjBPbVpUTXg5aFlYaDFpVk5COElCZmw2NHRaQ0xiSTc2UXVKQ3hVWEVUekM5R21MYmF6Umxvd0o0T1RkYUNOLVBNNzRIMkFaVFhnTEcySmpwelpLLUphc25nZEltTE94RlY4ck1QclpJOU81M25IZjNKc3RqS0tzYWxCVDV2OWxSRHJyVE9weWlJU0NjYk44YU5hdHYyeUR1X2k0cnF0Q1RWc0ZpNnIydWVBOTgta1NCU2Q0NmFMQkxpUXRrSXhFVlJqVF9WNWR6a1BWZ2FTX3F6MFZIN1NBbkNQMUh5Rlp3NE5Vbw?oc=5

### 201. Ada Çetin Sigorta Aracılık

- 来源标题：Ada Çetin Sigorta Aracılık
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Ada+%C3%87etin+Sigorta+Arac%C4%B1l%C4%B1k%22+com.adacetinsigorta)
- 官方地址：[https://www.adacetinsigorta.com/en/get-a-quote?utm_source=mcp-registry&utm_medium=mcp-dizin](https://www.adacetinsigorta.com/en/get-a-quote?utm_source=mcp-registry&utm_medium=mcp-dizin)（官方产品页或代码库）
- 有效时间：2026-12-18（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.adacetinsigorta
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据com.adacetinsigorta公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://www.adacetinsigorta.com/en/get-a-quote?utm_source=mcp-registry&utm_medium=mcp-dizin

### 202. The Paypers 未公开名称AI产品

- 来源标题：AppZen expands Mastercard partnership for AI card spend auditing
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=AppZen+expands+Mastercard+partnership+for+AI+card+spend+auditing)
- 官方地址：[https://www.mastercard.com/](https://www.mastercard.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-18（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：60/100；审核状态：needs_review
- 发布者：The Paypers
- 摘要：该候选涉及金融机构，被识别为商业合作，成熟度暂定M2。当前判断依据The Paypers公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融机构中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3639074a2d43cf9f136c806c787125&url=https%3a%2f%2fthepaypers.com%2fpayments%2fnews%2fappzen-expands-mastercard-partnership-for-ai-card-spend-auditing&c=17594329362902021257&mkt=en-us

### 203. MarketScreener España 未公开名称AI产品

- 来源标题：Google lanza el modelo de inteligencia artificial Gemini Helium
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Google+lanza+el+modelo+de+inteligencia+artificial+Gemini+Helium)
- 官方地址：暂未确认
- 有效时间：2026-12-18（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：42/100；审核状态：needs_review
- 发布者：MarketScreener España
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据MarketScreener España公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiuwFBVV95cUxOTWVvSEhwd25DV0h3SzhCcGFaYTBTdmxWdEZGZ0U2Tk9tSlZBX29hYlFqTDhfVzVYd2NDY1ptNUs2OFppMWdSUHVXWlIxMGRadXRBWjJvYVBNSmtGNGtfbEhoSFFxMFpaWmFiVFhMSDA4TTl1QlI2Vm01YVVGUjJTTE1DYnh0RTZ2ZHZpWjRvRWRkeGZNb0RQbUJsSi1wQVZITDNnMmYzM2UtNmNCSjFTdmNwWXRha0ZOYUpz?oc=5

### 204. Zacks.com on MSN 未公开名称Agentic AI系统

- 来源标题：NU's AI Agents Debut: Will Nubank Transform Digital Banking?
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=NU%27s+AI+Agents+Debut%3A+Will+Nubank+Transform+Digital+Banking%3F)
- 官方地址：暂未确认
- 有效时间：2026-12-17（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：100/100；审核状态：needs_review
- 发布者：Zacks.com on MSN
- 摘要：该候选涉及银行业务，被识别为产品发布，成熟度暂定M3。当前判断依据Zacks.com on MSN公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b363906a95746738f0a749a9127621c&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fnus-ai-agents-debut-will-nubank-transform-digital-banking%2far-AA2jOhEJ&c=14706380467730789592&mkt=en-us

### 205. InfiniteWatch Insurance AI Agent That Serves Customers' Personal AI Agents

- 来源标题：InfiniteWatch Launches an Insurance AI Agent That Serves Customers' Personal AI Agents
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22InfiniteWatch+Insurance+AI+Agent+That+Serves+Customers%27+Personal+AI+Agents%22+InfiniteWatch)
- 官方地址：暂未确认
- 有效时间：2026-12-17（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：100/100；审核状态：needs_review
- 发布者：PR Newswire
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据PR Newswire公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMi2AFBVV95cUxPM3VoY052UV9mbVdmeXlIbGxzdGszX05HbUxpamt0aW5fUHZ4ZURvUkhMdUwwT1hEbVZlTE5YV1IxUkN5bHNPLUEtUWduYXc1UGV2SF9kNXZlV0pYQWRCZjc4REdGNjVaaTZieW43NnpkV3BsSjNqQ2RJeFZ5SlczS1JRbWYyRmlCU3JtSklaRzVTQlRBMmsybW9hQXpzUlRTb2tuWWZwbmNmTlRoRlF6c3pCV1daRGFPd2taRGgtc1RYOWRCNjVKa3Z4TlZLcENpd0RQLTBLQzk?oc=5

### 206. Klarus financial services and insurance AI practice

- 来源标题：Klarus launches financial services and insurance AI practice
- 产品名称状态：描述性名称
- 产品分类：保险、金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Klarus+financial+services+and+insurance+AI+practice%22+Klarus)
- 官方地址：暂未确认
- 有效时间：2026-12-17（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：78/100；审核状态：needs_review
- 发布者：The Paypers
- 摘要：该候选涉及金融科技、保险，被识别为产品发布，成熟度暂定M3。当前判断依据The Paypers公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMipAFBVV95cUxNXzlGbG0yY1NRbFZrYTRWUE5kVUpaWlpicENTX3V1NldKSE9Ca3lHNWg3Y2NPTjNiTFoxSkdDRURnSGpSNDgyT3VsNWFWX0NjYnBPd19nWklma09wV2JmdlY5V29pb1BxSnZzUkFhTERpNWtYYjJjYWZhSjhpaG5teGpBRWlMRFk0NzhNWHNvQWNYaFlhX18tYkp5OEFwMzZrZlBkNg?oc=5

### 207. Payments Desk

- 来源标题：Payments Desk
- 产品名称状态：明确产品名
- 产品分类：支付与钱包
- 客户类型：TO B。公开标题或摘要出现机构侧信号（merchant），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Payments+Desk%22+com.kavyabuilds.mcp)
- 官方地址：[https://mcp.kavyabuilds.com/payments](https://mcp.kavyabuilds.com/payments)（官方产品页或代码库）
- 有效时间：2026-12-17（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.kavyabuilds.mcp
- 摘要：该候选涉及支付，被识别为产品发布，成熟度暂定M3。当前判断依据com.kavyabuilds.mcp公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://mcp.kavyabuilds.com/payments

### 208. McpStamp Cyber Insurance Underwriting Gate MCP

- 来源标题：McpStamp Cyber Insurance Underwriting Gate MCP
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22McpStamp+Cyber+Insurance+Underwriting+Gate+MCP%22+com.mcpstamp.www)
- 官方地址：[https://www.mcpstamp.com/free-servers/cyber-insurance-underwriting-mcp/](https://www.mcpstamp.com/free-servers/cyber-insurance-underwriting-mcp/)（官方产品页或代码库）
- 有效时间：2026-12-17（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.mcpstamp.www
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据com.mcpstamp.www公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：可能存在实质创新。公开文字明确提到面向智能体的协议或跨系统接口，属于可能的基础设施创新；开放程度和实际采用情况仍需核验。
- 证据：https://www.mcpstamp.com/free-servers/cyber-insurance-underwriting-mcp/

### 209. Unite.AI 未公开名称AI产品

- 来源标题：Effective AI 获 $1,000 万种子轮融资，拟为保险公司打造受治理的平台
- 产品名称状态：名称未公开
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Effective+AI+%E8%8E%B7+%241%2C000+%E4%B8%87%E7%A7%8D%E5%AD%90%E8%BD%AE%E8%9E%8D%E8%B5%84%EF%BC%8C%E6%8B%9F%E4%B8%BA%E4%BF%9D%E9%99%A9%E5%85%AC%E5%8F%B8%E6%89%93%E9%80%A0%E5%8F%97%E6%B2%BB%E7%90%86%E7%9A%84%E5%B9%B3%E5%8F%B0)
- 官方地址：暂未确认
- 有效时间：2026-12-17（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：60/100；审核状态：needs_review
- 发布者：Unite.AI
- 摘要：该候选涉及保险，被识别为商业合作，成熟度暂定M2。当前判断依据Unite.AI公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMinAFBVV95cUxOazNkTGJWMUNjbXVGWmx4dTZ1YUw4dWoydDd1UjM5Yzg3VEc3NlY0M1NJSi12eFM3SExrb3JGR2NjZmR5dGc1aThEeEUwN3ZOZTE4b3hIS0V4bVVvRU9XaE9yZFBTY0pHT2NqdTVWT2J0NmN3ZDhmZmh0ZzJHRk5xbzJDd0pRWUJXV2ZzOXRkTVcxaUxFRDk1Yk9jcnY?oc=5

### 210. J.P. Morgan Private Bank Latest AI Assistant

- 来源标题：J.P. Morgan Private Bank Launches Latest AI Assistant
- 产品名称状态：明确产品名
- 产品分类：银行运营与客户服务
- 客户类型：TO B。公开标题或摘要出现机构侧信号（bank），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22J.P.+Morgan+Private+Bank+Latest+AI+Assistant%22+J.P.+Morgan+Private+Bank)
- 官方地址：暂未确认
- 有效时间：2026-12-17（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：PR Newswire
- 摘要：该候选涉及银行业务，被识别为产品发布，成熟度暂定M3。当前判断依据PR Newswire公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：增量改进。现有信息更像把成熟的对话式AI嵌入既有金融流程，属于增量体验或效率改进；未发现新的AI技术证据。
- 证据：https://news.google.com/rss/articles/CBMiqwFBVV95cUxOcVc3YjBNSVdPNXV6Zk81bHdQenlJOHBVRDNpX3lzWDM1WHNoNDhpdi1XelYzREczN2FfXzJzbjd3NmphU2J5Y2hEckxJeVIxX1VvUzdnRGdnSjQtaGdhZmxKNHZqc25JajNBbHEzZC1UNHJ1eElBcGkzOXk0UnQwbnZYaWhIUHppVHp1bHBoNmtzZzhNdWlqWFBkenA5eVVSRUZoVm5ZMWZhYVU?oc=5

### 211. Super Micro Computer (SMCI) After AI Demand Reassurance And Product Looks Undervalued

- 来源标题：Super Micro Computer (SMCI) After AI Demand Reassurance And Product Launches Looks Undervalued
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Super+Micro+Computer+%28SMCI%29+After+AI+Demand+Reassurance+And+Product+Looks+Undervalued%22+Super+Micro+Computer+%28SMCI%29+After+AI+Demand+Reassurance+And+Product)
- 官方地址：暂未确认
- 有效时间：2026-12-17（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：Yahoo Finance
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据Yahoo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMimAFBVV95cUxNMkJWUTRQUjl1eVVWNkxSbE5EU3pIZmV4UUcyelZCZWxKMzZNeml6eHRLX1ltRFV6ZnRmWUZ1OVBfTF9CS2FHN0JLRnhuSWltVEVZTzFoYlRkRHB3RTl3cFJ5VzZTQmJfSVd3Z3Rtanl0aEV4eU5sTzFHbHNleDVkZ19zQ210VGZPelZBTUpTMDZUdW9PUWtILQ?oc=5

### 212. Muse

- 来源标题：Meta to Launch Enterprise Version of AI Assistant "Muse" in First Half of 2027, Racing to Recoup Massive Investment
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：TO B。公开标题或摘要出现机构侧信号（enterprise），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Muse%22+BigGo+Finance)
- 官方地址：暂未确认
- 有效时间：2026-12-17（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：BigGo Finance
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据BigGo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于财富管理与资本市场中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：增量改进。现有信息更像把成熟的对话式AI嵌入既有金融流程，属于增量体验或效率改进；未发现新的AI技术证据。
- 证据：https://news.google.com/rss/articles/CBMidkFVX3lxTE8wZDZTWl9ZbzhsV2w1NmM2b3dqX0szZldDVGE5Zkh3ZFZyZ1FOUGVrbTBSTi1PTEJwaWttQl9JcWZ0NFF0bTM2aV85eTlZYkhQMFFqNUZucXNVWnNFd2J5cVBOTXkxcTZXdUl4MDFnUmw1YVp6T2c?oc=5

### 213. ICE AI connectors for mortgage lending platforms By Investing.com

- 来源标题：ICE launches AI connectors for mortgage lending platforms By Investing.com
- 产品名称状态：明确产品名
- 产品分类：信贷与融资
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22ICE+AI+connectors+for+mortgage+lending+platforms+By+Investing.com%22+ICE)
- 官方地址：暂未确认
- 有效时间：2026-12-17（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：Investing.com Canada
- 摘要：该候选涉及信贷，被识别为产品发布，成熟度暂定M3。当前判断依据Investing.com Canada公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiugFBVV95cUxNV2tNQ2pqU3E5N3Y0ZnN6Z3ZJNFplR1hNS3JKR1pEU1E4bTVSU1JUZUhzX1pNdWwwenBObWZiVEMxTmFRODRfU3dFcFc2b1NNRVB5ekFsOXYzTmRHQTVnc2tmbTdvVnNTbzhpOFNQSWwzVEFvZFJiQzZjUEdNdjgxQU5VVUdCZFRtVHFhYTBSYVRjN0Ruc2Q2VXZMSmNfS1QwcGZHVDkyVlNVZ3ZOc3pPUHNpdlZacHc3LXc?oc=5

### 214. Brief IA 未公开名称AI产品

- 来源标题：Google lance Google Finance sur iPhone dans le monde
- 产品名称状态：名称未公开
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Google+lance+Google+Finance+sur+iPhone+dans+le+monde)
- 官方地址：暂未确认
- 有效时间：2026-12-17（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：40/100；审核状态：needs_review
- 发布者：Brief IA
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据Brief IA公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiiwFBVV95cUxOU0NtVnVnTGdOZmhPSzMxVm9qVk5TSjJkMTYwOG1wWktYVVdZSFVIMXlNdG1ZNnQtSjNWN0NhODBVS01XeXR2alhDem1Edm1zakRKQ1BlaFdRMTJhZ1lSV3NBWGtHQ3pxWlhBY1pKeUhvTk0xLXBuRVdvajM0QmZWMDBwcEwtY015R2NZ?oc=5

### 215. Meta 未公开名称Agentic AI系统

- 来源标题：Meta partners with Kakao Pay to bring payments to AI agent Muse
- 产品名称状态：名称未公开
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Meta+partners+with+Kakao+Pay+to+bring+payments+to+AI+agent+Muse)
- 官方地址：暂未确认
- 有效时间：2026-12-16（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：80/100；审核状态：needs_review
- 发布者：Chosunbiz
- 摘要：该候选涉及支付，被识别为商业合作，成熟度暂定M2。当前判断依据Chosunbiz公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMiekFVX3lxTE9DNkhVenNJZkJsaDZpLWgxNndiYjQ3WllhWEt6TFhKR19qcHpvMjA2c3pQZksyS3A2MVBEbzJCRXJBczVYR3dLVnRTZGUwODRET2VTNGpJTnYyU0RUeU82UUtqTjFUaTJsdGtGdlNSdU8yalA4c3JVaHBB0gGOAUFVX3lxTE1CV3BrTW1xUUdlY1BiV3E0ZkRpYy1ZcHVQeEo1Zy1wYkRVb2g0V3pUSnhiaVJyRkVMTzM4b21TbE1ld3FUdEpVWEhKZkctVV9VUWRLMHVvMS1jMnFnZ2xkRURGa0hqazNBNFVndWktcnhVSkhZYno3M2d6Y0FydzZJNGtRZFBBME5SbFhYQmc?oc=5

### 216. Kiteworks KAI

- 来源标题：Kiteworks Introduces KAI, an Audit-Ready AI Agent for Security and Compliance Teams
- 产品名称状态：明确产品名
- 产品分类：风险合规与反欺诈
- 客户类型：TO B。公开标题或摘要出现机构侧信号（compliance），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Kiteworks+KAI%22+Kiteworks)
- 官方地址：暂未确认
- 有效时间：2026-12-16（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：80/100；审核状态：needs_review
- 发布者：Cybersecurity Insiders
- 摘要：该候选涉及风险与合规，被识别为产品发布，成熟度暂定M3。当前判断依据Cybersecurity Insiders公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于合规、反洗钱、欺诈或审计检查，辅助识别异常、整理证据并生成待人工复核的结果。
- 预期作用与价值：预期降低重复审查工作量并缩短调查时间；不能据此认定系统可替代合规责任人。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMivwFBVV95cUxQUjNRWUZOWm1XWnd1ajFPMm9VcVdwWkZIMjN1T2lZRVhkNnBBY1NUaE8zWkUyb29nSzlqN2ZtMXM0NlowR3p3R1BwVmhjb2FMZGVVWWhVdjBaVmVMVTFzcUNxMGxaSXA1aUpSeHZYMHYwNWstYkEzUHB5ZmNLTXQ5Y1JoZ3hQQ2FJYTM4akJDOEVKOUtCeThoNTBRcHhWMGN0MkxibVVzVUhCeHZqdGN1dm9LWHFubDUybXpOcGJOTQ?oc=5

### 217. Nubank for Agents ：可让外部AI智能体查账、通过Pix支付

- 来源标题：Nubank for Agents发布：可让外部AI智能体查账、通过Pix支付
- 产品名称状态：描述性名称
- 产品分类：银行运营与客户服务、支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Nubank+for+Agents+%EF%BC%9A%E5%8F%AF%E8%AE%A9%E5%A4%96%E9%83%A8AI%E6%99%BA%E8%83%BD%E4%BD%93%E6%9F%A5%E8%B4%A6%E3%80%81%E9%80%9A%E8%BF%87Pix%E6%94%AF%E4%BB%98%22+Nubank+for+Agents)
- 官方地址：暂未确认
- 有效时间：2026-12-16（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：78/100；审核状态：needs_review
- 发布者：移动支付网
- 摘要：该候选涉及银行业务、支付，被识别为产品发布，成熟度暂定M3。当前判断依据移动支付网公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMiY0FVX3lxTE1rTmpQTDhqbVBSZ2tGa29rOFgxeHpvZjdLc05ENnBDQmxvOXlRMERLRlJXR09CbkxtZWpBWDNjSW9FWTJ2cXozOS1mQU1oLTFtSkpBdGdrc0JJOUxXM3ljNml0bw?oc=5

### 218. Meta’s Muse AI agent in India

- 来源标题：Meta’s Muse AI agent launched in India: Check pricing, availability and more
- 产品名称状态：明确产品名
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Meta%E2%80%99s+Muse+AI+agent+in+India%22+Meta%E2%80%99s+Muse+AI+agent)
- 官方地址：暂未确认
- 有效时间：2026-12-16（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：62/100；审核状态：needs_review
- 发布者：The Economic Times
- 摘要：该候选涉及待确认金融场景，被识别为产品发布，成熟度暂定M3。当前判断依据The Economic Times公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMi7AFBVV95cUxQMURibTYxdGpNZUFBTi1RcldMOEU2cFhTc3BhNEZCbmthS3UyUGxNb0Z4Vjd6aThMN2lWSUd5bnVyR3lhMXhRdzhuWGwtX2NHV2lKc0E1ajRwT2dlSVRBdjNXZXl6SENxYVJuY0c2SUZ4endWZUxaYm9ZVkVUMk9RcWxLcGNyWnNMcDFsVHU5dUswZ1lZZ1hqNTcxV1lsR25XTHNndWRJVklKOFNHZnp1bzd0dThxeDhJc1lyZDFvSExIc0MtN0VLcFYxRVRKSWNsNkpmd2c1QU5lTHBBUzM1SFUyUXBpX1RFeWNjTNIB8gFBVV95cUxOdXdONjZEM28xZUgxenVYa1d3aWoxYlZiS1N6dnpRdlJfVGN3V1JaRjJZa1k0VDZFdG1YUVpnY3hjUXoxZlMzRF9fYzg1RkpkZExJVm9wZXdSa0lLS3dmNmM0UTVFN19YU19rR0xhZkhNcnAyS2M3ejh1a19QaVhIZVo3N3JLb1htaG5yMERrVDJjNUdXLU9hYkd3cFN3Ny1MbHFNRWYteWFBUTNvRzZlaEI5MWI0UnZHd05xUE5ZVlVpX1Z5SVprYjR5MG80S3lsMUI3T2xJLTRMOG1ZMHVoaUY4LWk2cGRmYUc5aTYzc0Qzdw?oc=5

### 219. Kakao AI智能体集成平台

- 来源标题：Kakao推出AI智能体集成平台，支持Kakao Pay支付
- 产品名称状态：描述性名称
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Kakao+AI%E6%99%BA%E8%83%BD%E4%BD%93%E9%9B%86%E6%88%90%E5%B9%B3%E5%8F%B0%22+Kakao)
- 官方地址：暂未确认
- 有效时间：2026-12-16（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：移动支付网
- 摘要：该候选涉及支付，被识别为产品发布，成熟度暂定M3。当前判断依据移动支付网公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMiY0FVX3lxTE44UVNYcC1UYUpmdnRkVmEteDJmQkVZd0twM3daRGQ4RXptTExKRUVkaHk2UzFQWXlKZUJmaTdSckR0cDFYdjMyczQzLVdJeFp4eXYwaDlKMkxFbWJtb1ZjQlppOA?oc=5

### 220. 推荐之后

- 来源标题：ACI推出智能体商务方案，瞄准AI购物“推荐之后”的支付环节
- 产品名称状态：明确产品名
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22%E6%8E%A8%E8%8D%90%E4%B9%8B%E5%90%8E%22+%E7%A7%BB%E5%8A%A8%E6%94%AF%E4%BB%98%E7%BD%91)
- 官方地址：暂未确认
- 有效时间：2026-12-16（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：移动支付网
- 摘要：该候选涉及支付，被识别为产品发布，成熟度暂定M3。当前判断依据移动支付网公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMiY0FVX3lxTE1vRDFvNW1WMXpOWkVBUnlwZkJrVm82RDF3TWpOVUZFUjRITDJwWjc0ZlVyZWVaV1RySk1HMXBfeUtNMWUwcUhhckVyZTdlQlM0amd0aG1oaElVWnBvMUV0cGV6OA?oc=5

### 221. Bank of Singapore AI engine

- 来源标题：Bank of Singapore launches AI engine to analyse over 16,000 stocks
- 产品名称状态：描述性名称
- 产品分类：银行运营与客户服务
- 客户类型：TO B。公开标题或摘要出现机构侧信号（bank），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Bank+of+Singapore+AI+engine%22+Bank+of+Singapore)
- 官方地址：暂未确认
- 有效时间：2026-12-16（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：China Labour Bulletin
- 摘要：该候选涉及银行业务，被识别为产品发布，成熟度暂定M3。当前判断依据China Labour Bulletin公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMisgFBVV95cUxQb1I5WG5ialdkNWRTWmxKWmZqUW5YVFNfMk5EVjlEWEEyU1hzSUxYTGVPV09ld3BMazFVWmZKSGNtVzlGMEZaMngyZE5INURtaWs2dnJ1VHBPaWJmeDN3OTNYRmJncHRCUy1qLUF3cXBCYXYzS19SbThKdDBLalRHLWEwYVh5Ql84VTJTQzN4RG56SmJtV2VjMEFNWElLUGV0SVUtcWcyRWhQUjBYcjBiTXZR?oc=5

### 222. South Korea's Kakao AI Platform 'Kanana Business Connect

- 来源标题：South Korea's Kakao Launches AI Platform 'Kanana Business Connect' to Handle Consultation, Ordering and Payment in One KakaoTalk Channel
- 产品名称状态：明确产品名
- 产品分类：支付与钱包
- 客户类型：TO B。公开标题或摘要出现机构侧信号（business），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22South+Korea%27s+Kakao+AI+Platform+%27Kanana+Business+Connect%22+South+Korea%27s+Kakao)
- 官方地址：暂未确认
- 有效时间：2026-12-16（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：BigGo Finance
- 摘要：该候选涉及支付，被识别为产品发布，成熟度暂定M3。当前判断依据BigGo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于支付中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMidkFVX3lxTE85Sm9NVGdyN2NUbktsLWdCaG41RVlUNlU3c0l2YjBNOHJvb1JNTXZ6bTRtdTREMV8xUkczNmZ3UXY4S2pqcnhJUWtLcWRHb0RSYklVdW1zbTU2Rng4SkJuMWM2WkVSbElTUXhCaVRrUXhPMnc5Y1E?oc=5

### 223. ANI News 未公开名称AI产品

- 来源标题：AI adoption could shrink bank profit pools by 9-10%, cut average ROE by 1-2%: McKinsey
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：TO B。公开标题或摘要出现机构侧信号（bank），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=AI+adoption+could+shrink+bank+profit+pools+by+9-10%25%2C+cut+average+ROE+by+1-2%25%3A+McKinsey)
- 官方地址：暂未确认
- 有效时间：2026-12-16（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：60/100；审核状态：needs_review
- 发布者：ANI News
- 摘要：该候选涉及银行业务，被识别为客户部署，成熟度暂定M3。当前判断依据ANI News公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMizwFBVV95cUxQRnpXUUh0SWZoaWJRVm5pLWVFbV9yOVpJS1ZhV0tPSV9KaVBYbFZSc1l1RzdndUp0U0kxd2kwSGFQMUY4OVp2ZlpCT0I3d3NJSW12cno0aWhQOGdHcE5rdU9OYVBIWXoyazNmR2I5Ty1oUlF5VDdvekdRdUlhOTlYVHFfZlFLRXNCYUZZLXNUSzRvN1NFdDdMWWNqaVpGTzBWRGZIeUxyU3dPWnNBczg5aVlYZ1plZWZFaEpkaER6VExsY1BmbGdrVnFmamp1anM?oc=5

### 224. Europa Press 未公开名称AI产品

- 来源标题：Banco Santander lanza un reto para impulsar una vida digital segura y saludable entre las nuevas generaciones
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Banco+Santander+lanza+un+reto+para+impulsar+una+vida+digital+segura+y+saludable+entre+las+nuevas+generaciones)
- 官方地址：[https://www.santander.com/](https://www.santander.com/)（官方机构主页，非产品专页）
- 有效时间：2026-12-16（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：58/100；审核状态：needs_review
- 发布者：Europa Press
- 摘要：该候选涉及银行业务、金融机构，被识别为产品发布，成熟度暂定M3。当前判断依据Europa Press公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi9AFBVV95cUxPTFZNSE5OZ2dqMEhUSEZyZjRqTmlpXzVCRHlsbnVrdUVZRnVkUjAyTmY3dE1RWmFyay1yWU9qdmpGajlHckoydGFIN210ajNpUXcwdFM1cWZxZ3pSOVRlNjN6MHlPcjU3XzZFQmdHZ3QxdFNud3JiZWRiRWhTOTVzN1hvWGdjckgwRV9JZE9OczVGUW9HSFFNam40V2NrQll2RUNGX1BlQXFwaUV5ZlNnOUhEOEhaWmVncWpCd3NsMi1vbHNlcXluQWpUdEhkNDFLUTQ2OTlEUWd4dGdpcXdnRkluWnZ3QW5HXzlTTGhWcjMtYVdZ?oc=5

### 225. Yahoo Finance 未公开名称AI产品

- 来源标题：Washington Harbour Partners Acquires Foxtrot to Scale Mission-Critical AI
- 产品名称状态：名称未公开
- 产品分类：其他金融场景
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Washington+Harbour+Partners+Acquires+Foxtrot+to+Scale+Mission-Critical+AI)
- 官方地址：暂未确认
- 有效时间：2026-12-16（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：42/100；审核状态：needs_review
- 发布者：Yahoo Finance
- 摘要：该候选涉及待确认金融场景，被识别为规模化应用，成熟度暂定M5。当前判断依据Yahoo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融业务中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMirAFBVV95cUxORkxnV1RLRXFKeTZ2UzdfUDFmX21qM1ZySTZ4NzM1V2FKSkgyRUtNdGZMVHpyZFlLLU1Ta0xrV2pkakI3am9wV2ZvVURnN2tuWUpGQjk4RTVfd18tNzZMMXptVDV1RkwzSHlycmMzZExkVl9IN0tuZmt4dlhJcHgzM2RTRUhoemc1cVBjaDZmbUxDYVlHWGpjbGNFQ1dac2Q4U18zVjRLSzJUTG9a?oc=5

### 226. FF News 未公开名称AI产品

- 来源标题：Cognizant Acquires Ohpen to Launch AI-Powered Mortgage Utility with Rabobank Investment
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务、信贷与融资、投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Cognizant+Acquires+Ohpen+to+Launch+AI-Powered+Mortgage+Utility+with+Rabobank+Investment)
- 官方地址：暂未确认
- 有效时间：2026-12-15（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：96/100；审核状态：needs_review
- 发布者：FF News
- 摘要：该候选涉及银行业务、信贷、财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据FF News公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiswFBVV95cUxQNDJWTFBySHZFZGFBelgtUDBIWEI2QVVPMDBnVXJhdVhZSGF5V3RWUUxuU0RWNG1DVlR0eDN3NUdUVlhSQlBnNEVVdkIzMVpNQ0JsLWZ5T21vcmZGZjJEcXhHM3h3QmVpN0dmbnhxZm1hV2pKc1ZSby15aTBNZ2ZrYWRWTVZuVUgxc25GUzhWZ2RHa2JFeURRZHFMcmw5MmV5ME1yamxFTW1aZmE0cUgwaXBOOA?oc=5 · https://news.google.com/rss/articles/CBMijgFBVV95cUxNZWJad01ncTNRbG1UM0ExUVUzQ2JiOTZKcVFHY25XRk01dFFwQTRPUkpZMF92SmpUUGVOREphc043RjNEMjhjSUZaWFRXY3dMOXNlSjZGb3dFRndhVTVUdGVjOHF5VTh0eUxYdW1Oam1jeDRhc29BdnZPekh3V3ZkSEhTYlhVakdkalV2dlBR?oc=5 · https://news.google.com/rss/articles/CBMiigFBVV95cUxPQzRoakJYV2JmWVJOd1RfX05SYVJZeE5EU1NrZm5ZczVGZGpHYXMyZUhXM2tMdzdYQS1kcjR5MHFIQlg5dFFsLVJvQ2pRT2JjMEZPTksycU5SUUhrOWh3dnBtSHczRDluOTNUQ2dRS0FKQS0tN1h4OHZDdTI1d2RqbTlGNEtMWDc1NEE?oc=5

### 227. The Paypers 未公开名称Agentic AI系统

- 来源标题：Nubank lets customers in Brazil connect AI agents
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Nubank+lets+customers+in+Brazil+connect+AI+agents)
- 官方地址：暂未确认
- 有效时间：2026-12-15（media_report，置信度 0.65）
- 阶段/事件：M2 / commercial_agreement
- 相关度：80/100；审核状态：needs_review
- 发布者：The Paypers
- 摘要：该候选涉及银行业务，被识别为商业合作，成熟度暂定M2。当前判断依据The Paypers公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMiowFBVV95cUxONDRUaTIwVlhxbVREdWVHTnJaYUhvajdUcjhTcHFZcFNuTFFVb1dwVEhSQnRDTDhFazJpTkhwdTF1YTZEb0tiZ2UzMEVGMUljd1c3ZmROMUZFRG1veERxR1NlamFNLXFhUVhzTGU2OVdaTk9iWFRXXzNkTzFSdlF1Z3pOVGJwelA2aWJscnpXMkFrcWJwZGZ1aUNNbnFCc0Fpd3Uw?oc=5

### 228. APICK Housing Finance

- 来源标题：APICK Housing Finance
- 产品名称状态：明确产品名
- 产品分类：信贷与融资、金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22APICK+Housing+Finance%22+app.apick)
- 官方地址：[https://apick.app/dev_guide/mcp](https://apick.app/dev_guide/mcp)（官方产品页或代码库）
- 有效时间：2026-12-15（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：78/100；审核状态：needs_review
- 发布者：app.apick
- 摘要：该候选涉及金融科技、信贷，被识别为产品发布，成熟度暂定M3。当前判断依据app.apick公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://apick.app/dev_guide/mcp

### 229. APICK Social Insurance

- 来源标题：APICK Social Insurance
- 产品名称状态：明确产品名
- 产品分类：支付与钱包、保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22APICK+Social+Insurance%22+app.apick)
- 官方地址：[https://apick.app/dev_guide/mcp](https://apick.app/dev_guide/mcp)（官方产品页或代码库）
- 有效时间：2026-12-15（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：78/100；审核状态：needs_review
- 发布者：app.apick
- 摘要：该候选涉及保险、支付，被识别为产品发布，成熟度暂定M3。当前判断依据app.apick公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://apick.app/dev_guide/mcp

### 230. Insurance Business America 未公开名称AI产品

- 来源标题：Why major insurers are slowing down AI deployment - not speeding it up
- 产品名称状态：名称未公开
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Why+major+insurers+are+slowing+down+AI+deployment+-+not+speeding+it+up)
- 官方地址：暂未确认
- 有效时间：2026-12-15（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：78/100；审核状态：needs_review
- 发布者：Insurance Business America
- 摘要：该候选涉及金融机构、保险，被识别为客户部署，成熟度暂定M3。当前判断依据Insurance Business America公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b36390714f84c419a48b05817295662&url=https%3a%2f%2fwww.insurancebusinessmag.com%2fus%2fnews%2ftechnology%2fwhy-major-insurers-are-slowing-down-ai-deployment--not-speeding-it-up-601199.aspx&c=8660016183964037860&mkt=en-us

### 231. 阿联酋国民银行 智能体商务功能与支付密钥

- 来源标题：阿联酋国民银行推出智能体商务功能与支付密钥
- 产品名称状态：描述性名称
- 产品分类：银行运营与客户服务、支付与钱包
- 客户类型：TO B。公开标题或摘要出现机构侧信号（银行），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22%E9%98%BF%E8%81%94%E9%85%8B%E5%9B%BD%E6%B0%91%E9%93%B6%E8%A1%8C+%E6%99%BA%E8%83%BD%E4%BD%93%E5%95%86%E5%8A%A1%E5%8A%9F%E8%83%BD%E4%B8%8E%E6%94%AF%E4%BB%98%E5%AF%86%E9%92%A5%22+%E9%98%BF%E8%81%94%E9%85%8B%E5%9B%BD%E6%B0%91%E9%93%B6%E8%A1%8C)
- 官方地址：暂未确认
- 有效时间：2026-12-15（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：78/100；审核状态：needs_review
- 发布者：移动支付网
- 摘要：该候选涉及银行业务、支付，被识别为产品发布，成熟度暂定M3。当前判断依据移动支付网公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://news.google.com/rss/articles/CBMiY0FVX3lxTE5uR0NtcFd4Z0t2XzdwQzdnbWtBV3FiYWNWNWxfUXlIVEVPa18tRnBnOHJ2aHZrazhuODZwZHZfeHZRdHlfTWxfOXlfREY2REFLdjg4SkM4WUdFc3MwU2EtWTVlWQ?oc=5

### 232. JeChange 未公开名称AI产品

- 来源标题：L'Assurance maladie lancera en 2027 une intelligence artificielle gratuite pour répondre aux questions de santé des Français
- 产品名称状态：名称未公开
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=L%27Assurance+maladie+lancera+en+2027+une+intelligence+artificielle+gratuite+pour+r%C3%A9pondre+aux+questions+de+sant%C3%A9+des+Fran%C3%A7ais)
- 官方地址：暂未确认
- 有效时间：2026-12-15（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：JeChange
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据JeChange公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMixgFBVV95cUxQWk1NOTNyN3NwOWw4TXNZVlBLcGxuLVIwQWtxYVNQRjg4QVZ3Vk44cWZUQ0RscFVTQUptSmZHLWNXa3VfcmJQWXc2VFNVdGI3RUlsdDZpV0NIMHF3SlB0a3R1LWNUSW1HZzNScXl4Y20wZXdqSlYxSEJUbERRbjAxVWU2QjZCU3pCVVl4aVUybXJxVGQwbEZHX0JaYWdYWDB0dmZKcGpTbFRpRHlmQ2V2VVl5Y3p0cWFhcGljaHJVY0R3SEhsVEE?oc=5

### 233. APICK 법원 경매 수익형 투자 분석

- 来源标题：APICK 법원 경매 수익형 투자 분석
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22APICK+%EB%B2%95%EC%9B%90+%EA%B2%BD%EB%A7%A4+%EC%88%98%EC%9D%B5%ED%98%95+%ED%88%AC%EC%9E%90+%EB%B6%84%EC%84%9D%22+app.apick)
- 官方地址：[https://apick.app/dev_guide/mcp](https://apick.app/dev_guide/mcp)（官方产品页或代码库）
- 有效时间：2026-12-15（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：app.apick
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据app.apick公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于财富管理与资本市场中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://apick.app/dev_guide/mcp

### 234. Zendt

- 来源标题：Zendt
- 产品名称状态：明确产品名
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Zendt%22+com.zendtpayments)
- 官方地址：[https://www.zendtpayments.com/ai-assistants](https://www.zendtpayments.com/ai-assistants)（官方产品页或代码库）
- 有效时间：2026-12-15（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.zendtpayments
- 摘要：该候选涉及支付，被识别为产品发布，成熟度暂定M3。当前判断依据com.zendtpayments公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：面向AI智能体的支付场景，使智能体能够在授权、身份和风控约束下调用支付服务或完成交易。
- 预期作用与价值：预期降低智能体完成商业交易的系统接入成本；是否实现端到端自主支付仍需核查产品权限和风控边界。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://www.zendtpayments.com/ai-assistants

### 235. APICK 고용·산재보험 사업장 부과내역 조회 결과

- 来源标题：APICK 고용·산재보험 사업장 부과내역 조회 결과
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：TO B。公开标题或摘要出现机构侧信号（api），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22APICK+%EA%B3%A0%EC%9A%A9%C2%B7%EC%82%B0%EC%9E%AC%EB%B3%B4%ED%97%98+%EC%82%AC%EC%97%85%EC%9E%A5+%EB%B6%80%EA%B3%BC%EB%82%B4%EC%97%AD+%EC%A1%B0%ED%9A%8C+%EA%B2%B0%EA%B3%BC%22+app.apick)
- 官方地址：[https://apick.app/dev_guide/mcp](https://apick.app/dev_guide/mcp)（官方产品页或代码库）
- 有效时间：2026-12-15（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：app.apick
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据app.apick公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://apick.app/dev_guide/mcp

### 236. APICK 사업장 4대 사회보험료 조회 결과

- 来源标题：APICK 사업장 4대 사회보험료 조회 결과
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：TO B。公开标题或摘要出现机构侧信号（api），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22APICK+%EC%82%AC%EC%97%85%EC%9E%A5+4%EB%8C%80+%EC%82%AC%ED%9A%8C%EB%B3%B4%ED%97%98%EB%A3%8C+%EC%A1%B0%ED%9A%8C+%EA%B2%B0%EA%B3%BC%22+app.apick)
- 官方地址：[https://apick.app/dev_guide/mcp](https://apick.app/dev_guide/mcp)（官方产品页或代码库）
- 有效时间：2026-12-15（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：app.apick
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据app.apick公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://apick.app/dev_guide/mcp

### 237. Atesa Risk Advisors: Florida insurance calculators

- 来源标题：Atesa Risk Advisors: Florida insurance calculators
- 产品名称状态：明确产品名
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Atesa+Risk+Advisors%3A+Florida+insurance+calculators%22+com.atesariskadvisors)
- 官方地址：[https://atesariskadvisors.com/ai-agents](https://atesariskadvisors.com/ai-agents)（官方产品页或代码库）
- 有效时间：2026-12-15（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.atesariskadvisors
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据com.atesariskadvisors公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://atesariskadvisors.com/ai-agents

### 238. GrowthCap Ventures ₹1

- 来源标题：GrowthCap Ventures Launches ₹1,000 Cr Fund II To Back Deeptech, AI & Fintech Startups
- 产品名称状态：描述性名称
- 产品分类：金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22GrowthCap+Ventures+%E2%82%B91%22+GrowthCap+Ventures)
- 官方地址：暂未确认
- 有效时间：2026-12-15（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：MSN
- 摘要：该候选涉及金融科技，被识别为产品发布，成熟度暂定M3。当前判断依据MSN公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于金融科技中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b36390758bd422292c1b0837d58de7f&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fgrowthcap-ventures-launches-1000-cr-fund-ii-to-back-deeptech-ai-fintech-startups%2far-AA2jEf1M&c=4421385349286894660&mkt=en-us · https://news.google.com/rss/articles/CBMi4wFBVV95cUxQZXRFOW5uSnBiTkZXa0hHUkNGU3NxcWhaS05KTTZpaGEwLVJSMGNfWllja1dPa0QyWmZtUXpYYVhWSVU5emtfTEF3LWRDNzlBOHVTcjdONHFOM3VGazJwQVR0TWtjTjNjQnZQMmF0QnozZDhFVEhLcmJNaUQzU1dyYUt2bDNjZksyS0JpVk5sME9XMkVpdjFveWg4QTNYbnRuT2lWakVzb09jRk0tNmtvZ1ZKcncxN1Nkcl9EV2VmZkVvODlkRmh2dzFaNkdBMFRueWVKRXkzZ0xIRUhBSEFXZnprRdIB6AFBVV95cUxPN0xVekV2VmpkbGVCZ3FqMW9NcGdqVm5CVkJTVUtnV1NEaGhZenFONlJEV1BuenNlTnM3TG5tZjBrZjZMUXhSZDNEQ3BqZDdabEQ1aGM3bTZPTWVZcFZBVDVQS0gyd3htU2xtYmZVTUFjMGpKM2dUQkl1RjlaSC12bld5RFNVOTg5YzEtc3ltUzBGNGVfOUZfWU9fNGZkVDRMcW0xTldxUTdrUm94ODNXQ0U4dXVoUkg3TzlIZ1NBamN1N1FTV0tYdHBvSndqRnUteEJDeWV3dGtEMndNbmlwMGNXREVEeGNI?oc=5 · https://news.google.com/rss/articles/CBMizgFBVV95cUxQTUxrMjJpTWZMZUR3QUc4T29GYnItUnJ5bzJyTjVuMy1VSGRBcG1HRWc1Q0JENTVRZlBuVk1QNGhHaGF1WE5NQTdOTW9vTC05OEdYOURjTHMxdFo1NF82R3FKYkdLcjlHM2R4Vk1hSjFBeVZ5UXJRaGpMYzVZVGlSeDNvVTFBYTZxLXVsSUFRempmdUJyNFpJdGZwY1FwbGRIQkpKOHRXMVNXbWprUGlUUldiU2lhRmxBZDk0ZjlRRkczbnR1S1VtX2t0NmhwQdIB2wFBVV95cUxQSmt6TmJ6ZnhzZnU3V3RkSEdHOGdXbTdwNEtjUXlQNVhLa1duM3o2aEIyc2VJR2tQS01OeGhhT0llRjE2V00yYkdLVXZ4YlBzNGtYOXNqSFpHREZGd2JfREp0dHdBMkxUU0xoYXBCeDU1UHhmdS1ZZC1iTFFiZEhIcFQ1SzJlbS00b2dZRWswMkc4UTFTTFBMRGpUU0NQYkp0MUQwRTZXb08tV2FNeGc1TnNmN2stLUxmQnIzb1dHY0o0VGtXbmFqZkFCblFZLTdXSkdoVDZ0SG54YWc?oc=5 · https://news.google.com/rss/articles/CBMi2wFBVV95cUxPSkI4NDV5TnphRUVfTldKYWtXN0pqUnE0OWJfWUlXaE9nOUxrV3RGdVRMRGswUVJwUFZLSHg1WlF6aWtTaDJYLVUyWkotRjRJcDdPcnlrTV9oa0RzVmF2ODFQOWdzb0JuOFhRODNFTWloNEVKUWZzclJSd3ZQN2dWUDNkeWMwQ2VTai1rX1ZVV1MzejJseHNaUjNiTlA0S2xPa3FDdFcwMTdVTUJNcVFPVDZWekptbUNETTQzMl9relM4Q3BlTTBXQk5EZld2MXJKUmZJa1VZeTllc3fSAeABQVVfeXFMTk9LaGdvbWF5aFktTmdleUFNUU4yRzh1VDctNlNWQXZxUGZqd3BOVnh6VzU2ZG5ucVB5TTdST2JmQ3I2ZzBYclQtODNYdWh5RlMtNTFiV0Eyc29GRjhRUS1RWl9PVlFlVkJXQjdJNERuY2RPZzVLaW9SdGphYkdzT3pGd1pwOUU1dDRhTXZDcEdwTjBCTVo5bHM0NXlldU1DRFQxaUkySmtxdGJsSDd3VXNYbEpLTmQ4NzR5UTdLZXRONUEwNFZNYkJuSkNqY1JiVnQwc1lHRkVRdjhZMWJHNjA?oc=5

### 239. Emirates NBD AI shopping controls and biometric payment passkeys

- 来源标题：Emirates NBD launches AI shopping controls and biometric payment passkeys
- 产品名称状态：描述性名称
- 产品分类：支付与钱包
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Emirates+NBD+AI+shopping+controls+and+biometric+payment+passkeys%22+Emirates+NBD)
- 官方地址：暂未确认
- 有效时间：2026-12-15（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：Fast Company Middle East
- 摘要：该候选涉及支付，被识别为产品发布，成熟度暂定M3。当前判断依据Fast Company Middle East公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于支付中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiqAFBVV95cUxOSG1McXBsbzl1clAwTHp0dGZtcTE1bW9Bc0tkX2I2NkNibjRKS1VVZnNBSE5FYmRtdVFhaHo3X2cxdDc0MU8xdENxd1hKOVdTbDhrNFI0SjNfUHJVWDRWRGZ1SGxHRTFvQmtaY2czbFU1YVpTYzNBOWJPZy1ETGNxTHpuVU5jU2FrbFRFanNQWWlXdFJPM3E0Yy1YeTVXYmpEaTBGSVNvT3c?oc=5

### 240. Japan's Sumitomo Life to 未公开名称AI产品

- 来源标题：Japan's Sumitomo Life to Partner with AWS on New AI-Driven Health Insurance Products, Targeting Fiscal 2028 Launch
- 产品名称状态：名称未公开
- 产品分类：保险
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Japan%27s+Sumitomo+Life+to+Partner+with+AWS+on+New+AI-Driven+Health+Insurance+Products%2C+Targeting+Fiscal+2028+Launch)
- 官方地址：暂未确认
- 有效时间：2026-12-15（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：BigGo Finance
- 摘要：该候选涉及保险，被识别为产品发布，成熟度暂定M3。当前判断依据BigGo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于保险销售、承保、保单服务或理赔流程中的信息处理与任务辅助，具体环节需结合产品原文确认。
- 预期作用与价值：预期缩短服务响应和材料处理时间；现有证据不足以确认承保或理赔指标改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMidkFVX3lxTE1UaHVkeURQSmVOUGQ2OEk3VEYzdFdyUzhFUWF2MU0wUmZmMVplZzZNeGd0WVhkc1cwTEl4Yy01NEZzUVFLdkVBdi1Uak11SjlQZ3lDN2RmSjBpZnRuWWVHMEkzRHlsemVyMWVkUndGalVPRDN3UEE?oc=5

### 241. Korea Investment Management ACE US AI TOP6 Plus' ETF Combining AI Models and Infrastructure

- 来源标题：Korea Investment Management Launches 'ACE US AI TOP6 Plus' ETF Combining AI Models and Infrastructure — Anthropic Takes Top Weight at 23%
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Korea+Investment+Management+ACE+US+AI+TOP6+Plus%27+ETF+Combining+AI+Models+and+Infrastructure%22+Korea+Investment+Management)
- 官方地址：暂未确认
- 有效时间：2026-12-15（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：BigGo Finance
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据BigGo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于财富管理与资本市场中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMidkFVX3lxTE95RW44U1pub2V5WTdDMlhSMU9DejFzTXYwMXRWTUNEX1pVcDFGSlBSemJDSmoxVkdCb19EWnNsVmhzNjd1b3laclZnRmhyOURJUEp6TkdRSXl4ZTBaRy1EX0NIN1VjUDJKUndiSjJlUVRqRWlTeGc?oc=5

### 242. Cognizant AI-Enabled Mortgage Utility for European Financial Institutions

- 来源标题：Cognizant Launches AI-Enabled Mortgage Utility for European Financial Institutions
- 产品名称状态：明确产品名
- 产品分类：信贷与融资
- 客户类型：TO B。公开标题或摘要出现机构侧信号（financial institutions），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Cognizant+AI-Enabled+Mortgage+Utility+for+European+Financial+Institutions%22+Cognizant)
- 官方地址：暂未确认
- 有效时间：2026-12-15（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：PR Newswire
- 摘要：该候选涉及信贷，被识别为产品发布，成熟度暂定M3。当前判断依据PR Newswire公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi1AFBVV95cUxQcGFzbmRlMHJBWkF5ckZhbURQMnNVMkhyc0RESEpGYklMWDR5dzZrVUxkZEhhZWxxLTF0T3I0SjMwNzdBTldmUWlJTWtKX2RwSTZXYXcyTkRpN1Q1S0Q3dGpRRUtWYTZZbGlyS2s4R21LM3hWaGtmVEhlb3Z4Qkk2WDN5eXJJU2Z6U3ZEZkFwWmdNUjJRNkc5SzUxaW9mUWdESTVzWE1TQl9YRmF1V1VLdG03aGIycjAycFlhWDhYenJCWWFfN1lyUkJyUGFWUXVmS2RTUw?oc=5

### 243. Moomoo 未公开名称AI产品

- 来源标题：Banks Need Tighter Oversight on AI Deployment, Canada's Central Banker Says
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Banks+Need+Tighter+Oversight+on+AI+Deployment%2C+Canada%27s+Central+Banker+Says)
- 官方地址：暂未确认
- 有效时间：2026-12-15（media_report，置信度 0.65）
- 阶段/事件：M3 / customer_deployment
- 相关度：60/100；审核状态：needs_review
- 发布者：Moomoo
- 摘要：该候选涉及银行业务，被识别为客户部署，成熟度暂定M3。当前判断依据Moomoo公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiqgFBVV95cUxPLWpEeWFQQ1RtbUIySnpVcWp4RlRfeURrWnFrN09PQU5zdkI0QlE1T19zTFdMQzZyV3lEQWdqdm9nYUpoX1RYdWgzSXhEYWVwbEZlNE9xZGJ5dzhsMmdYU2xRRE9jUnJWV0hxOUR6U2tYX05aUXF3U3RqbV9tUVkyS2U2Zk56VG5DYllKNjUtUFV3TkQ1bXFlUF9VSFRHUDBkMVdKUU9fRG1SZw?oc=5

### 244. MarketScreener 未公开名称Agentic AI系统

- 来源标题：Nordea to launch AI agent for banking services in 2027 - Di
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Nordea+to+launch+AI+agent+for+banking+services+in+2027+-+Di)
- 官方地址：暂未确认
- 有效时间：2026-12-14（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：100/100；审核状态：needs_review
- 发布者：MarketScreener
- 摘要：该候选涉及银行业务，被识别为产品发布，成熟度暂定M3。当前判断依据MarketScreener公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b363906a95746738f0a749a9127621c&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2fnordea-to-launch-ai-agent-for-banking-services-in-2027-di-ce7850dedf8ff724&c=7051124061779129136&mkt=en-us

### 245. iFAST Global Bank AI Stella

- 来源标题：iFAST Global Bank Launches AI Stella: A New Conversational Co-Pilot for Digital Banking
- 产品名称状态：明确产品名
- 产品分类：银行运营与客户服务
- 客户类型：TO B。公开标题或摘要出现机构侧信号（bank），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22iFAST+Global+Bank+AI+Stella%22+iFAST+Global+Bank)
- 官方地址：暂未确认
- 有效时间：2026-12-14（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：82/100；审核状态：needs_review
- 发布者：FF News
- 摘要：该候选涉及银行业务，被识别为产品发布，成熟度暂定M3。当前判断依据FF News公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMiqgFBVV95cUxPR1kxSDFuOGZpX2wtc0pEa0h3b3hlaS1BNDVTYUFWUm1XeldzbmZCcHJ5MHNETnFLN0RvcUVrOE1NcHQ5aGtLNHdVd1RhVml5dThjUmtuQUtMZkRCdkh0RXVSZ09YQzBjbHB6V2c0cndibEFPZzFINnFCRUpLNm9kWEdQTy1rMmxsUzJQbHVlRUpmVGJPZGNDNmlmODhKU21GQkNrb0Y4dlphUQ?oc=5

### 246. Green Coast Investments — Costa Rica real estate for AI agents

- 来源标题：Green Coast Investments — Costa Rica real estate for AI agents
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Green+Coast+Investments+%E2%80%94+Costa+Rica+real+estate+for+AI+agents%22+com.greencoastinvestments)
- 官方地址：[https://registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io)（官方产品页或代码库）
- 有效时间：2026-12-14（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：80/100；审核状态：needs_review
- 发布者：com.greencoastinvestments
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据com.greencoastinvestments公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于财富管理与资本市场中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://registry.modelcontextprotocol.io

### 247. Yahoo Finance 未公开名称AI产品

- 来源标题：Emirates NBD becomes first regional bank to launch AI-powered shopping features
- 产品名称状态：名称未公开
- 产品分类：银行运营与客户服务、支付与钱包
- 客户类型：TO B。公开标题或摘要出现机构侧信号（bank），暂判为TO B。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Emirates+NBD+becomes+first+regional+bank+to+launch+AI-powered+shopping+features)
- 官方地址：暂未确认
- 有效时间：2026-12-14（media_report，置信度 0.65）
- 阶段/事件：M3 / product_launch
- 相关度：78/100；审核状态：needs_review
- 发布者：Yahoo Finance
- 摘要：该候选涉及银行业务、支付，被识别为产品发布，成熟度暂定M3。当前判断依据Yahoo Finance公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于银行内部运营或客户业务流程，通过AI分析信息、辅助员工或执行受控的流程任务。
- 预期作用与价值：预期减少重复操作和跨系统查询时间；具体业务效果需由部署范围和生产指标证明。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b363906a95746738f0a749a9127621c&url=https%3a%2f%2ffinance.yahoo.com%2ftechnology%2fai%2farticles%2femirates-nbd-becomes-first-regional-090629067.html&c=1526251803700349707&mkt=en-us

### 248. Livemint 未公开名称AI产品

- 来源标题：Piramal Finance scales AI across lending, cuts unsecured credit risk by 50%: CTO
- 产品名称状态：名称未公开
- 产品分类：信贷与融资、金融科技基础设施
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=Piramal+Finance+scales+AI+across+lending%2C+cuts+unsecured+credit+risk+by+50%25%3A+CTO)
- 官方地址：暂未确认
- 有效时间：2026-12-14（media_report，置信度 0.65）
- 阶段/事件：M5 / scale
- 相关度：78/100；审核状态：needs_review
- 发布者：Livemint
- 摘要：该候选涉及金融科技、信贷，被识别为规模化应用，成熟度暂定M5。当前判断依据Livemint公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于信贷流程中的客户筛选、信用分析、授信辅助或贷后管理，具体环节以原始产品资料为准。
- 预期作用与价值：预期提高信贷处理效率和风险识别能力；现有自动证据不足以证明审批质量或坏账率改善。
- 创新判断：未证明有实质创新。现有公开标题和摘要未显示新的AI技术或明显不同的应用设计，先按常规AI功能发布处理，不为其补写创新故事。
- 证据：https://news.google.com/rss/articles/CBMi3AFBVV95cUxOQloyTmFnQlhXRDU2cld4UEo3T0d3RGVjVTUtWWdlVEFIWUV4UjhsaUhZV3VHamRSSVpZVWYzR3lmaWNMSzVrNkdTX1NwQ2Y0aUtFbWpGRVR2SWlPd0N1bmg1T2VvU2k1ZTNhdzZyWm12LVBWRDRFLUw2ZlJuNm9mZUc5MGlqSUgzODBBd3VkMU5iWEtIRWFPNUJKVGxJM2I5bTJ4WlF0X2s2S1NvSVJOOWVrX3llVGpmMVNOc0VWTTRuYVF2Y0gzcmYyWWRlZHRxZnoyWEY0R1MwdDhZ?oc=5

### 249. Clutch Investments guide

- 来源标题：Clutch Investments guide
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Clutch+Investments+guide%22+com.clutchinvestmentsaccess)
- 官方地址：[https://https://tryus.me/monthly-clutch-membership-3c](https://https://tryus.me/monthly-clutch-membership-3c)（官方产品页或代码库）
- 有效时间：2026-12-14（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.clutchinvestmentsaccess
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据com.clutchinvestmentsaccess公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于财富管理与资本市场中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://https://tryus.me/monthly-clutch-membership-3c

### 250. Impactinvestments guide

- 来源标题：Impactinvestments guide
- 产品名称状态：明确产品名
- 产品分类：投资理财与资本市场
- 客户类型：不公开。现有公开标题和摘要没有说明直接客户或使用者类型，标记为不公开。
- Google 检索：[搜索该产品](https://www.google.com/search?q=%22Impactinvestments+guide%22+com.joinimpactinvestments)
- 官方地址：[https://joinimpactinvestments.com](https://joinimpactinvestments.com)（官方产品页或代码库）
- 有效时间：2026-12-14（marketplace_listing，置信度 0.85）
- 阶段/事件：M3 / product_launch
- 相关度：60/100；审核状态：needs_review
- 发布者：com.joinimpactinvestments
- 摘要：该候选涉及财富管理与资本市场，被识别为产品发布，成熟度暂定M3。当前判断依据com.joinimpactinvestments公开的标题或短摘要；业务事件时间、产品能力和应用效果仍需原始来源核验。
- 产品应用场景：用于财富管理与资本市场中的信息分析或流程辅助；当前公开标题和摘要不足以确定更具体的使用环节。
- 预期作用与价值：现有证据只能确认AI与金融业务有关，尚不能可靠判断实际效果或商业价值。
- 创新判断：未证明有实质创新。虽然使用了“智能体/Agent”表述，但现有信息没有说明自主规划、工具调用或闭环执行等差异，暂未证明存在实质创新。
- 证据：https://joinimpactinvestments.com
