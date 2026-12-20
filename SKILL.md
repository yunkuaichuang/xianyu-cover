---
name: xianyu-cover
description: Reuse a fixed 1080×1080 cover template for Xianyu listings instead of redesigning or AI-generating each cover.
---

# 闲鱼封面模板 — 复用入口

做闲鱼商品封面/新商品上架图时，用现成模板，不要逐张重新设计，也不要用 AI 生图（中文易乱码）。版式定死，只换文字。

## 模板约定

在你的项目里维护一个模板目录（例如 `./template/`）：

- `make_cover.py`：生成器，版式定死，输出 1080×1080
- `products.json`：商品配置，新品复制一条改文字
- `README.md`：字段说明和约束（例如：符号用 ✓ 不用 ✅、行距 1.28、卖点只写 3 条、数字只写能坐实的）

## 流程（3 步）

1. 在 `products.json` 追加/修改一条：`file`、`bg`（预设色名或 `#RRGGBB`）、`top`、`title_lines`（2 行）、`subtitle`、`points`（3 条）、`tag`。
2. 运行生成器：`python3 make_cover.py products.json`，输出到封面目录。
3. 回读 1–2 张图验证（标题不重叠、符号不方框、文字不出界）后交付。

## 文案配套

商品描述用固定结构：标题 + 卖点 + 发货方式 + 售后说明。发货与售后表述须真实、清楚，并遵守平台规则；不写无法兑现的承诺，不用误导性数字或对比。
