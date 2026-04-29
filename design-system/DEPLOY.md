# 部署说明

## 第一步：在 GitHub 新建仓库

1. 打开 https://github.com/new
2. Repository name 填写：`design-system`
3. Description 填写：`AI 设计规范手册 - 简洁商务 / 深邃蓝`
4. 选择 **Public** 或 **Private**（推荐 Private，仅团队可见）
5. ⚠️ **不要勾选** "Add a README file"（我们自己有）
6. 点击 **Create repository**

---

## 第二步：在本地执行以下命令

将下方命令完整复制，粘贴到终端（Mac 用 Terminal，Windows 用 Git Bash）：

```bash
# 1. 进入你想存放项目的目录（按需修改路径）
cd ~/Documents

# 2. 克隆空仓库（替换为你的用户名）
git clone https://github.com/rxy323-max/design-system.git
cd design-system

# 3. 将规范文件复制进来（替换为你下载文件的实际路径）
cp -r /你的下载路径/design-system/* .

# 4. 提交并推送
git add .
git commit -m "feat: 初始化 AI 设计规范手册 v2.1"
git push origin main
```

---

## 第三步：验证

打开 https://github.com/rxy323-max/design-system

应看到以下文件结构：

```
design-system/
├── README.md
├── 01_tokens.md
├── 02_core_prompt.md
├── 03_brand_template.md
├── 04_role_templates.md
├── 05_scene_guide.md
└── clients/
    └── _brand_template.md
```

---

## 分享给团队

仓库建好后，把以下链接发给产品和前端：

```
我们的 AI 设计规范已上线，使用前请阅读 README：
https://github.com/rxy323-max/design-system

日常用法：直接复制 02_core_prompt.md 的内容贴给 AI，再描述你的需求。
```
