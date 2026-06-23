# 数据模型 · 跨境电商选品

> 对应比赛 11.3 「一个 BI 数据源 或 Excel 导入数据源」

## 1 张明细表：`sku_daily_metrics`

### 字段（18 列 · 全部必填）

| 字段 | 类型 | 说明 | 示例 |
|---|---|---|---|
| `date` | DATE | 数据日期 | 2025-06-15 |
| `sku_id` | STRING | SKU 唯一编码（主键一部分） | SKU-001 |
| `sku_name` | STRING | 商品名 | Cordless Hair Trimmer Pro |
| `category` | STRING | 类目（5 个枚举） | 美妆个护 |
| `station` | STRING | 销售站点（4 个枚举） | Amazon US |
| `currency` | STRING | 货币 | USD |
| `inventory` | INT | 当前库存 | 1240 |
| `rating` | DECIMAL(2,1) | 平均评分 | 3.6 |
| `ad_spend` | DECIMAL(10,2) | 今日广告花费 | 78.40 |
| `sessions` | INT | 今日访问数 | 820 |
| `orders` | INT | 今日订单数 | 15 |
| `units` | INT | 今日销量 | 18 |
| `gmv` | DECIMAL(10,2) | 今日 GMV | 269.50 |
| `acos` | DECIMAL(5,3) | ad_spend / gmv | 0.291 |
| `ctr` | DECIMAL(5,3) | 点击率 | 0.024 |
| `cvr` | DECIMAL(5,3) | 转化率 | 0.018 |
| `current_title` | STRING | 当前广告标题（给 AI 改写用） | Cordless Hair Trimmer |
| `top_keywords` | STRING | 该 SKU 投的核心关键词（逗号分隔） | hair trimmer, beard trimmer |

### 衍生指标（在 BI 侧用计算字段或 SQL 生成）

| 字段 | 公式 | 用途 |
|---|---|---|
| `acos_period` | SUM(ad_spend) / SUM(gmv) | 30 天平均 ACOS |
| `gmv_growth_7d` | (last7 - prev7) / prev7 | 周增长 |
| `priority` | 风险规则 4 档分类 | 列表排序 + 着色 |

## 数据量级（演示 / 比赛用）

- 20 个 SKU × 4 个站点（实际用 4-5 个 / 站）
- 30 天每日明细 = **~600 行**
- 总字段 18 列 · 全部 < 5KB / 行

## Excel 导入模板（最快起步）

新建 `sku_daily_metrics.xlsx`，3 个 sheet：

1. **元数据** · `sku_id, sku_name, category, station, currency, inventory, rating, current_title, top_keywords`（20 行）
2. **每日明细** · 全部 18 列 × 30 天（600 行）
3. **站点说明** · 站点 → 货币 → 配送时效对照表

上传到 BI 后用 `GuanETL`（`08.1 用 GuanETL 生成丝带风险调通`）跑：
- 1 个主表 join 元数据
- 加 2 个计算列（acos_period、gmv_growth_7d）
- 加 1 个风险分级字段（priority）
- 1 个聚合表（按 SKU 维度）→ 给工作台用

## 20 个 SKU 速览（demo.html 用）

| ID | 名称 | 站点 | 类目 | 库存 | 评分 | 基础 ACOS | 基础 CVR | 30d 趋势 |
|---|---|---|---|---|---|---|---|---|
| SKU-001 | Cordless Hair Trimmer Pro | Amazon US | 美妆个护 | 1240 | 3.6 | 0.78 | 1.8% | -5% |
| SKU-002 | Memory Foam Pillow (2-Pack) | Amazon US | 家居小电 | 380 | 4.5 | 0.55 | 4.1% | +8% |
| SKU-003 | Magnetic Phone Car Mount | Amazon US | 3C 数码 | 60 | 4.7 | 0.12 | 6.2% | +45% |
| SKU-004 | Bamboo Cutting Board Set | Amazon US | 家居小电 | 920 | 4.2 | 0.31 | 3.4% | +15% |
| SKU-005 | Yoga Mat Non-Slip 6mm | Amazon US | 运动户外 | 480 | 4.4 | 0.22 | 3.8% | +20% |
| SKU-006 | Pet Hair Remover Roller | Amazon US | 宠物用品 | 2100 | 3.9 | 0.65 | 2.5% | -2% |
| SKU-007 | USB-C Hub 7-in-1 | Amazon DE | 3C 数码 | 240 | 4.3 | 0.18 | 4.5% | +32% |
| SKU-008 | LED Desk Lamp Dimmable | Amazon DE | 家居小电 | 150 | 4.6 | 0.15 | 5.2% | +38% |
| SKU-009 | Stainless Steel Water Bottle | Amazon DE | 运动户外 | 760 | 4.1 | 0.42 | 2.9% | +4% |
| SKU-010 | Cat Litter Mat Honeycomb | Amazon DE | 宠物用品 | 320 | 4.5 | 0.19 | 4.4% | +25% |
| SKU-011 | Vintage Polaroid Camera | eBay UK | 3C 数码 | 85 | 4.4 | 0.25 | 3.6% | +28% |
| SKU-012 | Knitted Throw Blanket | eBay UK | 家居小电 | 540 | 4.0 | 0.52 | 2.2% | +6% |
| SKU-013 | Resistance Bands Set 5 | eBay UK | 运动户外 | 680 | 4.3 | 0.28 | 4.1% | +18% |
| SKU-014 | Reusable Coffee Filter | eBay UK | 家居小电 | 1180 | 3.7 | 0.71 | 2.0% | -4% |
| SKU-015 | Bluetooth Earbuds TWS | Shopee SG | 3C 数码 | 420 | 4.2 | 0.30 | 3.3% | +12% |
| SKU-016 | Mini Portable Fan USB | Shopee SG | 家居小电 | 90 | 4.6 | 0.14 | 5.8% | +42% |
| SKU-017 | Silicone Spatula Set 4 | Shopee SG | 家居小电 | 340 | 4.5 | 0.21 | 4.6% | +22% |
| SKU-018 | Smart Watch Band 22mm | Shopee SG | 3C 数码 | 1280 | 3.5 | 0.68 | 1.9% | -6% |
| SKU-019 | Aromatherapy Diffuser 300ml | Amazon US | 家居小电 | 195 | 4.7 | 0.16 | 5.1% | +35% |
| SKU-020 | Hiking Backpack 40L | Amazon US | 运动户外 | 140 | 4.4 | 0.20 | 3.9% | +27% |

### 预期风险分布（按规则跑一遍）

- **P0 应停投 (5)**：SKU-001 / 006 / 014 / 018 + 库存特别高的
- **P1 应换文案 (6)**：SKU-002 / 004 / 009 / 012 / 015
- **P2 应加投 (4)**：SKU-003 / 008 / 016 / 019
- **P3 正常 (5)**：其余
