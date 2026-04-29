# AI 设计规范手册 v2.1

> 适用于：产品经理出原型 / 前端开发写组件 / 任何 AI 工具
> 风格基调：简洁商务 | 公司主色：#1B4FD8（深邃蓝）

---

## 快速开始

```
每次用 AI 出原型或写组件，按以下顺序复制粘贴：

1. 复制 02_core_prompt.md 的完整内容
2. 若有客户品牌，追加 clients/ 下对应的品牌包
3. 追加 04_role_templates.md 中对应你角色的模板
4. 最后写你的需求描述
```

---

## 文件结构

| 文件 | 内容 | 谁来用 |
|------|------|-------|
| [01_tokens.md](./01_tokens.md) | CSS 变量定义，设计令牌全集 | 前端开发 |
| [02_core_prompt.md](./02_core_prompt.md) | **核心提示词块，每次必贴** | 所有人 |
| [03_brand_template.md](./03_brand_template.md) | 客户品牌覆盖包模板 | 项目负责人 |
| [04_role_templates.md](./04_role_templates.md) | 按角色区分的提示词模板 | 所有人 |
| [05_scene_guide.md](./05_scene_guide.md) | 场景速查表 | 所有人 |
| [clients/](./clients/) | 各客户品牌包存放目录 | 项目负责人 |

---

## 新增客户品牌包

1. 复制 `clients/_brand_template.md`
2. 重命名为 `clients/客户简称_brand.md`
3. 填写色值和特殊规则
4. 提交到本仓库

---

## 维护说明

- 发现 AI 输出不符合规范 → 在 `02_core_prompt.md` 对应组件的「禁止事项」追加条目，提交更新
- 建议每季度 review 一次，淘汰过时规则，补充新的最佳实践
