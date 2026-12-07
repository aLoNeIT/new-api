---
name: production-setup
description: >-
  配置并验收 new-api 生产站：模型标准价与阶梯计费表达式、定价分组与倍率、
  渠道与上游 Key、自动分组故障转移路由，以及分组/渠道的中文命名规范。
  Use when adding, deleting, or repricing models; creating or editing pricing
  groups, channels, or API keys; changing auto-group order, retry budget, or
  display currency; or verifying that routing and billing match the production
  plan. 触发词：生产配置、分组倍率、渠道、密钥、自动路由、阶梯定价、命名规范。
---

# Production Setup

本技能整理自 2026-12-03 至 2026-12-07 的真实站点配置与验收记录，用于按同一套规则配置新的 new-api 站点，或修改现有生产站的模型、价格、分组、渠道与路由。

## When to use

- 新增、删除、调整模型或模型价格（含忙闲时、长上下文档位）
- 新建或修改定价分组、分组倍率、自动分组顺序、重试次数
- 新建或修改渠道、上游 Key、权重与优先级
- 配置或排查「自动路由」（`auto`）分组
- 核对售价、成本、毛利率
- 命名分组、渠道、档位

仅修改计费代码或新增上游适配器时，不走本技能，按 `AGENTS.md` 的计费规则与后端规则执行。

## Mandatory preflight

1. 先读 `references/site-state.md` 确认当前拓扑；它是快照，动手前以后台页面为准。
2. 任何命名（分组、渠道、档位）先读 `references/naming.md`，不得临时造词。
3. 确认目标站点、货币设置和当前分组倍率；不要假设测试站与生产站一致。
4. 真实上游 Key 只填后台，不写入仓库、文档或提交信息。文档中的 `sk-sim-*` 均为演示占位符。

## Hard invariants

- 倍率只存在于分组；当前版本没有渠道级倍率。要让每个 Key 独立倍率，就必须每个 Key 一个分组。
- 售价 = 模型标准价 × 分组倍率；成本只写在渠道名和渠道备注，不参与计费。
- `auto` 是跨组故障转移，不是负载均衡：按顺序选第一个可用分组，失败才切下一个；同组内多渠道才按权重分摊。
- 真实分组必须保持「用户可选」。自动路由解析时会过滤用户不可选的分组，全部取消会得到 0 个分组并报「可用渠道不存在」。
- 渠道权重不能为 0，否则渠道不会被选中。新建渠道默认优先级 100、权重 100。
- 模型 ID 与上游固定标识保持原文；分组名、渠道名、档位名使用中文。
- 渠道命名默认用 `渠道名-成本折扣率`；只有创建时明确说明来自中转站，才加前缀写成 `中转站名-渠道名-成本折扣率`。
- 模型标准价以官方人民币列表为准，后端账本仍按美元 quota 记账；计费表达式内的价格按折算后的 USD / 1M tokens 书写，汇率以系统设置为准。

## Task → reference

| 任务 | 阅读 |
|---|---|
| 命名分组/渠道/档位、旧名迁移 | `references/naming.md` |
| 新增/修改/删除模型价格、写计费表达式 | `references/pricing.md` |
| 配置分组、自动顺序、重试、渠道、Key、验收密钥 | `references/groups-channels-keys.md` |
| 验收路由与计费、看日志、排查常见问题 | `references/verification.md` |
| 查当前分组/渠道/倍率/成本毛利 | `references/site-state.md` |

## Workflow

1. 读 `references/site-state.md` 与 `references/naming.md`。
2. 按任务读对应 reference，确认操作路径与字段。
3. 按「模型价格 → 分组 → 渠道/Key → 验收密钥」的顺序修改。
4. 用 `references/verification.md` 的清单逐项验收，记录实际结果。
5. 变更后同步更新 `references/site-state.md` 的当前配置与日期。

## Documentation note

- 2026-12-03 的记录是测试站演练（2 个模型 × 3 个分组 = 6 个真实分组），用于说明流程与验收方法，**不是当前生产拓扑**。
- 2026-12-07 的命名迁移与当前配置以 `references/site-state.md` 为准。
