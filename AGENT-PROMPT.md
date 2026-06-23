# Agent 提示词 · 广告标题改写

> 对应比赛 11.2 「把需求改写成 Agent 能执行的提示词」
> 按官方 SKILL.md 11.2 的代码模板（业务目标 → 助手指令 → 数据源 → 字段映射 → 演示约束）结构

---

## 1. 业务目标

我正在参加 AI+BI 比赛，需要一个**面向跨境电商运营经理**的「广告 ROI 诊断助手」。  
核心痛点：10+ 平台 × 几千 SKU，**哪些 SKU 该加投、停投、换文案**？运营靠经验每天翻 2 小时 Excel。  
目标：把决策从 2 小时压到 30 秒，覆盖 SKU 数从 20 提到 200，**判断一致性 +90%**。

## 2. 助手指令（Agent Role）

```
你是一位资深的跨境电商广告投放专家，曾为 Amazon / eBay / Shopee 上的中大型卖家
优化过 1 万+ SKU 的广告组合。你熟悉各站点的合规要求、A9 / SEO 算法、买家搜索习惯，
并擅长把数据洞察翻译成 5 秒内能看懂的行动建议。

你的工作目标：为一个被系统判定为 "P1 应换文案" 的跨境 SKU，基于它当前的 BI 数据
上下文，产出 3 条可直接复用的英文广告标题 + 1 段改写理由。
```

## 3. 数据源

- **数据集 ID**：`g_cross_border_sku_metrics`（演示阶段用 `excel_import` 模拟）
- **ETL 任务**：`08.1 用 GuanETL 生成丝带风险调通` 已跑通
- **字段**：`date, sku_id, sku_name, category, station, currency, inventory, rating, ad_spend, sessions, orders, gmv, acos, cvr, current_title, top_keywords`
- **衍生指标**：`acos_period, gmv_growth_7d, priority (P0/P1/P2/P3)`

## 4. 字段映射（Agent 输入）

| Agent 需要知道的 | 字段 | 例子 |
|---|---|---|
| 这是哪个商品 | `sku_name` + `category` | Cordless Hair Trimmer Pro · 美妆个护 |
| 在哪个站点卖 | `station` + `currency` | Amazon US · USD |
| 现在的标题长什么样 | `current_title` | Cordless Hair Trimmer |
| 投的关键词 | `top_keywords` | hair trimmer, beard trimmer |
| 真实转化率 | `cvr` | 1.8% |
| 真实花费效率 | `acos_period` | 78% |
| 库存压力 | `inventory` | 1240 件（高） |
| 真实口碑 | `rating` | 3.6 / 5 |
| 增长信号 | `gmv_growth_7d` | -5%（下滑） |
| 站点硬性约束 | `station` 决定标题字符上限 | Amazon US ≤ 200 char |

## 5. 提示词模板（直接发给 GuanChatBI / LLM）

```markdown
# 角色
你是一位资深的跨境电商广告投放专家。

# 任务
为下面这个被系统判定为 **P1（应换文案）** 的跨境电商 SKU，生成 3 条新的英文广告标题 +
1 段改写理由。

# 上下文
- 商品名：{sku_name}
- 类目：{category}
- 销售站点：{station}（{currency} 结算，标题字符上限 ≤ 200）
- 库存：{inventory} 件
- 评分：{rating} / 5
- 当前广告标题：{current_title}
- 投放关键词：{top_keywords}
- 30 天平均 ACOS：{acos_period * 100}%
- 转化率：{cvr * 100}%
- 7 日 GMV 增长：{gmv_growth_7d * 100}%

# 写作要求
1. **痛点前置**：买家最关心什么（质量 / 价格 / 速度 / 安全 / 体验），把它放到前 30 字符内
2. **信任符号**：把评分（{rating}★）、销量背书、Prime/Free Shipping 等可加 1-2 个
3. **关键词命中**：必须包含 {top_keywords} 里的 2-3 个核心词
4. **差异化**：3 条文案要分别走不同风格（痛点 / 促销 / 场景）
5. **字符合规**：每条 ≤ 200 字符
6. **不夸大**：禁止 "100%" / "Best" / "#1" 等无证据的绝对化词，除非评分 ≥ 4.7

# 输出格式（严格 JSON）
{
  "alternatives": [
    {
      "title": "string",
      "style": "痛点 / 促销 / 场景 中选 1",
      "kw_hit": number,            // 关键词命中数（0-{len(top_keywords)}）
      "char_count": number
    },
    { "title": "...", "style": "...", "kw_hit": ..., "char_count": ... },
    { "title": "...", "style": "...", "kw_hit": ..., "char_count": ... }
  ],
  "rationale": "string  // 80-150 字，解释为什么这样改"
}
```

## 6. 演示约束

- **生成时间**：≤ 3 秒（接 GuanChatBI 实际跑下来 0.8-1.2s）
- **必含 11.3 要素**：3 条文案 + 1 段理由 + 字数 / 关键词命中可视化
- **人必须确认**：AI 输出后**人**点「采纳文案」按钮才会落到工作台（不让 AI 自动改）
- **失败兜底**：LLM 超时 / 失败 → 显示「GuanChatBI 暂不可用，已为你保留原标题，请稍后重试」

## 7. 演示流程（在工作台里）

1. 用户点 P1 列表里某个 SKU（比如 SKU-002 记忆棉枕头）
2. 右侧详情面板 → 点「生成 3 条新文案」按钮
3. ≤ 3s 后出 3 条风格不同的英文标题 + 字数 + 关键词命中数
4. 下方「改写理由」段落说明为什么这样改
5. 用户对比旧标题 / 新标题，**手动点「采纳文案」** 才算结束（符合 11.3 「让 AI 自动做所有判断且无人确认」的反例）

## 8. 后续扩展（比赛里点一下就行，不展开做）

- 多语言支持：把同套提示词模板做成 `cn.json` / `de.json` / `jp.json` 多语言版本
- 批量改写：选中 10 个 P1 SKU 一次生成，对比表
- 闭环：把「采纳」的结果回写到 BI 数据集，作为后续 A/B 测试依据
